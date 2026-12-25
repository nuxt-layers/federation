# Federation public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/federation` |
| Capability | `Federation`, contract version `1` |
| Contract | **`1.0.0-target`**: the specification Federation is built from |
| Native peer profile | `nuxt-federation`, major `1`, minor `0` |
| Implementation | **None.** No export, route, schema or screen described here exists yet |
| Verification | None |
| Design authority | The Federation conceptual design (entry *Federation design* in [RESOURCES.md](RESOURCES.md)) |

Federation coordinates authorised exchange of source-approved public projections directly between independently operated installations: peer trust, collection release, subscriptions, synchronisation, withdrawal and the evidence for each. It owns no source business record, account, credential, permission or policy, provides no central directory, and grants no transitive trust.

The words **must**, **must not** and **may** are binding. "Source" means the artefact that owns a released item. "Consumer" means the artefact that receives accepted projections. A **Node** is one participating installation scope; a **Hub** is a Node that receives and lets others discover.

This contract is the specification of public behaviour. The design governs ownership and intent; where the two disagree, raise it with the owner before relying on either.

## Contents

1. [Responsibilities](#1-responsibilities)
2. [Installation and composition](#2-installation-and-composition)
3. [Configuration](#3-configuration)
4. [Common types and validation](#4-common-types-and-validation)
5. [Records and state transitions](#5-records-and-state-transitions)
6. [Management operations and HTTP API](#6-management-operations-and-http-api)
7. [Source, consumer and task interfaces](#7-source-consumer-and-task-interfaces)
8. [Published binding facets](#8-published-binding-facets)
9. [Native peer profile](#9-native-peer-profile)
10. [Behaviour](#10-behaviour)
11. [Dependencies and ports](#11-dependencies-and-ports)
12. [Errors and diagnostics](#12-errors-and-diagnostics)
13. [Events, evidence, health, reports and portability](#13-events-evidence-health-reports-and-portability)
14. [Security, privacy and isolation](#14-security-privacy-and-isolation)
15. [Presentation, help and internationalisation](#15-presentation-help-and-internationalisation)
16. [Substitutes and consumer obligations](#16-substitutes-and-consumer-obligations)
17. [Verification and acceptance](#17-verification-and-acceptance)
18. [Compatibility and versioning](#18-compatibility-and-versioning)
19. [Implementation status and open reconciliation](#19-implementation-status-and-open-reconciliation)

## 1. Responsibilities

**Federation owns** local Node participation, peer relationships, peer public-key bindings, collection release declarations, subscriptions, the release journal, received projections, cursors and snapshots, delivery and acknowledgement evidence, withdrawal barriers, local application of review decisions, the native protocol, and its settings, events, errors, reports, help and messages.

**Federation does not own**, and must not reproduce:

| Responsibility | Owner |
|---|---|
| Source records, current release, price, availability, qualification, comments and transactions | The publishing source artefact |
| Search indexes, ranking and query | Search |
| Accounts, sessions, standing, permissions and grants | IAM capabilities |
| Procedures and approvals | Workflow and the responsible domain owner |
| Moderation cases, sanctions and appeals | Moderation |
| Safety assessment | Content Security |
| Legal and privacy determinations | Legal Compliance and Privacy |
| Key custody and cryptographic algorithms | Cryptographic and the custodian it binds |
| Accountable evidence, diagnostics, telemetry, reports | Audit, Logging, Observability, Reporting |
| TLS, ingress, egress and database provisioning | Infrastructure |

Out of scope for version 1: exchange of restricted or private data, global replication, relaying a third party's records, a central or global directory, shared accounts, ActivityPub, ActivityStreams or WebSub compatibility, remote media fetching, and proxying of searches or transactions.

## 2. Installation and composition

Federation is a framework-independent TypeScript package. The headless core is mandatory and must install and run without Nuxt, Vue or Nitro. The Nuxt binding and management workspace are optional.

| Export | Provides | Runtime imports allowed |
|---|---|---|
| `.` | `createFederation` and the server runtime | Node.js, this package, required libraries |
| `./contracts` | Types and `zod` schemas of every public value | `zod` |
| `./nuxt` | Nuxt module that mounts the HTTP surfaces | Nuxt (optional peer dependency) |
| `./presentation` | Nuxt layer with the management workspace | Nuxt, Vue, UI, Theme Manager (optional peer dependencies) |
| `./i18n` | Message catalogues | none |
| `./help` | Help resources | none |
| `./testing` | Contract substitutes and protocol vectors | never loaded in production |

Every other path is private. The `./contracts` schemas are the runtime form of the types in this document; both must accept and refuse the same values.

```ts
export function createFederation(options: FederationOptions): FederationRuntime

export interface FederationOptions {
  installationId: string
  ports: FederationPorts            // section 11
  database: SqlProvider             // section 11
  sources?: readonly SourceRegistrationRequest[]
  profile?: 'production' | 'isolated-test'   // default 'production'
}

export interface FederationRuntime {
  management: FederationService                     // section 6
  source: FederationExchangeV1.SourceService        // section 8
  consumer: FederationExchangeV1.IdentifiedConsumerService // section 7
  comments: CommentFederationBinding                // section 8
  inspection: SourceInspectionPort                  // sections 7 and 8
  peer: PeerProtocol                                // section 9
  tasks: FederationTasks                            // section 7
  events: FederationEventReader                     // section 13
  reports: FederationReportSource                   // section 13
  health(c: CallerContext): Promise<QueryResult<Health>>
  handle(request: Request, transport: TransportFacts): Promise<Response>
  migrate(): Promise<{ schemaVersion: number }>
  start(): Promise<{ status: Readiness }>
  stop(options?: { deadlineMs?: number }): Promise<void>   // default 30000
}

export type TransportFacts = { remoteAddress: string; tls: boolean; externalOrigin: string }
export type Readiness = 'disabled' | 'ready' | 'degraded' | 'not-ready'
```

`handle` serves `/api/federation/v1/*` (management) and `/federation/v1/*` (native peers) using Web `Request` and `Response`, and returns `404` for every other path. `TransportFacts` comes from the trusted ingress binding, never from forwarded headers supplied by a caller. Importing the package has no side effect: nothing connects, schedules or listens until `start`.

A Nuxt host composes in one operation, within the host composition budget of ADR-0012:

```ts
// server/plugins/federation.ts
import { createFederation } from '@nuxt-layers/federation'
import { bindFederation } from '@nuxt-layers/federation/nuxt'
export default defineNitroPlugin(app => bindFederation(app, createFederation(hostBindings(app))))
```

`hostBindings` stands for the host's own function returning `FederationOptions`. The workspace is added with `extends: ['@nuxt-layers/federation/presentation']`.

**Modes.** `roles` selects `publish`, `receive`, both or neither. A Node with neither role only holds configuration and discovers through Search; it discloses and receives nothing. Publishing needs no Search and no workspace. Receiving user-facing projections additionally requires Content Security (section 11).

## 3. Configuration

Federation declares these settings to Configuration under the `federation` namespace; `./contracts` exports the definitions as `federationSettingDefinitions` for the host to register. Configuration keys use kebab case; the design's names map one to one. Installation values are ceilings and allow lists; tenant and group values may only narrow them. A widening change requires `federation.settings.manage`, recent assurance (section 14) and any applicable procedure; a restrictive change takes effect before it is acknowledged. An unknown or invalid required setting stops the affected admission and keeps suppression. Nothing is enabled by default.

| Key (`federation.` +) | Type and default | Limits | Effect |
|---|---|---|---|
| `enabled` | boolean `false` | installation; tenant opt-in is explicit | Enabling requires readiness |
| `roles` | set of `publish`, `receive`; empty | | Permitted modes |
| `origin` | HTTPS origin; none | exact origin, no path | Required when enabled; reverified on change |
| `signing-key-handle` | opaque secret reference; none | never readable | Required when enabled |
| `allowed-peer-origins` | set; empty | installation ceiling | Explicit allow list |
| `allowed-types` | set of type identifiers; empty | installation ceiling | Explicit allow list |
| `allowed-purposes` | set; empty | scope restriction | Requalify on change |
| `max-freshness-seconds` | `3600` | 60–86400 | Reduction expires at once |
| `journal-days` | `30` | 7–90 | Release journal retention |
| `tombstone-days` | `90` | 31–365 and at least journal days plus freshness plus retry age, rounded up | Tombstone retention |
| `metadata-days` | `90` | 7–365 | Closed relationship metadata |
| `quarantine-days` | `7` | 1–7 | Case-qualified raw evidence only |
| `reconciliation-seconds` | `300` | 30–900 and at most half the freshness | Reconciliation interval |
| `retry-max-age-hours` | `24` | 1–72 | Delivery expiry |
| `retry-attempts` | `12` | 1–20 | Delivery attempts |
| `request-timeout-seconds` | `10` | 2–30 | Outbound request |
| `page-size` | `100` | 1–100 | Largest page accepted or requested |
| `peer-concurrency` | `2` | 1–4 | Per peer |
| `scope-concurrency` | `8` | 1–16, at least peer | Per scope |
| `installation-concurrency` | `32` | 1–64, at least scope | Installation |
| `peer-requests-per-minute` | `60` | 1–120 | Per authenticated peer |
| `ingress-requests-per-minute` | `600` | 60–1200; unauthenticated origin or address 10 | Back-pressure |
| `max-active-peers` | `100` | at most 1000 | Admission |
| `max-subscriptions` | `1000` | at most 10000 | Admission |
| `max-pending-work` | `100000` | at most 1000000; 10% reserved for withdrawals and security | Admission |
| `require-review` | boolean `true` | | Independent peer approval is always required, whatever this value |
| `required-proof-types` | set; empty | | Missing required proof denies |

**Precedence.** Installation ceiling, then tenant, then group narrowing, then role and per-peer or per-collection restriction; the most restrictive applies. There is no environment-variable or build-time override. Secrets (database connections, signing keys) reach Federation only as opaque references or host-supplied bindings; no secret appears in settings, client code, logs or exports.

## 4. Common types and validation

The `FederationExchangeV1` types in section 8 are the shared value types of this contract. Management, peer and port types add:

```ts
export type Uuid = string        // RFC 9562, canonical lowercase
export type Instant = string     // RFC 3339 UTC with "Z"
export type Sequence = string    // decimal unsigned 64-bit, no leading zeros
export type HttpsUri = string    // at most 2048 characters, no user information or fragment
export type Digest = `sha-256:${string}`   // 64 lowercase hexadecimal characters
export type Direction = 'publish' | 'receive'

export type CallerContext = {
  scope: FederationExchangeV1.Scope
  caller: unknown                // the value returned by the IAM port; opaque to callers
  correlationId: Uuid
  deadline?: Instant
}

export type Result<T> =
  | { status: 'completed'; value: T; revision?: number; asOf: Instant; correlationId: Uuid }
  | { status: 'accepted'; operationId: Uuid; asOf: Instant; correlationId: Uuid }
  | { status: 'rejected'; error: FederationError; asOf: Instant; correlationId: Uuid }
  | { status: 'unknown'; operationId?: Uuid; error: FederationError; asOf: Instant; correlationId: Uuid }

export type QueryResult<T> =
  | { status: 'completed'; value: T; asOf: Instant; coverage: Coverage; correlationId: Uuid }
  | { status: 'rejected'; error: FederationError; asOf: Instant; correlationId: Uuid }
export type Coverage = 'complete' | 'partial' | 'unknown'

export type Page<T> = { items: readonly T[]; nextCursor?: string }

export type Filter = {
  state?: readonly string[]; typeId?: string; peerId?: Uuid; collectionId?: Uuid
  from?: Instant; to?: Instant; text?: string        // prefix of permitted labels, at most 128
  sort?: 'updatedAt' | 'createdAt'; order?: 'asc' | 'desc'    // default updatedAt desc
  pageSize?: number             // 1 to the page-size setting, default 25
  cursor?: string
}

export type Mutation = { idempotencyKey: Uuid }
export type Revised = Mutation & { expectedRevision: number }
export type Reasoned = { reason: string }           // 1 to 500 characters
export type ProcedureProof = { procedureRef?: FederationExchangeV1.Ref; evidence: readonly FederationExchangeV1.Ref[] }
```

`accepted` means durable local work exists, never that a remote action succeeded. `unknown` means commitment cannot be established: query the operation or repeat with the same key; never issue a new key.

**Validation.** Every input is a closed object: unknown, duplicate or wrongly typed members are refused. Identifiers are at most 128 characters, reasons 500, URIs 2048. Bulk operations take 1 to 100 identifiers and return one result for each. Language tags are BCP 47. A caller cannot assert its own tenant, scope, permission, time, evidence or authority. A cursor is opaque, bound to its filter, scope, authority and revision, lives at most 15 minutes and fails with `federation.cursor-expired` when stale.

## 5. Records and state transitions

Federation owns the logical schema `federation`. Every owned record has `id`, `installationId`, `scope` (with `tenantId` and `owningGroupId` for a tenant scope, shown publicly as `tenantId` and `groupId`), `revision`, `createdAt`, `updatedAt`, `createdBy`, `updatedBy` and, where authority is involved, `policyRevision`. Consumers never read the tables.

```ts
type Owned = { id: Uuid; scope: FederationExchangeV1.Scope; revision: number; createdAt: Instant; updatedAt: Instant }

export type PeerState = 'requested'|'verifying'|'awaiting-approval'|'active'|'paused'|'suspended'|'revoked'
export type Peer = Owned & { nodeId: Uuid; origin: HttpsUri; directions: Direction[]; typeIds: string[]
  purpose: string; epoch: Uuid; state: PeerState; protocol: { major: 1; minor: number }
  keyFingerprints: string[]; effectiveFrom?: Instant; expiresAt?: Instant
  reasonCode?: string; lastObservedAt?: Instant }

export type CollectionState = 'draft'|'approved'|'active'|'paused'|'withdrawn'
export type Collection = Owned & { source: string; owner: string; generation: Uuid; typeId: string
  schemaId: string; schemaVersion: string; schemaDigest: Digest; fields: string[]
  destinations: Uuid[]; purpose: string; terms?: FederationExchangeV1.Ref
  state: CollectionState; highWater: Sequence; expiresAt?: Instant }

export type SubscriptionState = 'requested'|'awaiting-remote'|'awaiting-local'|'active'
  |'paused'|'suspended'|'closing'|'closed'
export type Subscription = Owned & { wireId: Uuid; peerId: Uuid; collectionUri: HttpsUri; generation: Uuid
  direction: Direction; purpose: string; terms?: FederationExchangeV1.Ref; state: SubscriptionState
  localApproval: ApprovalState; remoteApproval: ApprovalState
  expiresAt?: Instant; lastConfirmedAt?: Instant }
export type ApprovalState = 'pending'|'approved'|'refused'

export type DeliveryState = 'queued'|'attempting'|'acknowledged'|'refused'|'unknown'
  |'retry-wait'|'exhausted'|'cancelled'
export type ItemDisposition = 'accepted'|'duplicate'|'superseded'|'quarantined'|'refused'|'pending'
export type Delivery = Owned & { subscriptionId: Uuid; sequence?: Sequence; digest: Digest
  state: DeliveryState; attempts: number; nextAttemptAt?: Instant; lastAttemptAt?: Instant
  disposition?: ItemDisposition; downstream?: DownstreamState; observedAt?: Instant; reasonCode?: string }
export type DownstreamState = 'pending'|'applied'|'suppressed'|'failed'|'unknown'
```

| Record | Permitted transitions |
|---|---|
| Peer | `requested` → `verifying` → `awaiting-approval` → `active`; `active` ↔ `paused`; any non-terminal → `suspended` → `verifying` (resume requires re-verification and approval); any → `revoked` (terminal) |
| Collection | `draft` → `approved` → `active` ↔ `paused`; any → `withdrawn` (terminal for that generation); amendment returns `approved` to `draft` and `active` to `paused` |
| Subscription | `requested` → `awaiting-remote` or `awaiting-local` → `active`; `active` ↔ `paused`; any open → `suspended`; cancel, expiry, refusal or peer revocation → `closing` → `closed` |
| Delivery | `queued` → `attempting` → `acknowledged`, `refused`, `unknown` or `retry-wait`; age or attempts exceeded → `exhausted`; cancellation → `cancelled`, except a possibly transmitted attempt stays `unknown` until reconciled |

Any other transition fails with `federation.conflict`. Restrictive transitions (pause, suspend, revoke, withdraw) are permitted while dependencies are degraded; transitions that widen disclosure are not. A tuple of peer, collection, generation and direction has at most one open subscription. A collection's `destinations` lists the peers that may see its advertisement and subscribe; an empty list means none.

## 6. Management operations and HTTP API

`FederationService` is the only management interface; the HTTP API and the workspace use it, with the same authorisation.

```ts
export interface FederationService {
  getOverview(c: CallerContext, x: Filter): Promise<QueryResult<Overview>>
  listPeers(c: CallerContext, x: Filter): Promise<QueryResult<Page<Peer>>>
  getPeer(c: CallerContext, x: { id: Uuid }): Promise<QueryResult<Peer>>
  discoverPeer(c: CallerContext, x: Mutation & { origin: HttpsUri; expectedFingerprint?: string }): Promise<Result<Discovery>>
  requestPeer(c: CallerContext, x: Mutation & { discoveryId: Uuid; directions: Direction[]; typeIds: string[]; purpose: string; expiresAt?: Instant }): Promise<Result<Peer>>
  verifyPeer(c: CallerContext, x: Revised & { id: Uuid; evidence: FederationExchangeV1.Ref }): Promise<Result<Peer>>
  decidePeer(c: CallerContext, x: Revised & Reasoned & ProcedureProof & { id: Uuid; decision: 'approve'|'refuse' }): Promise<Result<Peer>>
  changePeerState(c: CallerContext, x: Revised & Reasoned & { id: Uuid; action: 'pause'|'resume'|'suspend'|'revoke'; proof?: ProcedureProof }): Promise<Result<Peer>>

  listCollections(c: CallerContext, x: Filter): Promise<QueryResult<Page<Collection>>>
  getCollection(c: CallerContext, x: { id: Uuid }): Promise<QueryResult<Collection>>
  declareCollection(c: CallerContext, x: Mutation & CollectionInput): Promise<Result<Collection>>
  previewCollection(c: CallerContext, x: { id: Uuid; limit?: number }): Promise<QueryResult<Preview>>
  amendCollection(c: CallerContext, x: Revised & { id: Uuid } & Partial<CollectionInput>): Promise<Result<Collection>>
  decideCollection(c: CallerContext, x: Revised & Reasoned & ProcedureProof & { id: Uuid; decision: 'approve'|'refuse' }): Promise<Result<Collection>>
  changeCollectionState(c: CallerContext, x: Revised & Reasoned & { id: Uuid; action: 'activate'|'pause'|'resume'|'withdraw'; proof?: ProcedureProof }): Promise<Result<Collection>>

  listSubscriptions(c: CallerContext, x: Filter): Promise<QueryResult<Page<Subscription>>>
  getSubscription(c: CallerContext, x: { id: Uuid }): Promise<QueryResult<Subscription>>
  listAdvertisements(c: CallerContext, x: Filter & { peerId: Uuid }): Promise<QueryResult<Page<Advertisement>>>
  refreshAdvertisements(c: CallerContext, x: Mutation & { peerId: Uuid }): Promise<Result<{ peerId: Uuid }>>
  requestSubscription(c: CallerContext, x: Mutation & { peerId: Uuid; collectionUri: HttpsUri; generation: Uuid; purpose: string; terms?: FederationExchangeV1.Ref; expiresAt?: Instant }): Promise<Result<Subscription>>
  decideSubscription(c: CallerContext, x: Revised & Reasoned & ProcedureProof & { id: Uuid; decision: 'approve'|'refuse' }): Promise<Result<Subscription>>
  changeSubscriptionState(c: CallerContext, x: Revised & Reasoned & { id: Uuid; action: 'pause'|'resume'|'cancel' }): Promise<Result<Subscription>>

  listDeliveries(c: CallerContext, x: Filter): Promise<QueryResult<Page<Delivery>>>
  getDelivery(c: CallerContext, x: { id: Uuid }): Promise<QueryResult<Delivery>>
  listCheckpoints(c: CallerContext, x: Filter): Promise<QueryResult<Page<CheckpointView>>>
  reconcile(c: CallerContext, x: Mutation & Reasoned & { subscriptionId: Uuid; mode: 'delta'|'snapshot' }): Promise<Result<{ subscriptionId: Uuid }>>
  retryDeliveries(c: CallerContext, x: Mutation & Reasoned & { ids: Uuid[] }): Promise<Result<ItemResults>>
  cancelDeliveries(c: CallerContext, x: Mutation & Reasoned & { ids: Uuid[] }): Promise<Result<ItemResults>>

  listWithdrawals(c: CallerContext, x: Filter): Promise<QueryResult<Page<Withdrawal>>>
  getWithdrawal(c: CallerContext, x: { id: Uuid }): Promise<QueryResult<Withdrawal>>
  requestWithdrawal(c: CallerContext, x: Mutation & Reasoned & { collectionId: Uuid; item?: string; sourceRevision: string; evidence: FederationExchangeV1.Ref }): Promise<Result<Withdrawal>>

  listQuarantine(c: CallerContext, x: Filter): Promise<QueryResult<Page<Disposition>>>
  getDisposition(c: CallerContext, x: { id: Uuid }): Promise<QueryResult<Disposition>>
  referCase(c: CallerContext, x: Revised & Reasoned & { id: Uuid }): Promise<Result<Disposition>>
  applyCaseDecision(c: CallerContext, x: Revised & Reasoned & { id: Uuid; decision: FederationExchangeV1.Ref }): Promise<Result<Disposition>>

  getSettings(c: CallerContext, x: {}): Promise<QueryResult<SettingsView>>
  updateSettings(c: CallerContext, x: Mutation & { expectedRevision: string; values: Record<string, unknown>; proof?: ProcedureProof }): Promise<Result<SettingsView>>
  getKeyStatus(c: CallerContext, x: {}): Promise<QueryResult<KeyStatus[]>>
  requestKeyRotation(c: CallerContext, x: Mutation & Reasoned & { keyHandle: string; evidence: FederationExchangeV1.Ref }): Promise<Result<KeyStatus[]>>

  getOperation(c: CallerContext, x: { id: Uuid }): Promise<QueryResult<Operation>>
  getHealth(c: CallerContext, x: {}): Promise<QueryResult<Health>>
  getReport(c: CallerContext, x: ReportQuery): Promise<QueryResult<Report>>
  exportState(c: CallerContext, x: Mutation & { fields: string[]; format: 'json'|'csv' }): Promise<Result<Export>>
  getExport(c: CallerContext, x: { id: Uuid }): Promise<QueryResult<Export>>
  importParticipation(c: CallerContext, x: Mutation & { document: unknown; dryRun: boolean }): Promise<Result<ItemResults>>
}

export type CollectionInput = { source: string; schema: CollectionSchema; fields: string[]
  destinations: Uuid[]; purpose: string; terms?: FederationExchangeV1.Ref; expiresAt?: Instant }
export type CollectionSchema = { schemaId: string; schemaVersion: string
  document: Record<string, unknown> }   // self-contained JSON Schema 2020-12
export type Discovery = { id: Uuid; origin: HttpsUri; nodeId: Uuid; fingerprints: string[]
  roles: Direction[]; minor: number; expiresAt: Instant; verification: 'matched'|'unverified'|'failed' }
export type Preview = { items: readonly Readonly<Record<string, unknown>>[]; excludedFields: string[] }
export type Advertisement = { collectionUri: HttpsUri; generation: Uuid; typeId: string
  schema: CollectionSchema & { digest: Digest }; purpose: string; terms?: FederationExchangeV1.Ref
  expiresAt: Instant }
export type CheckpointView = { subscriptionId: Uuid; sequence: Sequence; highWater?: Sequence
  state: 'idle'|'staging'|'reconciling'|'failed'; lastConfirmedAt?: Instant; fresh: boolean }
export type Withdrawal = Owned & { collectionUri: HttpsUri; generation: Uuid; item?: string
  highestSequence: Sequence; reasonCode: string
  destinations: { peerId: Uuid; local: 'pending'|'suppressed'; received: 'pending'|'confirmed'|'unknown'
    downstream: DownstreamState; observedAt?: Instant }[] }
export type Disposition = Owned & { target: FederationExchangeV1.Ref; reasonCode: string
  state: 'referred'|'reviewing'|'decided'|'closed'; effect: 'quarantined'|'refused'|'released'
  caseRef?: FederationExchangeV1.Ref; effectiveUntil?: Instant }
export type ItemResults = { results: { id: string; status: 'accepted'|'completed'|'rejected'|'unknown'; code?: string }[] }
export type SettingsView = { revision: string; values: { key: string; effective: unknown; inherited?: unknown; editable: boolean }[] }
export type KeyStatus = { keyId: HttpsUri; algorithm: 'ed25519'; fingerprint: string
  notBefore: Instant; notAfter: Instant; state: 'pending'|'active'|'retired'|'revoked' }
export type Operation = { id: Uuid; kind: string; state: 'queued'|'running'|'completed'|'failed'|'cancelled'|'unknown'
  result?: FederationExchangeV1.Ref; errorCode?: string; updatedAt: Instant }
export type Health = { readiness: Readiness; roles: Direction[]; checks: { dependency: string; state: 'ok'|'failing'|'absent'|'unknown'; observedAt: Instant }[]
  oldestPendingSeconds: number; queueDepth: number; expiryBacklog: number }
export type Overview = { health: Health; counts: Record<string, number>; pendingWithdrawals: number
  lastReconciledAt?: Instant; warnings: { code: string; count: number }[] }
export type ReportQuery = Filter & { measure: string; dimensions: string[] }
export type Report = { rows: { dimensions: Record<string, string>; value: number | null; denominator?: number; unknown?: number }[] }
export type Export = { id: Uuid; state: 'preparing'|'ready'|'expired'|'failed'; format: 'json'|'csv'
  rows?: number; expiresAt: Instant; content?: string }
```

### HTTP mapping

Base `/api/federation/v1`; permissions carry the prefix `federation.`. `GET` is safe: it never fetches from a peer or changes state. Query members come from the query string (repeat a name for a list); `POST` and `PATCH` take the operation input as a JSON body, with a path identifier taking the place of `id`.

| Operation | Method and path | Permission |
|---|---|---|
| `getOverview` | `GET /overview` | `read` |
| `listPeers`, `getPeer` | `GET /peers`, `GET /peers/{id}` | `peers.read` |
| `discoverPeer`, `requestPeer`, `verifyPeer` | `POST /discoveries`, `POST /peers`, `POST /peers/{id}/verify` | `peers.manage` |
| `decidePeer` | `POST /peers/{id}/decision` | `peers.approve` |
| `changePeerState` | `POST /peers/{id}/state` | `peers.manage`; resume and revoke also `peers.approve` |
| `listCollections`, `getCollection` | `GET /collections`, `GET /collections/{id}` | `collections.read` |
| `declareCollection`, `previewCollection`, `amendCollection` | `POST /collections`, `GET /collections/{id}/preview`, `PATCH /collections/{id}` | `collections.manage` |
| `decideCollection` | `POST /collections/{id}/decision` | `collections.approve` |
| `changeCollectionState` | `POST /collections/{id}/state` | `collections.manage`; activate and resume also `collections.approve` |
| `listSubscriptions`, `getSubscription`, `listAdvertisements` | `GET /subscriptions`, `GET /subscriptions/{id}`, `GET /peers/{peerId}/advertisements` | `subscriptions.read` |
| `refreshAdvertisements`, `requestSubscription` | `POST /peers/{peerId}/advertisements/refresh`, `POST /subscriptions` | `subscriptions.manage` |
| `decideSubscription` | `POST /subscriptions/{id}/decision` | `subscriptions.approve` |
| `changeSubscriptionState` | `POST /subscriptions/{id}/state` | `subscriptions.manage`; resume also `subscriptions.approve` |
| `listDeliveries`, `getDelivery`, `listCheckpoints` | `GET /deliveries`, `GET /deliveries/{id}`, `GET /checkpoints` | `sync.read` |
| `reconcile`, `retryDeliveries`, `cancelDeliveries` | `POST /subscriptions/{subscriptionId}/reconcile`, `POST /deliveries/retry`, `POST /deliveries/cancel` | `sync.manage` |
| `listWithdrawals`, `getWithdrawal` | `GET /withdrawals`, `GET /withdrawals/{id}` | `withdrawal.read` |
| `requestWithdrawal` | `POST /collections/{collectionId}/withdrawals` | `withdrawal.manage` |
| `listQuarantine`, `getDisposition` | `GET /quarantine`, `GET /quarantine/{id}` | `governance.read` |
| `referCase`, `applyCaseDecision` | `POST /quarantine/{id}/review`, `POST /quarantine/{id}/decision` | `governance.manage` |
| `getSettings`, `updateSettings` | `GET /settings`, `PATCH /settings` | `settings.read`, `settings.manage` |
| `getKeyStatus`, `requestKeyRotation` | `GET /keys`, `POST /keys/rotate` | `keys.manage` |
| `getOperation` | `GET /operations/{id}` | `read` and authority for the original resource |
| `getHealth` | `GET /health` | `health.read` |
| `getReport` | `GET /reports` | `reports.read` |
| `exportState`, `getExport`, `importParticipation` | `POST /exports`, `GET /exports/{id}`, `POST /imports` | `portability.manage` |

Responses carry the `Result` or `QueryResult` as JSON. Status: `200` completed (`201` when a record was created), `202` accepted or unknown after possible commitment, `400` invalid, `401` unauthenticated, `403` denied (`404` when a refusal would reveal existence), `404` absent, `409` conflict, `410` expired cursor, `413` too large, `422` incompatible or unqualified, `429` limited with `Retry-After`, `503` required dependency unavailable, `504` remote timeout with unknown outcome. Failures use `application/problem+json` (RFC 9457) with `status`, `title`, `code`, `messageKey`, `outcome`, `correlationId` and optional `retryAfterSeconds`; the body, not the status, states certainty. State-changing requests require `Content-Type: application/json`, a same-origin `Origin` for browser sessions and the host's session protections. Responses carry `Cache-Control: no-store`.

## 7. Source, consumer and task interfaces

These are trusted server bindings with no public HTTP route. They run the same rules as section 6. In these interfaces a `rejected` result's `code` is a `federation.` error code from section 12. The `SourceService`, `SourceContribution` and `ConsumerService` declarations are in section 8 and are unchanged; this section completes their behaviour.

### Sources

```ts
export type SourceRegistrationRequest = { context: FederationExchangeV1.Context
  descriptor: FederationExchangeV1.CollectionDescriptor
  contribution: FederationExchangeV1.SourceContribution; operationKey: Uuid }
```

- `registerSource` binds a source and assigns its generation. It releases nothing: an operator then declares the collection with `declareCollection`, naming `source` as `descriptor.collection`, and supplies a schema whose digest equals `descriptor.schemaDigest` and fields that are a subset of `descriptor.fields`.
- `schemaDigest` is the `Digest` of the RFC 8785 canonical form of the schema document. The document describes an object with `additionalProperties: false`, at most 64 properties, no remote `$ref` and no executable or format-driven fetching.
- Registration is held in memory per process and must be repeated after a restart; repeating it with the same descriptor returns the same generation. A changed `schemaDigest` or field set creates a new generation in `draft`, and the previous generation is withdrawn.
- `publishSourceChange` is refused with `federation.disclosure-denied` when the collection is `draft` or `withdrawn`. While `paused`, changes are journalled and not disclosed. A `withdraw` change is accepted in every state except `draft`. `projection.fields` outside the approved fields or schema are refused, never trimmed.
- `unregisterSource` withdraws the collection before removing the binding. A source that is not registered makes its collections unreadable to peers.

### Consumers

`readAcceptedProjections` returns records that also identify their origin and rights, so that a consumer can call `checkEligibility` and apply expiry without any private knowledge. This extends the published facet without changing it:

```ts
export namespace FederationExchangeV1 {
  export type AcceptedRecord = Accepted & { originNode: Id; peer: Id; rightsEvidence: Ref; expiresAt: Instant }
  export interface IdentifiedConsumerService extends ConsumerService {
    readAcceptedProjections(c: Context, x: { subscription: Id; cursor?: Token; limit: number }):
      Promise<Result<{ items: readonly AcceptedRecord[]; cursor?: Token; coverage: 'complete'|'partial'|'unknown' }>>
  }
}
```

`checkEligibility` answers for the current moment. It returns `deny` for a withdrawn, expired, suppressed, quarantined or unsubscribed item, and `unknown` when a mandatory fact cannot be established. `validUntil` is never later than the record's expiry. A consumer must check before disclosure, including counts, snippets and caches; index removal may lag, eligibility may not.

A Search composition maps an `AcceptedRecord` to Search's federated envelope as origin = `originNode`, peer = `peer`, rights evidence = `rightsEvidence`, expiry = `expiresAt`, revision = the record's `sourceRevision`, watermark = `sequence`.

**Public replies.** Profile version 1 has no reply operation. A reply reaches its origin only as an ordinary accepted projection over a subscription the origin holds to the replying Node's collection, and takes effect only through the source's admission operation (for comments, `CommentSourceAdmission.exchangeFederated`, supplied as a port). Federation never creates a domain record itself.

### Screening received content

A received item intended for users is held `quarantined` until screened. The assessed material is the RFC 8785 form of its `language`, `canonicalUri` and `fields`, with the item's `sourceRevision` as revision and the SHA-256 of those bytes as digest; `inspection.open` returns exactly those bytes under a current grant. Federation requests an assessment, then releases the item only while `getEligibility` reports current, complete and unindicated evidence for that revision and digest, and rechecks on `listInvalidations`. Anything else leaves the item quarantined. A publish-only Node needs none of this.

### Events consumed and tasks

```ts
export interface FederationTasks {
  consumeSourceEvent(c: CallerContext, x: { eventId: Uuid; version: 1; source: string; item?: string; sourceRevision: string; kind: 'changed'|'withdrawn'|'release-revoked' }): Promise<Result<{ eventId: Uuid }>>
  consumeControlEvent(c: CallerContext, x: { eventId: Uuid; version: 1; kind: 'authority'|'policy'|'key'|'rights'|'case'|'safety'; subject: FederationExchangeV1.Ref }): Promise<Result<{ eventId: Uuid }>>
  executeFederationTask(c: CallerContext, x: { task: TaskName; occurrenceId: string; fence: number }): Promise<Result<{ processed: number; remaining: number }>>
  applyRetentionInstruction(c: CallerContext, x: Mutation & { resource: FederationExchangeV1.Ref; instruction: 'suppress'|'dispose'|'hold'|'release-hold'; evidence: FederationExchangeV1.Ref }): Promise<Result<{ state: 'applied'|'pending'|'unknown' }>>
}
export type TaskName = 'reconcile'|'dispatch'|'expire'|'review-keys'|'retain'|'recover-leases'
```

Events are idempotent by `eventId`. Each task requires a purpose-bound workload identity.

| Task | Cadence | Work |
|---|---|---|
| `reconcile` | every `reconciliation-seconds` | Confirm active subscriptions |
| `dispatch` | every minute, and on commit | Due notices, deltas, withdrawals |
| `expire` | every minute; queries also enforce expiry | Suppress expired items |
| `review-keys` | hourly, and before each transfer | Keys and manifests |
| `retain` | daily | Retention and disposal |
| `recover-leases` | every minute | Abandoned work |

## 8. Published binding facets

The four facets below were published before this contract was completed. Their declarations and obligations are unchanged and remain binding; sections 1 to 7 and 9 onwards complete them. Unqualified type names in a facet's code belong to that facet: in particular, the Comments Engine binding's `Result`, `Id`, `Token` and `Scope` are its own, and its `Result` is not the `Result` of section 4.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Comments Engine publication-exchange, withdrawal and synchronisation binding (target version 1)

Compatibility 1, target server-only projection for Comments Engine. This is additive to existing public interfaces and is not implementation or acceptance evidence. It is a reusable owner-supplied binding of the named conceptual operations, not a new browser endpoint, host business adapter or reverse dependency. No private imports.
 
```ts
type Id = string
type Token = string
type Instant = string
type Scope = { installationId: Id; ownership: 'installation' } |
  { installationId: Id; ownership: 'group'; tenantId: Id; groupId: Id }
type Resolution<T> = {status:'qualified';value:T;validUntil:Instant} |
  {status:'absent'|'denied'|'unknown'}
```

UUIDs canonical RFC 9562; tokens non-empty and at most 256 UTF-8 bytes; times UTC ISO 8601. Closed version-1 objects; reject malformed, unknown fields and mismatched scope. Caller/workload, permissions, current standing and assurance come from verified server context bound at composition, never a supplied ID or token. A qualified response expires at the earliest source, policy, evidence or authority expiry. Absent/denied/unknown never grants permission; conceal inaccessible existence. Bounded requests and deadlines; unknown commitment requires lookup/reconciliation of the original operation, never new-key retry. Independent test doubles reproduce permission, scope, expiry, invalidation, failure and uncertain outcomes; no production substitute.

Derived from approved Federation service record §3 source registration, publishSourceChange, receivePublicReply, acknowledgements and reconciliation. Only public-source exchange with explicitly approved collection/source and destination. Federation owns peer trust, native protocol and remote delivery receipts; Comments Engine owns canonical comment, local authority, release, moderation, withdrawal and reply admission.

```ts
import type { RichTextNode } from '@nuxt-layers/rich-text'
type SafeBody={format:'plain';body:string}|{format:'inline';body:RichTextNode[]}
type Body={format:'plain';body:string;mentions?:Id[]}|{format:'inline';body:string;mentions?:Id[]}
type State='pending'|'visible'|'rejected'|'held'|'hidden'|'removed'|'withdrawn'|'erased'
type ResourceRef={scope:Scope;kind:'discussion'|'comment'|'revision'|'report'|'operation'|
 'disposition'|'export'|'work'|'target';id:Id;revision?:Token}
type SourceEventType='comment-created'|'revision-committed'|'candidate-rejected'|
 'visibility-changed'|'discussion-locked'|'discussion-unlocked'|'policy-changed'|
 'report-referred'|'enforcement-completed'|'enforcement-failed'|'comment-withdrawn'|
 'comment-erased'|'target-detached'|'disposition-changed'
type SourceEvent={id:Id;type:`comments-engine.${SourceEventType}`;subjectRef:ResourceRef;
 version:number;scope:Scope;occurredAt:Instant;effectiveAt:Instant;recordedAt:Instant;
 correlation:Token;schemaVersion:1;disclosure:'protected'|'public';state?:State}
type DeliveryReceipt={eventId:Id;destinationRef:Token;version:number;
 status:'pending'|'acknowledged'|'rejected'|'unknown';receiptRef?:Token}
type TargetKey={owner:Token;type:Token;id:string}
type Federated={originRef:Token;foreignId:Token;foreignVersion:Token;messageId:Token;
 target:TargetKey;action:'create'|'revise'|'withdraw';content?:Body;
 principalRef:Token;authorityRef:Token}
interface CommentFederationBinding {
 exchange(input:{event:SourceEvent;destinationRef:Token;content?:SafeBody}):Promise<Resolution<DeliveryReceipt>>
}
type Outcome = 'committed'|'pending'|'rejected'|'conflict'|'cancelled'|'unavailable'|'uncertain'
type WorkState = 'queued'|'running'|'retry'|'completed'|'failed'|'cancelled'|'unknown'
type DispositionState = 'pending'|'completed'|'exception'|'unknown'|'not-applicable'
type CommandReceipt = { operationId: Id; outcome: Outcome; resourceRef?: ResourceRef;
  version?: number; state?: State|WorkState; downstreamStatus?: DispositionState;
  revisionId?: Id; dispositionId?: Id }
type CodeSuffix = 'invalid-input'|'invalid-content'|'invalid-parent'|'limit-exceeded'|
  'unsupported'|'unauthenticated'|'forbidden'|'assurance-required'|'procedure-required'|
  'not-found'|'locked'|'stale-version'|'idempotency-conflict'|'invalid-transition'|
  'preservation-required'|'cursor-expired'|'throttled'|'capacity'|'dependency-unavailable'|
  'time-untrusted'|'policy-unavailable'|'assessment-unavailable'|'evidence-unavailable'|
  'storage-unavailable'|'outcome-unknown'|'internal'
type Failure = { code: `comments-engine.${CodeSuffix}`;
  messageKey: `comments-engine.error.${CodeSuffix}`; outcome: 'rejected'|'conflict'|
  'unavailable'|'uncertain'; operationId?: Id; retryAfterSeconds?: number;
  parameters?: { field?: Token; limit?: number } }
type Result<T> = { ok: true; value: T } | { ok: false; error: Failure }
interface CommentSourceAdmission {
 exchangeFederated(input:Federated & {idempotencyKey:Token}):Promise<Result<CommandReceipt>>
}
```

Admission returns the Comments Engine CommandReceipt through its Result wrapper as documented by the source's comment-enforcement/exchange operation; never interpret transport receipt as local admission. Register release/snapshot/current revision resolver from source; invoke publishSourceChange for allowed upsert or withdrawal using event.id as source change key, exact resource revision and authorised collection. Verify current source public eligibility, registered destination, expiry, immutable digest, scope, origin proof and version before material leaves; protected events never disclose text or private metadata; withdrawal carries only minimum tombstone reference even after source suppression. The optional content is exact authorised safe current projection (never pending, report, appreciation, private comment or revision history); absence for upsert is unknown, not invented content. Qualify pending for durable local handoff only; acknowledged only on confirmed qualified destination receipt for the exact event, revision and destination; rejected on definitive refusal; unknown on uncertain outcome or unavailable facts. Retry/reconcile by stable event/destination/version, no new-key duplicates. Apply native signed protocol and peer trust in Federation; do not expose raw peer network or credentials to Comments Engine. Receive verified origin public reply proposal or amendment/withdrawal through source admission only; source validates mapped principal, source public eligibility, moderation and exact foreign origin/version; unqualified foreign input denies. Unknown remote withdrawal never restores local visibility. Reconciliation uses current source release and checkpoint and separate per-destination receipts; version gaps require bounded refresh. No guarantee of global erasure or transitive replication.

## Content Security source screening cooperation (compatibility 1)

This additive target binding applies only where the source design mandates screening; no claim of operational availability or new source business API. The source composes Content Security's `@nuxt-layers/content-security/contracts` type-only declarations `SourceInspectionPort`, `Scope`, `Material`, `Grant`, `ContentSecurityService`, `ContentSecurityEvent` and `SourceNotice` (or structurally conforming projections); actual service is injected, not a private or reverse package import. The source registers its scoped grant contribution at composition. `open(c,{scope,material,grant,deadline})` verifies exact owner, revision, bytes, recipient/purpose, authority, applicability and expiry; returns only the authorised bounded immutable stream or failure. `release(c,grant)` revokes/disposes only actual temporary source access, returns confirmed receipt or unknown; no invented remote erasure. Direct ephemeral input cannot promise async reopen unless current qualified immutable custody exists. No normal admission or preview before applicable successful check. Source independently gates both stages using requestAssessment/getEligibility, requires satisfied, complete, current, no indicator and unexpired evidence for exact input; applies its own authorisation, business, moderation and procedure conditions before commitment. Reject changed revision or policy and all stale/unsupported/unknown mandatory checks. Subscribe only to authorised committed assessment/invalidation facts; deduplicate eventId, reconcile sequence gaps via listInvalidations and current query, emit authenticated scope-bound change/deletion/revocation notices and fence immediately. No runtime cycle or private table. Federation binds locally received immutable revision/digest and verified remote provenance, applies the local receiving policy and local mandatory checks; remote evidence never substitutes for them.

## Source contribution and consumer projection facet (compatibility 1, additive target)

Publishes the approved design's source registration, source change and accepted projection operations for any authorised publishing or consuming artefact. It is server-only, additive to the facets above and not an implementation or acceptance claim. It exposes no private collection, peer administration or native protocol operation.

~~~ts
export namespace FederationExchangeV1 {
 export type Id = string
 export type Token = string
 export type Instant = string
 export type Scope = {installationId:Id;ownership:'installation'} |
  {installationId:Id;ownership:'group';tenantId:Id;groupId:Id}
 export type Ref = {owner:Token;type:Token;id:Id;revision?:Token}
 export type Context = {scope:Scope;actor:Ref;authority:Ref;purpose:Token;correlationId:Id;deadline:Instant}
 export type Result<T> = {status:'qualified';value:T;validUntil:Instant} |
  {status:'absent'|'denied'|'unknown'}
 export type CommandResult<T> = {status:'committed';value:T;receipt:Ref} |
  {status:'rejected';code:Token} | {status:'pending'|'unknown';operation:Ref}

 export type Projection = {collection:Token;generation:Id;item:string;sourceRevision:Token;
  language:string;canonicalUri:string;fields:Readonly<Record<string,unknown>>;expiresAt:Instant;
  provenance:readonly Ref[]}
 export type Withdrawal = {collection:Token;generation:Id;item?:string;sourceRevision:Token;reason:Token}
 export type Accepted = {change:'upsert';projection:Projection;sequence:string} |
  {change:'withdraw';withdrawal:Withdrawal;sequence:string}

 export type CollectionDescriptor = {collection:Token;owner:Token;typeId:Token;schema:Ref;
  schemaDigest:string;fields:readonly Token[];purpose:Token;terms?:Ref}
 export interface SourceContribution {
  readReleasedProjection(c:Context,x:{collection:Token;item:string;audience:Token}):Promise<Result<Projection>>
  readSourceSnapshot(c:Context,x:{collection:Token;audience:Token;cursor?:Token;limit:number}):
    Promise<Result<{items:readonly Projection[];cursor?:Token;complete:boolean;position:Token}>>
 }
 export interface SourceService {
  registerSource(c:Context,x:{descriptor:CollectionDescriptor;contribution:SourceContribution;operationKey:Id}):
    Promise<CommandResult<{collection:Token;generation:Id}>>
  unregisterSource(c:Context,x:{collection:Token;operationKey:Id}):Promise<CommandResult<{collection:Token}>>
  publishSourceChange(c:Context,x:{collection:Token;sourceChangeId:Id;cause:Ref} &
    ({change:'upsert';projection:Projection}|{change:'withdraw';withdrawal:Withdrawal})):
    Promise<CommandResult<{sequence:string}>>
 }
 export interface ConsumerService {
  readAcceptedProjections(c:Context,x:{subscription:Id;cursor?:Token;limit:number}):
    Promise<Result<{items:readonly Accepted[];cursor?:Token;coverage:'complete'|'partial'|'unknown'}>>
  checkEligibility(c:Context,x:{originNode:Id;generation:Id;item:string;sourceRevision:Token}):
    Promise<Result<{decision:'allow'|'deny';policyRevision:Token}>>
  acknowledgeConsumerApplication(c:Context,x:{originNode:Id;generation:Id;item:string;sourceRevision:Token;
    outcome:'applied'|'suppressed'|'failed'|'unknown';observedAt:Instant;evidence?:Ref;operationKey:Id}):
    Promise<CommandResult<{receipt:Ref}>>
 }
}
~~~

Registration is an authorised source workload's operation under the `collections.manage` grant, supplied by composition; no client request can create a source. A declared schema is bounded, self-contained and source-owned. `publishSourceChange` requires a collection grant: the same `sourceChangeId` with different content is rejected, the sequence is Federation's, and a committed receipt means durable local acceptance, never remote processing. A source that cannot confirm current release does not publish. Consumers receive only accepted, currently eligible projections and withdrawal signals, apply eligibility before disclosure without a stale allow, suppress on `deny` or `unknown`, and acknowledge each application or suppression separately. Page size is 1–100.

## 9. Native peer profile

The native profile is how two installations interoperate. It does not depend on this package, on Nuxt or on any vendor: a third party that implements this section is a peer.

**Standards.** HTTP semantics (RFC 9110), TLS 1.2 or later (1.3 preferred), JSON (RFC 8259), JSON Schema 2020-12, HTTP Message Signatures (RFC 9421) with `ed25519` (RFC 8032), `Content-Digest` (RFC 9530, `sha-256`), JSON Canonicalisation (RFC 8785), JSON Web Key (RFC 7517, RFC 8037) and thumbprint (RFC 7638). Base path `/federation/v1` at the exact approved origin. No redirect is followed.

### Signing

| Item | Requirement |
|---|---|
| Request headers | `Federation-Request-Id` (UUID, stable across retries of one command), `Federation-Nonce` (base64url of 16 to 32 random bytes, new for every attempt), `Signature-Input`, `Signature`, and `Content-Digest` when there is a body |
| Request covered components | `"@method" "@target-uri" "@authority"`, then `"content-type" "content-digest"` when there is a body, then `"federation-request-id" "federation-nonce"` |
| Response covered components | `"@status"`, then `"content-type" "content-digest"` when there is a body, then `"federation-request-id" "federation-nonce" "@method";req "@target-uri";req` |
| Signature label and parameters | label `fed`; `created`, `expires`, `keyid`, `alg="ed25519"`, `tag="nuxt-federation-v1"` |
| Lifetime and skew | `expires - created` at most 300 seconds; at most 60 seconds of clock skew |
| Key identifier | `{origin}/federation/v1/keys/{thumbprint}`; an identifier only, never fetched |
| Fingerprint | base64url RFC 7638 SHA-256 thumbprint of the public key; for `x` = `11qYAYKxCrfVS_7TyWQHOg7hcvPapiMlrwIaaPcHURo` it is `kPrK_qmxVWaYVA9wwBF6Iuo3vVzz7TxHCTwXBygrS4k` |

**Identifying the parties.** The sender of a signed request is the holder of `keyid`, whose origin prefix names the peer; this identifies the sender of `GET` requests, which carry no body. The `{id}` in subscription routes is the shared wire `subscriptionId`.

**Manifest.** A manifest request is unsigned but carries `Federation-Request-Id` and `Federation-Nonce`. The response is signed with an active key listed in the manifest and covers both, as above.

**First contact.** A signed request from a key that is not yet bound cannot be admitted. If it is a challenge whose `keyid` origin is in `allowed-peer-origins`, the receiver records a rate-limited verification request; either way it answers `403 federation.untrusted-peer`. An operator then discovers that origin and verifies its fingerprint, after which the initiator's retry is admitted. A challenge response is signed with the responder's active key, and the request with the key named by `Challenge.keyId`, so each proves possession.

**Key rotation.** A new key appears as `pending` in a manifest signed by an already bound active key. The peer challenges it with purpose `key-rotation` and binds it only after that proof; the old and new keys overlap for 24 hours. A key that is not introduced this way needs discovery and verification again.

The receiver verifies the key binding it approved, the digest over the received bytes, the signature, the lifetime, the expected sender and recipient, and that the nonce is unused, recording it atomically. A response echoes the request identifier and nonce. Changed content under a used request identifier is refused. An unqualified clock refuses signing and admission. Transport signatures are short-lived authentication only, not durable evidence. If current cryptographic policy disallows the profile, the exchange is refused, never downgraded.

### Messages

All bodies are closed JSON objects. Every message except the manifest carries `version: 1`, `senderNodeId` and `recipientNodeId`.

```ts
export type Manifest = { profile: 'nuxt-federation'; major: 1; minor: number; minimumMinor: number
  nodeId: Uuid; origin: HttpsUri; roles: Direction[]; endpoint: HttpsUri; keySetRevision: number
  keys: { jwk: { kty: 'OKP'; crv: 'Ed25519'; x: string }; keyId: HttpsUri; algorithm: 'ed25519'
    fingerprint: string; notBefore: Instant; notAfter: Instant; state: 'pending'|'active'|'retired'|'revoked' }[]
  limits: { pageSize: number; envelopeBytes: number; pageBytes: number; requestsPerMinute: number }
  generatedAt: Instant; expiresAt: Instant }          // at most 24 hours later

type Addressed = { version: 1; senderNodeId: Uuid; recipientNodeId: Uuid }

export type Challenge = Addressed & { nonce: string /* 256-bit */; keyId: HttpsUri
  purpose: 'relationship'|'key-rotation'; issuedAt: Instant; expiresAt: Instant /* at most 300 s */ }
export type ChallengeProof = Addressed & { challenge: Challenge; answeredAt: Instant }
export type RelationshipCommand = Addressed & { epoch: Uuid; action: 'request'|'approve'|'refuse'|'pause'|'resume'|'revoke'
  directions: Direction[]; typeIds: string[]; purpose: string; expiresAt?: Instant }
export type PeerReceipt = Addressed & { epoch: Uuid; state: 'pending'|'approved'|'refused'|'paused'|'revoked'; observedAt: Instant; reasonCode?: string }
export type AdvertisementPage = Addressed & Page<Advertisement>
export type SubscriptionCommand = Addressed & { epoch: Uuid; subscriptionId: Uuid /* the shared wire identifier, chosen by the requester */
  collectionUri: HttpsUri; generation: Uuid; action: 'request'|'approve'|'refuse'|'pause'|'resume'|'cancel'
  purpose: string; terms?: FederationExchangeV1.Ref; expiresAt?: Instant }
export type SubscriptionReceipt = Addressed & { epoch: Uuid; subscriptionId: Uuid
  state: 'pending'|'approved'|'refused'|'paused'|'closed'; observedAt: Instant; reasonCode?: string }
export type Notice = Addressed & { epoch: Uuid; subscriptionId: Uuid; generation: Uuid; highWater: Sequence }

type Change = Addressed & { epoch: Uuid; subscriptionId: Uuid; messageId: Uuid
  collectionUri: HttpsUri; generation: Uuid; sequence: Sequence; sourceChangeId: Uuid
  originNodeId: Uuid; sourceRevision: string; sourceOccurredAt: Instant; schemaId: string; schemaVersion: string
  purpose: string; expiresAt: Instant; digest: Digest }
export type Envelope = Change & { operation: 'upsert'; itemId: HttpsUri; language: string; canonicalUri: HttpsUri
  fields: Record<string, unknown>; provenance: { owner: string; type: string; proofRefs: FederationExchangeV1.Ref[] } }
export type Tombstone = Change & { operation: 'withdraw'; itemId?: HttpsUri /* absent: whole scope */ }

export type EnvelopePage = Addressed & { subscriptionId: Uuid; generation: Uuid
  items: (Envelope|Tombstone)[]; highWater: Sequence; nextCursor?: string }
export type SnapshotPage = Addressed & { subscriptionId: Uuid; generation: Uuid; snapshotId: Uuid
  items: Envelope[]; highWater: Sequence; nextCursor?: string; complete: boolean }
export type Receipt = Addressed & { requestId: Uuid; subscriptionId: Uuid; generation: Uuid
  messageId?: Uuid; digest?: Digest; sequence?: Sequence; fromSequence?: Sequence
  disposition: ItemDisposition; downstream: DownstreamState; observedAt: Instant
  reasonCode?: string; nextCursor?: string }
export type Checkpoint = Addressed & { subscriptionId: Uuid; generation: Uuid; sequence: Sequence
  dispositions: { fromSequence: Sequence; sequence: Sequence; disposition: ItemDisposition; downstream: DownstreamState }[]
  observedAt: Instant }
```

`collectionUri` is `{origin}/federation/v1/collections/{collectionId}`, an identifier only. `itemId` is a stable HTTPS URI in the origin's namespace. Only the origin sends its own records: a relayed or mismatched origin is refused. Schemas are selected by registered type and version and are never resolved remotely.

**Change digest.** `digest` is the `Digest` of the RFC 8785 form of exactly `collectionUri`, `generation`, `sequence`, `sourceChangeId`, `originNodeId`, `itemId`, `sourceRevision`, `sourceOccurredAt`, `operation`, `schemaId`, `schemaVersion` and, for an upsert, `language`, `canonicalUri` and `fields`, omitting absent members. Message identifiers, addressing, purpose, expiry and provenance are excluded, so a re-sent or renewed change keeps its digest. Vector:

```text
{"canonicalUri":"https://node.example/jobs/42","collectionUri":"https://node.example/federation/v1/collections/018f2f6e-7c00-7000-8000-000000000001","fields":{"title":"Example"},"generation":"018f2f6e-7c00-7000-8000-000000000002","itemId":"https://node.example/jobs/42","language":"en-GB","operation":"upsert","originNodeId":"018f2f6e-7c00-7000-8000-000000000003","schemaId":"job.listing","schemaVersion":"1","sequence":"1","sourceChangeId":"018f2f6e-7c00-7000-8000-000000000004","sourceOccurredAt":"2026-12-24T12:00:00.000Z","sourceRevision":"1"}
sha-256:cd51b5e005d29c24850e26565e41c910f17eace06da82853c242f598b9a757d8
```

### Routes and operations

```ts
export interface PeerProtocol {   // each call carries an independently verified remote context
  readManifest(): Promise<Manifest>
  answerChallenge(p: PeerContext, x: Challenge): Promise<ChallengeProof>
  receiveRelationshipCommand(p: PeerContext, x: RelationshipCommand): Promise<PeerReceipt>
  readPeerAdvertisements(p: PeerContext, x: { cursor?: string; limit: number }): Promise<AdvertisementPage>
  receiveSubscriptionCommand(p: PeerContext, x: SubscriptionCommand): Promise<SubscriptionReceipt>
  receiveNotice(p: PeerContext, x: Notice): Promise<Receipt>
  readDelta(p: PeerContext, x: { subscriptionId: Uuid; generation: Uuid; cursor?: string; limit: number }): Promise<EnvelopePage>
  readSnapshot(p: PeerContext, x: { subscriptionId: Uuid; generation: Uuid; cursor?: string; limit: number }): Promise<SnapshotPage>
  readPeerItem(p: PeerContext, x: { subscriptionId: Uuid; itemRef: string; revision?: string }): Promise<Envelope|Tombstone>
  receiveWithdrawal(p: PeerContext, x: Tombstone): Promise<Receipt>
  receiveReceipt(p: PeerContext, x: Receipt): Promise<Receipt>
  readCheckpoint(p: PeerContext, x: { subscriptionId: Uuid; generation: Uuid }): Promise<Checkpoint>
}
export type PeerContext = { nodeId: Uuid; keyId: HttpsUri; requestId: Uuid; peerId?: Uuid }  // produced only by signature verification
```

| Method and path | Operation | Admitted from |
|---|---|---|
| `GET /manifest` | `readManifest` | Anyone, rate limited; signed, but untrusted until the key is verified independently |
| `POST /challenges` | `answerChallenge` | Pending or known peer. An unknown challenge may only create a rate-limited verification request |
| `POST /relationships` | `receiveRelationshipCommand` | Peer with a completed challenge; each side approves locally |
| `GET /advertisements?cursor&limit` | `readPeerAdvertisements` | Active peer |
| `POST /subscriptions` | `receiveSubscriptionCommand` | Active peer |
| `POST /notices` | `receiveNotice` | Active subscription; a hint only |
| `GET /subscriptions/{id}/changes?generation&cursor&limit` | `readDelta` | Active subscription and current release |
| `GET /subscriptions/{id}/snapshot?generation&cursor&limit` | `readSnapshot` | As above; an incomplete snapshot is never promoted |
| `GET /subscriptions/{id}/items/{itemRef}?revision` | `readPeerItem` | As above; `itemRef` is the base64url of `itemId` |
| `POST /subscriptions/{id}/withdrawals` | `receiveWithdrawal` | Current association, including while paused or closing |
| `POST /subscriptions/{id}/receipts` | `receiveReceipt` | Current or closing association; creates no authority |
| `GET /subscriptions/{id}/checkpoint?generation` | `readCheckpoint` | Authorised peer; no unrelated state |

A read is synchronous and bounded. A received mutation commits a receipt or durable intent before responding; a needed human approval stays `pending`. Errors are `application/problem+json` with only `status`, `code`, `correlationId` and `retryAfterSeconds`, signed where the peer is authenticated. An unauthenticated refusal reveals nothing about relationships or resources. A changes cursor older than the journal returns `410 federation.cursor-expired`; the receiver takes a snapshot.

### Exchange sequence

1. **Discover.** The initiator fetches the manifest of an exact, allowed origin and compares its key with the fingerprint obtained out of band.
2. **Verify.** Each side challenges the other's key.
3. **Relate.** A `request` carries a new epoch. Both sides approve locally before either is `active`.
4. **Subscribe.** The receiver reads advertisements and requests a subscription; both sides approve.
5. **Synchronise.** The receiver takes a snapshot, then deltas. The publisher may send notices; the receiver also reconciles on its interval, so a lost notice loses nothing.
6. **Acknowledge.** The receiver sends receipts, reporting downstream application separately.
7. **Withdraw or leave.** A tombstone suppresses first and is confirmed separately; leaving withdraws the whole scope.

Minor negotiation selects the highest minor both support. An unknown major or required feature is refused.

## 10. Behaviour

**Transactions and concurrency.** Each change to a relationship, revision, journal, cursor, receipt, eligibility, work item or outbox event commits in one database transaction. Records use optimistic revision checks; a relationship and a collection cursor are serialised; sequences are allocated transactionally; unique constraints prevent a second effect. External calls happen outside transactions, from durable intent. Workers lease work by scope with a fencing token.

**Idempotency.** The same key (per caller scope and operation) and the same content returns the first outcome; different content is `federation.conflict`. A change is identified by collection, generation and `sourceChangeId`. Retries keep the change and request identity and use a new nonce and signature, after rechecking current policy and release.

**Ordering.** A receiver applies changes in sequence. A duplicate is `duplicate`; a lower sequence is `superseded`; the same sequence or revision with a different digest is `quarantined`; a gap stops the cursor and reconciles. A cursor never advances over unrecorded work. A snapshot stages separately and replaces atomically when complete, keeping any newer withdrawal barrier.

**Delivery and certainty.** A transport success status alone is not an acknowledgement: only a verified receipt naming the sequence and digest is. A lost response is `unknown`. No operator can mark a delivery acknowledged.

**Timeouts and retry.** Outbound requests time out after `request-timeout-seconds`. Retry uses exponential delay from 30 seconds to 1 hour with bounded jitter, honours `Retry-After` within the age limit, and never retries a permanent refusal without changed evidence. Five consecutive failures open a circuit for that peer for 5 minutes, then one probe.

**Freshness and withdrawal.** An item is fresh until the earliest of its source expiry, the approved lifetime and the last successful confirmation from its origin plus that lifetime. Expired, withdrawn, revoked or unknown items are suppressed. A withdrawal is priority work: the origin stops serving at once, then informs each destination until confirmed or exhausted; the receiver suppresses before any index removal, within 60 seconds under healthy conditions. Barriers and tombstones persist until no journal, snapshot or backup could reintroduce the item. No one promises deletion of copies held by third parties.

**Retention.** Rejected raw content is discarded at once unless an authorised case needs it (encrypted, at most `quarantine-days`, or a qualified hold). Withdrawn or expired content is removed within 24 hours of suppression unless held. Replay nonces are kept 10 minutes, delivery and idempotency details 30 days.

**Degraded operation.** Management reads remain available where authorised. When a mandatory dependency fails, Federation refuses the affected disclosure, admission or widening change and keeps applying restrictive suppression. Required audit evidence that cannot be recorded leaves a protected action uncommitted or invisible; a suppression still takes effect and its evidence is completed before anything is re-enabled. Source applications never depend on Federation or the network to work.

**Start, stop and recovery.** `start` validates settings, schema version, database, time, key, IAM, audit, privacy, legal, policy, scheduler and the bindings each enabled role needs, and reports `degraded` or `not-ready` without throwing. It never enables anything. `stop` stops admission, records in-flight work as `unknown`, releases leases and returns within its deadline. After a restart or restore, Federation rechecks authority, time, keys, policy, rights and barriers before any send; a restored copy stays send-disabled until an owner promotes it. Recovery targets: 15 minutes of data loss and 4 hours to restore, under an approved backup profile.

**Capacity and performance.** Limits: envelope 64 KiB, decoded page 1 MiB, manifest 64 KiB, headers 16 KiB, JSON depth 16, string 8 KiB, 64 fields, 100000 items in a snapshot, snapshot lifetime 1 hour. Reference workload: 100 peers, 1000 subscriptions, 100000 active projections, 10000 changes a day, 20 operators, bursts of 100 changes a minute for 10 minutes. At that workload: scoped reads p95 at most 500 ms; command acceptance p95 at most 1 s excluding approval and network; at least 100 changes a minute ingested; notice dispatch p95 at most 60 s; healthy reconciliation within two intervals. Beyond a limit Federation answers `429` or `503` before unbounded resource use and never discards accepted work.

## 11. Dependencies and ports

Federation imports two libraries: `@nuxt-layers/uuid-generator` and `@nuxt-layers/error-normalisation` (and `zod`). Every other collaboration is a structural port declared by Federation and supplied by the host from the provider's published operations. Federation never imports a provider's internals or reads its data.

A binding of `signatures` to Cryptographic uses `ed25519-transport-v1` with `context.purpose` `transport-authentication`; the port's `ed25519` value names that profile. `publicKey` is served by the key custodian, not by Cryptographic.

```ts
import type { ContentSecurityService, Context as ContentSecurityContext, SourceInspectionPort } from '@nuxt-layers/content-security/contracts'  // types only

export interface FederationPorts {
  iam: { resolveCaller(request: Request): Promise<unknown | null>
    decide(x: { caller: unknown; scope: FederationExchangeV1.Scope; permission: string; resource: FederationExchangeV1.Ref; purpose: string; correlationId: Uuid }): Promise<'allow'|'deny'|'step-up'|'unavailable'> }
  settings: { resolve(scope: FederationExchangeV1.Scope, keys: readonly string[]): Promise<{ revision: string; values: Record<string, unknown> } | 'unavailable'>
    change(x: { caller: unknown; scope: FederationExchangeV1.Scope; expectedRevision: string; values: Record<string, unknown> }): Promise<'applied'|'conflict'|'denied'|'unknown'> }
  clock: { now(): Instant; assurance(): 'trusted'|'untrusted'|'unknown' }
  signatures: {
    sign(x: { keyHandle: string; profile: 'ed25519'; data: Uint8Array; scope: FederationExchangeV1.Scope }): Promise<Uint8Array | 'unsupported' | 'unavailable'>
    publicKey(keyHandle: string): Promise<{ kty: 'OKP'; crv: 'Ed25519'; x: string } | 'unavailable'>
    verify(x: { publicKey: { kty: 'OKP'; crv: 'Ed25519'; x: string }; profile: 'ed25519'; data: Uint8Array; signature: Uint8Array }): Promise<'valid'|'invalid'|'indeterminate'> }
  audit: { record(x: { eventId: Uuid; action: string; scope: FederationExchangeV1.Scope; actor: FederationExchangeV1.Ref; target: FederationExchangeV1.Ref; outcome: 'succeeded'|'refused'|'unknown'; occurredAt: Instant; correlationId: Uuid; evidence: FederationExchangeV1.Ref[] }): Promise<{ status: 'accepted'; receipt: FederationExchangeV1.Ref } | { status: 'unavailable'|'unknown' }> }
  policy: QualifyingPort    // admission of policy-governed actions
  privacy: QualifyingPort & { retention(x: { scope: FederationExchangeV1.Scope; category: string; trigger: Instant }): Promise<{ until: Instant; evidence: FederationExchangeV1.Ref } | 'unknown'> }
  legal: QualifyingPort
  scheduler: { register(tasks: readonly { name: TaskName; everySeconds: number; run(occurrenceId: string, fence: number): Promise<'completed'|'retryable-failure'|'permanent-failure'|'unknown'> }[]): Promise<void> }
  safety?: {
    service: Pick<ContentSecurityService, 'requestAssessment'|'getEligibility'|'listInvalidations'>
    context(scope: FederationExchangeV1.Scope, correlationId: Uuid): Promise<ContentSecurityContext | 'unavailable'> }
  verification?: QualifyingPort
  moderation?: { refer(x: { scope: FederationExchangeV1.Scope; subject: FederationExchangeV1.Ref; reasonCode: string; operationKey: Uuid }): Promise<{ caseRef: FederationExchangeV1.Ref } | 'unavailable'|'unknown'>
    decision(ref: FederationExchangeV1.Ref): Promise<{ effect: 'quarantined'|'refused'|'released'; effectiveUntil?: Instant } | 'unknown'> }
  workflow?: QualifyingPort
  replies?: CommentSourceAdmission
  events?: { handoff(event: FederationEvent): Promise<'confirmed'|'rejected'|'unknown'> }
  diagnostics?: { emit(x: { code: string; severity: 'info'|'warning'|'error'; correlationId?: Uuid; attributes: Record<string, string|number> }): void }
  telemetry?: { observe(name: string, value: number, attributes: Record<string, string>): void }
  origins?: { verify(origin: HttpsUri): Promise<'verified'|'refused'|'unknown'> }
  cache?: { get(key: string): Promise<unknown>; set(key: string, value: unknown, ttlSeconds: number): Promise<void>; purge(prefix: string): Promise<void> }
  secrets: { resolve(reference: string): Promise<string | 'unavailable'> }
}

export type QualifyingPort = {
  qualify(x: { scope: FederationExchangeV1.Scope; action: string; subject: FederationExchangeV1.Ref; purpose: string; evidence: FederationExchangeV1.Ref[]; at: Instant }):
    Promise<{ result: 'permitted'|'restricted'|'not-applicable'; revision: string; validUntil: Instant; evidence: FederationExchangeV1.Ref[] } | { result: 'unknown'|'denied' }>
}

export interface SqlProvider { connect(): Promise<{ query(text: string, values?: unknown[]): Promise<{ rows: unknown[] }>; release(): void }> }
```

`restricted`, `unknown` and `denied` never widen disclosure: Federation applies a stated restriction it can enforce and otherwise refuses.

The screening source contribution of section 8 is `FederationRuntime.inspection`, which the host passes to Content Security's `inspection` array with its own `SourceRegistration` (owner `federation`, resource type `projection`, material format `application/json`).

| Port | Provider and published interface | Required | Without it |
|---|---|---|---|
| `iam` | IAM Integration: scoped caller resolution and access decision | Enabled use | Deny |
| `settings` | Configuration 2: declarations and effective values | Enabled use | Disabled; no new disclosure |
| `clock` | Clock 1 with separate synchronisation assurance | Enabled use | No signing or admission |
| `signatures` | Cryptographic 1: profile `ed25519-transport-v1` | Enabled use | No native exchange |
| `audit` | Audit 1: evidence intake and receipt | Enabled use | Protected effects refused |
| `policy` | The deployment's qualified policy authority | Policy-governed actions | Deny |
| `privacy` | Privacy 1: disclosure and retention | Enabled use | Affected disclosure refused |
| `legal` | Legal Compliance 1: qualified constraints | Enabled use | No transfer |
| `scheduler` | Scheduler 1: contribution and occurrences | Unattended exchange | No new exchange; eligibility expires |
| `database` | PostgreSQL 18 (infrastructure) | Always | Not ready; no in-memory fallback |
| `secrets` | Host secret custody | Enabled use | Not ready |
| `safety` | Content Security 1 | Receiving user-facing content | Inbound content quarantined; publishing unaffected |
| `verification` | Verification: issuer trust and finding | When a proof type is required | Actions needing proof denied |
| `moderation` | Moderation: case intake, decision, appeal | When review is required | Material stays quarantined |
| `workflow` | Workflow 1: approval and outcome | Mandated procedures | No protected completion |
| `replies` | Source admission, for example Comments Engine | Federated replies | Replies not admitted |
| `events` | Message Queue 1 | Optional | Durable cursor reading |
| `diagnostics`, `telemetry` | Logging 1, Observability 1 | Optional | Bounded local counters and health |
| `origins` | Site Hosting | Site-managed origins | Host-controlled exact origin evidence |
| `cache` | Caching 1 | Optional | Authoritative reads |
| Workspace | UI and Theme Manager | When the workspace is selected | Headless only; never unthemed |

Reporting, Help and Localisation consume Federation's contributions; Federation does not depend on them. Search consumes section 7. No provider depends on Federation to start, so no cycle blocks composition.

Caching, where bound, holds only public verified manifests and schemas (at most 5 minutes) and safe summaries (at most 60 seconds), keyed by origin or key revision, scope and policy revision, and purged on key, policy or withdrawal change. It never holds a positive authorisation or eligibility answer or raw payload.

## 12. Errors and diagnostics

```ts
export type FederationError = { code: `federation.${string}`; messageKey: `federation.error.${string}`
  category: 'invalid'|'unauthenticated'|'forbidden'|'not_found'|'conflict'|'throttled'|'unavailable'|'internal'
  retry: 'yes'|'no'|'conditional'|'unknown'; field?: string; retryAfterSeconds?: number; limit?: number; correlationId: Uuid }
```

The catalogue has source `federation`, `schemaVersion` 1, and uses Error Normalisation. A value never carries provider text, a URL, payload, stack or secret. Unknown failures become `federation.internal`.

| Code suffix | Meaning | Category | Retry | HTTP |
|---|---|---|---|---|
| `invalid` | Malformed input | invalid | no | 400 |
| `unauthenticated` | No authenticated caller | unauthenticated | conditional | 401 |
| `denied` | Not permitted | forbidden | conditional | 403 |
| `not-found` | Absent or concealed | not_found | no | 404 |
| `untrusted-peer`, `signature-invalid`, `replay`, `key-revoked` | Peer proof absent, invalid, repeated or revoked; peers see only the status | forbidden | conditional (`replay`: no) | 403 |
| `incompatible-version`, `schema-unsupported` | Unsupported protocol or schema | invalid | no | 422 |
| `disclosure-denied` | No current release | forbidden | conditional | 403 |
| `procedure-required` | Required evidence missing | forbidden | conditional | 422 |
| `quarantined` | Held for safety or review | forbidden | conditional | 422 |
| `conflict`, `stale-source` | Revision or content mismatch | conflict | conditional | 409 |
| `cursor-expired` | Cursor too old | conflict | conditional | 410 |
| `rate-limited`, `capacity` | Bound exceeded | throttled | yes | 429 |
| `too-large` | Size bound exceeded | invalid | no | 413 |
| `clock-untrusted`, `dependency-unavailable`, `audit-unavailable`, `storage-unavailable` | Mandatory assurance or provider unavailable | unavailable | conditional | 503 |
| `remote-refused` | Peer refused with proof of no effect | unavailable | conditional | 422 |
| `remote-unreachable`, `unknown-outcome` | Connection failure or uncertain transmission | unavailable | conditional | 504 |
| `cancelled`, `expired` | Cancelled or expired work | conflict | no | 409 |
| `internal` | Unexpected | internal | unknown | 500 |

Diagnostic codes (prefix `federation.`): `discovery-failed`, `proof-rejected`, `replay-refused`, `payload-refused`, `delivery-retry`, `projection-quarantined`, `withdrawal-pending`, `capacity-limited` (warning); `policy-refused`, `checkpoint-reset`, `worker-recovered`, `startup-ready`, `shutdown` (info); `delivery-exhausted`, `provider-unavailable`, `unexpected-failure` (error). Attributes are safe scope references, operation, reason class, attempts and latency only. Diagnostic failure increments a bounded counter and never waives audit.

## 13. Events, evidence, health, reports and portability

```ts
export type FederationEvent = { eventId: Uuid; schemaVersion: 1; type: `federation.${FederationEventName}`
  scope: FederationExchangeV1.Scope; subject: FederationExchangeV1.Ref; occurredAt: Instant
  cause: Uuid; state: string; reasonCode?: string; receipt?: FederationExchangeV1.Ref }
export type FederationEventName = 'peer-participation-changed'|'collection-advertisement-changed'|'subscription-changed'
  |'federated-change-accepted'|'federated-withdrawal-observed'|'delivery-state-changed'|'sync-checkpoint-advanced'
  |'projection-eligibility-changed'|'governance-disposition-changed'|'operation-completed'
export interface FederationEventReader {
  readEvents(c: CallerContext, x: { cursor?: string; limit: number }): Promise<QueryResult<Page<FederationEvent>>>
}
```

Events are written to an outbox in the causing transaction and delivered at least once. Consumers deduplicate by `eventId` and order by subject revision; a consumer that misses events reads from its cursor. No event carries source content or a secret.

**Audit actions** (prefix `federation.`): `peer.request|verify|approve|refuse|pause|resume|suspend|revoke`, `key.bind|rotate|revoke`, `collection.declare|amend|approve|activate|pause|withdraw`, `subscription.request|approve|refuse|pause|resume|close`, `publication.release|refuse`, `inbound.accept|refuse|quarantine`, `withdrawal.request|observe|acknowledge|suppress`, `governance.refer|apply`, `settings.change`, `operation.retry|cancel`, `portability.export|import`, `evidence.read`, `rights.apply`, `access.deny`, `recovery.promote`. Repeated denials are aggregated with a count.

**Reports.** `FederationReportSource` supplies the measures below to the workspace and, through the host, to Reporting. Dimensions are scope, peer, collection type, direction, status, reason class and UTC period. Data outside the caller's scope is excluded before aggregation. Counts are local, deduplicated facts; ratios state denominator and unknowns, and a zero denominator has a `null` value. Summaries are at most 60 seconds old. Measures: `peers`, `active-subscriptions`, `accepted-items`, `refused-items`, `quarantined-items`, `delivery-attempts`, `acknowledgement-ratio`, `pending-withdrawals`, `oldest-pending-seconds`, `checkpoint-lag`, `delivery-latency-p50`, `delivery-latency-p95`, `reconciliation-latency-p50`, `reconciliation-latency-p95`, `retries`, `capacity`.

```ts
export interface FederationReportSource {
  describe(): { source: 'federation'; version: 1; measures: readonly string[]; dimensions: readonly string[] }
  read(c: CallerContext, x: ReportQuery): Promise<QueryResult<Report>>
}
```

**Health** reports readiness by role and the fields of `Health`; telemetry labels never identify a peer or tenant.

**Export and import.** Exports hold scoped metadata, receipts and terms references, at most 10000 rows, expire after 24 hours and are re-authorised on retrieval. They never hold keys, raw quarantined content or unrelated identities. Import accepts only compatible declaration exports, can dry-run, and creates new drafts only: never trust, permissions, keys, active subscriptions or receipts.

## 14. Security, privacy and isolation

- **Fail closed.** Unknown identity, context, permission, policy, eligibility or required evidence denies.
- **Authority.** Every operation checks current standing, access, ownership and delegated scope through the ports. There is no installation-wide read of tenant information. Peer proof, a policy decision and source release are all required; none substitutes for another. Peers authenticate only to protocol scopes and never hold a local session.
- **Recent assurance.** Peer approval and revocation, collection activation and withdrawal, key change, widening settings, bulk export and recovery promotion require phishing-resistant authentication no older than 5 minutes.
- **Isolation.** Scope is part of every key, query, cursor, receipt, export, cache entry and event. Runtime, migration and diagnostic database roles are separate. A change of context cancels pending requests and clears view state.
- **Outbound requests.** Only approved exact HTTPS origins, port 443 unless installation policy approves another. Resolve first; refuse loopback, private, link-local, multicast, reserved, metadata and internal addresses, including mapped IPv6; connect to the vetted address with the original name for TLS; revalidate every connection. No redirect, user information, alternative scheme or caller-supplied URL fetch. Test origins need the `isolated-test` profile, which refuses to start with production bindings.
- **Inbound data.** Bound size, decompression, depth and parse time; refuse duplicate keys, unsafe markup and remote references; never load remote media. Rate limit before signature verification and per authenticated peer.
- **Keys.** Private keys stay in custody and are used by reference. Signatures, nonces and credentials are never logged. A rotated key overlaps the old one for 24 hours; a revoked key stops at once.
- **Personal data.** Public availability is not a lawful basis. Refuse a transfer lacking the qualification Legal Compliance and Privacy require; project the fewest fields; do not publish private identifiers or restricted categories unless an approved policy makes them lawfully public. No tracking beacon.
- **Online safety.** A Hub operator assesses its own duties; complaints and removal go to Moderation, and Federation applies the restriction locally without altering the origin.

| Permission (`federation.` +) | Allows |
|---|---|
| `read` | Overview and own operations |
| `peers.read`, `peers.manage`, `peers.approve` | Inspect; discover, request, verify, pause, suspend; approve, resume, revoke |
| `collections.read`, `collections.manage`, `collections.approve` | Inspect; declare, amend, preview, pause, withdraw, register a source; approve, activate, resume |
| `subscriptions.read`, `subscriptions.manage`, `subscriptions.approve` | Inspect; request, pause, cancel; approve, resume |
| `sync.read`, `sync.manage` | Receipts and checkpoints; reconcile, retry, cancel |
| `withdrawal.read`, `withdrawal.manage` | Inspect; issue (never deletes the source) |
| `governance.read`, `governance.manage` | Inspect dispositions; refer and apply decisions |
| `settings.read`, `settings.manage` | Inspect; change within scope ceilings |
| `keys.manage` | Fingerprints and rotation |
| `health.read`, `reports.read` | Health; aggregates |
| `portability.manage` | Export and import |

Roles that bundle these are IAM's. Workload grants for sources, consumers and tasks are limited to one operation and scope.

## 15. Presentation, help and internationalisation

The optional workspace is complete management: a host builds no screen of its own. It follows the Presentation Standard, uses UI components and Theme Manager semantic tokens, meets WCAG 2.2 AA, and calls only section 6. Default navigation entry: **Federation** → `/federation`.

| Route | Screen | Help topic `federation.` + |
|---|---|---|
| `/federation` | Overview: scope, attention, summaries, freshness, first-use checklist | `overview` |
| `/federation/peers` | List, detail, discover → verify → approve | `peers` |
| `/federation/collections` | List, declare, exact public preview, approval, activation, withdrawal | `collections` |
| `/federation/subscriptions` | Subscriptions and, separately, verified advertisements | `subscriptions` |
| `/federation/synchronisation` | Deliveries, checkpoints, receipts, retry, reconcile | `sync` |
| `/federation/withdrawals` | Local suppression and remote confirmation shown separately | `withdrawals` |
| `/federation/governance` | Sanitised quarantine review and referral | `governance` |
| `/federation/settings` | Effective and inherited values, readiness, keys | `settings` |
| `/federation/reports` | Qualified measures, accessible table, export and import | `reports` |

Help also covers `federation.errors`. Screens show only permitted actions, distinguish local from remote outcomes, never report unconfirmed success, show unknown and partial data as such (not zero), require a reason, the affected scope and confirmation for consequential actions, keep state visible for asynchronous operations, never store protected input in the browser or put names in URLs or titles, and never render remote markup or media. Protected data is not server-rendered. They work from 320 CSS pixels with keyboard, touch and screen reader, in light, dark and high contrast, with reduced motion and right-to-left text. The design's screen compositions, guided journeys and presentation acceptance are binding.

**Messages.** Namespace `federation`, `en-GB` catalogue, keys `federation.<screen>.<field|action|state|feedback|aria>.<identifier>`, `federation.state.<entity>.<state>` and `federation.error.<suffix>`, with typed parameters and locale plural, list and date rules. Fallback: host locale, approved parent, `en-GB`. Source content is not translated. **Help** is a `native-help` resource (namespace `federation`, `schemaVersion` 1) under `./help`, restricted topics shown only to their audience. Essential instructions remain in the interface without Help.

## 16. Substitutes and consumer obligations

`./testing` must supply, without network or database: a `FederationRuntime` substitute whose source, consumer, comments and management operations follow this contract; a protocol peer that signs with test keys; substitutes for every port; and vectors for digests, signatures, refusals and state transitions. A substitute must reproduce permission denial, scope mismatch, expiry, withdrawal, replay, conflict, dependency failure and `unknown`. Substitutes are marked and refused by the `production` profile. Until the package exists, a consumer writes its own double from these types and rules; no substitute proves interoperability.

**A consumer of projections** must check eligibility before every disclosure, treat `deny` and `unknown` as suppression, honour expiry without waiting for a signal, acknowledge application and suppression separately, keep records within their scope, show provenance and the origin link, and transact only at the source.

**A source** must publish only currently released public data, publish a withdrawal as soon as release ends, answer `readReleasedProjection` and `readSourceSnapshot` from current authority, keep `sourceChangeId` stable across retries and never treat a committed receipt as remote processing.

**A host** must supply real bindings, verified transport facts, a secret custodian and the database, run `migrate` before `start`, and keep the native routes reachable without its own session or CSRF handling.

## 17. Verification and acceptance

Test specification comes before implementation and traces to these sections and to requirements FED-01 to FED-20 of the design.

| Area | Must demonstrate |
|---|---|
| Participation | Two Nodes and two Hubs establish separate approved subscriptions; unknown key, wrong origin or epoch, denied tenant, forged standing and missing procedure are refused; rotation and suspension work; headless publish-only runs without Search or UI |
| Interoperability | A peer not built on this package completes manifest, challenge, subscription, page and receipt; wrong digest or signature, replay, unsupported version or schema, expiry and foreign cursor are refused |
| Ordering | Duplicate, contradictory, reordered and missing changes, concurrent change during snapshot, expired cursor, interrupted snapshot and lost receipt converge to one revision |
| Withdrawal | Withdrawal while the receiver is offline; expiry then reconciliation; stale index cannot disclose; restore cannot resurrect |
| Isolation and security | No cross-scope disclosure through any interface; address, redirect, size and flood attacks refused; each mandatory dependency failure denies the affected action and suppression survives |
| Governance | Quarantine, referral and decision apply locally; the origin is unchanged |
| Reliability | Section 10 limits and targets; crash before and after send, lease expiry, outage, retry exhaustion, shutdown, restore and migration |
| Composition | An independent host integrates from this document alone, within the composition budget, with no private import or SQL |
| Workspace | The design's journeys and presentation acceptance, accessibility and owner visual approval |

## 18. Compatibility and versioning

The package follows semantic versioning; capability contract `1`, facet compatibility `1` and native major `1` are independent of it. Within a major: add optional members and operations, never remove, rename, narrow an input, widen a required output union a consumer must handle, or change a default to be less safe. Unknown members are refused unless a negotiated minor declares them optional. An incompatible native change needs a new major at a new base path, parallel operation and re-approval of materially changed terms. Database migrations are versioned, preserve identifiers, ordering, evidence and barriers, support a rolling upgrade or drain old workers, and fail readiness safely. Deprecation is announced in [CHANGELOG.md](CHANGELOG.md) and kept for at least one minor before a major removes it. No release exists and releases are suspended under ADR-0008.

## 19. Implementation status and open reconciliation

**Status.** Nothing is implemented. Contract completion is not release, installation or acceptance evidence.

**Settled.** The owner has accepted the design refinements: the short-lived Ed25519 transport profile in the Cryptographic design, origin and rights identification of accepted records, and replies travelling as accepted projections. Cryptographic's contract publishes `ed25519-transport-v1`, Comments Engine's published binding matches section 8, and Search's published federated evidence matches the mapping in section 7.

**Open with providers and consumers.** Each item blocks the named operation in production, not independent development. None can be settled in this repository.

| Item | State | Needed from the owner named |
|---|---|---|
| Moderation case intake and decision | Published only for Comments Engine | Moderation publishes a general referral and decision interface meeting the `moderation` port |
| Verification findings | Published only for Comments Engine | Verification publishes a general issuer finding interface |
| IAM Integration | Scoped resolution is a target addition without a capability declaration | IAM Integration declares it and confirms group scope |
| Audit, Privacy, Legal Compliance, Configuration | Published contracts are targets; ports here are projections | Binding adapters proved against accepted releases |
| Site Hosting | Target contract published (compatibility 1); its `federationOrigins` adapter satisfies `origins` | Required only when site-managed origins are selected |
| Integrations | No general interface | Required only when that option is selected |
| Policy authority | No accepted provider; discovery registration is separate governance work | An accepted provider |
| Search | Its contract still says Federation publishes none | Search updates that statement |
| Publishing domains | No publisher of a projection schema yet | Assessment, Course, Events, Job, Marketplace, Product and others define theirs in their own contracts |
