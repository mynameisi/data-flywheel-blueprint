# data-flywheel-blueprint

A [Cursor Agent Skill](https://cursor.com/docs/agent/skills) that turns the
agent into a senior **data strategist + AI product flywheel expert** and asks
it to produce a 7-step, repo-evidenced data-strategy blueprint for any product
whose code, schema, pipelines and logs live in the current repository.

The agent will:

1. **Discover** the repo (domain model / ETL / events / API / ML / privacy hints) before writing a single strategic word — every later claim cites a `file:line`.
2. **Interview** you on the ≤10 facts that *can't* be inferred from code (north-star metric, scale, jurisdiction, budget, team, risk appetite, …) via a single batched `AskQuestion`.
3. **Write** the 7-step report with mandatory tables and a quantified-evidence rule on every numeric claim:
   - 当前数据资产诊断（黄金 / 沉睡 / 高杠杆 / 负债 分类）
   - 数据积累策略（≥8 路径 × 难度 × 月成本 ¥ × ROI × 30/90 天预期）
   - 完整数据飞轮设计 + mermaid 飞轮图 + 单一核心引擎 + 加速回路
   - 技术与组织落地路径（Q1/Q2/Q3 KPI + 角色矩阵 + 月薪带宽）
   - 5-7 个风险（触发条件 / 影响半径 / 概率 / Owner）
   - 10 个下一轮提问
   - 3 个标杆案例 + 可直接复制的 1 条机制

Replies in **中文**.

## What makes it different

Most "数据飞轮" prompts produce strategy-deck clichés. This skill enforces the
**三件套** on every numeric claim:

```
[数值]   ≈ 12k events/day        (单位 + 时间窗口)
[假设]   假设 DAU 2k & 人均 6 次  (输入与口径)
[证据]   etl/ingest.py:84        (file:line, 或 schema.table.column)
```

A self-check pass at the end greps the report for words like `海量 / 大量 /
丰富 / 提升`, missing Owners, missing units — anything that fails the gate is
rewritten or deleted before delivery.

## Trigger

The skill auto-loads when you say things like:

- "做一份**数据飞轮**蓝图 / data flywheel blueprint"
- "扮演**数据战略家** / 数据飞轮专家 / data strategy expert"
- "基于代码仓库**分析数据资产** / 给我一份数据积累方案"

You can also explicitly invoke it: `用 data-flywheel-blueprint skill ...`.

## When NOT to use it

- 你只想要某个具体子问题的答案（写一张埋点表、出一个 KPI）→ 直接对话更快。
- 仓库里没有任何数据资产证据（纯静态站、纯前端 demo）→ skill 会主动拒跑。
- 只想头脑风暴行业案例而不基于自己代码 → 普通对话即可。

## Install

Cursor Agent Skills live in either your personal skills directory (used across
every project) or a project's local skills directory (shared with everyone
using the repo).

### Personal install (recommended)

The repo's layout matches the install layout — clone directly into the skills
folder:

```bash
git clone https://github.com/mynameisi/data-flywheel-blueprint.git \
  ~/.cursor/skills/data-flywheel-blueprint
```

Update later with `git -C ~/.cursor/skills/data-flywheel-blueprint pull`.

> **Do not install into `~/.cursor/skills-cursor/`.** That directory is
> reserved for Cursor's built-in skills and is managed automatically.

### Project install (commit it with the repo)

If you want every contributor on a project to have this skill available when
they open the repo in Cursor:

```bash
git clone --depth 1 https://github.com/mynameisi/data-flywheel-blueprint.git /tmp/dfb
mkdir -p .cursor/skills/data-flywheel-blueprint
cp /tmp/dfb/SKILL.md /tmp/dfb/interview-questions.md /tmp/dfb/evidence-rules.md \
   .cursor/skills/data-flywheel-blueprint/
rm -rf /tmp/dfb
git add .cursor/skills/data-flywheel-blueprint
git commit -m "chore: add data-flywheel-blueprint skill"
```

### Submodule (stay in sync with upstream)

```bash
git submodule add https://github.com/mynameisi/data-flywheel-blueprint.git \
  .cursor/skills/data-flywheel-blueprint
git commit -m "chore: vendor data-flywheel-blueprint skill"
```

## Layout

```
data-flywheel-blueprint/
├── SKILL.md                  # main skill: persona, 9-phase TodoWrite plan, 7-step brief
├── interview-questions.md    # the ≤10-question AskQuestion bank (Phase 1)
├── evidence-rules.md         # citation format + acceptable/unacceptable examples + self-check
├── README.md                 # this file
├── LICENSE                   # MIT
└── .gitignore
```

`SKILL.md` is the only file Cursor's skill loader reads up-front; the other
two are referenced one-level-deep and pulled in by the agent on demand.

## Contributing / customising

This skill is intentionally **generic**. If you want a project-specific
variant (pre-loaded with your warehouse tables, KPIs, and team roles), the
recommended pattern is to fork it into your project's `.cursor/skills/`
folder and inline the project facts into the relevant sections of `SKILL.md`.

Pull requests welcome for:

- Better fallback heuristics in Phase 0 (more frameworks / orms / event libs)
- More examples in `evidence-rules.md`
- Additional benchmark cases for Step 7 (with sources)

## License

MIT — see [LICENSE](LICENSE).
