# Company AI Compliance Framework

## 1. Governance

Every company deploying AI should define:

| Requirement | What Good Looks Like | Evidence |
| --- | --- | --- |
| AI policy | Approved policy covering acceptable use, prohibited use, approvals, data rules, oversight, and incident escalation | Policy document, approval record |
| AI owner | Named business owner for every AI system | AI system register |
| Risk committee | Cross-functional review for higher-risk use cases | Meeting notes, decision logs |
| Legal review | Legal and regulatory obligations assessed before launch | Legal assessment record |
| Privacy review | Data protection impact assessed before personal data is used | DPIA or privacy assessment |
| Security review | Threat model and security controls reviewed before launch | Threat model, test results |
| Human oversight | Humans trained and empowered to monitor, override, or stop the system | Training records, runbook |
| Change control | Material changes trigger reassessment | Change tickets, release notes |

## 2. AI System Register

Maintain an inventory of all AI systems, including experimental tools. At minimum, record:

- System name.
- Business owner.
- Technical owner.
- Purpose.
- Users and affected people.
- Model or vendor used.
- Data used.
- Personal data categories.
- Geographic markets.
- Risk rating.
- Approval status.
- Launch date.
- Review date.
- Known limitations.
- Monitoring owner.
- Incident contact.

Use [../templates/ai-system-register.csv](../templates/ai-system-register.csv).

## 3. Use Case Classification

Classify each use case before development and again before launch.

| Category | Description | Required Action |
| --- | --- | --- |
| Prohibited | Unacceptable legal, ethical, safety, or rights risk | Do not build or deploy |
| High impact | Could materially affect rights, employment, finance, health, education, safety, access to services, or legal position | Formal risk assessment, legal review, privacy review, human oversight, monitoring |
| Medium impact | Could affect customer experience, employee productivity, operations, or business decisions, but not normally rights or safety | Documented assessment, security controls, user notice where relevant |
| Low impact | Drafting, summarization, search, or productivity use with limited consequences | Lightweight assessment and acceptable use controls |
| Experimental | Internal testing only, no production data or external users | Sandbox controls, no production reliance |

## 4. Prohibited or Restricted Uses

Companies should prohibit or require executive approval for:

- Manipulative or deceptive AI that materially distorts a person's choices.
- AI that exploits age, disability, economic vulnerability, or other vulnerabilities.
- Unlawful discrimination or profiling.
- Solely automated high-impact decisions without lawful basis and safeguards.
- Unapproved biometric identification, emotion recognition, or sensitive attribute inference.
- AI systems used for employment, credit, education, health, essential services, law enforcement, immigration, or critical infrastructure without formal review.
- AI agents that can spend money, change records, contact third parties, make commitments, or execute code without scoped authorization and monitoring.
- Uploading confidential, personal, customer, regulated, or source code data to unapproved AI tools.

## 5. Approval Gates

Use these gates before production launch:

| Gate | Owner | Minimum Output |
| --- | --- | --- |
| Business approval | Business owner | Purpose, users, success criteria |
| Legal classification | Legal or compliance | Applicable obligations and restrictions |
| Privacy assessment | Privacy or DPO | Lawful basis, data minimization, rights handling |
| Security review | Security | Threat model, access controls, logging, test results |
| Model review | ML or engineering | Model choice, limitations, evaluation results |
| Human oversight plan | Business owner | Escalation, review, override, stop process |
| Incident plan | Operations or security | Severity levels, reporting path, response owner |

## 6. Lifecycle Requirements

AI compliance must cover the full lifecycle:

1. Ideation: define purpose and prohibited uses.
2. Design: classify risk, choose controls, assess data.
3. Build: implement security, privacy, evaluation, and documentation.
4. Test: test quality, fairness, robustness, privacy, abuse, and failure modes.
5. Launch: approve based on evidence.
6. Operate: monitor, log, review, and respond to incidents.
7. Change: reassess model, prompt, data, tools, vendor, market, or user changes.
8. Retire: archive evidence, revoke access, delete or retain data lawfully.

## 7. Minimum Policies

Companies should maintain:

- AI acceptable use policy.
- AI development and procurement policy.
- Data classification and AI input policy.
- Human oversight policy.
- AI security standard.
- AI incident response procedure.
- Third-party AI vendor policy.
- Employee training material.
- Customer or user transparency guidance.

