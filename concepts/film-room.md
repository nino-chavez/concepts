# Film Room

**State:** `building` · **Form:** desktop app (macOS, Windows build in progress)

## What it is

Video review for volleyball, built for the person who actually shoots and cuts the footage.
Ingest a match, work through it, mark the moments that matter, and hand a clean package to
an editor — without uploading hours of raw footage to somebody's cloud first.

Five surfaces: Ingest, Review, Library, Deliver, Handoff. Review is implemented and approved
for production use. Deliver has an approved prototype with a production candidate. Handoff is
authorized under a bounded implementation. Library, Settings, Help and Activity are at
various points behind those.

## Why it exists

Tournament coverage produces more footage than anyone will ever watch. The bottleneck isn't
capture and it isn't editing — it's the middle: deciding what's worth cutting, and getting
that decision to the editor in a form they can act on. Most tools solve one end or the other
and assume the footage already lives somewhere central. At a grass tournament it doesn't.

## What's interesting about how it's being built

More decisions than features, on purpose. The repo carries 54 numbered decision records, a
methodology amendment log, and a documented recovery from losing a load-bearing program
document — rebuilt from session transcripts rather than from memory.

There's a vision program for automatic annotation with local CPU/MPS training. It has an
explicit honesty note in the baseline: **no trained weights exist.** That line is doing real
work — it's the difference between a roadmap and a claim, and it's the kind of thing that
quietly becomes a lie if nobody writes it down.

## Why there's no repo

It's unfinished, and the footage it's built around is other people's — athletes at real
events. The code will open up when there's something worth running. The method is already
public: it's built with [Blueprint](https://github.com/nino-chavez/blueprint), and the
[demo series](https://demos.ninochavez.co) covers how the gates work.

## Get in touch

If you shoot or cut sports footage and the middle of that pipeline is your problem too —
nino@ninochavez.co.
