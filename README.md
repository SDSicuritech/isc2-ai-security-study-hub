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
9. Cheat sheets: [OWASP version trap](#owasp-llm-top10-versions) · [Frameworks quick reference](#frameworks-quick-ref) · [Exam technique](#exam-technique)
10. Domain notes: [D1](#domain-1) · [D2](#domain-2) · [D3](#domain-3) · [D4](#domain-4) · [D5](#domain-5) · [D6](#domain-6)
11. [Community credits](#credits)

---

<a id="exam-at-a-glance"></a>
## Exam at a glance

| Item | Detail |
|---|---|
| Items | 160 multiple choice, **linear** (no skipping back) |
| Time | 3 hours max, *including* breaks and info screens (~67 s per item) |
| Delivery | In person, ISC2-authorized **Pearson Professional Centers** only, English only |
| Pilot window | Mid-Dec 2026 → Jan 2027 (selected-candidate emails cite Dec 14 – Jan 17, 2027) |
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
5. One full **unofficial study guide** + one **trainer with mock exams** (see [Community](#community)).

<a id="official-isc2"></a>
## Official ISC2 Resources

### Core documents

| Resource | Link | Why |
|---|---|---|
| AI Security Pilot Exam Outline (effective 26 Oct 2026) | [PDF](https://edge.sitecorecloud.io/internationf173-xmc4e73-prodbc0f-9660/media/Project/ISC2/Main/Media/certifications/Certs/ai/EXAMS_AI_Security_Pilot_Exam_Outline.pdf) | The blueprint: 6 domains, 41 sub-objectives |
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
| [sebastianmaute/isc2aisecurityexam](https://github.com/sebastianmaute/isc2aisecurityexam) | Browser trainer: ~1,600 flashcards in 14 decks (domains, OWASP LLM + Agentic, ATLAS, NIST, CSA, EU AI Act, 42001), ~1,450 quiz items, 160-q timed mock, weak-spot mode, mindmap PDFs, **audio course** (7 core + 10 bonus episodes) | [trainer](https://sebastianmaute.github.io/isc2aisecurityexam/trainer/) | EUPL-1.2 (CSA-derived parts non-commercial) |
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
| **CLLMSP Official Study Guide & Reference Handbook** — Red Team Leaders (v1.0, 2026) | 26 pp, 9 modules: LLM fundamentals, OWASP LLM, jailbreak taxonomy, governance, privacy/PETs, **MCP security**, agents & vibe coding, AppSec for AI, IAM/vector DB/IR | Course handout (not redistributable) | Good compact read for Domains 4–6. ⚠️ Uses the **2023 (v1.1) OWASP numbering** (e.g., LLM02 = Insecure Output Handling) — *not* the 2026 list. See [cheat-sheets/owasp-llm-top10-versions.md](#owasp-llm-top10-versions) |

### Video & audio

| Resource | Format | Link |
|---|---|---|
| **Hub City Learning — "ISC2 AI Security Certification"** | YouTube playlist, 44 videos, one per outline item, beginner-friendly | [channel](https://www.youtube.com/@HubCityLearning) · [playlist](https://www.youtube.com/playlist?list=PLXdTYT1tTuMc) |
| Sebastian Maute's audio course | ~17 episodes, 6–11 min each (good for the commute) | [podcast/](https://github.com/sebastianmaute/isc2aisecurityexam/tree/main/podcast) · [his LinkedIn post](https://lnkd.in/p/gcSYwJAq) |
| QuantumBitX narrated modules | 184 short videos | [course](https://quantumbitx.github.io/ai-security-pilot-prep) |

### Articles worth a skim

- ISC2 — [What will the AI Security certification cover?](https://www.isc2.org/insights/2026/10/what-will-the-isc2-ai-security-certification-cover)
- DEV Community — [Pilot exam outline, domains and who can take it](https://dev.to/ondrejka/isc2-ai-security-certification-pilot-exam-outline-domains-and-who-can-take-it-3k67)
- Infosecurity Magazine — [First ISC2 AI Security certification expected early 2027](https://infosecurity-magazine.com/news/first-isc2-ai-security)

### Suggested combo

- **Read:** one full guide (Jirupathum v2.0 *or* port502) + CLLMSP for MCP/agents.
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

### Avoid

- `rubybarret656-alt/isc2-ai-security-certification-practice-questions` and similar SEO-style repos titled "exam questions" — thin content, and anything claiming real items would breach the ISC2 NDA.
- Quizlet/Etsy "ISC2" decks — currently CC/CISSP, not this exam.

<a id="frameworks-free"></a>
## Free Primary Sources, Mapped to the Outline

Read the originals at least once. The exam uses their vocabulary, and the community guides paraphrase it.

### Must-read (named explicitly in the outline)

| Source | Outline objectives | Link | What to know cold |
|---|---|---|---|
| **OWASP Top 10 for LLM Applications 2026** | 1.5, 6.5 | [genai.owasp.org/llm-top-10](https://genai.owasp.org/llm-top-10/) | All 10 IDs + names + primary controls. **2026 order differs from 2025/2023** → [cheat sheet](#owasp-llm-top10-versions) |
| **OWASP Top 10 for Agentic Applications (Dec 2025)** + Agentic AI Threats & Mitigations | 1.2, 4.6, 6.1 | [genai.owasp.org](https://genai.owasp.org/) | Goal hijack, tool misuse, identity/privilege abuse, memory/context poisoning, cascading failures, rogue agents |
| **MITRE ATLAS** | 1.5, 6.1, 6.5 | [atlas.mitre.org](https://atlas.mitre.org/) | Tactic list (ATT&CK-style + ML-specific: ML Model Access, ML Attack Staging), key techniques, case studies |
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

**Window:** appointments Dec 14, 2026 → Jan 17, 2027 (first-come, first-served — book early; seats near holidays go fast).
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

### Week 3 — Dec 29–Jan 4: Domains 4 & 6 (35%)
- [ ] D4: NHI identity, delegation (on-behalf-of), RBAC/ABAC/PBAC/JIT, excessive agency, MCP/A2A security, sandboxing, MLOps gates
- [ ] D6: STRIDE vs PASTA vs MAESTRO; MITRE ATLAS tactics + 5 case studies; red-team methodology; vuln vs limitation
- [ ] CLLMSP handbook Modules 6–7 (MCP, agents) — remember its OWASP numbering is 2023
- [ ] Hands-on: Gandalf + PortSwigger LLM labs (2–3 h)
- [ ] **Mock #2** (timed, 160 q)

### Week 4 — Jan 5–11: Domain 5 (19%) + weak spots
- [ ] AI IR end to end: walk one **prompt-injection data leak** and one **poisoning** incident through every phase (preserve → contain → eradicate → recover → lessons)
- [ ] Telemetry/SIEM, kill switches, circuit breakers, vector-store recovery, decommissioning
- [ ] Re-study every Red/Yellow objective
- [ ] **Mock #3** → target ≥ 80% on unseen items

### Final 3 days
- [ ] Day −3: Appendix A tables / [frameworks-quick-ref](#frameworks-quick-ref), glossary
- [ ] Day −2: Weak-spot mode only, light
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
**Dates:** in force Aug 2024 → prohibitions Feb 2025 → GPAI Aug 2025 → high-risk phased (check current status; the EU "Digital Omnibus" proposed delays).

### MITRE ATLAS
ATT&CK-style matrix for AI. Tactics include Reconnaissance, Resource Development, Initial Access, **AI/ML Model Access**, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Collection, **AI/ML Attack Staging**, Exfiltration, Impact. Use OWASP for *what's wrong in the app*, ATLAS for *how adversaries operate* — exam likes mapping a finding to **both**.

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

### Exam day
- Pearson **Professional** Center (not an authorized test center). Check ID requirements at isc2.org/exams before you go.
- No accommodations in the pilot. English only.
- Pace check: item 40 ≈ 45 min, item 80 ≈ 90 min, item 120 ≈ 135 min.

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

</details>

---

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
| Red Team Leaders | CLLMSP handbook (not redistributable; not included here) |

Missing someone? Open an issue and I'll add you.

---

## License

My original notes and summaries: [CC BY 4.0](LICENSE). Third-party resources are **linked, not copied**; each stays under its owner's license. ISC2® and CISSP® are registered marks of ISC2, Inc.

*Nulla tenaci invia est via.*
