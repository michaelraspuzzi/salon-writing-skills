# 07 - Can LLMs work in the wet lab? (Benchling)

## URL / access status
https://www.benchling.com/blog/can-llms-work-in-the-wet-lab -- FULL TEXT (via WebFetch, summarized by fetch model).

## Bibliographic details
- Title: Can LLMs work in the wet lab?
- Author: Ashu Singhal, Co-founder & President, Benchling
- Venue: Benchling blog (AI in R&D)
- Date: August 13, 2026

## Extracted content
Argument: LLMs know a lot of biology but knowing is not practicing; a textbook cannot teach fixing a failing protocol (e.g., cells dying after transfection). Existing evals measure general reasoning and knowledge, not bench problems. Benchling formed a team to evaluate and improve LLMs for wet-lab biology and introduces BenchBench-Protocol, first of a planned benchmark series, to give model developers a target and help scientists choose models.

Benchmark: measures how well LLMs troubleshoot and optimize wet-lab protocols like expert scientists (adapting to instruments, substituting reagents, tuning incubation times and concentrations). Method: expert collaborators studied thousands of real experiments, identified the optimizations scientists made to get protocols working, multiple experts reviewed them, and they were converted into LLM tasks.

Results as reported (model names as given on the page): Opus 5 59.2% (best), GPT 5.6 47.1%, Kimi K3 45.7% (best open-source mentioned).

Failure modes: plausible-on-paper answers that ignore how experiments behave: treating a measurement as direct result without calibration; treating a sample as pure despite visible evidence otherwise; missing subtle physical-technique changes. Benchling attributes this to training data (clean published results, not messy real outcomes).

Outlook: RL has improved coding via many attempts plus feedback; Benchling thinks similar can work in biology. Challenges: finding tasks that capture real scientific judgment, separating individual scientist idiosyncrasy from sound reasoning, building reliable rubrics. Next: sequence design, recommending next experiment, critical drug-program decisions. Expects rigorous eval to matter to biopharma. Offers to help companies evaluate/improve AI for their work (commercial angle).

## Main points
- Best frontier model scored ~59% on practical wet-lab protocol troubleshooting; the rest lower.
- Gap is tacit, physical, messy-data knowledge absent from published literature.
- Evaluation/benchmarks and RL-style feedback loops are proposed as the path to improvement.
- Benchling plans to extend to experiment recommendation and program decisions.

## So what for the salon
- Part of "why not yet": models lack tacit bench knowledge because the field's data is clean-results-only; failed/messy experimental data is the scarce asset.
- Founders with proprietary messy experimental data and eval harnesses have a real moat/opportunity.
- Caveat: vendor-authored benchmark; scoring details and task counts not in the fetched text.
