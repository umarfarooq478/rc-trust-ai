# Task 1 Output: Map the Landscape

Date of work: 2026-11-30. All sources below were opened on that date (pages fetched directly from rc-trust.ai).
Ratings in the inventory (GenAI/LLM relevance, Multi-agent / reliability / XAI relevance) are **my judgment** from the group's own page text and the news items cited. They are not statements by RC Trust. Task 2 will check them against publications.

## 1. Summary
- I crawled the groups overview, the PI page, the YIG page, the internship page and form, every group page that exists (17 pages), the full news archive (23 pages, 16 Apr 2025 – 30 Nov 2026) and the 8 newsletters of 2026.
- **Found 14 PIs (matches the expected 14) and 4 YIGs (matches the expected 4).** One extra entry, Dr. Linara Adilova's "Understanding Deep Learning Structure", appears on the overview page but on neither the PI nor YIG list, and the news says she is leaving (Section 4).
- Intern hosting is documented for 6 groups: Zafar (AISOC), Köbis (HUAM), Barbareschi, Singh, Neider and Habernal. Pauly hosted an Erasmus trainee, which is a different programme.
- Strongest early signals for your profile: **Neider** (verification, an LLM-verification intern in 2026, a new PhD with a multi-agent-systems background), **Wischnewski YIG** (a new researcher on human control over AI agents, 25 Nov 2026), **Zafar/AISOC** (LLM evaluation, faithful explanations, trust), **Mayer** (agentic AI postdoc, generative-AI hires).
- Two program-page facts that affect you: students **enrolled at a hosting university are not eligible**, and the page says the team **cannot answer individual inquiries about the program** (Section 3).

## 2. Program re-check (rc-trust.ai/career/internship-program, accessed 2026-11-30)

| Item | Brief said | Site says | Link |
|---|---|---|---|
| Deadline | 31 Dec 2026 | 31 December 2026, one round per year | [internship page](https://rc-trust.ai/career/internship-program) |
| Duration | up to 90 days | Up to 90 days; "usually summer", other dates by agreement with host group | same |
| Funding | fully funded | Travel, accommodation and living costs fully funded | same |
| Results | end Jan / early Feb 2027 | Around end of January or beginning of February 2027 | same |
| Application | online form, no email | Online form only; email applications not considered | same |
| Form status | not stated | **The page text says "2027 applications will open soon" and "form is currently being prepared", but the form is live** at [apps/internship-application-form.php](https://rc-trust.ai/apps/internship-application-form.php): 5 steps (Personal information, Academic background, Your research stay, Summary, Confirmation), about 15 min, needs PDFs in English: CV, transcript of records, motivation letter (max. 2 pages). I could only see step 1; steps 2–3 (probably where a group is chosen) load dynamically. | form + [application-form page](https://rc-trust.ai/career/internship-program/application-form) |
| Scale | ~14 PIs, 50+ PhDs, 4 YIGs | 14 PIs, 50+ PhD researchers, 4 YIGs, 3 universities | internship page |
| Eligibility | n/a | Mainly Master's and PhD students; strong background in CS, statistics, psychology or security; **"Students enrolled at a hosting university are not eligible"** | internship page (FAQ) |
| Contacting people | "check if appropriate" | "Due to the high volume of emails we receive, we are unable to respond to individual inquiries about the internship program. Please do not contact our central office email address regarding internship applications." The form page lists internship@rc-trust.ai for program questions. **Nothing is said about writing to PIs directly.** | internship page, form page |
| Past intern topics | privacy-preserving NLP, safe RL, diversity in LLM responses, strategic reasoning in human-AI interaction, VR body mapping | Confirmed on the page (Filienko, Reimann, Upadhyay, Hanaveriesa, Peng) | internship page |

## 3. Things you must check yourself before Task 2
1. **Are you enrolled at Ruhr University Bochum, TU Dortmund or University of Duisburg-Essen?** If yes, you are not eligible and the whole search is moot. I assume not.
2. The form says "Explore our research groups" first, so naming a group in the form is likely expected; I'll verify what steps 2–3 ask in Task 6/7 if possible.

## 4. GROUP INVENTORY

Legend: GenAI = GenAI/LLM relevance. MAR = Multi-agent / reliability / XAI relevance. Interns: Y = documented hosting, N = no evidence found, unknown = no evidence either way.
Group pages: `https://rc-trust.ai/groups/<slug>`. Slugs are given in the Source column. "Opened" means I read the page text.

### Principal Investigators (14)

| # | Group | Lead | Type | University | Discipline | Core research areas (from group page) | Keywords | GenAI | MAR | Interns before? | Source links |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Verification and Formal Guarantees of Machine Learning | Prof. Daniel Neider | PI | TU Dortmund | CS | Practical formal-methods tools to make AI "safe, reliable, and trustworthy"; collaborates with IT security, statistics, psychology | verification, formal methods, safe RL, transformer verification, LLM verification, temporal logic | **Med–High** (a Ruhr Fellow studies transformer verification, news 14.07.2026; an intern on LLM verification and program analysis announced in Newsletter 2026-03; ICST paper on code review 27.05.2026) | **High** (new PhD Paul Fink: formal methods, multi-agent systems, algorithmic game theory, temporal logics, Newsletter 2026-06; reliability and verification are the core topic) | **Y**: Chris Reimann (safe RL, 2 months, news 27.10.2025); Alexis Mercier des Rochettes (CNRS/ENS Paris-Saclay, LLM verification, Newsletter 2026-03) | [page](https://rc-trust.ai/groups/verification-and-formal-guarantees-of-machine-learning), [Reimann story](https://rc-trust.ai/news/news-detail/learning-to-trust-ai-research-intern-chris-reimann-on-his-time-at-rc-trust), [Newsletter 03](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_3_small.pdf), [Newsletter 06](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_06_small.pdf) |
| 2 | Artificial Intelligence and Society (AISOC) | Prof. Muhammad Bilal Zafar | PI | Ruhr University Bochum | CS | Quantifying LLMs' understanding of the world; measuring and calibrating trust in AI (bias, unfaithful explanations, hallucinations); impact of quantization and token pruning on performance | LLM evaluation, trust calibration, explanation faithfulness, bias, efficient deployment | **High** (ACL 2026 and ACL Findings 2026 work: generative search; new PhD Tamara Stojanovska on benchmarks beyond benchmarks) | **Med–High** (faithful explanations and trust measurement are explicit; reliability of LLMs; Elisabeth Kirsten gave an invited talk "From Tool-Using LLMs to Orchestrated Agent Systems", Newsletter 2026-07/08, host group not stated on the page I read, **[UNVERIFIED]** that this is AISOC work) | **Y**: Mihir Upadhyay (diversity in LLM responses, May 2025, mentor PhD student Elisabeth; Zafar named as prior co-author); Debtanu Datta joins Zafar's group (Newsletter 2026-06) | [page](https://rc-trust.ai/groups/artificial-intelligence-and-society), [Upadhyay story](https://rc-trust.ai/news/news-detail/from-brainstorming-to-breakthrough), [Newsletter 06](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_06_small.pdf) |
| 3 | Trustworthy Human Language Technologies (TrustHLT) | Prof. Ivan Habernal | PI | Ruhr University Bochum | CS | Privacy-preserving NLP (differential privacy, text rewriting, private data generation); legal NLP (argument mining, summarisation, legal QA for laypeople) | privacy, DP, synthetic text, legal NLP, LLM memorisation | **High** (LLM privacy and legal NLP; talks "When language models remember too much", ACL 2026 work) | **Med** (privacy and reliability of legal AI: "AI is miles away from being a reliable tool in courts", news 19.06.2026) | **Y**: Daniil Filienko (privacy-preserving synthetic text, Sep 2025) | [page](https://rc-trust.ai/groups/trustworthy-human-language-technologies), [Filienko story](https://rc-trust.ai/news/news-detail/internship-program-daniil-filienko) |
| 4 | Human-AI Interaction (HAII) | Prof. Sven Mayer | PI | TU Dortmund | CS (HCI) | Design, build and evaluate human-centred intelligent systems from AR/VR to mobile and robotic platforms | HCI, generative AI, agentic AI, intelligent user interfaces, usable security | **High** (new hire Fiona Lau, "human-centered generative AI", news 27.04.2026; postdoc contribution on agentic AI, Newsletter 2026-03) | **Med–High** (agentic AI, human oversight; but HCI-driven, not formal) | unknown | [page](https://rc-trust.ai/groups/human-ai-interaction), [Newsletter 03](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_3_small.pdf) |
| 5 | Human Understanding of Machines and Algorithms (HU[AM]) | Prof. Nils Köbis | PI | Univ. Duisburg-Essen | Psych / Social sciences | How AI shapes human behaviour: cooperation, trust, ethics, delegation; behavioural experiments, surveys, experience sampling | delegation to AI, dishonesty, corruption and AI, human-AI cooperation | **Med–High** (studies of delegation to AI/LLMs; LLMs as participants in the intern project) | **Med** (trust and behaviour; "Delegation to AI can increase dishonest behavior", news 17.09.2025) | **Y**: Nadya Hanaveriesa (strategic reasoning with LLMs, summer 2026) | [page](https://rc-trust.ai/groups/human-understanding-of-machines-and-algorithms), [Hanaveriesa story](https://rc-trust.ai/news/news-detail/from-rc-trust-intern-to-phd-researcher) |
| 6 | Security and Privacy in Socio-technical Systems | Prof. Rebekah Overdorf | PI | Ruhr University Bochum | Security | Manipulation of what users see online: detect, understand, mitigate it; attacks to inform defences; "restore trust in information" | disinformation, platform manipulation, bot detection, digital forensics | **Med** (propaganda/bot detection "in the age of LLMs" mentioned in the newsletter; DFG project on AI-supported forensics and AI evaluation, 26.03.2026) | **Low–Med** | unknown | [page](https://rc-trust.ai/groups/security-and-privacy-in-socio-technical-systems), [DFG forensics news](https://rc-trust.ai/news) (item 26.03.2026) |
| 7 | Compliant & Accountable Systems | Prof. Jat Singh | PI | Univ. Duisburg-Essen | CS and Law | Computer science and law: governance, audit, rights, privacy, safety and trust of emerging data-driven technologies | accountability, audit, AI supply chains, regulation, evaluation practice | **Med** (Agathe Balayn: AI supply chains and evaluation practices, news 08.09.2026) | **Med–High** (audit and accountability of AI systems) | **Y**: Alice Qian Zhang joins Singh's group (Newsletter 2026-06) | [page](https://rc-trust.ai/groups/compliant-and-accountable-systems), [Newsletter 06](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_06_small.pdf) |
| 8 | Causality | Prof. Alexander Marx | PI | TU Dortmund | Stats / ML | Causal discovery and inference; links to OOD generalisation, representation learning, information theory; DFG project CD-ReF (falsification-based causal discovery) | causal discovery, OOD generalisation, foundation models (potential thesis topic) | **Low–Med** (page mentions "potentially foundation models") | **Med** (robustness/generalisation; causal explanations, news 05.08.2026) | unknown | [page](https://rc-trust.ai/groups/causality) |
| 9 | Trustworthy Machine Learning / Data Science and Data Engineering | Prof. Emmanuel Müller | PI | TU Dortmund | CS | Unsupervised ML, explainable and interpretable models, uncertainty quantification, provable guarantees for neural networks; stepped down as director, succeeded by Krämer (news 04.11.2025) | XAI, anomaly detection, Shapley values for outliers, trust metrics | **Low–Med** (no LLM focus in the profile text) | **High** (explainability, uncertainty, guarantees) | unknown | [profile](https://rc-trust.ai/about/scientists/emmanuel-mueller) (no group page: `/groups/trustworthy-machine-learning` returns 404) |
| 10 | Computational Statistics with Applications in Psychology | Prof. Marjolein Fokkema | PI (joined 01.08.2026) | TU Dortmund | Stats / Psych | Interpretable ML with valid uncertainty; tree-based and ensemble methods; multi-source data, subgroup detection, psychometrics; open-source software (e.g., RuleSHAP) | interpretability, Shapley values, decision trees | **Low** | **Med–High** (XAI and uncertainty, but not LLM or agent focused) | unknown (very new group) | [page](https://rc-trust.ai/groups/computational-statistics-with-applications-in-psychology), [news 01.08.2026](https://rc-trust.ai/news) |
| 11 | Mathematical Statistics and Applications in Industry | Prof. Markus Pauly | PI | TU Dortmund | Stats | Rigorous statistical methods, uncertainty quantification, resampling, functional data, ML in theory and practice | uncertainty, random forests, MANOVA, biostatistics | **Low–Med** (co-author on "LLM dark personality" study 18.03.2026; GenAI for biostatistics study 16.01.2026) | **Med** (uncertainty and reliability) | **Related, not the program**: Erasmus+ trainee Enes Ün (Newsletter 2026-06) | [page](https://rc-trust.ai/groups/mathematical-statistics-and-applications-in-industry), [Newsletter 06](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_06_small.pdf) |
| 12 | Environmetrics | JProf. Nils Weitzel | PI | TU Dortmund | Stats | Statistical methods for climate and environmental science | Bayesian hierarchical models, climate reconstruction | **None** | **Low** | unknown | [page](https://rc-trust.ai/groups/environmetrics) |
| 13 | Inclusive Technology and Collective Engagement | Prof. Giulia Barbareschi | PI | Univ. Duisburg-Essen | HCI / Accessibility | Inclusive technology with marginalised groups; co-design; avatars; AI underperformance for marginalised groups | inclusive AI, co-design, VR, accessibility | **Low–Med** (VR+AI storytelling visitor; "inclusive AI systems" job ad 21.04.2026) | **Low** | **Y**: Danyang Peng (VR body mapping, 2026); Xinrui Wang (Newsletter 2026-06) | [page](https://rc-trust.ai/groups/inclusive-technology-and-collective-engagement), [Peng story](https://rc-trust.ai/news/news-detail/when-feelings-take-shape-in-virtual-space) |
| 14 | Social Psychology: Media & Communication | Prof. Nicole Krämer | PI (also Scientific Director since 04.11.2025) | Univ. Duisburg-Essen | Psychology | Trust, AI chatbots and consumers, disinformation, young people and "agentic AI" (ECAT workshop 16.11.2025) | human-AI communication, trust, agentic AI risks | **Med** | **Low–Med** | unknown | [PI page](https://rc-trust.ai/groups/principal-investigators), [profile](https://rc-trust.ai/about/scientists/nicole-kraemer) (no group page opened as a separate page) |

### Young Investigator Groups (4 on the YIG page) and one extra entry

| # | Group | Lead | Type | University | Discipline | Core research areas | Keywords | GenAI | MAR | Interns before? | Source links |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 15 | Human Factors in AI Systems | Dr. Magdalena Wischnewski | YIG (**new**, announced 08.05.2026) | Univ. Duisburg-Essen | Psychology | Trust calibration, trust assessment, attributions toward AI, auditing of AI (AI seals of trust); experimental methods | trust calibration, human oversight, AI agents, auditing | **Med** | **High**: new member Sofiia Hutsal studies "human control over AI agents" (25.11.2026); co-authored a paper on AI teammates (09.11.2026) | unknown (too new) | [page](https://rc-trust.ai/groups/human-factors-in-ai-systems), [news](https://rc-trust.ai/news/news-detail/understanding-ai-through-the-human-factor) |
| 16 | Psychological Aspects of Human-Algorithm-Interaction | Dr. Greta Ontrup | YIG | Univ. Duisburg-Essen | Psychology | Psychological processes in perceiving trustworthy algorithms; human-AI teams at work; guidelines for well-being | AI teammates, workplace AI | **Low–Med** | **Med** | unknown | [page](https://rc-trust.ai/groups/psychological-aspects-of-human-algorithm-interaction) |
| 17 | Intimacy with and through Technology (INTITEC) | Dr. Jessica Szczuka | YIG | Univ. Duisburg-Essen | Psychology | Relationships with conversational agents, authenticity of AI-generated text, privacy in digital intimacy (BMBF project SENTIMENT) | companion chatbots, privacy, generative models | **Med–High** (conversational agents and generative models are the subject) | **Low** | unknown | [page](https://rc-trust.ai/groups/intimacy-with-and-though-technology) |
| 18 | Human-Centered Hardware Security | Dr. Steffen Becker | YIG | Ruhr University Bochum | Security | Hardware reverse engineering, Trojan detection, cognitive processes, education | hardware security, usable security | **None** | **Low** | unknown | [page](https://rc-trust.ai/groups/human-centered-hardware-security) |
| 19 | Understanding Deep Learning Structure | Dr. Linara Adilova | **Listed on the overview page only** (not on the PI or YIG page); news 22.09.2026 says she "will build and lead a new Chair of Machine Learning in Cologne" | TU Dortmund | CS (theory) | Geometry, architecture and representation in generalisation and robustness, including transformers and LLMs | deep learning theory, LLMs | **Med** | **Med** (explainability, robustness theory) | unknown | [page](https://rc-trust.ai/groups/understanding-deep-learning-structure), [news 22.09.2026](https://rc-trust.ai/news) |

## 5. Counts vs expected

| Category | Expected | Found | Notes |
|---|---|---|---|
| PIs | ~14 | **14** on [PI page](https://rc-trust.ai/groups/principal-investigators) | Fokkema is on the PI page but not on the groups overview (joined 01.08.2026). The same page also says "15 professorships after the build-up phase", so one more PI may be added. Müller and Krämer have profile pages rather than separate group pages. |
| YIGs | 4 | **4** on the [YIG page](https://rc-trust.ai/groups/young-investigator-groups) (Ontrup, Szczuka, Wischnewski, Becker) | Wischnewski is missing from the overview page (it lists Adilova instead). |
| PhD researchers | 50+ | **Not counted**: group pages list only 0–9 members each and are inconsistent | The internship page states 50+. Treat my team sizes as lower bounds. |
| Group pages opened | all | 17 of 19 entries | Müller and Krämer have profile pages only (opened Müller; Krämer's profile found via link and only named, **not read**). |

## 6. Intern-hosting evidence (all documented cases)

| Intern | Topic | Group | Date | Source |
|---|---|---|---|---|
| Daniil Filienko | Privacy-preserving synthetic text | Habernal | Sep 2025 | [story](https://rc-trust.ai/news/news-detail/internship-program-daniil-filienko) |
| Chris Reimann | Safe RL, 2 months | Neider | 2025 | [story](https://rc-trust.ai/news/news-detail/learning-to-trust-ai-research-intern-chris-reimann-on-his-time-at-rc-trust) |
| Mihir Upadhyay | Diversity in LLM responses, 3 months | Group not named on the story page; mentor PhD student Elisabeth, prior co-author Prof. Bilal (Zafar) | May 2025 | [story](https://rc-trust.ai/news/news-detail/from-brainstorming-to-breakthrough) |
| Akif Emre Sula | LLM chain-of-thought, bias, transparency | **Host group not stated** [UNVERIFIED] | 2025/26 | [story](https://rc-trust.ai/news/news-detail/where-curiosity-meets-responsible-ai-research) |
| Nadya Hanaveriesa | Strategic reasoning, human-AI, LLMs as participants | Köbis (HU[AM]) | Jul–Sep 2026; returns as PhD Dec 2026 | [story](https://rc-trust.ai/news/news-detail/from-rc-trust-intern-to-phd-researcher) |
| Danyang Peng | VR body mapping | Barbareschi | 2026 | [story](https://rc-trust.ai/news/news-detail/when-feelings-take-shape-in-virtual-space) |
| Debtanu Datta, Xinrui Wang, Alice Qian Zhang | not stated | Zafar, Barbareschi, Singh | Summer 2026 ("four interns this summer") | [Newsletter 06](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_06_small.pdf) |
| Alexis Mercier des Rochettes | LLM verification and program analysis | Neider | announced Newsletter 2026-03 | [Newsletter 03](https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/Newsletter_RC_Trust_2026_3_small.pdf) |

Pattern: hosts are mostly groups with LLM and trust work (Zafar, Habernal, Neider, Köbis) and HCI/inclusion (Barbareschi). **Interns seem to join an existing project of a PhD mentor**, not start from scratch.

## 7. Flags and corrections to the brief
1. **Staff changes may make some pages outdated**: Adilova is leaving for Cologne (news 22.09.2026); Jonathan Liebers left Mayer's group (professor at Westphalian University of Applied Sciences, 15.09.2026); Lisa Townsend left HAII (26.09.2026); Müller is no longer director (04.11.2025). Becker's HARRIS event moved to Singapore, and I have not verified Becker's own status (news 13.10.2026).
2. The causality page says "We are currently migrating this website"; its news may be stale.
3. The brief's "past intern topics" list is confirmed by the site.
4. Newsletters 2026-01 to 2026-05 are named "2026_1…2026_5" and 06–08 "2026_06…08"; I downloaded all 8. I searched them for intern and agent keywords only, not read in full.
5. The brief said the form was being prepared; the form is actually live (see Section 2).

## 8. Open questions / [UNVERIFIED]
- Are you enrolled at RUB, TU Dortmund or UDE? (eligibility)
- What steps 2–3 of the form ask (group choice? proposal?) **[UNVERIFIED]**.
- Host group of Akif Emre Sula and of the Zafar/Mihir link (inferred, not stated) **[UNVERIFIED]**.
- Whether Müller still runs a group with open capacity after the director handover **[UNVERIFIED]**.
- GenAI and MAR ratings are my judgment; Task 2 checks them against 2024–2026 publications.
- Krämer's profile page was not opened in full.
- Whether Neider's group has any multi-agent work beyond the new PhD's interests **[UNVERIFIED]**; this is the key check for CARMA in Task 2.

## 9. Sources (all opened 2026-11-30)
- Groups overview: https://rc-trust.ai/groups
- PI page: https://rc-trust.ai/groups/principal-investigators
- YIG page: https://rc-trust.ai/groups/young-investigator-groups
- Internship page: https://rc-trust.ai/career/internship-program
- Application form: https://rc-trust.ai/career/internship-program/application-form and https://rc-trust.ai/apps/internship-application-form.php
- News archive: https://rc-trust.ai/news (pages 1–23, `/news/page-N`)
- Group pages (slugs under https://rc-trust.ai/groups/): artificial-intelligence-and-society, causality, compliant-and-accountable-systems, computational-statistics-with-applications-in-psychology, environmetrics, human-ai-interaction, human-understanding-of-machines-and-algorithms, inclusive-technology-and-collective-engagement, mathematical-statistics-and-applications-in-industry, security-and-privacy-in-socio-technical-systems, trustworthy-human-language-technologies, verification-and-formal-guarantees-of-machine-learning, human-centered-hardware-security, human-factors-in-ai-systems, intimacy-with-and-though-technology, psychological-aspects-of-human-algorithm-interaction, understanding-deep-learning-structure
- Müller profile: https://rc-trust.ai/about/scientists/emmanuel-mueller
- Intern stories: https://rc-trust.ai/news/news-detail/ (internship-program-daniil-filienko, from-brainstorming-to-breakthrough, from-rc-trust-intern-to-phd-researcher, when-feelings-take-shape-in-virtual-space, where-curiosity-meets-responsible-ai-research, learning-to-trust-ai-research-intern-chris-reimann-on-his-time-at-rc-trust)
- Newsletters 2026: https://rc-trust.ai/news/stay-informed → PDFs `Newsletter_RC_Trust_2026_{1,2,3,4,5,06,07,08}_small.pdf` under https://rc-trust.ai/fileadmin/trustworthy-data-science-security/Newsletter/
- Web search (snippets only, used for orientation, not as evidence): rc-trust.ai result list

## 10. Handoff to Task 2
**Longlist for dossiers (12), in rough priority for your profile:**
1. Neider (Verification and Formal Guarantees): CARMA fit via verification, reliability, agents
2. Zafar (AISOC): LLM evaluation, faithful explanations
3. Wischnewski (Human Factors in AI Systems): human control over AI agents, trust calibration
4. Mayer (HAII): agentic AI, generative AI
5. Habernal (TrustHLT): LLM privacy and legal NLP
6. Köbis (HU[AM]): delegation to AI, LLMs as participants
7. Singh (Compliant & Accountable Systems): audit and accountability
8. Müller: XAI, uncertainty (check whether the group is active)
9. Fokkema: XAI methods (no GenAI, but very strong on explainability)
10. Adilova: LLM theory (check status, leaving)
11. Marx: causality and foundation models
12. Overdorf: manipulation and AI evaluation in forensics

**Dropped as unlikely fits (reasons in the inventory):** Weitzel (climate, GenAI none), Becker (hardware security), Barbareschi (inclusive HCI, GenAI low, though documented intern host), Szczuka and Ontrup (psychology, low MAR; Szczuka has a GenAI angle but not your skills), Pauly and Krämer pending a quick check in Task 2 if time allows.

Task 2 should check each group's 2024–2026 papers on Scholar/DBLP/arXiv/Semantic Scholar (these hosts are reachable), confirm whether Neider's group has any multi-agent or agent-failure work, and add the **CARMA extension** line per dossier.
