# Engineering Standards

Shared engineering standards for humans and coding agents working in independent
repositories. Start with the [engineering standards](STANDARDS.md).
For changes here, see the [repository instructions](AGENTS.md).

## Adopt in another repository

1. Pick a version of `STANDARDS.md`. Copy the template below into the repository's
   root `AGENTS.md` and replace `STANDARDS_REF` with a commit SHA or immutable
   release tag. Make sure contributors and agents can retrieve that exact revision
   before starting work. A local clone at the pinned revision also works for offline
   access.
2. Fill in the repository's commands and boundaries. Link to existing project
   docs for detail. Add local requirements where needed and record any departures
   from applicable shared requirements under [Applicability](STANDARDS.md#applicability).
3. Review the adoption like any other change. Apply the baseline to new work and
   the parts of the project it changes. Track any existing gaps that need separate
   work. When updating the pin, review what changed and update local instructions
   in the same change if needed.

Each repository manages its own adoption. The standards and template are usable
directly from Git with no required orchestration platform.

## Minimal `AGENTS.md` template

```markdown
# Repository instructions

Before starting work, retrieve and read the pinned [Engineering Standards](https://github.com/afbowen/eng-standards/blob/STANDARDS_REF/STANDARDS.md).
If access fails, report the failure and pause affected work.

- [Link to setup and verification commands]
- [Link to requirements and decisions, if applicable]
- [State standing authorizations, their boundaries and who can approve additional actions]
- [Link to approved deviations, if applicable]
```

Replace the bracketed placeholders with repository-specific instructions or links.
Omit the requirements and deviations lines when they do not apply.
