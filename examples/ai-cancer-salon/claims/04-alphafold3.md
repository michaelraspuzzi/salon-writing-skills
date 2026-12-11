# 04 - AlphaFold 3

## URL / access status
https://www.nature.com/articles/s41586-024-07487-w
Status: FULL TEXT via PMC (Nature page itself redirects to auth). Read first ~100k of 133k characters of the PMC version (methods tail not read).

## Bibliographic details
- Title: Accurate structure prediction of biomolecular interactions with AlphaFold 3
- Authors: Josh Abramson, Jonas Adler, Jack Dunger, Richard Evans, Tim Green, Alexander Pritzel, Olaf Ronneberger, Lindsay Willmore (equal contribution) and many others; corresponding: Max Jaderberg, Demis Hassabis, John Jumper (Google DeepMind, Isomorphic Labs)
- Venue: Nature 630(8016):493-500
- Date: published 8 May 2024 (accepted 29 Apr 2024)

## Extracted content
- Question: can one model predict joint 3D structures of complexes containing proteins, nucleic acids, small-molecule ligands, ions and modified residues?
- Method: AF2's Evoformer replaced by a simpler Pairformer (48 blocks); a diffusion module predicts raw atom coordinates directly. Training cutoff 30 Sep 2021; cross-distillation from AlphaFold-Multimer to curb hallucination in disordered regions. Evaluated on recent PDB sets (8,856 complexes released May 2022-Jan 2023).
- Results: protein-ligand on PoseBusters (428 structures) beats the docking tool Vina without structural inputs (P=2.27e-13); protein-nucleic acid beats RoseTTAFold2NA; on ten CASP15 RNA targets beats other automated methods but not the best human-aided submission; protein-protein success (DockQ>0.23) improved over AlphaFold-Multimer v2.3 (P=1.8e-18); antibody-antigen markedly improved, with top-ranked accuracy still rising up to 1,000 seeds; covalent modifications and glycans predicted accurately.
- Limitations (authors): chirality violations 4.4% on PoseBusters; atom clashes in large complexes (>2,000 residues/100 nucleotides); hallucinated order in disordered regions; static structures only, can miss alternative states (e.g. predicted only the closed state of cereblon even for apo, which is open); heavy seed sampling needed for hard targets like antibody-antigen; code not released, AlphaFold Server non-commercial with ligand restrictions.

## Main points
- Single architecture covers the whole interaction space relevant to drug discovery, with strong gains over specialist tools.
- Accuracy is structural, a static snapshot, not affinity, function or dynamics.
- Hard cases (antibodies, large complexes, alternative conformations) still need heavy compute or fail.
- Access restrictions shaped how the community could use and extend it.

## So what for the salon
- Kulikovskaia's point: structure prediction is upstream of the real bottlenecks, which are affinity, selectivity, delivery, toxicity, trial design and patient heterogeneity.
- For cancer specifically, structural accuracy of a target does not answer whether hitting it helps a given patient.
- Founders should specify which step of the pipeline their prediction changes and what clinical decision follows.
