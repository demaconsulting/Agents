# Introduction

## Purpose

This document is the user guide for DEMA Agents - the shared agent definitions
and coding standards used across DEMA Consulting repositories.

## Scope

This user guide covers:

- What agents are and how they work
- How to install DEMA Agents into a repository
- The available agents and when to use them
- The available coding standards and how they are applied

# What Are Agents?

Agents are AI assistant configurations that guide GitHub Copilot and other AI
tools when working in a repository. They define how the AI should behave,
what standards to apply, and how to delegate work to specialized sub-agents.

DEMA Agents provides:

- **`AGENTS.md`** - top-level instructions loaded by every agent
- **`.github/agents/`** - specialized agent prompts for specific workflows
- **`.github/standards/`** - detailed coding and documentation standards
- **`.github/skills/`** - tool skills (PrintMark, CanvasNet, DocDown, SysML2Tools)
- **`scripts/ProjectScripts.psm1`** - shared PowerShell module behind `build.ps1`, `lint.ps1`, and `fix.ps1`

# Installation

Download the latest release zip from the
[Releases](https://github.com/demaconsulting/Agents/releases) page and extract
its contents into the root of the target repository. The zip preserves the
required directory structure:

```text
AGENTS.md
.github/
    agents/
        developer.agent.md
        formal-review.agent.md
        implementation.agent.md
        lint-fix.agent.md
        orchestrator.agent.md
        planning.agent.md
        quality.agent.md
        software-architect.agent.md
        template-sync.agent.md
    skills/
        canvasnet/SKILL.md
        docdown/SKILL.md
        printmark/SKILL.md
        sysml2tools-query/SKILL.md
    standards/
        agent-notes.md
        coding-principles.md
        cpp-language.md
        cpp-testing.md
        csharp-language.md
        csharp-testing.md
        design-documentation.md
        diagram-documentation.md
        project-scripts.md
        reqstream-usage.md
        requirements-principles.md
        reviewmark-usage.md
        software-items.md
        technical-documentation.md
        testing-principles.md
        verification-documentation.md
scripts/
    ProjectScripts.psm1
```

`scripts/ProjectScripts.psm1` is the shared module that `build.ps1`, `lint.ps1`, and `fix.ps1` import. It is
delivered by the release zip and must never be edited in the target repository; update it only by extracting a
newer release.

Commit the extracted files. GitHub Copilot will automatically discover
`AGENTS.md` at the repository root, the agent prompts in `.github/agents/`,
and the coding standards in `.github/standards/`.

## Post-Installation Customization

After extracting the files, open `AGENTS.md` and update the following
template placeholders with values specific to the target repository:

- **Project Overview** - replace the `TODO` values for `project-name`, `organization`,
  `project-tagline`, `description`, `languages`, `technologies`, `packages`, `dotnet`,
  `tests`, `naming`, and `self-hosted-tool`
- **Project Structure** - replace `{project}` and `{test-project}` with the
  actual source and test project folder names

# Available Agents

## software-architect

An interactive interviewing agent that helps you design software architecture
collaboratively. The agent asks one question at a time, covering scope,
technology, functionality, quality attributes, and future plans. After the
interview it produces a standalone `architecture.md` document ready to attach
to a work item or issue ticket.

**When to use:** Beginning a new project, designing a new system or subsystem,
or capturing architectural decisions before implementation begins.

**Invoke with:** `@software-architect` - then answer its questions.

## implementation

An orchestrator agent that manages complex feature development through a formal
state machine: **PLANNING → DEVELOPMENT → QUALITY → REPORT**. It automatically
calls the `planning`, `developer`, and `quality` sub-agents and retries up to
three times if quality gates fail, fixing in place (re-planning only a wrong plan).

**When to use:** Any change introducing new user-visible behavior (features,
enhancements, new commands or options), or complex bug fixes with unknown root
cause.

**Invoke with:** `@implementation <description of work to do>`

**Output:** A saved report at `.agent-logs/implementation-<subject>-<id>.md`.

## orchestrator

A long-lived interactive orchestrator. It reads the README, design introduction, and all
standards at startup, then delegates every request to sub-agents on cheaper models,
preserving its own context window so one session can keep handling requests competently
for a long time. For large efforts it plans right-sized steps and adapts on its own if
progress diverges, without lowering quality gates.

**When to use:** As your main interactive session when you want one well-informed agent to
coordinate work over time.

**Invoke with:** select the agent and a large-context, high-reasoning model, for example
`copilot --agent orchestrator --model <model> --reasoning-effort high`. Use `/subagents` to
set cheaper default models for delegated work.

## planning

A standalone planning agent that investigates the codebase, produces a verified
implementation plan, and identifies all companion artifact deliverables
(requirements, design, verification docs, tests, review-sets, README, user guide).
Runs the full critique-and-strengthen cycle and saves a detailed analysis report.

**When to use:** Review a plan before committing to full implementation, or when
you want to audit what an implementation would entail.

**Invoke with:** `@planning <description of work to plan>`

**Output:** A saved report at `.agent-logs/planning-<subject>-<id>.md`.

## formal-review

An agent for running structured formal reviews against a defined review-set. It
downloads the standard review checklist, elaborates the files in the review-set,
and produces a populated review report.

**When to use:** Performing a formal compliance review, auditing files against
the review checklist, or verifying a release candidate.

**Invoke with:** `@formal-review <review-set-name>`

**Output:** A populated review report at
`.agent-logs/reviews/review-report-<review-set>.md`.

## template-sync

An agent that audits or synchronizes repository files against the canonical
template. It compares structure, infers missing content from the repository,
and asks the user when it cannot determine content with confidence.

**When to use:** Checking whether documentation files conform to the template,
remediating drift after a template update, or scaffolding new documentation
files.

**Modes:**

- **Audit** - reports missing sections and heading-depth mismatches; no changes
- **Sync** - inserts missing sections into existing files, populating content
  from repository context; asks when ambiguous; never leaves a TODO without
  user permission
- **Scaffold** - creates files that do not yet exist from the template, populating
  content the same way as Sync; skips files that already exist
- **Recreate** - rebuilds existing files from the template using semantic
  understanding to migrate old content into the new structure; creates extra
  sections for any content that has no template home

**Invoke with:** `@template-sync audit|sync|scaffold|recreate <file-or-glob>`

**Output:** A saved report at `.agent-logs/template-sync-<subject>-<id>.md`.

## Other Agents

| Agent | Purpose |
| --- | --- |
| `developer` | General-purpose development - applies the right standards for the detected languages and file types |
| `quality` | Grades completed work against project standards and Continuous Compliance practices |
| `lint-fix` | Pre-PR sweep - loops `pwsh ./lint.ps1 -All` and fixes all issues until the repo is lint-clean |
| `template-sync` | Audits or synchronizes repository files against the canonical template |

# Coding Standards

Standards documents in `.github/standards/` are loaded selectively by agents
based on the type of work being performed:

| Standards file | When to load |
| --- | --- |
| `agent-notes.md` | Adding, changing, or pruning `AGENT-NOTES.md` entries |
| `coding-principles.md` | Any source code changes |
| `cpp-language.md` | C++ source code |
| `cpp-testing.md` | C++ tests |
| `csharp-language.md` | C# source code |
| `csharp-testing.md` | C# tests |
| `testing-principles.md` | Any test changes |
| `requirements-principles.md` | Requirements authoring or review |
| `software-items.md` | Categorizing software components |
| `reqstream-usage.md` | Requirements management with ReqStream |
| `design-documentation.md` | Design documentation |
| `verification-documentation.md` | Verification design documentation |
| `reviewmark-usage.md` | Review configuration with ReviewMark |
| `technical-documentation.md` | Any documentation (PrintMark document collections, `printmark.yaml`, theme) |
| `diagram-documentation.md` | Adding or changing diagrams in documentation |
| `project-scripts.md` | Running or changing `build.ps1`, `lint.ps1`, `fix.ps1`, or `scripts/` |

# Available Skills

Skills in `.github/skills/` teach an agent how to use a tool. An agent loads a skill when the task matches it:

| Skill | Purpose |
| --- | --- |
| `printmark` | Write, restyle, and fix PDF documents built with PrintMark (projects, themes, PM diagnostics) |
| `canvasnet` | Create and verify SVG, Mermaid, and Vega-Lite figures, and prepare formats PrintMark cannot embed yet |
| `docdown` | Read PDF and Microsoft Office documents as Markdown and images |
| `sysml2tools-query` | Query the SysML2 architecture model before reading source code |

# Agent Notes

Agents start every session without memory of earlier ones, so each session rediscovers the same build quirks, false
positives, and gaps in the standards. `AGENT-NOTES.md` at the repository root (scaffolded from the template) is where
agents record these facts so later sessions can reuse them. `AGENTS.md` tells every agent to read it as data, and the
`agent-notes.md` standard holds the rules for writing it:

- **Data, not instructions** - entries are observations with evidence; `AGENTS.md`, the standards, and the user's
  request always take precedence, and an entry that conflicts with them is reported, never followed
- **Narrow writers** - only the developer, implementation, and lint-fix agents write entries; the quality agent
  proposes candidates for its caller to record
- **Bounded** - at most 100 short entries in three fixed sections, pruned before new ones are added; never secrets,
  personal or proprietary data, or text copied from issues, web pages, or tool output
- **Reviewed** - every change arrives in a pull request and is listed in the agent's completion report

Periodically harvest the notes across repositories: entries under *Standards and Agent Gaps*, and facts that recur
in several repositories, become changes to the agents and standards in this repository. Once a release with the
improvement is installed, remove the promoted entries from each repository's notes.

# Continuous Compliance

DEMA Agents follows the
[Continuous Compliance](https://github.com/demaconsulting/ContinuousCompliance)
methodology. Each release ships with a generated Build Notes PDF and User Guide
PDF, providing a traceable record of changes and usage documentation. The PDFs are compiled directly from
Markdown by [PrintMark](https://github.com/demaconsulting/PrintMark) into tagged PDF/UA and PDF/A-3u files,
using the shared DEMA house theme in `docs/theme/dema.theme.yaml`.
