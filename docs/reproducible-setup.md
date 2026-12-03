# Reproduce the validation environment

This setup is for contributors running the tools, evaluations, and repository
checks. The templates can be read without installing Python packages.

The requirement files declare supported dependency ranges. `requirements-lock.txt`
records exact direct and transitive versions resolved for Python 3.11 and later.
CI installs that file so each run uses the same reviewed environment.

## Install

From the repository root, with Python 3.11 or later:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --require-hashes --no-deps -r requirements-bootstrap.txt
python -m pip install -r requirements-lock.txt
python -m pip check
python -m pytest 10-mcp-agents 09-evals -q
python -m ruff check .
python scripts/verify_claims.py
```

On Windows, activate with `.venv\Scripts\Activate.ps1` in PowerShell.
Notebooks may need `jupyter` for an interactive editor; it is not required for
the notebook execution checks in CI. Live model calls require separate provider
setup and can incur costs. Never put API credentials in committed files.

## Refresh dependencies

Install [uv](https://docs.astral.sh/uv/) 0.13.4 or later and run from the repository root:

```bash
uv pip compile requirements-dev.in --python-version 3.11 --universal --no-header \
  --upgrade --output-file requirements-lock.txt
```

Install the regenerated lock in a fresh environment and run the checks above.
Confirm notebook execution in CI before merging. Commit the range changes and
lock together. The MCP SDK remains below version 2 because this server uses
the version 1 FastMCP interface; a major migration needs its own review.

Do not update `pydantic-core` independently of `pydantic`: the parent package
requires an exact core version. Regenerate the complete lock with compatible
parent versions rather than hand-editing transitive pins. `pip check` verifies
installed package contracts; the server import check separately verifies the
interface the application actually uses.

The lock does not prove that packages are vulnerability-free. Security updates
still need review and validation. Optional model SDKs installed for live runs
are separate from this offline environment.

## Reviewed dependency PR disposition (10 October 2026)

PR #42 supersedes #36: `uv pip compile requirements-dev.in --python-version
3.11 --universal --no-header --upgrade-package pydantic --output-file
requirements-lock.txt` resolves Pydantic 2.14.0 with its exact core 2.50.0.
Only those two lock entries changed. A clean Python 3.12 environment passes
`pip check`, 101 tests, Ruff, server import and self-description checks.
Dependabot groups the parent and core for future reviews, but the compiler and
CI remain the contract checks. Grouping alone cannot prove compatibility.

PR #39 was closed as incompatible with the supported MCP 1 interface.
MCP 2 migration is deferred to a separate implementation with an actual server
import and tool contract tests. MCP remains 1.30.0, below 2. No security alert
is dismissed and no dependency check is disabled. Owner: repository maintainer.

Local notebook kernel launch is constrained by socket permissions. Use the
exact-head CI notebook job as execution evidence, not a local pass.

## Consolidation, 13 October 2026

PR #42 now preserves the published README and links this setup from the
technical evidence page. It includes the focused lock changes from #35 (tzdata
2026.5), #37 (platformdirs 4.12.3), and #38 (wcwidth 0.9.2), with their original
commits recorded in Git history. No major MCP migration is included.

The clean Python 3.11 installation, `pip check`, 101 tests, Ruff, server import,
YAML parsing, internal links, and claim checks pass locally on macOS. Windows
CI additionally checks the conditional tzdata package and an actual timezone
lookup. Its result must pass on the current PR head before Windows installation
is claimed verified. Emscripten remains outside this tested platform coverage.

No branch update deploys the Pages site through the checked workflow; its push
trigger is `main`. A maintainer merge still requires explicit publication
approval. The dependency PRs can be closed as superseded only after the
consolidated branch and its new CI have been verified remotely.

## Certificate security update, 21 October 2026

The [Python security announcement](https://discuss.python.org/t/109576) requires
pip 26.2.2 or later and certifi 2026.10.19 or later after the eMudhra incident.
The bootstrap file pins the official pip wheel and its SHA-256 so an older pip
can install the fix without relying only on its affected certificate bundle.
Run the bootstrap and locked installation in each existing virtual environment.
Rebuild any containers and restart processes using the old bundle.

CI selects Node 24.22.1 or a later 24.x patch for Markdown tooling, following the
[Node security release](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases).
These source changes do not establish that external hosting has been updated.


## Timezone lock consistency, 3 December 2026

The Windows check compares installed `tzdata` with the single pin in
`requirements-lock.txt`, then loads America/Chicago and imports the MCP server.
The previous second hardcoded version rejected the compatible lock refresh in
[PR #64](https://github.com/ellehelvig/hr-ai-transformation-playbook/pull/64).
The lock now includes that proposal's 2026.6 pin. This change retains version
consistency checks; it does not skip them or claim Windows validation from a
macOS run. Windows CI must pass on the eventual PR head before merge.
