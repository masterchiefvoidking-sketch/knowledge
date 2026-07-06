# Future Repository: archives

**Domain:** Archives  
**Phase:** 5  
**Status:** Planned

## Mission

Implement long-term preservation of records with historical or evidentiary value.

## Scope

| In Scope | Out of Scope |
|---|---|
| Retention policy management | General-purpose storage |
| Provenance chain documentation | Backup scheduling |
| Format migration planning | Disaster recovery infrastructure |
| Access restriction for archived records | Digital forensics |

## Primary Entities

Record, Series, Fonds, RetentionPolicy (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, events, governance, qualification

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `archives.ingest` | inbound | Accept artifacts for archival |
| `archives.retrieve` | inbound | Retrieve archived artifacts |
| `archives.policy` | inbound | Query retention policies |

## Lifecycle

Preserve → Archive (terminal) with governed retention
