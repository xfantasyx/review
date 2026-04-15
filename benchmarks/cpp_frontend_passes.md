# 行业对标 — C++ 前端与通用 Pass (C++ Frontend & Generic Passes)

本文件是 BENCHMARKS.md 的子集，包含 C++ 前端特性和通用优化 pass 的对标条目。

---

## C++ 运算符重载解析 (C++ Operator Overloading Resolution)

**xlang/clang 实现**：`xlang/clang/src/sema/expr.rs` — `act_on_binary_expr` 中的 Sema 层重写

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| Clang | OverloadCandidateSet + 完整重载决议 | `lib/Sema/SemaOverload.cpp:CreateOverloadedBinOp` (line ~14200) |
| GCC | cp_build_operator_call + 候选集 | `gcc/cp/call.cc:build_new_op_1` |
| MSVC | 未公开，但支持完整 C++20 重载 | N/A |

**关键对比要点**：
- **候选查找**：Clang 收集所有候选（成员、非成员、ADL、内置），构建 `OverloadCandidateSet`；xlang/clang 当前仅查找 Record scope 内的成员 operator（单候选）
- **Sema 重写策略**：xlang/clang 将 `a + b` 重写为 `Call { Member { a, "operator+" }, [b] }`，复用已有的方法调用 lowering 路径。Clang 使用 `CXXOperatorCallExpr` 专用 AST 节点
- **错误诊断**：Clang 区分 "no viable overloaded operator"、"ambiguous overloaded operator"、"incomplete type"；xlang/clang 区分 `E_NO_OPERATOR_OVERLOAD`（scope 存在但无方法）和 `E_INCOMPLETE_TYPE`（前向声明无 scope）
- **无新 AST 变体**：xlang/clang 的设计选择是零新 ExprKind——通过 Sema 层重写为 Call+Member 复用已有路径，而非 Clang 的专用节点。取舍：简化了 lowering 层（零修改），但牺牲了诊断精度（无法区分显式方法调用和 operator 调用）

**Phase 2 范围限制（已知差异，后续 Phase 扩展）**：
- 不支持非成员 operator（`operator+(A, B)` 自由函数）
- 不支持多候选重载决议（只有单候选查找）
- 不支持 ADL (Argument-Dependent Lookup)
- 不支持隐式转换候选

**"工业级"意味着**：
- ✅ Record 类型 LHS 的 operator 查找正确，重写为方法调用
- ✅ 无 operator 时报 `E_NO_OPERATOR_OVERLOAD` 而非静默 fallthrough
- ✅ 前向声明类型报 `E_INCOMPLETE_TYPE` 而非误导性消息
- ✅ 非 Record 类型不受影响（标准 C 路径）
- ✅ 覆盖所有 18 种 BinOp（+, -, *, /, %, &, |, ^, <<, >>, ==, !=, <, <=, >, >=, &&, ||）
- ✅ 有完整的单元测试覆盖（happy path + error path + edge case）

---

## C++ override/final 验证 (C++ Override Control — CL-0019)

**xlang/clang 实现**：`xlang/clang/src/sema/decl.rs` — `finish_class_def` 中的 Sema 层验证

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| Clang | `CheckOverrideControl` — 遍历方法列表，对每个 override 标记的方法调用 `FindOverriddenMethods`（名字+完整签名匹配），final 方法通过 `CheckIfOverriddenFunctionIsMarkedFinal` 检查 | `lib/Sema/SemaDeclCXX.cpp:3090`（`CheckOverrideControl`）、`lib/Sema/SemaOverload.cpp`（`CheckIfOverriddenFunctionIsMarkedFinal`） |
| GCC | `check_final_overrider` — 在类完成定义时检查 `DECL_FINAL_P` 标志和 `DECL_OVERRIDE_P` 标志，通过 `look_for_overrides` 做名字+签名匹配 | `gcc/cp/class.cc`（`check_final_overrider`）、`gcc/cp/search.cc`（`look_for_overrides`） |
| MSVC | 未公开，但支持完整 C++11 override/final | N/A |

**关键对比要点**：
- **验证时机**：Clang 在 `ActOnFinishCXXMemberSpecification` 中调用 `CheckOverrideControl`；GCC 在 `finish_struct_1` 中调用 `check_final_overrider`；xlang/clang 在 `finish_class_def`（`pop_scope()` 之前）验证——三者均在类定义完成时、base scope 仍可访问时执行
- **匹配方式**：Clang `FindOverriddenMethods` 做名字+完整参数签名+const 限定符匹配（`MemberLookupCriteria`）；GCC 通过 `look_for_overrides` 做名字+签名匹配；xlang/clang `methods_signature_match` 做名字+canonical 参数类型+const 限定符匹配（与 Clang/GCC 等价），签名不匹配报 `E_OVERRIDE_SIGNATURE_MISMATCH`
- **数据结构**：Clang 使用 `CXXMethodDecl::isVirtualAsWritten()` + `overridden_methods_size()`；GCC 使用 `DECL_FINAL_P`/`DECL_OVERRIDE_P` 布尔标志；xlang/clang 使用 `DeclInfo.is_override`/`is_final` 布尔字段（与 GCC 方案等价），`DeclKind::Record.is_final` 表示 final class/struct
- **override implies virtual**：Clang 在 parser 层 (`ParseCXXClassMemberDeclaration`) 将 override/final 隐式标记 virtual；xlang/clang 同样在 parser 层 `let is_virtual = is_virtual || is_override || is_final`
- **invariant 守卫**：Clang 使用 `llvm_unreachable` 在不可达路径；xlang/clang 使用 `debug_assert!` 守卫 parser 层 invariant（override → is_virtual=true）+ `debug_assert_eq!` 守卫 `Scope.bases`/`base_access` parallel vec 长度一致
- **final class**：Clang 在 `ActOnFinishCXXMemberSpecification` 中通过 `CXXRecordDecl::isEffectivelyFinal()` 检查；GCC 在 `finish_struct_1` 中检查 `DECL_FINAL_P`；xlang/clang 在 `begin_class_scope` 中检查 `DeclInfo.is_final` 并发出 `E_FINAL_CLASS_INHERIT`——时机等价（base scope 注册前检查）
- **协变 access specifier**：Clang `SemaOverload.cpp:CheckOverridingFunctionReturnType` 调用 `CheckBaseClassAccess` 验证 derived-to-base 转换可访问性；xlang/clang 通过 `Scope.base_access` parallel vec + `is_public_base_of_scope` 递归检查继承链每层均为 public，失败发出 `E_COVARIANT_ACCESS`（区分 TypeMismatch/AccessViolation 的 `CovariantResult` 枚举）——功能等价，Clang 更通用（支持 friend/protected 可达性分析）

**剩余差异（后续扩展）**：
- 协变 access 仅检查 public 路径，不支持 friend/protected 可达性分析（Clang `CheckBaseClassAccess` 更通用）
- virtual 继承标记（`is_virtual: bool` in `BaseSpec`）已有 AST 字段但未在 scope 注册时使用

**"工业级"意味着**：
- ✅ `override` 无基类匹配 → `E_OVERRIDE_NO_MATCH` 诊断（含方法名）
- ✅ `override` 签名不匹配 → `E_OVERRIDE_SIGNATURE_MISMATCH` 诊断（含方法名）
- ✅ 覆盖 `final` 方法 → `E_FINAL_OVERRIDE` 诊断（仅签名匹配时触发，含方法名）
- ✅ 多层继承间接 override/final 检查（递归搜索 scope.bases，depth bound = 32）
- ✅ C++ [class.virtual]p7 协变返回类型（Pointer/Reference/值类型 + cv-qualifier + 继承关系验证）
- ✅ C++ [class.virtual]p7 协变 access specifier 验证（`E_COVARIANT_ACCESS` 区分 access violation vs type mismatch）
- ✅ C++ [class]p3 final class/struct 支持（parser + sema + `E_FINAL_CLASS_INHERIT`）
- ✅ override/final implies virtual 在 parser 层强制保证
- ✅ debug_assert 守卫 invariant，防止未来修改破坏 parser → sema 约定
- ✅ 与 CL-0016 (const) / CL-0017 (static) 形成统一的 DeclInfo 布尔字段范式
- ✅ 20 个测试覆盖：parser(4) + sema(3) + lowering(2) + override签名(5) + final class(4) + covariant access(2)，含正路径和错误路径

---

## C++ using 声明 + using namespace 指令 (C++ Using Declarations — CL-0020)

**xlang/clang 实现**：`xlang/clang/src/sema/decl.rs` — `act_on_using_decl` + `act_on_using_namespace_directive`，`xlang/clang/src/sema/lookup.rs` — `lookup_ordinary`/`lookup_tag` 扩展 using-directives 搜索

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| Clang | `ActOnUsingDeclaration` — 解析 qualifier chain，通过 `LookupQualifiedName` 在目标 scope 查找名字，将 `UsingShadowDecl` 注入当前 DeclContext；`ActOnUsingDirective` — 将 `UsingDirectiveDecl` 添加到 DeclContext 的 udir 列表，unqualified lookup 通过 `CppNamespaceLookup` 递归搜索 | `lib/Sema/SemaDeclCXX.cpp:9940`（`ActOnUsingDeclaration`）、`lib/Sema/SemaDeclCXX.cpp:8520`（`ActOnUsingDirective`）、`lib/Sema/SemaLookup.cpp`（`CppNamespaceLookup`） |
| GCC | `do_class_using_decl` / `finish_nonmember_using_decl` — 解析 qualifier 后通过 `lookup_qualified_name` 查找，创建 `USING_DECL` 节点；`do_using_directive` — 将目标 namespace 添加到当前 scope 的 using-directives 链表，`lookup_using_namespace` 做 transitive 搜索 | `gcc/cp/name-lookup.cc`（`do_using_directive`、`lookup_using_namespace`）、`gcc/cp/decl2.cc`（`do_class_using_decl`） |

**关键对比要点**：
- **using 声明注入方式**：Clang 创建 `UsingShadowDecl`（shadow 节点，保留原 decl 的 DeclContext 信息）；GCC 创建 `USING_DECL` 树节点；xlang/clang 直接 `declare_name(current_scope, name, found_decl_id)` 注入原 DeclId（无 shadow 层）——Phase 2 简化版，行为等价但不保留来源 DeclContext
- **using namespace 数据结构**：Clang 使用 `DeclContext::udir_range()` 存储 `UsingDirectiveDecl` 列表；GCC 使用链表 `DECL_NAMESPACE_USING`；xlang/clang 使用 `Scope.using_namespaces: Vec<ScopeId>` 直接引用目标 namespace scope——更轻量
- **查找集成**：Clang `CppNamespaceLookup` 递归搜索 using-directives（transitive，含环检测 `visited` 集合）；GCC `lookup_using_namespace` 同样 transitive；xlang/clang 在 `lookup_ordinary`/`lookup_tag` 每层 ancestor 检查 `using_namespaces`（非递归/非 transitive）——Phase 2 limitation
- **Ambiguity 检测**：Clang 收集所有候选到 `LookupResult` 集合，多候选时报 ambiguity；GCC 类似；xlang/clang first-found wins（无 ambiguity 检测）——Phase 2 limitation
- **tag 注入**：Clang 的 using 声明会同时注入 tag namespace（通过 `UsingShadowDecl` 代理）；xlang/clang 在 `act_on_using_decl` 中对 Record/Enum 类型同时调用 `declare_tag` 注入——行为等价
- **namespace 两阶段 scope**：与 Clang `ActOnStartNamespaceDef`/`ActOnFinishNamespaceDef` 和 GCC `push_namespace`/`pop_namespace` 对称，xlang/clang 采用 `begin_namespace_scope`/`finish_namespace_def` 两阶段模式，inner decls 在 namespace scope 内解析

**Phase 2 范围限制（已知差异，后续扩展）**：
- 不支持 transitive using-directives（`namespace A { using namespace B; }; using namespace A;` 不搜索 B）
- 不支持 ambiguity 检测（两个 namespace 有同名 → first-found wins）
- 不支持 `using T = int;` 类型别名（需检测 `=` 并路由到 typedef）
- 不支持 `UsingShadowDecl` 来源追踪

**"工业级"意味着**：
- ✅ `using N::x;` 将名字注入当前 scope（ordinary + tag namespace for Record/Enum）
- ✅ `using namespace N;` 使 namespace 内所有名字在 unqualified lookup 中可见
- ✅ 支持嵌套 qualifier chain（`using A::B::x;`、`using namespace A::B;`）
- ✅ namespace 两阶段 scope 修复：inner decls 在 namespace scope 内解析，qualified lookup `N::x` 正确工作
- ✅ 本地名字遮蔽 using-directive 导入的名字（符合 C++11 [namespace.udir]/1）
- ✅ 错误路径完整：`E_USING_UNDECLARED`（名字不存在）、`E_USING_NOT_NAMESPACE`（非 namespace 目标）
- ✅ 语义准确的 `DeclInfoKind::Using` 标记 using 声明 AST 节点
- ✅ lowering 跳过 UsingDecl/UsingNamespaceDirective（纯 sema 层构造，无 HIR 表示）
- ✅ 17 个测试覆盖：scope(2) + sema(6) + lookup(3) + parser(5) + lowering(1)，含正路径和错误路径

---

## C++ 模板实例化 (C++ Template Instantiation — CL-0023/CL-0024/CL-0025)

**xlang/clang 实现**：`xlang/clang/src/sema/decl.rs` — `finish_template_decl` + `instantiate_class_template` + `instantiate_function_template` + `finish_partial_specialization` + `finish_explicit_specialization`，`xlang/clang/src/sema/mod.rs` — `class_full_spec_records` HashMap（CL-0025: `(DeclId, String) → DeclId` 映射全特化 Record scope），`xlang/clang/src/parser/decl.rs` — `parse_template_declaration` + `parse_template_argument_list` + `parse_partial_specialization` + `parse_partial_spec_patterns` + `parse_class_explicit_specialization`（CL-0025: 90 行，解析 `template<> class Foo<int> { ... }`），`xlang/clang/src/lower/c_to_hir.rs` — `match_partial_spec` + `select_best_class_template` + `instantiate_partial_spec_class` + `register_class_full_specs`（CL-0025: 预注册全特化 struct type + method bodies）

**机制**：AST 层存储模板原型（`template_func_meta` / `template_class_meta` HashMap），每次遇到模板实例化 `Foo<int, char>` 时按需触发：
- **函数模板**：`instantiate_function_template` 深拷贝 AST 函数体，将类型参数（`TemplateParamType(index)` → 具体类型）替换后重新走 sema + lowering
- **类模板**：`instantiate_class_template` 深拷贝 Record AST（字段、方法、构造函数），类型替换后重新走 `begin_class_scope` + `finish_class_def`
- **成员函数模板**：类内 `template<typename T, typename U> T method(U val)` — parser 识别类内模板声明，sema 在 `finish_template_decl` 中注册 `CxxMethod` 模板元数据，调用点 `obj.method<int, char>(val)` 触发实例化
- **显式特化（函数）**：`template<> int foo<int>(int x)` — `finish_explicit_specialization` 验证参数计数匹配，特化函数优先于泛型版本
- **类全特化（CL-0025）**：`template<> class Box<int> { int a; int b; int sum() { return a+b; } };` — 类全特化可定义完全不同的成员列表、方法体。4 层管线：(1) Parser `parse_class_explicit_specialization` 解析 `template<> class/struct Name<Args> { body };` 语法；(2) Sema `finish_explicit_specialization` 注册 `class_full_spec_records: HashMap<(DeclId, String), DeclId>` 将 `(tmpl_decl_id, mangled_args_key)` 映射到全特化 inner Record DeclId，TemplateId 实例化时先查此 HashMap 路由 `template_inst_origin` 到全特化 scope（不同成员列表），未命中才回退主模板 scope；(3) Lowering `register_class_full_specs` 在 pre-instantiation 前预注册全特化 struct type + method bodies，写入 `template_class_cache`/`template_class_methods_cache`/`template_class_source_decl_cache`；(4) 实例化时 dedup 路径命中全特化 cache，直接复用已注册的 struct 和 method_lookup
- **非类型模板参数**：`template<int N> int mul(int x) { return x * N; }` — parser 解析 `TemplateParamKind::NonType { name, ty }`，sema 分配 `DeclId` 并存入 `TemplateParam.decl_id`；调用点 `mul<6>(7)` 通过 `TemplateArg::Expr` 传递常量值，生成 `ExprKind::TemplateCallExplicit { nontype_args: Vec<(u32, i64)> }`；lowering 层将非类型参数注入 `constexpr_map`（`DeclId → ConstexprVal::Int(val)`），模板体内 `DeclRef(N)` 自动折叠为常量——零新 IR 节点，复用已有 constexpr 求值路径
- **偏特化（partial specialization）**：`template<typename T> class Pair<T, int> { ... }` — parser 通过前瞻检测 `class/struct Ident Lt` 模式区分偏特化与普通模板声明；sema 在 `finish_partial_specialization` 中注册 `PartialSpecClassMeta`（patterns + params + inner record）到 `partial_spec_class_meta` HashMap；lowering 层 `select_best_class_template` 对每个候选偏特化调用 `match_partial_spec` 做递归 HirTy 模式匹配（支持 `Param`/`Fixed`/`Pointer` 三种 pattern），按 Fixed 数量排序选择最特化版本；选中后 `instantiate_partial_spec_class` 使用 pattern bindings 做类型替换实例化。选择优先级：全特化（cache hit）> 偏特化 > 主模板
- **去重**：`monomorph_cache: HashMap<String, DeclId>` 基于 mangled name（含类型参数+非类型值）去重，每个唯一实例化只编译一次

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Clang | AST 层 `ClassTemplateDecl` + `FunctionTemplateDecl` 存储模板，`Sema::InstantiateClass` 递归替换 `TemplateArgument`，使用 `LocalInstantiationScope` 管理参数映射 | `lib/Sema/SemaTemplateInstantiate.cpp`（`InstantiateClass`）、`lib/Sema/SemaTemplateInstantiateDecl.cpp`（`InstantiateFunctionDefinition`）、`lib/AST/DeclTemplate.cpp` |
| GCC | TREE 层 `TEMPLATE_DECL` + `FUNCTION_DECL` 存储模板，`tsubst` 递归类型替换，`instantiate_decl` 触发实例化，`register_specialization` 去重 | `gcc/cp/pt.cc`（`tsubst`、`instantiate_decl`、`register_specialization`） |
| MSVC | 延迟实例化（lazy instantiation），模板解析为"待实例化模板"（pending template），首次使用时触发，去重通过 COMDAT + linker 协同 | MSVC 内部实现（非开源），策略记录在 `docs.microsoft.com/cpp/cpp/templates-cpp` |

**关键对比要点**：
- **模板存储**：Clang 使用 `ClassTemplateDecl`/`FunctionTemplateDecl` 专用 AST 节点，持有 `TemplateParameterList`；GCC 使用通用 `TEMPLATE_DECL` 树节点；xlang/clang 使用 `template_func_meta`/`template_class_meta` HashMap 存储类型参数名列表 + 内部 DeclId——更轻量，无需专用 AST 节点
- **类型替换**：Clang `TreeTransform<>::TransformType` 递归遍历类型树替换 `SubstTemplateTypeParmType`；GCC `tsubst` 递归替换 `TEMPLATE_PARM_INDEX`；xlang/clang 在 `types.rs` 层通过 `TemplateParamType(index)` → `canonical_type` 映射替换——替换粒度更粗（全 body 重新 sema），但实现更简单
- **实例化时机**：Clang/GCC 支持延迟实例化（declaration 不实例化，definition 首次使用时实例化）；xlang/clang 当前立即实例化（eager）——Phase 2 简化版，无延迟实例化的编译速度优化
- **去重机制**：Clang 通过 `ClassTemplateSpecializationDecl` + `FoldingSetNode` 做精确去重；GCC 通过 `register_specialization` + `hash_table`；xlang/clang 基于 mangled name 字符串去重（`monomorph_cache`）——正确但匹配精度略低（依赖 mangling 的唯一性）
- **显式特化与偏特化**：三者均支持完整特化 `template<>`；Clang `ClassTemplatePartialSpecializationDecl`（`lib/AST/DeclTemplate.cpp`）和 GCC `most_specialized_partial_spec`（`gcc/cp/pt.cc`）均通过模式匹配+偏序选择最特化版本；xlang/clang 使用 `PartialSpecPattern`（`Param`/`Fixed`/`Pointer`）做递归 HirTy 匹配 + Fixed 计数排序选择——行为等价，支持 same-type 约束（`<T,T>`）、fixed-type 约束（`<T,int>`）、pointer 模式（`<T*>`）、多偏特化共存；Clang/GCC 还支持 SFINAE / `enable_if` / concepts，xlang/clang 尚不支持
- **类全特化 scope 路由（CL-0025）**：Clang 通过 `ClassTemplateSpecializationDecl`（继承 `CXXRecordDecl`）直接持有特化的成员列表，`getSpecializedTemplate()` 回指主模板，实例化时 `Sema::InstantiateClass` 检测到全特化后跳过替换直接使用特化 DeclContext（`lib/Sema/SemaTemplateInstantiate.cpp:2600+`）；GCC 通过 `register_specialization`（`gcc/cp/pt.cc:1200+`）注册特化到 `DECL_TEMPLATE_SPECIALIZATIONS` 链表，`lookup_template_class` 遍历链表查找精确匹配；xlang/clang 使用 `class_full_spec_records: HashMap<(DeclId, String), DeclId>` 在 Sema 层做 O(1) 查找（key = mangled args），TemplateId 解析时先查此 HashMap 将 `template_inst_origin` 路由到全特化 Record scope，未命中才回退主模板——比 GCC 链表遍历更高效（O(1) vs O(n)），比 Clang 继承体系更轻量（无需专用 AST 节点层次）；lowering 层 `register_class_full_specs` 在 pre-instantiation 前统一预注册全特化 struct type + methods，确保实例化时 dedup 路径直接命中 cache
- **成员函数模板**：Clang `InstantiateFunctionDefinition` 处理类内模板方法，包括 `this` 指针的隐式参数传递；xlang/clang 在 `instantiate_function_template` 中复用 CxxMethod 的 `this` 参数处理——行为等价
- **多类型参数**：三者均支持任意数量的类型参数；xlang/clang 已验证 2 参数（`<T,U>`）和 3 参数（`<T,U,V>`）——通过 E2E 测试验证
- **非类型模板参数**：Clang 使用 `SubstNonTypeTemplateParmExpr` AST 节点在模板体内替换非类型参数引用，支持任意常量表达式（`constexpr`）；GCC `tsubst` 递归替换 `TEMPLATE_PARM_INDEX` 节点（类型+非类型统一路径）；xlang/clang 通过 `constexpr_map` 注入 `DeclId → ConstexprVal::Int(val)`，模板体 lowering 时 `DeclRef` 查 `constexpr_map` 自动折叠为常量——零新 IR 节点，比 Clang 的 `SubstNonTypeTemplateParmExpr` 更轻量（无需专用 AST 替换节点）；当前仅支持整型常量，Clang/GCC 还支持指针/引用/浮点（C++20）

**剩余差异（已知限制，后续扩展）**：
- 变参函数模板仅支持基本类型 pack（int/double 等），不支持指针/结构体类型的 pack 展开
- 不支持 SFINAE / `enable_if` / concepts
- 不支持延迟实例化（当前 eager，不影响正确性但影响编译速度）
- 不支持模板模板参数（`template<template<typename> class T>`）

**"工业级"意味着**：
- ✅ 函数模板、类模板、成员函数模板三种模板形式全部支持
- ✅ 多类型参数支持（2 参数 `<T,U>` 和 3 参数 `<T,U,V>` 均通过 E2E 验证）
- ✅ 异构类型参数正确工作：int/char/long/double 四种类型交叉组合均通过 E2E 验证
- ✅ 显式特化完整支持（`template<>` + 参数计数验证 + 隐式推导路由到特化版本）
- ✅ 每个唯一实例化只编译一次（mangled name 去重）
- ✅ 类型参数数量不匹配时产生清晰诊断（`E_TEMPLATE_ARG_COUNT_MISMATCH`）
- ✅ 成员函数模板正确处理 `this` 指针 + 字段访问 + 类型 cast
- ✅ 同一模板不同类型组合的多实例化正确工作（`<int,char>` + `<int,long>` 共存）
- ✅ 非类型模板参数完整 E2E 支持（`template<int N>`）：整型常量、负值、零值、混合参数 `<typename T, int N>`、多非类型参数 `<int A, int B>` 均通过 E2E 验证；`constexpr_map` 注入模式零新 IR 节点
- ✅ 非类型参数 mangling 正确区分不同常量值（`mul<6>` vs `mul<7>` 生成不同符号）
- ✅ 类模板偏特化完整支持：`PartialSpecPattern` 四种模式（`Param`/`Fixed`/`Pointer`/`Reference`）递归匹配 + 嵌套 pointer（`T**`/`T***`）+ 引用（`T&`/`T*&`）+ Fixed 计数偏序选择 + same-type 约束（`<T,T>`）+ unsigned fixed type + 歧义诊断（`E_PARTIAL_SPEC_AMBIGUOUS`）+ O(1) 反向索引查找基模板
- ✅ 偏特化 vs 主模板正确路由（non-matching args 回退主模板，matching args 走偏特化）
- ✅ 偏特化去重复用主模板 mangled name 机制（同类型参数只实例化一次）
- ✅ 偏特化错误路径覆盖：基模板不存在（`E_PARTIAL_SPEC_BASE_NOT_FOUND`）、模式数量不匹配（`E_PARTIAL_SPEC_PATTERN_COUNT_MISMATCH`）
- ✅ 类全特化（CL-0025）完整支持：`template<> class Box<int> { ... }` — 全特化可定义完全不同的成员列表和方法体（如主模板有 `val` 而全特化有 `a, b`）
- ✅ 类全特化 Sema scope 路由正确：`class_full_spec_records` O(1) HashMap 查找，TemplateId 解析时自动路由到全特化 Record scope 的成员列表
- ✅ 类全特化 vs 偏特化 vs 主模板三级选择优先级正确：全特化（cache hit）> 偏特化 > 主模板
- ✅ 类全特化 dedup 正确：相同全特化实例化多次只生成一个 struct type（`template_class_cache` mangled name 去重）
- ✅ 类全特化 lowering 预注册正确：`register_class_full_specs` 在 pre-instantiation 前统一注册 struct + methods，Pass 2.2 正确 lower 全特化方法体（CxxMethod/Constructor/Destructor）
- ✅ 类全特化错误路径完整：非模板名上 `template<>` 产生诊断，参数计数不匹配产生诊断
- ✅ 变参函数模板基本支持（`template<typename... Args> int f(Args... args)`）：AST `VariadicType`/`is_pack` + parser ellipsis + sema `has_variadic` 参数松弛 + lowering `expand_variadic_params` pack 展开 + `sizeof...(Args)` constexpr 注入 + `deduce_hir_types` 变参感知推导
- ✅ 变参类模板支持（`template<typename T, typename... Args> class Holder { T val; }`）：Sema `TemplateClassMeta.has_variadic` 参数数验证松弛 + lowering `TemplateClassInfo.variadic_index` + `instantiate_primary_class_template` 变参感知 type_param_subst 展开（V1: 固定参数 + 变参尾包模式）
- ✅ 93 个模板测试覆盖：函数模板(10+) + 类模板(12) + 成员函数模板(11, 含 8 个异构类型) + 显式特化(6) + 非类型模板参数(10, 含负值/零值/混合参数/多非类型参数/交错参数) + 偏特化(19, 含 fixed-type/same-type/vs-primary/struct/method/dedup/multi-field/three-params/two-partials/unsigned/nested/error-paths/pointer-pattern/nested-pointer/reference/pointer-vs-primary) + 类全特化(10) + 变参函数模板(6, 含 single-arg/dedup/mixed-fixed-pack/fixed-param-only/expression/different-type) + 变参类模板(8, 含 basic/empty-pack/2-pack/3-pack/method/dedup/two-fixed+pack/struct/different-instantiations)

---

## C++ Parser 歧义消解 (C++ Parser Disambiguation)

**xlang/clang 实现**：`xlang/clang/src/parser/mod.rs`（`at_declaration_start()`）、`xlang/clang/src/parser/ty.rs`（`apply_postfix_cv()`、`eat_gt_or_split_gtgt()`）、`xlang/clang/src/sema/expr.rs`（`is_qualified_value()`/`is_qualified_type()`）

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Clang | Tentative parsing + backtrack（`isCXXDeclarationSpecifier()` → 试探解析，失败回滚）| `clang/lib/Parse/ParseTentative.cpp`（`isCXXDeclarationSpecifier`、`isCXXTypeId`）、`clang/lib/Parse/ParseTemplate.cpp`（`ParseTemplateArgumentList`、right-angle bracket `RAngleLoc` 栈） |
| GCC | Semantic lookahead（`cp_parser_expression_statement_p()` 预扫描 token stream + `cp_parser_declarator()` 投机解析）| `gcc/cp/parser.cc`（`cp_parser_primary_expression`、`cp_parser_simple_type_specifier`）|
| MSVC | 内部实现（非开源），策略类似 Clang tentative parsing | — |

**关键对比要点**：
- **Cast 歧义消解**（`(Type)expr` vs `(expr)`）：Clang 使用 `isCXXTypeId()` 试探解析（`ParseTentative.cpp:364`）+ 回滚；GCC 使用 `cp_parser_expression_statement_p` 语义预扫描。xlang/clang 使用 **semantic lookahead**（`is_qualified_value()`/`is_qualified_type()` 查 Sema scope table），与 GCC 策略同级——更轻量但依赖 sema 在 parser 阶段可用
- **C++11 右尖括号拆分**（`>>` → `>` + `>`）：Clang 使用 `RAngleLoc` 栈追踪所有模板 `<` 的位置，遇到 `>>` 时查栈确认拆分（`ParseTemplate.cpp:1074`）；支持任意深度嵌套。xlang/clang 使用 `pending_gt: bool` 单比特状态——仅支持 2 层嵌套（对 c-lib 足够，`HashMap<K, Vector<V>>` 为最深场景）
- **Postfix cv-qualifiers**（`T const&`）：Clang 在 `ParseDeclarationSpecifiers()` 中统一处理前后置 cv（`ParseDecl.cpp:3721`），不区分位置。xlang/clang 使用 `parse_type_spec()` → `parse_type_spec_inner()` + `apply_postfix_cv()` wrapper 后处理模式，与 Swift Parser `parseTypeQualifier()` 策略类似

**"工业级"意味着**：
- ✅ Cast vs paren-expr 歧义正确消解（qualified name 查 sema 确认 type/value）
- ✅ C++11 `>>` 拆分支持嵌套模板参数（`static_cast<Vec<int>&&>` 正确解析）
- ✅ 后置 const/volatile 在所有带 quals 字段的 TypeSpec 变体上正确应用
- ✅ 析构调用 `->~T()` / `.~T()` 正确识别（不与位取反混淆）
- ✅ 27+ RC 诊断测试覆盖全部歧义场景
- ✅ CL-0052: `const/volatile` + qualified-name 正确解析（`const clib::usize*`）
- ✅ CL-0052: address-of reference 透明性（`&ref_var` → `T*` 而非 `T&*`）
- ✅ CL-0053: `(Class::STATIC_FIELD)` 正确识别为值表达式而非 C-style cast（`is_qualified_value` 覆盖 `DeclInfoKind::Field`）

---

## C++ DeclSpec cv-qualifier + Qualified Name 解析 (CL-0052)

**xlang/clang 实现**：`xlang/clang/src/parser/ty.rs`（`parse_type_spec_inner()` CL-0052 分支）、`xlang/clang/src/sema/mod.rs`（`resolve_type_spec` Qualified quals 合并）、`xlang/clang/src/sema/expr.rs`（`act_on_unary_expr` AddrOf reference 透明化）

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Clang | `ParseDeclarationSpecifiers()` 消费 cv-qualifiers 后检查 annotated tokens（含 qualified names）；`CreateBuiltinUnaryOp()` 中 addr-of 操作数已被 reference-to-value decay | `clang/lib/Parse/ParseDecl.cpp`（`ParseDeclarationSpecifiers`）、`clang/lib/Sema/SemaExpr.cpp`（`CreateBuiltinUnaryOp` UO_AddrOf 分支） |
| GCC | `cp_parser_decl_specifier_seq()` 消费 cv-qualifiers 后通过 `cp_parser_type_specifier()` 处理 qualified names；`build_unary_op()` 对 reference 类型操作数自动 strip reference | `gcc/cp/parser.cc`（`cp_parser_decl_specifier_seq`）、`gcc/cp/typeck.cc`（`build_unary_op` ADDR_EXPR 分支） |

**关键对比要点**：
- **cv-qualifier + qualified name 时序**：Clang 在 `ParseDeclarationSpecifiers()` 内部循环中同时处理 cv-qualifiers 和 type-specifiers（包括 qualified names），不存在时序问题。xlang/clang 的 `parse_decl_specifiers()` 先消费 cv-qualifiers 后返回，`parse_type_spec_inner()` 需在调用后额外检测 `Ident + ColonColon` 模式——CL-0052 添加了此检测。
- **address-of reference 透明性**（C++ [expr.unary.op]p3）：Clang 在表达式求值阶段自动执行 lvalue-to-rvalue conversion（`ImplicitCastExpr<LValueToRValue>`），reference 类型在到达 `CreateBuiltinUnaryOp` 前已被 decay。xlang/clang 不使用隐式 cast，因此在 `act_on_unary_expr` 的 AddrOf 分支中手动调用 `canonical()` 检查 `Type::Reference`，提取 pointee 后 `pointer_to(pointee)`。效果等价。
- **quals 分层传播**：Clang 的 `DeclSpec` 持有 cv-qualifiers，`Declarator` 持有 pointer/reference qualifiers，最终在 `GetDeclSpecTypeForDeclarator()` 中合并。xlang/clang 类似：parser 在 `Qualified { quals }` 外层存储 cv-qualifiers，sema 在 `resolve_type_spec` 底部统一合并到 `QualType`。

**"工业级"意味着**：
- ✅ `const N::T*`、`volatile N::T*`、`const volatile N::T*` 三种 cv-qualifier 组合在参数列表中正确解析
- ✅ `&ref_var` 对 reference 类型变量取地址产生 `T*`（非 `T&*`），符合 C++ [expr.unary.op]p3
- ✅ Qualified type 的 cv-qualifiers 在 sema 层正确合并到 QualType（不丢失 const/volatile）
- ✅ 5 个测试覆盖：const/volatile/const-volatile qualified-name 参数 + addr-of reference + c-lib runtime_state.cpp 集成

---

## 聚合标量替换 (SROA — Scalar Replacement of Aggregates)

**xts 实现**：SROA + 跨块 mem2reg — `xts/src/midir/_opt/passes/sroa.rs`

**机制**：将不逃逸的 HeapAlloc 的字段访问（HeapFieldGet/Set）替换为标量值。通过 def-use 图遍历 alloc 的使用点，验证逃逸检测后，根据使用点分布选择提升路径：
- **单块路径**：alloc + 所有字段访问在同一块内 → 按程序顺序直接替换（无需 φ）
- **跨块路径（mem2reg）**：字段访问跨多块 → 5 阶段 SSA construction：
  - Phase 0: 创建字段零初始值
  - Phase 1: Cooper-Harvey-Kennedy DF + IDF 迭代插入 block arguments（含单 store 快速路径跳过 DF）
  - Phase 2: RPO 重命名（idom 继承，Vec<ValueId> O(F) memcpy 替代 BTreeMap clone）
  - Phase 3: 填充终结器 branch args（覆盖 Br/BrIf/Switch/Invoke/Throw 全部 7 种 Terminator）
  - Phase 4: 批量替换和删除

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | SROA (mem2reg + alloca splitting) | `lib/Transforms/Scalar/SROA.cpp`（`isAllocaPromotable` + `promoteAllocas`）；`lib/Transforms/Utils/PromoteMemoryToRegister.cpp`（DF + IDF + RPO rename） |
| GCC | SRA (scalar replacement of aggregates) | `gcc/tree-sra.cc`（`analyze_access_subtree` + `sra_modify_function_body`） |
| Cranelift | 无独立 SROA（通过 egraph 间接优化） | N/A |
| Java HotSpot | Escape Analysis + Scalar Replacement | `src/hotspot/share/opto/macro.cpp`（`eliminate_allocate_node`） |

**关键对比要点**：
- **使用点分析**：LLVM 通过 `isAllocaPromotable` 遍历 alloca 的 use-chain 判断可提升性；xts 使用 `DefUseGraph.uses_of(alloc_value)` 实现等价的 O(uses) 遍历（而非 O(n) 全局扫描）
- **跨块 SSA construction**：LLVM `PromoteMemoryToRegister.cpp` 使用 Cooper-Harvey-Kennedy Dominance Frontier + IDF 迭代插入 φ 节点，RPO 重命名从 idom 继承值；xts 实现了等价算法，差异在于使用 MidIR block arguments 替代 φ 节点（与 Cranelift/MLIR 一致）
- **单 store 优化**：LLVM `PromoteSingleStore` 跳过仅有 1 个 store 的 alloca 的 DF 计算；xts 等价实现 `needs_phi` 过滤器，去重后仅 1 个 def block 的字段跳过 IDF
- **初始值策略**：LLVM 使用 `undef` 值作为未初始化字段的初始值；xts 使用零值（ConstI32(0) 等），更保守但语义明确（JS 语义下字段默认为零值）
- **数据结构**：LLVM RPO rename 使用 `DenseMap` + `IncomingVals` 栈；xts 使用 `Vec<ValueId>` + `offset_to_idx` 索引映射，per-block clone 为 O(F) memcpy
- **collect-then-apply**：LLVM SROA 也使用先收集后应用的模式（`rewritePartition`），避免遍历期间修改 IR。xts 的模式与此一致

**"工业级"意味着**：
- ✅ 通过 def-use 图分析使用点（O(uses) 而非 O(n) 全局扫描）
- ✅ 逃逸检测覆盖：指令使用（UserCall 等）+ 终结器使用（Return/Br args）
- ✅ 跨块 mem2reg：Cooper-Harvey-Kennedy DF + IDF + RPO rename，与 LLVM PromoteMemoryToRegister 等价
- ✅ 单 store 快速路径：跳过单 def block 字段的 DF/IDF 计算（LLVM PromoteSingleStore 等价）
- ✅ Vec<ValueId> per-block tracking：O(F) memcpy clone 替代 BTreeMap O(F log F) 堆分配
- ✅ 全部 7 种 Terminator 分支参数填充（Br/BrIf/Switch/Invoke/Throw/Return/Trap）
- ✅ collect-then-apply 模式避免遍历期间修改 IR
- ✅ RC 操作（retain/release）随 alloc 一起清理
- ✅ 有 22 个 MidIR 单元测试覆盖单块（12）+ 跨块（10：diamond/loop/nested loop/partial store/multi-field/RC/escape/fast-path/self-loop）

---

## 指令合并 / 窥孔优化 (InstCombine / Peephole Optimization)

**xts 实现**：`xts/src/midir/_opt/passes/inst_combine.rs` — collect-then-apply 两阶段模式

**机制**：遍历所有指令收集 `Simplification` 记录（Phase 1），然后批量应用（Phase 2）。支持代数恒等式（`x+0=x`、`x*1=x`、`x*0=0`）、强度削减（`Mul(x,2^n)→Shl(x,n)`、`DivU(x,2^n)→ShrU(x,n)`、`x*-1→-x`、`x*(2^n±1)→(x<<n)±x`）、**magic number 常量除法**（`DivI32/DivUI32/RemI32/RemUI32(x,d)→imul+shift`，Granlund-Montgomery 1994）、**有符号 pow2 除法**（`DivI32(x,2^n)→bias+ShrSI32`，round-toward-zero 校正）、比较简化（`x==x→true`、`x!=x→false`）、连续 Cast 折叠（互逆 no-op 对消除）。

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | InstCombine (多遍 worklist) | `lib/Transforms/InstCombine/InstCombineMulDivRem.cpp`（Mul/Div 恒等式+强度削减+magic number 常量除法 `visitSDiv`/`visitUDiv`）、`lib/Support/APInt.cpp`（`APInt::magic()`/`APInt::umagic()` Granlund-Montgomery 算法）、`lib/CodeGen/SelectionDAG/TargetLowering.cpp`（`BuildSDIVPow2`/`BuildExactSDIV` 指令序列生成）、`InstCombineCasts.cpp`（Cast 折叠 `isEliminableCastPair()`）、`InstCombineAddSub.cpp`（Add/Sub 恒等式） |
| GCC | match.pd (声明式模式匹配) | `gcc/match.pd`（`x * -1 → -x`、`(T1)(T2)x → x` 符号互逆、`x * 2^n → x << n`）、`gcc/tree-ssa-forwprop.cc`（前向传播+简化） |
| Cranelift | egraph-based rewrite rules | `cranelift/codegen/src/opts/algebraic.isle`（代数恒等式用 ISLE DSL 声明） |

**关键对比要点**：
- **模式匹配方式**：LLVM 使用手写 C++ visitor（`visitMul()`、`visitCast()` 等），GCC 使用 `match.pd` DSL 生成 pattern matcher，Cranelift 使用 ISLE DSL。xts 使用 Rust match 手写，与 LLVM visitor 等价
- **强度削减覆盖**：LLVM `visitMul()` 处理 `0/1/-1/2^n/(2^n±1)`；xts MulI32 处理 `0/1/-1/2^n/(2^n±1)`（commit `77a3a4bd`），MulI64 处理 `0/1/-1/2^n`
- **Magic number 常量除法**：LLVM `visitSDiv`/`visitUDiv` + `APInt::magic()`/`APInt::umagic()` + `TargetLowering::BuildSDIVPow2`；xts `algo/magic_div.rs`（Granlund-Montgomery 1994）+ `inst_combine.rs` 8 种 `MagicDivKind`。LLVM 用硬件 `mulhs`/`mulhu` ISel intrinsic；xts 用 I64 扩展乘法模拟（零新 IR 指令，MulI64+ShrSI64/ShrUI64）
- **有符号 pow2 除法**：LLVM `TargetLowering::BuildSDIVPow2` 生成 `(x + (x>>31)>>>(32-n)) >> n`；xts `SignedDivPow2` 完全一致的 bias+ShrSI32 序列（5 条指令）
- **Cast 折叠**：LLVM `isEliminableCastPair()` 覆盖 ~20 组 Cast 对（完整 src×dst 矩阵）；xts 覆盖 7 组互逆 no-op 对。差异原因：xts IR 的 CastKind 种类有限（无 `U64ToU32` 等），对现有 CastKind 覆盖完整
- **两阶段模式**：LLVM InstCombine 使用 worklist + in-place rewrite（边改边更新 worklist）；xts 使用 collect-then-apply（先收集后批量应用），避免遍历期间修改 IR 的复杂性
- **迭代策略**：LLVM 外层有多遍 fixpoint 循环（`InstCombinePass::run()` 内 worklist 耗尽即停）；xts 由 PassManager pipeline 控制多遍（`pm.rs` 中 InstCombine 出现在多个阶段）

**"工业级"意味着**：
- ✅ 覆盖所有整数位宽的基本代数恒等式（`x+0`、`x-0`、`x*0`、`x*1`、`x/1`、`x%1`、`x&0`、`x|0`、`x^0`、`x-x`、`x^x`）
- ✅ 强度削减处理 `Mul(x, 2^n) → Shl` 和 `DivU(x, 2^n) → ShrU`
- ✅ **Magic number 常量除法**：`DivI32/DivUI32/RemI32/RemUI32(x, d) → imul+shift`（4-8x 加速，Granlund-Montgomery 算法，`algo/magic_div.rs` 16 测试 + 13 集成测试）
- ✅ **有符号 pow2 除法/取模**：`DivI32(x, 2^n) → bias+ShrSI32`（round-toward-zero 校正），`RemI32(x, 2^n) → and-mask`（5 条指令，无乘法，对标 LLVM `BuildSREMPow2` / Hacker's Delight §10-2）
- ✅ 比较简化处理 `x cmp x` 恒真/恒假
- ✅ Cast 折叠消除互逆 no-op 对
- ✅ collect-then-apply 或 worklist 模式保证不在遍历中修改 IR
- ✅ 有完整的单元测试（正面+负面+交换律+stale operand 回归，97 个 InstCombine 测试）

---

## 如何添加新条目

当实现新的子系统或优化 pass 时，按以下模板添加：

```markdown
## [子系统名称] ([英文名])

**xts 实现**：[路径和简述]

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| [项目] | [算法] | [具体文件] |

**关键对比要点**：
- [对比点 1]
- [对比点 2]

**"工业级"意味着**：
- ✅ [具体标准 1]
- ✅ [具体标准 2]
```

**要求**：
- 行业参考必须包含**具体文件路径**（不是只写项目名）
- 对比要点必须是**技术性的**（不是"LLVM 做得好"）
- "工业级意味着"必须是**可检查的**（不是"设计良好"）

---

## 泛型 / 单态化 (Generics / Monomorphization)

**xts 实现**：`xlang/csharp/src/lower/cs_to_hir.rs` — 按需单态化（on-demand monomorphization）

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Rust (rustc) | 完全单态化（monomorphization） | `compiler/rustc_monomorphize/src/collector.rs` |
| C++ (Clang) | 模板实例化（template instantiation） | `clang/lib/Sema/SemaTemplateInstantiate.cpp` |
| .NET (Roslyn → CLR) | 类型擦除 + JIT 运行时特化 | `dotnet/runtime/src/coreclr/vm/generics.cpp` |
| Swift | SIL 级单态化 + 特化 | `swift/lib/SILOptimizer/Transforms/Specializer.cpp` |

**关键对比要点**：
- **实例化时机**：Rust 在 MIR 收集阶段遍历所有可达泛型用法（`MonoItemCollector`）；xts 在 `map_type_spec` 中按需触发（lazy），首次遇到 `Box<int>` 时立即实例化
- **缓存/去重**：Rust 使用 `Instance` + `SubstsRef` 做全局去重；xts 使用 `monomorph_cache: HashMap<String, TypeIdx>` 基于 mangled name 去重
- **模板存储层级**：C++ 在 AST（`ClassTemplateDecl`）层存储模板；xts 同样在 AST 层（`GenericTemplate` 持有 `TypeSpec`），每次实例化重新解析类型
- **重入安全**：Rust 的收集器是独立 pass 不修改 MIR；xts 在 lowering 期间触发实例化需要 `SavedLoweringContext` save/restore 防止上下文覆盖
- **类型擦除 vs 单态化**：.NET/Java 使用类型擦除（运行时统一表示）；Rust/C++/xts 使用单态化（编译期展开，零运行时开销但增加代码体积）

**"工业级"意味着**：
- ✅ 每个唯一特化只实例化一次（缓存保证幂等性）
- ✅ 支持多类型参数（`Pair<K,V>`、`Triple<A,B,C>`）
- ✅ 泛型类/结构体的字段类型、构造函数参数、方法签名全部正确替换
- ✅ 类型参数数量不匹配时产生清晰诊断错误（不崩溃、不静默失败）
- ✅ 泛型实例化在函数签名和函数体中均正确工作（Pass 1/2 均支持）
- ✅ 重入安全：泛型实例化触发的 lower_func_body 不破坏调用者上下文
- ❌ 非工业级：只支持泛型类不支持泛型方法；无类型约束；无递归泛型

---
