# AI-ready ERP: AI-assisted configuration development

[← Presentation](../../README.en.md) · [Українська](../ai-development.md) · **English**

![AI-ready architecture](../../assets/en/ai-workflow.svg)

## Concept

A language model is more effective when it can work with a current structured system definition instead of inferring its structure from fragments of code. SCODEVIA separates proposal generation from configuration validation and application.

| Component | What the developer or AI receives |
| --- | --- |
| **Metadata Schema** | Machine-readable definitions of supported metadata kinds, types, fields, ownership rules and operation constraints. |
| **Semantic Index** | Exact revision or draft-version context: objects, fields, statically resolved calls, queries and dependencies. |
| **Configuration Authoring API** | Typed requests for supported platform changes. The same controls apply to Designer and external tools. |
| **Configuration ChangeSet Engine** | Change-set validation, diff review, atomic draft application, version control and durable operation results. |

## Target workflow example

**Requirement:** add a minimum stock level to inventory accounting and warn users when creating a sales document.

1. AI obtains the available configuration model and identifies relevant catalogs, registers and documents.
2. It examines types, relationships and supported operations.
3. It proposes a new attribute, form element and business rule check.
4. The platform validates the changes and displays diagnostics and differences.
5. The developer approves supported changes; they are applied to a draft.
6. The configuration goes through separate validation and authorized publication.

This illustrates the intended workflow rather than guaranteeing automation of any arbitrary request.

## Business significance

- AI-assisted development uses a shared metadata model rather than an independent inconsistent copy.
- Proposals can be discussed and reviewed before changing the active configuration.
- Typed operations, revision context and validation help reduce errors.
- Git history and platform revisions make the evolution of a business application easier to analyze.

## Verified boundaries

Internal qualification confirmed the ChangeSet mechanism and Designer integration within verified operations. Metadata Schema, Semantic Index and Authoring API received partial qualification in defined scenarios.

Complex dynamic dependencies, arbitrary code renaming, all metadata kinds and real external AI providers still require extension and qualification. Fully autonomous production ERP development without people is not claimed.

[Multi-configuration →](multiconfiguration.md) · [Roadmap →](roadmap.md)
