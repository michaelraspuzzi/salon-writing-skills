# 03 - GPN-Star: genome-wide functional constraint prediction

## URL / access status
https://www.nature.com/articles/s41586-026-11005-5
Status: FULL TEXT (via browser). Open access; main text, figure legends and Discussion read from raw/03-gpn-star.txt. Supplementary Information, Methods details and the figure bar values were NOT in the dump, so most benchmark results are qualitative ("best", "substantially outperformed") rather than exact AUPRC values.

## Bibliographic details
- Title: Predicting genome-wide functional constraints with GPN-Star
- Authors: Chengzhong Ye, Gonzalo Benegas, Carlos Albors, Jianan Canal Li, Sebastian Prillo, Peter D. Fields, Brian Clarke, Yun S. Song (UC Berkeley, Song lab)
- Venue: Nature, published 9 Sep 2026, open access (page showed ~48k accesses, 1 citation at capture)
- Preprint: bioRxiv 10.1101/2025.09.21.677619
- Data/code: models, training and benchmark data on Hugging Face (songlab collection); code on GitHub songlab-cal/gpn and Zenodo; genome-wide precomputed predictions released.

## Extracted content
- Problem: single-sequence genomic language models (gLMs) need huge compute and still trail simple classical phylogenetic models (PhyloP, PhastCons) on human variant tasks, especially distal enhancers.
- Method: GPN-Star = encoder-only transformer, masked-nucleotide objective, input is a whole-genome-alignment (WGA) window plus species tree. Source species are pooled into clade-level embeddings; a phylogeny-informed cross-attention module weights them by evolutionary distance. Scores are calibrated against a neutral-site background to strip out mutation-rate variation (this calibration cut correlation with mutation-rate estimates and improved most benchmarks).
- Training: three human-anchored WGAs (vertebrate V, mammal M, primate P). Largest models are 200M parameters, trained for several days on 8 NVIDIA A100 GPUs. Comparators: Nucleotide Transformer (128 A100s for a month), Evo 2 (2,000+ H100s for months). Held-out chromosome 22. Increasing model size gave modest gains; larger context gave little.
- Coding results: ClinVar missense, GPN-Star (V) top AUPRC among genome-wide models, matching ESM-1b and beating ESM-2/ESM-3-open. On 31 ProteinGym human DMS assays it beat all genome-wide models but slightly lagged protein-specific models. AlphaMissense and PrimateAI-3D (supervised on allele frequency) were best on ClinVar/ProteinGym, though a gnomAD-frequency adjustment brought GPN-Star (V) above PrimateAI-3D and close to AlphaMissense.
- Somatic cancer variants (COSMIC high-frequency >0.1% vs gnomAD common missense): GPN-Star (V) "substantially outperformed" all competitors.
- Non-coding: GPN-Star (M) best on OMIM and HGMD pathogenic vs common non-coding variants; Enformer, Borzoi and AlphaGenome did substantially worse, largest gap in distal enhancers; also beat promoter-specific models (PromoterAI, SpeciesLM, GPN-Promoter).
- GWAS fine-mapping (PIP>0.9 vs <0.01, UK Biobank): GPN-Star (M) best on missense (65 traits) and non-coding (83 traits); AlphaMissense and PrimateAI-3D substantially outperformed on missense; Evo 2 weak.
- Rare variant association testing: adding the three GPN-Star scores to DeepRVAT (34 UKB quantitative traits, 161,822 European-ancestry exomes, MAF<0.1%, 3 seeds) gave on average 402 significant genes vs 383 baseline, and 353 vs 338 replicating in larger studies.
- Heritability (S-LDSC, top 0.1% constrained common variants, 96 baseline features, 106 traits): GPN-Star (P) best, then (M), improving on PhastCons (P), previous state of the art. Larger gains non-coding than coding; enhancer regions strongest. Top GPN-Star (P) variants: 33% missense (170-fold enriched), 26% distal enhancer (2.4-fold).
- Timescale finding: P better for highly polygenic traits, M for less polygenic ones (correlation with effective polygenicity across 27 traits); deeper timescales help coding/highly constrained regions, shallower help rapidly evolving regulatory elements.
- Tissue specificity: model is tissue-agnostic. Adding tissue-specific filters helped for some tissues (brain, blood/immune) but did not consistently beat tissue-agnostic scores. Still beat Enformer/Borzoi across all 7 tissues. Examples: brain-specific best for schizophrenia, blood/immune for lupus.
- Allele-frequency check (gnomAD v3.1.2, 76,156 genomes): lower GPN-Star score bins had lower mean allele frequency than PhyloP/PhastCons bins; stronger singleton enrichment in the deleterious tail than PhyloP, PhastCons, CADD, and (V) beat GPN-MSA.
- Model organisms: mouse, chicken, fly, C. elegans, Arabidopsis (alignments of 18 to 135 species). Beat PhyloP/PhastCons on rare-variant enrichment in all five (smallest gap in Arabidopsis, attributed to small or lower-quality plant alignment); also beat them on mouse pathogenic, fly lethal and worm lethal variants; beat mouse Enformer on non-coding.
- Interpretability: embeddings separate functional elements; nucleotide-dependency maps recover TFBS, splice-site and coding co-evolution; some correctly flagged pathogenic variants were missed by PhyloP/PhastCons because they sit in functionally important contexts without strong site conservation.

## Limitations (as stated in the paper)
- Needs a whole-genome alignment at inference (hence the released precomputed scores); fixed alignment format makes it poor for indels and structural variants.
- Scores quantify constraint at a chosen evolutionary timescale, not general pathogenicity; the authors recommend learning task-specific weights (as with DeepRVAT).
- Alignment fragmentation limits useful context length. Tissue specificity is intrinsically absent; the simple add-on is suboptimal. Cannot study human-specific adaptation. Authors stress true value depends on enabling discovery, not yet shown beyond initial RVAT result. Benefits over strong baselines are sometimes modest (e.g. 402 vs 383 genes).

## Corrections to the earlier (abstract/press-based) notes
- Compute: the old note repeated press framing that it trains "in days or even hours on a few processors". Full text: several days on 8 A100 GPUs for the 200M-parameter models. Still far below Nucleotide Transformer and Evo 2, but not "a few processors".
- Old note said the primate model is better for "complex traits such as schizophrenia risk". Full text: P is better for highly polygenic traits overall (heritability enrichment); schizophrenia is an example where the brain-specific tissue adaptation gave the highest enrichment. Mammal model is better for less polygenic traits and for most non-coding pathogenic and fine-mapped benchmarks.
- Old note said "deeper timescales help rare protein-coding variants": consistent (vertebrate model best on missense/ClinVar/COSMIC).
- Old note said "no benchmark numbers were available": the text gives some (402 vs 383, 353 vs 338, 170-fold, 76,156 genomes, 200M parameters), but most per-benchmark AUPRC values live only in figures.
- "Successor to GPN-MSA" confirmed (GPN-MSA was trained on 90 vertebrates). The AlphaMissense/PrimateAI-3D results are a nuance: they still win on ClinVar/ProteinGym.

## Main points
- Explicit cross-species alignment plus phylogeny gives a small (200M parameter, 8-GPU) model that beats classical conservation and much larger single-sequence gLMs on constraint prediction, notably for distal enhancers where sequence-to-function models struggle.
- Evolutionary timescale is a design choice: primate for polygenic trait heritability, mammal for non-coding and fine-mapped variants, vertebrate for missense.
- Concrete downstream gains: top heritability enrichment among tested annotations (106 traits), more RVAT discoveries (402 vs 383 genes), better COSMIC somatic-vs-common missense separation.
- Outputs are constraint scores (variant prioritisation), tissue-agnostic, alignment-dependent; not mechanism, indels or therapy.

## So what for the salon "AI for Bio Founders: Why hasn't AI cured cancer yet?"
- Evidence that structured biological priors can beat scale: a sub-billion-parameter model trained in days on 8 GPUs outperformed models trained on thousands of GPUs. Useful counter to the "just scale it" story and a viable lane for small founders.
- The cancer link is narrow: it separates variants frequent in tumours (COSMIC) from common population variants, but constraint tells you which variants likely matter, not which are drivers in a given tumour, how the tumour evolves, or what to drug. Good example of the gap between variant prioritisation and therapy.
- Ask of any such tool: what decision does the score change and what experiment closes the loop? The paper itself says value rests on future discovery, and tissue/context specificity (critical in cancer) is its weakest part.
