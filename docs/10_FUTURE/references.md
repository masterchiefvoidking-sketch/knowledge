# Future Repository: references

**Domain:** References  
**Phase:** 1  
**Status:** Planned

## Mission

Implement bibliographic record management and source location for internal and external knowledge.

## Scope

| In Scope | Out of Scope |
|---|---|
| Bibliographic record creation and import | Full-text hosting of external works |
| Source identification and locators | DOI registration |
| Format normalization (BibTeX, CSL, etc.) | Web scraping of bibliographic data |
| Duplicate detection | Library catalog synchronization |

## Primary Entities

BibliographicRecord, Source, Locator (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, standards

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `references.resolve` | inbound | Resolve bibliographic identifiers |
| `references.import` | inbound | Import records from external formats |
| `citations.parse` | outbound | Provide parsed reference data |

## Lifecycle

Import (Describe) → Normalize → Validate → Publish (make available for citation)
