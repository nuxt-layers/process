# Process

Process lets people and organisations design repeatable business processes, run instances against scoped subjects, collect evidence and record a qualified outcome. It owns progression, not the domain transaction that the process concerns.

The headless TypeScript service supports manual processes, typed data, timed waits, exceptions and history. Optional modes integrate Workflow approvals, Task work, document custody, governed policy and shared discovery; the optional Nuxt workspace supports participants, designers, managers and operators.

**Status:** target documentation for independent rebuild. No installable package or accepted implementation exists in this repository. The current target describes the planned integration, not a functioning service.

Once accepted, consumers compose the package once with a scoped PostgreSQL 18 pool, required provider contracts, an explicit Policy declaration and selected optional modes. Use only the root public entry point and the documented operations; do not read Process tables. See [CONTRACT.md](CONTRACT.md) for target composition, permissions, data structures, owner-published provider bindings and safe failure behaviour. The packaging condition requires two independent consumers at G3.

- [Contract](CONTRACT.md) — integration and implementation handover
- [Resources](RESOURCES.md) — authoritative design, dependencies and engineering references
- [Contributing](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) — governing development process
- [Changelog](CHANGELOG.md) — status and changes
- [Capability declaration](capability.json), [infrastructure](infrastructure-requirements.json), [toolchain](toolchain.json)
