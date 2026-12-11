# Domain 5 — Secure AI Operations & Incident Response (19%, ~30 items)

Tied for heaviest. Classic IR lifecycle (prepare → detect/analyze → contain → eradicate → recover → lessons learned) with AI-specific twists.

## 5.1 SecOps foundations & readiness
- PoLP, SoD in operations; clear **model owner / data owner / MLOps / SecOps** RACI.
- Release requirements: human-override baseline, **reject/refusal-rate thresholds**, eval pass criteria.
- Playbooks/runbooks + **tabletops** for AI scenarios (data poisoning, model tampering, prompt-injection-driven data leak, rogue agent).
- Configuration management: version prompts, system prompts, guardrail configs, model versions; detect **config drift**; control automated model updates from vendors.

## 5.2 Telemetry, monitoring, logging
- Collect: prompts, completions, embeddings/retrievals, **tool calls & parameters**, API traffic, guardrail verdicts, token usage, model version.
- Correlate in **SIEM/SOAR** with threat intel.
- **Log integrity** (WORM, hashing) + evidence documentation.
- **Privacy-preserving telemetry:** mask/tokenize PII in logs; logs of prompts are themselves sensitive data.
- Real-time behavior monitoring: drift, refusal-rate changes, agent action anomalies.

## 5.3 Runtime threat detection
- Inputs/prompts (injection classifiers), retrieval chains (poisoned docs), outputs (leakage), resource spikes (DoS / denial of wallet / extraction).
- Misuse of access/agency: unknown identities, over-privileged agents, unusual tool sequences (read-then-exfil pattern).
- Secret exposure in outputs; anomalous tool execution.
- Integrity of data, knowledge bases, models, pipelines (hash drift).
- AI-driven SecOps: UEBA, automated triage, AI-assisted hunting (with validation).

## 5.4 Vulnerability & posture management
- **Model vulnerability/exposure register** (models, versions, known weaknesses, exposures).
- Prioritize by context and consequence (exposure, data sensitivity, autonomy), not CVSS alone.
- Patch pipelines, dependencies, open-source libs (e.g., inference servers, orchestration frameworks).
- Legacy models you can't patch → compensating controls + usage restrictions.
- Continuous security reviews; posture metrics.

## 5.5 Respond & contain
- **AI triage taxonomy:** prompt injection, jailbreak, data poisoning, model theft/extraction, data leakage, agent misuse, supply-chain compromise.
- Escalation: SecOps + MLOps + data science + legal + privacy + compliance + comms.
- Containment: **model rollback**, endpoint isolation, rate limiting, disable tools, revoke agent credentials, **pipeline suspension, agent termination / kill switch**.
- **Preserve first:** model states/weights, configs, system prompts, dataset & vector-store snapshots, logs — before rollback/retrain.

## 5.6 Investigate, eradicate, forensics
- Kill-chain reconstruction (e.g., poisoned doc → retrieval → injected instruction → tool call → exfil).
- RCA, forensic timeline, attribution (threat actor, insider, compromised vendor).
- Eradicate: sanitize data, purge poisoned vectors, retrain from clean checkpoint, patch, rotate secrets.
- **Safety regression testing** before reintroduction to production.

## 5.7 Recovery, BC/DR, post-incident
- Recovery: trusted model rollback, clean checkpoint restore, **vector-store recovery** (re-embed from trusted sources).
- **Circuit breakers & kill switches** (auto-halt on anomaly thresholds).
- BC/DR: map critical AI dependencies (vendor API, GPUs, vector DB), fallback (rules engine, smaller model, human process).
- Post-incident review, lessons learned, **TTP register** updates (map to ATLAS).
- Secure decommissioning: unlearning, model termination, credential revocation, data/media sanitization.
