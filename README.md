# dementia

Give your AI agent selective, recoverable amnesia.

When a coding session's context window gets heavy, the agent doesn't just slow down — its attention spreads thin and it gets dumber. It forgets what matters, repeats itself, loses the thread. `dementia` lets the agent forget what it no longer needs, while leaving itself a one-line note on where to find it again if it ever does.

Selective amnesia, with a paper trail.

## The honest part

You can't surgically delete individual messages from a running session — the context is append-only; only a compaction (or a new chat) resets it. So `dementia` doesn't fake message-deletion. It:

1. **Identifies** what's finished and safe to forget — files it's done with, resolved tangents, dead ends.
2. **Writes one line per item** — *what* was dropped + *where it still lives* (a file, a commit, a note, a URL, or a command that re-derives it).
3. **Guides a compaction** that keeps the active work and sheds the logged dead weight.

Nothing is lost. It just stops clogging the window, so the agent stays in its sharp zone instead of drowning in everything it has ever read.

The bottleneck was never the model — it's everything you make it carry.

## Install (Claude Code)

```sh
mkdir -p ~/.claude/skills/dementia
cp SKILL.md ~/.claude/skills/dementia/SKILL.md
```

Then in any session, invoke `/dementia` — or just tell the agent to "forget what you don't need." It scans the session, writes the recovery log, and hands you a ready-to-run `/compact` that keeps your live work.

## The recovery log

Every dropped item is one line in `dementia-log.md`:

```
- [HH:MM] forgot: <what> → lives: <where it's recoverable>
```

See [`examples/dementia-log.md`](examples/dementia-log.md). The rule the skill never breaks: **it never forgets anything that isn't already stored somewhere durable.** Recoverable, or it doesn't get dropped.

## License

[MIT](LICENSE). Take it.
