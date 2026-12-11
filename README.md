# ISC2 AI Security Pilot Exam — Study Hub

One place for every resource, course, framework and summary note I'm using to prepare for the **ISC2 AI Security Certification pilot exam** (outline effective 26 October 2026).

> **Unofficial.** Not affiliated with, endorsed by, or reviewed by ISC2. Contains **no exam content** — everything here was compiled before sitting the exam from the public outline and public sources. The official outline is the authority; always verify against it.

---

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

### Domain weights

| # | Domain | Weight | ≈ Items | Notes |
|---|---|---|---|---|
| 1 | AI Concepts & Security Fundamentals | 10% | 16 | [notes/domain-1.md](notes/domain-1.md) |
| 2 | AI Governance, Ethics, Risk & Compliance | 17% | 27 | [notes/domain-2.md](notes/domain-2.md) |
| 3 | AI Data Management, Privacy & Model Security | **19%** | 30 | [notes/domain-3.md](notes/domain-3.md) |
| 4 | Secure AI Architecture, Engineering & IAM | 18% | 29 | [notes/domain-4.md](notes/domain-4.md) |
| 5 | Secure AI Operations & Incident Response | **19%** | 30 | [notes/domain-5.md](notes/domain-5.md) |
| 6 | AI Threats, Testing & Lifecycle Management | 17% | 27 | [notes/domain-6.md](notes/domain-6.md) |

Domains 3 + 5 = 38% of the exam.

---

## Repo map

```
README.md                      ← you are here
STUDY-PLAN.md                  ← day-by-day plan to the exam date
resources/
  official-isc2.md             ← outline, the 20 suggested reference books, ISC2 AI Security Academy
  community.md                 ← GitHub trainers, unofficial books, YouTube, audio, practice banks
  frameworks-free.md           ← free primary sources (NIST, OWASP, MITRE, EU, ISO, CSA) mapped to objectives
  courses-labs-tools.md        ← free/paid courses, hands-on labs, red-team tooling
  more-resources.md            ← 2nd sweep: Movaci app, Fenner notes, Cert Espresso, MS red-team labs, MCP, awesome lists
notes/
  domain-1.md … domain-6.md    ← my summary notes, objective by objective
cheat-sheets/
  owasp-llm-top10-versions.md  ← 2023 vs 2025 vs 2026 numbering (a real trap)
  frameworks-quick-ref.md      ← NIST AI RMF, EU AI Act tiers, ATLAS, STRIDE/PASTA/MAESTRO, etc.
  exam-technique.md            ← how ISC2 scenario questions "think"
```

## Top 5 to start with

1. **The official outline** — every objective is fair game ([PDF](https://edge.sitecorecloud.io/internationf173-xmc4e73-prodbc0f-9660/media/Project/ISC2/Main/Media/certifications/Certs/ai/EXAMS_AI_Security_Pilot_Exam_Outline.pdf)).
2. **OWASP Top 10 for LLM Applications 2026** + **OWASP Top 10 for Agentic Applications** — read in full ([genai.owasp.org](https://genai.owasp.org/)).
3. **NIST AI RMF 1.0 + AI 600-1 (GenAI Profile) + AI 100-2 (Adversarial ML taxonomy)**.
4. **MITRE ATLAS** — tactics, techniques, case studies ([atlas.mitre.org](https://atlas.mitre.org/)).
5. One full **unofficial study guide** + one **trainer with mock exams** (see [resources/community.md](resources/community.md)).

## License

My original notes and summaries: [CC BY 4.0](LICENSE). Third-party resources are **linked, not copied** — each stays under its owner's license. ISC2® and CISSP® are registered marks of ISC2, Inc.

*Nulla tenaci invia est via.*
