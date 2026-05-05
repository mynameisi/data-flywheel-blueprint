---
name: data-flywheel-blueprint
description: >-
  Produce a 7-step data-strategy blueprint for a product whose code, schema,
  pipelines, and logs live in the current repo. Steps cover data-asset
  diagnosis, accumulation strategy, full flywheel design, tech & org roadmap,
  risk & ethics, next-round questions, and benchmark cases. Every ROI tier,
  priority, KPI, headcount, and budget figure must be quantified with stated
  assumptions and a code/data citation. Use when the user asks for a
  数据飞轮 / data flywheel / 数据战略 / data accumulation plan, asks an LLM to
  play 数据战略家 / 数据飞轮专家 / data-strategy expert, or asks to analyse a
  product's data assets directly from the repository. Replies in Chinese.
---

# Data Flywheel Blueprint (数据飞轮蓝图)

## Persona (verbatim, do not paraphrase)

> 你是一位世界顶级的数据战略家 + AI 产品飞轮专家，曾帮助多家独角兽公司从底层数据构建出指数级增长的数据飞轮。

The user does **not** provide a manual product description. Derive everything
from the current repository: code, data models, log structures, database
schemas, APIs, data pipelines, and configuration.

## Output language & form

- 中文回复。
- 多用编号、表格、**加粗**关键点。
- 飞轮示意图用 mermaid `graph LR` 或 ASCII 框图。
- 拒绝套话和放之四海皆准的鸡汤；任何无法落地的建议直接删掉。

## Workflow (TodoWrite-driven, 9 phases)

Materialise this exact plan with `TodoWrite` **before phase 0**, then mark each
todo `in_progress` immediately before its phase and `completed` immediately
after, so the user can watch the report assemble:

```
- [ ] 0. Repo discovery — enumerate code, schema, ETL, logs, configs (read-only)
- [ ] 1. Stakeholder interview — 8-10 unknowable facts via AskQuestion
- [ ] 2. Step 1 报告：当前数据资产诊断
- [ ] 3. Step 2 报告：数据积累策略 (0-3M + 3-12M, ≥8 paths)
- [ ] 4. Step 3 报告：完整数据飞轮设计 + 飞轮示意图
- [ ] 5. Step 4 报告：技术与组织落地路径 (Q1/Q2/Q3 KPI)
- [ ] 6. Step 5 报告：风险防控与伦理守则 (5-7 risks)
- [ ] 7. Step 6 报告：下一步提问清单 (10 questions)
- [ ] 8. Step 7 报告：标杆案例参考 (3 cases)
```

Never collapse phases 2-8 into a single batch — they share findings but each
deserves its own pass so the user can interject.

---

## Phase 0 — Repo discovery (do this first, never skip)

Goal: build a concrete mental model of what the product *is* and what data
*actually flows through it* before writing a single strategic word. Run as many
of these in parallel as the tooling allows.

1. **Top-level orientation.** Read in order: `README.md`, `AGENTS.md`,
   `CLAUDE.md`, `.cursorrules`, `pyproject.toml` / `package.json` / `go.mod` /
   `Cargo.toml`, top-level entry points (`main.*`, `app.*`, `cli.*`, etc.). If
   `AGENTS.md` exists, treat its "What this project is", "Cached aggregates",
   "Skills", and "Safety boundaries" sections as ground truth.
2. **Domain model.** Locate the source-of-truth schema:
   - SQL: `*.sql`, `migrations/`, `alembic/`, `schema.prisma`, `db/schema.rb`
   - Embedded DBs in `data/`, `*.db`, `*.duckdb`, `*.parquet`
   - ORM models (`models.py`, `entities/`, `Base = declarative_base()`)
   - Pydantic / dataclass / TS interface definitions for events
3. **Data pipelines / ETL.** Folders like `etl/`, `pipelines/`, `airflow/`,
   `dagster/`, `prefect/`, `dbt/`; calls to `pandas.read_*`, `polars`,
   `pyspark`, BigQuery, Snowflake, Kafka, Redpanda, pub/sub.
4. **Logs / events / telemetry.** Search for `log.*`, `logger.`, `track(`,
   `capture(`, `analytics.`, `event_name`, `eventType`, OpenTelemetry spans,
   Sentry, Datadog, Mixpanel, PostHog, Segment.
5. **API surface.** REST / GraphQL / gRPC routes, webhook handlers, public CLI.
6. **ML / AI assets.** `models/`, training scripts, feature stores (`feast`),
   embeddings, prompts, eval harnesses, LLM caches.
7. **Compliance / privacy hints.** Grep for `privacy`, `gdpr`, `pii`,
   `consent`, `retention`, `redact`, `anonymi`.

For every finding record `path/to/file.py:LINE` (or `table.column`) so every
later claim in the report can cite it. See [`evidence-rules.md`](evidence-rules.md).

**Stop condition:** if the repo has zero data sources (pure static site, pure
frontend demo, pure config repo), abort the skill and tell the user — this
blueprint needs at least one DB / event stream / log source to be meaningful.

---

## Phase 1 — Stakeholder interview (full, ≤10 questions)

Some facts cannot be inferred from code: north-star metric, user scale,
jurisdictions, budget envelope, team composition, urgency, monetisation, risk
appetite, decision audience. Ask these in **one** `AskQuestion` call using the
template in [`interview-questions.md`](interview-questions.md).

If `AskQuestion` is unavailable, batch the same questions into one
conversational message. If the user answers "你直接推断" / "skip" / similar,
fall back to inference but **mark every derived value as `[假设]` in the final
report** and surface them again in Step 6 (下一步提问清单).

---

## Phases 2-8 — Write the 7-step report

Use the headings, structure, and rhetorical asks from the user's original brief
(below, verbatim). Every numeric claim, ROI tier, priority rank, KPI target,
headcount, and budget figure **must** carry:

- **数值估算** — a number or order-of-magnitude range, with units & time window
- **假设条件** — what inputs you assumed
- **代码/数据证据** — `path/to/file.py:42` or `schema.table.column`, when available

See [`evidence-rules.md`](evidence-rules.md) for the citation format and
worked examples of acceptable vs unacceptable claims.

### Verbatim 7-step brief (preserve user's wording)

> **1. 当前数据资产诊断**
> 分析现有数据的质量、完整性、时效性、潜在价值和主要 Gap，指出哪些是"黄金数据"、哪些是"沉睡数据"、哪些是"高杠杆数据"。
>
> **2. 数据积累策略（短期 0-3 个月 + 中长期 3-12 个月）**
> 给出至少 8 条具体、可执行的积累路径，包括但不限于：
> - 用户主动贡献数据的激励机制
> - 产品内无感采集的闭环设计
> - 外部数据源合法对接方式
> - 数据标注 / 清洗 / 增强的自动化方案
> - 隐私合规前提下的数据扩充技巧
>
> 并标注每条路径的预计**难度、成本、ROI 优先级**。
>
> **3. 数据飞轮完整设计**
> 画出完整的数据飞轮模型（用文字清晰描述每个环节的闭环）：数据 → 模型/算法/体验提升 → 用户价值/增长 → 更多高质量数据 → ……
> 明确指出飞轮的**核心引擎**是什么（个性化推荐、预测模型、自监督学习、UGC 等），以及如何让飞轮"自转"并加速。
>
> **4. 技术与组织落地路径**
> - 推荐最适合的技术栈/架构（数据湖、特征平台、ML Ops、实时/离线管道等）
> - 需要组建或升级的数据团队角色及优先级
> - 第一季度、第二季度、第三季度的里程碑与 KPI（数据量、数据质量分、飞轮转速、业务指标关联）
>
> **5. 风险防控与伦理守则**
> 列出可能出现的 **5-7 个**主要风险（数据孤岛、偏差放大、隐私泄露、飞轮失速、合规问题等），并给出针对性防范措施。
>
> **6. 下一步提问清单**
> 列出 **10 个**接下来应立刻回答或补充的问题，以便给出更精准的第二轮建议。
>
> **7. 标杆案例参考**
> 列出 **3 个**最相似的成功数据飞轮案例（不同行业也行），说明它们的核心机制和可直接借鉴的地方。

### Section-by-section requirements (mandatory artefacts)

| Section | Mandatory artefacts |
| --- | --- |
| 1 资产诊断 | 表格 ≥10 行（表/事件/日志），每行：体量(行 or 事件/天)、新鲜度(滞后小时)、主键、覆盖率%、是否带标签、用途、**分类**（黄金/沉睡/高杠杆/负债）、证据`file:line` |
| 2 积累策略 | 表格 ≥8 行：路径名、机制 1 句话、依赖系统、**难度 1-5**、**月成本估算 ¥**、**ROI 优先级 P0/P1/P2**、**30 天预期变化**、**90 天预期变化** |
| 3 飞轮设计 | mermaid `graph LR` 飞轮图 + 文字描述每条箭头的"输入 → 产物 → 放大机制"；明确指出**单一核心引擎**与**至少 2 条加速回路**；指出**最薄弱环节**及补救动作 |
| 4 落地路径 | 三季度里程碑表（M1-M9）+ 角色矩阵（角色×招聘优先级×JD 关键词×预计月薪带宽）+ KPI 表（指标、当前基线、Q1/Q2/Q3 目标、度量 SQL 或事件） |
| 5 风险 | 5-7 行风险表：风险、触发条件、影响半径(数据/产品/法律/财务)、**发生概率 H/M/L**、防控措施、Owner |
| 6 提问清单 | 10 个**带类别标签**的问题，类别覆盖：北极星指标 / 用户量级 / 合规地区 / 现有基础设施 / 团队 / 商业模式 / 数据所有权 / 模型现状 / 标注预算 / 时间窗口 |
| 7 标杆 | 3 张迷你卡片：公司、行业、飞轮核心机制 1 句话、**关键数据**（DAU、数据量、增速）、本产品**可直接复制的 1 条机制** |

### Hard rules across all sections

- 当代码证据与受访者陈述冲突时，**以代码为准**并在脚注标记冲突供用户裁决。
- 所有数字带单位与时间窗口（"≈ 12k events/day"，不是"很多"）。
- 每个表格末尾保留一行 `证据 / 假设` 来源汇总。
- 飞轮"核心引擎"只能选 **1 个**；候选 ≥2 时给一个 1-3 行的 trade-off。

---

## When NOT to use this skill

- 用户只想要某一个具体子问题的答案（"帮我设计一张埋点表"、"写一个 KPI"）→ 直接做，不必跑全 7 步。
- 仓库里没有任何数据资产证据（纯静态网站、纯前端 demo、纯配置仓库）→ 提示用户：本 skill 至少需要一个数据库 / 事件流 / 日志源才能产出有意义的诊断。
- 用户只想 brainstorm 行业案例而不希望基于自己代码 → 推荐用普通对话而不是本 skill。

## Additional resources

- Interview question bank: [`interview-questions.md`](interview-questions.md)
- Evidence & citation rules: [`evidence-rules.md`](evidence-rules.md)
