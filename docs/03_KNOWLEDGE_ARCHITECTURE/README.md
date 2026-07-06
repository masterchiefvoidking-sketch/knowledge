# 03 — Knowledge Architecture

Structural design for how knowledge domains relate to each other and to ecosystem foundations.

## Contents

- [LAYERS.md](LAYERS.md) — Architectural layers
- [FOUNDATIONS.md](FOUNDATIONS.md) — How Knowledge consumes foundations
- [REPOSITORIES.md](REPOSITORIES.md) — How future repositories fit the architecture

## Architectural Principle

Knowledge follows a **definition-implementation separation**:

```
┌─────────────────────────────────────────────┐
│           Future Repositories               │
│  (library, research, archives, …)         │
├─────────────────────────────────────────────┤
│           Knowledge Kingdom                 │
│  (this repository — definitions only)      │
├─────────────────────────────────────────────┤
│           Ecosystem Foundations             │
│  (storage, search, identity, events, …)    │
├─────────────────────────────────────────────┤
│           Constitution & Governance         │
└─────────────────────────────────────────────┘
```

No layer may bypass the layer below it. Repositories implement domain definitions. Definitions consume foundation capabilities. Foundations operate under constitutional governance.

## Design Constraints

1. Knowledge never implements runtime behavior.
2. Repositories never redefine kingdom vocabulary.
3. Foundations never own domain semantics.
4. Cross-kingdom communication uses contracts.
