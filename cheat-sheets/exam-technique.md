# Exam Technique (ISC2-style scenarios)

**Format reality:** 160 items, 180 minutes *including* breaks → ~67 s/item. **Linear: you cannot go back.** Answer, commit, move on.

## Decision ladder (when two answers both look right)
1. **People before money.** Life/safety and human rights outrank cost or uptime.
2. **Governance before tools.** Policy, ownership, inventory, risk assessment beat "buy product X."
3. **Prevent before detect, detect before respond.**
4. **Root cause over symptom.**
5. **Deterministic controls outside the model** beat instructions *to* the model (a system prompt is not a security boundary).
6. **Least privilege + human approval** for irreversible or high-impact agent actions.
7. **Think like a manager/advisor**, not the engineer at the keyboard — escalate, document, involve legal/privacy/data owners.

## Reading the question
- Read the **last sentence first**: FIRST, BEST, MOST, PRIMARY, LEAST.
- FIRST in an incident → usually *contain / preserve evidence / notify per plan*, not "retrain the model."
- Eliminate answers that are true but don't address the scenario's main risk.
- Watch for **vulnerability vs. model limitation** (hallucination is a limitation; a prompt injection that triggers a tool call is a vulnerability).

## Classic traps
- OWASP **number** questions using an old edition — answer by risk name.
- "Anonymized" data that's really pseudonymized.
- RAG returning documents the user can't otherwise see → enforce authorization **at retrieval**, not in the prompt.
- Secrets in system prompts → assume hidden context is extractable.
- Rolling back a compromised model **before** preserving weights, configs, dataset snapshots, logs.
- Treating agent identity as the user's identity → agents are **non-human identities** with their own scoped, short-lived credentials; carry the user's identity through delegation (on-behalf-of).

## From someone who sat the pilot
Salai MaragathaMani took it on Dec 24, 2026 and posted about the experience (format only, no items):
- **The clock was the hard part**: about 67 seconds per question, with little room to second-guess.
- **Not just a governance exam.** All six domains count, so a GRC background alone won't carry D3–D6.
- Questions read like typical ISC2 style. Existing AI risk/governance credentials and CISSP helped with the concepts.

**What I take from it:** aim for **60 seconds** an item in mocks. That puts you at item 40 by 0:40, 80 by 1:20, 120 by 2:00, and leaves 20 minutes for a break and slow items. The checkpoints under "Exam day" are the no-slack limit, not the target.

## Exam day
- Pearson **Professional** Center (not an authorized test center). Check ID requirements at isc2.org/exams before you go.
- No accommodations in the pilot. English only.
- Pace check (absolute limit): item 40 ≈ 45 min, item 80 ≈ 90 min, item 120 ≈ 135 min.
