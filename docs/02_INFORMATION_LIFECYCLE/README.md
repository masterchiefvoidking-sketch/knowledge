# 02 — Information Lifecycle

The information lifecycle defines the stages structured information passes through from creation to retirement.

## Contents

- [STAGES.md](STAGES.md) — Lifecycle stages and transitions
- [GOVERNANCE.md](GOVERNANCE.md) — Who acts at each stage

## Lifecycle Overview

```
Create → Describe → Relate → Validate → Publish → Preserve → Discover
                                              │
                                              ▼
                                          Retire → Archive
```

Not every artifact traverses every stage. A personal note may never be published. An archival record may skip discovery. The lifecycle defines **available** stages, not mandatory paths.

## Principles

1. **Stages are semantic, not technical** — They describe intent, not implementation.
2. **Transitions are governed** — Authority and qualification gates control movement between stages.
3. **Provenance accumulates** — Each transition adds to the artifact's history.
4. **Retirement is not deletion** — Retired artifacts may be archived or preserved.
5. **Lifecycle events are emitted** — Transitions notify the events foundation.

## Relationship to Domains

Each knowledge domain uses the lifecycle differently:

| Domain | Typical Entry Stage | Typical Exit Stage |
|---|---|---|
| Research | Create | Publish or Archive |
| Libraries | Describe (import) | Preserve |
| Glossaries | Create | Publish |
| Curriculum | Create | Publish |
| Archives | Preserve | Archive |
| Citations | Describe | Publish |

Domain-specific lifecycle rules will be defined in future repositories.
