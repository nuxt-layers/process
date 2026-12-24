# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Artefact-specific normative references

| Entry | Governs | Reference |
|---|---|---|
| Process design | Approved conceptual design and acceptance | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/process/capability-record.md) |
| Process catalogue declaration | Identity, relationships and interface IDs | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/process/artefact.json) |
| Information architecture | Shared reference, event and result semantics | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| Persistence | Owner schema and scoped durable work | [persistence.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/persistence.md) |
| Installation architecture | Security domains and bootstrap | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| Infrastructure | Provider connection and lifecycle | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |
| Toolchain catalogue | Accepted dependency versions | [toolchain-catalogue.json](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) |
| ADR-0001 | Applicable decision | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Applicable decision | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0006 | Applicable decision | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0008 | Applicable decision | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Applicable decision | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0011 | Applicable decision | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0016 | Applicable decision | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | Applicable decision | [ADR-0017-tenant-hierarchy-and-accountable-digital-control.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | Applicable decision | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Applicable decision | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | Applicable decision | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Applicable decision | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |
| capability standard | Applicable engineering requirements | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| composition standard | Applicable engineering requirements | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| engineering standard | Applicable engineering requirements | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| identity-and-access standard | Applicable engineering requirements | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| nuxt-layer standard | Applicable engineering requirements | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| presentation standard | Applicable engineering requirements | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| privacy standard | Applicable engineering requirements | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| security standard | Applicable engineering requirements | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| typescript-package standard | Applicable engineering requirements | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |

## Provider and consumer contracts

Provider contracts govern their published interfaces. These bounded target bindings are not operational acceptance; the approved conceptual design governs their ownership and scope. The reconciliation evidence below identifies the exact owner-published changes.

| Owner | Reference |
|---|---|
| iam-integration | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| identity | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| authorisation | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| clock | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| configuration | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| audit | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| privacy | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| cryptographic | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| uuid-generator | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| error-normalisation | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| policy | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) |
| workflow | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| task | [CONTRACT.md](https://github.com/nuxt-layers/task/blob/master/CONTRACT.md) |
| storage | [CONTRACT.md](https://github.com/nuxt-layers/storage/blob/master/CONTRACT.md) |
| content-security | [CONTRACT.md](https://github.com/nuxt-layers/content-security/blob/master/CONTRACT.md) |
| legal-compliance | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| scheduler | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| message-queue | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| notifications | [CONTRACT.md](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) |
| logging | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| observability | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| search | [CONTRACT.md](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) |
| theme-manager | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| ui | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| project | [CONTRACT.md](https://github.com/nuxt-layers/project/blob/master/CONTRACT.md) |
| checkout | [CONTRACT.md](https://github.com/nuxt-layers/checkout/blob/master/CONTRACT.md) |
| reporting | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| help | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |
| localisation | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |
| Task design | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/task/capability-record.md) |
| Project design | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/project/capability-record.md) |
| Checkout design | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/checkout/capability-record.md) |

## Informative references

| Entry | Purpose | Reference |
|---|---|---|
| Architecture technical resource catalogue | Verified standards and references (BPMN, ISO 9001, OWASP ASVS, WCAG, XState, Ajv) | [RESOURCES.md](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md) |
| RFC 9457 | HTTP problem details | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) |

## Accepted architectural and owner-contract reconciliation

| Entry | Purpose | Reference |
|---|---|---|
| Process provider scope | Clarify Task source scope and refusal when no compatible provider binding exists | [Architecture PR #250](https://github.com/nuxt-layers/architecture/pull/250) |
| Exact Process authority and transfer | Tenant-wide root/founding-group anchor, installation-personal group, signed-only transfer and optional presentation | [Architecture PR #251](https://github.com/nuxt-layers/architecture/pull/251) |
| identity | Bounded Process-facing public contract | [PR #60](https://github.com/nuxt-layers/identity/pull/60) |
| authorisation | Bounded Process-facing public contract | [PR #47](https://github.com/nuxt-layers/authorisation/pull/47) |
| iam-integration | Bounded Process-facing public contract | [PR #38](https://github.com/nuxt-layers/iam-integration/pull/38) |
| configuration | Bounded Process-facing public contract | [PR #40](https://github.com/nuxt-layers/configuration/pull/40) |
| audit | Bounded Process-facing public contract | [PR #9](https://github.com/nuxt-layers/audit/pull/9) |
| privacy | Bounded Process-facing public contract | [PR #4](https://github.com/nuxt-layers/privacy/pull/4) |
| policy | Bounded Process-facing public contract | [PR #5](https://github.com/nuxt-layers/policy/pull/5) |
| workflow | Bounded Process-facing public contract | [PR #7](https://github.com/nuxt-layers/workflow/pull/7) |
| task | Bounded Process-facing public contract | [PR #2](https://github.com/nuxt-layers/task/pull/2) |
| storage | Bounded Process-facing public contract | [PR #21](https://github.com/nuxt-layers/storage/pull/21) |
| content-security | Bounded Process-facing public contract | [PR #5](https://github.com/nuxt-layers/content-security/pull/5) |
| legal-compliance | Bounded Process-facing public contract | [PR #5](https://github.com/nuxt-layers/legal-compliance/pull/5) |
| notifications | Bounded Process-facing public contract | [PR #6](https://github.com/nuxt-layers/notifications/pull/6) |
| logging | Bounded Process-facing public contract | [PR #8](https://github.com/nuxt-layers/logging/pull/8) |
| observability | Bounded Process-facing public contract | [PR #4](https://github.com/nuxt-layers/observability/pull/4) |
| message-queue | Bounded Process-facing public contract | [PR #11](https://github.com/nuxt-layers/message-queue/pull/11) |
| search | Bounded Process-facing public contract | [PR #4](https://github.com/nuxt-layers/search/pull/4) |
| reporting | Bounded Process-facing public contract | [PR #4](https://github.com/nuxt-layers/reporting/pull/4) |
| project | Bounded Process-facing public contract | [PR #2](https://github.com/nuxt-layers/project/pull/2) |
| checkout | Bounded Process-facing public contract | [PR #5](https://github.com/nuxt-layers/checkout/pull/5) |
