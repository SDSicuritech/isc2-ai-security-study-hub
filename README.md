# ISC2 AI Security Pilot Exam — Study Hub

Everything on one page: every resource, course, framework, cheat sheet, the study plan and my domain-by-domain notes for the **ISC2 AI Security Certification pilot exam** (outline effective 26 October 2026). The same content is also split into the `resources/`, `cheat-sheets/` and `notes/` folders if you prefer separate files.

> **Unofficial.** Not affiliated with, endorsed by, or reviewed by ISC2. Contains **no exam content**; everything here was compiled before sitting the exam from the public outline and public sources. The official outline is the authority; always verify against it.

## Contents

1. [Exam at a glance](#exam-at-a-glance)
2. [Top 5 to start with](#top-5)
3. [Official ISC2 resources + the 20 suggested books](#official-isc2)
4. [Community resources (trainers, guides, video, audio)](#community)
5. [More resources (second sweep)](#more-resources)
6. [Free primary sources mapped to the outline](#frameworks-free)
7. [Courses, labs & tools](#courses-labs-tools)
8. [Study plan](#study-plan)
9. Cheat sheets: [OWASP version trap](#owasp-llm-top10-versions) · [Frameworks quick reference](#frameworks-quick-ref) · [Exam technique](#exam-technique) · [Confusable pairs](#confusable-pairs)
10. Domain notes: [D1](#domain-1) · [D2](#domain-2) · [D3](#domain-3) · [D4](#domain-4) · [D5](#domain-5) · [D6](#domain-6)
11. [Page map for the CTD study guide](#ctd-page-map): objective → page
12. [Community credits](#credits)

---

<a id="exam-at-a-glance"></a>
## Exam at a glance

| Item | Detail |
|---|---|
| Items | 160 multiple choice, **linear** (no skipping back) |
| Time | 3 hours max, *including* breaks and info screens (~67 s per item) |
| Delivery | In person, ISC2-authorized **Pearson Professional Centers** only, English only |
| Pilot window | Mid-Dec 2026 → **Jan 24, 2027** per [ISC2](https://www.isc2.org/new-ai-certification) (checked Dec 26; earlier candidate emails said Jan 17). ISC2 may shorten or extend it |
| Cost | Free during the pilot |
| Results | Pass/fail on the ISC2 Dashboard, 8–12 weeks after the pilot closes; no domain scores |
| Eligibility | 4 yrs cyber/AI experience (2 in cyber, 1 in ≥2 domains); an active CISSP, ISSAP, ISSEP, ISSMP, CCSP or CSSLP waives it |

| # | Domain | Weight | ≈ Items | Notes |
|---|---|---|---|---|
| 1 | AI Concepts & Security Fundamentals | 10% | 16 | [D1](#domain-1) |
| 2 | AI Governance, Ethics, Risk & Compliance | 17% | 27 | [D2](#domain-2) |
| 3 | AI Data Management, Privacy & Model Security | **19%** | 30 | [D3](#domain-3) |
| 4 | Secure AI Architecture, Engineering & IAM | 18% | 29 | [D4](#domain-4) |
| 5 | Secure AI Operations & Incident Response | **19%** | 30 | [D5](#domain-5) |
| 6 | AI Threats, Testing & Lifecycle Management | 17% | 27 | [D6](#domain-6) |

Domains 3 + 5 = 38% of the exam.

<a id="top-5"></a>
## Top 5 to start with

1. **The official outline**: every objective is fair game ([PDF](https://edge.sitecorecloud.io/internationf173-xmc4e73-prodbc0f-9660/media/Project/ISC2/Main/Media/certifications/Certs/ai/EXAMS_AI_Security_Pilot_Exam_Outline.pdf)).
2. **OWASP Top 10 for LLM Applications 2026** + **OWASP Top 10 for Agentic Applications**: read in full ([genai.owasp.org](https://genai.owasp.org/)).
3. **NIST AI RMF 1.0 + AI 600-1 (GenAI Profile) + AI 100-2 (Adversarial ML taxonomy)**.
4. **MITRE ATLAS**: tactics, techniques, case studies ([atlas.mitre.org](https://atlas.mitre.org/)).
5. One full **unofficial study guide** + one **trainer with mock exams**. Main trainer: [Sebastian Maute's](https://sebastianmaute.github.io/isc2aisecurityexam/), free, no account (see [Community](#community) for guides and other trainers).

<a id="official-isc2"></a>
## Official ISC2 Resources

### Core documents

| Resource | Link | Why |
|---|---|---|
| AI Security Pilot Exam Outline (effective 26 Oct 2026) | [PDF](https://edge.sitecorecloud.io/internationf173-xmc4e73-prodbc0f-9660/media/Project/ISC2/Main/Media/certifications/Certs/ai/EXAMS_AI_Security_Pilot_Exam_Outline.pdf) | The blueprint: 6 domains, 41 sub-objectives |
| ISC2 announcement: pilot exam outline released (Oct 2026) | [isc2.org insight](https://www.isc2.org/Insights/2026/10/isc2-releases-ai-security-certification-pilot-exam-outline) | Official news release for the outline |
| AI Security Certification program page + FAQ | [isc2.org/new-ai-certification](https://www.isc2.org/new-ai-certification) | Format, eligibility, pilot dates, fees |
| Suggested References (AI Security Pilot section) | [isc2.org/certifications/references](https://www.isc2.org/certifications/references) | ISC2's own reading list (below) |
| ISC2 Code of Ethics / Code of Professional Conduct | [isc2.org/ethics](https://www.isc2.org/ethics) | Free; ethics scenarios show up in Domain 2 |
| ISC2 Exam Guidance for AI (how AI maps into CISSP/CCSP/etc.) | [isc2.org insight](https://www.isc2.org/insights/2026/04/isc2-publishes-exam-guidance-ai) | Context on ISC2's AI framing |
| ISC2 exam policies | [isc2.org/exams](https://www.isc2.org/exams) | ID rules, breaks, PPC policies |

**No official pilot training exists.** ISC2 says official courses will follow once the certification is operational (2027).

---

### ISC2 Suggested References — AI Security Pilot (20 titles)

Many are on **O'Reilly Learning** (free via ACM membership or many employers) or Packt subscription. "Priority" is my own call based on how directly each maps to the outline.

| # | Title | Author(s) | Publisher, date | Best for domains | Priority |
|---|---|---|---|---|---|
| 1 | Adversarial AI Attacks, Mitigations, and Defense Strategies | John Sotiropoulos | Packt, Jul 2024 | 1, 3, 6 | ★★★ |
| 2 | The Developer's Playbook for Large Language Model Security | Steve Wilson | O'Reilly, Sep 2024 | 1, 4, 6 | ★★★ |
| 3 | AI-Native LLM Security | Vaibhav Malik, Ken Huang, Ads Dawson | Packt, Dec 2025 | 4, 5, 6 | ★★★ |
| 4 | Privacy and Security for Large Language Models | Baihan Lin | O'Reilly, Jan 2026 | 2, 3 | ★★★ |
| 5 | AI Strategy and Security: A Roadmap for Secure, Responsible, and Resilient AI Adoption | Donnie W. Wendt | Apress, Sep 2025 | 2 | ★★★ |
| 6 | Principles of AI Governance and Model Risk Management | James Sayles | Apress, Dec 2024 | 2, 3 | ★★★ |
| 7 | Beyond the Algorithm: AI, Security, Privacy, and Ethics | Omar Santos, Petar Radanliev | Addison-Wesley, Jan 2024 | 1, 2 | ★★ |
| 8 | AI Trust, Risk, and Security Management | Manoj, Senthilnathan, Selvi, Kumar, Balamurugan | Wiley-Scrivener, Feb 2026 | 2 | ★★ |
| 9 | Combating Cyberattacks Targeting the AI Ecosystem | Aditya Sood | Mercury Learning, Nov 2024 | 5, 6 | ★★ |
| 10 | Agentic AI for Offensive Cybersecurity | Orhan Yildirim | Packt, Feb 2026 | 6 | ★★ |
| 11 | Software Supply Chain Security | Cassie Crossley | O'Reilly, Feb 2024 | 2.5, 3.7, 6.3 | ★★ |
| 12 | The Machine Learning Solutions Architect Handbook, 2nd Ed. | David Ping | Packt, Apr 2024 | 1, 4 | ★★ |
| 13 | Building an Anonymization Pipeline | Luk Arbuckle, Khaled El Emam | O'Reilly, Apr 2020 | 3.2 | ★★ |
| 14 | Is Building Secure ML Possible? (report) | Catherine Nelson | O'Reilly, Oct 2021 | 3, 6 | ★ (short) |
| 15 | Security Architecture for Hybrid Cloud | Buckwell, Van daele, Horst | O'Reilly, Jul 2024 | 4 | ★ |
| 16 | Defensive Security Handbook, 2nd Ed. | Brotherston, Berlin, Reyor | O'Reilly, Jun 2024 | 5 | ★ |
| 17 | Core Software Security | Ransome, Misra | Auerbach, Oct 2018 | 6.2 | ★ |
| 18 | Security Policies and Implementation Issues, 3rd Ed. | Johnson, Easttom | Jones & Bartlett, Oct 2020 | 2.1 | ★ |
| 19 | Advanced Infrastructure Penetration Testing | Chiheb Chebbi | Packt, Feb 2018 | 6.4 | ★ |
| 20 | Hands-On Cybersecurity for Finance | Ozkaya, Aslaner | Packt, Jan 2019 | 1.7 | ★ |

> The pilot invitation reportedly cites "22 suggested references" — the extra two are likely the ISC2 Code of Ethics and Code of Professional Conduct. Re-check the live page before the exam; it may change.

**Practical take:** you can't read 20 books in a month. Read #1–#6 selectively against weak objectives, and use the free primary sources (see [frameworks-free.md](#frameworks-free)) for the framework vocabulary the outline names explicitly.

---

### ISC2 AI Security Academy (paid, CPE-eligible, *not* exam prep)

Launched Nov 2026; three levels — **AI Security Foundations → Practitioner → Leader**. Learning-focused certificates and courses, not a credential and not pilot training, but useful background.

- Academy hub: [isc2.org/professional-development/ai-security-academy](https://www.isc2.org/professional-development/ai-security-academy)
- AI security skills landing page: [isc2.org/landing/ai-security-skills](https://www.isc2.org/landing/ai-security-skills)
- Building AI Strategy Certificate (6 courses, ~16 h): [link](https://www.isc2.org/professional-development/certificates/build-ai-strategy)
- AI for Cybersecurity course: [link](https://www.isc2.org/professional-development/courses/ai-for-cybersecurity)
- AI Express Courses (short, on-demand): [overview](https://www.isc2.org/insights/2026/07/new-isc2-ai-express-courses)

<a id="community"></a>
## Community Resources (Unofficial)

All of these are independent, unofficial, and built from the public outline. Quality varies; cross-check anything that disagrees with a primary source.

### Interactive trainers & practice banks (GitHub)

| Repo | What you get | Live link | License |
|---|---|---|---|
| ⭐ [sebastianmaute/isc2aisecurityexam](https://github.com/sebastianmaute/isc2aisecurityexam) | **Main trainer.** No account or install; progress stays in your browser. 197 lessons (one per outline topic) with a 10-question test each, 1,725 flashcards in 14 decks (domains, OWASP LLM + Agentic, ATLAS, NIST, CSA, EU AI Act, 42001), 571 scenario questions that explain every option, 957 recall questions, 160-q / 3-hour mock, unanswered-only quiz mode, searchable glossary (450+ abbreviations), mindmaps, **audio course** (7 core + 10 bonus episodes). Counts as of Jan 1, 2027. ⚠️ Built with AI help; the author says an independent expert review is still open | [trainer](https://sebastianmaute.github.io/isc2aisecurityexam/) | EUPL-1.2; lessons and their tests CC BY-NC-SA 4.0; CSA-derived parts non-commercial |
| [QuantumBitX/ai-security-pilot-prep](https://github.com/QuantumBitX/ai-security-pilot-prep) | Self-paced course: 184 narrated videos, ~1,350 questions, **two 160-q mocks**, date-based study planner, BEST/MOST/FIRST-style scenarios | [course](https://quantumbitx.github.io/ai-security-pilot-prep) | see repo |
| [galloway03/ai-security-trainer](https://github.com/galloway03/ai-security-trainer) | Lesson per subdomain with traps/exam tips, 500 questions with "where to read more", weighted 160/180 timed exams, daily streak check | [trainer](https://galloway03.github.io/ai-security-trainer/) | see repo |
| [maxbiddle-cobra/ISC2-AI](https://github.com/maxbiddle-cobra/ISC2-AI) | Mobile-friendly app, 500 items across all objectives, explanations for each distractor, adaptive review | — | see repo |
| [sadanandann/ISC2-AI-Security](https://github.com/sadanandann/ISC2-AI-Security) | 32-day plan site with linked free sources per task, 41-task coverage tracker, adaptive quiz | — | see repo |
| [darrylmacleod/ai-security-fundamentals](https://github.com/darrylmacleod/ai-security-fundamentals) | Single-file offline study app (no install, no network calls; progress saved locally): ISC2 AI Security plus ISACA AAISM/AAIR/AAIA/AAIG and IAPP AIGP outlines, 16 learning modules, OWASP LLM Top 10 (2025 vs **2026**) and Agentic Top 10, full **MITRE ATLAS** matrix, 28 source-linked framework pages, cert crosswalk, 10 case studies, original practice quizzes | Download `ai-security-fundamentals.html` and open it in a browser | Apache-2.0 |

⚠️ Skip repos that advertise "exam questions" or "dumps" — pilot exam content is confidential under the ISC2 NDA, and anything claiming to be real items is either fake or a violation.

### Unofficial study guides (books)

| Guide | Size / features | Where | Notes |
|---|---|---|---|
| **AI Security Pilot Exam Study Guide v2.0** — Chatchawarn Jirupathum (20 Nov 2026) | 343 pp; every objective incl. 1.4–1.7; running "HomeWave" case; 21 real-world cases; 264 diagrams; 67 practice Qs; Appendix A framework tables; glossary; **7-day final plan** | [PDF download (author's LinkedIn link)](https://lnkd.in/gB3ED78c) · author: [Chatchawarn Jirupathum](https://www.linkedin.com/in/chatchawarnjirupathum/) | Free for non-commercial study; share only the **unchanged** PDF with credit. Uses **OWASP LLM 2026** numbering ✅ |
| **Unofficial Study Guide: ISC2 AI Security Certification Pilot Exam** — port502 | Ch 0 intro, Ch 1–6 domains by subsection, Ch 7 flashcard tables, Ch 8 **two full practice exams** (second at CISSP difficulty) | [GitHub PDF](https://github.com/port502/isc2-AI-Cert-Book/blob/main/ISC2_AI_Cert_Unofficial_Book.pdf) | CC BY-SA 4.0 |
| **ISC2 AI Security Certification Unofficial Study Guide** — Certification Tool and Die, ed. u/mikedn02908 (Dec 2026) | 1,236 PDF pp; a lesson for **every one of the 197 objectives**, each with memorization items, a worked example, exam traps and a **10-question check** (1,970 in all); 100-question Assessment Test weighted like the exam; 33 real incidents; glossary, acronyms, footnoted sources | **[Download PDF](study-guides/ctd/ISC2_AI_Security_Certification_Unofficial_Study_Guide.pdf)** (15 MB) · [or get it from the source: author's Study Aids page](https://www.certificationtoolanddie.com/white-papers-study-aids) · [editor on LinkedIn](https://www.linkedin.com/in/mikedn02908/) | © Certification Tool and Die, all rights reserved. Hosted here unchanged with the author's permission; ask him before re-hosting. AI-written (Claude) from ISC2's reference list, then edited. ⚠️ Uses **OWASP LLM 2025** numbering. My [page map](#ctd-page-map) jumps from objective to page |
| **ISC2 AI Security Concise Study Guide** — same author (Dec 2026) | 121 pp, 80 sections; only the 91 topics that ISACA's **AAIA / AAISM / AAIR** skip (53) or barely mention (38) | [Author's Study Aids page](https://www.certificationtoolanddie.com/white-papers-study-aids) | Best fit if you already hold or studied an ISACA AI credential. Companion to the full guide, not a replacement |
| **Quizlet import file** — same author | 2,117 term/definition pairs, tab-separated, in outline order | [Author's Study Aids page](https://www.certificationtoolanddie.com/white-papers-study-aids) | Import into Quizlet or Anki for personal use. See the [cross-check notes](#cross-check) for cards to correct |
| **Examulator** — same author | ISC2-style exam emulator with an **AI Security pilot question pool** (per the author); quiz, linear and CAT modes, plus analytics to find weak areas. Free, no account; Windows, Mac, Linux, Android, iOS | [Examulator](https://www.certificationtoolanddie.com/products/examulator) | Pick **linear** mode for this exam. I have not reviewed the question pool |
| **Exam Advantage** — same author | Interactive lessons with self-assessment, including an AI Security course (per the author). Free; desktop, Android open beta | [Exam Advantage](https://www.certificationtoolanddie.com/products/exam-advantage) | The author says pilot candidates probably won't have time to finish it. Better if you plan to sit the exam after public release. Not reviewed by me |
| **Examulator Discord server** — same author | A bot posts an ISC2-style practice question and answer **every 3 minutes, around the clock**. The invite opens the **#aisc** channel, for this exam. Free; needs a Discord account | [Join on Discord](https://discord.gg/wzxmtj44Pp) | Good for short warm-ups, not a substitute for timed mocks. Questions not reviewed by me |
| **CLLMSP Official Study Guide & Reference Handbook** — Red Team Leaders (v1.0, 2026) | 26 pp, 9 modules: LLM fundamentals, OWASP LLM, jailbreak taxonomy, governance, privacy/PETs, **MCP security**, agents & vibe coding, AppSec for AI, IAM/vector DB/IR | Course handout (not redistributable) | Good compact read for Domains 4–6. ⚠️ Uses the **2023 (v1.1) OWASP numbering** (e.g., LLM02 = Insecure Output Handling) — *not* the 2026 list. See [cheat-sheets/owasp-llm-top10-versions.md](#owasp-llm-top10-versions) |

### Video & audio

| Resource | Format | Link |
|---|---|---|
| **Hub City Learning — "ISC2 AI Security Certification"** | YouTube playlist, 44 videos, one per outline item, beginner-friendly | [channel](https://www.youtube.com/@HubCityLearning) · [playlist](https://www.youtube.com/playlist?list=PLXdTYT1tTuMc) |
| **CISSP Coffee Shot (Pushpak Sharma) — "ISC2 AI Security Certification 2026: Domain by Domain"** | Free YouTube course, 6 videos, one per domain. Recommended by its author; not reviewed by me | [playlist](https://www.youtube.com/playlist?list=PLex_UZhgekDg) |
| Sebastian Maute's audio course | ~17 episodes, 6–11 min each (good for the commute) | [podcast/](https://github.com/sebastianmaute/isc2aisecurityexam/tree/main/podcast) · [his LinkedIn post](https://lnkd.in/p/gcSYwJAq) |
| QuantumBitX narrated modules | 184 short videos | [course](https://quantumbitx.github.io/ai-security-pilot-prep) |

### Articles worth a skim

- ISC2 — [What will the AI Security certification cover?](https://www.isc2.org/insights/2026/10/what-will-the-isc2-ai-security-certification-cover)
- DEV Community — [Pilot exam outline, domains and who can take it](https://dev.to/ondrejka/isc2-ai-security-certification-pilot-exam-outline-domains-and-who-can-take-it-3k67)
- Infosecurity Magazine — [First ISC2 AI Security certification expected early 2027](https://infosecurity-magazine.com/news/first-isc2-ai-security)

### Suggested combo

- **Read:** one full guide (Jirupathum v2.0 *or* port502) + CLLMSP for MCP/agents. Use the CTD guide as the **look-up reference** for weak objectives; at 1,236 pages it is not a cover-to-cover read this late.
- **Coming from ISACA AAIA/AAISM/AAIR:** start with the CTD Concise Guide.
- **Drill:** sebastianmaute flashcards daily + one QuantumBitX or galloway03 160-q timed mock per week.
- **Listen:** Hub City Learning playlist / audio course during dead time.

<a id="more-resources"></a>
## More Resources (added Dec 10, 2026)

Second sweep of GitHub, YouTube and the web. Same rules: unofficial, verify against primary sources.

### More free study apps & guides

| Resource | What you get | Link |
|---|---|---|
| **Movaci — AI Security Study** | Free app, no sign-up: 447 practice Qs with an explanation for every option, 160-item pilot-format exam, spaced-repetition flashcards, interactive mindmaps, study plan; domain guides also work without JavaScript | [aisec.movaci.study](https://aisec.movaci.study/) |
| **Dr. Mel Fenner — Free-First Study Guide** | Free sources mapped to every domain, a 9-week plan, and per-domain study notes (with diagrams) that each end with 12 ISC2-style practice questions + answer key | [drmelfenner.com/ai-security-study-guide](https://drmelfenner.com/ai-security-study-guide/) |
| **David Moalem — ISC2 AI Security "11th Hour" Cram Sheet** | 21-page final-review sheet: one quick answer for every exam objective (197 of 197), bold key terms first, organized by outline ID. Built for last-minute review, not as a primary study source | [LinkedIn post](https://lnkd.in/p/enMhFxdG) by David Moalem (CRISC, CISM, CISSP, CISA) |
| **ISC2 AI Security Study Group** (independent) | Free study guide + six exercises built on the pilot outline; free waitlist for a *planned paid* live study group | [aisecuritystudygroup.com](https://aisecuritystudygroup.com/) |

### More video

| Resource | Notes | Link |
|---|---|---|
| **Cert Espresso — ISC2 AI Security Certification Prep (Pilot Exam, 2026)** | Full course in one video: 34 lessons + six practice sessions across all domains, answers explained, then a full practice test | [playlist](https://www.youtube.com/playlist?list=PLM0Plwbj8TDc) |
| **"ISC2 AI Security Certification STUDY NOTES" series** | Start-here overview; one in-depth video per domain covering every objective | [start video](https://www.youtube.com/watch?v=YS-ehX0nDa8) |

### Free red-team training (Domain 6 hands-on)

| Resource | Notes | Link |
|---|---|---|
| **Microsoft AI Red Teaming 101** | Free Learn series: attack techniques from simple prompt manipulation to multi-turn strategies, defenses such as Spotlighting, hands-on demos | [learn.microsoft.com](https://learn.microsoft.com/security/ai-red-team/training) |
| **Microsoft AI Red Teaming Playground Labs** | The lab challenges used with the 101 series; run them yourself | [GitHub](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) |
| **Cybrary — AI for Red Teams** | Free modules incl. threat modeling with ATLAS + OWASP LLM (2025), RAG exploitation, reporting & remediation | [cybrary.it](https://www.cybrary.it/course/ai-for-red-teams) |
| **Learn Prompting — Intro / Advanced Prompt Hacking** | Free audit; HackAPrompt team (paid AIRTP+ masterclass is optional) | [learnprompting.org](https://learnprompting.org/blog/ai-red-teaming-courses) |

### MCP / agent security (Domain 4.1, 4.5, 4.6)

| Resource | Link |
|---|---|
| **OWASP MCP Security Cheat Sheet** — least privilege, treat every server as an untrusted, isolated domain | [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) |
| Official MCP Security Best Practices (token passthrough, confused deputy, SSRF) | [modelcontextprotocol.io](https://modelcontextprotocol.io/specification) |
| Corgea — MCP threat model + 10-point checklist (incl. the GitHub MCP issue-injection case) | [corgea.com](https://corgea.com/learn/securing-model-context-protocol-(mcp)-servers-threats-and-best-practices) |

### Awesome lists (go deeper)

| List | Focus |
|---|---|
| [ottosulin/awesome-ai-security](https://github.com/ottosulin/awesome-ai-security) | Frameworks, standards, learning resources, open-source tools |
| [TalEliyahu/Awesome-AI-Security](https://github.com/TalEliyahu/Awesome-AI-Security) | Research, glossary/taxonomies, podcasts, conferences |
| [zmre/awesome-security-for-ai](https://github.com/zmre/awesome-security-for-ai) | Products/solutions that *secure* GenAI (not AI-for-security) |
| [wearetyomsmnv/Awesome-LLMSecOps](https://github.com/wearetyomsmnv/Awesome-LLMSecOps) | LLMSecOps tooling and references |
| [YaqinHei/awesome-MLSecOps](https://github.com/YaqinHei/awesome-MLSecOps) | MLSecOps tools (ModelScan, NB Defense, safetensors audit) |
| [scadastrangelove/awesome-ai-security-tools](https://github.com/scadastrangelove/awesome-ai-security-tools) | Tools: agent security, ML supply chain, AI SAST, SOC triage |

### Related ISC2 exam: ISSAP

Not needed for the AI Security pilot, but useful for Domain 4 depth, and an active ISSAP waives the pilot's experience requirement.

| Resource | What you get | Link |
|---|---|---|
| **ISC2 ISSAP Unofficial Study Guide (2025 objectives)** — Certification Tool and Die | Per the author: follows the outline effective 1 Aug 2025; 61 lessons over 4 domains (21/22/32/25%); 835 questions incl. a 100-q assessment and a 100-q final; 10 architecture exercises, among them an **identity design for an AI assistant** and what happens when its user leaves; 448-term Quizlet file; about 450 pp. I have not reviewed it | [Study Aids page](https://www.certificationtoolanddie.com/white-papers-study-aids) → ISC2/ISSAP · [direct link](https://lnkd.in/g9VX64um) |

### Avoid

- `rubybarret656-alt/isc2-ai-security-certification-practice-questions` and similar SEO-style repos titled "exam questions" — thin content, and anything claiming real items would breach the ISC2 NDA.
- Quizlet/Etsy "ISC2" decks found by search — mostly CC/CISSP, not this exam. (The CTD import file under Community resources is built for this one.)

<a id="frameworks-free"></a>
## Free Primary Sources, Mapped to the Outline

Read the originals at least once. The exam uses their vocabulary, and the community guides paraphrase it.

### Must-read (named explicitly in the outline)

| Source | Outline objectives | Link | What to know cold |
|---|---|---|---|
| **OWASP Top 10 for LLM Applications 2026** | 1.5, 6.5 | [genai.owasp.org/llm-top-10](https://genai.owasp.org/llm-top-10/) | All 10 IDs + names + primary controls. **2026 order differs from 2025/2023** → [cheat sheet](#owasp-llm-top10-versions) |
| **OWASP Top 10 for Agentic Applications (Dec 2025)** + Agentic AI Threats & Mitigations | 1.2, 4.6, 6.1 | [genai.owasp.org](https://genai.owasp.org/) | Goal hijack, tool misuse, identity/privilege abuse, memory/context poisoning, cascading failures, rogue agents |
| **MITRE ATLAS** | 1.5, 6.1, 6.5 | [atlas.mitre.org](https://atlas.mitre.org/) | Tactic list (ATT&CK-style + two AI-specific: AI Model Access, AI Attack Adaptation, which older material calls *ML/AI Attack Staging*), key techniques, case studies |
| **NIST AI RMF 1.0 (AI 100-1)** + Playbook | 2.1, 2.3 | [nist.gov AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) · [Playbook](https://airc.nist.gov/airmf-resources/playbook/) | GOVERN / MAP / MEASURE / MANAGE; 7 trustworthy characteristics |
| **NIST AI 600-1 — Generative AI Profile** | 1.2, 2.3 | [doi.org/10.6028/NIST.AI.600-1](https://doi.org/10.6028/NIST.AI.600-1) | 12 GenAI risk categories (CBRN info, confabulation, data privacy, info integrity, IP, value chain…) |
| **NIST AI 100-2 E2025 — Adversarial ML taxonomy** | 1.5, 6.1 | [csrc.nist.gov](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | Official names: evasion, poisoning (availability/targeted/backdoor), privacy attacks (MIA, inversion, extraction), direct/indirect prompt injection, misuse |
| **EU AI Act — Regulation (EU) 2024/1689** | 2.1, 2.6 | [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) · [AI Act Explorer](https://artificialintelligenceact.eu/) | 4 risk tiers, prohibited practices (Art. 5), high-risk obligations, Art. 50 transparency, GPAI duties, phased dates |
| **ISO/IEC 42001:2023** (AIMS) | 2.1 | [iso.org summary](https://www.iso.org/standard/81230.html) | Certifiable management system, Annex A controls, AI impact assessment, PDCA |
| **GDPR** | 2.1, 2.4, 3.2 | [gdpr-info.eu](https://gdpr-info.eu/) | Art. 5 principles, Art. 17 erasure, Art. 22 automated decisions, Art. 35 DPIA, controller vs processor |
| **CSA MAESTRO** (agentic threat modeling) | 6.1 | [CSA blog](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro) | 7-layer reference architecture for agents; when to pick it over STRIDE/PASTA |
| **ISC2 Code of Ethics** | 2.2 | [isc2.org/ethics](https://www.isc2.org/ethics) | 4 canons, in priority order |

### Strongly recommended

| Source | Objectives | Link |
|---|---|---|
| ISO/IEC 23894:2023 — AI risk management guidance | 2.3 | [iso.org](https://www.iso.org/standard/77304.html) |
| ISO/IEC 27090 — AI security threats guidance (published Oct 2026) | 1.5, 6.1 | [iso.org search](https://www.iso.org/search.html?q=27090) |
| OWASP AI Exchange (deep, free, maps to ISO/EU) | all | [owaspai.org](https://owaspai.org/) |
| OWASP Machine Learning Security Top 10 | 3.3, 6.1 | [owasp.org](https://owasp.org/www-project-machine-learning-security-top-10/) |
| CSA AI Controls Matrix (AICM) | 2.5, 4 | [cloudsecurityalliance.org](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix) |
| Google Secure AI Framework (SAIF) + risk map | 4.1, 6.1 | [saif.google](https://saif.google/) |
| CISA/NCSC *Guidelines for Secure AI System Development* (2023) | 4, 6.2 | [cisa.gov](https://www.cisa.gov/news-events/alerts/2023/11/26/cisa-and-uk-ncsc-unveil-joint-guidelines-secure-ai-system-development) |
| CISA et al. *AI Data Security* best practices (May 2025) | 3 | [cisa.gov resources](https://www.cisa.gov/resources-tools/resources/ai-data-security-best-practices-securing-data-used-train-operate-ai-systems) |
| NIST SP 800-218A — Secure SW Dev Practices for GenAI/dual-use models | 4.3, 6.2 | [csrc.nist.gov](https://csrc.nist.gov/pubs/sp/800/218/a/final) |
| NIST SP 800-207 — Zero Trust Architecture | 1.5, 4.1 | [csrc.nist.gov](https://csrc.nist.gov/pubs/sp/800/207/final) |
| NIST SP 800-88 Rev. 2 — Media Sanitization | 3.4 (crypto-erase) | [csrc.nist.gov](https://csrc.nist.gov/pubs/sp/800/88/r2/final) |
| Model Context Protocol spec + Security Best Practices | 4.1, 4.5 | [modelcontextprotocol.io](https://modelcontextprotocol.io/specification) |
| Model Cards (Mitchell et al., 2019) / Datasheets for Datasets (Gebru et al.) | 2.6, 3.5 | [arXiv 1810.03993](https://arxiv.org/abs/1810.03993) · [arXiv 1803.09010](https://arxiv.org/abs/1803.09010) |
| CycloneDX ML-BOM (AIBOM format) | 2.5, 6.3 | [cyclonedx.org](https://cyclonedx.org/capabilities/mlbom/) |
| OECD AI Principles | 2.2 | [oecd.ai](https://oecd.ai/en/ai-principles) |

### Foundational research (for "why" understanding)

- Vaswani et al., *Attention Is All You Need* (2017) — transformers
- Greshake et al., *Not What You've Signed Up For* (2023) — indirect prompt injection
- Carlini et al., *Extracting Training Data from LLMs* (USENIX 2021)
- Zou et al., *Universal and Transferable Adversarial Attacks on Aligned LMs* (2023) — adversarial suffixes
- Anil et al., *Many-shot Jailbreaking* (Anthropic, 2024)
- Shumailov et al., *AI models collapse when trained on recursively generated data* (Nature, 2024) — model collapse (1.3, 3.3)
- Hu et al., *LoRA* (2021) — fine-tuning (1.2)

<a id="courses-labs-tools"></a>
## Courses, Hands-On Labs & Tools

Not required for the exam, but hands-on time makes Domains 4–6 scenarios much easier to reason about. Verify current availability/pricing before enrolling.

### Free courses

| Course | Provider | Covers |
|---|---|---|
| Red Teaming LLM Applications | DeepLearning.AI (short course) | Jailbreaks, prompt injection testing, Giskard scanning — 6.4 |
| [Hub City Learning](https://www.youtube.com/@HubCityLearning) — ISC2 AI Security playlist | YouTube | Whole outline, item by item |
| Microsoft AI Red Team resources & PyRIT docs | Microsoft (learn.microsoft.com / GitHub) | Red-team methodology, automation — 6.4 |
| Google SAIF & AI security learning | Google | Secure-by-design AI — 4.1 |
| NIST AI RMF Playbook walk-through | NIST AIRC | Governance actions per subcategory — 2.1/2.3 |

### Paid / CPE

| Course | Notes |
|---|---|
| ISC2 AI Security Academy (Foundations → Practitioner → Leader) | Background + CPEs, not pilot prep |
| ISACA AAISM / AAIA materials | Overlaps Domain 2 governance heavily |
| IAPP AIGP (AI Governance Professional) body of knowledge | EU AI Act, risk, impact assessments — Domain 2 |
| SANS SEC545 / SEC495 (GenAI & LLM security) | Deep technical; expensive |
| CLLMSP (Red Team Leaders) | Handbook covers MCP/agents well |
| [Durga Analytics — CISSP Prep 2027](https://durgaanalytics.podia.com/cissp-prep-2027) | $299, self-paced. CISSP prep, not AI Security pilot prep: built for the 2027 CISSP outline (exams from 15 Apr 2027). 80 chapters, each with PDF, audio and video; 5 full mock exams; includes AI ethics and AI threats topics |

### Hands-on labs & CTFs

| Lab | What you practice |
|---|---|
| Lakera **Gandalf** | Prompt-injection levels; feel why guardrails fail |
| **HackAPrompt** dataset/competition | Injection technique taxonomy |
| **PortSwigger Web Security Academy — LLM attacks** labs | Indirect injection, excessive agency, insecure output handling → XSS |
| OWASP **FinBot** / Damn Vulnerable LLM Agent (community) | Agent/tool abuse |
| Prompt Airlines / similar CTFs | Multi-step injection |

### Open-source tools (know what each does)

| Tool | Category | Outline link |
|---|---|---|
| **garak** (NVIDIA) | LLM vulnerability scanner | 6.4 |
| **PyRIT** (Microsoft) | Red-team automation framework | 6.4 |
| **promptfoo** | Eval + red-team test harness, CI-friendly | 4.4, 6.6 regression |
| **Counterfit** / **ART (Adversarial Robustness Toolbox)** | Classic adversarial ML (evasion, poisoning) | 6.1 |
| **NeMo Guardrails**, **Llama Guard**, **Guardrails AI** | Input/output guardrails | 1.6, 4.4 |
| **ModelScan** / **picklescan** | Detect malicious serialized models (pickle RCE) | 3.6, 6.3 |
| **Sigstore / model signing (OpenSSF)** | Model signing & provenance | 3.6, 6.3 |
| **CycloneDX ML-BOM** generators | AIBOM | 2.5, 6.3 |
| **MLflow / model registry** | Versioning, approved model registry | 3.5 |

<a id="study-plan"></a>
## Study Plan

**Window:** appointments mid-Dec 2026 → Jan 24, 2027 (extended from Jan 17; first-come, first-served — book early; seats near holidays go fast).
**Assumed exam date:** ~Jan 12–16, 2027 → about 4½ weeks. Shift weeks if you book earlier.
**Cadence:** ~1–1.5 h weekdays, 3 h weekend days. Holidays treated as light days.

### Daily habits (every day)
- 20 min flashcards ([sebastianmaute trainer](https://sebastianmaute.github.io/isc2aisecurityexam/trainer/))
- 1–2 Hub City Learning videos or an audio episode during commute/exercise

### Week 0 — Dec 10–14: Set up & baseline
- [ ] Book the exam slot on the ISC2 Dashboard → Pearson Professional Center
- [ ] Read the official outline end to end; mark each of the 41 objectives Green / Yellow / Red
- [ ] Take one **cold** 160-q timed mock (QuantumBitX or galloway03) → record per-domain %
- [ ] Read [cheat-sheets/owasp-llm-top10-versions.md](#owasp-llm-top10-versions) and [exam-technique.md](#exam-technique)

### Week 1 — Dec 15–21: Domains 1 & 2 (27%)
- [ ] Study guide chapters D1 (all 7 objectives) — fast where already strong
- [ ] OWASP LLM Top 10 2026 + Agentic Top 10 — full read
- [ ] D2: NIST AI RMF core + Playbook skim; EU AI Act tiers & Art. 5/50; ISO 42001 summary; GDPR Arts. 5, 17, 22, 35
- [ ] Practice: 60+ D1/D2 questions, review every explanation

### Week 2 — Dec 22–28: Domain 3 (19%) — holiday-light
- [ ] Data governance roles, lineage/provenance, privacy techniques table
- [ ] Model CIA: extraction, watermark vs fingerprint, signing, pickle/safetensors
- [ ] NIST AI 100-2 taxonomy (poisoning/privacy sections)
- [ ] Practice: 50+ D3 questions
- [ ] CTD **Assessment Test** (100 q, weighted like the exam): do it timed in 1 h 50 min, score each domain separately, and count lucky guesses as wrong

### Week 3 — Dec 29–Jan 4: Domains 4 & 6 (35%)
- [ ] D4: NHI identity, delegation (on-behalf-of), RBAC/ABAC/PBAC/JIT, excessive agency, MCP/A2A security, sandboxing, MLOps gates
- [ ] D6: STRIDE vs PASTA vs MAESTRO; MITRE ATLAS tactics + 5 case studies; red-team methodology; vuln vs limitation
- [ ] CLLMSP handbook Modules 6–7 (MCP, agents) — remember its OWASP numbering is 2023
- [ ] Hands-on: Gandalf + PortSwigger LLM labs (2–3 h)
- [ ] **Mock #2** (timed, 160 q)

### Week 4 — Jan 5–11: Domain 5 (19%) + weak spots
- [ ] AI IR end to end: walk one **prompt-injection data leak** and one **poisoning** incident through every phase (preserve → contain → eradicate → recover → lessons)
- [ ] Telemetry/SIEM, kill switches, circuit breakers, vector-store recovery, decommissioning
- [ ] Re-study every Red/Yellow objective: use the [page map](#ctd-page-map) to read just that lesson, then its 10-question check
- [ ] **Mock #3** → target ≥ 80% on unseen items

### Final 3 days
- [ ] Day −3: Appendix A tables / [frameworks-quick-ref](#frameworks-quick-ref), glossary
- [ ] Day −2: Weak-spot mode only, light; cover the right-hand columns of [confusable pairs](#confusable-pairs) and recall them
- [ ] Day −1: Exam technique, logistics (route, ID, arrive 30 min early), sleep

### Score tracker

| Mock | Date | D1 | D2 | D3 | D4 | D5 | D6 | Total |
|---|---|---|---|---|---|---|---|---|
| Baseline | | | | | | | | |
| #2 | | | | | | | | |
| #3 | | | | | | | | |

<a id="owasp-llm-top10-versions"></a>
## OWASP Top 10 for LLM Applications — Version Trap

Three editions are in circulation, and **study materials mix them**. The outline (6.5) names "OWASP LLM Top 10" without a year. Learn risks **by name**, not by number, and know the 2026 order as your default.

| # | 2023 (v1.1) | 2025 | **2026 (current, Aug 2026)** |
|---|---|---|---|
| 01 | Prompt Injection | Prompt Injection | **Prompt Injection** |
| 02 | Insecure Output Handling | Sensitive Information Disclosure | **Sensitive Information Disclosure** |
| 03 | Training Data Poisoning | Supply Chain | **Excessive Agency** ↑ |
| 04 | Model Denial of Service | Data and Model Poisoning | **Supply Chain** |
| 05 | Supply Chain Vulnerabilities | Improper Output Handling | **Data and Model Poisoning** |
| 06 | Sensitive Information Disclosure | Excessive Agency | **Unbounded Consumption** ↑ |
| 07 | Insecure Plugin Design | System Prompt Leakage | **Misinformation** |
| 08 | Excessive Agency | Vector and Embedding Weaknesses | **Hidden Context Exposure** (renamed/broadened from System Prompt Leakage) |
| 09 | Overreliance | Misinformation | **Vector and Embedding Weaknesses** |
| 10 | Model Theft | Unbounded Consumption | **Improper Output Handling** ↓ |

**Lineage of renamed items**

- Insecure Output Handling (2023) → Improper Output Handling (2025/26)
- Training Data Poisoning → Data and Model Poisoning (now includes fine-tuning + embeddings)
- Model DoS + Model Theft → folded into **Unbounded Consumption** (DoS, denial-of-wallet, model extraction)
- Overreliance → Misinformation
- Insecure Plugin Design → absorbed into Excessive Agency / Supply Chain
- System Prompt Leakage → **Hidden Context Exposure** (system prompts *plus* tool schemas, retrieved policy text, any non-user-facing context)

**Which source uses which**

| Source | Edition |
|---|---|
| Jirupathum Study Guide v2.0 | 2026 ✅ |
| CLLMSP Handbook v1.0 | 2023 v1.1 ⚠️ |
| CTD Unofficial Study Guide, Concise Guide and Quizlet file (Dec 2026) | 2025 ⚠️ (one flashcard calls 2025 "current") |
| Most 2024 books on the ISC2 reference list | 2023 or 2025 ⚠️ |

---

### OWASP Top 10 for Agentic Applications (Dec 2025)

| ID | Risk | One-liner |
|---|---|---|
| ASI01 | Agent Goal Hijack | Injected content redirects the agent's objective |
| ASI02 | Tool Misuse & Exploitation | Legit tools used for harmful/unintended ends |
| ASI03 | Identity & Privilege Abuse | Agent inherits/escalates/misuses credentials |
| ASI04 | Agentic Supply Chain | Poisoned tools, MCP servers, plugins, models, other agents |
| ASI05 | Unexpected Code Execution | Agent-generated code runs harmful commands |
| ASI06 | Memory & Context Poisoning | Malicious content persists and steers later sessions |
| ASI07 | Insecure Inter-Agent Communication | Unauthenticated/unvalidated agent-to-agent messages |
| ASI08 | Cascading Failures | One agent's fault propagates across the system |
| ASI09 | Human-Agent Trust Exploitation | Agent's persuasiveness gets harmful actions approved |
| ASI10 | Rogue Agents | Agent acts outside scope or under attacker control |

<a id="frameworks-quick-ref"></a>
## Frameworks Quick Reference

### NIST AI RMF 1.0
**Functions:** GOVERN (cross-cutting: policy, roles, culture) → MAP (context, use, risks) → MEASURE (test, quantify, track) → MANAGE (prioritize, treat, respond, monitor).
**7 trustworthy characteristics:** Valid & Reliable (foundation) · Safe · Secure & Resilient · Accountable & Transparent (spans all) · Explainable & Interpretable · Privacy-Enhanced · Fair with Harmful Bias Managed.
**Profiles:** AI 600-1 = GenAI profile (12 risks, e.g., confabulation, information integrity, IP, value chain/component integration).

### ISO/IEC family
| Standard | Role |
|---|---|
| 42001 | AI **management system** — certifiable (like 27001 for AI) |
| 23894 | AI **risk management** guidance (extends ISO 31000) |
| 42005 | AI system **impact assessment** guidance |
| 27090 | AI-specific **security threats** guidance (Oct 2026) |
| 22989 / 23053 | AI concepts & terminology / ML framework |

### EU AI Act (Reg. 2024/1689)
| Tier | Examples | Obligation |
|---|---|---|
| Unacceptable (Art. 5) | Social scoring, manipulative/exploitative AI, untargeted facial scraping, emotion recognition at work/school, most real-time remote biometric ID by police | **Banned** |
| High-risk (Annex I/III) | Hiring, credit scoring, education access, critical infrastructure, law enforcement, medical devices | Risk mgmt, data governance, tech docs, logging, human oversight, accuracy/robustness, conformity assessment, registration |
| Limited / transparency (Art. 50) | Chatbots, deepfakes, synthetic content | Disclose AI interaction; label synthetic content |
| Minimal | Spam filters, games | None (voluntary codes) |
**GPAI models:** documentation, copyright policy, training-data summary; systemic-risk GPAI adds evals, incident reporting, cybersecurity.
**Same tech, different tier:** tier depends on the *use*, not the model.
**Dates (as amended by the Digital Omnibus on AI, [Reg. (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj), in force 27 Jul 2026):**

| Applies from | What |
|---|---|
| 2 Feb 2025 | Prohibited practices (Art. 5) and AI literacy (Art. 4, since softened to "take measures to support" literacy) |
| 2 Aug 2025 | General-purpose AI model duties |
| 2 Aug 2026 | Art. 50 transparency. **Not** postponed |
| 2 Dec 2026 | Two added prohibitions (non-consensual intimate imagery, CSAM); end of the Art. 50(2) marking grace period for generative systems already on the market before 2 Aug 2026 |
| **2 Dec 2027** | High-risk, stand-alone (Annex III). Was 2 Aug 2026 |
| **2 Aug 2028** | High-risk, embedded in regulated products (Annex I) |

⚠️ Books and mocks written before July 2026 still give the old high-risk date.

### MITRE ATLAS
ATT&CK-style matrix for AI, **16 tactics** as of release v2026.09: Reconnaissance, Resource Development, Initial Access, **AI Model Access**, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, **AI Attack Adaptation** (formerly AI Attack Staging), Command and Control, Exfiltration, Impact. The two in bold are AI-specific. ATLAS updates often, so cite the release you mapped to. Use OWASP for *what's wrong in the app*, ATLAS for *how adversaries operate* — exam likes mapping a finding to **both**.

### Threat modeling (6.1)
| Method | Shape | Pick when |
|---|---|---|
| **STRIDE** | Per-element threat categories (Spoofing, Tampering, Repudiation, Info disclosure, DoS, EoP) | Component/data-flow-diagram level, quick and familiar |
| **PASTA** | 7-stage, risk- & business-impact-centric, attacker simulation | Business-aligned, risk-quantified analysis |
| **MAESTRO** (CSA, 2025) | 7 layers: 1 Foundation models · 2 Data ops · 3 Agent frameworks · 4 Deployment/infra · 5 Evaluation/observability · 6 Security & compliance (cross-cutting) · 7 Agent ecosystem | **Agentic / multi-agent** systems; threats between layers and agents |

### Privacy techniques (1.4, 3.2)
| Technique | Reversible? | Note |
|---|---|---|
| Anonymization | No | Truly out of GDPR scope only if re-identification not reasonably likely |
| Pseudonymization | Yes (with key) | Still personal data under GDPR |
| Tokenization | Yes (vault) | Common for PCI |
| Masking | Usually no (static) | Display/test data |
| k-anonymity | — | Each record indistinguishable from k-1 others; weak vs. homogeneity/background attacks |
| Differential privacy | — | Calibrated noise, ε budget; limits memorization, costs utility |
| Synthetic data | — | Preserves stats; check for leakage + **model collapse** if recursive |
| Federated learning | — | Data stays local; gradients still leak → combine with DP/secure aggregation |
| Homomorphic encryption / TEEs | — | Compute on encrypted data / confidential computing (2.5, 3.4) |

### Drift vocabulary (1.3)
- **Data drift:** input distribution changes. **Concept drift:** input→output relationship changes. **Behavioral drift:** model outputs change (e.g., after vendor update). **Model collapse:** degradation from training on model-generated data.

### Oversight (2.6)
- **HITL:** human approves *before* action. **HOTL:** human monitors and can intervene. **Human-out-of-the-loop:** fully automated.

### Adversarial ML attacks (1.5, 6.1)
| Attack | Phase | Goal |
|---|---|---|
| Poisoning / backdoor | Training | Corrupt behavior / hidden trigger |
| Evasion (adversarial examples) | Inference | Misclassification |
| Model extraction / stealing | Inference | Replicate model (IP theft) |
| Model inversion | Inference | Reconstruct training data features |
| Membership inference | Inference | Was X in the training set? |
| Prompt injection (direct/indirect) | Inference | Override instructions |
| Jailbreak | Inference | Bypass safety alignment |
| Embedding inversion | Storage | Recover text from vectors |

<a id="exam-technique"></a>
## Exam Technique (ISC2-style scenarios)

**Format reality:** 160 items, 180 minutes *including* breaks → ~67 s/item. **Linear: you cannot go back.** Answer, commit, move on.

### Decision ladder (when two answers both look right)
1. **People before money.** Life/safety and human rights outrank cost or uptime.
2. **Governance before tools.** Policy, ownership, inventory, risk assessment beat "buy product X."
3. **Prevent before detect, detect before respond.**
4. **Root cause over symptom.**
5. **Deterministic controls outside the model** beat instructions *to* the model (a system prompt is not a security boundary).
6. **Least privilege + human approval** for irreversible or high-impact agent actions.
7. **Think like a manager/advisor**, not the engineer at the keyboard — escalate, document, involve legal/privacy/data owners.

### Reading the question
- Read the **last sentence first**: FIRST, BEST, MOST, PRIMARY, LEAST.
- FIRST in an incident → usually *contain / preserve evidence / notify per plan*, not "retrain the model."
- Eliminate answers that are true but don't address the scenario's main risk.
- Watch for **vulnerability vs. model limitation** (hallucination is a limitation; a prompt injection that triggers a tool call is a vulnerability).

### Classic traps
- OWASP **number** questions using an old edition — answer by risk name.
- "Anonymized" data that's really pseudonymized.
- RAG returning documents the user can't otherwise see → enforce authorization **at retrieval**, not in the prompt.
- Secrets in system prompts → assume hidden context is extractable.
- Rolling back a compromised model **before** preserving weights, configs, dataset snapshots, logs.
- Treating agent identity as the user's identity → agents are **non-human identities** with their own scoped, short-lived credentials; carry the user's identity through delegation (on-behalf-of).

### From someone who sat the pilot
Salai MaragathaMani took it on Dec 24, 2026 and posted about the experience (format only, no items):
- **The clock was the hard part**: about 67 seconds per question, with little room to second-guess.
- **Not just a governance exam.** All six domains count, so a GRC background alone won't carry D3–D6.
- Questions read like typical ISC2 style. Existing AI risk/governance credentials and CISSP helped with the concepts.

**What I take from it:** aim for **60 seconds** an item in mocks. That puts you at item 40 by 0:40, 80 by 1:20, 120 by 2:00, and leaves 20 minutes for a break and slow items. The checkpoints under "Exam day" are the no-slack limit, not the target.

### Exam day
- Pearson **Professional** Center (not an authorized test center). Check ID requirements at isc2.org/exams before you go.
- No accommodations in the pilot. English only.
- Pace check (absolute limit): item 40 ≈ 45 min, item 80 ≈ 90 min, item 120 ≈ 135 min.

<a id="confusable-pairs"></a>
## Confusable Pairs

Terms an ISC2-style distractor will swap on you. Cover the right-hand columns and recall them.

### Attacks

| A | B | Tell them apart by |
|---|---|---|
| Prompt injection | Jailbreak | Injection overrides the *application's* instructions; a jailbreak defeats the *model's* safety training |
| Direct injection | Indirect injection | Typed by the user, or arriving inside content the model reads |
| Evasion | Poisoning | Input changed at inference, model intact; or training data changed, model altered |
| Model extraction | Model inversion | Steals the model; or reconstructs its training data |
| Inversion | Membership inference | "What did the data look like?" or "Was this record in it?" |
| Label flipping | Clean-label poisoning | Wrong labels; or correct labels on subtly crafted examples |
| Denial of service | Denial of wallet | Service unavailable; or service up and the bill ruinous |
| Memory poisoning | One-off injection | Persists into later sessions; or ends with the session |

### Models and measurement

| A | B | Tell them apart by |
|---|---|---|
| Model collapse | Mode collapse | Decay over generations of training on AI output; or one GAN producing few output types |
| Data drift | Concept drift | Inputs changed; or the right answer for the same input changed |
| Model/behavioral drift | Configuration drift | Behavior shifts statistically; or settings leave the approved baseline |
| Precision | Recall | Of what I flagged, how much was real; or of what was real, how much I flagged |
| RAG | Fine-tuning | Changes what the model reads; or changes the weights |
| Verification | Validation | Built to spec; or fit for the intended use |
| Explainability | Interpretability | Reasons can be given for an output; or the model itself is understandable |

### Data, privacy and crypto

| A | B | Tell them apart by |
|---|---|---|
| Tokenization (NLP) | Tokenization (data protection) | Splits text into units; or swaps a value for a surrogate. A third "token" is an access credential |
| Anonymized | Pseudonymized | Can't reasonably be re-linked; or can, so still personal data |
| Provenance | Lineage | Where it came from; or what happened to it since |
| Provenance | Pedigree | Origin and custody; or what it was derived from (e.g., base model) |
| Residency | Sovereignty | Where data sits; or whose law governs it. *Localization* = law says it must stay |
| Controller | Processor | Decides why and how; or acts on instructions. A vendor training on your data for its own ends is no longer just a processor |
| DPIA | FRIA | GDPR, personal data; or EU AI Act, fundamental rights |
| BYOK | HYOK | Your key imported into the provider's KMS; or your key never leaves you |
| Unlearning | Suppression | Influence removed from the model; or output merely filtered |
| Watermark | Fingerprint | Added on purpose; or measured from what is already there |
| Hash | Signature | Integrity; or integrity plus who signed |

### Governance and assurance

| A | B | Tell them apart by |
|---|---|---|
| Policy | Standard | Intent; or specific measurable requirement. Both mandatory. *Guidelines* are not |
| Accountable | Responsible | One named person answers for it; or those who do the work |
| HITL | HOTL | Approves before it takes effect; or supervises and can step in |
| Override | Intervention | Changes one decision; or stops or restricts the system |
| Compensating control | Risk acceptance | Another control does the job; or a named owner lives with the risk |
| ISO/IEC 42001 | ISO/IEC 27001 | AI management system; or information security management system |
| SOC 2 Type I | Type II | Design on a date; or operation over a period |
| Model card | AIBOM | What it is for and how well it works; or what it is made of |
| KPI | KRI | How well a process performs; or early warning that risk is rising |

### Architecture, operations and testing

| A | B | Tell them apart by |
|---|---|---|
| MCP | A2A | Agent to tools and data; or agent to agent |
| PDP | PEP | Decides; or enforces |
| OAuth 2.0 | OpenID Connect | Authorization; or adds user authentication |
| RBAC | ABAC | By role; or by attributes of user, resource, action and context |
| Rate limit | Quota | Per time window; or total over a longer period |
| Load test | Stress test | Up to expected peak; or beyond it |
| SIEM | SOAR | Collects, correlates, alerts; or automates the response |
| Playbook | Runbook | What and who; or exact steps |
| Vulnerability register | Exposure register | What is weak; or how reachable it is |
| Rollback | Clean checkpoint | Redeploys an earlier released model; or resumes *training* from a trusted saved state |
| Circuit breaker | Kill switch | Automatic on a threshold; or commanded and decisive |
| RTO | RPO | Time to restore; or data you can afford to lose |
| Canary | Shadow | Real users see it; or nobody does |
| Vulnerability | Model limitation | An adversary can exploit it to cross a boundary; or it is wrong with nobody attacking |
| OWASP LLM Top 10 | MITRE ATLAS | What kind of weakness; or how the adversary moves |

<a id="cross-check"></a>
### Cross-check notes for the CTD guide and flashcards

Dated points to correct as you study. I spot-checked fast-moving facts, not the whole 1,236 pages.

| In the CTD material | Use instead |
|---|---|
| OWASP LLM Top 10 is given in its **2025** order (guide pp. 115 and 854). The flashcard "OWASP Top 10 for LLM Applications" calls 2025 current | OWASP published the **2026** edition in August 2026. Learn risks by name, with the [version table](#owasp-llm-top10-versions) |
| Flashcards tagged LLM05, LLM08 and LLM10 **:2025** | In 2026: Improper Output Handling = LLM10, Vector and Embedding Weaknesses = LLM09, Unbounded Consumption = LLM06 |
| Flashcard "OWASP LLM 2025 list" includes System Prompt Leakage (07) | Renamed and widened to **Hidden Context Exposure** (LLM08:2026) |

These held up when checked on Dec 26, 2026: the EU AI Act dates after the Digital Omnibus, Colorado SB 26-189, the ATLAS tactic rename, and the pilot window to Jan 24, 2027.

## Domain notes (click to expand)

<a id="domain-1"></a>
<details>
<summary><b>Domain 1 — AI Concepts & Security Fundamentals (10%, ~16 items)</b></summary>

Light weight, but its vocabulary is used everywhere else.

### 1.1 AI concepts & fundamentals
- **AI ⊃ ML ⊃ Deep learning ⊃ GenAI/LLMs.** Narrow vs general AI; symbolic (rules) vs statistical.
- **ML paradigms:** supervised (labeled; classification/regression), unsupervised (clustering, anomaly detection), semi-/self-supervised (LLM pre-training is self-supervised next-token prediction), **reinforcement** (agent, reward, policy; RLHF).
- **Evolutionary computation:** genetic algorithms — population, fitness, mutation, crossover.
- **Neural nets:** CNN = spatial/images; RNN/LSTM = sequences, sequential (slow, vanishing gradients); **Transformer** = self-attention over the whole sequence in parallel (Q/K/V, multi-head, causal masking for decoders).
- **Hardware:** GPU (parallel matrix math), TPU (Google ASIC), HBM/VRAM limits model size; accelerators are a shared, high-value asset → isolation (4.2).

### 1.2 GenAI & modern architectures
- **Multimodal** models take/produce text, image, audio, video → more injection channels (hidden text in images, audio).
- **Prompt engineering:** zero/few-shot, chain-of-thought, role prompting, system vs user prompts, delimiters. Not a security control.
- **RAG:** embed query → vector search → stuff retrieved chunks into context. Reduces hallucination, adds **indirect injection, poisoned docs, access-control bypass, embedding inversion**.
- **Fine-tuning:** full vs **PEFT** (LoRA = low-rank adapter matrices; QLoRA = on quantized base). Cheap → easy to slip in backdoors; track adapter lineage (4.3).
- **Agents / Agentic AI:** LLM + tools + memory + planning loop (ReAct: thought → action → observation). **A2A** (agent-to-agent), **MCP** (model ↔ tools/data), session persistence, long-term memory → memory poisoning.
- **NLP blocks:** tokenization (BPE/SentencePiece), embeddings (dense vectors capturing meaning), **context window** (input + output token budget), **token management** (limits, cost, truncation can drop safety instructions).
- **Vector DBs:** store embeddings + metadata; similarity search (cosine/ANN). Need tenant isolation, metadata-based authZ, encryption.

### 1.3 Limitations & performance
- **Hallucination/confabulation**, non-determinism (temperature/top-p), poor calibration/uncertainty.
- **Drift:** data, concept, behavioral (see cheat sheet). **Model collapse** from recursive synthetic training data.
- **Metrics:** accuracy, precision, recall, F1, ROC-AUC (classifiers); perplexity, BLEU/ROUGE (text); benchmarks (MMLU etc.) — benchmark contamination risk.
- **Operational modes:** HITL vs HOTL vs fully automated — choose by impact & reversibility.

### 1.4 Data management & privacy
- Structured vs unstructured; lifecycle: acquire → extract → clean → transform → label → store → use → retain/delete.
- Quality dimensions: accuracy, completeness, consistency, timeliness, relevance, representativeness (bias!).
- **Provenance** = where data came from and how it changed. Foundation for poisoning defense.
- Privacy techniques: tokenization, masking, k-anonymity, synthetic data, DP (see cheat sheet).

### 1.5 Security fundamentals & threats
- **Zero Trust for AI:** never trust model outputs, retrieved content, or agent requests by default; verify every call; least privilege for tools.
- Threats: prompt injection (direct/indirect), jailbreaking, evasion, data exfiltration via outputs/tools, model inversion, poisoning.
- Frameworks: **OWASP** (app risks), **NIST** (AI RMF, AI 100-2 taxonomy), **MITRE ATLAS** (adversary TTPs).

### 1.6 Controls, safeguards, principles
- **Guardrails:** input validation/classifiers, output validation, toxicity/PII detection, topic restriction — external to the model, layered.
- **Responsible AI:** transparency, explainability (SHAP/LIME, model cards), fairness, bias awareness, accountability.
- **Model verification:** hash/sign artifacts, eval suites, red-team before release.
- **Isolation:** sandboxed code execution, separate training vs inference environments, network egress controls.

### 1.7 Solutions & use cases
- Business workflows, copilots/code assistants (vibe-coding risk), customer service bots.
- Regulated industries: healthcare (PHI, HIPAA BAAs, clinical safety), finance (model risk mgmt, fair lending), law enforcement (EU high-risk/prohibited uses).
- **AI for SecOps:** alert triage, UEBA, threat intel summarization, vuln prioritization, SOAR automation — with HITL for containment actions.

**Self-check:** Why is prompt injection architecturally hard? (No trust boundary between instructions and data inside the context window.)

### Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](#community) objective by objective. Written in my own words; numbers in the examples are mine.

- **Precision vs recall, worked:** 1,000 events, 20 malicious. The detector flags 40 and 15 are real. Precision = 15/40 = **37.5%**; recall = 15/20 = **75%**; accuracy = (15 + 955)/1,000 = **97%**. A detector that never alerts scores **98%** accuracy, which is why accuracy misleads on rare events. (1.3.4)
- **Uncertainty:** *aleatoric* = noise in the data itself, can't be trained away; *epistemic* = the model doesn't know enough, better data helps. *Calibration* = stated confidence matches real accuracy. (1.3.1)
- **Query-only attackers can still optimize.** Evolutionary/genetic search needs only a score back, not gradients, so it suits black-box attacks. (1.1.3)
- **Package hallucination ("slopsquatting"):** a model invents a dependency name, an attacker registers it. Verify packages before install. (1.3.1, 1.7.1)
- **k-anonymity's successors:** *l-diversity* requires variety in the sensitive value within each group; *t-closeness* requires each group's distribution to resemble the whole dataset's. (1.4.5)
- **Training-serving skew:** features computed one way in training and another in production. Looks like drift, but it is a pipeline bug. (1.4.2)
- **SOC tools read attacker-written text.** An email or log line can carry an injection aimed at your triage assistant. (1.7.3)

</details>

<a id="domain-2"></a>
<details>
<summary><b>Domain 2 — AI Governance, Ethics, Risk & Compliance (17%, ~27 items)</b></summary>

### 2.1 Governance, frameworks, policies
- **Core set:** EU AI Act (law, risk tiers), NIST AI RMF (voluntary, GOVERN/MAP/MEASURE/MANAGE), ISO/IEC 42001 (certifiable AIMS), GDPR (personal data, Art. 22).
- **AI vs IT governance:** AI adds probabilistic behavior, drift, data dependency, ethics/bias, explainability, autonomous action, evolving vendor models → needs continuous reassessment, not one-time approval.
- **Policy hierarchy:** policy (intent, mandatory) → standards (specific mandatory requirements) → procedures (steps) → guidelines (recommended).
- **AI use-case inventory:** single register of every AI system/use case, owner, data, risk tier, vendor — prerequisite for everything else (and for shadow-AI control).
- **Roles:** Chief AI Officer, AI governance board/committee, AI Ethics Officer, AI Champions in business units, model owners, data stewards.

### 2.2 Responsible AI & ethics
- Principles: fairness, reliability & safety, privacy & security, inclusiveness, transparency, accountability.
- **Bias sources:** historical, sampling/representation, measurement, labeling, aggregation, deployment. Mitigate pre-processing (rebalance), in-processing (constraints), post-processing (threshold adjust). Fairness metrics (demographic parity, equalized odds) can conflict.
- **Explainability:** global vs local; model cards; right to explanation.
- **Societal:** energy/water use, labor impact, misinformation, concentration of power.
- **ISC2 Code of Ethics canons (in order):** protect society & infrastructure → act honorably, honestly, justly, responsibly, legally → provide diligent, competent service to principals → advance and protect the profession.

### 2.3 Risk management & assessments
- AI-specific risk quantification: likelihood × impact, plus **autonomy, reversibility, scale (blast radius), affected population**.
- **Impact assessments:** algorithmic impact assessment, DPIA (GDPR Art. 35), FRIA (EU fundamental-rights impact, for certain high-risk deployers).
- **Risk tiers** by human impact × technical complexity → tier drives controls, approvals, testing depth, review cadence.
- **Treatments:** avoid, mitigate, transfer (contract/insurance), accept (documented, by the right owner).
- **Reassessment triggers:** model/version change, fine-tune, new data source, behavioral drift, new vuln disclosure, new use/population, regulatory change, incident.

### 2.4 Privacy, protection & IP
- Sensitive types: PII, PHI (HIPAA, BAA needed with vendors), financial (PCI DSS, GLBA), **export-controlled** (ITAR/EAR — model weights/technical data can be controlled), biometrics.
- **IP:** training-data copyright, licenses (open-weight model licenses differ!), fair use uncertainty, output ownership, trade-secret leakage via prompts.
- **Data derivation / regulatory contamination:** a model trained on regulated data may itself become regulated; mixing datasets imports the strictest obligations.
- Retention/deletion: erasure in logs, vector stores, fine-tune sets; **machine unlearning** is immature → prefer data minimization up front.
- Consent: purpose-specific, withdrawable; scraping "public" data still has GDPR/ToS implications.

### 2.5 Third-party & supply chain
- Due diligence: SOC 2/ISO 27001/42001 reports, model cards, data-handling terms (training on your prompts? retention? region?), sub-processors.
- Contract: security SLAs, **incident notification rights and timelines**, audit rights, data residency, model change notification, exit/portability.
- **SBOM / AIBOM:** models, datasets, adapters, libraries, hardware deps → speeds IR ("are we affected?").
- **Shared responsibility** shifts across SaaS AI / API / self-hosted.
- Data center: TEEs, confidential computing (encrypt data in use), GPU attestation.

### 2.6 Accountability, oversight, auditing
- HITL vs HOTL; defined **intervention / override / sign-off authorities**.
- **Shadow AI:** detect via CASB/SWG/DLP, expense reports, OAuth app grants; respond with approved alternatives + AUP, not just blocking.
- Governance artifacts: model cards, datasheets, decision logs, exception/risk-acceptance records, approval records.
- **AI labeling:** disclose AI interaction; watermark/label synthetic media (EU Art. 50, C2PA content credentials).
- Audits: internal & external for compliance, bias, drift, business outcome.

### 2.7 Education & awareness
- Skills/gap analysis for AI operators; role-based training (developers, data scientists, executives, end users).
- Measure effectiveness: phishing-style AI misuse simulations, policy violation trends, shadow-AI reduction, incident reporting rates.

### Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](#community) objective by objective. Written in my own words; numbers in the examples are mine.

- **Quantifying risk, worked:** SLE = asset value × exposure factor = $500k × 40% = $200k. ALE = SLE × ARO = $200k × 0.25 = **$50k/yr**. A $30k/yr control that cuts ARO to 0.05 leaves ALE at $10k: it saves $40k for $30k, so it is worth $10k/yr. For AI, use ranges and rate harm to people separately. (2.3.1)
- **Four-fifths rule, worked:** group A selected 60%, group B 42%. 42/60 = **0.70**, below 0.80, so it flags adverse impact. A screen, not proof. (2.2.2)
- **ISO/IEC 42001 mechanics:** requirements sit in clauses 4–10; the **Statement of Applicability** records which Annex A controls are in or out and why. A certificate covers the *management system*, not any one model's accuracy or fairness. (2.1.1)
- **Three lines:** own the risk → oversee it → independently assure it. Validators don't build; auditors don't operate. (2.1.5)
- **SOC 2:** Type I = control design on a date; **Type II** = operating effectiveness over a period. Read the scope, and look for a carved-out model provider. (2.5.1)
- **US state/city law is moving:** Colorado's 2024 AI Act was repealed before it applied. Its replacement, **SB 26-189**, covers automated decision-making technology from **1 Jan 2027**. NYC Local Law 144 requires bias audits for automated hiring tools. (2.1.1)
- **Deemed export:** giving controlled technical data to a foreign person counts as an export even if nothing leaves the country. (2.4.1)
- **Algorithmic disgorgement:** a regulator can order the *model* deleted, not only the unlawfully obtained data. (2.4.3)
- **Oversight on paper:** an override rate near zero may mean rubber-stamping. Seed known errors to find out. A reviewer blamed for a system they couldn't control is a **moral crumple zone**. (2.6.1)
- **Concentration risk:** many use cases, or a whole sector, on one provider or model fail together. (2.1.4, 2.2.4)
- **Training metrics (Kirkpatrick):** reaction → learning → behavior → results. Completion rate shows reach, not effect. (2.7.3)
- **NIST Cyber AI Profile (IR 8596)** maps AI onto CSF 2.0. Still a preliminary draft when I checked on Dec 26, 2026. (2.1.1)

</details>

<a id="domain-3"></a>
<details>
<summary><b>Domain 3 — AI Data Management, Privacy & Model Security (19%, ~30 items)</b></summary>

Heaviest domain (tied with D5).

### 3.1 Data governance, lineage, accountability
- Roles: **owner** (accountable, classifies), **steward** (quality/day-to-day), **custodian** (technical protection), **controller** vs **processor** (GDPR).
- **Sovereignty/residency:** where data and inference physically run; cross-border transfer mechanisms (SCCs, adequacy).
- Classification + tagging travel with data into embeddings and fine-tunes.
- **Lineage** = full transformation history; **provenance** = origin & authenticity; distinguish real vs synthetic.
- **Chain of custody** for datasets: who touched what, when, signed/hashed.
- Lifecycle: collect → validate → transform → store → use → retain → archive → delete.

### 3.2 Privacy & compliance controls
- **Privacy by Design:** consent, purpose limitation, lawful basis, data minimization, storage limitation, default privacy.
- Techniques: tokenization, anonymization, pseudonymization, **differential privacy**, masking, noise injection.
- GDPR, HIPAA, PCI DSS applied to prompts, logs, embeddings, training sets.
- AI-specific: memorization, **right to erasure vs trained weights**, inference of sensitive attributes, unintentional bias.

### 3.3 Training data security
- Integrity: hashes, signed datasets, immutable versioned storage, access control on labeling.
- **Poisoning** (availability vs targeted), **backdoors/triggers**, clean-label attacks; defenses: provenance, outlier/statistical detection, data sanitization, robust training, holdout eval, red-team.
- Unauthorized **label modification** → RBAC + audit on labeling tools; consensus labeling.
- Dataset versioning (DVC/lakeFS) → rollback & forensics.
- Recursive/synthetic data → collapse & error amplification; validate trustworthiness.

### 3.4 Cryptographic & data protection
- **DSPM:** discovers where sensitive data lives across cloud/AI pipelines.
- **DLP + semantic filtering** on prompts and completions (pattern + ML classifiers).
- Encryption: at rest (AES-256, KMS), in transit (TLS 1.2+/mTLS), **in use** (TEEs/confidential computing, HE).
- Key lifecycle: generate, distribute, rotate, revoke, destroy; **BYOK/HYOK**; secrets managers, never secrets in prompts/code.
- Purpose-based access (ABAC), agentic data catalogs that expose only allowed data to agents.
- **Sanitization:** cryptographic erase for high-density SSD/NVMe arrays (overwrite unreliable), physical destruction (shred/micro-shred) for end-of-life.

### 3.5 Model lifecycle & governance
- Model ownership, risk classification, approval workflow, **approved model registry**, model cards.
- Deployment pipeline: validate → package → sign → scan → serve; credential management for serving.
- I/O sanitization, controlled updates, **rollback** plan.
- Monitoring: drift, bias, anomalies, performance; privacy-preserving audit trails.

### 3.6 Model CIA
- **Confidentiality:** protect weights (encryption, access control, TEEs), prevent **extraction** (rate limits, query monitoring, output perturbation, limit logits/probabilities).
- **Watermarking** (embedded in outputs or weights) vs **fingerprinting** (identify model by behavior) → prove theft/provenance.
- **Integrity:** signing (Sigstore/OpenSSF model signing), hashing, version control; avoid unsafe formats (**pickle → RCE**; prefer safetensors).
- **Availability:** rate limits, quotas, token caps, autoscaling, graceful degradation/fallback models.

### 3.7 Data & model supply chain
- Risk-assess third-party/open/public datasets (license, provenance, poisoning).
- Verify vendor authenticity (signatures, hashes, trusted registries).
- Foundation/pre-trained model risks: hidden backdoors, unknown training data, license restrictions, malicious repos/typosquatting on model hubs.

### Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](#community) objective by objective. Written in my own words; numbers in the examples are mine.

- **A clean hash is not a clean dataset.** Hashing proves the bytes didn't change; it says nothing about whether they were poisoned before hashing. Same for a signed model. (3.3.1, 3.6.4)
- **Verify every time it is read or loaded**, not only at intake, and **fail closed**. Keep reference hashes where someone who can alter the file can't alter them. (3.3.4, 3.6.4)
- **Finding backdoors:** normal accuracy tests pass. Look for activation clustering, trigger reconstruction, fine-pruning and a trusted holdout set. (3.3.2)
- **Label integrity:** named annotator accounts, overlap between annotators, hidden known-answer items, and alerts when one annotator's distribution drifts from the rest. (3.3.3)
- **Synthetic data test:** train on synthetic, **test on real** (TSTR). More faithful data also leaks more. (3.3.5)
- **Posture tools:** DSPM = where sensitive data is and who can reach it; CSPM = cloud configuration; AI-SPM = models, pipelines and AI services; DLP = stops data moving. (3.4.1)
- **Envelope encryption:** a data key (DEK) encrypts the data, a key-encryption key (KEK) in the KMS wraps the DEK. **BYOK** still places your key in the provider's KMS; **HYOK** keeps it out. (3.4.4)
- **Sanitization levels:** Clear → Purge → Destroy. Flash defeats overwriting (wear leveling) and degaussing (not magnetic). Crypto-erase works only if data was encrypted from the first write and *every* key copy is gone. (3.4.6)
- **Erasure ladder for models:** retrain > exact unlearning (e.g., sharded training) > approximate unlearning > output suppression. Suppression hides data; it does not remove it. (3.2.4, 4.3.5)
- **Privacy-preserving logs:** metadata by default, content briefly and for a stated purpose. Use a **keyed** hash (HMAC): a plain hash of a phone number is easy to guess. (3.5.6)
- **Regime quick check:** GDPR = law, 72-hour notice to the authority; HIPAA = US sector law, BAA before a vendor touches PHI; PCI DSS = contractual standard, not a statute. (3.2.3)
- **Rollback fails quietly** if you restore the model but not its matching prompt, index, adapter or tokenizer. (3.5.4)

</details>

<a id="domain-4"></a>
<details>
<summary><b>Domain 4 — Secure AI Architecture, Engineering & IAM (18%, ~29 items)</b></summary>

### 4.1 Secure design principles
- ZT, defense in depth, privacy by design, secure defaults, fail-safe, least functionality.
- Threat-model **each component**: user interface, orchestrator, model, RAG retriever, vector DB, tools/plugins, memory, logs.
- Trade-offs: latency vs explainability vs cost vs accuracy (e.g., more guardrail calls = more latency).
- **Build vs buy:** hosted API (less control, vendor risk, faster) vs self-managed open weights (full control + full responsibility).
- **Secure integration:** MCP servers & A2A — authenticate (OAuth 2.1), scope tools narrowly, pin/verify tool descriptions (defend **tool poisoning & rug pulls**), validate all tool inputs/outputs.

Defense-in-depth order for an LLM app (outer → inner): network → authN/authZ → input guardrails → model constraints → output validation → monitoring.

### 4.2 Infrastructure & platforms
- Harden cloud/on-prem/hybrid: CIS baselines, private endpoints, no public model endpoints by default.
- **Isolation/sandboxing** for training vs inference, per-tenant; containers/gVisor/microVMs for code-executing agents; egress allow-lists.
- Resource exhaustion: rate limiting, compute throttling, token/quota caps.
- **Isolated accelerator capacity:** dedicated GPUs/MIG partitions for sensitive workloads (side-channel, residual memory).
- Physical: power density, cooling, rack security, fire suppression for GPU clusters.

### 4.3 MLOps/LLMOps pipelines
- Secure CI/CD: signed commits & artifacts, container scanning, SBOM/AIBOM, isolated build runners, secrets in vault.
- Integrity/confidentiality of ingestion & transformation.
- **Lineage for fine-tuning:** which base model + dataset + hyperparameters + adapter produced this artifact.
- **Validation gates:** eval thresholds, safety/red-team tests, bias checks must pass before promotion.
- **Unlearning** capabilities for trained artifacts (retrain-from-clean, SISA sharding, adapter removal).

### 4.4 Guardrails & controls
- Input: prompt sanitization, content filtering, **context boundary validation** (mark/segregate untrusted content).
- Architectural guardrails for autonomy: harness/orchestrator enforces policy, step limits, allowed tools, approvals — not the model.
- Testing: functional, performance, load, **stress**, exception handling (what happens when the guardrail service is down? → fail closed).

### 4.5 Identification & authentication
- **Human vs non-human identities (NHI):** workloads, agents, services, tools — each needs its own identity.
- Non-repudiation: per-agent identities, signed actions, tamper-evident logs, user identity carried via **on-behalf-of / token exchange** delegation.
- M2M: OAuth client credentials, mTLS, workload identity (SPIFFE), short-lived API tokens.
- Humans: federation, SSO, MFA.
- Secrets management: vault, rotation, no keys in prompts/system prompts/code.

### 4.6 Authorization & access control
- **PoLP & SoD** across models and agent workflows (e.g., the agent that drafts a payment can't approve it).
- RBAC (roles), **ABAC** (attributes — better for multi-tenant RAG), PBAC (central policy engine, e.g., OPA), **JIT** elevation.
- Execution boundaries & API scopes per tool.
- Prevent **excessive agency**: excessive functionality, excessive permissions, excessive autonomy → minimal tools, scoped creds, HITL for high-impact.
- Prevent over-delegation & lateral movement between agents.

### 4.7 Identity lifecycle & auditing
- Inventory of human + NHI identities (agents sprawl fast).
- Provision/deprovision with the agent/model lifecycle; orphaned API keys are a top risk.
- Periodic access reviews; **ISPM** (identity security posture management).
- Audit utilization: token accounting, rate-limit hits, session timeouts.

### Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](#community) objective by objective. Written in my own words; numbers in the examples are mine.

- **Three ways an agent can act for a user:** *impersonation* (uses the user's credential, agent invisible), *shared service account* (user invisible, confused-deputy risk), **delegation** (token names both). Pick delegation. (4.5.2)
- **Effective rights = user's rights ∩ agent's role**, and authority should only shrink at each hop (*attenuation*), with a depth limit. (4.6.1, 4.6.4)
- **MCP/tool threats by name:** *tool poisoning* (hidden instructions in a description), *rug pull* (tool changes after approval), *shadowing* (malicious tool imitates a real one), *token passthrough* (forwarding the user's token downstream). Pin, re-verify, and exchange tokens rather than forward them. (4.1.5)
- **JWT checks:** signature and algorithm, issuer, audience, expiry, scope. JWTs are hard to revoke, so keep them short-lived. DPoP or mTLS binding makes a stolen token useless on its own. (4.5.3)
- **PDP decides, PEP enforces.** Neither is the model. (1.5.1, 4.6.2)
- **Secret zero:** the first credential needed to fetch all others. Workload identity (SPIFFE, cloud federation) removes it. (4.5.5)
- **Two LLM filters are not two independent layers.** They fail for the same reasons; put a deterministic check behind them. (4.1.1)
- **GPU sharing, weakest to strongest isolation:** time-slicing → hardware partition (MIG) → whole-GPU passthrough → dedicated host. Clear accelerator memory between tenants. (4.2.4)
- **Load vs stress:** load = expected and peak volume; stress = past the limit, to see *how* it fails. Classic bad failures: guardrail timeout → allow, context overflow → system prompt dropped. (4.4.3, 4.4.4)
- **Pipeline integrity:** ephemeral build runners, pinned dependencies, provenance attestation (SLSA), signature check at admission. Promote the tested artifact; don't rebuild it. (4.3.1)
- **Non-human identities have no HR events.** Give each an owner and an expiry; deprovision keys, refresh tokens, OAuth grants, memory and schedules together. (4.7.2)
- **Access review vs ISPM vs ITDR:** periodic human attestation / continuous posture / live threat detection. (4.7.3)
- **Facility terms:** N+1 = one spare, 2N = full duplicate; pre-action sprinklers need detection *and* head activation. People outrank equipment. (4.2.5)

</details>

<a id="domain-5"></a>
<details>
<summary><b>Domain 5 — Secure AI Operations & Incident Response (19%, ~30 items)</b></summary>

Tied for heaviest. Classic IR lifecycle (prepare → detect/analyze → contain → eradicate → recover → lessons learned) with AI-specific twists.

### 5.1 SecOps foundations & readiness
- PoLP, SoD in operations; clear **model owner / data owner / MLOps / SecOps** RACI.
- Release requirements: human-override baseline, **reject/refusal-rate thresholds**, eval pass criteria.
- Playbooks/runbooks + **tabletops** for AI scenarios (data poisoning, model tampering, prompt-injection-driven data leak, rogue agent).
- Configuration management: version prompts, system prompts, guardrail configs, model versions; detect **config drift**; control automated model updates from vendors.

### 5.2 Telemetry, monitoring, logging
- Collect: prompts, completions, embeddings/retrievals, **tool calls & parameters**, API traffic, guardrail verdicts, token usage, model version.
- Correlate in **SIEM/SOAR** with threat intel.
- **Log integrity** (WORM, hashing) + evidence documentation.
- **Privacy-preserving telemetry:** mask/tokenize PII in logs; logs of prompts are themselves sensitive data.
- Real-time behavior monitoring: drift, refusal-rate changes, agent action anomalies.

### 5.3 Runtime threat detection
- Inputs/prompts (injection classifiers), retrieval chains (poisoned docs), outputs (leakage), resource spikes (DoS / denial of wallet / extraction).
- Misuse of access/agency: unknown identities, over-privileged agents, unusual tool sequences (read-then-exfil pattern).
- Secret exposure in outputs; anomalous tool execution.
- Integrity of data, knowledge bases, models, pipelines (hash drift).
- AI-driven SecOps: UEBA, automated triage, AI-assisted hunting (with validation).

### 5.4 Vulnerability & posture management
- **Model vulnerability/exposure register** (models, versions, known weaknesses, exposures).
- Prioritize by context and consequence (exposure, data sensitivity, autonomy), not CVSS alone.
- Patch pipelines, dependencies, open-source libs (e.g., inference servers, orchestration frameworks).
- Legacy models you can't patch → compensating controls + usage restrictions.
- Continuous security reviews; posture metrics.

### 5.5 Respond & contain
- **AI triage taxonomy:** prompt injection, jailbreak, data poisoning, model theft/extraction, data leakage, agent misuse, supply-chain compromise.
- Escalation: SecOps + MLOps + data science + legal + privacy + compliance + comms.
- Containment: **model rollback**, endpoint isolation, rate limiting, disable tools, revoke agent credentials, **pipeline suspension, agent termination / kill switch**.
- **Preserve first:** model states/weights, configs, system prompts, dataset & vector-store snapshots, logs — before rollback/retrain.

### 5.6 Investigate, eradicate, forensics
- Kill-chain reconstruction (e.g., poisoned doc → retrieval → injected instruction → tool call → exfil).
- RCA, forensic timeline, attribution (threat actor, insider, compromised vendor).
- Eradicate: sanitize data, purge poisoned vectors, retrain from clean checkpoint, patch, rotate secrets.
- **Safety regression testing** before reintroduction to production.

### 5.7 Recovery, BC/DR, post-incident
- Recovery: trusted model rollback, clean checkpoint restore, **vector-store recovery** (re-embed from trusted sources).
- **Circuit breakers & kill switches** (auto-halt on anomaly thresholds).
- BC/DR: map critical AI dependencies (vendor API, GPUs, vector DB), fallback (rules engine, smaller model, human process).
- Post-incident review, lessons learned, **TTP register** updates (map to ATLAS).
- Secure decommissioning: unlearning, model termination, credential revocation, data/media sanitization.

### Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](#community) objective by objective. Written in my own words; numbers in the examples are mine.

- **Two-sided thresholds:** override rate too high = weak model, too low = rubber-stamping. Reject rate too high = over-blocking or attack, too low = a control may be broken. Set both **before** testing. (5.1.3)
- **Playbook = what and who; runbook = how, step by step.** Tabletop = talk it through; functional = do it in test; full-scale = live simulation. (5.1.4)
- **Canaries, three kinds:** canary *credential* (its use means theft), canary *query* (known answer, reveals index tampering), canary *deployment* (small traffic share). (5.3.3, 5.3.4, 6.2.4)
- **You can't re-run the prompt to recreate the evidence.** Output is non-deterministic, so log prompt, retrieved context, model/prompt versions and parameters at the time. (5.2.3)
- **Early drift signals:** ground truth arrives late, so watch input and output distributions (e.g., population stability index). (5.2.5)
- **Severity isn't priority.** A "medium" injection in an agent with powerful tools can outrank a "critical" flaw on an isolated host. (5.4.2)
- **Patches can change model behavior.** Re-run the evaluation suite after framework or driver updates. Virtual patch at the gateway when you can't fix the flaw. (5.4.3)
- **Stopping an agent, in order:** halt the loop from outside → revoke credentials → stop sub-agents and schedules → make in-flight actions safe → preserve state → quarantine memory. (5.5.4)
- **Before restarting a suspended pipeline**, validate the data that queued up during the pause. (5.5.4)
- **Cleaning the data doesn't clean the model.** Learned poison stays in the weights: retrain or restore a checkpoint that predates the compromise. Rebuild adapters and embeddings that descend from it. (5.6.4)
- **Rebuilding a vector store:** same embedding model and chunking, and restore the **permission metadata**, not only the text. (5.7.1)
- **Circuit breaker vs kill switch:** automatic, threshold-based, often partial (closed / open / half-open) vs commanded, immediate and independent of the agent. Test both; decide who may press the second. (5.7.2)
- **RTO** = how fast back; **RPO** = how much data loss; **MTD** = longest survivable outage. AI twist: a model can be *running* but withdrawn because nobody trusts it. (5.7.3)
- **"The model was tricked" is a proximate cause.** Root cause asks why it had the reach to do harm. (5.6.2)

</details>

<a id="domain-6"></a>
<details>
<summary><b>Domain 6 — AI Threats, Testing & Lifecycle Management (17%, ~27 items)</b></summary>

### 6.1 Threat modeling & intelligence
- **STRIDE / PASTA / MAESTRO** — see [frameworks-quick-ref](#frameworks-quick-ref).
- Threat actors: nation-states (IP/model theft), criminals (fraud, denial-of-wallet), hacktivists, researchers, **insiders** (human and non-human — a compromised agent is an insider).
- Adversarial ML: evasion, poisoning, extraction, inversion, membership inference, backdoors.
- GenAI/RAG/agentic/multimodal-specific: indirect injection, memory poisoning, tool poisoning, cross-modal injection.
- Availability: compute exhaustion, **token exhaustion**, recursive agent loops, denial of wallet.

### 6.2 Secure AI development lifecycle & change mgmt
- Security in every MLOps/LLMOps stage; separation of dev/test/prod, PoLP, secure API integration.
- Version **models, datasets, prompts, retrieval indexes** together (a change to any is a change).
- Staged rollouts: **canary**, shadow, A/B, blue-green; defined rollback.

### 6.3 Supply chain, procurement, provenance
- Vendor risk: certifications (ISO 27001/42001, SOC 2), assessment reports, model cards, pen-test letters.
- Acquisition: data ownership, licensing (open-weight license terms), legal/regulatory constraints, IP indemnity.
- **Pedigree & provenance:** cryptographic hashes, digital signatures, trusted registries.
- **AIBOM** for hardware, software, data dependencies.

### 6.4 Testing & red teaming
- Define scope, objectives, rules of engagement, success criteria, test scenarios.
- Adversarial testing of GenAI, RAG (poisoned docs, authZ bypass), agents (tool abuse, goal hijack, memory).
- Red-team methodology: recon → hypothesis → attack (manual + automated, e.g., PAIR, garak, PyRIT) → document → retest. Include bias/safety harms, not just security.
- AI-assisted tools to find novel attack paths; validate their findings.

### 6.5 Evaluate & report findings
- Triage by severity, **exploitability, reproducibility** (non-determinism → run N times, report success rate), business impact.
- **Vulnerability vs model limitation:** hallucination alone = limitation; hallucination that triggers an unsafe action = vuln in the system design.
- Map findings to **MITRE ATLAS + OWASP LLM Top 10**.
- Evidence: exact prompts, model version, temperature/settings, timestamps, outputs.
- Communicate differently to technical vs executive audiences (risk, impact, decision needed).

### 6.6 Mitigations
- Targeted: adversarial training, provenance tracking, data validation, input/output filtering, sandboxing, rate limiting, watermarking.
- Prioritize by risk, feasibility, business context.
- Validate with **regression tests** (add every finding to the eval suite).
- Continuous monitoring for residual risk; accept residual risk formally.

### Lab tie-in (VAPT mindset)
Existing pentest methodology (PTES/OWASP WSTG) carries over; add: prompt-level attack libraries, success-rate reporting for probabilistic behavior, and model/dataset artifacts as in-scope assets.

### Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](#community) objective by objective. Written in my own words; numbers in the examples are mine.

- **STRIDE ↔ property:** Spoofing–authenticity, Tampering–integrity, Repudiation–non-repudiation, Information disclosure–confidentiality, DoS–availability, Elevation–authorization. DREAD *rates* threats; it doesn't find them. (6.1.1)
- **PASTA in order:** objectives → scope → decomposition → threats → vulnerabilities → attack modeling → risk and impact. (6.1.1)
- **Insiders:** malicious, negligent (the most common), compromised, and now non-human. (6.1.2)
- **Availability by name:** *sponge examples* maximize compute per request; *LLMjacking* sells access to a victim's hosted models using stolen cloud keys; deliberately tripping guardrails or kill switches is also a DoS. Limit tokens and spend, not just requests. (6.1.5)
- **Untrusted content + sensitive data + a way to send or act** in one context = the dangerous combination. Remove any one. (6.1.4)
- **Rollouts:** canary = real users, small share; shadow = copied traffic, outputs not served; blue-green = instant full switch; A/B = an experiment, not a safety control. (6.2.4)
- **Roll back the whole release set** (model, prompt, index, guardrails, tools). Unrestricted rollback also enables a **downgrade attack**. (6.2.4)
- **New embedding model → re-embed everything.** Vectors from different models can't be compared. (6.2.3)
- **Pin by hash, not name.** A model-hub name can be deleted and re-registered by someone else. (6.3.3)
- **Hash = unchanged. Signature = unchanged and from whom. Neither = safe.** (6.3.3)
- **Before testing a hosted model**, check the provider's testing policy; stub agent tools so a successful attack has no real effect. (6.4.1)
- **How many tries is enough?** An attack that works 5% of the time needs about **59** attempts for a 95% chance of seeing it once. Zero hits in *n* tries only bounds the true rate at roughly **3/n**. Retest fixes with enough runs, plus variants of the original attack. (6.4.2, 6.6.4)
- **Say which layer held or failed** (model, guardrail, policy, tool permission). It decides who fixes it. (6.4.2, 6.5.1)
- **A framework label isn't a severity.** Record the framework *edition* with every mapping. (6.5.3)

</details>

---

<a id="ctd-page-map"></a>
## Page map: CTD Unofficial Study Guide

<details>
<summary><b>All 197 objectives → lesson, 10-question check and answer pages</b></summary>

Got a question wrong in a mock? Find the objective here and go straight to the lesson, its 10-question check and the answers.

Covers the *ISC2 AI Security Certification Unofficial Study Guide* (Certification Tool and Die, December 2026, 1,236 PDF pages). Page numbers are the ones **printed on the page**; for the page box in a PDF reader, **add 34**. Page numbers will shift if the author publishes a new edition. [Open the PDF](study-guides/ctd/ISC2_AI_Security_Certification_Unofficial_Study_Guide.pdf).

### Domain 1: AI Concepts & Security Fundamentals

| Obj. | Topic | Lesson | 10-Q check | Answers |
|---|---|---|---|---|
| 1.1.1 | AI types, evolution, and the broader AI ecosystem | 2 | 5 | 898 |
| 1.1.2 | ML paradigms | 6 | 9 | 898 |
| 1.1.3 | Deep learning and evolutionary computation | 10 | 13 | 899 |
| 1.1.4 | Neural networks | 14 | 17 | 900 |
| 1.1.5 | AI hardware infrastructure | 18 | 21 | 901 |
| 1.2.1 | GenAI, language, and multi-modal models | 23 | 26 | 902 |
| 1.2.2 | Prompt engineering concepts | 27 | 29 | 903 |
| 1.2.3 | Retrieval-Augmented Generation (RAG) | 30 | 33 | 904 |
| 1.2.4 | Model fine-tuning techniques | 35 | 37 | 905 |
| 1.2.5 | Autonomous systems, agents, and Agentic AI | 39 | 42 | 906 |
| 1.2.6 | Natural Language Processing (NLP) building blocks | 43 | 45 | 907 |
| 1.2.7 | Embeddings and context windows | 46 | 49 | 907 |
| 1.2.8 | Token management | 50 | 52 | 908 |
| 1.2.9 | Vector databases | 53 | 56 | 909 |
| 1.3.1 | Model reliability limitations | 58 | 61 | 910 |
| 1.3.2 | Lifecycle degradation | 62 | 65 | 911 |
| 1.3.3 | Model collapse | 66 | 68 | 912 |
| 1.3.4 | Standard evaluation metrics and benchmarks | 69 | 73 | 913 |
| 1.3.5 | Operational modes | 74 | 77 | 914 |
| 1.4.1 | Data types and collection parameters | 79 | 82 | 915 |
| 1.4.2 | Data lifecycle stages | 83 | 86 | 916 |
| 1.4.3 | Data quality standards | 87 | 90 | 916 |
| 1.4.4 | Data provenance | 91 | 94 | 917 |
| 1.4.5 | Privacy preservation techniques | 95 | 99 | 918 |
| 1.5.1 | Zero Trust (ZT) principles in AI | 101 | 104 | 919 |
| 1.5.2 | Adversarial threats | 105 | 109 | 920 |
| 1.5.3 | Model inversion and data poisoning | 110 | 114 | 921 |
| 1.5.4 | Common AI threat frameworks | 115 | 119 | 922 |
| 1.6.1 | Large Language Model (LLM) guardrails | 121 | 124 | 923 |
| 1.6.2 | Responsible AI principles | 125 | 129 | 924 |
| 1.6.3 | Model verification techniques | 130 | 134 | 925 |
| 1.6.4 | Isolation techniques for AI environments | 135 | 139 | 925 |
| 1.7.1 | AI deployments in business workflows and software development | 141 | 144 | 926 |
| 1.7.2 | Industry-specific use cases | 146 | 149 | 927 |
| 1.7.3 | AI for security operations | 151 | 154 | 928 |

### Domain 2: AI Governance, Ethics, Risk & Compliance

| Obj. | Topic | Lesson | 10-Q check | Answers |
|---|---|---|---|---|
| 2.1.1 | Core AI regulations and standards | 157 | 163 | 929 |
| 2.1.2 | Differences between AI governance and traditional Information Technology (IT) governance | 165 | 167 | 930 |
| 2.1.3 | AI policies, standards, and procedures | 168 | 171 | 931 |
| 2.1.4 | Centralized AI use-case inventories | 172 | 174 | 932 |
| 2.1.5 | Organizational roles | 175 | 178 | 933 |
| 2.2.1 | Core Responsible AI principles | 180 | 183 | 933 |
| 2.2.2 | Algorithmic bias mitigation and fairness across protected groups | 184 | 187 | 934 |
| 2.2.3 | AI transparency and explainability | 188 | 191 | 935 |
| 2.2.4 | Systemic impacts, sustainability, and societal tradeoffs of AI deployments | 192 | 195 | 936 |
| 2.3.1 | AI-specific risk quantification and mapping | 197 | 200 | 937 |
| 2.3.2 | Impact assessments | 201 | 204 | 938 |
| 2.3.3 | Use-case risk tiers based on human impact and technical complexity | 206 | 208 | 939 |
| 2.3.4 | Risk treatments for AI components | 209 | 212 | 939 |
| 2.3.5 | Reassessment triggers | 213 | 216 | 940 |
| 2.4.1 | Regulated and sensitive data types | 218 | 221 | 941 |
| 2.4.2 | IP, copyright compliance, and fair use of training data | 222 | 225 | 942 |
| 2.4.3 | Risks of data derivation and regulatory contamination | 226 | 229 | 943 |
| 2.4.4 | Data retention and deletion management | 230 | 233 | 944 |
| 2.4.5 | Consent mechanisms for data collection and public data usage | 234 | 237 | 944 |
| 2.5.1 | Third-party AI due diligence and provider security controls | 239 | 242 | 945 |
| 2.5.2 | Procurement controls, security Service-Level Agreements (SLA), and incident notification rights | 243 | 246 | 946 |
| 2.5.3 | AI component dependency tracking | 247 | 250 | 947 |
| 2.5.4 | Shared responsibility models | 251 | 254 | 948 |
| 2.5.5 | Data center security considerations | 255 | 258 | 949 |
| 2.6.1 | Human-in-the-Loop (HITL) and Human-on-the-Loop (HOTL) oversight | 260 | 263 | 950 |
| 2.6.2 | Intervention, override, and sign-off authorities | 264 | 267 | 951 |
| 2.6.3 | Shadow AI detection and management | 268 | 271 | 951 |
| 2.6.4 | Governance artifacts | 272 | 275 | 952 |
| 2.6.5 | AI interaction labeling | 276 | 279 | 953 |
| 2.6.6 | Internal and external audits for compliance, bias, drift, and business outcomes | 280 | 283 | 954 |
| 2.7.1 | Skills assessments and gap analyses for AI operator competence | 285 | 288 | 955 |
| 2.7.2 | Role-based AI security and ethics training programs | 289 | 292 | 956 |
| 2.7.3 | Metrics for training program effectiveness and risk-aware culture | 293 | 296 | 957 |

### Domain 3: AI Data Management, Privacy & Model Security

| Obj. | Topic | Lesson | 10-Q check | Answers |
|---|---|---|---|---|
| 3.1.1 | Data ownership roles | 299 | 301 | 957 |
| 3.1.2 | Data sovereignty and cross-border residency requirements | 302 | 305 | 958 |
| 3.1.3 | Data classification, tagging, and sensitive data impact assessments | 306 | 309 | 959 |
| 3.1.4 | Data provenance, lineage, and sourcing | 310 | 312 | 960 |
| 3.1.5 | Chain-of-custody controls | 313 | 316 | 961 |
| 3.1.6 | AI data lifecycle | 317 | 320 | 962 |
| 3.2.1 | Privacy by Design principles | 322 | 325 | 963 |
| 3.2.2 | Data protection techniques | 326 | 329 | 964 |
| 3.2.3 | Global privacy regulations | 330 | 333 | 965 |
| 3.2.4 | AI-specific privacy challenges | 334 | 337 | 966 |
| 3.3.1 | Training data integrity | 339 | 341 | 966 |
| 3.3.2 | Mitigation of data poisoning, backdoors, and extraction threats | 342 | 345 | 967 |
| 3.3.3 | Protection against unauthorized label modification and malicious datasets | 346 | 349 | 968 |
| 3.3.4 | Dataset tampering and versioning | 350 | 353 | 969 |
| 3.3.5 | Recursive training data security and synthetic data trustworthiness | 354 | 357 | 970 |
| 3.4.1 | Data Security Posture Management (DSPM) | 359 | 362 | 971 |
| 3.4.2 | Data Loss Prevention (DLP) and semantic filtering on AI inputs/outputs | 363 | 366 | 972 |
| 3.4.3 | Encryption for data states | 367 | 370 | 973 |
| 3.4.4 | Key management lifecycle | 371 | 374 | 974 |
| 3.4.5 | Purpose-based and restricted data access controls | 376 | 379 | 975 |
| 3.4.6 | Media sanitization on high-density AI storage | 380 | 384 | 976 |
| 3.5.1 | Model governance | 386 | 389 | 977 |
| 3.5.2 | Model documentation and approved model registries | 390 | 393 | 978 |
| 3.5.3 | Model deployment pipeline security | 394 | 397 | 979 |
| 3.5.4 | Input/output sanitization, updates, and rollback procedures | 398 | 401 | 979 |
| 3.5.5 | Security lifecycle monitoring | 402 | 405 | 980 |
| 3.5.6 | Privacy-preserving audit trails for AI data events | 406 | 409 | 981 |
| 3.6.1 | Model confidentiality | 411 | 414 | 982 |
| 3.6.2 | Model extraction prevention | 415 | 418 | 983 |
| 3.6.3 | Model watermarking and fingerprinting | 419 | 422 | 984 |
| 3.6.4 | Model integrity | 423 | 426 | 985 |
| 3.6.5 | Model availability controls | 427 | 430 | 986 |
| 3.7.1 | Supply chain risk assessments for third-party, open, and public datasets | 432 | 435 | 987 |
| 3.7.2 | Provenance and authenticity verification for third-party vendors | 436 | 438 | 988 |
| 3.7.3 | Risks associated with foundation and pre-trained models | 439 | 442 | 989 |

### Domain 4: Secure AI Architecture, Engineering & IAM

| Obj. | Topic | Lesson | 10-Q check | Answers |
|---|---|---|---|---|
| 4.1.1 | AI-specific security strategies | 445 | 448 | 989 |
| 4.1.2 | AI threat modeling across architectural components | 449 | 453 | 990 |
| 4.1.3 | Architectural trade-offs | 454 | 457 | 991 |
| 4.1.4 | Build vs. buy evaluations | 458 | 461 | 992 |
| 4.1.5 | Secure integration for tools, Application Programming Interfaces (API), and plugins | 462 | 465 | 993 |
| 4.2.1 | Hardening of cloud, on-premises, and hybrid AI deployments | 467 | 470 | 994 |
| 4.2.2 | Isolation and sandboxing for AI training and inference workloads | 471 | 475 | 995 |
| 4.2.3 | Availability controls against resource exhaustion | 476 | 479 | 996 |
| 4.2.4 | Isolated accelerator capacity | 480 | 483 | 997 |
| 4.2.5 | Physical and environmental security | 484 | 487 | 998 |
| 4.3.1 | Secure CI/CD and model deployment pipelines | 489 | 493 | 999 |
| 4.3.2 | Integrity and confidentiality controls for data ingestion and transformation | 494 | 497 | 999 |
| 4.3.3 | Lineage tracking for fine-tuning | 499 | 501 | 1000 |
| 4.3.4 | Validation checkpoints and pipeline gating patterns | 503 | 505 | 1001 |
| 4.3.5 | Data unlearning capabilities for trained artifacts | 506 | 509 | 1002 |
| 4.4.1 | AI input/output handling | 511 | 515 | 1003 |
| 4.4.2 | Architectural guardrails for autonomous AI behavior | 516 | 519 | 1004 |
| 4.4.3 | Functional, performance, and load testing | 520 | 523 | 1005 |
| 4.4.4 | Stress testing and exception handling validation | 524 | 527 | 1006 |
| 4.5.1 | Classification of human vs. non-human identities | 529 | 532 | 1007 |
| 4.5.2 | Identity architectures for non-repudiation and verified accountability | 533 | 536 | 1008 |
| 4.5.3 | Machine-to-Machine (M2M) authentication protocols and API tokens | 537 | 541 | 1009 |
| 4.5.4 | Federated identities, Multi-Factor Authentication (MFA), and Single Sign-On (SSO) | 543 | 545 | 1009 |
| 4.5.5 | Secrets and key management for AI platforms | 546 | 550 | 1010 |
| 4.6.1 | Principle of Least Privilege (PoLP) and Separation of Duties (SoD) across AI models and agentic workflows | 552 | 555 | 1011 |
| 4.6.2 | Authorization methodologies and Just-in-Time (JIT) access | 556 | 560 | 1012 |
| 4.6.3 | Execution boundaries and API scope limitations | 561 | 564 | 1013 |
| 4.6.4 | Prevention of excessive agency, over-delegation, and lateral movement by autonomous Agents | 565 | 569 | 1014 |
| 4.7.1 | AI identity inventories | 571 | 574 | 1015 |
| 4.7.2 | Provisioning and deprovisioning transitions | 575 | 578 | 1016 |
| 4.7.3 | Periodic access reviews and Identity Security Posture Management (ISPM) | 579 | 582 | 1017 |
| 4.7.4 | Audit of AI resource utilization | 584 | 587 | 1018 |

### Domain 5: Secure AI Operations & Incident Response

| Obj. | Topic | Lesson | 10-Q check | Answers |
|---|---|---|---|---|
| 5.1.1 | Core security principles in AI operations | 590 | 592 | 1019 |
| 5.1.2 | AI operational roles and responsibilities | 593 | 596 | 1020 |
| 5.1.3 | Release requirements | 597 | 600 | 1020 |
| 5.1.4 | Operational playbooks, runbooks, and tabletop simulations | 601 | 604 | 1021 |
| 5.1.5 | Configuration Management (CM), automated model updates, and configuration drift tracking | 605 | 608 | 1022 |
| 5.2.1 | AI telemetry data | 610 | 613 | 1023 |
| 5.2.2 | AI event correlation across Security Information and Event Management (SIEM), Security Orchestration, Automation and Response (SOAR), and threat intelligence pipelines | 615 | 619 | 1024 |
| 5.2.3 | Log integrity and evidence documentation | 620 | 623 | 1025 |
| 5.2.4 | Privacy-preserving telemetry masking | 625 | 628 | 1026 |
| 5.2.5 | Real-time monitoring of AI behavior, performance drift, and agent actions | 629 | 633 | 1027 |
| 5.3.1 | Runtime threat detection | 635 | 638 | 1028 |
| 5.3.2 | AI access and agency misuse | 639 | 642 | 1029 |
| 5.3.3 | Secret exposure and tool execution anomalies | 644 | 647 | 1030 |
| 5.3.4 | AI asset and lifecycle integrity | 648 | 652 | 1030 |
| 5.3.5 | AI-driven security operations | 653 | 656 | 1031 |
| 5.4.1 | Model vulnerability and exposure registers | 658 | 661 | 1032 |
| 5.4.2 | Context and consequence prioritization | 662 | 665 | 1033 |
| 5.4.3 | Patch management for AI pipelines, dependencies, and open-source components | 666 | 669 | 1034 |
| 5.4.4 | Compensating controls and strict usage restrictions for legacy models | 670 | 673 | 1035 |
| 5.4.5 | Continuous AI security reviews and posture assurance metrics | 675 | 678 | 1036 |
| 5.5.1 | AI-specific triage taxonomy | 680 | 683 | 1037 |
| 5.5.2 | Multi-disciplinary escalation paths | 685 | 688 | 1038 |
| 5.5.3 | AI-specific containment actions | 689 | 693 | 1039 |
| 5.5.4 | Pipeline suspension and agent termination | 694 | 697 | 1040 |
| 5.5.5 | Preservation of investigative artifacts | 699 | 702 | 1041 |
| 5.6.1 | Attack kill chain reconstruction | 705 | 708 | 1042 |
| 5.6.2 | Root Cause Analysis (RCA), forensics, and timeline tracking | 710 | 713 | 1042 |
| 5.6.3 | Threat actor attribution | 714 | 717 | 1043 |
| 5.6.4 | Threat eradication | 719 | 722 | 1044 |
| 5.6.5 | Safety regression testing prior to production reintroduction | 723 | 726 | 1045 |
| 5.7.1 | Recovery strategies | 728 | 731 | 1046 |
| 5.7.2 | AI circuit breakers and kill switches | 733 | 736 | 1047 |
| 5.7.3 | Business Continuity and Disaster Recovery (BC/DR) plans and critical AI dependency Mapping | 737 | 741 | 1048 |
| 5.7.4 | Post-incident reviews, lessons learned, and Tactics, Techniques, and Procedures (TTP) register updates | 742 | 745 | 1049 |
| 5.7.5 | Secure decommissioning, disposal, and remediation | 747 | 750 | 1050 |

### Domain 6: AI Threats, Testing & Lifecycle Management

| Obj. | Topic | Lesson | 10-Q check | Answers |
|---|---|---|---|---|
| 6.1.1 | Threat modeling methodologies for AI/ML pipelines | 753 | 757 | 1051 |
| 6.1.2 | AI threat actors, objectives, and insider threats | 759 | 762 | 1052 |
| 6.1.3 | Adversarial ML attacks | 763 | 768 | 1053 |
| 6.1.4 | Threats specific to GenAI, RAG, agentic workflows, and multimodal systems | 769 | 774 | 1054 |
| 6.1.5 | Availability attacks | 775 | 779 | 1054 |
| 6.2.1 | Security integration across the AI/ML pipeline and CI/CD environments | 781 | 784 | 1055 |
| 6.2.2 | Environmental control adaptations | 786 | 790 | 1056 |
| 6.2.3 | AI-specific change management | 791 | 795 | 1057 |
| 6.2.4 | Staged rollouts and rollback procedures | 796 | 800 | 1058 |
| 6.3.1 | Third-party vendor risks, certifications, and assessment reports | 802 | 806 | 1059 |
| 6.3.2 | AI acquisition practices, data ownership, licensing, and legal/regulatory considerations | 807 | 811 | 1060 |
| 6.3.3 | Pedigree and provenance verification | 812 | 816 | 1061 |
| 6.3.4 | AI Bill of Materials (AI-BOM) for hardware, software, and data dependencies | 817 | 821 | 1062 |
| 6.4.1 | Scope, objectives, and test scenarios for AI security assessments | 823 | 827 | 1063 |
| 6.4.2 | Adversarial testing targeting GenAI, RAG, and Agentic AI architectures | 828 | 831 | 1063 |
| 6.4.3 | AI red teaming methodologies | 833 | 837 | 1064 |
| 6.4.4 | AI-assisted security tools for evaluating AI controls and novel attack paths | 838 | 842 | 1065 |
| 6.5.1 | Triage of assessment findings | 844 | 847 | 1066 |
| 6.5.2 | Differentiation between security vulnerabilities and model limitations | 849 | 852 | 1067 |
| 6.5.3 | Correlation of findings against industry frameworks | 854 | 857 | 1068 |
| 6.5.4 | Documentation of evidence and reproducibility steps | 858 | 861 | 1069 |
| 6.5.5 | Risk communication strategies for stakeholders | 863 | 866 | 1070 |
| 6.6.1 | Targeted mitigations | 869 | 873 | 1071 |
| 6.6.2 | Filtering, sandboxing, rate limiting, and watermarking | 874 | 878 | 1071 |
| 6.6.3 | Mitigation prioritization based on risk feasibility and business context | 879 | 883 | 1072 |
| 6.6.4 | Mitigation validation via regression testing | 884 | 888 | 1073 |
| 6.6.5 | Continuous monitoring for residual risks | 889 | 892 | 1074 |

</details>

<a id="credits"></a>
## Community credits

This hub links to free work that other people built and shared. Full credit to them; please star their repos and thank them.

| Contributor | Contribution |
|---|---|
| [Chatchawarn Jirupathum](https://www.linkedin.com/in/chatchawarnjirupathum/) | AI Security Pilot Exam Study Guide v2.0 (343 pp) · [PDF](https://lnkd.in/gB3ED78c) |
| David Moalem (CRISC, CISM, CISSP, CISA) | "11th Hour" Cram Sheet: 21 pages, one quick answer for all 197 objectives · [LinkedIn post](https://lnkd.in/p/enMhFxdG) |
| Sebastian Maute ([sebastianmaute](https://github.com/sebastianmaute/isc2aisecurityexam)) | Browser trainer, flashcards, mock exams and audio course · [LinkedIn post](https://lnkd.in/p/gcSYwJAq) |
| John Shi ([port502](https://github.com/port502/isc2-AI-Cert-Book)) | Unofficial Study Guide with two full practice exams (CC BY-SA 4.0) |
| [QuantumBitX](https://github.com/QuantumBitX/ai-security-pilot-prep) | 184 narrated videos, two 160-question mock exams |
| A&M Strategies ([galloway03](https://github.com/galloway03/ai-security-trainer)) | Trainer with 500 questions and weighted timed exams |
| [maxbiddle-cobra](https://github.com/maxbiddle-cobra/ISC2-AI) | Mobile-friendly study app |
| [sadanandann](https://github.com/sadanandann/ISC2-AI-Security) | Adaptive 32-day study site |
| [darrylmacleod](https://github.com/darrylmacleod/ai-security-fundamentals) | Offline all-in-one app: ISC2 AI Security + ISACA/IAPP AI certs, full MITRE ATLAS |
| [Dr. Mel Fenner](https://drmelfenner.com/ai-security-study-guide/) | Free-first study guide and per-domain notes |
| [Movaci](https://aisec.movaci.study/) | Free study app, 447 explained questions, pilot-format exam |
| [Hub City Learning](https://www.youtube.com/@HubCityLearning) · Cert Espresso | Free YouTube courses covering the full outline |
| Pushpak Sharma ([CISSP Coffee Shot](https://www.youtube.com/@CISSP-COFFEE-SHOT)) | Free YouTube course, one video per domain |
| Certification Tool and Die ([u/mikedn02908](https://www.linkedin.com/in/mikedn02908/)) | Unofficial Study Guide, Concise Guide and Quizlet file for AI Security, the ISSAP guide, Examulator, Exam Advantage and the practice-question Discord · [site](https://www.certificationtoolanddie.com/) |
| Salai MaragathaMani | Shared first-hand pilot timing advice on LinkedIn (no exam content) |
| Red Team Leaders | CLLMSP handbook (not redistributable; not included here) |

Missing someone? Open an issue and I'll add you.

---

## License

My original notes and summaries: [CC BY 4.0](LICENSE). Third-party resources are **linked, not copied**, except the study guide PDF in [`study-guides/ctd/`](study-guides/ctd/), which is © Certification Tool and Die, hosted with permission and **not** covered by CC BY 4.0. Everything stays under its owner's license. ISC2® and CISSP® are registered marks of ISC2, Inc.

*Nulla tenaci invia est via.*
