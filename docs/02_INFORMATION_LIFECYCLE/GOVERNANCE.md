# Lifecycle Governance

## Actors

| Actor | Role in Lifecycle |
|---|---|
| **Author** | Creates and describes artifacts |
| **Curator** | Relates, classifies, and organizes artifacts |
| **Validator** | Applies qualification gates at validate stage |
| **Publisher** | Releases artifacts to audiences |
| **Archivist** | Manages preservation and archival transitions |
| **Administrator** | Can force transitions and override gates |

Actors map to identity foundation principals. This repository defines roles; identity foundation defines authentication and authorization.

## Authority by Stage

| Stage | Required Authority | Gate |
|---|---|---|
| Create | Author | None |
| Describe | Author or Curator | None |
| Relate | Curator | None |
| Validate | Validator | Qualification rules |
| Publish | Publisher | Validation passed |
| Preserve | Archivist | Validation passed or admin override |
| Retire | Author or Administrator | None |
| Archive | Archivist | Retired or preserved |

## Qualification Integration

The validate stage delegates to the **qualification** foundation:

- Completeness checks (required metadata present)
- Authority checks (author has right to create this type)
- Quality checks (content meets domain standards)
- Consistency checks (relations are valid, classifications exist)

Failed validation returns the artifact to Describe or Relate for correction.

## Event Integration

Every lifecycle transition emits an event through the **events** foundation. Event payloads include:

- Artifact identity
- Previous and new stage
- Actor identity
- Timestamp
- Optional reason or notes

Downstream kingdoms (search, communication, orchestrator) react to lifecycle events without Knowledge implementing their behavior.

## Governance Foundation

Changes to lifecycle definitions themselves follow **governance** foundation processes:

- Stage additions or removals require governance approval
- Authority rule changes require governance approval
- Domain-specific lifecycle extensions are proposed by future repositories and ratified through governance
