# Identity-Linked Access Controls for Agentic AI Systems

The core premise of this document: in a regulated financial environment, every action an AI system takes must be traceable to a specific human authorization. Not to an API key, not to a service account, not to "the AI" as an entity — to a human being with a defined role who was authorized to cause that action.

This requires thinking about identity differently than traditional software access control. Traditional access control asks: can this user access this resource? Identity-linked access control for AI systems asks: when this AI system accesses a resource or takes an action, whose authorization is it acting under, what is the scope of that authorization, and is a complete record of that action attributable to that authorization?

---

## The Authorization Chain Model

Every AI system interaction exists within an authorization chain. The chain must be traceable from the action back to the original human authorization without gaps.

```mermaid
flowchart TD
    A[Human User\nAuthenticated + Authorized] -->|Initiates session\nwith defined scope| B[Session Context\nBears user identity\nInherits authorization scope]
    B -->|Scoped retrieval request| C[Retrieval Layer\nFilters to authorized corpus\nLogs document access]
    C -->|Retrieved context\nwithin authorized scope| D[LLM Generation\nOperates within session scope\nCannot exceed retrieval boundaries]
    D -->|Proposed output| E{Output Review}
    E -->|Autonomous action| F[Action Execution\nLogged with session ID\nAttributed to originating user]
    E -->|Requires confirmation| G[Human Confirmation\nExplicit authorization for\nthis specific action]
    G -->|Confirmed| F
    F --> H[Audit Record\nAction + Authorization + Context\nRetained per policy]

    style A fill:#cce5ff,stroke:#004085
    style H fill:#d4edda,stroke:#28a745
    style G fill:#fff3cd,stroke:#856404
```

### What Breaks the Chain

The authorization chain breaks when:

- A service account or shared credential is used instead of a user-specific identity, making individual attribution impossible
- An action is logged against the AI system rather than the originating user
- The session scope is broader than required (a user with read access initiates a workflow that inherits write capabilities from the system's service account)
- An intermediate agent takes an action without inheriting the authorization scope of the initiating user

Each of these is a common pattern in initial AI deployments. All of them are audit failures in a regulated context.

---

## Access Control Patterns

### Pattern 1: Corpus Partitioning by Role

The most reliable way to prevent data leakage through the retrieval layer is to ensure the retrieval corpus for a given session contains only documents the user is authorized to access. This requires:

```mermaid
graph LR
    subgraph User Context
        A[User Role: Fraud Analyst]
        B[Authorization Scope:\nFraud case documents\nTransaction records\nNo: Customer PII\nNo: Credit files]
    end
    subgraph Retrieval Layer
        C[Corpus Partition:\nFraud Case Index]
        D[Corpus Partition:\nTransaction History]
        E[Corpus Partition:\nCustomer PII - BLOCKED]
        F[Corpus Partition:\nCredit Files - BLOCKED]
    end
    A --> C
    A --> D
    A -. blocked .-> E
    A -. blocked .-> F
```

This is distinct from filtering retrieved results after the fact. Post-retrieval filtering means the model has already processed potentially unauthorized content; the filtering only prevents it from appearing in the output. Corpus partitioning means unauthorized content is never retrieved.

Implementation requires that role-to-corpus mappings are maintained explicitly, reviewed on a defined cadence, and updated when user roles change. Corpus partitions must be enforced at the index level, not the application level, to prevent bypasses through direct API calls.

### Pattern 2: Scope Inheritance in Multi-Step Workflows

When a user initiates a multi-step workflow, each step in the workflow must operate within the user's original authorization scope.

```mermaid
sequenceDiagram
    participant User
    participant Orchestrator
    participant Agent_A
    participant Agent_B
    participant Action_Service

    User->>Orchestrator: Initiate workflow\n[Authorization scope: Read + Write account notes]
    Orchestrator->>Agent_A: Task with\n[Inherited scope: Read + Write account notes]
    Agent_A->>Orchestrator: Requires account update\n[Checks: within scope?]
    Orchestrator->>Agent_B: Delegate task\n[Inherited scope: Read + Write account notes]
    Agent_B->>Action_Service: Update account note\n[Action logged against User authorization]
    Agent_B-->>Orchestrator: Action confirmed
    Note over Agent_B,Action_Service: Agent_B cannot initiate\npayment (out of scope)\neven if technically capable
```

The orchestrator is responsible for enforcing scope inheritance. It should not rely on downstream agents to self-limit — it should actively block requests that exceed the inherited scope, log the attempt, and either escalate or return an error to the user.

### Pattern 3: Explicit Re-Authorization for Scope Expansion

If a workflow reaches a point where the next required action exceeds the initiating user's authorization scope, the system must halt and request explicit re-authorization from an appropriate authority. It must not proceed, fail silently, or use elevated system credentials to continue.

```mermaid
flowchart TD
    A[Workflow in progress\nUser scope: Read-only] --> B{Next action\nrequired?}
    B --> C[Read document\nWithin scope] --> D[Continue]
    B --> E[Update record\nOut of scope]
    E --> F{Escalation\npossible?}
    F -- Yes --> G[Pause workflow\nRequest re-authorization\nfrom authorized approver]
    G --> H{Re-authorization\ngranted?}
    H -- Yes --> I[Log: scope expansion\nauthorized by whom\nfor what action]
    I --> J[Execute action\nAttributed to approver]
    H -- No --> K[Terminate workflow\nLog: scope expansion\ndenied]
    F -- No --> L[Terminate workflow\nNotify user: scope\nlimit reached]
```

---

## Agentic System Identity Patterns

### The Service Account Problem

AI systems are typically deployed with service accounts — credentials that allow the system to call APIs, access databases, and take actions. Service accounts do not have individual human identities. When an AI system acts under a service account, the audit record shows "the system did X" not "User A authorized the system to do X."

In a regulated context, this is not merely an inconvenience — it is an accountability gap that will fail audit. The correct pattern:

| Pattern | What Gets Logged | Audit Result |
|---|---|---|
| System acts under service account | "System updated record at 14:32" | Fail: no human attribution |
| System acts under user's delegated token | "User A's session updated record at 14:32" | Pass: attributable action |
| System acts under service account with correlation ID | "System updated record at 14:32, correlated to User A session" | Conditional: depends on log retention and query capability |

The preferred implementation is delegated token patterns where the AI system acts under the user's identity with explicit scope limitations, not under a system-level service account.

### Agent Identity Registration

In multi-agent systems, each agent should have a registered identity — not just the human user who initiated the workflow. This enables attribution at two levels: the human authorization level (who initiated this and under what scope) and the system operation level (which agent took which action as part of fulfilling that authorization).

```mermaid
erDiagram
    HUMAN_USER ||--o{ SESSION : initiates
    SESSION ||--|{ AGENT_INVOCATION : produces
    AGENT_INVOCATION ||--o{ ACTION : results_in
    AGENT_INVOCATION ||--|{ RETRIEVAL_EVENT : triggers
    SESSION {
        string session_id PK
        string user_id FK
        string authorization_scope
        datetime initiated_at
        datetime expires_at
    }
    AGENT_INVOCATION {
        string invocation_id PK
        string session_id FK
        string agent_id
        string agent_version
        string task_description
        datetime invoked_at
    }
    ACTION {
        string action_id PK
        string invocation_id FK
        string action_type
        string target_resource
        boolean reversible
        datetime executed_at
        string outcome
    }
    RETRIEVAL_EVENT {
        string retrieval_id PK
        string invocation_id FK
        string corpus_partition
        string document_id
        datetime retrieved_at
    }
```

This schema — or an equivalent — is the minimum data model for a governed multi-agent deployment in a regulated context. It supports audit queries including: what did this user's session cause the system to do; what documents were accessed in this session; which agent took which action; what was the outcome.

---

## Consent and Data Lifecycle Considerations

### AI-Generated Outputs as Personal Data

If an AI system generates outputs that contain personal data — summaries of customer records, responses that incorporate account information, reports based on individual customer data — those outputs are personal data under GDPR and equivalent frameworks. They are subject to:

- Data subject access rights: a customer can request to see what AI-generated outputs about them exist
- Data minimization: outputs should contain only the personal data necessary for the stated purpose
- Retention limits: outputs must be deleted when no longer necessary for the purpose they were generated for
- Right to erasure: if a customer requests erasure of their data, AI-generated outputs incorporating their data may also be subject to erasure

This is not typically addressed in AI system design. The practical implication: AI outputs that incorporate personal data should be treated as records subject to your data governance policy, not as ephemeral system logs.

### Consent Scope for AI Processing

When personal data is used to train, fine-tune, or provide retrieval context for an AI system, the customer consent that covers the original data collection may or may not cover this use. Before incorporating customer data into any AI system, verify:

1. Does the consent obtained at collection cover processing by AI systems for this purpose?
2. If fine-tuning a model, does consent cover the data being incorporated into model weights?
3. If using data as RAG retrieval context, does consent cover the data being retrieved and processed by a third-party model API?

In practice, most consumer banking consents were written before LLM-based AI was a practical deployment option and do not cover these uses clearly. Legal review is required before assuming existing consents are sufficient.
