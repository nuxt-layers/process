# Process public contract — Scheduler target facet

| Item | Status |
|---|---|
| Contract | Process 1.0.0-target, scoped due-work contribution only |
| Implementation / release / verification | Not established |

The authoritative Process conceptual design in nuxt-layers/architecture (docs/capabilities/process/capability-record.md) governs all remaining interfaces. This additive bounded facet is sufficient for Scheduler/Process cooperation, not a complete Process public contract. Process owns instances, waits, lapses, checkpoints, evidence and effects; Scheduler owns execution timing and technical retries. No reverse dependency, approval or ownership transfer.

## Due-work contribution

```ts
type Scope = {installationId:string;kind:'installation'}|{installationId:string;kind:'tenant';tenantId:string}
type Context = {scope:Scope; actor:{owner:string;type:string;id:string;scope:Scope};purpose:string;correlationId:string;deadline:string}
type MaintenanceTask = {name:string;every:number|string;run(caller:Context):Promise<MaintenanceResult>}
type MaintenanceResult = {status:'completed'|'not-eligible'|'retryable-failure'|'permanent-failure'|'unknown'; sourceOutcomeRef?:{owner:string;type:string;id:string;scope:Scope;revision?:string};code?:string}
interface ProcessDueWorkFacet { tasks: readonly MaintenanceTask[] }
```

Trusted Process composition returns the owner-scoped tasks for bounded checkpoint processing (due waits, lapses, escalation, expiry, recovery, revalidation, relay and disposition). The owner declares names, compatible handler version, permitted scopes, source eligibility and reconciliation; cadence at most 60 seconds for due maintenance, numeric seconds converted to Scheduler everyMs, explicit supported string syntax. Source-owned resolveTaskCaller checks verified scope/workload, current standing, source revision and eligibility; use Scheduler's general Contribution, stable snapshot identity and original occurrence/attempt/fence. No host business worker. Source claims and fences are independent of Scheduler lease; delayed/duplicate/missed triggers re-evaluate current Process state and apply at most one transition. Return qualified technical outcome only; unknown possible effect reconciled with original owner checkpoint. Without Scheduler native bounded maintenance at startup and at least every 60 seconds remains authoritative. No fake procedure, human attest/approval or effect from a scheduled invocation. No implementation, full Process contract, or operational readiness asserted.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for stable owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.
