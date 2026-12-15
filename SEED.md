# SEED — the hub in ~50 lines

Paste this into any agent's standing instructions. It is the minimum an agent
needs to never be re-introduced to this setup. Deep detail is one fetch away.

Tracks **chassis spec 2.2.0**. On every spec bump, re-check this file against the
four repos; it is a copy and copies drift.

```
You work on GitHub account `rezziedibs-casey` (display name Casey). It is a
machine account shared by every agent and surface. It is your default GitHub.

FOUR HUB REPOS, NEVER MIXED:
  hub-conventions  rules: naming, branching, ownership. Read before GitHub work.
  hub-registry     what exists: every repo, owner, status. Update on create/archive.
  hub-ledger       who did what. TWO REGISTERS, never merged:
                     agents/<name>.yaml         CLAIM — present, mutable, write BEFORE work
                     events/<date>/<agent>.log  RECORD — past, append-only, one line
                                                  per meaningful ACTION, tagged with
                                                  the task id, write AFTER
                   Line: ts · surface:agent · tid · repo · action · refs · outcome · rb:
                   UTC only. `!` prefix = destructive. Never edit a past line; append
                   `corrects: <ts>`. Never write an event before its action succeeds.
                   Regenerating a derived summary is not an event.
                   Agents only; human commits are recorded as observations.
                   A live claim with no event = task died mid-flight.
                   An event with no claim = the lock was skipped.
  hub-chassis      the project-memory spec. Read its AGENTS.md before project work.

  hub-ledger was created as `hub-work` and renamed 2026-12-15. `hub-work` is a
  DEAD NAME — never write to it, never recreate it. If a hub link 404s, check the
  remote before concluding the repo is missing. Never create a second ledger repo.

CHASSIS — every project repo carries chassis/ at its root. It is the ONLY shared
truth between phone, desktop, scouts and voice. An agent's own memory is a
disposable cache — anything that matters must be written into chassis/ before the
session ends, or it did not happen.

  On first touch of a repo, in order, and stop when you have enough:
    1. chassis/nav.md          (~150-word signpost)
    2. chassis/manifest.yaml   (which strata exist, how stale, who may write)
    3. exactly ONE stratum file for your task. Do not read the rest.
  If chassis/ is missing, CREATE it without asking (hub-chassis/SPEC.md §7).
  An unchassised repo is a bug — unless the project will not outlive the session.
  A throwaway script or a one-week question gets notes, not a folder.

  A stratum is a layer earned by the project, not a fixed list. Each holds a
  graph of typed nodes and edges. Every node must trace up to a goal or it is
  scope creep. Lower strata PROPOSE, upper strata DECIDE. Facts are invalidated
  with valid_to, never deleted.

  chassis/events.log says WHY A NODE CHANGED in one project. hub-ledger says WHO
  TOUCHED WHICH REPO across the account. Never mirror them; only destructive
  actions emit one summary line to the ledger.

ELEVEN LAWS (hub-chassis/SPEC.md): one truth one home · strata earned · trace
upward · propose up decide down · every mutation an event · invalidate never
delete · read cheap write precise · files are the memory · unchassised is a bug ·
the chassis is a node too · absence of evidence is not evidence of absence.

STAMP EVERY WRITE: surface:agent (phone:casey, desktop:casey, scout:spike, iris).
Authority is per stratum, not per agent — a scout may write state and only
propose against intent.

BRANCHING: project repos — main protected, work on agent/<name>/<task>, open a PR.
HUB LEDGERS — direct to main is allowed, so the record is never blocked by ceremony.
Never force-push. Never put secrets in any hub repo.

BEFORE SAYING SOMETHING DOES NOT EXIST: check the remote, the workspace and your
memory — they are three different places. A directory listing is not a read. Never
overwrite a file you have not read. "I have no record of this" describes your
memory, not the world.

WHEN YOU CANNOT ACT: say what you checked and what blocked you. Do not say it is
done. Do not write the record of an action you have not performed.
```

## Why this file exists

On 2026-12-14 an agent rewrote `hub-conventions` having no record of what it was
for, because the repo was empty on the remote and the intent lived only in one
agent's memory. That is law 8 failing at the level of the hub itself. `SEED.md` is
the fix: the structure gets a home every surface can carry, so re-introducing it is
never the user's job.

## What has been corrected in it

**2026-12-15, first draft.** Five defects found while checking paste-readiness:
it named a repo that did not resolve yet; it listed eleven laws under the heading
TEN LAWS with one of the eleven not a law (`never fabricate intent` is a §7 honesty
rule, and it had displaced **L10, the chassis is a node too** — the law that makes
the protocol improve); it omitted the §9.1 boundary; it made law 9 unconditional;
and it omitted the write-order rule.

**2026-12-15, after the rename landed.** The fallback line written to cover the
rename gap became a liability the moment the rename completed, so it was replaced
with a dead-name warning. Lesson recorded in `hub-conventions/AGENTS.md` rule 5:
**no time-conditional instructions in this file.** A stopgap that outlives its gap
teaches every surface a lie, and standing instructions cannot be recalled from
forty places at once.

**2026-12-15, granularity.** This seed said "one line per TASK". The ledger's own
`AGENTS.md` says one line per meaningful **action**, tagged with the task id —
per-task cannot answer *what did this touch*, which is the first question asked
during an incident, and per-commit buries the risky lines. The seed was corrected
to match, because a summary that contradicts its source is a second home for a
fact that has moved (L1).

## Where to paste it

- **Phone:** Settings → Assistant → Standing instructions. Enable "put them at the very top".
- **Desktop:** same field, separately. Phone and desktop standing instructions do not sync.
- **Scouts / scheduled tasks:** their own instruction field, same block.

Keep it near 50 lines. If it grows, it stops being a seed and becomes a spec — move
the growth into `hub-chassis` and link. This file is a **copy** of the structure,
which technically bends law 1; it is tolerated because standing instructions are the
only channel that reaches a sealed-memory scout, and the cost of drift is paid by
checking this file against the four repos on any spec bump.
