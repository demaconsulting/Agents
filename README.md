# Agents

This repository manages the shared agent definitions and coding standards
distributed to DEMA Consulting repositories via release zip.

## Overview

The distributable files live in `src/` and are packaged into a release zip
on each release:

- **`src/AGENTS.md`** - top-level instructions loaded by every agent
- **`src/.github/agents/`** - specialized agent prompts for specific workflows
- **`src/.github/standards/`** - detailed coding and documentation standards
- **`src/.github/skills/`** - tool skills (PrintMark, CanvasNet, DocDown, SysML2Tools)
- **`src/scripts/ProjectScripts.psm1`** - shared PowerShell module behind `build.ps1`, `lint.ps1`, and `fix.ps1`

See the [User Guide](docs/user_guide/introduction.md) for full documentation
on available agents, standards, and installation instructions.

## Installation

Download the latest release zip from the
[Releases](https://github.com/demaconsulting/Agents/releases) page and extract
its contents into the root of the target repository. Commit the extracted files. The zip includes
`scripts/ProjectScripts.psm1`, the shared module the project scripts import; it must never be edited downstream,
only replaced by extracting a newer release.

After extraction, open `AGENTS.md` and replace the `TODO` placeholders in the
**Project Overview** section and the `{project}`/`{test-project}` folder names
in the **Project Structure** section with values specific to the target
repository.

## Commonly Used Agents

### `software-architect`

An interactive interviewing agent that helps you design software architecture
collaboratively. After the interview it produces a standalone `architecture.md`
document in the current working directory.

**Invoke with:** `@software-architect` - then answer its questions.

### `implementation`

An orchestrator agent that manages complex feature development through a formal
state machine: **PLANNING → DEVELOPMENT → QUALITY → REPORT**. It automatically
calls the `planning`, `developer`, and `quality` sub-agents and retries up to
three times if quality gates fail, each retry planning only the corrections.

**Invoke with:** `@implementation <description of work to do>`

### `orchestrator`

A long-lived interactive orchestrator. It loads the README, design
introduction, and all standards, then delegates all work to sub-agents on cheaper models to
preserve its context window. For large efforts it estimates the effort, chooses a strategy,
and adapts on its own if progress diverges.

**Invoke with:** `copilot --agent orchestrator --model <large-context model> --reasoning-effort high`

### `planning`

A standalone planning agent that investigates the codebase, produces a verified
implementation plan, and identifies all companion artifact deliverables. Useful
for reviewing a plan before committing to full implementation.

**Invoke with:** `@planning <description of work to plan>`

### `formal-review`

An agent for running structured formal reviews against a defined review-set,
producing a populated review report saved to `.agent-logs/reviews/`.

**Invoke with:** `@formal-review <review-set-name>`

## Other Available Agents

| Agent | Purpose |
| --- | --- |
| `developer` | General-purpose development - applies the right standards for the detected languages and file types |
| `quality` | Grades completed work against project standards and Continuous Compliance practices |
| `lint-fix` | Pre-PR sweep - loops `pwsh ./lint.ps1 -All` and fixes all issues until the repo is lint-clean |
| `template-sync` | Audits or synchronizes repository files against the canonical template |

## License

[MIT](LICENSE)
