# Project Adoption Example

## Purpose

This example shows how to adopt `pctp/` into a real project without turning the template repository into the project workspace.

## Recommended Layout

```text
<workspace>/
  pctp/
    README.md
    architecture/
    decisions/
    development-logs/
    templates/
    guides/
    examples/
  <project>/
    AGENTS.md
    docs/
      architecture/
      decisions/
      development-logs/
```

## Interpretation

- `pctp/` is the shared template repository.
- `<project>/` is the real project repository.
- The real project should copy and adapt the needed template files into its own `docs/` tree.

## Project-Local Rule

The following belong inside `<project>/`, not inside `pctp/`:

- roadmap updates
- architecture decisions
- decision records
- development logs
- project-specific implementation notes

## Copy-Ready Bootstrap Prompt

```md
Coding Task

Role: coding agent

Goal:
- Instantiate the P-C-T-P template structure inside the real project repository.

Boundary:
- Repository: <project>
- Layer: project-governance bootstrap
- Out of scope:
  - editing the shared `pctp/` template repository
  - adding project-specific implementation code
  - changing role authority rules unless explicitly requested

Required Result:
- Create `AGENTS.md`
- Create `docs/architecture/`
- Create `docs/decisions/`
- Create `docs/development-logs/`

Bootstrap Source:
- Copy or adapt templates from `../pctp/`

Implementation Order:
1. Create `AGENTS.md` in the real project.
2. Create `docs/architecture/`.
3. Copy and adapt:
   - `development-mechanism.md`
   - `planning-agent-guide.md`
   - `roadmap.md`
4. Create `docs/decisions/` and add its `README.md`.
5. Create `docs/development-logs/` and add its `README.md`.
6. Copy only the stable handoff templates the real project will use.
7. Keep all wording project-neutral until the project intentionally specializes it.

Verification:
- Confirm files were created only inside `<project>/`
- Confirm the shared `pctp/` repository was not modified
- Confirm project-specific roadmaps, decisions, and logs now live inside `<project>/docs/`
```

## Minimal Adoption Flow

1. Keep `pctp/` as a reusable source repository.
2. Create or open `<project>/` as the real project repository.
3. Copy the needed governance and handoff templates into `<project>/`.
4. Start recording project-specific roadmap, decisions, and development logs only inside `<project>/docs/`.
