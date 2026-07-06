# 07 — Publication

Publication is the knowledge domain concerned with making knowledge available to intended audiences.

## Scope

Knowledge defines publication semantics and lifecycle stages. The `publishing` repository (future) will implement publication mechanics.

## Publication Lifecycle

Publication maps to the **Publish** lifecycle stage:

```
Validated Artifact ──publish──► Published Artifact ──distribute──► Audience
```

## Publication Concepts

| Concept | Definition |
|---|---|
| Publication | A released artifact with version, date, and audience |
| Edition | A specific version of a published work |
| Audience | The intended consumers (public, restricted, personal) |
| Channel | The medium through which publication is distributed |
| Embargo | A restriction on when publication becomes available |

## Publication Principles

1. **Only validated artifacts are published** — Unless governance grants an exception.
2. **Publication is intentional** — Artifacts are not published by default.
3. **Audience determines access** — Publication without audience definition is incomplete.
4. **Publication is versioned** — Each publication event creates a version record.
5. **Supersession is explicit** — New editions supersede prior ones through lifecycle transitions.

## Relationship to Communication

Publication uses the **communication** foundation for distribution:

- Knowledge defines *what* is published and *to whom*
- Communication provides *how* delivery occurs (channels, notification, formatting)

## Domain-Specific Publication

| Domain | Publication Pattern |
|---|---|
| Research | Papers, preprints, datasets |
| Encyclopedias | Entries and articles |
| Curriculum | Lessons and modules |
| Libraries | Catalog records (not the works themselves) |
| Glossaries | Term releases |

## Future Repository

See [10_FUTURE/publishing.md](../10_FUTURE/publishing.md) for the planned `publishing` repository.
