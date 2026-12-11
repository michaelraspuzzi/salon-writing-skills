# 01 - Deep-learning gene perturbation prediction vs simple linear baselines

## URL / access status
https://www.nature.com/articles/s41592-025-02772-6
Status: FULL TEXT (via browser). Open access Brief Communication; read from the captured article text (raw/01-perturbation-nmeth.txt), including Methods, data/code availability and references. Extended Data figures and source data were not in the capture, so some per-model error values are only described qualitatively.

## Bibliographic details
- Title: Deep-learning-based gene perturbation effect prediction does not yet outperform simple linear baselines
- Authors: Constantin Ahlmann-Eltze, Wolfgang Huber, Simon Anders (Heidelberg Univ. BioQuant; EMBL Genome Biology Unit; Ahlmann-Eltze now at UCL Cancer Institute)
- Venue: Nature Methods, vol. 22, pp. 1657-1661 (Brief Communication, open access)
- Date: published 4 Aug 2025
- Preprint: bioRxiv 10.1101/2024.09.16.613342
- Code/data: github.com/const-ae/linear_perturbation_prediction-Paper; Zenodo 10.5281/zenodo.14832393
- Funding: ERC Synergy Grant DECODE; Klaus Tschira Foundation
- Page metrics at capture: ~288 citations, ~129k accesses. The page also lists a later open-access article (1 Oct 2026) titled "Deep learning perturbation models can outperform baselines on calibrated metrics" (title only seen; not read).

## Extracted content
- Question: do single-cell foundation models and other deep nets predict transcriptome changes after single or double genetic perturbations better than deliberately simple baselines?
- Models: 5 foundation models + 2 other deep models. scGPT and scFoundation (claim perturbation prediction), GEARS and CPA (dedicated perturbation models), plus scBERT, Geneformer and UCE, which were not designed for the task and were repurposed with a linear decoder (ridge regression on perturbed embeddings; marked with asterisks in the figures). Authors contacted the original model authors to review their code; CPA authors' suggested fix performed worse, so the original code was reported. Fine-tuning capped at 3 days (scFoundation trained 5 epochs).
- Double-perturbation benchmark: Norman et al. 2019, K562 cells, CRISPR activation; 100 single genes and 124 gene pairs (224 perturbations plus control), log expression for 19,264 genes. Models fine-tuned on all 100 singles plus 62 doubles, tested on the other 62 doubles; five random splits. Error = L2 distance on the 1,000 most highly expressed genes.
- Baselines: "no change" (predict control expression) and "additive" (sum of the two single-perturbation log fold changes); neither uses double-perturbation data. For unseen single perturbations: "mean" baseline (training-set mean) and a linear model (equation with gene embedding G and perturbation embedding P, K = 10 PCA dimensions, ridge lambda 0.1). The additive model is a special case of this linear model.
- Double results: all models had prediction error substantially higher than the additive baseline; same ranking on other metrics (Pearson delta, other gene subsets). Genetic-interaction calling used Efron's empirical null: 5,035 interactions (of about 124,000 gene-by-pair observations) at 5% FDR; 310,000 model predictions evaluated. No model beat the no-change baseline on true-positive rate vs false discovery proportion. All models mostly predicted buffering interactions; synergistic predictions were rare and rarely right. In the data, 2.3% of read-out values were buffering and 0.6% synergistic, none "opposite". Odd finding: the HBG2/HBZ hemoglobin pair appeared as top interactions across models, yet most models predicted about zero change for the HBG2+HBZ double despite strong single effects. Predictions of scGPT, UCE and scBERT barely varied across perturbations for most genes; GEARS and scFoundation varied much less than the ground truth.
- Single-perturbation benchmark (unseen perturbations): Adamson 2016 (K562), Replogle 2022 K562 and RPE1 CRISPRi; GEARS-style split, two repeats; evaluated on 73 (Adamson), 398 (Replogle K562) and 629 (Replogle RPE1) perturbations that all models could predict. No deep model consistently beat the mean baseline or the linear model. scFoundation excluded (needs exact pretraining gene set, mostly missing); CPA excluded (not designed for unseen perturbations).
- Embedding results: linear model using gene embeddings pulled from scGPT or scFoundation, or GEARS Gene Ontology perturbation embeddings, matched or beat those models' own decoders and beat the mean baseline, but did not consistently beat a linear model using embeddings from the training data. The only approach that consistently beat all others: linear model with perturbation embedding P pretrained on another Replogle cell line (K562 for RPE1/Adamson, RPE1 for K562). Conclusion: pretraining on single-cell atlas data gave only a small benefit over random embeddings; pretraining on perturbation data helped.
- Why earlier papers looked better: prior comparisons may have been "easy" (CPA was never meant for unseen perturbations; the linear model in scGPT's benchmark appears to revert to predicting no change). Notes that several later benchmarks, including preprints suggesting the always-predict-the-mean baseline, reached similar conclusions; also cites two earlier studies where simple baselines beat GEARS.
- Compute: deep models required substantial fine-tuning cost (Extended Data Fig. 10) versus trivial baselines.
- Limitations (authors): only four datasets (chosen because those were used in the GEARS/scGPT/scFoundation papers); all from cancer cell lines (Geneformer authors excluded these from training over mutational burden); no extra QC (e.g. dropping perturbations that did not knock down/activate their own target); baselines cannot represent real biological complexity, so the result shows the models' goal of generalizable cell-state representation is "still elusive" rather than impossible.

## Corrections to earlier notes (from published text)
- Number of interactions: earlier note said 8,060 observations at 5% FDR (from preprint coverage). Published paper: 5,035 genetic interactions out of potentially 124,000.
- Synergy claim: earlier note said the no-change model beat deep models for synergy. Published: no model beat no-change on interaction TPR vs FDP overall; no-change cannot predict synergy by definition, and deep models rarely predicted synergy and were rarely correct.
- Erythroid/K562 gene-driver and "scFoundation error rises beyond 1,000 genes" and "HBZ outlier in Adamson" statements are not in the published text; the HBG2/HBZ observation is in the Norman double benchmark. Treat the earlier versions as unverified.
- Low-abundance-gene weakness not found in published text.
- Models: published version includes all seven (scGPT, scFoundation, GEARS, CPA, scBERT, Geneformer, UCE); five are called foundation models. Note the revision also added the "mean" baseline.
- Single-perturbation datasets: Adamson 2016 plus Replogle 2022 K562 and RPE1 (earlier note omitted RPE1). Linear-model pretraining used Replogle cross-cell-line data; "PCA embeddings transferred across datasets" was loosely right but the key result is perturbation-data pretraining, not atlas pretraining.
- Exact per-model error values still not available (figures only).

## Main points
- Headline: none of the tested deep/foundation models beat deliberately simple baselines (additive, no-change, mean, linear) at predicting perturbation effects, despite heavy fine-tuning compute.
- Models mostly predicted "buffering" or near-no-change behaviour; they rarely identified the synergistic interactions that would matter for biology.
- Some value exists: learned gene embeddings fed into a linear model do fine, and pretraining on perturbation data (not generic atlas data) gave the only consistent gain.
- Benchmark rigor is itself the contribution; prior claims were made against weak baselines.
- Scope caveat: four datasets, all cancer cell lines, and at least one later paper reports deep models can win on other metrics.

## So what for the salon
- "Why hasn't AI cured cancer?" Part of the answer: the virtual-cell models meant to predict what a knockout or drug does do not yet beat an additive spreadsheet, and the evidence base is cell lines.
- Founders should insist on trivial-baseline comparisons and held-out-condition evaluation; "no change" and "additive" are the bar.
- The bottleneck looks like data, not architecture: perturbation data (diverse, high signal-to-noise, beyond cell lines) was what helped, which is the opening for startups.
