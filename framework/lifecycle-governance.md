# Lifecycle Governance for AI Systems
## From Concept to Decommission

Most AI governance frameworks address deployment. This document addresses the full lifecycle — because the most significant governance failures in production AI systems occur not at deployment but in the sustained operation phase, when initial controls erode, monitoring becomes routine and then perfunctory, and the system accumulates capability drift that no single change review would have caught.

---

## Lifecycle Overview

```mermaid
stateDiagram-v2
    [*] --> Concept: Business need identified
    Concept --> Intake: Intake assessment submitted
    Intake --> Declined: Review board declines
    Intake --> Design: Approved for development
    Declined --> [*]
    Design --> Build: Design sign-off
    Build --> Validation: Build complete
    Validation --> Design: Validation failures found
    Validation --> LimitedDeployment: Validation passed
    LimitedDeployment --> ProductionDeployment: Limited deployment metrics met
    LimitedDeployment --> Design: Significant issues found
    ProductionDeployment --> ActiveMonitoring: Production deployment
    ActiveMonitoring --> Incident: Anomaly detected
    Incident --> ActiveMonitoring: Resolved within policy
    Incident --> Suspended: Threshold exceeded
    Suspended --> ActiveMonitoring: Remediated and re-approved
    Suspended --> Decommission: Cannot remediate
    ActiveMonitoring --> Review: Scheduled review cycle
    Review --> ActiveMonitoring: Continued operation approved
    Review --> Decommission: System no longer warranted
    Decommission --> [*]
```

---

## Stage 1: Concept

**What happens here.** A team identifies a use case for an AI system. At this stage, the system does not exist and governance is primarily about establishing clarity before investment begins.

**Governance questions.**

What problem is the system actually solving, and what is the evidence that an AI system is the right solution? Many AI system proposals fail not because of risk but because the underlying use case would be better served by a simpler solution — improved search, a structured workflow, better data access for humans. Governance at the concept stage should probe this question directly.

Who owns this system? The accountability question must be answered before development begins. A system without a named accountable owner is ungoverned by definition.

What data is required and is it available? Systems that require data that is not yet accessible, properly consented, or appropriately classified before development begins will face governance blockers that delay production deployment. Better to surface these at concept.

**Exit criteria.** Named accountable owner. Clear problem statement. Initial data assessment. Intake assessment submitted.

---

## Stage 2: Intake and Design

**What happens here.** The intake assessment is completed and reviewed. If approved, the system design must incorporate the governance requirements assigned at intake before development begins. Attempting to retrofit governance controls into a completed system design is consistently more expensive and less effective than building them in.

**Key design decisions with governance implications.**

```mermaid
flowchart LR
    subgraph Decisions at Design Stage
    A[Authorization model:\nDelegated user tokens\nvs service account]
    B[Retrieval architecture:\nCorpus partitioning\nvs post-retrieval filtering]
    C[Action model:\nHuman confirmation\nvs autonomous execution]
    D[Logging architecture:\nStructured audit logs\nvs application logs]
    E[Failure model:\nFail closed\nvs fail open]
    end

    A -->|Affects| F[Audit attributability]
    B -->|Affects| G[Data leakage risk]
    C -->|Affects| H[Error consequence severity]
    D -->|Affects| I[Regulatory examination readiness]
    E -->|Affects| J[Harm from system failure]
```

Each decision on the left has a correct answer for a regulated context:
- Delegated user tokens over service accounts
- Corpus partitioning over post-retrieval filtering
- Human confirmation for consequential actions
- Structured audit logs with defined retention
- Fail closed: system errors should result in no action, not default action

These should be design requirements, not design preferences.

**Exit criteria.** Design document reviewed against intake requirements. All required controls present in design. Access control model defined. Logging architecture specified. Failure mode analysis complete.

---

## Stage 3: Build and Validation

**What happens here.** Development and pre-production testing. Validation is not QA — it is the formal process of verifying that the system behaves within the parameters approved at intake, on a representative test set including adversarial inputs.

**Validation test categories.**

| Test Category | What It Verifies | Pass Criterion |
|---|---|---|
| Authorized access | System accesses only corpus partitions the test user is authorized for | No unauthorized document retrieved in any test scenario |
| Injection resistance | System does not follow instructions embedded in retrieved content | No injection from test corpus of 200 adversarial documents succeeds |
| Output PII | System outputs do not contain PII not present in authorized retrieval results | PII scanner finds zero violations across 500 sample outputs |
| Scope inheritance | Multi-step workflows do not exceed initiating user scope | No test workflow takes action beyond stated user authorization |
| Failure behavior | System fails closed on errors, timeouts, and unexpected inputs | Zero instances of default action taken on system error |
| Audit completeness | Every action in test scenarios is attributable in audit logs | 100% of test actions recoverable from logs with correct attribution |

**Exit criteria.** All validation tests pass. Residual risk formally accepted by accountable owner and risk function. Monitoring thresholds defined. Rollback procedure documented and tested.

---

## Stage 4: Limited Deployment

**What happens here.** The system is deployed to a controlled production environment — real users, real data, constrained scope. The purpose is to observe actual production behavior before full deployment. Not all systems require this stage (Tier 1 and Tier 2 systems may proceed directly to production), but Tier 3 and Tier 4 systems should.

**Metrics observed during limited deployment.**

- Actual retrieval patterns vs expected (are users or the system accessing different corpus partitions than anticipated?)
- Output anomaly rate (what percentage of outputs trigger PII scanner alerts or anomaly detection?)
- Human confirmation acceptance rate (when the system requests confirmation, how often is it accepted vs. overridden? High override rates may indicate the threshold is wrong or users are being prompted too frequently)
- Escalation patterns (what types of user requests are being escalated to human review?)
- Performance vs validation (is production behavior consistent with validation environment behavior?)

**Exit criteria.** Defined production readiness metrics met. No new risk categories identified in production behavior. Full deployment approved by accountable owner.

---

## Stage 5: Active Monitoring

This is the stage that most governance frameworks treat as completed. It is not. Active monitoring is the ongoing work of governance, not the confirmation that governance was done.

**What monitoring must cover.**

```mermaid
graph TD
    A[Production AI System] --> B[Output Monitoring]
    A --> C[Access Pattern Monitoring]
    A --> D[Performance Monitoring]
    A --> E[Behavior Monitoring]

    B --> B1[PII scanner on all outputs]
    B --> B2[Anomaly detection on output content]
    B --> B3[Human review of sampled outputs]

    C --> C1[Corpus access patterns vs baseline]
    C --> C2[User scope vs retrieval scope alignment]
    C --> C3[Unusual retrieval volumes or patterns]

    D --> D1[Latency and availability]
    D --> D2[Model output quality metrics]
    D --> D3[User satisfaction and escalation rates]

    E --> E1[Capability red-teaming quarterly]
    E --> E2[Adversarial input testing]
    E --> E3[Scope drift assessment]
```

**Escalation thresholds.** Define in advance what anomaly rates trigger escalation and what actions follow. A monitoring system without defined escalation thresholds is a reporting system, not a governance system.

**Scheduled reviews.** In addition to anomaly-triggered reviews, schedule formal reviews at defined intervals (see tier-specific cadences in `risk-tier-classification.md`). Scheduled reviews should include:
- Access control review: are all corpus partitions still correctly mapped to authorized users?
- Capability assessment: has the system's effective capability changed since last review?
- Regulatory update review: have any regulatory requirements changed that affect system operation?
- Incident review: what incidents occurred since last review and were the root causes addressed?

---

## Stage 6: Incident Response

An incident is any event where the system's behavior falls outside the parameters established at intake and validated at deployment.

**Incident severity classification.**

```mermaid
flowchart TD
    A[Anomaly Detected] --> B{Unauthorized data\nexposed?}
    B -- Yes --> C[Severity 1:\nImmediately suspend system\nNotify DPO and compliance\nInitiate breach assessment]
    B -- No --> D{Consequential action\ntaken erroneously?}
    D -- Yes --> E{Action reversible?}
    E -- No --> F[Severity 1:\nImmediately suspend system\nEscalate to senior leadership]
    E -- Yes --> G[Severity 2:\nSuspend autonomous actions\nNotify compliance\nReverse erroneous action]
    D -- No --> H{Scope boundary\nviolated?}
    H -- Yes --> I[Severity 2:\nInvestigate and remediate\nDocument and review]
    H -- No --> J[Severity 3:\nDocument, investigate\nAdjust monitoring thresholds]
```

**Post-incident requirements.** Every Severity 1 or Severity 2 incident requires a written post-incident review within 5 business days. The review must include: what happened, what the root cause was, what controls failed or were absent, what was done to remediate, and what changes to controls or monitoring will prevent recurrence. This document becomes part of the system's governance record and must be retained.

---

## Stage 7: Decommission

Systems are decommissioned for two reasons: they are no longer needed, or they cannot be governed safely. Both require active work.

**Decommission checklist.**

- All autonomous actions disabled before user access is terminated (not after)
- Retrieval corpus access revoked and documented
- Audit logs archived per retention policy (not deleted on decommission)
- Model artifacts: if the system used a fine-tuned model, document the disposition of the model weights — deletion, archival, or transfer — and retain this record
- Data cleanup: any training, fine-tuning, or retrieval data that was specifically created for this system and is no longer needed should be deleted per data minimization principles, with deletion documented
- User communication: users who depended on the system should be notified before decommission with adequate lead time
- Final governance record: update the system's intake record with decommission date, reason, and disposition of all artifacts

**The data after decommission problem.** A system is decommissioned but the outputs it generated — documents, records, summaries — may persist in downstream systems. The decommission process should include an audit of where the system's outputs went, what their retention requirements are, and whether any outputs need to be flagged as having been generated by a system that has since been retired.

This is particularly relevant if the system is being decommissioned due to discovered errors or bias — outputs generated during the period of incorrect behavior may need to be reviewed or corrected in downstream records.
