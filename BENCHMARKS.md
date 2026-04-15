# 行业对标注册表 (Industry Benchmark Registry)

本文档是各子系统的**具体行业对标参考**索引。
评审"行业最优性"维度时，**必须引用对应子文件的具体条目**来说明实现是否达标。

> **注意**：对标条目已按主题拆分到 `benchmarks/` 子目录，本文件仅为索引。
> 评审时请根据评审对象的领域，读取对应的子文件。

---

## 使用规则

1. **评审时必须引用**：评"行业最优"维度时，指出对应子文件中的哪个条目适用
2. **对比必须具体**：不是"类似 LLVM"，而是"LLVM 的 X 文件用 Y 算法，我们用 Z，区别是..."
3. **新增子系统时更新**：实现新子系统时，必须在对应子文件中添加条目（或创建新子文件）
4. **"工业级意味着"是硬性标准**：未达到该标准的实现，行业最优维度不得超过 6 分

---

## 子文件索引

### [`benchmarks/compiler_optimizations.md`](benchmarks/compiler_optimizations.md)
编译器优化 pass 与分析框架。

| 条目 | 关键对标 |
|------|---------|
| 寄存器分配 (Register Allocation) | LLVM RegAllocGreedy, Cranelift Linear Scan, GCC IRA |
| Post-RA Copy Coalescing / CopyPropagation | LLVM MachineCopyPropagation, GCC cprop_hardreg |
| CFG 遍历 / RPO | LLVM PostOrderIterator, GCC cfganal.cc |
| 常量传播 / SCCP | LLVM SCCP (Wegman-Zadeck), GCC CCP |
| 死代码消除 (DCE) | LLVM ADCE, GCC tree-ssa-dce |
| 循环旋转 (Loop Rotation) | LLVM LoopRotatePass, GCC loop header copying |
| 循环不变量分析 | LLVM Loop::isLoopInvariant, V8 LoopVariableOptimizer |
| CFG 简化与管线调度 | LLVM SimplifyCFG, Cranelift Context::compile() |
| 优化 Flag 默认配置 | LLVM PassBuilderPipelines, Cranelift, GCC |
| MidIR 质量 Lint / 优化诊断 | LLVM OptimizationRemarkEmitter |
| 并行编译 | LLVM ThinLTO, Cranelift parallel, rustc parallel queries |

---

### [`benchmarks/compiler_backend_ir.md`](benchmarks/compiler_backend_ir.md)
编译器后端、IR 设计、类型系统基础。

| 条目 | 关键对标 |
|------|---------|
| TC39 装饰器 (Decorators) | TC39 Stage 3 Spec, TypeScript 5.0, Babel |
| MachIR 验证器 | LLVM MachineVerifier, GCC rtl-checking |
| AArch64 指令编码 | LLVM AArch64MCCodeEmitter, ARM Architecture Reference Manual |
| 指令选择 (Instruction Selection) | LLVM SelectionDAG/GlobalISel, Cranelift ISLE |
| MidIR 设计 | LLVM IR, Cranelift CLIF, Swift SIL |
| Lambda/闭包捕获 | Swift SILGen, Rust MIR closure, V8 Turbofan |
| Lambda 上下文类型推断 | TypeScript checker.ts, Kotlin, Swift |
| 约束求解器 / 类型推断 | TypeScript, Kotlin, Swift, Hindley-Milner |

---

### [`benchmarks/cpp_frontend_passes.md`](benchmarks/cpp_frontend_passes.md)
C++ 前端特性与通用编译 pass。

| 条目 | 关键对标 |
|------|---------|
| C++ 运算符重载解析 | Clang SemaOverload.cpp, GCC cp/call.cc |
| C++ override/final 验证 | Clang SemaDeclCXX.cpp, GCC cp/search.cc |
| C++ using 声明 + using namespace | Clang SemaDeclCXX.cpp, GCC cp/name-lookup.cc |
| C++ 模板实例化 | Clang SemaTemplateInstantiate.cpp, GCC cp/pt.cc |
| C++ Parser 歧义消解 | Clang ParseTentative.cpp, GCC cp/parser.cc |
| C++ DeclSpec cv-qualifier | Clang SemaType.cpp, GCC cp/decl.cc |
| 聚合标量替换 (SROA) | LLVM SROA.cpp, GCC tree-sra.cc |
| 指令合并 / 窥孔优化 (InstCombine) | LLVM InstCombine, GCC combine.cc |
| 泛型 / 单态化 | Rust monomorphize, .NET JIT, Swift SILGen |

---

### [`benchmarks/python_aot.md`](benchmarks/python_aot.md)
Python AOT 编译相关对标。

| 条目 | 关键对标 |
|------|---------|
| 函数调用完整性 (Default/Keyword Args) | CPython ceval.c, Cython, Nuitka |
| @property getter/setter | CPython descrobject.c, Cython |
| @staticmethod / @classmethod | CPython funcobject.c |
| Dict 方法 (get/pop) | CPython dictobject.c |
| Dict 迭代方法 (keys/values/items/update) | CPython dictobject.c |
| Set 完整实现 | CPython setobject.c |
| Comprehension 多 for 子句 | CPython compile.c |
| @dataclass 基础支持 | CPython dataclasses.py, attrs |
| with 语句降级 | CPython compile.c (PEP 343) |
| del 语句降级 | CPython ceval.c |
| f-string 插值 | CPython compile.c (PEP 498) |
| isinstance 编译期检查 | MyPy, Pyright |
| 内存分配器 / Per-Thread Slab Cache | jemalloc, mimalloc, TCMalloc |
| 常量表达式求值 (Const Eval) | LLVM ConstantFolding, GCC fold-const |

---

### [`benchmarks/runtime_interop.md`](benchmarks/runtime_interop.md)
运行时、FFI 与多语言互操作。

| 条目 | 关键对标 |
|------|---------|
| Generator 状态机变换 | Rust async transform, C# Roslyn, CPython |
| 类继承 + C3 MRO | CPython typeobject.c, Dylan |
| async/await 同步降级 | Rust async, C# Roslyn lowering |
| except...as 异常变量绑定 | CPython ceval.c |
| 异构 Tuple 类型 | Rust tuple, TypeScript, Swift |
| Protocol 结构化子类型 (PEP 544) | TypeScript structural typing, Go interfaces |
| match/case 模式匹配 (PEP 634) | Rust match, Scala, C# switch expressions |
| String 方法降级 | CPython unicodeobject.c |
| FFI / 多语言互操作 | JNI, C FFI, Dart FFI, wasm-bindgen |
| FFI 代码生成器 | SWIG, cbindgen, pyo3 |
| 编译器驱动 / 前端抽象 | LLVM Driver, rustc interface, GCC toplev |
| Java 方法重载解析 | javac Resolve.java, JLS §15.12 |
| W3C DSL 验证进度监控 | — |
| 多智能体协作架构 | — |
| Swift Sema 名称解析 | Swift lib/Sema/NameLookup.cpp |
| GCC __atomic_* 原子内建函数 | GCC builtins.cc, LLVM AtomicExpandPass |
| 128 位整数分解 | LLVM LegalizeIntegerTypes, GCC libgcc |
| Java Sealed Classes (JEP 409) | javac, JLS §8.1.1.2 |
| Java Pattern Matching for switch (JEP 441) | javac, JLS §14.11.1 |
| Java Record Canonical Methods (JEP 395) | javac, JLS §8.10.4-6 |

---

### [`benchmarks/rendering_layout.md`](benchmarks/rendering_layout.md)
渲染引擎、CSS 布局与前端工具。

| 条目 | 关键对标 |
|------|---------|
| CSS Intrinsic Sizing 文本度量 | Chromium Blink LayoutText, Firefox Gecko |
| CSS Float/Block Intrinsic Sizing | Chromium BlockLayoutAlgorithm, CSS 2.1 §10.3.5 |
| HTML Parse Pipeline | Chromium HTMLDocumentParser, html5ever |
| CSS Multicol Orphans/Widows | Chromium MultiColumnLayoutAlgorithm |
| CSS 布局 IR 缓存共享 | Chromium LayoutResult caching |
| Editor Plugin Architecture | VS Code ExtensionHost, Monaco Editor |
| JPEG 编码器 | libjpeg-turbo, stb_image_write |
| CSS Container Query Units | Chromium ContainerQueryEvaluator, CSS Containment 3 |
| C/C++ 预处理器 — 行合并与注释处理 | GCC libcpp, Clang Lexer |
| 行级渲染缓存 | Chromium PaintLayer, Firefox Gecko DisplayList |
| Cursor-Only 帧检测 | Chromium cc::SurfaceAnimationManager |
| Win32 子控件同步重绘 | Win32 API WM_PAINT/BeginPaint |
| Inline Template DSL | Svelte compiler, Vue SFC compiler |
| GlobalOpt | LLVM GlobalOpt.cpp, GCC ipa-cp.cc |
| Inline-Block Baseline Computation | Chromium InlineLayoutAlgorithm, CSS 2.1 §10.8 |
| Table Caption Layout Ordering | Chromium TableLayoutAlgorithm, CSS 2.1 §17.4 |
| CSS margin:auto Centering | Chromium BlockLayoutAlgorithm, CSS 2.1 §10.3.3 |
| Selection Rendering | Chromium FrameSelection, Monaco Editor |
| CSS 布局计划编译 | Chromium LayoutNG |
| CSS 绘制规则 Hot/Cold 分层 | Chromium PaintPropertyTree |
| CSS 布局规则 Hot/Cold 分层 | Chromium LayoutNG |
| SVG 渲染管线 — use 展开 | Chromium SVGUseElement, Firefox Gecko |
| AOT 编译日志 | LLVM OptimizationRemark, GCC dump-tree |

---

## 如何添加新条目

1. 确定子系统所属类别，找到对应的 `benchmarks/*.md` 子文件
2. 如果没有合适的子文件，创建新的 `benchmarks/[category].md`
3. 在本索引文件中添加对应的条目行
4. 按以下模板填写：

```markdown
## [子系统名称] ([英文名])

**项目实现**：[文件路径] — [简述]

**行业参考**：

| 项目 | 算法/模块 | 关键文件 |
|------|----------|---------|
| [项目1] | [算法] | [文件路径] |
| [项目2] | [算法] | [文件路径] |

**关键对比要点**：
- [对比点1]
- [对比点2]

**"工业级"意味着**：
- ✅ [标准1]
- ✅ [标准2]
```
