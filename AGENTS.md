# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/user` is a presentation layer for Nuxt 4: the group administration workspace over IAM-owned information and operations. British spelling everywhere, including code and declarations.

- **Owns:** transient view state, interaction validation, accessible feedback, safe navigation, interpretation of source results, and its messages, help topics and presentation errors.
- **Never owns or implements:** a database, business API, endpoint, event, queue, permission, role, policy, approval, credential, profile data or copy of a directory. No bulk, delete-user, impersonation or provisioning function.
- **Canonical records:** the conceptual design (entry *User design* in `RESOURCES.md`) and `CONTRACT.md`. Where they disagree, raise it with the owner before relying on either.

### Implementation rules

- **Contract first.** A change to public behaviour, or to what is implemented, updates `CONTRACT.md` in the same pull request. Keep the *Implementation status and open reconciliation* section true.
- **Test specification first.** Before implementing, create the test specification the engineering standard requires under `docs/`, derived from the design and `CONTRACT.md`, and write contract and acceptance tests first wherever practicable.
- **Sources only.** Views reach providers only through the sources of `CONTRACT.md` §4. No direct `$fetch` or provider URL outside `adapters/`; no provider package dependency, private import or database access.
- **Imports.** `contracts/` imports only `zod` at run time (types from Vue and Clock are allowed); `adapters/` imports only `contracts/`.
- **Security.** Fail closed. Protected data is read in the browser only and never stored, server-rendered, logged or put in a title or URL. Clear state on sign-out, revocation and group change. No sample, in-memory or permissive fallback in production code.
- **Writes.** Never retry automatically; never report success the source did not confirm.
- **Presentation.** Shared UI primitives, Theme Manager semantic classes and message keys only. Never weaken an accessibility assertion.
- **Substitutes** live in test-only paths and are never exported from a production entry point.

### Development conventions

- `toolchain.json` records the profile from the Development Tools catalogue (ADR-0013). When a package manifest is added, adopt the catalogue through its update command instead of editing versions by hand.
- Do not add install scripts. Commit the lockfile.
- External links appear only in `RESOURCES.md` (ADR-0010).

### Verification

There is no package manifest, code or check yet. The first implementation change adds `package.json`, a `check` script, `examples/minimal-host` and the shared quality workflow, and records its commands here. Do not run them without authorisation.
