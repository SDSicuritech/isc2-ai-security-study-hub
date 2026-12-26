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

## Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](../resources/community.md) objective by objective. Written in my own words; numbers in the examples are mine.

- **Two-sided thresholds:** override rate too high = weak model, too low = rubber-stamping. Reject rate too high = over-blocking or attack, too low = a control may be broken. Set both **before** testing. (5.1.3)
- **Playbook = what and who; runbook = how, step by step.** Tabletop = talk it through; functional = do it in test; full-scale = live simulation. (5.1.4)
- **Canaries, three kinds:** canary *credential* (its use means theft), canary *query* (known answer, reveals index tampering), canary *deployment* (small traffic share). (5.3.3, 5.3.4, 6.2.4)
- **You can't re-run the prompt to recreate the evidence.** Output is non-deterministic, so log prompt, retrieved context, model/prompt versions and parameters at the time. (5.2.3)
- **Early drift signals:** ground truth arrives late, so watch input and output distributions (e.g., population stability index). (5.2.5)
- **Severity isn't priority.** A "medium" injection in an agent with powerful tools can outrank a "critical" flaw on an isolated host. (5.4.2)
- **Patches can change model behavior.** Re-run the evaluation suite after framework or driver updates. Virtual patch at the gateway when you can't fix the flaw. (5.4.3)
- **Stopping an agent, in order:** halt the loop from outside → revoke credentials → stop sub-agents and schedules → make in-flight actions safe → preserve state → quarantine memory. (5.5.4)
- **Before restarting a suspended pipeline**, validate the data that queued up during the pause. (5.5.4)
- **Cleaning the data doesn't clean the model.** Learned poison stays in the weights: retrain or restore a checkpoint that predates the compromise. Rebuild adapters and embeddings that descend from it. (5.6.4)
- **Rebuilding a vector store:** same embedding model and chunking, and restore the **permission metadata**, not only the text. (5.7.1)
- **Circuit breaker vs kill switch:** automatic, threshold-based, often partial (closed / open / half-open) vs commanded, immediate and independent of the agent. Test both; decide who may press the second. (5.7.2)
- **RTO** = how fast back; **RPO** = how much data loss; **MTD** = longest survivable outage. AI twist: a model can be *running* but withdrawn because nobody trusts it. (5.7.3)
- **"The model was tricked" is a proximate cause.** Root cause asks why it had the reach to do harm. (5.6.2)
