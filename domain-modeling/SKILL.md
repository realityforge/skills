---
name: domain-modeling
description: Use for essential use cases, domain language, accepted durable requirements, architectural decisions, and deliberately deferred questions; also when another skill needs these artifacts.
---

# Domain Modeling

Ground changes in existing domain artifacts, relevant design documents, and code.

## Locate artifacts

Use `docs/` as the artifact root unless the repository contains `.domain-modeling.toml`. When that configuration exists,
or when work introduces another artifact root, read [CONTEXTS.md](./CONTEXTS.md) before searching, creating, moving, or
linking artifacts.

## Link language

Link the first body use of every glossary-owned term in each essential use case, specification, ADR, and deferred issue
to its canonical heading, using the canonical spelling as link text; apply the same rule to references between glossary
definitions. Use unlinked canonical spelling thereafter. For example:
`[Interactive Authentication](../glossary/authentication.md#interactive-authentication)`.

Language use is complete when every glossary-owned term in every affected artifact uses canonical spelling and each
required first-use link resolves to its owning heading.

After changing an essential use case, specification, ADR, deferred issue, glossary file, or context configuration, run
[`scripts/validate_doc_links.py`](./scripts/validate_doc_links.py) against the repository root. It validates artifact
identities and every local file and heading-fragment target in scope.

## Route knowledge

Route each conclusion to one owner before writing:

| Matter | Owner |
| --- | --- |
| Meaning of a domain term | The owning artifact root's `glossary/` |
| Accepted durable behavior, constraint, or invariant | Specification when it meets specification qualification |
| How accepted requirements combine to fulfill a user goal | Essential use case when it meets use-case qualification |
| Adopted architectural or technology choice and why | ADR when it meets the ADR threshold |
| Consequential unresolved question intentionally postponed | Deferred issue when it meets deferred qualification and the user agrees |
| Proposed requirement or unresolved current design | Owning design, plan, or backlog |
| Implementation and mutable configuration | Code |
| Delivery sequence, temporary evidence, or migration detail | Plan or task |
| Incorrect current behavior | Bug |

## Sharpen language

Before resolving, adding, or changing domain language, read
[GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md). Apply every structure, rule, and update requirement.

## Record decisions

Before offering, creating, updating, replacing, or deleting an ADR—and whenever a plan expands an architectural or
technology choice—read [ADR-FORMAT.md](./ADR-FORMAT.md). Apply every qualification, capture, lifecycle, separation, and
plan-linking rule.

## Record specifications

Before offering, creating, updating, replacing, or deleting a specification—and whenever work accepts or changes a
durable requirement—read [SPEC-FORMAT.md](./SPEC-FORMAT.md) and run its gates in order. Drafting begins only after the
candidate-classification gate is complete, and specification work ends only after the specification-only diff audit is
complete.

## Model user tasks

Before offering, creating, updating, replacing, or deleting an essential use case, read
[USE-CASE-FORMAT.md](./USE-CASE-FORMAT.md). Apply its qualification, ownership, and capture rules. A use case connects
user intentions to system responsibilities; specifications remain the authority for accepted, verifiable obligations.

## Defer questions

Before creating, updating, reconsidering, or deleting a deferred issue—and whenever a consequential question is
deliberately deferred or a recorded trigger may have occurred—read
[DEFERRED-FORMAT.md](./DEFERRED-FORMAT.md). Apply every qualification, authority, capture, and lifecycle rule.

## Catalog artifacts

When creating, renaming, splitting, merging, or deleting an ADR, specification, use case, or deferred issue—or changing
what one owns or a deferred trigger—read [CATALOG-FORMAT.md](./CATALOG-FORMAT.md) and update its directory's catalog in
the same change.

## Audit, garden, and mine

When asked to audit a change's artifacts, garden every artifact, or mine code for domain concepts, read
[AUDIT.md](./AUDIT.md) and run it. A garden includes checking every deferred trigger against the repository,
even when the issue and its links look current.
