# 行业对标 — Python AOT 编译 (Python AOT Compilation)

本文件是 BENCHMARKS.md 的子集，包含 Python AOT 编译相关的对标条目。

---

## Python AOT 编译 — 函数调用完整性 (Default/Keyword Args, Lambda, Power)

**xts 实现**：`xlang/python/src/lower/lower_expr.rs` — 编译期反糖/重排

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | 运行时 CALL 指令处理默认值/关键字 | `Python/ceval.c`（`_PyEval_EvalFrameDefault` CALL 分支） |
| Cython | 编译期 call-site default insertion + keyword reorder | `Cython/Compiler/ExprNodes.py`（`SimpleCallNode._resolve_defaults`、`GeneralCallNode`） |
| Mypyc | IR build 阶段 call-site default insertion | `mypyc/irbuild/call.py`（`transform_call_expr`） |
| Numba | Type inference 阶段 keyword reorder | `numba/core/typeinfer.py` |
| CPython (lambda) | 编译为匿名 code object | `Python/compile.c`（`compiler_lambda()`） |
| Mypyc (lambda) | 无捕获 lambda → 静态函数 | `mypyc/irbuild/function.py`（`gen_func_item`） |
| CPython (power) | O(log n) 二进制指数 | `Objects/longobject.c`（`long_pow()`） |

**关键对比要点**：
- **默认参数**：CPython 在运行时通过 `CALL` opcode 检查缺失参数并填充 `func.__defaults__`；Cython/Mypyc/xts 在编译期 call-site 插入（零运行时开销）。xts 策略与 Cython `_resolve_defaults` 等价
- **关键字参数**：CPython 运行时传递 keyword tuple；AOT 编译器（Cython/Numba/xts）对静态已知目标做编译期重排。xts 的 slot-based 方案与 Cython `GeneralCallNode` 等价
- **Lambda**：CPython 生成匿名 code object + runtime closure 创建；Mypyc 对无捕获 lambda 生成静态函数。xts 编译为 HirFunc + FuncRef + Direct call（无间接跳转，无 closure 分配）
- **Power**：CPython 使用 O(log n) 二进制指数算法；xts 对常量指数 0-20 做编译期展开（O(1) 运行时），变量指数使用 O(n) 线性循环（受 xts SSA phi bug 阻塞 O(log n)，已文档化升级路径）

**"工业级"意味着**：
- ✅ 默认参数在编译期 call-site 补齐（零运行时开销）
- ✅ 关键字参数在编译期重排到正确位置（零运行时开销）
- ✅ 缺少必需参数时产生清晰诊断（不静默填零）
- ✅ Lambda 编译为静态函数 + Direct call（不分配 closure 对象）
- ✅ Lambda scope 完全隔离（pending_stmts/locals/local_map 等 save/restore）
- ✅ Power 常量指数编译期展开，负指数 I32 返回 0、F64 返回 1.0/x^|n|
- ❌ 非工业级：变量指数 O(n) 而非 O(log n)；Lambda 不支持闭包捕获

---

## Python AOT 编译 — @property getter/setter 语义识别 (Property Accessor Recognition)

**xts 实现**：`xlang/python/src/lower/py_to_hir.rs` — 编译期装饰器检测 + HashMap 映射

**机制**：在 `collect_class_methods` 阶段扫描 `FunctionDef.decorators`，识别 `@property`（getter）和 `@xxx.setter`（setter），将 getter/setter 的 `func_map` 索引注册到 `prop_accessors: HashMap<(u32, String), PropertyAccessors>`。属性读取（`obj.x`）和属性赋值（`obj.x = val`）在 lowering 阶段优先查询 `prop_accessors`（O(1) 哈希查找），命中时生成 `HirExprKind::Call2(Direct)` 调用 getter/setter 方法，未命中时回退到普通字段查找。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Mypyc | IR build 阶段装饰器检测 + getter/setter 分离 | `mypyc/irbuild/classdef.py`（`get_property_getter_tvar_name`、`add_non_ext_class_attr_ann`）、`mypyc/irbuild/function.py`（`gen_property_getter_ir`、`gen_property_setter_ir`） |
| Cython | 编译期 `@property` → `PyGetSetDef` 表生成 | `Cython/Compiler/ExprNodes.py`（`AttributeNode.analyse_as_type_attribute` → getter call）、`Cython/Compiler/Nodes.py`（`PropertyNode`） |
| CPython | 运行时描述器协议（descriptor protocol） | `Objects/descrobject.c`（`property_descr_get`/`property_descr_set`）、`Objects/typeobject.c`（`type_getattro` → descriptor `__get__`/`__set__` dispatch） |
| C# (xlang/csharp) | `PropertyAccessors` HashMap + getter/setter func 索引 | `xlang/csharp/src/lower/cs_to_hir.rs`（`PropertyAccessors` struct + `prop_accessors` HashMap） |

**关键对比要点**：
- **检测时机**：Mypyc 在 IR build 阶段（`transform_method_def`）检测装饰器；Cython 在 AST 分析阶段（`PropertyNode`）识别；CPython 在运行时通过描述器协议 dispatch。xts 在 `collect_class_methods` 阶段（class body 遍历时）检测，与 Mypyc 等价——编译期零运行时开销
- **存储结构**：Mypyc 使用 `property_map: Dict[str, Tuple[FuncIR, Optional[FuncIR]]]` 记录 getter/setter pair；C# 前端使用 `prop_accessors: HashMap<(u32, String), PropertyAccessors>`。xts 采用与 C# 前端相同的 `(TypeIdx.0, prop_name) → PropertyAccessors` HashMap 模式——跨语言前端设计一致
- **属性访问路径**：Cython 在 `AttributeNode` 分析时检查是否为 property 并生成 getter call；CPython 在 `type_getattro` 中走完整描述器协议（`__get__`/`__set__`/`__delete__`）。xts 在 `ExprKind::Attribute` 分支优先查询 `prop_accessors`（O(1)），命中生成 Direct Call2，未命中回退字段查找——两层查找模式与 Cython 等价
- **声明顺序鲁棒性**：Mypyc 要求 getter 先于 setter 声明；xts 使用 `entry().and_modify().or_insert()` 模式处理两种声明顺序（getter-first 和 setter-first 均正确），更鲁棒

**"工业级"意味着**：
- ✅ `@property` 和 `@xxx.setter` 装饰器在编译期正确识别（零运行时描述器开销）
- ✅ 属性读取（`obj.x`）生成 getter 方法的 Direct Call2（含 self 参数）
- ✅ 属性赋值（`obj.x = val`）生成 setter 方法的 Direct Call2（含 self + value 参数）
- ✅ getter/setter 声明顺序不影响正确性（both orders handled）
- ✅ 普通方法不受 property 检测影响（无 decorator → 跳过，O(D) 检测 D=装饰器数量）
- ✅ 有 5 个单元测试覆盖：getter、setter、getter+setter pair、普通方法不混淆、setter-before-getter
- ❌ 非工业级：不支持 `@xxx.deleter`（Python `del` 语句不在当前前端 scope）

---

## Python AOT 编译 — @staticmethod 方法分类与静态调用 (Static Method Classification)

**xts 实现**：`xlang/python/src/lower/py_to_hir.rs` — 编译期装饰器检测 + HashSet 方法分类

**机制**：在 `collect_class_methods` 阶段扫描 `FunctionDef.decorators`，识别 `@staticmethod`（`ExprKind::Ident("staticmethod")`），将 `(TypeIdx.0, method_name)` 注册到 `static_methods: HashSet`。静态方法在签名注册时不注入 `self` 参数，在调用时不注入 receiver 对象。支持两种调用语法：`obj.method(args)` 和 `ClassName.method(args)`。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Mypyc | IR build 阶段装饰器检测 → `FUNC_STATICMETHOD` flag | `mypyc/irbuild/classdef.py`（`get_func_def` → `is_static` 检测）、`mypyc/ir/func_ir.py`（`FUNC_STATICMETHOD` 常量） |
| Cython | 编译期 `@staticmethod` → `StaticMethodNode` AST 节点 + C 函数调用 | `Cython/Compiler/Nodes.py`（`StaticMethodNode`、`DefNode.is_static_method`）、`Cython/Compiler/ExprNodes.py`（静态调用不传 self） |
| CPython | 运行时描述器协议 — `staticmethod.__get__` 返回原函数 | `Objects/funcobject.c`（`staticmethod_descr_get` 返回 `sm_callable`，不绑定 self）、`Python/ceval.c`（CALL opcode dispatch） |
| Nuitka | 编译期标记 `FunctionBody.is_static_method` → C 代码无 self 参数 | `nuitka/nodes/FunctionNodes.py`（`computeExpressionAttribute` 静态方法检测）、`nuitka/codegen/CallCodes.py`（静态调用参数处理） |

**关键对比要点**：
- **检测时机**：Mypyc 在 `get_func_def` 中检查 `is_static`（IR build 阶段）；Cython 在 AST 阶段创建 `StaticMethodNode`；CPython 在运行时 `staticmethod.__get__` 返回未绑定函数。xts 在 `collect_class_methods` 中检测，与 Mypyc 等价——编译期零运行时开销
- **存储结构**：Mypyc 使用函数级 flag `FUNC_STATICMETHOD`；Cython 使用 `is_static_method` bool 属性。xts 使用 `HashSet<(u32, String)>` 集合——O(1) 查询，类型级隔离防止跨类冲突
- **调用路径**：Mypyc/Cython 对静态方法调用不传 self/cls；CPython 的 `staticmethod.__get__` 剥离绑定。xts 在 `lower_method_call` 和 `lower_call` 两处均检查 `static_methods` 集合：实例调用（`obj.method()`）跳过 receiver 注入，类名调用（`ClassName.method()`）直接 dispatch——两种调用语法完整支持
- **方法体 lowering**：Mypyc 的静态方法体不注册 `self` 参数；xts 的 `lower_method_body` 对 `is_static` 方法直接注册所有 AST 参数为 locals（无 self local）——与 Mypyc 等价

**"工业级"意味着**：
- ✅ `@staticmethod` 装饰器在编译期正确识别（零运行时描述器开销）
- ✅ 静态方法签名不含 self 参数（`sig.params` 仅包含用户声明参数）
- ✅ 实例调用 `obj.method(args)` 不注入 receiver（Call2 参数正确）
- ✅ 类名调用 `ClassName.method(args)` 直接 dispatch（无需创建实例）
- ✅ 静态方法体正确注册参数（无 self local）
- ✅ 默认参数收集对齐（静态方法无 self None 占位）
- ✅ 实例方法不受影响（非 @staticmethod → 正常 self 注入）
- ✅ 有 5 个单元测试：实例调用、类名调用、无参方法、签名验证、实例方法负面测试

---

## Python AOT 编译 — @classmethod 方法分类与 cls 参数 (Class Method Classification)

**xts 实现**：`xlang/python/src/lower/py_to_hir.rs` — 编译期装饰器检测 + HashSet 方法分类

**机制**：在 `collect_class_methods` 阶段扫描 `FunctionDef.decorators`，识别 `@classmethod`（`ExprKind::Ident("classmethod")`），将 `(TypeIdx.0, method_name)` 注册到 `class_methods: HashSet`。cls 参数类型为 `Named(TypeIdx)`（与 self 相同），调用时自动注入类引用。支持 `obj.method(args)` 和 `ClassName.method(args)` 两种调用语法。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Mypyc | IR build 阶段装饰器检测 → `FUNC_CLASSMETHOD` flag + cls 参数类型处理 | `mypyc/irbuild/classdef.py`（`get_func_def` → `is_classmethod`）、`mypyc/ir/func_ir.py`（`FUNC_CLASSMETHOD`） |
| Cython | 编译期 `@classmethod` → `classmethod_call` 包装 + bound_type 传递 | `Cython/Compiler/Nodes.py`（`ClassMethodNode`）、`Cython/Compiler/ExprNodes.py`（`ClassMethodCallNode` 绑定类型） |
| CPython | 运行时描述器协议 — `classmethod.__get__` 返回 bound method(type) | `Objects/funcobject.c`（`classmethod_descr_get` 绑定 `type` 而非 `obj`）、`Python/ceval.c` |
| Nuitka | 编译期 `is_classmethod` flag → C 生成器注入 type 参数 | `nuitka/nodes/FunctionNodes.py`（`is_classmethod` 检测）、`nuitka/codegen/CallCodes.py`（类方法参数注入） |

**关键对比要点**：
- **检测时机**：与 @staticmethod 相同——Mypyc/Cython/Nuitka 均在编译期检测，CPython 在运行时。xts 在 `collect_class_methods` 中检测，与 Mypyc 等价
- **cls 参数类型**：Mypyc 使用 `RType` 表示 cls；Cython 使用 `bound_type`。xts 使用 `HirTy::Named(type_idx)`（与 self 类型相同），在无继承场景下语义等价
- **调用路径**：`obj.classmethod()` 注入 obj 作为 cls 引用；`ClassName.classmethod()` 注入 Null 占位（当前无继承，cls 不需要运行时类元数据）
- **与 @staticmethod 共存**：`static_methods` 和 `class_methods` 两个独立 HashSet，互不干扰

**"工业级"意味着**：
- ✅ `@classmethod` 装饰器在编译期正确识别（零运行时描述器开销）
- ✅ cls 参数签名含 Named(TypeIdx) 类型（与 self 类型一致，语义区分）
- ✅ 实例调用 `obj.method(args)` 注入 obj 作为 cls 引用
- ✅ 类名调用 `ClassName.method(args)` 注入 Null 占位 + 用户参数
- ✅ @classmethod 与 @staticmethod 共存于同一类中互不干扰
- ✅ 有 5 个单元测试：实例调用、类名调用、签名验证、无额外参数、与 @staticmethod 共存

---

## Python AOT 编译 — Dict 方法调用 get/pop (Dict Method Lowering)

**xts 实现**：`xlang/python/src/lower/lower_expr.rs` — 已有 runtime ops 组合实现

**机制**：在 `lower_method_call` 中检测 Dict 类型（通过 `lookup_dict_type` 获取 K/V 类型），根据方法名分派到对应实现：
- `d.get(key)` → `map_get(d, key)` 直接调用
- `d.get(key, default)` → `Cond(map_has(d, key), map_get(d, key), default)` 条件表达式
- `d.pop(key)` → `tmp = map_get(d, key); map_delete(d, key); tmp` 通过 pending_stmts 序列化

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | 字节码 `CALL_FUNCTION` → `dict_methods.c` 中 C 实现 | `Objects/dictobject.c`（`dict_get_impl`、`dict_pop_impl`） |
| Mypyc | `dict.get(key, default)` → `CPyDict_GetWithNone`/`CPyDict_Get` C 扩展函数 | `mypyc/lib-src/CPy.h`（`CPyDict_Get`）、`mypyc/irbuild/dict_ops.py`（`dict_get_method_spec`） |
| Cython | `__Pyx_PyDict_GetItemDefault` 内联 C 函数 | `Cython/Utility/Builtins.c`（`__Pyx_PyDict_GetItemDefault`） |

**"工业级"意味着**：
- ✅ `d.get(key)` 直接转 runtime 调用（O(1) 哈希查找）
- ✅ `d.get(key, default)` 使用 Cond 条件表达式（惰性求值，仅一个分支执行）
- ✅ `d.pop(key)` 使用 pending_stmts 序列化 get + delete（原子操作）
- ✅ 所有实现复用已有 runtime ops（map_get/map_has/map_delete），零 runtime 新增
- ✅ 有 3 个单元测试：get+default、get 无 default、pop
- ✅ keys/values/update 已由 PY-0041 实现（见下方条目）
- ✅ clear/setdefault 已实现（runtime ops 组合）
- ⚠️ items() 仅在 `for k, v in d.items()` 上下文支持（编译期展开），不支持独立赋值

---

## Python AOT 编译 — Dict 迭代方法 keys/values/items/update (PY-0041)

**xts 实现**：
- Runtime：`xts/xts-runtime/src/js_map.rs` — 12 个新 FFI 导出（map_keys/map_values/map_merge × 4 种 K/V 类型组合）
- Frontend：`xlang/python/src/lower/lower_expr.rs` — lowering 分派 + `xlang/python/src/lower/py_to_hir.rs` — 签名注册

**机制**：
- `d.keys()` → `map_keys_K_V(handle)` 返回 `Array<K>`（runtime 遍历 HashMap keys + alloc_vec + push）
- `d.values()` → `map_values_K_V(handle)` 返回 `Array<V>`（对称实现）
- `d.update(other)` → `map_merge_K_V(dst, src)` 两阶段合并（collect src → set dst，避免 RefCell 双 borrow）
- `for k, v in d.items()` → 编译期展开为 `keys = d.keys(); while i < len(keys): k = keys[i]; v = d[k]; body; i += 1`
- `d.items()` 独立调用 → 明确诊断 `E_UNSUPPORTED_FEATURE`
- `d.update(other)` 强制验证参数 K/V 类型一致（通过 `lookup_dict_type`），类型不匹配报含具体类型的诊断

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | `dict_keys_impl`：`PyList_New(n)` + 遍历 `dk_entries` 逐个 `PyList_SET_ITEM` | `Objects/dictobject.c:dict_keys_impl` L2682-2700 |
| MicroPython | `dict_keys`：`mp_obj_new_list(n, NULL)` + 逐个赋值 | `py/objdict.c:dict_keys` L188-195 |
| Nuitka | `ExpressionDictOperationKeys` AST 节点 → `DICT_KEYS(dict)` 内置调用 | `nuitka/nodes/DictOperationNodes.py` |
| Mypyc | `dict.keys()` → `CPyDict_Keys` C 扩展函数返回 list | `mypyc/lib-src/CPy.h`（`CPyDict_Keys`） |

**"工业级"意味着**：
- ✅ `d.keys()`/`d.values()` 直接转 runtime 调用，O(n) 遍历 + 预分配 `alloc_vec(n)` 避免 grow
- ✅ `d.update(other)` 两阶段 collect+set（O(n)），RefCell 安全，自引用 `d.update(d)` 正确 noop
- ✅ `for k, v in d.items()` 编译期展开为 keys 迭代 + map_get（无 tuple 数组开销）
- ✅ update() 参数 K/V 类型一致性验证（非同类型 dict 报诊断而非静默错误）
- ✅ 4 种 K/V 类型组合完整覆盖（i32×i32, i32×f64, f64×i32, f64×f64）
- ✅ SSoT 链路：`#[xts_export]` → `xts-export-tool` → `signatures.json` → `build.rs` → `prelude_sigs.rs`
- ✅ 13 个测试（10 e2e + 3 unit）：基本操作、空 dict、自引用 update、f64 key/value、items for-loop
- ⚠️ HashMap 不保证插入顺序（CPython 3.7+ 保证），已知限制，可未来改用 IndexMap

---

## Python AOT 编译 — Set 完整实现 (PY-0042)

**xts 实现**：
- Runtime：`xts/xts-runtime/src/js_set.rs` — JsSet<T> 包装 HashSet + 12 个 FFI 导出（set_{new,add,remove,has,size,clear} × {i32,f64}）
- Frontend：`xlang/python/src/lower/lower_expr.rs` — Set 字面量 lowering + 方法调用 + len() + in 运算符
- 签名注册：`xlang/python/src/lower/py_to_hir.rs` — `get_or_insert_set_import()` + `set_types` 类型跟踪

**机制**：
- `{1, 2, 3}` → `set_new() + set_add(h, 1) + set_add(h, 2) + set_add(h, 3)`（字面量展开）
- `s.add(x)` → `set_add(handle, x)`（直接调用）
- `s.remove(x)` → `tmp = set_remove(handle, x); if tmp == 0: throw KeyError`（Python 规范：不存在时抛异常）
- `s.discard(x)` → `set_remove(handle, x)`（忽略返回值，静默）
- `s.clear()` → `set_clear(handle)`
- `len(s)` → `set_size(handle)`
- `x in s` → `set_has(handle, x)`（返回 0/1）
- `x not in s` → `I32Eqz(set_has(handle, x))`

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | `Objects/setobject.c` — 独立哈希表（`setentry` 数组 + open addressing）；`set_add_key` L410, `set_contains_key` L460, `set_remove` → `set_discard_key` + KeyError L810 | `setobject.c` |
| MicroPython | `py/objset.c` — `mp_obj_set_t` 封装 `mp_set_t`（mini hash table）；`set_add` L85, `set_discard` L130, `set_remove` L140（check + KeyError） | `objset.c` |
| Nuitka | `nuitka/nodes/SetOperationNodes.py` → `PySet_Add`/`PySet_Discard` 直接调用 CPython C API | `SetOperationNodes.py:ExpressionSetOperationAdd` |

**关键对比要点**：
- **数据结构**：CPython 手写 open addressing 哈希表（`setobject.c` L50-80 `setentry` 数组）；MicroPython 使用 `mp_set_t`（mini hash table）；本实现使用 Rust std `HashSet`（Robin Hood 哈希），正确性有 std 保证
- **句柄模型**：本实现采用线程局部 `Vec<Option<JsSet<T>>>` 句柄表（1-based index），与 Dict（js_map.rs）完全对称。CPython 使用 PyObject* 指针；Nuitka 直接包装 CPython PySetObject*
- **remove vs discard 语义**：CPython `set_remove`（`setobject.c:set_remove_impl` L810）内部调 `set_discard_key` 后检查返回值，不存在时 `PyErr_SetObject(PyExc_KeyError, key)`；MicroPython `set_remove` L140 同样 check + `mp_raise_msg`。本实现 `remove` 检查 `set_remove` 返回值 → 0 时 `Throw { tag: 0 }`（与当前异常基础设施一致）。`discard` 调用 `set_remove` 但忽略返回值——与 CPython `set_discard`（L840，静默返回）行为一致
- **F64Key 复用**：f64 元素使用 `js_map.rs` 的 `F64Key`（same-value-zero 规范化：NaN → canonical quiet NaN, ±0 → +0），`pub(crate)` 共享，零代码重复
- **SSoT 链路**：与 Dict (PY-0041) 完全一致——`#[xts_export]` → `xts-export-tool` → `signatures.json` → `build.rs` → `prelude_sigs.rs`

**"工业级"意味着**：
- ✅ Set 字面量 `{1, 2, 3}` 编译期展开为 `set_new + N × set_add`（O(n) 初始化）
- ✅ `add/remove/discard/clear/has/size` 六种操作完整实现，符合 Python 语义
- ✅ `remove` 与 `discard` 语义分离（remove 检测不存在 → throw，discard 静默），对标 CPython `set_remove`/`set_discard`
- ✅ `len(s)` + `x in s` + `x not in s` 完整支持
- ✅ i32/f64 两种元素类型完整覆盖（12 个 runtime 导出函数）
- ✅ F64Key 复用 js_map.rs（pub(crate)），same-value-zero 规范化
- ✅ SSoT 链路完整：`#[xts_export]` → `signatures.json` → `prelude_sigs.rs`
- ✅ 11 个 e2e 测试：literal/dedup/add/add_dup/remove/discard/has_in/not_in/clear/empty_annotated/f64
- ⚠️ 不支持集合运算（union/intersection/difference）——可作为后续 PY-0043
- ✅ Set 推导式 `{x for x in iter}` + 嵌套 `{x*y for x in xs for y in ys}`（PY-0065 + PY-0066）
- ⚠️ 异常 tag 统一为 0（当前异常基础设施限制），后续类型化异常时需升级

---

## C# AOT 编译 — HashSet<T>/Queue<T>/Stack<T> 集合类型 (CS-0167)

**xts 实现**：
- Runtime：`xts/xts-runtime/src/js_set.rs`（HashSet: 12 个 FFI 导出 `set_{new,add,remove,has,size,clear}` × `{i32,f64}`）+ `xts/xts-runtime/src/js_collections.rs`（Queue/Stack: 各 6 个 FFI 导出 `{queue,stack}{New,Enqueue/Push,Dequeue/Pop,Peek,Length,Clear}I32`）
- Frontend：`xlang/csharp/src/lower/lower_expr.rs`（构造函数 + 方法拦截 + .Count 属性）、`xlang/csharp/src/lower/lower_stmt.rs`（声明注册 + 赋值传播）、`xlang/csharp/src/lower/cs_to_hir.rs`（`CollectionKind` enum + `collection_types` 统一追踪 + import 注册 + AST 类型探测）

**机制**：
- `new HashSet<int>()` → `set_new_i32()` → 返回 I32 句柄
- `s.Add(x)` → `set_add_i32(handle, x)`、`s.Contains(x)` → `set_has_i32(handle, x)`
- `s.Count` → `set_size_i32(handle)`（先 AST 探测避免无用 lower_expr）
- `new Queue<int>()` → `queueNewI32()`、`q.Enqueue(x)` → `queueEnqueueI32(handle, x)`
- `new Stack<int>()` → `stackNewI32()`、`st.Push(x)` → `stackPushI32(handle, x)`
- 赋值传播：`s2 = s1` 时 `collection_types` 继承类型信息（支持 Cast 穿透）

**DRY 设计**：`CollectionKind` enum 统一 3 种集合的 dispatch，1 个 `get_or_insert_collection_import()` 替代 3 个独立函数，1 个 `lookup_collection_type_from_ast()` 替代 6 个 lookup 函数。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Roslyn (C#) | Well-known type 特殊处理，`Binder_Invocation.cs` 拦截已知类型方法调用 | `Microsoft.CodeAnalysis.CSharp/src/Compiler/Binder/Binder_Invocation.cs` |
| Mono Cecil | 类型擦除 + 句柄模型用于 AOT（非 JIT）集合表示 | `Mono.Cecil/TypeReference.cs` |
| xlang/python PY-0042 | 完全相同的句柄模型——类型擦除为 `HirTy::I32`，编译期 HashMap 追踪元素类型 | `xlang/python/src/lower/lower_expr.rs` |

**关键对比要点**：
- **句柄模型**：与 Python 前端 (PY-0042) 完全对称——`HirTy::I32` 句柄 + 编译期类型追踪。CPython 使用 `PySetObject*` 指针；本实现使用 1-based index 句柄表
- **DRY 对比**：Python 前端使用 3 个独立的 `set_types`/`dict_types` + 独立 import 函数；C# 前端通过 `CollectionKind` enum 统一 dispatch，减少 ~110 行重复代码
- **FFI 命名约定**：HashSet 使用 `runtime_core` 模块 snake_case（`set_new_i32`）；Queue/Stack 使用 `collections` 模块 camelCase（`queueNewI32`）——精确匹配 runtime 导出
- **方法拦截模式**：参考 Roslyn 的 well-known type 拦截模式，编译期识别 known 方法名并转发到 runtime FFI

**"工业级"意味着**：
- ✅ HashSet: Add/Contains/Remove/Clear/Count 完整实现，支持 i32/f64 两种元素类型
- ✅ Queue: Enqueue/Dequeue/Peek/Clear/Count 完整实现（FIFO 语义）
- ✅ Stack: Push/Pop/Peek/Clear/Count 完整实现（LIFO 语义）
- ✅ CollectionKind DRY：1 enum + 1 import 函数 + 1 lookup 函数 替代 3+6=9 个独立函数
- ✅ 赋值传播支持 Cast 穿透（对齐 dict_types 实现）
- ✅ .Count 属性先 AST 探测再 lower_expr，避免非集合变量的无用计算
- ✅ 不支持的元素类型产生 E_UNSUPPORTED_FEATURE warning（不崩溃、不静默失败）
- ✅ 14 个测试：基本操作(3) + Contains/Remove/Clear(1) + f64(1) + 赋值传播(2) + 空集合Count(1) + 不支持类型(1) + Peek/Clear(2) + E2E(3, ignored)

---

## Python AOT 编译 — Comprehension 多 for 子句 (Nested Comprehension)

**xts 实现**：`xlang/python/src/lower/lower_expr.rs` — `build_comp_nested_loops` + `lower_list_comp` / `lower_set_comp` / `lower_dict_comp`

**机制**：Python 多 for 子句 comprehension（如 `[x*y for x in xs for y in ys if cond]`）展开为嵌套 while 循环。
- Parser：`parse_comprehension()` 循环调用（`while peek == KwFor`），收集 `Vec<Comprehension>`
- Sema：已支持多 generators（`for gen in generators` 循环注册变量）
- Lowering：`build_comp_nested_loops` 逆序迭代构建嵌套 while。每层包含：变量绑定 → 内层索引重置 → if_wrap(内层) → 索引递增

**行业参考**：

| 编译器 | 实现 | 参考 |
|--------|------|------|
| CPython | `compiler_comprehension_generator()` 递归展开，每层 `GET_ITER` + `FOR_ITER` + body + `JUMP_BACK` | `Python/compile.c:5100` |
| Nuitka | `buildComprehensionNode()` 递归遍历 generators 列表 | `nuitka/nodes/ComprehensionNodes.py` |
| Mypyc | `transform_list_comp` 递归展开 for 循环 + if 过滤 | `mypyc/irbuild/for_helpers.py:280` |
| **本实现** | `build_comp_nested_loops` 逆序迭代（等价递归展开，避免 `&mut self` 递归借用） | `lower_expr.rs:7646` |

**关键对比**：
- **CPython** 每次外层迭代 `GET_ITER` 重建内层 PyObject 迭代器（涉及堆分配）；本实现仅重置整数索引（零分配），运行时效率更高
- **Nuitka/Mypyc** 使用递归函数调用展开；本实现使用逆序迭代（`for i in (0..n).rev()`），避免递归调用栈 + Rust `&mut self` 借用问题
- **索引重置**：O(G) — 每层仅重置直接内层 `i+1` 的索引，内层循环自行负责更深层级

**"工业级"意味着**：
- ✅ List/Set/Dict 三种 comprehension 统一支持多 for 子句
- ✅ 每个 generator 的 `if` 条件只附属于该 generator 自身（Python 规范语义）
- ✅ 统一 `build_comp_nested_loops` helper 消除三种 comp 的循环构建重复
- ✅ 错误消息含变量名 + 实际类型：`"list comprehension: 'for x in ...' requires iterable list, got I32"`
- ✅ 8 个 E2E 测试：笛卡尔积/内层filter/外层filter/三重嵌套/set去重/dict覆盖/空迭代器
- ✅ Sema 层已原生支持多 generators（无需修改）

---

## Python AOT 编译 — @dataclass 基础支持 (Dataclass Auto-Init Generation)

**xts 实现**：`xlang/python/src/lower/py_to_hir.rs` — `synthesize_dataclass_init` / `generate_dataclass_init_body`

**机制**：Python `@dataclass` 装饰器自动生成 `__init__` 构造函数。
- Pass 0（register_class）：照常收集 AnnAssign 字段
- Pass 1（collect_class_methods）：检测 `@dataclass` / `@dataclass()` 装饰器，若无用户 `__init__`，合成签名 `(self, field1: T1, field2: T2, ...) -> Void`
- Pass 2（generate_dataclass_init_body）：生成 `self.field = param` FieldSet 赋值序列
- 用户定义 `__init__` 时，user __init__ 优先（dataclass 不覆盖）

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | `dataclasses.py:_init_fn` — 动态生成 `__init__` 源码，exec 执行 | `Lib/dataclasses.py`（`_init_fn`, `_process_class`） |
| Mypyc | IR 级别直接生成 __init__ body，跳过 CPython exec | `mypyc/plugins/dataclasses.py`（`dataclass_class_maker_callback`） |
| Nuitka | 编译期识别 @dataclass，生成等价 AST 节点 | `nuitka/plugins/DataclassesPlugin.py`（`createDataclassInit`） |
| pydantic V2 | Rust 核心 + 元类生成 __init__（运行时） | `pydantic-core/src/validators/dataclass.rs` |

**关键对比要点**：
- **生成方式一致**：CPython exec 源码 / Mypyc IR 生成 / xlang HIR FieldSet 生成 — 本质相同
- **SSoT 字段来源**：CPython 遍历类 `__annotations__`；xlang 使用 Pass 0 的 `type_fields`（AnnAssign 收集，与字段布局一致）
- **用户 __init__ 检测**：CPython/Mypyc 均检查已有 `__init__` 并跳过；xlang 同样检查 `has_user_init`

**"工业级"意味着**：
- ✅ 自动生成 `__init__` 签名和 body（FieldSet 赋值序列）
- ✅ 支持 `@dataclass` 和 `@dataclass()` 两种语法
- ✅ 用户 `__init__` 优先（不覆盖）
- ✅ 字段来源与 Pass 0 布局一致（SSoT）
- ✅ 4 个单元测试覆盖：基础、用户 __init__、无字段、call 形式
- ❌ `field(default=...)` 默认值未实现（Phase 3）
- ❌ `__repr__`/`__eq__`/`__hash__` 自动生成未实现
- ❌ `frozen=True`/`order=True` 选项未实现

---

## Python AOT 编译 — with 语句降级 (Context Manager / with Statement Lowering)

**xts 实现**：`xlang/python/src/lower/lower_stmt.rs` — `lower_with` / `lower_single_with`

**机制**：Python `with` 语句降级为 `__enter__()` + `try/finally { __exit__() }` 模式。
- 单项 `with ctx as x: body` → `__ctx = ctx; x = __ctx.__enter__(); try { body } finally { __ctx.__exit__() }`
- 多项 `with a as x, b as y: body` → 递归嵌套（外层 a + 内层 with b）
- Body 延迟 lower（在 `as var` 注册后），确保变量在 body 作用域内可见
- 无 `as var` 时仅执行 `__enter__()` 副作用
- 方法查找通过 `lower_method_call_on_local` 查 `func_map`（Named type 的 `ClassName_method` 约定）

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | 字节码 `SETUP_WITH` + `WITH_CLEANUP_START/FINISH`，异常传递 `__exit__(exc_type, exc_val, tb)` | `Python/compile.c`（`compiler_with`）、`Python/ceval.c`（`SETUP_WITH`） |
| Mypyc | IR 层 try/finally 包装，`__enter__`/`__exit__` 作为方法调用 | `mypyc/irbuild/statement.py`（`transform_with_stmt`，line ~320）、`mypyc/irbuild/env_class.py` |
| Nuitka | AST → 内部节点 `StatementTryFinally` + `ExpressionCallMethod(__enter__)` | `nuitka/nodes/StatementNodes.py`（`StatementTryFinally`）、`nuitka/tree/ReformulationWithStatements.py`（`buildWithNode`） |
| Cython | C 层 `__Pyx_GetBuiltinName("__enter__")` + PyObject_Call + try/finally | `Cython/Compiler/Nodes.py`（`WithStatNode.generate_execution_code`） |

**关键对比要点**：
- **降级目标一致**：CPython/Mypyc/Nuitka/Cython 均将 `with` 降级为 `__enter__` + `try/finally(__exit__)`
- **异常参数**：CPython 传递 `(exc_type, exc_val, tb)` 给 `__exit__`；xlang 当前简化为无参 `__exit__(self)` 调用（Phase 3 可扩展异常参数传递）
- **多项 with**：CPython 3.1+ 支持 `with a, b:` 语法，编译器展开为嵌套；xlang 同样采用递归嵌套策略
- **Body 延迟 lower**：Mypyc/Nuitka 也需要先注册 `as var` 再编译 body，确保变量作用域正确

**"工业级"意味着**：
- ✅ 核心降级模式与 CPython/Mypyc/Nuitka 一致（`__enter__` + `try/finally(__exit__)`）
- ✅ 多项 with 递归嵌套展开（`with a, b: body` → 嵌套 TryFinally）
- ✅ `as var` 延迟绑定，确保 body 内变量可见
- ✅ 缺少 `__enter__`/`__exit__` 方法时输出诊断错误（非 silent fail）
- ✅ 4 个单元测试覆盖：单项 with、无 as var、多项 with、缺失方法诊断
- ❌ `__exit__` 异常参数传递（`exc_type, exc_val, tb`）未实现（Phase 3）
- ❌ `async with` 未实现（需要 `__aenter__`/`__aexit__`）

---

## Python AOT 编译 — del 语句降级 (del Statement Lowering)

**xts 实现**：`xlang/python/src/lower/lower_stmt.rs:lower_delete`

**语义**：`del target` 删除目标。在 AOT 编译上下文中：
- `del x`（局部变量）→ no-op（栈分配变量无法动态删除）
- `del d[key]`（dict subscript）→ `map_delete(handle, key)` runtime call
- `del obj.attr`（属性）→ 编译期诊断错误（不支持动态属性删除）

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | 为每种 del target 生成对应字节码：`DELETE_NAME`/`DELETE_SUBSCR`/`DELETE_ATTR`/`DELETE_GLOBAL` | `Python/compile.c:compiler_visit_expr1` (line ~4500) |
| Mypyc | dict subscript → `PrimitiveOp(dict_del_item)`；非 dict → `UnsupportedException` | `mypyc/irbuild/statement.py:transform_del_stmt` (line ~50) |
| Nuitka | 局部变量标记为 "del'd" 但不从符号表删除（AOT 约束）；dict → runtime helper | `nuitka/nodes/StatementNodes.py:StatementDelVariable` |
| Cython | 局部变量 → `__pyx_v_x = Py_None`（sentinel）；dict → `__Pyx_PyDict_DelItem` | `Cython/Compiler/Nodes.py:DelStatNode.generate_deletion_code` |

**关键对比要点**：
- **AOT 局部变量 del**：CPython 能真正删除（动态局部字典），但所有 AOT 编译器（Mypyc/Nuitka/Cython/xlang）都无法动态删除栈变量。Cython 设 sentinel 值，Mypyc 和 xlang 选择 no-op（栈变量类型固定，无法区分 deleted/valid 状态）
- **Dict delete**：所有实现都路由到 runtime `dict_del_item` 或等价调用。xlang 复用 `get_or_insert_dict_import("delete", ...)` 的 SSoT 机制

**工业级意味着**：
- ✅ dict subscript del 走 runtime `map_delete`（与 Mypyc `dict_del_item` 等价）
- ✅ 不支持的 target（attribute/non-dict subscript）输出诊断错误（非 silent fail）
- ✅ 4 个测试覆盖：ident no-op、dict subscript、attribute diagnostic、多目标
- ❌ `del x` 无编译期 warning（Mypyc 也无）— 可改进但非必须
- ❌ `del obj.attr` 不支持 `__delattr__` 描述器协议（AOT 限制，与 Mypyc 一致）

---

## Python AOT 编译 — f-string 插值表达式 (F-String Interpolation Lowering)

**xts 实现**：`xlang/python/src/lower/lower_expr.rs:lower_fstring` + `xlang/python/src/parser/expr.rs:parse_fstring_parts`

**语义**：`f"text {expr} more"` → 解析为 Literal/ExprSource parts，lowering 时对每个 part：
- Literal → `StringConst(intern(s))`
- ExprSource → 子解析器解析 AST + `lower_expr` + `coerce_to_string`（类型分发到 `str_from_i32/f64/bool`）
- 所有 parts 用 `str_concat` 左折叠连接

**架构**：两阶段分离设计。解析阶段（`parse_fstring_parts`）在 O(N) 时间扫描 f-string 内容，提取表达式文本为 `ExprSource(String)`。Lowering 阶段创建子解析器将文本重新解析为 AST 再 lower，避免 Interner 跨实例失效问题。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | `compiler_joined_str` 遍历 JoinedStr AST，每个 FormattedValue 发射 `FORMAT_VALUE` 字节码，最后 `BUILD_STRING` 合并 | `Python/compile.c:compiler_joined_str` (line ~4200) |
| Mypyc | `transform_fstring` 将每个 FormattedValue 转为 `str()` 调用（类型分发），用 `CPyStr_Build` varargs 合并所有 parts | `mypyc/irbuild/expression.py:transform_fstring` (line ~350) |
| Nuitka | f-string 展开为 `"".join([str(e1), lit, str(e2)])` 模式，利用 CPython `str.__mod__` 优化 | `nuitka/nodes/ExpressionStringNodes.py:ExpressionBuiltinFormat` |
| Cython | 与 CPython 相同的 JoinedStr AST 结构，但内联 `__Pyx_PyObject_FormatSimple` 快速路径（int/float 特化） | `Cython/Compiler/ExprNodes.py:JoinedStrNode.generate_result_code` |

**关键对比要点**：
- **表达式解析时机**：CPython/Mypyc 在 AST 解析时完成（PEG 解析器原生支持 f-string 嵌套解析）。xlang 采用延迟解析（parser 存文本，lowering 子解析器解析），因为 lexer 与 parser 共享 Interner 的可变借用约束
- **类型分发 coerce_to_string**：与 Mypyc `str()` 类型分发等价 — int→`str_from_i32`，float→`str_from_f64`，bool→`str_from_bool`。Cython 用内联 `FormatSimple` 特化
- **连接策略**：xlang 用 `str_concat` 左折叠（O(P) 调用，P=parts数），Mypyc 用 `CPyStr_Build` varargs 一次性合并。左折叠简单但可能有中间字符串分配开销；varargs 需要额外数组分配但少一层循环

**工业级意味着**：
- ✅ 完整的 f-string 表达式解析（变量、属性、下标等，通过子解析器复用完整表达式 parser）
- ✅ 类型感知 coerce_to_string（int/float/bool/str 四种类型分发，与 Mypyc 等价）
- ✅ 转义大括号 `{{`/`}}` 正确处理
- ✅ 格式说明符 `:format` 剥离（通过 `find_format_colon` 跳过嵌套括号内冒号）
- ✅ 8 个测试覆盖：literal-only、单变量、混合 parts、多表达式、bool/float 类型强制、转义大括号、str 直通
- ❌ 格式说明符本身不生效（`:,.2f` 等被忽略）— 与 Mypyc AOT 一致，需 runtime `format()` 支持

---

## Python AOT 编译 — isinstance 编译期类型检查 (isinstance Compile-Time Type Check)

**xts 实现**：`xlang/python/src/lower/lower_expr.rs:lower_builtin_isinstance`

**语义**：`isinstance(obj, Type)` → 编译期类型比较 → `BoolConst(true/false)`。AOT 编译器在编译期已知变量类型，因此 isinstance 可完全在编译期求值，零运行时开销。

**类型匹配规则**：
- 基本类型精确匹配：`int`→`I32`, `float`→`F64`, `str`→`String`, `bool`→`Bool`
- Python 继承语义：`isinstance(True, int)` → `True`（bool 是 int 的子类）
- 列表：`isinstance(arr, list)` → `True`（任意 `Array{..}` 匹配）
- 类类型：`isinstance(obj, MyClass)` → 通过 `type_map` 查 TypeIdx 精确匹配

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Mypyc | 编译期已知类型直接求值 `True/False`；动态类型回退 `CPyInstance_Check(obj, type)` runtime call | `mypyc/irbuild/expression.py:transform_isinstance_check` (line ~200) |
| Nuitka | 编译期常量折叠（已知类型）+ runtime `PyObject_IsInstance` fallback | `nuitka/nodes/BuiltinIsinstanceNodes.py:ExpressionBuiltinIsinstance` |
| Cython | 编译期类型检查 + `__Pyx_TypeCheck(obj, type)` 生成 C 代码 | `Cython/Compiler/ExprNodes.py:TypecastNode.generate_isinstance_check` |
| CPython | 纯运行时 `PyObject_IsInstance`，含 `tp_flags` 快速路径和 `__instancecheck__` 描述器协议 | `Objects/abstract.c:PyObject_IsInstance` (line ~2500) |

**关键对比要点**：
- **编译期求值**：Mypyc 和 Nuitka 在类型已知时都会编译期常量折叠，与 xlang 策略一致。CPython 纯运行时执行
- **bool 是 int 的子类**：Python 规范 `issubclass(bool, int)` 为 True。xlang 在 `types_match_isinstance` 中显式处理 `(Bool, I32) → true`
- **无 runtime fallback**：xlang 不支持运行时类型检查（无 `__instancecheck__`），这与 AOT 限制一致。Mypyc 对 `object` 类型变量会生成 runtime call

**工业级意味着**：
- ✅ 基本类型完全覆盖（int/float/str/bool + list + 类类型）
- ✅ Python 继承语义（`isinstance(True, int)` → True）
- ✅ 零运行时开销（编译期常量折叠）
- ✅ 参数数量检查（非 2 参数 → 错误诊断）
- ✅ 非标识符类型参数 → 错误诊断（非 silent fail）
- ✅ 6 个测试覆盖：int 匹配、int 不匹配、bool-is-int 继承、float 匹配、str 匹配、错误参数数量
- ❌ 不支持 tuple 形式 `isinstance(x, (int, str))`（可扩展，需遍历 tuple 元素）
- ❌ 不支持类继承链检查（`isinstance(child, Parent)` 需 runtime vtable 查询）

---

## C# AOT 编译 — is/as 继承链类型检查 (InstanceOfClass Inheritance Chain)

**xts 实现**：`xlang/csharp/src/lower/lower_expr.rs:build_null_guarded_instanceof`

**语义**：C# `is`/`as` 运算符支持继承链检查（`derived is Base` → true）。AOT 编译器在编译期收集目标类的完整子类集，生成编译期优化的类型检查。

**三层策略**：
1. **编译期常量折叠**：对象静态类型的 class_id ∈ {target, all_subclasses} → 直接生成 `(obj != null)`，零 InstanceOfClass 指令
2. **单次比较**：target 无子类 → `(obj != null) ? InstanceOfClass(obj, target_id) : false`
3. **OR 链展开**：target 有 N 个子类 → `(obj != null) ? (check_target || check_sub1 || ... || check_subN) : false`

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| JVM HotSpot | DFS pre-order numbering（区间检查 O(1)）：`dfs_enter[target] <= dfs_enter[obj] && dfs_exit[obj] <= dfs_exit[target]` | `src/hotspot/share/oops/klassHierarchy.cpp`（CHA pre-order numbering）|
| CLR (.NET) | MethodTable 链遍历 + JIT 内联精确匹配 fast path | `src/coreclr/vm/methodtable.cpp:MethodTable::IsSubClassOf`（parent chain walk）|
| Roslyn (C# 编译器) | 编译期类型流分析 + 生成 `isinst` IL 指令，由 CLR JIT 处理 | `src/Compilers/CSharp/Portable/Binder/Binder_Patterns.cs`（pattern binding + type check lowering）|
| Mypyc (Python AOT) | 编译期已知类型常量折叠 `True/False`；动态类型回退 `CPyInstance_Check` runtime call | `mypyc/irbuild/expression.py:transform_isinstance_check`（line ~200）|

**关键对比要点**：
- **编译期常量折叠**：Mypyc 对编译期已知类型直接求值 True/False。xlang/csharp 等价实现：静态类型在 target 继承树中 → `(obj != null)`
- **运行时检查**：JVM 使用 DFS 区间 O(1)；CLR 使用 parent chain walk O(D)（D=继承深度）；xlang 使用 OR 链展开 O(S)（S=子类数）。C# 前端类数 <100，三者实际性能无显著差异
- **闭世界假设**：JVM/CLR 需处理动态加载类（开放世界），因此需要运行时 CHA invalidation。xlang 是 AOT 编译器，类集编译期完全确定（闭世界），编译期展开天然正确无需 invalidation

**工业级意味着**：
- ✅ 继承链完整遍历（`derived is Base` → true，multi-level 支持）
- ✅ 向下转型正确拒绝（`base is Derived` → false）
- ✅ 兄弟类正确拒绝（`cat is Dog` → false）
- ✅ 编译期常量折叠（静态类型已知时零 InstanceOfClass 指令）
- ✅ null guard（`null is Base` → false）
- ✅ `as` 运算符复用相同逻辑
- ✅ 5 个 E2E 测试覆盖：向上转型、向下转型失败、多级继承、兄弟类排斥、as+继承

---

## C# AOT 编译 — Range/Index 表达式 desugar (C# 8.0 System.Index/Range)

**xts 实现**：`xlang/csharp/src/lower/lower_expr.rs:lower_range_index` + `lower_index_from_end`

**语义**：C# 8.0 `System.Index`（`^1` 从末尾索引）和 `System.Range`（`1..3` 范围切片）。AOT 编译器在 lowering 阶段将 Range/Index 表达式 desugar 为运行时 `vec_slice` 调用，无需引入 System.Index/Range 中间类型。

**desugar 策略**：
1. **`arr[1..3]`** → `vec_slice(arr, 1, 3)` — 直接 FFI 调用
2. **`arr[^1]`** → `arr[arr.Length - 1]` — 编译期展开为 ArrayLen + I32Sub
3. **`arr[1..^1]`** → `vec_slice(arr, 1, arr.Length - 1)` — 混合模式
4. **`arr[..]`** → `vec_slice(arr, 0, arr.Length)` — 全范围拷贝
5. **单次求值保证**：`arr.Length` 预计算一次，避免复杂表达式重复求值

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Roslyn (C# 编译器) | LocalRewriter 将 `arr[1..3]` 展开为 `RuntimeHelpers.GetSubArray(arr, new Range(new Index(1), new Index(3)))`，保留 System.Index/Range 中间类型，由 CLR JIT 内联优化 | `src/Compilers/CSharp/Portable/Lowering/LocalRewriter/LocalRewriter_IndexerAccess.cs`（`VisitFromEndIndexExpression` + `VisitRangeExpression`）|
| .NET CLR JIT (RyuJIT) | JIT 内联 `Index.GetOffset(length)` 为 `length - value`（当 `IsFromEnd=true`），消除 System.Index 装箱开销 | `src/coreclr/jit/importer.cpp`（intrinsic recognition for `Index.GetOffset`）|
| Swift | `Array[Range<Int>]` 下标直接调用 `Array.subscript(_:Range<Int>)` 返回 `ArraySlice<T>`（COW 视图，非拷贝）| `swift/stdlib/public/core/Array.swift:subscript(_:Range<Int>)` → `_ArrayBuffer._getSlice` |
| Kotlin/JVM | `list.subList(1, 3)` 返回视图（backing list 引用），`array.sliceArray(1..3)` 返回拷贝 | `kotlin-stdlib/src/kotlin/collections/Arrays.kt:sliceArray(range: IntRange)` → `Arrays.copyOfRange` |

**关键对比要点**：
- **中间类型**：Roslyn 保留 `System.Index`/`System.Range` 值类型对象，依赖 CLR JIT 内联消除分配。xlang 在 lowering 阶段完全消除中间类型，直接生成 `vec_slice(arr, start_i32, end_i32)` 调用，AOT 环境无 JIT 内联依赖
- **`^n` 展开**：Roslyn 生成 `Index.GetOffset(length)` 调用，CLR JIT 将其 intrinsic 内联为 `length - value`。xlang 编译期直接生成 `ArrayLen + I32Sub`（等价结果，零运行时开销）
- **拷贝 vs 视图**：Swift `ArraySlice` 是 COW 视图（O(1)），Kotlin `sliceArray` 是完整拷贝（O(n)）。xlang `vec_slice` 是完整拷贝（O(n)），与 Kotlin 策略一致。对于 AOT 编译的值语义数组，拷贝语义更安全（无悬挂引用风险）
- **`^` 上下文敏感性**：Roslyn 的 lexer 层直接将 `^` 在表达式上下文中解析为 IndexFromEnd token。xlang 采用更精确的策略：`^` 仅在 `[]` 内部（通过 `parse_range_operand`）识别为 IndexFromEnd，外部仍为 XOR 二元运算符，与 C# 语义一致
- **单次求值**：Roslyn 使用临时变量（`LocalRewriter` 生成 `BoundSequence`）确保 `arr` 只求值一次。xlang 使用 `bound_needs_length` 预分析 + `len: Option<&HirExpr>` 传递，ArrayLen 最多计算一次

**"工业级"意味着**：
- ✅ 5 种 range 模式全覆盖：`[1..3]`、`[..end]`、`[start..]`、`[..]`、`[1..^1]`
- ✅ `^n` IndexFromEnd 在 `[]` 内外语义正确（`[]` 内 = IndexFromEnd，外 = XOR）
- ✅ 单次求值保证（ArrayLen 预计算，`bound_needs_length` 静态分析）
- ✅ 非数组类型诊断错误（`eprintln!` + 安全回退）
- ✅ 复用 SSoT 链路：`get_or_insert_vec_import("slice")` → `signatures.json` → `vec_slice_*` runtime
- ✅ 7 个 E2E 测试：basic slice、index-from-end、open-start、open-end、mixed、full-range、empty-result
- ❌ 不支持 `System.Range` 独立对象（`Range r = 1..3; arr[r];`）
- ❌ 不支持字符串 range（`str[1..3]`，需 `string_substring` runtime）
- ❌ 不支持 Span<T>/Memory<T> 视图语义（拷贝 only）

---

## Python AOT 编译 — Protocol 结构化子类型 (PEP 544 Structural Subtyping)

**xts 实现**：`xlang/python/src/lower/py_to_hir.rs` — 编译期结构匹配 + flat vtable dispatch

**机制**：Python `typing.Protocol`（PEP 544）实现结构化子类型：一个类只要实现了 Protocol 定义的所有方法（签名兼容），就自动满足该 Protocol，无需显式声明。
- Pass 0（register_class）：检测 `Protocol` 基类，注册空 HirTypeDef（type_id = fnv1a hash, class_id = 0）
- Pass 1（collect_protocol_methods）：提取方法签名元数据 + InterfaceMeta 注册
- Pass 1.5（match_protocols_and_build_vtables）：Phase A 结构匹配（逐方法签名比较）+ Phase B vtable 注册 + Phase C iface_slot_to_global 构建
- lower_expr：Protocol-typed receiver → InterfaceCall → MidIR VMethodCall → flat vtable dispatch

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Mypy | 编译期 Protocol 匹配（type checker 层），逐方法签名 is_subtype 比较 | `mypy/subtypes.py:is_protocol_implementation()` — 遍历 `protocol_members`，对每个成员递归 `is_subtype` 签名比较 |
| Go | 编译期/链接期 structural interface matching → itab (interface table) 运行时 dispatch | `cmd/compile/internal/typecheck/subr.go:implements()` — 方法集匹配；`runtime/iface.go:itab` — per-(type,iface) 方法表 |
| TypeScript | 核心类型系统的 structural subtyping，无运行时 dispatch | `src/compiler/checker.ts:isTypeRelatedTo()` — 结构化兼容性检查（属性+方法签名）|
| Mypyc | 运行时 `isinstance + hasattr` 检查（无编译期匹配优化） | `mypyc/irbuild/classdef.py` — Protocol 类当作 abstract class 处理 |

**关键对比要点**：
- **匹配算法**：Mypy 的 `is_protocol_implementation()` 遍历 Protocol 的 `protocol_members`，逐个检查目标类型是否有兼容方法（`is_subtype` 递归比较含参数逆变/返回值协变）。xlang 的 `signatures_compatible` + Phase A 循环实现等价逻辑，但仅做精确匹配（不支持协变/逆变），适合 AOT 编译的强类型约束
- **运行时 dispatch**：Go 使用 per-(type, interface) 的 itab（独立方法表），首次调用时惰性构建并缓存。xlang 复用 xts 已有的 flat vtable（`vtable_by_classid[class_id][global_slot]` 二维数组直接索引），O(1) dispatch，无缓存/惰性构建开销
- **TypeScript 对比**：TS structural subtyping 是类型系统核心，但编译到 JS 后无 vtable dispatch（duck typing 运行时）。xlang 在编译期匹配+运行时 vtable dispatch 之间取平衡，更接近 Go 的方案
- **Mypyc 对比**：Mypyc 不做 Protocol 的编译期结构匹配，Protocol 类当作 abstract class 处理。xlang 比 Mypyc 更优：编译期完全解析 Protocol 匹配关系

**"工业级"意味着**：
- ✅ 编译期结构匹配：逐方法签名精确比较（与 Mypy 等价策略）
- ✅ Protocol 检测零遗漏（`cdef.bases` 中的 `Protocol` 标识符匹配）
- ✅ flat vtable dispatch：O(1) 运行时方法查找（优于 Go itab 惰性构建）
- ✅ 复用 xts 已有 vtable 基础设施（InterfaceMeta、VTableRegistry、iface_slot_to_global）
- ✅ InterfaceCall → MidIR VMethodCall 无缝衔接（零 MidIR/machir 修改）
- ✅ 6 个单元测试覆盖：detection、match、no-match、interface-call、multi-method、vtable
- ❌ 不支持协变/逆变签名匹配（精确匹配 only）
- ❌ 不支持 Protocol 属性（仅方法）
- ❌ 不支持 runtime_checkable Protocol（isinstance 运行时检查）

---

## 多语言互操作 / FFI (Multi-Language Interop / FFI)

**xts 实现**：`xlang/bridge/` — HIR 层多语言合并 + 自动跨段链接

**机制**：`.x` 文件用 `#[lang=...]` 段标记分割多种语言代码。编译器通过三阶段流程处理：
Pass 0 轻量签名收集（各前端 Lexer 级扫描顶层函数）→ Pass 1 完整编译（注入跨段签名后各前端正式编译）→ Pass 2 合并+链接（program_merger 合并 HirProgram，cross_linker 绑定 declare 桩到实现）。
ABI 差异通过 `LangId`/`LanguageConfig` 配置驱动，call site 根据被调函数的 `lang_id` 决定是否传 rt 参数。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| LLVM LTO | LLVM IR 层跨文件链接（Link-Time Optimization） | `lib/LTO/LTO.cpp`（`LTO::run()`）、`lib/Linker/IRLinker.cpp`（`IRLinker::linkModuleFlagsMetadata()`）、`lib/LTO/LTOBackend.cpp` |
| GraalVM Polyglot | 运行时多语言切换（Truffle AST 解释器） | `com.oracle.truffle.api.interop.InteropLibrary`（类型转换协议）、`com.oracle.truffle.polyglot/PolyglotLanguageContext.java`（语言上下文管理） |
| Cxx.jl (Julia) | 单文件嵌入 C++ 代码 + Clang JIT 编译 | `src/CxxCore.jl`（`@cxx_str` 宏 → C++ 代码注入）、`src/cxxfun.jl`（C++ 函数调用生成） |
| Swift/ObjC | Bridging Header + 模块映射 | `lib/ClangImporter/ImportDecl.cpp`（Clang 声明导入 Swift AST）、`lib/ClangImporter/ClangImporter.cpp`（bridging header 解析） |
| Terra/Lua | Lua+C 混合编译语言 | `src/terra.cpp`（`terra_compilationunit` C 代码内联编译）、`src/tcompiler.cpp`（LLVM codegen） |

**关键对比要点**：
- **合并层级**：LLVM LTO 在 LLVM IR 层合并（低层，类型信息有限）；GraalVM 在 Truffle AST 层（运行时，有装箱开销）；xlang 在 HIR 层合并（高层，保留语义信息如 RC/ownership/类型完整性）。HIR 层合并的优势：跨语言函数调用可利用类型信息做优化（如内联、常量传播）
- **声明机制**：LLVM 要求 `extern "C"` + 头文件；Swift 需要 Bridging Header（`*-Bridging-Header.h`）；GraalVM 需要 `polyglot.eval()` API。xlang 的 Pass 0 自动收集签名，用户无需手写任何 FFI 声明
- **ABI 适配**：LLVM 各前端独立处理 ABI（无统一配置）；GraalVM 使用 `InteropLibrary` 运行时协议（有类型转换开销）。xlang 使用 `LanguageConfig` SSoT 配置（编译期决策，零运行时开销）
- **轻量签名收集（Pass 0）**：类似 LLVM ThinLTO 的 `ThinLTOModuleSummaryIndex`（模块摘要索引）——先收集跨模块信息，再完整编译。但 LLVM ThinLTO 的摘要在 IR 层（已完整编译），xlang 的 Pass 0 在 Lexer 层（更轻量）

**"工业级"意味着**：
- ✅ 用户无需手写 FFI 声明（declare/extern/bridging header）
- ✅ ABI 差异通过配置驱动，非硬编码（`LangId` + `LanguageConfig` SSoT）
- ✅ call site 根据被调函数的 lang_id 自动适配参数传递（rt 注入）
- ✅ 跨语言函数调用在编译期完全解析，零运行时开销（L1 标量互调）
- ✅ 内存模型统一（TS/Python/C# 共享 RC），跨语言对象传递无 GC 协议转换
- ✅ 分级互操作设计（L1 标量 → L2 对象共享），渐进式实现降低风险
- ❌ 非工业级：跨语言 class/interface 互操作未设计；泛型类型跨段传递未支持

---

## Python AOT 编译 — match/case 结构化模式匹配 (PEP 634 Structural Pattern Matching)

**xts 实现**：`xlang/python/src/parser/stmt.rs:parse_match_stmt` + `xlang/python/src/lower/lower_stmt.rs:lower_match`

**机制**：Python 3.10 `match/case`（PEP 634）解析为 `StmtKind::Match { subject, cases }`，lowering 阶段 desugar 为临时变量 + if/elif/else 链：
- Subject 求值一次到 `_match_tmp`（`register_local` + `LocalDecl`）
- 常量 pattern → `_match_tmp == pattern`（`make_eq_compare` 类型感知比较）
- Guard → `eq_cond AND guard_expr`（`I32And` 组合）
- Wildcard `case _:` → else 分支（`HirStmtKind::Block`）
- Wildcard + guard `case _ if cond:` → guard-only 条件
- `match`/`case` 作为软关键字（`is_soft_keyword`），不影响现有变量名

**Phase 1 scope**：常量 int 模式 + 通配符 + guard。不支持类模式、序列模式、映射模式、OR 模式。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | 线性 `COMPARE_OP` + `POP_JUMP_IF_FALSE` 序列（非 jump table） | `Python/compile.c:compiler_match_stmt`（~line 6200）、`compiler_match_inner`（~line 6300）|
| Mypyc | 计划 if/elif 链降级（WIP） | `mypyc/irbuild/match.py`（尚未合并 mainline） |
| Rust (rustc) | 完整 pattern matrix → decision tree | `compiler/rustc_mir_build/src/build/matches/mod.rs`（`lower_match_tree`） |
| Swift | SIL pattern → switch_enum + 条件分支 | `lib/SILGen/SILGenPattern.cpp`（`PatternMatchEmission`） |

**关键对比要点**：
- **降级策略**：CPython 使用线性比较+跳转（`COMPARE_OP` + `POP_JUMP_IF_FALSE`），等价于 if/elif 链。Rust 使用 pattern matrix → decision tree（完整 PEP 634 需要此算法）。xlang Phase 1 使用 if/elif 链，与 CPython 等价
- **Guard 短路**：CPython 使用 `POP_JUMP_IF_FALSE` 短路求值（pattern 不匹配则跳过 guard）。xlang 使用 `I32And` 非短路（两侧都求值）。Phase 1 scope 下（int 常量 + 简单 guard）差异微乎其微
- **软关键字**：CPython 和 xlang 都将 `match`/`case` 作为软关键字处理（仅在语句起始位置识别），不影响 `match = 1` 等现有代码
- **Pattern 分类**：CPython 有完整的 `MatchValue`/`MatchAs`/`MatchOr`/`MatchSequence`/`MatchMapping`/`MatchClass` 类型系统。xlang Phase 1 将 pattern 作为普通 Expr 处理，仅识别 `Ident("_")` 为 wildcard

**"工业级"意味着**：
- ✅ Subject 只求值一次（临时变量，避免副作用重复执行）
- ✅ 软关键字处理正确（`match`/`case` 可作变量名，不破坏现有代码）
- ✅ Wildcard (`_`) 正确识别为 default 分支
- ✅ Guard 条件与 pattern 匹配正确组合
- ✅ 类型感知比较（I32Eq/F32Eq/F64Eq 按 subject 类型分派）
- ✅ 7 个单元测试覆盖：basic、wildcard、guard、wildcard+guard、no-match、first-wins、single-case
- ❌ 不支持类模式 `case Point(x, y):`（Phase 2+，需 pattern decomposition）
- ❌ 不支持序列模式 `case [a, b, *rest]:`（Phase 2+）
- ❌ 不支持 OR 模式 `case 1 | 2:`（Phase 2+）
- ❌ Guard 非短路求值（Phase 2 可改为嵌套 If）

---

## Python AOT 编译 — String 方法降级 + str() 内建函数 (String Method Lowering)

**xts 实现**：`xlang/python/src/lower/lower_expr.rs:lower_method_call` + `py_to_hir.rs:get_or_insert_string_import`

**机制**：编译期将 Python 字符串方法映射到 xts-runtime String module 的 FFI 导出。使用 `get_or_insert_string_import(op, sig)` 注册 `HirFunc { import_info: { module: "String", name: op } }`，下游 hir_to_midir 通过 `("String", op)` 查表 prelude_sigs.rs 获取 ABI 签名。9 个方法使用 table-driven 无参方法提取 + match arm 有参方法模式。`str()` 内建函数复用 f-string 的 `coerce_to_string()` 路径。

**Phase 1 scope**：upper, lower, strip, lstrip, rstrip, replace, find, startswith, endswith, str()。不支持 split, join, count（Phase 2+）。

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| CPython | C 实现所有 str 方法，bytecode `CALL_METHOD` dispatch | `Objects/unicodeobject.c`（`unicode_upper`/`unicode_lower`/`unicode_strip` 等 ~60 个方法） |
| Mypyc | 编译期映射 str 方法到 C primitive ops | `mypyc/irbuild/str_ops.py`（`str_upper_op`、`str_find_op` 等 `PrimitiveOp` 注册）、`mypyc/primitives/str_ops.py`（C 函数绑定表） |
| Nuitka | 编译期将 str 方法编译为 C 调用节点 | `nuitka/nodes/BuiltinStrNodes.py`（`ExpressionBuiltinStrUpper`/`ExpressionBuiltinStrFind` 等）、`nuitka/codegen/CallCodes.py` |
| C# (xlang/csharp) | `get_or_insert_string_import(op, sig)` 映射到 String module | `xlang/csharp/src/lower/lower_expr.rs:1101-1254`（StartsWith/EndsWith/Replace/IndexOf 等）、`cs_to_hir.rs:2258-2295`（helper） |

**关键对比要点**：
- **映射策略**：Mypyc 使用 `PrimitiveOp` 注册表将 str 方法映射到 C primitive ops（编译期 1:1 映射）。Nuitka 为每个 str 方法创建专门的 AST 节点类（`ExpressionBuiltinStrUpper` 等）。xts 使用 table-driven `STR_NO_ARG_METHODS` 数组 + match arm 模式，与 Mypyc 的 op 注册表概念等价，但更紧凑
- **Runtime 复用**：CPython 在 `unicodeobject.c` 中实现所有方法（~9000 行）。Mypyc 复用 CPython 的 C 实现通过 `PyUnicode_*` API。xts 复用 xts-runtime 的 String module 导出（SSoT: prelude_sigs.rs），不实现任何字符串逻辑
- **SSoT 对齐**：xts 的 `import_info { module: "String", name: op }` 与 prelude_sigs.rs 的 `("String", op)` 精确对应，hir_to_midir 查表解析 ABI。C# 前端使用完全相同的 `get_or_insert_string_import` helper（`cs_to_hir.rs:2258`），跨前端实现一致
- **endswith 语义**：JS `endsWith(searchString, endPosition)` 第三参数是搜索结束位置。Python `str.endswith(suffix)` 搜索整个字符串。xts 传 `length(s)` 作为 endPosition（与 C# 前端 `lower_expr.rs:1183-1202` 相同做法）
- **str() 内建**：Mypyc 使用 `PyObject_Str()` C API。xts 复用 f-string 的 `coerce_to_string()` 路径（I32→__xts_str_from_i32, F64→__xts_str_from_f64, Bool→条件"true"/"false"），无需新增 runtime 导出

**"工业级"意味着**：
- ✅ 9 个方法的 Python→Runtime 映射精确对齐 prelude_sigs.rs（SSoT，零手写 ffi_symbol）
- ✅ table-driven 无参方法提取消除 5 个重复 match arm（DRY）
- ✅ import_cache 防止重复 HirFunc 注册（O(1) HashMap 查表）
- ✅ 所有 9 个测试通过 `interner.resolve(info.name)` 精确验证 import 名称映射正确性
- ✅ str() 内建复用 coerce_to_string（f-string 已验证路径），支持 I32/F64/Bool/String + 空参数
- ✅ endswith 正确传递 length(s) 作为 endPosition
- ✅ Phase 1 scope 在 replace 分支有明确注释（count 参数限制）
- ❌ 不支持 str.replace(old, new, count)（count 参数限制替换次数，Phase 2+）
- ❌ 不支持 split/join/count（需更复杂 lowering，Phase 2+）

---

## 内存分配器 / Per-Thread Slab Cache (Memory Allocator)

**c-lib 实现**：三层 tcmalloc 模型 — `memory/thread_cache.h`, `memory/alloc.h`, `memory/slab.h`, `platform/tls.h`

**行业参考**：

| 项目 | 架构 | 关键文件/模块 |
|------|------|-------------|
| tcmalloc (Google) | ThreadCache → TransferCache → CentralFreeList → PageHeap | `tcmalloc/tcmalloc.cc`, `tcmalloc/thread_cache.cc`, `tcmalloc/transfer_cache.cc`, `tcmalloc/central_freelist.cc` |
| jemalloc (Facebook) | tcache → bin (arena) → extent | `src/tcache.c`, `src/bin.c`, `src/arena.c` |
| musl libc | 简单 bin 分配 + mmap 大块 | `src/malloc/mallocng/malloc.c`, `src/thread/x86_64/clone.s` |
| glibc (ptmalloc2) | arena → bins (fast/small/large/unsorted) | `malloc/malloc.c` (dlmalloc 衍生) |
| mimalloc (Microsoft) | thread-local pages → segment → OS pages | `src/alloc.c`, `src/page.c`, `src/segment.c` |

**关键对比要点**：
- **热路径指令数**：tcmalloc thread cache `pop()` ~5 指令（load + cmp + branch + load next + store）。c-lib `clib_alloc` 热路径同为 ~5 指令：`mov %%fs:0`(1) + `shr`(1) + `SizeClass::pop()`(~3)。jemalloc tcache 约 8-10 指令（多一层 bin 索引）。mimalloc 约 6-8 指令（page-local free list）
- **TLS 访问机制**：tcmalloc/jemalloc 使用 `__thread`/`thread_local`（底层由编译器生成 FS 段访问）。musl libc 在 `clone.s` 中用 `CLONE_SETTLS` 设 FS base，`tcbhead_t.self` 放在 FS:0。glibc NPTL 在 `nptl/pthread_create.c` 中用 `arch_prctl(ARCH_SET_FS)`。c-lib 直接使用 `mov %%fs:0` inline asm + `CLONE_SETTLS`，与 musl 策略一致（freestanding 环境无 `__thread` 支持）
- **批量传输**：tcmalloc `TransferCache::InsertRange(head, tail, count)` 使用固定数组缓存批量传输，batch=32。c-lib `CentralBin::give(head, tail, count)` O(1) 链表拼接，省略了 TransferCache 数组层（对 <16 线程场景差异可忽略）。jemalloc `tcache_bin_flush_small` 批量刷新到 arena bin
- **CentralPool 锁策略**：tcmalloc 使用 `absl::base_internal::SpinLock`，per-bin 粒度。jemalloc `bin->lock` 使用 `malloc_mutex_t`（futex-based）。c-lib 使用自实现 `SpinLock`（`sync/spinlock.h`），per-bin 粒度，与 tcmalloc 一致
- **Overflow/Underflow 阈值**：tcmalloc `kMaxObjectsToMove` 与 batch size 相关，默认 batch=32。c-lib `TC_HIGH_WATER=512`、`TC_TRANSFER_BATCH=32`，与 tcmalloc 参数范围一致
- **Refill 策略**：tcmalloc refill 全部留 thread cache，overflow 时才归还 central。c-lib `alloc_slow` 同策略：`page_alloc(4)` → 全部切片入本地 free list。jemalloc 类似但以 region 为单位
- **线程退出回收**：tcmalloc `ThreadCache::Cleanup()` drain 到 central free list。c-lib `thread_cache_destroy()` → `drain_all_to_central()` + `unregister` + `page_free`。jemalloc `tcache_destroy()` flush 到 arena bin
- **省略的组件**：c-lib 省略了 tcmalloc 的 TransferCache 层（固定数组缓存）和 PageHeap（span 管理/合并）。TransferCache 主要优化高竞争（数百线程）；PageHeap 主要减少 mmap syscall（通过 span 合并复用）。当前阶段 c-lib 定位 <16 线程 + xgc FastAllocator 替代，省略合理

**"工业级"意味着**：
- ✅ 同线程分配/释放零锁零原子操作（per-thread cache 隔离）
- ✅ 热路径 O(1) ~5 指令，冷路径 O(batch) 摊销锁开销
- ✅ 批量传输使用 head+tail 双指针避免 O(n) 遍历（对标 tcmalloc `InsertRange`）
- ✅ TLS 通过 FS 段寄存器实现，单条 `mov` 指令访问（对标 musl/glibc）
- ✅ 线程退出自动 drain 本地缓存到 CentralPool（无泄漏）
- ✅ ThreadRegistry 双向链表管理生命周期，注册/注销均 O(1)
- ✅ `~Thread()` 断言 `!alive()` 防泄漏（对标 `std::thread::~thread()` → `std::terminate()`）
- ✅ 12 个测试覆盖：初始化、16 size class、LIFO 重用、central underflow/overflow、跨线程释放、线程退出回收、4 线程并发压力、生产者消费者、混合 size class、注册表计数、多线程大块 mmap
- ❌ 非 async-signal-safe（同 glibc malloc / tcmalloc / jemalloc，文档已标注）
- ❌ 未实现 TransferCache 固定数组缓存层（<16 线程场景影响可忽略，Phase 2+ 按需添加）
- ❌ 未实现 PageHeap span 管理/合并（大块直接 mmap/munmap，Phase 2+ 按需添加）

---

## 常量表达式求值 (Const Eval — enum initializer)

**xts 实现**：`xts/src/const_eval/expr.rs` — 递归 tree-walk interpreter，对 enum 成员初始化器求值

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| TypeScript | 递归 tree-walk evaluator | `src/compiler/checker.ts` → `evaluate()` 函数 |
| Roslyn (C#) | 编译期常量折叠 | `src/Compilers/CSharp/Portable/Binder/Semantics/Operators.cs` |
| Rust | MIR interpreter | `compiler/rustc_const_eval/src/interpret/operator.rs` |
| GCC | 常量折叠 | `gcc/fold-const.cc` |

**关键对比要点**：
- **求值策略**：TypeScript `evaluate()` 使用递归 tree-walk 对 AST 直接求值（非 bytecode），xts 采用相同策略（`_eval_i64_inner` + `_eval_binary`）
- **短路求值**：TypeScript `evaluate()` 对 `&&`/`||` 实现 JS 语义短路（返回决定结果的操作数原始值，不求值短路分支）；xts 实现相同语义（`_eval_binary` line 197-208）
- **溢出处理**：TypeScript 不做溢出检查（JS number 是 f64，enum 值为 number）；Rust `rustc_const_eval` 有溢出检查（`checked_*` 系列）；xts 使用配置驱动三策略（Trap/Wrap/Saturate），比 TypeScript 更严格，与 Rust 模式一致
- **深度保护**：Rust `rustc_const_eval` 有 `const_eval_limit`；TypeScript 无显式深度限制（受 parser 栈限制）；xts 使用 `const_eval_max_depth` 配置化深度限制
- **布尔语义**：TypeScript 比较返回 `true`/`false`（JS boolean）；C/Rust 比较返回 0/1；xts 返回 0/1 对齐 wasm i32 语义
- **运算符覆盖**：TypeScript `evaluate()` 支持 `+`/`-`/`*`/`/`/`%`/`**`/`<<`/`>>`/`>>>`/`|`/`&`/`^`/`~`/比较/三元/逻辑；xts 支持相同集合（除 `**` 幂运算外）

**"工业级"意味着**：
- ✅ 递归 tree-walk evaluator，与 TypeScript checker.ts evaluate() 架构一致
- ✅ And/Or 短路求值（不求值短路分支，返回 JS 语义原始值）
- ✅ 比较运算符完整覆盖（Eq/Ne/Lt/Le/Gt/Ge）
- ✅ 三元条件表达式（Cond ? then : else）支持嵌套
- ✅ 一元运算符覆盖（Neg/BitNot/Not）
- ✅ 溢出处理配置化（Trap/Wrap/Saturate），比 TypeScript 更严格
- ✅ 递归深度保护（`const_eval_max_depth`）
- ✅ 所有错误路径返回诊断信息（span + ErrorCode + 描述）
- ❌ 不支持 `**` 幂运算（enum 初始化器中极少使用，可按需添加）
- ❌ 不支持浮点常量求值（xts 当前仅 i64 域，按设计）

---
