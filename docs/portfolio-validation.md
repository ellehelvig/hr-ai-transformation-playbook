# Validation and limits

Dated review: 17 December 2026. These are executed software checks on fictional data, not recruiter feedback or evidence of organizational effectiveness.

Baseline commit: `0350843a92030b9f96f4153f7f54836238474e30`. The after column records execution from a fresh local clone of the review branch. GitHub PR checks are separate.

| Check | Command or method | Before | After |
|---|---|---|---|
| Clean locked setup | `python -m pip install --require-hashes --no-deps -r requirements-bootstrap.txt; python -m pip install -r requirements-lock.txt; python -m pip check` | Pass | Pass, fresh Python 3.12 environment |
| Tests | `python -m pytest 10-mcp-agents 09-evals -q` | 109 passed | 109 passed |
| Lint and claims | `python -m ruff check .; python scripts/verify_claims.py; python scripts/verify_curriculum_exports.py` | Pass | Pass |
| Notebooks | `Execute each 05-notebooks/*.ipynb with nbclient` | 3 passed | 3 executed successfully |
| Saved pilot example | `python3 09-evals/pilot-review/review.py review 09-evals/pilot-review/examples/ready/packet.json --as-of 2026-11-03` | eligible_for_human_review, production hold retained | eligible_for_human_review; production hold retained |
| MCP startup | `python 10-mcp-agents/server.py; initialize and list tools over stdio` | 6 tools returned | 6 tools returned |
| Package advisories | `pip-audit against installed locked environment` | Pillow 12.3.0 and Tornado 6.5.10 flagged; patched lock under review | 0 reported vulnerabilities; Pillow 13.0.0 and Tornado 6.6.2 |

## Runtime support

The baseline locked install succeeds on Python 3.11 by selecting an older NumPy branch, but the documented lock-refresh command cannot satisfy the current source requirement `numpy>=2.5.4` for Python 3.11. The full reviewed environment now requires Python 3.12 and CI is aligned. The no-package pilot reviewer retains its separate Python 3.11 support.

## Reproduce and interpret

Use the supported Python version and commands in the README. Python checks used 3.12 on macOS ARM64. Browser checks used Node 22.23.4 and the locked Playwright browser.

A passing test proves only its asserted behavior and cases. It does not prove fair summarization, independent routing coverage, authenticated approval, legal compliance, employee adoption or business outcomes.

## Not run

- A new paid live-model evaluation or provider cost/latency measurement.
- An unseen practitioner-authored evaluation or real employee pilot.
- Windows execution in this local audit, production access/privacy certification, or an exhaustive assistive-technology audit.

Check the PR’s exact-head CI before merging. Independent examples do not establish organizational outcomes.

## Deliberate failure and security scope

The saved Resolve failure packet still returns `pause` and exit code 1 intentionally. The Python 3.11 baseline environment also reported a vulnerable setuptools branch; it is outside the new full-environment support floor. The reviewed Python 3.12 installed environment reports zero known advisories. This does not scan arbitrary files a user might load into notebooks.

The active legal index and two linked intake/deployment templates now avoid live calendars and express review questions instead of unverified legal conclusions. Colorado’s remaining source summary was checked against the official legislature page. EUR-Lex bot challenges and California access blocks prevented a complete current legal verification of historical reference materials; those are not current guidance.
