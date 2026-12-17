# Deployer Checklist

Questions to resolve before deploying an HR AI system that touches EU-based workers or candidates. This is the employer-side counterpart to the vendor intake.

Mapped to Article 26 of the EU AI Act, with hooks into GDPR and existing HR practice. Not legal advice. Pair with Legal, Privacy, Works Council liaison, and HRBP review.

## Legal review before use

Use the [official-source index](README.md#legal-sources-for-hr) with Legal and Privacy to confirm system classification, applicable duties, timing and current guidance. This template does not maintain a legal calendar or establish compliance. Historical source reviews are not a substitute for that decision.

## Review questions and proposed operating controls

### 1. Use the system per the instructions for use

Ask Legal which instructions-for-use and human-oversight requirements apply. Record the named reviewer, training, authority and support needed for this use.

Action items:

- Store the version-locked instructions for use alongside the use case card.
- Re-confirm the use case still matches the intended purpose after every vendor model update.
- Confirm the named oversight owner has read the instructions and signed off.

### 2. Input data quality and control

Ask Legal and Privacy which input-data requirements apply. Record who controls each source and how suitability will be assessed.

Action items:

- Document the data feeding the system: source, refresh cadence, quality checks.
- Note any input data the vendor controls and that the deployer cannot fix.
- Run a representativeness check before go-live and at every major change.

### 3. Monitor operation and pause when needed

Agree monitoring, pause and notification duties with Legal and the provider before use.

Action items:

- Set monitoring cadence: weekly review of override rates, monthly fairness check, quarterly calibration.
- Pre-define the criteria that trigger a pause. Examples: override rate exceeds threshold, demographic disparity widens, vendor reports an incident, regulator opens an inquiry.
- Name who can press the pause button without further approval.

### 4. Keep the logs

Ask Legal and Privacy to approve a retention schedule for each log type. Do not infer a retention period from this template.

Action items:

- Confirm log export is enabled and tested.
- Record the approved retention and deletion rules, including any preservation hold.
- Document where logs live, who has access, and the audit trail on the logs.
- Include log preservation in any vendor termination plan.

### 5. Inform workers and their representatives

Ask Legal and the worker-representative liaison which notice or consultation steps apply, to whom and before which activity.

Action items:

- Identify the channel per jurisdiction: works council, union, employee representative body, direct notice where no body exists.
- Notice content covers: what the system does, what decision it influences, what data it uses, what the worker can do (review, contest, appeal), the oversight owner.
- Confirm notice and consultation timing with the local reviewer.
- Track sign-off per jurisdiction.

### 6. Use system output responsibly under Article 22 GDPR

Ask Legal and the DPO to assess automated-decision protections, meaningful human involvement, lawful processing and any explanation or contest route. Do not assume an AI Act timetable resolves GDPR questions.

Action items:

- Record how the human reviewer examines underlying evidence, challenges an output and can change the result.
- Ask Legal to confirm the lawful basis, safeguards, affected-person process and controller responsibilities.
- Document the approved analysis and its owner in the use case card.

### 7. Run a DPIA where required

Ask the DPO whether a data protection impact assessment is required for the actual processing and what must be completed before use.

Action items:

- Run a DPIA before go-live.
- Consult the DPO during the DPIA, not after.
- Re-run the DPIA when the system changes materially or the deployment scope expands.
- Where required by national law, consult the supervisory authority.

### 8. Fundamental rights impact assessment (Article 27)

Ask Legal whether a fundamental rights impact assessment is required for this organization and intended use, and who must receive it.

Action items:

- Determine whether your organization falls in scope.
- If yes, complete the assessment covering: process for using the system, deployment period, categories of natural persons likely to be affected, specific risks of harm, human oversight measures, measures to be taken if risks materialize.
- Notify the market surveillance authority of the results.

### 9. Inform affected people, cooperate with authorities, and respect Article 50

Ask Legal to identify applicable transparency and cooperation duties. Identify the audience, channel, content, owner and timing of each required notice.

Action items:

- Name the regulatory liaison for AI Act inquiries.
- Name who tells candidates and employees that they are subject to the system, and when (Article 26(11)). Article 26(7) covers workers and their representatives separately.
- Cover Article 50 transparency in the use case card if the system talks to people, generates synthetic content, or is used for emotion recognition ; ask Legal to assess prohibited uses before considering the system.

### 10. Stop if the system causes serious incidents

Agree incident definitions, reporting recipients, timing and pause authority with Legal and the provider.

Action items:

- Define "serious incident" in your incident playbook, aligned to AI Act and GDPR.
- Reporting timeline: serious incidents to the provider, and (in some categories) to the market surveillance authority.
- Run a postmortem using the [incident report template](incident-report-template.md) and update the use case card.

## Worker notice template (starting point)

Adapt per jurisdiction and consult Works Council liaison.

> [Company] uses [system name] to support [decision stage, for example: first-pass screening of inbound applications]. The system [what it does, for example: scores applications against role requirements]. A [oversight role, for example: senior recruiter] reviews the system's outputs and is responsible for the final decision. The system uses [data categories, for example: information from your application and résumé]. You can: request a human review, contest a decision, ask what data was used, and ask how the system reached its result. To exercise these rights, contact [named role and channel]. The process and wording require approval for the actual jurisdiction before this notice is used. The system version is [version], dated [date].

## Monthly monitoring template (starting point)

Thresholds below are fictional planning examples. They are not legal safe harbors or validated performance standards. Set and justify thresholds for the actual use before observing results.

| Metric | Threshold | This month | Owner | Action if breached |
|---|---|---|---|---|
| Override rate | 5 to 15 percent | | Oversight owner | Investigate calibration |
| Disparity ratio (4 / 5ths rule, where applicable) | 0.80 or higher | | HRBP | Pause and rerun fairness audit |
| Incident count | 0 | | Oversight owner | Postmortem and provider notification |
| Worker queries | Track only | | HR Ops | Quarterly review |
| Model version | Unchanged or noted change | | Oversight owner | Re-confirm IfU and intake card |

## Cross-links

- [EU AI Act intake template](eu-ai-act-intake-template.md): the per-use-case card that this checklist operationalizes.
- [Vendor intake checklist](vendor-intake-checklist.md): the evidence you collect from vendors before this checklist applies.
- [Risk assessment template](risk-assessment-template.md): the broader fairness and incident process.
- [AI use policy](ai-use-policy.md): the organizational frame.
