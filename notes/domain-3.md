# Domain 3 — AI Data Management, Privacy & Model Security (19%, ~30 items)

Heaviest domain (tied with D5).

## 3.1 Data governance, lineage, accountability
- Roles: **owner** (accountable, classifies), **steward** (quality/day-to-day), **custodian** (technical protection), **controller** vs **processor** (GDPR).
- **Sovereignty/residency:** where data and inference physically run; cross-border transfer mechanisms (SCCs, adequacy).
- Classification + tagging travel with data into embeddings and fine-tunes.
- **Lineage** = full transformation history; **provenance** = origin & authenticity; distinguish real vs synthetic.
- **Chain of custody** for datasets: who touched what, when, signed/hashed.
- Lifecycle: collect → validate → transform → store → use → retain → archive → delete.

## 3.2 Privacy & compliance controls
- **Privacy by Design:** consent, purpose limitation, lawful basis, data minimization, storage limitation, default privacy.
- Techniques: tokenization, anonymization, pseudonymization, **differential privacy**, masking, noise injection.
- GDPR, HIPAA, PCI DSS applied to prompts, logs, embeddings, training sets.
- AI-specific: memorization, **right to erasure vs trained weights**, inference of sensitive attributes, unintentional bias.

## 3.3 Training data security
- Integrity: hashes, signed datasets, immutable versioned storage, access control on labeling.
- **Poisoning** (availability vs targeted), **backdoors/triggers**, clean-label attacks; defenses: provenance, outlier/statistical detection, data sanitization, robust training, holdout eval, red-team.
- Unauthorized **label modification** → RBAC + audit on labeling tools; consensus labeling.
- Dataset versioning (DVC/lakeFS) → rollback & forensics.
- Recursive/synthetic data → collapse & error amplification; validate trustworthiness.

## 3.4 Cryptographic & data protection
- **DSPM:** discovers where sensitive data lives across cloud/AI pipelines.
- **DLP + semantic filtering** on prompts and completions (pattern + ML classifiers).
- Encryption: at rest (AES-256, KMS), in transit (TLS 1.2+/mTLS), **in use** (TEEs/confidential computing, HE).
- Key lifecycle: generate, distribute, rotate, revoke, destroy; **BYOK/HYOK**; secrets managers, never secrets in prompts/code.
- Purpose-based access (ABAC), agentic data catalogs that expose only allowed data to agents.
- **Sanitization:** cryptographic erase for high-density SSD/NVMe arrays (overwrite unreliable), physical destruction (shred/micro-shred) for end-of-life.

## 3.5 Model lifecycle & governance
- Model ownership, risk classification, approval workflow, **approved model registry**, model cards.
- Deployment pipeline: validate → package → sign → scan → serve; credential management for serving.
- I/O sanitization, controlled updates, **rollback** plan.
- Monitoring: drift, bias, anomalies, performance; privacy-preserving audit trails.

## 3.6 Model CIA
- **Confidentiality:** protect weights (encryption, access control, TEEs), prevent **extraction** (rate limits, query monitoring, output perturbation, limit logits/probabilities).
- **Watermarking** (embedded in outputs or weights) vs **fingerprinting** (identify model by behavior) → prove theft/provenance.
- **Integrity:** signing (Sigstore/OpenSSF model signing), hashing, version control; avoid unsafe formats (**pickle → RCE**; prefer safetensors).
- **Availability:** rate limits, quotas, token caps, autoscaling, graceful degradation/fallback models.

## 3.7 Data & model supply chain
- Risk-assess third-party/open/public datasets (license, provenance, poisoning).
- Verify vendor authenticity (signatures, hashes, trusted registries).
- Foundation/pre-trained model risks: hidden backdoors, unknown training data, license restrictions, malicious repos/typosquatting on model hubs.
