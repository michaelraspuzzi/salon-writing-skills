# 05 - Atomically accurate de novo design of antibodies with RFdiffusion

## URL / access status
https://www.nature.com/articles/s41586-025-09721-5 (DOI 10.1038/s41586-025-09721-5)
Status: FULL TEXT (via browser). Open access published version, read from raw/05-rfdiffusion-antibodies.txt. The capture was truncated at about 50k characters, inside the reference list, so the main text, figure legends, Discussion and data/code statements were all read; Methods and Supplementary Information (including the per-target success-rate table) are not in the capture.

## Bibliographic details
- Title: Atomically accurate de novo design of antibodies with RFdiffusion
- Authors: Nathaniel R. Bennett, Joseph L. Watson, Robert J. Ragotte, ... David Baker (senior); UW Institute for Protein Design, with Xaira Therapeutics co-founders among authors
- Venue: Nature 649, pp. 183-193 (2026 issue); online 5 Nov 2025; open access, license later changed from CC-BY-NC-ND to CC-BY (change history dated Sept 2026)
- Preprint: bioRxiv 10.1101/2024.03.14.585103; PubMed 41193805
- Data/code: PDB 9NFU, 9NH7; EMDB EMD-49373, EMD-49405; training data on Zenodo; code at github.com/RosettaCommons/RFantibody (free for academic and commercial use)
- Page metrics at capture: ~225 citations.

## Extracted content
- Question: can epitope-specific antibodies (VHH, scFv, full IgG) be designed fully in silico? Authors say no prior method did the first stage of antibody discovery (generating a binder to a chosen epitope); earlier computational work optimized existing antibodies.
- Pipeline: fine-tuned RFdiffusion on antibody-complex structures; framework sequence and structure fixed (given as a template of pairwise distances and dihedrals, not global position, so dock is sampled), CDR loops and rigid-body dock designed, epitope specified by hotspot residues. ProteinMPNN designs CDR sequences only. A fine-tuned RoseTTAFold2 (given target structure and epitope) serves as the in silico filter via self-consistency. Experimental validation: yeast surface display (about 6 weeks after oligo order) or E. coli expression plus single-concentration SPR (about 2 weeks); affinity maturation with OrthoRep.
- VHH campaigns: humanized framework h-NbBcII10FGLA; targets C. difficile TcdB (Frizzled epitope), influenza H1 haemagglutinin (stem), RSV sites I and III, SARS-CoV-2 RBD, IL-7R-alpha. Screening: 9,000 designs per target by yeast display (RSV I and III, RBD, haemagglutinin) or 95 designs per target by E. coli + SPR (TcdB, IL-7R-alpha, haemagglutinin).
- Hit rates: per-target success rates range from 0% to 2% (Supplementary table; not in capture). The authors state experimental success remains low.
- Best initial affinities: haemagglutinin 78 nM (others 546, 698, 790 nM); TcdB 262 nM (text rounds to 260 nM); RSV site III 1.4 uM; SARS-CoV-2 RBD 5.5 uM. Described in the abstract as tens to hundreds of nM for initial designs. Epitope specificity shown by competition with structurally characterized de novo binders (AHB2 for RBD; FZD48 for TcdB); TcdB VHH did not bind related toxin TcsL (70% homology); it neutralized TcdB toxicity in CSPG4-knockout cells with EC50 460 nM.
- Cryo-EM, VHHs: influenza VHH_flu_01 bound a fully glycosylated trimer (only 1 of 4 tested designs bound the trimer); 3.0 A map, VHH backbone RMSD 1.45 A to design, CDR3 RMSD 0.8 A; about 66% of haemagglutinin particles bound, max two VHHs per trimer, probably because glycan N296 partly occludes the epitope. TcdB parent VHH: modest 4.6 A map, design docked with high agreement; affinity-matured version 5.7 A, same pose and docking angle retained. SARS-CoV-2 RBD matured VHH: bound the correct epitope but in a different, framework-mediated pose than designed (matched retrospective AF3), so the authors classify it as a design failure.
- Affinity maturation (OrthoRep): about two orders of magnitude improvement; discussion states single-digit nanomolar or subnanomolar binders while preserving the designed binding mode. Per-design matured Kd values are in Supplementary Fig. 3 (not read).
- scFvs (six designed CDRs): gene synthesis harder, so heavy and light chains with similar binding modes were mixed combinatorially (theoretical library complexity about 10 million); fixed-pairing libraries gave no binders. TcdB Frizzled-epitope scFvs: six distinct binders from two docks; best scFv6 72 nM (scFv5 460 nM). As full IgG1: scFv6 68 nM, scFv5 380 nM. scFv5 competed with Frizzled-7 but not CSPG4. No PDB antibodies exist to that epitope, so not memorization.
- Cryo-EM, scFvs: scFv6 3.6 A map; overall RMSD 0.9 A; CDR backbone RMSDs H1 0.4, H2 0.3, H3 0.7, L1 0.2, L2 1.1, L3 0.2 A, side-chain rotamers also matched. scFv5 6.1 A, docking agreed.
- Clinical-style target: PHOX2B peptide (QYNPIRTTF) on HLA-C*07:02, neuroblastoma, targeting peptide residue R6. Disulfide-stabilized pHLA (native complex Tm 44.2 C). Binder B1.2.1: about 400 nM by SPR, about 1 uM by ITC; no binding to R6A mutant peptide (peptide-specific). Placed in a 4-1BB CAR: no detectable T-cell killing of neuroblastoma lines, probably due to modest affinity and/or low antigen density.
- AlphaFold3 as a filter: NOT part of the published pipeline (not available at the start); retrospective analysis only. AF3 ipTM predicted VHH binding success with AUC 0.86; only 9% of ordered VHH designs had ipTM above 0.6; for scFvs, only 4% of the initial library had ipTM above 0.85 versus 5 of 6 confirmed scFvs. Would have rejected the failed RBD design.
- Limitations (authors): low success rates, hence reliance on high-throughput yeast display; modest initial affinities; RF2 filter has limited power; designed CDRs less human-like (OASis) than therapeutic antibodies, so immunogenicity unresolved; no glycan/non-protein epitope design yet; PHOX2B binders not functional in CAR-T. Authors' stated key advance is accurate epitope targeting, not raw binder generation (which experimental methods already do). Aggregation, solubility and expression are mentioned as future structure-guided optimization targets.

## Corrections to earlier notes (from published text)
- Network: published paper uses fine-tuned RFdiffusion (not RFdiffusion2) with a fine-tuned RoseTTAFold2 filter. Earlier note's claim that the published version adapted AF3 as the filter (from GEN coverage) is not supported: AF3 appears only as a retrospective assessment of how filtering would have helped.
- "~9,000 VHH designs screened across targets" corrected: 9,000 designs per target for four yeast-display targets, and 95 per target for three SPR-screened targets.
- TcdB VHH Kd: 262 nM (figure) / 260 nM (text), consistent with earlier 262 nM. RBD 5.5 uM and RSV III 1.4 uM confirmed.
- Hit rate now specified: 0 to 2% per target.
- "28 VHHs confirmed by SPR": not found in the captured text (may be in Supplementary); treat as unverified.
- Cryo-EM resolutions: earlier "other TcdB maps 5.7-6.1 A" confirmed (5.7 A matured VHH, 6.1 A scFv5); parent TcdB VHH 4.6 A added. Influenza VHH 3.0 A, RMSD 1.45 A, CDR3 0.8 A; scFv6 3.6 A and 0.9 A, confirmed.
- Influenza VHH binding: "sub-stoichiometric (unmodeled glycan)" refined to about 66% of particles, at most two VHHs per trimer, N296 glycan; only one of four designs bound the glycosylated trimer.
- The preprint's maturation to "single-digit nM" is consistent with the discussion (single-digit nM to subnanomolar).
- scFv affinity detail added: IgG conversion kept affinity (68 nM). PHOX2B scFv was specific to the peptide; the CAR result is a lack of killing, with the authors suggesting affinity or antigen density.

## Main points
- First structurally validated de novo antibodies: cryo-EM confirms pose and CDR conformations (influenza VHH CDR3 0.8 A; all six scFv CDRs 0.2-1.1 A).
- Initial designs are weak (tens of nM to micromolar) with 0-2% per-target hit rates; yeast display and OrthoRep maturation (about 100x) are needed to reach single-digit nM.
- Epitope control is the real advance (new Frizzled epitope on TcdB, peptide-specific MHC binder), not binder generation per se.
- Better in silico oracles are the lever: AF3 ipTM retrospectively enriches hits (AUC 0.86) and would have caught the one failed pose.
- Binding is necessary, not sufficient: the PHOX2B binder did not kill tumour cells.

## So what for the salon
- Direct answer to Shastry: between a designed binder and a patient lie affinity maturation, developability and immunogenicity (designs are less human-like), function in cells (binding did not equal killing), manufacturing (his Cellares angle) and clinical trials.
- AI compresses the design step, not biology, CMC or regulation; cancer still needs the right target and a functional modality, not just a binder.
- Founder opportunity: the unglamorous middle, including high-throughput screening, maturation, better predictors/filters, and manufacturing and validation infrastructure.
