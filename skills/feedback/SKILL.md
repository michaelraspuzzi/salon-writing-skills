---
name: feedback
description: Critique and fix a draft essay or pre-read in two passes, writing and visuals, using a separate critic agent and then a rewrite. Use after seed-writer, or on any long HTML piece ("give feedback on this draft", "the narrative isn't clean enough", "the visuals look bad", "get it down to 2,500 words").
---

# Feedback

Step 3 of 3. Run it at least once on every draft. The first draft is always less coherent than it looks to the agent that wrote it.

## How

1. **A separate critic.** Give the draft to a fresh agent that did not write it (a different strong model if you have one). It reads as the target reader and returns notes only, ranked most important first. It does not rewrite.
2. **A rewrite agent** applies the notes the person agrees with.
3. **Look at it.** Open the page in a browser at desktop and phone widths and screenshot every visual. Most visual problems only show up rendered.
4. Repeat until the person is happy. Usually 2-4 rounds.

## Critic prompt

```
You are reviewing a draft for [audience]. Read it as one of them.
Do not rewrite. Return ranked notes using the writing and visual checklists in
feedback/SKILL.md. For each note: where, what's wrong, a concrete fix.
Start with the single biggest structural problem.
```

## Writing checklist

These are the notes that came up in practice, roughly in order of how often:

- **Coherent story?** Can you state the arc in one breath? If it reads as a list of findings, restructure around tension → evidence → reframe.
- **Summary up top.** Is there a CEO-level TL;DR that a reader who stops there can use?
- **Too many lists, not enough story.** Turn lists into narrative wherever a sentence can link them ("because", "which means").
- **Direct.** Cut warm-up sentences. Say the claim, then the evidence.
- **Length.** Set a word target (e.g. 2,500) and cut to it. Cut sections that add no new idea first.
- **Bold for skimmers.** Bold only takeaways that tie to the TL;DR. Remove bold from single terms.
- **Natural intro.** The opening note should sound like the host talking to friends, not a press release.
- **Fair to the host and to every real person named.** Remove caveats the host asked to drop. Never mock people.
- **Sources.** Every number footnoted. Every footnote has a 2-3 line summary. Recommenders credited by first name only. Images credited.
- **Callouts and pull quotes** in a clean sans serif, not a rounded or "fun" font.
- **Banned words and constructions** (see the seed-writer brief template).

## Visual checklist

- **Do the visuals carry the argument?** One main header image that puts the core ideas in one picture.
- **Enough visuals.** Roughly one every 2-3 screens. Asked for more more often than fewer.
- **Colors mean something.** Every color maps to one concept, the same everywhere (e.g. blue = known territory, green = growth), with a legend or direct labels. "Red, blue, green, what?" means it failed.
- **Labels fit.** No text cut off, overlapping shapes or running out of the viewBox. Check at 400px.
- **Clean geometry.** No glitches, awkward gaps or lopsided proportions. If there is an original reference image, match its proportions and polish.
- **Elegant over busy.** Pretty and simple beats detailed and ugly. Use a serious font, not a goofy handwriting font.
- **Drawn to scale** when showing data, and say so.
- **Consistent style** across all visuals in the piece. If one is redone, check the others still match.
- **Readable in the mode it ships in** (force light mode if readers' dark mode breaks the colors).
- **Animated GIFs:** plain background (gradients cause encoding noise), 6-8 s loop, long enough to show the payoff.

## After it's done

Offer social cards: 5-10 cards that reuse the essay's visuals, each one leading into the next, exported as a PDF for a LinkedIn carousel.
