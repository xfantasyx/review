# 行业对标 — 渲染、布局与前端工具 (Rendering, Layout & Frontend Tooling)

本文件是 BENCHMARKS.md 的子集，包含 CSS 布局、渲染管线、编辑器相关的对标条目。



## CSS Intrinsic Sizing 文本度量 (Intrinsic Text Measurement for Layout)

**xhtml 实现**：`xhtml/src/layout/scheduler/helpers.rs` — `_measure_text_intrinsic()` + `xhtml/src/typography/service.rs` — `TypographyService::get_or_compute_intrinsic_text_metrics()`

**当前管线**（Phase 5）：
```
TextComp.text_idx → string_pool[idx] → TextRunHandle 构建 → TypographyService 管线
  (text-transform → white-space → segmentation → font measurement → intrinsic metrics)
→ IntrinsicTextMetrics { preferred_width, min_content_width }
```

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Blink | `InlineNode::ComputeMinMaxSizes()` → `ShapingForMinMax()`，使用 HarfBuzz 排版引擎实际 shape 文本，按断行机会分割计算 min/max-content | `third_party/blink/renderer/core/layout/inline/inline_node.cc`（`ComputeMinMaxSizes`）、`third_party/blink/renderer/platform/fonts/shaping/shape_result.cc` |
| Servo | `Flow::text_inline_sizes()` → HarfBuzz 排版，`TextRun::min_max_inline_sizes()` 按 break opportunities 计算 | `servo/components/layout_2020/flow/text_run.rs`（`min_max_inline_sizes`）、`servo/components/gfx/font.rs`（HarfBuzz shaping） |
| WebKit | `RenderText::computePreferredLogicalWidths()` → `Font::width(TextRun)` 使用 CoreText/FreeType 度量 | `Source/WebCore/rendering/RenderText.cpp`（`computePreferredLogicalWidths`）、`Source/WebCore/platform/graphics/Font.cpp`（`width`） |

**关键对比要点**：
- **度量管线**：Blink/Servo/WebKit 均依赖系统排版引擎（HarfBuzz/CoreText/FreeType）进行实际 glyph shaping。xhtml 使用 `XhtmlTextMeasurerAdapter`（GDI 字体度量），通过 `TextMeasureApi` trait 抽象，可替换为其他度量后端
- **缓存策略**：Blink 使用 per-LayoutObject `IntrinsicLogicalWidthsDirty` flag 按需重算；Servo 无缓存（每帧重算）；WebKit 缓存在 `RenderText::m_preferredLogicalWidthsDirty`。xhtml 使用 `TypographyService._intrinsic_text` HashMap（key = TextRunHandle hash），粒度为 text+style 组合，优于 Servo 无缓存策略
- **断行分析**：Blink 使用 `LineBreaker` + ICU `BreakIterator`；Servo 使用 `xi-unicode` BreakIterator；WebKit 使用 ICU。xhtml 使用 `BreakOpportunitiesV1::break_prev_normal` 预计算索引（O(1) 查询，无 intrinsic 计算时的额外分配）
- **Fallback 机制**：Blink/Servo/WebKit 均无 fallback（排版引擎必须可用）。xhtml 提供 graceful degradation（`font_size * 0.6 * char_count`），确保无 typography 环境（测试/嵌入）下不崩溃
- **min-content 语义**：Blink `ShapingForMinMax` 按 break opportunities 切分后取最大不可断段宽度；xhtml `compute_intrinsic_text_metrics_v1` 使用 `break_prev_normal` 索引实现等价语义（单遍扫描 O(n)）

**"工业级"意味着**：
- ✅ 文本 intrinsic 度量走完整 typography 管线（text-transform → white-space → segmentation → font measurement → intrinsic metrics），非字符数近似
- ✅ TextRunHandle 构建复用 `extract_text_run_handle_with_tc`（SSoT，零逻辑重复），含 bare text vs Element text 的 style_entity 判定
- ✅ min-content width 基于断行机会分析（`break_prev_normal` 预计算索引），非硬编码 font_size
- ✅ 缓存策略：`TypographyService._intrinsic_text` HashMap，key 包含 style_epoch + dir_epoch + rule_config_hash（正确失效）
- ✅ Graceful fallback：typography 资源不可用时回退到近似公式，不崩溃
- ✅ 9 个 typography intrinsic 单元测试覆盖：white-space modes、word-break、overflow-wrap、CJK、nowrap、forced newlines
- ✅ 2 个集成测试：fallback 路径验证 + typography 管线验证

---

## CSS Float/Block Intrinsic Sizing — Border-Box Conversion (CSS 2.1 §10.3.5 + CSS Sizing 3 §4.5)

**xhtml 实现**：
- `xhtml/src/layout/scheduler/dispatch_flow.rs` — `process_float_child()` float shrink-to-fit width: intrinsic metrics + h_pb
- `xhtml/src/layout/scheduler/helpers.rs` — `_resolve_fid_px()` / `_clamp_size_with_intrinsic()` min/max-width intrinsic keyword resolution

**核心不变量**：
```
_compute_intrinsic_width() 始终返回 content-box widths (preferred_width, min_content_width)。

消费者在以下两个路径中需要 content→border-box 转换：
1. Float shrink-to-fit width (CSS 2.1 §10.3.5): metrics + h_pb → border-box
2. min-width/max-width intrinsic keywords (CSS Sizing 3 §4.5): metrics + pb → border-box

关键区分（_resolve_fid_px 的核心语义）：
- intrinsic keywords: 始终加 pb（metrics 是 content-box，与 box-sizing 无关）
- px/percent values: box-sizing:content-box 加 pb，box-sizing:border-box 加 0
```

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Blink | `ResolveMinMaxInlineLength()` 统一处理 intrinsic keywords，`ComputeMinAndMaxContentContribution()` 在 intrinsic metrics 基础上加 border+padding 转为 border-box。Float sizing 通过 `NGBlockLayoutAlgorithm::HandleFloat()` → `ComputeInlineSizeForFragment()` 完成 content→border-box 转换 | `third_party/blink/renderer/core/layout/ng/ng_length_utils.cc`（`ResolveMinMaxInlineLength`、`ComputeMinAndMaxContentContribution`）、`third_party/blink/renderer/core/layout/ng/ng_block_layout_algorithm.cc`（`HandleFloat`） |
| Servo | `Flow::text_inline_sizes()` 返回 content-box metrics，`PlacementAmongFloats::place_object()` 使用已转换的 border-box `content_inline_size`。`min_max_auto_sizes()` 对 intrinsic keywords 统一加 `padding_border_sums` | `servo/components/layout_2020/flow/float.rs`（`PlacementAmongFloats`）、`servo/components/layout_2020/sizing.rs`（`min_max_auto_sizes` + `ContentSizes::add_padding_border_margin`） |
| WebKit | `RenderBox::computeLogicalWidthInFragment()` → `computeIntrinsicLogicalWidthUsing()` 对 min-content/max-content 取 `minPreferredLogicalWidth()`/`maxPreferredLogicalWidth()` 后，在 `adjustBorderBoxLogicalWidthForBoxSizing()` 中统一处理 box-sizing 转换 | `Source/WebCore/rendering/RenderBox.cpp`（`computeIntrinsicLogicalWidthUsing`、`adjustBorderBoxLogicalWidthForBoxSizing`） |

**关键对比要点**：
- **border-box 转换层次**：Blink 在 `NGLengthUtils` 统一层处理所有 sizing 类型的 box-sizing 转换；Servo 在 `ContentSizes::add_padding_border_margin()` 中批量添加 pb；WebKit 在 `adjustBorderBoxLogicalWidthForBoxSizing()` 中统一转换。xhtml 在 `_resolve_fid_px()` 中集中处理，语义等价（intrinsic 始终加 pb，px/percent 按 box-sizing 判断）
- **float 路径**：Blink `HandleFloat()` 通过 `ComputeInlineSizeForFragment()` 获得 border-box 宽度；Servo `PlacementAmongFloats` 接收已转换的 border-box 值；xhtml `process_float_child()` 在 intrinsic metrics 基础上加 `h_pb_child` 就地转换
- **intrinsic vs px 区分**：三个引擎均正确区分 intrinsic keywords（metrics 是 content-box → 始终加 pb）与 px/percent values（按 box-sizing 判断）。Blink 在 `ResolveMinMaxInlineLength` 中用 `if (length.IsIntrinsic())` 分支；xhtml 在 `_resolve_fid_px` 中用 `fid.is_intrinsic_sizing()` 分支，等价实现

**"工业级"意味着**：
- ✅ `_resolve_fid_px(pb, box_sizing)` 封装完整的 content→border-box 转换语义，调用方无需预判断 intrinsic vs px
- ✅ doc comment 明确记录 "intrinsic keywords always add pb regardless of box-sizing" 核心不变量
- ✅ Float h_pb 提升到分支外（`h_pb_child`），消除 aspect-ratio 路径的重复计算（4 次 eval_px 从 2 处 → 1 处）
- ✅ 300/300 Chrome baseline 测试通过（覆盖 css-sizing-3/4、css-box-3、css-display-3 等 19 个 spec）
- ✅ comstyle 整页对比验证：6 个 mismatch 消除（e:176/e:179/e:1084 float h_pb + e:314/e:317/e:1242 intrinsic border-box）
- ✅ O(1) 复杂度：`eval_px` 是 FormulaPool 数组索引查表，`_resolve_fid_px` 全路径无分配

---

## HTML Parse Pipeline — Inline Style Dedup Skip + ECS/StringPool Pre-allocation

**xhtml 实现**：
- `xhtml/src/runtime/doc_context.rs` — `set_style_attr()` inline style 处理入口，初始 parse 时跳过 dedup 查找
- `xhtml/src/css/data/cache.rs` — `InlineStyleStore32::alloc_drain_skip_lookup()` 跳过 `find_existing()` 但仍注册到 dedup map
- `xhtml/src/dom/parser.rs` — `parse_fragment()` ECS entity + string pool 预分配

**优化管线**（P4: Parse Pipeline Simplification）：
```
O1: Initial parse skip dedup
    set_style_attr() → if _pending_style_flush_full → alloc_drain_skip_lookup()
    (skip find_existing() hash+lookup for 200 unique inline styles = ~400-600 μs saved)

O2: ECS entity pre-allocation
    parse_fragment() → world.reserve_entities(html.len() / BYTES_PER_ENTITY_ESTIMATE)
    (reduce Vec grow during 400 spawns = ~150-300 μs saved)

O3: String pool pre-allocation
    parse_fragment() → string_pool.reserve(estimate) + _string_index.reserve(estimate)
    (reduce HashMap rehash during 400-600 intern calls = ~50-100 μs saved)
```

**行业参考**：

| 项目 | 策略 | 关键文件/模块 |
|------|------|-------------|
| Blink | `Document::CreateRawElement()` 预分配 element 存储，inline style 使用 `CSSPropertyValueSet` 直接写入无 dedup 查找（dedup 仅在 `<style>` 规则层）。`HTMLDocumentParser` 对 token buffer 预分配（`kDefaultMaxPendingTokenLimit = 4096`） | `third_party/blink/renderer/core/dom/document.cc`（`CreateRawElement`）、`third_party/blink/renderer/core/css/css_property_value_set.cc`（inline style 写入路径）、`third_party/blink/renderer/core/html/parser/html_document_parser.cc`（token buffer 预分配） |
| Servo | `Document::create_element()` 直接分配 DOM node，无 inline style dedup（每次 `parse_style_attribute()` 重新编译）。解析器使用 `tendril::FmtBuf` 的 arena 批量分配字符串 | `servo/components/script/dom/document.rs`（`create_element`）、`servo/components/style/attr.rs`（`parse_style_attribute`）、`servo/components/script/dom/servoparser/mod.rs`（解析器入口） |
| Bevy ECS | `World::spawn_batch()` 使用 column-first 批量插入，`BundleSpawner` 预分配 archetype table 行（`TableRow::reserve`）。`reserve_entities(n)` 预分配 entity metadata vec | `bevy/crates/bevy_ecs/src/world/mod.rs`（`spawn_batch`、`reserve_entities`）、`bevy/crates/bevy_ecs/src/bundle.rs`（`BundleSpawner`） |
| hecs | `World::spawn_batch()` + `World::reserve()` 预分配 archetype column，避免逐 entity 分配时的 Vec grow | `hecs/src/world.rs`（`spawn_batch`、`reserve`） |

**关键对比要点**：
- **Dedup 跳过策略**：Blink inline style 不做 dedup（每个元素独立的 `CSSPropertyValueSet`），Servo 同样每次重新编译。xhtml 的 `InlineStyleStore32` 在 DOM API 路径做 dedup（`find_existing()` 用 `(len << 32) | fnv1a_hash32` 作为 key），但初始 parse 时所有 inline style 都是唯一的（200 个不同样式 → 200 次 miss），因此用 `_pending_style_flush_full` flag 跳过查找。仍写入 dedup map（`_dedup.insert`），保证后续 DOM API 可命中缓存——比 Blink/Servo 的"完全不 dedup"更优
- **ECS 预分配**：Bevy `World::reserve_entities(n)` 预分配 entity metadata，避免 per-spawn grow。hecs 同样提供 `reserve()`。xhtml 使用 `aura::World::reserve_entities(estimate)` 实现等价策略，estimate 基于 HTML 长度启发式（`len / 40` bytes per entity）
- **String pool 预分配**：Blink 使用 `AtomicString` 全局 table（`AtomStringTable::Add`），初始容量固定。Servo 使用 `string_cache::Atom` 全局 intern table。xhtml 的 `string_pool: Vec<Box<str>>` + `_string_index: HashMap` 使用 `reserve(estimate)` 预分配，避免首 200 个 intern 调用时的 rehash
- **DRY 实现**：`alloc_drain()` 和 `alloc_drain_skip_lookup()` 共享私有 `_alloc_drain_inner()` 方法（零代码重复），区别仅在于是否调用 `find_existing()`

**"工业级"意味着**：
- ✅ `_pending_style_flush_full` flag 精确控制 dedup 跳过范围（仅初始 parse 期间），DOM API 路径完整 dedup 不受影响
- ✅ `alloc_drain_skip_lookup()` 仍注册到 `_dedup` map，保证后续 DOM API `find_existing()` 可命中
- ✅ DRY：`_alloc_drain_inner()` 私有方法提取，两个公开方法零逻辑重复
- ✅ 预分配使用命名常量（`BYTES_PER_ENTITY_ESTIMATE = 40`、`MIN_PREALLOC_THRESHOLD = 8`），非魔法数字
- ✅ 复杂度声明：`alloc_drain` O(1) amortized hit / O(D+C) miss；`alloc_drain_skip_lookup` O(D+C)；预分配 O(N) 一次性
- ✅ 2 个专门断言测试：`test_alloc_drain_skip_lookup_equivalence`（等价性验证 + dedup map 注册）、`test_skip_lookup_then_dedup_hit`（skip_lookup → alloc_drain 命中验证）
- ✅ 80 个 Chrome baseline 测试全部通过（零回归）
- ✅ 14 个单元测试全部通过

---

## CSS Multicol Orphans/Widows Line-Level Fragmentation

**xhtml 实现**：`xhtml/src/layout/multicol/container.rs` — `orphans_widows_constraints()` 纯函数 + prefix-sum `line_tops` + `can_fit_in_columns`/`distribute_with_target_height` 集成

**当前规模**：orphans/widows 约束函数 28 行，7 个单元测试，293 Chrome baseline 零回归。prefix-sum `line_tops[k]` = cumulative height of first k lines，O(1) 查询。IFC line data 从 `flow_ifc_cache.get_run_by_entity()` 获取（SSoT）。

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Blink | `NGBlockLayoutAlgorithm::BreakBeforeChildIfNeeded()` — orphans/widows 检查通过 `NGLineBoxFragment::BlockSize()` 获取行高，不满足时调整 break appeal（`kBreakAppealViolatingOrphansAndWidows`），触发列提前换行 | `third_party/blink/renderer/core/layout/ng/ng_block_layout_algorithm.cc`（`BreakBeforeChildIfNeeded`），`third_party/blink/renderer/core/layout/ng/inline/ng_line_box_fragment.h`（`BlockSize()`） |
| WebKit | `RenderBlock::adjustLinePositionForPagination()` — 逐行线性扫描，检查 orphans/widows 后调整行位置。不可满足时忽略约束 | `Source/WebCore/rendering/RenderBlockLineLayout.cpp`（`adjustLinePositionForPagination`），`Source/WebCore/rendering/RenderBlock.cpp`（`lineAtIndex()` 线性扫描） |
| Servo | 未实现 orphans/widows（multicol 实现不完整），fragmentation 仅支持 block-level | `servo/components/layout_2020/fragment_tree/` |

**关键对比要点**：
- **行高查询**：Blink 使用 `NGLineBoxFragment::BlockSize()` 逐行 O(1) 访问（fragment tree 直接索引）；WebKit 使用 `lineAtIndex()` O(n) 线性扫描；xhtml 使用 prefix-sum `line_tops[k]` O(1) 随机访问——与 Blink 复杂度匹配，实现更简洁（纯数组而非 fragment tree）
- **orphans 不满足处理**：Blink 通过 break appeal 机制降低 "在此处断行" 的优先级，退化为 "换到下一列再断"；xhtml 在 `can_fit_in_columns` 和 `distribute_with_target_height` 中直接检查 `remaining < min_orphans_h → advance_col`，逻辑更直接
- **不可满足约束**：Blink/WebKit 均忽略不可满足的 orphans+widows（CSS Break 4 §4.4 "may" 条款）；xhtml 返回 `(0, 0)` 回退到纯 block-level fragmentation，行为一致
- **数据来源**：Blink 从 fragment tree 内联获取行数据；xhtml 从 `flow_ifc_cache`（IFC 布局结果缓存）获取，SSoT 无重复计算

**"工业级"意味着**：
- ✅ O(1) prefix-sum 行高查询，匹配 Blink 复杂度
- ✅ 独立纯函数 `orphans_widows_constraints()` 28 行，可测试、无副作用
- ✅ 不可满足约束检测：`min_orphans + min_widows > child_height → (0, 0)` 回退
- ✅ orphans 提前换列 + child 完全放入新列的边界正确处理
- ✅ parallel array `children_line_tops` 避免 Copy trait 冲突（`ChildBreakInfo` 保持 Copy）
- ✅ 7 个单元测试覆盖：basic/orphans-force/widows-limit/combined/no-ifc/unsatisfiable/advance-fit
- ✅ 293 Chrome baseline + 14 W3C + 35 bench 零回归

---

## CSS 布局 IR 缓存共享 (Layout IR Cache Sharing — Rc-Based IrCache)

**xhtml 实现**：`xhtml/src/layout/scheduler/helpers.rs` — `IrCache = HashMap<u32, Rc<LayoutInputIR>>`

**当前规模**：`_extract_ir_full()` 在每个元素布局时调用一次。`LayoutInputIR` ~1.3KB struct（280+ 字段，25 个子 IR 组）。cache key = `style32_id`（StylePool32 索引），典型 60-70% hit rate。

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Blink | `scoped_refptr<const ComputedStyle>` — 引用计数共享 computed style，多元素共享同一 style 对象。Style resolve 阶段通过 `StyleSharingCache` 匹配兄弟元素复用 style | `third_party/blink/renderer/core/style/computed_style.h`（`scoped_refptr` 持有），`third_party/blink/renderer/core/css/resolver/style_sharing_cache.h`（匹配逻辑） |
| Servo | `Arc<ComputedValues>` — Arc 共享 computed values，多线程 style resolve（Rayon 并行）使用 atomic refcount。布局阶段通过 `&ComputedValues` 引用访问 | `servo/components/style/properties/properties.mako.rs`（`ComputedValues` 定义），`servo/components/style/sharing/mod.rs`（`StyleSharingCache` bloom filter 匹配） |
| Taffy | `Style` 存储在 `SlotMap<NodeId, NodeData>` — arena 分配 + 直接索引引用。布局通过 `&Style` 只读访问，无 clone | `taffy/src/tree/mod.rs`（`SlotMap` 存储），`taffy/src/compute/mod.rs`（`&Style` 引用访问） |
| WebKit | `RefPtr<RenderStyle>` — 引用计数共享。`StyleRareNonInheritedData` 使用 COW（copy-on-write）分离稀有属性 | `Source/WebCore/rendering/style/RenderStyle.h`（`RefPtr` 持有），`Source/WebCore/rendering/style/StyleRareNonInheritedData.h`（COW 稀有数据） |

**关键对比要点**：
- **共享粒度**：Blink/WebKit 在 style resolve 阶段共享完整 `ComputedStyle`（selector 匹配后复用）；Servo 同样在 style resolve 共享 `ComputedValues`；xhtml 在 layout 阶段按 `style32_id` 共享 `LayoutInputIR`（相同 style pool 条目 → 相同 IR）。xhtml 的共享发生在更下游（layout 而非 style resolve），但 `style32_id` 本身由 StylePool32 去重确保唯一性，因此达到等效的共享率
- **引用计数类型**：Blink 使用 `scoped_refptr`（单线程 `RefCounted`，非 atomic）；Servo 使用 `Arc`（atomic refcount，支持多线程 style resolve）；WebKit 使用 `RefPtr`（单线程）。xhtml 使用 `Rc`（单线程，非 atomic）——与 Blink/WebKit 的选择一致，因为布局在单线程运行
- **Cache vs Arena**：Taffy 使用 `SlotMap` arena（O(1) 索引，无引用计数开销）。xhtml 使用 `HashMap<u32, Rc<T>>`（O(1) amortized 查找 + refcount bump）。Arena 模式需要 stable 索引和 owner-lifetime 保证，HashMap + Rc 更灵活（cache 可清理、IR 可跨作用域持有）
- **Clone 消除**：优化前 cache hit 路径需要 `LayoutInputIR::clone()`（~1.3KB memcpy）；优化后 `Rc::clone()` 仅 refcount bump（~1ns）。500 元素 60% hit rate → 每次 layout pass 消除 ~650KB memcpy

**"工业级"意味着**：
- ✅ `Rc` 选择有明确理由：布局单线程 → 无需 `Arc` 的 atomic 开销
- ✅ Cache hit 零 memcpy：`Rc::clone` 仅 refcount bump，与 Blink `scoped_refptr` 共享语义一致
- ✅ 非 Grid 消费者通过 Deref coercion 透明访问，零代码改动（5 个 dispatch 模块不感知 `Rc`）
- ✅ Grid 模块通过 `&[&LayoutInputIR]` 中间引用适配，不依赖 `Rc` 类型（API 解耦）
- ✅ 3 个 IrCache 单元测试覆盖 hit/miss/skip 路径，含 `Rc::strong_count` + `Rc::ptr_eq` 断言
- ✅ 86 个 Chrome baseline 测试零回归

---

## Editor Plugin Architecture (EditorContribution Pattern)

**jsbrowser/input 实现**：`input/src/contrib/` + `input/src/command/` + `input/src/decoration.rs` — VS Code EditorContribution 模式的 Rust 适配

**行业参考**：

| 项目 | 架构 | 关键文件/模块 |
|------|------|-------------|
| VS Code Monaco | `EditorContribution` 接口 + `CommandsRegistry` + `KeybindingService` + `deltaDecorations` API | `src/vs/editor/browser/editorExtensions.ts` (`EditorContribution` 注册)、`src/vs/platform/commands/common/commands.ts` (`CommandsRegistry`)、`src/vs/platform/keybinding/common/keybindingResolver.ts` (`KeybindingResolver`)、`src/vs/editor/common/model.ts` (`deltaDecorations`) |
| Sublime Text | Python plugin host + `EventListener` + `TextCommand`/`WindowCommand` class | `sublime_plugin.py` (`EventListener`, `TextCommand`)、JSON keybindings |
| xi-editor | JSON-RPC plugin process + `Edit`/`ConfigChanged` notifications | `xi-editor/rust/core-lib/src/plugins/` (`PluginManager`)、`xi-editor/rust/plugin-lib/src/state_cache.rs` |
| Neovim | Lua/VimL plugin + `nvim_buf_set_extmark` decorations + command table | `src/nvim/api/extmark.c`、`src/nvim/keycodes.c` |
| Atom/Pulsar | `TextEditorComponent` + `Decoration` markers + command registry | `src/text-editor-component.js`、`src/decoration-manager.js` |

**关键对比要点**：
- **Plugin dispatch**: VS Code 使用 class 实例 + vtable（JS 运行时）；Sublime 使用 Python class（解释器开销）；xi-editor 使用 JSON-RPC（IPC 序列化）；Neovim 使用 Lua FFI。xts/input 使用 `ContribSet` struct-of-options 模式（内置插件编译期单态化，零虚函数开销），第三方扩展通过 `Box<dyn Contribution>` 槽位（单层 vtable）。对标 Rust 生态中 Cranelift 的 `TargetIsa` trait object 做法（`cranelift/codegen/src/isa/mod.rs`），内置后端是具体类型，第三方通过 trait object 注入
- **Command resolution**: VS Code `CommandsRegistry` 使用 `Map<string, ICommand>`（JS HashMap）；Neovim 使用 hash table。xts/input `CommandRegistry` 使用 `Vec<CommandEntry>` 线性扫描 + `&'static str` 指针等值比较。< 100 条命令时，cache-line 友好的线性扫描比 HashMap 更快（参考 `boost::container::flat_map` 设计哲学和 Chandler Carruth 在 CppCon 2014 "Efficiency with Algorithms, Performance with Data Structures" 的分析）
- **Keybinding resolution**: VS Code `KeybindingResolver` 使用 `when` clause 表达式求值（字符串解析，复杂但灵活）；xts/input 使用 5 枚举 `When` 变体（`Always/MultiLineOnly/MultiCursorOnly/Editable/MultiLineEditable`），覆盖现有 5 种 hardcoded dispatch pattern，编译期 match 分发零运行时开销
- **Decoration system**: VS Code `deltaDecorations(oldIds, newDecorations)` 返回新 ID 数组，内部 interval tree 管理；xts/input `DecorationSet::replace(owner, &[Decoration])` 按 owner 批量替换，`adjust_for_edit()` 自动维护位置。简化设计合理——input 组件装饰数 < 100（选区/括号高亮/查找匹配），无需 interval tree 的 O(log n) 查询
- **Edit batching**: VS Code 通过 `IEditableCellModel.applyEdits()` 单次 undo-stop 内批量；xi-editor 通过 `EditOp` 序列。xts/input `EditQueue` + `drain_sorted()` 降序应用确保位置不乱——与 VS Code 的 `PieceTreeTextBuffer._doApplyEdits()` 排序策略一致（`src/vs/editor/common/model/pieceTreeTextBuffer/pieceTreeTextBuffer.ts`）

**"工业级"意味着**：
- ✅ 内置插件零动态分发（struct-of-options + 宏展开），第三方仅一层 vtable
- ✅ Command ID 使用 `&'static str` + 指针等值比较，零堆分配零 strcmp
- ✅ Keybinding resolve O(n) 线性扫描，n < 50，单次 key event 调用
- ✅ Decoration dirty-flag 避免每帧重排序（60fps 场景只在变更时 sort）
- ✅ EditQueue 降序 drain 确保多编辑位置正确性（与 VS Code PieceTree 策略一致）
- ✅ ContribContext 按字段借用避免 `&mut InputBox` 独占冲突（Rust 所有权安全）
- ✅ 31+ 单元测试覆盖全部 4 个基础模块（CommandRegistry/KeybindingTable/DecorationSet/EditQueue）

### 子系统: Multi-Cursor Editing (input crate)

**参考项目**：

| 项目 | 多光标编辑实现 | 关键文件 |
|------|-------------|---------|
| VS Code | `CursorCollection` 管理多光标，每个操作（delete/move/transform）独立分发到每个光标 | `src/vs/editor/common/cursor/cursorCollection.ts`, `cursorDeleteOperations.ts`, `cursorMoveOperations.ts`, `cursorWordOperations.ts` |
| Sublime Text | `Selection` 为 `Region[]`，编辑命令通过 `view.sel()` 遍历所有选区 | Plugin API `sublime.Selection`, C++ core |
| xi-editor | `Selection` = `Vec<SelRegion>`，`apply_delta()` 降序编辑，Delta transform 调整偏移 | `xi-rope/src/delta.rs`, `xi-core/src/selection.rs` |

**关键对比要点**：

| 维度 | VS Code | xi-editor | xts/input |
|------|---------|-----------|-----------|
| 降序编辑 | `PieceTreeTextBuffer._doApplyEdits()` 按位置降序应用 | `Delta` OT 变换自动调整偏移 | `sort_cursors` + `rev()` 降序遍历 + `adjust_cursors_after_edit` |
| 光标合并 | `CursorCollection._mergeCursors()` 每次操作后去重 | `Selection::merge_overlapping()` | `merge_overlapping(&mut cursors)` |
| Undo 分组 | `UndoRedoService.pushEditOperation()` 批量包裹 | `Editor.undo_group` 分组 | `begin_undo_group()`/`end_undo_group()` |
| Word boundary | `WordNavigationType` enum 区分 Start/End | `movement::word_boundary()` | `prev_word_boundary()`/`next_word_boundary()` 直接复用 util |
| 垂直移动 | `CursorMoveOperations.vertical()` + `preferredColumn` | 无内置多光标 | `move_all_cursors_vert()` + `apply_multi_cursor_targets()` |
| Case toggle | `toggleCase` 遍历每个 selection | N/A | `transform_case_all_cursors()` 降序编辑 + cursor_idx 重建选区 |

**"工业级"意味着**：
- ✅ 降序编辑模式确保多光标编辑位置正确（与 VS Code `_doApplyEdits` 策略一致）
- ✅ `merge_overlapping` 每次编辑后合并重叠光标（与 VS Code `_mergeCursors` 一致）
- ✅ `begin_undo_group`/`end_undo_group` 将多光标编辑合并为单次 undo（VS Code 同策略）
- ✅ `fire_text_changed(batch)` 通知扩展程序，SmallVec<4> 零堆分配（≤4 光标）
- ✅ 借用分离：先 collect positions 再 `&mut self`，避免 Rust 借用冲突
- ✅ 9 个测试覆盖全部 6 个操作 + 2 个边界场景（doc start/end word delete）

---

## Canvase JPEG 编码器 (Baseline JPEG Encoder)

**canvase 实现**：`canvase/src/export/jpeg_encoder.cpp` — baseline JPEG (ITU-T T.81)

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| stb_image_write | AAN DCT, standard Huffman, YCbCr 4:2:0 | `stb_image_write.h:stbi_write_jpg_core()` |
| IJG libjpeg | AAN fast DCT (jfdctfst) / slow DCT (jfdctint), optimized Huffman optional | `jfdctfst.c`, `jcparam.c:jpeg_quality_scaling()`, `jchuff.c` |
| Skia | delegates to libjpeg-turbo | `src/codec/SkJpegEncoderImpl.cpp` |
| libpng (PNG encoder) | fixed Huffman deflate (canvase png_encoder.cpp follows this model) | `pngwutil.c` |

**关键对比要点**：

| 维度 | stb_image_write | IJG libjpeg (jfdctfst) | canvase jpeg_encoder |
|------|----------------|----------------------|---------------------|
| DCT 算法 | AAN (×8192, 13-bit fixed) | AAN (×256, 8-bit fixed) | AAN (×256, 8-bit fixed) |
| Huffman 表 | Annex K standard | Annex K standard (+ optional optimized) | Annex K standard |
| 色度采样 | 4:2:0 (default) | 4:2:0 (default) | 4:4:4 (no subsampling) |
| 质量缩放 | 自定义 (不同于 IJG) | `5000/q` / `200-2q` 分段 | `5000/q` / `200-2q` 分段 (IJG 一致) |
| Alpha 处理 | 直接丢弃 alpha | N/A (不处理 alpha) | un-premultiply + composite over white (Skia 行为) |
| 位流写入 | u32 accumulator | 逐字节 output | u64 accumulator (overflow-safe) |
| 像素读取 | 调用方提供连续 buffer | 调用方提供连续 buffer | tile-based batch read (避免 per-pixel div/mod) |
| 量化表 | Annex K.1 standard | Annex K.1 standard | Annex K.1 standard |
| JFIF 格式 | SOI→APP0→DQT→SOF0→DHT→SOS→data→EOI | 完整 JFIF | SOI→APP0→DQT→SOF0→DHT→SOS→data→EOI |

**设计取舍说明**：
- **4:4:4 vs 4:2:0**：canvase 使用 4:4:4（无色度采样）。stb/libjpeg 默认 4:2:0，压缩率更高但色度分辨率减半。Canvas 2D 规范未规定采样模式，4:4:4 色彩质量更高，适合 canvas 场景（图形/文字为主，非照片）。
- **8-bit vs 13-bit DCT 精度**：canvase 与 IJG `jfdctfst.c` 一致使用 8-bit (×256)。stb 使用 13-bit (×8192) 精度更高。对 baseline JPEG（8-bit 量化后输出），差异在量化噪声范围内不可察觉。
- **Alpha→白底合成**：Skia `SkJpegEncoderImpl.cpp` 对 alpha 通道做 composite over white 处理，canvase 采用相同策略。stb 直接丢弃 alpha（不合成），对半透明像素结果不正确。

**"工业级"意味着**：
- ✅ 输出 JFIF 格式合规（所有标准 marker 按正确顺序）
- ✅ ITU-T T.81 Annex K 标准量化表和 Huffman 表
- ✅ AAN fast DCT 与 IJG libjpeg `jfdctfst.c` 算法一致
- ✅ IJG 兼容质量缩放公式（`jpeg_quality_scaling()`）
- ✅ 正确处理非 8 整数倍尺寸（edge repeat padding）
- ✅ 正确处理 premultiplied alpha（un-premultiply + composite over white）
- ✅ byte stuffing（0xFF→0xFF 0x00）符合 ITU-T T.81 §B.1.1.5
- ✅ 输入验证（null/zero/overflow protection）
- ✅ 10 个测试覆盖格式合规 + 质量单调性 + 边界尺寸 + data URI

---

## CSS Container Query Units (CSS Containment 3 §6.1)

**xhtml 实现**：
- FormulaPool 管线：`xhtml/src/formula/types.rs` (FormulaOp variants) → `pool.rs` (intern) → `builder.rs` (parse) → `eval.rs` (resolve)
- 容器栈查找：`xhtml/src/layout/scheduler/helpers.rs` (`_nearest_container_dims()`)
- 支持 6 种单位：cqw, cqh, cqi, cqb, cqmin, cqmax

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Blink (Chrome) | `ContainerQueryEvaluator::FindContainer()` per-axis 容器查找 + `CSSToLengthConversionData::ContainerWidth()/ContainerHeight()` 单位求值 | `third_party/blink/renderer/core/css/container_query_evaluator.cc`、`third_party/blink/renderer/core/css/css_to_length_conversion_data.cc` |
| Servo | `ContainerSizeQuery` per-axis 查找 + `CSSPixelLength::from_cq_*()` 求值，writing-mode aware | `components/style/values/computed/length.rs`、`components/style/matching/container.rs` |
| WebKit | `ContainerQueryEvaluator` + `CSSPrimitiveValue::computeLength()` cq unit 分支 | `Source/WebCore/css/ContainerQueryEvaluator.cpp`、`Source/WebCore/css/CSSPrimitiveValueMappings.h` |

**关键对比要点**：
- **容器查找策略**：Blink 使用 `PhysicalAxes` 参数实现 per-axis 查找（inline-size 容器只匹配 inline axis），xhtml `_nearest_container_dims()` 使用相同的 per-axis 策略（inline: `container_type != 0`，block: `container_type & 1`）
- **writing-mode 映射**：Blink/Servo 支持 vertical writing modes（cqi→height, cqb→width when vertical），xhtml 当前限定 horizontal-tb（cqi=cqw, cqb=cqh）。阶段性取舍，vertical WM 完整支持时在 `_nearest_container_dims` 中旋转 axis mapping
- **无容器回退**：三个引擎一致：无 query container 时 cq 单位解析为 0px
- **存储方式**：Blink 在 `CSSToLengthConversionData` 中持有 `ContainerSizes`；xhtml 在 `EvalContext` (Copy struct) 中内嵌 `cq_width/cq_height`——等价的按值传递策略

**"工业级"意味着**：
- ✅ 全部 6 种 cq 单位正确解析（cqw/cqh/cqi/cqb/cqmin/cqmax）
- ✅ per-axis 容器类型判别：`container-type: inline-size` 不建立 block containment（cqh/cqb 解析为 0）
- ✅ 嵌套容器 per-axis 向上查找（block axis 跳过 inline-size 容器）
- ✅ 无容器祖先回退 0px（匹配 Chrome 行为）
- ✅ 与 calc() 集成（FormulaPool intern 机制天然支持）
- ✅ 13 Chrome baseline 测试 + formula 单元测试覆盖全部单位和边界

---

## C/C++ 预处理器 — 行合并与注释处理 (Preprocessor Line Merging)

**xlang/clang 实现**：`xlang/clang/src/preprocessor.rs` — text-level 预处理器，行粒度操作

**架构分类**：text-level（行粒度） vs token-level（字符/token 粒度）

**行业参考**：

| 项目 | 架构 | 注释处理阶段 | 关键文件/函数 |
|------|------|------------|-------------|
| GCC | token-level | lexer 内消费（Phase 3, translation-unit tokenization） | `libcpp/lex.cc:_cpp_lex_direct()` — 在 tokenization 时消费 `//` 和 `/* */`，多行宏参数由 token 流处理 |
| Clang | token-level | lexer 内消费 | `clang/lib/Lex/Lexer.cpp:LexTokenInternal()` — `SkipLineComment()` / `SkipBlockComment()` 在 lex 阶段处理 |
| TCC | text-level (char) | 逐字符 lexer 消费 | `tccpp.c:next_nomacro1()` — 在字符级 lexer 中跳过注释，不是行级别 |
| mcpp | text-level (line) | `get_ch()` 阶段（早于行合并） | `src/support.c:get_line()` — 行合并，`src/support.c:get_ch()` — 注释在读取阶段剥离 |
| xlang/clang | text-level (line) | 行合并前 `strip_line_comment()` + `parens_balanced()` 跳过注释 | `preprocessor.rs:process_source()` — 合并前剥离行注释；`parens_balanced()` 跳过 `//` 和 `/* */` |

**关键对比要点**：
- **GCC/Clang (token-level)**：C 标准 §5.1.1.2 translation phase 3 要求先将注释替换为空格，再处理预处理指令。token-level 架构天然满足此要求——lexer 消费注释后输出 token 流，后续处理不会遇到注释。
- **TCC/mcpp/xlang (text-level)**：text-level 架构在行粒度操作，需要在行合并（为多行宏调用/函数调用）前显式处理注释。三种策略：(1) TCC 在字符级 lexer 消费；(2) mcpp 在 `get_ch()` 读取阶段剥离；(3) xlang/clang 在行合并前调用 `strip_line_comment()` + `parens_balanced()` 中跳过。
- **xlang/clang 的选择理由**：text-level 预处理器对 xlang/clang 当前架构是合理选择——实现简单、性能 O(N)、足以覆盖 c-lib 158 文件（146/156 通过率）。`strip_line_comment()` 和 `parens_balanced()` 都正确处理字符串/字符字面量和块注释内的 `//`/`(`/`)`，与 mcpp 的 `get_ch()` 策略功能等价。
- **与 C 标准的差异**：严格的 C 标准要求 phase 3 先去注释再 phase 4 预处理。xlang/clang 将两者交错（边预处理边去注释），但对 c-lib 等实际代码无差异——差异仅在极端病理输入（如宏展开后产生 `//`）。

**"工业级"意味着**：
- ✅ `strip_line_comment()` 正确跳过字符串/字符/块注释内的 `//`，不误截断
- ✅ `parens_balanced()` 跳过字符串/字符/行注释/块注释内的括号
- ✅ 行合并前剥离行注释，防止 `false, // strong` 注释掉后续内容
- ✅ 块注释内括号不影响括号平衡判断（如 `/* ( */` 不计入 depth）
- ✅ 60+ 预处理器单元测试覆盖：基本宏展开、转义引号、块注释交互、多行合并、parens_balanced 直接测试
- ✅ 集成测试编译真实 c-lib（`sync/atomic.h` 等 156 文件），146/156 通过

---

## 行级渲染缓存 (Line-Level Paint Cache)

**xts 实现**：`input/src/core_render.rs` — `LinePaint` two-phase cache (build + emit)

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Monaco Editor (VS Code) | `ViewLineRenderingData` per-line cache, tokenization-driven invalidation | `src/vs/editor/common/viewModel/viewModelLines.ts`, `src/vs/editor/browser/viewParts/lines/viewLine.ts` |
| xi-editor | Per-line `RenderPlan` with incremental invalidation via CRDT delta | `rust/core-lib/src/view.rs` (`RenderPlan`), `rust/core-lib/src/linewrap.rs` |
| Zed | `WrappedLine` + GPU display list per line, invalidation via buffer edit events | `crates/editor/src/display_map/` (`wrap_map.rs`, `block_map.rs`) |
| CodeMirror 6 | `LineView` DOM diff, dirty-flag per line after transaction | `src/view/viewdesc.ts` (`LineView`), `src/view/update.ts` |

**关键对比要点**：
- **缓存粒度**：Monaco/xi-editor/Zed/CodeMirror 均使用行级缓存作为最小失效单位。本实现采用 `Vec<Option<LinePaint>>` 按行号索引，与 Monaco 的 `ViewLineRenderingData[]` 结构等价。
- **失效策略**：Monaco 使用 tokenization change event + edit range 失效；xi-editor 使用 CRDT delta 触发行失效；本实现使用三级失效：(1) 单行编辑→失效 1 行，(2) 跨行编辑→失效 [edit_line..end]，(3) 装饰版本号变化→全失效。与 Monaco 的 `onDidChangeTokens` + `onDidChangeContent` 组合等价。
- **零拷贝文本引用**：本实现使用行相对字节偏移 (`rel_start/rel_end: u32`) 引用 `cache_text`，避免每 segment 的 String 堆分配。Monaco 的 `CharacterMapping` 使用类似的索引偏移方案。xi-editor 使用 Rope slice 引用。
- **装饰合并**：本实现在 `build_line_paint` 中一次性合并语法高亮 + 装饰样式 + 伪元素，与 Monaco 的 `InlineDecoration` merge 策略等价（`ViewLineRenderingData` 预合并所有 inline decorations）。
- **两阶段分离**：build 阶段 (`build_line_paint`) 计算所有样式/宽度/偏移，emit 阶段 (`emit_line_paint`) 纯提交 host draw calls。这与 Zed 的 "layout → paint" 分离和 xi-editor 的 "render plan → draw" 分离设计一致。

**"工业级"意味着**：
- ✅ 行级缓存粒度，增量失效（单行编辑只重算 1 行）
- ✅ 跨行编辑（含换行符）正确失效 [edit_line..end] 所有行
- ✅ 装饰变更通过版本号追踪自动失效全部缓存
- ✅ 零拷贝文本引用（行相对偏移），避免 per-segment 堆分配
- ✅ 伪元素 (before/after) margin-left/margin-right 完整消费
- ✅ 滚动不触发失效（缓存按行号索引，不依赖滚动位置）
- ✅ `fill(None)` 保留 Vec 容量，避免反复分配/释放
- ✅ 8 个专项单元测试覆盖：cache 填充、cache hit、单行失效、跨行失效、装饰版本失效、删除失效、segment 宽度正确性、CJK 宽度正确性

---

## Cursor-Only 帧检测 (Cursor-Only Frame Detection)

**xts-editor 实现**：`input/src/core_render.rs` — `is_cursor_only_frame()` 多条件脏标志检测

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| VS Code (Monaco) | `ViewModelDecorations` diff + `onDidChangeTokens` 判断是否需要 minimap/行重绘；光标独立绘制 (`ViewCursors`) 不触发文本重绘 | `src/vs/editor/browser/viewParts/viewCursors/viewCursors.ts`（光标独立渲染），`src/vs/editor/browser/view/viewImpl.ts`（`_scheduleRender` 判断渲染粒度） |
| Sublime Text | 内部 dirty-region 追踪，光标移动仅触发光标区域重绘（native NSView/HWND `setNeedsDisplayInRect`），文本区域不重绘 | 闭源，行为推断自 GPU profiling |
| xi-editor | `EditType` 枚举区分 `Select`/`InsertChars`/`Delete`，`Select` 类型仅触发光标+选区重绘，不触发文本排版 | `rust/core-lib/src/edit_types.rs`（`EditType::Select`），`rust/core-lib/src/view.rs`（`after_edit` 条件重绘） |
| Zed | `Editor::paint` 分离文本层和光标层，文本层缓存为 GPU texture，光标移动仅重绘 cursor overlay | `crates/editor/src/element.rs`（`paint_cursors` 与 `paint_text` 分离） |

**关键对比要点**：
- **检测粒度**：Monaco 使用事件驱动（`onDidChangeContent`/`onDidChangeTokens`/`onDidChangeDecorations`）判断重绘范围；xi-editor 使用 `EditType` 枚举粗粒度区分。本实现使用 6 个 bool/version 条件（`render_snapshot_dirty`、`line_paint_dirty`、scroll xy、persistent_deco_ver、ime_preedit、selection_state）做帧级判定，与 Monaco 的事件组合等价但更紧凑。
- **光标独立渲染**：Monaco/Zed/本实现均将光标绘制与文本绘制分离——光标直接写入窗口缓冲区，移动时从 canvas 源像素恢复旧位置。xi-editor 通过 RPC 将光标位置发送给前端独立渲染。
- **脏标志 vs 事件驱动**：Monaco 使用观察者模式（`onDidChange*` 事件），本实现使用脏标志模式（`line_paint_dirty`/`render_snapshot_dirty`）。脏标志模式在单线程渲染循环中更轻量（无事件分发开销），与 Sublime Text 的 dirty-region 策略一致。

**"工业级"意味着**：
- ✅ 光标移动不触发文本重绘（cursor-only 帧跳过整个 canvas 管线）
- ✅ 增量编辑（单行内插入/删除）成功补丁后正确设置 `line_paint_dirty`，不误判为 cursor-only
- ✅ 6 个正交条件完整覆盖所有重绘触发源（文本、滚动、装饰、IME、选区、行缓存）
- ✅ O(num_cursors) 复杂度（通常 O(1)），无额外堆分配
- ✅ 8 个回归测试覆盖：flag 生命周期、边界、端到端编辑触发

---

## Win32 子控件同步重绘 (Win32 Child Control Sync Repaint)

**xts-editor 实现**：`editor/src/win32_shell.rs` — WndProc 子类化拦截 `WM_PAINT`，minifb `StretchDIBits` 完成后立即同步重绘状态栏

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Notepad++ | 原生 Win32 status bar (`msctls_statusbar32`)，Scintilla 编辑区独立 HWND，WM_SIZE 时 `SendMessage(SB_SETPARTS)` 调整分区 | `PowerEditor/src/WinControls/StatusBar/StatusBar.cpp`（`StatusBar::init`、`adjustParts`） |
| Windows Terminal | XAML 框架管理子控件重绘顺序，tab bar + terminal pane 独立 HWND | `src/cascadia/WindowsTerminal/AppHost.cpp`（窗口创建与子控件编排） |
| WinAPI 文档 | `WM_PAINT` 处理后立即 `UpdateWindow` 子控件是标准做法，避免父子窗口重绘时序不一致 | MSDN `WM_PAINT`、`UpdateWindow`、`InvalidateRect` 文档 |

**关键对比要点**：
- **问题根因**：minifb 的 `StretchDIBits` 在 `WM_PAINT` handler 中绘制整个客户区（含状态栏区域），覆盖 Windows 原生状态栏。Notepad++ 不存在此问题因为 Scintilla 是独立 HWND（只绘制自己区域）。
- **解决策略**：本实现在 WndProc 子类化中拦截 `WM_PAINT`，minifb 处理完后立即 `InvalidateRect + UpdateWindow` 状态栏——原子重绘，无中间帧闪烁。这与 Win32 标准做法一致（MSDN 推荐父窗口 `WM_PAINT` 后同步更新子控件）。
- **替代方案对比**：(1) 调整 minifb `StretchDIBits` 的 `lpRect` 排除状态栏区域——需修改 minifb 源码；(2) 使用 `WS_CLIPCHILDREN`——minifb 的像素缓冲区仍会覆盖；(3) 定时器重绘——引入延迟和额外 CPU 开销。当前方案是最小侵入且最正确的。

**"工业级"意味着**：
- ✅ WndProc 子类化而非修改第三方库源码（minifb）
- ✅ 同步重绘（`UpdateWindow`）而非异步（`InvalidateRect` alone）避免闪烁
- ✅ `STATUS_BAR_HWND` 原子变量保证线程安全
- ✅ 非 WM_PAINT 消息零开销（`if msg == WM_PAINT` 条件分支）
- ✅ `bErase=0` 避免不必要背景擦除（不透明控件优化）

---

## Inline Template DSL (Inline Spec → JSON Code Generator)

**xts 实现**：`scripts/inline-spec-to-json.mjs` — 自定义 LLVM IR 风格 DSL 解析器 + 类型检查 + JSON 代码生成器

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| LLVM | TableGen DSL → C++ pattern matcher | `llvm/include/llvm/Target/*.td`（指令选择 DSL 定义）、`llvm/utils/TableGen/` |
| V8 Turbofan | Torque DSL → C++ builtins | `src/torque/` parser/type-checker/code-gen、`src/builtins/*.tq` |
| GraalVM | Truffle DSL → annotation processor | `truffle/src/com.oracle.truffle.dsl.processor/` |
| Cranelift | ISLE DSL → pattern matching | `cranelift/isle/` lexer/parser/sema/codegen |

**关键对比要点**：
- **DSL 设计**：V8 Torque 和 Cranelift ISLE 都采用自定义语法 + 多阶段管线（lex → parse → typeCheck → emit）。本实现同样采用 4 阶段管线，778 行单文件实现，零外部依赖（Node.js 原生运行）。
- **类型系统**：Cranelift ISLE 有基于规则的类型推导；V8 Torque 有完整类型系统带泛型。本实现有 SSA 类型检查 + BFS 可达性验证（cross-block use 必须定义块可达使用块），复杂度适配 inline template 场景。
- **布局感知**：V8/LLVM 的 DSL 不直接引用对象布局。本实现通过 `@requires_layout` + `layouts.json` SSoT 绑定，`load_field`/`store_field`/`sizeof` 自动解析为偏移量/大小，布局变更零手动同步。
- **Sugar 展开**：LLVM TableGen 支持 multiclass/foreach 批量展开。本实现支持 `vec_elem_addr` 1→7 sugar op（`emitTemplate` 阶段 `flatMap` 展开），消除地址计算样板代码。
- **Intrinsic 校验**：V8 Torque 通过 `extern` 声明校验外部调用。本实现加载 `inline_intrinsics.txt` allowlist，`call_intrinsic` 引用未注册 intrinsic 直接报错。

**"工业级"意味着**：
- ✅ 4 阶段管线隔离（lex/parse/typeCheck/emit），每阶段可独立测试
- ✅ SSA 类型检查：操作数类型匹配、cross-block 定义可达性（BFS）、布局字段存在性验证
- ✅ 布局 SSoT：`layouts.json` 唯一真源，DSL 中 `load_field`/`store_field`/`sizeof` 自动解析
- ✅ Intrinsic allowlist 校验：`call_intrinsic` 引用非注册符号直接报错
- ✅ void 调用支持（`call_intrinsic`/`call_runtime` 无 `%dst =` 前缀）风格一致
- ✅ Sugar op（`vec_elem_addr`）1-to-N 展开，中间变量 `_vea_` 前缀防冲突
- ✅ 312 测试覆盖（单元 + 集成 + e2e），零外部依赖

---

## GlobalOpt (Global Variable Load/Store Optimization)

**xts 实现**：`xlang/core/src/midir/_opt/passes/global_opt.rs`（~290 行实现 + 580 行测试 = 877 行）

**优化模式**：
- **RedundantGlobalLoad CSE**：同一 global_idx 在同块/跨块支配路径上重复 load → 复用
- **GlobalStoreLoadForwarding**：`GlobalStore(idx, v)` 后 `GlobalLoad(idx)` → 直接用 `v`
- **DeadGlobalStore**：同块内连续 `GlobalStore` 同一 idx 且中间无 read/call → 删除前一个

**算法**：Domtree DFS + per-block `AHashMap<u32, AvailEntry>` 可用表。global_idx 唯一标识 global slot，无需 AliasAnalysis。Multi-predecessor 取交集（intersection strategy）。

**行业参考**：

| 项目 | 算法 | 关键文件/模块 |
|------|------|-------------|
| LLVM | GlobalOpt（IPO 级 global-to-local promotion） | `lib/Transforms/IPO/GlobalOpt.cpp` |
| LLVM | GVN AvailableLoads（per-block load CSE） | `lib/Transforms/Scalar/GVN.cpp` |
| LLVM | EarlyCSE（same-block dead store） | `lib/Transforms/Scalar/EarlyCSE.cpp` |
| Swift SIL | GlobalOpt（static init optimization） | `lib/SILOptimizer/Transforms/GlobalOpt.cpp` |

**关键对比要点**：
- **LLVM GlobalOpt vs xts GlobalOpt**：LLVM `GlobalOpt.cpp` 是 IPO 级别（将 `internal` global 提升为 alloca），xts 是函数内级别（消除冗余 GlobalLoad/Store），更接近 LLVM GVN 的 AvailableLoads 机制
- **Clobber 判定**：LLVM GVN 依赖 MemDep + AA；xts 采用保守策略（any call → clear all），global_idx 唯一性使得无需 AA
- **Dead store 范围**：LLVM EarlyCSE 的 dead store 检测也是 same-block only，cross-block DSE 由独立 DSE pass（MemorySSA）处理；xts 同一策略（same-block only + 独立 DSE pass）
- **Multi-predecessor**：LLVM GVN `AvailableLoadTableEntry` 在 join point 取交集；xts `inherit_available()` 等价实现

**boids_flocking_5000 实测数据**（2026-02-28，release build, --opt-all）：
- 22 个 GlobalOpt lint 残留（与禁用 GlobalOpt 时相同）
- 残留类型：HeapFieldSetOnGlobalLoad(12) + HeapFieldGetOnGlobalLoad(10)
- 原因：循环内 GlobalLoad 因 call clobber 每迭代失效，无直接冗余 GlobalLoad
- CSE/forwarding/dead-store 三模式在 boids 上未触发（boids 无 same-block 重复 GlobalLoad）
- 消除这 22 个残留需要 LICM 级 global-to-local promotion（将循环内 GlobalLoad 提升到循环前的局部变量）

**"工业级"意味着**：
- ✅ Domtree DFS 遍历保证替换合法性（支配关系）
- ✅ global_idx 唯一键，无 AA 依赖（简单且正确）
- ✅ Multi-predecessor intersection 策略（保守但 sound）
- ✅ 4-phase 线性流程（collect → replace → inline DCE → dead store remove）
- ✅ resolve_replacement() 跟踪替换链（最多 10 步，防无限循环）
- ✅ 15 个单元测试覆盖全部 8 种场景（CSE/no-CSE/forwarding/dead-store/call-clobber/diamond/intersection/inline-DCE）
- ✅ PassCategory SSoT 集成（bit 22, KNOWN_FLAGS, safe_default, O2/O3 管线）

---

## Inline-Block Baseline Computation (IFC)

**xhtml 实现**：`dispatch_flow.rs` auto_width_map patch + `_estimate_last_line_baseline()` — CSS 2.1 §10.8.1

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Blink | `NGInlineNode::ComputeMinMaxSizes()` pre-computes atomic inline baselines | `third_party/blink/renderer/core/layout/ng/inline/ng_inline_node.cc` |
| Servo | `InlineFlow::baseline_offset_of_last_line()` | `components/layout/inline.rs` |
| WebKit | `RenderInline::baselinePosition()` | `Source/WebCore/rendering/RenderInline.cpp` |

**关键对比要点**：
- **Blink 策略**：atomic inline 的 intrinsic size（含 baseline）在 IFC line layout 之前预计算，line layout 只做查表。xhtml 采用相同策略（`_prelayout_auto_height_inlines` + auto_width_map patch）。
- **Baseline 公式**：`baseline = pb_top + half_leading + font_ascent`，与 `metrics.rs:line_height_from_style` 的 `baseline_off = leading_top + metrics.ascent`（line 64）完全一致。
- **overflow 分支**：CSS 2.1 §10.8.1 规定 overflow!=visible 时 baseline = bottom margin edge。xhtml 在显式宽度路径（`_pre_compute_auto_width_intrinsic_sizes` line 385）检查 overflow；auto-width 路径省略（auto-sized box overflow 始终 visible）。
- **两条路径**：有显式宽度走 `_estimate_last_line_baseline()`（含多行估算），auto-width+auto-height 走 patch 阶段的简化公式（单行假设）。

**"工业级"意味着**：
- ✅ CSS 2.1 §10.8.1 正确实现（baseline of last in-flow line box）
- ✅ Baseline 公式与 line_height_from_style 一致（SSoT）
- ✅ overflow!=visible 时 baseline = bottom margin edge（显式宽度路径）
- ✅ Lazy 计算（仅 `is.baseline <= 0.0` 时触发）
- ✅ 不覆盖已由上游路径设置的正确 baseline

---

## Table Caption Layout Ordering

**xhtml 实现**：`dispatch_table.rs` caption-first layout — CSS Tables 3 §2.1 + CSS 2.1 §17.4

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Blink | `NGTableLayoutAlgorithm` — caption block-size measured first, grid offset applied | `third_party/blink/renderer/core/layout/ng/table/ng_table_layout_algorithm.cc` |
| Servo | `TableFlow::assign_block_size()` — caption height added to table block-size | `components/layout/table.rs` |
| WebKit | `RenderTable::layout()` — caption laid out before cells, y-offset applied | `Source/WebCore/rendering/RenderTable.cpp` |

**关键对比要点**：
- **Blink 策略**：`NGTableLayoutAlgorithm` 先测量 caption 的 block-size，再将其作为 grid 的 y-offset。xhtml 采用相同策略（caption 先布局获取 `actual_h`，`cell_caption_offset` 偏移所有 cells）。
- **caption-side**：top（默认）→ cells 下移 caption_h；bottom → cells 不偏移，caption 在 grid 下方渲染。
- **表高度**：`output.used_height + caption_h`（grid 高度 + caption 高度），因 layout_table() 返回的 used_height 不含 caption。

**"工业级"意味着**：
- ✅ Caption 先于 cells 布局（获取精确高度）
- ✅ caption-side:top/bottom 正确处理（offset 分支）
- ✅ Table 总高度 = grid + caption
- ✅ Dirty-skip 集成（clean caption 直接跳过）
- ✅ debug_assert 验证 placement entity 一致性

---

## CSS margin:auto Centering with max-width (CSS 2.1 §10.3.3 + CSS Sizing 3 §4.5)

**xhtml 实现**：
- `xhtml/src/layout/scheduler.rs:1029-1043` — margin:auto centering 条件判断（`bctx.width.is_some() || has_auto_margin`）
- `xhtml/src/layout/scheduler/helpers.rs:807-826` — `_resolve_margin_auto_centering()` 4-arm pattern match

**当前规模**：width:auto + max-width + margin:0 auto 场景下的 centering delta 计算。8-case 回归测试覆盖全分支（tolerance=0）。

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| Blink | `ResolveAutoMargins(available_size, child_size)` in `ComputeInlineSizeForFragment()` — auto margin 均分 remaining space，width:auto + max-width 钳位后的 child_size 作为 centering 基础 | `third_party/blink/renderer/core/layout/ng/ng_length_utils.cc`（`ResolveInlineLength` + `ResolveAutoMargins`） |
| Servo | `Flow::solve_inline_constraints()` — `margin_auto_is_zero` flag 控制 auto margin 解析为 0 或 centering。max-width 钳位后 auto margin 仍生效 | `servo/components/layout_2020/flow/root.rs`（`solve_inline_constraints`） |
| WebKit | `RenderBox::computeLogicalWidthInFragment()` — auto margin resolution 在 width clamping 之后执行，remaining = available - used_width | `Source/WebCore/rendering/RenderBox.cpp`（`computeLogicalWidthInFragment` + `computeInlineDirectionMargins`） |

**关键对比要点**：
- **centering 条件**：Blink/Servo/WebKit 均在 width clamping（min/max-width 应用）之后执行 auto margin resolution，因此 width:auto + max-width 钳位后的 used_width 作为 centering delta 基础。xhtml 采用相同策略（`_clamp_size_with_intrinsic` 先于 margin resolution）
- **auto margin 判断**：Blink 在 `ResolveAutoMargins` 中检查 `margin.IsAuto()`；Servo 使用 `margin_auto_is_zero` flag；xhtml 使用 `Option<f32>::is_none()`（None = auto）——语义等价
- **RTL 处理**：CSS 2.1 §10.3.3 规定 LTR over-constrained 时 margin-right 被忽略，RTL 时 margin-left 被忽略。Blink 在 `ResolveAutoMargins` 中通过 writing-mode aware 的 start/end margin 处理；xhtml 在 `_resolve_margin_auto_centering` 的 `(Some, Some)` + `is_rtl` 分支处理
- **4-case pattern**：CSS 2.1 §10.3.3 定义 4 种情况（both-auto/left-auto/right-auto/both-specified）。Blink/Servo/WebKit 均实现完整 4-case 分支；xhtml 使用 Rust pattern match `(Option, Option)` 实现等价的 4-arm 分支

**"工业级"意味着**：
- ✅ width:auto + max-width 元素的 auto margin centering 正确（CSS 2.1 §10.3.3 + Sizing 3 §4.5）
- ✅ min-width > max-width "min wins" 场景下 centering 基于 min-width（CSS Sizing 3 §4.5）
- ✅ padding/border 正确计入 border-box width（centering delta = available - border_box_w）
- ✅ RTL over-constrained 场景 margin-left 吸收剩余空间
- ✅ 8-case 专用回归测试（tolerance=0，精确匹配 Chrome ground truth）
- ✅ 30/30 comstyle + 300/300 chrome_layout 零回归

---

## Selection Rendering (Text Editor Selection Background)

**input2 实现**：`editor/src/input2/render.rs` L86-121 — wrap 模式 per-visual-row 选区背景绘制，使用 `display_width()` 计算 x 坐标

**行业参考**：

| 项目 | 机制 | 关键文件/模块 |
|------|------|-------------|
| VS Code Monaco | `SelectionsOverlay._renderSelectedLine()` 通过 `CharacterMapping` 查字符宽度，选区/光标/装饰共用同一宽度数据源 | `src/vs/editor/browser/viewParts/selections/selections.ts`（`_renderSelectedLine`）、`src/vs/editor/common/viewModel/modelLineProjectionData.ts`（`CharacterMapping`）|
| xi-editor | `width_cache.rs` 缓存每字符显示宽度，选区和光标共用 `offset_of_column()` 查询 | `rust/core-lib/src/width_cache.rs`（`WidthCache`）、`rust/core-lib/src/view.rs`（选区绘制） |
| Zed | `DisplayMap::column_to_x()` 使用 font metrics 的 `advance_for_char()` 计算精确 x 坐标，wrap 模式按 `WrappedLine` 分段绘制 | `crates/editor/src/display_map.rs`（`column_to_x`）、`crates/editor/src/display_map/wrap_map.rs` |
| CodeMirror 6 | `coordsAtPos()` 通过 DOM `Range.getBoundingClientRect()` 获取字符位置，选区用 CSS `::selection` 或 overlay div | `src/view/domcoords.ts`（`coordsAtPos`）|

**关键对比要点**：
- **宽度计算一致性**：Monaco/xi-editor/Zed 中选区、光标、装饰三层共用同一个宽度查询函数。input2 同样三层共用 `display_width()` — 选区（L101）、光标（L163）、装饰背景（L442）全部使用 `display_width(&text[row_start..col]) as f32 * char_width + gutter_px` 模式。
- **CJK 宽度处理**：Monaco 使用 `isFullWidthCharacter()` 返回 2；xi-editor `width_cache` 查 font metrics；input2 `char_width()` 对 CJK wide char 返回 2（`style.rs:171 is_cjk_wide()`）。等宽字体下三者语义等价。
- **Wrap 选区策略**：Zed 按 `WrappedLine` 逐视觉行绘制选区矩形，与 input2 的 `for vr in 0..vrow_count` 逐视觉行循环策略一致。Monaco 通过 `ViewLineRenderingData` 按视觉行渲染。
- **延伸至行尾**：Monaco/Zed/input2 均在选区跨行时将非末行的选区背景延伸到 viewport 右边缘（Monaco: `lineWidth`，input2: `self.viewport_w`），视觉效果一致。

**"工业级"意味着**：
- ✅ 选区/光标/装饰三层 x 坐标共用同一宽度计算函数（SSoT）
- ✅ CJK/全角字符宽度正确处理（display width = 2 columns）
- ✅ Wrap 模式按视觉行分段绘制选区矩形，无间隙无重叠
- ✅ 跨逻辑行选区正确延伸到 viewport 边缘
- ✅ viewport clamp（gutter_px ≤ x ≤ viewport_w）防止绘制溢出
- ✅ ASCII 快速路径（`s.is_ascii() → s.len()`）保证纯 ASCII 文件零额外开销

---

## AOT 编译日志 (AOT Compilation Logging)

**xts 实现**：`xlang/cli/src/main.rs` AOT 段（L651-706）— 结构化 stderr 日志输出

**行业参考**：

| 项目 | 日志格式 | 关键文件/命令 |
|------|---------|-------------|
| Rust (cargo) | `Compiling X vN.N` / `Finished ... in Xs` / `--timings` HTML 报告 | `cargo/src/cargo/core/compiler/job_queue/mod.rs`（`DrainState::emit_warnings`） |
| Go | `go build -v` 逐包输出包名（无 timing） | `cmd/go/internal/work/exec.go` |
| Clang | `-ftime-report` 输出各 pass 耗时 | `llvm/lib/IR/LegacyPassManager.cpp`（`TimingInfo`） |
| GCC | `-ftime-report` 类似 Clang | `gcc/timevar.cc`（`timevar_print`） |
| Zig | `Build Summary` 输出步骤名 + 耗时 + 成功/失败 | `src/Package.zig`（`printSummary`） |

**关键对比要点**：
- **per-module/per-file 时间**：Rust `--timings` 输出每个 crate 的编译耗时（HTML/JSON）；Clang/GCC `-ftime-report` 输出每个 pass 的耗时；Go 无。xlang `[aot]   compile  <path>  <ms>` 输出每个模块编译耗时，对标 Rust `--timings` 但更轻量（直接 stderr 而非 HTML）
- **缓存状态**：Rust 区分 `Compiling`（编译）vs `Fresh`（缓存命中）；Go 无缓存标记；xlang 区分 `compile`（编译）vs `cached`（缓存命中），与 Rust 语义等价
- **codegen 独立计时**：Clang `-ftime-report` 中 codegen 是独立阶段；xlang `[aot] Codegen: Xms` 独立报告 object file 生成耗时
- **输出产物信息**：Rust/Go/Clang 均不报告输出文件大小和导出数量；xlang `[aot] OK — path (N bytes, M C exports)` 额外提供，对 FFI 工具链集成更友好
- **总耗时**：Rust `Finished ... in Xs`；xlang `[aot] Total: Xms`（包含 read + compile + codegen + write 完整端到端时间）

**"工业级"意味着**：
- ✅ 统一前缀 `[aot]` 便于 grep/过滤，子行缩进 2 空格区分层级
- ✅ per-module 编译耗时，区分编译/缓存状态
- ✅ codegen 阶段独立计时
- ✅ 端到端总时间（read_file + compile + codegen + write）
- ✅ 输出产物路径、大小、C 导出数量
- ✅ 失败路径有 `[aot] FAILED:` 统一错误前缀
- ✅ 集成测试覆盖单文件、多模块、输出正确性、失败路径
