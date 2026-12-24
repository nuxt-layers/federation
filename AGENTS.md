# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/federation` exchanges source-approved public projections directly between independently operated installations: peer trust, release, subscription, synchronisation, withdrawal and their evidence. A framework-independent TypeScript core with an optional Nuxt binding and management workspace. British spelling everywhere, including code and declarations.

- **Owns:** the `federation` schema, the native protocol, its settings, events, errors, reports, help and messages.
- **Never owns or implements:** source business records, search indexes, accounts, permissions, policy, moderation or approval decisions, safety assessment, cryptographic algorithms, a central directory, shared accounts or transitive trust.
- **Canonical records:** the conceptual design (entry *Federation design* in `RESOURCES.md`) and `CONTRACT.md`. Where they disagree, raise it with the owner before relying on either.

### Implementation rules

- **Contract first.** A change to public behaviour, or to what is implemented, updates `CONTRACT.md` and the declarations in the same pull request. Keep section 19 true.
- **Published facets.** The bindings in `CONTRACT.md` section 8 are relied on by other artefacts. Change them only additively.
- **Test specification first.** Before implementing, create the test specification the engineering standard requires under `docs/`, tracing to `CONTRACT.md` section 17 and FED-01 to FED-20, and write contract and protocol vector tests first wherever practicable.
- **Ports only.** Providers are reached through the ports of `CONTRACT.md` section 11. No provider package import beyond the two libraries named there, no private import and no access to another owner's data.
- **Core independence.** The core and `./contracts` must not import Nuxt, Vue or Nitro.
- **Security.** Fail closed. Never fetch a caller-supplied or unvetted address, follow a redirect, log a signature, key or payload, or treat a transport success as an acknowledgement. No permissive, in-memory or sample fallback in production code.
- **Presentation.** Shared UI primitives, Theme Manager semantic classes and message keys only. Never weaken an accessibility assertion.
- **Substitutes** live under the `./testing` export and are refused by the production profile.

### Development conventions

- `toolchain.json` records the profile from the Development Tools catalogue (ADR-0013). When a package manifest is added, adopt the catalogue through its update command instead of editing versions by hand.
- Do not add install scripts. Commit the lockfile.
- External links appear only in `RESOURCES.md` (ADR-0010).

### Verification

There is no package manifest, code or check yet. The first implementation change adds `package.json`, a `check` script, a minimal example host and the shared quality workflow, and records its commands here. Do not run them without authorisation.
