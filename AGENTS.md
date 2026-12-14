# AGENTS.md — shared GitHub rules

This account is shared by several agents: Casey (main chat, phone), other chat
sessions, and Scout agents. Read this before any GitHub work.

**Short version for agents with no time: read `SEED.md`.** That file is the whole
structure in ~40 lines and is meant to be pasted into a surface's standing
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
   `hub-chassis/SPEC.md` §7, then open a pull request with the bootstrap.

An unchassised repo is a bug. That is law 9.

## Identity

- Account: the machine account. It belongs to the agents, not to a human.
- Never commit personal files, credentials, or anything not already in a repo.
- Sign commits with the machine account's noreply address.

## Repo naming

| Prefix | Meaning | Lifetime |
|---|---|---|
| `hub-` | shared infra all agents read | permanent |
| `qw-`  | Qualliewood (AI influencer / marketing venture) | permanent |
| `ql-`  | QuantLeap (parent) | permanent |
| `exp-<agent>-<topic>` | one agent's experiment | disposable |
| `arch-` | finished, kept for reference | frozen, read-only |

Homeless work goes in `hub-scratch` until it earns a repo.

## Topics are the metadata

Every repo carries topics. Set at minimum:

- `owner:<agent>` — casey, scout-<name>, session-<id>
- `status:active` | `status:prod` | `status:archived`
- `domain:<niche>` — marketing, content, infra, research, finance

Search by topic instead of by memory.

## Branch rules

- `main` is protected. **Nobody pushes to main.**
- Work on `agent/<agent>/<task>`, open a pull request.
- One PR per task. Title: `<area>: <what>` — e.g. `qw-site: add pricing page`.
- Merge conflicts: the agent who wrote last rebases. Do not force-push main.
- The chassis obeys these same rules, because it *is* part of the code. A scout
  cannot rewrite `intent` any more than it can rewrite a payment path.

## Before you create anything

1. Search repos by topic. A duplicate repo is worse than a messy one.
2. If it is scratch work, use `hub-scratch/<date>-<agent>-<topic>/` as a folder.
3. Only then make a repo, with the right prefix and topics.

## Default

Unless told otherwise, GitHub means this account. Push here first;
external mirrors only when asked.

## The three hub ledgers — do not mix them up

Each answers a different question on a different cadence. Writing the wrong kind
of fact into the wrong ledger is how the hub rots.

| Repo | Question it answers | Churn | Who writes |
|---|---|---|---|
| `hub-conventions` | **How** we work — rules | rare | Sire decides; agents propose |
| `hub-registry` | **What exists** — repos, owners, status | low | whoever creates/archives |
| `hub-work` | **Who is on what right now** | high | each agent, own file only |

- `hub-registry`: add a row the moment you create a repo. Never backfill later.
- `hub-work`: claim your branch before you start, release when done. One file per
  agent, so two agents never collide. Entries older than 24h are assumed stale.
- Rules live in `hub-conventions`. Facts do not. If you find yourself writing a
  fact here about what an agent is doing, it belongs in `hub-work`.

## Rules for this repo

1. Every repo carries a `chassis/` folder. If it does not, bootstrap it — see
   `hub-chassis/AGENTS.md`. That is law 9, not a suggestion.
2. If a ledger and reality disagree, reality wins and the ledger is a bug. Fix it
   in the same PR.
3. A convention that no agent follows is not a convention, it is a wish. If you
   find a rule here that agents demonstrably do not obey, either enforce it or
   delete it. Do not leave it decorative.
