# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0002 | Composition-supplied persistence | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0008 | Independent delivery and release suspension | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0019 | Framework independence | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0020 | Cryptographic agility | [ADR-0020-cryptographic-agility-and-long-term-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0020-cryptographic-agility-and-long-term-security.md) |
| ADR-0022 | Cohesive domain architecture | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Federation design and contracts

| Entry | Status | Provides | Verified reference |
|---|---|---|---|
| Federation design | Normative | Conceptual design of this artefact | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/federation/services-record.md) |
| Federation descriptor | Normative | Provided and required relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/services/federation/artefact.json) |
| Cryptographic design | Normative | Signature profile Federation requires | [stateless-library-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/cryptographic/stateless-library-record.md) |
| Capability standard | Normative | Contract, declaration and verification rules | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Engineering standard | Normative | Test specification and verification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Security standard | Normative | Security baseline | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Normative | Data protection | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Presentation standard | Normative | Workspace, accessibility and localisation | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Infrastructure contract | Informative | Environments that satisfy the infrastructure requirements | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Consumed and consuming public contracts

The owner's contract governs its own behaviour.

| Entry | Verified reference |
|---|---|
| IAM Integration | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| Configuration | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Clock | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| Cryptographic | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| UUID Generator | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Error Normalisation | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Audit | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Privacy | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Scheduler | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Content Security | [CONTRACT.md](https://github.com/nuxt-layers/content-security/blob/master/CONTRACT.md) |
| Verification | [CONTRACT.md](https://github.com/nuxt-layers/verification/blob/master/CONTRACT.md) |
| Moderation | [CONTRACT.md](https://github.com/nuxt-layers/moderation/blob/master/CONTRACT.md) |
| Workflow | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| Message Queue | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Logging | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Observability | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| Caching | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) |
| Integrations | [repository](https://github.com/nuxt-layers/integrations) |
| Site Hosting | [repository](https://github.com/nuxt-layers/site-hosting) |
| Reporting | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Help | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |
| Localisation | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |
| UI | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Theme Manager | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| Search | [CONTRACT.md](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) |
| Comments Engine | [CONTRACT.md](https://github.com/nuxt-layers/comments-engine/blob/master/CONTRACT.md) |

## Technical standards

| Entry | Status | Applies to | Verified reference |
|---|---|---|---|
| RFC 9110 | Normative | HTTP semantics | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) |
| RFC 9421 | Normative | HTTP message signatures | [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421) |
| RFC 9530 | Normative | Content digests | [RFC 9530](https://www.rfc-editor.org/rfc/rfc9530) |
| RFC 8032 | Normative | Ed25519 | [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) |
| RFC 7517, 7638 and 8037 | Normative | Public keys and thumbprints | [RFC 7638](https://www.rfc-editor.org/rfc/rfc7638) |
| RFC 8259 | Normative | JSON | [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) |
| RFC 8785 | Normative | Canonical JSON | [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) |
| RFC 9457 | Normative | Problem details | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) |
| JSON Schema 2020-12 | Normative | Projection schemas | [Specification](https://json-schema.org/draft/2020-12) |
| BCP 47 | Normative | Language tags | [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646) |
| RFC 9562 | Normative | Identifiers | [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) |
| WCAG 2.2 | Normative | Accessibility, level AA | [W3C Recommendation](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS 5.0 | Normative | Security verification levels 2 and 3 | [OWASP ASVS](https://owasp.org/projects/asvs) |
| Data protection by design | Normative | UK GDPR | [ICO guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-by-design-and-by-default/) |
| Nuxt layers | Normative | Presentation layer packaging | [Nuxt documentation](https://nuxt.com/docs/getting-started/layers) |
