# 08 - Pro-1 (Michael Hla)

## URL / access status
https://michaelhla.com/blog/pro1.html -- FULL TEXT (via WebFetch, summarized by fetch model).

## Bibliographic details
- Title: Pro-1
- Author: Michael Hla
- Venue: personal blog (two-month personal project)
- Date: March 2025 (note: older than the other readings)

## Extracted content
Pro-1: open-source reasoning model (8B and 70B) trained with GRPO against a physics-based reward (Rosetta REF2015 energy) to propose sequence changes improving protein stability. Premise: an LLM can build protein-design intuition via self-play with a physics reward. Motivation: proteins unfold under heat/acid, limiting drug development and biomanufacturing; directed evolution is costly and gets stuck; a 100-residue sequence space exceeds atoms in the universe. Claimed LLM advantages over black-box protein models: literature exposure, interpretable edits, creativity, flexible inputs, improvement with general LLM progress.

Methods: base Llama-3.1-8B-Instruct and Llama-3.3-70B-Instruct, 4-bit QLoRA; GRPO only on 8B. (1) SFT on synthetic reasoning traces: BRENDA sequences perturbed via BLOSUM/ESM3, LLM writes reasoning for reverting; mostly generic rather than enzyme-specific. (2) GRPO with loop: model proposes mutations, ESMFold predicts structure, Rosetta scores; binary reward (stability improved) plus formatting reward; relative and absolute rewards were less stable. (3) LLM-judge rewards for creativity/novelty and for protein-specific reasoning. (4) Critic loop at test time, with all inputs as text (needs ~1M context).

Results: creativity tuning raised benchmark 43% to 47%. Benchmark: pass@1 on 40 enzymes (success = lower Rosetta energy); quantized 8B beat many larger LLMs (chart only). ProteinMPNN scored >70% but changed over half of residues; limited to 5 mutations Pro-1 stayed competitive. Critic loop: 71% pass after 3 iterations vs ~65% resampling alone (author expected more). Case study human carbonic anhydrase II (industrial carbon capture, heat instability): base model best proposal 8 point mutations; creative model, given two papers' abstracts, proposed an N-terminal glutamic-acid helix (inspired by "entropic bristle" idea); predicted Rosetta stability gain ~40% (base) vs ~9% (creative) per the post; structure checks suggested low flexibility and preserved fold.

Author-stated limitations: preview quality, sometimes nonsense; Rosetta is an imperfect proxy and the model may exploit REF2015; weak benchmark (any improvement counts, wide variance across splits up to 60%); many gains may be polar-to-nonpolar swaps; structure predictors handle point mutations poorly; no metalloproteins or de novo design; fabricated references likely; trained on enzymes. Did not work: secondary structure in prompt, non-binary rewards, GRPO on 70B, MCTS, rough docking-based activity reward. Next: synthesize and test in wet lab (top priority), automate literature integration, other rewards (binding, activity, toxicity/immunogenicity).

## Main points
- Reasoning LLM + physics-based reward (RL) can propose interpretable protein stabilizing edits.
- Everything is in silico; reward is a proxy (Rosetta) and may be gamed; no wet-lab validation.
- Small gains from creativity tuning (43% to 47%); critic loop 71%.
- Author's own list of caveats is long; this is explicitly a preview.

## So what for the salon
- Illustrates the verification gap: the reward is a computational proxy, not biological truth; wet-lab validation is the missing step.
- Works where a cheap simulator exists (protein stability); cancer lacks such a verifier, echoing Koller's objective-function point.
- Individual-scale, open-source work shows low barrier to experimenting with RL for bio, but not evidence of therapeutic impact.
