# P-C-T-P Template Package

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Project-agnostic **Planning → Coding → Testing → Planning** workflow templates for AI-assisted development.

## Purpose

This repository is a reusable template package. It is not a project workspace, not a product roadmap, and not an automation system.

Copy and adapt these materials into your own project repositories.

## Quick Start

```bash
git clone https://github.com/fcwyg73/pctp.git
```

Then copy the needed folders into your real project, for example:

```text
<workspace>/
  pctp/                 # this template repository (reference or submodule)
  <your-project>/
    AGENTS.md
    docs/
      architecture/
      decisions/
      development-logs/
```

See [`examples/project-adoption.md`](examples/project-adoption.md) for a full adoption flow.

## How To Use

1. Clone or download this repository.
2. Copy the template materials into your project repository.
3. Adapt the generic wording, roles, boundaries, and examples to your project.
4. Keep project-specific roadmaps, architecture notes, decisions, and development logs inside your project repository — not here.

## Package Layout

- `architecture/` — generic workflow and planning structure
- `decisions/` — generic decision-record rules and templates
- `development-logs/` — generic development-log rules and template
- `templates/` — stable handoff and descriptor templates
- `guides/` — role-specific working guides
- `examples/` — minimal example cycles

## Reuse Rule

This repository should stay generic.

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

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT License](LICENSE) — Copyright (c) 2026 fcwyg
