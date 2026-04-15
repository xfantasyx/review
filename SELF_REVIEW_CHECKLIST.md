# 实施 Agent 自评审清单 (Self-Review Checklist)

本清单由实施 Agent（A/B/C1/C2/D）在提交 COMPLETION REPORT 之前**强制执行**。
自评审结果直接写入 COMPLETION REPORT 的 `SELF_REVIEW` 字段。

---

## 使用方式

任务完成后、写 COMPLETION REPORT 前，逐条检查以下清单。

### 结论格式

```
SELF_REVIEW: PASS | HAS_ISSUES
SELF_REVIEW_ISSUES: [问题列表，无则留空]
```

- **PASS**：所有硬门禁通过 + 质量检查无严重问题
- **HAS_ISSUES**：有问题但已尽力修复，列出剩余问题供 Agent-G 评审

---

## 硬门禁（全部必须通过，否则不允许提交 COMPLETION REPORT）

### G1. 编译/构建通过
- [ ] 项目构建命令无错误（如 `cargo check`、`npm run build`、`go build` 等）
- [ ] 如果构建失败且是自己代码导致的，必须修复后重新检查

### G2. 无未受保护的危险调用
- [ ] 非测试代码中无未受保护的危险调用（如 Rust: `unwrap()`/`expect()` 无安全注释；JS: 无 `!` 非空断言无说明）
- [ ] 搜索方式：在自己修改的文件中搜索语言特定的危险模式

### G3. 无占位符代码
- [ ] 非测试代码中无占位符（如 `todo!()`、`TODO: implement`、`throw new NotImplementedError()`）
- [ ] 如果确实需要标记未完成工作，使用 `// TODO(Agent-X):` 注释 + COMPLETION REPORT 的 `STATUS: PARTIAL`

### G4. 新功能有测试
- [ ] 每个新增公共函数/方法至少 1 个测试用例
- [ ] 每个 bug 修复至少 1 个回归测试
- [ ] 测试命名反映被测场景（非 `test1`/`test2`）

### G5. 无 O(n^2) 可优化
- [ ] 检查所有新增循环：是否存在 O(n^2) 但有 O(n) 或 O(n log n) 解法的情况
- [ ] 热路径中无不必要的堆分配

---

## 质量检查（尽力满足，未满足的列入 SELF_REVIEW_ISSUES）

### Q1. 函数长度
- [ ] 每个函数不超过 150 行（超过需附注释说明为何不能拆分）

### Q2. 无魔法数字
- [ ] 数字字面量提取为命名常量
- [ ] 字符串字面量（非日志消息）提取为常量

### Q3. 无重复代码
- [ ] 无超过 50 行的重复逻辑（应提取为共享函数）

### Q4. pub API 有文档
- [ ] 新增 pub fn/struct/enum 有 doc comment
- [ ] doc comment 包含简述 + 参数说明（如适用）

### Q5. 错误处理
- [ ] 错误消息包含上下文信息（不是泛化的 "error occurred"）
- [ ] 错误路径不静默失败

### Q6. 命名规范
- [ ] 遵循项目/语言命名惯例（如 Rust: snake_case 函数、CamelCase 类型；JS: camelCase 等）
- [ ] 非 trivial 场景中无单字母变量名

---

## 自评审执行流程

```
完成代码编写
    ↓
逐条检查 G1~G5 硬门禁
    ↓
├─ 任何硬门禁未通过 → 修复 → 重新检查
└─ 全部通过 ↓
    ↓
逐条检查 Q1~Q6 质量检查
    ↓
├─ 有问题但无法修复 → 记录到 SELF_REVIEW_ISSUES
└─ 全部通过 ↓
    ↓
写 COMPLETION REPORT（含 SELF_REVIEW 字段）
```

---

## COMPLETION REPORT v2 格式（含自评审）

```
=== COMPLETION REPORT ===
STATUS: DONE | PARTIAL | BLOCKED
MODIFIED_FILES: [文件列表]
PUB_API: [新增/修改的 pub 类型和函数签名摘要]
NEEDS_LIB_RS: [需要 lib.rs 添加的 pub mod]
ESCALATION: [需要父进程处理的事项]
COMPILE_CHECK: PASS | FAIL
TEST_RESULTS: [cargo test 结果摘要]
SELF_REVIEW: PASS | HAS_ISSUES
SELF_REVIEW_ISSUES: [问题列表，无则留空]
NOTES: [其他备注]
```

Agent-G 评审时会检查 `SELF_REVIEW` 字段：
- `SELF_REVIEW: PASS` → Agent-G 验证是否真的通过（抽查硬门禁）
- `SELF_REVIEW: HAS_ISSUES` → Agent-G 重点评审列出的问题
- **缺少 SELF_REVIEW 字段** → Agent-G 直接扣分（代码规范性维度 -2）
