# Risk Tier Classification
## Assigning Governance Requirements to AI Systems

Risk tiers determine what governance obligations apply to a deployed AI system. The classification is based on four dimensions: the sensitivity of data the system accesses, the reversibility of actions it can take, the autonomy of its decision-making, and the regulatory consequence of errors.

The tier assignment happens during intake and is revisited whenever the system's scope, data access, or capability changes materially.

---

## Tier Overview

```mermaid
graph TD
    A[New AI System Proposed] --> B{Accesses regulated\nor sensitive data?}
    B -- No --> C{Autonomous actions\nwith real-world effects?}
    B -- Yes --> D{Actions reversible\nwithin 24 hours?}
    C -- No --> E[Tier 1: Low Risk]
    C -- Yes --> F[Tier 2: Moderate Risk]
    D -- Yes --> G{Direct customer\nor regulatory impact?}
    D -- No --> H[Tier 4: Critical Risk]
    G -- No --> I[Tier 2: Moderate Risk]
    G -- Yes --> J[Tier 3: High Risk]

    style E fill:#d4edda,stroke:#28a745
    style F fill:#fff3cd,stroke:#ffc107
    style I fill:#fff3cd,stroke:#ffc107
    style J fill:#f8d7da,stroke:#dc3545
    style H fill:#721c24,color:#fff,stroke:#721c24
```

---

## Tier 1: Low Risk

**Definition.** Systems that do not access regulated or sensitive data, do not take autonomous actions with real-world effects, and whose outputs are consumed by humans who apply independent judgment before acting.

**Typical examples.** Internal knowledge assistants using only publicly available or non-sensitive documentation. Drafting tools for internal communications that require human review before sending. Analysis tools applied to anonymized or synthetic data.

**Governance requirements.**
- Standard software change management for model or prompt updates
- Basic output logging retained for 90 days
- Annual access review
- No formal intake process required; team-level approval sufficient

**Monitoring cadence.** Quarterly internal review by owning team.

---

## Tier 2: Moderate Risk

**Definition.** Systems that access internal but non-regulated data, or that take reversible autonomous actions, or whose outputs directly inform (but do not constitute) consequential decisions.

**Typical examples.** Internal process automation that updates non-customer-facing records. Summarization tools applied to internal operational data. Customer-facing assistants that answer questions but cannot take actions on accounts.

**Governance requirements.**
- Formal intake assessment required before deployment
- Cross-functional review including security and compliance
- Defined rollback procedure documented before deployment
- Output logging retained for 1 year
- PII scanning on all outputs
- Quarterly access review

**Monitoring cadence.** Monthly automated anomaly detection review; quarterly human review by owning team with compliance representative.

---

## Tier 3: High Risk

**Definition.** Systems that access regulated or customer data, take autonomous actions with direct customer or regulatory impact, or produce outputs that constitute rather than inform consequential decisions.

**Typical examples.** AI systems that generate regulatory filings or compliance attestations. Customer-facing systems that can modify account settings, initiate transactions, or affect credit decisions. Internal systems that update customer records based on model outputs.

**Governance requirements.**
- Full intake assessment with AI Review Board sign-off
- Model risk management documentation if required by applicable regulation
- Explainability requirement: all outputs affecting customers must be attributable to specific inputs and retrievable for audit
- Human confirmation required for all irreversible actions
- Data retention per regulatory minimum; outputs stored as audit records
- Identity-linked access controls: every action attributable to a specific user authorization
- Incident response runbook documented before deployment
- Independent validation of system behavior on adversarial inputs

**Monitoring cadence.** Real-time output monitoring with alert thresholds; weekly anomaly review; monthly compliance review; quarterly full governance review.

---

## Tier 4: Critical Risk

**Definition.** Systems that take autonomous actions that cannot be reversed within 24 hours, operate in multi-agent architectures with complex action chains, directly determine (rather than inform) regulatory or financial outcomes, or access the most sensitive customer data categories.

**Typical examples.** Automated fraud adjudication systems that deny or approve transactions without human review. Multi-agent systems that can initiate payments, modify credit terms, or generate external regulatory communications. AI systems with access to unmasked customer financial profiles used for autonomous decision-making.

**Governance requirements.** All Tier 3 requirements plus:
- Architecture review by independent technical team before deployment
- Mandatory breakpoints in agent workflows at all irreversible decision points
- Dual authorization: both system authorization and real-time human confirmation required for consequential actions
- Formal model validation against adversarial scenario library
- Continuous output monitoring with human review of sampled outputs
- Defined authority to suspend system without team approval (must be independent of deploying team)
- Quarterly external or independent review

**Monitoring cadence.** Real-time monitoring with automatic suspension triggers; daily summary reviewed by compliance; weekly detailed review; monthly governance board review.

---

## Tier Classification Matrix

| Dimension | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|---|---|---|---|---|
| Data sensitivity | Public / internal non-sensitive | Internal operational | Customer / regulated | Sensitive customer / financial |
| Action reversibility | No actions | Reversible | Reversible with effort | Irreversible within 24h |
| Decision authority | Informational only | Informs decisions | Constitutes decisions | Autonomous irreversible decisions |
| Customer impact | None | Indirect | Direct | Direct and material |
| Regulatory consequence of error | None | Minor | Significant | Severe |
| Audit trail requirement | Basic logs | Structured logs | Full attribution | Full attribution + independent audit |
| Human review requirement | Not required | Output review | Confirmation for key actions | Confirmation for all consequential actions |

---

## Tier Escalation Triggers

A system's tier should be escalated if any of the following occur post-deployment:

```mermaid
flowchart LR
    A[Tier Assigned\nat Deployment] --> B{Change event?}
    B -- No change --> C[Maintain current tier]
    B -- Change event --> D{Type of change}
    D --> E[New data source\nadded to corpus]
    D --> F[New autonomous\naction capability]
    D --> G[User population\nexpanded]
    D --> H[Model updated\nor replaced]
    D --> I[Regulatory\nclassification change]
    E --> J[Re-run intake\nassessment]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K{Tier change\nrequired?}
    K -- Yes --> L[Escalate tier\nApply new controls\nbefore continued operation]
    K -- No --> M[Document review\nMaintain current tier]
```

A tier should never be de-escalated without a formal re-assessment. Operational pressure to reduce governance overhead is not a valid reason for de-escalation.

---

## Notes on Tier Assignment in Practice

The tier matrix above describes ideal-state classification. In practice, two complications arise frequently.

**The legacy system problem.** Systems that predate this framework may be operating at a higher risk level than their informal governance implies. When assessing legacy systems, assign the tier based on current behavior and access, not based on original intent. A system that was deployed as a simple assistant but has since gained access to customer records through scope creep is a Tier 3 system regardless of its original classification.

**The prototype-to-production drift problem.** Prototype systems built for demonstration or testing are often deployed to limited production use without a formal governance transition. Any system with access to real data or the ability to take real actions is a production system for governance purposes, regardless of how it was framed internally. Tier classification should be applied the moment a system interacts with non-synthetic data or non-synthetic action surfaces.
