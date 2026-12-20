# Courses, Hands-On Labs & Tools

Not required for the exam, but hands-on time makes Domains 4–6 scenarios much easier to reason about. Verify current availability/pricing before enrolling.

## Free courses

| Course | Provider | Covers |
|---|---|---|
| Red Teaming LLM Applications | DeepLearning.AI (short course) | Jailbreaks, prompt injection testing, Giskard scanning — 6.4 |
| [Hub City Learning](https://www.youtube.com/@HubCityLearning) — ISC2 AI Security playlist | YouTube | Whole outline, item by item |
| Microsoft AI Red Team resources & PyRIT docs | Microsoft (learn.microsoft.com / GitHub) | Red-team methodology, automation — 6.4 |
| Google SAIF & AI security learning | Google | Secure-by-design AI — 4.1 |
| NIST AI RMF Playbook walk-through | NIST AIRC | Governance actions per subcategory — 2.1/2.3 |

## Paid / CPE

| Course | Notes |
|---|---|
| ISC2 AI Security Academy (Foundations → Practitioner → Leader) | Background + CPEs, not pilot prep |
| ISACA AAISM / AAIA materials | Overlaps Domain 2 governance heavily |
| IAPP AIGP (AI Governance Professional) body of knowledge | EU AI Act, risk, impact assessments — Domain 2 |
| SANS SEC545 / SEC495 (GenAI & LLM security) | Deep technical; expensive |
| CLLMSP (Red Team Leaders) | Handbook covers MCP/agents well |
| [Durga Analytics — CISSP Prep 2027](https://durgaanalytics.podia.com/cissp-prep-2027) | $299, self-paced. CISSP prep, not AI Security pilot prep: built for the 2027 CISSP outline (exams from 15 Apr 2027). 80 chapters, each with PDF, audio and video; 5 full mock exams; includes AI ethics and AI threats topics |

## Hands-on labs & CTFs

| Lab | What you practice |
|---|---|
| Lakera **Gandalf** | Prompt-injection levels; feel why guardrails fail |
| **HackAPrompt** dataset/competition | Injection technique taxonomy |
| **PortSwigger Web Security Academy — LLM attacks** labs | Indirect injection, excessive agency, insecure output handling → XSS |
| OWASP **FinBot** / Damn Vulnerable LLM Agent (community) | Agent/tool abuse |
| Prompt Airlines / similar CTFs | Multi-step injection |

## Open-source tools (know what each does)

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
