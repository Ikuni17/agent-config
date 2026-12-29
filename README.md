# Agent configuration

Global instructions, role definitions, and skills for Codex and Claude Code. Each tool loads them through absolute symlinks into this repository.

Codex reads:

- `/Users/<user>/.codex/AGENTS.md` → `/Users/<user>/agent-config/codex/AGENTS.md`
- `/Users/<user>/.codex/agents` → `/Users/<user>/agent-config/codex/agents`
- `/Users/<user>/.agents/skills/<skill>` → `/Users/<user>/agent-config/skills/<skill>` for each skill

Claude Code reads:

- `/Users/<user>/.claude/CLAUDE.md` → `/Users/<user>/agent-config/claude/CLAUDE.md`
- `/Users/<user>/.claude/agents` → `/Users/<user>/agent-config/claude/agents`
- `/Users/<user>/.claude/skills/<skill>` → `/Users/<user>/agent-config/skills/<skill>` for each skill

`claude/CLAUDE.md` is a relative symlink to `../codex/AGENTS.md` (resolved from the link's own directory, so the absolute `~/.claude/CLAUDE.md` link chains through it), so both tools load one global instruction file; edit `codex/AGENTS.md`, not through the link. `skills/` holds the one copy of each role's instructions.

Create the links before starting a session, and start a fresh session in either tool after changes so it loads the updated instructions, agent definitions, and skills. This repository does not change the primary model, concurrency, or other `config.toml` or `settings.json` settings.

Use the same per-skill symlinks above for `epic-orchestrator`. The skill checks `gh` authentication and the `github/gh-stack` extension before starting.

## Workflow

The primary agent coordinates the fixed roles for repository changes and interacts with the developer. See `codex/AGENTS.md` for the orchestration; its `Tool mechanics` section holds that file's only tool-specific lines. Each role's instructions live in `skills/<skill>/SKILL.md` in the [Agent Skills](https://agentskills.io) format, which both tools read. `codex/agents/*.toml` and `claude/agents/*.md` are lean definitions that set the model and reasoning effort, load the role skill, and carry only harness-specific mechanics.

```mermaid
flowchart TD
    Main[Primary agent] -->|Issue plan / Plan mode| Planner[planner]
    Main -->|Direct change| Coder[coder]
    Planner --> PlanCheck[plan_validator]
    PlanCheck -->|Revise| Planner
    PlanCheck -->|Accept| Approval[Developer approval]
    Approval --> Coder
    Coder --> Review[code_reviewer] --> LocalCheck[finding_validator]
    LocalCheck -->|Accepted findings: one batch| Coder
    LocalCheck -->|No fixes or escalations pending| PR[Create draft PR / push update]
    PR --> UseLibra{Libra?}
    UseLibra -->|Not used| Ready[Ready + focus comments on review uncertainty]
    UseLibra -->|Applies| Libra[Libra review]
    Libra --> LibraCheck[finding_validator]
    LibraCheck -->|Accepted findings: one batch| Coder
    LibraCheck -->|No fixes or escalations pending| Ready
    Libra -->|Failed / unavailable / timeout| Draft[Draft handoff + caveat]
```

| Role | Responsibility |
| --- | --- |
| `planner` | Decision-complete planning of the requested change for developer approval |
| `plan_validator` | Independent accept/revise validation of plan scope, integration, and duplication |
| `coder` | Bounded implementation of approved plans and direct changes with proportional validation |
| `code_reviewer` | Correctness, scope, and duplication review of the complete change |
| `finding_validator` | Challenges local and Libra findings and accepts, rejects, or escalates them based on evidence and impact |

Reproducing a finding establishes what happens. The validator separately weighs whether a fix is warranted. The primary agent investigates escalations and asks the developer about remaining material questions before batching fixes or completing the review.

The workflow allows three plan corrections, three local review correction rounds per cycle, and three Libra correction rounds per PR. Each Libra review's accepted findings form one coder batch, followed by its complete local review cycle and one push. That batch consumes one Libra round and resets only the local counter to round one, leaving two additional local corrections. The Libra count persists across heads.

Libra is optional: repositories without it can become ready for human review after local review completes, with an explicit local-review outcome. Both completion paths add pending inline focus comments only for uncertainty that local review could not settle. A PR with no such uncertainty gets no comments, and the handoff says so.
