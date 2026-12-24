# agent-skills

Skill specifications for accountants, developers and operators.

**Status: presentation preview.** This repository contains scope and design documentation. It does not contain a released implementation or a live service.

> **Working version:** installable skills, offline workpaper tools, the process map and training are in
> [practitioner-kit](https://github.com/LedgerBank/practitioner-kit). This repository keeps the design documents.

## Role in the headless platform

LedgerBank is being organized around a common financial capability layer. Applications,
accounting workflows, SDKs, the CLI and agents are intended to consume that layer through
reviewed interfaces. Financial authority and permissions remain in the platform.

**Primary audience:** agents. **Repository visibility:** public.

## Planned scope

- Catalog repeatable tasks with required tools and permissions.
- Plan reconciliation, close review, receipt matching and spend analysis skills.
- Plan integration setup, webhook diagnosis and sandbox verification skills.
- Define completion evidence and human review for each skill.

## Read next

- [Scope and boundaries](docs/SCOPE.md)
- [First implementation acceptance criteria](docs/ACCEPTANCE.md)
- [Current repository status](STATUS.md)
- [developers](https://github.com/LedgerBank/developers) for the proposed public architecture and integration map

## Preview boundary

This is a new presentation scaffold. Existing repositories, branches, services and
documents have not been migrated here. Package names, hosted endpoints, releases and
support commitments will be documented only when they exist and have been verified.
