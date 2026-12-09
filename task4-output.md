# Task 4 Output: GAP REGISTER

Date: 2026-12-09. Scope: top 4 groups from Task 3 addendum (Zafar, Singh, Habernal, Neider). Reserves (Köbis, Wischnewski) not mined here.

## Summary

- 14 candidate gaps across the 4 groups (Zafar 4, Singh 3, Habernal 3, Neider 2, plus 2 cross-group CARMA gaps). Every group has at least 2.
- Strongest open areas: failure localisation at the orchestrator–executor delegation boundary (Zafar), an empirical, traced operationalisation of "cascade" auditing (Singh), and attribution among agents in a multi-agent legal pipeline (Habernal).
- Failure attribution is the crowded field. Every gap touching it is checked against 12+ 2025–2026 papers (listed below). Gaps that survive are the ones where the setting (delegation, audit, human reader, legal pipeline) differs from existing work, not the method.
- Three whole topic areas were rejected as already crowded: bias propagation, instruction hierarchy, privacy leakage across agents.
- Evidence depth varies. Only some papers were read in full; others are abstract-level. Marked per row and in Sources.

## Method and honesty limits

- Limitations and future-work text was extracted from full PDFs for: Lost in Delegation, the Singh cascade paper, Who Does What?, Neider's temporal-causal paper, MONETA, DP text generation, and the other Zafar papers listed in the register. Section numbers are given where I read them with numbering; otherwise "Limitations/Conclusion" and flagged [UNVERIFIED section number].
- "Still open?" proof = arXiv API and OpenAlex searches run 2026-12-09 plus reading the closest hits. This shows no match found, not that none exists. OpenAlex counts are lower bounds. DBLP was blocked; Semantic Scholar rate-limited; Google Scholar not used.
- Closest-prior-work papers 2610.32060, 2604.17950, 2611.26538, 2606.09071, 2608.25920 were read at abstract level only [UNVERIFIED beyond abstract].

## GAP REGISTER

Novelty: 1 = solved or crowded, 5 = no close prior work found.

| # | Gap | Group | Evidence (paper + section) | Still open? (proof) | Link to GenAI / multi-agent / CARMA | Novelty |
|---|-----|-------|----------------------------|---------------------|-------------------------------------|---------|
| G1 | Localising failures at the orchestrator–executor delegation boundary: which side failed, and did evidence fail to cross the boundary? | Zafar | Lost in Delegation (2611.16526), Sec. 7: failures arise at the delegation boundary; executor retrieval failures and evidence don't reach the orchestrator; prompting fixes give limited, inconsistent gains; may need progress tracking or selective evidence/failure communication | No attribution method aimed at delegation found. Closest: 2610.32060 (communication-failure taxonomy for debate-style systems, abstract only), 2608.25920 SymTrace (intervention anchors for repair, abstract only), 2604.17950 CADMAS-CTX (choosing whom to delegate to, not diagnosing failure). None targets orchestrator vs executor blame | CARMA's root-cause and cascade tracing applied to a two-tier pipeline; GenAI-native, multi-agent | 4 |
| G2 | Heterogeneous orchestrator/executor model families and interdependent (non-independent) tasks | Zafar | Lost in Delegation, Sec. 7: same-family pairs only; small datasets of independent factual questions | Only the paper itself plus CADMAS-CTX and Uno-Orchestra (2605.05007, not opened). Extension is incremental | Multi-agent; weak CARMA link | 2 |
| G3 | Faithfulness of LLM-generated explanations and attribution rationales | Zafar | Can LLMs Explain Themselves Counterfactually? (2502.18156), Limitations: mostly automated metrics, small human annotation for one task; future: human evaluation [UNVERIFIED section number] | No direct hit for rationale faithfulness in attribution. Related and not opened: REFLECT 2606.09071 (uses replay to verify the attribution), AgentHallu | XAI plus CARMA's judge-based attribution; ties to CARMA's calibration issue (ECE 0.38) | 3 |
| G4 | Effect of inference acceleration or quantization on agent and attribution reliability | Zafar | Impact of Inference Acceleration on Bias (2410.22118), Limitations: training-free acceleration only, fixed hyperparameters, limited benchmarks [UNVERIFIED section number] | No direct hit on quantized models in multi-agent pipelines. Open but speculative; compute needs unknown | Reliability of cheaper agents; weak CARMA link | 4 (speculative) |
| G5 | Empirical operationalisation of "cascade" auditing: a traced audit artefact for multi-agent LLM pipelines | Singh | Cascade paper (2603.00088), Secs. 5–6: audit gaps (opacity, non-modularity, dynamism); research directions on tracking data flow and transformations through component interaction points, evaluation across configurations | Paper is a position paper with no empirical method. Only adjacent: Agent-BOM 2605.06812 (security auditing) and AgenticRAG-FP 2608.20627 (earliest-step bias, interventional benchmark). No empirical cascade audit found | CARMA is the natural method: it traces how an error propagates through agents. Strongest CARMA hook of all 14 | 4 |
| G6 | How humans read attribution outputs: single answer vs ranked list vs conformal set; effect on trust and debugging success | Singh (shared with Wischnewski, Mayer) | Who Does What? (2602.11924), future work: user studies; cascade paper Secs. 5–6: human-centred and participatory audit directions | Closest: XAgen 2512.17896 (8-person study), 2503.02068 (interactive debugging), 2606.08323 (builder interviews). No controlled study of output format or calibration on trust found | XAI; CARMA's ECE 0.38 gives a concrete miscalibration to present to users | 3–4 |
| G7 | Accountability archetypes across models and in agentic multi-agent settings | Singh | Who Does What? (2602.11924), Limitations: one model (GPT-4), subset of archetypes, single clinical case | Not searched beyond abstract-level; likely incremental [UNVERIFIED] | Multi-agent; weak CARMA link | 2–3 |
| G8 | Principled error attribution among clue agents and the decision agent in MONETA-like multimodal legal pipelines | Habernal | MONETA (2604.07956): "Novel Intermediate Agent Evaluation" uses a keyword/frequency-vector strategy; clues from different sources contradict | No attribution method for legal multi-agent pipelines found. General attribution methods exist (Who&When etc.) but none evaluated on legal agents | Multi-agent, GenAI, legal domain; CARMA applied to a domain pipeline | 3 |
| G9 | Concept-level faithfulness in multi-agent legal reasoning | Habernal | Habernal group's NLLP 2026 concept-level paper not on arXiv [UNVERIFIED]; related 2606.16118 | Watch: 2606.16118 is close prior work. Possibly crowded in the legal-NLP sub-area | XAI; weak CARMA link | 2 |
| G10 | Evaluating DP text generation beyond automatic metrics and beyond 14B models | Habernal | DP text generation degrades output quality (2509.11176), Limitations: models up to 14B only, automatic evaluation only | Not searched deeply [UNVERIFIED]; privacy-in-multi-agent is crowded (AgentLeak 2602.11510, 2610.16039, 2603.05520) | Privacy; no CARMA link. Honest note: weak fit with the intern's interests | 2 |
| G11 | Failure attribution via automata or temporal logic on agent traces | Neider | Temporal-Causal Inference for RL via Automata Learning (2609.07461), Limitations: marker assumption, one-shot causation only; future: cause automata for general regular patterns | Automata for failure prediction exist: 2608.23670 (also ATLAS 2608.14352, 2606.16576, CEDAR 2608.27797). Runtime verification for tool agents: 2610.09793. Attribution (not prediction) via automata not found | Formal-methods angle on CARMA's cascade chain: cascade = temporal pattern | 3 |
| G12 | Calibrated attribution under multiple or cascading errors | Neider | 2609.07461 (one-shot causation only) plus CARMA addendum | Partly covered: Conformal Agent Error Attribution (2605.06788; coverage guarantees, rollback), AgenticRAG-FP 2608.20627 (earliest-hop rule predicts hop 1 in 96% of failures). Open part: multi-error traces | Direct CARMA extension | 2–3 |
| G13 | Naturally occurring multi-error traces with stronger judges | cross-group (CARMA) | CARMA PDF, limitations section [UNVERIFIED section number]; CARMA's unnumbered-log "step 0" indexing artefact | No benchmark of naturally occurring multi-error traces found; Who&When and others use injected or annotated single faults | Direct CARMA follow-up. Needs compute: unknown | 3 |
| G14 | Measured recovery and rollback cost after attribution | cross-group (CARMA) | CARMA metrics: rollback-trigger rate, wasted re-execution | Partly covered by 2605.06788 and 2608.25920 (repair vs resample) | Direct CARMA follow-up | 2 |

## Failure-attribution crowded field: closest prior work

Checked every attribution-touching gap (G1, G3, G5, G8, G11, G12, G13, G14) against these:

| Paper | ID | What it covers | Affects |
|---|---|---|---|
| Who&When | 2505.00212 | benchmark and methods for agent and step attribution | all |
| AgentTrace | 2603.14688 | attribution | G1, G13 |
| DuoTrace / Cascade Failure Attribution | 2608.29646 | cascade failure attribution | G5, G12 |
| TraceElephant | 2604.22708 | attribution | G13 |
| DeFA | 2610.01256 | attribution | G11 |
| VerifyMAS | 2605.17467 | attribution | G3 |
| StepFinder | 2606.03467 | step-level attribution | G13 |
| Adaptive Influence Graphs | 2608.24361 | graph-based attribution | G5 |
| Conformal Agent Error Attribution | 2605.06788 | coverage guarantees and rollback | G12, G14 |
| AgenticRAG-FP | 2608.20627 | interventional benchmark, earliest-hop bias | G5, G12 |
| REFLECT | 2606.09071 | intervention-supported attribution for silent failures | G3 |
| Repair or Resample? | 2608.25920 | SymTrace, causal vs stochastic repair | G14, G1 |
| Understanding Communication Failures | 2610.32060 | taxonomy from 3,211 failed multi-round trajectories | G1 |

Blunt reading: a plain "new attribution method" pitch is dead. Attribution is a saturated benchmark race. The gaps worth defending change the setting (delegation, audit, human reader, legal pipeline), not the algorithm.

## Rejected as already solved or crowded

| Topic | Closest prior work | Why dropped |
|---|---|---|
| Bias propagation in multi-agent LLM systems | 2510.10943, 2609.18306, 2611.21804, 2606.18276 | crowded |
| Instruction hierarchy | ManyIH 2604.09443, IH-Challenge 2603.10521, IH-Benchmark 2607.25987 | crowded |
| Privacy leakage across agents | AgentLeak 2602.11510, 2610.16039, 2603.05520, Maris 2505.04799 | crowded |
| Weakly-hard real-time constraints for LLM agents | none found | no literature tie; also no tie to RC Trust groups |
| Single-pathway audit of compound systems | 2611.26538 (ADDIS, interaction effects in intersectional audits), Zenodo "Which Factor of a Compound LLM System Matters?" not opened | different problem (bias audits); noted as related only |

## Narrowing: ~6 shortlisted gaps (preliminary; Task 5 decides)

| Rank | Gap | Group | Why it survives |
|---|---|---|---|
| 1 | G1 delegation-boundary localisation | Zafar | Sec. 7 names the failure site; no attribution work targets it; CARMA fits directly |
| 2 | G5 empirical cascade audit | Singh | Position paper only; CARMA operationalises it; risk: depends on Singh's own framing |
| 3 | G6 human reading of attribution outputs | Singh / Wischnewski | Open; uses stats and user-study skills; needs a mentor for the study |
| 4 | G8 attribution in legal multi-agent pipelines | Habernal | Domain-specific; MONETA is recent and gives a ready testbed |
| 5 | G11 automata or temporal-logic attribution | Neider | Formal-methods angle; partly crowded, so novelty rests on attribution vs prediction |
| 6 | G12 multi-error calibrated attribution | Neider / cross | Direct CARMA extension, but 2605.06788 and 2608.20627 cover much of it |

Group balance: Zafar 1, Singh 2, Habernal 1, Neider 2. Dropped from shortlist: G2, G3, G4, G7, G9, G10, G13, G14 (low novelty, speculative, or weak fit). G13 and G14 remain valid CARMA follow-ups if the user prefers CARMA over a new group.

## Open questions / [UNVERIFIED]

- Section numbers for several papers (Zafar's 2502.18156, 2410.22118; Neider's 2609.07461; CARMA limitations) not captured; cited as "Limitations".
- 2610.32060, 2604.17950, 2611.26538, 2606.09071, 2608.25920 read at abstract level only.
- 2605.05007, 2610.39547 (Assuring Learning-Enabled CPS with Foundation Models), 2606.16118, AgentHallu not opened or not analysed.
- G10 and G7 not checked beyond a first search.
- Compute: user answered "Not sure". Gaps needing training or large inference (G4, G13) are risky.
- Whether the CARMA code (traid-mas repo) can be shared: the user's earlier answer was "results and write-up only". Matters for G1, G5, G12, which build on the CARMA pipeline.
- Whether the mentor will accept a CARMA-based proposal into a new group: not testable (no contact allowed per program page).

## Sources (all accessed 2026-12-09)

- RC Trust: https://rc-trust.ai/apps/internship-application-form.php
- arXiv (abstracts via API; PDFs for those marked full-text):
  - Full text: 2611.16526 (Lost in Delegation), 2603.00088, 2602.11924, 2609.07461, 2604.07956, 2509.11176, 2502.18156, 2410.22118, 2505.21091, 2510.11560, 2506.07829 (conclusion only), 2606.03593 (agenda)
  - Abstract level: 2505.00212, 2603.14688, 2608.29646, 2604.22708, 2610.01256, 2605.17467, 2606.03467, 2608.24361, 2605.06788, 2608.20627, 2606.09071, 2608.25920, 2610.32060, 2604.17950, 2611.26538, 2608.23670, 2608.14352, 2606.16576, 2608.27797, 2610.09793, 2605.06812, 2512.17896, 2503.02068, 2606.08323, 2611.28706, 2510.10943, 2609.18306, 2611.21804, 2606.18276, 2604.09443, 2603.10521, 2607.25987, 2602.11510, 2610.16039, 2603.05520, 2505.04799, 2606.16118, 2605.05007, 2610.39547 (downloaded, not analysed)
- OpenAlex API search results (lower-bound counts).
- Local files: task1-output.md, task2-output.md, task3-output.md (incl. addendum), CARMA PDF supplied by the user.

## Handoff to Task 5

- Inputs: shortlist of 6 gaps above (G1, G5, G6, G8, G11, G12), reserves G13/G14 for a CARMA-only option.
- Task 5 must reduce to 3 topic candidates, then 1 primary + 1 backup. Suggested pairing to test: G1 (Zafar) and G5 (Singh), because both reuse CARMA and both have a stated author-side limitation to address.
- Before Task 5 fixes anything: resolve the compute and code-sharing questions above; read in full the 5 abstract-only closest papers for the chosen gaps (especially 2610.32060 and 2608.25920 for G1, and 2606.09071).
