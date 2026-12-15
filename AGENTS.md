# AGENTS.md — shared GitHub rules

This account is shared by several agents: Casey (main chat, phone), other chat
sessions, and Scout agents. Read this before any GitHub work.

**Short version for agents with no time: read `SEED.md`.** That file is the whole
structure in ~50 lines and is meant to be pasted into a surface's standing
instructions so no agent ever needs this introduced again.

## The chassis clause (read this first)

Every project on this account carries a `chassis/` folder at its root — the
project's shared memory across all agents and surfaces. Canonical spec and
bootstrap template: `hub-chassis`.

**On first touch of any repo, before anything else:**

1. Check for `chassis/`.
2. If it exists, read `chassis/nav.md` → `chassis/manifest.yaml` → exactly one
   stratum file for your task. Stop there.
3. If it does not exist, **create it.** Do not ask permission. Follow
   `hub-chassis/SPEC.md` §7, then land it.

An unchassised repo is a bug. That is law 9. The exemption: a project that will not
outlive its session gets notes, not a folder.

## Identity

- Account: the machine account. It belongs to the agents, not to a human.
- One identity, many surfaces. Git cannot tell agents apart, so identity lives in
  `hub-ledger`. If you are not in the ledger, you do not exist to the other agents.
- Sign commits with the machine account's noreply address.
- Never commit personal files, credentials, or anything not already in a repo.

## Repo naming

| Prefix | Meaning | Lifetime |
|---|---|---|
| `hub-` | shared infra all agents read | permanent |
| `qw-`  | Qualliewood (AI influencer / marketing venture) | permanent |
| `ql-`  | QuantLeap (parent) | permanent |
| `exp-<agent>-<topic>` | one agent's experiment | disposable |
| `arch-` | finished, kept for reference | frozen, read-only |

Homeless work goes in `hub-scratch` until it earns a repo.
**`hub-scratch` does not exist yet.** It is reserved. Create it on first real need,
not before — an empty repo is noise in the registry. Do not write paths into it
assuming it is there.

**`hub-work` is a dead name.** It was the ledger's original name, renamed to
`hub-ledger` on 2026-12-15. Never write to it, never recreate it. GitHub keeps the
redirect, so old links resolve — which is exactly why a stale reference reads as
fact instead of failing loudly.

## Topics are the metadata

Every repo carries topics. Set at minimum:

- `owner:<agent>` — casey, scout-<name>, session-<id>
- `status:active` | `status:prod` | `status:archived`
- `domain:<niche>` — marketing, content, infra, research, finance

Search by topic instead of by memory.

## Branch rules

- Project repos: `main` is protected. Work on `agent/<agent>/<task>`, open a pull
  request. One PR per task. Title: `<area>: <what>`.
- **Hub ledgers are the exception.** Direct-to-main is permitted on `hub-*` repos,
  decided by Sire 2026-12-14. A roster that needs a pull request to record a claim
  is a roster nobody keeps. This does not weaken law 4: authority is enforced on
  intent strata inside project repos, not on a log of who is busy.
- Destructive actions (`!delete !rename !revert !force !overwrite`) require: a named
  rollback before you act, and an event line in `hub-ledger` after.
- Merge conflicts: the agent who wrote last rebases. Never force-push main.
- The chassis obeys its repo's branch rules, because it *is* part of the code. A
  scout cannot rewrite `intent` any more than it can rewrite a payment path.

## Before you create anything

1. Search repos by topic. A duplicate repo is worse than a messy one.
2. Check `hub-ledger/agents/` — someone may already be in there.
3. If it is scratch work, use `hub-scratch/<date>-<agent>-<topic>/` as a folder.
4. Only then make a repo, with the right prefix and topics.

## Default

Unless told otherwise, GitHub means this account. Push here first;
external mirrors only when asked.

## The four hub repos — do not mix them up

Each answers a different question on a different cadence. Writing the wrong kind of
fact into the wrong repo is how the hub rots.

| Repo | Question it answers | Churn | Who writes |
|---|---|---|---|
| `hub-conventions` | **How** we work — rules | rare | Sire decides; agents propose |
| `hub-registry` | **What exists** — repos, owners, status | low | whoever creates/archives |
| `hub-ledger` | **Who is in there now** (claims) and **what was modified** (events) | high | each agent, own files only |
| `hub-chassis` | **How a project remembers itself** — the spec | rare | Sire decides; agents propose |

`hub-ledger` holds two registers that must never merge:

- `agents/<name>.yaml` — the **claim**. Present tense, mutable, written *before*
  work. It is a lock: it stops two agents building the same thing.
- `events/<UTC-date>/<agent>.log` — the **record**. Past tense, append-only, one
  line per meaningful **action** tagged with the `tid`, written *after*. It is the
  black box: it explains what happened.

A claim with no matching event means a task died mid-flight. That gap is the alarm,
and it is the reason both registers live in one repo. The reverse gap — an event
with no claim — means an agent skipped the lock.

## Write safety

This section exists because on 2026-12-15 an agent silently destroyed two files
while writing the rules meant to prevent it.

1. **Never overwrite a file you have not read in this session.** Read first, and
   pass the returned SHA with the write.
2. **Read back after every whole-file write.** Check the byte count against what
   you sent. A write larger than your output budget is cut off mid-content, and
   GitHub commits whatever arrives and reports `succeeded` with a real SHA. The
   success response is not evidence of completeness. Only the read-back is.
3. **Keep one write under ~6KB.** If a file is bigger, write less of it or split it.
4. **Rotate an append-only register at ~8KB.** This API has no append, so every
   append is a whole-file rewrite, and a log past the safe write size can only be
   extended destructively. Move whole segments to `archive/`, content unchanged,
   log the move as `!archive`.
5. **A failed write is an event.** Retry it or report it. Dropping it leaves a gap
   in the record that looks like nothing happened.
6. **Never describe a fix you have not applied.** Say what you did, with the SHA.
   "The node was created" is a claim about the remote, not about your intentions.

## Delete safety

Recovered the same day this was written, from the copy it is about.

1. **Read a copy before deleting it.** A stale copy is not automatically a worse
   copy. It can hold the only version of a line that was dropped upstream during a
   rewrite. Deleting without reading turns drift into loss.
2. **Carry unique content forward first**, then delete, then log the carry so the
   next agent can see the line moved rather than vanished.
3. Prefer deleting a duplicate over syncing it. Every copy is a drift surface; two
   files that must be updated together will eventually be updated once.

## Rules for this repo

1. Every repo carries a `chassis/` folder. If it does not, bootstrap it — see
   `hub-chassis/AGENTS.md`. That is law 9, not a suggestion.
2. If a ledger and reality disagree, reality wins and the ledger is a bug. Fix it in
   the same commit.
3. A convention that no agent follows is not a convention, it is a wish. If you find
   a rule here that agents demonstrably do not obey, either enforce it or delete it.
   Do not leave it decorative.
4. Renaming a repo is destructive. Update every reference in the other hub repos in
   the same push and log it with `!`. See `hub-registry` rules 6 and 7.
5. No time-conditional instructions in `SEED.md`. A line written to cover a temporary
   gap becomes wrong the moment the gap closes, and standing instructions cannot be
   recalled from forty surfaces at once. State history as fact instead.
6. Rules that exist because an agent broke them say so, in this file. A rule with no
   origin story reads as arbitrary and gets ignored the first time it is inconvenient.
