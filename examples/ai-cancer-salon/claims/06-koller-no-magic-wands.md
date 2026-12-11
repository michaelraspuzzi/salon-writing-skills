# 06 - Drug Discovery Has No Magic Wands (Daphne Koller, a16z)

## URL / access status
https://www.a16z.news/p/drug-discovery-has-no-magic-wands -- FULL TEXT (via WebFetch, summarized by fetch model; figures below as reported by it).

## Bibliographic details
- Title: Drug Discovery Has No Magic Wands (subtitle: On AI, human biology, and what it will take to discover transformative new medicines)
- Author: Daphne Koller, founder and CEO of insitro
- Venue: a16z newsletter (Substack-hosted guest post)
- Date: August 3, 2026

## Extracted content
Argument: AI will eventually transform health, but the "magic wand" belief (a strong enough AI can reason to cures from existing knowledge) is false because human biology is not understood well enough. Koller likens current disease understanding to the blind men and the elephant, and warns AI on poorly measured biology mostly produces failures faster. Real progress needs better measurement of biology plus AI to extract insight from it.

Framework, three stages: (1) disease-to-mechanism (find a pathway/target whose modification changes human disease); (2) mechanism-to-drug (build a molecule in a suitable modality with acceptable safety); (3) drug-to-patient (clinical programs that pick right patients and measure benefit/harm).

Four "magic wand" narratives, each critiqued:
1. Molecular design (stage 2), inspired by AlphaFold: will make better molecules faster, but no AI-derived insight has yet "drugged the undruggable"; past breakthroughs (e.g., KRAS) came from structural biology, medicinal chemistry and new modalities (biologics, siRNA, ASOs, gene editing).
2. LLM literature reasoning: assumes the needed data exists; human biology is multi-layered, dynamic, variable and must be measured.
3. Agentic closed-loop labs: work where feedback is fast, cheap, objective (coding, molecular optimization, cell-free protein synthesis, antibody design vs known targets). Drug efficacy is only tested in slow, costly human trials, so loops optimize the wrong objective.
4. Faster clinical development: speeding a pipeline aimed at wrong mechanisms speeds failure. AI helps with tox prediction, regulatory drafting, patient identification, site selection, data management, but about half of development is in-life observation that cannot be compressed.

Numbers reported: only ~a quarter of diseases (by some estimates a few percent) have an approved therapy, mostly disease-slowing; >90% of drugs entering trials fail, rate barely improved in decades, usually molecule worked but mechanism wrong; 38 targets have >50 drug programs each; novel targets advanced by industry fell from ~100/yr (2015) to ~30 (2024); cell atlases span hundreds of millions of cells, still orders of magnitude too small for perturbation space; ~half of development time is in-life observation; hundreds of millions of patients lack meaningful treatment.

Other points: Virtual Cell efforts sample a tiny fraction of perturbations, mostly few cell lines. Protein folding works because it is conserved across species; human-specific diseases (rodents lack Alzheimer's, primates do not fully model ALS) are hardest. Recommendations: build targeted causal models for selected diseases rather than a universal biology model; AI lab loops need an objective that proxies clinical benefit yet allows rapid iteration; better trials depend on better biology (patient selection, target engagement, early disease-modification signals). insitro has chosen this longer path and will share more later. Current AI contributions are "point solutions".

## Main points
- The bottleneck is disease understanding (right mechanism), not molecule generation or trial speed.
- >90% trial failure is mostly wrong-target, so faster pipelines amplify failure.
- Closed-loop AI labs need fast objective feedback; clinical benefit has none, so the objective function is the hard problem.
- Biology must be measured at scale in human-relevant systems; existing literature and cell atlases are insufficient.
- Targeted causal models for specific diseases beat a universal virtual cell, in her view.

## So what for the salon
- Direct answer to "why hasn't AI cured cancer yet": AI sped up stages 2 and 3 but the unsolved part is picking mechanisms that work in humans; no model fixes missing data.
- Founders should ask what proprietary human-relevant data they generate and what proxy objective ties it to clinical benefit.
- Note the author runs a company (insitro) betting on this thesis; treat as informed but interested.
