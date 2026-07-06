# Foundation Consumption

How Knowledge consumes each ecosystem foundation. Knowledge references foundations; it does not reimplement them.

## Consumption Map

| Foundation | What Knowledge Defines | What Foundation Provides |
|---|---|---|
| **constitution** | Kingdom charter alignment | Legal framework for kingdom existence |
| **governance** | Change process for definitions | Approval workflows and policies |
| **standards** | Vocabulary alignment requirements | Format specs, naming conventions |
| **contracts** | Semantic interfaces between domains | Protocol definitions and schemas |
| **identity** | Author/curator/validator roles | Authentication, principals, attribution |
| **storage** | What constitutes a knowledge artifact | Persistence, retrieval, versioning |
| **search** | What is searchable and how domains index | Query engines, ranking, faceting |
| **events** | Lifecycle event vocabulary | Event bus, delivery, subscriptions |
| **orchestrator** | Cross-domain workflow intents | Workflow execution and coordination |
| **resources** | Access patterns for knowledge | Resource grants and quotas |
| **registry** | Kingdom and repository metadata | Service discovery and registration |
| **memory** | Boundary between working context and durable knowledge | Session state, ephemeral stores |
| **reasoning** | What knowledge reasoning operates on | Inference engines, models |
| **communication** | Publication and audience semantics | Channels, delivery, notification |
| **qualification** | Validation requirements per stage | Rule engines, quality checks |

## Integration Principles

1. **Reference, don't duplicate** — Knowledge documents which foundations it uses and how; it does not restate foundation specifications.
2. **Semantic at Knowledge, mechanical at Foundation** — Knowledge says *what* should happen; foundations handle *how*.
3. **Events as the primary integration point** — Lifecycle transitions are the main way Knowledge signals state changes to the ecosystem.
4. **Contracts for cross-kingdom work** — When Knowledge domains span repositories, contracts define the interface.

## Anti-Patterns

| Anti-Pattern | Why It Is Wrong |
|---|---|
| Defining storage schemas here | Storage foundation owns persistence mechanics |
| Implementing search ranking | Search foundation owns retrieval algorithms |
| Building validation engines | Qualification foundation owns quality gates |
| Creating authentication flows | Identity foundation owns auth mechanics |
| Simulating foundation APIs | Creates fake integrations; documentation only |
