# User

`@nuxt-layers/user` is a presentation layer for Nuxt 4 that gives authorised people one workspace to administer a group: find members, manage membership and invitations, review access and follow governed changes. It presents information owned by the IAM capabilities; it grants nothing and stores nothing.

> **Status: not implemented.** This repository holds the target contract (`1.0.0-target`) and declarations only. There is nothing to install or run yet.

## Planned capabilities

- One selected group at a time: overview, people, member detail, invitations and join requests, access, governance and optional activity.
- Group-wide filtering and, with Profile, search by permitted name.
- Source-qualified results: pending, refused and uncertain outcomes are never shown as done.
- Accessible, localised and embeddable views, with native help.

## Requirements and dependencies

- Nuxt 4, with the runtime recorded in `toolchain.json`.
- Required: Identity, Authentication, Authorisation, UI, Theme Manager, Error Normalisation and Clock.
- Required for named-directory mode: Profile.
- Optional: IAM Integration, Configuration, Audit, Reporting, Logging, Help and Localisation.
- No infrastructure of its own.

## Integration

A host extends the layer and makes one composition call that binds the providers. See [composition](CONTRACT.md#23-composition). Hosts and providers can be developed against [substitutes](CONTRACT.md#12-substitutes-for-consumers) until User exists.

## Documents

| Document | Content |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Public contract |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [SECURITY.md](SECURITY.md) | Reporting security issues |
| [RESOURCES.md](RESOURCES.md) | Design, architecture and technical references |
| `capability.json`, `infrastructure-requirements.json`, `toolchain.json` | Machine-readable declarations |

Licensed under the [MIT licence](LICENSE).
