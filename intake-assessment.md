# AI System Intake Assessment
## Pre-Deployment Decision Framework for Regulated Environments

The intake assessment is the mechanism by which an organization decides whether to build an AI system, under what constraints, and with what review process. It is not a risk register. It is a structured set of decisions, and each decision has consequences for what happens next.

The assessment is designed to be completed by the product team proposing the system, reviewed by a cross-functional panel, and used to derive the deployment requirements and ongoing governance obligations. It is not a one-time exercise — systems should be reassessed when their scope, data access, or capability profile changes materially.

---

## Part 1: System Definition

Before assessing risk, the system must be precisely defined. Vague system descriptions produce vague risk assessments.

**1.1 What specific user action does this system take as input?**

Describe the exact form of input the system accepts. Is it free-text queries? Structured requests? Documents uploaded by users? Instructions from another system? The input mechanism determines the prompt injection surface.

**1.2 What does the system produce as output?**

Describe the output precisely. Text for a human to read is different from structured data consumed by another system, which is different from a direct action (sending an email, updating a record, triggering a payment). The output type determines both the harm potential of errors and the audit requirements.

**1.3 What actions can the system take autonomously, and what requires human confirmation?**

List every action the system can initiate without human review. For each, identify whether it is reversible and what the maximum harm is from an incorrect action. There should be explicit justification for every autonomous action — the default should be human confirmation unless there is a specific reason automation is required.

**1.4 What data does the system need access to, and why?**

List every data source the system will access: training data, fine-tuning data, retrieval corpus, real-time data feeds, user-provided context. For each, document the data classification, the regulatory framework governing it, and the specific use within the system. Access that cannot be justified against a specific use case should be denied.

**1.5 Who are the users, and what is their authorization context?**

Describe the user population: internal staff, external customers, other systems. For each user type, describe what authorizations they bring to the system and what the system's outputs are permitted to reveal to them. This is not the same as authentication — a user who has authenticated is known to the system, but their authorization scope is a separate question.

---

## Part 2: Risk Surface Assessment

**2.1 Prompt injection exposure**

Does the system incorporate user-provided text into LLM prompts? Does the retrieval corpus include any content that was not directly authored by your organization (third-party documents, customer-uploaded files, scraped or ingested external data)? Does the system accept structured data from external sources that is then embedded in prompts?

The presence of any of these factors elevates injection risk. Document which apply and how they are mitigated.

**2.2 Data leakage potential**

What is the most sensitive information the system has access to? If a worst-case output from the system contained the most sensitive available data, who would see it and what would the regulatory and customer harm be? Has the system been tested for memorization of training data? Does the output pipeline include PII scanning?

**2.3 Hallucination consequence severity**

In what scenarios would a confidently stated but incorrect output have material consequences? Consider: compliance decisions, customer commitments, regulatory reporting, transaction approvals, risk assessments. For each scenario, assess whether a human review step exists before the output is acted upon, and whether that review step is realistically likely to catch errors given the volume and context.

**2.4 Agentic action scope**

If the system takes actions: what is the maximum scope of impact from a single incorrect action? Can incorrect actions be reversed? What is the maximum chain length of downstream consequences? How long before an error would be detected in normal monitoring?

**2.5 Multi-model or multi-agent architecture**

Does the system involve more than one model or agent? If so: can you trace any output back to the specific model inputs and instructions that produced it? Is there a risk that downstream agents will act on information the originating user was not authorized to provide?

---

## Part 3: Regulatory and Compliance Mapping

**3.1 Data subject rights implications**

Does the system process personal data? If so: can you respond to a data subject access request that covers the system's outputs? Can you identify and remove a specific individual's data from the training or retrieval corpus if required? Can you explain to a data subject why they received a specific AI-generated output?

**3.2 Explainability requirements**

Does your regulatory context require that decisions affecting customers be explainable? If this system influences such decisions — directly or by informing human decision-making — what level of explanation is required and can the system produce it?

**3.3 Model risk management obligations**

Does your organization operate under model risk management requirements (e.g., SR 11-7 in US banking)? If so, this system likely requires model validation, documentation of model limitations, and ongoing performance monitoring. Has this requirement been assessed and resourced?

**3.4 Record retention**

What record retention requirements apply to the data this system processes and the outputs it produces? Are system logs, model outputs, and retrieval records being retained for the required period? Are they stored in a format that is recoverable for regulatory examination?

---

## Part 4: Deployment Readiness

**4.1 What does a failure look like, and who finds out first?**

Describe the most likely failure mode of this system. When it fails in that way, what is the detection path? How long between failure and detection? Who is notified and through what mechanism? What is the rollback or shutdown procedure and how quickly can it be executed?

**4.2 What monitoring exists for post-deployment behavior?**

Describe specifically what will be monitored, at what frequency, by whom, and what threshold triggers escalation. "We will monitor the system" is not an answer. If monitoring is not designed before deployment, it will not be designed after.

**4.3 What is the acceptance threshold for production?**

Define in advance what performance and behavior is acceptable for production deployment. This should include accuracy metrics on representative test sets, behavior on adversarial inputs, latency and availability requirements, and any hard prohibitions (outputs the system must never produce under any circumstances).

**4.4 Who has authority to take the system offline?**

Name the role or roles with authority to suspend or decommission the system without requiring approval from the deploying team. In a regulated environment, the governance function that can take a system offline must be independent of the team that benefits from keeping it running. Document this authority and ensure it is understood before deployment.

---

## Part 5: Intake Decision

Based on the above assessment, the review panel should reach one of four decisions:

**Approve as designed.** The system as proposed is within acceptable risk parameters and the proposed controls are sufficient. Document the approval with the specific controls required and proceed to deployment with the agreed monitoring framework.

**Approve with modifications.** The system can proceed but requires specific changes before or during deployment. Document the modifications required, who is accountable for implementing them, and how completion will be verified.

**Return for redesign.** The proposed system has risk characteristics that cannot be adequately mitigated in its current form. Document the specific concerns and what design changes would be required to bring it within acceptable parameters for reconsideration.

**Decline.** The system represents risks that cannot be acceptably mitigated for this use case in this environment. Document the reasoning. This outcome should be rare but must be possible — a review process that never declines systems is not functioning as governance.

---

## Assessment Record

| Field | Value |
|---|---|
| System name | |
| Version assessed | |
| Proposing team | |
| Assessment date | |
| Review panel members | |
| Risk tier assigned | |
| Decision | |
| Required controls | |
| Review date (next scheduled) | |
| Accountable owner | |
