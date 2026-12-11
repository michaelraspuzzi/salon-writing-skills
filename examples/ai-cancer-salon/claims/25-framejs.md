# 25 - framejs (open web artifacts)

## URL / access status
- https://framejs.app : FULL TEXT (landing page, now with a fuller description).
- https://framejs.app/docs and https://framejs.app/gallery : FULL TEXT (summaries).
- Host-supplied sample frame https://framejs.app/j/019f29d58a0e76b1b859e9e2cf03c384 : only the shell text was captured ("Linked-views protein explorer", read-only, Share, Log in); the visualization itself is JavaScript-rendered and not visible to a text fetch. Its description comes from the gallery entry of the same title (inferred match; not confirmed that the gallery item is this exact frame ID).
- https://framesjs.app : BLOCKED (typo domain, DNS failure).
- Secondary (search): hunted.space, Product Hunt, Open Force Field meeting notes of 2026-06-15.

## Bibliographic details
framejs product page; creator/company not named on the landing page. Per a search summary, the developer has 20+ years in scientific workflows and the project is part of metapage.io (unverified).

## Extracted content
- What it is: AI-generated interactive web artifacts ("frames") that live at their own URL and can be embedded live with a single iframe in papers, docs, slides or LMS pages, unlike artifacts locked inside a chat app.
- How it works: a frame is a standalone HTML page; code and state live in the URL (no server copy, nothing to deploy); zoom, selections and parameters are saved to the link so an exact view can be shared. Publishing creates a content-addressed snapshot at a ?v=<sha256> URL meant to resolve permanently. Frames can pass inputs/outputs to one another (dashboards, pipelines), act as Jupyter or marimo widgets via a Python package (values sync both ways), and be created/edited by AI through an MCP connector for Claude or a coding-agent skill. Rendering runtime is MIT-licensed, URL format is documented, self-hostable. Free accounts; no account needed to open a frame.
- Sample frame, "Linked-views protein explorer" (per gallery): parses ubiquitin (PDB 1UBQ) in the browser; shows a 3D structure, a Ramachandran map, a C-alpha contact matrix and a B-factor track that share one residue selection, so hovering or clicking a residue highlights it in all panels; colour and contact-cutoff controls apply across panels.
- Other gallery examples: Torsion Drive Force-Field Explorer, Rosemary-alpha MM vs QM valence explorer, OpenFE ligand transformation network, atomic orbitals in 3D, plus non-molecular ones (teen mental health explorer, induction-heads training dashboard, 3D surface plot). The force-field and OpenFE items line up with the Open Force Field community notes.
- Secondary: core said to be open source; aim for durability "for decades"; Open Force Field notes (2026-06-15) say everything is currently stored indefinitely (not a guaranteed policy) and URLs change after small updates (the versioned ?v= URL is presumably the stable form; unconfirmed).
- No independent reviews or papers found.

## Main points
- A way to publish interactive, embeddable, versioned analysis views rather than static figures.
- The sample frame shows the pattern: coordinated views over a standard structure file, shareable as a link with state preserved.
- Open-science angle: citable versioned snapshots, MIT runtime, self-hosting, notebook integration.
- Early-stage; no named company, limited independent evidence of durability.

## So what for the salon
- Modest, indirect relevance. It does not address why AI hasn't cured cancer, but it speaks to how bio teams share results: interactive structure/biology views and an AI agent that builds them could cut the "results locked in PDFs" problem and aid reproducibility.
- Best framed as infrastructure for communicating and reproducing computational results (e.g., sharing a model's structure or perturbation outputs), not a scientific advance.
- Honest caveats: the example is a textbook protein (ubiquitin), not a disease finding; permanence rests on the vendor's promise plus the content-addressed design; confirm licensing beyond the runtime, durability and data privacy before recommending for sensitive or unpublished data.
