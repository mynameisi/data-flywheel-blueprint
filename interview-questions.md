# Stakeholder interview question bank

Phase 1 of `data-flywheel-blueprint` calls `AskQuestion` with **one** batched
form containing the questions below. The goal is to collect the facts that
**cannot** be inferred from the codebase. Keep total questions ≤ 10; drop any
question whose answer is already obvious from Phase 0 discovery.

## Mandatory questions (always ask if not derivable from repo)

| # | id | 问题 | 默认 options |
| - | -- | --- | --- |
| 1 | `north_star` | 当前最关心的**北极星指标**是什么？ | DAU/MAU、付费转化率、留存、GMV、模型准确率/召回、其他（自填） |
| 2 | `user_scale` | 当前用户/客户量级（活跃口径）？ | <100 / 100-1k / 1k-10k / 10k-100k / 100k-1M / >1M |
| 3 | `time_horizon` | 这份蓝图主要服务哪个时间窗口？ | 立即落地（≤3 个月） / 半年规划 / 一年战略 / 融资/汇报材料 |
| 4 | `jurisdiction` | 主要合规辖区？（影响数据采集与跨境传输设计） | 中国 PIPL / 欧盟 GDPR / 美国 CCPA+HIPAA / 多区域全球 / 内部工具不对外 |
| 5 | `monetization` | 商业模式？ | 广告 / SaaS 订阅 / 交易抽佣 / 一次性 License / 内部降本提效 / 其他 |
| 6 | `team_state` | 现有数据/AI 相关人员配置？（多选） | 数据工程师 / 数据分析师 / 数据科学家 / ML 工程师 / 标注团队 / 都没有，仅工程团队 |
| 7 | `budget` | 未来 12 个月可投入数据基础设施 + 人力的**预算量级**？ | <¥50k / ¥50k-200k / ¥200k-1M / ¥1M-5M / >¥5M / 暂不公开 |
| 8 | `risk_appetite` | 风险偏好？ | 隐私优先（宁可慢） / 平衡 / 增长优先（合规底线即可） |
| 9 | `pain_now` | 现在最痛的 1 个问题是什么？ | 数据太少 / 数据质量差 / 模型不够准 / 飞轮转不起来 / 团队/工具缺失 / 其他（自填） |
| 10 | `audience` | 这份报告主要给谁看？ | 自己（创始人/负责人） / 投资人 / 内部团队 / 客户/合作方 |

## Calling pattern

```python
AskQuestion(
  title="数据飞轮蓝图 · 背景访谈",
  questions=[
    {"id": "north_star", "prompt": "你最关心的北极星指标是什么？", "options": [...]},
    {"id": "user_scale", "prompt": "当前用户量级？", "options": [...]},
    # ... 其余 8 题，allow_multiple 仅 team_state 设 true
  ],
)
```

## Fallback behaviour

- 用户回答 "你直接推断" / "skip" / "都行" → 进入推断模式：
  - 从 README / package.json `description` / domain hints 推 `monetization` 与 `audience`
  - 从代码内 `i18n` 与 `region` 字段推 `jurisdiction`
  - 其余字段标 `[假设]`，并把同一问题原封不动塞进 Step 6 (下一步提问清单)，让下一轮迭代收回信息
- 用户只回答部分 → 已答的按答案走，未答的按 fallback

## What NOT to ask

不要问任何**代码里能 grep 到答案**的问题。例如：
- 数据库类型、ETL 框架、当前事件 schema
- 是否使用 LLM、用了什么 provider
- 现有指标定义 SQL

这些都通过 Phase 0 仓库探索得出。
