# SCODEVIA

[Українська](README.md) · **English**

![SCODEVIA — ERP that adapts to your business](assets/en/hero.svg)

**SCODEVIA is a Ukrainian-developed ERP platform in which configuration metadata defines the data model, business logic, user interfaces and reports.** It is designed to accelerate the evolution of enterprise applications through visual development and AI-assisted, controlled changes.

[Business value](docs/en/business-value.md) · [BAS migration](docs/en/bas-migration.md) · [AI-assisted development](docs/en/ai-development.md) · [Multi-configuration](docs/en/multiconfiguration.md) · [Architecture](docs/en/architecture.md) · [Demo](docs/en/demo.md) · [Roadmap](docs/en/roadmap.md)

> **Product status:** under active development; a functional prototype with verified end-to-end scenarios. Full production readiness of the ERP has not yet been demonstrated. This repository contains public presentation materials only.

## Why SCODEVIA

Traditional ERP systems often require time-consuming code changes, custom integrations between modules and complex version maintenance. SCODEVIA takes a different approach: separating the platform from business application configurations.

| For businesses | For developers and integrators |
| --- | --- |
| Adapt accounting and operations to business processes | A unified model of metadata, forms and business logic |
| Introduce new business modules progressively | Git, revisions, controlled changes and validation |
| Reduce custom integrations — a goal of the multi-configuration model | Give AI structured configuration context |
| Control access and centralize administration | Typed API, SDK and a dedicated development environment |

## Business value

SCODEVIA targets companies that have already invested in their own business processes and want to evolve them on a modern platform without starting automation from scratch.

| Business value | SCODEVIA's approach |
| --- | --- |
| **Protect existing investments** | Convert supported structures of existing BAS configurations; the migration goal also includes historical and current business data. |
| **Adapt faster** | Visual Designer, reusable metadata and AI-assisted development with change validation. |
| **Reduce duplication and manual exchanges** | Target multi-configuration model with shared master data and coordinated module interaction. |
| **Manage updates** | Git versioning, drafts, change analysis and separate controlled publication. |
| **Control data and deployment** | Own server infrastructure, PostgreSQL, centralized permissions and isolated information bases. |

Economic benefits depend on configuration complexity. A pilot should measure change development time, manual exchanges, maintenance costs and data migration completeness. No fixed savings or migration timeline is promised.

[Business value and deployment scenarios →](docs/en/business-value.md)

## Three key differentiators

### 1. An ERP platform ready for AI-assisted development

SCODEVIA is designed so AI can work not only with source code but also with the structure of an application: objects, attributes, types, forms, business logic and dependencies.

![Four components of the AI-ready architecture](assets/en/ai-workflow.svg)

For example, a developer may request: *“Add a minimum stock level check and display it on the sales document.”* AI should locate the relevant objects, propose metadata and logic changes, assemble a change set and submit it for review.

- **Metadata Schema:** machine-readable supported object types and creation rules.
- **Semantic Index:** discovery of existing objects, fields, queries, calls and dependencies in the selected revision.
- **Configuration Authoring API:** structured configuration operations through an authorized interface.
- **ChangeSet Engine:** validation, diff review, conflict detection and atomic application of supported changes to a draft.

AI is not given direct access to production tables. Configuration publication is a separate controlled operation.

**Verified:** core components on a limited set of operations, transactional ChangeSets and Designer integration. Full automation of arbitrary ERP configuration development and qualification of external AI providers remain development objectives.

[Explore the AI-ready architecture →](docs/en/ai-development.md)

### 2. Multi-configuration — independent applications, one business system

Companies often use separate accounting, payroll, warehouse and sales systems. SCODEVIA is developing a model in which independently created configurations can be installed together and linked at the metadata level, without turning them into one monolithic application.

![Current multi-infobase foundation and target multi-configuration model](assets/en/multiconfiguration.svg)

**Target example:** accounting and payroll share an organization master-data identity. Accounting owns the common attributes, while payroll retains its own required fields, validation rules and roles. Both use the same identity without requiring changes to each module's original source.

Expected benefits include less duplicated master data and fewer intermediate file exchanges, independent evolution of business modules and flexible access control.

**Existing foundation:** centralized identity and multiple isolated information bases, each with its own revisions, data and roles. Multiple configurations within one information base, shared objects and cross-configuration contracts are a **target architecture, not a production-ready feature**.

[Explore the multi-configuration model →](docs/en/multiconfiguration.md)

### 3. Migration from BAS — configurations and business data

SCODEVIA is being built with progressive migration of existing BAS applications in mind. Rather than rewriting the entire application from scratch, the platform uses the original hierarchical XML export to convert supported metadata, BSL modules, forms, permissions and resources to its own model.

![Two BAS migration workstreams: configuration and business data](assets/en/bas-migration.svg)

**Configuration:** supported objects and stable identifiers, dependency validation, PostgreSQL schema, adaptation of incompatible business logic, and testing in Designer and Client.

**Business data (migration objective):** master data, documents, tabular sections, registers, balances, turnovers, accounting entries and agreed historical records — with type and reference mapping, completeness checks and reconciliation before cutover.

Import of original BAS/1C configurations and PostgreSQL schema preparation have been verified in selected scenarios. Full transfer of operational BAS data and end-to-end compatibility of original business processes still require separate development and qualification. Cutover should follow a trial migration, reconciliation and business acceptance.

[BAS migration: stages and acceptance criteria →](docs/en/bas-migration.md)

## Technology platform

![SCODEVIA architectural layers](assets/en/architecture.svg)

| Component | Purpose |
| --- | --- |
| **SCODEVIA Designer** | Visual creation and editing of metadata, managed forms, properties, modules and queries. |
| **SCODEVIA Client / Launcher** | Information-base selection and authorized work with master data, documents, forms and reports. |
| **Platform Runtime** | Configuration compilation, BSL execution, typed queries, registers and transactions. |
| **Configuration Lifecycle** | Creation, import, revisions, Git, drafts, validation and controlled publication. |
| **Security & Data** | Centralized identity, object and field permissions, row-level security and PostgreSQL storage. |
| **Development SDK / AI** | Authorized configuration access, semantic analysis and supported development operations. |

**Stack:** C# · .NET 11 · ASP.NET Core · Avalonia UI · PostgreSQL · HTTP API · gRPC · Git.

The platform has its own BSL compiler and runtime, as well as tools for importing original XML configuration exports. Compatibility covers defined scenarios; complete compatibility with all 1C/BAS configurations is not claimed.

[Technical architecture →](docs/en/architecture.md)

## Real prototype screens

### Designer and the BSL editor

![Designer with the document tree, BSL editor and AI Assistant panel](assets/screenshots/designer-bsl-module.png)

*The document module shows a query for material balances. The configuration tree and AI Assistant panel flank the editor.*

### Client in light and dark themes

Select an infobase (top row) to open its home page (bottom row).

| Light theme | Dark theme |
| --- | --- |
| ![Infobase selection in the light theme](assets/screenshots/client-infobases-light.png) | ![Infobase selection in the dark theme](assets/screenshots/client-infobases-dark.png) |
| ![Client home page in the light theme](assets/screenshots/client-home-light.png) | ![Client home page in the dark theme](assets/screenshots/client-home-dark.png) |

### Designer: visual form development

![Sales form editor with element tree, attributes and property inspector](assets/screenshots/sales-designer.webp)

*Metadata-driven document form design: element tree, bindings, typed properties and preview.*

### Client: data and business logic

![Sales form in Client with document lines and recalculated amount](assets/screenshots/sales-client-recalculated.png)

*A test sales document with tabular lines, quantity editing, discounts and a recalculated total.*

[Explore the screenshots and the Sales walkthrough](docs/en/demo.md) · [StockDemo test configuration](https://github.com/d0codesoft/StockDemo)

## Development status

| Area | Status |
| --- | --- |
| Metadata, revisions, PostgreSQL, server APIs | Foundation implemented; verified scenarios |
| Designer, Client, managed forms, editors | Working prototype; compatibility and full lifecycle under development |
| BSL, queries, registers, reports | Supported subsets; verified test scenarios |
| Git and managed configuration installation | Selected installation, update and recovery scenarios verified |
| BAS/1C configuration conversion | XML import, supported metadata and PostgreSQL preparation verified in selected scenarios |
| BAS operational data migration | Target process; full transfer and reconciliation of a production database not yet qualified |
| AI-ready Authoring | Core components implemented; full acceptance scope remains open |
| Multiple isolated information bases | Verified server architecture |
| Multiple configurations in one information base | Target model; requires implementation and qualification |
| Production ERP | Full readiness not yet demonstrated |

Internal reports record **60 of 60** selected report and query designer scenarios passing on a specific qualification revision. This demonstrates progress of a particular subsystem, not acceptance of the entire ERP.

## Commercial potential

SCODEVIA is intended for medium-sized businesses, industry solution developers and integrators that need flexible automation with control of their data and business logic.

Potential revenue streams include platform licensing, support and implementation, industry-specific configurations, compatibility assessment, BAS conversion and migration services, and AI-assisted development. These are working business hypotheses; pricing, revenue, customer counts and market valuation are not claimed.

Priorities include end-to-end business process verification, further controlled AI authoring, the multi-configuration model, qualification of BAS business data migration and preparation for pilot deployments.

[Roadmap →](docs/en/roadmap.md)

---

**SCODEVIA · SCODE + Via** — a path for the evolution of enterprise systems.

For partnership, investment discussions or a product demonstration: [developer's GitHub profile](https://github.com/d0codesoft).

*This repository is a public presentation. The platform source code and internal documentation remain private. Status overview based on available project documentation as of 20 December 2026.*
