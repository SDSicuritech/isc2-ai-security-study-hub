# Domain 6 — AI Threats, Testing & Lifecycle Management (17%, ~27 items)

## 6.1 Threat modeling & intelligence
- **STRIDE / PASTA / MAESTRO** — see [frameworks-quick-ref](../cheat-sheets/frameworks-quick-ref.md).
- Threat actors: nation-states (IP/model theft), criminals (fraud, denial-of-wallet), hacktivists, researchers, **insiders** (human and non-human — a compromised agent is an insider).
- Adversarial ML: evasion, poisoning, extraction, inversion, membership inference, backdoors.
- GenAI/RAG/agentic/multimodal-specific: indirect injection, memory poisoning, tool poisoning, cross-modal injection.
- Availability: compute exhaustion, **token exhaustion**, recursive agent loops, denial of wallet.

## 6.2 Secure AI development lifecycle & change mgmt
- Security in every MLOps/LLMOps stage; separation of dev/test/prod, PoLP, secure API integration.
- Version **models, datasets, prompts, retrieval indexes** together (a change to any is a change).
- Staged rollouts: **canary**, shadow, A/B, blue-green; defined rollback.

## 6.3 Supply chain, procurement, provenance
- Vendor risk: certifications (ISO 27001/42001, SOC 2), assessment reports, model cards, pen-test letters.
- Acquisition: data ownership, licensing (open-weight license terms), legal/regulatory constraints, IP indemnity.
- **Pedigree & provenance:** cryptographic hashes, digital signatures, trusted registries.
- **AIBOM** for hardware, software, data dependencies.

## 6.4 Testing & red teaming
- Define scope, objectives, rules of engagement, success criteria, test scenarios.
- Adversarial testing of GenAI, RAG (poisoned docs, authZ bypass), agents (tool abuse, goal hijack, memory).
- Red-team methodology: recon → hypothesis → attack (manual + automated, e.g., PAIR, garak, PyRIT) → document → retest. Include bias/safety harms, not just security.
- AI-assisted tools to find novel attack paths; validate their findings.

## 6.5 Evaluate & report findings
- Triage by severity, **exploitability, reproducibility** (non-determinism → run N times, report success rate), business impact.
- **Vulnerability vs model limitation:** hallucination alone = limitation; hallucination that triggers an unsafe action = vuln in the system design.
- Map findings to **MITRE ATLAS + OWASP LLM Top 10**.
- Evidence: exact prompts, model version, temperature/settings, timestamps, outputs.
- Communicate differently to technical vs executive audiences (risk, impact, decision needed).

## 6.6 Mitigations
- Targeted: adversarial training, provenance tracking, data validation, input/output filtering, sandboxing, rate limiting, watermarking.
- Prioritize by risk, feasibility, business context.
- Validate with **regression tests** (add every finding to the eval suite).
- Continuous monitoring for residual risk; accept residual risk formally.

## Lab tie-in (VAPT mindset)
Existing pentest methodology (PTES/OWASP WSTG) carries over; add: prompt-level attack libraries, success-rate reporting for probabilistic behavior, and model/dataset artifacts as in-scope assets.

## Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](../resources/community.md) objective by objective. Written in my own words; numbers in the examples are mine.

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
