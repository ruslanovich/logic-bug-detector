# Logic Bug Detector

A coding agent skill for finding logic bugs. It combines agentic code review with informal correctness proofs.

The workflow is inspired by Anthropic’s December 2, 2026 study, [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs).

## Install and invoke

Clone the repository with `gh repo clone ruslanovich/logic-bug-detector`. The [skill](SKILL.md) and its [references](references) live at the repository root. Copy `SKILL.md` and the entire `references/` directory into the installation folder for your agent.

| Agent | Personal installation folder | Invoke |
| --- | --- | --- |
| Codex | `~/.agents/skills/logic-bug-detector/` | `$logic-bug-detector` |
| Claude Code | `~/.claude/skills/logic-bug-detector/` | `/logic-bug-detector` |

Start a new session in the project you want to review.
