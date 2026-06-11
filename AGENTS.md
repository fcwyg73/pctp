# P-C-T-P Template Package Agent Guide

## Project Identity

This repository is a generic template package for a Planning -> Coding -> Testing -> Planning workflow.

It is not a product repository, not a runtime implementation, and not a place for project-specific history.

## Repository Boundary

- Keep content generic and reusable.
- Do not add project-specific roadmap decisions.
- Do not add implementation-specific runtime, protocol, or UI code.
- Do not add platform-specific chat or automation dependencies.

## Default Roles

- planning agent
- coding agent
- testing agent
- operator

## Default Working Order

1. Confirm the requested change belongs in this template repository.
2. Prefer the smallest change that improves reuse or clarity.
3. Keep examples minimal and project-neutral.
4. Keep real project docs inside each real project repository, not here.

## Change Rules

- Update templates only when the shared workflow shape needs to change.
- Avoid copying project-specific content into this repository.
- Keep commit and push as explicit operator decisions unless the user delegates them.
