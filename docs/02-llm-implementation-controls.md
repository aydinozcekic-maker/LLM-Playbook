# LLM Implementation Controls

This guide covers controls for LLM applications, including chatbots, copilots, RAG systems, fine-tuned models, and AI agents.

## 1. Architecture Controls

| Control | Requirement | Evidence |
| --- | --- | --- |
| System boundary | Document model, prompts, tools, retrieval sources, integrations, logs, and user groups | Architecture diagram |
| Data flow map | Show where data enters, is transformed, is stored, and leaves the system | Data flow diagram |
| Environment separation | Separate development, test, and production data and credentials | Environment policy |
| Model access control | Restrict who can call models, change prompts, update retrieval sources, or enable tools | Access review |
| Model and prompt versioning | Version prompts, model settings, tools, retrieval configs, and safety rules | Change log |
| Kill switch | Ability to disable the AI feature or high-risk capability quickly | Runbook and test record |

## 2. Prompt and Instruction Controls

- Store system prompts in version control or an approved configuration store.
- Review prompts for hidden policy decisions, legal claims, unsupported promises, or unfair treatment.
- Do not rely on prompts alone for security or compliance.
- Separate system instructions, developer instructions, retrieved context, user input, and tool outputs.
- Treat retrieved web pages, documents, emails, tickets, and user content as untrusted input.
- Add prompt injection tests for direct and indirect attacks.
- Avoid placing secrets, credentials, hidden policies, or sensitive customer data in prompts.

## 3. Retrieval Augmented Generation Controls

For RAG systems:

- Classify every knowledge source before indexing.
- Enforce document-level authorization at retrieval time.
- Prevent users from retrieving documents they could not access outside the AI system.
- Track source document IDs in outputs where possible.
- Use freshness rules for time-sensitive content.
- Remove stale, revoked, confidential, or legally restricted content from indexes.
- Test for cross-tenant leakage.
- Log retrieval source IDs for audit and debugging.

## 4. AI Agent and Tool Controls

AI agents need stronger controls because they can act, not only answer.

| Capability | Required Control |
| --- | --- |
| Read data | Least privilege and purpose restriction |
| Write records | Human confirmation or policy-based approval |
| Send messages | Recipient, content, and rate controls |
| Execute code | Sandbox, network limits, dependency controls, timeout |
| Spend money | Budget limit, approval workflow, audit log |
| Call external APIs | Allowlisted tools, scoped tokens, secret handling |
| Chain actions | Step limits, state tracking, rollback plan |

Agents should not receive broad credentials, unrestricted internet access, uncontrolled filesystem access, or permission to perform irreversible actions without oversight.

## 5. Security Controls for Common LLM Risks

| Risk | Control Examples |
| --- | --- |
| Prompt injection | Instruction hierarchy, untrusted content labeling, tool call confirmation, adversarial testing |
| Sensitive data disclosure | Data loss prevention, output filtering, access control, redaction, no secrets in prompts |
| Supply chain risk | Vendor due diligence, model provenance, dependency scanning, SBOM where applicable |
| Data poisoning | Source approval, dataset integrity checks, embedding index review, change monitoring |
| Insecure output handling | Treat model output as untrusted, sanitize before rendering or executing |
| Excessive agency | Tool allowlists, least privilege, human approval, action limits |
| Model denial of service | Rate limits, token budgets, input size limits, cost alerts |
| Overreliance | Human review, confidence thresholds, user warnings, fallback process |
| Model theft or extraction | Rate limits, abuse detection, access monitoring, contractual controls |

## 6. Evaluation and Testing

Before launch, test:

- Accuracy on representative tasks.
- Hallucination and unsupported claims.
- Bias and unfair performance across relevant groups.
- Privacy leakage and memorization risk.
- Prompt injection.
- Toxic, illegal, unsafe, or policy-violating outputs.
- Robustness to malformed, multilingual, adversarial, and edge-case inputs.
- Retrieval correctness and citation quality.
- Tool-use safety.
- User experience and escalation paths.

Keep test datasets, results, thresholds, known limitations, and approval decisions.

## 7. User Transparency

Disclose AI use when:

- Users are interacting with an AI system.
- AI materially affects a recommendation, decision, ranking, or service.
- Content is synthetic or substantially AI-generated and users may reasonably need to know.
- The company uses AI to monitor, evaluate, or assist decisions about employees, applicants, customers, or other people.

Notices should be clear, timely, and specific enough to help people understand the AI role.

## 8. Human Oversight

Human oversight must be meaningful. A named human or team should be able to:

- Understand the AI system's intended use and limits.
- Review high-impact outputs.
- Override or reject AI recommendations.
- Escalate unusual behavior.
- Pause or disable the system.
- Report incidents.

Do not create "rubber stamp" oversight where humans approve outputs without time, training, context, or authority.

