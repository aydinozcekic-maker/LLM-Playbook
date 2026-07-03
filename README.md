# AI and LLM Compliance Playbook

Practical compliance guidance for companies building, buying, deploying, or operating AI systems that use large language models.

This repository is written for product teams, engineering teams, security teams, legal teams, privacy teams, procurement teams, and executives who need a shared operating model for responsible AI implementation.

> This project is not legal advice. Use it as an implementation guide and evidence checklist, then confirm obligations with qualified counsel for your jurisdiction, industry, and use case.

## What This Repository Helps You Do

- Decide whether an AI or LLM use case is acceptable, restricted, high risk, or prohibited.
- Build an AI governance process that companies can actually operate.
- Create documentation that supports audits, customer due diligence, regulator requests, and internal approvals.
- Reduce privacy, cybersecurity, safety, bias, intellectual property, consumer protection, and operational risks.
- Set up contribution workflows so the community can suggest updates when laws, standards, or best practices change.

## Quick Start for Companies

1. Create an AI system register using [templates/ai-system-register.csv](templates/ai-system-register.csv).
2. Classify each AI system using [docs/01-company-ai-compliance-framework.md](docs/01-company-ai-compliance-framework.md).
3. Complete a risk assessment using [templates/risk-assessment.md](templates/risk-assessment.md).
4. Apply LLM controls from [docs/02-llm-implementation-controls.md](docs/02-llm-implementation-controls.md).
5. Review privacy obligations in [docs/04-data-protection-privacy.md](docs/04-data-protection-privacy.md).
6. Review model and vendor obligations with [templates/vendor-questionnaire.md](templates/vendor-questionnaire.md).
7. Prepare monitoring, logging, escalation, and incident response using [docs/06-monitoring-incident-response.md](docs/06-monitoring-incident-response.md).
8. Keep audit evidence using [docs/08-audit-evidence-register.md](docs/08-audit-evidence-register.md).

## Repository Map

| Path | Purpose |
| --- | --- |
| [docs/00-scope-and-disclaimer.md](docs/00-scope-and-disclaimer.md) | Scope, assumptions, and legal disclaimer |
| [docs/01-company-ai-compliance-framework.md](docs/01-company-ai-compliance-framework.md) | End-to-end company governance framework |
| [docs/02-llm-implementation-controls.md](docs/02-llm-implementation-controls.md) | Technical and operational controls for LLM systems |
| [docs/03-risk-assessment-template.md](docs/03-risk-assessment-template.md) | Detailed risk assessment method |
| [docs/04-data-protection-privacy.md](docs/04-data-protection-privacy.md) | Privacy, GDPR, UK GDPR, data protection, and individual rights |
| [docs/05-vendor-and-model-due-diligence.md](docs/05-vendor-and-model-due-diligence.md) | Supplier, model, API, open model, and data due diligence |
| [docs/06-monitoring-incident-response.md](docs/06-monitoring-incident-response.md) | Monitoring, issue handling, incident response, and reporting |
| [docs/07-jurisdiction-notes.md](docs/07-jurisdiction-notes.md) | Starter notes for EU, UK, US, and global frameworks |
| [docs/08-audit-evidence-register.md](docs/08-audit-evidence-register.md) | Evidence companies should keep |
| [docs/09-references.md](docs/09-references.md) | Official references and standards used |
| [docs/10-implementation-checklist.md](docs/10-implementation-checklist.md) | Production launch checklist |
| [docs/11-publish-to-github.md](docs/11-publish-to-github.md) | Steps for uploading and configuring the GitHub repository |
| [templates/](templates/) | Reusable templates for implementation |
| [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/) | Community interaction templates |

## Core Principles

1. **Accountability:** Every AI system has an owner, approver, risk rating, operating rules, and evidence record.
2. **Human rights and safety:** AI should not be used in ways that create unjustified harm, discrimination, manipulation, or loss of meaningful human control.
3. **Data protection:** Personal data use must be lawful, necessary, proportionate, secure, and explainable.
4. **Security by design:** LLM systems need controls for prompt injection, data leakage, tool misuse, supply chain risk, model abuse, and monitoring.
5. **Transparency:** Users, customers, employees, and affected people should receive clear information when AI materially affects them.
6. **Human oversight:** High-impact systems need trained humans with authority to intervene, override, pause, or stop the system.
7. **Evidence:** If a company cannot show the policy, test, decision, review, or log, it should assume it cannot prove compliance.
8. **Continuous improvement:** AI compliance is not a one-time launch checklist. It requires ongoing monitoring, retraining triggers, vendor review, and incident learning.

## Suggested Company Workflow

```mermaid
flowchart TD
    A["Propose AI use case"] --> B["Classify risk and legal duties"]
    B --> C["Assess data, model, safety, and security risks"]
    C --> D["Approve controls and launch conditions"]
    D --> E["Deploy with monitoring and human oversight"]
    E --> F["Review evidence, incidents, and changes"]
    F --> B
```

## How People Can Interact

Use GitHub Issues and Pull Requests:

- Open a **Rule Update** issue when a law, regulator guidance, or standard changes.
- Open a **Jurisdiction Update** issue for country-specific obligations.
- Open an **Implementation Question** issue when a team needs help applying the checklist.
- Submit a Pull Request with source links, clear reasoning, and a short explanation of the change.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution rules.

## Compliance Warning

AI rules vary by jurisdiction, sector, role, data type, risk level, and deployment model. A chatbot for internal drafting has a different risk profile from an AI system used for employment, credit, health, education, law enforcement, biometric identification, critical infrastructure, or access to essential services.

Use this repository to create a defensible baseline, not as a substitute for legal, privacy, security, or sector-specific review.

## License

This repository is licensed under Creative Commons Attribution 4.0 International. See [LICENSE.md](LICENSE.md).
