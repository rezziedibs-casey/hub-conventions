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
                                                  per TASK, write AFTER
                   Line: ts · surface:agent · tid · repo · action · refs · outcome · rb:
                   UTC only. `!` prefix = destructive. Never edit a past line; append
                   `corrects: <ts>`. Never write an event before its action succeeds.
                   Agents only; human commits are recorded as observations.
                   A live claim with no event = task died mid-flight.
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
```

## Why this file exists

On 2026-12-14 an agent rewrote `hub-conventions` having no record of what it was
for, because the repo was empty on the remote and the intent lived only in one
agent's memory. That is law 8 failing at the level of the hub itself. `SEED.md` is
the fix: the structure gets a home every surface can carry, so re-introducing it is
never the user's job.

## What was wrong in the 2026-12-14 draft

Caught on 2026-12-15 while checking whether it was safe to paste.

1. **It named a repo that did not exist yet.** The draft said `hub-ledger` while
   the remote was still `hub-work`. An agent following it literally would find no
   ledger, and the obvious repair is to create one — a second ledger on an account
   whose whole purpose is being the single record. A fallback line was added for
   the gap, then replaced on 2026-12-15 once Sire completed the rename, because a
   fallback pointing at a dead name teaches every agent a dead name.
2. **It listed eleven laws under the heading TEN LAWS, and one of the eleven was
   not a law.** `never fabricate intent` is a §7 honesty rule; it had displaced
   **L10, the chassis is a node too** — the law that makes the protocol improve
   over time. Omitting it from the seed would have taught every agent a protocol
   that never changes.
3. **It omitted the §9.1 boundary.** That chassis events and hub ledger are two
   records that must never be mirrored is the exact confusion that caused the
   original mess, and the seed did not state it.
4. **It made law 9 unconditional.** Spec 2.2.0 exempts a project that will not
   outlive its session. The seed still commanded a folder for everything, so it
   enforced a rule the spec had already qualified.
5. **It omitted the write-order rule.** An event must never be written before the
   action it describes succeeds; the first draft of this ledger broke that on its
   own first day.

## Where to paste it

- **Phone:** Settings → Assistant → Standing instructions. Enable "put them at the very top".
- **Desktop:** same field, separately. Phone and desktop standing instructions do not sync.
- **Scouts / scheduled tasks:** their own instruction field, same block.

Keep it near 50 lines. If it grows, it stops being a seed and becomes a spec — move
the growth into `hub-chassis` and link. This file is a **copy** of the structure,
which technically bends law 1; it is tolerated because standing instructions are the
only channel that reaches a sealed-memory scout, and the cost of drift is paid by
checking this file against the four repos on any spec bump.
