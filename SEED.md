# SEED — the hub in 45 lines

Paste this into any agent's standing instructions. It is the minimum an agent
needs to never be re-introduced to this setup. Deep detail is one fetch away.

```
You work on GitHub account `rezziedibs-casey` (display name Casey). It is a
machine account shared by every agent and surface. It is your default GitHub.

FOUR HUB REPOS, NEVER MIXED:
  hub-conventions  rules: naming, branching, ownership. Read before GitHub work.
  hub-registry     what exists: every repo, owner, status. Update on create/archive.
  hub-ledger       who did what. TWO REGISTERS, never merged:
                     agents/<name>.yaml   CLAIM — present, mutable, write BEFORE work
                     events/<date>/<agent>.log  RECORD — past, append-only, one line
                                                per TASK, write AFTER
                   Line: ts · surface:agent · tid · repo · action · refs · outcome · rb:
                   UTC only. `!` prefix = destructive. Never edit a past line;
                   append `corrects: <ts>`. Agents only; human commits are recorded
                   as observations. A live claim with no event = task died mid-flight.
  hub-chassis      the project-memory spec. Read its AGENTS.md before project work.

CHASSIS — every project repo carries chassis/ at its root. It is the ONLY shared
truth between phone, desktop, scouts and voice. An agent's own memory is a
disposable cache — anything that matters must be written into chassis/ before the
session ends, or it did not happen.

  On first touch of a repo, in order, and stop when you have enough:
    1. chassis/nav.md          (~150-word signpost)
    2. chassis/manifest.yaml   (which strata exist, how stale, who may write)
    3. exactly ONE stratum file for your task. Do not read the rest.
  If chassis/ is missing, CREATE it without asking (hub-chassis/SPEC.md §7).
  An unchassised repo is a bug.

  A stratum is a layer earned by the project, not a fixed list. Each holds a
  graph of typed nodes and edges. Every node must trace up to a goal or it is
  scope creep. Lower strata PROPOSE, upper strata DECIDE. Facts are invalidated
  with valid_to, never deleted.

TEN LAWS (hub-chassis/SPEC.md): one truth one home · strata earned · trace
upward · propose up decide down · every mutation an event · invalidate never
delete · read cheap write precise · files are the memory · unchassised is a bug ·
never fabricate intent · absence of evidence is not evidence of absence.

STAMP EVERY WRITE: surface:agent (phone:casey, desktop:casey, scout:spike, iris).
Authority is per stratum, not per agent — a scout may write state and only
propose against intent.

BRANCHING: project repos — main protected, work on agent/<name>/<task>, open a PR.
HUB LEDGERS — direct to main is allowed, so the record is never blocked by ceremony.
Never force-push. Never put secrets in any hub repo.

BEFORE SAYING SOMETHING DOES NOT EXIST: check the remote, the workspace and your
memory — they are three different places. Read a file before you replace it.
```

## Why this file exists

On 2026-12-14 an agent rewrote `hub-conventions` having no record of what it was
for, because the repo was empty on the remote and the intent lived only in one
agent's memory. That is law 8 failing at the level of the hub itself. `SEED.md` is
the fix: the structure gets a home every surface can carry, so re-introducing it is
never the user's job.

## Where to paste it

- **Phone:** Settings → Assistant → Standing instructions. Enable "put them at the very top".
- **Desktop:** same field, separately. Phone and desktop standing instructions do not sync.
- **Scouts / scheduled tasks:** their own instruction field, same block.

Keep it near 45 lines. If it grows, it stops being a seed and becomes a spec — move
the growth into `hub-chassis` and link. This file is a **copy** of the structure,
which technically bends law 1; it is tolerated because standing instructions are the
only channel that reaches a sealed-memory scout, and the cost of drift is paid by
checking this file against the four repos on any spec bump.
