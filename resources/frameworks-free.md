# Free Primary Sources, Mapped to the Outline

Read the originals at least once. The exam uses their vocabulary, and the community guides paraphrase it.

## Must-read (named explicitly in the outline)

| Source | Outline objectives | Link | What to know cold |
|---|---|---|---|
| **OWASP Top 10 for LLM Applications 2026** | 1.5, 6.5 | [genai.owasp.org/llm-top-10](https://genai.owasp.org/llm-top-10/) | All 10 IDs + names + primary controls. **2026 order differs from 2025/2023** → [cheat sheet](../cheat-sheets/owasp-llm-top10-versions.md) |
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

## Strongly recommended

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

## Foundational research (for "why" understanding)

- Vaswani et al., *Attention Is All You Need* (2017) — transformers
- Greshake et al., *Not What You've Signed Up For* (2023) — indirect prompt injection
- Carlini et al., *Extracting Training Data from LLMs* (USENIX 2021)
- Zou et al., *Universal and Transferable Adversarial Attacks on Aligned LMs* (2023) — adversarial suffixes
- Anil et al., *Many-shot Jailbreaking* (Anthropic, 2024)
- Shumailov et al., *AI models collapse when trained on recursively generated data* (Nature, 2024) — model collapse (1.3, 3.3)
- Hu et al., *LoRA* (2021) — fine-tuning (1.2)
