# OWASP Top 10 for LLM Applications — Version Trap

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

## OWASP Top 10 for Agentic Applications (Dec 2025)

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
