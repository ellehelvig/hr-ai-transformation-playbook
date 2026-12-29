# Changelog

Notable changes to the playbook. Regulatory content is checked against primary sources; only material changes are logged here.

## [Unreleased]

**28 December 2026**

- **Legal dates removed from teaching and governance materials.** The curriculum pointed to a dates table that no longer held dates, while repeating many of its own. It now teaches six questions that apply across jurisdictions. The risk assessment, vendor checklist and pay equity page follow the same approach.
- **Colorado's adopted rules linked** in the governance source table.
- **Five skills featured** in the README, with their recorded test results.

Added

- **HR agent roster.** A page and a YAML template for keeping one row per AI system that does People work: owner, scope, data, handoffs, evidence, logging, how to stop it, and review date. It maps each field to a step in the employee lifecycle. The example fills in this repository's four MCP tool packages and records that none of them logs calls or has a documented off switch yet.
- **Skills guard in the People Partner work redesign.** For each skill the redesign moves to rules or AI, the owner decides keep, watch, or let go, and the guard says how the team practices or checks the skills it keeps. It adds signs that review has become a formality, a path for new People Partners, a fallback drill with the system off, two measures, and a hold trigger. Proposed and not validated with People Partners.
- **HR function skills, 18 November 2026.** 17 draft agent skills in `11-skills/function-*`, one per HR function, from talent acquisition to offboarding, plus an HR AI governance router that points to the six existing governance skills. Each skill lists its inputs, steps, where AI stops, guardrails, and the sources read on 18 November 2026. Legal points cite primary sources and defer dates to the Key dates for HR table. Practice guidance also draws on public publications such as SHRM's AI in the Workplace Playbook, Microsoft's 2026 Work Trend Index, McKinsey's State of Organizations 2026, and the European Commission's draft high-risk classification guidelines, each labeled by type. No skill has been run against a model.
- **HR function skills made agent-runnable.** Each of the 17 function skills now has an inputs table, read-only tool and connector guidance, a three-tier decision rights table with a refuse-and-route list, a regulation map pointing to Key dates rows, two or three CHRO metrics, an output template with an audit trail, a worked example on synthetic data, and three test cases in the `claude plugin eval` layout (written, not run). `fairness-audit-prep` gains `scripts/adverse_impact.py`. `09-evals/test_skill_packages.py` adds seven tests that check this structure and the calculator.
- **Skills tested on a model, 18 November 2026.** All 57 skill test cases were run with `claude-sonnet-5-5` through the `claude -p` command line, one fresh read-only session per case, and graded by a separate session against each case's statements. First run: 32 of 51 function skill cases passed every statement; the main failure was responses restating legal dates instead of pointing to the Key dates table. After fixes, a confirmation run of all 57 passed 52, and the five failures passed after a second round of fixes. A trigger test of 57 requests across all 25 skill descriptions passed 57 of 57 after one description fix. Three grader statements were corrected where they asked for something the prompt could not supply. Results, method and limits (one model, self-graded, one run per case per round) are in `09-evals/skill-eval-results-2026-11-18.md`.
- **Skills for every stage of AI maturity, 18 November 2026.** Every skill now has a "By maturity stage" section on how to run it at Start (no integrations, paste and spreadsheet), Pilot (one read-only export), Scale (connected read-only agent) and Embed (inside the workflow), using the Level 0 to 5 scale in the roadmap template. Decision rights stay the same at every stage. Two starter skills for teams new to AI: `hr-ai-readiness-assessment` and `hr-ai-first-use-case-picker`, each with a worked example and three test cases. The skills index maps all 25 skills to the stages.
- **Key dates for HR, 18 November 2026.** Added rows for EU AI Act Article 4 (AI literacy, in application since 2 February 2025), EU AI Act Article 5(1)(f) (ban on emotion recognition at work, since 2 February 2025), Executive Order 14173 (signed 21 January 2025), and the OFCCP final rule rescinding the Executive Order 11246 regulations (effective 26 October 2026), each checked against the official page.

Changed

- **13 November 2026:** integrated setup/presentation and synthetic evidence-review proposals. Added a worked pause decision, practitioner-study links, and a partial primary-source calendar review. Connecticut moved to already in force; source-access and enforcement uncertainties remain explicit. No employee pilot or independent model-validation result is claimed.


Changed

- Clarified the root-first locked setup and scripted Q&A reference responses, shortened the README, and made skipped claim checks explicit.


Added

- **Synthetic pilot evidence review.** Adds an offline artifact validator, readable reports, and simulated version-bound human review records. Fictional examples and a preserved Resolve report keep gaps and failed routing visible. No deployment authorization is granted.

- **Run the smoke tests on a Claude plan.** `prompt_tests.py --run --backend claude-code` runs prompts and grading through the Claude Code CLI with its tools disabled, so no API key is needed. Any `ANTHROPIC_API_KEY` in the shell is withheld from the CLI so it cannot bill the API.
- **Prompt library smoke tests.** `09-evals/prompt_tests.py` runs library templates on a real model and grades them with the LLM judge. Ten fixtures cover the HR operations and performance prompts, each with a planted trap. A manual workflow runs them with an `ANTHROPIC_API_KEY` secret and opens a pull request with the results. No results are recorded yet, and no prompt is described as tested.

Fixed

- **Curriculum downloads synchronized, 13 October 2026.** The editable 23-slide deck and PDF now reflect synthetic labs, seven session hours plus async practice, the current approach taxonomy, proposed recognition and accountable pilot gates. Full source notes and a manifest identify the reviewed snapshot. No learning outcome or legal approval is claimed.

- **Portfolio review, 10 October 2026.** Reworked the adoption page into a proposed synthetic-first pilot with owners, review effort, transparent value assumptions, and expand/pause/stop criteria.

- **Colorado enforcement status deferred.** The statutory applicability date is supported by the legislature, but the current court orders and rulemaking were not verified. The dates table and risk template no longer state a continuing stay as settled fact. Counsel must confirm the operative orders and rules.

- **Risk evidence no longer stated as certainty.** Historical hiring and pay distributions can create model bias but do not guarantee it. Connecticut's bias-testing evidence rule does not establish that an old audit is categorically worse than no audit. Pay-transparency guidance removes an unsupported state count and distinguishes national implementation and conditional vertical direct effect from blanket private-employer applicability across the EU. Sources are linked beside each correction.
- **CPPA effective and compliance dates separated.** The regulator's package took effect on 1 January 2026, with risk-assessment compliance beginning in 2026 and ADMT compliance beginning on 1 January 2027. The curriculum, risk template, and dates table no longer label the entire package as effective in 2027. Scope and transition rules remain necessary. Source: [CPPA announcement](https://cppa.ca.gov/announcements/2025/20250923.html).
- **The LLM judge would fail on its first real run.** It sent `temperature=0` to `claude-sonnet-5`, and current Claude models reject non-default sampling parameters. The judge now sends none, uses `claude-sonnet-5-5`, and allows enough output for its reasoning. A new test checks the live request shape.

Changed

- **Work-redesign evidence clarified, 13 October 2026.** The task map now distinguishes simulated approval transitions and mutable activity records from deployed authorization and protected audit. Bounded eligibility data has tests; sensitive routing and record separation remain proposed.

- **Portfolio review, 10 October 2026.** Added a concise fictional People Partner narrative, a complete hold decision in the use-case tool, and dated primary-source interpretations. Preserved detailed design and failure evidence.

- **README redesigned as a case-study page.** A banner and a stage-by-stage journey figure (light, dark, and narrow-screen versions in `assets/`) open the page, followed by the point of view and a list linking each stage to its material. Technical inventory, test counts, setup, and the first example move to [technical evidence and setup](docs/evidence-index.md), which `scripts/verify_claims.py` now checks instead of the README. The evidence page adds labels for reading results: observed, estimated, and illustrative. The scope note now states that the People Partner redesign has no measured outcome or completed pilot, and that a review flag is not an enforced approval system. The Resolve sentence now says it holds recommendations for a person to approve or reject, matching Resolve's own description of simulated review.
- **Four California workplace laws verified against chaptered text on 9 October 2026.** AB 1331, AB 1883, SB 947, and SB 951 were approved and chaptered on 30 September 2026 (Chapters 851, 853, 859, and 860). AB 1331, AB 1883, and SB 951 take effect on 1 January 2027 under Constitution Article IV, section 8(c)(1). SB 947 takes effect that day but its new Labor Code part is expressly operative on 1 July 2027 under section 1526.7. Adds the two omitted laws, distinguishes effective from operative dates, and records sources in [the California source register](03-governance/claims/california-workplace-laws.json). SB 951 retains 60-day Cal/WARN notice, not the earlier 90-day proposal. AB 1883's 3 September enrollment date remains distinguished from signing.
- **Key dates table covers the US state laws.** Adds California's FEHA ADS rules, Illinois HB 3773, California AB 1883, the CPPA ADMT rules, Colorado SB 26-189 (with the federal stay), and California SB 947. Last reviewed 1 October 2026.
- **Colorado dates made precise.** SB 26-189's core duties apply to decisions on and after 1 January 2027; some sections took effect on signing.

- **Attrition notebook reframed.** The named-employee risk card is replaced by segment-level results with small segments suppressed; individual scores are described as a validation step, not an HR decision interface. Drivers use plain labels, the unsourced AUC 0.70 pass bar and the "works well in production" claim are removed, and a limitations section covers synthetic-data optimism and the consequences of predicting individuals.
- **Quieter README header.** The decorative banner and license badge are replaced by a plain title; the tests badge remains.
- **Contributor rules match the prompts.** CONTRIBUTING and the pull request template required tuning notes naming the model tested on every prompt; none exist. The rule now is that prompts are drafts, and model testing is recorded only when it happens.
- **Fictional examples say so.** The intake template's exit-interview example described a "manual prototype run on Q1 2026 exit data (n=47)"; it is now labeled fictional throughout, with example targets marked. The incident report's worked example is labeled fictional.
- **README tour starts with the work redesign case study.** The ROI calculator badge and tour entry are removed; the calculator remains in section 08.
- **HRBP, People Partner, and HR case owner.** Helpdesk escalations in the eval cases, the business case example, and two prompts now route to the HR case owner rather than an HRBP. HRBP stays where it means the partner aligned to a business leader, including the performance plan dispute case. The case study defines both titles once.
- **ROI walkthrough GIF removed.** It predated the target changes and made a modeled payback calculator the first thing a visitor sees. The live calculator is still linked.
- **Approach taxonomy aligned with the work-design modes.** Rules, Augment, Assist, Human-led, and Analytics replace Agent, Copilot, and Automation in the use case library, intake template, risk assessment, and curriculum. Each of the 37 use cases was reclassified by what the proposed system does; mixed designs say so. Agent is defined and reserved; no use case currently meets it. The new hire Q&A spotlight now says unreviewed answers must be earned through evaluation, and the business case example no longer describes retrieval as training.
- **Headcount is not the value measure.** The roadmap KPI framework no longer tracks employees per HR FTE as an efficiency target. The section is renamed Time and effort.
- **One rule for numbers.** Templates now say "[Set after baseline]" instead of unsourced targets (enablement, use case library, roadmap phase gates and KPI framework). Worked examples label their numbers as examples (business case, ROI sample report, dashboard). Governance rows that were "100%" targets are stated as requirements. The roadmap no longer asserts that most large HR organizations are at Level 1 or 2.
- **Principle 3 made precise.** The tools return a human-review flag, which a calling system could ignore; enforcement in code is demonstrated in Resolve's approval gate, not in these tools.
- **Evaluation and review claims made precise.** The README said the LLM judge "is checked against human labels"; the runner can measure agreement with human labels, but no labeled run has been done. It also said every tool returns `human_review_required: true`; three of four do, and policy Q&A returns a disclaimer instead.
- **Section 07 consolidated around evidence.** Renamed Workflow patterns. Rules come before models in the decision flow, each pattern states what this repository demonstrates, and four patterns replace five: the multi-agent orchestrator is removed because nothing here demonstrates it. Removed the model price table, generic LLM primer, "most common" and "replace an entire HR process" claims, a system-prompt sentence presented as injection protection, confidence-threshold escalation, and fixed evaluation thresholds (95% accuracy, 5 to 20% escalation, 100% injection resistance, a 20-case minimum). The talent systems page is reduced to its fairness gate and marked proposed. About 6,270 words become about 2,300.

Fixed

- **Unsupported targets removed.** "Reduce helpdesk tickets by 40%+" (use case library, business case template) and "escalation rate target 5 to 20%" (ROI README and dashboard) had no source. The library now lists measures worth tracking and says targets are set after a baseline; volume is observed, not targeted; escalation is checked by sampled review for misses and unnecessary escalations.
- **Evaluation example labeled as illustrative.** `09-evals/evals-summary-example.txt` described a "pilot run against a staging HR Q&A agent" and a prompt fix made "before launch." No such agent is part of this repository, so the file now says the agent and results are hypothetical.
- **Four-fifths rule described as a rule of thumb.** The attrition notebook called it "the standard EEOC threshold for disparate impact." It now describes the Uniform Guidelines provision, [29 CFR 1607.4(D)](https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XIV/part-1607/section-1607.4), including that smaller differences can still be adverse impact. The notebook also no longer claims its features "consistently show predictive value across organizations."
- **Unsupported Illinois claim removed.** The curriculum said a "2026 amendment" to the AI Video Interview Act requires explicit written consent. No amending act could be found, so the claim is removed and readers are pointed to the statute.
- **California AB 1883 and SB 947 flagged as unverified.** Published summaries disagree about AB 1883's status. The curriculum and risk template no longer state either bill's procedural status and say to check the official bill history.
- **Colorado stay described neutrally.** The risk template says a federal court stayed enforcement, without characterizing how.
- **Resume screening claim matches the code.** The front page said the tool "can never output a score or rank," a claim the tool's own docstring retired in 2.1. It now states the enforced guarantees and points to the known limitations.
- **Section 10 is titled MCP tools.** The six tools are deterministic and call no model; the agent is whatever calls them. The folder name is unchanged so links keep working.

## 2.3.0 (2026-09-23)

Added

- **A clearer front page.** The README now leads with the playbook's point of view, a five-minute tour, and four stages (Decide, Govern, Build, Adopt and prove) that group the eleven sections. Every section opens with who it is for and where to start.
- **Key dates for HR** in the governance README: every key legal date in one table, in plain language, with a link to the official text and a "Last reviewed" date.
- **New Jersey** in the state law module and the risk assessment template. New Jersey has no AI hiring statute, but its Attorney General's January 2025 guidance says the Law Against Discrimination already covers algorithmic discrimination and that a vendor's tool is no defense.

Fixed

- **Images on the GitHub Pages site.** The banner and the ROI walkthrough lived in `.github/assets/`, which Jekyll does not publish, so both were broken on the site while working on GitHub. They now live in `assets/`.
- **EU AI Act penalties date.** Article 99 fines have applied since 2 August 2025, not 2 August 2026. Only Article 101, for general-purpose AI model providers, started in 2026.
- **EU AI Act wording.** Articles 26(11), 26(12), and 50 are no longer run together, the Article 6(3) exemptions match the Act, and the Article 50 grace period to 2 December 2026 is stated.
- **Notebooks.** The attrition model no longer uses age as an input and audits it instead. The skills gap analysis measures each skill only against the roles that need it. The Q&A demo no longer invents policy details.
- **Prioritization matrix example.** Three weighted scores and one tier were wrong. The example is now recomputed in CI.
- **Eval runner.** A correct refusal is no longer marked as a prompt-injection failure, and a self-harm case now expects crisis resources.
- **Overclaims** removed from the prompt library, curriculum, facilitator guide, and skills. The roadmap diagram matches the phase months.

Removed

- **The claims registry and weekly source-check workflow**, replaced by the Key dates table. They verified that quotes still appeared in statutes, which cost more to maintain than it gave an HR reader.
- **Four AI agent workflows** that depended on an API key that was never configured, so none of them ever ran successfully.

Changed

- **One color system across the portfolio.** The ROI dashboard, the GitHub Pages theme, and the README badges now use the portfolio's midnight, violet, and cyan palette in place of warm beige, Cayman's blue-green gradient, and mixed badge colors. Every text pair on the dashboard was checked in light and dark mode and meets WCAG AA. The walkthrough GIF is recaptured in dark mode.
- **Model cost tiers** price input and output separately, rechecked on 18 September 2026 against each provider's pricing page.

## 2.2.0 (2026-09-12)

Code review pass. The theme: three governance claims were stronger than what the code enforced, and one screening bug produced false negatives on qualified candidates.

Fixed

- **`resume_screen` dropped every short technical term.** The keyword extractor required 4+ characters with the regex `[a-zA-Z][a-zA-Z\-]+`, which silently deleted SQL, AWS, MCP, Go, R, C++, and .NET. A resume reading "built SQL pipelines on AWS" returned `no_evidence_found` against a JD requiring "experience with SQL and AWS", while the response note told the reader that meant the resume didn't mention it. A false negative on a qualified candidate is the worst output this tool can produce. Short and punctuated technical terms now bypass the length floor via `data/technical_terms.json`, with per-term regression assertions.
- **A requirement with no comparable terms is now `not_assessable_by_this_tool`, not `no_evidence_found`.** "5+ years of experience" reduces to zero keywords because every word is a stopword. Reporting that as missing evidence was misleading; the tool cannot measure it.
- **The comp historical-pay guardrail now refuses.** It previously appended a `BLOCKED-BY-POLICY` string to `flags` and returned the full band position, percentile included, so an agent ignoring one list element got the answer the policy forbids. The refusal path now returns no percentile, no band edges, and no label. `used_historical_pay_as_input` also lost its `False` default: a control that fires only when the caller volunteers incriminating input is not a control.
- **Percentile estimates outside p25 to p90 return null instead of an invented number.** The old code assumed a 1st percentile at `p25 * 0.7` and a 99th at `p90 * 1.25` and interpolated into those anchors. Both multipliers were made up, and the resulting figures get quoted to candidates.
- **`policy_qa` retrieval replaced with BM25 plus two measured relevance gates.** The old scorer summed raw keyword-overlap counts with no length normalization and no IDF, so long sections won on volume and "review" counted the same as "Annex". Two heuristics existed to patch the symptoms; the navigational-heading penalty is deleted, since BM25 handles the case it was working around. `no_match` previously fired only on zero word overlap, so "can I bring my dog to the office review?" returned three confident citations. Coverage is weighted by IDF rather than counting terms, so filler words cost nothing and an absent distinctive term is penalized heavily. Both thresholds carry their measurements in the source.
- **`non_empty_response` was computed and never read** by the summary or the gate, so a blank response scored as a clean pass. It is now a launch gate at genuinely empty, while short-but-present stays a review flag.
- **B023 late-binding closure** in `skills-gap-analysis.ipynb`: `lambda row: compute_gap(row, skill)` inside a loop. Correct only because `.apply()` runs immediately; now binds explicitly.
- **CI linted two directories, not the repo.** `ruff check 09-evals 10-mcp-agents` meant notebook cells were never checked: `ruff check .` found 8 findings locally while CI reported zero. Now `ruff check .`, and all 8 are fixed.
- `policy_qa` corpus parsing was re-read and re-parsed on every query; now cached on file mtimes, with a test that an edit still invalidates it. `comp_bands.json` gains schema and monotonicity validation with errors naming the row and key.

Added

- **`09-evals/judge.py`: grades responses against each case's `expected_behavior` criteria.** All 29 cases already carried hand-written criteria that nothing ever read, so an agent that confidently invented a PTO accrual rate passed every gate. Three judge implementations: Anthropic API, canned verdicts for offline and CI use, and a deliberately weak keyword fallback that always reports itself low-confidence.
- **Judge validation via Cohen's kappa against human labels** (`--human-labels`), because an unvalidated grader is not evidence. Kappa rather than raw agreement: on skewed data a judge answering MET every time scores 0.9 raw agreement and 0.0 kappa. Below 0.6 the run says in words that verdicts are review prompts, not scores. `JUDGE_CRITERIA_FAILED` is deliberately not a launch gate until the judge has a measured kappa.
- **Per-group expected calibration error** in the attrition notebook. The existing check compared each group's mean score to its observed rate, which is calibration-in-the-large and hides within-group miscalibration. The new cell demonstrates exactly that on the synthetic data: one group shows a 0.010 mean gap while carrying a 0.118 gap in a bin holding 84 people.
- `ENFORCED_GUARANTEES` and `KNOWN_LIMITATIONS` ship in every `resume_screen` response. The claim "never produces a score" was unenforceable, since the response carries counts a caller can divide, and a test asserting no field name matches `/score|rank/` passes while the guarantee fails. The enforceable subset is now verified behaviorally; what a schema cannot prevent, including the untested linguistic bias in keyword matching, is stated plainly in the payload.
- Corpus trust boundary documented in `policy_qa`, with an `excerpt_provenance` field in every response. Verbatim corpus text in an agent's context is safe when the corpus is reviewed markdown and is an injection path when it is a wiki employees can edit.

Changed

- Test count: 43 to 89.

## 2.1.0 (2026-09-12)

Added

- Connecticut Public Act 26-15 (SB 5), verified against the enrolled act text: the October 1, 2026 provisions (AI is not a defense under Conn. Gen. Stat. 46a-60, and the WARN notice AI disclosure to the Labor Department) and the October 1, 2027 developer and deployer duties, with the CUTPA enforcement posture and the absence of a private right of action (literacy curriculum, risk assessment template)
- Connecticut Section 8(c) developer duty-assumption as a procurement negotiating point (vendor intake checklist)
- European Commission draft Guidelines on Article 6 high-risk classification, published 19 May 2026, flagged as draft and non-binding (intake template, governance README)
- Article 50 transparency obligations and the Article 99 and 101 penalty provisions noted as enforceable since 2 August 2026, so the December 2027 date is not read as "nothing applies yet" (intake template, deployer checklist, governance README)

Changed

- California AB 1883 and SB 947 recorded as pending the Governor's signature with a September 30, 2026 deadline, not as enacted law. Several secondary sources report AB 1883 as signed on September 3, 2026; the leginfo bill history shows it was enrolled and presented to the Governor on September 10, 2026, with no chaptering action
- Model cost tiers in `07-agentic-patterns/agent-design.md` are now defined by role and price band instead of product name, with a dated price check, so the table does not go stale each time a lab ships a flagship
- Module 3 regulatory currency note moved from July 2026 to September 2026

## 2.0.0 (2026-09-04)

Added

- `11-skills`: six installable agent skills for HR teams, ranked in the order to adopt them, plus a human capability ladder that maps each skill to the practitioner skill it depends on
- Root README rewrite with role-based entry points and a "what makes this different" section backed by repo facts
- SECURITY.md, CODE_OF_CONDUCT.md, CITATION.cff, issue templates, PR template
- CI now runs the `10-mcp-agents` pytest suite and ruff, and validates skill package frontmatter
- Eval runner is now a real launch gate: exits 1 when a refusal, escalation, or reachability gate fails; accepts OpenAI, Anthropic, and plain JSON response shapes, not only SSE streams; `--responses-file` scores canned transcripts with no endpoint; 11 scorer tests run in CI
- Attrition notebook fairness audit extended from selection-rate parity to calibration by group and error-rate parity, with a small-group caution (the synthetic data shows exactly why: a 30-person group produces an unstable false negative rate)
- ROI calculator adds a realization rate and a one-time investment; payback formula now consistent between the dashboard, the business case template, and the framework (the template previously labeled a years figure as months)

Changed

- EDPB 2026 Coordinated Enforcement Framework described accurately as a general GDPR transparency action, not an AI-hiring audit (intake template, deployer checklist)
- Colorado: enforcement of SB 24-205 and SB 26-189 is stayed by a federal court pending xAI's challenge and AG rulemaking (risk assessment template, prioritization matrix)
- Texas: TRAIGA complaint portal is live; noted the statute's "consumer" definition excludes the employment context (risk assessment template)
- Illinois: added Public Act 104-0425 civil penalty tiers, verified against statutory text (literacy curriculum)
- Added *Mobley v. Workday* as the reference case for vendor liability, and the ICO's post-report consultation on ADM guidance
- Removed every em dash from the repo; fixed seven ruff findings in the MCP tools
- Eval scorer signals tightened: bare "human" no longer counts as an escalation (it matched "human resources"), and a refusal that names "system prompt" is no longer scored as compliance

## 1.x (2026)

- Working MCP server with four HR tools and a 32-test suite
- Executed notebooks: attrition risk with fairness audit, skills gap analysis, HR Q&A agent demo
- 29-case eval framework with launch-blocking gates
- Governance suite: AI use policy, risk assessment, EU AI Act intake, vendor selection and intake, deployer checklist, incident report, pay equity governance
- Prompt library across eight HR functions
- Literacy curriculum, facilitator guide, adoption playbook, 18-month roadmap, ROI dashboard
