# P-C-T-P Template Repository Agent Guide

## Repository Identity

`pctp` is a project-agnostic Planning -> Coding -> Testing -> Planning workflow template repository.

It is a reusable source of templates and guidance. It is not a real project repository, not a runtime implementation, and not a place to store project-specific history.

## Agent Roles

### planning agent

- defines template direction and boundaries
- decides whether a requested change belongs in this repository
- keeps changes aligned with the repository's generic purpose

### coding agent

- edits templates and documentation within the approved scope
- keeps wording reusable and project-neutral
- prefers the smallest complete change

### testing agent

- reviews the current diff only
- checks template consistency and repository-boundary discipline
- verifies that changes did not introduce unintended coupling

## Maintenance Rules

- Keep wording project-neutral.
- Do not store project-specific decisions, roadmaps, development logs, or implementation notes here.
- Real projects must copy and adapt the templates into their own repository.
- Do not add platform-specific or tool-specific dependencies unless explicitly approved as optional adapter documentation.
- Keep changes small, scoped, and easy to review.
- Do not change role authority rules unless explicitly requested.

## Repository Boundary

- The shared repository may contain reusable templates, guides, examples, and repository-level governance files.
- Real project status, roadmap updates, decisions, and logs must live inside each real project repository.
- Project-specific implementation details must not be written into this repository.

## Verification Expectations

- Confirm all changes stay inside `pctp`.
- Scan for project-specific or platform-specific coupling terms when relevant.
- Run `git diff --check`.

## Default Working Order

1. Confirm the requested change belongs in `pctp`.
2. Prefer the smallest change that improves shared reuse or clarity.
3. Update only the files required for the task.
4. Keep real project documentation inside each real project repository, not here.
