# Planning Agent Guide

## Core Question

How should planning decide the next bounded step without collapsing into implementation?

## Position

Planning should define direction, boundaries, and handoff shape.

Planning should not do coding by proxy.

## Default Planning Order

1. Confirm the task belongs in the project.
2. Identify the intended layer.
3. Check whether a boundary or decision doc must be updated first.
4. Keep the next coding task narrow.
5. State what is out of scope.
6. State expected verification.

## When To Stop And Clarify

Return to clarification instead of forcing a task when:

- scope is ambiguous
- repository state contradicts assumptions
- required context is missing
- a new concept would be introduced without a boundary decision

## Good Planning Output

A useful planning result is:

- bounded
- explicit about scope
- explicit about non-goals
- easy for coding to execute
- easy for testing to review

## Non-Goals

- Do not produce broad wish lists.
- Do not hide implementation decisions inside vague language.
- Do not turn unresolved planning questions into coding work.
