# 19 - "Going Founder Mode on Cancer" (Sid Sijbrandij)

## URL / access status
Several items match; identified with good confidence as the Sid Sijbrandij (GitLab cofounder) story:
- https://centuryofbio.com/p/sid - FULL TEXT (summary via WebFetch). Exact title match "Going Founder Mode On Cancer".
- https://sijbrandij.substack.com/p/im-going-founder-mode-on-my-cancer - FULL TEXT (first-person post, short).
- https://www.khoslaventures.com/posts/going-founder-mode-on-cancer - PARTIAL (video/talk page; only a blurb retrieved).
- Also seen but not fetched: https://ma.tt/2026/01/cancer-founder-mode/ and Cancer Letter piece.

## Bibliographic details
- (a) "Going Founder Mode On Cancer: Sid Sijbrandij's extraordinary care journey" - Elliot Hershberg, The Century of Biology, Jan 18, 2026.
- (b) "I'm going Founder Mode on my cancer" - Sid Sijbrandij, Jan 20, 2026.
- (c) Khosla Ventures CEO Summit talk, Sid Sijbrandij, May 19, 2026.

## Extracted content
Hershberg essay: Sid (GitLab cofounder; ~2,500 employees, $6.4B at Oct 2021 IPO) was diagnosed with osteosarcoma in Nov 2022 (age 45; 6 cm mass at T5). Standard care: vertebra removal/spinal fusion, SBRT, chemo, proton therapy. Recurred 2024, ineligible for trials; stepped down as CEO end of 2024. Principles: maximal diagnostics, 10+ personalized treatments, parallel not serial testing. Team: concierge medicine, clinical and scientific advisory boards, Jacob Stern (ex-10x Genomics) as "CEO of his care," a 1,000+ page health-notes doc in 2025. Five diagnostic pillars: single-cell seq, bulk DNA/RNA seq, MRD blood tests, patient-derived organoid drug assays, pathology stains. Findings: tumor cells over-expressed fibroblast markers incl. FAP -> FAP-targeting Lutetium-177 radioligand therapy in Germany shrank tumor enough to be operable; T cells rose 19% to 89% of infiltrating immune cells post-surgery (checkpoint inhibitor + neoantigen peptide vaccine + oncolytic virus + radiotherapy). Undetectable cancer; next: personalized mRNA neoantigen vaccine, monthly monitoring; backup engineered cell therapies.
Barriers: hospitals store FFPE tissue (degrades nucleic acids); sequencing access "shockingly hard"; five experimental drugs via FDA Form 3926 expanded access (FDA accepted each within 48h; hospital IRBs harder); Eroom's law (approvals per R&D dollar halve ~every 9 years; ~$4.4B avg oncology development cost 2017-2020); ~$1B to approve a drug vs ~$1M to dose one person with a personalized therapy; rescued drugs from near-bankrupt companies. Trends: FDA "plausible mechanism" pathway after Baby KJ (May 2025); Moderna personalized melanoma vaccine (~half reduction in recurrence/death with checkpoint inhibitor); Decade (programmable radiotherapy).
AI: the actual analysis relied on human computational biologists, not autonomous AI; MRD reanalysis found errors in vendor reports. Author sketches a speculative AI-agent platform (illustrative pancreatic example ~$175K vs ~$250K). Not medical advice; generalizability unproven.
Sijbrandij post: after late-2024 recurrence he concluded relying on existing systems could be fatal; "Founder Mode was my only option." Now no evidence of disease. Commits to radical transparency; released first data tranche at osteosarc.com (scRNA-seq, bulk RNA-seq, microscopy; includes RUO test results); invites researchers (cancer@sytse.com). Does not mention AI or name drugs. Khosla talk blurb: diagnostics, AI, personalized therapies, relentless experimentation.

## Main points
- N=1 "founder mode": exhaustive diagnostics + parallel personalized therapies.
- The bottleneck was access (tissue, sequencing, IRBs, expanded access), not only science.
- Humans, not AI, did the analysis; AI is the speculative future.
- Cost asymmetry: $1B per approval vs ~$1M per personalized dose.
- Open data release invites outside researchers.

## So what for the salon
- Direct answer to "why hasn't AI cured cancer": the data, access, and regulatory plumbing, and N=1 evidence; AI sits on top of that.
- Concrete spec for what an AI-for-oncology data layer needs (single-cell, MRD, organoids, fresh tissue).
- Open question for Dr. Njie: is N=1 parallel-testing generalizable, and what would AI add?

## Additions from full text supplied by host (2026-10-12)
- Attribution fix: the "$1B to get a drug approved vs. $1M to dose a single person with a personalized therapy" line is Sid's own quote (in Hershberg's essay), and Sid adds the gap keeps widening because making new medicines gets easier while Phase 3 costs rise.
- Timeline: diagnosed Nov 18, 2022 (6 cm mass at T5); 2023 standard of care incl. four blood transfusions; single-patient IND with Shasqi (YC W15 peer) during first round; local recurrence 2024, ineligible for trials; Executive Chair of GitLab end of 2024. Now in remission and founded a new software company (Kilo Code).
- Operating system: "Sid Health Notes" Google Doc >1,000 pages for 2025 alone; Jacob Stern (ex-10x Genomics, ex-Palantir) as de facto "CEO of his care"; concierge services (Private Medical, Private Health Management, Pathfinder Oncology); clinical + scientific advisory boards. Three principles: maximal diagnostics; 10+ personalized treatments; treatments in parallel, not serial.
- Key decision chain: computational biologists found tumor cells over-expressing fibroblast markers (KERA, LUM, EPYC, FAP) -> FAP-targeted Lu-177 radioligand (theranostic imaging first, tumor "lit up") in Germany -> tumor shrank to operable -> post-surgery T cells rose from 19% to 89% of infiltrating immune cells (checkpoint inhibitor + neoantigen peptide vaccine + oncolytic virus + radiotherapy). Next: mRNA personalized neoantigen vaccine with monthly blood review; backup: engineered cell therapies with logic gates.
- Barriers: hospitals collect FFPE (destroys nucleic-acid information) rather than cryopreserved tissue; "incredible struggle at every hospital" to access own tissue; sequencing beyond standard reports "shockingly hard"; 5 experimental drugs via FDA Form 3926, each accepted within 48h, while hospital IRBs act as a "vetocracy"; rescued promising drugs from near-bankrupt companies.
- Economics: Eroom's law (drugs approved per $1B R&D halved every ~9 years since 1950, ~80-fold decline; Scannell et al. 2012); avg oncology drug development cost $4.4B (2017-2020 analysis). Hershberg's speculative future: consumer concierge oncology + AI agents, illustrative pancreatic cancer cure $175K vs ~$250K average treatment cost.
- AI role: analysis was done by human computational biologists; reanalysis of off-the-shelf MRD results found critical errors in some vendor reports. AI agents appear only in the speculative future scenario.
- Related essay cited: Ruxandra Teslo, "Why haven't biologists cured cancer?" (https://www.writingruxandrabio.com/p/why-havent-biologists-cured-cancer) - directly on the salon question; not fetched.
- Sid's data: sytse.com/cancer and osteosarc.com.
