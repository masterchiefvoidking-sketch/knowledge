# 01 — Knowledge Model

The knowledge model defines the core concepts, entities, and relationships that underpin all knowledge domains.

## Contents

- [ENTITIES.md](ENTITIES.md) — Core entity types
- [RELATIONSHIPS.md](RELATIONSHIPS.md) — How entities connect
- [VOCABULARY.md](VOCABULARY.md) — Canonical terms and definitions

## Design Intent

The model is intentionally abstract. It describes **what exists** in the knowledge domain without prescribing storage formats, APIs, or runtime behavior. Implementation repositories will map these concepts to concrete schemas and services.

## Core Abstraction

All structured information in the ecosystem can be understood through three primitives:

| Primitive | Meaning |
|---|---|
| **Artifact** | A unit of structured information with identity and provenance |
| **Relation** | A typed connection between two artifacts or an artifact and a concept |
| **Context** | The situational frame that gives an artifact meaning (time, audience, purpose) |

Every knowledge domain specializes these primitives for its purpose.
