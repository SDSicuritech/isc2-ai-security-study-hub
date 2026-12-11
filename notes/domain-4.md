# Domain 4 — Secure AI Architecture, Engineering & IAM (18%, ~29 items)

## 4.1 Secure design principles
- ZT, defense in depth, privacy by design, secure defaults, fail-safe, least functionality.
- Threat-model **each component**: user interface, orchestrator, model, RAG retriever, vector DB, tools/plugins, memory, logs.
- Trade-offs: latency vs explainability vs cost vs accuracy (e.g., more guardrail calls = more latency).
- **Build vs buy:** hosted API (less control, vendor risk, faster) vs self-managed open weights (full control + full responsibility).
- **Secure integration:** MCP servers & A2A — authenticate (OAuth 2.1), scope tools narrowly, pin/verify tool descriptions (defend **tool poisoning & rug pulls**), validate all tool inputs/outputs.

Defense-in-depth order for an LLM app (outer → inner): network → authN/authZ → input guardrails → model constraints → output validation → monitoring.

## 4.2 Infrastructure & platforms
- Harden cloud/on-prem/hybrid: CIS baselines, private endpoints, no public model endpoints by default.
- **Isolation/sandboxing** for training vs inference, per-tenant; containers/gVisor/microVMs for code-executing agents; egress allow-lists.
- Resource exhaustion: rate limiting, compute throttling, token/quota caps.
- **Isolated accelerator capacity:** dedicated GPUs/MIG partitions for sensitive workloads (side-channel, residual memory).
- Physical: power density, cooling, rack security, fire suppression for GPU clusters.

## 4.3 MLOps/LLMOps pipelines
- Secure CI/CD: signed commits & artifacts, container scanning, SBOM/AIBOM, isolated build runners, secrets in vault.
- Integrity/confidentiality of ingestion & transformation.
- **Lineage for fine-tuning:** which base model + dataset + hyperparameters + adapter produced this artifact.
- **Validation gates:** eval thresholds, safety/red-team tests, bias checks must pass before promotion.
- **Unlearning** capabilities for trained artifacts (retrain-from-clean, SISA sharding, adapter removal).

## 4.4 Guardrails & controls
- Input: prompt sanitization, content filtering, **context boundary validation** (mark/segregate untrusted content).
- Architectural guardrails for autonomy: harness/orchestrator enforces policy, step limits, allowed tools, approvals — not the model.
- Testing: functional, performance, load, **stress**, exception handling (what happens when the guardrail service is down? → fail closed).

## 4.5 Identification & authentication
- **Human vs non-human identities (NHI):** workloads, agents, services, tools — each needs its own identity.
- Non-repudiation: per-agent identities, signed actions, tamper-evident logs, user identity carried via **on-behalf-of / token exchange** delegation.
- M2M: OAuth client credentials, mTLS, workload identity (SPIFFE), short-lived API tokens.
- Humans: federation, SSO, MFA.
- Secrets management: vault, rotation, no keys in prompts/system prompts/code.

## 4.6 Authorization & access control
- **PoLP & SoD** across models and agent workflows (e.g., the agent that drafts a payment can't approve it).
- RBAC (roles), **ABAC** (attributes — better for multi-tenant RAG), PBAC (central policy engine, e.g., OPA), **JIT** elevation.
- Execution boundaries & API scopes per tool.
- Prevent **excessive agency**: excessive functionality, excessive permissions, excessive autonomy → minimal tools, scoped creds, HITL for high-impact.
- Prevent over-delegation & lateral movement between agents.

## 4.7 Identity lifecycle & auditing
- Inventory of human + NHI identities (agents sprawl fast).
- Provision/deprovision with the agent/model lifecycle; orphaned API keys are a top risk.
- Periodic access reviews; **ISPM** (identity security posture management).
- Audit utilization: token accounting, rate-limit hits, session timeouts.
