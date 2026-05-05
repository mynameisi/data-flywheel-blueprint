# Evidence & quantification rules

The `data-flywheel-blueprint` skill enforces **quantified, cited claims**.
Anything that smells like a strategy-deck cliché ("提升用户体验"、"驱动增长飞轮"、
"降本增效") without a number and a code/data source is rejected — rewrite or
delete.

## The 三件套 (every numeric claim must carry all three)

```
[数值]   ≈ 12k events/day        (单位 + 时间窗口)
[假设]   假设 DAU 2k & 人均 6 次  (输入与口径)
[证据]   etl/ingest.py:84        (file:line, 或 schema.table.column)
```

Render in tables as a single column "证据 / 假设" containing both, e.g.

> `events.message:写入≈12k/day · 假设 DAU 2k×6 · etl/ingest.py:84`

## Acceptable vs unacceptable claims

### ❌ Unacceptable

> "用户行为数据是黄金数据，建议大力采集。"

Why: 没数值、没假设、没证据，纯口号。

### ✅ Acceptable

> 客户对话表 `messages`（≈ 12k 行/天，主键 `(conv_id, ts)`，新鲜度 < 1h，
> `etl/ingest.py:84`）属于**黄金数据**：每行带 `kefu_id` 与 `customer_id` 双向标识，
> 可直接接入 `topic_uplift_v2` 那条因果通路。**Gap**：缺 `intent_label`，需补标注
> （见 Step 2 P0 路径 #3）。

## Quantification fallbacks (when exact numbers are unavailable)

When the repo doesn't expose row counts directly, you may estimate — but
declare the method:

| 来源 | 估算方法 | 标注方式 |
| --- | --- | --- |
| 代码注释 / docstring 提到的量级 | 直接引用 | `[来源:docstring]` |
| 配置里的 batch size / cron 频率 | `频率 × batch ≈ ?/天` | `[来源:推算]` |
| 事件枚举（events enum）的覆盖率 | `已覆盖 N / 总场景 M` | `[来源:枚举]` |
| 完全无线索 | 给一个 1 个数量级的范围 + `[假设]` | `≈ 1k-10k/day [假设]` |

不允许：
- 给一个精确数字但无任何来源（"DAU 3,847"）
- 用 "大量/海量/丰富" 这种无量级词

## Evidence types and citation format

| 类型 | 格式 | 示例 |
| --- | --- | --- |
| 代码位置 | `path/from/repo/root.py:LINE` | `assistant/panel.py:312` |
| 数据库列 | `db.table.column` | `profiles.messages.kefu_id` |
| 配置键 | `file::key.subkey` | `ai_config.json::providers.openai.model` |
| 文档 | `docs/file.md#anchor` | `AGENTS.md#cached-aggregates` |
| 受访者输入 | `[受访者]` | `[受访者] north_star=付费转化率` |
| 推断 | `[假设]` | `[假设] B2B SaaS, 据 README` |

冲突解决：当 `[受访者]` 与代码证据冲突时，**以代码为准**，并加脚注：
> ⚠️ 受访者表示 X，但代码显示 Y（`file:line`），按 Y 推进，请人工裁决。

## Worked example — Section 2 (积累策略) row

| 路径 | 机制 | 难度 | 月成本 | ROI | 30 天 | 90 天 | 证据 / 假设 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 客服反向标注闭环 | 每段对话结束推送 1 个一键好/差评，写回 `outcomes` | 2/5 | ¥3k（前端工时） | **P0** | 标注覆盖率 8% → 35% | 35% → 80%，足够训练 LightGBM v2 | `profiles_models.build_predictions` 当前覆盖 12% (`predictions` 表) · 假设 DAU 200 客服 |

每个 cell 都可被用户挑战并追溯。这就是这个 skill 的核心承诺。

## Self-check before finalising the report

跑完 7 步之后，**必跑**这个自检：

```
- [ ] 全文搜 "等" / "海量" / "大量" / "丰富" / "提升" → 每命中 1 次必须替换为带数值的表述或删除
- [ ] 全文搜表格中的数字 → 每个数字必须能在同行找到 [假设] 或 [证据]
- [ ] 飞轮图核心引擎确实只有 1 个
- [ ] Step 5 风险表 Owner 列没有 "TBD" / 空白
- [ ] Step 6 的 10 个问题与 Phase 1 已问过的问题不重复
```

任何一条 fail，回头修，再交付。
