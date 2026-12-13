# Engineering standards

## Applicability

**Required** rules apply where the activity or component exists. **Recommended**
rules are defaults to use when they fit. A small change can capture its requirements,
plan and evidence in one review description. Add detail as risk, complexity or
coordination needs increase.

For a departure from a Required rule, record the rule, scope, rationale, approving
maintainer and when to revisit it in the repository's review or decision record.
Link ongoing departures from `AGENTS.md`. Security and authorization boundaries
remain in force. The mandatory Git workflow allows only the dependent-branch
exception described below.

## Engineering principles

Use these principles to make tradeoffs at the scale of the work.

- **Simplicity first.** Take the shortest path to useful, verified functionality
  that meets current requirements and leaves reasonable room to extend it. Avoid
  premature abstractions, speculative features and unnecessary dependencies.
- **Human readability and understanding.** Make code, configuration, specifications
  and data understandable, inspectable and maintainable without AI assistance.
- **Deterministic tooling over inference.** When conventional software can reliably
  perform a task, use it. Prefer deterministic, automated enforcement of standards
  through existing tools and checks wherever practical. When agents repeatedly
  perform a well-defined engineering task, consider turning it into reusable
  software. Start with a demonstrated need and a way to verify the result.
- **Humans and agents as equal consumers.** Give both well-defined interfaces.
  Favor reusable APIs, scriptable CLIs, structured outputs and actionable diagnostics.
- **Standalone utility.** Make engineering tools independently useful without a
  larger application or orchestration platform.
- **Single source of truth.** Keep authoritative data, logic and specifications in one
  place and generate derived representations where practical.
- **Evidence over assumptions.** Distinguish observed behavior, verified results,
  inferred conclusions and untested expectations.
- **Reproducibility.** Version-control specifications, configuration, dependencies
  and deployment procedures wherever practical.
- **Incremental development.** Deliver small, useful, independently testable
  increments. Derive abstractions from demonstrated needs.
- **Autonomy with boundaries.** Enable agents to develop, test, diagnose and iterate
  independently within explicit security and authorization boundaries.
- **Explicit failure.** Surface failures with actionable errors. Make recovery and
  any fallback that affects results visible.
- **Maintainability over cleverness.** Favor conventional solutions that are easy
  to understand, debug and extend.

## Git and review

These requirements apply to humans and agents for every change, including small edits.

- **Required.** Fetch the latest `main` from the repository's remote and start
  each change on a dedicated branch from that revision. When a change depends on
  unmerged work, it may start from that prerequisite branch. Record the prerequisite
  branch or pull request and the reason in the dependent pull request. After the
  prerequisite merges, update the dependent branch and pull request against current
  `main` and rerun affected checks before merging.
- **Required.** Use a standard prefix followed by a descriptive, lowercase,
  kebab-case topic, such as `feat/add-capture-cli`.

  | Prefix | Purpose |
  | --- | --- |
  | `feat/` | New functionality |
  | `fix/` | Bug fixes |
  | `docs/` | Documentation |
  | `refactor/` | Internal restructuring |
  | `test/` | Testing and verification |
  | `chore/` | Maintenance |
  | `infra/` | Infrastructure and provisioning |

- **Required.** Use a separate Git worktree for concurrent tasks in one clone or
  when the checkout contains unrelated work. Preserve other worktrees and their
  changes. Keep commits focused and explain the change in their messages.
- **Required.** Commit and push changes only to dedicated branches. Every change
  to `main` must merge through a pull request visible to reviewers on GitHub.
  Include verification evidence in the pull request. An independent reviewer who
  did not implement the change must check the diff, acceptance criteria and evidence
  and record approval. A separate agent may review where repository policy permits it.
  Before merging, resolve blocking findings, obtain required human approvals, pass
  required checks and obtain independent review of material changes made after approval.
- **Required.** Use squash merging by default to keep `main` history readable.
  Delete completed feature branches after merging. Enforce the workflow with
  GitHub branch protection or rulesets wherever supported, including required
  pull requests, approving reviews and applicable status checks.
  [GitHub ruleset options](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-a-pull-request-before-merging)
- **Recommended.** Keep reviews small enough to understand in one sitting. Review
  the proposed revision in a clean checkout and rerun targeted checks where useful.

## Development

- **Required.** Define the outcome, relevant constraints and observable acceptance
  criteria before implementing. Link existing requirements when they cover the change.
  Update the criteria with the requester or maintainer when the intended behavior changes.
- **Required.** For changes that materially affect architecture, public interfaces,
  data compatibility or operational boundaries, review a short architecture proposal
  before implementation. Describe the design, relevant alternatives and tradeoffs.
  When work spans multiple deliverable increments, record a short implementation
  plan with the order and verification for each increment. Keep the plan current
  as work proceeds.
- **Recommended.** Implement and verify one useful increment at a time. Use the
  normal consumer entry points to exercise each increment as early as practical.

## Human participation in agent-driven development

Humans make engineering decisions about direction, safety and quality. Agents
work directly with tools and machines within their authorization.

- **Required.** Humans establish objectives, requirements, constraints and
  authorization boundaries. Within those boundaries, agents independently
  investigate, plan, implement, test, diagnose and iterate. Agents handle routine
  development decisions and any verification they can perform autonomously.
- **Required.** Seek human input for consequential architectural decisions,
  material requirement changes, unresolved tradeoffs and physical interventions.
  Obtain human authorization before acting outside an existing grant.
  [Standing authorization](#deployment-and-security) may cover the complete
  development and delivery lifecycle within documented limits.
- **Required.** Scale human approval requirements to the risk and complexity of
  the work. Use the [standard Git review workflow](#git-and-review) for trivial
  changes and reserve additional human approval gates for work that warrants them.
  When human acceptance is necessary, provide concise, reproducible instructions
  and expected outcomes.
- **Recommended.** Batch related questions and requests for intervention where
  practical. Prefer deterministic acceptance checks wherever feasible.

## Documentation

- **Required.** Keep a root `README.md` with the project's purpose, setup and usage
  quickstart, verification commands and links to detailed docs where applicable.
  Keep a root `AGENTS.md` with the adopted standards revision, repository-specific
  instructions and authorization boundaries. Link to the canonical commands and
  procedures when they already exist.
- **Required.** Maintain a version-controlled living specification for behavior or
  contracts that users or other components rely on. A README section can serve for
  a small project. Keep the specification current with implementation changes and
  label planned behavior. Record consequential architecture decisions in ADRs with
  context, decision, rationale and consequences. Link superseding decisions to the
  original record.
- **Recommended.** Keep examples runnable and derive reference pages from the
  source, such as CLI documentation from command definitions, where practical.

## Software architecture

- **Required.** Keep module responsibilities and dependency boundaries explicit.
  Document supported API and CLI inputs, outputs, errors and compatibility expectations.
  A CLI intended for automation must provide documented exit statuses and stable
  output for scripts. Keep diagnostics on stderr when stdout carries machine output.
- **Recommended.** Keep reusable logic behind an API and keep CLI or UI entry points
  thin. Extract a standalone package when there is a demonstrated need for independent
  installation or reuse. Make it installable and testable on its own with its
  dependencies declared. Provide a scriptable CLI for operational workflows and a
  structured output mode when callers need to consume results programmatically.

## Testing and verification

- **Required.** Verify applicable acceptance criteria and cover changed behavior at
  the relevant test levels. Documentation-only changes can use document, link and
  example checks. For software and firmware, choose levels by what needs proof.
  - **Unit tests** exercise isolated logic and relevant failure cases.
  - **Integration tests** exercise changed interfaces and interactions between components.
  - **Hardware-in-the-loop (HIL) tests** exercise behavior that depends on real hardware.
    Require explicit selection and authorization. Identify the device, hardware and
    firmware revisions where relevant, and test configuration. Record cleanup and
    the final device state. Keep ordinary test runs free of real device I/O and
    access to shared environments.
  - **Acceptance tests** demonstrate the stated outcome through a normal user or
    operator entry point. An existing test can serve as acceptance evidence when it
    directly demonstrates the criterion.
- **Required.** Attach verification evidence to the review. For each relevant check,
  record the command or procedure, revision, relevant environment or target, result
  and any log or artifact needed to substantiate it. Mark checks as passed, failed,
  skipped or blocked. Identify uncovered criteria and why they remain unverified.
  Simulations and mocks provide evidence for the conditions they exercise. Resolve
  failed or missing required verification before merge, or record an approved deviation.
- **Recommended.** Make routine checks repeatable from a clean checkout. Use fakes,
  replay or fixtures for fast feedback and preserve their provenance when it affects
  interpretation.

## Deployment and security

- **Required.** Version-control build and deployment procedures, non-secret
  configuration, toolchain versions and dependency definitions. Use ecosystem-appropriate
  locks or version pins for deployed environments. Identify the source revision,
  artifact and target for each deployment. Document verification and recovery for
  persistent changes, and verify through the normal operator path in an authorized
  environment before claiming a deployment works.
- **Required.** Document which identities can access which environments, networks and
  devices, including who can authorize privileged or shared operations. Use least
  privilege and approved credential storage and injection. Keep secrets out of source
  control, test fixtures, command output and review evidence.
- **Required.** Confirm authorization before deploying, changing shared infrastructure
  or exercising physical hardware. Standing authorization can cover repeated
  development, deployment and hardware-testing operations. Document who granted it,
  the allowed actions and targets, and any limits or conditions. Proceed within a
  valid grant without requesting approval again. Seek new authorization for work
  outside its scope.
- **Recommended.** Use Ansible for repeatable host provisioning and configuration
  when it fits the environment. Version-control playbooks and non-secret inventory,
  pin roles and collections, and make tasks safe to rerun. Validate target selection
  and rehearse changes on an authorized test target when practical.

## Agent behavior

- **Required.** Inspect the repository and its instructions. Before beginning
  repository work, retrieve and read the adopted standards revision identified in
  `AGENTS.md`. If access fails, report the revision and the access failure and
  pause work that depends on it.
- **Required.** Work autonomously on reversible, in-scope steps, including targeted
  verification and recovery from routine failures. Escalate material scope or
  requirement ambiguities and unresolved blockers. Use existing authorization
  where it covers the action. Obtain any missing authorization before crossing a
  security boundary or taking destructive or irreversible action. Continue other
  authorized work while blocked steps are pending.
- **Required.** Follow the same independent review and merge rules as human authors.
  Report what changed, the evidence actually collected, the conclusions inferred from
  it and what remains blocked or unverified.
