# design-manager-agent

A Claude Code configuration implementing a **skill-orchestrated specialists** pattern for UX research strategy.

## Architecture

| Component | Type | Role |
|---|---|---|
| `scope-research` | Skill | Orchestrator — invoked on demand to coordinate the three specialists and synthesize their output |
| `design-researcher` | Subagent | Macro context, market trends, theoretical frameworks (JTBD, Double Diamond, Grounded Theory, Maslow, Activity Theory) |
| `ux-researcher` | Subagent | End-user friction, NN/g-grade methodology, cognitive/behavioral analysis |
| `service-designer` | Subagent | Frontstage/backstage blueprints, ecosystem mapping, systems synthesis |

**Default chain (net-new strategy):** sequential — `design-researcher` → `ux-researcher` → `service-designer`.
**Parallel mode (analysis of existing data):** `ux-researcher` and `service-designer` may run concurrently.

Subagent invocations are stateless — the skill instructs the main session to paste prior subagent output verbatim into the next subagent's prompt to chain insights.

## How to use

1. Clone this repo into a working directory and open it with Claude Code (`claude` CLI or VS Code extension).
2. Agents under `.claude/agents/` and the skill under `.claude/skills/scope-research/` load at session start.
3. Trigger the skill by either:
   - Typing `/scope-research` explicitly, or
   - Asking naturally — e.g. *"Scope a research strategy for [initiative]"*, *"Analyze these interview notes"*, *"What research do we need for this kickoff?"* — the skill's description matches these patterns.
4. The main Claude session will route to the appropriate specialist(s) and return a synthesized executive brief.

Orchestration rules live in `.claude/skills/scope-research/SKILL.md`.

## Why a skill, not a "manager" subagent

An earlier version of this repo had the orchestrator as a subagent (`design-research-manager.md`). That put it in the wrong layer — subagents are invoked statelessly via the `Agent` tool from the main session and cannot reliably spawn further subagents. The skill runs in the main session, which is the layer that *can* invoke subagents. Skills also load on demand (description-matched or explicit `/scope-research`) rather than bloating every session.

## Editing notes

- Each agent file needs YAML frontmatter with `name`, `description`, `tools`. Quote `description` in single quotes if it contains colons or embedded double quotes — unquoted colons break YAML and Claude Code silently drops the file.
- `name` must be kebab-case and match the filename.
- Scope `tools` narrowly per role. Specialists intentionally lack `Edit` / `Write`.
- The `description` field is what the orchestrator matches against to route work — keep trigger examples concrete.
- Restart the Claude Code session after edits; agents and skills load at session start.
