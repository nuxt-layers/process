# Process public contract

| Item | Status |
|---|---|
| Package | @nuxt-layers/process |
| Capability | Process, platform capability, domain ownership; headless TypeScript, optional Nuxt presentation |
| Contract | 1.0.0-target, compatibility identifier 1 (additive extension of the existing bounded facets) |
| Implementation / release / verification | None established; repository contains documentation only. Proposed private package version 0.0.0. |

Process owns repeatable business-process progression and qualified outcomes, not the domain actions that the process describes. This target specification extends the existing scoped due-work and UUID Generator bindings without changing their interfaces. Canonical authority: *Process design* and governing decisions listed in [RESOURCES.md](RESOURCES.md). The owner-published, additive provider projections below bind the target contract; no operational compatibility or completed implementation is claimed.

## Install

After implementation and independent acceptance, add the development dependency `"@nuxt-layers/process": "github:nuxt-layers/process#master"` to the consuming package. Resolve an accepted compatible revision in its lockfile; do not deploy a proposed target as an operational dependency. ESM root `@nuxt-layers/process` exposes the TypeScript service and composition declarations in this contract; the optional Nuxt layer uses the same package root in host extends. No dependency on Nuxt for headless use. No supported private paths. Native help and messages are contributed as package resources.

Target composition example (host owns its common provider bindings and scoped connections):

```ts
import { composeProcess } from '@nuxt-layers/process'
const process = await composeProcess({
  database: host.database.process,
  providers: host.processProviders,
  policy: { kind: 'no-policy-source-applies' }, // only if installation authority explicitly declares this
  evidenceSources: {},
  modes: { approvals: false, tasks: false, uploads: false, scheduler: false,
    queue: false, notices: false, discovery: false, workspace: false },
  workspace: { enabled: false }
})
await process.start()
// use process.operations with a verified host request/workload context
```

This defines the intended integration, not a runnable example. A future independent minimal consumer must verify the complete host wiring (including optional Nuxt) fits the 50-line ceiling. Process may be embedded under this same boundary until the two-independent-consumer packaging condition is met.

## Settings

No Process-owned environment variables or provider credentials. All operational settings are declared to Configuration; the host supplies selection and scoped resources. 

Settings are declared to Configuration as `process.*`. The installation sets ceilings and defaults; a tenant may only narrow them; there is no personal override. Invalid safety settings block affected new work; pinned deadlines and existing records are unchanged. Changes apply to later operations and never delete data.

| Setting | Type and default | Range and effect |
|---|---|---|
| maxStages | integer, 50 | 1–100 per version |
| maxRequirementsPerStage | integer, 30 | 1–50 |
| maxOpenInstances | integer, 50,000 | 1–500,000 per tenant or installation context |
| maxReturnsPerStage | integer, 5 | 0–20 ceiling |
| maxRequestBytes | integer, 262,144 | 4,096–1,048,576 |
| maxTextChars | integer, 4,000 | 100–10,000 for guidance, values and reasons |
| maxDocumentBytes | integer, 26,214,400 | 0–104,857,600; 0 disables upload |
| maxExportRows | integer, 10,000 | 1–100,000; refuse rather than truncate |
| exportExpiryMinutes | integer, 60 | 5–1,440 |
| dueSoonHours | integer, 24 | 1–336 |
| maintenanceIntervalSeconds | integer, 30 | 5–60 |
| retryMaxAttempts | integer, 8 | 1–20 |
| retryMaxDelaySeconds | integer, 900 | 10–3,600 |
| closedInstanceRetentionDays | integer, 2,190 | 30–3,650; review default, not a lawful basis |
| receiptRetentionDays | integer, 365 | 30–3,650; not shorter than replay horizon |
| workspaceEnabled | boolean, false | Installation selection only |

Retention classes may lengthen or shorten the closed-instance default within qualified limits.

## Host passes

Use one trusted composition operation. The host supplies the scoped PostgreSQL connection and independently composed provider contracts, trusted request/workload event, feature selection and optional chooser functions. Do not pass a raw actor, client scope assertion, key, raw file provider or SQL owned by another artefact. No process-specific host repository, workflow engine, retry worker or policy evaluator. The provider bindings in the following table name the published provider operations and revisions; the provider owns their actual types and errors, not Process. In the contract below, Process's Scope and Ref are its own record projections; map to provider-owned scope and reference only when the actual scope and ownership are preserved. Do not map tenant-wide scope to an arbitrary group or personal scope to installation. For provider interfaces which do not cover that scope, refuse affected use until the authoritative owner has reconciled it.

The database port is a host-supplied pg-compatible pool, with separate owner migration, runtime and diagnostic connections and PostgreSQL 18 transactional durability. Process alone owns schema process, its migrations, receipts, evidence intents and outbox; no direct table access by consumers. PostgreSQL missing or unsafe means not ready. Storage is an artefact interaction, not a direct object-store binding. Scheduler may use Temporal internally; Process does not require Temporal.

### Provider contract bindings

| Provider compatibility | Discovery interfaces | Published callable binding | Exact integration obligation |
|---|---|---|---|
| IAMIntegration 1 | caller-resolution, access-decision-port | `ProcessIamFacet<E>`: resolveProcessCaller, decideProcess | Current qualified caller and exact permission; full suite evolution does not change this bounded source facet. |
| Identity 2 | directory-query | `ProcessIdentityFacet<E>`: qualifyScope, qualifyPrincipal, qualifyGroup | Current standing, actual context and independently established authority anchor; no inherited grant. |
| Authorisation 5 | access-scope-query | `ProcessAuthorisationFacet<E>`: decideProcess, listProcessScopes, registerProcessPermissions | Candidate scope is not a grant; final resource and permission check is mandatory. |
| Clock 1 | current-time, temporal-arithmetic, temporal-validation, time-zone-interpretation | Provider-required clock variant; now, parse, add, compare, resolveLocal | No system-clock fallback for protected transitions; reject ambiguous local time. |
| Configuration 2 | effective-settings | `ProcessConfigurationFacet<E>`: resolveProcessSettings | Complete current settings; reject stale or partial answers. |
| Audit 1 | evidence-intake | `ProcessAuditFacet<E>`: submitProcessEvidence, reconcileProcessEvidence | Stable event identity and qualified durable custody; gate before disclosure/effect. |
| Privacy 1 | disclosure-constraint, retention-coordination | `ProcessPrivacyFacet<E>`: disclosure, retention, qualifyDisposition, acknowledgeDisposition | Current disclosure, retention and hold; disposition remains source-owned. |
| Cryptographic 1 | content-digests, authenticated-encryption, cryptographic-profiles | Root digest generation, encrypt/decrypt, approved profile and key binding | Require compatible content digest and authenticated cursor encryption profiles; no key or digest fallback. |
| UUIDGenerator 1 | generate-uuid | generateUuid(version) | Preserve existing UUID binding below. |
| ErrorNormalisation 1 | normalise-error | normaliseError; schema 1 error and safe correlation | No raw messages or provider errors. |
| Policy 1 | policy-evaluation | `ProcessPolicyFacet<E>`: evaluateProcess, qualifyProcess | Exact registered definition, digest, operation and current evaluation. |
| Workflow 1 | approval-case, approval-outcome | `ProcessWorkflowFacet<E>`: validateRoute, requestProcessApproval, readProcessApproval, withdrawProcessApproval | Exact underlying installation/tenant registration, group/personal target retained and verified; no widening. |
| Task 1 | task-definition, task-completion, task-verification | `ProcessTaskFacet<E>`: validateTaskDefinition, requestWork, getWorkOutcome, withdrawWork | Installation or authorised group source work only; tenant-wide requires an explicit separately authorised same-tenant work group; personal is invalid. |
| Storage 2 | staged-transfer, file-delivery, file-deletion | `ProcessStorageFacet<E>`: beginProcessUpload, claimProcessUpload, deliverProcessFile, disposeProcessFile, reconcileProcessTransfer | Signed transfer only; exact immutable bytes and scoped consumer process. |
| ContentSecurity 1 | assessment-request, eligibility | `ProcessContentSecurityFacet<E>`: requestProcessAssessment, getProcessEligibility | Exact material digest, revision and fresh eligibility. |
| LegalCompliance 1 | qualified-constraint | `ProcessLegalFacet<E>`: qualifyProcessConstraints | Current qualified constraints, coverage and holds. |
| Scheduler 1 | schedule-registration, occurrence-dispatch | Contribution, resolveTaskCaller, classifyTaskResult; existing due-work facet | Native maintenance fallback; same owner claim/fence. |
| MessageQueue 1 | message-handoff | `ProcessMessageQueueFacet<E>`: handoffProcessEvent, reconcileProcessEvent | Durable qualified custody; Process outbox remains authoritative. |
| Notifications 1 | notice-intake | `ProcessNotificationsFacet<E>`: submitProcessNotice | Current recipients, safe link, minimum data; no delivery inferred. |
| Logging 1 | diagnostic-intake | `ProcessLoggingFacet<E>`: submitProcessDiagnostic | Registered redacted diagnostics; cannot change commitment. |
| Observability 1 | signal-intake | `ProcessObservabilityFacet<E>`: recordProcessSignal | Bounded technical signals, not business state. |
| Search 1 | source-registration | `ProcessSearchFacet<E>`: publishProcessProjection, withdrawProcessProjection | Minimal scoped projections, withdrawal and current authority on opening. |
| ThemeManager 1 | effective-theme | Existing effective theme and semantic presentation contract | No changes to this provider. Workspace requires compatible accepted presentation runtime; headless unaffected. |
| UI 1 | component-library | Published UI component library | Use only public accessible components; no duplicate theme or controls. |

The bounded facets are owner-published target declarations; they do not establish operational acceptance. Where the table identifies a published operation, consume that owner's signature and error/qualification semantics unchanged. Composition uses the relevant public service/facet types from the provider's root or documented entry point (and only those methods), not a Process-defined replacement provider API. Register provider work and evidence with actual Process workload and source identity, exact record scope, purpose, revision, correlation, stable command/occurrence identity and deadline. Preserve committed/pending/refused/unknown, provenance, coverage and validity. Reject wrong owner, unsupported scope, expired, incomplete or unverifiable qualification; reconcile original request before repeating. Required bindings fail closed, while optional absence uses the approved mode below.

### Owner-published provider projections

The following declarations are structural, identical to the bounded Process-facing owner contracts. Type imports may use the owner's documented type entry after packaging; a test substitute can implement these structural declarations independently. No host-written policy, storage, retry or domain adapters.

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
```

#### Identity

```ts
export type ProcessIdentityStanding = { actor: ProcessSourceRef; kind: 'person' | 'service'; active: boolean;
  groups: readonly { ref: ProcessSourceRef; active: boolean; direct: boolean; owner: boolean }[];
  personalGroup?: ProcessSourceRef }
export type ProcessScopeIdentity = { scope: ProcessSourceScope; active: boolean; authorityAnchor?: ProcessSourceRef;
  personalOwner?: ProcessSourceRef }
export interface ProcessIdentityFacet<E> {
  qualifyScope(c: ProcessBindingCall<E>): Promise<ProcessQualification<ProcessScopeIdentity>>
  qualifyPrincipal(c: ProcessBindingCall<E>, principal: ProcessSourceRef): Promise<ProcessQualification<ProcessIdentityStanding>>
  qualifyGroup(c: ProcessBindingCall<E>, group: ProcessSourceRef): Promise<ProcessQualification<{ active: boolean; ownScope: ProcessSourceScope; membersEligible: boolean }>>
}
```

Project getIdentityDirectoryQuery, getIdentityStandingQuery and current authorised directory/governance facts. The tenant-wide anchor is the exact independently established founding/root group of that tenant, not guessed from an arbitrary group or used as source ownership. A personal context verifies the unique permanent group, owner and home scope (null tenant only if truly installation-personal). No permissions or membership invented; groups and member eligibility are qualified; ambiguous/absent/inactive references refuse affected use. Revalidate before any role change.

#### Authorisation

```ts
export type ProcessAccessActor = { principal: ProcessSourceRef; kind: 'person' | 'service'; assurance: 'aal1' | 'aal2';
  phishingResistant: boolean; authenticatedAt: string; phishingResistantAt: string | null; session: string }
export type ProcessAccessDecision = { outcome: 'allow' | 'deny' | 'step-up' | 'unavailable'; allowed: boolean;
  obligations: readonly string[]; requiredAssurance?: { level: 'aal1' | 'aal2'; phishingResistant: boolean; maxAgeSeconds?: number } }
export type ProcessPermissionRegistration = { name: string; description: string; risk: 'low' | 'medium' | 'high' | 'critical'; effect: 'view' | 'change';
  scopes: readonly ProcessSourceScope['kind'][]; publicEligible: false; guestEligible: false }
export interface ProcessAuthorisationFacet<E> {
  decideProcess(c: ProcessBindingCall<E>, input: { actor: ProcessAccessActor; permission: string; resource: ProcessSourceRef; facts: Readonly<Record<string,string|number|boolean|null>> }): Promise<ProcessQualification<ProcessAccessDecision>>
  listProcessScopes(c: ProcessBindingCall<E>, input: { permission: string; cursor?: string; limit: number }): Promise<ProcessQualification<{ scopes: readonly ProcessSourceScope[]; resources: readonly ProcessSourceRef[]; nextCursor: string | null }>>
  registerProcessPermissions(c: ProcessBindingCall<E>, definitions: readonly ProcessPermissionRegistration[]): Promise<ProcessQualification<{ registered: true }>>
}
```

The additive projected source decision uses the existing access evaluator, permission registration and visible-group/grant queries, preserving native step-up and obligations. For tenant scope the actual tenant-qualified root/founding anchor is checked, and permission must expressly cover the source's tenant-wide resource; no inherited access. For installation-personal use Domain 3 owner personal-group route and current standing, never Domain 2. For tenant personal scope check sole permanent member, no delegation. For installation scope use real Domain 2 authority. For explicit authorised cross-tenant participation preserve actual target scope and verified grant. Actor in input is independently authenticated; a service can only perform registered workload operations, not human decisions. Candidate scopes/refs are necessary not sufficient; item permission and source role/participation evaluated by owner on each use. Cursor bound to caller/scope/permission and coverage; refuse partial if complete list unavailable. Register only the declared Process permission catalogue; no wildcards, default role or implicit grant. Native Scope and decide signatures unchanged.

#### IAMIntegration

```ts
export interface ProcessIamFacet<E> {
  resolveProcessCaller(c: ProcessBindingCall<E>): Promise<ProcessQualification<ProcessAccessActor>>
  decideProcess(c: ProcessBindingCall<E>, input: { actor: ProcessAccessActor; permission: string; resource: ProcessSourceRef; facts: Readonly<Record<string,string|number|boolean|null>> }): Promise<ProcessQualification<ProcessAccessDecision>>
}
```

This is the suite's protected caller-resolution/access-decision contribution for Process. It resolves Authentication and Identity standing and calls the Authorisation ProcessAuthorisationFacet.decideProcess unchanged; the decision shape is identical to that owner. Independent incoming caller and workload verification, exact tenant anchor or personal group, actual Domain 2 installation versus Domain 3 use, current assurance and purpose; reject guest, public, break-glass, unsupported standing and ambiguity. No role, approval, access or tenant fabricated, preserve deny/step-up/unavailable and obligations. Does not claim full legacy suite reconciliation or replace ScopedIAM.

#### Configuration

```ts
export type ProcessSettingKey = 'maxStages'|'maxRequirementsPerStage'|'maxOpenInstances'|'maxReturnsPerStage'|'maxRequestBytes'|'maxTextChars'|'maxDocumentBytes'|'maxExportRows'|'exportExpiryMinutes'|'dueSoonHours'|'maintenanceIntervalSeconds'|'retryMaxAttempts'|'retryMaxDelaySeconds'|'closedInstanceRetentionDays'|'receiptRetentionDays'|'workspaceEnabled'
export type ProcessSettings = { [K in Exclude<ProcessSettingKey,'workspaceEnabled'>]: number } & { workspaceEnabled: boolean }
export interface ProcessConfigurationFacet<E> {
  resolveProcessSettings(c: ProcessBindingCall<E>): Promise<ProcessQualification<ProcessSettings>>
}
```

Project Configuration's effective settings at installation and exact tenant scope. Group/personal-tenant use that tenant's qualified narrowing of installation; installation-personal uses only the explicitly qualified installation defaults/ceilings for this application source, never Domain 2 actor elevation. No group/account/resource override. All keys required in a complete atomic current revision; owner settings remain process.* and validated against Process declarations; no stale/partial fallback, missing or invalid value refuses affected new work. Register Process owner definitions through existing Configuration registration, not a duplicate store.

#### Audit

```ts
export type ProcessAuditCode = 'definition.changed'|'definition.published'|'definition.retired'|'definition.shared'|'definition.exchanged'|'instance.started'|'instance.controlled'|'instance.reassigned'|'instance.reopened'|'instance.migrated'|'instance.concluded'|'stage.decided'|'stage.returned'|'evidence.recorded'|'evidence.verified'|'evidence.disclosed'|'requirement.waived'|'exception.changed'|'instance.exported'|'operation.reconciled'|'disposition.applied'|'access.denied'
export type ProcessAuditAssertion = { schemaVersion: 1; sourceEventId: string; type: `process.${ProcessAuditCode}`; version: 1; action: string;
  target: ProcessSourceRef; occurrenceTime: string; observationTime: string; effectiveTime?: string;
  outcome: 'attempted'|'denied'|'authorised'|'pending'|'committed'|'failed'|'unconfirmed'; certainty: 'confirmed'|'unknown';
  policy?: ProcessSourceRef; procedure?: ProcessSourceRef; correlationId: string }
export type ProcessAuditCustody = { receipt: ProcessSourceRef; sourceEventId: string; fingerprint: string }
export interface ProcessAuditFacet<E> {
  submitProcessEvidence(c: ProcessBindingCall<E>, assertion: ProcessAuditAssertion): Promise<ProcessBindingReceipt<ProcessAuditCustody>>
  reconcileProcessEvidence(c: ProcessBindingCall<E>, input: { sourceEventId: string; fingerprint: string }): Promise<ProcessBindingReceipt<ProcessAuditCustody>>
}
```

Maps exactly to submit(event, AuditAssertion) / reconcileReceipt. Register immutable version-1 definitions for all enumerated process.* codes, allowed facts certainty and qualification refs only, derive actor, assurance, source and actual scope from verified producer, not assertion. Native scopeKind installation-system, tenant, group, personal-tenant or personal-installation as actually verified, source process. No evidence payload, reason text, file bytes or identifiers beyond bounded references. Return committed only on accepted durable custody of exact event and fingerprint; no acceptance from an acknowledgement of receipt intent. Reconcile original; gated effects pending until accepted.

#### Privacy

```ts
export type ProcessPrivacyDecision = { outcome: 'allowed'|'restricted'|'consent-required'|'denied'|'unknown'; categories: readonly string[]; conditions: readonly ProcessSourceRef[] }
export type ProcessRetention = { disposition: 'review'|'retain'|'restrict'|'anonymise'|'erase'|'unknown'; holds: readonly ProcessSourceRef[]; earliest?: string; latest?: string }
export type ProcessDispositionInstruction = { instruction: ProcessSourceRef; target: ProcessSourceRef; action: 'preserve'|'restrict'|'correct'|'anonymise'|'erase'; correction?: { field: string; value: string|number|boolean|null }; holds: readonly ProcessSourceRef[]; notBefore?: string }
export interface ProcessPrivacyFacet<E> {
  disclosure(c: ProcessBindingCall<E>, i: { resource: ProcessSourceRef; activity: ProcessSourceRef; operation: string; categories: readonly string[]; subject?: ProcessSourceRef; recipient?: ProcessSourceRef; at: string }): Promise<ProcessQualification<ProcessPrivacyDecision>>
  retention(c: ProcessBindingCall<E>, i: { resource: ProcessSourceRef; activity: ProcessSourceRef; category: string; trigger: ProcessSourceRef; subject: ProcessSourceRef; at: string }): Promise<ProcessQualification<ProcessRetention>>
  qualifyDisposition(c: ProcessBindingCall<E>, i: { instruction: ProcessSourceRef; target: ProcessSourceRef }): Promise<ProcessQualification<ProcessDispositionInstruction>>
  acknowledgeDisposition(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { instruction: ProcessSourceRef; target: ProcessSourceRef; state: 'preserved'|'restricted'|'corrected'|'anonymised'|'erased'|'held'|'pending'|'refused'|'unknown' }): Promise<ProcessBindingReceipt<{ instruction: ProcessSourceRef; target: ProcessSourceRef }>>
}
```

Project resolveDisclosure/resolveRetention and verified rights/disposition source-owner coordination. Resolve the actual authorised controller and applicable activity independently, preserve Process target scope, including personal installation, with qualified controller association. Do not infer consent from permission or legal basis from retention defaults. Complete current coverage and holds required; unknown/partial restricts disclosure and blocks disposal. Qualify exact instruction, purpose, target revision, permitted field correction and holding state; verify legal and procedural reservations before irreversible effect. Process owns enforcement of its records; Privacy records actual outcome separately, never claims erasure merely from dispatch. File custody is separately qualified by Storage. No duplicate Privacy rules or new general disposition service.

#### Policy

```ts
export type ProcessPolicyFacts = { operation: string; definition: string; category?: string; stage?: string }
export type ProcessProcedureRequirement = { requirement: ProcessSourceRef; route: ProcessSourceRef; mandatoryStages: readonly string[]; minimumQuorum?: Readonly<Record<string,number>>; distinctApprovers?: number; validUntil?: string }
export type ProcessPolicyEvaluation = { outcome: 'not-required'|'required'|'unknown'|'conflicting'; policyRevisions: readonly ProcessSourceRef[]; requirements: readonly ProcessProcedureRequirement[] }
export interface ProcessPolicyFacet<E> {
  evaluateProcess(c: ProcessBindingCall<E>, i: { definition: 'process.governed-operation'; target: ProcessSourceRef; operationKey: string; digest: string; facts: ProcessPolicyFacts }): Promise<ProcessQualification<ProcessPolicyEvaluation>>
  qualifyProcess(c: ProcessBindingCall<E>, i: { evaluation: ProcessSourceRef; target: ProcessSourceRef; operationKey: string; digest: string; facts: ProcessPolicyFacts }): Promise<ProcessQualification<ProcessPolicyEvaluation>>
}
```

Project evaluatePolicy/qualifyEvaluation using registered source definition process.governed-operation, exact typed facts and immutable OperationBinding. Resolve applicable authorities for actual source scope without flattening personal or group into an unconstrained tenant or installation rule. Complete current policy revisions, exact digest and operation, all named mandatory requirements, selectors and constraints remain bound to native policy requirement refs, no inferred not-required from missing binding; conflicting/unknown or stale refuse. Use original Policy evaluation reference for Workflow admission; Workflow resolves exact native requirements from these refs via source evidence verification, not a shortened route list. No source signature replacement.

#### Workflow

```ts
export type ProcessApprovalBinding = { requestKey: string; target: ProcessSourceRef; stageRun?: ProcessSourceRef; operationKey: string; digest: string; route: ProcessSourceRef;
  evaluation?: ProcessSourceRef; requirements: readonly ProcessSourceRef[]; participants: readonly ProcessSourceRef[] }
export type ProcessApprovalOutcome = { case: ProcessSourceRef; binding: ProcessApprovalBinding; disposition: 'approved'|'rejected'|'cancelled'|'pending'|'unknown'; qualification: 'current'|'contested'|'expired'|'unknown'; evidence: readonly ProcessSourceRef[] }
export interface ProcessWorkflowFacet<E> {
  validateRoute(c: ProcessBindingCall<E>, route: ProcessSourceRef): Promise<ProcessQualification<{ route: ProcessSourceRef; eligible: boolean }>>
  requestProcessApproval(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { binding: ProcessApprovalBinding }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
  readProcessApproval(c: ProcessBindingCall<E>, i: { case: ProcessSourceRef; expected: ProcessApprovalBinding }): Promise<ProcessQualification<ProcessApprovalOutcome>>
  withdrawProcessApproval(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { case: ProcessSourceRef; reasonCode: string }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
}
```

Map to requestApproval/getOutcome/withdrawCase and SourceBindingRegistration.verifyRequirement. Provider registration is in the actual installation/tenant realm; preserve group restrictions and actual immutable source reference; a personal scope is supported only if Workflow route, approval participants and independently checked owner authority can be represented without widening; otherwise validation refuses. Workflow's own scope is distinct from Process scope. Definition-required approvals use exact route and bound current digest; governed operations carry exact Policy evaluation and every mandatory requirement, selectors, quorum, exclusions and validity checked by native Workflow source-bound case. Process supplies read-only requirement evidence independently without calling Workflow again; use the existing complete SourceBindingRegistration.verifyRequirement signature (no parallel case engine). A case ID is not approval; qualified approved current result binds exact source/operation/stage/digest, required routes and evidence; change invalidates; pending/contested/expired/unknown holds. Withdrawal uses unfinished case only. Allow two independently qualified scope contexts only with verified source association and grant, never grant by matching IDs.

#### Task

```ts
export type ProcessTaskBinding = { requestKey: string; target: ProcessSourceRef; stageRun: ProcessSourceRef; requirement: string;
  definition: ProcessSourceRef; subject: ProcessSourceRef; accountable: ProcessSourceRef; completion: 'reported'|'verified'; due?: string }
export type ProcessTaskOutcome = { task: ProcessSourceRef; binding: ProcessTaskBinding; state: 'draft'|'open'|'inProgress'|'blocked'|'awaitingVerification'|'completed'|'cancelled'|'archived';
  qualification: 'none'|'asserted'|'selfCertified'|'verified'; cycle: number; evidence: readonly ProcessSourceRef[]; withdrawn: boolean; contested: boolean }
export interface ProcessTaskFacet<E> {
  validateTaskDefinition(c: ProcessBindingCall<E>, definition: ProcessSourceRef, qualification: 'reported'|'verified'): Promise<ProcessQualification<{ definition: ProcessSourceRef; eligible: boolean }>>
  requestWork(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { binding: ProcessTaskBinding }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
  getWorkOutcome(c: ProcessBindingCall<E>, i: { task: ProcessSourceRef; binding: ProcessTaskBinding }): Promise<ProcessQualification<ProcessTaskOutcome>>
  withdrawWork(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { task: ProcessSourceRef; binding: ProcessTaskBinding; reasonCode: string }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
}
```

The approved Task design TASK-17 defines requestWork, getWorkOutcome and withdrawWork, permission task.source:request for trusted source only, no HTTP route for these operations. Definition references are validated authorised template/requirement definitions in actual target scope; copy published template values without weakening source requirements. Group or genuine installation only; personal never. For tenant-wide Process only an explicitly qualified Task tenantWorkGroup in the same actual tenant and separately authorised source binding can be selected; unsupported or absent binding refuses. A repeated source owner/scope/requestKey returns original task, differing input refuses; original immutable source binding includes target revision and source completion requirement. Completion reported requires completed with selfCertified or verified, verified requires completed/verified with independent verifier; assertion, cancelled, reopened wrong cycle, withdrawn, contested, stale or unknown never qualifies. Withdrawal of unfinished work cancels it as withdrawn; completed work retains record and withdrawal disposition. A completed outcome is evidence only, not Process progression. Preserve existing UUID facet; this bounded Process source-work target does not claim the entire Task contract is complete.

#### Storage

```ts
export type ProcessFileFacts = { file: ProcessSourceRef; digest: string; bytes: number; mediaType: string }
export type ProcessStagedGrant = { transfer: ProcessSourceRef; grant: { url: string; method: 'PUT'; headers: Readonly<Record<string,string>>; expiresAt: string; bytes: number; digest: string } }
export type ProcessDeliveryGrant = { file: ProcessSourceRef; url: string; expiresAt: string; bytes: number; mediaType: string }
export interface ProcessStorageFacet<E> {
  beginProcessUpload(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { target: ProcessSourceRef; name: string; bytes: number; digest: string; mediaType: string }): Promise<ProcessBindingReceipt<ProcessStagedGrant>>
  claimProcessUpload(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { transfer: ProcessSourceRef }): Promise<ProcessBindingReceipt<ProcessFileFacts>>
  deliverProcessFile(c: ProcessBindingCall<E>, i: { file: ProcessFileFacts; eligibility: ProcessSourceRef }): Promise<ProcessQualification<ProcessDeliveryGrant>>
  disposeProcessFile(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { file: ProcessSourceRef; instruction: ProcessSourceRef }): Promise<ProcessBindingReceipt<{ file: ProcessSourceRef; state: 'restricted'|'completed'|'held'|'pending'|'unknown' }>>
  reconcileProcessTransfer(c: ProcessBindingCall<E>, i: { source: ProcessSourceRef; commandId: string }): Promise<ProcessBindingReceipt<ProcessFileFacts | ProcessStagedGrant | { file: ProcessSourceRef; state: 'restricted'|'completed'|'held'|'pending'|'unknown' }>>
}
```

Use the registered Storage consumer process, exact independently verified source/target scope, data region, allowance and source authority; map signUpload, claim, signDownload, remove and operationStatus. Selected Process mode requires signed staging and private protected signed delivery. Mediated-only/unsupported scope is not eligible; no arbitrary URLs, public URL, direct bucket, tokens in outputs/logs beyond authorised short-lived grant. Claim only exact staged size/media/digest and immutable reference after verified byte placement, as quarantined/unpublished evidence; no delivery until current Content Security eligibility and Process disclosure/audit authority. Preserve native transfer and original command identity on uncertainty. Disposal uses exact instruction, holds, reservations and copy status; completed only with actual qualified removal, pending/unknown/held remain so. Group/personal source retains its actual owner; verify explicit storage association and provider scope without broadening delivery.

#### ContentSecurity

```ts
export type ProcessMaterial = { file: ProcessSourceRef; digest: string; bytes: number; mediaType: string; source: ProcessSourceRef }
export interface ProcessContentSecurityFacet<E> {
  requestProcessAssessment(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { material: ProcessMaterial }): Promise<ProcessBindingReceipt<ProcessSourceRef>>
  getProcessEligibility(c: ProcessBindingCall<E>, i: { material: ProcessMaterial; assessment?: ProcessSourceRef; stage: 'evidence-acceptance'|'protected-delivery' }): Promise<ProcessQualification<{ outcome: 'eligible'|'ineligible'|'unknown'; assessment: ProcessSourceRef; digest: string }>>
}
```

Map to Content Security assessment admission and current getEligibility with exact material immutable bytes/digest/revision, actual source scope and policy. Interpret evidence-acceptance and protected-delivery through the provider's registered admission/exposure stages, only if current complete evidence covers exact intended use. Incomplete, unknown, indicator, failed detector, stale/expired or mismatched evidence never becomes eligible. No scan or file custody in Process; do not infer safety from a Storage receipt. Verify current again before protected use and respect revocation.

#### LegalCompliance

```ts
export interface ProcessLegalFacet<E> {
  qualifyProcessConstraints(c: ProcessBindingCall<E>, i: { resource: ProcessSourceRef; activity: ProcessSourceRef; operation: string; categories: readonly string[]; at: string }): Promise<ProcessQualification<{ outcome: 'permitted'|'not-applicable'|'restricted'|'held'|'unknown'; constraints: readonly ProcessSourceRef[]; holds: readonly ProcessSourceRef[] }>>
}
```

Use getQualifiedConstraints and current hold qualifications, true controller, activity, jurisdiction, actual resource and scope. No inference of no obligation from empty or stale answer; not-applicable only qualified with complete coverage. Irreversible disposition follows native legal reservation/receipt where required, with exact source fence and qualified holds; never infer erasure or transfer regulatory ownership.

#### Notifications

```ts
export interface ProcessNotificationsFacet<E> {
  submitProcessNotice(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { intent: 'assignment'|'due-soon'|'overdue'|'escalation'|'exception'|'verification-needed'|'conclusion'; target: ProcessSourceRef; recipients: readonly ProcessSourceRef[]; link: string }): Promise<ProcessBindingReceipt<{ notice: ProcessSourceRef }>>
}
```

Map to submitNotice with registered immutable Process notice definitions, exact typed source resource/revision, idempotency and source validity. Recipients are current qualified role holders, not inferred from membership, link is safe source-owned route, no evidence, free text or sensitive facts. If scope has no supported provider context (e.g. no tenant), omit only the notice, preserve Process work list. Committed means custody, no channel delivery or action inference.

#### Logging

```ts
export interface ProcessLoggingFacet<E> {
  submitProcessDiagnostic(c: ProcessBindingCall<E>, i: { eventId: string; code: 'process.validation-failed'|'process.capacity-rejected'|'process.dependency-unavailable'|'process.request-retry'|'process.result-unknown'|'process.relay-lag'|'process.work-exhausted'|'process.storage-failed'|'process.invariant-failed'|'process.readiness-changed'|'process.recovery-started'|'process.recovery-completed'; operation: string; durationMs?: number; resultClass: string; occurredAt: string }): Promise<ProcessBindingReceipt<{ diagnostic: ProcessSourceRef }>>
}
```

Project LoggingService.submit/submitDurable/getReceipt with immutable registered code definitions and actual source scope, correlation, technical outcome, duration and approved severity. No evidence values, actor IDs, request payload, raw error or subject ref. Unknown or unavailable does not change Process commitment; no recursive diagnostics.

#### Observability

```ts
export interface ProcessObservabilityFacet<E> {
  recordProcessSignal(c: ProcessBindingCall<E>, i: { signal: 'open-count'|'blocked-count'|'due-age'|'relay-age'|'pending-requests'|'unknown-requests'|'exhausted-work'|'readiness'|'operation-duration'; value: number; unit: 'count'|'seconds'|'milliseconds'|'boolean'; observedAt: string }): Promise<ProcessQualification<{ accepted: boolean }>>
}
```

Uses registered Process source instruments and recorder/submitTelemetry/submitSourceHealth; only bounded declared units, qualified scope, current observed time, technical health/counters, no identifiable source data or business result. If privacy or provider scope prevents disclosure, reject/drop and mark optional technical mode degraded; no fabricated health.

#### MessageQueue

```ts
export type ProcessCommittedEvent = { schemaVersion: 1; eventId: string; source: 'process'; type: string; resource: ProcessSourceRef; revision: string; effectiveAt: string; recordedAt: string; correlationId: string; causationId?: string; state?: string }
export interface ProcessMessageQueueFacet<E> {
  handoffProcessEvent(c: ProcessBindingCall<E>, event: ProcessCommittedEvent): Promise<ProcessBindingReceipt<{ eventId: string }>>
  reconcileProcessEvent(c: ProcessBindingCall<E>, i: { eventId: string; source: ProcessSourceRef }): Promise<ProcessBindingReceipt<{ eventId: string }>>
}
```

Map to MqService.handoff/reconcileCustody using the registered Process source-owned immutable outbox claim MqSourceClaimPort, validated event catalogue and exact source sequence/identity. Scope mapping only when independently qualified, no widening into unrelated group/installation. No private table access, facts/evidence/reason/personal details. Provider custody accepted only after durable exact handoff; duplicates same event, out-of-order reconciled, retry same identity, unavailable/unknown retained in Process outbox; no business effect from transport.

#### Search

```ts
export interface ProcessSearchFacet<E> {
  publishProcessProjection(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { resource: ProcessSourceRef; title: string; state: string }): Promise<ProcessBindingReceipt<{ projection: ProcessSourceRef }>>
  withdrawProcessProjection(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { resource: ProcessSourceRef }): Promise<ProcessBindingReceipt<{ resource: ProcessSourceRef }>>
}
```

Use existing source-registration/index-projection for authorised minimal Process definition and instance titles/ref/state. Verify scope and exact source revision, query access at index and current Process permission on opening. Restriction/withdrawal/disposal invalidate projection; late events must not resurrect; stale or unknown not authoritative. No evidence, reason, personal detail, private terms or general full-text engine in Process. If scope cannot be supported, omit discovery, native authorised filtering remains.

### Target composition and presentation boundary

```ts
export interface PgConnection {
  query(text: string, values?: readonly unknown[]): Promise<{ rows: readonly Record<string, unknown>[]; rowCount: number | null }>
  release(): void
}
export interface PgPool { connect(): Promise<PgConnection> }
// Provider bindings retain the exact provider-owned public signatures identified above.
// A selected provider must be validated against its named compatibility version.
export type ModeSelection = { approvals: boolean; tasks: boolean; uploads: boolean;
  scheduler: boolean; queue: boolean; notices: boolean; discovery: boolean; workspace: boolean }
export type ChooserRequest = { scope: Scope; purpose: string; type?: { owner: string; type: string };
  current?: Ref; signal?: AbortSignal }
export type Chooser = (request: ChooserRequest) => Promise<Ref | null>
export type WorkspaceSelection = { enabled: false } | {
  enabled: true; choosePersonOrGroup: Chooser; subjectChoosers: Readonly<Record<string,Chooser>>;
  referenceChoosers: Readonly<Record<string,Chooser>>; basePath?: string }
export type PolicySelection<P> = { kind: 'no-policy-source-applies' } | { kind: 'bound'; provider: P }
export type RequiredProviderKey = 'iam-integration' | 'identity' | 'authorisation' | 'clock' | 'configuration' | 'audit' | 'privacy' | 'cryptographic' | 'uuid-generator' | 'error-normalisation'
export type OptionalProviderKey = 'workflow' | 'task' | 'storage' | 'content-security' | 'legal-compliance' | 'scheduler' | 'message-queue' | 'notifications' | 'logging' | 'observability' | 'search' | 'theme-manager' | 'ui'
export interface ProcessClockBinding<E> {
  clock: Pick<ReturnType<typeof import('@nuxt-layers/clock/core').createRequiredClock>,
    'now'|'read'|'parse'|'isValid'|'add'|'compare'|'resolveLocal'|'toZone'|'toInstant'|'isValidTimeZone'|'serialise'>
  qualifyTime(c: ProcessBindingCall<E>, reading: string): Promise<ProcessQualification<{ instant: string; synchronised: true }>>
}
export interface ProcessCryptoBinding<E> {
  service: Pick<typeof import('@nuxt-layers/cryptographic'),
    'discoverProfiles'|'generateDigest'|'verifyDigest'|'encrypt'|'decrypt'|'encodeValue'|'decodeValue'>
  policy: import('@nuxt-layers/cryptographic').Policy
  keyProvider: import('@nuxt-layers/cryptographic').KeyProvider
  resolveProtection(c: ProcessBindingCall<E>, input: { purpose: 'cursor'; resource: ProcessSourceRef }):
    Promise<ProcessQualification<{ protection: Extract<import('@nuxt-layers/cryptographic').Protection, { mode: 'direct' }>;
      recovery: Extract<import('@nuxt-layers/cryptographic').Recovery, { mode: 'direct' }>;
      profile: 'cose-a256gcm-direct-v1' }>>
}
export interface ProcessSchedulerBinding<E> {
  service: Pick<import('@nuxt-layers/scheduler/core').SchedulerService,'registerContribution'|'reconcileContributions'>
  resolveContext(c: ProcessBindingCall<E>): Promise<ProcessQualification<import('@nuxt-layers/scheduler/core').Context>>
}
export type ProviderBindings<E> = Readonly<{
  'iam-integration': ProcessIamFacet<E>; identity: ProcessIdentityFacet<E>;
  authorisation: ProcessAuthorisationFacet<E>; clock: ProcessClockBinding<E>;
  configuration: ProcessConfigurationFacet<E>; audit: ProcessAuditFacet<E>; privacy: ProcessPrivacyFacet<E>;
  cryptographic: ProcessCryptoBinding<E>;
  'uuid-generator': Pick<typeof import('@nuxt-layers/uuid-generator'),'generateUuid'>;
  'error-normalisation': Pick<typeof import('@nuxt-layers/error-normalisation'),'normaliseError'>;
  workflow?: ProcessWorkflowFacet<E>; task?: ProcessTaskFacet<E>; storage?: ProcessStorageFacet<E>;
  'content-security'?: ProcessContentSecurityFacet<E>; 'legal-compliance'?: ProcessLegalFacet<E>;
  scheduler?: ProcessSchedulerBinding<E>; 'message-queue'?: ProcessMessageQueueFacet<E>;
  notifications?: ProcessNotificationsFacet<E>; logging?: ProcessLoggingFacet<E>;
  observability?: ProcessObservabilityFacet<E>; search?: ProcessSearchFacet<E>;
  'theme-manager'?: { compatibility: 1; layer: '@nuxt-layers/theme-manager'; vocabulary: 'SemanticPresentationTheme' };
  ui?: { compatibility: 1; layer: '@nuxt-layers/ui' };
}>
export interface ProcessComposition<E> {
  database: { runtime: PgPool; migration: PgPool; diagnostic: PgPool }
  providers: ProviderBindings<E>
  policy: PolicySelection<ProcessPolicyFacet<E>>
  evidenceSources: Readonly<Record<string,EvidenceSource<E>>>
  modes: ModeSelection
  workspace: WorkspaceSelection
}
export interface ProcessHandle<E> {
  operations: ProcessOperations<E>
  handlers: ProcessHandlers<E>
  http: (request: Request, event: E, scope: Scope) => Promise<Response>
  start(): Promise<void>
  stop(): Promise<void>
  readiness(): Promise<{ ready: boolean; reasons: readonly string[] }>
  dueWork: ProcessDueWorkFacet
  reportingSource: import('@nuxt-layers/reporting/contracts').ReportSource
}
export declare function composeProcess<E>(options: ProcessComposition<E>): Promise<ProcessHandle<E>>
```

Required keys cannot be absent. A selected optional provider must be present and compatible; the Policy declaration is explicit and an unknown bound source refuses governed operations. Required unavailable dependencies make readiness false; a mode unsupported for the actual scope refuses the specific definition or operation. Production composition cannot accept test doubles; isolated substitutes are explicitly selected through test-only composition.

Clock uses the provider-required instance, never the default system time. qualifyTime is the host's Infrastructure-owned independent time-quality evidence, not a Clock export. Supply a verified synchronised reading matching the exact serialised instant, current scope and operation deadline; Process checks freshness and revalidates before commitment. No fallback. Cryptographic uses native Context and Authority.check under current IAM permission, exact purpose and scope, canonical UTF-8 JCS bytes with sha256-v1 and sha256-hex, or cose-a256gcm-direct-v1 with a qualified direct data-key reference for protected cursors. The standalone wrap/unwrap profile is not an envelope-encryption substitute. resolveProtection selects qualified opaque key references and profile only; it does not perform encryption, change authority or select business outcomes. Process constructs the authenticated context from the actual scope, purpose, cursor kind, filter, snapshot and expiry; invalid authentication, expired cursor or wrong context refuses. Use the existing native UUID and Error Normalisation binding. Scheduler resolveContext establishes the actual Scheduler context for the registered Process workload; Process builds native contributions itself, with the preserved due-work eligibility, result and fence. Theme Manager and UI fields are feature-selection declarations only: compose their existing public Nuxt layer and compatible published theme/runtime and controls; no new presentation API, no Theme Manager changes, workspace disabled if incompatible. No runtime import of Reporting is required; the reportingSource is a structurally compatible, owner-supplied source contribution.

The single call validates scopes, registration, required bindings, mode consistency and source ownership; registers permissions, settings, policy definition, handlers, help and messages; and returns an HTTP adapter and lifecycle hooks. start completes initial checks and recovery before readiness; stop is idempotent and releases or completes claims. The host may mount the optional default Nuxt layer with presentation enabled and configured base path (default /process); no host-owned Process rules. The raw Request adapter handles only /api/process paths, never establishes caller identity from the request payload.

### Existing due-work and allocation compatibility

The original scoped due-work and UUID interfaces are preserved in the final compatibility section. Their Scope and Context declarations are local to that facet (not the broader Process root Scope or Context). Use the existing Scheduler source-owned Contribution mapping without widening the original supported installation/tenant task scopes; Process checkpoints verify the actual affected resource context separately.

## 5. Dependencies and composition

Apply Persistence, Installation Architecture and ADR-0012 DEP-01–08. The dependency graph is acyclic: Workflow, Task, Policy and source domains never require Process to answer a request that Process makes of them. Composition rejects any selected set of optional modes whose providers would in turn require Process.

| Provider: public contract | Required | Purpose and behaviour when unavailable |
|---|---|---|
| IAM Integration: caller-resolution, access-decision-port | Yes | Refuse protected operations |
| Identity: directory-query | Yes | Validate assignees and owners; refuse binding changes and hold group actions |
| Authorisation: access-scope-query | Yes | Constrain lists; refuse queries |
| Clock: current-time, temporal-arithmetic, temporal-validation, time-zone-interpretation | Yes | Refuse time-dependent transitions; no local fallback |
| Configuration: effective-settings | Yes | Refuse new work when required settings are invalid |
| Audit: evidence-intake | Yes | Hold gated operations; queue other evidence |
| Privacy: disclosure-constraint, retention-coordination | Yes | Restrict disclosure and disposal when unknown |
| Cryptographic: content-digests, authenticated-encryption, cryptographic-profiles | Yes | Refuse publication, bindings and cursors |
| UUID Generator: generate-uuid; Error Normalisation: normalise-error | Yes | Refuse creation; use the generic safe error |
| Policy: policy-evaluation | When a policy source is bound | Refuse governed operations |
| Workflow: approval-case, approval-outcome | For approval requirements and governed operations | Publication refused if unselected; open requirements stay unmet |
| Task: task-definition, task-completion, task-verification | For task requirements in installation, authorised group or tenant-wide with separately qualified same-tenant work group | Publication/adoption refused for unsupported tenant-wide or personal source work; unfinished requests may be withdrawn; completed evidence is requalified |
| Storage: staged-transfer, file-delivery, file-deletion; Content Security: assessment-request, eligibility | For document upload | References still usable; uploads unavailable |
| Legal Compliance: qualified-constraint | When a legal constraint applies | Hold affected operations when unknown |
| Scheduler: schedule-registration, occurrence-dispatch | Optional | Own maintenance handles due work |
| Message Queue: message-handoff | Optional | Outbox retained; queries unaffected |
| Notifications: notice-intake | Optional | Work list remains; no delivery claimed |
| Logging: diagnostic-intake; Observability: signal-intake | Optional | Bounded local health counters |
| Search: source-registration | Optional | Native filtering remains |
| Theme Manager: effective-theme; UI: component-library | For the workspace | Headless operation unaffected |

Reporting, Help, Localisation, Project, Checkout and source domains consume or contribute through public contracts without becoming Process prerequisites. Temporal Gateway is not used directly; Scheduler may use it.

One composition operation takes the scoped database connection, the providers above, the Policy declaration, evidence sources and workspace selection (with the host's choosers, §6.5); registers permissions, the policy definition, settings, handlers, help and messages; and returns typed operations, the HTTP adapter and lifecycle hooks within ADR-0012's 50-line host limit. The host adds no process rules, stores or mappings.

Process needs a durable transactional database (the PostgreSQL 18 baseline) with separate migration, runtime and diagnostic roles; it owns its schema, migrations, storage register and restore verification. Recovery targets are a 15-minute recovery point and 60-minute recovery time where the selected infrastructure supports them. A missing store means not ready; memory is never a substitute. Readiness is separate from liveness. Status shows open and blocked counts, oldest due and relay age, pending and unknown provider requests, exhausted work, and recovery position.

Preferred internal libraries, subject to current licence, security and compatibility checks, are XState v5 for transition evaluation and Ajv for definition schemas. Neither is part of the public contract.

## Client and server functions

### Target TypeScript surface

All declarations in this section are intended exports of the package root. They describe the target, not executable code. The optional layer uses the same service. Identifier aliases are opaque strings, never credentials. All read models are immutable projections; omitted protected fields are not empty values. Decimal values are canonical decimal strings (no exponent, finite precision and scale declared by the field); dates and instants are validated by Clock. References are owner-qualified, not dereferenceable URLs.

```ts
export type Id = string
export type Key = string
export type Instant = string
export type DateOnly = string
export type Revision = number
export type Scope =
  | { installationId: Id; kind: 'installation' }
  | { installationId: Id; kind: 'tenant'; tenantId: Id }
  | { installationId: Id; kind: 'group'; tenantId: Id; groupId: Id }
  | { installationId: Id; kind: 'personal'; tenantId: Id | null; groupId: Id }
export type Ref = { owner: string; type: string; id: Id; scope: Scope; revision?: string }
export type ProcessRef = Ref & { owner: 'process'; revision: string }
export type VersionRef = ProcessRef & { type: 'definition-version' }
export type Context<E> = { event: E; scope: Scope; purpose: string;
  correlationId: Id; deadline: Instant; signal?: AbortSignal }
export type Command = { commandId: Id }
export type Change = Command & { expectedRevision: Revision }
export type WithId = { id: Id }
export type Reason = { reason: string }
export type PageRequest = { cursor?: string; limit?: number }
export type Page<T> = { items: readonly T[]; nextCursor: string | null;
  asOf: Instant; completeness: 'complete' | 'partial'; limitations: readonly string[] }
export type Interval = { from: Instant; to: Instant } // [from,to)
export type Value = boolean | number | string | Ref
export type Values = Readonly<Record<Key, Value>>
export type Field =
  | ({ kind: 'boolean' } & FieldBase)
  | ({ kind: 'integer'; min?: number; max?: number } & FieldBase)
  | ({ kind: 'decimal'; precision: number; scale: number; min?: string; max?: string } & FieldBase)
  | ({ kind: 'text'; maxChars?: number } & FieldBase)
  | ({ kind: 'choice'; choices: readonly Key[] } & FieldBase)
  | ({ kind: 'date' | 'instant' } & FieldBase)
  | ({ kind: 'reference'; owner: string; type: string } & FieldBase)
export type FieldBase = { key: Key; title: string; required: boolean; confidential?: boolean }
export type Operand = { kind: 'start'; field: Key } |
  { kind: 'data'; stage: Key; requirement: Key; field: Key } |
  { kind: 'decision'; stage: Key } | { kind: 'literal'; value: Value }
export type Condition =
  | { op: 'eq' | 'ne' | 'lt' | 'le' | 'gt' | 'ge'; left: Operand; right: Operand }
  | { op: 'in'; left: Operand; values: readonly Value[] }
  | { op: 'all' | 'any'; terms: readonly Condition[] }
  | { op: 'not'; term: Condition }
export type Period = { kind: 'elapsed'; seconds: number } |
  { kind: 'calendar-days'; days: number; timeZone: string }
export type RoleDefinition = { key: Key; name: string; initiatorMayChoose: boolean;
  defaultAssignees?: readonly Ref[] }
export type RequirementBase = { key: Key; title: string; guidance?: string;
  contributorRole: Key; mandatory: boolean; waivable: boolean; verifierRole?: Key; validity?: Period }
export type Requirement = RequirementBase & (
  { kind: 'confirmation' } |
  { kind: 'data'; fields: readonly Field[] } |
  { kind: 'document'; permittedTypes: readonly string[] } |
  { kind: 'source'; owner: string; factType: Key; expected: Values } |
  { kind: 'approval'; route: Ref } |
  { kind: 'task'; definition: Ref; completion: 'reported' | 'verified' } |
  { kind: 'process'; definition: VersionRef; result: 'completed' | 'failed' | 'cancelled' | 'withdrawn' } |
  { kind: 'wait'; until: { period: Period } | { fact: Key } })
export type Stage = { key: Key; name: string; guidance?: string; after: readonly Key[];
  condition?: Condition; role: Key; requirements: readonly Requirement[];
  completion: 'automatic' | 'manual'; decisions: readonly { key: Key; title: string; result: 'continue' | 'fail'; excludeInitiator?: boolean }[];
  returnTargets: readonly Key[]; returnLimit: number; due?: Period; escalationRole?: Key; lapse?: Period }
export type DefinitionContent = { name: string; description?: string; category?: string;
  subjectTypes: readonly { owner: string; type: string }[];
  startSources: readonly ({ kind: 'person' } | { kind: 'service'; owner: string })[];
  multiplicity: 'single-open' | 'multiple'; roles: readonly RoleDefinition[];
  startFacts: readonly Field[]; stages: readonly Stage[]; due?: Period; retentionClass?: Key }
export type Finding = { path: string; code: ProcessErrorCode; severity: 'error' | 'warning'; parameters?: Readonly<Record<string,string>> }
export type Validation = { valid: boolean; digest?: string; findings: readonly Finding[]; draftRevision: Revision }
export type DefinitionSummary = { ref: ProcessRef; key: Key; name: string; category?: string;
  latestVersion?: number; hasDraft: boolean; state: 'draft' | 'published' | 'retired';
  allowedActions: readonly OperationName[] }
export type Definition = DefinitionSummary & { content: DefinitionContent; version?: number; digest?: string;
  lifecycle: 'draft' | 'validated' | 'published' | 'superseded' | 'retired'; adoptionSource?: VersionRef;
  publication?: { at: Instant; actor: Ref }; validation?: Validation }
export type Offer = { ref: ProcessRef; version: VersionRef; recipients: readonly Ref[]; allTenants: boolean }
export type DefinitionSelector = { id: Id; selection: 'draft' | number }
export type DefinitionFilter = PageRequest & { key?: Key; namePrefix?: string; category?: string; offered?: boolean;
  state?: DefinitionSummary['state']; sort?: 'key' | 'name' }
export type Difference = { path: string; kind: 'added' | 'removed' | 'changed'; before?: Value; after?: Value }
export type Preview = { stages: readonly { stage: Key; applicability: 'applies' | 'skips' | 'blocked'; findings: readonly Finding[] }[] }
export type InstanceState = 'pending' | 'active' | 'paused' | 'completed' | 'failed' | 'cancelled' | 'withdrawn'
export type StageState = 'pending' | 'active' | 'completed' | 'skipped' | 'returned' | 'failed' | 'cancelled'
export type EvidenceState = 'offered' | 'accepted' | 'rejected' | 'withdrawn' | 'revoked' | 'expired' | 'superseded'
export type Qualification = 'current' | 'contested' | 'unknown'
export type ConditionName = 'blocked' | 'waiting' | 'overdue' | 'attention-needed'
export type StartRequest = Command & { version: VersionRef; accountableOwner: Ref;
  subject: Ref | { owner: 'process'; type: 'process.case'; title: string };
  sourceCorrelationKey?: string; facts: Values; bindings: Readonly<Record<Key, readonly Ref[]>>;
  title?: string; businessReference?: string; due?: Instant; predecessor?: ProcessRef }
export type InstanceSummary = { ref: ProcessRef; version: VersionRef; title?: string; subject: Ref;
  accountableOwner: Ref; state: InstanceState; qualification: Qualification;
  conditions: readonly { kind: ConditionName; reason: string; stage?: Key; requirement?: Key }[];
  startedAt: Instant; updatedAt: Instant; due?: Instant; allowedActions: readonly OperationName[] }
export type InstanceFilter = PageRequest & { definition?: Id; version?: number; state?: InstanceState;
  condition?: ConditionName; qualification?: Qualification; stage?: Key; owner?: Ref; assignee?: Ref; subject?: Ref;
  businessReference?: string; titlePrefix?: string; started?: Interval; updated?: Interval; due?: Interval;
  sort?: 'due' | 'updated' | 'started' | 'title'; direction?: 'asc' | 'desc' }
export type Assignment = { role: Key; assignee: Ref; from: Instant; to?: Instant; reason?: string }
export type RequirementTarget = { runId: Id; requirement: Key }
export type RequirementView = { key: Key; state: 'needed' | 'met' | 'waived' | 'waiting' | 'contested';
  evidence: readonly ProcessRef[]; waiver?: ProcessRef; providerRequest?: Ref; allowedActions: readonly OperationName[] }
export type StageRun = { ref: ProcessRef; stage: Key; sequence: number; state: StageState;
  activatedAt?: Instant; due?: Instant; lapse?: Instant; completedAt?: Instant; decision?: Key;
  actor?: Ref; contested: boolean; requirements: readonly RequirementView[] }
export type Instance = InstanceSummary & { facts?: Values; stages: readonly StageRun[];
  assignments: readonly Assignment[]; exceptions: readonly ExceptionRecord[]; outcome?: Outcome }
export type EvidenceInput = { kind: 'confirmation'; confirms: true } |
  { kind: 'data'; values: Values } | { kind: 'document'; reference: Ref } |
  { kind: 'earlier'; evidence: ProcessRef }
export type Evidence = { ref: ProcessRef; instance: ProcessRef; target: RequirementTarget; kind: Requirement['kind'];
  status: EvidenceState; values?: Values; reference?: Ref; contributor: Ref; verifier?: Ref;
  sourceRevision?: string; observedAt: Instant; validUntil?: Instant; reason?: string }
export type SourceFact = { issuer: Ref; subject: Ref; factType: Key; values: Values; reference: Ref;
  revision: string; observedAt: Instant; validUntil?: Instant }
export type SourceObservation = { status: 'current'; fact: SourceFact } |
  { status: 'not-current' | 'not-found' | 'unavailable'; code: string }
export interface EvidenceSource<E> {
  describe(): Promise<readonly { factType: Key; version: number; fields: readonly Field[]; scopes: readonly Scope['kind'][] }[]>
  verify(context: Context<E>, subject: Ref, factType: Key, reference?: Ref): Promise<SourceObservation>
}
export type ExceptionKind = 'blocker' | 'dispute' | 'missing-evidence' | 'revoked-evidence' | 'unfilled-role' | 'integration-failure'
export type Severity = 'low' | 'medium' | 'high' | 'critical'
export type ExceptionRecord = { ref: ProcessRef; instance: ProcessRef; kind: ExceptionKind; severity: Severity;
  stage?: Key; requirement?: Key; description?: string; assignee?: Ref; blocking: boolean;
  state: 'open' | 'acknowledged' | 'resolved'; raisedAt: Instant; reason?: string }
export type Outcome = { ref: ProcessRef; instance: ProcessRef; subject: Ref; version: VersionRef;
  disposition: 'completed' | 'failed' | 'cancelled' | 'withdrawn'; qualification: Qualification;
  decisions: readonly { stage: Key; run: ProcessRef; decision: Key; actor?: Ref }[];
  requirements: readonly { target: RequirementTarget; status: 'met' | 'waived' | 'contested'; evidence: readonly ProcessRef[] }[];
  unresolvedExceptions: readonly ProcessRef[]; effectiveAt: Instant; recordedAt: Instant; supersedes?: ProcessRef }
export type HistoryItem = { ref: ProcessRef; type: string; actor: Ref; at: Instant; reason?: string;
  target: ProcessRef; auditCustody: 'pending' | 'accepted' | 'unknown'; evidence?: readonly ProcessRef[] }
export type WorkItem = { instance: ProcessRef; stage: Key; requirement?: Key;
  kind: 'supply' | 'verify' | 'decide'; title: string; due?: Instant; action: OperationName }
export type Mapping = { stages: Readonly<Record<Key, Key | null>>;
  requirements: Readonly<Record<string, { stage: Key; requirement: Key } | null>>;
  roles: Readonly<Record<Key, Key | null>> }
export type MigrationSelection = { from: VersionRef; to: VersionRef; mapping: Mapping;
  instances: readonly { id: Id; expectedRevision: Revision }[] }
export type MigrationEffect = { instance: ProcessRef; status: 'eligible' | 'refused';
  carried: readonly RequirementTarget[]; reconfirm: readonly RequirementTarget[]; findings: readonly Finding[] }
export type MigrationPreview = { digest: string; effects: readonly MigrationEffect[] }
export type JobState = 'pending' | 'running' | 'completed' | 'partial' | 'failed' | 'unknown'
export type MigrationJob = { ref: ProcessRef; state: JobState; results: readonly { instance: ProcessRef; receipt: Receipt<InstanceSummary> }[] }
export type PortableReference = { mappingKey: Key; owner: string; type: string }
export type Portable<T> = T extends Ref ? PortableReference : T extends readonly (infer U)[] ? readonly Portable<U>[] : T extends object ? { [K in keyof T]: Portable<T[K]> } : T
export type PortableDefinition = { schemaVersion: 1; content: Omit<Portable<DefinitionContent>, 'roles'> & { roles: readonly Omit<Portable<RoleDefinition>, 'defaultAssignees'>[] } }
export type ReferenceMapping = Readonly<Record<string, Ref>>
export type UploadOffer = { ref: ProcessRef; expiresAt: Instant; transfer: Ref;
  method: 'PUT'; deliveryUrl: string; headers: Readonly<Record<string,string>>; bytes: number; digest: string }
export type FileDelivery = { reference: Ref; mediaType: string; bytes: number; expiresAt: Instant; deliveryUrl: string }
export type ExportJob = { ref: ProcessRef; state: JobState | 'expired'; format: 'json' | 'csv';
  asOf?: Instant; expiresAt?: Instant; rowCount?: number; omissions: readonly string[];
  content?: string }
export type Measure = { key: string; group: string; value: number | null; unit: 'count' | 'seconds' | 'ratio';
  denominator: number; coverage: 'complete' | 'partial' | 'suppressed'; unknownCount: number }
export type Measures = { period: Interval; asOf: Instant; measures: readonly Measure[] }
export type OperationalStatus = { ready: boolean; live: boolean; openCount: number; blockedCount: number;
  oldestDueAgeSeconds: number | null; oldestRelayAgeSeconds: number | null;
  pendingRequests: number; unknownRequests: number; exhaustedWork: number; recoveryPosition?: Ref;
  work: Page<{ ref: ProcessRef; kind: string; state: 'pending' | 'failed' | 'unknown'; ageSeconds: number }> }
export type DispositionResult = { target: ProcessRef; state: 'preserved' | 'restricted' | 'corrected' | 'anonymised' | 'erased' | 'held' | 'pending' | 'refused' | 'unknown'; reasonCode?: ProcessErrorCode }
export type ProcessErrorCode = `process.${ErrorSuffix}`
export type Failure = { code: ProcessErrorCode; category: 'invalid' | 'unauthenticated' | 'forbidden' |
  'not_found' | 'conflict' | 'unavailable' | 'throttled' | 'internal'; messageKey: ProcessErrorCode;
  parameters?: Readonly<Record<string,string>>; correlationId: Id; retryAfterSeconds?: number }
export type Read<T> = { status: 'ok'; value: T; asOf: Instant } |
  { status: 'refused' | 'unavailable'; error: Failure } |
  { status: 'pending'; awaiting: 'audit'; reference: Ref }
export type Receipt<T> = { commandId: Id; correlationId: Id } & (
  { status: 'committed'; resource: ProcessRef; revision: Revision; value: T } |
  { status: 'pending'; resource?: ProcessRef; revision?: Revision; awaiting: 'procedure' | 'audit' | 'provider'; reference: Ref } |
  { status: 'refused'; error: Failure } |
  { status: 'unknown'; error: Failure; reconciliation: Ref })
```

All keys in a definition are tokens, unique in their declared namespace, stable after publication. Use lower-case ASCII letters, digits, dots, underscores and hyphens, 1–128 characters; numeric revisions are positive safe integers. Text is bounded by settings. Non-integer numbers are not decimal values; no implicit coercion, arbitrary expressions, executable content or unbounded arrays. Optional properties are omitted when absent, not set to null, except where a type expressly permits null. For definition export, strip or replace local references with portable mapping keys; import must resolve those keys and never copy people or scope-specific references. Provider-specific protected file delivery must use the actual Storage delivery grant: the URL field is an authorised short-lived delivery representation, never an arbitrary external URL. A provider unable to produce this representation leaves the upload mode unavailable.

### Operations

The generic service has exactly the following operations. The operation-name type is the union of the keys of ProcessOperations. Each method is asynchronous; reads use Read and commands use Receipt, except the ordered independent batch. Command inputs include the exact operation-specific fields below, caller context is supplied separately. Existing resource IDs in command inputs refer to the same owner scope; expectedRevision applies to the affected aggregate (definition or instance), not a foreign provider.

```ts
export interface ProcessOperations<E> {
  listDefinitions(c: Context<E>, i: DefinitionFilter): Promise<Read<Page<DefinitionSummary>>>
  getDefinition(c: Context<E>, i: DefinitionSelector): Promise<Read<Definition>>
  compareVersions(c: Context<E>, i: WithId & { left: number | 'draft'; right: number | 'draft' }): Promise<Read<readonly Difference[]>>
  createDefinition(c: Context<E>, i: Command & { key: Key; content: DefinitionContent }): Promise<Receipt<Definition>>
  saveDraft(c: Context<E>, i: Change & WithId & { content: DefinitionContent }): Promise<Receipt<Definition>>
  deleteDraft(c: Context<E>, i: Change & WithId): Promise<Receipt<ProcessRef>>
  validateDefinition(c: Context<E>, i: Change & WithId): Promise<Receipt<Validation>>
  previewDefinition(c: Context<E>, i: DefinitionSelector & { facts: Values }): Promise<Read<Preview>>
  publishDefinition(c: Context<E>, i: Change & WithId & { validationDigest: string }): Promise<Receipt<Definition>>
  retireDefinition(c: Context<E>, i: Change & WithId & Reason): Promise<Receipt<DefinitionSummary>>
  setOffer(c: Context<E>, i: Change & WithId & { version: number; recipients: readonly Ref[]; allTenants: boolean }): Promise<Receipt<Offer>>
  adoptDefinition(c: Context<E>, i: Command & { offeredVersion: VersionRef; key: Key }): Promise<Receipt<Definition>>
  exportDefinition(c: Context<E>, i: WithId & { version: number }): Promise<Read<PortableDefinition>>
  importDefinition(c: Context<E>, i: Command & { key: Key; bundle: PortableDefinition; mapping: ReferenceMapping }): Promise<Receipt<Definition>>
  startInstance(c: Context<E>, i: StartRequest): Promise<Receipt<InstanceSummary>>
  startInstances(c: Context<E>, i: { starts: readonly StartRequest[] }): Promise<readonly Receipt<InstanceSummary>[]>
  listInstances(c: Context<E>, i: InstanceFilter): Promise<Read<Page<InstanceSummary>>>
  getInstance(c: Context<E>, i: WithId): Promise<Read<Instance>>
  getHistory(c: Context<E>, i: WithId & PageRequest & { type?: string; period?: Interval }): Promise<Read<Page<HistoryItem>>>
  listWork(c: Context<E>, i: PageRequest & { subject?: Ref; due?: Interval; kind?: WorkItem['kind'] }): Promise<Read<Page<WorkItem>>>
  getOutcome(c: Context<E>, i: WithId & { expectedSubject: Ref }): Promise<Read<Outcome>>
  assignRole(c: Context<E>, i: Change & WithId & Reason & { role: Key; assignees: readonly Ref[] }): Promise<Receipt<InstanceSummary>>
  transferOwner(c: Context<E>, i: Change & WithId & Reason & { owner: Ref }): Promise<Receipt<InstanceSummary>>
  submitEvidence(c: Context<E>, i: Change & WithId & { target: RequirementTarget; evidence: EvidenceInput }): Promise<Receipt<Evidence>>
  withdrawEvidence(c: Context<E>, i: Change & WithId & Reason): Promise<Receipt<Evidence>>
  beginUpload(c: Context<E>, i: Change & WithId & { target: RequirementTarget; file: { name: string; mediaType: string; bytes: number; digest: string } }): Promise<Receipt<UploadOffer>>
  completeUpload(c: Context<E>, i: Change & WithId & { transfer: Ref }): Promise<Receipt<Evidence>>
  verifyEvidence(c: Context<E>, i: Change & WithId & { decision: 'accept' | 'reject'; reason?: string }): Promise<Receipt<Evidence>>
  getEvidence(c: Context<E>, i: WithId): Promise<Read<Evidence>>
  getEvidenceContent(c: Context<E>, i: WithId): Promise<Read<FileDelivery>>
  refreshEvidence(c: Context<E>, i: Change & WithId): Promise<Receipt<Evidence>>
  submitSourceEvidence(c: Context<E>, i: Change & { instanceId: Id; target: RequirementTarget; fact: SourceFact }): Promise<Receipt<Evidence>>
  completeStage(c: Context<E>, i: Change & WithId & { stage: Key; runId: Id; decision?: Key; reason?: string }): Promise<Receipt<InstanceSummary>>
  waiveRequirement(c: Context<E>, i: Change & WithId & Reason & { target: RequirementTarget }): Promise<Receipt<InstanceSummary>>
  returnToStage(c: Context<E>, i: Change & WithId & Reason & { stage: Key }): Promise<Receipt<InstanceSummary>>
  setPause(c: Context<E>, i: Change & WithId & Reason & { paused: boolean; extensions?: readonly { runId?: Id; due: Instant }[] }): Promise<Receipt<InstanceSummary>>
  cancelInstance(c: Context<E>, i: Change & WithId & Reason): Promise<Receipt<InstanceSummary>>
  failInstance(c: Context<E>, i: Change & WithId & Reason): Promise<Receipt<InstanceSummary>>
  withdrawInstance(c: Context<E>, i: Change & WithId & Reason): Promise<Receipt<InstanceSummary>>
  reopenInstance(c: Context<E>, i: Change & WithId & Reason & { stage: Key }): Promise<Receipt<InstanceSummary>>
  listExceptions(c: Context<E>, i: PageRequest & { state?: ExceptionRecord['state']; severity?: Severity; assignee?: Ref }): Promise<Read<Page<ExceptionRecord>>>
  raiseException(c: Context<E>, i: Change & WithId & { kind: ExceptionKind; severity: Severity; stage?: Key; requirement?: Key; description: string; blocking: boolean }): Promise<Receipt<ExceptionRecord>>
  updateException(c: Context<E>, i: Change & WithId & Reason & { action: 'acknowledge' | 'assign' | 'escalate' | 'resolve'; assignee?: Ref; severity?: Severity }): Promise<Receipt<ExceptionRecord>>
  previewMigration(c: Context<E>, i: MigrationSelection): Promise<Read<MigrationPreview>>
  startMigration(c: Context<E>, i: Command & { selection: MigrationSelection; previewDigest: string }): Promise<Receipt<MigrationJob>>
  listMigrations(c: Context<E>, i: PageRequest & { definition?: Id; state?: JobState }): Promise<Read<Page<MigrationJob>>>
  getMigration(c: Context<E>, i: WithId): Promise<Read<MigrationJob>>
  exportInstances(c: Context<E>, i: Command & { filter: Omit<InstanceFilter,'cursor'|'limit'>; format: 'json' | 'csv'; purpose: string }): Promise<Receipt<ExportJob>>
  listExports(c: Context<E>, i: PageRequest): Promise<Read<Page<ExportJob>>>
  getExport(c: Context<E>, i: WithId): Promise<Read<ExportJob>>
  getMeasures(c: Context<E>, i: { period: Interval; grouping: readonly ('definition' | 'version' | 'outcome')[] }): Promise<Read<Measures>>
  getReceipt(c: Context<E>, i: WithId): Promise<Read<Receipt<unknown>>>
  getStatus(c: Context<E>, i: PageRequest & { workState?: 'pending' | 'failed' | 'unknown' }): Promise<Read<OperationalStatus>>
  reconcile(c: Context<E>, i: Command & Reason & { work: ProcessRef }): Promise<Receipt<OperationalStatus>>
  applyDisposition(c: Context<E>, i: Command & { instruction: Ref; targets: readonly ProcessRef[] }): Promise<Receipt<readonly DispositionResult[]>>
}
export type OperationName = keyof ProcessOperations<unknown>
```

The typed and HTTP operations below are a single authority boundary. Select context from authenticated server routing/session, not the JSON body. In HTTP, path parameters map to the same-named input fields (a resource parameter named :id is id; :stage is stage; :role is role). For DELETE use path and headers only. For GET encode scalar query fields by name; encode compound reference, interval or array values as percent-encoded UTF-8 JSON in the named parameter; no repeated fields. POST and PUT accept JSON of the remaining input fields. Existing headers map to commandId and expectedRevision: Idempotency-Key is a canonical UUID and If-Match is a quoted positive decimal revision, with matching body fields accepted but contradictions refused. For startInstances each item has its own UUID; the ordered response contains each receipt, not a batch-level commitment. Unknown fields or schema versions are invalid. The response for success, including a disclosure awaiting Audit custody, is the declared JSON Read or Receipt union (including ordered batch). For errors use RFC 9457 application/problem+json with type identifying the stable code, title from message key, status, code, correlationId, safe parameters and, for uncertain effects, original reconciliation reference. No success or error body may expose a protected resource reference. 202 is a pending result only, not completion. 413 is size, 429 rate, 503 includes unknown with reconciliation. Header Retry-After is emitted when safe retry time is known. No browser request supplies a trusted caller or proof of provider authority.

### Events and trusted handlers

```ts
export type ProcessEvent = { schemaVersion: 1; eventId: Id; source: 'process';
  type: EventName; aggregate: ProcessRef; revision: Revision; scope: Scope;
  effectiveAt: Instant; recordedAt: Instant; correlationId: Id; causationId: Id;
  state?: InstanceState | StageState | EvidenceState | Qualification }
export type WorkResult = { status: 'completed' | 'not-eligible' | 'retryable-failure' | 'permanent-failure' | 'unknown';
  sourceOutcomeRef?: ProcessRef; code?: ProcessErrorCode }
export interface ProcessHandlers<E> {
  processDue(c: Context<E>, input: { limit: number; occurrenceId?: Id }): Promise<WorkResult>
  relayCommitted(c: Context<E>, input: { limit: number }): Promise<WorkResult>
  receiveSourceChange(c: Context<E>, input: { eventId: Id; reference: Ref; revision: string }): Promise<WorkResult>
  receiveProviderOutcome(c: Context<E>, input: { eventId: Id; request: Ref; revision: string }): Promise<WorkResult>
  verifyProcedureEvidence: import('@nuxt-layers/workflow').SourceBindingRegistration['verifyRequirement']
}
```

The closed event and error identifiers are:

```ts
export type EventName = 'process.definition.published' | 'process.definition.retired' | 'process.definition.offer-changed' | 'process.instance.started' | 'process.instance.state-changed' | 'process.instance.concluded' | 'process.instance.reopened' | 'process.instance.qualification-changed' | 'process.instance.migrated' | 'process.stage.activated' | 'process.stage.completed' | 'process.stage.returned' | 'process.stage.overdue' | 'process.requirement.changed' | 'process.assignment.changed' | 'process.exception.raised' | 'process.exception.resolved' | 'process.disposition.completed'
export type ErrorSuffix = 'invalid-input' | 'invalid-definition' | 'invalid-mapping' | 'invalid-import' | 'limit-exceeded' | 'unauthenticated' | 'denied' | 'assurance-required' | 'separation' | 'not-assignee' | 'scope-invalid' | 'not-found' | 'stale-revision' | 'duplicate-command' | 'instance-exists' | 'state-invalid' | 'version-retired' | 'return-not-permitted' | 'requirements-unmet' | 'evidence-stale' | 'assignee-ineligible' | 'procedure-required' | 'procedure-invalid' | 'policy-unavailable' | 'source-unavailable' | 'provider-unavailable' | 'time-unavailable' | 'settings-unavailable' | 'audit-unavailable' | 'identity-unavailable' | 'store-unavailable' | 'content-rejected' | 'rate-limited' | 'outcome-unknown' | 'internal'
```

 The provider's Workflow SourceBindingRegistration.verifyRequirement signature is retained unchanged for verifyProcedureEvidence; it verifies only the current exact binding, qualified independent policy evidence or confirmed absence and has no mutation or Workflow callback. Each handler has registered workload authority, deadline, bounded batch and same original identity; no public route. Abort before known commitment releases the claim; after uncertain commitment reconcile the original receipt, never signal rollback. A caller disconnect does not cancel accepted durable business work.

## 3. Public interfaces

### 3.1 Common semantics

Operations are asynchronous, server-side, framework-independent and accept trusted context from the host, never client-supplied identity or assurance. Mutations take a command UUID and, for existing records, the expected revision. They return a receipt: command, resource, revision, state, correlation and result `committed`, `pending` (a named procedure, evidence capture or provider result is outstanding), `refused` or `unknown`. A pending command takes effect only when what it awaits is confirmed and its authority and preconditions still hold. A committed receipt proves only Process's own commitment.

HTTP paths are relative to `/api/process` and apply the same validation, permissions and invariants as typed calls. Commands accept `Idempotency-Key` and `If-Match`; conflicts with body values are invalid. Status: 201 committed creation; 200 success; 202 pending; 400 or 422 invalid; 401; 403; 404 absent or undisclosable; 409 conflict; 413; 429; 503 unavailable or unknown with a reconciliation reference. Errors use RFC 9457 safe projections. GET never changes business state. Unknown fields and unsupported schema versions are refused.

Lists require an authorised scope, offer only declared exact, range and prefix filters, stable sorting with an identifier tie-break, pages of 1–100 (default 50) and opaque cursors bound to caller, scope and filters. Results state the as-of instant and completeness. Instance filters are definition, version, state, condition, outcome qualification, stage, owner, assignee, subject, business reference, title prefix and date ranges; sorting is by due, updated or started time or title.

### 3.2 Operations and HTTP mapping

| Typed operation | Method and path | Permission | Input → output |
|---|---|---|---|
| listDefinitions | GET /definitions | process.definition:view | Filters, including offered → summaries, available actions |
| getDefinition | GET /definitions/:id | process.definition:view | Version or draft → content, lifecycle, provenance |
| compareVersions | GET /definitions/:id/comparison | process.definition:view | Two versions or draft → structured differences |
| createDefinition | POST /definitions | process.definition:edit | Context, key, initial content → draft |
| saveDraft | PUT /definitions/:id/draft | process.definition:edit | Revision, content → draft |
| deleteDraft | DELETE /definitions/:id/draft | process.definition:edit | Revision → receipt |
| validateDefinition | POST /definitions/:id/validation | process.definition:edit | Draft revision → located findings, digest |
| previewDefinition | POST /definitions/:id/preview | process.definition:view | Version or draft, facts → applicable stages; no effect |
| publishDefinition | POST /definitions/:id/versions | process.definition:publish | Validated draft revision → version |
| retireDefinition | POST /definitions/:id/retirement | process.definition:publish | Revision, reason → receipt |
| setOffer | PUT /definitions/:id/offer | process.definition:share | Version, recipients or none → offer |
| adoptDefinition | POST /adoptions | process.definition:edit | Offered version, own context, key → draft |
| exportDefinition | GET /definitions/:id/export | process.definition:view | Version → portable JSON |
| importDefinition | POST /imports | process.definition:edit | JSON, context, reference mapping → draft or findings |
| startInstance | POST /instances | process.instance:start | Start request (§2.3) → instance receipt |
| startInstances | POST /instance-batches | process.instance:start | 1–100 independent starts → ordered receipts |
| listInstances | GET /instances | process.instance:view | §3.1 filters → summaries |
| getInstance | GET /instances/:id | process.instance:view | ID → stages, requirements, blockers, assignments, allowed actions |
| getHistory | GET /instances/:id/history | process.instance:view | Cursor, filters → attributable timeline |
| listWork | GET /work | process.instance:view | Due and kind filters → caller's actionable items |
| getOutcome | GET /instances/:id/outcome | process.instance:view | Expected subject → outcome and current qualification |
| assignRole | PUT /instances/:id/roles/:role | process.instance:manage | Assignees, reason → receipt |
| transferOwner | POST /instances/:id/owner | process.instance:manage | New owner, reason → receipt |
| submitEvidence | POST /instances/:id/evidence | process.instance:contribute | Requirement; values, reference or earlier evidence → evidence |
| withdrawEvidence | POST /evidence/:id/withdrawal | process.instance:contribute | Reason → receipt |
| beginUpload | POST /instances/:id/uploads | process.instance:contribute | Requirement, file metadata → bounded staged transfer |
| completeUpload | POST /uploads/:id/completion | process.instance:contribute | Transfer result → offered evidence, pending safety check |
| verifyEvidence | POST /evidence/:id/verification | process.instance:verify | Accept or reject, reason → receipt |
| getEvidence | GET /evidence/:id | process.evidence:view | ID → protected values and provenance |
| getEvidenceContent | GET /evidence/:id/content | process.evidence:view | Purpose → authorised file delivery |
| refreshEvidence | POST /evidence/:id/refresh | process.instance:contribute | Revision → current source observation |
| submitSourceEvidence | POST /source-evidence | process.evidence:submit_source | Authenticated fact, binding, revision → receipt |
| completeStage | POST /instances/:id/stages/:stage/completion | process.instance:progress | Run, decision, reason → receipt |
| waiveRequirement | POST /instances/:id/waivers | process.instance:waive | Requirement, reason → receipt |
| returnToStage | POST /instances/:id/return | process.instance:manage | Target stage, reason → receipt |
| setPause | PUT /instances/:id/pause | process.instance:manage | Paused or resumed, reason, extensions → receipt |
| cancelInstance | POST /instances/:id/cancellation | process.instance:manage | Reason → receipt |
| failInstance | POST /instances/:id/failure | process.instance:manage | Reason → receipt |
| withdrawInstance | POST /instances/:id/withdrawal | process.instance:start | Initiator or source only, reason → receipt |
| reopenInstance | POST /instances/:id/reopening | process.instance:correct | Stage, reason → receipt |
| listExceptions | GET /exceptions | process.instance:view | State, severity, assignee filters → exceptions |
| raiseException | POST /instances/:id/exceptions | process.instance:contribute | Kind, target, description, blocking → receipt |
| updateException | POST /exceptions/:id | process.instance:manage | Acknowledge, assign, escalate or resolve, reason → receipt |
| previewMigration | POST /migration-previews | process.instance:manage | Versions, mapping, selection → per-instance effects |
| startMigration | POST /migrations | process.instance:manage | Accepted preview → job |
| listMigrations | GET /migrations | process.instance:manage | Definition, state filters → jobs in the caller's scope |
| getMigration | GET /migrations/:id | process.instance:manage | Job → progress and per-instance results |
| exportInstances | POST /exports | process.instance:export | Bounded query, format, purpose → export job |
| listExports | GET /exports | process.instance:export | Caller's own unexpired export jobs → summaries |
| getExport | GET /exports/:id | process.instance:export | Job → status and authorised JSON or CSV |
| getMeasures | GET /measures | process.report:view | Scope, period, grouping → measures and coverage |
| getReceipt | GET /receipts/:id | Permission of the original operation | Command ID → result |
| getStatus | GET /operations | process.operations:view | Filters → readiness, lag, failed and unknown work |
| reconcile | POST /operations/reconciliations | process.operations:reconcile | Work reference, reason → receipt; no business decision |
| applyDisposition | POST /dispositions | process.disposition:apply | Verified instruction, targets → per-target result |

A list, count or export includes only what the caller may view. `allowedActions` is advice; each operation authorises again. There is no bulk stage completion, waiver or cancellation.

Server-only handlers, with registered service identity and no HTTP route, are `processDue`, `relayCommitted`, `receiveSourceChange`, `receiveProviderOutcome` (Workflow, Task, Storage and safety results, always rechecked with the provider) and `verifyProcedureEvidence` (§2.7).

### 3.3 Supplied ports

A source domain implements the **evidence source** port for each fact type it offers: `describe()` returns versioned fact types, value shapes and the permitted scopes; `verify(context, subject, factType, reference?)` returns current, not-current, not-found or unavailable, with value, revision, observed time and validity. It may also push changes through `submitSourceEvidence`. The owner supplies the implementation; the host only binds it. Missing or unverifiable bindings prevent publication or block the requirement. External systems reach Process only through a domain owner or an Integrations-backed evidence source; Process has no provider connector.

### 3.4 Events, portability and reporting

Committed events use the common event envelope, version 1, source `process`: `definition.published`, `definition.retired`, `definition.offer-changed`, `instance.started`, `instance.state-changed`, `instance.concluded`, `instance.reopened`, `instance.qualification-changed`, `instance.migrated`, `stage.activated`, `stage.completed`, `stage.returned`, `stage.overdue`, `requirement.changed`, `assignment.changed`, `exception.raised`, `exception.resolved` and `disposition.completed`, each prefixed `process.`. They carry identifiers, revision, scope, state, correlation and causation, never facts, evidence values, reasons or personal details. The outbox preserves per-aggregate order; delivery through Message Queue is at least once; consumers deduplicate, detect gaps by revision and confirm by query. Without Message Queue, queries remain authoritative.

Definition export is versioned UTF-8 JSON of behaviour and text, without tenant identifiers, people, offers or instances. Every local reference is replaced by a portable owner/type and symbolic mappingKey; repeated references share a key. Default role assignees are omitted (never exported as person identities). Import rejects missing, extra or wrong-type mappings and resolves current local authority before creating a draft. Import treats it as untrusted, requires local mapping of roles, routes, source types and child definitions, and creates a draft only. Instance export is a purpose-limited snapshot: JSON keeps history and provenance; CSV gives summaries, neutralises formulae and states omissions. Instances cannot be imported; recovery uses owner restore.

Measures are instances by definition, version and outcome; open, blocked and overdue counts; cycle time and stage duration, with paused time shown separately; due-date attainment; returns, waivers, exceptions and contested outcomes. Each states period, denominator, snapshot time, coverage and unknowns, respects scope and suppresses identifying small groups. Optional Reporting consumes this source contract; optional Search receives only authorised definition and instance titles, references and state, and results are rechecked on opening.

Process implements the existing ReportSource provider interface, not a private table reader or a second reporting engine. Register sourceId 'process', projectionId 'process-measures', contractVersion '1', schemaRevision 1, retrieval 'aggregates', exact source-owned purposes and eligibilityRuleRef, no detailFields and support corrections/withdrawals true. Source partitions use the actual qualified compatible provider scope and independently authorised association; no invented group or cross-scope aggregation. Supported groupable fields definition, version and outcome (tokens or positive integer version); measure IDs instances, open, blocked, overdue, cycle-time, stage-duration, due-date-attainment, returns, waivers, exceptions and contested-outcomes. Counts use count, durations use average seconds with eligible/known/missing and denominator, attainment uses ratio with explicit denominator. Process performs authorised source-side selection, grouping and minimum cohort suppression; not-known is null, never zero. Use existing ReportSource.readSnapshot/readBatch/verifyCurrent signatures and SourcePage with one generation/cutoff, safe omissions, stable cursor, watermark and current qualification before release. Withdrawn, restricted or changed watermark refuses an outdated release; no details, evidence values or personal labels. Process's native getMeasures remains independent of Reporting. Neither owner imports the other's private code; no reverse runtime dependency.

For queue handoff the event aggregate becomes resource and revision is the decimal string of the same aggregate revision; scope remains in the resource, and all timestamps, event identity, source, type, correlation, causation and safe state are preserved. Process owns the outbox and stable duplicate handling; queue custody never establishes domain completion. Search publishes/withdraws with the exact source command and revision, and opening still uses the current authorised Process query. Privacy instruction handling qualifies the exact instruction, target, current retention/hold and selected Storage operation before acknowledging disposition; acknowledgement is not substitute for deletion or restriction evidence.

Notification intents cover assignment, due soon, overdue, escalation, exception, verification needed and conclusion, addressed to current role holders, with a safe link and no evidence. Delivery proves nothing.

### 3.5 Errors

Codes are `process.<suffix>`, with the same message key, projected through Error Normalisation schema 1. Parameters are safe field paths and tokens only. Unknown or malformed errors become a generic result with approved correlation; raw messages, stacks and protected existence are never disclosed.

| Suffix | Condition and category | Outcome and retry |
|---|---|---|
| invalid-input, invalid-definition, invalid-mapping, invalid-import | Request or content breaks a stated rule (invalid) | Refused; correct first |
| limit-exceeded | Size or capacity bound (invalid) | Refused; reduce or ask the administrator |
| unauthenticated | No trusted identity (unauthenticated) | Refused; sign in |
| denied, assurance-required, separation, not-assignee, scope-invalid | Authority or isolation rule (forbidden) | Refused; step up or obtain authority where permitted |
| not-found | Absent or concealed (not_found) | Refused; no retry |
| stale-revision, duplicate-command, instance-exists, state-invalid, version-retired, return-not-permitted, requirements-unmet, evidence-stale, assignee-ineligible | Current state forbids the change (conflict) | Refused; reload and correct |
| procedure-required | Current qualified approval absent (conflict) | Pending or refused; follow the named request |
| procedure-invalid | Unbound, expired, revoked or replayed proof (forbidden) | Refused; obtain fresh approval |
| policy-unavailable, source-unavailable, provider-unavailable, time-unavailable, settings-unavailable, audit-unavailable, identity-unavailable, store-unavailable | Required dependency cannot answer (unavailable) | Refused or pending as stated; retry with the same command |
| content-rejected | File fails safety eligibility (invalid) | Refused; supply another file |
| rate-limited | Request rate exceeded (throttled) | Refused; retry after delay |
| outcome-unknown | Commitment uncertain (unavailable) | Unknown; reconcile the same command |
| internal | Unexpected failure (internal) | Qualified certainty; reconcile before retry |

## 2. Functional design and lifecycle

### 2.1 Ownership contexts and sharing

Every definition and instance has exactly one owner context, fixed by trusted server context and never changed by moving a person or reparenting a group.

| Context | Owner | Typical use |
|---|---|---|
| Installation | The installation | Platform-wide templates and the operator's own processes |
| Tenant | The tenant | Tenant-wide processes |
| Group | One group within a tenant | An organisation's or department's processes |
| Personal | A person's personal group, within a tenant or the installation's personal context | Private checklists and cases |

Tenant-wide protected authority uses the independently qualified actual tenant and its founding/root group anchor, without changing ownership or granting group authority. Installation-personal means the permanent Domain 3 personal group without a tenant, never Domain 2. No context inherits access from another. There is no anonymous or public access. Public participation, such as a complaint from a visitor, is received by the responsible domain or host, which starts an instance with its service identity.

An instance always runs in the same context as its definition version. Definitions cross contexts only by **adoption**: the source owner offers a published version to named tenants, groups or people, or to all tenants for an installation definition; an authorised recipient copies it into their own context. Each recipient scope is authorised separately, and an offer discloses only the offered version. The copy records source definition and version. Later source versions are advertised to adopters but never applied automatically. Withdrawing an offer stops new adoption and does not alter copies. No instance, assignment, evidence or participant travels with a definition.

A participant from outside the owning tenant needs an explicit cross-tenant grant from Authorisation. They see only the assigned instance, limited to the stages and fields their role uses.

### 2.2 Definitions (PROC-02, PROC-05)

A definition has one editable draft and numbered immutable published versions: draft → validated → published → superseded or retired. Saving a draft invalidates its validation. Publication creates the next version and supersedes the previous one for new starts. Retirement stops new starts; existing instances continue. A draft may be deleted; a published version remains while any instance or retention obligation refers to it.

A version declares:

- name, description, category, permitted subject types, permitted start sources (people, or named source owners) and whether one subject may have only one open instance or several;
- roles, such as case handler or reviewer, that each instance binds to people or groups, each with optional default assignees and a statement of whether the initiator may choose them;
- typed start facts;
- stages and their requirements; and
- an optional instance due period and retention class.

A **stage** has a key, name, guidance, prerequisite stages (`after`), an optional applicability condition, a responsible role, zero or more requirements, automatic or manual completion, optional decision choices, permitted return targets with a return limit, and optional due, escalation-role and lapse settings.

A **requirement** has a key, title, guidance, contributor role, whether it is mandatory or waivable, whether another person must verify it and in which verifier role, an optional validity period and one kind:

| Kind | Satisfied by |
|---|---|
| confirmation | An attributable attestation by the contributor |
| data | Valid values for declared fields: boolean, integer, decimal, text, choice, date, instant or scoped reference |
| document | An uploaded file or an owner-qualified file or record reference |
| source | A current qualified fact of a declared type from a named domain owner, matching declared expected values |
| approval | A current qualified Workflow approval on a named route |
| task | A Task completion, reported or verified as declared |
| process | A linked instance of another published definition concluding with a declared result |
| wait | An elapsed period from stage activation, or arrival of a declared date fact |

Approval, wait and process requirements cannot be verified by hand. Approval requirements are never waivable.

Stages form an acyclic graph through `after`. Stages whose prerequisites are met run in parallel; a stage with several prerequisites waits for all of them. Conditions express choices. They use only start facts, data fields and decisions from preceding stages, with equality, ordering, membership, all, any and not. A missing or wrongly typed value blocks evaluation, including under negation. Repetition happens only through an authorised, bounded **return**.

Validation rejects unknown or duplicate keys, cycles, unreachable stages, conditions that read later or unknown values, no entry stage, an unbound role, a return target that is not a predecessor, mandatory requirements that could never be satisfied, unavailable selected providers, referenced definitions that are unpublished, recursive or nested more than five deep, and limits in Settings and §2.10. Task requirements are rejected at definition validation, publication and adoption for personal ownership. Tenant-wide ownership is supported only when the referenced Task definition's actual group scope is the explicitly authorised same-tenant Task tenantWorkGroup, independently qualified at publication, start and request; retain the actual Process tenant source and owner, never convert them to a group or installation. Otherwise reject publication/adoption or retain the unmet requirement as a blocker. Workflow must retain the exact resource and its scope, including when it uses a parent registration realm. Document uploads use the signed transfer capability only; unsupported transfer admission refuses. A version has at most 20 roles and 50 start facts, and a data requirement at most 50 fields. Preview takes example facts and returns the stages that would apply, without creating anything.

### 2.3 Instances and states (PROC-03, PROC-07)

A manual process with no domain subject uses the built-in subject type `process.case`: Process issues the subject identifier and the starter only names it, so the title is then required. Starting requires a published version, owner context, accountable owner (person or group), subject reference and revision where the subject is versioned, initiating source, typed facts and role bindings. A title, business reference and due instant are optional. An initiator binds only roles the definition lets them choose; defaults or a manager fill the others. A source may supply a correlation key. Process verifies the version, scope, source, facts and bindings, then creates the instance and activates its entry stages atomically. A repeated start with the same command or source correlation returns the original instance. Where the definition permits one open instance per subject, a second start is refused with the existing reference only if the caller may see it. Starting never proves the subject's domain state.

| State | Meaning | Permitted next states |
|---|---|---|
| pending | Accepted, awaiting a governed procedure required before it may start | active, cancelled, withdrawn |
| active | Stages may progress | paused, completed, failed, cancelled, withdrawn |
| paused | Progress stopped by an authorised person; evidence may still be received | active, cancelled, withdrawn |
| completed | Every applicable stage completed | active, by reopening |
| failed | Ended unsuccessfully by a decision, lapse or authorised failure | active, by reopening |
| cancelled | Stopped by process authority | none |
| withdrawn | Taken back by the initiator or source | none |

**Blocked**, **waiting**, **overdue** and **attention needed** are derived conditions with reasons, not states. Cancelled and withdrawn instances are never reopened; a new linked instance may be started. Cancellation and withdrawal require a reason. Failure, cancellation and withdrawal close open stages, request withdrawal of outstanding approval, task and child work, and do not reverse anything another owner has committed. A pending instance whose required procedure is refused is cancelled.

Stage runs are pending, active, completed, skipped, returned, failed or cancelled. A stage activates when all its prerequisites are completed or skipped and its condition is true; it is skipped when the condition is false; it remains pending and blocks the instance when the condition cannot be evaluated.

### 2.4 Evidence and progression

Each submission is a new evidence record: offered, accepted, rejected, withdrawn, revoked, expired or superseded. It is accepted immediately when no verification applies, otherwise after an eligible person other than the contributor verifies it. Earlier evidence may be offered again and is checked as new. Rejection needs a reason. Contributors may replace or withdraw their own evidence while its stage run is active; history is retained. A document is accepted only after its safety eligibility is confirmed.

Source facts arrive from an authenticated source service or are fetched through the source's evidence port. Process checks issuer, scope, subject, fact type, revision order and validity. An older revision never replaces a newer one. A client-entered statement about another owner's fact is only a confirmation or document, never a source fact.

A requirement is satisfied by current accepted evidence or a waiver. An approval is requested only when the stage's other mandatory requirements are satisfied, so that approvers decide on the complete evidence. It binds a digest of the instance, stage run, subject revision and accepted evidence; any change invalidates it and requires a new request. A task is requested when its stage activates. A child instance starts in the same context and is linked; its failure or cancellation leaves the requirement unmet and raises an exception.

A stage completes only when every mandatory requirement is satisfied and, immediately before commitment, source facts, approvals, task receipts, validity periods and any governing requirement are still current. Automatic completion applies only to a stage with no decision choices. Manual completion records the actor and chosen decision. A decision choice either continues the process or fails it. A definition may exclude the initiator from a decision. The instance completes when every stage is completed or skipped.

A waiver needs a waivable requirement, a reason and an authorised person who is neither the initiator nor a contributor to that requirement. It cannot waive a policy, legal, privacy or security condition.

When accepted evidence is later revoked, superseded or expires:

- in an active stage, the requirement becomes unmet;
- in a completed stage of an open instance, Process does not rewind automatically. It marks the completion contested, raises an exception and prevents further stage completion until new evidence, a permitted waiver or a return resolves it;
- in a concluded instance, the outcome becomes **contested** until reopened and concluded again.

**Return** reopens a declared earlier stage with a reason. It marks that stage run and every dependent run returned, withdraws their outstanding requests and starts fresh runs. Earlier evidence stays in history and may be reattached only if still current and re-accepted; approvals are never reused. **Reopen** applies the same rule to a completed or failed instance, preserves the earlier outcome as superseded and requires that records have not been disposed of.

**Outcome** records disposition, definition version, stage decisions, satisfied, waived and contested requirements, unresolved exceptions, evidence references, effective and recorded times, and revision. Its current qualification is current, contested or unknown. Consumers must check qualification when they use it, and apply their own rules before committing anything.

### 2.5 Ownership of work, timing and exceptions

Role bindings and the accountable owner may be changed by a manager with a reason. A binding names a person or group in the permitted context; a group binding allows any current member holding the required permission to act, and the actual person is recorded. When a bound person or group loses standing, the role becomes unfilled, the instance needs attention and no replacement is inferred. Membership alone never permits action.

Due, escalation, wait, lapse and evidence-expiry instants are calculated at activation or acceptance and stored with their calculation basis. Periods are elapsed durations or calendar days in a named time zone; business-day calendars are not supported. Overdue work is flagged, escalated to the declared role and notified; it never completes or fails anything. Only a declared lapse or an authorised command fails an instance. Pausing does not extend deadlines unless the manager records an explicit, reasoned extension; a lapse falling within a pause is assessed on resumption. All instants are rechecked on every consequential command, whether or not scheduled work has run.

An exception records kind (blocker, dispute, missing evidence, revoked evidence, unfilled role, integration failure), severity (low, medium, high or critical), affected stage or requirement, description, assignee and state open, acknowledged or resolved. Participants may raise one. A blocking exception prevents the affected stage from completing. Resolution needs a reason and, for system-raised exceptions, removal of the cause or an authorised disposition. Acknowledgement is not resolution.

### 2.6 Version migration

Instances keep their version. A manager may migrate selected open instances to a later published version of the same definition. A mapping states the fate of every changed or removed stage, requirement and role. Preview reports, per instance, what carries over, what must be reconfirmed, new work and reasons for refusal. Completion carries over only where the mapped requirement is no weaker: same kind, no new verification, no tighter value or validity rule. Otherwise it must be satisfied again. Migration is a durable job; each instance succeeds or is refused atomically against its expected revision. It never removes history or a governing condition.

### 2.7 Governed operations

Under ADR-0018 a process rule about evidence is part of the definition; an organisation's governance rule belongs to Policy. The host composes Process with a Policy binding or an explicit declaration that no policy source applies. A missing declaration prevents readiness; an unavailable bound source is **unknown**, not absent.

With a binding, Process contributes the policy definition `process.governed-operation` (facts: operation, definition key, category and stage key) and evaluates it before publish, start, stage completion, waiver, failure, reopening and migration. Not-required proceeds at once. Required holds the command, without effect, until Workflow reports a current qualified completion bound to that operation, scope, revision and evidence digest. Process then commits it only if the actor still has authority and the preconditions still hold, and never reuses the completion; otherwise it refuses. A change of the bound revision ends the hold. Unknown or conflicting results refuse the operation. A definition cannot remove or weaken a governed condition.

For every Workflow request, including definition-declared approvals, Process implements Workflow's `procedure-requirement-evidence` source binding: it vouches for the operation and digest and reports the governing requirement, or its confirmed absence. Verification reads current state only and never calls back into Workflow or mutates an instance.

### 2.8 Information model

The logical schema is `process`. Identifiers are owner-generated UUIDs. References carry owner artefact, type, identifier, revision and scope. Revisions are positive increasing integers; instants are qualified UTC with millisecond precision; dates are ISO 8601. Every record carries installation, context kind, tenant and group identifiers where applicable, creation and update instants and actor references. Creator identity is provenance, not access.

| Model: field | Type | Required / cardinality | Meaning and constraints |
|---|---|---|---|
| Definition: key, name, description, category, owner context, adoption source, offer | Token, bounded text, context, reference, list | Key, name, context required | Key unique in context, immutable |
| Draft and Version: subject types, start sources, multiplicity, start facts, roles, stages, due period, retention class, digest, validation result, publication actor and time | Structures above | One draft at most; versions 0 to many | Version immutable; digest covers all behaviour |
| Instance: definition version, title, business reference, owner, subject, source, correlation key, facts, state, outcome qualification, due, predecessor, parent requirement | References, text, typed map, enums, instants | Version, owner, subject, source, state required | Subject reference is opaque; facts minimal and immutable |
| Assignment: role, assignee, effective period, reason | Token, principal or group reference | 0 to many per role | Current bindings unique per assignee; history retained |
| Stage run: stage, sequence, state, activation, due, lapse, completion, decision, actor, contest flag | Token, integer, enum, instants | One or more per activated stage | At most one open run per stage |
| Evidence: requirement, run, kind, values or reference, contributor, verifier, source revision, observed time, valid until, status, reason | Typed values or references | 0 to many per requirement and run | Append-only apart from status; document bytes held by Storage |
| External request: requirement, provider, provider reference, binding digest, observed status, certainty | References, enum | 0 to 1 current per requirement and run | Provider remains authoritative |
| Waiver, Exception, Migration | Target, actor, reason, proofs, times, state | 0 to many | Attributable; history never overwritten |
| Outcome: disposition and contents in §2.4 | References, enums, instants | One per conclusion | Earlier outcomes preserved |
| Receipt, due item, outbox entry, export, disposition | Command UUID, fingerprint, result, due time, attempts | As needed | Atomic with the change that creates them |

A definition has many versions; a version many instances; an instance many runs, assignments, exceptions and outcomes; a run many evidence records. All related records share one owner context. External references are checked through their owners; an unavailable reference blocks the affected operation and never cascades deletion.

### 2.9 Consistency, asynchronous work and recovery

Process commits state, revision, command receipt, due items, evidence intent and outbox together in one owner-local transaction, and holds none open across a remote call. Commands on one instance are serialised by expected revision; independent contributions to different requirements may be retried safely against the new revision. A repeated command identity with the same input returns the original receipt; different input conflicts. A lost response is reconciled by command identity.

Requests to Workflow, Task, Storage and child processes are recorded before dispatch with a stable identity, then retried with bounded exponential backoff. An uncertain result is reconciled with the provider before any repeat. Exhausted work raises an exception and stays visible.

Due work (waits, lapses, escalation, expiry, request dispatch, outbox relay, role and source revalidation, retention) is persisted. Without Scheduler, Process's own maintenance handles it at startup and at least every 60 seconds; with Scheduler, the same idempotent handlers are registered. Claims are leased and fenced. Late, repeated or missed triggers re-evaluate current state and time and apply at most one transition.

Readiness follows migration, provider checks and recovery of claims and uncertain requests. Shutdown stops admission and finishes or releases claims. After restore, current revocations, holds and erasures are reapplied and external requests reconciled before protected use; no vote, task or domain action is replayed. Additive compatible migrations preserve identifiers, pinned versions and history.

Records are kept for their retention class and applicable legal duties. Verified instructions can restrict, export, correct, anonymise or erase Process-held data, including documents through Storage. Holds prevent disposal. Where lawful, a minimal tombstone preserves identifiers, disposition and replay protection. Account, group and tenant closure follow the same verified instructions; export precedes disposal where the owner is entitled to it.

Published versions may be cached by installation, context, definition, version and digest after current authorisation; invalidation follows restriction or disposal. Access decisions, instance state, evidence currency and outcomes are never cached. A failed cache is bypassed.

### 2.10 Capacity and performance

The reference workload is 100 tenants, 500,000 retained and 50,000 open instances, 100 concurrent callers and 20 commands per second for 15 minutes. With healthy local providers, 95th-percentile list and detail responses are at most 500 ms and local command receipts at most one second, excluding human and external waits; due work is evaluated within 60 seconds. Queries are paged and indexed, workers bounded and shared fairly between scopes. At a limit Process throttles or refuses before acceptance; it never drops accepted work. Scaling adds coordinated workers over the same owner store.

## 1. Purpose and ownership

### 1.1 Problem, users and outcomes

Work such as supplier qualification, onboarding, complaint handling and change control spans people, evidence and several systems. Without one record it is tracked in messages and spreadsheets, steps are missed, rules change under work in progress and nobody can later show why a conclusion was reached. Process (PROC-01–07) provides:

| User | Outcome |
|---|---|
| Process designer | Publishes a clear, versioned process from an owned draft or an adopted template |
| Initiator or source service | Starts an instance once, against an identified subject, and follows its result |
| Participant | Sees their outstanding work, supplies evidence and records stage decisions |
| Process owner or manager | Finds blocked and overdue instances, resolves exceptions, reassigns, pauses, returns, concludes and migrates |
| Auditor or reviewer | Reconstructs the version, evidence, decisions, waivers and reversals behind an outcome |
| Operator | Diagnoses delayed work and uncertain results and recovers safely |

The artefact is a headless TypeScript capability with an optional Nuxt workspace. Both use the same operations and storage (PROC-04). It is useful with no optional provider: manual processes with attestations, typed data, external references, timed waits and exceptions need no Workflow, Task, Scheduler or GUI.

### 1.2 Owned responsibilities (PROC-02)

Process owns process definitions and their immutable versions; instances, stage runs, requirements, evidence records and role assignments; stage decisions, waivers, exceptions, returns, reopenings and migrations; process-level outcomes; its command receipts, due work, history and outbox. It is the only authority for which stage of an instance is open and how the process concluded.

Essential functions are definition publication, instance progression, evidence, timing, exceptions, outcomes, history and export. Templates shared between contexts, approval, assigned-task, source-fact, document-upload, governed-policy, notification, discovery and workspace modes are optional and explicitly selected.

A process conclusion never proves that a payment, contract, employment decision, stock movement, access grant, credential or other domain result has happened. Where a process depends on such a result, it records the owner's qualified fact as evidence.

| Responsibility outside Process | Owner |
|---|---|
| Domain subjects, transactions, eligibility and final results | Originating domain capability |
| Human approval routes, votes, quorum, delegation and approval evidence | Workflow |
| Individually accountable work, progress and verification | Task |
| Bodies of work, milestones, budgets and milestone acceptance | Project |
| Technical due-time execution and retries | Scheduler |
| Governed policy records and evaluation | Policy |
| Technical setting custody | Configuration |
| Identities, groups, tenants, sign-in, assurance, roles and grants | IAM suite |
| File bytes and file safety | Storage and Content Security |
| Accountable evidence custody; diagnostics; derived reports; shared discovery | Audit; Logging; Reporting; Search |
| Message transport; notice delivery; external connections | Message Queue; Notifications; Integrations |
| Routes, navigation, branding, provider selection and resources | Host application |

Process is not a general orchestration engine, script runner, approval service, task board, form builder, document repository or case-specific domain system. It runs no user-supplied code and calls no user-supplied address.

**Packaging (PROC-01).** Process is a separate package only when at least two independent consumers use it without duplicating it. Checkout (generic progression) and Project (process outcomes as gate evidence) are the intended first consumers; G3 verifies the condition. Until then a composition may embed the same public boundary.

## Permissions

## 4. Roles, permissions and data protection

### 4.1 Enforcement

Every protected operation needs a trusted caller from the IAM suite and a current Authorisation decision for the exact action, resource and context, including typed calls, HTTP, handlers, counts, exports and file delivery. Lists constrain the query to authorised scopes before paging or counting. Unknown identity, context, assurance or decision refuses the operation. Revocation applies to the next command and disclosure, and due work never restores it.

A permission is necessary, not sufficient. Process also applies participation: without `process.instance:oversee` or `process.instance:manage` for the instance or its context, a caller views only instances they own, initiated or are assigned to, and contributes, verifies or progresses only where the stage or requirement role includes them. A role binding grants no permission. Authorisation owns roles and grants; host role templates may bundle participant, designer, manager, reviewer and operator permissions.

Installation administrators manage installation definitions and technical state; they gain no access to tenant, group or personal definitions or instances. Tenant parentage, group hierarchy, ownership of the application, payment and creation grant nothing. Cross-tenant work needs a separately authorised, target-specific grant. Service identities start, supply source facts and run handlers within registered scopes; they never attest, verify, decide, waive or approve.

### 4.2 Permissions

| Permission | Purpose | Risk and constraints |
|---|---|---|
| process.definition:view | Read, preview, compare and export definitions | Low, view |
| process.definition:edit | Draft, validate, adopt and import | Medium |
| process.definition:publish | Publish and retire | High; governed procedure where required |
| process.definition:share | Offer definitions across contexts | High |
| process.instance:start | Start and withdraw own or source instances | Medium |
| process.instance:view | View participating instances, work, outcomes and exceptions | Medium, view |
| process.instance:oversee | View every instance in the granted scope without participating | High, view |
| process.instance:contribute | Supply, upload, refresh and withdraw evidence; raise exceptions | Medium; assigned role |
| process.instance:verify | Verify another person's evidence | High; independent human |
| process.instance:progress | Complete a stage and record decisions | Medium; assigned role |
| process.instance:manage | Assign, transfer, pause, return, cancel, fail, resolve exceptions, migrate | High |
| process.instance:waive | Waive a waivable requirement | High; independent human |
| process.instance:correct | Reopen a concluded instance | High |
| process.instance:export | Export instances | High; purpose required |
| process.evidence:view | Read protected evidence values and files | High, view; assigned contributors and verifiers need it only for others' evidence |
| process.evidence:submit_source | Submit owned source facts | Medium; service only, own fact types |
| process.report:view | Read scoped measures | Medium, view |
| process.operations:view | Read redacted technical status | Medium, view |
| process.operations:reconcile | Retry or reconcile technical work | High; no business effect beyond the original command |
| process.disposition:apply | Apply verified preservation or erasure instructions | Critical |

Assurance follows Authorisation's defaults and any stronger setting. All permissions exclude public and guest use.

### 4.3 Security and privacy

Untrusted inputs include clients, imports, uploaded files, source facts, provider callbacks and definition text. Validate bounded structures and references; render text safely; evaluate only the declared condition language; fetch no supplied address; protect HTTP sessions against CSRF; rate-limit each actor to 60 commands a minute and each scope to 600. File access is authorised per object and short-lived. Stores follow Security Standard §16: scoped credentials, tenant and group filtering with row-level containment, encryption, and region restrictions. No secrets are held in definitions, facts or settings.

Process holds only what progression needs. Prefer references to copies; designers can mark data fields confidential, which limits them to the contributor role and `process.evidence:view`. Special-category or regulated data needs a prior risk assessment and qualified constraint. Each purpose, lawful handling, retention, hold, subject right and jurisdictional duty is qualified by Privacy and Legal Compliance; Process enforces it and invents no legal conclusion. UK GDPR and the Data Protection Act 2018 apply to the first intended use. Process decisions about people are recorded human or declared-rule decisions that can be explained and challenged; no automated profiling is provided.

Threats covered include cross-scope disclosure through lists, counts, search, events, errors or timing; forged or replayed source facts and approvals; self-verification; substitution of evidence after approval; return or migration used to shed obligations; hostile files and imports; and resource exhaustion.

### 4.4 Audit and logging

Audit events are prefixed `process.`: `definition.changed`, `definition.published`, `definition.retired`, `definition.shared`, `definition.exchanged`, `instance.started`, `instance.controlled` (pause, cancel, withdraw, fail), `instance.reassigned`, `instance.reopened`, `instance.migrated`, `instance.concluded`, `stage.decided`, `stage.returned`, `evidence.recorded`, `evidence.verified`, `evidence.disclosed`, `requirement.waived`, `exception.changed`, `instance.exported`, `operation.reconciled`, `disposition.applied` and `access.denied`. Each gives source event identity, version, actor and assurance, action, resource and revision, scope, outcome and certainty, governing policy and procedure references, correlation and qualified time, without evidence values or free text.

Publication, sharing, waiver, reopening, migration, disposition, export and protected evidence disclosure take effect or disclose only after Audit accepts the evidence; until then they are pending. Other changes commit with durable evidence intent and are relayed until accepted. History shows custody status and never presents intent as custody.

Diagnostic codes, prefixed `process.`, are `validation-failed` and `capacity-rejected` (info), `dependency-unavailable`, `request-retry`, `result-unknown` and `relay-lag` (warning), `work-exhausted` and `storage-failed` (error), `invariant-failed` (critical), and `readiness-changed`, `recovery-started` and `recovery-completed` (info). They carry opaque correlation, operation, duration and result class only. Logging failure changes no business result and is never logged recursively.

## Screens

## 6. Presentation, help and internationalisation

The optional workspace (PROC-06) is the complete participant, designer, manager and operator surface. Apply the Presentation Standard, including UX-01–12 and its shared visual language, with the accepted Logging workspace as the primary visual reference. Colour, type and spacing come only from Theme Manager roles; controls come from UI.

### 6.1 Experience principles and usability targets

1. **Next action first.** Every screen leads with what the viewer can or must do now; history and detail follow.
2. **Self-explanatory.** Plain task language, visible labels and a one-line purpose under each heading. An unavailable action relevant to the viewer's role states why and who can act; actions outside their permissions are not shown.
3. **One primary action** per screen or panel. Secondary actions are quieter; destructive ones are set apart.
4. **Progressive disclosure.** Participants never need designer or operator concepts. Identifiers, revisions and provenance sit under "Details".
5. **Never lose work or overstate success.**

Usability targets, measured at G3 with at least five representative first-time users for each of participant, designer and manager, using no training or help page:

| Task | Target (first attempt) |
|---|---|
| Find the next assigned item and submit a confirmation or data requirement | 90% succeed; median 60 seconds |
| Start a process from a published definition | 90% succeed; median 2 minutes |
| Say why an instance is blocked and who can unblock it | 90% succeed; median 30 seconds |
| Create, validate and publish a three-stage process | 80% succeed; median 15 minutes |
| Resolve an exception or return a stage | 80% succeed; median 3 minutes |

No unresolved problem that stops a task or causes an unintended consequential action is accepted. Median ease rating for each role is at least 5 on a 7-point scale, and the owner approves visual quality.

### 6.2 Navigation and page frame

The host places one **Process** entry and optional dashboard card (my open and overdue counts) and supplies context and theme. Inside, a section navigation with icon, label and current-page indicator offers Overview, My work, Instances, Exceptions, Definitions, Migrations, Reports and Operations; only permitted sections appear. A participant lands on My work, others on Overview.

```text
Process  ·  [context name]                         [primary action]
Overview | My work | Instances | Exceptions | Definitions | …
--------------------------------------------------------------------
Page title, one-line purpose, freshness                     Help (?)
Toolbar: search, filters, sort
Content
```

Detail pages show a "back to list" link that restores the list's filters, sort and position. Filters and the selected stage are deep-linkable without protected values. The context name is always visible; changing context returns to the section's first page and clears protected state. After an action, focus stays on the affected item or moves to the next one.

### 6.3 Visual design

The look is calm and record-like: a rounded workspace on a neutral surface, content grouped in bordered panels, generous spacing between groups and compact spacing within them. Hierarchy is page title, panel heading, item title, then supporting text; only the first three use emphasis weight. Body text lines do not exceed about 80 characters. Lists use comfortable density, with a compact option for Instances, Operations and Reports. Icons accompany words and never replace them on actions or statuses. Motion is limited to brief disclosure and progress feedback and respects reduced motion.

Status is a badge with an icon and word; tone alone carries no meaning:

| Tone | Instance, stage, requirement or condition |
|---|---|
| neutral | cancelled, withdrawn, skipped, pending stage, waiting, waived |
| info | active, needed |
| notification | awaiting approval or verification, attention needed, unfilled role |
| success | completed, met |
| warning | paused, due soon, blocked, returned, contested, expired, revoked, stale, unknown |
| error | failed, overdue, rejected |

Exception severity low, medium, high and critical uses success, info, warning and error. An item shows its state badge and at most its two most urgent conditions, with "+n" revealing the rest.

Due times show relative wording ("Due in 2 days") with the exact date and zone available without hover. People show the name their owner permits, never a raw identifier.

### 6.4 Screens

| Screen and route | Content | Actions and operations |
|---|---|---|
| Overview `/process` | Counts of my work, due soon, overdue, blocked; recent conclusions | Open a filtered list; listWork, listInstances, getMeasures as permitted |
| My work `/process/work` | Actionable items | listWork and the instance actions |
| Instances `/process/instances` | Filtered, sorted, paged list | listInstances, startInstances, exportInstances, listExports, getExport |
| Start `/process/start` | Guided start | listDefinitions, getDefinition, startInstance |
| Instance `/process/instances/:id` | One case in full | All instance, evidence, exception, waiver, return, reopen and outcome operations permitted to the caller |
| Exceptions `/process/exceptions` | Open exceptions by severity, then age | listExceptions, updateException |
| Definitions `/process/definitions` | Own and offered definitions with status and version | createDefinition, adoptDefinition, importDefinition, exportDefinition, setOffer, retireDefinition |
| Designer `/process/definitions/:id` | Draft editor and versions | getDefinition, saveDraft, deleteDraft, validateDefinition, previewDefinition, compareVersions, publishDefinition |
| Migrations `/process/migrations` | Past and running jobs; new migration | listMigrations, previewMigration, startMigration, getMigration |
| Reports `/process/reports` | Measures with period, grouping, coverage and definitions | getMeasures |
| Operations `/process/operations` | Readiness, lag, failed and unknown work | getStatus, getReceipt, reconcile, applyDisposition |

**Overview** shows up to four count tiles that link to filtered lists, then "Next for you" (five items) and recent conclusions. It has no decorative charts.

**My work** groups items as Overdue, Due soon and Later. Each row reads as a sentence: the action ("Verify insurance certificate"), process and subject, stage, due time and one button. Tabs filter by All, Supply, Verify and Decide.

**Instances** is a table of title, process, subject, stage, state, owner and due; search and the most used filters are visible and others sit under "More filters". Active filters are removable chips. Selection applies only to export; starting several is a separate, previewed list entry.

**Start** has three steps with a step indicator: choose a process (search, category, description and stage summary); give details (subject, title, facts, people, due date), showing only what the definition needs; review and start. Back keeps entries. From a domain screen the subject is already filled.

**Instance** answers, in order: what is this, where is it, what is needed from me.

```text
[Title]  [state] [conditions]        Owner · Subject · Due     [More ▾]
Blocked: Insurance certificate is needed from Case handler — [name]
Stages:  ✓ Apply ─ ● Checks ─┬─ ○ Approve ─ ○ Set up
--------------------------------------------+-----------------------
Current stage: Checks            1 of 3 met | People and roles
  ● Insurance certificate  needed   [Upload] | Dates
  ✓ Company details        met      [View]   | Open exceptions (1)
  ○ Manager approval       after the others  | Outcome (when ended)
  [Complete stage]  (2 requirements remain)  |
--------------------------------------------+-----------------------
Tabs: Activity | Evidence | Exceptions | About this process
```

The stage map shows state by icon, word and position, scrolls within its own region and has an equivalent ordered list naming prerequisites; selecting a stage shows it in the stage panel. Parallel active stages appear as separate panels, the viewer's own first. Each requirement says what is needed, who supplies it and its state, expanding to guidance, evidence and history. "More" holds permitted management actions: pause, return, cancel, fail, reopen, migrate, transfer and assign.

**Exceptions** lists severity, kind, instance, stage, age and assignee. Opening one shows its cause, what it blocks and the permitted remedy beside acknowledge, assign, escalate and resolve.

**Definitions** separates "Mine" and "Offered to me". Each row shows name, category, latest version and draft marker, with Open as the action.

**Designer** edits one stage at a time:

```text
[Name]  Draft of version 3 · unsaved changes   [Save] [Preview] [Publish]
Stages (ordered list, add, move) | Selected stage
  1 Apply                        | Name, guidance, comes after, applies when
  2 Checks        ⚠ 1            | Who is responsible
  3 Approve                      | Requirements (add by kind, move, remove)
Settings: subjects, roles, facts | Completion, choices, returns, deadlines
--------------------------------------------------------------------
Problems (1): Checks has no one responsible  →  go to field
Diagram (read-only)  |  Compare versions
```

Adding a requirement starts from a plain-language choice ("Someone confirms", "Upload a document", "Get an approval") and reveals only that kind's fields. Keys are suggested from names and editable before first publication. Conditions are built from field, comparison and value selectors with a sentence preview. Rarely used settings are collapsed with their current values summarised. Saving is explicit. Publish is available for a saved draft that validates; its confirmation summarises changes and effect on new starts.

**Migrations** guides select versions, map only changed items, select instances, preview and start; the preview groups carried over, to be redone and refused, with reasons. **Reports** pairs each chart with its table, period and coverage. **Operations** lists problems first with age, affected item and the safe next step; disposition is a separately confirmed action.

### 6.5 Choosing people and subjects

The host binds to the workspace one accessible people-and-group chooser over its IAM suite and, for each domain subject type or scoped reference it offers, the owner's chooser. A chooser returns a reference only and discloses only what its owner allows the caller; Process validates the choice. Without a subject chooser that type can be started only from the domain's screen or a typed call. Without a people chooser the workspace is not ready. Headless use needs neither.

### 6.6 Journeys

| Journey | Steps and completion |
|---|---|
| Design | Create or adopt → add stages and requirements → fix listed problems → preview with example facts → save → publish (and offer). Confirmation links to Start |
| Start | Choose → details → review → start. Lands on the instance, showing who acts next |
| Supply | Open from My work at the requirement → confirm, enter, upload or link → submitted state and who acts next → offer the next item |
| Verify | See the evidence, its contributor and requirement together → accept, or reject with a reason |
| Decide | Review satisfied requirements → choose decision → confirm effect → stage completes and next stages appear |
| Unblock | Blocked banner → cause and owner → remedy (supply, assign, waive with reason, resolve) |
| Put right | Return or reopen → preview of stages that reset and evidence to reconfirm → reason → confirm |
| Manage | Pause, cancel, fail, withdraw or transfer → effect on outstanding work → reason → confirm |
| Export | Filter → Export → purpose and format → progress → download from listExports until expiry |
| Recover | Operations → failed or unknown item → receipt → reconcile → result |

A governed operation or approval shows "Awaiting approval", names the next step and links to Workflow where permitted; users may leave and return.

### 6.7 Adaptive behaviour

Layout follows the workspace's container width: narrow below 600 CSS pixels, medium 600–1,023, wide from 1,024. All sizes offer the same authorised functions.

| Element | Medium | Narrow |
|---|---|---|
| Section navigation | Wraps | Wraps as a compact labelled list |
| Tables | Lower-priority columns move into row details | Labelled cards with action last |
| Instance | Side panel moves below the stage panel | Header, blocker, current stage, then collapsed stage list, side details and tabs |
| Designer | Stage list above the editor | Stage list, then one stage on its own view with back; problems reachable from a sticky count |
| Toolbars | Wrap | Search visible; filters in a panel showing the active count |
| Forms and steps | One column | One column; "Step 2 of 3"; primary action full width |

Targets are at least 44 by 44 CSS pixels. Sticky actions never cover focused fields.

### 6.8 States, feedback and wording

Every screen distinguishes loading (layout placeholders), empty, filtered-empty, denied, unavailable, partial, stale, pending, contested and unknown. Empty states say what the area is for and offer the permitted next step:

| Where | Message and action |
|---|---|
| My work | "Nothing needs your attention." View instances |
| Instances | "No processes have been started here." Start a process |
| Filtered list | "No matches for these filters." Clear filters |
| Definitions | "No process definitions yet." Create or import |
| Exceptions | "No open exceptions." |

Field problems appear beside the field and in a linked summary, saying how to fix them. Consequential actions use a dialogue that names the item and effect, labels its button with the verb ("Cancel process", with "Keep process" to dismiss) and asks for a reason where required. No optimistic success: controls show progress, and a timeout is reconciled by command identity ("Checking whether this was saved"). A revision conflict keeps unsent input and shows what changed. Unsaved designer or evidence input is warned about before leaving. Live changes are announced and offered for refresh without moving content under the user.

The workspace meets WCAG 2.2 AA in light and dark modes. All editing and navigation works by keyboard, touch and assistive technology without drag-and-drop or a diagram.

### 6.9 Embeddable components

For domain screens, each with host-supplied context and the same checks: **work list** (optionally limited to a subject), **start form** (subject prefilled; reports the new instance), **instance view** (compact: state, blocker and current stage, with a link to the full page) and **outcome summary** (disposition, version, time and current qualification). Each has loading, denied, unavailable and empty states and owns no navigation outside itself. Source evidence submission and server handlers are headless. Settings use Configuration's screens.

### 6.10 Help

Process supplies native help under `help/` with stable `process.<topic>` identifiers: overview, contexts-and-access, designing, publishing-and-sharing, starting, my-work, evidence-and-verification, approvals-and-tasks, deadlines, exceptions, returns-and-reopening, migration, outcomes, export-and-retention, reports, operations and recovery, and errors. Every screen and error links to its topic; essential instructions stay on screen. Topics are filtered by audience; restricted guidance stays out of public bundles. Headless composition still contributes them. The root `CONTRACT.md` documents all operations, models, ports, errors, events, permissions, settings, lifecycle and a minimal consumer, sufficient without reading private source. Process owns their accuracy.

### 6.11 Internationalisation

Process owns the `process` message namespace with a complete en-GB catalogue: `process.screen.<screen>.<element>`, `process.state.<kind>.<value>`, `process.action.<operation>`, `process.requirement.<kind>`, `process.permission.<resource>.<action>`, `process.notice.<intent>`, `process.help.<topic>` and every error key. Selected BCP 47 locales fall back deterministically to en-GB; parameters are typed and bounded. Dates, numbers, plurals, lists and sorting use CLDR through `Intl`, with Clock time-zone interpretation and right-to-left layouts supported. Definition text and user entries are content in their authored language; they are not machine-translated or treated as translated evidence. Host overrides follow ADR-0011.

### Target embeddable component bindings

The optional Nuxt layer contributes these reusable Vue components, with the declared names and props; a trusted host-provided context key selects the server session, never grants rights. All operations use the shared HTTP/typed contract. Props are read-only and changes in context clear protected content. All components emit refresh-requested when stale; error receives only a safe Failure. Slots are default owner-rendered layouts, with no required host-supplied template.

| Component | Props | Events and slots |
|---|---|---|
| ProcessWorkList | contextKey: string; subject?: Ref | select-instance(ProcessRef); refresh-requested(); error(Failure); empty slot |
| ProcessStartForm | contextKey: string; subject?: Ref; definition?: VersionRef | started(Receipt<InstanceSummary>); cancel(); error(Failure); no required slot |
| ProcessInstanceView | contextKey: string; instanceId: Id; compact?: boolean (default true) | open-instance(ProcessRef); refresh-requested(); error(Failure); no required slot |
| ProcessOutcomeSummary | contextKey: string; instanceId: Id; expectedSubject: Ref | open-instance(ProcessRef); refresh-requested(); error(Failure); no required slot |

Do not issue optimistic started/completed events; pending or unknown receipt stays qualified. Accessible labels, status and errors use the Process namespace. No browser-side source evidence or privileged handler; Process provides native screens, not host reimplementation. Optional component resource entries are supplied by the layer; no private import.

## Headless surface

Every operation, handler, permission, event and lifecycle rule above is available from the same typed service without mounting Nuxt. Headless composition contributes help and messages; a host may present its own domain screens while relying on Process for every protected operation. No optional provider is required for a manual process if the installation expressly declares no policy source applies. An unavailable required service fails closed.

## You will hit this

Use expected revisions and original command IDs, recheck current evidence at commitment, and treat pending or unknown as neither success nor failure. Never infer governance, permission, domain outcome or provider delivery from a local receipt. All provider calls are independently scoped; no arbitrary URLs, public access, tenant inheritance or automatic domain action. Keep pinned versions and original history; never overwrite earlier outcome.

## Reconciliation and acceptance boundary

The approved architecture defines exact tenant-wide and installation-personal authority and the Task source-scope restriction. The owner-published bounded provider projections above preserve each existing native signature; Process uses the exact structural binding, not a replacement artefact contract or runtime reverse dependency. The owner mappings, errors, scope, currentness and qualification are normative. Project and Checkout consume the Process target operations startInstance, getInstance, getOutcome, getReceipt and submitSourceEvidence; their domain transaction or milestone remains theirs. Neither infers domain completion from a Process state or event. Reporting uses the native source contribution above, never private persistence. Theme Manager is unchanged; selected workspace requires independently accepted compatible presentation dependencies. Headless operation is independent.

Mocks reproduce the listed scoped inputs, validation, deterministic outcomes, separation of duty, duplicate/revision conflict, lifecycle, pause/lapse, provider unavailability, expiry, audit gate, outbox ordering, evidence revocation and uncertain-effect reconciliation. Only isolated test composition may substitute a port; no mock can grant production access or substitute evidence custody. Verify paired independent consumers against the owner-published target revisions. The package, deployment, G2–G4 conformance, two independent consumers and operational acceptance remain future implementation gates; target publication is not runtime evidence.

## 7. Acceptance criteria

Governing decisions are ADR-0001, 0002, 0006, 0008, 0009, 0011, 0012, 0016–0019, 0021 and 0022. BPMN 2.0.2 informs vocabulary only: no BPMN, DMN or CMMN interchange or execution conformance is provided. ISO 9001 informs controlled versions and traceability and implies no certification. Security assurance is OWASP ASVS 5.0.0 Level 2, with applicable Level 3 controls, and accessibility is WCAG 2.2 AA.

| Gate | Outcome | Acceptance condition |
|---|---|---|
| G2 | Complete implementation (§§1–6) | Every model, operation, route, permission, error, event, audit and diagnostic code, setting, handler, screen, help topic and message agrees with the root contract and storage register; no placeholder or private cross-owner access |
| G3 | Definitions (§2.2) | Draft, validate, preview, publish, offer, adopt, export and import; refuse cycles, unreachable or unsatisfiable stages, unknown values, recursion and missing providers; published versions never change |
| G3 | Start and isolation (§2.1, §2.3) | One instance per repeated start; second open instance refused where single; personal, group, tenant and installation users cannot read, count, infer or change each other's records through any operation, export, event or error; no hierarchy or operator inheritance |
| G3 | Progression (§2.3–2.5) | Parallel, conditional, skipped, decided, failed, lapsed, returned and reopened paths reach the specified states; missing facts block; concurrent completion yields one transition; paused and cancelled instances behave as stated |
| G3 | Evidence (§2.4) | Self-verification, stale source revision, unsafe file, changed evidence after approval, forbidden waiver and replayed proof are refused; revocation and expiry have the specified effect on active, completed and concluded work |
| G3 | Exceptions and migration (§2.5–2.6) | Unfilled roles and provider exhaustion become visible; blocking exceptions hold stages; migration preview matches results, never weakens a condition and preserves history |
| G3 | Governed operations (§2.7) | No binding declaration means not ready; not-required proceeds without Workflow; required, unknown, stale and conflicting results cannot be bypassed by typed or HTTP calls |
| G3 | Interfaces (§3, §4) | Typed and HTTP behaviour, permissions, errors, paging and idempotency agree for every operation; denial and assurance cases are exercised; services cannot make human decisions |
| G3 | Reliability and privacy (§2.9) | With a real database, crash, lost response, duplicate or late delivery, provider outage, restore, hold and erasure leave one consistent result, no duplicate external request and no restored revoked access |
| G3 | Performance (§2.10) | The reference workload meets the stated limits; limit and throttling behaviour is demonstrated |
| G3 | Independent consumption | A consumer using only `CONTRACT.md` runs a manual process headlessly with required providers only, within 50 lines; each optional provider works present and absent as §5 states |
| G3 | Workspace (§6) | Every journey in §6.6 passes on representative 320, 390, 768, 1024, 1440 and 1920 pixel widths and narrow containers, in light and dark, with keyboard, screen reader and touch, including loading, empty, failure, conflict and locale fallback; screens match §6.2–6.4 and §6.7–6.8, with owner visual approval |
| G3 | Usability (§6.1) | Recorded sessions meet every usability target; failures are corrected and retested |
| G3 | Package condition (PROC-01) | Two independent consumers use the public contract without duplicating process state |
| G4 | Domain cooperation | A source domain starts a process, supplies verified facts and reads a qualified outcome, then applies its own checks before committing; Process completion alone changes no domain result, Workflow decision, Task or Project milestone |
| G4 | Installation | Bootstrap does not depend on Process; scoped connections, readiness, restart, recovery and revocation are demonstrated in the composed host |

These are future implementation acceptance requirements. The reconciled target bindings are specified above; no implementation or operational acceptance is implied.

## Preserved compatibility facets

The following existing target declarations retain their original local types and semantics. Scope and Context in this subsection are local to the Scheduler facet and not the root names; ProcessDueWorkFacet is the root export referring to the facet shape.

## Due-work contribution

```ts
type Scope = {installationId:string;kind:'installation'}|{installationId:string;kind:'tenant';tenantId:string}
type Context = {scope:Scope; actor:{owner:string;type:string;id:string;scope:Scope};purpose:string;correlationId:string;deadline:string}
type MaintenanceTask = {name:string;every:number|string;run(caller:Context):Promise<MaintenanceResult>}
type MaintenanceResult = {status:'completed'|'not-eligible'|'retryable-failure'|'permanent-failure'|'unknown'; sourceOutcomeRef?:{owner:string;type:string;id:string;scope:Scope;revision?:string};code?:string}
interface ProcessDueWorkFacet { tasks: readonly MaintenanceTask[] }
```

Trusted Process composition returns the owner-scoped tasks for bounded checkpoint processing (due waits, lapses, escalation, expiry, recovery, revalidation, relay and disposition). The owner declares names, compatible handler version, permitted scopes, source eligibility and reconciliation; cadence at most 60 seconds for due maintenance, numeric seconds converted to Scheduler everyMs, explicit supported string syntax. Source-owned resolveTaskCaller checks verified scope/workload, current standing, source revision and eligibility; use Scheduler's general Contribution, stable snapshot identity and original occurrence/attempt/fence. No host business worker. Source claims and fences are independent of Scheduler lease; delayed/duplicate/missed triggers re-evaluate current Process state and apply at most one transition. Return qualified technical outcome only; unknown possible effect reconciled with original owner checkpoint. Without Scheduler native bounded maintenance at startup and at least every 60 seconds remains authoritative. No fake procedure, human attest/approval or effect from a scheduled invocation. No implementation or operational readiness is asserted by this bounded facet.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for stable owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.
