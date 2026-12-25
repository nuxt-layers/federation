# Changelog

No release of Federation exists, and releases are suspended under ADR-0008. Entries describe the published contract, never available software.

## 2026-12-25

Site Hosting published its target contract. The `origins` port is bound to it, and `capability.json` requires Site Hosting compatibility 1.

## 2026-12-24

Cryptographic published `ed25519-transport-v1`; the contract names it as the transport signature profile and closes that reconciliation item.

Contract established (target `1.0.0-target`; nothing implemented):

- Completed `CONTRACT.md` as the artefact's public contract: composition, settings, records, management operations and HTTP API, source and consumer behaviour, native peer profile 1.0, ports, errors, events, security, presentation and acceptance.
- Added accepted-record identification (`AcceptedRecord`, `IdentifiedConsumerService`) as an additive extension of the source and consumer facet. The four earlier facets are unchanged.
- Typed the screening port against Content Security's published contract and stated the screened material; stated first contact, sender identification, manifest signing, key rotation and collection destinations; recorded the owner's acceptance of the design refinements.
- Added capability, infrastructure and toolchain declarations and repository documents.

Future work: implementation and verification, and the open reconciliation items in `CONTRACT.md` section 19.

Previously published on 2026-12-24, and retained: the UUID Generator dependency binding, the Comments Engine binding, the Content Security source screening cooperation and the source contribution and consumer projection facet.
