---
name: seed-writer
description: Write a long-form pre-read, essay or explainer from a folder of extracted claims, in a chosen voice seed (Tim Urban, Paul Graham, Mary Roach, or your own), with real-data visuals. Can draft several voices in parallel so the reader picks one. Use after extract-claims ("write the pre-read", "draft it in three styles", "rewrite this like Wait But Why").
---

# Seed writer

Step 2 of 3. You have `sources/` and `source-summaries.md` from `extract-claims`. Now write the piece.

A **voice seed** is a short file describing how a writer builds a piece: structure, sentence rhythm, the moves they repeat. It is not their text. Seeds live in `voices/`. The **craft moves** in `craft-moves.md` work in any voice; use them whatever seed you pick.

## 1. Write the brief first

Copy `brief-template.md` into the project as `BRIEF.md` and fill it in:
- the title, audience and purpose
- the spine: 6-10 bullets, in order, each a claim tied to a source number
- what to leave out (things the host or subject asked you not to include)
- format rules

Show the spine to the person before drafting. Most of the work is in the spine. A good voice cannot rescue a flat argument.

## 2. Pick the seed

| Seed | Good for | Feels like |
|---|---|---|
| `voices/tim-urban.md` | Big, intimidating topics for a mixed room; long pre-reads | Funny, visual, zooms way out, then builds a new mental model step by step |
| `voices/paul-graham.md` | One sharp argument; readers who want the idea, not the tour | Plain, short, reasons out loud, one surprising claim taken apart |
| `voices/mary-roach.md` | Science and medicine for curious non-experts; stories about people doing odd, hard work | Curious, wry, reported, full of specific human detail and footnote asides |

If the person is unsure, draft 2-3 seeds in parallel (step 3) and let them pick. In the example, four drafts went out at once and the Tim Urban one won.

To add your own seed, copy any file in `voices/` and fill in the same headings. Read 3-4 real pieces by that writer first and describe what they *do*. Do not copy their sentences.

## 3. Draft (in parallel if comparing)

Give each drafting agent the strongest model you have. Prompt:

```
Write a version of [piece] in the voice described in voices/[seed].md.
First read BRIEF.md and follow it exactly: facts only from the listed sources,
format rules, the exclusions. Also apply craft-moves.md.
Length [N-M] words. Include [K] inline SVG visuals built from real numbers in the
sources, drawn to scale. Title 2-4 words.
Save to versions/[seed].html. Return a 3-line summary and the path.
```

## 4. Before handing back

- Every number checks against a source note. Every claim has a footnote.
- Run the banned-words check in `brief-template.md`.
- Then run `feedback` (step 3). Do not skip it on the first draft. The first draft is never coherent enough.
