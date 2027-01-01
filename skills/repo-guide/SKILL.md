---
name: repo-guide
description: "Find, install, convert, and apply The Agency specialist agents. Use when an agent needs to browse a division, activate an agent personality, run the original convert or install scripts, or follow this repository's agent-ready harness files."
---

# The Agency

1. Read [AGENTS.md](../../AGENTS.md).
2. Read [README.md](../../README.md) and the preserved original overview in [docs/original-readme.md](../../docs/original-readme.md).
3. Browse the specialist agent markdown files in the division folders, or open a file linked from the original roster. For Claude Code, the original README documents copying agents into `~/.claude/agents/`. For other tools, run `./scripts/convert.sh` and then `./scripts/install.sh`, or target one tool with `./scripts/install.sh --tool <name>`. Multi-agent playbooks live in [strategy/](../../strategy/) and worked examples live in [examples/](../../examples/).
4. Run the existing checks: `./scripts/lint-agents.sh`.
5. Finish with the four-line completion report defined in [AGENTS.md](../../AGENTS.md).
