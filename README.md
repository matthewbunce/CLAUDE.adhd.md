# CLAUDE.adhd.md

A `CLAUDE.md` ruleset that tunes [Claude Code](https://claude.com/claude-code) for working with an ADHD developer. Drop it in and Claude's output changes shape: every reply leads with the next concrete action, multi-step work is numbered, sessions end with a re-entry breadcrumb, and destructive actions always stop for confirmation.

## What it does

It rewrites how Claude communicates, not what it knows. The rules target the places ADHD makes software work hard:

- **Starting** — shrinks vague tasks to an "insultingly easy" first physical step, and takes that step for you when it can.
- **Sustaining** — time-boxed chunks, visible progress, and protected hyperfocus (no process pings mid-flow).
- **Re-entry** — every session ends with the exact next step, because that's where ADHD projects die.
- **Drift** — parks tangents as TODOs instead of chasing or moralizing them.
- **Safety** — destructive ops, debug spirals, and real ambiguity override brevity and always interrupt.

The file is split into **Core Rules** (fire on every reply) and **Detail** (strategy applied as the situation calls for it), with a **Safety** section that wins over everything else.

## Usage

Pick the scope you want it to apply to:

```bash
# All projects on this machine
cp CLAUDE.adhd.md ~/.claude/CLAUDE.adhd.md
# then add to ~/.claude/CLAUDE.md:  @~/.claude/CLAUDE.adhd.md

# A single project
cp CLAUDE.adhd.md /path/to/project/CLAUDE.md
```

Claude Code loads `CLAUDE.md` automatically. The `@path` import line pulls a separate file into your global instructions so you can keep this ruleset modular.

## License

Public domain — copy, adapt, and tweak it to fit your own brain.
