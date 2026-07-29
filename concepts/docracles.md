# Docracles

**State:** `building` · **Form:** engine / service

## What it is

An answer-integrity and knowledge-maintenance engine. It derives evidence-backed records
from work exhaust — the transcripts, commits, and documents a team already produces — binds
each verification to the exact content it was checked against, detects when an authoritative
change may have made existing knowledge unsafe, and republishes the corrected answer with
its citations.

## Why it exists

Documentation doesn't go wrong by being written badly. It goes wrong by being *true when
written* and then quietly not being true anymore, while still reading with total confidence.
Nothing in the document changes when the thing it describes does.

The version of this that bites hardest with agents in the loop: an agent reads a stale doc,
treats it as ground truth, and produces confident work built on it. The failure isn't in the
answer — it's that the answer's evidence expired and nothing noticed.

That has already happened here. A security migration passed its own audit while production
was broken; the audit checked that the artifact *asserted* verification rather than
re-deriving the claim. That session is public as
[demo 07](https://demos.ninochavez.co/said-it-checked/), and it's the reason this exists:
binding verification to exact content, so "still true?" is a question a machine can ask.

## The hard part

Detecting that a change *may* invalidate knowledge is easy and useless — everything
invalidates everything if you're loose about it. The value is in the bound: narrow enough
that an alert means something, wide enough that it doesn't miss the case that matters. That
boundary is what's being worked on, and it's why there's no repo yet.

## Get in touch

If you maintain a knowledge base that has to stay correct while the systems under it move —
nino@ninochavez.co.
