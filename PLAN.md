# Process implementation plan

Status: public contract preparation accepted; production implementation not started.

The canonical implementation requirements are the approved Process conceptual design (the *Process design* entry in [RESOURCES.md](RESOURCES.md)) and [CONTRACT.md](CONTRACT.md), including its acceptance criteria. This plan records work and lessons; it does not amend either authority or establish another public contract.

## Contract faults found and resolved

The preparation and reconciliation work was accepted through Process PR #3, based on the approved architecture refinements in Architecture PRs #250 and #251. The following faults were in the earlier documentation and cross-artefact boundaries, not observed failures of a production Process implementation.

| Fault | Resolution and implementation safeguard |
|---|---|
| Generic provider objects and incomplete callable signatures prevented independent implementation and accurate test doubles. | Replaced them with exact typed owner-published bindings, request/response shapes, qualification, refusal and recovery behaviour. Implement the declared projections, not host-owned substitutes for provider logic. |
| Task's public contract initially lacked source admission, qualified outcome and withdrawal bindings. | Published its bounded source-work facet at Task PR #2. Admit only genuine installation or authorised group work; tenant-wide requires an explicitly qualified same-tenant group binding; personal scope is forbidden. Reject unsupported definition, publication or adoption; retain unmet blockers. |
| Tenant-wide and installation-personal authority could not consistently be represented across IAM, Identity and Authorisation. | Recognise the actual tenant and its independently established founding/root group authority anchor; installation-personal remains the permanent Domain 3 personal group. Never invent groups, widen scope or infer access from hierarchy or role. |
| Workflow registration scope, policy evaluation and evidence binding were underspecified for exact Process source resources. | Preserve exact source scope, revision, digest and mandatory requirements through owner-published policy/workflow bindings; verify current qualified procedure evidence without recursive owner calls. Pending, contested, expired or unavailable proof does not authorise progression. |
| Document transfer admission, immutable evidence custody, content eligibility and disposition were not fully reconciled. | Bind signed-only staged transfer, precise claim and protected delivery, current safety qualification and privacy/hold checks; refuse unsupported transfer modes. Storage owns bytes, Process owns evidence references. |
| Effective settings, Audit, Privacy and Legal Compliance qualifications needed explicit scope, provenance, validity and uncertainty semantics. | Use current complete qualified owner results; enforce the audit custody gate and exact source disposition; never infer permission, absence of legal constraints or completed erasure from a missing answer. |
| Optional notices, logging, observability, queue and search lacked precise Process-facing source mappings. | Publish bounded typed mappings with stable identity, current scope, minimised data and respective failure behaviour. Process retains its outbox and business state; notification delivery, technical signals and index custody are not business outcomes. |
| Clock trust, cryptographic cursor protection and portable references needed precise boundaries. | Use provider-required Clock and separately qualified time assurance; use the declared direct authenticated-encryption profile and exact canonical digest. Portable bundles use symbolic local mappings and omit person/tenant identifiers. Preserve existing Scheduler and UUID bindings. |
| Project, Checkout and Reporting lacked reconciled Process consumption/source interfaces. | Publish the bounded consumer operation selection and Reporting source projection; maintain the domain owners' own outcome and milestone decisions. No private table access, mirrored progression or reverse runtime dependency. |
| Optional workspace compatibility was not established. | Leave Theme Manager untouched. The workspace remains conditional on independently accepted compatible presentation dependencies; headless Process requires neither presentation provider. Do not claim UI runtime acceptance from this contract preparation. |

The provider and consumer PR references in [RESOURCES.md](RESOURCES.md) identify the owner-level remedies. All 23 PRs created for Process contract preparation (two architecture, 20 owner-provider/consumer, one Process) were verified merged; Process PRs #1 and #2 were already merged. The merged Process PR #3 revision is `08ca0a386652cebf66cfb8c05c78d07d4786d492`. No outstanding Process-specific architectural or inter-artefact target-contract publication issue was identified in this review.

## Implementation and acceptance

- [x] Complete and reconcile the nine root documents and declarations, local shared configuration and storage register.
- [x] Establish 55 typed operations and corresponding HTTP mappings; validate the three JSON declarations against their governing schemas.
- [x] Publish owner-facing provider bindings and downstream consumer/source bindings. Preserve existing compatible interfaces.
- [ ] Implement the mandatory headless service, scoped persistence and lifecycle, settings, evidence, permissions, errors, audit, invariants, recovery and exact provider mappings; satisfy G2.
- [ ] Implement selected optional modes only with their compatible provider contracts. Verify unsupported scope, absent or unavailable dependency, stale qualification, duplicate command and uncertain commitment; no production bypass. Verify optional workspace separately.
- [ ] Demonstrate G3 public-contract conformance with independent consumers and substitutes, negative permission/isolation cases, lifecycle, concurrency, retry, recovery, revision and failure behaviour. Demonstrate the two-independent-consumer packaging condition.
- [ ] Demonstrate G4 integrated composition, source-owner cooperation, operational security, infrastructure and recovery requirements.
- [ ] Record authorised verification evidence and obtain owner acceptance before operational use or release.

Regression prevention: for every change map each approved functional requirement to a public typed operation/handler, each exposed HTTP endpoint to that operation, each protected action to permission and current qualified scope, and each inter-artefact call to its owning public contract and exact failure semantics. Reconcile conceptual or provider deficiencies at the authoritative owner with approved compatible changes before relying on them; do not silently redefine a contract to suit implementation.

No production code, tests, builds or CI workflows were executed manually in contract preparation or this plan update. Documentation readiness is not implementation, release or operational acceptance.
