# Future Repository: curriculum

**Domain:** Curriculum  
**Phase:** 5  
**Status:** Planned

## Mission

Implement structured learning paths and educational sequences.

## Scope

| In Scope | Out of Scope |
|---|---|
| Module and lesson structure | Learning management system UI |
| Learning objective definition | Student assessment grading |
| Prerequisite and sequencing rules | Video hosting |
| Progress tracking interfaces | Credential issuance |

## Primary Entities

Module, Lesson, Objective, Assessment (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, qualification, glossary, taxonomy, publishing

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `curriculum.sequence` | inbound | Get learning sequence |
| `curriculum.progress` | inbound | Record learner progress |
| `glossary.define` | outbound | Define learning terms |
| `publishing.release` | outbound | Publish curriculum materials |

## Lifecycle

Create (module) → Describe (objectives) → Relate (prerequisites) → Validate → Publish
