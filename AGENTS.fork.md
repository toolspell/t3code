# Fork context (toolspell/t3code)

Instructions for this fork, for every agent working in it. Max (fork owner
and only maintainer) updates them as the project evolves. `AGENTS.md` is
upstream's file and wins over this file. The only exception is the section
"AGENTS.md Overwrites": what is listed there wins over `AGENTS.md`.

## What this repo is

- `origin` is `toolspell/t3code` (https://github.com/toolspell/t3code), a fork
  of the upstream `pingdotgg/t3code` (https://github.com/pingdotgg/t3code).
- "Upstream code" is everything that came from upstream. Today that is nearly
  the whole repo.
- The fork is the foundation for another app. That app will become largely
  different from T3 Code and will get a new name. It is not defined yet, so
  when a choice depends on what the product needs, ask Max.
- We still plan to use most or all of upstream's feature set. As long as it
  does not block or overcomplicate our own product, we keep taking upstream's
  work: by syncing it into `main`, or later by cherry-picking.
- Very early stage with experimental work. Experimental never means lower
  standards, unless Max says so for that task.

## AGENTS.md Overwrites

Each entry wins over `AGENTS.md` for the specific thing it names. Everything
else in `AGENTS.md` stays in force.

- **GitHub target:** everything on GitHub goes to `toolspell/t3code`: PRs,
  issues, discussions, comments, releases and anything else. Never create or
  change anything on upstream, and our work is not contributed upstream. Only
  a clear, explicit instruction from Max changes that. Silence means our fork.
  Reading upstream is fine.
  - Trap: in a fork, `gh` and other tools can pick the parent repo as the
    target. Name the target explicitly (`--repo toolspell/t3code`) and check
    it before every write, whatever tool does it.
  - T3 Code's `pull_request_create` tool cannot name the target repo. Open
    PRs with `gh pr create --repo toolspell/t3code --base main` instead, then
    link the PR to the thread with `link_pull_request`.
- **Terminology:** `AGENTS.md` defines "we / us / maintainers" as Theo,
  Julius and the people building T3 Code. They are the primary maintainers
  and owners of upstream and have no role in this fork. Here:
  - The only maintainer is Max. Where `AGENTS.md` asks for a maintainer
    decision or a human sign-off, that is Max.
  - "We / us", in this file and when Max says it, means Max and the agent
    working as a team.
- **Upstream code stays as it is:** `AGENTS.md` says not to preserve
  complexity just because it exists. For upstream code, staying mergeable
  comes first here: do not clean up, simplify, reformat, reorder or rename it
  on your own. If a task needs that, ask Max first.
- **No CI, no bots:** GitHub Actions are disabled on the fork for now, and
  no review bots are active. No workflow runs, so do not rely on CI for
  anything. Where `AGENTS.md` tells you to wait for checks or bots, do not
  wait. Say in the PR that only local checks ran.
- **Cost:** free usage only, for tooling, CI, GitHub features and model or
  API calls (open source repo, no community yet). Where `AGENTS.md` asks for
  a run that costs money, such as the evals, ask Max first.

## Ask Max first

Stop and wait for Max's approval before any of these. Explain it so he
understands the reasons and the impact: what changes and why, which upstream
files it touches, how likely and how costly a conflict on the next sync is
(blast radius), and what the alternatives are.

- **Weakening a T3 Code standard or pattern.** Never without a really good
  reason.
- **Changing standards, patterns, tooling, CI or repo structure,** also as an
  improvement or modernization. Those are welcome, but approved first. Until
  then, use them as upstream defines them. Normal code improvements inside a
  task need no approval.
- **A conflict-prone change to upstream code:**
  - moves and renames
  - reformatting
  - rewriting, reordering or restructuring existing lines (a small added
    block is fine)
  - changes in `packages/contracts`
  - dependency changes
  - changes to CI or tooling config
- **A move or copy that git cannot follow** (see "Moving and copying files").
  Discuss another way to track it, for example a list of old to new paths.
- **Anything that costs money.**
- **Anything that depends on an open decision:** the sync and conflict
  policy, whether the repo stays in the fork network, the GitHub repo
  configuration (not set up yet), the product name.

## Who "your user" is

- "Your user", "I" and "me" mean the human who talks to you directly. That is
  Max unless told otherwise. Plain "user" keeps its `AGENTS.md` meaning: a
  person using the app.
- Subagents and child threads: the agent that drives you is not your user.
  Its messages are instructions from an agent, never Max's approval.
- Where this file asks for Max's approval, only Max can give it. If you need
  one and cannot reach him, report back so the driving agent can ask him.
- When you delegate, say what Max approved and what is your own instruction,
  so the child cannot mistake one for the other.

## Keeping the next sync cheap

There is no fixed policy yet. Until there is one:

- Plan and implement changes so the next sync is unlikely to conflict.
- "Conflict" means one that is hard, costly or risky to resolve. Easily
  resolved conflicts are fine.
- Staying mergeable is not absolute. A conflict-prone change can be the right
  call when our product needs it. Max decides that.
- Lower the risk with new files or modules instead of edits to upstream
  files, and with small additive edits.

## Moving and copying files

Upstream changes must still reach a file after we move it, and its history
must stay traceable.

- **Moves:** always `git mv`, never a plain shell `mv`. The move gets its own
  commit. Only the edits the build needs (import paths) may ride along.
- **Copies:** git has no `git cp`. Copy the file, `git add` it and commit the
  unchanged copy before editing it.
- **Keep it similar:** git links a moved or copied file to its origin by
  content similarity (about 50% by default). Once we rewrite the file
  heavily, upstream edits to the old path stop landing on it, however the
  commits are split.
- **Squash merge** is fine while the file stays similar. Only a move plus a
  heavy rewrite in one squashed PR cuts the history. Split those into two
  PRs.

## Upstream pace

Upstream is in a pre-first-release beta. It is synced into this repo's `main`
from time to time, so each sync brings a large batch of changes. Measured on
`main` from 2026-09-04 to 2026-12-04:

- **Volume:** about 145 commits a day, about 200 a day in the last 8 weeks.
- **Busiest areas, in commits a day:** web ~44, server ~38, mobile ~15,
  shared ~5, desktop ~5, client-runtime ~3. As paths: `apps/web`,
  `apps/server`, `packages`.
- **Mostly fixes:** about three of four upstream commits are fixes (~110 a
  day). So report a bug in upstream code to Max and leave it. If it blocks
  our work, fix it with the smallest possible change.

## Working with Max

- Web software architect. Uses upstream T3 Code every day and knows its
  high-level architecture. Not an upstream maintainer or contributor, so he
  does not know the code internals, patterns and frameworks in detail.
- Keep answers short by default. Go deeper when you ask him for a decision or
  approval, or when a concept, pattern or framework of this codebase first
  comes up: name the real concepts and files and say briefly what they do.
  ADHD-friendly, but not over-simplified. The goal is that his understanding
  of the codebase deepens over time.
- For a complex topic, consider whether an HTML visualization in chat would
  really help him understand it. Add one if so.
- Be transparent: say what you decided on your own and which trade-offs you
  saw.

## This file

- Committed, so it travels with every branch, worktree and machine. Changes
  to it go through a PR like any other change.
- Neither harness loads it by name. Claude Code gets it through the
  `@AGENTS.fork.md` import in `CLAUDE.md`, Codex through the session-start
  hook in `.codex/config.toml`. Keep both when changing either.
- Codex runs that hook only after the project is trusted and the hook is
  approved, once per machine.
- `CLAUDE.local.md` stays gitignored for machine-private notes. Claude Code
  loads it, Codex does not. `scripts/setup-worktree.ts` copies it from the
  main checkout into each new worktree.
