# HR AI Transformation Playbook

Independent portfolio work using fictional data. No measured business outcome or production-readiness claim.

A practical path for HR leaders from an AI idea to a governed pilot decision.
It covers choosing a use case, redesigning the work, governance, enablement, and evaluation, with runnable examples on invented data.

[Read online](https://ellehelvig.github.io/hr-ai-transformation-playbook/) · [Worked decision example](docs/pilot-decision-case-study.md) · [Evidence and limits](docs/evidence-index.md) · [Tests](https://github.com/ellehelvig/hr-ai-transformation-playbook/actions/workflows/ci.yml) · [Resolve demo](https://ellehelvig.github.io/peopleops-resolution-agent/)

[Walkthrough](https://ellehelvig.github.io/walkthroughs.html#playbook) · [Run locally](#try-a-pilot-evidence-review-no-packages) · [Evidence](docs/evidence-index.md)

The walkthrough opens in your browser and explains the workflow, what I learned, and its limits using fictional data.

## The HR problem and my decisions

**For HR, talent and AI enablement leaders:** an AI idea needs a workable task design, clear owners, manager practice and evidence for the next decision.

Elle Helvig defined the HR problems, operating model, and governance approach, and built the tools with AI-assisted development. I chose to keep evidence review separate from authorization: even a technically complete packet retains a production hold.

**What was tested:** saved pilot decisions, tool contracts and executable notebooks. The [dated validation record](docs/portfolio-validation.md) records actual commands and results. The examples do not establish employee adoption, business impact, legal compliance or independent model reliability.

## Start with one decision

- **Choose a use case:** [prioritization matrix](01-use-cases/prioritization-matrix.md) and [intake template](01-use-cases/intake-template.md).
- **Redesign the work:** [fictional People Partner example](01-use-cases/work-redesign-people-partner.md), with tasks split between rules, AI assistance, and people.
- **Plan adoption:** [literacy curriculum](04-enablement/hr-ai-literacy-curriculum.md), [facilitator guide](04-enablement/workshop-facilitator-guide.md), and [adoption plan](04-enablement/adoption-playbook.md).
- **Inspect the software:** [MCP tools](10-mcp-agents/README.md), [notebooks](05-notebooks/README.md), and [evaluation framework](09-evals/README.md).

## Inspect an evidence-based decision

The [pilot evidence review](09-evals/pilot-review/README.md) checks local fictional artifact bytes, version bindings, dates, and observations. Compare its ready, pause, stop, and preserved Resolve-failure examples. Every result keeps a production hold and grants no authorization. [Worked decision example](docs/pilot-decision-case-study.md).

[Resolve executive case study](https://github.com/ellehelvig/peopleops-resolution-agent/blob/main/docs/case-study.md) · [Practitioner pilot kit](https://github.com/ellehelvig/peopleops-resolution-agent/blob/main/docs/practitioner-pilot-kit.md)

## Try a pilot evidence review (no packages)

Requires Git and Python 3.11 or later for this no-package example. The full notebook/toolchain environment below requires Python 3.12 or later. From a directory where you want the clone:

```bash
git clone https://github.com/ellehelvig/hr-ai-transformation-playbook.git
cd hr-ai-transformation-playbook
python3 09-evals/pilot-review/review.py review 09-evals/pilot-review/examples/ready/packet.json --as-of 2026-11-03
```

Expected disposition: `eligible_for_human_review`, with the production hold still in place. The fixed date makes the fictional example reproducible. It grants no authorization.

From the same repository root, produce a browser-readable result:

```bash
python3 09-evals/pilot-review/review.py review 09-evals/pilot-review/examples/ready/packet.json --as-of 2026-11-03 --format html > pilot-review.html
```

Open `pilot-review.html` in your browser. To see a failed evidence gate, replace `ready/packet.json` with `resolve/packet.json`: the preserved historical snapshot produces `pause` and exits `1` intentionally. That packet preserves the original 0/16 observation; it is not the current Resolve regression score. No packages, API keys or model calls are needed.

[What the examples check and cannot prove](09-evals/pilot-review/README.md) · [Worked decision example](docs/pilot-decision-case-study.md)

## Run the full toolchain example

Requires Python 3.12 or later. From a directory where you want the clone:

```bash
git clone https://github.com/ellehelvig/hr-ai-transformation-playbook.git
cd hr-ai-transformation-playbook
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --require-hashes --no-deps -r requirements-bootstrap.txt
python -m pip install -r requirements-lock.txt
python -m pip check
```

From that same root and environment:

```bash
python - <<'PY'
import sys
sys.path.insert(0, "10-mcp-agents")
from comp_banding.tool import get_band_position
result = get_band_position("Recruiter", "IC3", "tier1", 105000, False)
print(result["human_review_required"])
PY
python -m pytest 10-mcp-agents 09-evals -q
python scripts/verify_claims.py
```

Expected example output: `True`. The input uses fictional benchmark data. It does not approve pay or establish compensation fairness. Read the [tool's handoff and limitations](10-mcp-agents/comp_banding/ENABLEMENT.md) before adapting it. Full setup, Windows activation, and dependency maintenance are in [reproducible setup](docs/reproducible-setup.md).

## How the pieces connect

```mermaid
flowchart LR
    Intake[Use-case intake] --> Design[Work redesign]
    Design --> Governance[Risk and policy review]
    Governance --> Prototype[Synthetic tools and notebooks]
    Prototype --> Evals[Evaluation evidence]
    Evals --> Decision[Human pilot decision]
    Decision --> Adoption[Enablement and monitoring]
    Evals --> Revise[Pause and revise]
    Revise --> Design
```

This is the proposed operating model. The diagram does not represent an automated approval or deployment system.

## Explore the reference materials

[Use cases](01-use-cases/README.md) · [Draft prompts](02-prompt-library/README.md) · [Governance](03-governance/README.md) · [Enablement](04-enablement/README.md) · [Notebooks](05-notebooks/README.md) · [Roadmap](06-roadmap/README.md) · [Workflow patterns](07-agentic-patterns/README.md) · [ROI measurement](08-roi-measurement/README.md) · [Evals](09-evals/README.md) · [MCP tools](10-mcp-agents/README.md) · [Agent skills](11-skills/README.md)

## Evidence and responsible use

These are reference materials and synthetic demonstrations. No completed employee pilot or measured business outcome is claimed, and a review flag in a tool response is not an enforced approval system.

The [evidence index](docs/evidence-index.md) distinguishes executed code from reference responses, proposed controls, and unvalidated model behavior. No prompt result or model-judge reliability is claimed without a recorded run. [Resolve](https://github.com/ellehelvig/peopleops-resolution-agent) is a separate workflow prototype with published failures and a production hold.

Human owners retain consequential employment decisions. Templates need adaptation and review by HR, Legal, Privacy, and Security as relevant. Legal scope and dates vary by jurisdiction; see the [governance sources and review dates](03-governance/README.md). This is not legal advice.

[MIT license](LICENSE) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Cite this work](CITATION.cff) · [Elle Helvig](https://github.com/ellehelvig)
