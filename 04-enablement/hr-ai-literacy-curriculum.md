# HR AI literacy curriculum

A 4-module learning program for HR professionals at all experience levels. Designed to be delivered as a facilitated series over 4–6 weeks, or adapted for self-paced completion.

**Total time:** about 7 hours of sessions, plus async reading and hands-on practice (roughly 8 hours in all)
**Format:** Workshop + async reading + hands-on practice
**Audience:** All People Team members
**Prerequisite:** None

**Lab prerequisite:** The facilitator confirms an organization-approved tool,
provider handling, and a synthetic-only data boundary before any exercise.
Modules 1-3 and the required governance approvals precede any real-work pilot.
This curriculum does not authorize employee-data processing.

---

## Program overview

| Module | Title | Duration | Format |
|---|---|---|---|
| 1 | How AI works, what HR professionals actually need to know | 90 min | Workshop |
| 2 | Using AI in your daily HR work | 2 hours | Workshop + lab |
| 3 | Governance, ethics, and responsible use | 90 min | Workshop |
| 4 | Building and scaling AI use cases | 2 hours | Workshop + project |

---

## Module 1: How AI works, what HR professionals actually need to know

**Learning objectives:**
- Explain the difference between traditional automation and generative AI
- Describe why AI "hallucinates" and how to mitigate it in HR contexts
- Identify which HR tasks are good candidates for AI assistance and which are not

**Session outline (90 minutes):**

| Time | Activity |
|---|---|
| 0:00–0:10 | Opening: What do you already believe about AI? (quick poll + discussion) |
| 0:10–0:30 | Concept: How LLMs work, without the jargon (facilitator presentation) |
| 0:30–0:45 | Concept: Hallucination, confidence, and why AI makes things up |
| 0:45–1:05 | Exercise: Spot the hallucination (participants identify errors in AI-generated HR content) |
| 1:05–1:20 | Discussion: Where should HR use AI? Where should we be cautious? |
| 1:20–1:30 | Wrap-up + homework: Try one AI tool before next session |

**Key concepts to cover:**

*What LLMs actually are:*
Large language models predict the next most likely word given context. They don't "know" things the way a database knows things, they pattern-match against training data. This is why they can sound authoritative while being wrong.

*The spectrum from rules to agents:*
```
Rules            →  Assist / Augment              →  Agent
(deterministic)     (a person decides or owns)       (a model acts across several steps)
```
Use rules when rules reliably give the right answer. Most HR uses of AI belong in the middle. An agent, where a model takes several actions through tools with limited review between them, has to earn that autonomy through evidence and brings new governance requirements.

*Prompt quality drives output quality:*
Clear prompts help define a task and its boundaries. Output quality also depends on the model, source material, workflow controls, and verification. A well-written prompt does not establish factual accuracy or safe HR judgment.

**Pre-reading (assign before session):**
- [Your organization's AI use policy](../03-governance/ai-use-policy.md)
- One-page primer on generative AI for non-technical audiences (create or source)

---

## Module 2: Using AI in your daily HR work

**Learning objectives:**
- Write effective prompts for HR use cases
- Use the prompt library for at least 3 HR workflows
- Identify when to use AI, when to verify AI output, and when not to use it

**Session outline (2 hours including lab):**

| Time | Activity |
|---|---|
| 0:00–0:15 | Share-back from Module 1 homework, what did you try, what happened? |
| 0:15–0:45 | Prompt engineering for HR: the four elements of a good prompt |
| 0:45–1:10 | Live demo: Onboarding plan, performance review draft, policy Q&A |
| 1:10–1:50 | Hands-on lab: Each participant works through 2 prompts using synthetic HR scenarios in organization-approved tools |
| 1:50–2:00 | Debrief: What surprised you? What didn't work? |

**The four elements of an effective HR prompt:**

1. **Role**: Define the task perspective, such as drafting support for an HRBP. A role instruction does not give the model professional authority.

2. **Context**: Provide the specific details the AI needs. Role, tenure, team size, situation. Don't make the AI guess.

3. **Task**: State clearly what you want it to produce. One output per prompt. "Draft a..." is clearer than "Help me with..."

4. **Constraints**: Define length, tone, format, exclusions, and the verification needed. Check whether the output follows them.

**Lab instructions:**

Participants choose 2 prompts from the library that are relevant to their current work:
1. Run the prompt with a fictional HR scenario in an organization-approved tool. Do not upload real employee, candidate, compensation, or confidential employer information.
2. Evaluate the output: What's useful? What's wrong or missing? What would you change before using it?
3. Iterate: Modify the prompt once based on what you learned and run it again
4. Note: What changed between run 1 and run 2?

**The verify-before-use rule:**

Introduce and reinforce this heuristic:
- Policy details → always verify against source system before sharing
- Legal requirements → always verify with Legal before relying on
- Factual claims → spot-check against a known source
- Tone and content → always read before sending; AI doesn't know your audience

---

## Module 3: Governance, ethics, and responsible use

**Learning objectives:**
- Apply the organization's AI use policy to real HR scenarios
- Identify the key legal risk areas in HR AI (bias, privacy, employment law)
- Complete a basic risk assessment for a new use case

**Session outline (90 minutes):**

| Time | Activity |
|---|---|
| 0:00–0:15 | Case study: Three HR AI failures and what we can learn (discussion) |
| 0:15–0:40 | Framework: What makes AI use in HR risky? Legal and ethical dimensions |
| 0:40–1:00 | Scenario practice: Is this use case okay? (small groups, 4 scenarios) |
| 1:00–1:20 | Walk-through: The risk assessment template |
| 1:20–1:30 | Q&A + open discussion |

> **This course is not legal advice.** It teaches HR teams which questions to take to counsel.
>
> **Why there are no legal dates here.** They change faster than a course does, and a wrong date taught with confidence does harm. Teach the questions below. Before each session, ask Legal which laws apply to your workforce, using the [official sources by name](../03-governance/README.md#key-dates-for-hr) as a starting list.

**Key legal risk areas to cover:**

*Bias and disparate impact:*
AI trained on historical HR data can encode and amplify past discrimination. A history in which 80% of engineering hires were male is a reason to examine labels, features, selection effects, and group outcomes; that proportion alone does not determine how a model will score resumes. Adverse impact testing is a core control. Confirm with Legal where it is required, and how often. See the [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework).

*Six questions that travel across jurisdictions:*
The laws differ in scope and detail. Most of them can be taught through the same six questions.

| Question | Why it matters | Laws to ask Legal about |
|---|---|---|
| Does this tool influence a decision about a person? | This usually decides whether special duties apply at all. "It only ranks" is rarely a safe answer. | EU AI Act, Colorado, Connecticut, California |
| Was the person told, and early enough? | Several laws require notice before the tool is used or before the decision. | Illinois, New York City, Colorado, Connecticut, California, Ontario |
| Could we explain the outcome in plain words? | An adverse decision can trigger a duty to explain the tool's part in it. | Colorado, EU AI Act, California |
| Can the person correct the data and reach a human who can change the result? | A review only counts if the reviewer has the authority, time and evidence to disagree. | Colorado, GDPR, UK, California |
| Have we tested for unfair outcomes, and kept the evidence? | Some laws require an audit. Others let a court weigh whether you tested. | New York City, Connecticut, New Jersey |
| Is this use off limits? | Some uses are prohibited or tightly restricted, such as reading employees' emotions at work. | EU AI Act, California |

*Three mistakes to correct in the room:*

- **"The vendor is responsible."** Regulators and courts have been clear that buying a tool does not by itself move the risk to the vendor. Ask what your contract says and what evidence the vendor will share.
- **"We have no AI law here."** New Jersey has no AI hiring statute, and its civil rights guidance still says existing discrimination law reaches automated tools. No AI bill does not mean no exposure.
- **"A human signs off, so we are fine."** Ask how often the reviewer disagrees with the tool. If the answer is never, or nobody knows, the review may be a rubber stamp. [The Human Boundary](https://github.com/ellehelvig/the-human-boundary) gives six tests for this.

*Activity, 10 minutes:* Pick one tool your team uses. Answer the six questions. Mark every "I don't know" and take that list to Legal. The list is the useful output.

*The "AI as a manager" trap:*
AI that monitors, evaluates, or scores employees without their knowledge, even for legitimate purposes, creates legal and trust exposure. Transparency is not just ethical, it's protective.

**Scenario practice cards:**

Print or share these four scenarios. Groups of 3–4 discuss: Is this use appropriate? What are the risks? What would you change?

> **Scenario A:** An AI tool automatically rejects resumes with gaps of more than 6 months without showing them to a recruiter.

> **Scenario B:** An HRBP uses an AI writing assistant to draft a PIP for an employee, then reviews and edits it before sharing with the manager.

> **Scenario C:** People Analytics builds an attrition risk model that scores all employees monthly and shares the scores directly with managers.

> **Scenario D:** An AI chatbot answers benefits questions for employees. It sometimes gives incorrect information but flags that users should confirm with HR.

---

## Module 4: Building and scaling AI use cases

**Learning objectives:**
- Apply the prioritization matrix to identify your team's highest-value AI use cases
- Define a use case with clear success metrics and governance requirements
- Draft a basic implementation plan for a low-complexity use case

**Session outline (2 hours):**

| Time | Activity |
|---|---|
| 0:00–0:15 | Opening: What does "scaling AI in HR" actually mean? |
| 0:15–0:45 | Framework: From idea to deployment, the use case lifecycle |
| 0:45–1:15 | Team exercise: Prioritization matrix applied to your team's top 5 ideas |
| 1:15–1:45 | Small group: Draft a one-page use case spec for your top-ranked idea |
| 1:45–2:00 | Gallery walk + feedback |

**Use case lifecycle:**

```
Discover → Prioritize → Design → Pilot → Evaluate → Scale
   ↑                                          |
   └──────────────── iterate ─────────────────┘
```

- **Discover:** What problem are we solving? Who feels it most?
- **Prioritize:** Use the matrix. Don't skip this.
- **Design:** Define inputs, outputs, human review gates, success metrics, and fallback
- **Pilot:** Small scope, high observation. 4–8 weeks.
- **Evaluate:** Did it work? For whom? What didn't?
- **Scale:** Expand with the lessons from pilot baked in

**One-page use case spec template:**

Participants complete this for their team's top-ranked use case:

```
Use case name:
Problem it solves (1 sentence):
Who benefits and how:
AI approach (Rules / Augment / Assist / Human-led / Analytics):
Data needed:
Human review gate:
Success metric(s):
What could go wrong:
Governance requirements (from risk assessment):
First step to move forward:
```

---

## Assessment and certification

An organization may choose to give participants who complete all four modules
and the hands-on components an **HR AI Practitioner** acknowledgment. This is a
proposed internal recognition, not an accredited certification or evidence of
professional competence. No delivery or learning outcome is claimed here.

Optional extension: Participants who complete a full use case spec and present it to the HR Technology team are recognized as **HR AI Champions**, an informal internal designation that supports peer enablement.

---

## Facilitator notes

These are facilitation suggestions, not measured delivery findings. Use synthetic examples; removing names alone does not establish anonymity. Do not upload real employee, candidate, compensation, or employer-confidential information for a training exercise.

- Budget flex time in Module 3 for questions and disagreement about risk.
- Protect time for the Module 2 lab, and check whether participants can identify errors and verify outputs afterward.
- Adapt synthetic scenarios to familiar workflows, without identifiable employee cases or confidential documents.
- Keep an AI skeptic on the facilitation team if possible. The best discussions happen when the room has range.
