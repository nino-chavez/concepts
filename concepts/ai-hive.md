# AI Hive

**State:** `building` · **Form:** coordination layer / library

## What it is

A distributed coordination layer for a human and several agents working the same project at
the same time. Not "run more agents" — that part is easy and mostly produces conflicts. The
hard part is that parallel agents on one codebase collide: two of them edit the same file,
one switches a branch under another, and the work you get back is worse than one agent
working alone.

## Why it exists

Isolation gets you most of the way. Every parallel session gets its own git worktree, so
nobody switches branches under anybody. That's a solved problem — it's a rule, a hook that
enforces it, and a cleanup step, and it's already in
[agentic-ways-of-working](https://github.com/nino-chavez/agentic-ways-of-working).

Isolation doesn't help when the work is genuinely interdependent. Two agents building
against a contract that's still being decided don't need separate worktrees, they need to
agree. That's the gap: coordination for the cases where "just isolate them" is the wrong
answer.

## Where it stands

Early, and honestly still deciding what it is. A prior spike compared agent-team
orchestration against straight parallel dispatch and landed on: **dispatch is better for
independent reviewers, and teams only earn their overhead when the work is interdependent.**
That result is the boundary the design is being drawn around — the whole point is to find
where the extra machinery pays for itself, and to not build it anywhere else.

## Get in touch

If you're running several agents against one repo and hitting the coordination wall rather
than the isolation wall, I want to hear what broke — nino@ninochavez.co.
