---
name: Repository Map
description: Reference map of the standard repository layout. Load when auditing
  structural conformance or creating new items across multiple artifact trees.
---

> **Note:** This file references additional standards (e.g. *Technical Documentation*,
> `reviewmark-usage.md`) that are expected to be present in `.github/standards/` of the
> consuming repository. These standards are provided by the repository that synchronizes
> with this template and will be available to agents in that context.

# Read First

Read these standards before using this map:

- **`software-items.md`** - Software categorization (System/Subsystem/Unit/OTS/Shared Package)
- **`sysml2-modeling.md`** - SysML2 model conventions for `docs/sysml2/`

# Software Item Hierarchy

> **Pattern only** — no template starter files are provided for this structure.

The system/subsystem/unit hierarchy is the backbone of all artifact trees. The
authoritative structure is defined in `docs/design/introduction.md` - do not infer
item classification from folder depth alone.

```text
{system-name}/                         # system
├── {subsystem-name}/                  # subsystem (may nest to any depth)
│   ├── {subsystem-name}/              # nested subsystem (may recurse)
│   │   └── {unit-name}                # unit under a nested subsystem
│   └── {unit-name}                    # unit under a root subsystem
└── {unit-name}                        # unit directly under the system
```

Every software item has artifacts at matching relative paths across all trees:

```text
docs/reqstream/    {system-name}[/{subsystem-name}...]/{unit-name}.yaml
docs/design/       {system-name}[/{subsystem-name}...]/{unit-name}.md
docs/verification/ {system-name}[/{subsystem-name}...]/{unit-name}.md

src/               {SystemName}[/{SubsystemName}...]/{UnitName}.cs                 (C#)
test/              {SystemName}.Tests[/{SubsystemName}...]/{UnitName}Tests.cs      (C#)

include/           {system_name}[/{subsystem_name}...]/{unit_name}.hpp             (C++)
src/               {system_name}[/{subsystem_name}...]/{unit_name}.cpp             (C++)
test/              {system_name}_tests[/{subsystem_name}...]/{unit_name}_tests.cpp (C++)
```

OTS items have artifacts in parallel `ots/` folders - runtime OTS directly under `ots/`, OTS tools
under `ots/tools/` (design optional, verified by CI self-validation, no tests) - plus a single
repo-level runtime OTS test project (never prefixed with a system name):

```text
docs/reqstream/ots/{ots-name}.yaml
docs/design/ots/{ots-name}.md
docs/verification/ots/{ots-name}.md
docs/reqstream/ots/tools/{tool-name}.yaml
docs/design/ots/tools/{tool-name}.md        (optional)
docs/verification/ots/tools/{tool-name}.md
test/OtsSoftwareTests/             (C# - optional, when no other verification evidence exists)
test/ots_software_tests/           (C++ - optional, when no other verification evidence exists)
```

Shared packages have artifacts in parallel `shared/` folders:

```text
docs/reqstream/shared/{package-name}.yaml
docs/design/shared/{package-name}.md
docs/verification/shared/{package-name}.md
```

# Template Placeholders

All `{...}` tokens in this map and in template files must be replaced when setting up a
new project. Project-level placeholder values are defined once in `AGENTS.md` under
**Project Overview** — read that file to get the canonical values:

- `{ProjectName}` — from `project-name` in AGENTS.md (e.g., `ReqStream`)
- `{OrganizationName}` — from `organization` in AGENTS.md (e.g., `DEMA Consulting`)
- `{ProjectTagline}` — from `project-tagline` in AGENTS.md (e.g., `A .NET CLI tool for requirements traceability`)
- `{org}` / `{repo}` — derive from `git remote get-url origin`
  (e.g., `https://github.com/DemaConsulting/ReqStream` → `{org}` = `DemaConsulting`, `{repo}` = `ReqStream`)

Item-level placeholders appear once per software item. See `software-items.md` for naming
conventions and the bracket-ellipsis nesting notation (`[/{subsystem-name}...]`) used in
paths and IDs throughout this map. Each placeholder has three casing forms:

- `{system-name}` / `{SystemName}` / `{system_name}` — system identifier
- `{subsystem-name}` / `{SubsystemName}` / `{subsystem_name}` — subsystem identifier
- `{unit-name}` / `{UnitName}` / `{unit_name}` — unit identifier
- `{ots-name}` / `{OtsName}` — OTS item identifier (docs only; no C++ form)
- `{tool-name}` / `{ToolName}` — OTS tool identifier (docs only; no C++ form)
- `{package-name}` / `{PackageName}` — shared package identifier (docs only; no C++ form)

**Template file URL rule**: When fetching a template file, replace every `{placeholder}` in
the full path — **including folder components** — with the literal token name. For example,
`docs/design/{system-name}/{unit-name}.md` is fetched from
`{template-url}/docs/design/system-name/unit-name.md`, **not**
`{template-url}/docs/design/unit-name.md`. The `{system-name}/` folder is structural — it is
part of the template path, not merely project-level context to be discarded.

# Repository Root

> **Template files provided** — the template repository contains starter files at these paths.

Items marked *(optional)* appear only when applicable to the project.

`scripts/ProjectScripts.psm1` is the one item here the template repository does not contain: the
Agents release zip delivers it (extracted into the repository root) together with `AGENTS.md` and
`.github/`. See the *Project Scripts* standard for the script contract.

```text
{repo-root}/
├── .config/
│   └── dotnet-tools.json          # Pinned .NET tool versions
├── .textlint.yaml                 # Spell-check configuration (files, ignorePaths, words, overrides)
├── .editorconfig                  # Cross-editor formatting rules
├── .fileassert.yaml               # CI file existence assertions
├── .gitattributes                 # Git line-ending normalization (LF; CRLF for .bat/.cmd)
├── .gitignore                     # Git ignore rules
├── .lintmark.yaml                 # Markdown lint/format configuration (LintMark)
├── .reviewmark.yaml               # Review-set definitions (protected)
├── .versionmark.yaml              # Tool version tracking
├── .yamllint.yaml                 # YAML lint/fix rules (dotnet yamllint)
├── {ProjectName}.slnx             # C# solution file (optional)
├── AGENT-NOTES.md                 # Facts agents discovered in this repository (entries managed by the orchestrator agent alone)
├── CMakeLists.txt                 # C++ root build file (optional)
├── build.ps1                      # Build solution and run tests; requires a scope (-All, -Changed, -Project)
├── fix.ps1                        # Auto-fix formatting; requires a scope (-All, -Changed, -Check); always exits 0
├── lint.ps1                       # Lint checks (CI merge gate: -All); requires a scope (-All, -Changed, -Check)
├── README.md                      # Project overview and build steps
├── requirements.yaml              # ReqStream root-tags and includes file
├── nuget.config                   # NuGet package sources (optional)
├── scripts/
│   └── ProjectScripts.psm1        # shared script module - delivered by the Agents release zip, never edited
├── docs/
├── include/                       # C++ public headers (optional)
├── src/
└── test/
```

# Documentation Tree

> **Template files provided** — the template repository contains starter files at these paths.

Every folder under `docs/` except `docs/reqstream/`, `docs/theme/`, `docs/images/`, and `docs/sysml2/` is a
**PrintMark document collection** (see the *Technical Documentation* standard for
collection format). The `generated/` subfolder within each collection is **never
committed** to the repository - do not flag its absence as a conformance issue.

```text
docs/
├── theme/                         # PrintMark theme shared by every collection (not a doc collection)
│   └── dema.theme.yaml            # DEMA house theme, shared fleet-wide; copied verbatim, never forked
├── images/                        # README figures with committed PNGs (not a doc collection)
│   ├── hero.svg                   # Shared DEMA Consulting banner source, customized per project
│   ├── hero.png                   # Rendered banner shown by README.md - generated per project, committed
│   ├── hero/                      # Files embedded by hero.svg
│   │   └── dc-logo-dark.svg       # DEMA Consulting logo for dark backgrounds - fixed, never edited
│   └── render-hero.ps1            # Renders hero.svg to hero.png; -Check detects a stale PNG
├── sysml2/                        # SysML2 architecture model (not a PrintMark doc collection)
│   ├── common/
│   │   └── software-items.sysml   # Shared SoftwareInfo metadata definitions - synced verbatim, never edited
│   ├── model/
│   │   ├── {system-name}.sysml    # Package {SystemName} (facade): system part def only - see sysml2-modeling.md
│   │   ├── {system-name}/
│   │   │   ├── {subsystem-name}.sysml   # Package {SystemName}_{SubsystemName}Subsystem (facade); nests for sub-subsystems
│   │   │   └── {subsystem-name}/
│   │   │       └── {unit-name}.sysml    # Package {SystemName}_{UnitName}; one file per unit
│   │   ├── ots.sysml               # Runtime OTS model, package OtsDependencies (optional)
│   │   ├── tools.sysml             # OTS tool model, package OtsTools with Toolchain (optional)
│   │   └── shared.sysml            # Shared package model, package SharedPackages (optional)
│   └── views/
│       └── design-views.sysml     # Package {RepoName}DesignViews; views rendered to docs/design/generated/
├── build_notes/                   # Toolchain installation guide
│   ├── title.txt
│   ├── printmark.yaml
│   ├── introduction.md
│   └── {section}.md               # Additional content sections (optional)
├── code_quality/                  # Static analysis evidence
│   ├── title.txt
│   ├── printmark.yaml
│   ├── introduction.md
│   └── {section}.md               # Generated analysis content sections (optional)
├── code_review_plan/              # Formal review plan (generated by ReviewMark)
│   ├── title.txt
│   ├── printmark.yaml
│   └── introduction.md
├── code_review_report/            # Completed review records
│   ├── title.txt
│   ├── printmark.yaml
│   └── introduction.md
├── design/                        # Software design documentation
│   ├── title.txt
│   ├── printmark.yaml
│   ├── introduction.md            # Software Structure and Folder Layout sections
│   ├── {system-name}.md           # System-level design
│   ├── {system-name}/
│   │   ├── {subsystem-name}.md    # Subsystem design (subsystems may nest)
│   │   └── {unit-name}.md         # Unit design
│   ├── ots.md                     # OTS section heading (optional)
│   ├── ots/                       # OTS design files (optional)
│   │   ├── {ots-name}.md          # Runtime OTS integration and usage design
│   │   └── tools/
│   │       └── {tool-name}.md     # OTS tool usage design (optional)
│   ├── shared.md                  # Shared package section heading (optional)
│   └── shared/                    # shared package design files (optional)
│       └── {package-name}.md      # Shared package integration and usage design
├── reqstream/                     # Requirements YAML tree (not a PrintMark collection)
│   ├── quality.yaml               # Repository quality requirements (quality roots)
│   ├── {system-name}.yaml         # System-level requirements
│   ├── {system-name}/
│   │   ├── platform-requirements.yaml  # Platform/OS/runtime requirements (optional)
│   │   ├── {subsystem-name}.yaml  # Subsystem requirements (may nest)
│   │   └── {unit-name}.yaml       # Unit requirements
│   ├── ots/                       # OTS requirements (optional)
│   │   ├── {ots-name}.yaml        # Runtime OTS item requirements
│   │   └── tools/
│   │       └── {tool-name}.yaml   # OTS tool requirements
│   └── shared/                    # shared package requirements (optional)
│       └── {package-name}.yaml    # Shared package requirements
├── requirements_doc/              # Compiled requirements document
│   ├── title.txt
│   ├── printmark.yaml
│   └── introduction.md
├── requirements_report/           # Requirements traceability matrix
│   ├── title.txt
│   ├── printmark.yaml
│   └── introduction.md
├── user_guide/                    # User and integrator guide
│   ├── title.txt
│   ├── printmark.yaml
│   ├── introduction.md
│   └── {section}.md               # Additional content sections (optional)
├── verification/                  # Verification design documentation
│   ├── title.txt
│   ├── printmark.yaml
│   ├── introduction.md
│   ├── {system-name}.md           # System verification design
│   ├── {system-name}/
│   │   ├── {subsystem-name}.md    # Subsystem verification design (may nest)
│   │   └── {unit-name}.md         # Unit verification design
│   ├── ots.md                     # OTS section heading (optional)
│   ├── ots/                       # OTS verification files (optional)
│   │   ├── {ots-name}.md          # Runtime OTS verification evidence
│   │   └── tools/
│   │       └── {tool-name}.md     # OTS tool verification (CI self-validation evidence)
│   ├── shared.md                  # Shared package section heading (optional)
│   └── shared/                    # shared package verification files (optional)
│       └── {package-name}.md      # Shared package verification evidence
├── ots/                           # OTS software catalog document collection (optional)
│   ├── title.txt
│   ├── printmark.yaml
│   └── introduction.md
├── overview/                      # High-level project overview document collection (optional)
│   ├── title.txt
│   ├── printmark.yaml
│   └── introduction.md
└── tools_validation_report/       # Tool version validation document collection (optional)
    ├── title.txt
    ├── printmark.yaml
    └── introduction.md
```

# Source and Test Trees

> **Pattern only** — no template starter files are provided for source or test trees.

All trees mirror the Software Item Hierarchy — subsystems nest to any depth, units may
appear directly under a system or under any subsystem level.

**C# projects** use `src/` and `test/` with PascalCase names:

```text
src/
└── {SystemName}/
    ├── {SystemName}.csproj
    ├── {UnitName}.cs                # System-level unit (optional)
    └── {SubsystemName}/             # Mirrors hierarchy; may nest
        └── {UnitName}.cs            # One class file per unit

test/
├── {SystemName}.Tests/
│   ├── {SystemName}.Tests.csproj
│   ├── {SystemName}Tests.cs         # System-level integration tests
│   └── {SubsystemName}/             # Mirrors src/ subsystem hierarchy
│       ├── {SubsystemName}Tests.cs  # Subsystem-level integration tests
│       └── {UnitName}Tests.cs       # Unit tests
└── OtsSoftwareTests/                # Repo-level OTS integration tests (one file per OTS item) (optional)
```

**C++ projects** use `include/`, `src/`, and `test/` with snake_case names:

```text
include/
└── {system_name}/
    └── {subsystem_name}/            # Mirrors hierarchy; may nest
        └── {unit_name}.hpp          # public API header - installed with the package

src/
└── {system_name}/
    └── {subsystem_name}/            # Mirrors hierarchy; may nest
        ├── {unit_name}.cpp          # implementation
        └── {unit_name}_impl.hpp     # internal header - not part of the public API

test/
├── {system_name}_tests/
│   └── {subsystem_name}/            # Mirrors hierarchy; may nest
│       └── {unit_name}_tests.cpp    # unit tests mirroring src/ hierarchy
└── ots_software_tests/              # Repo-level OTS integration tests (one file per OTS item) (optional)
```

# Review Sets

`.reviewmark.yaml` defines review sets organized by the same system/subsystem/unit
hierarchy. For design principles, naming conventions, and file-pattern guidance see
the `reviewmark-usage.md` standard.

# Document Pipeline Notes

Each document collection is compiled with `printmark --strict` and validated by FileAssert. Three points apply to every
repository built from this template:

- **Every chapter must be listed.** PrintMark compiles only the files that a collection's `printmark.yaml` lists, so a
  Markdown file added to the folder but not listed is silently missing from the PDF. The `doc-sets` check of
  `lint.ps1` fails when a `.md` file under a collection folder (outside `generated/`) matches no `files` entry of
  that project; only files declaring `printmark: 1` are projects.
- **Requirements and Trace Matrix are built in two passes.** The PrintMark OTS requirement lists the FileAssert checks
  of the `requirements` tag (the Requirements and Trace Matrix PDFs) as its tests, and that evidence exists only after
  the PDFs are compiled. CI therefore runs a non-enforcing ReqStream run (reports and matrix), PrintMark for both
  PDFs, and FileAssert (`requirements` tag), then the enforcing ReqStream run (`--enforce`), a recompile of both
  PDFs, and FileAssert again. DocDown's `.github/workflows/build.yaml` ("pass 1" and "pass 2" steps) is the
  reference. See the comments in `.fileassert.yaml`, `docs/requirements_doc/printmark.yaml`, and
  `docs/requirements_report/printmark.yaml`.
- **`--strict` exits 0 on Warnings.** Findings such as `PM0004` or `PM0007` are warnings that `--strict` does not
  turn into a failure, so read the PrintMark output in the CI log. A literal `<Name>` or `[` in requirement text
  (rendered into the Requirements document) must be put in backticks.

# Conformance Checking

When auditing a repository against this standard:

- **Optional items**: Absence of any *(optional)* item is not a violation
- **`generated/` folders**: Absence is not a violation - they are created by the build
- **`docs/theme/dema.theme.yaml`**: The DEMA house theme shared fleet-wide. Compare it byte-for-byte with the
  template's copy and never fork it per collection; repository-specific styling belongs in the `overrides` key of a
  collection's `printmark.yaml`
- **`docs/images/hero.png`**: Not provided by the template - each repository renders its own from its customized
  `docs/images/hero.svg` with `docs/images/render-hero.ps1` and commits it; a missing or stale PNG is a
  violation once the README shows the banner (`pwsh docs/images/render-hero.ps1 -Check`)
- **`AGENT-NOTES.md`**: Compare only the title and section headings with the template's; the entries are repository
  data managed by the orchestrator agent alone, so never rewrite, reorder, or remove them during Sync or Recreate.
  Scaffold may create the file from the template and Sync may restore a missing section heading, nothing more
- **`bin/` and `obj/` folders**: Build outputs - not subject to conformance checking
- **`scripts/ProjectScripts.psm1`**: Not provided by the template repository - the Agents release zip delivers it.
  Compare it byte-for-byte with the copy in the Agents release and never edit it; refresh it by extracting a newer
  release. Repository-specific script behavior belongs in the `[PROJECT-SPECIFIC]` blocks of `build.ps1`,
  `lint.ps1`, and `fix.ps1`. The scripts themselves are compared against the template's for structure (scope
  switches, usage text, `[PROJECT-SPECIFIC]` blocks), not byte-for-byte, because they belong to the project
- **`build.ps1` project data**: The `[PROJECT-SPECIFIC]` block of `build.ps1` holds `$RuntimeReads`, `$ProjectAliases`
  (short `-Project` names no rule can derive, empty by default), and `$ProjectRoots` (default `src`, `test`, `tools`);
  these are data a repository fills in, not structural differences. `build.ps1` picks the `dotnet test` arguments
  itself from the test platform in `global.json` (Microsoft.Testing.Platform or VSTest), so a repository does not
  customize them
- **Extra files**: Additional files not listed here (CI workflow definitions,
  tool-specific configuration) are not violations unless they conflict with the
  standard layout
