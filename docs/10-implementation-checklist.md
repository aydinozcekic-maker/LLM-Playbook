# AI Implementation Checklist

Use this checklist before putting an AI or LLM system into production.

## A. Ownership and Purpose

- [ ] The system has a named business owner.
- [ ] The system has a named technical owner.
- [ ] The intended use is documented.
- [ ] Prohibited uses are documented.
- [ ] Users and affected people are identified.
- [ ] Success criteria are defined.

## B. Legal and Risk Classification

- [ ] The company role is identified.
- [ ] The system is classified as prohibited, high impact, medium impact, low impact, or experimental.
- [ ] Applicable jurisdictions are identified.
- [ ] Sector-specific rules are considered.
- [ ] Automated decision-making or profiling is assessed.
- [ ] High-impact use cases have legal and compliance approval.

## C. Data Protection

- [ ] Data inputs and outputs are mapped.
- [ ] Personal data categories are identified.
- [ ] Sensitive data categories are identified.
- [ ] Lawful basis or equivalent legal ground is documented.
- [ ] Data minimization controls are implemented.
- [ ] Retention periods are set.
- [ ] Data subject or individual rights process is defined.
- [ ] DPIA or privacy assessment is completed where needed.

## D. Security

- [ ] Threat model is completed.
- [ ] Access controls are implemented.
- [ ] Secrets are not stored in prompts, logs, or retrieval data.
- [ ] Prompt injection testing is completed.
- [ ] Output handling is secure.
- [ ] Rate limits and token budgets are set.
- [ ] RAG permissions are enforced at retrieval time.
- [ ] Tool and agent actions are scoped and logged.
- [ ] Kill switch is tested.

## E. Model and Vendor

- [ ] Model selection rationale is documented.
- [ ] Vendor due diligence is completed.
- [ ] Contract terms cover data use, retention, security, deletion, IP, and incident notice.
- [ ] Model limitations are documented.
- [ ] Model, prompt, retrieval, and tool versions are tracked.

## F. Testing and Evaluation

- [ ] Accuracy testing is completed.
- [ ] Hallucination testing is completed.
- [ ] Bias or fairness review is completed where relevant.
- [ ] Privacy leakage testing is completed.
- [ ] Safety testing is completed.
- [ ] Abuse and misuse testing is completed.
- [ ] Human review process is tested.
- [ ] Known limitations are documented.

## G. Transparency and Oversight

- [ ] User notice is drafted and approved.
- [ ] AI-generated content labeling is implemented where required.
- [ ] Human oversight owner is named.
- [ ] Escalation and appeal process is defined.
- [ ] Staff training is completed.

## H. Operations

- [ ] Monitoring dashboard or process is active.
- [ ] Incident response process is ready.
- [ ] Logs are protected and retention is defined.
- [ ] Review cadence is scheduled.
- [ ] Change control triggers are defined.
- [ ] Retirement and deletion process is defined.

## Launch Decision

- [ ] Approved for production.
- [ ] Approved with conditions.
- [ ] Not approved.

Decision owner:

Decision date:

Next review date:

