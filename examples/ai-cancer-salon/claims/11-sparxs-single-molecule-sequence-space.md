# 11. SPARXS: single-molecule kinetics across sequence space

## URL / access status
https://pubmed.ncbi.nlm.nih.gov/39172834/ | DOI: https://doi.org/10.1126/science.adn5968
Status: FULL TEXT (PDF supplied by host; publisher's version from the Leiden University repository, https://hdl.handle.net/1887/4178433, read via pdftotext). Main text only: the supplementary materials (figs. S1-S11, table S1) were NOT in the supplied file, so supplementary details are not covered here. Figure panels are partly garbled in the extraction; numbers below come from the running text and figure legends.

## Bibliographic details
- Title: Single-molecule structural and kinetic studies across sequence space
- Authors: Ivo Severins, Carolien Bastiaanssen, Sung Hyun Kim, Roy B. Simons, John van Noort, Chirlmin Joo (Delft University of Technology; Leiden University; Ewha Womans University)
- Venue: Science, vol. 385, issue 6700, pp. 898-904 (resolved from the PDF citation block; the earlier "6711" was wrong)
- Date: 23 August 2024 (received 18 Dec 2023; accepted 1 July 2024)
- DOI: 10.1126/science.adn5968 | PMID 39172834
- Data and analysis code: Zenodo, doi 10.5281/zenodo.12188850. Funding: Dutch NWO, ERC Consolidator grant 819299, Ewha Frontier 10-10. Authors declare no competing interests.

## Extracted content (full text)
**Problem.** Sequence strongly shapes biomolecular structure, dynamics and function, but single-molecule experiments usually handle one sequence at a time (each obtained, handled and imaged individually), so sequence space is barely explored. Earlier parallel approaches had either low sequence resolution or limited throughput. Ensemble fluorescence on sequencing chips reached thousands to millions of sequences, but averaged over ~1000 molecules per cluster and so hid heterogeneity and time-dependent behavior.

**Method (SPARXS).** A sequence library is hybridized onto a commercial Illumina MiSeq flow cell, before cluster generation. The flow cell is photobleached to remove background and imaged with an automated TIRF microscope to record single-molecule fluorescence time traces. It is then put in the sequencer (with modified protocol steps so the sample is not lost) to read each strand's sequence. Single-molecule positions are aligned to sequencing-cluster coordinates, and each trace is coupled to a sequence by a distance threshold. The output is sequence-coupled kinetics (state counts, transition rates, equilibrium constants, FRET values) that can be read as an energy landscape across sequence space.

**Validation of coupling.** On a small MiSeq Nano flow cell, a two-oligo test (Cy3 and Cy5 oligos mixed 1:10) gave 300,408 sequence-coupled traces. Coupling precision was 0.98 and recall 0.97 (98% of molecules classified as Cy3 had the Cy3 sequence; 97% of Cy3 oligos were classified correctly). In that test, 52% of sequence reads coupled to a fluorescence spot and 36% of spots coupled to a read. Reported results matched theoretical estimates.

**Test system and library.** The Holliday junction (HJ; a four-way DNA junction, intermediate in homologous recombination) switches between two stacked states, observed by FRET (Cy3/Cy5). The authors built a single-stranded HJ (arms joined by T4 hairpins), which showed kinetics similar to the usual four-strand HJ, and with sequencing adapters added. The 8-nt core was varied to give 4096 (4^6) sequences: 256 fully base-paired, 1536 with one mismatch, 2304 with two mismatches. Time resolution was 100 ms.

**Throughput numbers (one MiSeq v3 experiment).**
- 8192 fluorescence images, scanned continuously over 5 days.
- 9.6 million (9,621,412) single-molecule traces; 6.4 million clusters passing filter, 2.8 million reads identified as HJ.
- 1.5 million sequence-coupled molecules after alignment (18% of single molecules coupled, lower than 36% in the oligo test; the authors suggest HJ secondary structure hampers cluster generation and sequencing).
- After filtering (incomplete core reads, inactive/bleached Cy5, over-bright spots): 448,000 sequence-coupled traces, covering 99.9% of the 4096 sequences, median depth 77 molecules per sequence (with large variability, likely library-construction bias).
- Main kinetic variation is discernible with at least 20 molecules per sequence; 86% of the 4096 sequences and 100% of fully base-paired ones met that.
- Three well-studied sequences in the library matched conventional serial single-molecule assays and the literature; values were stable over the long imaging period. Duplicate experiments correlated at R^2 = 0.89 (158 sequences with at least 20 dynamic molecules).

**Key findings.**
- Most of the 4096 sequences are static (one state); dynamic (two-state) behavior forms clear patterns on the heatmap of fraction dynamic. Most fully base-paired cores are dynamic, a few are static.
- Static behavior in fully base-paired HJs is explained by weak core stacking (comparison against theoretical stacking energies), supporting a "weak stacking" hypothesis over "strong stacking"; static sequences also had intermediate FRET.
- Mismatched cores are mostly static (stacking disrupted), but a minority are dynamic because the junction can migrate to a position where the core is fully base paired (e.g., complementary bases at positions 3:8 and 4:7, or 1:6 and 2:5, or a mismatch moved down the arm). A GC pair at both 1:2 and 5:6 was especially effective at restoring dynamics.
- Motif universality: the RYC (purine-pyrimidine-cytosine) motif, from crystallography thought to stabilize junctions, did slow transitions strongly at one position (8:1, P < 1e-4) but only weakly at another (2:3, 1e-3 < P < 1e-2). Rotating the core relative to the arms changed rates even without an RYC motif, pointing to unidentified interactions with the arms. The authors conclude a motif defined from a few sequences should be treated with caution.

**Thermodynamic/kinetic model and accuracy.** Transition rates follow Arrhenius, k = A exp(-dG_barrier/RT). Fits used the dynamic, fully base-paired, nonmigratable HJs (115 sequences, 230 rates).
- Model 1: barrier = sum of four core dinucleotide contributions (10 free parameters, plus 1 direction parameter). Barrier R^2 = 0.63; it did not capture sequence dependence of the energy difference between states (R^2 = 0.06).
- Model 2: adds core-to-penultimate-base-pair interactions (2 x 8 extra parameters). Rates (230) described with R^2 = 0.91; the 115 equilibrium constants with R^2 = 0.44.
- The 10 fitted dinucleotide parameters correlated well with B-DNA stacking energies from gel electrophoresis on nicked DNA (Protozanova et al.), though fitted energies were smaller (possibly distorted stacking in the HJ). Correlation with stacking energies from other single-molecule studies was weaker.
- The model was fit to a small subset (115 sequences) of the 4096, and evaluated on the same data; no held-out validation is described in the main text.

**ML / predictive modeling.** None as such. The paper uses physics-based parametric thermodynamic fitting (regression of dinucleotide energy terms), not machine learning; no held-out predictive benchmark appears in the main text. The authors frame the dataset as an "excellent basis" for quantitative model building.

**Limitations (stated or evident from text).**
- Coupling efficiency is modest (18% of single molecules coupled; 448k of 9.6M traces ended in the final dataset), and sequence depth is uneven (library bias), with some sequences under 20 molecules (14% of the 4096).
- Single-stranded HJ construct and a surface-immobilized assay; FRET needs illumination through the thin coverslip side to avoid flow-cell autofluorescence.
- Long acquisition (5 days) and excessive photobleaching can cause sequencing failure.
- Model captures only part of the sequence dependence (equilibrium constants R^2 = 0.44 even in the best model); some arm interactions unidentified; migratable and mismatched sequences are excluded from the fit.
- Demonstrated on one system (HJ, 8-nt core, 4096 sequences), DNA only.

**Stated future applications.** SPARXS is described as amenable to a wide variety of biological assays, including interaction studies (a DNA-DNA interaction experiment is in supplementary fig. S11) and as extensible to RNA or peptide libraries by capturing the sequence variation in DNA (reverse transcription or DNA barcode coupling). It could improve throughput through other sequencer models, better library homogeneity, and higher single-molecule-to-cluster conversion. The paper does not mention drug discovery or therapeutics; the protein link is only the peptide/DNA-barcode extension and a cited protein-DNA kinetics precedent. Any drug-discovery framing is our inference, not the authors' claim.

## Main points
- SPARXS repurposes a commercial sequencer (MiSeq) as a single-molecule screening platform: one experiment gave 9.6 million traces and 448k sequence-coupled traces covering 99.9% of 4096 sequences (median 77 molecules each).
- The data are dynamic and mechanistic (transition rates, state occupancy, FRET), not binary labels, and reproducible (R^2 = 0.89 between replicates; coupling precision 0.98, recall 0.97).
- The dataset let the authors test hypotheses at scale (weak stacking explains static junctions, junction migration restores dynamics) and showed a literature motif (RYC) is context-dependent rather than universal.
- A parametric thermodynamic model with 26 fit parameters described transition rates well (R^2 = 0.91) but equilibrium constants only partly (R^2 = 0.44); fitted stacking energies tracked B-DNA literature values.
- Proof of concept on one DNA system; extension to RNA, peptides and interactions is proposed, not demonstrated in the main text.

## So what for the salon
- Data generation for AI: the paper is a measurement-platform advance, not a model advance. It turns a weeks-per-sequence bottleneck into one 5-day experiment yielding about 10^6 single-molecule kinetic traces across thousands of sequences. That is the kind of upstream data engine that predictive models for biology need, and it matches the "why hasn't AI cured cancer yet" answer that the limit is often data, not architecture.
- Mechanistic data, not labels: each sequence gets rates, equilibrium and state information, which supports interpretable, physics-grounded models and hypothesis testing (it even overturned over-generalization of a published motif). Contrast with datasets of binary or single-endpoint labels that carry little mechanism.
- Caveat to say out loud: this is DNA, one system, 8 nt, no ML benchmark, no disease content, and the model's equilibrium predictions are mediocre (R^2 = 0.44). Reaching proteins, drug targets or cancer biology is an authors' proposal (RNA/peptide extension) plus our extrapolation, so frame it as an example of the data-generation strategy rather than evidence AI is close to a cure.
