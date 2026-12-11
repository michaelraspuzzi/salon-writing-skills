# Salon writing skills

Agent skills for turning a pile of readings into a long-form pre-read people actually finish. We built this process for the pre-read of our salon [**Humans vs. Cancer: Why hasn't AI cured cancer yet?**](https://michaelraspuzzi.github.io/memos/salons/ai-cancer-salon.html) and reused it for later salons and essays.

Three steps, each a skill:

| Step | Skill | In → Out |
|---|---|---|
| 1. Extract claims | [`skills/extract-claims`](skills/extract-claims/SKILL.md) | List of papers and links → one claims file per source, with numbers and access status |
| 2. Write from a seed | [`skills/seed-writer`](skills/seed-writer/SKILL.md) | Claims + a voice seed → HTML essay with real-data visuals |
| 3. Feedback | [`skills/feedback`](skills/feedback/SKILL.md) | Draft → critic notes on writing and visuals → rewrite |

## Voice seeds

Pick one, or draft several in parallel and let the reader choose:

- [**Tim Urban**](skills/seed-writer/voices/tim-urban.md): funny, visual, zooms way out. Best for big topics and a mixed room.
- [**Paul Graham**](skills/seed-writer/voices/paul-graham.md): plain, one sharp argument, reasoned out loud.
- [**Mary Roach**](skills/seed-writer/voices/mary-roach.md): curious, wry, reported science with human detail and footnote asides.

[`craft-moves.md`](skills/seed-writer/craft-moves.md) collects techniques taken from Tim Urban's posts (Blue Boxes, Capitalized Concepts, reframing the question, expectation-vs-reality graphs) and written up so they work in any voice.

To add a seed, copy a voice file and describe what the writer *does*, after reading 3-4 of their pieces. Seeds describe technique. They never include the writer's text.

## Install (Claude Code)

```bash
git clone https://github.com/michaelraspuzzi/salon-writing-skills
cp -r salon-writing-skills/skills/* ~/.claude/skills/
```

Then: *"Use extract-claims on this reading list, then seed-writer in the Tim Urban and Mary Roach voices, then feedback."*

The skills are plain Markdown, so any agent that can read files and spawn sub-agents can follow them.

## Worked example

[`examples/ai-cancer-salon/`](examples/ai-cancer-salon/) is from [**AI for Bio Founders: Why hasn't AI cured cancer yet?**](https://luma.com/r7sud2q5), a dinner salon in San Francisco on Oct 14, 2026, with Dr. eMalick Njie of Ecotone.ai. It has the real inputs and outputs:
- [`papers.md`](examples/ai-cancer-salon/papers.md): the 26 readings guests sent in, with links and access status
- [`claims/`](examples/ai-cancer-salon/claims/): the extracted claims for each one
- [`BRIEF.md`](examples/ai-cancer-salon/BRIEF.md): the shared brief the style agents wrote from
- [`PROCESS.md`](examples/ai-cancer-salon/PROCESS.md): what actually happened, step by step, including the feedback rounds
- [`output/ai-cancer-salon.html`](examples/ai-cancer-salon/output/ai-cancer-salon.html): the final Tim Urban-style pre-read ([live page](https://michaelraspuzzi.github.io/memos/salons/ai-cancer-salon.html))
- [`output/why-ai-hasnt-cured-cancer-memo.html`](examples/ai-cancer-salon/output/why-ai-hasnt-cured-cancer-memo.html): the shorter CEO-memo version of the same argument

Claims files are paraphrased notes written by agents. Check them against the original sources before citing them.

MIT license.
