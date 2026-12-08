# Funnel Dashboard Spec

Writes a funnel measurement spec so builders and readers share one definition of every metric.

## What it does

Teams often build a dashboard before deciding what question it answers. The result is a wall of
charts nobody trusts: two numbers named "leads" mean different things, the CRM and analytics tool
disagree, and nobody knows when data refreshed. This skill writes the **specification for a funnel
measurement system**: questions, stages, metric definitions, sources, dimensions, layout, refresh,
QA, and ownership. It is a spec, not a report or the dashboard itself, so builder and reader share
one definition of every metric.

## When to use

**Use when:**
- Two teams report different numbers for the same funnel stage.
- A dashboard is being requested and needs a definition before build.
- The team is choosing tools and needs to know the required data.
- Metrics need owners, refresh rules, and a QA check.
- A funnel must be defined end to end from first touch to closed deal.

**Do not use when:**
- The user wants the weekly narrative. Use `weekly-gtm-report-card`.
- The user wants existing records audited for staleness. Use `pipeline-hygiene-review`.
- The user wants a general GTM diagnosis. Use `gtm-systems-audit`.
- The user wants fabricated benchmarks to fill a chart. Refuse.

Trigger phrases: "spec our funnel dashboard", "define our funnel metrics", "why do our numbers not
match", "build a marketing dashboard", "what should we track".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/funnel-dashboard-spec` | `.claude/skills/funnel-dashboard-spec` |
| OpenAI Codex | `~/.agents/skills/funnel-dashboard-spec` | `.agents/skills/funnel-dashboard-spec` |
| OpenCode | `~/.config/opencode/skills/funnel-dashboard-spec` | `.opencode/skills/funnel-dashboard-spec` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/funnel-dashboard-spec.git ~/.claude/skills/funnel-dashboard-spec
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/funnel-dashboard-spec.git ~/.agents/skills/funnel-dashboard-spec
```

Older Codex builds read `~/.codex/skills/funnel-dashboard-spec` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/funnel-dashboard-spec.git ~/.config/opencode/skills/funnel-dashboard-spec
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

A dashboard specification with labelled sections:

```
## Purpose & Decisions
## Funnel Definition
## Metric Dictionary
## Data Sources & Lineage
## Dimensions & Filters
## Layout
## Refresh & QA
## Ownership & Access
```

Worked example (fictional, illustrative): **Warisan Growth Sdn Bhd**, a fictional Klang Valley
agency, specifies a funnel from ad click to closed deal. The metric dictionary defines "qualified
lead" once, sourced from the CRM lifecycle field, and maps analytics sessions to CRM deals through a
documented join. Refresh is daily, with a reconciliation check between ad platform clicks and
landing-page sessions.

No targets or benchmarks are added; the spec defines measurement, not performance.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 87.5) on 2026-12-06.

## Regional notes

Malaysia-first: default to Malaysian business days, RM for revenue, and local channel realities such
as WhatsApp and marketplace platforms. Do not assume a US or Singapore channel mix.

PDPA: dashboards should report aggregates, not identifiable personal data. Minimise fields, exclude
sensitive data, and do not export personal data to a third-party tool without a lawful basis.

**Portability notes (SEA):** platform availability, channel mix, and data-protection law change by
country; keep the definition discipline and swap local sources.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
