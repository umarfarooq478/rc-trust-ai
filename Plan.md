# Plan.md: RC Trust Internship 2027 Research Domain Exploration

Deadline for the online form: **31 Dec 2026**. Results around end of Jan / early Feb 2027.
Plan written: 2026-11-30. Seven tasks, one per day. If Task 1 starts on 1 Dec, Task 7 finishes by 7 Dec, which leaves about three weeks for polishing, reading and submitting.

## Global rules (apply to every task)
- Every claim about a group, person, paper or project needs a link I actually opened. Anything I could not verify is labelled **[UNVERIFIED]**. No invented names, papers, projects or quotes.
- Date every finding (date accessed) and prefer 2024–2026 evidence.
- Frame everything through trust (robustness, privacy, explainability, safety, evaluation, human-AI trust). A pure capabilities topic is a weak fit.
- CARMA is the main hook. Every shortlisted group gets an explicit "CARMA extension in 90 days" line. If no group fits, say so plainly.
- Be blunt about weak profile fit and say what would fix it.
- Each taskN-output.md contains: Summary (3–5 lines) · Main artifact · Open questions / [UNVERIFIED] · Sources (link + date accessed) · Handoff to Task N+1.
- Before each task, re-read Plan.md and all earlier taskN-output.md files. If an earlier output turns out wrong, record the correction in the current file and never silently edit the earlier one.
- Questions for the user are asked in one batch at the start of a task, then I wait.
- Funnel: **ALL groups → ~8 → 4 → 3 topic candidates → 1 primary + 1 backup**.
- Tools: web fetch / search for rc-trust.ai, Google Scholar, DBLP, arXiv, Semantic Scholar, OpenReview, group sites and GitHub. If a source is blocked from this environment, I log it as [UNVERIFIED] and don't guess.

---

## TASK 1: Map the landscape
**Objective:** Build a complete, sourced inventory of every research group at RC Trust.

**Inputs:** Plan.md; the "Profile" and "Program context" in the brief. No earlier outputs.

**Steps**
1. Re-check the program page https://rc-trust.ai/career/internship-program: dates, eligibility, form fields, any statement on contacting PIs, any list of hosting groups. Log any change against the brief.
2. Crawl https://rc-trust.ai/groups. List every PI group and YIG, and open each group page and each PI's profile.
3. For each group, record lead, type (PI/YIG), university (RUB / TU Dortmund / UDE), discipline, core areas, keywords and members if listed.
4. Read https://rc-trust.ai/news (last 18 months: Jun 2025 – Nov 2026) and the newsletter PDFs. Extract intern mentions, new hires, new projects, awards and open positions.
5. Search the site for "intern", "internship" and "visiting" to fill the "Hosted interns before?" column. Use Y, N or unknown with evidence.
6. Rate GenAI/LLM relevance and Multi-agent / reliability / XAI relevance (High/Med/Low/None) from the group's own pages, and justify each rating with a keyword or paper.
7. Count PIs and YIGs found and compare them with the expected ~14 PIs, 4 YIGs and 50+ PhD researchers. Explain any gap.

**Output file:** `task1-output.md`
- Sections: Summary · Program re-check (table: item | brief said | site says | link) · GROUP INVENTORY · Counts vs expected · Open questions · Sources · Handoff.
- GROUP INVENTORY columns: Group | Lead | Type (PI/YIG) | University | Discipline (CS/Stats/Psych/Security) | Core research areas | Keywords | GenAI/LLM relevance | Multi-agent / reliability / XAI relevance | Hosted interns before? (Y/N/unknown) | Source links

**Exit criterion:** Every group listed on the site appears in the table. The PI and YIG counts are reported against the expected 14 and 4, with discrepancies explained. Every row has at least one opened source link.

**Narrowing:** All groups in → all groups out, plus a flagged longlist of about 12 to feed Task 2.

---

## TASK 2: Profile each group in depth
**Objective:** Produce a dossier per group so the top 8 can be chosen on evidence.

**Inputs:** task1-output.md (inventory and longlist).

**Steps**
1. Do a quick-pass on all longlisted groups first: lead's Google Scholar, DBLP and Semantic Scholar profile; arXiv search for 2024–2026 papers.
2. Collect per group: publications 2024–2026 with venues, active projects and grants (DFG, ERC, BMBF, EU), current PhD topics, recent hires, open positions, and any intern evidence (acknowledgements, intern-co-authored papers, news).
3. Check code and data: GitHub org, HuggingFace, released datasets and tools.
4. Estimate GenAI activity: share of 2024–2026 papers touching LLMs / generative models, plus venues (NeurIPS, ICML, ICLR, ACL, EMNLP, AAAI, FAccT, CCS, USENIX and others).
5. Write a one-page dossier for each group: focus, 3–5 key recent papers (with links), methods and tools, datasets, GenAI activity level, intern-hosting signals, and a **CARMA extension** line.
6. Rank by GenAI relevance and research activity, then pick the top 8.

**Output file:** `task2-output.md`
- Sections: Summary · Ranking table (Group | GenAI activity | Activity 2024–26 | Intern signals | CARMA fit (High/Med/Low/None) | Keep? Y/N + reason) · GROUP DOSSIERS (one page each: Focus | 3–5 key papers | Methods & tools | Datasets | GenAI activity | Intern signals | CARMA extension | Profile-fit blunt note) · Open questions · Sources · Handoff.

**Exit criterion:** Every longlisted group has a dossier with at least 3 verified recent papers (or an explicit note that fewer exist). The top 8 are chosen with written reasons, and every dropped group has a one-line reason.

**Narrowing:** ~12 longlisted → 8.

---

## TASK 3: Score alignment
**Objective:** Rank the 8 groups with a transparent weighted rubric and test whether the ranking is stable.

**Inputs:** task1-output.md, task2-output.md, plus answers to my batched questions about skills and preferences.

**Steps**
1. Ask my one batch of questions first: languages and frameworks I know, GPU or compute access, whether I want theory or empirical work, any topics to avoid, how much formal-methods background I have (for the weakly-hard real-time work), and what I know about LLM weight-space programming (shareable?).
2. Score each group (0–max) on the rubric, with a one-line justification and link per score:
   - Interest alignment with my profile (25)
   - Group's recent GenAI/LLM output (20)
   - Likely strength of an open gap (15)
   - Feasibility in 90 days (15)
   - Fit with my skills (15)
   - Signals of hosting and mentoring interns (10)
3. Sensitivity check: re-score with each weight shifted by ±5 (compensating on the others to keep the sum at 100) and report whether the top 4 changes.
4. Add a blunt note where my profile is weak for a group and what would fix it.

**Output file:** `task3-output.md`
- Sections: Summary · Questions asked and answers · ALIGNMENT MATRIX (Group | six criterion scores | Total | one-line justification each, sorted by total) · Sensitivity table (Scenario | Top 4 | Changed? Y/N) · Weak-spot notes · Open questions · Sources · Handoff.

**Exit criterion:** All 8 groups are scored on all six criteria with justifications, the sensitivity table is complete, and the top 4 is selected. Any ties or unstable placements are explained.

**Narrowing:** 8 → 4.

---

## TASK 4: Mine research gaps
**Objective:** Find real, still-open gaps in the 4 shortlisted groups' work and check that each is not already solved.

**Inputs:** task2-output.md (key papers), task3-output.md (top 4).

**Steps**
1. For each of the 4 groups, read 3–5 recent papers in full where possible (arXiv/open versions). Extract stated limitations, future work and open questions with section references.
2. For each candidate gap, search arXiv, Semantic Scholar, OpenReview and Google Scholar for 2025–2026 work that already addresses it. Record the queries used and what was found.
3. Mark each gap as open, partially addressed or solved, with proof (the searches and closest papers).
4. Link each gap to GenAI, multi-agent systems and CARMA, and judge novelty (1–5).
5. Keep gaps that are open, tractable in 90 days and framed through trust.

**Output file:** `task4-output.md`
- Sections: Summary · GAP REGISTER (10–15 gaps) · Rejected gaps (already solved, with the paper that solved them) · Open questions · Sources · Handoff.
- GAP REGISTER columns: Gap | Group | Evidence (paper + section) | Still open? (with proof: queries, date, closest prior work) | Link to GenAI / multi-agent / CARMA | Novelty (1–5)

**Exit criterion:** 10–15 gaps, each with a paper-and-section citation and an explicit novelty check. Each of the 4 groups has at least 2 gaps, or an explanation of why not.

**Narrowing:** 4 groups → the best ~6 gaps (shortlist marked in the register).

---

## TASK 5: Evaluate the gaps and form topics
**Objective:** Turn the best gaps into 3 concrete, feasible internship topics.

**Inputs:** task3-output.md, task4-output.md.

**Steps**
1. Cluster the shortlisted gaps and pick 3 topics. At least one should exploit CARMA directly, if any gap permits.
2. For each topic, write: research question, method sketch, data and compute needs, 90-day milestones (aligned to weeks), expected output (workshop paper, tool, dataset), risks and mitigations, and why this group is the right host.
3. Check each topic against my skills and compute access from Task 3, and against publishability within 90 days (target venues and deadlines for workshops in 2027).
4. Rank the 3 topics and select 1 primary and 1 backup (the backup ideally at a different group).

**Output file:** `task5-output.md`
- Sections: Summary · TOPIC CANDIDATES table (Topic | Group | RQ | Method | Data/compute | Output | Top risk | CARMA link | Gap novelty | Feasibility | Total) · Half-page pitch per topic · Primary/backup recommendation with reasons · Open questions · Sources · Handoff.

**Exit criterion:** Three topics are complete on every required field, the primary and backup are chosen, and each topic names at least one target venue.

**Narrowing:** 3 topics → 1 primary + 1 backup.

---

## TASK 6: Select and pitch
**Objective:** Produce the application-ready pitch for the primary topic, with the backup prepared.

**Inputs:** task1 to task5 outputs.

**Steps**
1. Confirm primary and backup. Re-check on the site whether contacting PIs before applying is appropriate (internship page, FAQ, and the "no email applications" rule). Only draft an email if this is acceptable.
2. Write the one-page research pitch.
3. Explain how my background connects to the host group's recent work, citing their papers: CARMA, the weakly-hard real-time project, and the LLM weight-space programming paper. Be honest about the status of each (CARMA complete but unpublished, the NeurIPS paper in progress).
4. Write 3–4 sentences adapted for the application form, plus the same for the backup topic.
5. Draft an optional short, respectful email to the group lead (or to the internship contact instead, if that is what the site says).

**Output file:** `task6-output.md`
- Sections: Summary · Contact-policy check (what the site says, link) · ONE-PAGE RESEARCH PITCH (Title | Motivation | Gap | RQ | Approach | 12-week plan | Deliverables | My fit) · Form text (primary, backup) · Optional email draft · Open questions · Sources · Handoff.

**Exit criterion:** The pitch fits one page, every group paper cited is verified, the form text is 3–4 sentences, and the contact policy is documented.

**Narrowing:** Final selection locked (1 primary + 1 backup).

---

## TASK 7: Verify, red-team, final report
**Objective:** Verify everything, attack the pitch, and deliver the final report.

**Inputs:** all earlier outputs.

**Steps**
1. Re-open every link from Tasks 1–6 and confirm every name, title, venue, year and quote. Fix or flag anything that fails. Flag group pages that look outdated (last update dates, dead links).
2. Re-check the program page and deadlines once more.
3. Red-team the pitch: reasons the group might reject it (too broad, already done, too compute-heavy, weak fit, scooped by new 2026 papers). Run one more arXiv scan for the primary gap. Fix the weaknesses and record what changed.
4. Compose the final report in the required 10-section format and build the pre-deadline checklist (papers to read, skills to brush up, profile updates such as getting CARMA on arXiv, GitHub, CV and a short research statement, with dates before 31 Dec 2026).

**Output file:** `task7-output.md`
- Sections: Summary · FINAL REPORT (1. Recommendation · 2. Why this group · 3. The gap · 4. Proposed 90-day project · 5. Alignment scorecard (top 4) · 6. Runner-up options and why they lost · 7. Risks and mitigations · 8. Application-ready text + optional email · 9. Pre-deadline action list · 10. Sources grouped by task) · Verification log (link | status | date) · Red-team log (objection | fix) · Corrections to earlier outputs · Open questions.

**Exit criterion:** Every link has a verification status, the red-team issues are fixed or accepted explicitly, and the report contains all 10 sections with the checklist dated.

**Narrowing:** Final: 1 primary + 1 backup, with the top 4 scorecard.

---

## Funnel summary
| Task | In | Out |
|---|---|---|
| 1 | all groups on site | all groups inventoried + ~12 longlist |
| 2 | ~12 | 8 |
| 3 | 8 | 4 |
| 4 | 4 groups | 10–15 gaps → ~6 shortlisted |
| 5 | ~6 gaps | 3 topics → 1 primary + 1 backup |
| 6 | 3 topics | locked pitch |
| 7 | pitch | verified, red-teamed final report |
