# Vendor and Model Due Diligence

Companies remain responsible for how they use AI systems, even when models, APIs, datasets, or infrastructure are supplied by a third party.

## 1. Vendor Review Topics

| Area | Questions |
| --- | --- |
| Company role | Is the vendor a processor, subprocessor, independent controller, provider, deployer, or service provider? |
| Data use | Does the vendor train on prompts, outputs, files, feedback, logs, or embeddings? |
| Retention | How long does the vendor retain prompts, outputs, logs, abuse monitoring data, and metadata? |
| Security | What certifications, controls, encryption, access controls, and incident processes exist? |
| Location | Where is data processed and stored? |
| Subprocessors | Which subprocessors can access data? |
| Model changes | Can the vendor change the model, safety system, price, latency, or behavior without notice? |
| Evaluation | What eval, red team, safety, bias, and robustness information is available? |
| IP and copyright | What rights apply to inputs, outputs, training data, and indemnities? |
| Audit | Can the company obtain reports, attestations, logs, and evidence? |
| Exit | Can the company export, delete, or migrate data and configurations? |

Use [../templates/vendor-questionnaire.md](../templates/vendor-questionnaire.md).

## 2. Model Selection

Before choosing a model, document:

- Intended use.
- Performance requirements.
- Context window and latency needs.
- Supported languages.
- Data sensitivity.
- Deployment option: API, private cloud, on-premises, open weights, or managed service.
- Safety and moderation features.
- Tool-use support.
- Logging and retention behavior.
- Contractual commitments.
- Cost and rate-limit risks.

## 3. Open Model Review

For open weight or self-hosted models, review:

- License terms.
- Commercial use restrictions.
- Acceptable use policy.
- Training data disclosures.
- Model card or technical report.
- Known limitations.
- Security vulnerabilities in model serving stack.
- Dependency and container vulnerabilities.
- Fine-tuning data rights.
- Export control or sanctions concerns where relevant.

## 4. Contract Requirements

Contracts should address:

- Data processing and confidentiality.
- No training on company data unless approved.
- Security controls and breach notification.
- Subprocessor notice.
- Data location and transfer terms.
- Deletion and return of data.
- Service levels and support.
- Model change notice where material.
- Audit or assurance rights.
- IP ownership and output usage.
- Compliance with applicable AI, privacy, security, and sector rules.

