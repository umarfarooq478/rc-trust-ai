# Task 6 Output: Select and Pitch

Date: 2026-12-09. Locked: **primary T1 (Zafar group), backup T2 (Singh group)**. Stay: 1 June to 30 August 2027.

## Summary

- Pitch for T1 is written (one page, below) with form text for T1 and for the backup T2.
- **Contact policy: do not email anyone.** The program page rules out email applications and individual inquiries. No PI email is drafted.
- Every group paper cited was opened and its authors and title confirmed on arXiv on 2026-12-09.
- Honesty points built into the pitch: CARMA is complete but not yet submitted; its resolution step did not help the stronger judge; most of the dense-candidate gain on step accuracy comes from numbering the log; the weakly-hard real-time work is a course project; there is no weight-space paper.
- Corrections to earlier files: (1) CARMA's actual title in the PDF is "CARMA: Candidate-based Attribution of Root Failures in LLM Multi-Agent Systems", not "Cascade-Aware Root Cause Analysis in Multi-Agent Systems" as in the original brief. (2) *Lost in Delegation* is about **generative search** with purpose-built pre- and post-cutoff datasets (not generic QA); Task 5's data line is updated below. (3) The Singh paper's title is "AI Safety Evaluations Need To Consider Cascading Effects" (Neumann and Singh).

## Contact-policy check (accessed 2026-12-09)

What the internship page says (https://rc-trust.ai/career/internship-program):
- "Due to the high volume of emails we receive, we are unable to respond to individual inquiries about the internship program. Please do not contact our central office email address regarding internship applications."
- "Applications are accepted only through the online form, not by email."
- All applicants are informed of the outcome by email around the end of January or beginning of February 2027.
- Deadline 31 December 2026; up to 90 days; fully funded; English.

What the application form says (https://rc-trust.ai/apps/internship-application-form.php, HTTP 200, 5 steps): lists internship@rc-trust.ai under "Questions about the program?". Required PDFs in English: CV, transcript of records, motivation letter (max 2 pages). Only step 1 is visible without submitting; how step 3 ("Your research stay") asks for host or topic is **[UNVERIFIED]**.

Discrepancy to flag: the program page text still says "The form is currently being prepared" and "2027 applications will open soon", but the form URL is live. Treat the form as live; re-check in Task 7.

Neither page says anything about contacting a PI directly before applying. They do say individual inquiries will not be answered and the central office must not be contacted about applications.

**Decision: no email.** Writing to a PI would cut against the "apply only through the form" rule and a mail to the team is explicitly discouraged. The motivation letter and form text carry the pitch. Intern interviews (e.g. Daniil Filienko, September 2025) describe a mentor-guided project assigned after acceptance, so topics are refined inside the stay [https://rc-trust.ai/news/news-detail/internship-program-daniil-filienko].

Compute note from the same interview: "this program gives you everything you need - time, computational resources, and a supportive, collaborative environment." This is one intern's statement; it does not say GPUs. The pitch still uses API models only.

## ONE-PAGE RESEARCH PITCH

**Title.** Where Did the Delegation Fail? Attributing Failures in Orchestrator–Executor LLM Pipelines

**Motivation.** LLM systems increasingly delegate work to tools and other LLMs. *Lost in Delegation* (Stojanovska, Kirsten, Swazinna, Zafar; arXiv 2611.16526) finds that delegation gives no consistent accuracy gain over non-delegated setups and can substantially degrade accuracy when the task needs knowledge the orchestrator lacks. Its discussion (Sec. 7) traces failures to the delegation boundary: executor retrieval failures and supporting evidence do not reach the orchestrator, and prompting fixes help only inconsistently. For a user, this is a trust problem: a wrong answer arrives with no sign of which side failed.

**Gap.** The paper measures outcomes; it does not say which component failed in a given run. Failure-attribution work (Who&When and 12 later methods, e.g. Conformal Agent Error Attribution, 2605.06788; REFLECT, 2606.09071) targets flat multi-agent traces. A 2026 study of communication failures (2610.32060) states that tool-heavy settings are outside its corpus. A 2026 repair study (2608.25920) warns that failure symptoms do not uniquely identify a root cause. I found no attribution method for the orchestrator–executor boundary (arXiv and OpenAlex searches, 2026-12-09; absence in a search is not proof).

**Research question.** In a failed delegated run, can we assign the failure to (a) executor retrieval, (b) evidence lost at the handoff, or (c) orchestrator synthesis, and does the assignment hold up when we intervene on that component?

**Approach.** (1) Reuse the delegation modes and pre/post-cutoff question design of *Lost in Delegation* (data availability [UNVERIFIED]); log every handoff. (2) Ground truth by intervention: replay the run, patch only the evidence or only the synthesis, regenerate downstream, and record which patch removes the failure. (3) Compare attribution methods against that ground truth: the LLM-judge baselines and the CARMA candidate-scoring method from my own work, plus a handoff-aware variant. (4) Report accuracy, calibration, and where ground truth is ambiguous. All with API models; no GPU needed.

**12-week plan (1 Jun to 30 Aug 2027; week 13 is buffer).**
- W1–2: read the group's delegation code and papers; reproduce one headline result; fix the trace schema.
- W3–4: instrument handoffs; collect a pilot set of failures.
- W5–6: build the intervention-replay harness; check how often patches flip outcomes.
- W7–8: run baselines and CARMA-style attribution.
- W9–10: full runs; paired bootstrap and McNemar tests; calibration.
- W11: optional test of attribution-guided selective evidence passing.
- W12: write-up with the mentor. W13: buffer and release.

**Deliverables.** A workshop-paper draft (target: a late-2027 workshop; calls not yet announced) and a small labelled delegation-failure trace set with code, released if the group agrees.

**My fit.** I am an MS CS student at FAST-NUCES Islamabad working on LLM multi-agent failure attribution. My paper *CARMA: Candidate-based Attribution of Root Failures in LLM Multi-Agent Systems* is complete but not yet submitted to a venue; the code, data and baseline reproductions are in a repository I will make public. Under a fixed protocol I reproduced the Who&When All-at-Once judge within two points of published values (52.4% agent, 14.3% step accuracy). Our dense candidate scoring cut how often the judge picks an injected later error from 45.9% and 33.3% to 5.4% and 14.4% (p < 0.001). Honest limits: much of the step-accuracy gain comes from numbering the log, and the cascade-aware re-ranking step never changed the stronger judge's prediction because its confidence is badly calibrated (ECE 0.38). That is why I want a ground truth by intervention and a group that works on trustworthy delegation. I also did a weakly-hard real-time scheduling project in an Advanced OS course (a course project, not a publication).

(Length check: about one page at normal formatting. Task 7 will trim if the PDF overruns.)

## Form text

Reminder from the form: the motivation letter is max 2 pages; the form's summary field limits are [UNVERIFIED]. Text below is written to fit 3–4 sentences each.

**Primary (T1, Zafar group).**
"I want to join Prof. Zafar's group to study where LLM delegation fails. The group's paper *Lost in Delegation* shows that orchestrator–executor setups can degrade accuracy and traces failures to the delegation boundary, but it does not say which side failed in a given run. I will build an intervention-based ground truth and test whether attribution methods, including CARMA, my complete but unsubmitted work on root-failure attribution in multi-agent systems, can localise failures at that boundary. I can work with API models only and aim to leave a workshop paper and a labelled trace set."

**Backup (T2, Singh group).**
"I want to join Prof. Singh's group to turn the cascading-effects argument of *AI Safety Evaluations Need To Consider Cascading Effects* into something measurable. I will trace how an upstream error propagates through the components of a multi-agent pipeline and produce an audit artefact a reviewer can read, using the tracing from my complete but unsubmitted CARMA work on failure attribution. The artefact would be checked through an informal expert walk-through, with no study of participants. Expected output: an audit protocol, open traces and a short paper."

## Optional email

None drafted, per the contact-policy check above.

## Open questions / [UNVERIFIED]

- How the form's "Your research stay" step collects host or topic choice (only step 1 visible).
- Whether the *Lost in Delegation* datasets and code are public.
- Whether the Zafar group already has an intern or student on delegation attribution (cannot be tested without contact).
- Form field length limits.
- Which workshops (if any) will accept the paper: calls not published yet.
- Pitch length on a printed page is estimated, not rendered.
- The user's statement of CARMA status ("not submitted yet") is taken as given.

## Sources (accessed 2026-12-09)

- https://rc-trust.ai/career/internship-program
- https://rc-trust.ai/apps/internship-application-form.php
- https://rc-trust.ai/news/news-detail/internship-program-daniil-filienko
- arXiv 2611.16526 (Lost in Delegation; abstract; Sec. 7 read in Task 4), 2603.00088 (AI Safety Evaluations Need To Consider Cascading Effects; Secs. 5–6 read in Task 4), 2602.11924, 2502.18156, 2610.32060, 2608.25920, 2606.09071, 2605.06788 (abstracts or sections as noted in task4/task5 files)
- CARMA PDF supplied by the user (abstract and conclusion read)
- task1–task5 outputs.

## Handoff to Task 7

- Re-open every link in Tasks 1–6 and verify names, titles, venues, years, quotes. Re-check the form status and the program page discrepancy.
- Red-team the T1 pitch: already done by *Lost in Delegation* authors? too broad? scooped by new 2026 papers? Run one more arXiv scan for "delegation" attribution.
- Build the FINAL REPORT (10 sections) and the dated pre-deadline checklist: put CARMA on arXiv if the user and their supervisor agree, make the repo public, update CV, write the motivation letter (max 2 pages) from this pitch, get transcript PDF, test the form. Deadline 31 December 2026.
