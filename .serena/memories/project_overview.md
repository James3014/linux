# Nexus v7: Night Shift Code Factory

## Purpose
The project aims to transition from single-task AI coding to an automated "Night Shift" factory capable of producing 10+ PRs per night with a 95%+ success rate.

## Tech Stack
- **Language**: Python 3.9+
- **Database**: LanceDB (v2)
- **AI Models**: Multi-model (Claude for planning, Gemini for review)
- **Framework**: P-D-X-R-A-C (Plan, Diagnose, eXternal research, Repair, Audit, Crystallize)
- **Metadata**: JSON/JSONL (.musestate, plan.json)

## Key Commands
- `python3 scripts/nexus_cli.py nexus:bug --task "..."`: General bug fixing task.
- `python3 scripts/nexus_cli.py nexus:feature --task "..."`: Feature implementation.
- `codex-loop`: Core cognitive loop auditor.
- `uv run`: Preferred way to execute scripts with dependencies.

## Structure
- `scripts/core/`: Core orchestrator and contract definitions.
- `scripts/legacy/`: Deprecated duplicated scripts.
- `.muse_state`: Global task state persistence.
