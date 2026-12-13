# Phase 1 decisions and release roadmap

**Decision status** — Pending human review. The recommendations below are
proposals for the `v0.1.0` release.

## Decisions requiring human input

Record an outcome, rationale and owner against each ID in the review. An item can
be deferred with a defined acceptance gate. The audit approval should identify
which candidate standards are accepted for drafting and which need revision.

| ID | Decision | Recommendation and implications |
| --- | --- | --- |
| D01 | Approve the first release scope and pilot projects. | Start with cross-project traceability, host CLI/install/verification, and offline/HIL separation. Use Thermal Capture and CAN Panel as host pilots because they exercise direct CLI, browser, remote and service paths. Use Amiga Firmware or CAN Node Core to review firmware applicability and USMT PCB to review discipline boundaries. Pilot activity in those repositories requires authorization. |
| D02 | Select the starter packaging baseline and supported Linux targets. | Use standard Python metadata and uv for Python-only scaffolds. Start with Hatchling, which already covers wheel and sdist in Thermal Capture. Retain setuptools compatibility and Pixi for native workflows. Use the pilot projects' current Python floor of 3.10 where feasible, confirm the supported OS/Python window, and decide which x86-64/ARM64 evidence is a release blocker. Track differences by host, toolchain and target device. |
| D03 | Set the managed install and activation contract. | Accept a user install with no implicit activation for operator-owned tools. Support an explicit update-and-restart workflow with a readiness/rollback criterion. Use system units for administrator-managed unattended hosts where approved. Decide the minimum lifecycle required in the first template and whether either project's managed installer is ready to pilot. |
| D04 | Set bootstrap and remote trust defaults. | Make tool downloads explicit, versioned and integrity-checked for unattended workflows. Reuse provisioned SSH identities and require verified host keys for unattended automation. Confirm allowable first contact, approved distribution sources, and who can authorize persistent or externally listening services. |
| D05 | Define project version pins, overrides and release ownership. | Pin the standards release and applicable module IDs in a small repository manifest. Let local instructions add constraints or choose documented options. Record exceptions to required conventions with an owner and approval. Confirm reviewers for new standards, exceptions, and release publication, and choose the official project manifest location. |
| D06 | Set HIL evidence and reservation authority. | Require named human or host authority, test scope, cleanup responsibility and traceable acceptance evidence. Confirm the allowed pilot environments, scheduling owner, retention/access policy for raw logs, and when a reviewed Eng Resource contract can replace manual coordination. |
| D07 | Set minimum automation interface and artifact schema scope. | Adopt a small machine CLI contract and minimal run manifest. Keep exit codes and schema version policy explicit, with project-specific detail fields. Decide whether to publish a v1 schema in v0.1.0 or mark it experimental until a second implementation validates it. |
| D08 | Confirm the SynEng boundary. | Publish standalone module, template and check identifiers and a documented machine-readable interface. Defer concrete integration until SynEng can be inspected. Confirm whether a later audit addendum should cover SynEng before any adapter design. |

## Living requirements

These requirements track delivery of the standards repository. Candidate
engineering rules use separate `ES-*` identifiers in [findings](findings.md).

| ID | Requirement | Current state and acceptance evidence |
| --- | --- | --- |
| REQ-01 | Audit available projects with read-only, traceable evidence. | Phase 1 delivered for review. Inventory records branch, revision and worktree state. Matrix, patterns and registers cite source paths. SynEng is an identified coverage gap. |
| REQ-02 | Produce versioned modular standards with applicability, levels and exception paths. | Gate 2. Approved modules cover cross-project, host, firmware and PCB boundaries. Requirement IDs resolve from the index and applicable owners can trace each required item to verification. |
| REQ-03 | Provide targeted global and project Codex guidance and an adoption mechanism. | Gate 3. Show install, update, removal, version pin and override behavior in a temporary home and sample project. Prove the instructions refer only to relevant modules and preserve permission boundaries. |
| REQ-04 | Provide deterministic templates and verification for recurring workflows. | Gate 4. Demonstrate scaffold generation, host service rendering and offline/installed verification reproducibly from a clean environment. Include negative cases for invalid inputs and partial failure where relevant. |
| REQ-05 | Keep engineering tools standalone with explicit integration interfaces. | Gates 2–4. Demonstrate discovery, scaffolding and compliance checks with SynEng and Eng Resource absent. Exercise a simulated resource provider and versioned result consumed by a separate process where applicable. |
| REQ-06 | Maintain evolution, compatibility and migration traceability. | Gate 2 drafts the procedure. Gate 4 exercises a standards change through versioning, impact analysis and an actionable migration report. Adopting repositories control their own changes. |
| REQ-07 | Support the stated Linux development and operations targets. | D02 resolves target scope. Gate 4 records actual x86-64 and ARM64 platform evidence for claimed host support, including headless use. Embedded and PCB targets use their own acceptance checks. |

## Proposed architecture and layout

Keep the standards catalog and release index usable from a local clone or export.
Templates and validators consume that versioned source. Codex and other agents
discover applicable modules through an adoption manifest and short entry points.
SynEng may later consume the same catalog and invoke deterministic tooling.
Eng Resource remains a separately authorized host authority behind an optional
reservation interface. A standards declaration, CLI flag or resource alias carries
no execution or hardware permission.

```text
README.md
docs/
  audit/                  Phase 1 evidence, proposals and review
  architecture.md          Components, contracts and integration boundaries
  requirements.md          Living release requirements and evidence
  decisions/               Accepted ADRs and supersession history
  adoption.md              Discovery, version pins, overrides and migration
  releases/                Changes, compatibility notes and affected modules
standards/
  index.toml               Module IDs, versions, applicability and paths
  core/                    Interfaces, verification, evidence and process
  linux/                   Configuration, deployment and service lifecycle
  python/                  Host packaging and developer workflow
  firmware/                Toolchains, contracts and hardware validation
  pcb/                     Design inputs and release evidence
integrations/
  codex/                   Global/project instructions and targeted skills
templates/
  python-cli/              Minimal SDK plus CLI
  systemd-user/            Reviewed foreground service pattern
  verification/            Offline and installed-package workflow
tools/                     Small catalog, rendering and compliance commands
```

This layout is a proposal. An initial index can map Required/Preferred rules to
documented evidence or checks, and report compliance only for assertions the
checker can evaluate. A project manifest could carry a schema version, pinned
standards release, project types, applicable module IDs and exception references.
Checks should report file/evidence locations and statuses such as pass, fail,
manual or out of scope. A missing integration is represented independently of a
project's compliance outcome.

## Implementation and review gates

| Gate | Work after approval | Exit evidence |
| --- | --- | --- |
| Phase 1 · audit review | Review evidence, candidate standards and D01–D08. Log corrections and approved scope. | Human approval to proceed and recorded decisions or deferred items. |
| Phase 2 · standards review | Draft approved modules and rule IDs, version/applicability model, exception process, architecture and evolution policy. Compare affected projects and confirm release scope. | Reviewed core rules with verification methods, explicit scope for firmware and PCB, and decision records. |
| Phase 3 · Codex integration review | Implement focused discovery, global and project templates, version adoption, install/update/removal and local override documentation. Add a skill only where a shared workflow genuinely benefits. | Temporary-home smoke test, deterministic version resolution, targeted module loading and verified permission boundaries. |
| Phase 4 · reusable tooling review | First deliver a Python CLI scaffold with clean-wheel verification and a user-unit render/verify workflow. Add a small manifest/compliance check and a reusable run report after the data contract is reviewed. Validate install stages in isolated fixtures and derive migration findings for pilot projects. | Reproducible outputs, headless smoke tests, documented failure recovery, platform evidence and pilot feedback. Release only once the core standards, audit/registers, Codex instructions, initial templates, evolution process, and external integration boundaries are accepted. |

Avoid duplicating an entire installer while Thermal Capture and CAN Panel are still
converging. Share the lifecycle contract and failure tests first, then extract
implementation only where both pilots demonstrate the same needs.

## Proposed standards evolution

1. Open a proposal with the source revision, existing pattern, affected
   requirements, candidate change, merits, and compatibility or permission impact.
2. Review representative project types with module owners. Record an ADR with the
   outcome, alternatives, rationale, migration implications and verification.
3. Keep rule IDs stable across wording and compatible additions. Supersede rules
   explicitly when semantics change. Publish a release with approved changes,
   compatibility notes and an immutable version pin. Before release, agree on how
   compatibility changes are signaled during the 0.x series.
4. Generate or write a migration finding per affected project and rule. Include
   its current pin, observed evidence, action, owner and acceptance check. A
   project can stay pinned, file an exception or adopt through its own PR.
5. Feed verified migration outcomes and stronger implementations into later
   proposals. Record exception expiry or review triggers and preserve the prior
   decision trail.
