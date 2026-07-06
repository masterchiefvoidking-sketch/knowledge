# Lifecycle Stages

## Stage Definitions

### Create

An artifact comes into existence. It has identity and initial content but may lack full metadata.

| Entry | Any authorized actor |
|---|---|
| Exit | Describe |
| Events | `knowledge.artifact.created` |

### Describe

Metadata, classification, context, and provenance are attached to the artifact.

| Entry | Create |
|---|---|
| Exit | Relate, Validate |
| Events | `knowledge.artifact.described` |

### Relate

The artifact is connected to other artifacts, collections, or concepts through typed relations.

| Entry | Describe |
|---|---|
| Exit | Validate |
| Events | `knowledge.artifact.related` |

### Validate

The artifact is checked against quality, authority, and completeness requirements through the qualification foundation.

| Entry | Describe, Relate |
|---|---|
| Exit | Publish, Preserve |
| Events | `knowledge.artifact.validated`, `knowledge.artifact.rejected` |

### Publish

The artifact is made available to its intended audience through the communication foundation.

| Entry | Validate |
|---|---|
| Exit | Preserve, Retire |
| Events | `knowledge.artifact.published` |

### Preserve

The artifact is placed under long-term integrity protection, potentially in archival storage.

| Entry | Validate, Publish, Retire |
|---|---|
| Exit | Archive |
| Events | `knowledge.artifact.preserved` |

### Discover

The artifact is surfaced to a seeker. Discovery is not a stage the artifact enters — it is an action performed on published or preserved artifacts.

| Entry | N/A (action, not state) |
|---|---|
| Events | `knowledge.artifact.discovered` |

### Retire

The artifact is removed from active use. It is no longer published or discoverable in its normal channels.

| Entry | Publish |
|---|---|
| Exit | Preserve, Archive |
| Events | `knowledge.artifact.retired` |

### Archive

The artifact is placed in long-term storage with retention governance. This is the terminal stage for artifacts with historical or evidentiary value.

| Entry | Preserve, Retire |
|---|---|
| Exit | None (terminal) |
| Events | `knowledge.artifact.archived` |

## State Machine

```
                    ┌──────────┐
                    │  Create  │
                    └────┬─────┘
                         │
                    ┌────▼─────┐
                    │ Describe │
                    └────┬─────┘
                         │
                    ┌────▼─────┐
              ┌─────│  Relate  │─────┐
              │     └────┬─────┘     │
              │          │           │
              │     ┌────▼─────┐     │
              │     │ Validate │◄────┘
              │     └────┬─────┘
              │          │
         ┌────┼────┬─────┼─────┐
         │    │    │     │     │
    ┌────▼┐ ┌─▼──┐ │ ┌───▼──┐  │
    │Pres.│ │Pub.│ │ │Retire│  │
    └──┬──┘ └─┬──┘ │ └──┬───┘  │
       │      │    │    │      │
       └──────┼────┘    │      │
              │         │      │
         ┌────▼─────────▼──┐   │
         │    Preserve     │◄──┘
         └────────┬────────┘
                  │
            ┌─────▼────┐
            │ Archive  │
            └──────────┘
```

## Status Mapping

Lifecycle stages map to artifact status terms:

| Stage(s) | Status |
|---|---|
| Create, Describe, Relate | Draft |
| Validate | Validated |
| Publish | Published |
| Preserve | Preserved |
| Retire | Retired |
| Archive | Superseded or Archived |
