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
