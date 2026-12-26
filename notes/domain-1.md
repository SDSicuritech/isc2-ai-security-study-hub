# Domain 1 — AI Concepts & Security Fundamentals (10%, ~16 items)

Light weight, but its vocabulary is used everywhere else.

## 1.1 AI concepts & fundamentals
- **AI ⊃ ML ⊃ Deep learning ⊃ GenAI/LLMs.** Narrow vs general AI; symbolic (rules) vs statistical.
- **ML paradigms:** supervised (labeled; classification/regression), unsupervised (clustering, anomaly detection), semi-/self-supervised (LLM pre-training is self-supervised next-token prediction), **reinforcement** (agent, reward, policy; RLHF).
- **Evolutionary computation:** genetic algorithms — population, fitness, mutation, crossover.
- **Neural nets:** CNN = spatial/images; RNN/LSTM = sequences, sequential (slow, vanishing gradients); **Transformer** = self-attention over the whole sequence in parallel (Q/K/V, multi-head, causal masking for decoders).
- **Hardware:** GPU (parallel matrix math), TPU (Google ASIC), HBM/VRAM limits model size; accelerators are a shared, high-value asset → isolation (4.2).

## 1.2 GenAI & modern architectures
- **Multimodal** models take/produce text, image, audio, video → more injection channels (hidden text in images, audio).
- **Prompt engineering:** zero/few-shot, chain-of-thought, role prompting, system vs user prompts, delimiters. Not a security control.
- **RAG:** embed query → vector search → stuff retrieved chunks into context. Reduces hallucination, adds **indirect injection, poisoned docs, access-control bypass, embedding inversion**.
- **Fine-tuning:** full vs **PEFT** (LoRA = low-rank adapter matrices; QLoRA = on quantized base). Cheap → easy to slip in backdoors; track adapter lineage (4.3).
- **Agents / Agentic AI:** LLM + tools + memory + planning loop (ReAct: thought → action → observation). **A2A** (agent-to-agent), **MCP** (model ↔ tools/data), session persistence, long-term memory → memory poisoning.
- **NLP blocks:** tokenization (BPE/SentencePiece), embeddings (dense vectors capturing meaning), **context window** (input + output token budget), **token management** (limits, cost, truncation can drop safety instructions).
- **Vector DBs:** store embeddings + metadata; similarity search (cosine/ANN). Need tenant isolation, metadata-based authZ, encryption.

## 1.3 Limitations & performance
- **Hallucination/confabulation**, non-determinism (temperature/top-p), poor calibration/uncertainty.
- **Drift:** data, concept, behavioral (see cheat sheet). **Model collapse** from recursive synthetic training data.
- **Metrics:** accuracy, precision, recall, F1, ROC-AUC (classifiers); perplexity, BLEU/ROUGE (text); benchmarks (MMLU etc.) — benchmark contamination risk.
- **Operational modes:** HITL vs HOTL vs fully automated — choose by impact & reversibility.

## 1.4 Data management & privacy
- Structured vs unstructured; lifecycle: acquire → extract → clean → transform → label → store → use → retain/delete.
- Quality dimensions: accuracy, completeness, consistency, timeliness, relevance, representativeness (bias!).
- **Provenance** = where data came from and how it changed. Foundation for poisoning defense.
- Privacy techniques: tokenization, masking, k-anonymity, synthetic data, DP (see cheat sheet).

## 1.5 Security fundamentals & threats
- **Zero Trust for AI:** never trust model outputs, retrieved content, or agent requests by default; verify every call; least privilege for tools.
- Threats: prompt injection (direct/indirect), jailbreaking, evasion, data exfiltration via outputs/tools, model inversion, poisoning.
- Frameworks: **OWASP** (app risks), **NIST** (AI RMF, AI 100-2 taxonomy), **MITRE ATLAS** (adversary TTPs).

## 1.6 Controls, safeguards, principles
- **Guardrails:** input validation/classifiers, output validation, toxicity/PII detection, topic restriction — external to the model, layered.
- **Responsible AI:** transparency, explainability (SHAP/LIME, model cards), fairness, bias awareness, accountability.
- **Model verification:** hash/sign artifacts, eval suites, red-team before release.
- **Isolation:** sandboxed code execution, separate training vs inference environments, network egress controls.

## 1.7 Solutions & use cases
- Business workflows, copilots/code assistants (vibe-coding risk), customer service bots.
- Regulated industries: healthcare (PHI, HIPAA BAAs, clinical safety), finance (model risk mgmt, fair lending), law enforcement (EU high-risk/prohibited uses).
- **AI for SecOps:** alert triage, UEBA, threat intel summarization, vuln prioritization, SOAR automation — with HITL for containment actions.

**Self-check:** Why is prompt injection architecturally hard? (No trust boundary between instructions and data inside the context window.)

## Gap fill (added Dec 26, 2026)
Points my notes were missing, found by checking them against the [CTD Unofficial Study Guide](../resources/community.md) objective by objective. Written in my own words; numbers in the examples are mine.

- **Precision vs recall, worked:** 1,000 events, 20 malicious. The detector flags 40 and 15 are real. Precision = 15/40 = **37.5%**; recall = 15/20 = **75%**; accuracy = (15 + 955)/1,000 = **97%**. A detector that never alerts scores **98%** accuracy, which is why accuracy misleads on rare events. (1.3.4)
- **Uncertainty:** *aleatoric* = noise in the data itself, can't be trained away; *epistemic* = the model doesn't know enough, better data helps. *Calibration* = stated confidence matches real accuracy. (1.3.1)
- **Query-only attackers can still optimize.** Evolutionary/genetic search needs only a score back, not gradients, so it suits black-box attacks. (1.1.3)
- **Package hallucination ("slopsquatting"):** a model invents a dependency name, an attacker registers it. Verify packages before install. (1.3.1, 1.7.1)
- **k-anonymity's successors:** *l-diversity* requires variety in the sensitive value within each group; *t-closeness* requires each group's distribution to resemble the whole dataset's. (1.4.5)
- **Training-serving skew:** features computed one way in training and another in production. Looks like drift, but it is a pipeline bug. (1.4.2)
- **SOC tools read attacker-written text.** An email or log line can carry an injection aimed at your triage assistant. (1.7.3)
