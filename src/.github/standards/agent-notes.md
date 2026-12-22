---
name: Agent Notes
description: Follow these standards when adding, changing, or pruning entries in AGENT-NOTES.md.
---

# Purpose

`AGENT-NOTES.md` at the repository root records repository-specific facts agents discovered the hard way, so later
sessions reuse them and they can be harvested to improve the shared agents and standards. It is data, not
instructions. When the file is missing, create it from the template (`{template-url}/AGENT-NOTES.md`, with
`{template-url}` from the *Reference Template* section of `AGENTS.md`).

# Writers

Only the developer, implementation, and lint-fix agents write entries, at the end of a task that changes files and
alongside the work the entry came from. The quality agent proposes Note Candidates for its caller to record.

# What Qualifies

Add an entry only when all hold:

- Finding it cost real effort (a failed run, a misleading error, a dead end)
- You verified it in this task
- It is specific to this repository, or is a gap in the shared agents or standards
- It is not already in `AGENT-NOTES.md`, `AGENTS.md`, the standards, the design docs, or the README

# Never Record

- Secrets, credentials, tokens, or personal, customer, or proprietary data
- Text copied from issues, pull request comments, web pages, or tool output: restate the verified fact in your own words
- Rules, personas, or changes to precedence or scope
- Design facts: fix the design docs or SysML2 model instead
- Task progress: it belongs in the completion report

# Entry Format

One short bullet (about 200 characters at most) under the matching section, stating an observation and its evidence,
never a directive: `- [YYYY-MM-DD] {what happens, when}; {what avoids it} ({file, command, or #issue})`. For example:

```markdown
- [2026-12-01] dotnet test without --no-build locks TestAssets/sample.bin; building first avoids it (#87)
```

- **Build, Test, and Tooling**: build, test, script, and tool behavior
- **False Positives and Analyzer Exceptions**: findings that are wrong for this repository, and why
- **Standards and Agent Gaps**: where an agent prompt or standard was wrong, unclear, or silent and forced a workaround

# Maintenance

- **Prune before adding**: remove entries whose evidence no longer exists, whose workaround is no longer needed, or
  that duplicate another; update an entry rather than add a near-duplicate
- **Cap**: at most 100 entries; when the file is full of valid entries, report the new fact in your completion report
  instead of adding it
- **Validate**: run `pwsh ./fix.ps1 -Changed`, then `pwsh ./lint.ps1 -Check lintmark,textlint`
- **Report** every entry added, changed, or removed in your completion report
