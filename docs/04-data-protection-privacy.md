# Data Protection and Privacy

AI and LLM systems often process personal data directly, infer personal data, or expose personal data through prompts, logs, embeddings, outputs, or integrations.

## 1. Privacy Questions Before Launch

- What personal data is processed?
- Why is the data needed?
- What is the lawful basis?
- Is any special category, sensitive, children's, employee, biometric, financial, health, or criminal data used?
- Is data used for training, fine-tuning, evaluation, logging, monitoring, or retrieval?
- Is personal data sent to a vendor or another country?
- How long is data retained?
- How can people exercise access, deletion, correction, objection, restriction, portability, or human review rights?
- Are automated decisions or profiling involved?
- Can the company explain the role of AI to affected people?

## 2. Data Minimization Rules

Companies should:

- Avoid sending personal data to LLMs unless necessary.
- Redact or pseudonymize personal data where possible.
- Use synthetic or anonymized data for testing where possible.
- Disable vendor training on company data unless explicitly approved.
- Limit logs to what is needed for security, quality, audit, and debugging.
- Set retention periods for prompts, outputs, embeddings, eval data, and logs.
- Delete data from vector stores and caches when source data is deleted or access is revoked.

## 3. Automated Decision-Making and Profiling

If an AI system makes, recommends, or materially supports decisions about people, assess:

- Whether the decision is solely automated.
- Whether the decision has legal or similarly significant effects.
- Whether profiling is used.
- Whether meaningful human review is available.
- Whether people receive required information.
- Whether people can contest or seek human intervention.
- Whether safeguards prevent unfair or discriminatory outcomes.

High-impact AI decision support should not be treated as low risk just because a human appears at the end of the workflow. The human must have meaningful authority, context, and time.

## 4. DPIA or Privacy Impact Assessment Triggers

Conduct a DPIA or equivalent privacy impact assessment when:

- Personal data is used in a novel AI system.
- The system processes sensitive data or children's data.
- The system uses profiling or automated decision-making.
- The system monitors employees, customers, or public behavior.
- The system may affect rights, access, eligibility, ranking, or opportunities.
- The system combines datasets in new ways.
- The system uses large-scale personal data.

## 5. Privacy Evidence

Keep:

- Data map.
- Lawful basis assessment.
- DPIA or privacy assessment.
- Vendor data processing terms.
- Transfer assessment where needed.
- Retention schedule.
- Data subject rights process.
- User notice or transparency text.
- Security and access control evidence.
- Deletion and revocation process for embeddings and logs.

