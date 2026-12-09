# Task 5 Output: Topics

Date: 2026-12-09.

## Summary

- Three topics, one per host group: **T1 Zafar** (failure attribution at the orchestrator–executor delegation boundary), **T2 Singh** (an empirical, traced "cascade" audit with an optional human-reader study), **T3 Neider** (temporal-logic attribution on agent traces).
- **Primary: T1. Backup: T2** (different group, and it reuses the same CARMA tracing, so prep work transfers). T3 is third.
- T1 and T2 exploit CARMA directly. T3 uses CARMA only as a baseline and ground-truth source.
- Venue dates are mostly not announced yet. Verified: ICML 2027 workshops 5–6 Aug 2027 (Rio); ACL 2027 workshops 18–19 Aug 2027 (Kyoto). No workshop paper deadline found for any of them. Details and [UNVERIFIED] flags are in the venue section.
- Honest limit: scores below are my judgement, not measurements. Compute is still "not sure" and the CARMA code-sharing answer is unresolved; both can change the ranking.

## Updates to Task 4 from reading the closest papers fully (2026-12-09)

- 2610.32060 (Understanding Communication Failures), Limitations: its corpus is communication-centred deliberation and explicitly does not cover tool-heavy tasks, shared-state or long-horizon environments. This leaves delegation with tool use unexplored by that paper. G1 novelty stays 4.
- 2608.25920 (Repair or Resample?), Conclusion: failure identity depends on execution history, and localized symptoms can guide repair "without uniquely identifying a root cause". This is a real risk for any attribution ground truth. T1 must define ground truth by intervention, not by annotation alone. Single model only (its own limitation).
- 2606.09071 (REFLECT), Conclusion: gains are largest on structured tool-use traces; no-oracle verification is its stated future work. It is a method paper on single traces, not on delegation boundaries.
- No change to the Task 4 file; these notes live here.

## TOPIC CANDIDATES

Scores are 1–5 each: Novelty, Feasibility (90 days, my skills, unknown compute), Publishability (venue and timing), Skill fit (Task 3 answers: LLM fine-tuning/PyTorch, agent frameworks, user studies/statistics, formal methods), Host fit. Total out of 25. Judgement scores.

| Topic | Group | RQ | Method | Data / compute | Output | Top risk | CARMA link | Gap novelty | Feasibility | Total |
|---|---|---|---|---|---|---|---|---|---|---|
| T1 Delegation-boundary attribution | Zafar (AISOC) | When an orchestrator–executor pipeline fails, can we tell whether the executor failed to retrieve, the evidence failed to cross the boundary, or the orchestrator mis-synthesised? | Instrument delegation with logged handoffs; ground truth by intervention replay (patch evidence or synthesis, keep history, regenerate downstream); compare CARMA-style attribution and published baselines | Multi-hop QA tasks; open-weight 7–14B plus some API calls; compute unknown | Workshop paper plus a small labelled delegation-failure trace set | Ground truth not unique (2608.25920); mentor may already have this in progress | Direct: CARMA tracing applied to a two-tier pipeline | 4 | 4 | 21 |
| T2 Traced cascade audit | Singh (Compliant & Accountable Systems) | Can the "cascade" notion from the audit paper be measured: how far does an upstream component error propagate, and what audit artefact lets a reviewer see it? | Build audit artefact from traces (component, handoff, propagated error); validate on multi-agent pipelines; optional small study of how reviewers read single answer vs ranked list vs set | Open-source agent pipelines and traces; small user study (needs ethics path, unknown) | Audit protocol and artefact; short paper; stretch: study | Reads as engineering unless tied to a policy question; user study logistics | Direct: CARMA is the propagation measurement | 4 | 3 | 18 |
| T3 Temporal-logic attribution | Neider (Verification) | Can failure attribution be stated as finding the minimal violating prefix or the cause pattern of a trace against a learned automaton or temporal specification? | Learn automata from successful agent traces; attribute failure to the first violating transition or marker; compare with LLM-judge attribution and CARMA on shared traces | Public attribution benchmarks and CARMA traces; light compute | Workshop paper; formal-methods framing | Crowded neighbours (2608.23670 automata failure prediction, 2610.09793 runtime verification); novelty rests on attribution vs prediction | Baseline and ground-truth source only | 3 | 3 | 15 |

Component scores (Novelty/Feasibility/Publishability/Skill/Host): T1 4/4/4/4/5; T2 4/3/3/4/4; T3 3/3/3/3/3.

## Half-page pitches

### T1. Where did the delegation fail? (Zafar group)

**Why this gap.** Lost in Delegation (2611.16526, Sec. 7) finds that failures arise at the delegation boundary: executor retrieval failures and supporting evidence do not reach the orchestrator, and prompting fixes give limited, inconsistent gains; it names training, progress tracking or selective evidence communication as possible remedies and leaves generalisation open. It only measures outcomes; it does not diagnose which side failed. Attribution methods (Who&When and the 12 others in task4-output.md) target flat multi-agent traces, and 2610.32060 explicitly excludes tool-heavy settings.

**RQ.** Given a failed orchestrator–executor run, can a method assign blame to executor retrieval, boundary communication or orchestrator synthesis, and does that blame survive intervention (patch it, does the failure go away)?

**Method sketch.** (1) Build pipelines with logged evidence handoffs. (2) Define ground truth by replay: keep history up to a boundary, patch only the evidence or only the synthesis, regenerate downstream (the SymTrace idea in 2608.25920). (3) Run CARMA-style attribution and published baselines; report accuracy against intervention truth and calibration (CARMA's ECE issue). (4) If time, test whether attribution-guided selective evidence communication reduces failures.

**Data and compute.** Multi-hop QA tasks like those in Lost in Delegation [UNVERIFIED which exact datasets]. 7–14B open models plus API for the larger model. Compute: unknown.

**Milestones (13 weeks).**
- W1–2: read Zafar-group delegation code and papers; reproduce one Lost in Delegation result; fix trace schema.
- W3–4: instrument handoffs; collect pilot failures.
- W5–6: intervention replay harness; pilot ground truth; check how often interventions flip outcomes.
- W7–8: run attribution baselines and CARMA-style method.
- W9–10: full experiments, calibration, bootstrap and McNemar comparisons.
- W11: optional remediation experiment.
- W12–13: write-up, trace-set release (if permitted), mentor review.

**Expected output.** Workshop paper; small labelled trace set.

**Risks and mitigations.** Ground truth identifiability (report where interventions disagree with annotation; do not claim uniqueness). Mentor overlap (ask early which part is not already underway). Compute unknown (design experiments for 7B models and caching). CARMA code sharing (see open questions).

**Why Zafar.** The delegation boundary paper is from this group's line of work and the group already hosts interns on this thread (Task 1 evidence). Fit: agent frameworks, fine-tuning, statistics.

### T2. A traced cascade audit (Singh group)

**Why this gap.** The cascade paper (2603.00088, Secs. 5–6) names audit gaps (opacity, non-modularity, dynamism) and calls for methods to track data flow and transformations through component interaction points. It is a position paper without an empirical operationalisation; I found none (Task 4, G5).

**RQ.** Can propagation of an upstream error through components of a multi-agent pipeline be measured and shown to a reviewer as an audit artefact, and does that artefact change what reviewers conclude?

**Method sketch.** Define a component graph and handoff schema; compute propagation (which downstream outputs changed because of an upstream error) using CARMA-style tracing and replay; render a reviewer-facing artefact; stretch: a small study comparing artefact formats (single answer, ranked list, set) on reviewer accuracy and trust.

**Data and compute.** Open-source multi-agent pipelines; modest compute. A user study needs a participant source and ethics process, unknown.

**Milestones (13 weeks).**
- W1–2: read Singh-group audit and accountability papers; choose pipelines.
- W3–4: schema and tracing.
- W5–7: propagation measurement and validation.
- W8–9: artefact design.
- W10–11: pilot study (if feasible) or expert walk-through.
- W12–13: write-up.

**Expected output.** Audit protocol and artefact; short workshop paper.

**Risks and mitigations.** May read as engineering to a policy-leaning group (frame the artefact as accountability evidence; ask mentor early). Study logistics (fall back to expert walk-through).

**Why Singh.** The concept originates in this group's paper; the group hosts interns (Alice Qian Zhang, 2026, per Task 1). Fit: statistics, user studies, CARMA.

### T3. Temporal-logic attribution (Neider group)

**Why this gap.** Neider's temporal-causal paper (2609.07461) handles one-shot causation with a marker assumption and lists general cause automata as future work. Automata-based failure prediction on agent traces exists (2608.23670), attribution through it was not found.

**RQ.** Can the earliest violating transition or cause pattern in a trace against a learned specification serve as principled attribution, and how does it compare to LLM-judge attribution on shared traces?

**Method sketch.** Learn automata from successful traces; flag violations; map to steps/agents; evaluate on public benchmarks and CARMA traces.

**Data and compute.** Public benchmarks plus CARMA traces; light compute.

**Milestones (13 weeks).** W1–2 reading and trace conversion; W3–5 automata learning; W6–8 attribution rule; W9–11 comparisons; W12–13 write-up.

**Expected output.** Workshop paper.

**Risks.** Crowded neighbours; the "earliest-violation" rule is close to the earliest-step bias already shown in 2608.20627 (96% of failures predicted at hop 1), so a naive version may add nothing. Mitigation: only pursue if a case is found where earliest-step fails.

**Why Neider.** Formal-methods fit; host evidence (Chris Reimann 2025, Alexis Mercier des Rochettes 2026).

### Why G8 (Habernal, legal pipelines) was not taken

It would need legal data and annotation access beyond what I have verified, and my fit with Habernal's legal-NLP work is weaker (Task 3). It remains a viable fourth option if the user prefers a legal-domain host.

## Primary / backup recommendation

**Primary: T1 (Zafar).** Highest total (21), a stated limitation in the host's own paper, clearest CARMA reuse, and the verified closest neighbours leave the setting open.
**Backup: T2 (Singh).** Different group, shares the tracing and CARMA work with T1, so a single preparation covers both. Lower feasibility mainly because of the study component.
**Not selected: T3.** Weakest novelty; crowded; the earliest-step bias evidence is a direct warning.

Pitching both groups in one application is allowed by the form only through choice of host preferences; I have not verified how the form's step 3 ("Your research stay") lets you list hosts [UNVERIFIED, only step 1 was visible]. Task 6 must check.

## Venue notes (accessed 2026-12-09)

| Venue | What I verified | What is not known |
|---|---|---|
| ICML 2027 workshops | Held 5–6 Aug 2027, Rio de Janeiro; main-track abstract 14 Jan, paper 22 Jan 2027 | 2027 workshop paper deadline not announced. The 2026 call suggested 24 Apr 2026, so a similar spring date is likely [inference]. If the stay starts after that, ICML workshops are out |
| ACL 2027 workshops | Kyoto, 17–22 Aug 2027, workshops 18–19 Aug; ARR deadline 4 Jan 2027 (before the stay) | Workshop paper deadlines set by each accepted workshop; accepted-workshop list not found |
| EMNLP 2027 | Tentative early Nov 2027, Mexico or Central America | No dates |
| NeurIPS 2027 | Official page says Europe | No dates or workshop info. An aggregator lists a May 2027 main deadline; unverified |

Internship start window is not fixed (up to 90 days; results end of Jan/early Feb 2027), so which workshop deadlines are reachable is unknown until the stay is dated. Realistic plan: target NeurIPS 2027 or EMNLP/ACL-family workshops that announce later in 2027, with a fallback of a main-track submission after the stay.

## Open questions / [UNVERIFIED]

- Compute access: user answered "Not sure". Needed: any university or lab GPU, API credits.
- CARMA code and data sharing: user said "results and write-up only"; the abstract points to a public repository. T1 and T2 both reuse the pipeline.
- Whether CARMA's tracing needs adaptation to delegation logs (unknown until Zafar-group code is seen).
- Which exact datasets Lost in Delegation used [UNVERIFIED beyond "small datasets of independent factual questions"].
- Mentor availability and overlap cannot be tested (no contact before applying; to be confirmed in Task 6 against the site).
- Whether the user study in T2 needs ethics approval at the host.
- Workshop deadlines for 2027 not yet announced.

## Sources (accessed 2026-12-09)

- Papers read for this task: arXiv 2610.32060 (Limitations, Conclusion), 2608.25920 (Future work, Conclusion), 2606.09071 (Conclusion).
- Earlier: task3-output.md (with addendum), task4-output.md, Plan.md.
- ICML 2027 call and dates: https://icml.cc/Conferences/2027/CallForPapers, https://icml.cc/Conferences/2027/Dates (via search results, snippet-level; pages not opened).
- ICML workshops 2026 call (pattern only): https://icml.cc/Conferences/2026/CallForWorkshops
- ACL 2027: https://www.aclweb.org/portal/content/acl-2027-first-call-papers, https://www.aclweb.org/portal/content/joint-call-workshops-proposals-2027, https://linguistlist.org/issues/37/3233/
- NeurIPS: https://neurips.cc/Conferences/FutureMeetings
- Aggregator (unverified): https://www.opencurious.com/ai-conference-deadlines/neurips-2027

Venue pages were seen as search results, not opened in full.

## Handoff to Task 6

- Confirm primary T1 (Zafar) and backup T2 (Singh).
- Re-check the site on contacting PIs and the form's host-selection step; draft an email only if allowed.
- Pitch must state honestly: CARMA is complete but unpublished (user is working on it with their supervisor); the weakly-hard real-time project is a course project; there is **no** weight-space paper (the brief's mention was wrong; do not cite it).
- Resolve compute and code-sharing wording before writing.
- Application documents needed: CV, transcript, motivation letter (max 2 pages, English PDFs). Deadline 31 Dec 2026; today is 2026-12-09.

---

## ADDENDUM A1 (2026-12-09): answers received after Task 5 was written

The body above is unchanged. This addendum overrides it where they differ.

**Answers from the user.**
- Compute: GPT API credits will be available. No GPU access stated.
- CARMA code and data: can be shared; the repository also includes reproduction of the baselines. This replaces the earlier "results and write-up only" answer.
- Stay: summer 2027.
- Supervisor: allows a CARMA-based pitch to a new group.

**Effect on the topics.**
- T1: feasibility up. API-based orchestrators and executors are enough for the delegation pipelines, and mixing model families (Task 4, G2) becomes cheap to add. Without a GPU, skip any fine-tuning or open-weight 7–14B work unless the host provides hardware. New risk: closed-model versions can change or be retired, so pin model names and dates and save all raw traces. Judgement total 21 → 22.
- T2: feasibility up slightly because the CARMA tracing code and baselines can be reused as is. Judgement total 18 → 19. The user-study risk is unchanged.
- T3: unchanged (15). Its neighbours stay crowded.
- Ranking and recommendation unchanged: primary T1 (Zafar), backup T2 (Singh), third T3 (Neider).

**Effect on venues.** A summer 2027 stay most likely misses the ICML 2027 workshop deadline if it follows the 2026 pattern (24 Apr suggested) [inference, 2027 date not announced]. ACL-family workshop deadlines are set per workshop and not yet announced, so they may or may not be reachable. Later-2027 workshops (NeurIPS 2027, EMNLP 2027) are the likelier targets; their calls are not out yet [UNVERIFIED]. A main-track submission after the stay is the fallback.

**Still open.** Exact stay dates; whether the repository is public (the user says code can be shared, not that it is public); GPU access at the host; ethics requirements for the T2 study.

## ADDENDUM A2 (2026-12-09): stay dates, repo, host compute, ethics

Overrides the body and A1 where they differ.

- **Stay:** 1 June to 30 August 2027 (user). This closes the "exact dates unknown" question.
- **Repo:** the user will make it public when sharing is wanted. Closed.
- **Host compute:** I searched the saved rc-trust.ai crawl (group pages, internship page, newsletters) and a web search on 2026-12-09. No page mentions GPUs, a cluster or compute provision for interns. Result: **not documented, and unanswerable without asking the program**, which the site says it does not answer for individual inquiries. Plan on no GPU: use API models only (the user will arrange personal API access for the stay if the host does not provide it). Do not promise open-weight or fine-tuning work in the pitch. T1 and T2 both run on API calls, so neither changes.
- **Ethics approval (T2 only):** a user study with people (e.g. asking reviewers to read audit outputs) normally needs sign-off from the host university's ethics committee before any participant is recruited. That can take weeks, which does not fit 90 days. Mitigation: T2 drops the study from the plan and uses an expert walk-through (a few colleagues commenting on the artefact, no data on them), or the host mentor decides at the start. T2 feasibility stays at 3 with the study removed; T1 is unaffected because it needs no human participants.
- **Venue timing for 1 Jun–30 Aug:** ICML 2027 workshop papers are probably due before the stay starts (2026 pattern: spring) [inference]. ACL 2027 workshops run 18–19 Aug, inside the stay, and their paper deadlines will be earlier, so they are not reachable [inference]. Realistic targets are later-2027 workshops (NeurIPS 2027, EMNLP 2027), whose calls are not out [UNVERIFIED]. This is the Task 6 assumption: work ends 30 Aug, writing continues after.
