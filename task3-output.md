# Task 3 Output: Alignment Scoring

Date of work: 2026-12-01. Inputs: Plan.md, task1-output.md, task2-output.md, your answers below.

## 1. Summary
- I scored the 8 groups on the six-criterion rubric (100 points). **Top 4: Zafar (89), Singh (79), Habernal (76), Neider (75).** Next are Köbis (64), Wischnewski (63), Mayer (61) and Pauly (49).
- **Sensitivity:** shifting any one weight by ±5 points never changes the *set* of the top 4. It does swap Habernal and Neider for 3rd/4th place in several scenarios, because they differ by only 1 point (treat them as tied).
- **New evidence that changed the "open gap" scores:** failure attribution for LLM multi-agent systems is a **crowded subfield** (at least 12 arXiv papers from 2025–2026, starting with Who&When at ICML 2025). Several are close to CARMA, including a 2026 paper literally titled "Cascade Failure Attribution for Multi-Agent Systems". So a pure "better attribution method" project would score low on novelty. Gaps that extend CARMA (faithfulness, human trust, auditing, formal specs) score higher. Task 4 must check this carefully.
- All scores are my judgment from the evidence in Tasks 1–2. They are not measurements.

## 2. Your answers and my assumptions

| Question | Your answer | How I used it |
|---|---|---|
| Working-level skills | LLM fine-tuning / PyTorch, LLM agent frameworks, user studies / statistics, formal methods / temporal logic (all four) | Skill-fit scores assume these are true. Task 2 noted you have no formal-methods or HCI **publication**, so I scored formal and HCI fit below the maximum. If any claim is overstated, tell me and I'll re-score. |
| Compute | Not sure | Feasibility assumes host-provided compute and API-based experiments; no group got credit for heavy training. |
| Style | Empirical / systems | Favours Zafar, Habernal, Singh (empirical or evaluation work) and penalises Neider's theory-heavy parts slightly. |
| CARMA sharing | Results and write-up only (no code) | The pitch can cite CARMA results; any project that needs your code must be rebuilt in the host's setting. Feasibility reflects this a little. |
| Enrolled at RUB / TU Dortmund / UDE? | **Not answered** | I assumed **not enrolled**. If you are, you are ineligible. |
| Topics to avoid | **Not answered** | I assumed none. |
| Weight-space programming paper | **Not answered** | Counted only as modest evidence of LLM training skill. Nothing else rests on it. |

## 3. Literature check behind the "open gap" scores (arXiv API, 2026-12-01)
Searches: `failure attribution` + agents + LLM; `root cause analysis` + multi-agent + LLM; `cascading failures` + agents + LLM. Titles below were returned by arXiv, and I read the abstracts of the four marked ✔.

| Paper | Date | Relevance to CARMA |
|---|---|---|
| ✔ [Which Agent Causes Task Failures and When? (Who&When)](https://arxiv.org/abs/2505.00212) | Apr 2025 | Founded the area; best method 53.5% agent accuracy, 14.2% step accuracy |
| ✔ [AgentTrace: Causal Graph Tracing for RCA in Deployed Multi-Agent Systems](https://arxiv.org/abs/2603.14688) | Mar 2026 | Causal graphs from logs, backward tracing, explicitly cites **cascading effects**; the closest overlap |
| ✔ [Cascade Failure Attribution for Multi-Agent Systems (DuoTrace)](https://arxiv.org/abs/2608.29646) | Aug 2026 | Detect-before-attribute filter for LLM attribution; despite the title it is an anomaly-detection filter, not cascade modelling |
| ✔ [Seeing the Whole Elephant (TraceElephant benchmark)](https://arxiv.org/abs/2604.22708) | Apr 2026 | Benchmark with full execution traces |
| [DeFA](https://arxiv.org/abs/2610.01256), [VerifyMAS](https://arxiv.org/abs/2605.17467), [StepFinder](https://arxiv.org/abs/2606.03467), [Adaptive Influence Graphs](https://arxiv.org/abs/2608.24361), [GNN attribution](https://arxiv.org/abs/2608.18575), [mechanistic study](https://arxiv.org/abs/2610.28811), [HPFA](https://arxiv.org/abs/2608.02026), [no-label attribution](https://arxiv.org/abs/2610.13105), [multi-perspective benchmark](https://arxiv.org/abs/2603.25001) | Mar–Oct 2026 | Titles and dates only (abstracts not read) |
| [CASPIAN: attribution of cascade attacks in MAS](https://arxiv.org/abs/2605.19240) | May 2026 | Title only; security angle |

**Consequence:** CARMA's value now depends on what it does that these do not. I don't know that (the brief says only "tracing how failures cascade between agents and finding the root cause"). **I need your answer on this before Task 4** (see Section 8).

## 4. ALIGNMENT MATRIX (sorted by total)

| Rank | Group | Interest (25) | GenAI output (20) | Open gap (15) | Feasibility 90d (15) | Skill fit (15) | Intern signals (10) | **Total /100** |
|---|---|---|---|---|---|---|---|---|
| 1 | Zafar (AISOC), Bochum | 23 | 19 | 12 | 13 | 13 | 9 | **89** |
| 2 | Singh (Compliant & Accountable Systems), Duisburg-Essen | 22 | 14 | 14 | 11 | 11 | 7 | **79** |
| 3 | Habernal (TrustHLT), Bochum | 17 | 19 | 9 | 11 | 11 | 9 | **76** |
| 4 | Neider (Verification & Formal Guarantees), Dortmund | 21 | 12 | 12 | 10 | 11 | 9 | **75** |
| 5 | Köbis (HU[AM]), Duisburg-Essen | 14 | 15 | 9 | 10 | 8 | 8 | 64 |
| 6 | Wischnewski (Human Factors in AI Systems, YIG), Duisburg-Essen | 20 | 11 | 12 | 9 | 8 | 3 | 63 |
| 7 | Mayer (HAII), Dortmund | 16 | 15 | 9 | 9 | 9 | 3 | 61 |
| 8 | Pauly (Math. Statistics), Dortmund | 10 | 12 | 6 | 9 | 9 | 3 | 49 |

### Justifications (one line per score)

**Zafar (89)**
- Interest 23: LLM evaluation, faithful explanations and trust calibration match your LLM/XAI/reliability interests, and "Lost in Delegation" ([arXiv 2611.16526](https://arxiv.org/abs/2611.16526)) is an agent-failure paper. −2 for no formal or multi-agent-systems framing.
- GenAI 19: 9 of 11 OpenAlex records are LLM work (EMNLP 2025, NAACL 2025, FAccT 2025, ACL Findings 2026). −1 only because the count is small.
- Gap 12: delegation failures and self-explanation faithfulness are fresh and unsolved, but the attribution side is crowded (Section 3).
- Feasibility 13: API-based empirical evaluation fits 90 days; compute unknown.
- Skill fit 13: your LLM, agent and statistics skills match their style; no code sharing slightly limits direct reuse of CARMA.
- Interns 9: Upadhyay (May 2025) and Datta (summer 2026) documented, mentored by a PhD student.

**Singh (79)**
- Interest 22: the cascade concept is the closest idea to CARMA in the Center ([IASEAI 2026](https://doi.org/10.1609/iaseai.v2i1.43045)); −3 because it is audit and governance oriented, not XAI.
- GenAI 14: LLM-centred (CHI 2026, FAccT 2025/2026) but largely qualitative, so fewer ML experiments.
- Gap 14: the paper itself lists unaddressed research directions on assessing cascades; operationalising them is plausibly open (abstract read, full text not yet).
- Feasibility 11: a tooling-plus-evaluation scope is doable, but a conceptual project can sprawl, and you have no law/policy training.
- Skill fit 11: your agent-building and user-study skills fit; the writing and venues (FAccT, CHI, IASEAI) are new to you.
- Interns 7: one documented (Alice Qian Zhang, 2026) and new hires, but fewer past cases than Zafar.

**Habernal (76)**
- Interest 17: LLM faithfulness and a multi-agent benchmark (MONETA, ACL 2026) are relevant, but the main themes (privacy, legal NLP) are not your stated interests.
- GenAI 19: 12 of 24 records are LLM work at top NLP venues.
- Gap 9: a CARMA-style agent-reliability project would have to be framed inside privacy or legal NLP; no direct hook found.
- Feasibility 11: empirical LLM work with expert annotation is realistic; differential-privacy background would be new.
- Skill fit 11: strong on LLM/PyTorch, no privacy-ML experience.
- Interns 9: Filienko (Sep 2025) described close one-to-one mentoring and weekly group involvement.

**Neider (75)**
- Interest 21: reliability and verification are your stated interests, and the group has temporal-causal and multi-agent RL papers ([2609.07461](https://arxiv.org/abs/2609.07461), [MARL paper](https://doi.org/10.1007/978-3-032-06106-5_5)); −4 because it is formal rather than empirical.
- GenAI 12: LLMs appear as helpers or verification targets, not as the core research theme.
- Gap 12: formal specifications for LLM agent pipelines look underexplored in the group's output, but I haven't confirmed that in the wider literature (Task 4).
- Feasibility 10: the theory is steep for 90 days; data-driven automata learning on agent traces is realistic but ambitious.
- Skill fit 11: you report formal-methods skill and have a weakly-hard real-time project, but no formal-methods publication.
- Interns 9: Reimann (2025) and Mercier des Rochettes (2026, LLM verification) documented.

**Köbis (64)**
- Interest 14: delegation to AI agents and accountability matter, but the work is behavioural and not about XAI or failure analysis.
- GenAI 15: Nature 2025 paper on AI delegation and dishonesty, plus LLM-as-participant studies.
- Gap 9: delegation and responsibility questions are open but are social-science questions.
- Feasibility 10: Hanaveriesa did an LLM-as-participant project in one summer, so experiments are feasible.
- Skill fit 8: your user-study and agent skills help, but the group is psychology and economics led.
- Interns 8: Hanaveriesa (2026), who is returning as a PhD; strong conversion signal.

**Wischnewski (63)**
- Interest 20: human oversight of AI agents and trust calibration fit your interests, and a PhD hired 1 Nov 2026 works on it ([news](https://rc-trust.ai/news/news-detail/what-happens-to-human-oversight-when-ai-acts-more-and-more-independently)).
- GenAI 11: perception studies of LLMs, few technical LLM papers.
- Gap 12: oversight of autonomous agents is new and under-studied, but I haven't checked prior art.
- Feasibility 9: a human-subject study including ethics approval is tight in 90 days; the group started in May 2026 and is small.
- Skill fit 8: psychology-led and experimental; you would be the technical partner.
- Interns 3: no documented intern; group too new.

**Mayer (61)**
- Interest 16: human trust in agent-failure explanations is a good angle, but the group is mainly HCI engineering.
- GenAI 15: many LLM-interface papers (12 of 83 flagged) but applied.
- Gap 9: plausible, but it would be one of many HCI studies.
- Feasibility 9: user studies plus ethics approval in a large, busy group.
- Skill fit 9: user-study skill claimed; no HCI publication.
- Interns 3: no documented intern; the agentic-AI postdoc left on 15.09.2026.

**Pauly (49)**
- Interest 10: statistical LLM auditing is peripheral to your interests.
- GenAI 12: LLM bias studies (Applied Stochastic Models 2026, Statistics in Medicine 2025).
- Gap 6: a statistical-inference layer for attribution is a nice add-on, not a gap.
- Feasibility 9: methods work is feasible but only loosely connected to CARMA.
- Skill fit 9: your statistics skill fits; the group is classical statistics.
- Interns 3: only an Erasmus trainee, which is a different programme.

## 5. Sensitivity check (weights ±5, others rescaled proportionally to keep the sum at 100)

| Weight changed | Shift | Top 4 (set) | Order change |
|---|---|---|---|
| Interest | +5 | unchanged | Neider overtakes Habernal (3rd/4th swap) |
| Interest | −5 | unchanged | none |
| GenAI output | +5 | unchanged | none |
| GenAI output | −5 | unchanged | Neider overtakes Habernal |
| Open gap | +5 | unchanged | Neider overtakes Habernal |
| Open gap | −5 | unchanged | none |
| Feasibility | ±5 | unchanged | none |
| Skill fit | ±5 | unchanged | none |
| Intern signals | +5 / −5 | unchanged | none |

**Answer:** the top 4 does not change under ±5 on any single weight. Zafar stays first in all 12 scenarios and Singh stays second. **Habernal and Neider are effectively tied** (76 vs 75; they swap in 3 of 12 scenarios). 5th place is at least 9 points behind 4th in every scenario (Köbis or Wischnewski).
Limit of this test: it varies weights, not my subjective scores. For example, if your formal-methods skill is weaker than you reported (skill fit 11 → 7), Neider falls to about 71 and is still above Köbis (64).

## 6. Blunt notes: where your profile is weak, and what would fix it

| Group | Weak spot | What would fix it |
|---|---|---|
| Zafar | CARMA is a method, while the group does large-scale empirical measurement; and your CARMA novelty is under pressure (Section 3) | Show a clean evaluation of CARMA on an existing benchmark (for example Who&When) with several models |
| Singh | The group works in socio-technical and legal framing; no policy or HCI publication on your side | Read their cascade paper in full and write a one-page mapping of CARMA onto the "cascade" concept |
| Habernal | No NLP-privacy or legal-NLP background; no clear CARMA hook | Only pick if you can pose an agent-reliability question inside their domains (for example faithfulness of multi-agent legal pipelines) |
| Neider | No formal-methods publication; the group works with proofs and automata | Brush up on LTL, automata learning, reward machines; frame your weakly-hard project as a temporal-specification result |
| Köbis / Wischnewski / Mayer | You would be the only technical person; ethics approvals and participant recruitment take time | Prepare a pilot-ready study design and a validated measurement scale; pair with a mentor |
| All | CARMA is unpublished, with no stated difference from AgentTrace, DuoTrace and others | Decide the venue and put a preprint on arXiv before applying, if your supervisor agrees |

## 7. Corrections and notes relative to earlier files
- **No correction of earlier facts.** Task 2's provisional order (Neider first) differs from this scoring (Zafar first); that is a change of judgment after the literature check, not an error.
- Task 2 called Singh's cascade paper the closest concept to CARMA "in the Center". That still holds, but **outside the Center** CARMA has closer neighbours (Section 3).
- Neider's MARL paper still has no abstract; its relevance is based on the title and authors only.

## 8. Open questions / [UNVERIFIED]
1. **CARMA's distinguishing contribution** compared with AgentTrace, DuoTrace and Who&When follow-ups. Please tell me: does it model cascades explicitly, what benchmark did you evaluate on, and what is the headline result? (Needed for Task 4's gap check and for Task 6's pitch.)
2. Are you enrolled at Bochum, Dortmund or Duisburg-Essen? (eligibility)
3. Your skill claims are self-reported; I did not verify them.
4. Compute and venue for CARMA are undecided.
5. Singh's cascade paper and Zafar's delegation paper: I read the abstracts only.
6. Scores are judgment; groups with new hires (Singh, Wischnewski) may change quickly.

## 9. Sources (opened 2026-12-01)
- arXiv API (abstracts read): 2505.00212, 2603.14688, 2608.29646, 2604.22708. Titles only (search results): 2610.01256, 2605.17467, 2606.03467, 2608.24361, 2608.18575, 2610.28811, 2608.02026, 2610.13105, 2603.25001, 2605.19240.
- Evidence used from Task 2 sources: [Zafar paper](https://arxiv.org/abs/2611.16526), [Singh cascade paper](https://doi.org/10.1609/iaseai.v2i1.43045), [Neider temporal-causal RL](https://arxiv.org/abs/2609.07461), [Hutsal oversight news](https://rc-trust.ai/news/news-detail/what-happens-to-human-oversight-when-ai-acts-more-and-more-independently), [Newsletter 2026-06](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_06_small.pdf).
- Scoring and sensitivity script: run locally in the scratchpad; not a source.

## 10. Handoff to Task 4
- **Top 4 for gap mining:** Zafar (AISOC), Singh (Accountable Systems), Habernal (TrustHLT), Neider (Verification). Keep Köbis and Wischnewski as reserves for a human-oversight or delegation-accountability gap if one of the four yields too few gaps.
- **Reading list (3–5 papers each; full text):**
  - Zafar: Lost in Delegation (2611.16526); Can LLMs Explain Themselves Counterfactually? (EMNLP 2025); Position is Power (FAccT 2025); Impact of Inference Acceleration on Bias (NAACL 2025).
  - Singh: AI Safety Evaluations Need to Consider Cascading Effects (IASEAI 2026); Who Does What? (CHI 2026); Position is Power; Who Controls the Conversation? (CHI 2026); Prompt Governance? (FAccT 2026).
  - Habernal: MONETA (ACL 2026); What Drives an LLM's Legal Reasoning? (NLLP 2026); Differentially-private text generation degrades output language quality (arXiv 2509.11176); Conundrum of Trustworthy Research on Attacking PII Removal (CL 2026).
  - Neider: Temporal-Causal Inference for RL (2609.07461); Making Embodied AI Reliable (2606.03593); Assuring Learning-Enabled CPS with Foundation Models (2610.39547); Decentralizing MARL with Temporal Causal Information; Using LLMs to Automate RL with Reward Machines.
- **Rule for Task 4:** every gap that touches failure attribution must be checked against the papers in Section 3 and reported with the closest prior work.
- **Plan reminder:** Task 4 outputs 10–15 gaps in the GAP REGISTER (Gap | Group | Evidence | Still open? | Link to GenAI / multi-agent / CARMA | Novelty 1–5).

---

# ADDENDUM (2026-12-01): your answers and the CARMA paper
This addendum was added to Task 3 after you replied with the open items and attached the paper. The body above is unchanged; where this addendum conflicts with it, **this addendum wins**.

## A1. Answers received

| Item | Your answer | Effect |
|---|---|---|
| Enrollment | FAST-NUCES Islamabad | **Eligible**: not enrolled at Bochum, Dortmund or Duisburg-Essen. My assumption in Section 2 was right. |
| Topics to avoid | None | No change. |
| Weight-space paper | "I haven't written any weight space paper yet." | **Correction to the brief**, which said you were co-authoring one targeting NeurIPS. I will **not** cite it in any pitch or form text. Task 3 had only counted it as modest evidence of LLM skill, so scores don't move. |
| CARMA | Paper attached (14 pages, single author, not submitted to a venue) | Read in full; see A2. |

## A2. What CARMA actually is (from the PDF)
Title: *CARMA: Candidate-based Attribution of Root Failures in LLM Multi-Agent Systems*, M. U. Farooq, FAST-NUCES (page 1).

- **Acronym correction.** The brief called it "Cascade-Aware Root Cause Analysis". In the paper, CARMA = *Candidate-based Attribution of Root failures in Multi-Agent systems*, and "Cascade-Aware" appears only in one component (CARR, *Cascade-Aware Root Resolution*). I had been describing it as a cascade-tracing method. **That description was wrong.** The core is an evaluation protocol plus a candidate-scoring method.
- **Parts:** (1) a controlled reproduction of the Who&When All-at-Once judge (52.4% agent / 14.3% step vs published 54.3% / 12.5%); (2) **DCS**, one LLM call returning a scored list of candidate error steps over a numbered log; (3) **CARR**, a deterministic re-ranker using an artifact-provenance graph; (4) **CARMA-Cascade**, Who&When logs with one injected later error.
- **Main results** (Tables VI–X): DCS raises strict step accuracy from 14.3% to 40.5% on 126 logs (ministral-14b). But numbering the log alone gives +16.7 of those points, and DCS's remaining gain over numbered All-at-Once is **not significant for the stronger judge** (+9.5, p = 0.065). Clearest benefit: resistance to a distracting later error (injected step chosen in 5.4% of logs vs 45.9% for numbered All-at-Once). On long hand-crafted logs, all methods sit near 3.5–5.3% step accuracy.
- **Negative result:** CARR never changes DCS's top-1, because the judge's probabilities are over-confident (calibration error 0.38). Flattening the probabilities does not help either.
- **Setup:** Mistral models via a free API tier, no GPU, Python standard library, pre-registration file, paired bootstrap and McNemar tests, Holm correction, a run-to-run variability check (15 of 20 predictions repeat).
- **Stated future work (page 13):** calibrate DCS probabilities or give provenance to the judge before it scores; evaluate on longer, naturally multi-error traces with stronger judges and several runs; test the candidate list as a rollback schedule in a system that can re-execute.
- **Repository:** the abstract names `github.com/umarfarooq478/traid-mas` for code, data and results. You told me earlier you could share "results and write-up only". **Please confirm which is true.** I have not opened that repository (it is outside this session's scope).

## A3. Blunt assessment of CARMA as your hook
**Strengths:** unusually careful for a course project: it reproduces a published baseline, finds an indexing artefact in the official protocol (the judge never predicts step 0, where 20 of 126 decisive errors lie), controls for numbering, reports a negative result honestly, and pre-registers its hyperparameters. That is the style of Zafar's and Singh's groups.
**Weaknesses a host will notice:**
1. The headline method gain is mostly numbering; DCS beyond numbering is not significant for the stronger judge.
2. Only small open-weight judges (14B and a Nemo model) through a rate-limited API; no GPT-4-class judge; the hand-crafted subset is at the floor.
3. The cascade test uses synthetic, independent injected errors, so it does not test separating a root from its symptoms (the paper says so).
4. **Related work is incomplete.** As I read the reference list, it does not cite these 2026 papers on the same task: [AgentTrace](https://arxiv.org/abs/2603.14688) (causal graphs, cascading effects), [VerifyMAS](https://arxiv.org/abs/2605.17467), [StepFinder](https://arxiv.org/abs/2606.03467), [DuoTrace / "Cascade Failure Attribution"](https://arxiv.org/abs/2608.29646), [DeFA](https://arxiv.org/abs/2610.01256). It does cite A2P, FAMAS, RAFFLES, AgenTracer, Conformal Agent Error Attribution, DoVer and Seeing the Whole Elephant. Abstracts of the first, second-from-last (DuoTrace) and TraceElephant were read; the others are titles only.
5. It is a single-author course paper, and one early-2026 tracer, AgentTrace, targets the same cascading-diagnosis problem.

**What this means for the pitch:** lead with *rigorous evaluation of failure attribution plus calibration of judge confidence*, not "a better attribution method". Do not claim state of the art.

## A4. Effect on the scores
The paper is evidence about your skills and about how CARMA aligns with each group, so I changed three scores. Everything else is as above.

| Group | Criterion | Before → after | Reason |
|---|---|---|---|
| Zafar | Interest | 23 → **24** | CARMA is about calibrated judgement of agent failures and explanation reliability, which matches AISOC's trust-calibration and "Lost in Delegation" themes closely |
| Zafar | Skill fit | 13 → **14** | The paper shows the statistical evaluation style the group uses (paired tests, controls, bootstraps) |
| Neider | Skill fit | 11 → **9** | The paper contains no formal component; your formal-methods claim rests on the weakly-hard course project, and your demonstrated work is empirical |

**Revised totals:** Zafar **91**, Singh 79, Habernal 76, Neider **73**, Köbis 64, Wischnewski 63, Mayer 61, Pauly 49.
**Sensitivity re-run (±5 on each of the six weights, 12 scenarios):** the top 4 is the same set in all 12, and the order (Zafar, Singh, Habernal, Neider) does not change in any scenario. 5th place is at least 9 points behind 4th. Habernal now sits clearly above Neider.
All scores remain judgment.

## A5. Candidate gaps raised by the CARMA paper itself (inputs for Task 4)
Checked against the one paper I opened: [Conformal Agent Error Attribution](https://arxiv.org/abs/2605.06788) (Feng et al., 7 May 2026; abstract read). It gives finite-sample, distribution-free coverage guarantees for contiguous sets of steps and uses the sets to **roll back** a multi-agent system. So the first and third gaps below are **partly covered already**, and Task 4 must measure what remains.
1. **Calibration of judge confidence in failure attribution** (ECE 0.38 in your paper). Conformal sets already give coverage guarantees; what is open is the gap between a calibrated **point** attribution and conformal sets, and whether calibration survives cascading errors. Fits Neider (guarantees), Zafar (calibration), Pauly (uncertainty). *Novelty: reduced by the conformal paper.*
2. **Naturally occurring multi-error traces and stronger judges**: not addressed by your paper; I have not yet searched for others. Fits Zafar and Singh.
3. **Measured recovery (rollback with re-execution)**: the conformal paper already reports rollback; what your paper adds is an offline schedule comparison. Task 4 should find what remains (cost of wasted re-execution, rollback under multiple errors).
4. **Faithfulness of the judge's rationale for an attribution**: not found in the papers I have read. Fits Zafar and Habernal (concept-level faithfulness).
5. **Human trust in attribution outputs** (a ranked list vs a single answer): not searched yet. Fits Wischnewski and Mayer (reserve groups).

**Reference error in your paper:** ref [14] prints the arXiv number as 2606.06788, which resolves to an unrelated paper ("Explain Like I'm 5 or Whatever I Choose…"). The conformal paper's real ID is **2605.06788**. Fix before any submission. I also noticed your paper's G3 says rollback is "rarely measured", citing [14]; [14] does measure rollback, so that sentence needs rewording.

## A6. Updated handoff for Task 4
- Top 4 unchanged: **Zafar, Singh, Habernal, Neider**; reserves: Köbis, Wischnewski.
- Treat CARMA as an **evaluation and calibration** paper. The gap register must include extensions of A5, each checked against the 2025–2026 attribution papers in Section 3 and the five uncited ones in A3.
- Task 4 must also check whether anyone has already published calibrated or conformal failure attribution for LLM multi-agent systems.
- For Task 7's checklist: update CARMA's related work, decide on a stronger judge or second provider, put a preprint on arXiv before 31 Dec if your supervisor agrees, and confirm the repository's visibility.
