# 行业对标 — 运行时、FFI 与多语言支持 (Runtime, FFI & Multi-Language)

本文件是 BENCHMARKS.md 的子集，包含运行时、FFI、多语言互操作相关的对标条目。

---

## Python AOT 编译 — Generator 状态机变换 (Generator State Machine Transformation)

**xts 实现**：`xlang/python/src/lower/py_to_hir.rs` — Nuitka 风格扁平 Switch 调度 + HIR 结构化 IR 适配

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| Nuitka | 扁平 switch(state) + case 内保留 if/while 结构 | `Nuitka/codegen/GeneratorCodes.py:generateGeneratorObjectBody` — 每个 yield 分配独立 case ID |
| Cython | 递归 generator 对象委托（子 generator） | `Cython/Compiler/Nodes.py:GeneratorBodyCodeNode` — `self.__pyx_v_xxx` 变量保存 |
| Rust async | MIR 层 CFG 分解 + SCC 活跃变量分析 + enum variant 字段 | `compiler/rustc_mir_transform/src/coroutine.rs:StateTransform` — `CoroutineLayout` |
| CPython | 字节码 YIELD_VALUE + frame 保存/恢复 | `Python/ceval.c` — `_PyEval_EvalFrameDefault` YIELD_VALUE handler |

**关键对比要点**：
- **调度策略**：Nuitka 使用扁平 `switch(state) { case N: ... }` 结构，每个 yield 分配全局递增 ID；xts 采用相同策略（`emit_gen_stmts` + `yield_id` 递增），用 `Loop{Switch(self.__state)}` 实现，等价于 Nuitka 但适配 HIR 结构化 IR
- **变量保存**：Nuitka 使用 `generator_context` 绑定保存跨 yield 变量；Cython 用 `self.__pyx_v_xxx` 字段；xts 使用 `self.__saved_xxx` 类字段 + `hoisted_map` 查表（`analyze_hoisted_vars` 自动分析）。与 Nuitka/Cython 等价
- **for 循环处理**：Nuitka 将 `for x in range(n)` 脱糖为 while 循环再应用 while-yield 模式；xts `emit_gen_for` 采用相同脱糖策略（init + while-condition + yield + increment）
- **嵌套控制流**：Nuitka case 内保留 if/while 结构，非 yield 迭代通过 re-dispatch 继续；xts 用 `continue outer_loop_label` 回到 Switch 顶部重新 dispatch，实现等价
- **try/except 异常处理**：Nuitka `_generateTryCode` 在每个 resume point 复制 handler 上下文；xts `emit_gen_try` 采用相同 Handler Duplication 策略 — resume case 包裹 `TryCatch { resume_code, handler_clone }`。Handler 无 yield 时直接 clone（Path A，`wrap_cases_with_try_catch`）；handler 有 yield 时独立 case + goto dispatch（Path B，`emit_gen_handler_yield`）
- **try/finally 语义（无 yield in finally）**：finally 通过 `TryFinally` 包裹每个 resume case + current_stmts（精确范围：`stmts_before_try` 分割前缀），确保正常 + 异常出口都执行 finally。优于 Cython `ExceptionSave/Reset` — 无额外运行时 API
- **yield in finally（Phase 4 Exit Reason Tracking）**：Nuitka 风格 `__finally_reason`(I32) + `__saved_exc`(I64) 合成字段。对标：Nuitka `GeneratorCodes.py:_generateTryFinallyCode` exit_reason enum + saved exception；Cython `__pyx_why`(int, 0=normal/1=exception)。实现：`emit_gen_finally_yield` 注入 normal/exception 出口路由 → finally body 独立 case 序列 → dispatch If（reason==EXCEPTION → `Throw { tag:0, payload: Cast(saved_exc, I32) }` re-raise）。与 Nuitka/Cython 等价策略，仅新增 2 个合成字段（`FINALLY_REASON_NORMAL`/`FINALLY_REASON_EXCEPTION` 命名常量），开销最小
- **多 handler 诊断**：多 except handler 产生 `E_UNSUPPORTED_FEATURE` 诊断（与非 generator `lower_except_handlers` 一致），Phase 4 预留完整支持
- **与 Rust coroutine 的区别**：Rust 使用 CFG 分解（MIR 是非结构化 IR）+ unwind edge 映射；xts HIR 是结构化 IR（保留 TryCatch/TryFinally），直接嵌套结构化异常处理，无需 CFG unwind edge
- **与 Cython 的区别**：Cython 用 `__Pyx_ExceptionSave/__Pyx_ExceptionReset` 运行时 API 保存/恢复异常上下文；xts 通过编译期 handler duplication 消除运行时开销
- **与 CPython 的区别**：CPython 帧保存/恢复（`f_lasti`）天然支持异常栈跨 yield；xts 通过 handler clone 在编译期重建等价语义
- **Generator Protocol send/throw/close（Phase 6）**：Nuitka 使用 `resume_value` 参数 + `THROWING` 标记在 `generator_resume` 中区分 normal/send/throw 模式；Cython 用 `__pyx_sent_value` 字段 + `__Pyx_Generator_SendEx()` 统一入口；CPython `gen_send_ex2` 检查 `THROWING` flag 后 resume frame。xts 采用**字段注入+委派调用**模式：send 写 `__sent_value` → 调用 `__next__()`，throw 写 `__throw_tag` → 调用 `__next__()`，与 Nuitka/Cython 编译期策略等价。throw check 在 Loop 内部 Switch 之前（对标 Nuitka dispatch loop 内检查），使 generator 内 try/except 可捕获注入异常
- **Generator close()（Phase 6）**：CPython `gen_close()` = `throw(GeneratorExit)` + swallow GeneratorExit/StopIteration；Nuitka `generator_close` → throw + swallow；Cython `close` → throw + catch。xts 实现 `close() = set __throw_tag=1 + TryCatch{__next__()} + state=-1`，通过 Phase 4 TryFinally 包裹确保 finally 块执行。已知简化：catch 吞掉所有异常（HIR TryCatch 无类型过滤），CPython 只吞掉 GeneratorExit/StopIteration
- **yield from send/throw/close 转发（Phase 7）**：CPython `gen_send_ex2`（`Objects/genobject.c:164-220`）检测 `_PyGen_yf()` 非 NULL → 递归 `gen_send_ex2(subgen, val)` 转发；Nuitka `_Nuitka_YieldFromCore`（`CompiledGeneratorType.c`）在运行时检查 `send_value != NULL` 决定调 `send` vs `__next__`；Cython `__Pyx_Generator_SendEx`（`Coroutine.c`）→ sub-gen 方法转发。xts 采用**编译期条件分派**：delegation case K+1 读 `__throw_tag`/`__has_sent_value`/`__sent_value`，4-way dispatch（close/throw/send/next），等价语义但零运行时方法查找开销。`__has_sent_value` I32 布尔字段区分 `send(0)` vs 无 send（对标 CPython NULL 指针 / Nuitka `send_value != NULL`）。throw 分支防御性清理 `__has_sent_value`（消除跨调用残留）。`has_forwarding` 守卫确保 sub-gen 缺少方法时自动降级 Phase 5 行为
- **yield-as-expression（Phase 6）**：`x = yield 42` → `emit_yield_split` + resume 点从 `__sent_value` 字段读取 send 注入值。AnnAssign 分支用 annotation 类型，Assign 分支用 I32（匹配字段类型）。对标 Cython `__pyx_sent_value` 读取模式

**"工业级"意味着**：
- ✅ 扁平 Switch 调度，与 Nuitka `generateGeneratorObjectBody` 架构一致
- ✅ 全局 yield ID 编号 + Loop{Switch} re-dispatch（支持非 yield 循环迭代）
- ✅ yield in if/elif/else — 每个分支独立 state ID，resume 不重新求值条件
- ✅ yield in while — 自引用 state（case N resume → re-check 条件 → 可能再次 yield state N）
- ✅ yield in for-range — 脱糖为 while 模式（init + condition + yield + increment）
- ✅ yield in try body — Handler Duplication: 每个 resume case 包裹 `TryCatch(handler_clone)`（Nuitka 策略）
- ✅ yield in except handler — 独立 case 序列（无 TryCatch 包裹，已在 handler 上下文外）
- ✅ yield in else body — else 在 try 外执行，直接 emit（无 handler）
- ✅ yield in try + if/while 组合 — 递归组合 TryCatch 包裹 + 控制流 state machine
- ✅ yield in finally — Exit Reason Tracking: `__finally_reason`(I32) + `__saved_exc`(I64) 合成字段，dispatch If re-raise（Nuitka `exit_reason` / Cython `__pyx_why` 等价策略）
- ✅ try-finally wrapping（无 yield in finally）— `TryFinally` 包裹每个 resume case（精确范围，`stmts_before_try` 分割前缀）
- ✅ 多 except handler → `E_UNSUPPORTED_FEATURE` 诊断（与 `lower_except_handlers` 一致）
- ✅ 双独立 try-except 隔离 — `cases_from` 参数限定 `patch_handler_goto` 作用域
- ✅ 嵌套 try-except — handler duplication 递归组合正确
- ✅ 变量 hoisting 自动分析（`analyze_hoisted_vars`: 跨 yield 定义-使用分析，递归进入 if/while/for/try 子 body）
- ✅ 诊断清晰：非 range for → `E_YIELD_IN_UNSUPPORTED_FOR`
- ✅ 所有函数 <200 行（`emit_gen_try` 拆分为 7 个子函数含 `emit_gen_finally_yield`），`FINALLY_REASON_NORMAL`/`FINALLY_REASON_EXCEPTION`/`GEN_SENT_VALUE_FIELD`/`GEN_THROW_TAG_FIELD` 命名常量消除魔法数字
- ✅ 79 个测试覆盖（Phase 1-7）：线性/if/while/for/try-body/except/else/try+while/try+if/finally-basic/finally-exception/finally-multi/try+finally/except+finally/all-three/finally-while/finally-nested/finally-wrapping/嵌套try/双独立try/多handler诊断/边界/错误路径/yield-from-basic/expr/return_value/mixed/nested/try/finally/while/if/empty_sub/non_generator_error/sent_value_field/throw_tag_field/send_method/throw_method/close_method/yield_as_expression/send_body/throw_body/close_body/next_throw_check/in_delegation_field_exists/absent_no_yf/has_sent_value_field_exists/throw_check_conditionalized/send_body_has_sent_value_flag/setup_sets_in_delegation/delegation_has_throw_dispatch/delegation_has_send_dispatch/catch_clears_in_delegation/fallback_no_forwarding。深层结构断言：`has_gen_field_named`(合成字段验证)、`has_finally_dispatch_if`(re-raise dispatch 验证)、负断言(无 yield-in-finally 时不分配字段)、递归 catch block 搜索(delegation 退出路径 `__in_delegation=0` 清理验证)
- ✅ yield from 子生成器委托（Phase 5）— Nuitka 风格编译期 3-case 展开：setup（store subgen to `__yield_from_N` hoisted field）→ delegation loop（TryCatch: `__next__()` + yield delegated value + StopIteration catch）→ resume（goto delegation）。StopIteration payload 传播子 gen `return value`。`assign_yield_from_result` helper 消除重复。11 个测试：basic/expr/return_value/mixed/nested/try/finally/while/if/empty_sub/non_generator_error
- ✅ send(value) 方法（Phase 6）— 字段注入 `__sent_value` + 委派 `__next__()`，对标 Nuitka `resume_value` / Cython `__pyx_sent_value`
- ✅ throw(tag) 方法（Phase 6）— 字段注入 `__throw_tag` + 委派 `__next__()`，throw check 在 Loop 内部 Switch 之前（对标 Nuitka dispatch loop 内 THROWING 检查）
- ✅ close() 方法（Phase 6）— `throw_tag=1 + TryCatch{__next__()} + state=-1`，触发 Phase 4 TryFinally 执行 finally 块（对标 CPython `gen_close` = `throw(GeneratorExit)` + swallow）
- ✅ yield-as-expression（Phase 6）— `x = yield 42` → emit_yield_split + resume 读 `__sent_value`（对标 Cython `__pyx_sent_value` 读取模式）
- ✅ Bug fix: `count_yields_recursive` + `collect_defs_uses_recursive` 补齐 `Assign+Yield` 分支（Phase 6）
- ✅ 10 个 Phase 6 测试：sent_value_field/throw_tag_field/send_method/throw_method/close_method/yield_as_expression/send_body/throw_body/close_body/next_throw_check
- ✅ 所有函数 <150 行：`emit_delegation_dispatch`（148 行）+ `emit_deleg_throw_dispatch`（70 行）+ `emit_deleg_send_or_next`（71 行）+ `gen_read_and_reset_field`（30 行）+ `gen_reset_field`（17 行）
- ✅ yield from send/throw/close 转发（Phase 7）— PEP 380 完整实现：delegation case K+1 条件分派 `__throw_tag`/`__has_sent_value`/`__sent_value`，4-way dispatch（close→`subgen.close()` + swallow / throw→`subgen.throw(tag)` + TryCatch yield / send→`subgen.send(val)` + TryCatch yield / next→`subgen.__next__()` Phase 5 原行为）。`__in_delegation` I32 字段控制 throw check 跳过。`__has_sent_value` 布尔字段消除 `send(0)` 哨兵歧义（对标 CPython NULL 指针 / Nuitka `send_value != NULL`）。`CLOSE_THROW_TAG` 命名常量。throw 分支防御性清理 `__has_sent_value`。3 函数拆分：`emit_delegation_dispatch`（148 行）+ `emit_deleg_throw_dispatch`（70 行）+ `emit_deleg_send_or_next`（71 行）+ 2 个共享 helper `gen_read_and_reset_field`/`gen_reset_field`。对标 CPython `gen_send_ex2` → `_PyGen_yf()` → recursive send（`Objects/genobject.c:164-220`）；Nuitka `_Nuitka_YieldFromCore(generator, yf, send_value)`（`CompiledGeneratorType.c`）；Cython `__Pyx_Generator_SendEx` → `sub-gen method forwarding`（`Coroutine.c`）。`has_forwarding` 守卫：sub-gen 缺少 send/throw/close 方法时自动降级 Phase 5 行为
- ✅ 10 个 Phase 7 测试：in_delegation_field_exists/absent_no_yf/has_sent_value_field_exists/throw_check_conditionalized/send_body_has_sent_value_flag/setup_sets_in_delegation/delegation_has_throw_dispatch/delegation_has_send_dispatch/catch_clears_in_delegation + `has_forwarding` 降级路径（fallback 到 Phase 5 简单 TryCatch）
- ❌ 不支持 generator 表达式 `(x for x in lst)`

## Python AOT 编译 — 类继承 + C3 MRO 多重继承 (PY-0048 Class Inheritance + C3 MRO)

**xts 实现**：`xlang/python/src/lower/py_to_hir.rs` — C3 线性化 + 字段/方法/构造函数继承 + `super()` 降级；`xlang/python/src/lower/lower_expr.rs` — MRO 链方法分派 + 属性继承 + 非主基类警告

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| CPython | `mro_implementation()` — C3 linearization, `tp_base` 单链 + `tp_bases` 元组, runtime `__mro__` | `Objects/typeobject.c:2379` |
| Mypyc | `ClassIR.base` — 仅单继承 + trait mixin, 多继承 trait 编译为 `GlueMethods` | `mypyc/ir/class_ir.py:45`, `mypyc/codegen/emitclass.py:generate_trait_glue` |
| Nuitka | 编译期 C3 解析（复用 CPython MRO），运行时 `__mro__` 属性可用 | `Nuitka/nodes/ClassNodes.py:ExpressionSelectMetaclass` |
| Cython | extension type 单继承 + Python class 多继承（委托 CPython `type.__mro__`） | `Cython/Compiler/Nodes.py:CClassDefNode` |
| GraalPy (Truffle) | C3 MRO 在 Truffle AST 层，JIT 内联缓存加速 dispatch | `graal/graalpy/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/type/TypeNodes.java` |

**关键对比要点**：
- **MRO 算法**：CPython/Nuitka/GraalPy 使用 C3 linearization（PEP 2363）。Mypyc 不支持真正的多重继承（仅 trait mixin）。Cython extension type 仅单继承。xlang 实现完整 C3 linearization（`compute_c3_mro`），编译期计算，与 CPython `mro_implementation()` 算法一致
- **HIR 约束**：xlang HIR `base: Option<TypeIdx>` 仅存储主父类（单继承链），xts 后端 15+ 文件依赖此结构。C3 MRO 在前端完成 linearization，`mro_map: HashMap<u32, Vec<TypeIdx>>` 存储完整 MRO，方法分派沿 MRO 查找，但 HIR 只看到单继承链。这与 Mypyc `ClassIR.base` 单父类约束等价
- **字段继承**：CPython 使用 `__dict__` 动态属性，无布局约束。Mypyc C extension type 使用固定 `__slot__` 布局，父类字段是派生类布局前缀（与 C++ vtable 策略一致）。xlang 采用相同策略：MRO 顺序合并字段（去重），父类字段在派生类中保持相同 offset，确保 `Derived*` 可安全转换为 `Base*`
- **方法分派**：CPython 运行时 `__mro__` 顺序查找（`type_getattro` → `mro_invoke`）。Mypyc 编译期解析到具体 C 函数（无 MRO dispatch）。xlang 编译期 MRO 链查找 `{ClassName}_{method}`（`lower_method_call`），首个匹配直接编译为 `Direct` call，零运行时开销
- **super() 语义**：CPython `super()` 创建 `super` 描述器对象，运行时 MRO 查找（`super_getattro`）。Mypyc 不完全支持 `super()`（trait 方法需 glue）。xlang `super()` 编译期降级为 `LocalGet(0)`（self）+ 类型标记为 `Named(parent_tidx)`，后续方法调用从 MRO[1] 开始查找。零运行时对象创建，与 CPython 语义等价
- **构造函数继承**：CPython `type_call` → MRO 查找 `__init__`。xlang 在 `collect_class_methods` 末尾沿 `base_type_map` 链复制 `ctor_map` 条目，编译期完成
- **非主基类限制**：Mypyc 对非 trait 多继承直接拒绝编译。xlang 更优：允许多继承，编译期警告非主基类方法的字段索引不安全（`E_UNSUPPORTED_FEATURE` warning），但不阻止编译。纯方法（无字段访问）的非主基类方法调用完全正确

**"工业级"意味着**：
- ✅ 完整 C3 linearization 算法（PEP 2363），矛盾层级 → `E_MRO_CONFLICT` 诊断
- ✅ 单继承字段/方法/构造函数完整继承
- ✅ 多级继承链（A → B → C）字段布局前缀兼容
- ✅ 方法覆盖（override）正确性
- ✅ `super().__init__()` 编译期降级（零运行时开销）
- ✅ 多重继承字段合并（MRO 顺序，去重）
- ✅ 菱形继承（diamond）字段不重复
- ✅ 编译期 MRO 链方法分派（沿 `mro_map` 查找，首个匹配 Direct call）
- ✅ 非主基类方法字段安全警告（`E_UNSUPPORTED_FEATURE`）
- ✅ @property getter 继承链查找
- ✅ 构造函数继承（无 `__init__` 时沿继承链查找）
- ✅ 8 个测试：单继承字段、方法继承、三级链、方法覆盖、super()、构造函数继承、多重继承、菱形继承
- ❌ `super()` 仅支持无参形式（`super(Derived, self)` 不支持）
- ❌ 不支持 `__mro__` 运行时属性
- ❌ 不支持 metaclass
- ❌ 非主基类方法的字段访问可能索引不匹配（AOT 限制，编译期 warning，与 Mypyc 拒绝编译策略不同但等效安全）

## Python AOT 编译 — async/await 同步降级 (PY-0049 Async/Await Synchronous Lowering)

**xts 实现**：`xlang/python/src/lower/lower_expr.rs:342` — `await expr` → `expr` 直接求值（1 行核心）；`xlang/python/src/sema/expr.rs:250-258` — await-outside-async 上下文验证；`xlang/python/src/sema/decl.rs:273-300` — async 上下文 save/restore

| 编译器 | async/await 策略 | 参考 |
|--------|-----------------|------|
| CPython | 完整协程协议：`compiler_async_comprehension_generator()` 生成 SETUP_FINALLY/GET_AITER/GET_ANEXT 字节码，依赖 asyncio 事件循环 | `Python/compile.c:3256` `compiler_async_for()` |
| MicroPython | 语法支持但简化执行：`compile_async_def_helper()` 标记函数为协程但无完整事件循环，协程同步执行 | `py/compile.c:2798` `compile_async_def()` |
| Nuitka | 编译期展开为 CPython C API 调用：`generateAsyncgenObjectBody()` 生成协程状态机，委托运行时调度 | `nuitka/codegen/AsyncgenCodes.py:27` |
| Mypyc | async def 透传 CPython 协程（不编译 async for），标记为 coroutine 由 CPython 运行时调度 | `mypyc/irbuild/for_helpers.py:44` |
| Cython | 展开为 `__await__` 协议调用：`AwaitExprNode` 生成 `tp_as_async.am_await` C 调用 | `Cython/Compiler/ExprNodes.py:10421` |
| **本方案** | **同步降级**：`async def` → `is_async: false`（不触发 xts Promise lowering pass），`await expr` → `expr`（零运行时开销） | `lower_expr.rs:342` |

**选择理由**：xlang/python 无事件循环（无 asyncio/trio/uvloop），xts 后端 async lowering pass 是 Promise-first 设计（依赖 `xts-runtime` 的 `promise_new_capability`/`promise_resolve` 等）。设置 `is_async: true` 会触发 Promise 包装→返回类型变为 i32 Promise 句柄→Python 调用者无法使用。同步降级是唯一不破坏编译管线的方案，对标 MicroPython 无事件循环策略。

**实现清单**：
- ✅ `await expr` 同步降级（`lower_expr.rs:342`，1 行核心：`ExprKind::Await(inner) => self.lower_expr(inner)`）
- ✅ `async def` 保持 `is_async: false` 不触发 xts async lowering pass
- ✅ `async for` 按同步 for 执行（lowering 层 `StmtKind::For { .. }` 已忽略 `is_async`）
- ✅ `async with` 按同步 with 执行（lowering 层 `StmtKind::With { items, body, .. }` 已忽略 `is_async`）
- ✅ Sema 层 `in_async_function` 上下文追踪 + `await` 合法性验证
- ✅ async generator 拒绝（已有 `E_ASYNC_GENERATOR` 错误，`sema/decl.rs:252-258`）
- ✅ 8 个测试：无 await async def、await 同步求值、返回值传递、类方法 async、await-outside-async 报错、嵌套 await、async for 同步、async with 同步
- ❌ 无 `asyncio` 模块（无事件循环基础设施）
- ❌ `async for` 无 `__aiter__`/`__anext__` 协议（按同步迭代器处理）
- ❌ `async with` 无 `__aenter__`/`__aexit__` 协议（按同步上下文管理器处理）
- ❌ `super(Derived, self)` 有参形式不支持

## Python AOT 编译 — except...as e 异常变量绑定 + 内置异常类型 (PY-0050 Exception Variable Binding)

**机制**：`except <Type> as <name>:` 将捕获的异常值绑定到局部变量。后端 `hir_to_midir.rs:1015-1021` 在 catch block 入口自动执行 `ExcLoad → I64ToI32 → Ptr → local_set(catch_local_idx)`。前端通过 `alloc_catch_local(handler.name)` 注册以 handler `as name` 命名的局部变量，使 handler body 中的变量引用通过 `resolve_local(name)` 正确解析。

| 编译器 | except...as e 实现 | 参考 |
|--------|-------------------|------|
| CPython | `compiler_try_except()` — SETUP_EXCEPT + DUP_TOP + exception type check + STORE_NAME，handler scope 结束时 DELETE_NAME 清理 | `Python/compile.c:3128` |
| MicroPython | `compile_try_except()` — 简化版，单 handler，变量绑定到栈顶异常值 | `py/compile.c:2604` |
| Mypyc | `transform_try_except()` — IR builder 为每个 handler 生成 BasicBlock + isinstance 类型检查分支，catch 变量类型为 `object_rprimitive` | `mypyc/irbuild/statement.py:180` |
| Nuitka | `ExceptionCodes.py` — 展开为 `PyErr_Fetch(&type, &value, &tb)` + `PyObject_IsInstance` 类型分派 | `nuitka/codegen/ExceptionCodes.py:35` |
| **本方案** | `alloc_catch_local(handler.name)` + 后端 `local_set(catch_local_idx, exc_ptr)` 自动填充 — 单 handler，无类型分派 | `lower_stmt.rs:2705` |

**选择理由**：xlang/python 无异常类继承体系（Exception/ValueError 等注册为 sema 占位符），后端 TryCatch 不支持多 handler 类型分派（tag-based dispatch 预留但未实现）。变量绑定机制复用后端已有的 `catch_local_idx` 自动填充，零额外代码。对标 MicroPython 简化策略（单 handler + 变量绑定，无类型分派）。

**实现清单**：
- ✅ `except <Type> as e:` 变量绑定（`alloc_catch_local(handler.name)` + 后端自动填充）
- ✅ Generator 路径 catch_local 使用 handler name（修复 `py_to_hir.rs:4301` 从 `"__exc"` 改为 `alloc_catch_local(handlers[0].name)`）
- ✅ 14 个 Python 内置异常类型注册（`lookup.rs` — Exception/ValueError/TypeError/KeyError 等）
- ✅ `exc_type` 表达式在 sema 正确解析（不再报 undeclared name）
- ✅ 5 个 E2E 测试：basic try/except、no exception、except...as e、try/except/finally、try/finally
- ⚠️ `exc_type` 不做类型分派（所有 handler 捕获所有异常，已知限制）
- ⚠️ 异常类型注册为 `ty_error` 占位符（后续需替换为真实类型）
- ❌ 多 handler 类型分派（`except ValueError:` vs `except TypeError:` 需 tag dispatch，预留 Phase 5）
- ❌ handler scope 结束时清理绑定变量（CPython DELETE_NAME 语义）

---

## Python AOT 编译 — 异构 Tuple 类型 (PY-0065 Heterogeneous Tuple Type)

**机制**：`tuple[int, str, float]` 异构元素的 tuple 编译为合成 class（`__py_tuple_i32_string_f64`），字段 `_0: T0, _1: T1, ...`。tuple 字面量通过 `HirExprKind::ObjectLit` 构造，常量下标 `t[0]`/`t[-1]` 通过 `HirExprKind::FieldGet` 访问。同构 tuple（所有元素同类型）保持 `HirTy::Array` 路径不变。

| 编译器 | 异构 tuple 实现 | 参考 |
|--------|---------------|------|
| CPython | tuple 是泛型容器，`PyObject*` 数组，运行时类型检查 | `Objects/tupleobject.c` |
| Mypyc | tuple 编译为 C struct，每字段有静态类型，`emit_tuple_get()` 按偏移量读取 | `mypyc/codegen/emit.py:emit_tuple_get()`, `mypyc/ir/rtypes.py:RTuple` |
| Nuitka | tuple 保留为 Python tuple（运行时语义），不做静态类型分解 | `nuitka/nodes/TupleNodes.py` |
| TypeScript | tuple type `[number, string]` 编译期每个位置有独立类型，常量索引推导精确类型 | `src/compiler/checker.ts:getTypeOfElementAccessExpression()` |
| C# 前端（xlang/csharp） | `ensure_tuple_type()` 合成 class（`__cs_tuple_Item1_Item2`），ObjectLit + FieldGet | `xlang/csharp/src/lower/lower_expr.rs:4449-4515` |
| **本方案** | 复用 C# `ensure_tuple_type` 策略，合成 class + ObjectLit + FieldGet，编译期常量索引 | `py_to_hir.rs:607-678`, `lower_expr.rs:8480-8556` |

**关键对比要点**：
- **存储结构**：Mypyc `RTuple` 用 C struct（每字段有编译期已知偏移量）；本方案用合成 `HirTypeDef::Class`（字段 `_0/_1/_2` 有确定偏移量），编译期效果等价——都是固定布局 + 字段偏移量访问
- **索引方式**：Mypyc `emit_tuple_get()` 按编译期常量索引生成偏移量读取；TypeScript checker 对常量索引推导精确元素类型；本方案在 `lower_hetero_tuple_subscript` 中解析常量索引→FieldGet。三者都只支持编译期常量索引
- **运行时索引**：Mypyc/TypeScript/本方案都不支持运行时变量索引异构 tuple（类型无法确定），报编译期错误
- **同构回退**：同构 tuple 保持 `HirTy::Array` 路径（支持 `len()`、`for x in t`、运行时索引），与 Mypyc 策略一致（同构 tuple 用 `list` 表示）
- **为什么不用 `HirTy::Tuple`**：xts MidIR 层硬拒绝 Tuple 类型（`types.rs:47-49`），合成 class 走 `HirTy::Named(TypeIdx)` → 已有 ObjectLit/FieldGet/MidIR/MachIR 路径，零后端修改

**"工业级"意味着**：
- ✅ 异构 tuple 字面量正确合成 class + ObjectLit（字段布局、offset、alignment 正确）
- ✅ 编译期常量索引（正数 / 负数）→ FieldGet，类型精确
- ✅ 越界常量索引 → 编译期 `E_INDEX_OUT_OF_RANGE` 错误
- ✅ 运行时变量索引 → 编译期 `E_UNSUPPORTED_FEATURE` 错误（类型无法确定）
- ✅ 同构 tuple 向后兼容（保持 Array 路径，支持 `len`/迭代/运行时索引）
- ✅ 类型缓存（`tuple_type_cache`）避免重复合成 class
- ✅ 带类型注解的 `tuple[T1, T2]` 正确映射（`map_type_spec` Tuple 分支）

---

## FFI 代码生成器 (FFI Code Generator / Glue Layer)

**xts 实现**：`c-lib/ffi/gen_ffi_stubs.mjs` — 从 `signatures.json` 生成 C++ FFI 胶水层

**行业参考**：

| 项目 | 工具 | 关键文件/模块 | 说明 |
|------|------|-------------|------|
| wasm-bindgen | `wasm-bindgen-cli` | `crates/cli-support/src/wit/mod.rs`, `crates/backend/src/codegen.rs` | 从 Rust 签名生成 JS/Wasm 胶水代码。签名作为唯一真源，生成 JS shim + Wasm adapter |
| Chromium | `json_schema_compiler` | `tools/json_schema_compiler/cc_generator.py`, `tools/json_schema_compiler/model.py` | 从 JSON schema（IDL 定义）生成 C++ binding 代码。单遍扫描 + 模板生成 |
| Node.js | `gen-binding.py` / `tools/gen_v8_binding.py` | `tools/generate_binding.py` | 从 IDL 定义生成 V8 C++ binding |
| pybind11 | 编译期宏展开 | `include/pybind11/pybind11.h:def()` | C++ 模板元编程自动生成 Python↔C++ 胶水，编译期自动推导签名 |
| JNI | `javah` / `javac -h` | JDK `com.sun.tools.javac` | 从 Java 类定义生成 C/C++ JNI 头文件 |

**关键对比要点**：
- **签名真源**：wasm-bindgen 从 Rust `#[wasm_bindgen]` 宏提取签名；Chromium 从 JSON schema 定义；Node.js 从 WebIDL。本方案从 `signatures.json`（由 `xts-export-tool` 从 Rust `#[xts_export]` 生成），是同一范式
- **符号匹配策略**：wasm-bindgen 通过 `DescribeImport` trait 精确匹配；Chromium 通过 schema name 映射；本方案使用候选符号名列表（PascalCase/camelCase/lowercase 变体）+ ffi_stub 文件扫描双层策略
- **宏展开符号**：C++ 宏展开的符号（如 `MAP_I32_NEW(i32, pool)` → `xts_rt__runtime_core__map_new_i32_i32`）无法通过源码 grep 精确匹配。本方案使用模块级启发式：如果 `ffi_stub_<mod>.cpp` 不含 `FFI_NOT_IMPL()` 调用，则标记该模块所有符号为已实现。wasm-bindgen 不存在此问题（Rust 宏在 `cargo build` 时展开后由 `syn` 解析）
- **胶水类型**：别名转发（符号名不同但签名兼容）、适配转发（签名不同需参数转换）、桩实现（完全缺失）。wasm-bindgen 只有一种胶水类型（JS shim）；Chromium 区分 `CCGenerator` 和 `HGenerator`
- **安全保护**：脚本扫描 stub 文件是否已有手写实现（通过 `FFI_NOT_IMPL_MARKER` 检测），已实现的文件不会被覆盖。wasm-bindgen 无此问题（始终全量生成）

**"工业级"意味着**：
- ✅ 签名驱动：从 `signatures.json` 单一真源生成，不手写符号名
- ✅ 保护已有实现：检测 `FFI_NOT_IMPL()` 标记，已手写实现的 stub 文件不被覆盖
- ✅ 宏展开覆盖：通过模块级 `fullyImplementedMods` 启发式覆盖宏生成的符号
- ✅ 幂等性：连续多次运行结果一致
- ✅ 对齐报告：输出按模块分组的详细报告（exact/alias/stub 计数 + 缺失符号清单）
- ✅ 标准化函数：`normalizeModName()` 统一模块名映射，`FFI_NOT_IMPL_MARKER` 统一检测标记

---

## 编译器驱动 / 前端抽象 (Compiler Driver / Frontend Abstraction)

**xts 实现**：
- CompilerDriver trait：`xlang/bridge/src/driver.rs`（180 行）— 语言无关的编译驱动接口
- TypeScriptDriver：`xlang/typescript/src/driver.rs`（273 行）— TypeScript 前端实现
- 共享编译管线：`xlang/typescript/src/compile_pipeline.rs`（153 行）— SSoT 单文件管线
- 已有前端抽象：`xlang/bridge/src/unified_compiler.rs`（LanguageFrontend trait — `.x` 段编译）

**行业参考**：

| 项目 | 抽象层 | 关键文件 |
|------|--------|---------|
| Clang/LLVM | `CompilerInstance` — 封装完整前端管线（预处理器 + 语义分析 + CodeGen） | `clang/lib/Frontend/CompilerInstance.cpp`，`clang/include/clang/Frontend/CompilerInstance.h` |
| Roslyn | `CSharpCompilation` — 不可变编译对象，支持增量和语义模型 | `src/Compilers/CSharp/Portable/CSharpCompilation.cs` |
| GraalVM Truffle | `TruffleLanguage.parse(ParsingRequest)` — 返回 `CallTarget` | `truffle/src/com.oracle.truffle.api/src/com/oracle/truffle/api/TruffleLanguage.java` |
| Cranelift | `Context::compile()` — 单一编译入口，IR → 机器码 | `cranelift/codegen/src/context.rs` |
| rustc | `Compiler` — 查询驱动的编译器会话 | `compiler/rustc_interface/src/interface.rs`（`run_compiler()`） |

**关键对比要点**：
- **有状态 vs 无状态**：Clang `CompilerInstance` 持有 Preprocessor/Sema/CodeGen 等有状态子组件；Roslyn `CSharpCompilation` 是不可变对象。xts `TypeScriptDriver` 是零大小类型（ZST），所有状态通过参数传递 — 符合 Rust 惯用法，避免可变状态管理复杂性
- **多语言扩展**：GraalVM `TruffleLanguage` 是所有 Truffle 语言的基类（JS/Python/Ruby 各自实现 `parse()`）；xts `CompilerDriver` 是 Rust trait，TypeScript/C#/Python 各自实现 — 同一设计模式
- **管线入口**：Cranelift `Context::compile()` 提供单一编译入口；xts `compile_ts_pipeline()` 同样是 SSoT 入口，jit.rs 和 driver.rs 都调用它
- **dump/诊断**：Clang 通过 `CompilerInstance::getDiagnostics()` 访问诊断；xts 通过 `CompileDriverError.diagnostics` 字段传递结构化诊断

**可扩展元数据（`Box<dyn Any>` 模式）**：
- xts `CompileDriverOutput.extra: Option<Box<dyn Any + Send>>` — 语言前端注入路径特定元数据，调用方 `extra_ref::<T>()`/`take_extra::<T>()` 安全 downcast
- LLVM `CompilerInstance` — 通过类型化 getter（`getPreprocessor()`/`getSema()`）暴露前端信息，每新增一种数据需加新 getter
- HTTP 框架 `tower::Extensions`（`tower/tower/src/util/mod.rs`）— `TypeMap<dyn Any>` 在中间件间传递任意元数据，同一模式
- GraalVM `TruffleLanguage.getScope()`（`TruffleLanguage.java:getScope()`）— 返回 `Object`，调用方按需 cast
- xts 选择 `Box<dyn Any + Send>`（单一 extra 字段）而非 `TypeMap`（tower 模式）：编译驱动每次仅有一种前端产出，不需要多键 map，单字段更简洁且 `take_extra` 可零拷贝转移所有权

**"工业级"意味着**：
- ✅ trait 接口覆盖完整编译生命周期（单文件 + 多模块/项目 + dump 中间产物）
- ✅ 错误传播保留结构化诊断（Diagnostics + SourceMap），不降级为纯字符串
- ✅ 编译管线有 SSoT（共享管线模块），不在多个消费方重复
- ✅ 支持多语言扩展（每个语言前端实现 CompilerDriver trait）
- ✅ 无状态设计（ZST），无全局可变状态，线程安全
- ✅ 可扩展 metadata（`Box<dyn Any + Send>`）— downcast 失败安全（放回原处不丢失数据），7 个单元测试覆盖

---

## Java 方法重载解析 (Java Method Overload Resolution — JV-0038)

**xlang/java 实现**：`xlang/java/src/lower/java_to_hir.rs` — `resolve_overload<T>` + `try_resolve_method_overload` + `OverloadCandidate` 候选表

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| javac (OpenJDK) | JLS §15.12.2 三阶段 (strict/loose/varargs) + mostSpecific | `openjdk/src/jdk.compiler/share/classes/com/sun/tools/javac/comp/Resolve.java:mostSpecific()` (~1500 行) |
| javac (OpenJDK) | 子签名兼容检查 | `openjdk/src/jdk.compiler/share/classes/com/sun/tools/javac/code/Types.java:isSubSignature()` |
| Eclipse ECJ | 完整 JLS 三阶段 | `org.eclipse.jdt.internal.compiler.lookup/Scope.java:findMethod()` |
| xlang/csharp | 无显式重载解析 | `xlang/csharp/src/lower/cs_to_hir.rs` — `func_map` last-write-wins |

**关键对比要点**：
- **Name mangling**：javac 在 bytecode 层使用 method descriptor（`(II)V`）区分重载；xlang/java 使用 `build_mangled_name("{base}__{mangle_ty(p1)}_{mangle_ty(p2)}")` 在 func_map 层区分，复用已有 `mangle_ty()` 基础设施
- **候选收集**：javac `Resolve.java` 遍历类层次收集所有候选；xlang/java 在 `register_member` 阶段填充 `overload_candidates: HashMap<String, Vec<OverloadCandidate>>`，O(1) 查找
- **匹配算法**：javac Phase 1 使用 strict invocation applicability（JLS §5.3）；xlang/java 使用 3 级 score（0=exact, 1=widening, 2=subtype），widening 规则完整覆盖 JLS §5.1.2 的 17 个组合
- **Most-specific 消歧**：javac `Resolve.java:mostSpecific()` 使用成对比较 + erasure 回退；xlang/java `resolve_overload` 使用同样的成对比较（JLS §15.12.2.5），无 erasure（当前无泛型重载交叉场景）
- **构造函数重载**：javac 统一处理；xlang/java 通过 `CtorOverloadCandidate` + `HasParamTys` trait 泛型化 `resolve_overload<T>` 复用方法和构造函数解析逻辑
- **向后兼容**：base_name 仍注册到 func_map（第一个重载），vtable/interface/runtime import 路径不受影响

**Phase 1 范围限制（已知差异，后续扩展）**：
- 不支持 autoboxing（JLS Phase 2: `int` ↔ `Integer`）
- 不支持 varargs（JLS Phase 3: `int...`）
- 不支持泛型方法 + 重载的交叉场景（同名同参数数但不同泛型约束）
- 不支持返回类型协变影响的 bridge methods

**"工业级"意味着**：
- ✅ 同名不同参数数量的重载正确分发（`add(int)` vs `add(int,int)`）
- ✅ 同名不同参数类型的重载正确分发（`process(int)` vs `process(long)`）
- ✅ widening 隐式转换正确匹配（`int` arg → `long` param, JLS §5.1.2 全部 17 种）
- ✅ Most-specific 规则：`f(int)` vs `f(long)` 传入 `int` 时选择 `f(int)`（JLS §15.12.2.5）
- ✅ 子类型匹配：`Dog extends Animal` → `feed(Animal)` 接受 `Dog` 参数
- ✅ 构造函数重载：`new Point()` vs `new Point(int,int)` 正确分发
- ✅ 歧义检测：`f(int,long)` vs `f(long,int)` 传入 `(int,int)` 时发出 `E_AMBIGUOUS_OVERLOAD`
- ✅ 无匹配时优雅降级（fallback 到 base_name，不 panic）
- ✅ 向后兼容：单方法（无重载）场景行为不变
- ✅ 11 个专用测试覆盖（happy path + 边界 + 负面测试）

---

## W3C DSL 验证进度监控 (Verification Progress Monitoring)

**xhtml 实现**：`scripts/w3c-verification-progress.mjs` — DSL 规则 × 4 层验证覆盖矩阵追踪

**行业参考**：

| 项目 | 工具/机制 | 关键文件/模块 |
|------|---------|-------------|
| Servo | WPT expectations + wptrunner | `tests/wpt/meta/*.ini`, `python/servo/testing_commands.py` |
| Firefox | mach test-info | `tools/mach_commands.py`, `testing/mozbase/` |
| Chromium | test_expectations.txt + blink 测试仪表板 | `third_party/blink/web_tests/TestExpectations` |
| WebKit | run-webkit-tests + expectations | `Tools/Scripts/run-webkit-tests`, `LayoutTests/platform/*/TestExpectations` |

**关键对比要点**：
- **覆盖追踪粒度**：Servo/Firefox/Chromium 按测试文件追踪 PASS/FAIL expectations；xhtml 按 DSL 规则（55 条）× 4 层（Codegen/L1/L2/L3）追踪，粒度更细
- **多层验证**：行业项目只有单层端到端测试（WPT）；xhtml 设计了三层验证（L1 规则向量 / L2 交叉组合 / L3 端到端），与 Codegen 状态交叉
- **规范可追溯**：Servo 的 `.ini` expectations 按测试文件组织，不直接关联规范条目；xhtml 每条规则带 `@ref css-xxx §N.M` 直接追溯到 W3C 规范原文
- **自动扫描**：Servo 使用 Python wptrunner 自动收集结果；xhtml 使用 Node.js 脚本扫描 spec.md + vectors.json + codegen + test data，零外部依赖
- **报告格式**：Servo 生成日志和 JSON；xhtml 生成结构化 JSON + 可读 Markdown 进度报告（含进度条）

**xhtml 独特设计决策**：
- **DSL→Codegen 追踪**：行业项目不从 DSL 自动生成规范代码，因此不需要追踪 DSL→Rust 的 codegen 完成度。xhtml 的 W3C DSL 工作流（spec.md → w3c-dsl-to-rust.mjs → Rust 代码）需要此追踪
- **模糊匹配 + 诊断**：L3 测试的 `spec_ref` 格式不统一（"CSS 2.1 §8.1" vs "CSS3 Flexbox"），使用关键词模糊匹配 + unmatched 诊断输出，平衡工程务实性与可检测性
- **按 spec 聚合**：同一 spec（如 css-flexbox-1）可能有多个 spec.md 文件，L3 计数按 spec 名称聚合后统一分配

**"工业级"意味着**：
- ✅ 扫描所有 `.v2.spec.md` 文件并正确提取 `@rule` 定义（当前 16 文件 78 规则，覆盖 10 个 W3C 模块）
- ✅ 4 层覆盖独立检测：Codegen（pub fn 匹配）、L1（vectors.json 存在性+向量数）、L2（plan_cross_spec.json 引用）、L3（端到端测试 spec_ref 匹配）
- ✅ 容错多种 JSON 格式（数组/对象/嵌套结构）
- ✅ 未匹配 spec_ref 的诊断输出（帮助识别覆盖盲区）
- ✅ 同 spec 多文件的 L3 计数正确聚合
- ✅ 零外部依赖（纯 Node.js fs/path）
- ✅ 输出结构化 JSON + 可读 Markdown 报告
- ✅ 配置常量集中（阈值、路径、后缀均为顶部常量）

---

## CSS 布局计划编译 (CSS Layout Plan Compilation)

**xhtml 实现**：`xhtml/src/layout/plan/build_v0.rs` — v2 DSL 规则驱动 flags，Rust 派生 steps/needs_intrinsic

**当前规模**（css-sizing-4 补充后）：166 条 DSL 规则，150 flags (bits 0-150)，[u128; 2] bitmask（256-bit），38 个 spec 文件，745 个测试向量，覆盖 22 个 W3C 规范模块（Display, Position, Sizing, Sizing-4, Flexbox, Contain-2, Contain-3, Text, Overflow-3, Overflow-4, Grid, Table, Multicol, Inline, Writing-Modes, Break, Float, Align, Box, Transforms, Filter-Effects, UI）

**行业参考**：

| 项目 | 架构模式 | 关键文件/模块 |
|------|---------|-------------|
| Cranelift | DSL（ISLE）管声明式 pattern-match，命令式 pipeline 由宿主语言手写 | `cranelift/codegen/src/isle/`（ISLE DSL），`cranelift/codegen/src/context.rs`（手写 pipeline 控制） |
| GCC | DSL（`match.pd`）管优化模式，pass ordering / enable-disable 由 C++ 手写 | `gcc/match.pd`（声明式模式），`gcc/passes.cc`（命令式 pass 调度） |
| Servo | Style computed values → 直接 Rust `match` 分支控制布局模式选择 | `components/layout_2020/flow/mod.rs`（display → layout dispatch），`components/style/properties/` |
| WebKit | `StyleResolver` 计算样式后，`RenderStyle` 提供 `isPositioned()`/`isFloating()` 等 helper | `Source/WebCore/rendering/style/RenderStyle.h`（布局决策 helper），`Source/WebCore/layout/` |
| Blink | `ComputedStyle` → `LayoutInputNode` 的属性预计算，布局分支在 `NGBlockNode::Layout()` 中 | `third_party/blink/renderer/core/style/computed_style.h`，`core/layout/ng/ng_block_node.cc` |

**关键对比要点**：
- **DSL 与命令式的分层边界**：Cranelift 用 ISLE DSL 描述 instruction pattern，但 compilation pipeline（pass ordering、feature gate）由 `context.rs` 手写。GCC 用 `match.pd` DSL 描述优化 rewrite rules，但 pass scheduling 由 `passes.cc` 手写。xhtml 用 v2 DSL（`spec.md → w3c-dsl-to-rust.mjs → rules_v2.rs`）管理声明式 flag rules，但 step 派生（flags → steps 的确定性函数）用 Rust 手写——遵循相同的分层原则
- **flags 作为中间表示**：Servo/WebKit/Blink 在 style computation 后直接用 helper 方法（`isPositioned()`、`isFloating()`）或 `match display` 分支进入布局路径。xhtml 引入 `LayoutRunPlanFlags`（u128 bitmask）作为中间层，将 W3C 规范条件预编译为 flags，再从 flags 派生 steps——增加了一层抽象但实现了规范可追溯（每个 flag 带 `@ref css-xxx §N.M`）
- **bool 预计算 slot**：DSL 不支持 `Option<T>` 和数值比较，通过 `_slot_to_ir_mapping()` 将复杂 IR 字段预计算为 `bool`（如 `z_index.is_some()` → `ir_has_z_index`、`template_columns_count > 0` → `ir_grid_has_explicit_columns`），DSL 层只需 `@when slot is true/false`。类似 WebKit `RenderStyle` 的 `hasAutoZIndex()` helper 封装复杂性
- **DSL 语义边界的务实选择**：当派生逻辑依赖非 CSS 属性（如 `LayoutMode` 是父容器环境属性而非元素自身 CSS），或需要跨 flag 引用（`ESTABLISHES_FC OR CREATES_BFC`），回退手写而非强行扩展 DSL。与 Cranelift 的 ISLE 只管 pattern-match 不管 pipeline control 的设计一致

**"工业级"意味着**：
- ✅ flags 由 v2 DSL 规则统一管理（166 条规则，SSoT），steps 作为明确标注的派生量
- ✅ 语义等价证明：每个 v0→v2 迁移有精确的 flag-to-step 映射表
- ✅ 全部 step 派生为 O(1) 位操作，无堆分配
- ✅ [u128; 2] bitmask（256-bit）支持最多 256 个 flags，x86-64 上编译为 4 条 64 位指令
- ✅ 测试覆盖全部 5 个 step 的正例 + 反例 + 端到端集成
- ✅ IR 直接读取处有 NOTE 注释标记风险（flags 与 IR 双源的明确文档化）
- ✅ DSL 与手写代码的分层边界有文档说明
- ✅ 跨 flag 复合引用有 TODO 标记（flags_v2.tsv），待 DSL 扩展后可自动化

---

## CSS 绘制规则上下文 Hot/Cold 分层 (Paint Rule Context Hot/Cold Split)

**xhtml 实现**：`xhtml/build.rs` 自动生成 → `paint_rule_context_v2.rs` — 两层结构体（hot inline + cold Option<Box<>>）

**当前规模**：255 个 ir_* 字段（143 bool + 112 u8），58 个 hot（L1 规则访问），197 个 cold（L2 查询访问）。54 条 L1 规则，450 条 L2 查询。

**行业参考**：

| 项目 | 架构模式 | 关键文件/模块 |
|------|---------|-------------|
| WebKit | `StyleRareNonInheritedData` — COW 引用计数分离稀有属性，高频属性内联在 `RenderStyle` 中 | `Source/WebCore/rendering/style/StyleRareNonInheritedData.h`，`Source/WebCore/rendering/style/RenderStyle.h` |
| Blink | `ComputedStyleBase` hot fields + `DataRef<RareData>` — 按需堆分配稀有数据组 | `third_party/blink/renderer/core/style/computed_style_base.h`，`third_party/blink/renderer/core/style/style_rare_non_inherited_data.h` |
| Servo | `ComputedValues` + `Arc<T>` lazy groups — 按属性组分 Arc 共享 | `components/style/properties/properties.mako.rs`，`components/style/values/computed/` |

**关键对比要点**：
- **分层策略**：WebKit 手动分组（常用 vs 稀有），Blink 手动标记 rare/non-rare 字段，Servo 按 CSS 属性组划分。xhtml 使用构建时自动分类——扫描 L1 规则的 `@when` 条件提取 hot fields，其余为 cold。优势：新增 L1 规则引用 cold 字段时自动晋升为 hot，无人工维护
- **堆分配模式**：WebKit 使用 COW 引用计数（`RefCounted<StyleRareNonInheritedData>`）允许多元素共享稀有数据；Blink 使用 `DataRef<>` 类似 COW；Servo 使用 `Arc<T>` 共享。xhtml 使用 `Option<Box<>>` 独占所有权——因为 paint 阶段每个元素的 context 是独立的（无共享需求），Box 比 Arc/COW 更轻量（无原子操作）
- **默认值回退**：Blink `DataRef<>` 在未修改时指向全局 initial style；Servo 使用 `Arc::new(Default::default())`。xhtml 使用 `static DEFAULT_COLD: PaintRuleContextCold` 静态默认值引用——零分配、零原子操作
- **L2 查询改写**：build.rs 使用 `_rewrite_cold_field_access()` 字符串替换将 L2 查询中的 `ctx.ir_xxx` → `ctx.cold().ir_xxx`。longest-first 排序防止前缀误替换。与 Blink 的 `ComputedStyle::RareInheritedUsageTrackingEnabled()` 访问器模式类似

**"工业级"意味着**：
- ✅ Hot/cold 分类在构建时自动完成（扫描 L1 规则 @when 条件），无手动维护
- ✅ 稀疏元素（95%）零堆分配：cold=None，cold() 返回 static DEFAULT_COLD
- ✅ L1 规则（热路径）直接访问 hot fields，零间接寻址
- ✅ L2 查询通过 `cold()` 单次指针解引用访问，分支预测器高命中率
- ✅ 内存节省：264B → ~74B/sparse element（72% reduction for 5000 mixed elements）
- ✅ test helpers 支持 hot/cold 分路（apply_bool_input/apply_u8_input）
- ✅ 916 个 lib tests 全部通过

---

## CSS 布局规则上下文 Hot/Cold 分层 (Layout Rule Context Hot/Cold Split)

**xhtml 实现**：`xhtml/build.rs` 自动生成 → `rule_context_v2.rs` — 两层结构体（hot inline + cold Option<Box<>>）

**当前规模**：168 个 ir_* 字段（47 个 hot、121 个 cold），含 bool/FormulaId/49 种枚举类型。

**行业参考**：

| 项目 | 架构模式 | 关键文件/模块 |
|------|---------|-------------|
| WebKit | `StyleRareNonInheritedData` — COW 引用计数分离稀有属性 | `Source/WebCore/rendering/style/StyleRareNonInheritedData.h` |
| Blink | `ComputedStyleBase` hot fields + `DataRef<RareData>` — 按需堆分配 | `third_party/blink/renderer/core/style/computed_style_base.h` |
| Servo | `ComputedValues` + `Arc<T>` lazy groups — 按属性组分 Arc 共享 | `components/style/properties/properties.mako.rs` |

**关键对比要点**：
- **多类型 const 默认值**：Paint 只有 bool/u8（全零默认），Layout 有 FormulaId（const AUTO = FormulaId(1)）和 49 种 `#[repr(u8)]` 枚举（variant 0 = #[default]）。通过 `_type_const_default()` 映射表生成 `static DEFAULT_COLD` 的 const-compatible 初始化表达式
- **from_ir() 双路构造**：`from_ir(ir: &LayoutInputIR)` 表明完整布局计算，cold 始终分配（Box::new(RuleContextCold {...})）；`new()`/`default()` 创建稀疏 context，cold=None 零堆分配
- **与 Paint 共享基础设施**：复用 `_rewrite_cold_field_access()`（longest-first 前缀安全替换），复用 Phase 3.5 L1 @when 条件扫描算法

**"工业级"意味着**：
- ✅ Hot/cold 分类在构建时自动完成（扫描 L1 规则 @when 条件），无手动维护
- ✅ 稀疏元素（95%）零堆分配：cold=None，cold() 返回 static DEFAULT_COLD
- ✅ 49 种枚举类型 + FormulaId 全部正确映射 const 默认值
- ✅ from_ir() 完整布局路径正确分配 cold Box
- ✅ test helpers 支持 hot/cold 分路（apply_bool_input hot→cold fallback）
- ✅ 936 个 lib tests 全部通过（含 9 个新增 hot/cold 专项测试）

---

## GCC `__atomic_*` 原子内建函数 (Atomic Builtins — CL-0042)

**xlang/clang 实现**：`xlang/clang/src/` — 10 个 `__atomic_*` 函数 + 6 个 `__ATOMIC_*` 宏

**行业参考**：

| 项目 | 识别方式 | 类型推断 | Lowering | 关键文件 |
|------|---------|---------|----------|---------|
| Clang | `SemaBuiltinAtomicOverloaded` | 从 `T*` pointee 推断 T | `CGBuiltin.cpp:EmitAtomicExpr` → LLVM `atomicrmw`/`cmpxchg` IR | `clang/lib/CodeGen/CGBuiltin.cpp`, `clang/lib/Sema/SemaChecking.cpp` |
| GCC | `resolve_overloaded_atomic_builtin` | 从 `T*` pointee 推断 T | `expand_builtin_atomic_*` → RTL `atomic_*` 指令 | `gcc/builtins.cc:expand_builtin_atomic_*`, `gcc/c-family/c-common.cc` |
| xlang/clang | `lookup_builtin` match → `BuiltinFunc` enum | `extract_atomic_pointee` 从 `T*` 推断 T | extern C call → Rust `AtomicU{8,16,32,64}` wrapper | `ast/expr.rs`, `sema/expr.rs`, `lower/c_to_hir.rs`, `jit.rs` |

**关键对比要点**：
- **类型宽度分组**：Clang/GCC 支持任意整型宽度（u8/u16/u32/u64/u128），xlang/clang 覆盖 8/16/32/64 四种宽度（37 个 wrapper = 9 ops × 4 widths + fence），与 GCC/Clang 对标准整型的覆盖完全一致（仅缺 u128，c-lib 未使用）
- **Lowering 策略**：Clang → LLVM `atomicrmw` IR → 后端自动选择硬件指令（`lock cmpxchg` 等）；GCC → RTL 原子指令；xlang/clang → extern C call → Rust `AtomicU{8,16,32,64}` 方法。JIT 场景下 extern call 多 ~5ns/call 间接开销，但避免了在 MachIR 层实现原子指令选择的复杂度
- **`__ATOMIC_CONSUME` 处理**：Clang `CGAtomic.cpp:486` 和 GCC `builtins.cc:6069` 均将 Consume 提升为 Acquire（C++17/C23 已弃用 Consume）。xlang/clang `gcc_order_to_rust` 遵循同样约定
- **compare_exchange_n 语义**：GCC/Clang 在 CAS 失败时将 actual 值回写到 `expected_ptr`（`*expected = actual`），xlang/clang 严格遵循此语义
- **thread_fence + Relaxed**：GCC/Clang 将 `__atomic_thread_fence(__ATOMIC_RELAXED)` 视为 no-op（C++ 标准未定义 Relaxed fence 语义）。xlang/clang 同样以 no-op 处理（避免 Rust `atomic::fence(Relaxed)` 的 panic）

**"工业级"意味着**：
- ✅ 覆盖 c-lib 使用的全部 10 个 `__atomic_*` 函数（18 处调用，3 个头文件）
- ✅ 6 个 `__ATOMIC_*` 内存序宏在预处理阶段展开（与 GCC/Clang 行为一致）
- ✅ 从 `T*` 第一参数推断类型 T，确定返回类型和 8/16/32/64 操作宽度
- ✅ 非指针首参报 `E_ATOMIC_NON_PTR (4014)` 诊断错误
- ✅ 所有 `unsafe` 块有 `// SAFETY:` 注释说明不变量
- ✅ `atomic_wrapper_one!` + `define_atomic_wrappers_all!` 两层宏消除 4 宽度 × 9 操作重复（37 wrapper 由 9 行宏调用生成）
- ✅ 31 个测试：21 个 Rust 侧直接调用验证运行时语义（含 8/16/32/64 全覆盖） + 8 个 C 编译 E2E + 2 个 Sema 诊断
- ✅ `gcc_order_to_rust` 对未知 order 值 fallback 为 SeqCst（最安全默认值）

---

## 128 位整数分解 (128-bit Integer Decomposition — CL-0047)

**xlang/clang 实现**：`xlang/clang/src/lower/c_to_hir.rs` — C 前端将 `__uint128_t` 操作在 HIR lowering 阶段分解为 `(lo: u64, hi: u64)` 对，新增 `UMulHi64` MidIR intrinsic 获取 64×64 乘积的高 64 位

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| LLVM | SelectionDAG Type Legalization — `ExpandIntRes_*` 系列函数将 i128 值分裂为 `(Lo, Hi)` i64 对，存入 `ExpandedIntegers` 映射表 | `llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp`（`ExpandIntRes_MUL`、`ExpandIntRes_SHIFT`、`ExpandIntRes_ADDSUB`）、`llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.h`（`ExpandedIntegers: SmallDenseMap<TableId, pair<TableId,TableId>>`） |
| LLVM compiler-rt | 运行时 builtins — Schoolbook 分解（3 次 64×64 乘法） | `compiler-rt/lib/builtins/multi3.c`（`__multi3` 128×128 乘法）、`compiler-rt/lib/builtins/ashlti3.c`/`lshrti3.c`/`ashrti3.c`（移位） |
| GCC | RTL Optabs Expansion — `expand_doubleword_*` 系列函数，`DWunion {hi, lo}` 联合体 | `gcc/optabs.cc`（`expand_doubleword_mult` line ~859、`expand_doubleword_shift` line ~685）、`libgcc/libgcc2.c`（`__multi3` 等运行时 builtins） |
| Cranelift | ISLE 规则直接展开 — I128 是一等 IR 类型，后端通过 ISLE DSL 规则分解为指令对，无运行时库依赖 | `cranelift/codegen/src/isa/x64/lower.isle`（`iadd128`→`add_paired`+`adc_paired`、`imul128`→widening multiply + 交叉项）、`cranelift/codegen/src/ir/types.rs`（`I128.half_width()=I64`） |
| Go | SSA Tuple Operations — 无 128 位类型，用 `Mul64uhilo`/`Add64carry` 元组操作产生 128 位中间结果 | `src/cmd/compile/internal/ssa/_gen/genericOps.go`（`Mul64uhilo`、`Add64carry`）、`src/cmd/compile/internal/ssa/_gen/AMD64.rules`（`Mul64uhilo`→`MULQU2`） |

**关键对比要点**：
- **分解阶段**：LLVM 在 SelectionDAG（后端 ISel 前）；GCC 在 RTL Optabs Expansion；Cranelift 在 ISLE Backend Lowering；xlang/clang 在 C→HIR Lowering（前端层）。xlang 选择前端分解的原因：避免在 MidIR/MachIR 层引入 I128 类型（需修改 ~66 个 match 分支），与 Cranelift "前端做重活、后端用简单指令"的理念一致
- **乘法算法**：所有编译器统一使用 Schoolbook 方法（3 次 64×64 乘法）。LLVM `ExpandIntRes_MUL` 使用 `UMUL_LOHI`/`SMUL_LOHI` 获取完整 128 位结果；GCC `expand_doubleword_mult` 使用 `widening_mul` + 交叉项累加；xlang/clang 使用自定义 `UMulHi64` intrinsic（映射到 x86-64 `MUL r/m64` → RDX:RAX），与 Go 的 `Mul64uhilo`→`MULQU2` 策略最接近
- **移位算法**：LLVM `ExpandIntRes_SHIFT` 使用条件分支处理 subword/superword 两种情况；GCC `expand_doubleword_shift` 提供 3 种策略（递归/cmov/分支）；xlang/clang 对常量移位直接分 5 个 case（0/1-63/64/65-127/≥128），运行时移位使用 `HirExprKind::Cond` 三路分支 + shift==0 guard 防止 x86-64 `SHL r64, 64` 的 mod 64 陷阱
- **进位处理**：LLVM 使用 `ADDC`/`ADDE` 或 `UADDO`/`ADDCARRY` 指令对；GCC 使用 `add_with_carry` RTL pattern；xlang/clang 使用 `LtUI64(sum_lo, a_lo)` 无符号比较检测进位（等价于 `carry = (a + b < a)`），避免引入新的 carry flag MidIR 指令
- **SSA 操作数绑定**：LLVM IRGen 在 `LegalizeIntegerTypes.cpp` 中通过 `GetExpandedInteger`/`SetExpandedInteger` 维护值映射，保证每个操作数只求值一次。xlang/clang 使用 `emit_int128_temp` 将 u64 表达式绑定到 HIR 临时局部变量（`pending_pre_stmts` + `LocalGet`），与 LLVM 的 SSA 绑定等价

**"工业级"意味着**：
- ✅ 所有 128 位操作在编译期内联分解为 64 位指令对，无运行时库依赖（与 Cranelift/Go 策略一致）
- ✅ 乘法使用 `UMulHi64` intrinsic 映射到 x86-64 `MUL r/m64`（单指令产生 RDX:RAX 128 位结果），与 Go `Mul64uhilo`→`MULQU2` 等价
- ✅ 常量移位 5 路分支完整覆盖（0/1-63/64/65-127/≥128），运行时移位有 shift==0 guard（防 x86-64 `SHL r64, 64` = identity 的 mod 64 陷阱）
- ✅ 加法进位使用 `carry = (a + b < a)` 无符号比较（标准二进制加法进位检测公式）
- ✅ 操作数通过 `emit_int128_temp` 绑定到 HIR 临时变量，防止 clone 导致副作用表达式重复求值
- ✅ `decompose_int128` 拆分为 6 个单职责方法（mul/add/shr_const/shr_runtime），与 LLVM `ExpandIntRes_*` 一函数一职责模式对标
- ✅ 21 个 E2E 测试覆盖：基本乘法、溢出乘法、wymum、mulShift64、128 位加法进位、移位边界（shift==0/64/≥128）
- ❌ 非工业级：仅支持乘法/加法/右移三种操作（当前 c-lib 实际用法），不支持除法/取模（需 Knuth Algorithm D，当前无需求）
- ❌ 非工业级：无符号扩展（`__int128_t` 有符号乘法使用 `SMUL_LOHI` 策略）未实现

---

## Swift Sema 名称解析 (Name Resolution)

**xlang/swift 实现**：`xlang/swift/src/sema/` — ScopeManager 链式 HashMap 查找 + 两阶段 collect/resolve

**行业参考**：

| 项目 | 算法/架构 | 关键文件/模块 |
|------|----------|-------------|
| Swift (Apple) | DeclContext 链式遍历 + UnqualifiedLookup | `lib/Sema/NameLookup.cpp`（`UnqualifiedLookup::operator()`）、`include/swift/AST/DeclContext.h` |
| Roslyn (C#) | 两阶段 symbol table build + bind | `src/Compilers/CSharp/Portable/Binder/Binder.cs`、`src/Compilers/CSharp/Portable/Symbols/` |
| Clang (C++) | Scope 栈 + DenseMap 存储 | `lib/Sema/Scope.cpp`、`lib/Parse/ParseDecl.cpp`（`Scope::AddDecl`） |
| rustc | Ribs 栈式作用域 | `compiler/rustc_resolve/src/lib.rs`（`Rib` 栈 + `resolve_ident_in_lexical_scope`） |

**关键对比要点**：
- **查找策略**：Swift 使用 DeclContext 链式遍历（从内到外），xlang/swift 使用 ScopeManager 显式 scope 栈 + 链式 HashMap 查找——算法等价，数据结构不同（DeclContext 链表 vs Vec<Scope>）
- **两阶段分析**：Roslyn 先构建 symbol table 再 bind names；Swift 也是先 NameBind pass 再 TypeCheck。xlang/swift 的 collect + resolve 完全对标此模式
- **Scope 数据结构**：Clang 使用 `DenseMap`（LLVM 开放寻址 hash map），xlang/swift 使用 `AHashMap`（aHash + HashMap，等价于 DenseMap 的开放寻址 + SIMD probe）
- **guard let 语义**：Swift `lib/Sema/TypeCheckStmt.cpp:visitGuardStmt` 在 continuation scope（guard 之后的代码）绑定变量；xlang/swift 通过在当前 scope（而非子 scope）绑定实现等价语义
- **if let 语义**：Swift 在 then block 的 DeclContext 中绑定；xlang/swift push(Block) → 绑定 → resolve then → pop，完全对标
- **内置类型注册**：Swift 通过 `stdlib` module 导入内置类型；xlang/swift 通过配置驱动注册到 Module scope（Phase 1 无 module 导入，简化但等价）

**"工业级"意味着**：
- ✅ 链式查找 O(D) × HashMap O(1)（D = scope 深度，通常 ≤ 15），与 Swift/Clang 复杂度等价
- ✅ 两阶段分析支持前向引用（Swift 允许在声明前引用同文件函数/类型）
- ✅ guard let 绑定在 continuation scope（Swift 语义），if let 绑定在 then block（Swift 语义）
- ✅ 重复声明检测 + 未定义名称报告 + 类型期望错误（E3001/E3002/E3003）
- ✅ 配置驱动内置类型注册（Int/String/Bool/Double/Float/...，非硬编码分支）
- ✅ self/Self 通过 enclosing_type() 查找最近 TypeDecl scope
- ✅ 泛型参数 T 注册到 TypeDecl scope，方法体内可见
- ❌ 非工业级：ad-hoc 名称查找（无 scope 栈，直接遍历 AST 搜索声明）
- ❌ 非工业级：单阶段分析（不支持前向引用）

---

## SVG 渲染管线 — `<use>` 展开与 viewBox 映射

**xhtml 实现**：
- Arena 管线：`xhtml/src/svg/arena.rs` — `walk_draw_nodes`/`walk_node`/`expand_use` 回调遍历
- geom_cache 管线：`xhtml/src/svg/geom_cache/tessellate.rs` — `tessellate_symbol_children` CPU 曲面细分
- viewBox SSoT：`xhtml/src/svg/viewbox_map.rs` — `compute_viewbox_map` 纯函数

**行业参考**：

| 项目 | `<use>` 展开策略 | 关键文件/模块 |
|------|-----------------|-------------|
| Firefox/Gecko | Shadow tree clone — DOM 层深拷贝子树，layout tree 遍历 | `layout/svg/SVGUseFrame.cpp`, `dom/svg/SVGUseElement.cpp` |
| Chromium/Blink | Shadow DOM 实例化 — clone 到 shadow root，LayoutSVGUse 代理渲染 | `third_party/blink/renderer/core/svg/svg_use_element.cc` |
| Servo | Shadow DOM clone（与 Blink 类似）| `components/script/dom/svguseelement.rs` |

**关键对比要点**：
- **展开层级**：Gecko/Blink/Servo 在 DOM 层展开（shadow tree clone），xhtml Arena 在 render IR 层展开（`draw_range` 索引引用，零拷贝）。Arena 方案适合 GPU 渲染管线的平坦化需求，避免 DOM clone 开销
- **递归深度守卫**：Gecko `SVGUseElement.cpp:65` 定义 `MAX_SVG_USE_RECURSION = 5`；Blink 使用默认递归保护；xhtml 使用 `MAX_USE_DEPTH = 8`（稍宽松，兼顾复杂图标库）
- **viewBox/preserveAspectRatio 映射**：三大引擎均在 layout 阶段计算仿射变换；xhtml 提取为 `compute_viewbox_map` SSoT 纯函数，统一供根 SVG、symbol `<use>`、Arena walk 复用（W3C SVG 1.1 Section 7.8）
- **变换组合**：Gecko 使用 `gfx::Matrix`，Blink 使用 `AffineTransform`，xhtml 使用 `SvgTransform::multiply` — 均为标准 2D 仿射矩阵乘法

**"工业级"意味着**：
- ✅ `<use>` → `<symbol>` 完整展开链路（viewBox 映射 + preserveAspectRatio 9 种对齐 × 2 种缩放模式）
- ✅ 未解析引用（`template_id == u32::MAX`）、越界索引、自引用递归均安全处理
- ✅ `MAX_USE_DEPTH` 递归守卫防止无限递归（与 Gecko 对齐）
- ✅ viewBox 映射 SSoT 纯函数，零代码重复（DRY）
- ✅ `top_level_start` O(1) 跳过 defs 内部节点（替代 O(N×T) 线性扫描）
- ✅ 13 个测试覆盖：viewbox_map 纯函数 8 个（None/Meet/Slice/XMinYMin/XMaxYMax/零维度） + arena 集成 5 个（基线/symbol 引用/缺失引用/自引用/viewBox 映射）

---

## 多智能体协作架构 (Multi-Agent Collaboration)

**xts 实现**：Swift v3 星型拓扑 — 父进程 Coordinator + 7 子智能体 (A~G)，PreToolUse hook ACL 白名单文件隔离

**行业参考**：

| 项目 | 架构 | 关键文件/模块 |
|------|------|-------------|
| MetaGPT | Role-based + Message Hub | `metagpt/roles/role.py`, `metagpt/environment.py` |
| AutoGen | Conversable Agent + GroupChat | `autogen/agentchat/conversable_agent.py`, `autogen/agentchat/groupchat.py` |
| CrewAI | Role + Task + Process | `crewai/crew.py`, `crewai/agent.py`, `crewai/task.py` |
| ChatDev | Phase-based + Role-playing | `chatdev/phase.py`, `chatdev/role_playing.py` |

**关键对比要点**：
- **拓扑结构**：MetaGPT 使用 Environment 消息总线（pub/sub），AutoGen 使用 GroupChat 轮询广播，CrewAI 使用 Process 顺序/层级。xts v3 使用星型拓扑（父进程中转），与 CrewAI Hierarchical Process（`crewai/crew.py:_run_hierarchical_process()`）最接近，区别在于 xts 使用 Claude Task 工具的原生并行能力
- **文件隔离**：MetaGPT 通过 `FileRepository`（`metagpt/utils/file_repository.py`）管理共享工作区，无写隔离。AutoGen 无文件隔离机制。xts v3 使用 PreToolUse hook + ACL JSON 白名单实现**技术强制**的文件写隔离，这是行业中首个基于 LLM tool-use hook 的细粒度文件 ACL 方案
- **质量门禁**：MetaGPT 有 Code Reviewer 角色（`metagpt/roles/qa_engineer.py`），但评审为建议性质。CrewAI 无内置质量门禁。xts v3 的 Agent-G 使用 `subagent_type=explore`（天然无写能力）实现技术强制只读评审，对标了 MetaGPT 的 QA 角色但增加了分制门禁（50/80 分制 + 一票否决）
- **崩溃恢复**：MetaGPT 无持久化检查点。AutoGen `autogen/agentchat/groupchat.py` 有 `max_round` 但无 checkpoint。ChatDev `chatdev/phase.py` 通过 phase log 支持重播但非结构化。xts v3 使用 JSON checkpoint（`.claude/checkpoints/`）支持 `/swift-wave resume` 恢复
- **越界防护**：MetaGPT/AutoGen/CrewAI 均依赖 prompt 纪律（L1 软性），无技术强制层。xts v3 通过 4 层递进防护（L1 Prompt → L2 Hook → L3 explore 只读 → L4 cargo check）实现纵深防御

**xts v3 vs MetaGPT 具体差异**：

| 维度 | MetaGPT | xts v3 | 取舍 |
|------|---------|--------|------|
| 通信 | Environment pub/sub | 星型父进程中转 | xts 无需消息序列化，但父进程是单点 |
| 文件隔离 | 无（共享 workspace） | ACL hook 强制 | xts 更安全，但需维护 ACL JSON |
| 并行度 | asyncio 协程 | Task background 并行 | 类似，但 xts 受 LLM API 并发限制 |
| 评审 | 建议性 QA | 门禁式 Agent-G（分制+一票否决） | xts 更严格，可能增加迭代次数 |
| 恢复 | 无 | JSON checkpoint + resume | xts 更健壮 |

**"工业级"意味着**：
- ✅ 角色隔离：每个 Agent 有明确的独占文件范围，技术层面不可越界
- ✅ 质量门禁：所有产出经过评审且有量化通过标准（≥42/50 或 ≥72/80）
- ✅ 崩溃恢复：会话中断后可从检查点恢复，不丢失已完成工作
- ✅ 修复循环：评审不通过时有结构化修复流程（FIX LIST + resume，最多 3 轮）
- ✅ 双评审：实施 Agent 自评审 + Agent-G 外部评审，两者一致通过才放行
- ✅ 防护纵深：至少 3 层独立防护机制（prompt + hook + 类型限制）
---
---

## Java Sealed Classes 解析与验证 (JEP 409)

**xlang/java 实现**：`xlang/java/src/parser/decl.rs`（解析）、`xlang/java/src/lower/java_to_hir.rs`（验证）

**行业参考**：

| 项目 | 实现方式 | 关键文件/模块 |
|------|---------|-------------|
| javac (OpenJDK) | 受限标识符 + Attr.java 语义检查 | `src/jdk.compiler/share/classes/com/sun/tools/javac/parser/JavacParser.java`（`sealed`/`non-sealed` 解析）、`src/jdk.compiler/share/classes/com/sun/tools/javac/comp/Attr.java`（`visitClassDef` 中 permits 验证） |
| Eclipse JDT | DOM AST + RecordedRestrictedIdentifier | `org.eclipse.jdt.core.dom.TypeDeclaration`（`permittedTypes` 字段）、`org.eclipse.jdt.internal.compiler.parser.Parser.java`（受限标识符扫描） |
| Kotlin | 对标 Java sealed via `sealed class` | `compiler/fir/resolve/src/org/jetbrains/kotlin/fir/resolve/SealedClassInheritorsProvider.kt` |

**关键对比要点**：
- **`sealed` 歧义消解**：javac 在 `JavacParser.java` 中通过 `isRestrictedLocalVarTypeName()` + LA(1) 检查下一个 token 是否为 `class`/`interface`/修饰符来消歧（受限标识符而非关键字）。xlang/java 使用 `is_sealed_lookahead()` 实现相同策略，LA(1) 检查已知修饰符/声明关键字和上下文关键字（`sealed`/`non`），不匹配任意标识符
- **`non-sealed` 三 token 合并**：javac 在 lexer 层将 `non-sealed` 作为单个 token（`TokenKind.NON_SEALED`）；xlang/java 在 parser 层通过 `Ident("non") + Minus + Ident("sealed")` 三 token 序列合并（与 Eclipse JDT 策略一致，避免 lexer 状态膨胀）
- **permits 列表表示**：javac 使用 `JCExpression`（类引用表达式）存 permits；xlang/java 使用 `Vec<InternedStr>`（简单名），符合 JLS 规定 permits 子句中仅允许简单类名
- **验证阶段分离**：javac 的 sealed 验证在 `Attr.visitClassDef` 中（类型归属阶段），与类型检查交织。xlang/java 采用独立两阶段：`collect_sealed_info`（Pass 1.3 收集）→ `validate_sealed_constraints`（Pass 1.4 验证），SSoT 写入点唯一
- **7 个错误码覆盖**：permits-without-sealed、sealed+final 冲突、sealed+non-sealed 冲突、empty-permits、not-permitted、subclass-missing-modifier、non-sealed-without-sealed-parent。javac 在 `Attr.java` 和 `Check.java` 中分散处理相同约束

**"工业级"意味着**：
- ✅ `sealed`/`non-sealed`/`permits` 正确解析为上下文关键字（不破坏同名变量/方法）
- ✅ 所有 7 种 JLS 规定的 sealed 约束有对应错误码和诊断消息
- ✅ 验证逻辑与收集逻辑分离（SSoT：sealed 信息唯一写入点在 `collect_sealed_info`）
- ✅ 使用 InternedStr 进行 O(1) 名称比较（零堆分配 lookup）
- ✅ Class/Interface 共享验证逻辑提取为 helper 方法（零重复）
- ✅ 12 个测试覆盖 4 个正向场景 + 8 个负向错误场景（含所有 7 个错误码）

---

## Java Pattern Matching for switch (JEP 441, Java 21)

**xlang/java 实现**：`xlang/java/src/ast/stmt.rs`（AST `SwitchLabel::TypePattern`）、`xlang/java/src/parser/stmt.rs`（解析）、`xlang/java/src/lower/java_to_hir.rs`（lowering 为 if-else chain）

**行业参考**：

| 项目 | 实现方式 | 关键文件/模块 |
|------|---------|-------------|
| javac (OpenJDK) | `TransPatternSwitch.java` — pattern switch 转为 if-else chain + typeswitch bootstrap | `src/jdk.compiler/share/classes/com/sun/tools/javac/comp/TransPatternSwitch.java`（desugar 入口）、`src/jdk.compiler/share/classes/com/sun/tools/javac/comp/Attr.java`（`visitSwitchExpression` 中 exhaustiveness check） |
| Kotlin | `when` 表达式 + `is` 类型检查 smart cast | `compiler/backend/src/org/jetbrains/kotlin/codegen/WhenByExprCodegen.kt`（when → tableswitch/if-chain codegen）、`compiler/fir/resolve/src/org/jetbrains/kotlin/fir/resolve/transformers/FirWhenExhaustivenessTransformer.kt` |
| Python 3.10+ | PEP 634 `match`/`case` structural pattern matching | `Python/compile.c:compiler_match()`（pattern → guard chain）、`Lib/ast.py`（`Match`/`MatchClass`/`MatchValue` AST 节点） |

**关键对比要点**：
- **lowering 策略**：javac `TransPatternSwitch` 将 pattern switch 编译为 `typeswitch` bootstrap method + if-else 守卫链。xlang/java 直接生成 if-else chain（InstanceOfClass + Cast + guard），不需要 bootstrap 中间层。Kotlin `WhenByExprCodegen` 对 sealed type 使用 tableswitch，非 sealed 使用 instanceof 链——与 xlang/java 策略一致
- **`when` 上下文关键字**：javac 通过 `isIdentifier("when")` 在 `JavacParser.parseSwitchLabelCase()` 中检测。xlang/java 使用 `parse_when_guard()` 通过 `p.interner.resolve()` 实现相同的上下文关键字策略（不保留为 lexer keyword，不破坏同名变量）
- **type pattern 消歧**：javac 使用 `ParserFactory.isType()` 判断 token 序列是否为类型模式。xlang/java 使用 `is_type_pattern_label()` lookahead：跳过限定名 + 泛型 + 数组维度，检查后续为标识符（binding variable）且非 `(`（排除方法调用）
- **null 处理**：javac 在 JEP 441 中将 `case null` 作为显式 pattern（`CaseTree.CaseKind.PATTERN` + `ConstantCaseLabel`）。xlang/java 将 `case null` 解析为 `SwitchLabel::Case(Expr { kind: Null })`，lowering 时 I64Eq 比较 0
- **switch 表达式**：javac pattern switch expr 通过 `TransPatternSwitch` + temp result variable 实现。xlang/java `lower_pattern_switch_expr()` 独立路径：`__sw_result` temp var + if-else chain + yield support，不经过 `HirStmtKind::Switch`/`HirCaseValue`（避免 unreachable）

**"工业级"意味着**：
- ✅ 完整支持 type pattern（`case Type name`）+ `when` guard + `case null` + `default`
- ✅ switch 语句和 switch 表达式两种形式均支持，含 yield 和 arrow syntax
- ✅ `when` 作为上下文关键字正确解析（不破坏同名变量 `int when = 5;`）
- ✅ `is_type_pattern_label()` lookahead 安全消歧（支持限定名、泛型、数组维度）
- ✅ 原始类型模式（`case int i`）报 E_PATTERN_PRIM_TYPE 错误（JLS 要求只支持引用类型）
- ✅ 复用 JV-0063 instanceof pattern lowering（InstanceOfClass + Cast + LocalDecl）零重复
- ✅ 9 个测试覆盖：基本 type pattern、when guard、colon syntax、null case、expr 基本、expr guard、混合、原始类型错误、多重 guard

## Java Record Canonical Methods (JEP 395 / JLS §8.10.4-6)

**xlang/java 实现**: `xlang/java/src/lower/java_to_hir.rs` — `synthesize_record_equals`, `synthesize_record_hashcode`, `synthesize_record_tostring`

**行业参考**:

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| javac (OpenJDK) | 调用 `ObjectMethods.bootstrap` 生成 indy 调用 | `src/jdk.compiler/share/classes/com/sun/tools/javac/comp/Lower.java`（record desugar）、`java.lang.runtime.ObjectMethods`（bootstrap） |
| Eclipse JDT | 编译期合成字节码 | `org.eclipse.jdt.internal.compiler.ast.TypeDeclaration`（`generateSyntheticMethods`） |
| Kotlin data class | 编译期合成字节码 | `compiler/backend/src/org/jetbrains/kotlin/codegen/MemberCodegen.kt`（`generateDataClassMethods`） |

**关键对比要点**:
- **javac 策略**: 使用 `invokedynamic` + `ObjectMethods.bootstrap` 在运行时通过 MethodHandle 组合生成 equals/hashCode/toString。优点：字节码紧凑；缺点：首次调用有 bootstrap 开销
- **xlang/java 策略**: 编译期直接合成 HIR 方法体（与 Kotlin/Eclipse JDT 策略一致）。优点：无运行时 bootstrap 开销，适配 AOT/JIT；缺点：HIR 体积略大
- **equals 语义**: javac 使用 `Objects.equals()` 对对象组件做 null-safe 递归 equals；xlang/java Phase 1 使用 `==`（引用相等），与 Kotlin data class 默认行为一致
- **hashCode 算法**: 标准 `31 * result + hash(component)` 与 `java.util.Objects.hash()` 一致

**"工业级"意味着**:
- ✅ 编译期合成正确的 equals/hashCode 方法体（instanceof + component-wise 比较/hash）
- ✅ 用户显式声明时跳过合成（JLS §8.10.3 pattern）
- ✅ 空 record 正确处理（equals 返回 true, hashCode 返回 0）
- ✅ hashCode 使用标准 Java hash combining 算法（31 * result + hash）
- ✅ 6 个测试覆盖：基本相等、空 record、null/不同类型、hash 公式验证、空 hash、用户覆盖
- TODO: toString 需要 string concatenation 支持后实现完整版
- TODO: 对象组件使用递归 equals() 而非引用相等

---

