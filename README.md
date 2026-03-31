# Agentic AI Governance Framework
## For Regulated Financial Environments

This framework addresses a specific problem that most AI governance literature sidesteps: how do you deploy agentic AI systems in environments where accountability, auditability, and identity are legal requirements — not engineering preferences?

The financial services context makes this problem concrete. When an AI agent retrieves customer documents to answer a compliance question, it is making an identity decision. Which customers' data can it see? Under what authorization? What happens to the retrieved content after the session ends? What audit trail exists if a regulator asks why a specific piece of information was surfaced?

Most AI governance frameworks treat these as secondary concerns. This framework treats them as the central problem.

---

## What This Framework Covers

The framework is structured around four questions that arise at different stages of an AI system's life:

1. **What risk does this system represent?** (Risk Taxonomy + Tier Classification)
2. **Should we build it?** (Intake Assessment)
3. **How do we constrain what it can do?** (Identity and Access Controls)
4. **How do we maintain accountability over time?** (Lifecycle Governance)

Each section is a working document, not a checklist. The intent is to surface the tradeoffs and force decisions, not to create paperwork that signals compliance without achieving it.

---

## The Core Problem With AI Governance Today

Most organizations approaching AI governance make one of two mistakes.

The first is treating it as a technology policy problem — writing rules about which models can be used, which data sources are permitted, and which vendors are approved. These rules are useful but insufficient. They do not address how a deployed system behaves in conditions the policy writers did not anticipate, which is exactly when governance matters most.

The second is treating it as a risk management problem in the traditional sense — identifying risks, assigning likelihood and impact scores, and accepting residual risk. This framing fails for agentic systems because the failure modes are not static. An LLM system that behaves within acceptable parameters today may behave differently as the underlying model is updated, as the retrieval corpus grows, or as users discover interaction patterns that produce unexpected outputs.

What works instead: governance built around **decision authority** and **identity accountability**. Every action an AI system takes should have a clear answer to three questions — who authorized this, what data was accessed, and what happened as a result. If these questions cannot be answered for a given system, that system is not ready for a regulated environment.

---

## How the Framework Fits Together

```mermaid
flowchart TD
    A[New AI System Proposed] --> B[Intake Assessment\nintake-assessment.md]
    B --> C[Risk Tier Classification\nrisk-tier-classification.md]
    C --> D{Tier 1 or 2}
    C --> E{Tier 3 or 4}
    D --> F[Standard deployment\nwith monitoring]
    E --> G[AI Review Board\nreview-board-checklist.md]
    G --> H[Identity & Access\nControl Design\nidentity-access-controls.md]
    H --> I[Validation against\nRisk Taxonomy\nrisk-taxonomy.md]
    I --> J[Lifecycle Governance\nlifecycle-governance.md]
    J --> K[Active Monitoring\n+ Scheduled Reviews]
    K --> L{Change event?}
    L -- Yes --> B
    L -- No --> K
    F --> J
```

---

## Framework Structure

```
framework/
  risk-taxonomy.md             LLM-specific failure modes mapped to controls
  intake-assessment.md         Pre-deployment decision framework
  risk-tier-classification.md  How to classify systems by risk level
  identity-access-controls.md  Access patterns for agentic systems
  lifecycle-governance.md      Governance across the full system lifecycle

templates/
  review-board-checklist.md    AI review board evaluation template
  deployment-approval.md       Deployment sign-off documentation
```

---

## Guiding Principles

**Accountability over capability.** A system that can do less but whose actions can be fully explained is preferable to a more capable system that cannot be audited. This is not a general principle — it is specific to regulated environments where accountability is legally required.

**Identity is not authentication.** Knowing who logged in is not the same as knowing what they were authorized to do, what they actually did, and whether the AI system acted within the scope of that authorization. Governance frameworks that conflate these will fail at audit time.

**Failure modes compound.** A single-step AI system that produces a wrong answer causes limited harm. An agentic system that takes a wrong action, which triggers a second action, which writes to a customer record, has a failure chain that is difficult to unwind. Governance should focus disproportionately on systems with chained action capability.

**Monitoring is the governance, not the supplement.** Pre-deployment review is necessary but not sufficient. The actual governance of a live AI system is what happens when its behavior is reviewed, how anomalies are escalated, and what the threshold is for pulling a system offline. Organizations that treat monitoring as a post-deployment task they will get to eventually do not have AI governance — they have AI deployment.

---

## Background and Motivation

This framework was developed out of direct observation of how identity and compliance controls are designed in banking product environments. The specific failure patterns documented here — particularly around RAG system retrieval boundaries, consent lifecycle management for AI-generated outputs, and access scope drift in agentic workflows — are drawn from practical product design and risk assessment work.

The framework is not vendor-specific and does not assume a particular infrastructure stack. The patterns are applicable to any organization deploying LLM-based systems with access to sensitive data in a regulated context.

---

## How to Use This Framework

For a new AI system under consideration: start with `framework/intake-assessment.md`. The intake process determines whether the system should be built, under what constraints, and what review is required before deployment.

For classifying an existing system: use `framework/risk-tier-classification.md` to assign a tier, then map to the appropriate controls in `framework/identity-access-controls.md`.

For building or reviewing governance processes: `framework/lifecycle-governance.md` covers the full arc from concept through decommission, with specific attention to the monitoring and incident response phases that are most commonly underdeveloped.

---

## Scope and Limitations

This framework addresses LLM-based systems, particularly those with retrieval-augmented generation (RAG) architectures and agentic or semi-agentic capabilities. It does not cover classical ML models (regression, classification, anomaly detection) except where they interact with LLM systems.

The framework is calibrated for financial services environments operating under regulatory frameworks including GDPR, CCPA, and financial services conduct regulations. Organizations in other regulated sectors (healthcare, legal, government) will find the patterns applicable with moderate adaptation.

This is a living document. The field is moving quickly and specific controls that are sufficient today may not be sufficient as model capability increases and deployment patterns evolve.
