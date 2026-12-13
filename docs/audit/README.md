# Phase 1 engineering standards audit

**Review requested** · 2026-12-11 · `feat/initial-engineering-standards` · target `v0.1.0`

Start with the [human decisions and release roadmap](review.md). Use the
[repository inventory and comparison matrix](inventory.md) to inspect the evidence
and the [patterns, registers, and candidate standards](findings.md) to review the
proposed defaults and their applicability.

- **Standardize observable behavior first.** A headless entry point, predictable CLI
  output, explicit activation and hardware access, and recoverable upgrades solve
  problems shared by Thermal Capture and CAN Panel. Keep package tooling specific
  to its ecosystem and host requirements.
- **Make verification portable and offline by default.** Thermal Capture preserves
  synthetic and physical fixture provenance. CAN Node Core exercises production
  handlers against host fakes. Amiga Firmware checks generated contracts and
  publishes checksummed build artifacts. Combine those approaches into a small
  verification workflow with a separately authorized HIL path.
- **Pilot the install contract and verification workflow before extracting shared
  runtime code.** CAN Panel provides usable installation mechanics. Thermal
  Capture has a committed user-unit generator and a separate installer in progress.
  Use both to test lifecycle semantics and failure cases before selecting a
  reusable implementation.
- **Keep integrations optional.** Eng Resource offers a provisional host-side
  resource boundary. SynEng was unavailable for inspection. A versioned local
  catalog and deterministic checks can support both future integrations.

Evidence reflects a read-only checkout inspection. Test results attributed to
project documents are historical. This audit establishes no fresh build, install,
remote, hardware, or operational test results. The next phase depends on approval
of this review.

## Continue from a new checkout

The audit, proposals, and open decisions are tracked on
`feat/initial-engineering-standards`. Start with D01–D08 in the
[review roadmap](review.md) and record the review outcome there before drafting
formal standards. The committed audit is sufficient for review on a VPS. The
source references point to the original project snapshots in the
[inventory](inventory.md). If adjacent checkouts are available, use the recorded
commits for comparison and treat newer revisions as follow-up evidence.
