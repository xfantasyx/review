# 行业对标 — 编译器优化与分析 (Compiler Optimizations & Analysis)

本文件是 BENCHMARKS.md 的子集，包含编译器优化 pass 和分析相关的对标条目。

---

## 寄存器分配 (Register Allocation)

**xts 实现**：IRC (Iterated Register Coalescing) — `machir/src/regalloc/`

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | Greedy (默认), PBQP | `lib/CodeGen/RegAllocGreedy.cpp` |
| Cranelift | Modified Linear Scan | `cranelift/codegen/src/regalloc/` |
| V8 Turbofan | Linear Scan | `src/compiler/backend/register-allocator.cc` |
| GCC | IRA (Integrated Register Allocator) | `gcc/ira.cc`, `gcc/ira-color.cc` |

**关键对比要点**：
- **Spill cost 启发式**：LLVM 使用 block frequency × spill weight；xts 使用 [当前策略]
- **Live range splitting**：LLVM 在循环边界和高压力点分裂；xts [当前状态]
- **预着色策略**：LLVM 使用 mini live ranges（短活跃范围避免约束累积）；xts 已采用同策略（commit `265aad71`）
- **收敛保证**：必须有有界迭代次数，不得无限循环

**"工业级"意味着**：
- ✅ 正确处理所有 caller-save/callee-save 寄存器约定
- ✅ 有限迭代内收敛（不得出现 spill-retry 无限循环）
- ✅ 预着色寄存器不导致约束累积
- ✅ 处理所有操作数约束（固定寄存器、tied operands、early clobber）
- ✅ Spill/reload 在正确位置插入，不破坏程序语义

---

## Post-RA Copy Coalescing / CopyPropagation

**xts 实现**：
- `PostAllocCoalesce` — `machir/src/regalloc/post_alloc_coalesce.rs`（319 行）
  - 遍历所有 copy-like 指令（`Copy | X64Mov | X64Movss | X64Movsd`），提取 VReg 对
  - 5 项安全约束检查（C1-precolored、C2-RegClass、C3-implicit defs、C6-cross-call caller-saved、C10-interference）
  - 通过检查后将 dst VReg 的 PReg 分配重映射为 src VReg 的 PReg
- `CopyPropagation` — `machir/src/regalloc/copy_prop.rs`
  - Self-move 消除：`dst_preg == src_preg` → `Nop`（主要消除 already_same 的 copies）
  - Dead copy 消除：dst 无后续使用 → `Nop`

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| LLVM | `RegisterCoalescer` (Pre-RA) + `MachineCopyPropagation` (Post-RA) | `lib/CodeGen/RegisterCoalescer.cpp`、`lib/CodeGen/MachineCopyPropagation.cpp` |
| GCC | IRA Coalescing (Pre-RA) + `cprop_hardreg` (Post-RA) | `gcc/ira-color.cc`（coalesce_allocnos）、`gcc/cprop.cc` |
| Cranelift | regalloc2 内建 move coalescing | `regalloc2/src/ion/merge.rs` |
| V8 Turbofan | `MoveOptimizer` (Post-RA) | `src/compiler/backend/move-optimizer.cc` |

**关键对比要点**：
- **LLVM 两阶段策略**：Pre-RA `RegisterCoalescer`（aggressive，修改 live intervals）+ Post-RA `MachineCopyPropagation`（conservative，仅消除冗余 mov）。xts 采用 Post-RA only 策略（IRC 的 Pre-RA coalescing 通过 move-related 启发式实现，Post-RA Coalesce 处理残留）。
- **Greedy hint 效果**：xts Greedy regalloc 的 copy hint 使 ~89% copy pairs 在分配阶段即获得相同 PReg（`already_same`），与 LLVM RegAllocGreedy 的 copy hint 效果相当。
- **安全约束**：xts C1-C10 约束覆盖了 LLVM `MachineCopyPropagation` 的等效检查（precolored registers、cross-call interference、regclass mismatch）。

**"工业级"意味着**：
- ✅ Copy-like 指令全覆盖（integer mov + float movss/movsd）
- ✅ 安全约束完整（precolored、RegClass、implicit defs、caller-saved cross-call、interference）
- ✅ Regalloc copy hint 使 ≥85% copy pairs 在分配阶段即消除（already_same）
- ✅ CopyProp 消除所有 self-moves（dst==src PReg → Nop）
- ✅ 管线正确顺序：RegAlloc → Coalesce → CopyProp → Peephole → Emit

**boids_flocking_5000 实测数据**（60 函数，debug build）：

| 阶段 | --no-opt | --opt-all |
|------|----------|-----------|
| Pre-RA Copy-like（ISel 生成） | 1487 | — |
| Coalesce pairs（含 RegAlloc 引入） | 2074 | 2270 |
| already_same | 88.2% | 88.9% |
| coalesced | 4.2% | 3.9% |
| skipped（真实 mov 残留） | 7.6% | 7.1% |
| CopyProp self-moves → Nop | 2371 | 2492 |

---

## CFG 遍历 / RPO (Reverse Post-Order)

**xts 实现**：
- `xlang/core/src/midir/ir/term.rs` — `Terminator::succ_at()` O(1) 后继索引
- `xlang/core/src/machir/midir_to_machir.rs` — `compute_rpo()` 迭代 DFS
- `xlang/core/src/midir/_opt/analysis/cfg.rs` — `CfgInfo::compute()` 迭代 DFS + succ_at

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| LLVM | `getSuccessor(unsigned)` O(1) 索引 + 迭代后序 | `llvm/include/llvm/IR/Instruction.h`（`getSuccessor`）、`llvm/include/llvm/ADT/PostOrderIterator.h`（迭代 DFS） |
| Cranelift | Block 参数模型 + RPO 遍历 | `cranelift/codegen/src/dominator_tree.rs`、`cranelift/codegen/src/flowgraph.rs` |
| GCC | `FOR_EACH_BB_IN_RPO` 宏 | `gcc/cfganal.cc`（`pre_and_rev_post_order_compute`） |

**关键对比要点**：
- **后继索引**：LLVM `Instruction::getSuccessor(unsigned)` 返回 `BasicBlock*`，O(1) 常量时间。xts `Terminator::succ_at(index)` 返回 `Option<BlockId>`，语义一致但更安全（越界返回 None 而非 UB）
- **DFS 实现**：LLVM `PostOrderIterator.h` 使用显式栈的迭代 DFS；GCC `cfganal.cc` 同样使用迭代 DFS。xts 两处 RPO 计算都采用迭代 DFS（`Vec<(BlockId, usize)>` 栈）
- **递归 vs 迭代**：递归 DFS 有栈溢出风险（xts BUG-0055 先例：13 层递归溢出 1MB 栈）。LLVM/GCC 均使用迭代实现

**"工业级"意味着**：
- ✅ 后继索引 O(1) 零堆分配
- ✅ 迭代 DFS 避免递归栈溢出
- ✅ 后继顺序与全量收集 API 一致（`succ_at` 与 `succs` 顺序保证一致）
- ✅ 所有 Terminator 变体覆盖（Br/BrIf/Switch/Invoke/Throw/Return/Trap）
- ✅ 有单元测试验证 RPO 拓扑约束（linear/diamond/loop/unreachable）

---

## 常量传播 / SCCP (Sparse Conditional Constant Propagation)

**xts 实现**：`xts/src/midir/_opt/` (SCCP pass)

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | Wegman-Zadeck SCCP | `lib/Transforms/Scalar/SCCP.cpp` |
| GCC | CCP (SSA-based) | `gcc/tree-ssa-ccp.cc` |
| Cranelift | egraph-based | `cranelift/codegen/src/egraph/` |

**关键对比要点**：
- **lattice 设计**：LLVM 使用 `Constant | Overdefined | Unknown` 三值 lattice
- **条件传播**：SCCP 必须利用条件分支信息（如 `if (x == 5)` 则在 true 分支中 x=5）
- **Phi 节点处理**：lattice 值在 phi 处 meet，非简单合并

**"工业级"意味着**：
- ✅ 基于 lattice 的系统化分析（非 ad-hoc 模式匹配）
- ✅ 处理 phi 节点在控制流汇合处的 lattice meet
- ✅ 利用条件分支传播常量到 true/false 分支
- ✅ 不可达代码的正确识别和消除
- ❌ 非工业级：只做简单的"如果两个操作数都是常量则折叠"

---

## 死代码消除 (DCE)

**xts 实现**：`xts/src/midir/_opt/`

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | Aggressive DCE (worklist) | `lib/Transforms/Scalar/ADCE.cpp` |
| LLVM | Simple DCE | `lib/Transforms/Scalar/DCE.cpp` |
| GCC | DCE | `gcc/tree-ssa-dce.cc` |

**关键对比要点**：
- **ADCE vs 简单 DCE**：ADCE 从"已知有用"出发标记，未标记的全删；简单 DCE 从"明显无用"出发删除
- **Worklist 实现**：使用 use-count 跟踪，删除指令后递减操作数的 use count，count 归零则加入 worklist
- **Dead phi 节点**：phi 节点本身也可能是死代码，必须处理

**"工业级"意味着**：
- ✅ 处理所有死指令模式（dead phi、dead branches、传递性死链）
- ✅ Worklist 算法不会导致无限循环（ref: xts commit `2a4c4f32` 修复的 bug）
- ✅ 正确保留有副作用的指令（store、call、volatile load）
- ✅ 支持跨基本块的死代码传播

---

## 循环旋转 (Loop Rotation)

**xts 实现**：`xlang/core/src/midir/_opt/passes/loop_rotate.rs` — while→do-while 变换，减少每次迭代的分支开销

**行业参考**：

| 项目 | 算法/模块 | 关键文件 |
|------|----------|---------|
| LLVM | LoopRotatePass | `lib/Transforms/Scalar/LoopRotate.cpp`（`rotateLoop()`） |
| LLVM | LCSSA (Loop Closed SSA) | `lib/Transforms/Utils/LCSSA.cpp`（`formLCSSAForExitBlock()`） |
| GCC | Loop header copying | `gcc/tree-ssa-loop-ch.cc`（`copy_loop_headers()`） |
| Cranelift | 无独立 loop rotation | 依赖前端（CLIF producer）生成 do-while 形式 |

**关键对比要点**：
- **LCSSA 策略**：LLVM `formLCSSAForExitBlock()` 使用 dominator frontier 精确定位需要 LCSSA phi 的块。xts `apply_mini_lcssa()` 扫描所有循环外块（单出口简单情况下与 dominator frontier 等价，但不依赖 DomFrontier 分析）
- **多循环处理**：LLVM PassManager 在每次 pass 调用中只处理一个循环（LoopPassManager 按 RPO 调度），分析通过 `getAnalysis<LoopInfo>()` 按需刷新。xts 采用 one-at-a-time 策略：旋转一个循环后 `am.invalidate_all()`，重新计算 LoopInfo 再处理下一个。语义等价
- **Latch back-edge 值映射**：LLVM 旋转时通过 `RewriteUsesOfClonedInstructions()` 统一重写。xts 通过 `header_to_body` 映射将 latch back-edge args 中引用 header 块参数的值替换为 body 块参数值
- **条件克隆**：LLVM 克隆 header 指令时使用 `VMap`（Value-to-Value mapping）。xts 使用 `clone_map` 将 header 定义映射到 body 中的克隆结果，并以 end-of-iteration 值（latch back-edge args）作为 header 块参数的替代

**"工业级"意味着**：
- ✅ 纯计算 header 才旋转（`is_pure_computation` 检查，跳过 call/store/heap 访问）
- ✅ 单 latch 单 body 才旋转（多 latch / 多 block body 跳过）
- ✅ LCSSA 覆盖所有循环外块（不仅仅是 exit block）
- ✅ latch back-edge args 通过 header_to_body 正确重映射
- ✅ 多循环 one-at-a-time 旋转，每次重算分析，不使用 stale 数据
- ✅ 克隆条件使用 end-of-iteration 值（latch args），不是 start-of-iteration（body args）
- ✅ 12 个单元测试覆盖：基础旋转、不合格跳过（multi-latch/impure/multi-block）、polarity 保持、LCSSA、零趟守卫、clone_map 正确性、多指令链克隆、多循环旋转、LCSSA 全局替换、latch remap

---

## 循环不变量分析 (Loop-Invariant Value Analysis)

**xts 实现**：`xlang/core/src/midir/_opt/ir_helpers.rs` — `is_loop_invariant_value_with_pred_map()` + `build_loop_pred_map()` + `is_invariant_inner()`

**机制**：判定 MidIR 值是否在循环执行期间不变。支持两种 case：
1. 值定义在循环外（快速路径）
2. 值是 header block param，且所有循环内前驱通过 back-edge 传递的值可追踪到循环外定义或 identity cycle（递归 forwarding chain 追踪，depth ≤ 8）

**行业参考**：

| 项目 | 算法/模块 | 关键文件 |
|------|----------|---------|
| LLVM | `Loop::isLoopInvariant(Value*)` | `llvm/lib/Analysis/LoopInfo.cpp`（检查定义块是否在循环外） |
| LLVM | `Loop::makeLoopInvariant()` PHI check | `llvm/lib/Transforms/Utils/LoopUtils.cpp`（检查 PHI incoming values） |
| GCC | `number_of_latch_executions()` bound invariant | `gcc/tree-ssa-loop-niter.c`（要求循环上界 loop-invariant） |
| Cranelift | 无独立 `isLoopInvariant` 查询 | `cranelift/codegen/src/loop_analysis.rs`（依赖前端保证） |
| Go | `prove.go` facts table | `cmd/compile/internal/ssa/prove.go`（间接包含 invariance 检查） |
| V8 | LoopVariableOptimizer | `src/compiler/loop-variable-optimizer.cc`（IV 识别 + 边界推导） |

**关键对比要点**：
- **PHI vs block-param**：LLVM 直接检查 `Instruction::getParent()` 是否在循环内，PHI 天然暴露 incoming values。xts 使用块参数模型（Cranelift 风格），需要通过终止符 args 追踪 forwarding chain——通过 `LoopPredMap`（target block → Vec<&[ValueId]>）预构建 O(L) + O(1) 查询实现
- **前驱查询**：LLVM 有内建 `BasicBlock::predecessors()` O(1)。xts 手动构建 `LoopPredMap`（零拷贝切片引用），构建后查询复杂度相同
- **终止符覆盖**：穷尽匹配 Br/BrIf/Switch/Invoke/Throw/Return/Trap 所有 7 种变体，无 `_` 通配符
- **SSoT**：`is_loop_invariant_value_with_pred_map` 统一被 `loop_unroll.rs`（bound invariance）和 `memory_licm.rs`（base pointer invariance）共享调用，消除 3 处重复实现
- **统一 API**：所有调用方显式 `build_loop_pred_map` + `is_loop_invariant_value_with_pred_map`，无隐式重建开销

**"工业级"意味着**：
- ✅ 穷尽匹配所有终止符变体（无 `_` 通配符），新增 Terminator 变体时编译器强制报错
- ✅ 递归 forwarding chain 追踪支持多块循环（header→body→if→latch→header）
- ✅ Identity cycle 检测（`cur == origin && depth > 0`）：值经 forwarding chain 回到自身→不变
- ✅ 深度限制 `MAX_INVARIANT_CHAIN_DEPTH`(8) 命名常量防止病理 IR 无限递归
- ✅ 保守方向安全：任何无法追踪的情况返回 `false`（不是不变量），不会导致 miscompile
- ✅ SSoT：所有调用统一到 `is_loop_invariant_value_with_pred_map` 1 个公共函数，无 convenience wrapper 死代码
- ✅ 47 个 loop_unroll 测试 + 8 个 memory_licm 测试 + 3 个 ir_helpers 直接单元测试 + 4 个端到端测试全部通过
- ✅ BUG-0069 回归测试：双 IV 循环 `while(lo < hi) { lo++; hi-- }` 的 bound 被正确拒绝

---

## CFG 简化与管线调度 (SimplifyCFG / Pass Pipeline Scheduling)

**xts 实现**：
- SimplifyCFG pass：`xts/src/midir/_opt/passes/simplify_cfg.rs`（1793 行，19 测试）
- 管线调度：`xts/src/backends/machir_adapter.rs` — `run_midir_pipeline()` 统一入口
- O0/O3 管线定义：`xts/src/midir/_opt/pm.rs` — `create_o0_pipeline()` / `create_o3_pipeline()`

**行业参考**：

| 项目 | 算法/模块 | 关键文件 |
|------|----------|---------|
| LLVM | SimplifyCFG (empty block elim, jump threading, merge) | `lib/Transforms/Scalar/SimplifyCFGPass.cpp`, `lib/Transforms/Utils/SimplifyCFG.cpp` |
| LLVM | PassManagerBuilder (O0/O1/O2/O3 管线分级) | `lib/Passes/PassManagerBuilder.cpp` (`populateModulePassManager()`) |
| Cranelift | 统一编译入口 Context::compile() | `cranelift/codegen/src/context.rs` |
| GCC | CFG cleanup pass | `gcc/tree-cfgcleanup.cc` (`cleanup_tree_cfg()`) |
| Rust 编译器 | 配置一次性解析+缓存 | `compiler/rustc_session/src/config.rs` (`Options` struct) |

**关键对比要点**：
- **空块消除**：LLVM `SimplifyCFG.cpp` 的 `eliminateDeadBlocks()` + `mergeEmptyReturnBlocks()` 消除空/冗余块；xts `eliminate_empty_blocks()` + `merge_single_pred_blocks()` 等价
- **管线分级**：LLVM O0 仅运行 `AlwaysInliner` + cleanup pass（`VerifierPass` 等始终运行）；xts O0 仅运行 SimplifyCfg。所有 pass（含 Infrastructure）通过 64 位 `OptFlags` 掩码逐 pass 控制（bit 0-7 Core，bit 8-19 Infrastructure），`safe_default()` 默认启用大部分 pass
- **单一管线入口**：Cranelift `Context::compile()` 不在各调用点重复管线构建；xts `run_midir_pipeline()` 同样统一入口、差异参数化
- **配置缓存**：Rust 编译器 `Options` 在 session 创建时解析 CLI/env 参数；xts `XtsConfig::default()` 中一次性缓存 `MIDIR_DEBUG_PM` 环境变量

**"工业级"意味着**：
- ✅ Infrastructure pass（CFG cleanup 等）在 `safe_default()` 中默认启用，可通过 `--no-opt=simplify_cfg` 等逐 pass 禁用（用于调试时二分定位 bug pass）
- ✅ 空块消除覆盖所有 lowering 模式（if-no-else、switch fall-through 等）
- ✅ 管线构建不在多处重复（DRY — 单一入口函数）
- ✅ 环境变量/CLI 参数在配置初始化时一次性读取，不在热路径重复查询
- ✅ O0 管线有明确的 pass 集合定义（非"跳过全部"）

---

## 优化 Flag 默认配置 (Optimization Flag Defaults)

**xts 实现**：`xlang/core/src/config.rs` — `OptFlags::safe_default()`、`XtsConfig::default()`

**行业参考**：

| 项目 | 默认优化级别 | 默认启用的 pass | 关键文件 |
|------|-------------|----------------|---------|
| LLVM | O0（clang 默认） | AlwaysInliner + cleanup | `lib/Passes/PassBuilderPipelines.cpp` (`buildO0DefaultPipeline()`) |
| LLVM O2 | 显式 -O2 | SCCP+GVN+DCE+SROA+LoopOpt+Devirt+Inline+LICM+... | `lib/Passes/PassBuilderPipelines.cpp` (`buildModuleSimplificationPipeline()`) |
| Cranelift | 全部启用 | 无分级开关，`Context::compile()` 内含全量优化 | `cranelift/codegen/src/context.rs` (`compile()`) |
| V8 Turbofan | 全部启用 | Turbofan 管线不分级，所有 pass 始终运行 | `src/compiler/pipeline.cc` (`PipelineImpl::Run<...>()`) |
| GCC | O0（默认） | 仅基本 cleanup | `gcc/toplev.cc`（`-O` flag 解析）、`gcc/passes.cc`（`init_optimization_passes()`） |

**关键对比要点**：
- **默认激进度**：Cranelift/V8 默认全量优化（无分级），LLVM/GCC 默认 O0（需显式 -O2）。xts `safe_default()` 默认启用全部 20 个 pass——8 个 Core pass（SCCP+GVN+DCE+SROA+INLINE+DEVIRT+RCE+LOOP_OPT）+ 12 个 Infrastructure pass（SimplifyCfg/CopyProp/Reassoc/InstCombine/Forwarding/Sink/Narrow/BCE/BranchOpt/JumpThread/BlockArgDedup/VecOpt），对标 LLVM O2 但不需要 CLI 显式指定
- **安全排除机制**：LLVM 通过 `PassBuilder::registerPipelineStartEPCallback()` 注册/取消 pass；GCC 通过 `-fno-xxx` 禁用。xts 通过 `OptFlags` 64 位掩码 + `PassContext::disable_pass()` 两层控制
- **回退保证**：LLVM `-O0` 回退到 `buildO0DefaultPipeline()`（仅 cleanup pass）；xts `--no-opt` 回退到 `create_o0_pipeline()`（仅 SimplifyCfg）。两者等价
- **增量启用**：Cranelift 无增量启用能力（全有或全无）；LLVM 可通过 `-mllvm -disable-xxx` 逐 pass 禁用；xts `--no-opt=sccp` / `--no-opt=simplify_cfg` 逐 pass 禁用（20 个 pass 全部独立控制，含 Infrastructure），灵活度与 LLVM 等价甚至更细

**"工业级"意味着**：
- ✅ 默认配置在不需要 CLI 参数的情况下提供合理优化级别
- ✅ 所有 20 个 pass 已验证稳定并默认启用（历史 bug 均已修复）
- ✅ 回退机制完善（`--no-opt` 回到 O0）
- ✅ 增量控制（逐 pass 启用/禁用）
- ✅ 有单元测试验证默认 flag 组合正确

---

## MidIR 质量 Lint / 优化诊断 (Optimization Remarks / Quality Lint)

**xts 实现**：`xlang/core/src/midir/_opt/lint/` — 独立只读分析模块，235 种冗余模式检测（238 个检查文件），双阶段对比（PostLowering vs PostOptimization）

**行业参考**：

| 项目 | 机制 | 关键文件 | 特点 |
|------|------|---------|------|
| GCC | `-fopt-info-missed` | `gcc/dumpfile.cc` (`dump_printf_loc()`)、`gcc/tree-ssa-loop-niter.cc` 等各 pass 内部调用 | Pass 内部主动 emit missed-optimization remark，与 pass 深度耦合 |
| LLVM | `-Rpass-analysis=xxx` | `llvm/lib/Analysis/OptimizationRemarkEmitter.cpp`、`llvm/include/llvm/IR/DiagnosticInfo.h` | `OptimizationRemarkEmitter` 类嵌入每个 pass，emit `OptimizationRemarkMissed` / `OptimizationRemarkAnalysis`，通过 `DiagnosticHandler` 输出 |
| Swift | SIL Diagnostic Passes | `swift/lib/SILOptimizer/Mandatory/DiagnosticConstantPropagation.cpp`、`swift/lib/SILOptimizer/Mandatory/MandatoryInlining.cpp` | Pipeline 固定位置运行 Mandatory Diagnostic Pass，报告编译期可检测的语义问题 |

**关键对比要点**：
- **集成方式**：LLVM/GCC 采用 pass-embedded remark（每个 pass 内部 emit），与 pass 深度耦合，精确但维护成本高。xts 采用独立 post-hoc 分析（lint 模块不依赖任何 pass 实现），维护成本低，适合快速迭代期
- **双阶段对比**：xts 在 PostLowering（优化前）和 PostOptimization（优化后）各运行一次，输出 delta 对比（reduction %），类似 Swift SIL 的 pipeline 阶段性诊断。LLVM/GCC 仅在 pass 执行时 emit，无内建对比机制
- **检测粒度**：235 种模式（覆盖 Copy/Retain/Release/Borrow/EndBorrow/BumpFree/PtrLoad/PtrStore/PtrAdd/HeapFieldGet/HeapFieldSet/GlobalStore/Cast/Dead/Redundant/Identity/Float/Shift/Bitwise/Loop/RC 等），每个 finding 附 `corresponding_pass()` 提示（→ DCE / → GVN/CSE / → InstCombine 等）
- **零分配设计**：所有 check 函数通过 `&mut Vec<LintFinding>` 共享输出，避免临时 Vec 分配。对标 LLVM `SmallVector` pass-through 模式
- **SSoT**：`dead_values` 检查复用 `dce::has_side_effects()`（`pub(crate)`），不维护重复的副作用列表

**"工业级"意味着**：
- ✅ 独立模块、不修改 IR、不实现 MidPass trait（零耦合）
- ✅ 235 种冗余模式全覆盖，每种有正例+反例单元测试
- ✅ 双阶段 delta 对比输出（pre/post optimization reduction %）
- ✅ 每个 finding 附对应优化 pass 提示，指导后续优化开发
- ✅ 双入口 API（`lint_function` 自计算分析 / `lint_function_with_cache` 复用已缓存分析）
- ✅ 环境变量 `MIDIR_LINT=1` 控制启用，不影响生产编译性能

---

## 并行编译 (Parallel Compilation)

**xts 实现**：`xlang/core/src/backends/machir_adapter.rs` — Phase 5 compile/define 分离 + rayon 并行 RegAlloc+Encode

**行业参考**：

| 项目 | 并行策略 | 关键文件/模块 |
|------|---------|-------------|
| V8 Turbofan | concurrent compilation job — 后端编译在 worker 线程，安装回主线程 | `src/compiler/pipeline.cc`（`ConcurrentTurbofanCompilationJob`）、`src/compiler/compiler.cc`（`FinalizeOptimizedCompilationJob()` 主线程安装） |
| LLVM | parallel codegen — 多函数并行代码生成 | `lib/CodeGen/ParallelCG.cpp`（`splitCodeGen()` 拆分 module → 并行 codegen → 链接） |
| Cranelift/Wasmtime | rayon par_iter — 逐函数并行编译 | `crates/cranelift/src/compiler.rs`（`compile_module()` 使用 `rayon::par_iter`） |
| GCC | LTO 并行 | `gcc/lto-wrapper.cc`（`run_gcc()` fork 多进程并行编译 LTRANS 分区） |

**关键对比要点**：
- **并行粒度**：V8 per-function（单函数 worker 线程），LLVM per-module-partition（模块拆分后并行），Cranelift per-function（rayon）。xts Phase 5a per-function（rayon），与 Cranelift/Wasmtime 完全一致
- **compile/define 分离**：V8 的 `ExecuteJobImpl()`（纯计算）+ `FinalizeJobImpl()`（安装）模式，与 xts 的 `compile_func_standalone()`（纯计算）+ `install_compiled_function()`（安装）完全对应
- **同步点**：V8 在 `FinalizeJobImpl()` 获取主线程锁；LLVM 在 `splitCodeGen()` 结束后合并 object files；xts 在 Phase 5b 串行调用 `install_compiled_function()`——无需锁（单线程串行）
- **Interner 线程安全**：Cranelift 的 `FuncEnvironment` 在编译阶段只读（符号表在之前填充完毕）；xts 的 `Interner::resolve(&self)` 只读，Phase 5a 不调用 `intern()`。等价设计

**"工业级"意味着**：
- ✅ 纯计算部分（RegAlloc + Encode）与状态修改（reloc patch + install）完全分离
- ✅ 并行阶段无共享可变状态（每个函数独立编译）
- ✅ 编译结果可跨线程安全传输（`Send` 类型）
- ✅ 保持原有 `define_function()` API 兼容
- ✅ rayon 作为可选 feature，不强制依赖

---

## 全局值编号 / CSE (GVN / Common Subexpression Elimination)

**xts 实现**：`xts/src/midir/_opt/`

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | GVN (hash-based leader table) | `lib/Transforms/Scalar/GVN.cpp` |
| LLVM | EarlyCSE | `lib/Transforms/Scalar/EarlyCSE.cpp` |
| GCC | Value numbering | `gcc/tree-ssa-sccvn.cc` |

**关键对比要点**：
- **Hash consing**：LLVM 使用哈希表记录表达式的规范形式
- **Leader table**：同一值的多个定义中选择"leader"（dominator 树上最早的）
- **Memory dependence**：GVN 需要知道 load 是否可以复用（需要 alias analysis）

**"工业级"意味着**：
- ✅ 基于 dominator 树的值编号（保证替换的合法性）
- ✅ 处理交换律（a+b == b+a）
- ✅ Load 消除需要 alias/memory 分析支持
- ✅ 不错误合并有副作用的表达式

---

## Machine-Level CSE (MachineCSE)

**xts 实现**：`machir/src/transform/machine_cse.rs`

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | DomTree-scoped MachineCSE | `lib/CodeGen/MachineCSE.cpp` |
| LLVM | ScopedHashTable | `llvm/include/llvm/ADT/ScopedHashTable.h` |
| Cranelift | egraph-based CSE | `cranelift/codegen/src/egraph.rs` |

**关键对比要点**：
- **DomTree scoping**：LLVM `MachineCSE` 使用 `ScopedHashTable` 沿 dominator tree DFS 遍历，子树退出时回滚 table entries。xts 使用 `ScopedCseTable`（undo-log 实现），同一模式
- **物理寄存器安全**：LLVM `hasLivePhysRegDefUses()` 检查 CSE 候选的物理寄存器在替换点是否仍然 live（使用 machine-level liveness tracking）。xts 使用 call-clobber 保守近似——检查 def 到 use 路径上是否有 call 指令，有则拒绝 precolored vreg 的 CSE（所有 caller-saved 寄存器在 call 后被 clobber）
- **同块检查**：LLVM 线性扫描 per-block physical register uses；xts 使用预计算 `CallMap` + `partition_point` 二分搜索，O(log k)
- **跨块检查**：LLVM 在 `hasLivePhysRegDefUses` 中检查具体 physical register liveness；xts 使用 bounded BFS（MAX_VISIT=64）检查所有 CFG 路径是否有 call，保守方向
- **Profitability**：LLVM `isProfitableToCSE()` 三层启发（use-overlap / isAsCheapAsAMove / copy-only filter）；xts 完整实现同一三层逻辑
- **Commutative canonicalization**：LLVM 在 CSE key 中对交换律指令排序 USE operands；xts 同一方式

**xts vs LLVM 差异**：
| 维度 | LLVM | xts | 差异影响 |
|------|------|-----|---------|
| Phys reg 检查 | 精确 liveness（per-register） | Call-clobber 近似（all caller-saved） | xts 更保守，可能误拒绝 callee-saved precolored → 实际 ISel 只用 caller-saved（D0-D7），无影响 |
| 同块复杂度 | O(n) linear scan | O(log k) binary search via CallMap | xts 更优 |
| 跨块复杂度 | O(1) liveness query（已有 infra） | O(V+E) bounded BFS | xts 首次查询较贵，但 bounded by 64 |
| Undo mechanism | ScopedHashTable（链表） | HashMap + undo-log Vec | xts 更 cache-friendly |

**"工业级"意味着**：
- ✅ DomTree-scoped elimination（不跨 non-dominating blocks 替换）
- ✅ Physical/precolored register safety（不跨 call clobber 合并）
- ✅ Commutative instruction canonicalization
- ✅ Cross-block profitability heuristic（不盲目扩展 live range）
- ✅ Copy-like instruction rejection（mov/fmov 不 CSE，交给 copy propagation）
- ✅ 回归测试覆盖（6 个 precolored 场景 + 10+ 核心 CSE 场景）

---

## 函数内联 (Inlining)

**xts 实现**：`xts/src/midir/_opt/`

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | Cost-based inliner | `lib/Transforms/IPO/Inliner.cpp`, `lib/Analysis/InlineCost.cpp` |
| V8 Turbofan | Speculative inlining | `src/compiler/js-inlining.cc` |
| GCC | IPA inliner | `gcc/ipa-inline.cc` |

**关键对比要点**：
- **Cost model**：LLVM 计算 inline cost（指令数、分支数）vs inline benefit（call 消除、常量传播机会）
- **递归保护**：必须检测并阻止递归内联
- **代码膨胀控制**：必须有 budget/threshold 防止无限膨胀

**"工业级"意味着**：
- ✅ Cost-based 决策（不是"小于 N 条指令就内联"的简单阈值）
- ✅ 递归检测和保护
- ✅ 代码膨胀 budget 控制
- ✅ 正确处理内联后的 SSA 维护（变量重命名、phi 节点更新）

---

## 逃逸分析 (Escape Analysis)

**xts 实现**：
- HIR 层：`hir/escape_analysis.rs`（1380 行）— 不动点迭代标记 `new.escapes`
- MidIR 层：`midir/_opt/analysis/escape.rs`（1334 行）— Connection Graph

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| Swift SIL | Connection Graph | `lib/SILOptimizer/Analysis/EscapeAnalysis.cpp` |
| Java HotSpot | Connection Graph (Choi99) | `src/hotspot/share/opto/escape.cpp` |
| Go | Simple escape analysis | `src/cmd/compile/internal/escape/` |

**关键对比要点**：
- **Connection Graph**：Swift/Java 使用 Choi et al. 1999 的 Connection Graph 算法
- **不动点迭代**：escape 信息需要 fixpoint 才能收敛
- **消费者**：逃逸分析结果驱动 stack promotion、arc elim、borrow optimization

**"工业级"意味着**：
- ✅ 基于 Connection Graph 或等价的 flow-sensitive 分析
- ✅ 不动点迭代保证收敛
- ✅ 处理函数间逃逸（参数逃逸、返回值逃逸）
- ✅ 有清晰的消费者接口（如 AnalysisManager.get_escape()）

---

## 引用计数管理 (ARC / Reference Counting)

**xts 实现**：Swift-style ARC — retain/release 对插入、StoreStrong

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| Swift | ARC Optimizer | `lib/SILOptimizer/Transforms/ARCOpt.cpp` |
| ObjC Runtime | autorelease pool | `runtime/objc-object.h` |
| Python | Simple RC + cycle collector | `Objects/object.c` |
| Rust | Ownership (compile-time) | borrow checker |

**关键对比要点**：
- **StoreStrong 模式**：Swift 的 `swift_storeStrong` = load old → retain new → store → release old
- **ARC 优化**：Swift SIL 做 retain/release 消除、retain sinking/hoisting
- **环检测**：Python 用 gc module 做 trial deletion；Swift 不做（靠 weak ref 打破环）

**"工业级"意味着**：
- ✅ 字段赋值实现 StoreStrong 模式（retain-before-release，防 UAF）
- ✅ new/literal 来源的对象跳过首次 retain（引用计数初始为 1）
- ✅ 有 ARC 优化 pass（消除冗余 retain/release 对）
- ✅ 明确的环引用策略（弱引用、或环检测器）

---

## 异常处理 (Exception Handling)

**xts 实现**：try/catch/throw — 当前仅支持函数内异常

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | Itanium ABI / SJLJ / WinEH | `lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp` (invoke/landingpad) |
| V8 | Stack unwinding | `src/execution/frames.cc` |
| Java HotSpot | Exception tables | `src/hotspot/share/opto/callnode.cpp` |

**关键对比要点**：
- **Zero-cost exceptions**：LLVM Itanium ABI 使用 landing pad + exception table，正常路径零开销
- **SJLJ**：setjmp/longjmp 方案，简单但每个 try 有 setjmp 开销
- **跨函数传播**：invoke 指令 + unwind 路径是工业标准

**"工业级"意味着**：
- ✅ 支持跨函数异常传播（不仅限于同函数 try/catch）
- ✅ 异常路径上正确执行清理代码（析构、release）
- ✅ 正常路径零或极低开销
- ❌ 当前 xts 状态：仅支持函数内异常，跨函数传播未实现（P1 已知问题）

---
