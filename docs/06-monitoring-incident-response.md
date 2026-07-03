# Monitoring and Incident Response

AI systems need operational monitoring because risk changes after launch.

## 1. Monitoring Plan

Monitor:

- Model quality and task success.
- Hallucination or unsupported answer rate.
- User complaints and appeals.
- Bias or unequal performance indicators.
- Prompt injection attempts.
- Sensitive data exposure.
- Tool call failures or unsafe actions.
- Retrieval source errors.
- Cost spikes and token usage.
- Latency and availability.
- Vendor model changes.
- Drift in input types or user behavior.

## 2. Logs

Log enough to investigate incidents, but avoid unnecessary personal data collection.

Recommended log fields:

- Request ID.
- Timestamp.
- User or service identity, where appropriate.
- System version.
- Model version.
- Prompt template version.
- Retrieval source IDs.
- Tool calls and results.
- Safety filter decisions.
- Output summary or secured output record.
- Human review decision.
- Error and escalation events.

Avoid logging secrets, unnecessary personal data, raw credentials, authentication tokens, or sensitive documents unless explicitly justified and protected.

## 3. Incident Categories

| Category | Examples |
| --- | --- |
| Privacy | Personal data leakage, unlawful retention, wrong-user retrieval |
| Security | Prompt injection, tool abuse, credential exposure, unauthorized access |
| Safety | Harmful instructions, dangerous output, failure in critical workflow |
| Fairness | Discriminatory output or unequal impact |
| Accuracy | Serious hallucination causing material harm |
| Legal | Misleading disclosure, automated decision safeguards failure |
| Operational | Cost runaway, outage, model degradation |

## 4. Severity Levels

| Severity | Description | Example Response |
| --- | --- | --- |
| Critical | Severe harm, unlawful processing, major breach, public safety risk, or uncontrolled agent action | Disable feature, notify incident team, legal review |
| High | Material customer, employee, privacy, security, or legal impact | Contain issue, notify owners, preserve evidence |
| Medium | Limited harm or repeated control failure | Fix, monitor, document |
| Low | Minor defect or isolated issue | Backlog or routine correction |

## 5. Incident Response Steps

1. Detect and record.
2. Triage severity.
3. Contain the system, prompt, model, data source, or tool.
4. Preserve logs and evidence.
5. Assess privacy, legal, customer, security, and safety impact.
6. Notify required internal teams.
7. Notify regulators, customers, vendors, or affected people where required.
8. Remediate root cause.
9. Retest before re-enabling.
10. Update controls, training, and documentation.

Use [../templates/incident-report.md](../templates/incident-report.md).

