# Frameworks Quick Reference

## NIST AI RMF 1.0
**Functions:** GOVERN (cross-cutting: policy, roles, culture) → MAP (context, use, risks) → MEASURE (test, quantify, track) → MANAGE (prioritize, treat, respond, monitor).
**7 trustworthy characteristics:** Valid & Reliable (foundation) · Safe · Secure & Resilient · Accountable & Transparent (spans all) · Explainable & Interpretable · Privacy-Enhanced · Fair with Harmful Bias Managed.
**Profiles:** AI 600-1 = GenAI profile (12 risks, e.g., confabulation, information integrity, IP, value chain/component integration).

## ISO/IEC family
| Standard | Role |
|---|---|
| 42001 | AI **management system** — certifiable (like 27001 for AI) |
| 23894 | AI **risk management** guidance (extends ISO 31000) |
| 42005 | AI system **impact assessment** guidance |
| 27090 | AI-specific **security threats** guidance (Oct 2026) |
| 22989 / 23053 | AI concepts & terminology / ML framework |

## EU AI Act (Reg. 2024/1689)
| Tier | Examples | Obligation |
|---|---|---|
| Unacceptable (Art. 5) | Social scoring, manipulative/exploitative AI, untargeted facial scraping, emotion recognition at work/school, most real-time remote biometric ID by police | **Banned** |
| High-risk (Annex I/III) | Hiring, credit scoring, education access, critical infrastructure, law enforcement, medical devices | Risk mgmt, data governance, tech docs, logging, human oversight, accuracy/robustness, conformity assessment, registration |
| Limited / transparency (Art. 50) | Chatbots, deepfakes, synthetic content | Disclose AI interaction; label synthetic content |
| Minimal | Spam filters, games | None (voluntary codes) |
**GPAI models:** documentation, copyright policy, training-data summary; systemic-risk GPAI adds evals, incident reporting, cybersecurity.
**Same tech, different tier:** tier depends on the *use*, not the model.
**Dates:** in force Aug 2024 → prohibitions Feb 2025 → GPAI Aug 2025 → high-risk phased (check current status; the EU "Digital Omnibus" proposed delays).

## MITRE ATLAS
ATT&CK-style matrix for AI. Tactics include Reconnaissance, Resource Development, Initial Access, **AI/ML Model Access**, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Collection, **AI/ML Attack Staging**, Exfiltration, Impact. Use OWASP for *what's wrong in the app*, ATLAS for *how adversaries operate* — exam likes mapping a finding to **both**.

## Threat modeling (6.1)
| Method | Shape | Pick when |
|---|---|---|
| **STRIDE** | Per-element threat categories (Spoofing, Tampering, Repudiation, Info disclosure, DoS, EoP) | Component/data-flow-diagram level, quick and familiar |
| **PASTA** | 7-stage, risk- & business-impact-centric, attacker simulation | Business-aligned, risk-quantified analysis |
| **MAESTRO** (CSA, 2025) | 7 layers: 1 Foundation models · 2 Data ops · 3 Agent frameworks · 4 Deployment/infra · 5 Evaluation/observability · 6 Security & compliance (cross-cutting) · 7 Agent ecosystem | **Agentic / multi-agent** systems; threats between layers and agents |

## Privacy techniques (1.4, 3.2)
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

## Drift vocabulary (1.3)
- **Data drift:** input distribution changes. **Concept drift:** input→output relationship changes. **Behavioral drift:** model outputs change (e.g., after vendor update). **Model collapse:** degradation from training on model-generated data.

## Oversight (2.6)
- **HITL:** human approves *before* action. **HOTL:** human monitors and can intervene. **Human-out-of-the-loop:** fully automated.

## Adversarial ML attacks (1.5, 6.1)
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
