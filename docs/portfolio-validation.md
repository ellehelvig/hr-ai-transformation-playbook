# What was tested

Last run: 28 December 2026. All data is fictional.

| Check | Command | Result |
|---|---|---|
| Tests | `python -m pytest 10-mcp-agents 09-evals -q` | 109 pass |
| Lint | `ruff check .` | Pass |
| Claims in the README | `python scripts/verify_claims.py` | Pass |
| Curriculum downloads | `python scripts/verify_curriculum_exports.py` | Pass |
| Three notebooks and the MCP server | See [reproducible setup](reproducible-setup.md) | Last run 17 December 2026. Unchanged since |

## What this does not prove

- That employees will adopt these practices or that a business result will follow.
- That any use meets the law.
- That a model will behave the same way on real requests.
