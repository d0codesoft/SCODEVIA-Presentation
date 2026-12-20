# Migration from BAS to SCODEVIA

[← Presentation](../../README.en.md) · [Українська](../bas-migration.md) · **English**

The goal is to offer businesses a controlled transition to a modern platform, making the most of their investment in configurations, business rules and data. Migration comprises two separate workstreams: **application configuration conversion** and **business data migration**.

![Two BAS migration workstreams](../../assets/en/bas-migration.svg)

## 1. Converting the existing configuration

The supported importer reads the hierarchical XML export from the BAS/1C Configurator and converts supported metadata into SCODEVIA's canonical model. Original resources, stable identifiers and diagnostics are used to verify correspondence. The platform prepares a PostgreSQL schema, while Designer, the BSL compiler and Client allow the application to be tested and adapted.

| Component | Conversion approach |
| --- | --- |
| Catalogs, documents, attributes, tabular sections | Convert supported structures and map identifiers and types |
| Registers, enumerations, charts of accounts | Convert supported models; verify physical schema and semantics |
| Forms, BSL modules, queries, templates | Import and validate supported constructs; adapt incompatible elements |
| Roles and access restrictions | Verified mapping of supported permissions; review unqualified rules |
| Integrations, extensions and bespoke logic | Separate assessment and implementation approach |

**Verified foundation:** internal tests imported original BAS/1C configurations and checked supported metadata, identifier integrity, policies, PostgreSQL schema creation and revision restoration after restart. Full execution of all original BAS code and business processes has not been demonstrated.

## 2. Migrating business data — target process

Data scope is determined by an assessment of the specific configuration. The migration objective is to carry over agreed history and the current business state, not merely create an empty database.

| Data | What should be retained and verified |
| --- | --- |
| Master data | Organizations, counterparties, products, warehouses, employees; stable identities and hierarchies |
| Documents and tabular sections | Numbers, dates, statuses, lines, attributes and relationships |
| Registers and accounting indicators | Movements, balances, turnovers, accounting entries and dimensions within the agreed scope |
| History and resources | Agreed historical period, attachments and other supported resources |
| References and access | No unresolved lost references, role mapping and permissions verification |

Data should be exported through authorized interfaces or agreed formats from a backup/test copy, using a mapping of types and identities. After loading into a separate database, reconcile record counts, unique keys, references and accounting totals. Migration must not modify the original production database.

**Status:** a complete, universal transfer of operational BAS data to SCODEVIA has not been qualified. This is a separate development, testing and acceptance stage. Existing configuration XML import is not evidence of business record migration.

## 3. Controlled transition plan

1. **Assessment** — inventory metadata, modules, integrations, data and historical requirements; build a compatibility matrix.
2. **Conversion** — import into a test environment, prepare PostgreSQL, resolve incompatibilities and validate business rules.
3. **Trial migration** — export an agreed data set, map keys and types, load without modifying BAS.
4. **Reconciliation** — compare records, references, balances, turnovers, accounting totals and control scenarios.
5. **Parallel verification and acceptance** — business users compare results and approve critical operations.
6. **Cutover** — agreed final synchronization, backup, access control and a rollback plan.

## Migration acceptance criteria

- Every agreed object has a documented outcome: migrated, adapted or explicitly excluded with a reason.
- No unexplained discrepancies in records, references, balances, turnovers or accounting totals.
- Critical business scenarios have been verified with responsible users.
- Permissions and backup restoration have been verified before cutover.

The level of automation, actual duration and cost depend on the configuration, data volume, integrations and acceptance criteria.

[Business value →](business-value.md) · [Roadmap →](roadmap.md)
