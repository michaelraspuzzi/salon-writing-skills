# Ecotone AI: latest paper and company context (researched 2026-10-12)

## Source / URL / access status
- Paper: "Embarrassingly_FASTA: Enabling Recomputable, Population-Scale Pangenomics by Reducing Commercial Genome Processing Costs from $100 to less than $1"
- URL (v2 full text): https://www.biorxiv.org/content/10.64898/2026.02.02.703356v2.full  (PDF: .../2026.02.02.703356v2.full.pdf; v1: .../2026.02.02.703356v1)
- Access status: FULL TEXT (via WebFetch of the bioRxiv full-text page; fetch summarizer covered ~100k of 126k chars, rest was references/nav; no competing-interest/funding statement was visible in the portion read, so check the PDF).
- Caveat on "latest": the search found no Ecotone-authored paper after Feb 2026, but search coverage of Feb-Oct 2026 is imperfect. Confirm on the bioRxiv author page / ecotone.ai (see retry list). Also, the paper is an infrastructure/compute paper, NOT a causal genetics paper. If eMalick said "our recent paper" in the context of causal genetic mechanisms, he may mean another/newer item (or an unindexed one); worth asking.

## All Ecotone-authored papers found (newest first)
1. Embarrassingly_FASTA, Walsh & Njie, bioRxiv. v1 posted ~2026-02-04 (per search snippet), v2 ~2026-02-20 (figure paths dated 2026/02/20; minor formatting changes). Press release 2026-02-25. LATEST FOUND.
2. Seq2KING: An unsupervised internal transformer representation of global human heritages, Jonnalagadda & Njie, bioRxiv 10.1101/2025.06.17.660172, June 2025 (DOI date; figures 2025-06-23); press release July 2025.
3. dnaSORA: A Unified Diffusion Transformer for DNA point clouds, Koreniuk & Njie, bioRxiv 10.1101/2025.01.27.633223, Jan 27-29, 2025 (full text fetch rate-limited with HTTP 429; only snippets and press releases read).
- Not Ecotone (do not confuse): bioRxiv 10.64898/2026.02.13.705676 "Integrating AI and causal genetics to prioritize therapeutic targets for aging..." is by Zhavoronkov/Insilico-linked authors.

## Bibliographic details (latest paper)
- Authors: Darren Walsh, PhD; eMalick Njie, PhD (both Ecotone AI, San Francisco). Correspondence: emalick@ecotone.ai
- Venue: bioRxiv preprint ("New Results"), not peer reviewed as far as found. DOI 10.64898/2026.02.02.703356
- Code: https://github.com/ecotoneservice/Embarrassingly_FASTA
- Press release: https://www.biospace.com/press-releases/ecotone-ai-breaks-the-genomics-cost-barrier-cutting-genome-processing-from-100-to-under-1 (Feb 25, 2026)

## Extracted content
**Core question:** Genome preprocessing (FASTQ to VCF), not sequencing, is increasingly the bottleneck and cost. Can GPU pipelines plus cheap ephemeral compute make it practical to keep raw reads (FASTQ) and recompute everything as tools/references improve ("recomputable" genomics), enabling population-scale pangenomics?

**Method:** A GPU pipeline built on NVIDIA Clara Parabricks v4.5.1 (fq2bam alignment/sort/markdup; HaplotypeCaller on GPU). Authors state it is NOT a new variant-calling algorithm. Their contributions: GPU-pinned concurrent execution for packing cohorts, tuned/instrumented Parabricks settings, and a lifecycle where BAM/VCF are treated as transient and FASTQ as canonical, which allows interruptible spot instances. Baseline CPU pipeline: BWA-MEM, SAMtools, Picard MarkDuplicates, BCFtools. Hardware: AWS m6i.24xlarge (CPU, ~$4.60/hr; 4 genomes run concurrently) vs g5.48xlarge (8x A10 GPU, ~$16.30/hr on-demand, ~$1.63/hr spot assumed at ~10%). Downstream: cumulative variant unions, HyperLogLog cardinality estimates, 10 Mb density windows.

**Data:** C. elegans: 100 WGS samples (CaeNDR, WBcel235), ~57x. Human: 60 WGS from 1000 Genomes (GRCh38; AFR 15, EAS 13, SAS 14, EUR 10, AMR 8), ~38x mean. Commercial benchmark: quotes requested Jan 2026 from 7 providers, 4 replied, avg ~$121 per 30x genome secondary analysis.

**Key results:**
- Human CPU vs GPU (8-sample comparison): 15.1 h vs 0.58 h (~35 min) per genome, ~26x speedup; variant yield ~5.1M per genome in both, differences <0.3%.
- 60 human GPU runs: mean 35.8 min, range 32-50 min, ~1.7 genomes/hr/instance. C. elegans: mean 4.7 min.
- Compute cost per genome: CPU on-demand $17.37; GPU on-demand $9.62; GPU spot $0.96 (~18x cheaper than CPU spot-vs-on-demand). Headline "$100 to <$1" compares vendor-quoted ~$121 commercial analysis to compute-only cost: not like for like (storage, egress, labor excluded).
- Variants per human genome mean ~5.15M (4.80-6.12M). By ancestry mean: AFR ~5.53M, SAS ~5.29M, AMR ~5.12M, EUR ~4.89M, EAS ~4.79M, consistent with known greater diversity in African genomes.
- Discovery curves: human cumulative unique variant sites ~30M at 60 genomes and still rising (60th genome adds ~10^4-10^5 new sites); C. elegans ~3.6M at 100 isolates, marginal gain ~10^3-10^4, not fully plateaued. Authors say formal modeling needed to estimate saturation.

**Causal genetic mechanisms claims:** None in the paper. No causal claims about variants, genes or disease. Findings are descriptive. Causal framing appears only in the press release and in the paper's forward-looking mention of "World Genome Models" for disease-mechanism discovery and reference-bias/"street-lamp effect" in human genetics.

**Cancer / drug discovery:** Not discussed in the paper (no oncology, somatic variants or drug response). Press release ties it to identifying genetic mechanisms for >10,000 rare genetic diseases.

**Limitations (authors'):** spot availability/pricing volatility, no checkpointing; linear reference only (no graph pangenome alignment); different variant callers CPU vs GPU, and a "yield sanity check" not accuracy/truth-set benchmark; only compute cost counted; only 8 human samples in CPU/GPU comparison. My notes: $100 to $1 framing is apples-to-oranges; competing interest/funding statements not seen in text read.

## Ecotone company context
- Site (ecotone.ai): AI to accelerate cures for ~10,000 rare genetic diseases by locating the single faulty DNA element; "built in Brooklyn and San Francisco." No funding or team page listed.
- Products/research: dnaSORA (diffusion transformer for DNA point clouds; company claims disease region isolation at 0.3 Mb resolution from several dozen patients, using the "Hawaiian experiment" mapping approach with synthetic-data transfer learning; claims up to ~70% / ~$2B per-drug cost reduction; code on GitHub ecotoneservice/dnaSORA; company claims, unverified, and supplement reportedly simulated 100 Mb space). Seq2KING (attention over KING kinship matrices from 1000 Genomes, 2,503 people, chr1; 85.34% intra-continent attention connectivity in layer 2; no benchmark vs ADMIXTURE; capped at 100 individuals). "Hawaiian Diamond" DNA reasoning platform (upcoming/proprietary). "World Genome Models" and "Large Genome Model" framing; Embarrassingly_FASTA as data-infrastructure pillar. LinkedIn describes World Genome Models "designed to identify causal genetic mechanisms from whole genomes" (search snippet).
- Funding: no amounts or investors disclosed in any source found. Njie's 2024 Substack said Ecotone was in stealth. Tracxn profile exists (rate-limited, not read).
- Programs: Mayo Clinic Platform_Accelerate Feb 2026 cohort (18 companies; 30-week program; Alkamba Times 2026-02-13); nominated in Global Startup Awards North America (two categories).
- Team: Jaha Dukureh (co-lead, Chief of Strategic Partnerships); authors Oleksandr Koreniuk, Bhavana Jonnalagadda, Darren Walsh.
- eMalick Njie background: PhD; Gambian-American; per his 2023 Substack, formerly a senior neuroscientist in genetics at a Nobel-winning lab at Columbia, two-time NSF SBIR winner, founder of Genetic Intelligence ("first medical AI company from Columbia", raised millions per his post; exits unclear). Claims to have coined "Large Genome Model" ~2020. Self-reported, promotional sources; LinkedIn blocked (HTTP 999) so unverified.
- Sources: https://alkambatimes.com/gambian-led-ai-genomics-startup-ecotone-joins-elite-mayo-clinic-platform_accelerate-program/ ; https://alkambatimes.com/tat-gambian-trailblazers-from-gambian-stargazer-to-silicon-valley-innovator-dr-emalick-njies-ai-revolution-to-cure-rare-diseases/ ; https://emalick.substack.com/p/ai-will-create-more-jobs-and-save ; https://emalick.substack.com/p/the-value-and-drama-of-the-first ; BioSpace press releases (dnaSORA Jan 2025, Seq2KING Jul 2025, FASTA Feb 2026).

## Main points
- Ecotone's latest found paper is a systems/cost paper: GPU-accelerated genome preprocessing at ~$1 compute per genome, ~35 min per 30x human genome, keeping raw FASTQ so analyses are recomputable.
- It makes no causal genetics claims; it is the data-plumbing layer for their planned World Genome Models trained on globally representative genomes.
- Human variant discovery has not saturated at 60 genomes (~30M unique sites and rising): rare/population-specific variation is under-sampled, especially outside European ancestry.
- Earlier work (dnaSORA, Seq2KING) is the actual modeling thesis; its headline performance claims come from press releases and preprints, with simulation/small-data caveats and no peer review or clinical validation found.
- No disclosed funding; claims are mostly company-sourced.

## So what for the salon
- Why AI hasn't cured cancer: even before modeling, the genomic data layer is bottlenecked by processing cost, lost raw data and ancestry bias; Ecotone's pitch is that fixing the infrastructure layer precedes causal inference.
- Correlation is not causation: most genomic AI predicts associations; Ecotone argues for causal genetic mechanisms as missing infrastructure, but this paper does not demonstrate causality. Good prompt to ask eMalick what evidence would show a causal claim (experimental perturbation, family/mapping designs like the Hawaiian experiment).
- Their focus is rare monogenic disease (~10,000), not cancer; ask how, or whether, it extends to complex/somatic disease like cancer.
- Question for the founder: which paper does he mean by "our recent paper", and what is the validation bar (benchmark vs truth sets, wet-lab) for dnaSORA-style claims?

## Browser verification (Chrome, 2026-10-12)
- bioRxiv author search "Njie" (newest first) confirms Ecotone's papers: Embarrassingly_FASTA (2026.02.02.703356, Walsh & Njie) is the LATEST; then Seq2KING (2025.06.17.660172), dnaSORA (2025.01.27.633223), and Njie's 2018 "Emergent populations derived with unsupervised learning of human whole genomes" (329789). Nothing newer posted.
- ecotone.ai homepage: "Accelerating cures for 10,000 rare genetic diseases". Claims: platform pinpoints the single faulty DNA "token" behind each rare disease; status quo ~7 years, billions of dollars, tens of thousands of samples; dnaSORA uses synthetic data/transfer learning so inference needs "several dozen" genomes rather than thousands; generator+discriminator system at 0.3 Mb mapping resolution (validated on C. elegans Hawaiian cross data). Site lists only dnaSORA and Seq2KING as whitepapers. Built in Brooklyn and SF.
