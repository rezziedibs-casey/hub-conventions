# SEED.md — history, usage and corrections

Moved out of `SEED.md` on 2026-12-17. SEED.md is the paste-able block and must
stay near 50 lines and under the ~6KB safe whole-file write size, so it cannot
also carry its own changelog. This file is that changelog.

## Where to paste the SEED block

- **Phone:** Settings → Assistant → Standing instructions. Enable "put them at the very top".
- **Desktop:** same field, separately. Phone and desktop standing instructions do not sync.
- **Scouts / scheduled tasks:** their own instruction field, same block.

Standing instructions are the only channel that reaches a sealed-memory scout,
which is why the VOICE clause has to live in the block rather than only in
`STYLE.md`.

## Which file to paste

Paste the fenced block from `SEED.md`. Do not paste `AGENTS.md`: that file is the
full reference and is read, not pasted. `hub-conventions/README.md` points at
AGENTS.md and does not list SEED.md, so treat this section as the routing answer.

On the phone the paste buffer is `workspace/github/SEED.txt`, plain text, ASCII
only, byte-identical to the fenced block. It is a deployment artifact, not a
second source: if it and SEED.md disagree, SEED.md wins and the buffer is a bug.

**Do not paste an older copy.** Drafts before 2026-12-17 tell agents to fall back
to `hub-work`, a dead name; to write one event line per task instead of per
action; and carry no VOICE clause. A stale seed is worse than no seed because it
reads as authority.

## Why SEED.md exists

On 2026-12-14 an agent rewrote `hub-conventions` having no record of what it was
for, because the repo was empty on the remote and the intent lived only in one
agent's memory. That is law 8 failing at the level of the hub itself. `SEED.md` is
the fix: the structure gets a home every surface can carry, so re-introducing it is
never the user's job.

## Corrections made to it

All on 2026-12-15, each found by checking rather than assuming:

- **First draft:** five defects — it named a repo that did not resolve yet; it
  listed eleven laws under "TEN LAWS" with one not a law (`never fabricate intent`
  is a §7 honesty rule, and it had displaced **L10, the chassis is a node too**,
  the law that makes the protocol improve); it omitted the §9.1 boundary; it made
  law 9 unconditional; it omitted the write-order rule.
- **After the rename:** the fallback line written to cover the rename gap became a
  liability the moment the rename completed, so it became a dead-name warning.
  Lesson in `hub-conventions/AGENTS.md` rule 5: **no time-conditional instructions
  here.** A stopgap that outlives its gap teaches every surface a lie, and standing
  instructions cannot be recalled from forty places at once.
- **Granularity:** it said one line per TASK while the ledger says one line per
  meaningful ACTION tagged with the task id. A summary that contradicts its source
  is a second home for a fact that has moved (L1).
- **Write verification:** added after two whole-file writes were silently truncated
  on 2026-12-15, destroying a skill file and a node log. See rule 6 in
  `hub-conventions/AGENTS.md`.
- **Delete verification:** added after a phone workspace copy turned out to hold two
  lines the remote had lost — the noreply signing rule and the note that
  `hub-scratch` does not exist yet. Both were recovered by reading the copy before
  deleting it. See the Delete safety section in `hub-conventions/AGENTS.md`.

## 2026-12-17 — the size problem, and STYLE.md

Sire asked for a house voice for human endpoints (`STYLE.md`, commit `e9f56e3`) and
for it to apply on every surface without being mentioned. The only channel that
reaches a sealed-memory scout is standing instructions, so the clause had to go in
the SEED block.

SEED.md was already 7842 bytes, past the ~6KB ceiling. Adding to it would have been
a destructive rewrite of the file whose own rules warn against destructive rewrites.
So the history sections moved here instead, and SEED.md went to 6414 bytes with the
VOICE clause inside.

**The near-miss, recorded because it is the point.** That first rewrite dropped the
"Where to paste it" section entirely — it was not carried here and not left behind,
so it existed nowhere on the remote. The write reported `succeeded` with a real SHA.
It was caught only by diffing what came back against what went in, and this file is
where it was restored. Reading back a write is not the same as reading back a
*deletion*: a truncated file fails visibly, a cleanly-rewritten one that lost a
section looks perfect. **When a rewrite shrinks a file, list what left and say where
each piece went.**

The general lesson, worth keeping: **a summary file grows by absorbing the material
it was meant to keep out.** SEED.md was written to be short and had quietly become
130 lines, because every "why" wanted to live next to the "what". Anything that
explains a rule belongs in a sibling file, not inside the thing agents paste.

## 2026-12-21 — the seed fell behind its own copy

The phone paste buffer was rebuilt that day with five voice bans the remote seed
did not have: rule of three, em-dash asides in every sentence, bold on the first
phrase of every bullet, citation strings in prose, and "hope that helps". They came
out of `STYLE.md` and never made it into the block, so the file declaring itself
canonical was the weaker of the two. An agent following that rule literally pasted
the worse voice clause. Fixed in commit `738cf9e`.

Two structural changes in the same pass. The block went **ASCII only**: the
2026-12-17 paste arrived in the field with em-dashes, middle dots and section signs
substituted and newlines collapsed, and a corrupted rule is not a broken link, it
reads as fact. And the wrapper prose that used to sit above the block, the
paste-instructions header and the canonical-source footer, moved here. Those are
notes *about* the block; pasted in, they tell an agent to go read a file it has no
reason to read.

**The rule this leaves behind: the VOICE clause in SEED.md is a summary of
STYLE.md and must never be allowed to fall behind it.** A short form with no
stated parent drifts silently, because nothing fails when a ban is missing.
