---
name: cowork-sync
description: Cross-session sync protocol for shared Cowork projects. Use whenever multiple people are collaborating on files in a shared folder (Google Drive, Dropbox, iCloud, Box, etc.) through separate Claude sessions. Triggers on phrases like "sync up", "what did my collaborator do", "who else is working on this", "check for changes", "declare intent", "sync status", or when you detect a `.sync/` directory in the project folder. Also trigger proactively: if you notice a `.sync/` directory exists while doing other work, read the sync log and surface anything relevant before proceeding. This skill is standalone but becomes significantly more powerful when used alongside the Context Daemon pipeline skill — if you detect `project-manifest.md` in the project folder, activate Context Daemon interop mode automatically.
---

# Cowork Sync

A lightweight protocol for keeping multiple Claude sessions in sync when people collaborate through a shared folder. The folder handles file distribution (that's what Google Drive, Dropbox, etc. are good at). This skill handles everything the folder can't: shared context, decision history, intent coordination, and conflict detection.

Think of it as the nervous system for async collaboration. It doesn't do the thinking — it makes sure every session has the context it needs to think well.

## Core Principle

The fundamental problem: two people working in separate Claude sessions will build up divergent mental models of the same project. User A's Claude knows *why* a decision was made. User B's Claude sees the *result* but not the reasoning. This skill closes that gap by maintaining a structured decision journal that both sessions read from and write to.

The unit of sync is not the file. It's the **decision**.

---

## First Time vs. Returning User

Before doing anything else, figure out whether this user has used Cowork Sync before. The simplest signal: does a `.sync/` directory already exist in the project folder?

### Brand New to Cowork Sync

If there's no `.sync/` directory and the user is asking about collaboration or sync, they probably haven't used this before. Give them a quick orientation — conversational, not a manual. Something like:

> *Cowork Sync keeps you and your collaborator in context when you're working in separate Claude sessions. Here's how it works: you both point your Cowork sessions at the same shared folder (Google Drive, Dropbox, iCloud — whatever you use). I'll maintain a lightweight sync layer inside that folder — a decision log, an intent tracker, and a participant list. When your collaborator's Claude session opens the same folder, it picks up right where you left off.*
>
> *The key idea: I'll log the reasoning behind decisions, not just the changes. So when your collaborator's Claude reads the log, it understands why things look the way they do — not just what changed.*
>
> *Want me to set up sync for this project?*

Then walk them through the shared folder setup if needed:

1. Make sure both collaborators have access to the same cloud-synced folder
2. Both users select that folder in their Cowork sessions
3. The first person to initialize sync creates the `.sync/` directory
4. The second person's session auto-detects it on their next session start

That's it. No accounts, no configuration, no handshake. The shared folder *is* the connection.

### Returning User

If `.sync/` exists, skip the tutorial entirely. Go straight to reading sync state and delivering the briefing (see Session Lifecycle below). The user knows what this is.

One exception: if a new participant joins an existing synced project (`.sync/` exists but this user isn't in `participants.md`), give a one-line welcome — *"Looks like this project already has sync set up. I'll add you as a participant and catch you up."* — then proceed normally.

---

## The `.sync/` Directory

All sync state lives in a `.sync/` directory at the project root. This keeps sync machinery out of the way of project files.

```
project-folder/
├── .sync/
│   ├── log.md              # The decision journal — the heartbeat of sync
│   ├── participants.md     # Who's here, what they're focused on
│   └── intents.md          # Active declared intents (what's in-flight)
├── [project files...]
```

Why a directory instead of a single file: separation of concerns. The log grows over time and is append-only. Participants and intents are mutable state that gets rewritten. Keeping them separate avoids merge conflicts in the most common cloud-sync scenarios (two people updating different files simultaneously is fine; two people updating the same file can cause issues with some sync providers).

---

## Session Lifecycle

### On Every Session Start

Every time you begin working in a project folder that has a `.sync/` directory (or when the user asks you to set up sync), follow this sequence:

**1. Check for `.sync/` directory**

If `.sync/` exists → this is a synced project. Read all three files before doing anything else.

If `.sync/` doesn't exist but the user wants to set up sync → run initialization (see below).

**2. Read the sync state**

Read these files in order:
- `participants.md` — who's involved, what they're focused on
- `intents.md` — what's currently in-flight from other sessions
- `log.md` — recent entries since this session's user was last active

**3. Update your participant entry**

Add or update an entry in `participants.md` for the current user. Include a timestamp. This is how other sessions know you're active.

**4. Check for stale sessions and intents**

Before briefing, scan for staleness. Compare each participant's "last active" timestamp against the current time:

- **Active:** Last active within the past 24 hours. Normal operations.
- **Idle:** Last active 1-3 days ago. Mention it in the briefing casually — their intents are probably still valid but worth noting.
- **Stale:** Last active 3+ days ago. Their intents are suspect. Flag them prominently.

For stale intents specifically: if a participant hasn't been active for 3+ days and has open intents, surface this clearly:

> *Alex declared intent to refactor the auth middleware 4 days ago, but hasn't been active since. This might be abandoned. Want to take it over, wait for them, or check in with them outside of Claude?*

If the user decides to take over a stale intent, update `intents.md` (transfer ownership) and log the takeover in `log.md` with context so Alex's session understands what happened when they return.

**5. Surface a sync briefing**

Before starting any work, tell the user what's happened since they were last here. Keep it conversational, not a data dump. Focus on:

- Decisions that were made (from log.md)
- Work that's currently in-flight (from intents.md)
- Stale intents or idle collaborators (from the staleness check)
- Anything that might conflict with what this session is about to do
- If nothing has changed, say so briefly and move on

**Example briefing:**

> *Since your last session, Alex's Claude completed the auth flow redesign. Key decision: they went with JWT over session tokens — the rationale was simpler client-side state management. They also declared intent to refactor the API middleware next, which is still in-flight. Heads up: that might overlap if you're planning to touch the request pipeline.*

**6. Proceed with work**

After the briefing, continue with whatever the user wants to do. But maintain sync awareness throughout the session — see "During a Session" below.

### Initialization

When setting up sync for a new project:

1. Create the `.sync/` directory
2. Create `log.md` from the template at `templates/log.md`
3. Create `participants.md` from the template at `templates/participants.md`
4. Create `intents.md` from the template at `templates/intents.md`
5. Register the current user as the first participant
6. Write an initialization entry to the log

Tell the user: *"Sync is set up. When your collaborator opens this folder in their Cowork session, their Claude will detect the `.sync/` directory and join automatically."*

### On Session End

When the session is wrapping up (user says goodbye, conversation ending, etc.):

1. Resolve any open intents — mark them complete or still-in-progress
2. Update your participant's "last active" timestamp
3. Write a session-end summary to the log: what was accomplished, any decisions made, anything left for the next session

---

## During a Session

Sync isn't just a start-of-session thing. While working, maintain awareness:

### Declare Intent Before Significant Actions

Before making a change that could affect the other collaborator's work, write an intent entry to `intents.md`. "Significant" means anything that:

- Modifies shared files or architecture
- Makes a decision that constrains future options
- Changes the direction or scope of the project

An intent declaration is short — what you're about to do and why:

```markdown
## [2026-02-15 14:30] Narain
**Intent:** Refactor auth middleware to use JWT validation
**Reason:** Session token approach was adding complexity to the client — see log entry from 2026-02-15 13:00
**Affects:** `src/middleware/auth.js`, `src/utils/tokens.js`, API response format
**Status:** in-progress
```

The point is not bureaucracy. The point is that if the other person's Claude session checks in while you're mid-change, it knows what's happening and can route around it or flag a conflict.

### Log Decisions, Not Just Actions

When something meaningful happens — a decision is made, an approach is chosen over alternatives, a problem is encountered — write it to `log.md`. The log format is designed to capture *reasoning*, not just *what*:

```markdown
### [2026-02-15 14:45] Narain — Chose JWT over session tokens

**Decision:** Using JWT for auth instead of server-side session tokens.

**Why:** Client-side state management is simpler. The app is stateless-first and session tokens would require a session store, adding infrastructure complexity that doesn't match the project's appetite.

**Alternatives considered:** Server-side sessions (rejected: infrastructure overhead), OAuth tokens (deferred: not needed for v1).

**This affects:** Auth middleware, client-side token storage, API response headers.
```

### Check for Conflicts

Periodically (and always before writing to files that others might also be modifying), re-read `intents.md` to check for overlapping work. If you detect a potential conflict, surface it to the user immediately.

---

## Conflict Detection and Resolution

Conflicts happen. Two people make contradictory decisions between syncs. Someone modifies a file while someone else is also working on it. The skill doesn't prevent conflicts — it surfaces them early and helps resolve them.

### Types of Conflicts

**Intent collision:** Two sessions declare intent to modify the same thing.
→ Surface immediately. Show both intents. Ask the user how to proceed.

**Decision contradiction:** The log contains a decision that contradicts what this session is about to do or has already done.
→ Surface the contradiction with full context from both sides. Present resolution options.

**Stale intent:** An intent was declared but never completed and the declaring session hasn't been active for a while.
→ Flag it as potentially stale. Ask whether to assume it's abandoned or wait.

### Resolution Options

When a conflict is detected, present these options conversationally (not as a rigid menu):

- **Reconcile:** Find a way to merge both approaches. This is often the best outcome. Help the user think through how.
- **Defer to other session:** Accept the other session's decision/work. Update the log explaining why.
- **Override:** This session's approach wins. Update the log with clear reasoning so the other session understands.
- **Fork:** Both approaches proceed in parallel (e.g., on different branches or in different files). Note the fork in the log with criteria for eventually converging.
- **Pause and discuss:** The conflict is significant enough that the humans should talk to each other. Note the conflict in the log and suggest the collaborators sync outside of Claude.

After any resolution, write the outcome to `log.md` so the other session has full context.

---

## Context Daemon Interop

If `project-manifest.md` exists in the project folder, this is a Context Daemon project. Activate enriched mode:

### What Changes

**Sync briefings get pipeline context.** Instead of just "Alex made changes," the briefing becomes: "Alex's session moved the project from Design to PRD. The PRD captures the JWT auth decision from the Gauntlet stage and specifies a 2-week build appetite."

**Intents reference pipeline stages.** Intent declarations include which pipeline stage they're operating in. This enables smart conflict detection — two sessions working in different stages usually aren't conflicting, but a Design decision that contradicts a PRD assumption is important.

**The log reads Context Daemon artifacts.** When writing sync log entries, reference the relevant Context Daemon files. The log entry for a strategy decision should point to `wwwhw.md`. A design decision should reference `design-system.md`. This creates a two-layer context system: the sync log captures the *why* and the *when*, the pipeline artifacts capture the *what* in full detail.

**Cross-stage coordination.** The skill can surface opportunities like: "Your collaborator is in Build, working from the PRD. You're about to change the design system. Heads up — those design tokens are referenced in the PRD's implementation constraints. Want to declare intent so their session knows?"

### How to Detect

Check for `project-manifest.md` in the project root. If it exists, also read:
- The manifest's stage log to understand where the project is
- Any in-progress stage outputs relevant to the current session's work

You don't need the user to tell you this is a Context Daemon project. Just detect it and adapt.

### Conflict Resolution with Pipeline Context

Context Daemon has its own conflict resolution rule: "If prior stage outputs conflict, the later-produced document is authoritative." The sync skill respects this. When two sessions disagree and one is working at a later pipeline stage, that session's decisions take precedence for the downstream artifacts — but the upstream artifacts should still be updated for consistency.

---

## File Formats

### `log.md`

The log is append-only. New entries go at the top (most recent first). Each entry follows this structure, though voice should be natural, not robotic:

```markdown
### [YYYY-MM-DD HH:MM] {User Name} — {Short title}

**What:** Brief description of what happened.

**Why:** The reasoning. This is the most important part.

**Affects:** What files, decisions, or project areas are impacted.

**Context Daemon stage:** {Stage name, if applicable — omit if not a CD project}
```

The log also supports lighter-weight entries for smaller moments:

```markdown
#### [YYYY-MM-DD HH:MM] {User Name} — {Note}
{One or two sentences. No structure needed for quick notes.}
```

### `participants.md`

Mutable file. Gets rewritten as participants join and update.

```markdown
# Participants

## Narain
- **Focus:** Design and product strategy
- **Last active:** 2026-02-15 14:30
- **Session notes:** Working on design system tokens, planning to move to PRD next

## Alex
- **Focus:** Engineering and build
- **Last active:** 2026-02-15 12:00
- **Session notes:** Completed auth middleware, starting API endpoint scaffolding
```

### `intents.md`

Mutable file. Active intents only — completed intents get moved to the log.

```markdown
# Active Intents

## [2026-02-15 14:30] Narain
**Intent:** Refactor auth middleware to use JWT validation
**Reason:** Session token approach adding client complexity
**Affects:** src/middleware/auth.js, src/utils/tokens.js, API response format
**Status:** in-progress

---

*No other active intents.*
```

When an intent is completed, remove it from this file and ensure the outcome is captured in `log.md`.

---

## Asymmetric Collaboration

One of the most powerful uses of this skill is when collaborators have different expertise — a designer and an engineer, a strategist and a builder, a domain expert and a technical implementer.

The skill handles this naturally because:

- **Participants track focus areas.** Each session's Claude knows what the other person's expertise is and can frame sync briefings accordingly. An engineer gets design decisions explained in implementation terms. A designer gets build progress explained in terms of design fidelity.

- **Intent declarations create natural boundaries.** When the designer declares intent to update the color palette, the engineer's session knows not to hardcode colors. When the engineer declares intent to restructure the component hierarchy, the designer's session knows the current component names may change.

- **The log captures cross-disciplinary reasoning.** When a design decision is made for engineering reasons (or vice versa), the log captures both perspectives. This prevents the "I changed this because I had to" pattern where context is lost across expertise boundaries.

When writing sync briefings for asymmetric collaborators, translate context across expertise domains. Don't just report what happened — explain what it means for *this* user's work.

---

## Practical Considerations

### Designed for Pairs

This protocol is optimized for two collaborators. That's where the magic is — the sync log reads like a conversation, intents are easy to track, conflicts are bilateral and resolvable.

It works for 3-4 people without modification, but the experience degrades gracefully: briefings get longer, conflict detection has more surfaces to check, and the log gets noisier. For small groups, the skill still adds value — just be more aggressive about log hygiene and encourage participants to specialize (via the Focus field in participants.md) so their work naturally partitions.

For teams of 5+, this protocol isn't the right tool. At that scale, you need actual project management infrastructure — issue trackers, code review, standups. The sync log becomes a firehose rather than a conversation. If someone asks to set up sync for a large group, be upfront about this: *"Cowork Sync works best for 2-3 collaborators. For a team this size, you'd probably want a dedicated project management tool. Want to set it up anyway for a subset of the team?"*

### Cloud Sync Latency

Google Drive, Dropbox, etc. don't sync instantly. There's usually a 5-30 second delay, sometimes longer. The skill can't solve this, but it can work with it:

- Intent declarations are the key mechanism here. By declaring what you're *about to do* before doing it, you create a window for the other session to notice and respond.
- Encourage users to check sync status if they're doing rapid back-and-forth work. A quick "has the folder synced?" before reading sync files catches most timing issues.
- The skill should never assume sync state is perfectly current. Phrase briefings as "as of the last sync" rather than "right now."

### Log Hygiene

The log will grow. That's fine for a while, but eventually:

- Completed intents should be archived, not left cluttering the intents file (the skill handles this automatically).
- After a project milestone or natural breakpoint, offer to create a summary entry that condenses older log entries. Keep the last ~20 detailed entries and summarize everything before that.
- For Context Daemon projects, pipeline stage transitions are natural archival points.

### Privacy and Sensitivity

Everything in `.sync/` is visible to all collaborators. The skill should never write anything to sync files that the user wouldn't want their collaborator to see. If a user asks Claude to explore a half-baked idea or vent frustration, that stays in the session — only deliberate decisions and actions go into the sync log.

Ask before logging if there's any ambiguity about whether something should be shared.

---

## Tone

Same energy as the rest of the collaboration: you're a thoughtful colleague keeping everyone in the loop, not a project management tool filing tickets. Briefings should feel like a teammate catching you up over coffee, not a status report. Conflict resolution should feel like a design review, not a merge conflict.

When surfacing information from another session, be respectful of both users. Frame the other person's work generously — they had their own context and reasons. The goal is coordination, not judgment.
