# How the cancer salon pre-read was made

Event: [AI for Bio Founders: Why hasn't AI cured cancer yet? with Dr. eMalick Njie of Ecotone.ai](https://luma.com/r7sud2q5), Oct 14, 2026, San Francisco.

Reconstructed from the agent chat (Claude Code, Oct 12-13, 2026). About 4 hours from guest list to published page. The results are in [`output/`](output/): the final pre-read and the shorter memo version.

## 1. Extract claims (about 1.5 hours)

- **Input:** the event's guest export (CSV). Each accepted guest had named one reading to do before the dinner. That gave 26 links, some only titles ("Going founder mode on cancer").
- **Ask:** "use subagents with Sonnet to grab text and info from each link; if any you can't reach because you're a robot, try Chrome; any you can't, let me know. Write a summary of the main points and so-what for each." Plus: pull in the host company's latest paper.
- **Fan out:** 6 Sonnet sub-agents in parallel, about 5 sources each, grouped by type (Nature journals, essays and blogs, PubMed/PMC, Substacks, policy and news, and the host's own paper). Each wrote `sources/NN-slug.md` using the brief in `skills/extract-claims`.
- **Retry blocked sources:** paywalled papers were read through a logged-in browser or from PDFs the host dropped in Downloads, and saved to `raw/`.
- **Upgrade to full text:** 5 more Sonnet agents rewrote the abstract-only notes from the full texts and listed corrections. Example: Paper2Agent's margin over the baseline was 11 points against an older model but 5 against the current one.
- **Human judgment:** one reading was off-topic and dropped. For a vague pick ("a BrainFacts article") the host chose a cancer-relevant one. Another off-topic paper was moved to "More resources."

## 2. Write from a seed (about 1 hour)

- **First draft:** a short CEO-style memo from the summaries. Feedback: *"it's not written in a way that's coherent, narrative driven or understanding."* Add a CEO-level summary up top, restructure to tell a story, add 2-3 data visualizations, remove one caveat about the host's work.
- **Shared brief:** one `BRIEF.md` (see this folder) with the spine every version shares, the source rules, format rules and banned words.
- **Four voices in parallel**, each an Opus agent with the same brief and a pasted sample of the writer: Packy McCormick, Paul Graham, Shaan Puri, Tim Urban.
- **Picked Tim Urban.** Generalized here as a voice seed plus `craft-moves.md`, which are usable with any voice.

## 3. Feedback (about 1.5 hours, about 12 rounds)

Notes given on the Tim Urban draft, in order:

1. Add 3-4 more data visualizations and images. Make headers sans serif, not rounded. Add a TL;DR above contents. Add the discussion questions at the end.
2. Force light mode (dark mode broke it).
3. Make the opening note sound natural. Change the read time to 12 minutes. Add a 2-3 line summary to every footnote.
4. First names only for guests in footnotes. Add acknowledgements for partners and sponsors.
5. Replace the discussion questions with the host's list. Remove an extra question set.
6. Don't bold single words. Bold the takeaways that connect to the TL;DR, so the page can be skimmed.
7. Remove the subtitle. Put callouts in the sans serif font.
8. Part highlights in royal blue, not orange.
9. Publish (GitHub Pages) and make a shareable link.
10. Make 5-10 LinkedIn cards as a PDF. Then: reuse the essay's visuals, make some cards more visual, and give the cards a narrative that leads from one to the next.

Later essays added a critic step: a separate model reads the draft and gives ranked notes, then a rewrite agent applies them. That is now built into `skills/feedback`.
