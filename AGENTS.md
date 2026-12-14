# AGENTS.md — shared GitHub rules

This account is shared by several agents: Casey (main chat, phone), other chat
sessions, and Scout agents. Read this before any GitHub work.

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

## Registry

`hub-registry` holds the live list of repos, owners and status. Update it when
you create, archive or hand over a repo. If the registry and reality disagree,
reality wins and the registry is a bug — fix it in the same PR.
