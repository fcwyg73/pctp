# P-C-T-P Template Package

## Purpose

`pctp/` is a reusable Planning -> Coding -> Testing -> Planning workflow template package.

It is not a project workspace, not a product roadmap, and not an automation system.

This directory is meant to be copied and adapted into real repositories.

## How To Use

1. Create or choose a real project repository.
2. Copy the template materials from `../pctp/` into that repository.
3. Adapt the generic wording, roles, boundaries, and examples to the project.
4. Keep project-specific roadmaps, architecture notes, decisions, and development logs inside that project repository.

## Package Layout

- `architecture/` — generic workflow and planning structure
- `decisions/` — generic decision-record rules and templates
- `development-logs/` — generic development-log rules and template
- `templates/` — stable handoff and descriptor templates
- `guides/` — role-specific working guides
- `examples/` — minimal example cycles

## Reuse Rule

`pctp/` should stay generic.

Do not turn it into a home for project-specific plans, implementation notes, or release history.

Real projects should instantiate local copies such as:

```text
<project-root>/
  docs/
    architecture/
    decisions/
    development-logs/
```

## Non-Goals

- No product-specific roadmap decisions
- No runtime, protocol, or UI implementation
- No platform-specific chat or automation dependencies
- No required coupling to one repository or one toolchain
