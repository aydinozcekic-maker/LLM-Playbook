# AI Risk Assessment Method

Use this method before launch and when material changes occur.

## 1. System Description

Document:

- Name and owner.
- Business purpose.
- User groups.
- Affected people.
- Model or vendor.
- Data inputs and outputs.
- Integrations and tools.
- Deployment markets.
- Expected benefits.
- Known limitations.

## 2. Legal and Regulatory Classification

Ask:

- Is the system used in a regulated sector?
- Does it affect employment, credit, housing, education, health, insurance, public services, law enforcement, migration, legal rights, or safety?
- Does it process personal data, sensitive data, children's data, employee data, biometric data, or confidential data?
- Is the company a provider, deployer, controller, processor, distributor, importer, or vendor?
- Are there AI-specific laws, data protection laws, consumer laws, product safety rules, sector rules, contractual rules, or procurement rules?

## 3. Harm Assessment

Rate each risk as Low, Medium, High, or Critical:

| Risk Area | Questions |
| --- | --- |
| Rights and freedoms | Could the system affect legal rights, opportunities, access to services, privacy, expression, or autonomy? |
| Discrimination | Could outputs differ unfairly by protected or sensitive characteristics? |
| Safety | Could failures create physical, psychological, financial, or operational harm? |
| Privacy | Could personal data be misused, exposed, inferred, retained too long, or processed without lawful basis? |
| Security | Could attackers manipulate inputs, retrieve restricted data, abuse tools, or cause system failure? |
| Accuracy | Could hallucination, stale data, or wrong reasoning cause harm? |
| Transparency | Would affected people understand AI use and how to challenge it? |
| Human oversight | Can a trained human detect and correct harmful outputs? |
| Vendor risk | Is the company dependent on opaque, unstable, or contractually weak suppliers? |
| Operational risk | Could costs, downtime, model changes, or monitoring failures affect service? |

## 4. Risk Rating

Use the highest credible risk, not the average.

| Rating | Meaning | Launch Rule |
| --- | --- | --- |
| Critical | Unacceptable risk, unlawful use, severe harm, or no feasible control | Do not launch |
| High | Material impact on people, safety, rights, regulated decisions, or sensitive data | Launch only with formal approval and controls |
| Medium | Operational or customer impact with manageable harm | Launch with documented controls |
| Low | Limited impact and limited data sensitivity | Launch with baseline controls |

## 5. Control Plan

For each material risk, record:

- Risk description.
- Existing controls.
- Additional controls required.
- Owner.
- Deadline.
- Residual risk.
- Approval decision.

## 6. Approval Decision

The approval record should state:

- Approved use.
- Prohibited uses.
- Conditions before launch.
- Required monitoring.
- Review date.
- Incident escalation path.
- Decision owner and date.

Use [../templates/risk-assessment.md](../templates/risk-assessment.md).

