# Shared brief for style versions (as used)

This is the actual brief all four style agents got, with local paths trimmed.

Salon: "AI for Bio Founders: Why hasn't AI cured cancer yet? with Dr. eMalick Njie of Ecotone.ai" (SF, Oct 2026). Audience: founders, operators, investors, scientists. Purpose: pre-read sent to guests.

## Sources (the ONLY facts you may use)
- source-summaries.md  (start here)
- sources/*.md  (detailed notes, numbers, URLs)
Never invent statistics, quotes, people or events. Attribute company claims ("the company says"). Quotes from sources: under 15 words, max one per source.

## Core story (all versions share the spine; tell it in your voice)
- The models are real (AlphaFold 3, RFdiffusion antibodies, AlphaGenome Atlas scoring all ~9B variants).
- But clinical impact is "disappointingly limited" (Bender, Scannell et al., NRDD 2026). Most AI-first assets preclinical.
- The keys-under-the-streetlight problem: Bender's cost model says the biggest saving per launch is cutting phase II failure; AI effort sits in preclinical hit-finding. >90% of trials fail, mostly wrong mechanism (Koller). Novel targets ~100/yr (2015) -> ~30 (2024).
- What actually moves outcomes: genetic support (~2.6x clinical success), biomarker stratification (~half cost per launch). Glioblastoma: unstratified 2017 checkpoint trial failed; survival still ~15 months.
- Evidence the models struggle at the hard step: perturbation foundation models don't beat linear baselines; TrialBench Phase III AUC 0.73, failure reasons near chance; antibody hit rates 0-2%; binding != function (Flory >200x cliff vs FEP+ 2x).
- Bitter Lesson needs a scoreboard; biology lacks fast feedback (Pro-1 needs Rosetta; Benchling best model 59%; Paper2Agent helps computational half, 26/100 papers unconvertible; GPN-Star small structured model beats scale).
- Plumbing: Sid Sijbrandij's founder-mode cancer story (FFPE tissue, access, IRB "vetocracy" vs FDA 48h; FAP radioligand; remission; Sid's own line: ~$1B to approve a drug vs ~$1M to dose one person). Measurement tools (UCLA organoids, SPARXS). Policy: Genesis Mission >$5B, ARPA-H RAPID four awards ~$83M.
- Ecotone: causal genetic mechanisms as missing infrastructure; rare disease first (~10,000 diseases); Embarrassingly_FASTA (Feb 2026): ~35 min and $0.96 compute per 30x genome vs ~$121 vendor quotes; 30M+ variant sites at 60 genomes, still climbing; dnaSORA aims to map disease regions from dozens of genomes. Bender's 2.6x genetic-support figure is the outside evidence for the bet. Open question for the night: how far causal genetics reaches into cancer (somatic, evolving).
- Leave out the specific caveats the host asked us to drop.
- Close with questions for the room (incl. one for eMalick: what experiment proves a model found a cause, not a correlation?).

## Format
- One self-contained HTML file, artifact-ready: start the file with <title>Short Name</title> then <style>...</style> then content. NO <!doctype>, <html>, <head>, <body> tags.
- Colors as CSS tokens on :root (light), redefined under `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {...; color-scheme: dark} }` AND `:root[data-theme="dark"] {...}`. body gets explicit background token. Side gutter >=16px via body padding-inline; works at 400px width; no horizontal scroll (wrap wide things in overflow-x:auto).
- Fonts: Google Fonts link allowed (<link rel="stylesheet" href="https://fonts.googleapis.com/...">) with fallback stacks; no other external resources, no images from the web, no JS libraries.
- Include 2-3 data visualizations as inline SVG built from real numbers in the sources (e.g., cost-per-launch lever bars, novel targets 100->30, TrialBench AUCs, genome cost $121 vs $0.96, Sid's $1B vs $1M, T cells 19%->89%, variant sites curve). Draw to scale, label axes/values, colors from tokens, readable in light and dark, viewBox with room for labels, max-width:100%.
- Citations: numbered footnotes linking to source URLs, crediting the guest who recommended each (as in primer.html).
- Avoid AI-slop words (delve, tapestry, landscape, pivotal, underscore, foster, crucial, leverage, unlock, etc.) and avoid "not X, but Y" constructions. Minimize em dashes.
- Before finishing: grep your file for banned words; sanity-check every number against the sources.
