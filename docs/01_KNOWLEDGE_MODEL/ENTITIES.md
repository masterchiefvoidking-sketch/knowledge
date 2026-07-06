# Core Entities

## Artifact

A unit of structured information that can be identified, described, and related to other artifacts.

| Attribute | Description |
|---|---|
| Identity | Stable, unique identifier within the ecosystem |
| Type | Domain-specific classification (e.g., book, paper, term, lesson) |
| Content | The information payload (format-agnostic at this level) |
| Provenance | Who created it, when, and under what authority |
| Status | Current lifecycle state |

## Relation

A typed, directed connection between entities.

| Attribute | Description |
|---|---|
| Source | The originating entity |
| Target | The receiving entity |
| Type | Semantic meaning (e.g., cites, defines, contains, precedes) |
| Strength | Optional weight or confidence |
| Context | When and why the relation holds |

## Context

The situational frame that gives artifacts meaning.

| Attribute | Description |
|---|---|
| Temporal | When the artifact is relevant |
| Spatial | Where it applies (physical or logical) |
| Audience | Who it is intended for |
| Purpose | Why it exists (reference, instruction, evidence, etc.) |

## Collection

A named grouping of artifacts united by a organizing principle.

Collections are not artifacts themselves but organizational constructs. A library shelf, a research project folder, and a curriculum module are all collections with different organizing principles.

## Concept

An abstract idea referenced by artifacts and relations but not necessarily stored as an artifact. Concepts appear in glossaries, taxonomies, and knowledge graphs.

## Domain-Specific Entities

Each knowledge domain extends the core model:

| Domain | Primary Entity Types |
|---|---|
| Libraries | Work, Edition, Copy, Holding |
| Research | Inquiry, Hypothesis, Finding, Method |
| Archives | Record, Series, Fonds, RetentionPolicy |
| References | BibliographicRecord, Source, Locator |
| Collections | Collection, Membership, CuratorNote |
| Glossaries | Term, Definition, UsageNote |
| Taxonomies | Category, Scheme, Mapping |
| Publishing | Publication, Edition, Audience, Channel |
| Discovery | Query, Result, Recommendation |
| Curriculum | Module, Lesson, Objective, Assessment |
| Encyclopedias | Entry, Article, CrossReference |
| Indexes | IndexEntry, Locator, Facet |
| Citations | Citation, Style, ParsedReference |
| Knowledge Graphs | Node, Edge, Subgraph |

Detailed schemas for domain-specific entities belong in their respective future repositories.
