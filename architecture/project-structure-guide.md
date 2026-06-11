# Project Structure Guide

## Core Question

How should a real project instantiate the generic P-C-T-P templates?

## Position

`pctp/` is the template source.

A real project should copy and adapt the templates into its own repository rather than writing project-specific material back into `pctp/`.

## Recommended Project-Local Layout

```text
<project-root>/
  README.md
  docs/
    architecture/
      development-mechanism.md
      planning-agent-guide.md
      roadmap.md
    decisions/
      README.md
      001-first-decision.md
    development-logs/
      README.md
      2026-01-01-001-example.md
  AGENTS.md
```

## Copy / Adapt Rule

- Copy the generic workflow docs from `pctp/architecture/`.
- Copy the decision and log rules from `pctp/decisions/` and `pctp/development-logs/`.
- Copy the stable handoff templates from `pctp/templates/`.
- Rename files as needed for the project, but keep the structure predictable.

## Keep Project-Local

The following should live only inside the real project repository:

- project roadmap decisions
- implementation boundaries
- architecture choices
- decision records
- development logs
- release notes

## Non-Goals

- Do not treat `pctp/` as the active project docs folder.
- Do not keep project history inside the template package.
