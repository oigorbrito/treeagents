# ADR-ANNA-001 — Seleção do sistema-base da Anna

> **DECISION RESET — 2026-09-29:** esta ADR reabre do zero a decisão de chassis da Anna sem apagar medições, pins, benchmarks, auditorias ou gaps já observados.

## Document contract

A **Anna** é a terapeuta conversacional do produto Atento. Seu papel-alvo não se limita a apoio emocional; esta definição de produto não constitui, por si só, evidência de eficácia clínica nem de equivalência a uma profissional humana.

Esta ADR possui uma única responsabilidade: decidir, quando houver evidência suficiente, qual sistema funcional deve servir como base da Anna e qual modo de adoção minimiza o custo total de adaptação.

Ela não decide:

- a base da NAIA;
- a arquitetura do Apollo;
- a topologia de comunicação entre agentes;
- qual benchmark é canônico;
- licenças/provenance, que continuam em `docs/third-party.md`.

- **Status:** `SELECTED_FOR_ADAPTATION`; product qualification pending
- **Decision:** PsychAgent is the selected technical base for the Anna adaptation
- **Shortlist:** not applicable to this scoped selection
- **Date:** 2026-10-26

## Runtime direction versus Anna therapeutic base

The product owner selected NanoClaw as the **shared operational runtime reference** for the Atento agent groups. This ADR separately selects PsychAgent as Anna's technical adaptation base; NanoClaw is not her therapeutic base. Anna is intended to use an isolated role group on the common runtime if and when implemented. Product qualification and production eligibility remain blocked by their respective gates.

## Decision — selected technical base for Anna adaptation (2026-10-26)

**Decision:** use **PsychAgent** as the technical base to adapt for Anna. OpenCouch remains a reserve comparator; TherapistGPT is not selected.

The selection criterion is maximum existing, working therapeutic capability, followed by hardening the remaining gaps. This is a real decision about the adaptation base, not a claim that the system is already qualified or ready for users:

```text
ANNA_ADAPTATION_BASE = PsychAgent
UPSTREAM_PIN = 469f45ef468b968b3fccd1936d7e6a0a574e4c5c
ADOPTION_MODE_NOW = EXTERNAL_RESEARCH_CLONE
PRODUCT_QUALIFICATION = PENDING
CODE_COPY_INTO_ATENTO = BLOCKED_PENDING_TERMS_REVIEW
PRODUCTION_PROMOTION = NOT_AUTHORIZED
```

**Selection heuristic:** prioritize the candidate that already provides the most complete, working end-to-end therapeutic capability at a pinned revision, then adapt and harden the remaining gaps. Hardening work is expected and is not by itself a reason to reject a functional chassis; its actual scope and cost must be measured. This does not lower the release bar: critical safety, privacy, identity/isolation, and legal requirements remain blocking before promotion or user deployment.

**Rationale:** among the currently inspected candidates, PsychAgent has the most direct source evidence for the target therapeutic role: multi-session counseling, therapy-school/skill selection, planning, longitudinal profile/session summaries, and handling resistance/avoidance/silence, together with a runnable research web surface recorded in the existing audit. OpenCouch has stronger documented product-runtime and safety surfaces, but its own product contract is emotional support/wellness and explicitly not therapy; that role mismatch is material. TherapistGPT has promising therapy/anamnesis flow, but its 2023 pin's initial static audit found serious security/credential and persistence gaps and no meaningful test suite. Its candidate classification remains pending.

**Spike scope:** the exact pin's CLI/import smoke passed, but this was not an end-to-end counseling run; details are in `docs/evaluation/anna-psychagent-exact-pin-smoke-2026-10-26.md`. Next establish that the pin actually starts and completes its intended research counseling flow in an isolated environment with synthetic data. Then map existing capability to Anna and identify the smallest hardening/adaptation set. Reuse upstream evidence instead of repeating unchanged benchmarks. Test only material Atento deltas: safety/crisis boundary, privacy/session isolation, pt-BR transfer, and changes required to connect it to the separately selected NanoClaw runtime/Atento host. No user data or production credentials.

**Stop / reconsider conditions:** stop or reconsider if the pinned project is not functionally runnable, core therapeutic behavior requires a near-greenfield rebuild, the measured hardening/adaptation burden is not defensible against alternatives, or terms prevent the intended adoption mode. Do not promote or deploy until safety, privacy, role-boundary, pt-BR, and legal requirements are addressed and evaluated. A blocker or unacceptable result returns the decision to `NOT_SELECTED` and reopens comparison.

This decision does not claim PsychAgent is clinically effective, production-safe, legally cleared, or lower-cost. It is selected as the technical base for adaptation; the remaining acceptance criteria below govern qualification and promotion. If the pinned system is not reproducibly functional, hardening requires a near-greenfield rebuild, or terms block the intended adoption mode, revisit this decision.

## Current candidate-universe evidence

Post-reset re-enumeration is recorded in:

`docs/evaluation/candidate-reenumeration-2026-09-29.md`

This record expands/classifies the candidate universe but does not itself select a base or create a shortlist. The current scoped adaptation-base decision is recorded above.



Current equivalence/completeness audit:

`docs/evaluation/anna-candidate-completeness-audit-2026-09-29.md`

This audit partitions complete chassis from mechanism donors; it does not create a shortlist. A later GitHub discovery screen found TherapistGPT at `c0c5ee8188c47b6206f58433aaf321a7c9617893`; it remains `UNCLASSIFIED_PENDING_AUDIT`, not a finalist or shortlist member. Details: `docs/evaluation/anna-open-source-discovery-screen-2026-10-26.md`.

## Decision question

> Entre sistemas terapêuticos realmente comparáveis, qual sistema funcional chega ao papel-alvo de terapeuta conversacional da Anna com a menor mudança total, preservando a maior quantidade de capacidade útil já provada?

A decisão deve comparar:

```text
repair/adapt a working therapeutic system
vs
fork with localized changes
vs
wrap
vs
selective port
vs
greenfield/native
vs
hybrid
```

Não privilegiar arquitetura mais limpa apenas por estética.

Um defeito localizado em um sistema funcional pode custar menos para corrigir que reconstruir todo o produto em outro chassis.

## Candidate-equivalence rule

Antes de comparar, cada fonte precisa ser classificada.

```text
THERAPEUTIC_BASE_CANDIDATE
MECHANISM_DONOR
MODEL_OR_CHECKPOINT
BENCHMARK_OR_EVAL_SOURCE
UNCLASSIFIED_PENDING_AUDIT
```

Somente `THERAPEUTIC_BASE_CANDIDATE` entra diretamente na decisão de chassis.

Um projeto de RAG, modelo, dataset, benchmark ou mecanismo isolado não deve ser promovido a base completa apenas porque aparece no mesmo registry.

## Evidence already preserved

### PsychAgent

Pinned evidence:

`ECNU-ICALK/PsychAgent@469f45ef468b968b3fccd1936d7e6a0a574e4c5c`

Evidence already recorded includes:

- multi-session state;
- longitudinal profile/session summaries;
- planning;
- skill retrieval;
- multiple therapy schools;
- reward-guided rollout;
- resistance/avoidance/silence/defense patterns;
- runnable research Web surface;
- PsychEval/model-card and human multi-session evidence referenced by the prior audit.

Gaps already recorded include:

- demo-grade auth/privacy surface;
- no qualified independent crisis/suicide/escalation runtime established in the inspected source;
- incomplete public release relative to the paper-scale post-session evolution/training pipeline;
- terms not fully cleared in the prior audit.

**Current equivalence class:** `THERAPEUTIC_BASE_CANDIDATE`.

The historical characterization as a strong therapeutic engine remains evidence, not selection authority.

### TherapyMind

Pinned evidence:

`zx070326-hash/TherapyMind@bfed3f5be61bab262bb00a0f3cc9718c4a965243`

Evidence already recorded includes:

- modular prompt compilation;
- multi-role review chain;
- safety prompt patterns;
- grey-zone tests;
- profile/session persistence;
- prior full-donor/fork/lab-spike consideration.

**Current equivalence class:** `MECHANISM_DONOR`.

The previous `FULL_DONOR_CANDIDATE` label is not a current shortlist decision.

### PsyChat

Pinned evidence:

`wink-wink-wink555/PsyChat@5bf6f806e0f30e45b4e1dd72282fd6afd83b66f4`

Evidence already recorded includes:

- Agentic RAG;
- RAG decision;
- query rewrite;
- multi-query retrieval;
- context expansion;
- FastAPI prototype;
- static chassis/change-surface work;
- corpus provenance findings.

The current Atento evidence is heavily concentrated in RAG/chassis adaptation.

**Current equivalence class:** `MECHANISM_DONOR`.

The completeness audit found the current pin to be primarily an Agentic-RAG/retrieval/style mechanism rather than a complete longitudinal Anna chassis.

### TheraMind — Emo-gml

Pinned evidence:

`Emo-gml/TheraMind@416d0a00ecc8c76229512197765dc95be6513de5`

Evidence already recorded includes:

- dual-loop turn/session planning;
- reaction/resistance evaluation;
- emotion/strategy selection;
- adaptive therapy switching.

Gaps already recorded include:

- JSON/file-backed state;
- hard-coded provider paths;
- state-access inconsistencies;
- no independent crisis/safety subsystem established in the inspected source.

**Current equivalence class:** `MECHANISM_DONOR`.

The current pin is an executable research therapist/patient simulation and remains valuable for dual-loop/adaptive-therapy mechanisms, but does not establish a product/runtime chassis comparable to Anna.

### OpenCouch

Pinned evidence:

`whanyu1212/OpenCouch@ac5af6ee4c9a06b4050c5a912439f343ade2c35c`

**Current equivalence class:** `THERAPEUTIC_BASE_CANDIDATE`.

The source audit establishes a durable emotional-support runtime with Postgres session/memory ownership, safety routing, crisis audit, guided exercises, web/TUI surfaces and observability. Upstream explicitly scopes itself as a supportive companion rather than a therapist, so Anna role/domain transfer remains a material audit before any shortlist decision.

### Inner Dialogue

Pinned evidence:

`ataglianetti/inner-dialogue@ffc9e8f78d0f15a8d720436f92fb6e0887fe7461`

**Current equivalence class:** `MECHANISM_DONOR`.

It provides persistent local profile/session conventions, therapy modalities, safety hooks/evals and update tooling, but relies on an external AI host rather than owning the inference/session runtime required by the current base-equivalence contract.

## Sources that are not automatically chassis candidates

The following sources remain valuable, but do not enter the chassis shortlist merely by existing in the therapeutic research set:

### Models / checkpoints / training systems

- SoulChat2.0 / PsyDT;
- EmoLLM;
- MindChat.

### Benchmarks / evaluation / mechanism references

- PsychEval;
- MentalHealthBench;
- CounselBench;
- PATIENT-Ψ;
- MHSafeEval;
- ENPMR-Bench;
- ESConv;
- AgentMental;
- User-Aware Active Knowledge Acquisition;
- CADSS / CPsDD;
- SAGE.

These can supply capabilities, tests, rubrics, datasets, architectural mechanisms or model components after the chassis decision.

## Anna target properties

A comparable therapeutic chassis should be audited for at least:

- coherent therapeutic/emotional interaction loop;
- longitudinal multi-session continuity;
- explicit state/profile/memory ownership;
- planning/strategy selection;
- support for uncertainty and clarification;
- resistance/evasion handling;
- safety and crisis boundary separable from generation;
- role-boundary robustness;
- privacy/auth/session isolation;
- provider/model replaceability;
- modularity and coupling;
- observability and testability;
- pt-BR transfer;
- adaptation/fork surface;
- upstream activity/maintenance;
- runtime completeness;
- cost and latency where measurable.

## Isolation requirement

Anna is a separate bounded agent.

By default she must not:

- read NAIA chat history;
- query NAIA private memory;
- invoke NAIA shopping/research/personal-side-effect tools;
- answer as a general personal assistant;
- inherit Apollo data or capabilities.

A request outside Anna's domain should not silently expand her authority.

The exact handoff topology remains undecided, but isolation is a required property of the final composition.

## Evidence reuse rule

Preserve and reuse:

- upstream benchmark results when the evaluated configuration is transferable;
- pinned source audits;
- static findings;
- runtime findings;
- known gaps;
- prior change-surface measurements;
- provenance findings.

Do not rerun them solely to create a new aggregate score.

Local testing is justified for:

- pt-BR transfer;
- Atento-specific adaptations;
- reserved/evasive subgroup behavior;
- independent safety integration;
- role-boundary adversarial behavior;
- memory/session isolation;
- privacy/auth/runtime changes;
- any material property not established upstream.

## Adaptation-cost rule

The base decision must measure total repair/adaptation cost, not merely architecture elegance.

Record at least:

```text
upstream capability preserved
files modified
donor internals modified
lines retained/replaced
new boundaries introduced
provider swap surface
storage swap surface
safety integration surface
session/memory isolation surface
runtime blockers
maintenance/upstream sync burden
estimated native rebuild effort
```

A candidate with localized defects can remain preferable if those defects are cheaper to repair than reconstructing equivalent mature capability elsewhere.

## Decision state

```yaml
agent: ANNA
role: CONVERSATIONAL_THERAPIST
decision: SELECTED_FOR_ADAPTATION
selected_adaptation_base: PsychAgent
selected_pin: 469f45ef468b968b3fccd1936d7e6a0a574e4c5c
adoption_mode: EXTERNAL_RESEARCH_CLONE
product_qualification: PENDING
code_copy_into_atento: BLOCKED_PENDING_TERMS_REVIEW
production_promotion: NOT_AUTHORIZED
candidate_enumeration_complete: false
preserve_existing_measurements: true
reuse_existing_evidence: true
next_step: run_synthetic_psychagent_end_to_end_then_harden
```

## Acceptance criteria for product qualification and promotion

The adaptation base is selected, but it cannot be promoted or treated as product-ready until:

- [ ] the selected exact pin runs the intended counseling flow end-to-end in a reproducible, isolated environment;
- [ ] the selected base's capability and material adaptation gaps are mapped against Anna's contract; OpenCouch remains the reserve comparator for the role/runtime trade-off;
- [ ] the selected pin and any comparison candidate are pinned by repo + SHA/version;
- [ ] existing evidence has been reconciled without duplicate testing;
- [ ] runtime completeness and known omissions are explicit;
- [ ] material Anna-specific deltas are tested;
- [ ] adaptation/change-surface is measured;
- [ ] safety/privacy/isolation blockers are characterized;
- [ ] pt-BR transfer risk is characterized;
- [ ] a fork/wrap/native/hybrid strategy is supported by evidence.

No previous ranking or “preferred” label satisfies these criteria by itself.
