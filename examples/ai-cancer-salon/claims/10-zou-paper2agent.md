# 10 - Paper2Agent (James Zou, Stanford)

## URL / access status
- Nature version: https://www.nature.com/articles/s41586-026-11044-y -- FULL TEXT (via browser). Open access; main text, figure legends, Discussion and Methods read from raw/10-paper2agent-nature.txt. Supplementary Note, Extended Data and supplementary figures NOT in the dump.
- arXiv preprint: https://arxiv.org/abs/2509.06917 (earlier version; not needed now).

## Bibliographic details
- Nature: "Reimagining research papers as interactive and reliable AI agents"; Jiacheng Miao, Joe R. Davis, Yaohui Zhang, Jonathan K. Pritchard, James Zou; published 16 September 2026, open access (page showed ~224k accesses, 10 citations at capture). DOI/URL confirmed as s41586-026-11044-y; date and author list confirmed.
- arXiv: 2509.06917 (cs.AI); v1 8 Sep 2025; v2 16 Oct 2025.
- Code: github.com/jmiao24/Paper2Agent; MCP servers hosted on Hugging Face Spaces.

## Extracted content
- Idea: convert a paper plus its public codebase into a "virtual corresponding author": an MCP server (tools = executable functions, resources = manuscript/code/data, prompts = multi-step workflow templates) that any chat agent can call. Claims to go beyond RAG over paper text, executable-paper platforms (Binder, CodeOcean) and paper-to-code systems.
- Pipeline (Claude Code agent SDK, Claude Sonnet 4 used throughout): six steps. (1) find/clone repo; (2) environment-manager agent builds isolated environment; (3) tutorial scanner indexes tutorials; (4) tutorial executor runs them to create gold reference outputs; (5) extractor-implementor turns tutorials into parameterised MCP tool functions, test verifier-improver writes and runs tests; (6) assemble and deploy MCP server.
- Validation rule: a tool passes if expected files exist, numeric outputs match within 3% tolerance, and figures match via perceptual hash (Hamming distance < 20); up to 6 repair attempts per function, then the tool is dropped. Tools are locked after validation and carry a link to source code, to reduce code hallucination.
- AlphaGenome agent: 22 tools, all validated, built in about 45 min for about US $14 on a laptop, no human intervention. Benchmark graded by two human experts (inter-rater agreement 96.7%), 5 runs, agent had no access to manuscript or raw repo. Tutorial-derived queries (15): 98.7 +/- 1.3% vs Claude+Repo 82.7 +/- 3.4% vs Biomni 37.3 +/- 4.0%. Novel queries (15): 100.0 +/- 0.0% vs 78.7 +/- 4.4% vs 56.0 +/- 3.4%. 30 open-ended researcher queries: 82.7 +/- 2.4% vs 56.7 +/- 2.3% (Claude+Repo) vs 72.2 +/- 2.2% (Biomni). Gains persisted against Claude Opus 4.6 baseline. Median runtime 1.9x lower than Claude+Repo and 3.1x lower than Biomni on tutorial queries; 2.9x and 3.8x on novel queries.
- Re-evaluating a published conclusion: for LDL-associated variant chr1:109274968:G>T, the agent prioritised SORT1 (quantile score 0.99983 in liver; GTEx liver eQTL P = 1.1e-65) where the original AlphaGenome paper emphasised CELSR2 and PSRC1 (which also scored 0.99998 and had significant eQTLs). The authors present this as showing how hard causal-gene assignment is at multi-eQTL loci, not as a refutation.
- Scanpy agent: 7 tools, about 45 min, US $13; MCP prompt encodes the preprocessing-clustering workflow; matched human researchers on 4 public datasets not in the Scanpy repo (equivalent cell/gene counts and top marker genes), run on 7 datasets with adaptive parameters. TISSUE agent in Extended Data.
- Scale test (no manual cleanup): 100 computational biology papers: 74 agentified, 599 tools proposed, 593 passed validation. Failure causes: missing code, missing data or model artefacts, environment/dependency failures, non-generalisable scripts. 300 tutorial-derived questions: 91.2 +/- 1.6% vs Claude Code + Sonnet 4 80.3 +/- 2.3% and + Sonnet 4.6 86.3 +/- 1.1% (both P < 0.0001). Cost/latency US $0.20 and 1.6 min per query vs US $0.38 and 4.3 min. 10 non-biology papers, 42 execution tasks: 98.1 +/- 0.8%. 26 data/discovery papers (resource layer only), 100 synthesis questions: 89.0 +/- 3.1% vs browser-use baseline 82.0 +/- 3.8% (P = 0.03), 34x cheaper, 15x faster. Also: 100% rejection of out-of-scope queries in a permuted benchmark; recovered from injected repo-drift failures; ablations support validation and multi-agent design.
- Multi-agent discovery case (psoriasis): AlphaGenome agent ranked GPR137 top at rs887314 in CD4+ T cells (RNA-seq quantile 0.997). AI co-scientist, working with agents for an MPRA-coupled scCRISPRi paper and a CD4+ T cell Perturb-seq paper, proposed 10 validation strategies; the human picked signature correlation. Only GPR137 knockdown matched the CRE-perturbation signature: Spearman 0.613 (P = 3.79e-3) at Stim8hr and 0.630 (P = 4.71e-3) at Stim48hr, FDR < 0.05; at rest 0.29, P = 0.21 (not significant), so authors call the role activation-dependent. Four other candidates (incl. BAD) showed no significant correlation. Authors say the cross-dataset signature-correlation approach is new relative to the source papers. Small n (19 to 21 genes per correlation).
- ADHD case: in the Supplementary Note and Extended Data Fig. 2 (not in the dump); the main text only says it prioritised candidate causal variants and mechanisms.

## Limitations (as stated in the paper)
- Not every paper can be agentified: 26 of 100 biology papers failed, mostly incomplete code, missing documentation or unresolvable environments. The authors suggest ease of agentification could itself be a reproducibility measure.
- Open-ended reasoning stays human-in-the-loop; benchmark agreement with a single reference measures faithful execution, not analytical validity. Agents need ongoing maintenance as dependencies drift; security, IP and attribution issues flagged. Benchmarks are tutorial-derived and graded against fixed answers; baselines are mainly Claude Code and Biomni.

## Corrections to the earlier (secondary-coverage) notes
- Confirmed: 74 of 100 papers; 593 of 599 tools; 91.2 +/- 1.6% vs 80.3%; AlphaGenome 98.7% and 100% vs 82.7% and 78.7%; 45 min and $14 for 22 tools; DOI, date (16 Sep 2026) and author list.
- "1.9x lower median runtime" is specific to tutorial-derived AlphaGenome queries vs Claude+Repo (2.9x on novel queries; vs Biomni 3.1x and 3.8x); it is not a general figure.
- The 91.2% vs 80.3% comparison is against Claude Code with Sonnet 4; against Sonnet 4.6 the baseline is 86.3%, so the margin is about 5 points, not 11. Old note also omitted the Biomni baseline (37.3%/56.0%).
- Spearman 0.613 is the Stim8hr value only; it is a signature correlation across 21 genes, and GPR137 was nonsignificant at rest. It is "probable causal gene", not validated experimentally by the authors.
- Old note's "AI co-scientist identified a novel splicing variant associated with ADHD risk" (from the arXiv abstract) could not be checked here: the main text does not mention splicing; the ADHD analysis is only in the Supplementary Note.
- Old note said the Nature page's Paper2Agent also built tools for "AlphaGenome, ScanPy and TISSUE": confirmed. Added: 3 corpora (100 + 26 + 10 papers) and the SORT1 vs CELSR2/PSRC1 disagreement.

## Main points
- Packages a paper plus its code as validated, locked, source-linked MCP tools, prompts and resources that a chat agent can call: reproducibility by construction rather than by LLM-written code.
- Strong benchmark gains over a generic Claude-plus-repo agent (91.2% vs 80.3% on 300 questions; 98.7%/100% vs 82.7%/78.7% for AlphaGenome), at lower cost (US $0.20 vs $0.38) and latency.
- Works for 74% of computational biology papers tested; failures track missing code/data/environments.
- Multi-agent case gave a testable causal-gene hypothesis for a psoriasis variant (GPR137), but with correlational, in-silico/public-data support and a human choosing the strategy.
- Scope is computational methods and public data, not wet-lab or clinical work.

## So what for the salon "AI for Bio Founders: Why hasn't AI cured cancer yet?"
- Attacks a real bottleneck, usability and reproducibility of computational methods, not the biology itself. It makes existing tools cheaper to run; it does not generate new validated mechanisms.
- The discovery demo is the honest ceiling: an agent proposes and tests a causal gene using existing datasets, a human picks the strategy, and the result is a probable gene with correlation evidence. Compare with the human-validation gap (Koller, 06): agents speed hypothesis generation, not wet-lab or clinical confirmation.
- Founder angle: "agent availability" as a new publishing norm and infrastructure for executable literature; 26% of papers could not be converted, so documentation and reproducibility debt is a market gap. Beware benchmark framing (tutorial-derived, fixed-answer).
