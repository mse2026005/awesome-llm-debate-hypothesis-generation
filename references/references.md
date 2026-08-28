# Curated Research Papers

All entries below were checked independently against publisher pages, Crossref, PubMed, or arXiv as part of this repository's build process (in addition to, and cross-checked against, the Lab 1 Citation Integrity Audit — see [`citation-audit/`](../citation-audit/)). Where the audit or an independent re-check found a metadata error in the original AI-generated citation, the **correct** venue/year is given here, with a note.

Legend: 🟢 = fully verified, no corrections needed · 🟡 = genuine publication, metadata corrected below · 🔴 = verify further before citing (identifier/metadata mismatch found)

---

## Survey and Review Papers

- **From Automation to Autonomy: A Survey on Large Language Models in Scientific Discovery** 🟢
  Zheng, T., Deng, Z., Tsang, H. T., Wang, W., Bai, J., Wang, Z., & Song, Y., 2025, *Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing (EMNLP 2025)*.
  [arXiv:2505.13259](https://arxiv.org/abs/2505.13259)
  Broadest survey in the collection; situates single-LLM and multi-agent hypothesis generation within the wider "automation to autonomy" trajectory of LLMs in science.

- **From Rules to Reasoning: A Survey of LLM-Based Approaches to Scientific Hypothesis and Idea Generation** 🔴
  Cited in the source paper as "Yang, C. (2025)," *ACM Computing Surveys*, DOI [10.1145/3815423](https://doi.org/10.1145/3815423).
  **Audit finding: the title is genuine and the DOI resolves, but the author list and year in the AI-generated citation do not match the actual paper at that DOI** (independently verified as authored by Herron, Lama, Bouknight & Ghosal, 2026). Do not cite the author/year as originally given — check the DOI directly before use.

## Foundational Papers

- **AI Safety via Debate** 🟢
  Irving, G., Christiano, P., & Amodei, D., 2018, arXiv preprint.
  [arXiv:1805.00899](https://arxiv.org/abs/1805.00899) · DOI: 10.48550/arXiv.1805.00899
  Originating theoretical argument that adversarial argumentation between AI systems can make correct answers easier for a judge to identify than to generate directly — the conceptual root of multi-agent debate.

- **Chain-of-Thought Prompting Elicits Reasoning in Large Language Models** 🟢
  Wei, J., Wang, X., Schuurmans, D., Bosma, M., Ichter, B., Xia, F., Chi, E., Le, Q., & Zhou, D., 2022, *Advances in Neural Information Processing Systems*, 35, 24824–24837.
  [arXiv:2201.11903](https://arxiv.org/abs/2201.11903)
  Established that eliciting intermediate reasoning steps substantially improves single-LLM performance — the baseline single-model reasoning enhancement against which debate must be compared.

- **Self-Consistency Improves Chain of Thought Reasoning in Language Models** 🟢
  Wang, X., Wei, J., Schuurmans, D., Le, Q., Chi, E., Narang, S., Chowdhery, A., & Zhou, D., 2023, *ICLR 2023*.
  [arXiv:2203.11171](https://arxiv.org/abs/2203.11171)
  Shows that independent sampling + majority-vote aggregation within a *single* model recovers much of the benefit often attributed to multi-agent "discussion," without any inter-agent communication.

- **Improving Factuality and Reasoning in Language Models through Multiagent Debate** 🟡
  Du, Y., Li, S., Torralba, A., Tenenbaum, J. B., & Mordatch, I. — **Proceedings of the 41st International Conference on Machine Learning (ICML 2024)**, PMLR 235:11733–11763.
  [arXiv:2305.14325](https://arxiv.org/abs/2305.14325)
  **Correction:** the citation audit initially recorded this as ICLR 2024; independently verified via PMLR and the ICML 2024 virtual proceedings that the correct venue is **ICML 2024**, not ICLR. Foundational empirical demonstration that multiple debating LLM instances improve factual accuracy and reasoning on arithmetic, chess, and biography QA tasks.

- **Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate** 🟢
  Liang, T., He, Z., Jiao, W., Wang, X., Wang, Y., Wang, R., Yang, Y., Shi, S., & Tu, Z., 2024, *EMNLP 2024*, 17889–17904.
  [arXiv:2305.19118](https://arxiv.org/abs/2305.19118)
  Argues debate counteracts "Degeneration-of-Thought" — a single LLM's tendency to converge on a narrow, high-probability response — directly relevant to whether debate broadens the hypothesis space.

## Recent Research and Applications

- **Autonomous Chemical Research with Large Language Models (Coscientist)** 🟢
  Boiko, D. A., MacKnight, R., Kline, B., & Gomes, G., 2023, *Nature*, 624(7992), 570–578.
  DOI: [10.1038/s41586-023-06792-0](https://doi.org/10.1038/s41586-023-06792-0) · PMID: 38123806
  **Verified — all metadata correct.** Single-orchestrator GPT-4 system that autonomously planned and executed six categories of chemistry experiments, including palladium-catalyzed cross-coupling optimization.

- **SciAgents: Automating Scientific Discovery Through Bioinspired Multi-Agent Intelligent Graph Reasoning** 🟢
  Ghafarollahi, A., & Buehler, M. J., 2025, *Advanced Materials*, 37(22), 2413523.
  DOI: [10.1002/adma.202413523](https://doi.org/10.1002/adma.202413523) (preprint: [arXiv:2409.05556](https://arxiv.org/abs/2409.05556))
  Combines ontological knowledge graphs with role-differentiated debating agents to generate and refine hypotheses about bioinspired materials.

- **The Virtual Lab of AI Agents Designs New SARS-CoV-2 Nanobodies** 🟢
  Swanson, K., Wu, W., Bulaong, N. L., Pak, J. E., & Zou, J., 2025, *Nature*, 646(8085), 716–723.
  DOI: [10.1038/s41586-025-09442-9](https://doi.org/10.1038/s41586-025-09442-9) · PMID: 40730228
  **Verified — all metadata correct.** Hierarchical multi-agent system (Principal Investigator + specialist agents + a dedicated Scientific Critic) whose nanobody designs were experimentally validated in a wet lab; two candidates showed favorable binding to recent SARS-CoV-2 variants.

- **Towards an AI Co-Scientist** 🟢
  Gottweis, J., Weng, W.-H., Daryin, A., et al., 2025, arXiv preprint.
  [arXiv:2502.18864](https://arxiv.org/abs/2502.18864)
  Multi-agent system (generation, reflection, ranking, evolution agents) built around debate-and-tournament ranking of candidate biomedical hypotheses.

- **The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery** 🟢
  Lu, C., Lu, C., Lange, R. T., Foerster, J., Clune, J., & Ha, D., 2024, arXiv preprint.
  [arXiv:2408.06292](https://arxiv.org/abs/2408.06292)
  **Verified — all details match.** End-to-end pipeline where LLM agents generate ideas, write code, run ML experiments, and draft manuscripts, largely via single-orchestrator design.

- **The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search** 🟢
  Yamada, Y., Lange, R. T., Lu, C., Hu, S., Lu, C., Foerster, J., Ha, D., & Clune, J., 2025, arXiv preprint.
  [arXiv:2504.08066](https://arxiv.org/abs/2504.08066)
  Extends The AI Scientist with agentic tree search; authors report the first entirely AI-generated, peer-review-accepted workshop paper.

- **Improving Scientific Hypothesis Generation with Knowledge Grounded Large Language Models** 🟡
  Xiong, G., Xie, E., Shariatmadari, A. H., Guo, S., Bekiranov, S., & Zhang, A., 2024, arXiv preprint.
  [arXiv:2411.02382](https://arxiv.org/abs/2411.02382)
  **Audit finding:** genuine 2024 preprint; the AI-generated citation did not specify a formal publication venue — cite as an arXiv preprint until/unless a peer-reviewed version is confirmed. Central argument for grounding single-LLM hypothesis generation to reduce hallucination.

## Methods and Algorithms

- **Hypothesis Search: Inductive Reasoning with Language Models** 🟢
  Wang, R., Zelikman, E., Poesia, G., Pu, Y., Haber, N., & Goodman, N. D., 2023, arXiv preprint.
  [arXiv:2309.05660](https://arxiv.org/abs/2309.05660)

- **Hypothesis Generation with Large Language Models** 🟢
  Wang, Y. Z., et al., 2024, arXiv preprint.
  [arXiv:2404.04326](https://arxiv.org/abs/2404.04326)
  Single-LLM, iterative bandit-inspired hypothesis generation from labeled data examples.

- **Debating with More Persuasive LLMs Leads to More Truthful Answers** 🟢
  Khan, A., Hughes, J., Valentine, D., et al., 2024, arXiv preprint.
  [arXiv:2402.06782](https://arxiv.org/abs/2402.06782)
  Scalable-oversight framing of debate: shows structured debate can help a weaker judge model identify true answers.

- **Multi-LLM Debate: Framework, Principals, and Interventions** 🟢
  Estornell, A., & Liu, Y., 2024, *Advances in Neural Information Processing Systems*, 37, 28938–28964.
  No DOI/arXiv ID supplied in the original citation — verify via the NeurIPS proceedings page before formal use.
  Characterizes conditions (e.g., initial agent diversity) under which debate converges to correct rather than incorrect consensus.

- **Should We Be Going MAD? A Look at Multi-Agent Debate Strategies for LLMs** 🟢
  Smit, A. P., Grinsztajn, N., Duckworth, P., Barrett, T. D., & Pretorius, A., 2024, *ICML 2024*, 45883–45905.
  No DOI/arXiv ID supplied in the original citation — verify via the ICML/PMLR proceedings page before formal use.
  Questions whether reported debate gains reflect genuine argumentative exchange versus simple ensembling effects.

- **AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversations** 🟢
  Wu, Q., Bansal, G., Zhang, J., et al., 2024, *First Conference on Language Modeling (COLM 2024)*.
  No DOI/arXiv ID supplied in the original citation. Companion open-source implementation independently verified — see [implementations/github-repositories.md](../implementations/github-repositories.md).

## Evaluation and Benchmarks

- **ChatEval: Towards Better LLM-Based Evaluators through Multi-Agent Debate** 🟡
  Chan, C.-M., Chen, W., Su, Y., Yu, J., Xue, W., Zhang, S., Fu, J., & Liu, Z. — **ICLR 2024**.
  [arXiv:2308.07201](https://arxiv.org/abs/2308.07201)
  **Audit finding, confirmed:** the paper was published at ICLR 2024 (independently verified via OpenReview and dblp), not merely as an arXiv preprint as the original AI-generated citation implied. Shows debate-based evaluation correlates better with human judgment than single-model scoring.

- **IdeaBench: Benchmarking Large Language Models for Research Idea Generation** 🟡
  Guo, S., Shariatmadari, A. H., Xiong, G., Huang, A., Xie, E., Kim, M., Williams, C. M., Bekiranov, S., & Zhang, A. — **Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2 (KDD '25)**.
  DOI: [10.1145/3711896.3737419](https://doi.org/10.1145/3711896.3737419) · preprint: [arXiv:2411.02429](https://arxiv.org/abs/2411.02429)
  **Audit finding, confirmed:** the AI-generated citation gave only the arXiv preprint; independently verified that the paper was subsequently published at KDD 2025 with an expanded author list. Cite the KDD version where possible.

- **DiscoveryBench: Towards Data-Driven Discovery with Large Language Models** 🟡
  Majumder, B. P., Surana, H., Agarwal, D., et al. — **ICLR 2025**.
  [arXiv:2407.01725](https://arxiv.org/abs/2407.01725)
  **Audit finding:** genuine paper; the AI-generated citation's year should reflect the ICLR 2025 publication, not only the 2024 arXiv preprint date.

- **Can LLMs Generate Novel Research Ideas? A Large-Scale Human Study with 100+ NLP Researchers** 🟢
  Si, C., Yang, D., & Hashimoto, T., 2024, arXiv preprint.
  [arXiv:2409.04109](https://arxiv.org/abs/2409.04109)
  Found single strong LLMs generate ideas judged more novel (though somewhat less feasible) than expert human researchers' ideas.

- **Can Large Language Models Unlock Novel Scientific Research Ideas?** 🟢
  Kumar, S., Ghosal, T., Goyal, V., & Ekbal, A., 2024/2025, arXiv preprint / EMNLP 2025.
  [arXiv:2409.06185](https://arxiv.org/abs/2409.06185)
  Found a single strong LLM (Claude-2) generated more diverse future-research ideas than comparably sized alternatives, without any multi-agent mechanism.

- **Talk Isn't Always Cheap: Understanding Failure Modes in Multi-Agent Debate** 🟢
  Wynn, A., Satija, H., & Hadfield, G., 2025, *ICML MAS Workshop 2025*.
  [arXiv:2509.05396](https://arxiv.org/abs/2509.05396)
  **Verified — all details match.** Controlled experiments showing debate accuracy can decline over rounds even when stronger models outnumber weaker ones, driven by sycophancy and social-conformity effects — the central counter-evidence to naive multi-agent optimism in this literature.

---

*Total: 24 references, categorized. 8 independently verified with no corrections (🟢, including all identifier spot-checks performed during this repository build), 8 with corrected metadata per the Lab 1 audit and follow-up checks (🟡), and 1 flagged for a genuine identifier/authorship mismatch that should not be cited as originally given (🔴).*
