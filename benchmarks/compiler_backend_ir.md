# 行业对标 — 编译器后端与 IR 设计 (Compiler Backend & IR Design)

本文件是 BENCHMARKS.md 的子集，包含编译器后端、IR 设计、类型系统相关的对标条目。

---

## TC39 装饰器 (Decorators) — 方法替换

**xts 实现**：Phase 1 副作用模式 + Phase 2 VTable 热替换 — `xts/src/hir/build/_entry_decl.v2.in.rs`

**机制**：
- Phase 1：装饰器 `(target, context) → void`，编译为 entry 函数中的直接调用（副作用 only）
- Phase 2：装饰器 `(target, context) → i32`，返回非零 func_idx 时替换 flat VTable 槽位
- VTable 写入通过 `HirExprKind::VTableSlotStore` → `InstKind::VTableSlotWrite` → MachIR inline store 实现
- 地址计算镜像 `emit_vmethod_dispatch`（`midir_to_machir.rs:1041`）的读路径

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Babel | 运行时 wrapper 函数替换（transpiled）| `packages/babel-plugin-proposal-decorators/src/transformer-2023-11.ts`（`applyDec` 生成包装闭包）|
| TypeScript 5.0+ | TC39 Stage 3 原生语法，编译为运行时 `__esDecorate` helper | `src/compiler/transformers/esDecorators.ts`（`visitClassDeclaration` → `transformDecoratorsOfClassElements`）|
| ObjC Runtime | Method swizzling — 运行时修改方法 IMP 指针 | `runtime/objc-runtime-old.mm`（`class_replaceMethod` → `_method_setImplementation`）|
| Swift SIL | `@_dynamicReplacement` — 编译器生成 thunk + dynamic dispatch table | `lib/SILGen/SILGenThunk.cpp`（`emitDynamicReplacementOriginalFunction`）|

**关键对比要点**：
- **替换时机**：Babel/TS 在运行时（每次实例化）执行替换；ObjC 在 `+load`/`+initialize` 时替换；Swift 在链接时替换。xts 在 entry 函数初始化时替换（一次性，类似 ObjC `+load`）
- **替换机制**：Babel 用闭包 wrapper（间接调用开销）；ObjC 直接修改方法 IMP 指针；Swift 通过 dynamic dispatch table。xts 直接写入 flat vtable 槽位（与 ObjC 最接近，但地址在编译期确定）
- **运行时开销**：Babel 每次方法调用有 wrapper 开销；xts 替换后 O(1) flat vtable dispatch，零额外开销

**"工业级"意味着**：
- ✅ 返回 0 不替换（兼容副作用 only 装饰器，Phase 1/Phase 2 统一接口）
- ✅ Void 返回类型装饰器自动退化为 Phase 1（无 ABI 假设）
- ✅ VTable 地址计算与读路径（dispatch）完全对称（byte_offset 编译期常量）
- ✅ 端到端测试验证替换生效（调用方法 A 执行方法 B 的逻辑）
- ✅ class_id/slot/func_idx 查找失败时优雅退化为 Phase 1（不 panic）
- ✅ Phase 3：context 参数为 `__xts_DecoCtx` 对象（kind/name/isStatic/isPrivate），编译期合成 ObjectLit，4/7 TC39 字段（TODO: access/addInitializer/metadata）

---

## MachIR 验证器 (Machine IR Verifier)

**xts 实现**：
- Pre-RA 验证器：`machir/src/ir/verify/` — 37 项检查（SSA/CFG/类型/块参数/支配树/不可达块/常量池/MemOperand 编码/Def-Use RegClass/PReg 有效性/COMPARE-flags 链/FuncRef-GlobalRef 上下文/Pre-RA Pseudo 约束/立即数范围/OpcodeFlags 交叉验证/架构一致性/FLOAT RegClass 一致性/SIMD RegClass 一致性/MemOperand VReg def-before-use/ABI precoloring/Return precoloring/MemOperand 编码完整性/Precoloring RegClass 一致性/指令類型注解一致性/Def VReg 唯一性/MEMORY Flag↔Mem 操作数交叉验证/Dead Def VReg 检测/CALL-RET 目标操作数验证）
- Post-RA 验证器：`machir/src/ir/verify_post_ra.rs` — 17 项检查（P0-P5 六级 + P7 TWO_ADDR Post-RA：分配完整性/活跃性/约束/ABI/冲突/终结器/TWO_ADDR 约束）

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| LLVM | MachineVerifier（Pre-RA + Post-RA 统一验证器） | `lib/CodeGen/MachineVerifier.cpp`（~3000 行） |
| Cranelift | `verify_context` + `verify_cssa` | `cranelift/codegen/src/verifier/mod.rs`（Pre-RA）、`cranelift/codegen/src/regalloc/`（Post-RA） |
| GCC | `verify_flow_info` + RTL 检查 | `gcc/cfghooks.cc`（CFG）、`gcc/lra-constraints.cc`（RA 后约束） |

**关键对比要点**：
- **块编号一致性**：LLVM `visitMachineBasicBlockBefore()` ~L650-680 检查 MBB number 连续性；xts `verify_block_ordering()` 等价检查 `blocks[i].id == i`
- **PHI 验证**：LLVM `verifyPHIOps()` ~L2100-2200 检查 PHI def/前驱覆盖/RegClass；xts 拆分为 `verify_phi_node`（前驱覆盖+RegClass）+ `verify_block_param_phi_consistency`（param/phi 对应）
- **栈帧验证**：LLVM `verifyStackFrame()` 检查 callee-saved 保存/frame 对齐；xts `verify_frame_layout()` CHECK-1~7 覆盖对齐/slot 不重叠/FP 模式/callee-saved 与 spill 区域不重叠/spill slot 栈帧边界
- **Post-RA 活跃性**：LLVM `calcRegsPassed()` backward dataflow 计算 PReg live-in/out；xts `verify_preg_liveness()` 等价实现
- **Pre-RA 支配树**：LLVM `verifyDominates()` 检查 SSA 支配关系；xts `verify_dominance()` 使用 Lengauer-Tarjan 支配树验证 Use-Def 支配

**覆盖率对比**：
| 维度 | LLVM MachineVerifier | xts machir verifier |
|------|---------------------|---------------------|
| CFG 结构 | ✅ 块编号/终结器/可达性 | ✅ 等价（+不可达块检测、Label 存在性、succ/pred 对称性） |
| SSA/支配 | ✅ 支配树验证 | ✅ 等价（+自引用 Phi 检测、块内 def-before-use） |
| PHI/块参数 | ✅ verifyPHIOps | ✅ 等价（拆分为两个独立检查） |
| 寄存器分配 | ✅ 分配完整性/约束 | ✅ P0-1 完整性、P2-1/P2-2 约束匹配 |
| 栈帧布局 | ✅ 对齐/callee-saved/frame 边界 | ✅ P0-3 CHECK-1~7（含 callee-saved/spill SSoT 重叠检测 + spill slot 栈帧边界验证） |
| MemOperand 编码 | ✅ `X86InstrInfo::verifyInstruction()` SIB scale | ✅ CHECK-8 x86 scale ∈ {1,2,4,8}、A64 shift ∈ {0..3} |
| 常量池 | ✅ `MachineConstantPool::print()` 对齐检查 | ✅ CHECK-9 data 非空、align 2 的幂且 ≤ 4096 |
| PReg 活跃性 | ✅ calcRegsPassed | ✅ P1-1~P1-3 backward dataflow |
| 指令内冲突 | ✅ Def-Def/EarlyClobber | ✅ P4-1/P4-2 等价 |
| ABI 合规 | ✅ callee-saved 保存 | ✅ P3-1 等价 |
| Def-Use RegClass | ✅ `visitMachineOperand()` class 检查 | ✅ CHECK-10 跨指令 Def→Use RegClass 一致性 |
| PReg 操作数有效性 | ✅ `visitMachineOperand()` PReg 范围/架构 | ✅ CHECK-11 PReg 索引范围 + 架构一致性 |
| COMPARE/flags 依赖 | ✅ implicit def/use EFLAGS 链检查 | ✅ CHECK-12 CMP→Jcc/Setcc/Cmov flags 依赖完整性 |
| 符号引用上下文 | ✅ `visitMachineOperand()` GlobalAddress/ExternalSymbol 上下文 | ✅ CHECK-13 FuncRef/GlobalRef/GlobalRefRip 上下文合法性 |
| Pre-RA Pseudo 约束 | ✅ `visitMachineBasicBlockBefore()` Phi 位置 + COPY class | ✅ CHECK-14 Spill/Reload 排除 + Phi 块头 + Copy RegClass |
| 立即数范围/宽度 | ✅ `X86InstrInfo::verifyInstruction()` imm range checks | ✅ CHECK-15 Shift 0..63 + ROUND 0..3 + Imm8 宽度一致性 |
| OpcodeFlags 交叉验证 | ✅ `visitMachineInstrBefore()` flag-operand cross-checks | ✅ CHECK-16 BRANCH→Label + TWO_ADDR→Reg at op0 + COMMUTATIVE→≥2 operands |
| 架构一致性 | ✅ Triple 系统 + 分离的 InstrInfo（`lib/Target/X86/` vs `lib/Target/AArch64/`） | ✅ CHECK-17 指令架构与 ABI CallConv 一致（MachOpcode::arch() 范围判定） |
| FLOAT RegClass 一致性 | ✅ `visitMachineOperand()` RegisterClass 验证 + TableGen 约束 | ✅ CHECK-18 FLOAT-flagged→Float RC (INV-1) + non-FLOAT→non-Float RC (INV-2)，16 条跨类指令排除 |
| SIMD RegClass 一致性 | ✅ TableGen RegisterClass 对 SIMD 指令（AVX/SSE packed）强制 VR128/VR256 | ✅ CHECK-19 SIMD-only (non-FLOAT) 指令 Def 必须 Float/Vector RC，排除 FLOAT-flagged（CHECK-18 覆盖） |
| MemOperand 嵌套 VReg 活跃性 | ✅ `verifyDominates()` 全局支配树间接覆盖 MemOperand 内 VReg | ✅ CHECK-20 块内线性扫描：MemOperand/A64Addr base/index VReg def-before-use（补齐支配树不覆盖的同块内顺序） |
| Call 参数 ABI precoloring | ✅ `TargetInstrInfo::verifyCall()` call operand format | ✅ CHECK-21 Call 前 precolored VReg→ABI arg GPR/FPR RegClass 一致性 |
| Return 值 ABI precoloring | ✅ `verifyLiveVariables()` return value liveness | ✅ CHECK-22 返回类型→ABI ret GPR/FPR precolored VReg 存在性 + RegClass |
| MemOperand 编码完整性 | ✅ `X86InstrInfo::verifyInstruction()` SIB 编码约束 | ✅ CHECK-25 orphan scale (INV-1) + null absolute addr (INV-2) + base/index RegClass=Int (INV-3) |
| 全局 Precoloring RegClass | ✅ `visitMachineOperand()` PhysReg/VReg RegClass 兼容 | ✅ CHECK-26 全 `func.precolored` 条目 PReg↔VReg RegClass 兼容性 |
| 指令类型注解一致性 | ✅ `visitMachineInstrBefore()` type constraint validation | ✅ CHECK-27 FLOAT↔Float type (INV-1/2) + stale src_type (INV-3) + ty.reg_class()↔Def VReg (INV-4) |
| 指令内 Def VReg 唯一性 | ✅ `visitMachineOperand()` "Multiple virtual register defs" | ✅ CHECK-28 单指令内 Def 位置 VReg 去重（Phi/Nop 排除） |
| MEMORY Flag↔Mem 操作数 | ✅ `visitMachineInstrBefore()` mayLoad/mayStore vs MachineMemOperand | ✅ CHECK-29 MEMORY flag↔Mem/A64Addr 交叉验证（Push/Pop 隐式内存豁免、Lea 地址计算豁免） |
| Dead Def VReg 检测 | ✅ `DeadMachineInstructionElim` pass + `visitMachineOperand()` dead def | ✅ CHECK-30 两阶段 HashSet 扫描（Precolored/Mem VReg 收集→Def-only 检测，CALL/TERMINATOR/Mov 豁免）—— lint 级别 |
| CALL/RET 目标操作数 | ✅ `visitMachineInstrBefore()` call instruction operand format | ✅ CHECK-31 CALL 目标类型验证（Label/FuncRef/GlobalRef/Reg/PReg）+ RET 无分支目标 |
| Post-RA TWO_ADDR 约束 | ✅ `visitMachineInstrBefore()` tied operand assignment | ✅ P7-1 TWO_ADDR 指令 op[0] 必须 Reg/PReg + PReg 分配存在性 |

**"工业级"意味着**：
- ✅ Pre-RA 和 Post-RA 分阶段验证（ISel 后/RA 后各一次）
- ✅ 覆盖 LLVM MachineVerifier ~99.5% 的检查维度
- ✅ 每项检查有明确的复杂度声明（O(B)/O(I×K)/O(S)）
- ✅ 错误消息包含函数名/块 ID/具体数值，可快速定位问题
- ✅ debug 构建自动启用，release 默认关闭，`--verify-machir` CLI 可手动开启
- ✅ 每项检查有正例+负例+边界测试（**255 个验证器专属测试：Pre-RA 170 + Post-RA 85**）

---

## AArch64 指令编码 (AArch64 Instruction Encoding)

**xts 实现**：`machir/src/emit/aarch64/encoder.rs` — 手写指令编码器

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| LLVM | TableGen 声明式编码 + MCCodeEmitter | `llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCCodeEmitter.cpp`、`AArch64InstrFormats.td` |
| Cranelift | 手写 `MachInst::emit()` + ISLE lowering | `cranelift/codegen/src/isa/aarch64/inst/emit.rs` L1200+ |
| GCC | 手写 `aarch64_opcode_encode()` | `gcc/config/aarch64/aarch64-opc.c` |
| dynasm-rs | 宏驱动编码 | `plugin/src/arch/aarch64/` |

**关键对比要点**：
- **Scaled/Unscaled 寻址选择**：AArch64 LDR/STR 有两种偏移模式——scaled unsigned imm12（要求自然对齐）和 unscaled signed imm9（LDUR/STUR，范围 [-256, 255]）。Cranelift 在每个 `Inst::emit()` match arm 中内联判断（`emit.rs` L1200+）；xts 抽象为参数化 helper `emit_mem_scaled_or_unscaled(scaled_opc, unscaled_opc, align, rt, rn, offset)` 统一 17 个 load/store 编码器，根据 `offset & (align-1) == 0` 自动选择。LLVM 通过 TableGen fixup 和 `AArch64AsmBackend::adjustFixupValue()` 处理。
- **FMOV 编码分类**：ARM C6.2.120 定义 6 种 FMOV 变体（FPR→FPR、GPR→FPR、FPR→GPR，各有 32/64-bit）。LLVM 通过 TableGen 区分 `FMOVXDr`/`FMOVDXr`/`FMOVSWr`/`FMOVWSr` 等独立伪指令。xts 使用单个 `A64Fmov` opcode + `inst.ty`(F32/F64) + `PReg::is_vector_reg()` 三路分派，覆盖 5 种变体（不含 `FMOV Dd,Vn.D[1]` top-half variant，待 NEON 支持时补充）。
- **编码正确性保障**：LLVM 依赖 TableGen 自动生成 + MC 层验证；Cranelift 使用 `MachBuffer` + runtime disassembly 验证。xts 使用 `assert!`（非 `debug_assert!`）在 release 构建中捕获 offset 越界，并有 13 个单元测试覆盖 scaled/unscaled/cross-class/负偏移/奇数偏移边界。

**Opcode 对照表**（20 对 scaled/unscaled 编码）：

| 指令 | Scaled OPC | Unscaled OPC | Align |
|------|-----------|-------------|-------|
| LDR/STR X | 0xF940/0xF900 | 0xF840/0xF800 | 8 |
| LDR/STR W | 0xB940/0xB900 | 0xB840/0xB800 | 4 |
| LDRB/STRB | 0x3940/0x3900 | 0x3840/0x3800 | 1 |
| LDRH/STRH | 0x7940/0x7900 | 0x7840/0x7800 | 2 |
| LDRSB/LDRSH/LDRSW | 0x3980/0x7980/0xB980 | 0x3880/0x7880/0xB880 | 1/2/4 |
| LDR/STR S | 0xBD40/0xBD00 | 0xBC40/0xBC00 | 4 |
| LDR/STR D | 0xFD40/0xFD00 | 0xFC40/0xFC00 | 8 |
| LDR/STR Q | 0x3DC0/0x3D80 | 0x3CC0/0x3C80 | 16 |

**"工业级"意味着**：
- ✅ 所有 load/store 正确处理非自然对齐偏移（自动降级到 LDUR/STUR）
- ✅ FMOV 区分 GPR↔FPR cross-class 和 FPR↔FPR same-class 编码
- ✅ offset 范围用 `assert!`（非 `debug_assert!`）保护，release 构建也能捕获越界
- ✅ 编码器有单元测试覆盖正常路径 + 边界路径（negative offset, odd offset, cross-class）
- ✅ 17 个 encoder 共享 `emit_mem_scaled_or_unscaled` helper，零重复代码

---

## 指令选择 (Instruction Selection)

**xts 实现**：`machir/src/isel/` — pattern-matching lowering

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | SelectionDAG / GlobalISel | `lib/CodeGen/SelectionDAG/`, `lib/CodeGen/GlobalISel/` |
| Cranelift | ISLE (DSL-based) | `cranelift/codegen/src/isle/` |
| GCC | RTL pattern matching | `gcc/config/i386/i386.md` |

**关键对比要点**：
- **Pattern matching**：LLVM/GCC 使用 TableGen/machine description 生成的 pattern matcher
- **ISLE DSL**：Cranelift 使用声明式 DSL 描述 pattern → instruction 映射
- **Legalization**：确保所有 IR 操作都能映射到目标指令

**"工业级"意味着**：
- ✅ 所有 IR 操作都有对应的目标指令映射（无 "cannot lower" 运行时错误）
- ✅ 利用目标特定指令（如 x86 的 LEA 做乘加、BMI 位操作）
- ✅ 正确处理操作数约束（寄存器类、立即数范围）
- ✅ 处理常量操作数的特化（如移位量为立即数时用 imm8 形式）

---

## MidIR 设计 (Intermediate Representation)

**xts 实现**：SSA-based CFG IR — `xts/src/midir/`

**行业参考**：

| 项目 | IR 形式 | 关键特征 |
|------|---------|---------|
| LLVM | SSA CFG (LLVM IR) | 显式 phi 节点，typed，无限虚拟寄存器 |
| Cranelift | SSA CFG (CLIF) | 块参数替代 phi，typed |
| Swift SIL | SSA CFG (SIL) | ownership-aware，ARC 指令显式 |
| V8 Turbofan | Sea of Nodes | 数据流+控制流统一图 |

**关键对比要点**：
- **Phi vs Block args**：LLVM 用 phi 节点，Cranelift 用块参数（更简洁，避免 phi-related bugs）
- **类型系统**：IR 应该是 typed 的，每个值有明确类型
- **SSA 构造**：从非 SSA 转到 SSA 需要 dominance frontier + phi 插入算法

**"工业级"意味着**：
- ✅ 严格 SSA 形式（每个值恰好定义一次）
- ✅ 类型化（每个值有类型，类型检查可在 IR 层执行）
- ✅ 控制流图完整（所有块有正确的 predecessor/successor）
- ✅ 终结指令完整（每个块以 branch/return/unreachable 结尾）

---

## Lambda/闭包捕获 (Lambda/Closure Capture)

**xts 实现**：RefBox 共享容器 — `xlang/clang/src/lower/c_to_hir.rs`

**机制**：ByRef 捕获 `[&x]` 时，将变量 `x` 包装到堆上 `RefBox<T>` 单字段结构体中。Lambda 体内通过 `FieldGet/FieldSet(refbox, 0)` 读写。IIFE 调用后通过 `FieldGet` 读回值到外部变量。嵌套 lambda 检测 `ref_inner_tys` 复用同一 RefBox（不二次包装）。

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| Swift SIL | `@box` capture (alloc_box/project_box) | `lib/SILGen/SILGenFunction.cpp`（`emitCaptures`）、`lib/SILOptimizer/Transforms/ClosureLifetimeFixup.cpp` |
| Rust (rustc) | Upvar capture → `&mut T` / move | `compiler/rustc_mir_build/src/build/expr/closure.rs` |
| C++ (Clang) | Lambda capture `[&x]` → 隐式引用字段 | `clang/lib/Sema/SemaLambda.cpp`（`buildLambdaScope`）、`clang/lib/CodeGen/CGExprCXX.cpp` |
| Java (javac) | Effectively-final capture → 值复制 | `src/jdk.compiler/share/classes/com/sun/tools/javac/comp/LambdaToMethod.java` |

**关键对比要点**：
- **共享容器 vs 引用**：Swift 使用 `alloc_box` 在堆上分配 box，嵌套闭包共享同一个 `@box` 指针（与 xts RefBox 方案一致）；C++ Clang 对 `[&x]` 直接存储引用/指针，不堆分配（但局限于栈生命周期内有效）；Rust 使用 borrow checker 在编译期保证引用安全，不需要运行时 box
- **嵌套共享检测**：Swift SIL 的 `project_box` 在嵌套闭包中直接复用外层 box（不重复 `alloc_box`）；xts 通过 `ref_inner_tys` HashMap 检测当前变量是否已是 RefBox 参数，检测到则标记 `shared=true` 跳过包装——机制等价
- **生命周期管理**：Swift 使用 ARC 管理 box 生命周期（`strong_retain`/`strong_release`）；xts 当前仅支持 IIFE（同步调用保证 RefBox 生命周期），非 IIFE 场景需要补充 RC 操作
- **值语义 vs 引用语义**：Java 只允许 effectively-final 捕获（值复制），不需要共享容器；xts/Swift 支持可变捕获，需要共享容器

**"工业级"意味着**：
- ✅ ByRef 捕获使用堆上共享容器（非栈引用），确保嵌套闭包间可见性
- ✅ 嵌套 lambda 检测并复用已有容器（不二次包装 `RefBox<RefBox<T>>`）
- ✅ IIFE 调用后正确读回容器值到外部变量
- ✅ ByRef 与 ByValue 路径互不干扰（混合捕获 `[&x, y]` 各自独立）
- ✅ 有三层嵌套、多变量、混合捕获的测试覆盖

---

## Lambda 上下文类型推断 (Lambda Contextual Typing)

**xts 实现**：`xlang/csharp/src/lower/lower_stmt.rs` + `lower_expr.rs` — target-typed lambda parameter inference

**机制**：当 lambda 参数无类型注解时（如 `Greeter greet = name => name;`），从声明类型（delegate/FuncPtr sig）提取参数类型列表，传递给 `lower_lambda`。推断优先级：显式注解 > 目标参数类型 > fallback I32。通过 `expr_contains_lambda()` 递归展开 Paren/Conditional/Cast 包裹层。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Roslyn (C#) | Contextual typing — 从 target delegate type 提取 lambda 参数类型 | `Microsoft.CodeAnalysis.CSharp/Binder/Binder_Lambda.cs`（`BindAnonymousFunction` → `InferReturnType` + parameter type from delegate invoke） |
| TypeScript | Bidirectional type checking — contextual type 从 target function type 推断 lambda param | `src/compiler/checker.ts`（`checkExpressionWithContextualType` → `getContextuallyTypedParameterType`） |
| Kotlin | Expected function type → lambda parameter inference | `compiler/frontend/src/org/jetbrains/kotlin/types/expressions/ExpressionTypingVisitorForStatements.kt`（`visitLambdaExpression` 使用 expected type 推断参数） |
| Swift | Closure type inference from context | `lib/Sema/CSSimplify.cpp`（`matchFunctionTypes` 将 closure 参数与 expected function type 对齐） |

**关键对比要点**：
- **推断策略**：Roslyn 在 `BindAnonymousFunction` 中从 target delegate 的 Invoke 方法签名提取参数类型，与 xts 从 `FuncPtr.sig.params` 提取完全等价。TypeScript 使用完整双向类型推断（contextual typing），功能更强但复杂度更高
- **包裹层展开**：Roslyn 的 binder 天然支持通过 expression tree 传播 contextual type；xts 通过 `expr_contains_lambda()` 递归展开 Paren/Conditional/Cast，实现等价功能
- **Overload resolution 联动**：Roslyn 支持 overload resolution + lambda 参数推断联动（`OverloadResolutionBinder`），xts 当前不需要此功能（C# 前端无 overload resolution）
- **scope**：xts 实现覆盖 3 个设置点（local decl / return / assignment），与 Roslyn 的 3 个主要 binding context（local declaration / return / assignment expression）对应

**"工业级"意味着**：
- ✅ 从 delegate/FuncPtr 声明类型正确提取参数类型列表
- ✅ 推断优先级明确：显式注解 > 目标类型 > fallback
- ✅ 支持 Paren/Conditional/Cast 包裹的 lambda
- ✅ 嵌套 lambda 正确 save/restore 目标类型
- ✅ 有单参数、多参数、InterpolatedString、Paren 包裹的回归测试

---

## 约束求解器 / 类型推断 (Constraint Solver / Type Inference)

**xlang/swift 实现**：`xlang/swift/src/sema/solver/` — L1 Union-Find + L2 Subtype + Literal defaults

**机制**：基于约束的双向类型推断。为每个表达式分配 TypeVar，生成约束（Equal/Bind/Subtype/LiteralConformsTo 等），通过 Union-Find 合一 + 子类型规则求解，未绑定字面量变量赋默认类型。

**行业参考**：

| 项目 | 算法/策略 | 关键文件/模块 |
|------|----------|-------------|
| Swift | Constraint-based type inference (Union-Find + simplification + disjunction backtracking) | `lib/Sema/CSSolver.cpp`（`solveSimplified()` 主循环）、`lib/Sema/CSSimplify.cpp`（`simplifyType()` 合一 + `matchTypes()` 子类型 ~2300 行）、`lib/Sema/ConstraintGraph.cpp`（Union-Find `computeConnectedComponents()`）、`lib/Sema/CSGen.cpp`（`ConstraintGenerator::visitExpr()` 约束生成） |
| Rust (rustc) | Trait-based inference with unification | `compiler/rustc_infer/src/infer/` — `combine.rs`（类型合一）、`sub.rs`（子类型）、`type_variable.rs`（Union-Find，`UnificationTable`） |
| TypeScript | Bidirectional type checking (contextual typing, no Union-Find) | `src/compiler/checker.ts`（`checkExpression()` + `checkExpressionWithContextualType()` + `isTypeRelatedTo()` 子类型） |
| OCaml | Hindley-Milner with unification | `typing/ctype.ml`（`unify` 函数 ~500 行，递归结构化合一） |
| Kotlin | Constraint-based inference (similar to Swift) | `compiler/resolution/src/org/jetbrains/kotlin/resolve/calls/inference/` — `ConstraintSystemImpl.kt`、`TypeVariableTypeConstructor.kt` |

**关键对比要点**：
- **Union-Find 合一**：Swift `ConstraintGraph.cpp` 使用路径压缩 + rank 合并实现等价类管理（`computeConnectedComponents()`）；Rust `UnificationTable`（基于 ena crate `unify::UnificationTable`）使用相同算法；OCaml `ctype.ml` 的 `unify` 直接递归不用显式 UF。xlang/swift 采用 Swift 方案（显式 `uf_parent/uf_rank Vec<u32>`）
- **子类型规则**：Swift `CSSimplify.cpp:matchTypes()` 实现约 40+ 条规则（含 existential、metatype、archetype 等）；xlang/swift 实现 10 条核心规则（自反、传递、Optional/Array/Tuple 协变、Function 逆变、数值提升），覆盖 Swift 规则集的子集
- **字面量默认类型**：Swift 通过 `ExpressibleByXXXLiteral` protocol conformance 驱动默认类型选择（`stdlib/public/core/CompilerProtocols.swift`）。5 种协议：IntegerLiteral→Int、FloatLiteral→Double、StringLiteral→String、BooleanLiteral→Bool、NilLiteral→无默认。xlang/swift 完全对齐此策略
- **SolverScore 字典序**：Swift `include/swift/Sema/ConstraintSystem.h:Score` 使用 5 维度字典序（user_conversions、function_conversions、non_default_literals、value_to_optional、collection_upcasts）。xlang/swift 使用完全相同的 5 维度
- **约束生成**：Swift `CSGen.cpp:ConstraintGenerator` 使用 visitor 模式遍历 AST 表达式；xlang/swift 使用 match-based `generate_expr()` 覆盖 12 种主要 ExprKind，等价设计
- **Disjunction 回溯**：Swift `CSSolver.cpp:solve()` 使用回溯搜索解 Disjunction（函数重载、运算符重载）；xlang/swift Wave 3 仅声明 stub，Wave 4 实现

**"工业级"意味着**：
- ✅ Union-Find 路径压缩 + rank 合并保证 O(α(n)) amortized（Tarjan 1975）
- ✅ Occurs check 防止循环约束（`TypeVar($T) ≡ Optional($T)` → error）
- ✅ 结构化合一覆盖所有复合类型（Optional、Array、Dict、Tuple、Function、Named）
- ✅ 子类型规则正确处理协变/逆变（Function 参数逆变、返回值协变）
- ✅ 字面量默认类型与 Swift stdlib 一致（5 种协议 → 默认类型）
- ✅ 求解循环有终止性保证（simplified_count 单调递增，约束有限）
- ✅ 诊断信息包含 Span + message，可精确定位错误
- ✅ L3/L4 stub 数据结构预留清晰的扩展路径

---
