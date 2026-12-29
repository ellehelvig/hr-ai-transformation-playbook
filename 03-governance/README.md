# Governance

> **03 / GOVERN** · Translate principles, laws, and risk decisions into operating controls.

[← Prompt library](../02-prompt-library/README.md) · [Playbook home](../README.md) · [Next: Enablement →](../04-enablement/README.md)

---

**For:** HR, Legal, Privacy, and Compliance partners. **Start with:** [AI use policy](ai-use-policy.md), then the [one-page pre-screen](quick-reference-checklist.md).

Reference tools for responsible AI adoption in HR, informed by the [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) functions: Govern, Map, Measure and Manage. This is not a certification or a complete legal framework. None of this is legal advice. All documents should be reviewed by Legal and Privacy before adoption.

## Contents

| File | Purpose |
|---|---|
| [quick-reference-checklist.md](quick-reference-checklist.md) | One-page pre-screen on data privacy, employee consent, and bias mitigation. Start here, then go deep on the documents below. |
| [ai-use-policy.md](ai-use-policy.md) | Principles and requirements for HR AI use. Adapt for your organization. |
| [risk-assessment-template.md](risk-assessment-template.md) | Required before deploying any new HR AI use case. |
| [eu-ai-act-intake-template.md](eu-ai-act-intake-template.md) | Row-per-use-case intake for HR AI under the EU AI Act. Includes example cards. |
| [vendor-selection-framework.md](vendor-selection-framework.md) | Build vs. buy decision, and comparing vendors before you pick one to run through intake. |
| [vendor-intake-checklist.md](vendor-intake-checklist.md) | What HR AI vendors must hand over before you sign, renew, or deploy. |
| [deployer-checklist.md](deployer-checklist.md) | Questions for Legal and Privacy about deployment responsibilities. |
| [incident-report-template.md](incident-report-template.md) | Fill out when an HR AI system does something it shouldn't. Severity scale, root cause, corrective actions, and communication steps. |
| [pay-equity-governance.md](pay-equity-governance.md) | Review questions for compensation and pay-equity use cases. Privilege considerations, approved/prohibited AI use, and the required sign-off gate. |

## Legal sources for HR

Use these official sources as starting points for qualified Legal and Privacy review. This portfolio does not maintain a current legal calendar or determine which obligations apply to an employer, vendor or system. A reachable source link does not establish current scope, enforcement or compliance.

| Reference | Official source |
|---|---|
| GDPR, Article 22 (EU) | [Regulation (EU) 2016/679](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679) |
| NYC Local Law 144 | [Local Law 144 of 2021](https://legistar.council.nyc.gov/LegislationDetail.aspx?GUID=B051915D-A9AC-451E-81F8-6596032FA3F9&ID=4344524) |
| California FEHA automated-decision system regulations | [Civil Rights Council announcement](https://calcivilrights.ca.gov/2025/06/30/civil-rights-council-secures-approval-for-regulations-to-protect-against-employment-discrimination-related-to-artificial-intelligence/) |
| Illinois HB 3773 (Public Act 103-0804) | [Public Act 103-0804](https://www.ilga.gov/legislation/PublicActs/View/103-0804) |
| New Jersey Law Against Discrimination | [NJ Attorney General guidance](https://www.nj.gov/oag/newsreleases25/2025-0108_DCR-Guidance-on-Algorithmic-Discrimination.pdf) |
| EU AI Act, fines | [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1689), Article 99 |
| Texas TRAIGA (HB 149) | [HB 149, enrolled](https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.HTM) |
| EU Pay Transparency Directive | [Directive (EU) 2023/970](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023L0970), Article 34 |
| EU AI Act, transparency | [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1689), Article 50 |
| EU AI Act, emotion recognition at work (Article 5(1)(f)) | [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1689), Article 5(1)(f); [Bundesnetzagentur, prohibited practices](https://www.bundesnetzagentur.de/EN/Areas/Digitalisation/AI/08_ProhibitedPractices/start.html); AI Omnibus adopted text, [PE-CONS 30/26](https://data.consilium.europa.eu/doc/document/PE-30-2026-INIT/en/pdf), Article 1, point (7) |
| EU AI Act, AI literacy (Article 4) | [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1689), Article 4; [Commission AI literacy Q and A](https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers) |
| US Executive Order 14173 | [EO 14173, Federal Register](https://www.federalregister.gov/documents/2025/01/31/2025-02097/ending-illegal-discrimination-and-restoring-merit-based-opportunity) |
| OFCCP final rule rescinding the EO 11246 regulations | [Federal Register document 2026-17114](https://www.federalregister.gov/documents/full_text/html/2026/08/21/2026-17114.html) |
| Connecticut Public Act 26-15 | [Public Act 26-15](https://www.cga.ct.gov/2026/ACT/PA/PDF/2026PA-00015-R00SB-00005-PA.PDF) |
| California AB 1883 (Ch. 853, Stats. 2026) | [Chaptered AB 1883](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB1883); [date basis](claims/california-workplace-laws.json) |
| California AB 1331 (Ch. 851, Stats. 2026) | [Chaptered AB 1331](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB1331); [date basis](claims/california-workplace-laws.json) |
| California SB 951 (Ch. 860, Stats. 2026) | [Chaptered SB 951](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260SB951); [date basis](claims/california-workplace-laws.json) |
| California CPPA regulations | [CPPA announcement](https://cppa.ca.gov/announcements/2025/20250923.html); [final regulations](https://cppa.ca.gov/regulations/ccpa_updates.html) |
| Colorado SB 26-189 (ADMT Act) | [SB 26-189](https://leg.colorado.gov/bills/sb26-189); [Attorney General rulemaking page](https://coag.gov/ai/); [adopted rules (PDF)](https://coag.gov/app/uploads/2026/12/AdoptedRules02026-00360.pdf) |
| California SB 947 (Ch. 859, Stats. 2026) | [Chaptered SB 947](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260SB947), section 1526.7 |
| EU AI Act, high-risk HR systems | [Regulation (EU) 2026/1744](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1744) (the AI Omnibus) |
| EU AI Act, AI inside regulated products | [Regulation (EU) 2026/1744](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R1744) |

### Key dates for HR

**There are no dates in this playbook's table, on purpose.** When a skill or template says "see the Key dates row," it means the row with that name in the table above. Open the official source, then have counsel confirm what applies, from when, and whether it is being enforced.

Legal dates change faster than a reference toolkit can be checked. A stale date in a governance document is worse than none. The one exception is the [EU AI Act classifier skill](../11-skills/eu-ai-act-hr-classifier/SKILL.md), which needs the current high-risk date to do its job. Dated review notes elsewhere in the repository are historical records.

## The non-negotiables

Regardless of how you adapt these templates, three things are not optional:

1. **Humans make consequential employment decisions.** AI may inform, not decide.
2. **Provide notice and transparency** when AI influences processes that affect employees or candidates.
3. **Require fairness assessment and monitoring** for any use case that scores or ranks employees or candidates.

These are playbook design standards. Applicable legal requirements vary by jurisdiction and use case. If your governance framework does not protect these three things, it is not enough.

## Skills that run these documents

Four of the [agent skills](../11-skills/README.md) operate directly on this section: [hr-ai-vendor-review](../11-skills/hr-ai-vendor-review/SKILL.md) (pre-screen and vendor intake), [eu-ai-act-hr-classifier](../11-skills/eu-ai-act-hr-classifier/SKILL.md) (the 11-field card), [fairness-audit-prep](../11-skills/fairness-audit-prep/SKILL.md) (principle 3 and the monitoring template), and [hr-ai-incident-triage](../11-skills/hr-ai-incident-triage/SKILL.md) (Part 1 of the incident report). They produce drafts for Legal, not conclusions.
