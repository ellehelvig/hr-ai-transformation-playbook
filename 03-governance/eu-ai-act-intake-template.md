# EU AI Act Intake Template

A row-per-use-case intake for HR AI systems. Fill one card before you adopt, build, or renew any HR AI tool that may touch EU-based workers or candidates.

This is not legal advice. Use it to structure the conversation with Legal, Privacy, and your vendor. Outputs should be reviewed by counsel before relying on them.

## Legal review before use

Use the [official-source index](README.md#legal-sources-for-hr) with Legal and Privacy to confirm system classification, applicable duties, timing and current guidance. This template does not maintain a legal calendar or establish compliance. Historical source reviews are not a substitute for that decision.

## The 11 fields

Every use case gets a card with these fields. Skipping a field is itself a finding.

1. **Use case and decision stage.** What the system does, and where in the employee or candidate lifecycle it sits (sourcing, screening, interview, offer, onboarding, performance, comp, promotion, internal mobility, retention, separation).
2. **Provider / deployer split.** Ask Legal whether the organization is a provider, deployer or both for this intended use. Record the basis and unresolved questions.
3. **Candidate Annex III hook and why.** Ask Legal which Annex III category, if any, fits the intended use. Record the proposed category and evidence without treating this card as a legal classification.
4. **Article 6(3) exemption question.** Ask Legal whether an exemption is available for the actual system and use. Record the analysis, including profiling and material influence on a decision. Do not approve an exemption through this template.
5. **Employer controls input data?** Yes / partial / no. Name who can inspect, correct and stop each data flow.
6. **Human oversight owner.** Named role, not a team. Who reviews outputs, who can override, who is on the hook if the system causes harm. If no individual can be named, the use case is not ready to deploy.
7. **Logs and records retained.** What gets logged, where and by whom? Ask Legal and Privacy to approve retention, deletion and preservation rules.
8. **Worker / representative notice needed.** Ask Legal and the worker-representative liaison who needs notice or consultation, through which channel and before which activity.
9. **GDPR Article 22 / DPIA touchpoint.** Ask Legal and the DPO to assess automated-decision protections, meaningful human involvement, controller responsibilities and any impact assessment. Record the review owner and unresolved questions.
10. **Vendor evidence requested.** Specific artifacts asked for: instructions for use, technical documentation summary, conformity assessment status, logging posture, oversight guidance, fairness testing results, incident reporting commitments.
11. **Current status.** One of: not assessed, likely limited risk, possible high-risk, counsel needed, blocked pending vendor evidence, approved, in monitoring.

## Summary view

A short rollup table for leadership and audit. Keep it current.

| Use case | Lifecycle stage | Provider / deployer | Annex III hook | Status |
|---|---|---|---|---|
| Resume screening AI | Sourcing / screening | Deployer | 4(a) recruitment | Possible high-risk |
| Interview scheduling bot | Sourcing / screening | Deployer | None (procedural) | Likely limited risk |
| Internal mobility recommender | Internal mobility | Deployer | 4(b) promotion / task allocation | Possible high-risk |
| Attrition analysis (segment-level inquiry) | Workforce inquiry | Provider + deployer | Classification requires review for the actual intended use | Counsel needed |
| Performance review summarizer | Performance | Deployer | 4(b) performance evaluation | Counsel needed |

## Example cards

All companies, review statuses, timing and retention choices below are fictional discussion inputs. They are not legal conclusions, approval records or recommended deadlines.

### Resume screening AI

1. **Use case and decision stage.** Vendor-licensed model scores inbound applications against job requirements. Recruiter sees ranked list. Used at first-pass screening for tech and ops roles in EU markets.
2. **Provider / deployer split.** Deployer only. No fine-tuning or substantial modification.
3. **Candidate Annex III hook and why.** Annex III point 4(a). System is used to filter and rank candidates, which directly influences who progresses to recruiter review.
4. **Article 6(3) exemption question.** No. Scoring materially influences the screening decision even with recruiter override available, because volume forces reliance on the ranking.
5. **Employer controls input data?** Partial. Job descriptions and screening criteria are ours. Training data and model weights are the vendor's.
6. **Human oversight owner.** Senior Recruiting Operations Manager. Reviews calibration monthly, can disable scoring for any req, owns appeal process.
7. **Logs and records retained.** Per-candidate score, model version, recruiter override, timestamp. Example retention of 24 months in vendor SaaS plus the ATS audit log, pending Legal and Privacy review.
8. **Worker / representative notice needed.** Yes for candidates (privacy notice updated, AI use disclosed in job posting footer). Works council notified 45 days before go-live in DE and FR markets.
9. **GDPR Article 22 / DPIA touchpoint.** Counsel and DPO review pending. A recruiter viewing the ranked list does not itself establish meaningful human involvement.
10. **Vendor evidence requested.** Instructions for use, bias audit summary, logging architecture diagram, conformity assessment status, SOC 2, DPA, incident notification SLA.
11. **Current status.** Possible high-risk. Blocked pending vendor conformity assessment documentation.

### Interview scheduling bot

1. **Use case and decision stage.** Chatbot finds mutual availability between candidate and interviewer panel. No assessment, no ranking.
2. **Provider / deployer split.** Deployer only.
3. **Candidate Annex III hook and why.** None. System performs a narrow procedural task and does not influence selection.
4. **Article 6(3) exemption question.** Not reached, because there is no Annex III hook. If counsel reads the bot as touching recruitment, the fallback is the narrow procedural task limb of Article 6(3). Document the analysis either way.
5. **Employer controls input data?** Yes.
6. **Human oversight owner.** Recruiting Coordinator Manager.
7. **Logs and records retained.** Scheduling logs only, 12 months.
8. **Worker / representative notice needed.** Standard candidate privacy notice covers it.
9. **GDPR Article 22 / DPIA touchpoint.** Scheduling-only intent. DPO must decide whether an impact assessment is required.
10. **Vendor evidence requested.** DPA, SOC 2, instructions for use.
11. **Current status.** Proposed scheduling-only use. Counsel and privacy review pending.

### Internal mobility recommender

1. **Use case and decision stage.** ML model surfaces internal candidates to hiring managers for open EU roles based on skills, tenure, and performance signals.
2. **Provider / deployer split.** Both. Vendor model, fine-tuned on our employee data.
3. **Candidate Annex III hook and why.** Annex III point 4(b). Recommendations materially affect access to promotion and task allocation.
4. **Article 6(3) exemption question.** No. Recommendations shape opportunity access and are not narrow procedural.
5. **Employer controls input data?** Yes for employee features. Vendor for base model.
6. **Human oversight owner.** VP Talent.
7. **Logs and records retained.** Recommendations shown to each manager, manager actions, employee opt-out status. 24 months.
8. **Worker / representative notice needed.** Yes. Works council consultation underway in DE, FR, IT, NL.
9. **GDPR Article 22 / DPIA touchpoint.** Human-review design and impact assessment need DPO and Legal review.
10. **Vendor evidence requested.** Fairness audit across protected groups (age, gender), model card, conformity assessment plan, logging posture.
11. **Current status.** Possible high-risk. Not approved; review the evidence and safeguards before any pilot.

## How to use this template

- Copy the 11-field block per use case. Keep the cards in version control.
- Update the summary table monthly.
- Review every card when: vendor changes model version, you add a new EU jurisdiction, you change the decision stage, regulatory guidance changes.
- Audit findings live as comments on the card, not in a separate tracker.

## Cross-links

- [Vendor intake checklist](vendor-intake-checklist.md): what the vendor must hand over before you complete a card.
- [Deployer checklist](deployer-checklist.md): what your organization owes once you deploy.
- [Risk assessment template](risk-assessment-template.md): the broader fairness, accuracy, and incident process. Run alongside this intake.
- [AI use policy](ai-use-policy.md): the organizational frame these checklists sit inside.
