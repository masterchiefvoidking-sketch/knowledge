# Kingdom Boundaries

Clear boundaries prevent Knowledge from absorbing implementation concerns that belong elsewhere.

## Knowledge Owns

| Area | Scope |
|---|---|
| Architecture | How knowledge domains relate to each other and to foundations |
| Vocabulary | Terms, entities, relationships, and lifecycle states |
| Lifecycle | Stages information passes through |
| Roadmap | When and how domains become repositories |
| Domains | Definitions of the fourteen knowledge domains |
| Future ecosystem | Plans for specialized repositories |

## Knowledge Does Not Own

| Area | Owner | Reason |
|---|---|---|
| Library implementation | `library` (future) | Cataloging, lending, and access mechanics |
| Search implementation | `search` (foundation) | Retrieval algorithms and indexes |
| Research implementation | `research` (future) | Inquiry workflows, lab notebooks, peer review |
| Publishing implementation | `publishing` (future) | Rendering, distribution, and audience management |
| Archive implementation | `archives` (future) | Storage formats, retention policies, restoration |
| Curriculum implementation | `curriculum` (future) | Lesson plans, assessments, progress tracking |
| Reference management | `references` (future) | Bibliographic records, import/export |
| Citation engines | `citations` (future) | Citation parsing, formatting, validation |
| Discovery engines | `discovery` (future) | Recommendation, faceted browse, alerting |

## Foundation Consumption

Knowledge **consumes** these foundations without redefining them:

- **constitution** — Kingdom is chartered under ecosystem law
- **governance** — Changes follow governance processes
- **standards** — Formats and conventions align with ecosystem standards
- **contracts** — Inter-kingdom interfaces use defined contracts
- **identity** — Authorship and provenance use identity primitives
- **storage** — Artifacts persist through storage foundation
- **search** — Retrieval delegates to search foundation
- **events** — Lifecycle transitions emit events
- **orchestrator** — Cross-kingdom workflows coordinate through orchestrator
- **resources** — Access and allocation use resource primitives
- **registry** — Kingdom and repositories register centrally
- **memory** — Working context stays in memory, not knowledge
- **reasoning** — Inference consumes knowledge, does not define it
- **communication** — Distribution uses communication channels
- **qualification** — Quality gates validate knowledge artifacts

## Boundary Test

Before adding content to Knowledge, ask:

1. Is this a **definition** or an **implementation**? → Only definitions belong here.
2. Does another kingdom or foundation already own this? → Reference it, don't duplicate.
3. Will this become a specialized repository? → Plan it in 10_FUTURE, don't build it here.
