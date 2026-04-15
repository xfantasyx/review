# xts 项目特定降分条件

本文件定义 xts 编译器项目的**额外**降分条件，与通用 `FAIL_CONDITIONS.md` 叠加使用。

---

## Rust 代码质量（代码规范性维度）

### 分数上限 4/10

- [ ] 非测试代码中包含 `unwrap()` 且无 `// SAFETY:` 或 `// UNWRAP:` 注释说明为何安全
- [ ] 非测试代码中包含 `todo!()` 或 `unimplemented!()`
- [ ] 新增 `unsafe` 块无 `// SAFETY:` 注释说明不变量
- [ ] 引入了新的 `panic!()` 在非不可恢复场景中

### 分数上限 6/10

- [ ] 存在 `#[allow(unused)]` 或 `#[allow(dead_code)]` 且无说明
- [ ] 存在不必要的 `clone()` 或 `to_string()` 可以用引用替代
- [ ] 字符串拼接在循环中使用 `format!()` 而非 `String::push_str()`

---

## MidIR 类型利用（可维护性维度 — `midir/_opt/` 目录修改时强制检查）

### 分数上限 4/10

- [ ] 遍历块内定义值时只覆盖 `block.insts`（指令结果）而遗漏 `block.args`（块参数）
- [ ] `match ValueDef` 只处理 `InstResult` 而忽略 `BlockParam` 分支
- [ ] 历史教训：LCSSA `compute_lcssa_phis` 遗漏块参数导致 loop unroll exit value 错误（2026-03-01）

### 分数上限 6/10

- [ ] 多处相同的值遍历逻辑未提取为共享 helper（如 `block_defined_values`）
- [ ] 修改控制流后，跳转参数数量与目标块的块参数数量不一致

---

## 性能（热路径检查）

### 分数上限 4/10

- [ ] 热循环内（per-instruction、per-block、per-function iteration）进行堆分配（`Vec::new()`、`String::new()`、`Box::new()` 等）
- [ ] 紧循环中使用 `HashMap` 查找，而数据可以用数组/Vec 直接索引

---

## 测试覆盖

### 分数上限 3/10

- [ ] 新增优化 pass 无正确性回归测试

### 分数上限 5/10

- [ ] 新增 pass 只有 happy path 测试，无边界测试（空函数、单块、无循环等）

---

## 编译检查

- [ ] `cargo check -p xlang-swift` 无错误
- [ ] `cargo check -p xlang-core` 无错误（如修改了 core 库）

---

## 自评审清单扩展

参见 `SELF_REVIEW_CHECKLIST.md` 中的 Rust 特定项（G1-G5 硬门禁）。
