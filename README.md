# Cowork Sync

Cross-session collaboration for Claude Cowork. Two people, two sessions, one shared folder.

The folder handles file sync. Cowork Sync handles everything else: shared context, decision history, intent coordination, and conflict detection.

## The problem

Two people working in separate Claude Cowork sessions build up divergent mental models of the same project. Your session knows *why* a decision was made. Your collaborator's session sees the result but not the reasoning. Over time, context drifts. Decisions get duplicated or contradicted. Work gets undone.

## The solution

Cowork Sync maintains a lightweight protocol layer — three markdown files in a `.sync/` directory — that both sessions read from and write to. The unit of sync is the **decision**, not the file.

```
project-folder/
├── .sync/
│   ├── log.md              ← decision journal
│   ├── participants.md     ← who's here, what they're focused on
│   └── intents.md          ← what's currently in-flight
├── [your project files]
```

## What it does

**Sync briefings.** Every session starts with a catch-up: what decisions were made, what's in-flight, what might conflict.

**Intent declarations.** Before significant changes, your session declares what it's about to do and why. The other session routes around it or flags a conflict.

**Conflict detection.** Contradictory decisions get surfaced with full context from both sides. Reconcile, defer, override, fork, or pause to discuss.

**Stale session awareness.** Collaborator gone quiet with open intents? The skill flags it. Take over, wait, or check in outside of Claude.

**Asymmetric expertise.** A designer and an engineer get different briefings — context translated across expertise domains.

## Getting started

1. Both collaborators point their Claude Cowork sessions at the same cloud-synced folder (Google Drive, Dropbox, iCloud, Box — anything works)
2. Install this skill in both sessions
3. First person says "set up sync"
4. Second person's session auto-detects the `.sync/` directory

No accounts, no configuration, no handshake. The shared folder is the connection.

## Context Daemon interop

Cowork Sync is standalone — it works with any shared-folder project. But it becomes significantly more powerful alongside [Context Daemon](https://contextdaemon.com), a product development pipeline skill.

When Cowork Sync detects a Context Daemon project (`project-manifest.md` in the folder), it activates enriched mode automatically: briefings gain pipeline stage context, intents reference stages, and cross-stage conflicts get surfaced before they cascade.

## Structure

```
cowork-sync/
├── SKILL.md                              # Core protocol
├── templates/
│   ├── log.md                            # Decision journal template
│   ├── participants.md                   # Participant registry template
│   └── intents.md                        # Active intents template
└── references/
    └── context-daemon-interop.md         # Context Daemon integration reference
```

## Design notes

Optimized for pairs. Works for 3–4 collaborators with graceful degradation. Not designed for teams of 5+.

The three-file split in `.sync/` is deliberate: `log.md` is append-only, `participants.md` and `intents.md` are mutable. Keeping them separate avoids write conflicts in cloud sync providers, where two people editing the same file simultaneously can cause issues.

Everything in `.sync/` is visible to all collaborators. The skill never logs anything the user wouldn't want shared — half-baked ideas and frustrations stay in the session.

## Author

Built by [Narain Jashanmal](https://narain.io). More at [narain.io/cowork-sync](https://narain.io/cowork-sync).
