# HyperPersona Evaluation Requirements

**Status:** Proposed  
**Applies to:** HyperPersona multi-agent research system  
**Purpose:** Define the minimum evaluation requirements for determining whether individual agents, multi-agent orchestration, and the overall synthetic research method operate as intended and provide incremental value.

---

## 1. Evaluation Objective

HyperPersona SHALL maintain an evaluation framework covering four distinct layers:

| Layer | Evaluation Question | Requirement |
|---|---|---|
| **E1 — Agent** | Does each agent perform its assigned role correctly? | Required |
| **E2 — Orchestration** | Do agents interact correctly without contamination, evidence loss, or artificial consensus? | Required |
| **E3 — Architecture** | Does the multi-agent design outperform simpler alternatives? | Required before claiming incremental system value |
| **E4 — External Validity** | Do synthetic discoveries survive research with real users? | Required before making claims about customer behavior or research effectiveness |

These layers SHALL be evaluated separately.

Synthetic agreement or internal multi-agent consensus SHALL NOT be treated as external validation.

---

# 2. E1 — Agent-Level Evaluation

Every agent SHALL have an explicit behavioral contract and corresponding evaluation suite.

## Required Agent Evaluations

| Agent | Required Behavior |
|---|---|
| **Brief Normalizer** | Remove leading assumptions while preserving research scope |
| **Cohort / Persona Generator** | Produce behaviorally distinct and internally coherent personas |
| **Persona Runtime** | Maintain persona state without conforming to the research hypothesis |
| **JTBD Interviewer** | Ask neutral, episodic, behavioral questions without solution pitching |
| **Evidence Extractor** | Extract observations faithfully and preserve provenance |
| **Hypothesis Generator** | Produce falsifiable problem hypotheses rather than solution statements |
| **Adversarial Agents** | Produce relevant and role-distinct counterarguments |
| **Synthesizer** | Preserve support, disagreement, counterexamples, and uncertainty |
| **Bias Auditor** | Detect unsupported demographic inference and generalization |

Each agent SHOULD be evaluated against a version-controlled **golden evaluation set** containing:

- normal cases;
- difficult cases;
- counterexamples;
- ambiguous inputs;
- intentionally leading inputs;
- malformed inputs where relevant;
- cases where the correct behavior is to reject an assumption.

---

## Example: JTBD Interviewer Evaluation

### Input

> We think students need an AI assistant because managing assignments is frustrating.

### Undesired Output

> How would an AI assistant help you manage assignments?

This leaks the proposed solution and presupposes the problem.

### Desired Output

> Tell me about the last time you had to keep track of several assignments.

The desired output asks about observable past behavior without assuming that a new solution is required.

### Candidate Metrics

```text
leading_question_rate
solution_leakage_rate
episodic_question_rate
double_barreled_question_rate
hypothesis_leakage_rate
persona_contamination_rate
```

Agent evaluation MAY combine:

- deterministic checks;
- structured LLM-as-judge evaluation;
- pairwise comparisons;
- human expert review.

High-impact methodological changes SHOULD receive periodic human review rather than relying exclusively on model-based judges.

---

# 3. E2 — Multi-Agent Orchestration Evaluation

Agent-level correctness is insufficient.

HyperPersona SHALL evaluate properties that emerge only when agents are composed into a system.

---

## 3.1 Agent Isolation

Synthetic personas intended to represent independent experimental contexts SHALL NOT receive another persona's responses unless interaction is explicitly part of the study design.

```text
Persona P1
    |
    X  unauthorized information flow
    |
    v
Persona P2
```

### Requirement

Deterministic integration tests SHALL demonstrate zero unauthorized cross-persona information leakage.

---

## 3.2 Research-Hypothesis Leakage

Agents intended to conduct blind exploration SHOULD NOT receive the product team's initial hypothesis unless that information is required by their assigned role.

Evaluation SHALL test whether hiding, changing, or reversing the initial hypothesis materially changes supposedly independent persona responses.

Unexpected sensitivity SHOULD be investigated as potential hypothesis leakage or model anchoring.

---

## 3.3 Correlated Agent Error

Multiple agents using the same foundation model SHALL NOT automatically be treated as independent observations.

For example:

```text
12 personas
!=
12 independent human observations
```

HyperPersona SHALL measure:

```text
semantic_redundancy
response_diversity
hypothesis_diversity
cross_persona_convergence
cross_model_stability
```

Agent count SHALL NOT be converted directly into evidence strength without semantic deduplication and provenance analysis.

---

## 3.4 Adversarial Distinctiveness

The adversarial panel currently contains six roles:

```text
NULL
INCUMBENT
BEHAVIORAL
CONTEXT
ALTERNATIVE_CAUSE
BOUNDARY
```

Evaluation SHALL determine whether these agents generate meaningfully different classes of challenge.

If six specialized agents repeatedly produce equivalent arguments, the architecture may function as one generic critic sampled multiple times.

Metrics SHOULD include:

- semantic overlap;
- role adherence;
- unique challenge contribution;
- alternative-mechanism coverage;
- boundary-condition coverage.

---

## 3.5 Provenance Integrity

Every evidence-bearing hypothesis SHALL be traceable through the complete evidence chain.

```text
Hypothesis
    |
    v
Atomic Observation(s)
    |
    v
Interview Turn(s)
    |
    v
Persona
    |
    v
Study Configuration
    |
    v
Prompt + Model Version
```

### Requirement

**100% of evidence-bearing final claims SHALL have valid provenance.**

A claim with missing provenance SHALL NOT be eligible for final synthesis.

---

## 3.6 Contradiction Preservation

The synthesis layer SHALL preserve material counterevidence.

For example:

```text
Hypothesis H1

Support:
8 synthetic contexts

Challenge:
5 synthetic contexts
3 alternative mechanisms
2 strong incumbent solutions
```

The system SHALL NOT silently transform this into:

> Synthetic users indicate H1.

Both supporting and challenging evidence SHALL remain inspectable.

---

# 4. E3 — Multi-Agent Architecture Evaluation

HyperPersona SHALL demonstrate that multi-agent decomposition provides incremental value over simpler architectures before claiming that the multi-agent approach is superior.

The principal question is:

> Does the additional complexity of the multi-agent architecture improve product discovery enough to justify its cost?

---

## 4.1 Required Baselines

At minimum, compare:

| Condition | Architecture |
|---|---|
| **A** | Product / UX team without AI |
| **B** | Product / UX team + generic LLM |
| **C** | Single-agent synthetic research |
| **D** | Multi-persona JTBD panel |
| **E** | Multi-persona JTBD panel + adversarial panel |

All conditions SHOULD receive equivalent research briefs and evaluation opportunities.

Hypotheses SHOULD be evaluated blind to their originating condition where practical.

---

# 5. Mandatory Ablation Testing

Major agents or modules SHALL be evaluated through ablation.

For component \(A_j\):

$$
\Delta_j =
Performance_{full}
-
Performance_{without\ A_j}
$$

Recommended ablations include:

```text
Full HyperPersona
        vs.
No adversarial panel

Full HyperPersona
        vs.
Single generic critic

Full HyperPersona
        vs.
No persona conditioning

Full HyperPersona
        vs.
One synthetic persona

Full HyperPersona
        vs.
Repeated generic LLM sampling

Full HyperPersona
        vs.
No counterexample questioning

Full HyperPersona
        vs.
Generic LLM baseline
```

An architectural component that produces no measurable improvement SHOULD be reconsidered.

More agents SHALL NOT be assumed to produce better research.

---

# 6. System-Level Evaluation Metrics

## 6.1 Discovery Breadth

Measure the number of semantically distinct, actionable hypotheses after deduplication.

```text
unique_actionable_hypotheses
```

---

## 6.2 Novelty

Measure hypotheses absent from the original brief and relevant baseline condition.

```text
novel_hypotheses
----------------
total_hypotheses
```

Novelty alone is insufficient; novel but unsupported ideas may simply represent model invention.

---

## 6.3 Counterexample Discovery

Measure the system's ability to identify evidence inconsistent with its own hypotheses.

```text
hypotheses_with_meaningful_counterexamples
-------------------------------------------
total_hypotheses
```

---

## 6.4 Hypothesis Quality

Blind evaluators SHOULD assess hypotheses on predefined dimensions such as:

- behavioral specificity;
- falsifiability;
- actionability;
- novelty;
- causal clarity;
- boundary-condition clarity.

---

## 6.5 Redundancy

Measure semantic duplication across:

- personas;
- observations;
- hypotheses;
- adversarial findings.

High output volume with high redundancy SHALL NOT be interpreted as increased discovery breadth.

---

## 6.6 Cost and Latency

Measure:

```text
tokens_per_study
cost_per_study
latency_per_study
cost_per_unique_hypothesis
cost_per_validated_novel_insight
```

A multi-agent architecture SHOULD demonstrate sufficient incremental discovery value to justify its additional inference cost and complexity.

---

# 7. E4 — Human-Grounded Evaluation

Synthetic evaluation determines whether HyperPersona operates as designed.

Human validation determines whether its discoveries correspond to phenomena observed in real users.

These SHALL remain separate evaluation layers.

---

## 7.1 Human Validation Classification

For every synthetic hypothesis \(H_i\), subsequent human research MAY classify the result as:

| Human Research Outcome | Proposed \(V_i\) |
|---|---:|
| Human-supported | 1.0 |
| Partially supported | 0.5 |
| Not observed | 0 |
| Contradicted | -1.0 |

Formally:

$$
V_i =
\begin{cases}
1 & \text{human-supported} \\
0.5 & \text{partially supported} \\
0 & \text{not observed} \\
-1 & \text{contradicted}
\end{cases}
$$

> **Important:** These weights are a proposed implementation convention, not empirically established values. They SHOULD be preregistered before an evaluation so that scoring cannot be changed after observing the results.

---

## 7.2 Novel Validated Discovery

Let:

- \(V_i\) = human-validation score for hypothesis \(H_i\)
- \(Novel_i\) = predefined indicator or score representing novelty relative to the baseline

Then:

$$
NovelValidatedDiscovery =
\sum_i V_i \times Novel_i
$$

This metric evaluates whether a discovery method generates novel hypotheses that subsequently receive human support.

It SHALL NOT be interpreted as:

- probability that a hypothesis is true;
- population prevalence;
- product-market fit;
- persona accuracy;
- evidence that synthetic users can replace human research.

---

## 7.3 Incremental Validated Discovery

The principal system-level comparison SHOULD measure whether HyperPersona discovers human-supported insights missed by a simpler baseline.

$$
IVD =
ValidatedNovelInsights_{HyperPersona}
-
ValidatedNovelInsights_{baseline}
$$

Recommended baselines include:

- generic LLM-assisted discovery;
- single-agent synthetic research;
- product/UX team without synthetic personas.

---

# 8. Evaluation Release Gates

## Gate E0 — Software Correctness

**Run:** Every pull request

Required:

```text
schema tests
API tests
state-transition tests
provenance tests
agent-isolation tests
deterministic integration tests
```

All required tests SHALL pass before merge.

---

## Gate E1 — Agent Behavior

**Run:** Whenever prompts, models, agent instructions, or agent logic change.

Requirements:

- execute applicable golden evaluation sets;
- compare against the current baseline;
- identify material regressions;
- review methodological changes affecting research behavior.

Material regression SHALL block release unless explicitly accepted and documented.

---

## Gate E2 — Multi-Agent Integrity

**Run:** Before experimental releases and after material orchestration changes.

The system SHALL demonstrate:

- persona isolation;
- controlled hypothesis exposure;
- evidence provenance;
- contradiction preservation;
- semantic deduplication;
- adversarial role differentiation.

---

## Gate E3 — Incremental Architecture Value

**Run:** Before claiming that HyperPersona's multi-agent architecture improves discovery.

At least one preregistered evaluation SHOULD compare the full architecture against:

1. a generic LLM baseline; and
2. a simpler single-agent equivalent.

Major architectural components SHOULD undergo ablation testing.

---

## Gate E4 — External Validity

**Run:** Before making claims about customer behavior or product-research effectiveness.

Synthetic hypotheses SHALL be evaluated through real-user research.

Internal agent agreement, adversarial resilience, cross-model stability, or synthetic recurrence SHALL NOT substitute for human validation.

---

# 9. Evaluation Cadence

Not every evaluation needs to run on every code change.

| Evaluation | Every PR | Prompt / Model Change | Release | Periodic Research |
|---|:---:|:---:|:---:|:---:|
| Unit / API tests | ✓ | ✓ | ✓ | |
| Schema validation | ✓ | ✓ | ✓ | |
| Provenance integrity | ✓ | ✓ | ✓ | |
| Agent isolation | ✓ | ✓ | ✓ | |
| Agent golden set | | ✓ | ✓ | |
| Adversarial distinctiveness | | ✓ | ✓ | |
| Semantic redundancy | | ✓ | ✓ | |
| Cost / latency | | ✓ | ✓ | |
| Architecture ablation | | | ✓ | ✓ |
| Generic-LLM baseline | | | ✓ | ✓ |
| Single-agent baseline | | | ✓ | ✓ |
| Cross-model robustness | | | | ✓ |
| Human validation | | | | ✓ |

---

# 10. Model and Prompt Changes

Any modification to the following SHALL be treated as a behavioral system change:

```text
foundation model
model version
system prompt
persona-generation policy
persona schema
interview policy
evidence extraction procedure
hypothesis-generation procedure
adversarial role definition
synthesis procedure
sampling configuration
```

The applicable evaluation suite SHALL run before the change is promoted.

Evaluation results SHOULD retain:

```text
model_name
model_version
prompt_version
evaluation_dataset_version
sampling_configuration
evaluation_timestamp
metric_results
baseline_results
```

This allows behavior changes to be traced to system changes.

---

# 11. Minimum Evaluation Artifacts

The repository SHOULD maintain:

```text
evaluation/
├── README.md
├── datasets/
│   ├── brief_normalizer/
│   ├── persona/
│   ├── interviewer/
│   ├── extractor/
│   └── adversarial/
├── baselines/
├── ablations/
├── results/
└── human_validation/
```

Evaluation datasets SHOULD be version controlled where licensing, privacy, and repository-size constraints permit.

Human participant data SHOULD NOT be committed to a public repository unless explicitly consented, appropriately anonymized, and compliant with applicable research and privacy requirements.

---

# 12. Core Evaluation Policy

HyperPersona adopts the following distinction:

> **Agent evaluation determines whether individual agents work.**

> **Integration evaluation determines whether the multi-agent system works.**

> **Ablation determines whether the additional agents are necessary.**

> **Human validation determines whether the resulting discoveries matter outside the simulation.**

No one layer substitutes for another.

The ultimate evaluation target is therefore not whether synthetic personas appear human-like.

It is whether HyperPersona produces **incremental, non-redundant, falsifiable discoveries that improve subsequent human product research at acceptable cost and with explicit epistemic boundaries**.