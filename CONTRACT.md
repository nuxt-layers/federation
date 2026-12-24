# Federation — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/services/federation/services-record.md`). Other public interfaces are outside this scoped reconciliation.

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
