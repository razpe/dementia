---
name: dementia
description: Use when a session's context window is getting large or the agent is slowing down / losing the thread, or when the user says "give yourself dementia", "forget what you don't need", "shed context", "trim the window", or "selective amnesia". Sheds finished work from the window while leaving a recoverable one-line trail, then guides a compaction. Keeps the agent in its sharp zone without losing anything.
---

# dementia — selective, recoverable context shedding

A long session doesn't just make the model slower — once the window fills up, attention spreads thin and the agent gets dumber: it forgets what matters, repeats itself, loses the thread. `dementia` keeps it in its sharp zone by forgetting what it no longer needs — and leaving itself a one-line note on where to find it again if it ever does.

## The honest constraint (do not overclaim)

You **cannot** surgically delete individual messages from a running session — the context window is append-only. Only a compaction (or a fresh chat) actually resets it. So `dementia` does not fake message-deletion. It does the real, honest version: decide what is safe to forget, write down where each dropped thing still lives, then guide a `/compact` that keeps the active work and sheds the logged dead weight. Nothing is lost — it just stops clogging the window.

## Procedure

1. **Scan** the session and sort everything into two buckets:
   - **Active — KEEP:** the current task and open threads, unresolved decisions, files mid-edit, anything you still have to act on.
   - **Dead weight — SHED:** files fully read and finished with, resolved tangents, abandoned approaches / dead ends, large tool dumps already distilled into a decision, completed to-dos.
   - When unsure, keep it. Only shed what is clearly done.

2. **Log before you forget.** Append ONE line per shed item to the dementia-log (default `./dementia-log.md`, or the project/session dir):
   ```
   - [HH:MM] forgot: <what> → lives: <where it's recoverable>
   ```
   *Where* must be durable and specific — a file path, a git SHA, a saved note, a URL, or a command that re-derives it.
   **Invariant (the contract): never shed anything that exists ONLY in the context you're about to drop.** If it isn't already stored somewhere durable, write it down first, *then* shed it. Recoverable, or it doesn't get forgotten.

3. **Guide the compaction.** You can't run the reset yourself — present the exact command for the user to run:
   ```
   /compact Keep: <active work, named explicitly>. Preserve the pointer to dementia-log.md. Drop: <the logged dead weight>.
   ```
   (Optional: wire a PreCompact hook to the log and automatic compactions follow the same keep/shed guidance too.)

4. **Confirm** in one short message: how many items you shed, the log path, and that every one is recoverable from the log.

## Rules

- Keep the log SHORT — one line per item, append-only, human-readable. It's a sticky note, not an archive.
- Never shed the active task or anything unsaved. Recoverability is the whole point.
- Honest framing only: this is selective, guided, *recoverable* forgetting — not message deletion. If you're tempted to claim more, don't.
- The best forget is the one you didn't need to make: if the window is still light, say so and skip the compaction.
