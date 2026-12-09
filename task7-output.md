# Task 7 Output: Verification, Red-Team and Final Report

Date: 2026-12-09. Deadline: 31 December 2026 (22 days left).

## Summary

- Every link and ID cited in Tasks 1–6 was re-checked on 2026-12-09: 38 rc-trust.ai pages open (HTTP 200; one newsletter directory path returns 403 because it is a folder), 31 DOIs match their records on OpenAlex, 64 arXiv IDs exist and match title, date and authors. 8 non-RC-Trust web pages (ICML, ACL, NeurIPS, a news list, an aggregator) are blocked in this environment and were **not opened**; they were only seen as search-result snippets.
- The program page was re-checked: deadline 31 Dec 2026, up to 90 days, fully funded, applications only via the online form, results around end of January or early February 2027, no individual inquiries. The application form URL is live (5 steps). The program page still says the form is "being prepared"; the two disagree.
- **Red-team result: the primary topic survives but its novelty drops from 4 to 3.** New 2026 papers BLADE (2610.18780) and BRIDGE (2610.17805) do blame localisation at agent handoffs in generic multi-agent systems; CoLFA (2611.14980) does handoff-guided attribution. None covers the orchestrator–executor setting in generative search, and none uses an intervention ground truth for knowledge conflicts between orchestrator and executor. The pitch is rewritten accordingly (section 8).
- Recommendation unchanged: **primary Zafar group (T1), backup Singh group (T2)**. Scores: T1 21/25, T2 18/25.
- One honest weakness stays: CARMA is unpublished, and its strongest published-style claims are narrow (see Red-team log).
- Dated checklist to 31 Dec in section 9. The most important single item: get the supervisor's OK to post CARMA on arXiv and make the repository public before submitting.

---

## FINAL REPORT

### 1. Recommendation

Apply to the RC Trust Internship Program 2027 with **T1: attributing failures at the orchestrator–executor delegation boundary, hosted by the Zafar group (AISOC)**, with **T2 (traced cascade audit, Singh group) as the backup**. Stay window you gave: 1 June to 30 August 2027. Submit through the online form, not by email, by **28 December 2026** (three days of buffer; the official deadline is 31 December 2026, time zone not stated on the page [UNVERIFIED]).

### 2. Why this group

- Zafar group's own paper, *Lost in Delegation* (Stojanovska, Kirsten, Swazinna, Zafar; arXiv 2611.16526, 12 Nov 2026), finds delegation gives no consistent accuracy gain and can substantially degrade accuracy when the task needs knowledge unavailable to the orchestrator. Its Sec. 7 locates failures at the delegation boundary. That is the exact hook for failure attribution, which is CARMA's field.
- Zafar's group has hosted interns (Mihir Upadhyay May 2025; Debtanu Datta 2026, per Task 1).
- Task 3 revised alignment totals: Zafar 91, Singh 79, Habernal 76, Neider 73, Köbis 64, Wischnewski 63, Mayer 61, Pauly 49 (rubric: Interest 25, GenAI output 20, open gap 15, feasibility 15, skill fit 15, intern signals 10).
- Blunt weak spot: the group does large-scale empirical measurement; CARMA is a method paper, and its novelty is under pressure from many 2026 attribution papers (see red-team).

### 3. The gap

- The group paper measures where delegation fails in outcome terms, not which component failed in a given run.
- Attribution work (Who&When and 13+ later methods) targets flat multi-agent traces. BLADE audits whether receiving decisions use their sources faithfully, but evaluates only Who&When subsets; BRIDGE perturbs handoffs counterfactually on SILO-BENCH, TeamBench and MAST. Neither evaluates an orchestrator that must reconcile its own knowledge with executor-retrieved evidence, the case *Lost in Delegation* shows is most damaging. (BLADE and BRIDGE read at abstract, limitations and keyword level only, not in full.)
- 2610.32060 states tool-heavy and long-horizon settings are outside its corpus. 2608.25920 warns symptoms do not uniquely identify a root cause, so ground truth must be defined by intervention.
- Search record (arXiv API, OpenAlex, 2026-12-09): no paper found that attributes failures at the orchestrator–executor boundary in generative search. Not finding one is not proof none exists.

### 4. Proposed 90-day project (1 Jun to 30 Aug 2027)

**Question.** In a failed delegated run, can failure be assigned to (a) executor retrieval, (b) evidence lost at the handoff, or (c) orchestrator synthesis, and does that assignment hold when you patch that component?

**Plan.**
- W1–2: read the group's delegation code and papers; reproduce one *Lost in Delegation* result; read BLADE and BRIDGE in full; fix the trace schema.
- W3–4: instrument handoffs; collect a pilot set of failures.
- W5–6: build the intervention-replay harness (patch only the evidence, or only the synthesis; regenerate downstream); measure how often a patch flips the outcome.
- W7–8: run baselines (LLM-judge, CARMA-style candidate scoring, BLADE/BRIDGE-style handoff audits) against intervention ground truth.
- W9–10: full runs, paired bootstrap and McNemar tests, calibration.
- W11: optional test of attribution-guided selective evidence passing.
- W12: write-up with the mentor. W13: buffer and release.

**Outputs.** Workshop-paper draft (target a late-2027 workshop; no 2027 calls published yet, ICML 2027 workshops 5–6 Aug and ACL 2027 workshops 18–19 Aug are unlikely to fit your dates) and a labelled trace set. **Compute.** API models only; you will arrange personal API credits; one intern interview says the program provides "computational resources" but GPUs are not documented.

### 5. Alignment scorecard (top 4)

| Rank | Group | Task 3 revised total | Topic | Topic score | Main reason |
|---|---|---|---|---|---|
| 1 | Zafar (AISOC) | 91 | T1 delegation attribution | 21/25 | Own paper names the gap; CARMA reuse |
| 2 | Singh (Compliant & Accountable Systems) | 79 | T2 traced cascade audit | 18/25 | Concept is theirs; position paper only; study removed (ethics) |
| 3 | Habernal (TrustHLT) | 76 | G8 legal multi-agent attribution (not taken) | not scored in Task 5 | Needs legal data; weak CARMA hook |
| 4 | Neider (Verification) | 73 | T3 temporal-logic attribution | 15/25 | Crowded neighbours; earliest-step bias warning |

T2's topic score fell from 19 to 18 after the scan: *Tracing the Cascade* (2608.00711, hallucination propagation in scientific agents) and DuoTrace (2608.29646) cover parts of cascade measurement.

### 6. Runner-up options and why they lost

- **T2 Singh**: backup. Lower feasibility (the ethics-bound study dropped), novelty slightly lower after the new scan.
- **T3 Neider**: automata-based attribution; neighbours 2608.23670, 2610.09793; earliest-violation rule resembles the earliest-step bias that AgenticRAG-FP (2608.20627) reports.
- **Habernal G8**: needs legal data and annotation; no verified fit.
- **Köbis, Wischnewski, Mayer**: you would be the only technical person; ethics approvals and recruitment are slow.
- **Pauly**: lowest total (49).

### 7. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Ground truth not unique (2608.25920) | Define by intervention; report ambiguous cases; do not claim a unique cause |
| Scooped between now and June (BLADE, BRIDGE, CoLFA appeared Oct–Nov) | Weekly arXiv scan; fall back to T2; keep the delegation-specific angle |
| Mentor already has a plan | Pitch is a proposal; project is refined after acceptance |
| API cost and model deprecation | Pin model names and dates, save raw traces, cache calls |
| CARMA claims are narrow | Say so in the letter (see red-team) |
| Application competitiveness ("highly competitive") | Submit early; clean CV and transcript; CARMA on arXiv with a public repo |
| No answers to questions are possible before the decision | Do not email; the program page says no individual inquiries |

### 8. Application-ready text and optional email

**Revised one-page pitch (replaces the Gap paragraph and fit of task6-output.md).**

*Title.* Where Did the Delegation Fail? Attributing Failures in Orchestrator–Executor LLM Pipelines

*Motivation.* LLM systems increasingly delegate work to tools and other LLMs. *Lost in Delegation* (Stojanovska, Kirsten, Swazinna, Zafar; arXiv 2611.16526) finds delegation gives no consistent accuracy gain over non-delegated setups, and can substantially degrade accuracy when tasks need knowledge the orchestrator lacks. Its discussion (Sec. 7) traces failures to the delegation boundary: executor retrieval failures, and evidence that does not reach the orchestrator. A user sees a wrong answer with no sign of which side failed.

*Gap.* The paper measures outcomes, not which component failed in a given run. Recent attribution methods localise failures in generic multi-agent traces and at agent handoffs (e.g. BLADE, 2610.18780; BRIDGE, 2610.17805; Conformal Agent Error Attribution, 2605.06788), but they are evaluated on generic multi-agent benchmarks. I found none evaluated on an orchestrator that must reconcile its own knowledge with executor-retrieved evidence in generative search, and none that tests the answer by patching the suspected component. Caveat: absence in my searches is not proof, and 2608.25920 shows failure symptoms do not uniquely identify a root cause, so ground truth must come from intervention.

*Research question.* In a failed delegated run, can we assign blame to executor retrieval, evidence lost at the handoff, or orchestrator synthesis, and does the assignment survive patching that component?

*Approach.* (1) Reuse the delegation modes and pre/post-cutoff question design from *Lost in Delegation* (data availability unverified). (2) Log every handoff. (3) Establish ground truth by replay: keep history, patch only the evidence or only the synthesis, regenerate downstream, record what removes the failure. (4) Compare attribution methods (LLM judge, CARMA candidate scoring, handoff-audit baselines) on accuracy and calibration, and also compare delegated runs with direct-tool-use runs on the same questions. API models only.

*12-week plan.* As in section 4.

*Deliverables.* Workshop-paper draft and a labelled delegation-failure trace set.

*My fit.* MS CS student at FAST-NUCES Islamabad. Author of *CARMA: Candidate-based Attribution of Root Failures in LLM Multi-Agent Systems* (complete, not yet submitted; code, data and baseline reproductions to be public). On the Who&When benchmark under a fixed protocol I reproduced the All-at-Once judge within two points of published values (52.4% agent, 14.3% step accuracy) and found it never predicts step 0 on unnumbered logs. CARMA's dense candidate scoring cut how often the judge picks an injected later error from 45.9% and 33.3% to 5.4% and 14.4% (p < 0.001), and its candidate list contains the decisive step in 85% of logs. Limits, stated plainly: most of the step-accuracy gain comes from numbering the log, and the cascade-aware re-ranking never changed the stronger judge's prediction because its confidence is badly calibrated (calibration error 0.38). I also did a weakly-hard real-time scheduling course project (Advanced OS). I have no further publications.

**Form text (3–4 sentences).**

*Primary (Zafar).* "I want to join Prof. Zafar's group to study where LLM delegation fails. The group's paper *Lost in Delegation* shows that orchestrator–executor setups in generative search can degrade accuracy and traces failures to the delegation boundary, but it does not say which side failed in a given run. I will build an intervention-based ground truth and test whether attribution methods, including CARMA, my complete but unsubmitted work on root-failure attribution in multi-agent systems, can localise failures at that boundary. I will work with API models only and aim to leave a workshop paper and a labelled trace set."

*Backup (Singh).* "I want to join Prof. Singh's group to turn the argument of *AI Safety Evaluations Need To Consider Cascading Effects* into something measurable. I will trace how an upstream error propagates through the components of a multi-agent pipeline and produce an audit artefact a reviewer can read, using the tracing from my complete but unsubmitted CARMA work. The artefact would be checked by an informal expert walk-through, with no study of participants. Expected output: an audit protocol, open traces and a short paper."

**Email.** None. The site says individual inquiries will not be answered, applications by email are not considered, and the central office should not be contacted about applications.

### 9. Pre-deadline action list (dated; today is Wed 9 Dec 2026)

| By | Action |
|---|---|
| 10 Dec | Ask your supervisor to approve: (a) posting CARMA on arXiv, (b) making the repo public, (c) naming the host groups in a letter. Required before the letter claims code is public |
| 11 Dec | Read in full: *Lost in Delegation* (2611.16526), BLADE (2610.18780), BRIDGE (2610.17805), Who&When (2505.00212) |
| 12 Dec | Fix CARMA ref [14]: it prints arXiv 2606.06788, which resolves to an unrelated paper; the conformal paper is 2605.06788. Check your abstract title matches the paper |
| 14 Dec | Draft the motivation letter (max 2 pages) from section 8; supervisor reads it |
| 15 Dec | CV (one to two pages, English PDF): list CARMA as "complete, unsubmitted" with the repo link; add Advanced OS project; no weight-space paper |
| 16 Dec | Get the English transcript of records as PDF; weekly arXiv re-scan (also 23 and 30 Dec) |
| 18 Dec | README in the CARMA repo: reproduction steps, results table, baseline reproduction |
| 20 Dec | CARMA on arXiv (if supervisor agrees); repo public |
| 22 Dec | Skills brush-up done: intervention replay design, McNemar and paired bootstrap, an agent framework for delegation (orchestrator plus tool executor), OpenAI API cost control |
| 23 Dec | Check the form again; if the program page text and form still disagree, recheck both |
| 26 Dec | Final read-through of letter, CV and transcript; PDFs must be English |
| 28 Dec | **Submit via the online form**; save the confirmation page |
| 31 Dec | Official deadline (time zone not stated [UNVERIFIED]); do not rely on it |

Profile items asked for in the brief: CARMA on arXiv, GitHub public, CV, a short research statement (the pitch above doubles as that).

### 10. Sources grouped by task

- **Task 1:** rc-trust.ai pages (program, form, groups, scientists, news, newsletters) listed in the verification log; OpenAlex records.
- **Task 2:** group and intern pages; OpenAlex; arXiv.
- **Task 3:** group papers (DOIs and arXiv IDs in the log); CARMA PDF supplied by you.
- **Task 4:** arXiv papers in the log; arXiv API and OpenAlex searches 2026-12-09.
- **Task 5:** ICML 2027 call and dates, ACL 2027 pages, NeurIPS future meetings, an aggregator (seen only as search snippets, not opened), plus arXiv 2610.32060, 2608.25920, 2606.09071.
- **Task 6:** program page, form page, Filienko interview, arXiv papers.
- **Task 7:** same pages re-checked; arXiv 2610.18780, 2610.17805, 2611.14980, 2607.06256, 2610.08101, 2608.00711, 2608.23252, 2610.38869 (abstracts; the first two also scanned for limitations and delegation keywords).

---

## Red-team log

| Objection | Verdict | Fix |
|---|---|---|
| "Already done: handoff-level attribution exists (BLADE, BRIDGE, CoLFA)" | Partly true. They use generic MAS benchmarks; none targets orchestrator–executor generative search or knowledge conflict | Pitch gap rewritten; those methods become baselines; delegated vs direct-tool-use comparison added |
| "Too broad" | Possible | Scope fixed to one task family and three-way blame (executor, handoff, orchestrator); remediation is optional (week 11) |
| "Too compute-heavy" | No: API only | Pin models, cache calls, personal API credits arranged by you |
| "Weak fit: CARMA is a method paper; group does measurement" | Fair | Frame CARMA as the attribution baseline and measurement tool; its stats habits (paired tests, controls) match the group style |
| "CARMA's claims are thin" | Fair: gain largely from numbering; CARR no effect; ECE 0.38; benchmark-only | Stated in the letter, not hidden; used as motivation for intervention ground truth |
| "Scooped by new 2026 papers" | Real: three relevant papers appeared Oct–Nov 2026 | Weekly scans; fallback T2; narrow angle |
| "Ground truth is not unique (2608.25920)" | Real | Intervention-defined ground truth; report ambiguity |
| "Unpublished work cannot be checked" | Real | Post CARMA on arXiv and make the repo public by 20 Dec if supervisor agrees |
| "Only step 1 of the form is visible; host selection unknown" | Real | Fill carefully when steps open; the form text above fits 3–4 sentences |
| "Zafar paper authors may be extending it" | Possible | The project is refined after acceptance; backup at another group |

## Corrections to earlier outputs

1. **task6-output.md, Gap paragraph:** "I found no attribution method for the orchestrator–executor boundary" was too strong after finding BLADE (2610.18780) and BRIDGE (2610.17805). Replaced in section 8.
2. **task5/task6 scores:** T1 novelty 4 → 3, so T1 21/25 (22 with A1 feasibility, then −1); T2 19 → 18. Ranking unchanged. (Task 5 addenda reported 22 and 19; the red-team lowers them by one.)
3. **task4-output.md, G1:** novelty 4 → 3 for the reason above.
4. **task3/task1 DOI title:** the paper at 10.1002/asmb.70078 is titled "Evaluating Biases in Large Language Models Over Time: A Framework With a GPT Case Study…" (OpenAlex), not "Biases in LLMs Over Time…".
5. **CARMA's title:** the PDF title is "CARMA: Candidate-based Attribution of Root Failures in LLM Multi-Agent Systems" (already noted in task6).
6. **2606.16118:** "Know Your Limits" is about legal entailment faithfulness (ContractNLI with Z3 solver), not multi-agent legal pipelines.
7. **Status text:** the program page's "form is currently being prepared" conflicts with the live form; treated as stale.

## Open questions / [UNVERIFIED]

- Time zone of the 31 Dec deadline.
- How the form's "Your research stay" step asks for host or topic (only step 1 visible).
- Whether the *Lost in Delegation* datasets and code are public.
- BLADE and BRIDGE were not read in full.
- Outdated-page flags: group pages show no reliable last-updated dates in the text I extracted; Task 1 already lists the known staff changes (Adilova leaving, Liebers left, Müller no longer director, Becker's HARRIS moved, causality site migrating). I did not re-verify those today beyond confirming the pages return 200.
- Quotes: re-verified today: program-page rules and numbers (14 PIs, 50+ PhD researchers, 4 YIGs, 3 universities), the Filienko interview quote. Other quotes from Tasks 1–3 were not re-read individually.
- 8 non-RC-Trust web pages could not be opened.
- Whether your supervisor approves arXiv and repository timing.

## Verification log (link | status | date)

Status key: OK = opened, content matches the claim; META = metadata checked through OpenAlex or the arXiv API; BLOCKED = not opened in this environment (proxy), only search snippets seen; PLACEHOLDER = template path, not a real link.

| Link | Status | Date |
|---|---|---|
| https://icml.cc/Conferences/2026/CallForWorkshops | BLOCKED (not opened; search snippet only) | 2026-12-09 |
| https://icml.cc/Conferences/2027/CallForPapers | BLOCKED (not opened; search snippet only) | 2026-12-09 |
| https://icml.cc/Conferences/2027/Dates | BLOCKED (not opened; search snippet only) | 2026-12-09 |
| https://linguistlist.org/issues/37/3233/ | BLOCKED (not opened; search snippet only) | 2026-12-09 |
| https://neurips.cc/Conferences/FutureMeetings | BLOCKED (not opened; search snippet only) | 2026-12-09 |
| https://www.aclweb.org/portal/content/acl-2027-first-call-papers | BLOCKED (not opened; search snippet only) | 2026-12-09 |
| https://www.aclweb.org/portal/content/joint-call-workshops-proposals-2027 | BLOCKED (not opened; search snippet only) | 2026-12-09 |
| https://www.opencurious.com/ai-conference-deadlines/neurips-2027 | BLOCKED (not opened; search snippet only) | 2026-12-09 |
| https://rc-trust.ai/about/scientists/emmanuel-mueller | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/about/scientists/nicole-kraemer | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/apps/internship-application-form.php | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/career/internship-program | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/career/internship-program/application-form | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_06_small.pdf | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_3_small.pdf | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/artificial-intelligence-and-society | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/causality | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/compliant-and-accountable-systems | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/computational-statistics-with-applications-in-psychology | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/environmetrics | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/human-ai-interaction | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/human-centered-hardware-security | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/human-factors-in-ai-systems | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/human-understanding-of-machines-and-algorithms | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/inclusive-technology-and-collective-engagement | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/intimacy-with-and-though-technology | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/mathematical-statistics-and-applications-in-industry | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/principal-investigators | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/psychological-aspects-of-human-algorithm-interaction | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/security-and-privacy-in-socio-technical-systems | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/trustworthy-human-language-technologies | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/understanding-deep-learning-structure | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/verification-and-formal-guarantees-of-machine-learning | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/groups/young-investigator-groups | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/from-brainstorming-to-breakthrough | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/from-rc-trust-intern-to-phd-researcher | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/internship-program-daniil-filienko | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/learning-to-trust-ai-research-intern-chris-reimann-on-his-time-at-rc-trust | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/three-opportunities-to-shape-trustworthy-research | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/understanding-ai-through-the-human-factor | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/what-happens-to-human-oversight-when-ai-acts-more-and-more-independently | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/when-feelings-take-shape-in-virtual-space | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/news-detail/where-curiosity-meets-responsible-ai-research | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/news/stay-informed | OK (HTTP 200) | 2026-12-09 |
| https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/ | HTTP 403 (directory path, not a page) | 2026-12-09 |
| https://rc-trust.ai/groups/<slug> | PLACEHOLDER (template path) | 2026-12-09 |
| https://rc-trust.ai/groups/ and /news/news-detail/ (trailing-slash forms) | PLACEHOLDER (prefix forms; the same pages without slash are OK) | 2026-12-09 |
| https://doi.org/10.1002/asmb.70078 | META OK (2026; Evaluating Biases in Large Language Models Over Time: A) - title differs from task file, see Corrections #4 | 2026-12-09 |
| https://doi.org/10.1002/sim.70263 | META OK (2025; ChatGPT as a Tool for Biostatisticians: A Tutorial on A) | 2026-12-09 |
| https://doi.org/10.1007/978-3-032-06106-5_5 | META OK (2025; Decentralizing Multi-agent Reinforcement Learning with ) | 2026-12-09 |
| https://doi.org/10.1007/978-3-032-08333-3_4 | META OK (2025; A Cautionary Tale About “Neutrally” Informative AI Tool) | 2026-12-09 |
| https://doi.org/10.1007/s00146-026-03070-1 | META OK (2026; Generative AI, large language models, and their agentic) | 2026-12-09 |
| https://doi.org/10.1016/j.chbr.2026.101181 | META OK (2026; Relationships in the age of AI: A review on the opportu) | 2026-12-09 |
| https://doi.org/10.1038/s41586-025-09505-x | META OK (2025; Delegation to artificial intelligence can increase dish) | 2026-12-09 |
| https://doi.org/10.1073/pnas.2536668123 | META OK (2026; Whistleblowers can contain the unethical externalities ) | 2026-12-09 |
| https://doi.org/10.1080/29974100.2026.2715475 | META OK (2026; Development and validation of the trust in AI scale (TA) | 2026-12-09 |
| https://doi.org/10.1080/29974100.2026.2758023 | META OK (2026; Beyond transparency: how real explanations, placebic ex) | 2026-12-09 |
| https://doi.org/10.1145/3637528.3671796 | META OK (2024; On Early Detection of Hallucinations in Factual Questio) | 2026-12-09 |
| https://doi.org/10.1145/3661145 | META OK (2024; Significant Productivity Gains through Programming with) | 2026-12-09 |
| https://doi.org/10.1145/3706598.3713923 | META OK (2025; Investigating LLM-Driven Curiosity in Human-Robot Inter) | 2026-12-09 |
| https://doi.org/10.1145/3715275.3732038 | META OK (2025; Position is Power: System Prompts as a Mechanism of Bia) | 2026-12-09 |
| https://doi.org/10.1145/3742413.3789065 | META OK (2026; Evaluating Generative AI in the Lab: Methodological Cha) | 2026-12-09 |
| https://doi.org/10.1145/3743724 | META OK (2025; Using Nonverbal Cues in Empathic Multi-Modal LLM-Driven) | 2026-12-09 |
| https://doi.org/10.1145/3772318.3791428 | META OK (2026; Who Does What? Archetypes of Roles Assigned to LLMs Dur) | 2026-12-09 |
| https://doi.org/10.1145/3772318.3791726 | META OK (2026; Who Controls the Conversation? User Perspectives on Gen) | 2026-12-09 |
| https://doi.org/10.1145/3772363.3798547 | META OK (2026; Does How We Talk About LLMs Matter? Effects of Mentalis) | 2026-12-09 |
| https://doi.org/10.1145/3805689.3806763 | META OK (2026; Prompt Governance? On Governing Technologies Governed b) | 2026-12-09 |
| https://doi.org/10.1145/3820253.3820269 | META OK (2026; AIKitchen: A Rapid Prototyping Framework for Exploring ) | 2026-12-09 |
| https://doi.org/10.1155/2024/7115633 | META OK (2024; The Self-Perception and Political Biases of ChatGPT) | 2026-12-09 |
| https://doi.org/10.1162/coli.a.615 | META OK (2026; The Conundrum of Trustworthy Research on Attacking Pers) | 2026-12-09 |
| https://doi.org/10.1609/iaseai.v2i1.43045 | META OK (2026; AI Safety Evaluations Need to Consider Cascading Effect) | 2026-12-09 |
| https://doi.org/10.18653/2026.nllp-1.26 | META OK (2026; What Drives an LLM’s Legal Reasoning? Measuring Faithfu) | 2026-12-09 |
| https://doi.org/10.18653/v1/2025.emnlp-main.396 | META OK (2025; Can LLMs Explain Themselves Counterfactually?) | 2026-12-09 |
| https://doi.org/10.18653/v1/2025.naacl-long.91 | META OK (2025; The Impact of Inference Acceleration on Bias of LLMs) | 2026-12-09 |
| https://doi.org/10.18653/v1/2025.nllp-1.20 | META OK (2025; Contemporary LLMs struggle with extracting formal legal) | 2026-12-09 |
| https://doi.org/10.18653/v1/2026.acl-long.674 | META OK (2026; MONETA: Multimodal Industry Classification through Geog) | 2026-12-09 |
| https://doi.org/10.18653/v1/2026.findings-acl.526 | META OK (2026; Characterizing Web Search in The Age of Generative AI) | 2026-12-09 |
| https://doi.org/10.23919/acc63710.2025.11107701 | META OK (2025; Using Large Language Models to Automate and Expedite Re) | 2026-12-09 |
| arXiv 2410.22118 | META OK (2024-10-29; The Impact of Inference Acceleration on Bias of LLMs) | 2026-12-09 |
| arXiv 2502.18156 | META OK (2025-02-25; Can LLMs Explain Themselves Counterfactually?) | 2026-12-09 |
| arXiv 2503.02068 | META OK (2025-03-03; Interactive Debugging and Steering of Multi-Agent AI Sy) | 2026-12-09 |
| arXiv 2505.00212 | META OK (2025-04-30; Which Agent Causes Task Failures and When? On Automated) | 2026-12-09 |
| arXiv 2505.04799 | META OK (2025-05-07; Maris: A Formally Verifiable Privacy Policy Enforcement) | 2026-12-09 |
| arXiv 2505.21091 | META OK (2025-05-27; Position is Power: System Prompts as a Mechanism of Bia) | 2026-12-09 |
| arXiv 2506.07829 | META OK (2025-06-09; Decentralizing Multi-Agent Reinforcement Learning with ) | 2026-12-09 |
| arXiv 2509.11176 | META OK (2025-09-14; Differentially-private text generation degrades output ) | 2026-12-09 |
| arXiv 2510.10943 | META OK (2025-10-13; The Social Cost of Intelligence: Emergence, Propagation) | 2026-12-09 |
| arXiv 2510.11560 | META OK (2025-10-13; Characterizing Web Search in The Age of Generative AI) | 2026-12-09 |
| arXiv 2511.01840 | META OK (2025-11-03; A Detailed Study on LLM Biases Concerning Corporate Soc) | 2026-12-09 |
| arXiv 2512.17896 | META OK (2025-12-19; XAgen: An Explainability Tool for Identifying and Corre) | 2026-12-09 |
| arXiv 2602.11510 | META OK (2026-02-12; AgentLeak: A Benchmark for Internal-Channel Privacy Lea) | 2026-12-09 |
| arXiv 2602.11924 | META OK (2026-02-12; Who Does What? Archetypes of Roles Assigned to LLMs Dur) | 2026-12-09 |
| arXiv 2602.13088 | META OK (2026-02-13; Puppets or partners? Governing cyborg propaganda in the) | 2026-12-09 |
| arXiv 2603.00088 | META OK (2026-02-16; AI Safety Evaluations Need To Consider Cascading Effect) | 2026-12-09 |
| arXiv 2603.05520 | META OK (2026-02-13; Information-Theoretic Privacy Control for Sequential Mu) | 2026-12-09 |
| arXiv 2603.10521 | META OK (2026-03-11; IH-Challenge: A Training Dataset to Improve Instruction) | 2026-12-09 |
| arXiv 2603.14688 | META OK (2026-03-16; AgentTrace: Causal Graph Tracing for Root Cause Analysi) | 2026-12-09 |
| arXiv 2603.25001 | META OK (2026-03-26; Rethinking Failure Attribution in Multi-Agent Systems: ) | 2026-12-09 |
| arXiv 2604.07956 | META OK (2026-04-09; MONETA: Multimodal Industry Classification through Geog) | 2026-12-09 |
| arXiv 2604.09443 | META OK (2026-04-10; Many-Tier Instruction Hierarchy in LLM Agents) | 2026-12-09 |
| arXiv 2604.17950 | META OK (2026-04-20; CADMAS-CTX: Contextual Capability Calibration for Multi) | 2026-12-09 |
| arXiv 2604.22708 | META OK (2026-04-24; Seeing the Whole Elephant: A Benchmark for Failure Attr) | 2026-12-09 |
| arXiv 2605.05007 | META OK (2026-05-06; Uno-Orchestra: Parsimonious Agent Routing via Selective) | 2026-12-09 |
| arXiv 2605.06788 | META OK (2026-05-07; Conformal Agent Error Attribution) | 2026-12-09 |
| arXiv 2605.06812 | META OK (2026-05-07; Towards Security-Auditable LLM Agents: A Unified Graph ) | 2026-12-09 |
| arXiv 2605.17467 | META OK (2026-05-17; VerifyMAS: Hypothesis Verification for Failure Attribut) | 2026-12-09 |
| arXiv 2605.19240 | META OK (2026-05-19; CASPIAN: Online Detection and Attribution of Cascade At) | 2026-12-09 |
| arXiv 2606.03467 | META OK (2026-06-02; StepFinder: A Temporal Semantic Framework for Failure A) | 2026-12-09 |
| arXiv 2606.03593 | META OK (2026-06-02; Making Embodied AI Reliable: A Community Agenda from Te) | 2026-12-09 |
| arXiv 2606.06788 | META OK (2026-06-05; Explain Like I'm 5 or Whatever I Choose: Evaluating the) - unrelated paper; CARMA ref [14] has a wrong ID, correct is 2605.06788 | 2026-12-09 |
| arXiv 2606.08323 | META OK (2026-06-06; "So There's a Catch-22 Here": How Early Adopters Who Bu) | 2026-12-09 |
| arXiv 2606.09071 | META OK (2026-06-08; REFLECT: Intervention-Supported Error Attribution for S) | 2026-12-09 |
| arXiv 2606.16118 | META OK (2026-06-15; Know Your Limits : On the Faithfulness of LLMs as Solve) | 2026-12-09 |
| arXiv 2606.16576 | META OK (2026-06-15; Can Agents Infer Environment from Interaction? Evidence) | 2026-12-09 |
| arXiv 2606.18276 | META OK (2026-06-05; Characterizing Opinion Evolution of Networked LLMs) | 2026-12-09 |
| arXiv 2607.25987 | META OK (2026-07-28; IH-Benchmark: A Conflict-Centered Benchmark for Instruc) | 2026-12-09 |
| arXiv 2608.02026 | META OK (2026-08-03; HPFA: Hypergraph-Based Paired Failure Attribution for L) | 2026-12-09 |
| arXiv 2608.14352 | META OK (2026-08-14; ATLAS: Discovering Agent Strategies through LLM-Guided ) | 2026-12-09 |
| arXiv 2608.14616 | META OK (2026-07-10; Traces of Abuse: How Generative AI Impacts Image-Based ) | 2026-12-09 |
| arXiv 2608.18575 | META OK (2026-08-19; Beyond LLM-Based Reasoning: Lightweight GNNs for Agent ) | 2026-12-09 |
| arXiv 2608.20627 | META OK (2026-08-20; When Failures Propagate: Causal Failure Attribution in ) | 2026-12-09 |
| arXiv 2608.23670 | META OK (2026-08-24; Automata from Agent Traces: Failure and Next-Step Predi) | 2026-12-09 |
| arXiv 2608.24361 | META OK (2026-08-25; Adaptive Influence Graphs for Failure Attribution in Mu) | 2026-12-09 |
| arXiv 2608.25920 | META OK (2026-08-26; Repair or Resample? Rethinking Failure Debugging in LLM) | 2026-12-09 |
| arXiv 2608.27797 | META OK (2026-08-28; CEDAR: Automata as Verifiable Interfaces for Language-G) | 2026-12-09 |
| arXiv 2608.29646 | META OK (2026-08-30; Cascade Failure Attribution for Multi-Agent Systems) | 2026-12-09 |
| arXiv 2609.07461 | META OK (2026-09-07; Temporal-Causal Inference for Reinforcement Learning vi) | 2026-12-09 |
| arXiv 2609.18306 | META OK (2026-09-16; Bias Amplification in Multi-Agent Network: How Biased A) | 2026-12-09 |
| arXiv 2610.01256 | META OK (2026-10-01; DeFA: Dependency-Guided Failure Attribution for LLM Age) | 2026-12-09 |
| arXiv 2610.09793 | META OK (2026-10-07; Formal Runtime Verification for Tool-Using LLM Agents: ) | 2026-12-09 |
| arXiv 2610.13105 | META OK (2026-10-09; Can Failed Trajectories Reveal Where Agents Go Wrong? A) | 2026-12-09 |
| arXiv 2610.16039 | META OK (2026-10-12; When Agents Talk, Secrets Travel: Topology-Driven Leaka) | 2026-12-09 |
| arXiv 2610.28811 | META OK (2026-10-20; A Mechanistic Study of Automated Failure Attribution in) | 2026-12-09 |
| arXiv 2610.29530 | META OK (2026-10-21; Residual-Based Causal Discovery via Pretrained In-Conte) | 2026-12-09 |
| arXiv 2610.32060 | META OK (2026-10-23; Understanding Communication Failures in Multi-Agent LLM) | 2026-12-09 |
| arXiv 2610.39547 | META OK (2026-10-29; Assuring Learning-Enabled Cyber-Physical Systems with F) | 2026-12-09 |
| arXiv 2611.12100 | META OK (2026-11-09; FALC: An Artifact-Centric Life Cycle Model and Research) | 2026-12-09 |
| arXiv 2611.12167 | META OK (2026-11-09; FraudBench: A Legal Evaluation of AI Deception) | 2026-12-09 |
| arXiv 2611.16526 | META OK (2026-11-12; Lost in Delegation: Studying the Effectiveness of Task ) | 2026-12-09 |
| arXiv 2611.21804 | META OK (2026-11-16; Corrupting Ties: Investigating Robustness to Bias Injec) | 2026-12-09 |
| arXiv 2611.26538 | META OK (2026-11-19; LLM GerryMandering: Separating Interactions from Additi) | 2026-12-09 |
| arXiv 2611.28706 | META OK (2026-11-21; SkillLens: An Interactive Human-LLM System for Diagnosi) | 2026-12-09 |
| arXiv 2610.18780 (new in Task 7) | abstract read 2026-12-09; limitations and keywords read | 2026-12-09 |
| arXiv 2610.17805 (new in Task 7) | abstract read 2026-12-09; limitations and keywords read | 2026-12-09 |
| arXiv 2611.14980 (new in Task 7) | abstract read 2026-12-09 | 2026-12-09 |
| arXiv 2607.06256 (new in Task 7) | abstract read 2026-12-09 | 2026-12-09 |
| arXiv 2610.08101 (new in Task 7) | abstract read 2026-12-09 | 2026-12-09 |
| arXiv 2608.00711 (new in Task 7) | abstract read 2026-12-09 | 2026-12-09 |
| arXiv 2608.23252 (new in Task 7) | abstract read 2026-12-09 | 2026-12-09 |
| arXiv 2610.38869 (new in Task 7) | abstract read 2026-12-09 | 2026-12-09 |
