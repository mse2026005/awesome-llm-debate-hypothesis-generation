# Awesome Single-LLM vs. Multi-Agent Debate for Scientific Hypothesis Generation

A curated, independently verified collection of research papers, datasets, tools, implementations, and learning resources on **single-LLM** and **multi-agent debate (MAD)** architectures for AI-assisted scientific hypothesis generation. This repository connects an AI-assisted research paper on the topic with a systematic citation-integrity audit of that paper, and extends both into a reusable, human-curated research resource.

## Contents
- [Overview](#overview)
- [AI-Assisted Research Paper](#ai-assisted-research-paper)
- [Citation Integrity Audit](#citation-integrity-audit)
- [Curated Research Papers](#curated-research-papers)
- [Datasets](#datasets)
- [Tools and Libraries](#tools-and-libraries)
- [GitHub Implementations](#github-implementations)
- [Tutorials and Learning Resources](#tutorials-and-learning-resources)
- [License](#license)

## Overview

Hypothesis generation — proposing testable explanatory claims from prior knowledge and observation — has become a target for LLM-assisted automation. Two architectural paradigms dominate current practice. **Single-LLM systems** produce candidate hypotheses from one model instance, often enhanced with chain-of-thought prompting, self-consistency sampling, retrieval augmentation, or tool use; they are cheap, easy to evaluate, and already competitive with early-career researchers on some novelty metrics. **Multi-agent debate (MAD) systems** instantiate several LLM agents — sometimes homogeneous, sometimes role-differentiated ("chemist," "critic," "principal investigator") — that propose, critique, and revise hypotheses over multiple rounds before a final answer is produced. MAD draws on AI-safety-via-debate theory and on empirical work showing debate improves factuality and reasoning on closed-form tasks (arithmetic, factual QA).

The key open problem this repository documents: hypothesis generation has **no single ground-truth answer**, unlike the benchmarks MAD was originally validated on. Novelty, plausibility, testability, and literature-groundedness trade off against each other, and recent controlled studies (Wynn et al., 2025) show that naively applied debate can *degrade* output quality through conformity and sycophancy rather than improve it. Domain systems such as Coscientist (single-orchestrator, chemistry), SciAgents and the Virtual Lab (multi-agent, materials/biomedicine), and the AI co-scientist (multi-agent, biomedicine) sit at different points on this spectrum, with the Virtual Lab and Coscientist both having produced experimentally validated results. The most credible current view, reflected in this collection, is that architecture choice should be driven by task stakes, compute budget, and the feasibility of downstream experimental validation — not by an assumption that more agents and debate rounds are inherently better.

## AI-Assisted Research Paper

[View Paper](paper/AI_Assisted_Research_Paper.pdf) — *Single LLM versus Multi-Agent Debate Systems for Scientific Hypothesis Generation*

A ~5,000-word AI-assisted literature review (generated with ChatGPT and Claude) surveying single-LLM and multi-agent debate paradigms for hypothesis generation, covering theoretical foundations (AI safety via debate, chain-of-thought, self-consistency), current systems (Coscientist, SciAgents, the Virtual Lab, AI co-scientist), and documented failure modes of debate (conformity, sycophancy, the "consistency illusion").

## Citation Integrity Audit

[View Audit](citation-audit/Citation_Integrity_Audit.pdf)

Before trusting any AI-generated reference in the paper above, a systematic 10-reference audit (Lab 1, sampled by fixed rule — first 3, last 3, and 4 evenly spaced from the 26-reference bibliography — not cherry-picked) was conducted against publisher records, PubMed, Crossref, and arXiv. Result: **Authenticity Score 80/100** — 2 of 10 sampled references were fully correct (Boiko et al. 2023; Lu et al. 2024), and 8 of 10 existed but carried at least one metadata error (usually a preprint year cited instead of the final peer-reviewed venue). No fabricated (D) or frankenstein (C) references were found in the sample.

**The single most serious finding:** the citation given as "Yang, C. et al. (2025), *ACM Computing Surveys*, DOI 10.1145/3815423" resolves to a real DOI and a real journal, but the title, author list, and year in the AI-generated paper do not match the actual publication at that DOI (verified as Herron, Lama, Bouknight & Ghosal, 2026). This is exactly the kind of plausible-but-wrong citation that a reader cannot catch without checking the identifier directly — the paper's own footnote acknowledging this is not a substitute for independent verification.

**Additional independent correction found during this repository build** (beyond the original Lab 1 audit): Du et al.'s "Improving Factuality and Reasoning in Language Models through Multiagent Debate" was recorded in the audit as published at *ICLR 2024*. Cross-checking PMLR and the ICML proceedings directly shows it was published at **ICML 2024** (PMLR 235:11733–11763), not ICLR. This is corrected in the [references list](references/references.md) below — a reminder that even a careful audit benefits from a second independent check.

Full worksheet (Parts A–H, plausibility predictions, scoring) is in [`citation-audit/Citation_Integrity_Audit.pdf`](citation-audit/Citation_Integrity_Audit.pdf).

## Curated Research Papers

24 references from the AI-generated paper's bibliography, independently re-verified against publisher/DOI/arXiv/PubMed records and corrected where the audit found errors. Full list with authors, venues, identifiers, and one-line relevance notes: **[references/references.md](references/references.md)**

Categories: Survey & Review Papers · Foundational Papers · Recent Research & Applications · Methods & Algorithms · Evaluation & Benchmarks

## Datasets

Three datasets relevant to evaluating hypothesis-generation and debate systems (this is a literature-review topic without a single canonical training dataset, so these are the benchmark/evaluation datasets the surveyed papers actually use): **[datasets/datasets.md](datasets/datasets.md)**

## Tools and Libraries

Five tools spanning multi-agent orchestration and citation verification: **[tools/tools.md](tools/tools.md)**

## GitHub Implementations

Five verified, actively maintained implementations of the systems and frameworks discussed in the paper: **[implementations/github-repositories.md](implementations/github-repositories.md)**

## Tutorials and Learning Resources

Five authoritative resources for learning the underlying frameworks and debate theory: **[tutorials/tutorials.md](tutorials/tutorials.md)**

## License

Repository content (README, curation, audit summaries) is released under the [MIT License](LICENSE). Linked third-party papers, datasets, and code retain their own original licenses — see each entry for details. No copyrighted paper PDFs other than the author's own AI-assisted paper and citation audit are hosted in this repository.
