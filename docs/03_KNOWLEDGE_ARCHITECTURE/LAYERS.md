# Architectural Layers

## Layer 0 — Constitution & Governance

The constitutional layer establishes ecosystem law and change control.

| Component | Role for Knowledge |
|---|---|
| constitution | Charters the Knowledge Kingdom and its boundaries |
| governance | Controls changes to definitions, vocabulary, and roadmap |

Knowledge does not define constitutional rules. It operates within them.

## Layer 1 — Ecosystem Foundations

Shared capabilities consumed by all kingdoms.

| Foundation | Knowledge Usage |
|---|---|
| identity | Authorship, provenance, role-based lifecycle authority |
| storage | Persistence of knowledge artifacts (by repositories) |
| search | Indexing and retrieval (by repositories, guided by Knowledge definitions) |
| events | Lifecycle transition notifications |
| orchestrator | Cross-kingdom workflows (e.g., research → publish) |
| resources | Access control and resource allocation |
| registry | Registration of kingdom and future repositories |
| memory | Working context during knowledge work (not durable knowledge) |
| reasoning | Inference over knowledge artifacts (consumed, not defined) |
| communication | Distribution of published knowledge |
| qualification | Validation gates in the lifecycle |
| standards | Shared formats and conventions |
| contracts | Inter-kingdom and inter-repository interfaces |

## Layer 2 — Knowledge Kingdom

Domain definitions, vocabulary, lifecycle, and architecture. This repository.

Responsibilities at this layer:

- Define what knowledge means in the ecosystem
- Define how domains relate to each other
- Define lifecycle stages and governance
- Plan future repositories
- Maintain canonical vocabulary

## Layer 3 — Future Repositories

Specialized implementations of knowledge domains.

| Repository | Domain(s) |
|---|---|
| library | Libraries |
| research | Research |
| archives | Archives |
| references | References |
| collections | Collections |
| glossary | Glossaries |
| taxonomy | Taxonomies |
| publishing | Publishing |
| discovery | Discovery |
| curriculum | Curriculum |
| encyclopedia | Encyclopedias |
| indexing | Indexes |
| citations | Citations |
| knowledge-graph | Knowledge Graphs |

## Layer Interaction Rules

| Rule | Description |
|---|---|
| Downward dependency | Each layer depends only on layers below |
| No skip | Repositories do not bypass Knowledge to reach foundations directly for semantic concerns |
| Upward notification | Lifecycle events flow upward through events foundation |
| Lateral contracts | Repositories interact with each other through contracts, not direct coupling |
