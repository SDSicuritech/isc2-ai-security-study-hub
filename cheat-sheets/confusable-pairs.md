# Confusable Pairs

Terms an ISC2-style distractor will swap on you. Cover the right-hand columns and recall them.

## Attacks

| A | B | Tell them apart by |
|---|---|---|
| Prompt injection | Jailbreak | Injection overrides the *application's* instructions; a jailbreak defeats the *model's* safety training |
| Direct injection | Indirect injection | Typed by the user, or arriving inside content the model reads |
| Evasion | Poisoning | Input changed at inference, model intact; or training data changed, model altered |
| Model extraction | Model inversion | Steals the model; or reconstructs its training data |
| Inversion | Membership inference | "What did the data look like?" or "Was this record in it?" |
| Label flipping | Clean-label poisoning | Wrong labels; or correct labels on subtly crafted examples |
| Denial of service | Denial of wallet | Service unavailable; or service up and the bill ruinous |
| Memory poisoning | One-off injection | Persists into later sessions; or ends with the session |

## Models and measurement

| A | B | Tell them apart by |
|---|---|---|
| Model collapse | Mode collapse | Decay over generations of training on AI output; or one GAN producing few output types |
| Data drift | Concept drift | Inputs changed; or the right answer for the same input changed |
| Model/behavioral drift | Configuration drift | Behavior shifts statistically; or settings leave the approved baseline |
| Precision | Recall | Of what I flagged, how much was real; or of what was real, how much I flagged |
| RAG | Fine-tuning | Changes what the model reads; or changes the weights |
| Verification | Validation | Built to spec; or fit for the intended use |
| Explainability | Interpretability | Reasons can be given for an output; or the model itself is understandable |

## Data, privacy and crypto

| A | B | Tell them apart by |
|---|---|---|
| Tokenization (NLP) | Tokenization (data protection) | Splits text into units; or swaps a value for a surrogate. A third "token" is an access credential |
| Anonymized | Pseudonymized | Can't reasonably be re-linked; or can, so still personal data |
| Provenance | Lineage | Where it came from; or what happened to it since |
| Provenance | Pedigree | Origin and custody; or what it was derived from (e.g., base model) |
| Residency | Sovereignty | Where data sits; or whose law governs it. *Localization* = law says it must stay |
| Controller | Processor | Decides why and how; or acts on instructions. A vendor training on your data for its own ends is no longer just a processor |
| DPIA | FRIA | GDPR, personal data; or EU AI Act, fundamental rights |
| BYOK | HYOK | Your key imported into the provider's KMS; or your key never leaves you |
| Unlearning | Suppression | Influence removed from the model; or output merely filtered |
| Watermark | Fingerprint | Added on purpose; or measured from what is already there |
| Hash | Signature | Integrity; or integrity plus who signed |

## Governance and assurance

| A | B | Tell them apart by |
|---|---|---|
| Policy | Standard | Intent; or specific measurable requirement. Both mandatory. *Guidelines* are not |
| Accountable | Responsible | One named person answers for it; or those who do the work |
| HITL | HOTL | Approves before it takes effect; or supervises and can step in |
| Override | Intervention | Changes one decision; or stops or restricts the system |
| Compensating control | Risk acceptance | Another control does the job; or a named owner lives with the risk |
| ISO/IEC 42001 | ISO/IEC 27001 | AI management system; or information security management system |
| SOC 2 Type I | Type II | Design on a date; or operation over a period |
| Model card | AIBOM | What it is for and how well it works; or what it is made of |
| KPI | KRI | How well a process performs; or early warning that risk is rising |

## Architecture, operations and testing

| A | B | Tell them apart by |
|---|---|---|
| MCP | A2A | Agent to tools and data; or agent to agent |
| PDP | PEP | Decides; or enforces |
| OAuth 2.0 | OpenID Connect | Authorization; or adds user authentication |
| RBAC | ABAC | By role; or by attributes of user, resource, action and context |
| Rate limit | Quota | Per time window; or total over a longer period |
| Load test | Stress test | Up to expected peak; or beyond it |
| SIEM | SOAR | Collects, correlates, alerts; or automates the response |
| Playbook | Runbook | What and who; or exact steps |
| Vulnerability register | Exposure register | What is weak; or how reachable it is |
| Rollback | Clean checkpoint | Redeploys an earlier released model; or resumes *training* from a trusted saved state |
| Circuit breaker | Kill switch | Automatic on a threshold; or commanded and decisive |
| RTO | RPO | Time to restore; or data you can afford to lose |
| Canary | Shadow | Real users see it; or nobody does |
| Vulnerability | Model limitation | An adversary can exploit it to cross a boundary; or it is wrong with nobody attacking |
| OWASP LLM Top 10 | MITRE ATLAS | What kind of weakness; or how the adversary moves |

<a id="cross-check"></a>
## Cross-check notes for the CTD guide and flashcards

Dated points to correct as you study. I spot-checked fast-moving facts, not the whole 1,236 pages.

| In the CTD material | Use instead |
|---|---|
| OWASP LLM Top 10 is given in its **2025** order (guide pp. 115 and 854). The flashcard "OWASP Top 10 for LLM Applications" calls 2025 current | OWASP published the **2026** edition in August 2026. Learn risks by name, with the [version table](owasp-llm-top10-versions.md) |
| Flashcards tagged LLM05, LLM08 and LLM10 **:2025** | In 2026: Improper Output Handling = LLM10, Vector and Embedding Weaknesses = LLM09, Unbounded Consumption = LLM06 |
| Flashcard "OWASP LLM 2025 list" includes System Prompt Leakage (07) | Renamed and widened to **Hidden Context Exposure** (LLM08:2026) |

These held up when checked on Dec 26, 2026: the EU AI Act dates after the Digital Omnibus, Colorado SB 26-189, the ATLAS tactic rename, and the pilot window to Jan 24, 2027.
