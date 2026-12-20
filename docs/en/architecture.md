# Technical architecture

[← Presentation](../../README.en.md) · [Українська](../architecture.md) · **English**

![SCODEVIA architecture](../../assets/en/architecture.svg)

SCODEVIA is a metadata-driven platform. Its purpose is to support the development and execution of ERP application configurations by separating the business system definition from its execution infrastructure.

## Core layers

| Layer | Responsibility |
| --- | --- |
| **Metadata** | Canonical types, objects, attributes, forms, relationships, stable identifiers and structural validation. |
| **Configuration** | Drafts, revisions, packages, resources, semantic index, ChangeSets and publication lifecycle. |
| **Runtime** | Immutable active configuration snapshot, business operation execution and physical schema mapping. |
| **BSL / Compiler** | Analysis and compilation of supported constructs, virtual machine, client and server logic. |
| **Data / PostgreSQL** | Storage of metadata, revisions and business records, typed queries, registers and transactions. |
| **Security** | Identity, roles, information-base authorization, object and field permissions, and row-level security (RLS). |
| **API / SDK** | Controlled server contracts for clients, development tools, integrations and AI. |
| **UI** | Native Designer, Client and Launcher on Avalonia. A shared metadata model enables configuration-driven interfaces. |

Clients interact through authorized server contracts, rather than directly with PostgreSQL. For business operations, the server applies the active revision, access policy and consistent data mapping.

## Migration from existing systems

The platform imports the supported structure of hierarchical BAS/1C XML exports, converts metadata and can prepare physical PostgreSQL schema. Operational record migration, accounting and inventory reconciliation, and full cutover constitute a separate target process. [Explore migration](bas-migration.md).

## Configuration lifecycle

```mermaid
flowchart LR
    A["Create or install from Git"] --> B["Edit draft"]
    B --> C["Validate and compare"]
    C --> D["Authorized publication"]
    D --> E["Active revision"]
    E --> F["Execution in Client"]
    C -. "Changes required" .-> B
```

- **Creation:** new project or supported configuration installation from Git or a package.
- **Development:** edit in Designer or through controlled APIs; the draft does not replace the active configuration.
- **Validation:** structure, object identity, resource integrity, dependencies and conflicts.
- **Publication:** a separate decision to activate a revision and change the schema.
- **Execution:** Client interacts with the server under active metadata and permissions.

## Technology choices

- **.NET 11 / C#** — applications, modular platform, compiler and server services.
- **ASP.NET Core, HTTP API, gRPC** — server boundaries and transport contracts.
- **Avalonia UI** — native client interfaces; core demo scenarios have been verified on Windows.
- **PostgreSQL** — metadata, policies, revisions and business data.
- **Git** — configuration history and delivery. Verified scenarios do not cover every delivery or compatibility mode.
- **BSL** — dedicated runtime for a supported subset of business logic and queries.

The architecture is modular; qualification of all ERP operations, deployment platforms and imported configurations is ongoing.

[AI-assisted development →](ai-development.md) · [Roadmap →](roadmap.md)
