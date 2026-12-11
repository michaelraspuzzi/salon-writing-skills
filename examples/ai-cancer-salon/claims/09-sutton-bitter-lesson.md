# 09 - The Bitter Lesson (Rich Sutton)

## URL / access status
http://www.incompleteideas.net/IncIdeas/BitterLesson.html -- FULL TEXT. WebFetch failed (self-signed certificate error on both http/https); full text retrieved via curl -k from the original incompleteideas.net page. (A UT Austin PDF copy was unreadable via WebFetch.)

## Bibliographic details
- Title: The Bitter Lesson
- Author: Rich Sutton
- Venue: incompleteideas.net (personal site essay)
- Date: March 13, 2019

## Extracted content
Thesis: over 70 years of AI research, general methods that leverage computation win, by a large margin, driven by exponentially falling cost of compute (Moore's law generalization). Researchers tend to assume fixed compute and so build in human domain knowledge, which helps short term but, over a longer horizon, compute dominates. The two approaches compete for researcher time and commitment, and human-knowledge approaches complicate methods so they scale worse.

Examples: (1) Computer chess: deep search beat Kasparov in 1997; knowledge-based researchers dismissed brute force as not how people play. (2) Computer Go: same pattern about 20 years later; knowledge-based efforts proved irrelevant once search plus self-play-learned value functions were applied at scale. (3) Speech recognition: 1970s DARPA contest, statistical HMM methods beat methods encoding knowledge of words, phonemes, vocal tract; led to statistics/compute dominating NLP, then deep learning. (4) Computer vision: hand-designed edges, generalized cylinders, SIFT replaced by deep nets using only convolution and some invariances.

Four-part pattern: researchers build in knowledge; helps short term and is satisfying; plateaus and inhibits later progress; breakthroughs come from scaling search and learning, which leaves bitterness because it defeats the human-centric approach. Lessons: favor general methods that scale with compute (search and learning); the contents of minds/world are irredeemably complex, so build in only meta-methods that discover, not our discoveries.

## Main points
- Compute-scaled general methods (search and learning) beat hand-built domain knowledge in the long run.
- Human-knowledge approaches win short term, then plateau.
- Build systems that can discover, not systems that contain what we already know.
- Repeated across chess, Go, speech, vision.

## So what for the salon
- Frames the central tension: do bio founders encode mechanistic knowledge or scale learning with data/compute? Biology may differ because the bottleneck is data/feedback, not compute.
- The lesson depends on cheap, plentiful feedback (game wins, speech corpora). Koller's argument (reading 06) is that human biology lacks this, so scaling alone may not suffice.
- Useful provocation: which parts of a bio-AI stack are knowledge hand-built today and may be washed away by scale?
