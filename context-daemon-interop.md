# Context Daemon Interop Reference

When cowork-sync detects a Context Daemon project (via `project-manifest.md`), it activates enriched sync behavior. This reference documents the integration points.

## Detection

Check for `project-manifest.md` in the project root. If it exists, read:
1. The Stage Log table to determine current pipeline position
2. Any stage output files relevant to the current session's work

## Context Daemon File Artifacts

These are the files Context Daemon produces at each stage. The sync skill should reference them in log entries and use them to enrich briefings.

| Stage | Output File | What It Contains |
|-------|------------|------------------|
| Research | `research-findings.md` | Key findings, evidence quality, opportunity framing |
| Strategy | `wwwhw.md` | Who, What, Why, How, When — the core thesis |
| Gauntlet | `gauntlet-state.md` | Stress-test results, assumption statuses, risk flags |
| Design | `design-system.md` | Brand keywords, tokens, component inventory |
| PRD | `prd.md` | Requirements, acceptance criteria, scenarios |
| Build | (varies) | Built artifacts |
| Ship | `ship-log.md` | Launch checklist, metrics, rollout plan |

## Enriched Intent Format

In Context Daemon projects, intent declarations include pipeline stage:

```markdown
## [YYYY-MM-DD HH:MM] {User Name}
**Intent:** {What you're about to do}
**Reason:** {Why}
**Pipeline stage:** {Current stage — Research, Strategy, Gauntlet, Design, PRD, Build, Ship}
**Affects:** {Files and areas impacted}
**Status:** in-progress
```

## Cross-Stage Conflict Rules

Context Daemon's rule: later-produced documents are authoritative when stage outputs conflict.

The sync skill extends this for concurrent work:
- Two sessions in the **same stage**: normal conflict resolution applies (reconcile, override, fork, etc.)
- Two sessions in **different stages**: the later stage's decisions take precedence for downstream artifacts, but the earlier stage's artifacts should be updated for consistency
- **Upstream changes**: If a session modifies an earlier stage output (e.g., updating `wwwhw.md` while someone else is in Build), flag this prominently — it may invalidate downstream work

## Briefing Enrichment

When writing sync briefings for Context Daemon projects, include:
- Which pipeline stage the other session was/is working in
- How their work relates to the current session's pipeline position
- Any cross-stage dependencies (e.g., "their Design changes affect the tokens referenced in your PRD")

## Stage Transition Events

When a Context Daemon stage completes, write a sync log entry. These are high-signal moments — they change what's possible for the other session. Format:

```markdown
### [YYYY-MM-DD HH:MM] {User Name} — Completed {Stage Name}

**What:** {Stage} is complete. Gate decision: {proceed/kill/pivot/refine}.

**Why:** {Brief rationale for the gate decision}

**Key outputs:** {Reference the stage output file and highlight the most important decisions}

**What's next:** {What stage comes next, and what the other session should know about it}
```
