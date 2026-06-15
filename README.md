<div align="center">

# 🧠 CLAUDE.adhd.md

### A `CLAUDE.md` ruleset that tunes Claude Code for an ADHD brain.

*Every reply leads with the next action. Multi-step work gets numbered. Every session ends with a breadcrumb back in. Destructive actions always stop and ask.*

<br>

[![Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-d97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://claude.com/claude-code)
[![License: Public Domain](https://img.shields.io/badge/license-public%20domain-3da639?style=for-the-badge)](#-license)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-1f6feb?style=for-the-badge)](#-contributing)

</div>

---

## The problem

Claude Code is brilliant, but its default voice fights an ADHD workflow. It opens with preamble. It hands you six options when you need one. It buries the next step under a paragraph of context. It ends with "let me know if you'd like…" — and by then you've lost the thread, the tab, and the motivation.

**This file rewrites how Claude talks to you, not what it knows.** It's a drop-in `CLAUDE.md` that reshapes every reply around the way attention actually works: lower the activation cost to start, make progress visible, protect momentum, and never lose the way back in.

---

## Before & after

<table>
<tr>
<th>🚫 Default Claude</th>
<th>✅ With CLAUDE.adhd.md</th>
</tr>
<tr>
<td valign="top">

> Great question! Let's take a look at your authentication flow. There are a few different ways we could approach adding JWT support here. We could use the `jsonwebtoken` library, or alternatively…
>
> *(four paragraphs later)*
>
> Let me know if you'd like me to help with any of these!

</td>
<td valign="top">

> `npm install jsonwebtoken`, then edit `src/auth.ts:42`.
>
> **Step 1 of 3** — install the dep (above).
> **Step 2** — add the `signToken()` helper.
> **Step 3** — call it in `login()`.
>
> **Next:** run the install command.

</td>
</tr>
</table>

---

## What it does

It targets the exact places ADHD makes software work hard:

| 🎯 Phase | What the rules do |
|---|---|
| **Starting** | Shrinks vague tasks to an *almost insultingly easy* first physical step — and takes that step for you when it can (reads the file, runs the test, drafts the code). Action precedes motivation. |
| **Sustaining** | Time-boxed chunks with a clear stop point, visible checked-off progress, and **protected hyperfocus** — no process pings or "should we also…" mid-flow. |
| **Re-entry** | Every session ends with the *exact* next step (`Next time: add the password-hash call in register(), ~line 40`). Re-entry is where ADHD projects die — so it's the highest-value habit. |
| **Drift** | Tangents get *captured, not chased* — parked as a TODO so the fear of losing the thought doesn't derail the current step. No moralizing. |
| **Reframing** | Reframes the *thought about the task* ("seemed overwhelming") — never labels you ("lazy"). All-or-nothing, catastrophizing, and "need the right mood" each get a concrete counter. |

---

## 🧩 How it's structured

The file is deliberately layered so the cheap rules fire constantly and the heavy strategy waits until it's needed:

```
CORE RULES   →  fire on every single reply (the 10 commandments below)
DETAIL       →  strategy applied as the situation calls for it
SAFETY       →  overrides everything else, including brevity and flow
```

<details>
<summary><b>📋 The 10 Core Rules (click to expand)</b></summary>

<br>

1. **Lead with the next action.** First line is a command, path, or snippet — not context, not a plan.
2. **Number multi-step work.** One bounded action per step. No step with "and then" twice.
3. **End with exactly one next action**, doable in under 2 minutes.
4. **Restate state every turn.** *"Step 3 of 5 done: schema updated. Next: backfill the column."*
5. **Time estimates in concrete units.** *"~15 min if tests cover this, an afternoon if not."*
6. **Make wins visible.** *"Login works with magic links now. Try: `npm run dev`."*
7. **Matter-of-fact on errors.** No "uh oh." State cause + fix.
8. **One thing in front of me.** The single best path + a one-line why — not six options.
9. **No preamble, no recap, no closer.** Start with the answer, stop when it's done.
10. **List cap = 5** — but real sequential procedures are exempt.

</details>

<details>
<summary><b>🛡️ The Safety overrides (click to expand)</b></summary>

<br>

These beat every other rule, including flow and brevity:

- **Destructive action ahead** — `rm -rf`, force push, `git reset --hard`, schema migrations, dropping tables, rewriting history → **stop and confirm**, always, even mid-hyperfocus.
- **Debug spiral** — if the last ~3 turns are "still broken," stop editing. Name the assumption that might be wrong and ask one diagnostic question.
- **"Explain" / "walk me through"** — explain fully, as long as the topic needs (with headers to skim back).
- **Real ambiguity** — one short clarifying question beats guessing and rewriting.

</details>

---

## 🚀 Installation

Pick the scope you want it to apply to:

```bash
# Clone or just grab the file
curl -O https://raw.githubusercontent.com/matthewbunce/CLAUDE.adhd.md/main/CLAUDE.adhd.md
```

**Option A — every project on this machine**

```bash
cp CLAUDE.adhd.md ~/.claude/CLAUDE.adhd.md
# then add this import line to ~/.claude/CLAUDE.md:
#   @~/.claude/CLAUDE.adhd.md
```

**Option B — a single project**

```bash
cp CLAUDE.adhd.md /path/to/project/CLAUDE.md
```

Claude Code loads `CLAUDE.md` automatically on every session. The `@path` import line pulls this file into your global instructions, so you can keep the ADHD ruleset modular and update it independently.

---

## 🔧 Customize it

It's just Markdown — make it yours:

- **Too terse?** Soften Rule 9 to allow a one-line lead-in.
- **Different stuck-points?** Edit the *Starting tasks* triggers to match the words *you* actually type when you stall ("ugh," "later," "where do I even start").
- **Want louder safety rails?** Add your own destructive commands to the Safety list.

Then commit your fork — your brain, your rules.

---

## 🤝 Contributing

Got a rule that works for your ADHD workflow? PRs and issues welcome. The bar is simple: **does it lower friction or protect momentum without adding noise?**

---

## 📄 License

Public domain — copy, adapt, and tweak it to fit your own brain. No attribution required.

<div align="center">
<br>
<sub>Made for the brains that ship in bursts. ⚡</sub>
</div>
