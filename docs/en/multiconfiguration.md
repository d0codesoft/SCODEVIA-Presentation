# Multi-configuration architecture

[← Presentation](../../README.en.md) · [Українська](../multiconfiguration.md) · **English**

![Existing foundation and target multi-configuration model](../../assets/en/multiconfiguration.svg)

## Two different levels

**Implemented multi-infobase foundation:** one service can host multiple information bases. Each has separate data, active revisions, transactions, access policy and storage schema. Identity service is centralized. Isolation has been verified in selected scenarios.

**Target multi-configuration:** independently developed application configurations are installed within one information base. They retain their namespaces, business rules and versions but can work with shared objects through explicit contracts.

The second model is on the roadmap. It is not a qualified production mode.

## Example: accounting and payroll

A company uses two applications. Each was developed independently, with its own organization catalog and required data.

| Object | Accounting | Payroll / HR |
| --- | --- | --- |
| **Organization identity** | Shared identifier | Same identifier |
| **Name, address** | Owner of common data | Access via configured contract |
| **Local accounting attributes** | Own extension | Own extension, e.g. a required internal calculation rate |
| **Roles and validation** | Accounting policy | Independent payroll policy |

The goal is to link these objects during configuration installation, **without rewriting their original definitions**. Shared attributes need an explicit owner; configuration-specific attributes require separate storage and validation.

Required local attributes should be validated when creating or activating a record in the relevant module's context. A combined form may present available fields and indicate required data. The exact storage, transaction and form composition mechanisms require a separate architectural decision.

## Design principles

- **Configuration independence:** separate namespaces, Git sources, revisions and update rules.
- **Shared identities:** one user model; permissions also depend on the specific configuration.
- **Explicit contracts:** shared catalogs have defined ownership mapping, local attributes and validation.
- **Cross-configuration interaction:** supported platform contracts, without bypassing business rules.
- **Controlled installation:** check dependencies and compatibility when installing or updating a module.

## Expected value

Reduce duplicate master data and some intermediate file exchanges; evolve modules progressively and offer industry solutions on a shared platform.

These benefits are objectives. They must be demonstrated through a unified-information-base prototype, conflict and independent-update tests, permission and transaction checks, and end-to-end business scenarios.

[Technical architecture →](architecture.md) · [Roadmap →](roadmap.md)
