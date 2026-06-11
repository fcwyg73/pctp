# Development Mechanism

## Core Question

How should a project use a narrow Planning -> Coding -> Testing -> Planning loop?

## Position

The workflow should stay explicit, human-reviewed, and template-driven.

The default roles are:

- planning agent
- coding agent
- testing agent
- operator

## Core Loop

1. Planning defines the next bounded task.
2. Coding implements only that task.
3. Testing reviews only the current diff and touched development log.
4. Planning decides the next route after testing.

## Stable Handoff Rule

Use stable handoff templates rather than free-form summaries whenever work moves between roles.

Recommended handoffs:

- Planning To Coding
- Testing Request
- Testing Result
- Planning Clarification Request
- Commit Descriptor

## Default Guardrails

- Keep each cycle scoped to one clear problem.
- Do not widen scope during coding without returning to planning.
- Treat testing as a review of the current diff, not the whole repository history.
- Keep commit and push as explicit operator decisions.

## Default Deliverables

Each coding cycle should usually end with:

- changed files
- verification result
- development log update
- testing request

## Non-Goals

- No hidden workflow engine
- No automatic authority transfer
- No silent release, publish, or deployment behavior
