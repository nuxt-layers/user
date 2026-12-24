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

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## User design and contracts

| Entry | Status | Provides | Verified reference |
|---|---|---|---|
| User design | Normative | Conceptual design of this artefact | [presentation-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/user/presentation-record.md) |
| User descriptor | Normative | Provided and required relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/user/artefact.json) |
| Capability standard | Normative | Contract, declaration and verification rules | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Presentation standard | Normative | Views, accessibility and localisation | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Security standard | Normative | Security baseline | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Normative | Data protection | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Engineering standard | Normative | Test specification and verification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Infrastructure contract | Informative | Infrastructure of the owning services | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Consumed public contracts

The provider's contract governs its own behaviour.

| Entry | Verified reference |
|---|---|
| Identity | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| Authentication | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| Authorisation | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Profile | [CONTRACT.md](https://github.com/nuxt-layers/profile/blob/master/CONTRACT.md) |
| UI | [repository](https://github.com/nuxt-layers/ui) |
| Theme Manager | [repository](https://github.com/nuxt-layers/theme-manager) |
| Error Normalisation | [repository](https://github.com/nuxt-layers/error-normalisation) |
| Clock | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| IAM Integration | [repository](https://github.com/nuxt-layers/iam-integration) |
| Configuration | [repository](https://github.com/nuxt-layers/configuration) |
| Audit | [repository](https://github.com/nuxt-layers/audit) |
| Reporting | [repository](https://github.com/nuxt-layers/reporting) |
| Logging | [repository](https://github.com/nuxt-layers/logging) |
| Help | [repository](https://github.com/nuxt-layers/help) |
| Localisation | [repository](https://github.com/nuxt-layers/localisation) |

## Technical standards

| Entry | Status | Applies to | Verified reference |
|---|---|---|---|
| Nuxt layers | Normative | Layer packaging and composition | [Nuxt documentation](https://nuxt.com/docs/getting-started/layers) |
| Vue components | Informative | Component props, events and slots | [Vue guide](https://vuejs.org/guide/essentials/component-basics.html) |
| WCAG 2.2 | Normative | Accessibility, level AA | [W3C Recommendation](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS 5.0 | Normative | Security verification levels 2 and 3 | [OWASP ASVS](https://owasp.org/projects/asvs) |
| Data protection by design | Normative | UK GDPR | [ICO guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-by-design-and-by-default/) |
| BCP 47 | Normative | Language tags | [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646) |
| ECMA-402 | Informative | Locale formatting and plurals | [Specification](https://tc39.es/ecma402/) |
