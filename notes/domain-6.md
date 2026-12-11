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
