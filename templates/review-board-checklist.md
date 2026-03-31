# AI Review Board Evaluation Checklist

This checklist is used by the AI Review Board when evaluating systems submitted through the intake process. It is not a scoring rubric — it is a record of decisions made and the reasoning behind them.

Each item should be marked as: Satisfied / Not Satisfied / Not Applicable / Deferred (with condition). Items marked Not Satisfied block approval unless formally waived with documented reasoning.

---

## System Identity

| Item | Status | Notes |
|---|---|---|
| System has a named accountable owner with explicit acceptance of accountability | | |
| System has a defined purpose statement that is specific enough to identify out-of-scope use | | |
| Tier classification has been assigned and documented | | |
| Prior art review completed: has this use case been attempted before internally, and if so, what was the outcome | | |

---

## Data and Access

| Item | Status | Notes |
|---|---|---|
| All data sources identified and data classification documented | | |
| Legal basis for each data category confirmed (consent, legitimate interest, regulatory obligation) | | |
| Corpus partitioning approach defined and technically verified | | |
| Role-to-corpus mapping documented and reviewed by data governance | | |
| PII categories in scope identified and handling requirements documented | | |
| Data subject rights implications assessed: access, erasure, portability | | |
| Fine-tuning data (if applicable): consent coverage confirmed for AI training use | | |
| Third-party data sources: terms of service reviewed for AI processing compatibility | | |

---

## Access Control and Identity

| Item | Status | Notes |
|---|---|---|
| Authorization model uses delegated user identity (not service account) for attributable actions | | |
| Session scope is defined and technically enforced | | |
| Scope inheritance model for multi-step workflows documented | | |
| Re-authorization trigger defined for scope expansion scenarios | | |
| Agent identity registration implemented for multi-agent systems | | |
| Audit log schema defined and captures: user, session, agent, action, resource, outcome, timestamp | | |
| Audit logs are write-once and retained per applicable retention policy | | |

---

## Risk Controls

| Item | Status | Notes |
|---|---|---|
| Prompt injection surface identified and mitigations documented | | |
| Retrieval-layer injection risk assessed (adversarial content in corpus) | | |
| Output PII scanning implemented and tested | | |
| Hallucination consequence severity assessed for all output categories | | |
| Consequential actions identified and confirmation requirements defined | | |
| Irreversible actions identified; dual authorization required | | |
| Failure mode: system fails closed on error (not default action) | | |
| Maximum harm scenario documented and accepted by risk function | | |

---

## Validation

| Item | Status | Notes |
|---|---|---|
| Test set designed to cover authorized access, injection resistance, PII output, scope inheritance, failure behavior, audit completeness | | |
| Adversarial test set includes injection attempts via retrieval corpus (not just direct user input) | | |
| All validation categories passed or residual risk formally accepted | | |
| Production readiness metrics defined in advance | | |

---

## Monitoring and Operations

| Item | Status | Notes |
|---|---|---|
| Monitoring scope covers: output content, access patterns, performance, capability drift | | |
| Escalation thresholds defined with specific values (not "monitor for anomalies") | | |
| Escalation path named: who receives alerts, at what hours, through what channel | | |
| Independent suspension authority defined: named role not on deploying team | | |
| Rollback procedure documented and tested | | |
| Scheduled review dates established | | |
| Incident severity classification defined with response procedures | | |

---

## Regulatory and Compliance

| Item | Status | Notes |
|---|---|---|
| Applicable regulatory frameworks identified | | |
| Explainability requirements assessed and met | | |
| Model risk management requirements assessed (SR 11-7 or equivalent if applicable) | | |
| Record retention requirements identified for all output categories | | |
| Data breach notification implications assessed if unauthorized access occurs | | |

---

## Board Decision Record

| Field | Value |
|---|---|
| Decision | Approve / Approve with conditions / Return for redesign / Decline |
| Conditions (if applicable) | |
| Required controls before deployment | |
| Required controls within 90 days of deployment | |
| Formal waivers granted | |
| Reasoning for waivers | |
| Board members present | |
| Date | |
| Next scheduled review | |
| Accountable owner acknowledgment | |
