# Domain 2 — AI Governance, Ethics, Risk & Compliance (17%, ~27 items)

## 2.1 Governance, frameworks, policies
- **Core set:** EU AI Act (law, risk tiers), NIST AI RMF (voluntary, GOVERN/MAP/MEASURE/MANAGE), ISO/IEC 42001 (certifiable AIMS), GDPR (personal data, Art. 22).
- **AI vs IT governance:** AI adds probabilistic behavior, drift, data dependency, ethics/bias, explainability, autonomous action, evolving vendor models → needs continuous reassessment, not one-time approval.
- **Policy hierarchy:** policy (intent, mandatory) → standards (specific mandatory requirements) → procedures (steps) → guidelines (recommended).
- **AI use-case inventory:** single register of every AI system/use case, owner, data, risk tier, vendor — prerequisite for everything else (and for shadow-AI control).
- **Roles:** Chief AI Officer, AI governance board/committee, AI Ethics Officer, AI Champions in business units, model owners, data stewards.

## 2.2 Responsible AI & ethics
- Principles: fairness, reliability & safety, privacy & security, inclusiveness, transparency, accountability.
- **Bias sources:** historical, sampling/representation, measurement, labeling, aggregation, deployment. Mitigate pre-processing (rebalance), in-processing (constraints), post-processing (threshold adjust). Fairness metrics (demographic parity, equalized odds) can conflict.
- **Explainability:** global vs local; model cards; right to explanation.
- **Societal:** energy/water use, labor impact, misinformation, concentration of power.
- **ISC2 Code of Ethics canons (in order):** protect society & infrastructure → act honorably, honestly, justly, responsibly, legally → provide diligent, competent service to principals → advance and protect the profession.

## 2.3 Risk management & assessments
- AI-specific risk quantification: likelihood × impact, plus **autonomy, reversibility, scale (blast radius), affected population**.
- **Impact assessments:** algorithmic impact assessment, DPIA (GDPR Art. 35), FRIA (EU fundamental-rights impact, for certain high-risk deployers).
- **Risk tiers** by human impact × technical complexity → tier drives controls, approvals, testing depth, review cadence.
- **Treatments:** avoid, mitigate, transfer (contract/insurance), accept (documented, by the right owner).
- **Reassessment triggers:** model/version change, fine-tune, new data source, behavioral drift, new vuln disclosure, new use/population, regulatory change, incident.

## 2.4 Privacy, protection & IP
- Sensitive types: PII, PHI (HIPAA, BAA needed with vendors), financial (PCI DSS, GLBA), **export-controlled** (ITAR/EAR — model weights/technical data can be controlled), biometrics.
- **IP:** training-data copyright, licenses (open-weight model licenses differ!), fair use uncertainty, output ownership, trade-secret leakage via prompts.
- **Data derivation / regulatory contamination:** a model trained on regulated data may itself become regulated; mixing datasets imports the strictest obligations.
- Retention/deletion: erasure in logs, vector stores, fine-tune sets; **machine unlearning** is immature → prefer data minimization up front.
- Consent: purpose-specific, withdrawable; scraping "public" data still has GDPR/ToS implications.

## 2.5 Third-party & supply chain
- Due diligence: SOC 2/ISO 27001/42001 reports, model cards, data-handling terms (training on your prompts? retention? region?), sub-processors.
- Contract: security SLAs, **incident notification rights and timelines**, audit rights, data residency, model change notification, exit/portability.
- **SBOM / AIBOM:** models, datasets, adapters, libraries, hardware deps → speeds IR ("are we affected?").
- **Shared responsibility** shifts across SaaS AI / API / self-hosted.
- Data center: TEEs, confidential computing (encrypt data in use), GPU attestation.

## 2.6 Accountability, oversight, auditing
- HITL vs HOTL; defined **intervention / override / sign-off authorities**.
- **Shadow AI:** detect via CASB/SWG/DLP, expense reports, OAuth app grants; respond with approved alternatives + AUP, not just blocking.
- Governance artifacts: model cards, datasheets, decision logs, exception/risk-acceptance records, approval records.
- **AI labeling:** disclose AI interaction; watermark/label synthetic media (EU Art. 50, C2PA content credentials).
- Audits: internal & external for compliance, bias, drift, business outcome.

## 2.7 Education & awareness
- Skills/gap analysis for AI operators; role-based training (developers, data scientists, executives, end users).
- Measure effectiveness: phishing-style AI misuse simulations, policy violation trends, shadow-AI reduction, incident reporting rates.

## Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](../resources/community.md) objective by objective. Written in my own words; numbers in the examples are mine.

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
