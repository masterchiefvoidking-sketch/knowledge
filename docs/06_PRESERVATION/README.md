# 06 — Preservation

Preservation is the knowledge domain concerned with long-term integrity, accessibility, and archival governance of information.

## Scope

Knowledge defines preservation intent and lifecycle stages. The `archives` repository (future) will implement archival mechanics.

## Preservation vs. Storage

| Aspect | Storage (Foundation) | Preservation (Domain) |
|---|---|---|
| Owner | storage foundation | archives repository (future) |
| Focus | Persistence and retrieval | Long-term integrity and governance |
| Scope | Mechanical durability | Semantic retention, provenance, restoration |
| Horizon | Operational | Decades to permanent |

## Preservation Stages

Preservation maps to lifecycle stages **Preserve** and **Archive**:

| Stage | Intent |
|---|---|
| Preserve | Ensure artifact remains intact and accessible for its retention period |
| Archive | Place artifact in governed long-term storage with documented provenance |

## Preservation Concerns

| Concern | Description |
|---|---|
| Integrity | Content has not been altered without record |
| Authenticity | Artifact is what it claims to be |
| Provenance | Full history of creation, modification, and custody |
| Accessibility | Artifact can be retrieved in usable form |
| Retention | Artifact is kept for its required duration |
| Migration | Format obsolescence is managed over time |

## Retention Policies

Retention policies are domain-specific and defined per artifact type:

| Artifact Type | Typical Retention |
|---|---|
| Research findings | Permanent |
| Personal notes | User-defined |
| Published works | Permanent |
| Curriculum materials | Duration of curriculum plus archive period |
| Working drafts | Until published or retired |

Specific retention policy schemas belong in the `archives` repository.

## Relationship to Archives Domain

The Archives domain (long-term records with historical or evidentiary value) is the primary consumer of preservation stages. Other domains may enter preservation when their artifacts have enduring value.

## Future Repository

See [10_FUTURE/archives.md](../10_FUTURE/archives.md) for the planned `archives` repository.
