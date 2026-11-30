# Task 2 Output: Group Dossiers and Top 8

Date of work: 2026-11-30. Inputs: Plan.md, task1-output.md.

## 1. Summary
- I profiled the 12 longlisted groups using OpenAlex (publication lists from 2024-01-01), the arXiv API (abstract checks) and the RC Trust site (news, newsletters, job ads).
- **Google Scholar was not used and DBLP could not be used**: DBLP serves a bot-check page to this environment, and Semantic Scholar rate-limited me (HTTP 429). OpenAlex counts are **lower bounds** because author profiles are fragmented (for example Marx shows only 6 works and Zafar 11 although both publish at top venues). I verified key papers through the OpenAlex abstract record or the arXiv API. I did **not** open publisher pages.
- **Top 8 kept:** Neider, Zafar, Singh, Mayer, Wischnewski, Habernal, Köbis, Pauly.
- **Dropped:** Müller, Fokkema, Adilova, Marx, Overdorf (reasons in Section 3).
- **Two big finds for CARMA:**
  1. **Singh's group published "AI Safety Evaluations Need to Consider Cascading Effects"** (Neumann & Singh, IASEAI 2026). It introduces "the cascade" for AI supply chains, which is the closest concept to CARMA in the Center. Task 1 rated Singh 7th; I moved him up.
  2. **Zafar's group published "Lost in Delegation"** (arXiv 2611.16526, 12 Nov 2026), showing that LLM task delegation often does not help and can hurt. This is an agentic-systems failure paper from an intern-hosting group.
- **Neider** remains the strongest on reliability and verification, with temporal-causal and multi-agent RL papers and open postdoc posts in "formal methods, verification, and reliable AI". It is also the most technically demanding group for you.

## 2. Ranking table (all 12 longlisted groups)

Activity counts: OpenAlex records dated 2024-01-01 or later (includes preprints and datasets; lower bound). "GenAI-flagged" = records whose title or abstract matches LLM / generative / agent / chatbot keywords (a rough heuristic, with false positives).

| Rank | Group | Works 2024–26 (OpenAlex) | GenAI-flagged | GenAI activity (1–5) | Research activity (1–5) | Intern signals | CARMA fit | Keep? |
|---|---|---|---|---|---|---|---|---|
| 1 | Neider: Verification & Formal Guarantees of ML | 51 | 10 | 3 | 5 | Y (Reimann 2025, Mercier des Rochettes 2026) | **High** (temporal-causal RL, multi-agent RL, reliability agenda) | **Keep** |
| 2 | Zafar: AISOC | 11 (undercount) | 9 | 5 | 4 (high-impact venues) | Y (Upadhyay 2025, Datta 2026) | **High** (agent delegation failures, explanation faithfulness) | **Keep** |
| 3 | Singh: Compliant & Accountable Systems | 35 | 7 | 4 | 4 | Y (Zhang 2026) | **High** (cascade concept, audit) | **Keep** (promoted) |
| 4 | Mayer: Human-AI Interaction | 83 | 12 | 4 | 5 | unknown | Med (human-centred agents; user studies) | **Keep** |
| 5 | Wischnewski: Human Factors in AI Systems | 24 | 4 | 3 | 3 (new group) | unknown | Med–High (human oversight of agents) | **Keep** |
| 6 | Habernal: TrustHLT | 24 | 12 | 5 | 4 | Y (Filienko 2025) | Med (multi-agent MONETA; LLM faithfulness; privacy) | **Keep** |
| 7 | Köbis: HU[AM] | 62 | 16 | 4 | 5 | Y (Hanaveriesa 2026) | Med (delegation chains and accountability) | **Keep** |
| 8 | Pauly: Math. Statistics | 61 | 12 | 3 | 5 | Erasmus trainee only | Low–Med (statistical rigour for evaluating LLM behaviour) | **Keep** (8th place; see note) |
| 9 | Müller | 29 | 2 | 1–2 | 3 | unknown | Low | Drop (XAI strength, little GenAI; director role ended) |
| 10 | Krämer (profile only) | 68 | 7 | 3 | 4 | unknown | Low–Med | Drop (psychology of chatbot trust; Scientific Director with little capacity; not a CS fit) |
| 11 | Fokkema | 19 | 0 | 1 | 3 | unknown (new, 01.08.2026) | Low | Drop (no GenAI, interpretable trees) |
| 12 | Marx | 6 (undercount) | 0 | 2 | 4 | unknown | Low | Drop (causal discovery; foundation-model work is not LLM) |
| 13 | Adilova | 10 | 1 | 2 | 3 | unknown | Low | Drop (leaving for Cologne, news 22.09.2026) |
| 14 | Overdorf | 8 | 2 | 2 | 3 | unknown | Low | Drop (digital forensics and abuse; heavy sensitive-content domain) |

Note on slot 8: Pauly beat Müller, Krämer and Fokkema on GenAI activity (LLM bias and evaluation papers), not on CARMA fit. If you prefer a CS-only shortlist, Müller is the next group.

## 3. Reasons for the 5 drops (one line each)
- **Müller**: strong XAI and anomaly-detection record but 2 of 29 records touch GenAI; his page now lists him as ex-director (news 04.11.2025). Low odds of an LLM-agent project.
- **Fokkema**: new (01.08.2026), tree-based interpretable ML, 0 of 19 GenAI. Good for XAI methods, wrong for your profile.
- **Adilova**: leaving; only 1 GenAI-flagged paper, mostly deep-learning theory.
- **Marx**: causal discovery, in-context regression foundation models (arXiv 2610.29530) but no LLM or agent link; OpenAlex data is thin so this is the least certain drop.
- **Overdorf**: AI forensics and abuse-investigation topics (for example arXiv 2611.12100, 2608.14616); the domain and data ethics are heavy for a 90-day stay.

---

## 4. GROUP DOSSIERS (kept 8)

Each dossier: Focus · Key recent papers (verified where marked ✔) · Methods and tools · Datasets · GenAI activity · Intern signals · Open positions · **CARMA extension** · Blunt profile note.
✔ = abstract opened via OpenAlex or arXiv API on 2026-11-30.

### 4.1 Neider: Verification and Formal Guarantees of Machine Learning (TU Dortmund)
- **Focus:** "Practical tools to make AI safe, reliable, and trustworthy" via formal methods ([group page](https://rc-trust.ai/groups/verification-and-formal-guarantees-of-machine-learning)). A DFG project on AI for safer chemical processes (news 13.07.2026).
- **Key papers:**
  1. ✔ *Temporal-Causal Inference for Reinforcement Learning via Automata Learning*, Corazza et al., arXiv [2609.07461](https://arxiv.org/abs/2609.07461) (7 Sep 2026): learns a hidden-phase DFA with convergence proof.
  2. ✔ *Making Embodied AI Reliable: A Community Agenda from Testing to Formal Verification*, arXiv [2606.03593](https://arxiv.org/abs/2606.03593) (2 Jun 2026, Neider is co-author): reliability as a lifecycle problem across coupled components, compositional verification, runtime assurance.
  3. ✔ *Assuring Learning-Enabled CPS with Foundation Models: A Neuro-Symbolic Agenda*, arXiv [2610.39547](https://arxiv.org/abs/2610.39547) (29 Oct 2026).
  4. *Decentralizing Multi-agent Reinforcement Learning with Temporal Causal Information* (Corazza, Partovi Aria, Kim, Neider, Xu; 2025-10-03; [DOI](https://doi.org/10.1007/978-3-032-06106-5_5)). No abstract in OpenAlex, so only the title and authors are verified.
  5. ✔ *Using LLMs to Automate and Expedite RL with Reward Machines* (LARL-RM, ACC 2025, [DOI](https://doi.org/10.23919/acc63710.2025.11107701)): LLM-generated automata guide RL.
  Also: *NoBOOM* chemical-process anomaly datasets (NeurIPS 2025 datasets), *VeriFlow* (AAAI 2026), *Learning CTL and ATL formulas* (2024), *Scarlet* LTL learning (JOSS 2024).
- **Methods/tools:** automata learning (DFA, LTL/CTL/ATL), SAT/optimisation encodings, neural-network verification (eNNcode, IJCAI 2026), reward machines, temporal specification mining.
- **Datasets:** NoBOOM, a benchmark suite of neural anomaly detectors in distillation processes.
- **GenAI activity:** Med. LLMs appear as helpers (reward machines, code review at ICST 2025/2026, smart-contract verification at ICST 2025) and as verification targets (intern Alexis Mercier des Rochettes on LLM verification, Newsletter 2026-03; Ruhr Fellow on transformer verification, news 14.07.2026).
- **Intern signals:** Y: Reimann (safe RL, 2 months, 2025), Mercier des Rochettes (LLM verification). **Open positions:** two postdocs in "formal methods, verification, and reliable AI" (deadline 10 Mar 2026, so probably filled by now) ([news](https://rc-trust.ai/news/news-detail/three-opportunities-to-shape-trustworthy-research)); new PhD Paul Fink works on multi-agent systems and temporal logics (Newsletter 2026-06).
- **CARMA extension (my proposal):** model an agent pipeline's inter-agent messages as event traces and **learn a temporal-logic or automaton model of failure propagation** (the group's Scarlet / DFA learning stack), then root-cause by checking which learned property was violated first. This pairs CARMA's cascade tracing with their "temporal-causal inference" line. Possible 90-day outputs: a benchmark of agent traces with injected faults, and a comparison of CARMA against specification-mining attribution.
- **Blunt note:** the group is theory- and verification-heavy. You have no formal-methods publication. Your weakly-hard real-time contract work is relevant (weakly-hard (m,K) constraints are temporal specifications), but that is **my inference**, not something the group states. Brush up on LTL and automata learning before applying.

### 4.2 Zafar: Artificial Intelligence and Society, AISOC (Ruhr University Bochum)
- **Focus:** quantifying what LLMs understand, measuring and calibrating trust (bias, unfaithful explanations, hallucination), and the effect of inference acceleration on behaviour ([page](https://rc-trust.ai/groups/artificial-intelligence-and-society)).
- **Key papers:**
  1. ✔ *Lost in Delegation: Studying the Effectiveness of Task Orchestration in Generative Search*, Stojanovska, Kirsten, Swazinna, Zafar, arXiv [2611.16526](https://arxiv.org/abs/2611.16526) (12 Nov 2026): delegation to tools and other LLMs gives no consistent accuracy gain and can substantially hurt on post-cutoff tasks.
  2. ✔ *Can LLMs Explain Themselves Counterfactually?*, Dehghanighobadi, Fischer, Zafar, EMNLP 2025 ([DOI](https://doi.org/10.18653/v1/2025.emnlp-main.396)): self-generated counterfactual explanations are often poor.
  3. ✔ *Position is Power: System Prompts as a Mechanism of Bias in LLMs*, Neumann, Kirsten, Zafar, Singh, FAccT 2025 ([DOI](https://doi.org/10.1145/3715275.3732038)): layered system prompts add unaccounted side effects.
  4. *The Impact of Inference Acceleration on Bias of LLMs*, NAACL 2025 ([DOI](https://doi.org/10.18653/v1/2025.naacl-long.91)), and *Characterizing Web Search in the Age of Generative AI*, ACL Findings 2026 ([DOI](https://doi.org/10.18653/v1/2026.findings-acl.526)). Both from OpenAlex records; abstracts not read.
  5. *On Early Detection of Hallucinations in Factual QA*, KDD 2024 ([DOI](https://doi.org/10.1145/3637528.3671796)), 99 citations per OpenAlex.
- **Methods/tools:** large-scale behavioural evaluation of open and closed LLMs, controlled datasets with pre/post-cutoff splits, counterfactual probing.
- **GenAI activity:** very high (9 of 11 records flagged).
- **Intern signals:** Y (Upadhyay, May 2025, mentor PhD student Elisabeth Kirsten; Datta joined summer 2026). Mentors are PhD students, so an intern joins an existing thread.
- **CARMA extension:** *Lost in Delegation* shows orchestrators fail silently when they delegate. A CARMA-style analysis of **where in a delegation chain the error originates and cascades** would extend it directly. A second angle: **are LLM-generated root-cause explanations themselves faithful?** (their EMNLP 2025 work on self-explanation suggests they often are not).
- **Blunt note:** best match between "LLM agents + trustworthy evaluation + explanations" and an active intern pipeline. Weakness: CARMA is a method you built, whereas the group's style is large-scale empirical measurement. Be ready to show evaluation rigour (stat tests, multiple models, ablations).

### 4.3 Singh: Compliant & Accountable Systems (Univ. Duisburg-Essen)
- **Focus:** computer science and law; governance, audit, rights, privacy, safety and trust of data-driven technologies ([page](https://rc-trust.ai/groups/compliant-and-accountable-systems)).
- **Key papers:**
  1. ✔ *AI Safety Evaluations Need to Consider Cascading Effects*, Neumann & Singh, IASEAI 2026 ([DOI](https://doi.org/10.1609/iaseai.v2i1.43045)): introduces "the cascade" for compounding interactions among socio-technical components in the AI supply chain, identifies gaps in current auditing (using LLMs as the case study) and proposes research directions.
  2. ✔ *Who Does What? Archetypes of Roles Assigned to LLMs During Human-AI Decision-Making*, Chappidi, Singh, Krauze, CHI 2026 ([DOI](https://doi.org/10.1145/3772318.3791428)): 17 human-LLM archetypes, evaluated on clinical cases.
  3. ✔ *Position is Power* (FAccT 2025, see 4.2).
  4. *Who Controls the Conversation? User Perspectives on GenAI System Prompts*, CHI 2026 ([DOI](https://doi.org/10.1145/3772318.3791726)); *Prompt Governance?* FAccT 2026 ([DOI](https://doi.org/10.1145/3805689.3806763)). OpenAlex records only.
  5. ✔ *FraudBench: A Legal Evaluation of AI Deception*, arXiv [2611.12167](https://arxiv.org/abs/2611.12167): Singh is listed among authors by OpenAlex; I read only the abstract's first part, so **author list not fully verified**.
- **Methods/tools:** scoping reviews, thematic analysis, interviews and user studies, legal analysis, conceptual frameworks.
- **GenAI activity:** high on LLM governance, but mostly conceptual and qualitative; fewer ML experiments.
- **Intern signals:** Y (Alice Qian Zhang, summer 2026, Newsletter 2026-06). New hires: Agathe Balayn (AI supply chains and evaluation practices, news 08.09.2026), Lepakshi Venkatraman (PhD, 20.01.2026).
- **CARMA extension:** the cascade paper names cascading effects as an auditing gap and lists research directions but is a position paper. **Operationalise the cascade: build a tool that traces and reports cascades through a multi-agent LLM system, with an audit-style output.** This is the closest conceptual overlap with CARMA at the Center.
- **Blunt note:** their "cascade" is socio-technical (supply chain), not inter-agent message cascades; do not assume they want a technical RCA tool. Pitch it as evaluation methodology with a concrete audit artefact. Also read FAccT/CHI-style writing; their venues are HCI and policy, not NeurIPS.

### 4.4 Mayer: Human-AI Interaction, HAII (TU Dortmund)
- **Focus:** human-centred intelligent systems from AR/VR to robots ([page](https://rc-trust.ai/groups/human-ai-interaction)); large group (page lists 8 roles; 83 OpenAlex records).
- **Key papers (all from OpenAlex records):**
  1. *Significant Productivity Gains through Programming with LLMs*, PACM HCI 2024 ([DOI](https://doi.org/10.1145/3661145)), 154 citations.
  2. *Investigating LLM-Driven Curiosity in Human-Robot Interaction*, CHI 2025 ([DOI](https://doi.org/10.1145/3706598.3713923)).
  3. *Using Nonverbal Cues in Empathic Multi-Modal LLM-Driven Chatbots for Mental Health Support*, PACM HCI 2025 ([DOI](https://doi.org/10.1145/3743724)).
  4. *Evaluating Generative AI in the Lab: Methodological Challenges and Guidelines*, IUI 2026 ([DOI](https://doi.org/10.1145/3742413.3789065)).
  5. *AIKitchen: Rapid Prototyping Framework for Exploring Dynamic In-context Behavior of Smart Robotic…*, MuC 2026 ([DOI](https://doi.org/10.1145/3820253.3820269)).
  Also a CHI 2026 best paper: *Who controls AI conversations?* with PhD Anna Neumann (news 19.03.2026).
- **Methods/tools:** controlled user studies (AR/VR, robots, EEG), LLM-driven prototypes.
- **GenAI activity:** high but applied: LLM as an interface component.
- **Intern signals:** unknown (no documented intern). Group is growing (Fiona Lau, Aria Kalforian, Soumik Bhattacharjee). **Staff churn:** Liebers (agentic AI postdoc) left on 15.09.2026.
- **CARMA extension:** **user study of whether CARMA-style root-cause reports help people diagnose agent failures** (human trust in failure explanations). Tooling would be a dashboard prototype, not a new algorithm.
- **Blunt note:** you have no HCI or user-study experience in your profile; this is the biggest gap. Fix: read HAII's CHI/IUI papers and run a small pilot on your own CARMA output before applying.

### 4.5 Wischnewski: Human Factors in AI Systems (YIG, Univ. Duisburg-Essen)
- **Focus:** trust calibration, trust assessments, auditing (AI seals of trust), experimental psychology ([page](https://rc-trust.ai/groups/human-factors-in-ai-systems), [announcement](https://rc-trust.ai/news/news-detail/understanding-ai-through-the-human-factor)). Group started May 2026.
- **Key papers (OpenAlex records; ✔ where an abstract was read):**
  1. ✔ *Generative AI, LLMs, and their agentic framing in news media*, Nguyen & Wischnewski, AI & Society 2026 ([DOI](https://doi.org/10.1007/s00146-026-03070-1)).
  2. *Development and validation of the Trust in AI Scale (TAIS)*, J. Psychology and AI, Aug 2026 ([DOI](https://doi.org/10.1080/29974100.2026.2715475)), 19 citations.
  3. *Does How We Talk About LLMs Matter?*, CHI 2026 extended abstract ([DOI](https://doi.org/10.1145/3772363.3798547)).
  4. *Tool or Team-Mate?*, BritCHI 2026 with Ontrup (news 09.11.2026).
  5. *Beyond transparency: how real explanations, placebic explanations, and trust seals influence user trust*, J. Psychology and AI 2026 (with Krämer; [DOI](https://doi.org/10.1080/29974100.2026.2758023)).
- **Methods/tools:** survey and experimental designs, scale development.
- **GenAI activity:** Med, perception and trust studies of LLMs and agents.
- **Intern signals:** unknown (too new). A PhD researcher, **Sofiia Hutsal (from 1 Nov 2026), studies human oversight of AI agents** ([news](https://rc-trust.ai/news/news-detail/what-happens-to-human-oversight-when-ai-acts-more-and-more-independently)): "how fatigue, time pressure or excessive trust affect human oversight".
- **CARMA extension:** a **human-oversight experiment**: do root-cause explanations improve people's ability to catch and attribute agent failures, and do they calibrate trust? This directly fits the group's oversight and trust-calibration agenda.
- **Blunt note:** a psychology-driven group that "primarily relies on quantitative and empirical methods" with experiments. Your CS-only profile is weak here; you would be the technical partner supplying agent systems and failure data. Fix: show you can design a proper experiment (power analysis, pre-registration) or pair the project with a PhD mentor.

### 4.6 Habernal: Trustworthy Human Language Technologies, TrustHLT (Ruhr University Bochum)
- **Focus:** privacy-preserving NLP and legal NLP ([page](https://rc-trust.ai/groups/trustworthy-human-language-technologies)).
- **Key papers:**
  1. ✔ *MONETA: Multimodal Industry Classification through Geographic Information with Multi Agent Systems*, ACL 2026 long ([DOI](https://doi.org/10.18653/v1/2026.acl-long.674)): multimodal benchmark of 1,000 European businesses, text and geospatial sources.
  2. ✔ *What Drives an LLM's Legal Reasoning? Measuring Faithfulness at the Concept Level*, NLLP 2026 ([DOI](https://doi.org/10.18653/2026.nllp-1.26)).
  3. *Differentially-private text generation degrades output language quality*, arXiv [2509.11176](https://arxiv.org/abs/2509.11176) (OpenAlex record).
  4. *The Conundrum of Trustworthy Research on Attacking PII Removal Techniques*, Computational Linguistics 2026 ([DOI](https://doi.org/10.1162/coli.a.615)).
  5. *Contemporary LLMs struggle with extracting formal legal arguments*, NLLP 2025 ([DOI](https://doi.org/10.18653/v1/2025.nllp-1.20)).
- **Methods/tools:** differential privacy, synthetic text generation (including diffusion), LLM evaluation with expert annotation, multi-agent LLM pipelines (MONETA).
- **GenAI activity:** very high (12 of 24).
- **Intern signals:** Y (Filienko, privacy-preserving synthetic text, Sep 2025; weekly group activities, one-to-one mentoring with Habernal).
- **CARMA extension:** MONETA is a **multi-agent system**; a project could use CARMA to attribute errors in such pipelines (agent that fetched the wrong geo-source vs the classifier). Second angle: **privacy leakage cascading across agents** (a PII exposure in one agent propagating downstream).
- **Blunt note:** the group's identity is privacy and legal NLP, so a pure agent-reliability pitch needs to be framed in those domains. The ACL 2026 paper signals interest in multi-agent pipelines but it is a benchmark paper, not an agent-reliability study.

### 4.7 Köbis: Human Understanding of Machines and Algorithms, HU[AM] (Univ. Duisburg-Essen)
- **Focus:** how AI shapes human behaviour (cooperation, trust, ethics) via experiments, surveys and experience sampling ([page](https://rc-trust.ai/groups/human-understanding-of-machines-and-algorithms)).
- **Key papers:**
  1. ✔ *Delegation to artificial intelligence can increase dishonest behaviour*, Nature, 17 Sep 2025 ([DOI](https://doi.org/10.1038/s41586-025-09505-x)): principals delegating to machine agents request more cheating when they can use high-level goals; the abstract ties this to the rise of agentic AI.
  2. *Whistleblowers can contain the unethical externalities of human-AI delegation*, PNAS, July 2026 ([DOI](https://doi.org/10.1073/pnas.2536668123)).
  3. ✔ *Puppets or partners? Governing cyborg propaganda in the digital public square*, arXiv [2602.13088](https://arxiv.org/abs/2602.13088) (Köbis among authors).
  4. *Relationships in the age of AI* (synthetic relationships review), Computers in Human Behavior Reports 2026 ([DOI](https://doi.org/10.1016/j.chbr.2026.101181)).
  5. *Changing Tunes: A Longitudinal Study of Political Drift in LLMs* (SSRN 2026; co-authors include Pauly).
- **Methods/tools:** behavioural experiments with humans and with LLMs as participants (as in the Hanaveriesa intern project).
- **GenAI activity:** high, behavioural.
- **Intern signals:** Y (Hanaveriesa, strategic reasoning with LLMs, summer 2026; returning as PhD in Dec 2026). New hires: Carolina Gerli (AI in corruption, Horizon RESPOND), Iheb Dridi.
- **CARMA extension:** **delegation chains and responsibility**: when a multi-agent pipeline produces a harmful output, can an attribution method tell whether the root cause was a human instruction or an agent's compliance? Frames CARMA as an accountability instrument.
- **Blunt note:** the group is social-science-led (psychology, economics); a CS intern would need to run LLM agents as experimental participants. Your technical skill is an asset, but the pitch must be a behavioural research question.

### 4.8 Pauly: Mathematical Statistics and Applications in Industry (TU Dortmund)
- **Focus:** rigorous statistics, uncertainty quantification, resampling, functional data, medicine and industry applications ([page](https://rc-trust.ai/groups/mathematical-statistics-and-applications-in-industry)).
- **Key papers (OpenAlex records):**
  1. *Evaluating Biases in LLMs Over Time: A Framework With a GPT Case Study on Political…*, Applied Stochastic Models in Business and Industry, Mar 2026 ([DOI](https://doi.org/10.1002/asmb.70078)).
  2. *ChatGPT as a Tool for Biostatisticians*, Statistics in Medicine, Oct 2025 ([DOI](https://doi.org/10.1002/sim.70263)).
  3. *A Cautionary Tale About "Neutrally" Informative AI Tools Ahead of the 2025 Federal Elections in Germany*, 2025 ([DOI](https://doi.org/10.1007/978-3-032-08333-3_4)).
  4. *The Self-Perception and Political Biases of ChatGPT*, 2024, 243 citations ([DOI](https://doi.org/10.1155/2024/7115633)).
  5. *A Detailed Study on LLM Biases Concerning CSR and Green Supply Chains*, arXiv [2511.01840](https://arxiv.org/abs/2511.01840).
- **Methods/tools:** statistical frameworks for measuring LLM behaviour over time; most of the group's work is classical statistics.
- **GenAI activity:** Med, auditing LLM bias with statistics.
- **Intern signals:** Erasmus+ trainee Enes Ün (Newsletter 2026-06), which is a **different programme**, plus a thesis-student presence.
- **CARMA extension:** weak and indirect: a **statistical inference layer for failure attribution** (confidence intervals on attribution accuracy, significance across runs). Reasonable only as a methodological companion.
- **Blunt note:** kept only for GenAI evaluation and low competition. It is unlikely to be a natural host for agent systems; use it as a fallback or a co-supervision idea, not a primary.

---

## 5. Dossiers (dropped 5, short form)

| Group | Focus | 3 recent papers (OpenAlex) | Why dropped / what to remember |
|---|---|---|---|
| Müller | XAI, uncertainty, anomaly detection | *Trust and Uncertainties: Characterizing Trustworthy AI Systems Within a Multidimensional Theory of Trust*, Topoi, Nov 2025; *Unsupervised Symbolic Anomaly Detection*, 2026; *On the Efficient Explanation of Outlier Detection Ensembles Through Shapley Values*, PAKDD 2024 | Low GenAI. Profile: [rc-trust.ai](https://rc-trust.ai/about/scientists/emmanuel-mueller). Backup if you want a pure XAI host. |
| Fokkema | Interpretable tree ensembles, psychometrics | *Extending Explainable Ensemble Trees to Regression Contexts*, 2025; multilevel trees preprint, Feb 2026; RuleSHAP keynote (news 25.09.2026) | No LLM work, new group. |
| Adilova | DL theory: geometry and generalisation | *Fisher Information Flow in ANNs*, PRX 2025; *Flatness is Necessary, Neural Collapse is Not*, NeurIPS 2025; *Layer-wise Linear Mode Connectivity*, ICLR 2024 | Leaving for Cologne chair (news 22.09.2026). |
| Marx | Causal discovery and inference | *Residual-Based Causal Discovery via Pretrained In-Context Quantile Regression*, arXiv [2610.29530](https://arxiv.org/abs/2610.29530); *Exploiting Causal Graph Priors with Posterior Sampling for RL*, ICLR 2024; *On the Properties and Estimation of Pointwise Mutual Information Profiles*, TMLR 2025 | No LLM work; open PhD (news 14.10.2026) is on causal discovery. OpenAlex count is a clear undercount. |
| Overdorf | Online manipulation, AI forensics | *FALC: An Artifact-Centric Life Cycle Model and Research Agenda for AI Forensics*, arXiv [2611.12100](https://arxiv.org/abs/2611.12100); *Traces of Abuse: How Generative AI Impacts IBSA Investigations*, arXiv 2608.14616; *Characterizing and Detecting Propaganda-Spreading Accounts on Telegram*, 2024 | Sensitive-abuse content; a GenAI forensic angle exists but heavy ethics burden. |

## 6. Corrections to Task 1 (not edited there)
1. **Singh row**: Task 1 rated GenAI "Med" and MAR "Med–High". With the cascade paper, CHI 2026 LLM-roles paper and FAccT 2026 prompt-governance paper, **GenAI should be Med–High** and CARMA relevance **High**.
2. **Zafar row**: Task 1 marked Kirsten's "From Tool-Using LLMs to Orchestrated Agent Systems" talk as [UNVERIFIED] for AISOC. The arXiv paper 2611.16526 lists Kirsten with Zafar, so the AISOC link is **now supported** (the talk itself was still not opened).
3. **Habernal row**: MONETA is an **ACL 2026 long paper** whose title names multi-agent systems; Task 1 only said "multimodal verification".
4. **Mayer**: Task 1 listed Liebers as postdoc in the agentic-AI context; he left on 15.09.2026, so the agentic-AI postdoc slot may be empty.
5. Task 1 said Pauly hosted an Erasmus trainee; confirmed and unchanged.

## 7. Open questions / [UNVERIFIED]
- Scholar and DBLP coverage missing: counts and venues rest on OpenAlex and may omit papers (Zafar, Marx in particular).
- Several "key papers" are verified by OpenAlex record only; the full text of none of them has been read yet (that is Task 4's job).
- Whether Neider's group has any **agent-pipeline failure analysis** work: not found; their multi-agent paper (Decentralizing MARL) has no abstract in OpenAlex **[UNVERIFIED content]**.
- Whether Singh's group wants a technical cascade tool: unknown; their paper proposes research directions but I haven't read it fully (only the abstract).
- Neider's postdoc posts and Marx's PhD post are open positions, which does not mean spare supervision for interns.
- Whether an intern can be placed in a YIG (Wischnewski) is unknown; no YIG intern is documented.
- The FraudBench author list (Singh) was not fully verified.

## 8. Sources (opened 2026-11-30)
- RC Trust: group pages listed in task1-output.md; [Neider page](https://rc-trust.ai/groups/verification-and-formal-guarantees-of-machine-learning); [AISOC](https://rc-trust.ai/groups/artificial-intelligence-and-society); [Compliant & Accountable Systems](https://rc-trust.ai/groups/compliant-and-accountable-systems); [Wischnewski YIG announcement](https://rc-trust.ai/news/news-detail/understanding-ai-through-the-human-factor); [oversight news](https://rc-trust.ai/news/news-detail/what-happens-to-human-oversight-when-ai-acts-more-and-more-independently); [job calls](https://rc-trust.ai/news/news-detail/three-opportunities-to-shape-trustworthy-research); [Müller profile](https://rc-trust.ai/about/scientists/emmanuel-mueller); Newsletters 2026-03 and 2026-06.
- arXiv API records read: 2611.16526, 2609.07461, 2606.03593, 2610.39547, 2611.12167, 2602.13088. (arXiv IDs 2610.29530, 2611.12100, 2509.11176, 2511.01840 appear only in OpenAlex records.)
- OpenAlex (api.openalex.org): author and works queries for the 15 people, plus abstract lookups for the papers marked ✔; DOIs above are as returned by OpenAlex.
- Not usable: DBLP (bot check), Semantic Scholar (HTTP 429), Google Scholar (not attempted).

## 9. Handoff to Task 3
**Task 3 input:** the 8 groups below, in my provisional order, each with CARMA extension line and blunt note above.

1. Neider (verification; best technical CARMA link; hardest for your skills)
2. Zafar / AISOC (best fit of topic and intern history)
3. Singh (cascade concept = CARMA concept; conceptual and HCI style)
4. Habernal (multi-agent MONETA; LLM faithfulness)
5. Mayer (human-centred agents; user study)
6. Wischnewski (human oversight of agents; psychology experiments)
7. Köbis (delegation and accountability; behavioural)
8. Pauly (statistical LLM auditing; indirect)

**Ask the user at the start of Task 3** (the batch from Plan.md): your programming and ML stack, GPU/compute access, theory vs empirical preference, formal-methods and HCI/user-study background, topics to avoid, whether you can share CARMA code and results with a host, and what you can say about the weight-space programming paper.

**For Task 4 gap mining**, the first reading list is: Singh *cascading effects* (IASEAI 2026), Zafar *Lost in Delegation* (arXiv 2611.16526), Neider *Temporal-Causal Inference for RL* (2609.07461) and *Making Embodied AI Reliable* (2606.03593), Köbis *Delegation to AI* (Nature 2025), Habernal *MONETA* and *What Drives an LLM's Legal Reasoning*. Also run the literature check on failure attribution and root-cause analysis in LLM multi-agent systems (2025–2026), since CARMA's novelty depends on it.
