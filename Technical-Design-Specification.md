<head></head><body><h2><span>Synthetic JTBD Interview Panel + Adversarial Panel</span></h2><p><strong><span>Document status:</span></strong><span> TDS v0.1</span><br><strong><span>Target:</span></strong><span> Phase-1 MVP</span><br><strong><span>Primary users:</span></strong><span> Product Managers, UX Researchers, Behavioral/Data Scientists</span><br><strong><span>Product domains:</span></strong><span> B2C digital, B2B/SaaS, physical products</span><br><strong><span>Primary research stage:</span></strong><span> Problem discovery / Jobs-to-be-Done</span><br><strong><span>Data assumption:</span></strong><span> No proprietary customer data</span><br><strong><span>System objective:</span></strong><span> Generate, challenge, organize, and prioritize hypotheses for subsequent human research.</span></p><p><span>The design follows the supplied research rather than assuming synthetic respondents are substitutes for consumers. FocusGen's architecture supports independent, parallel persona exploration and open-ended elicitation, but its authors explicitly identify unresolved discriminative persona faithfulness and demographic representativeness. </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span><span> </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span><span> The system below therefore treats synthetic evidence as </span><strong><span>hypothesis evidence</span></strong><span>, not market evidence.</span></p><hr><h1><span>1. System contract</span></h1><h2><span>1.1 System SHALL</span></h2><p><span>Given a product-discovery brief, the system shall:</span></p><ol start="1"><li><span>normalize the research question;</span></li><li><span>detect leading/presuppositional framing;</span></li><li><span>generate a behaviorally diverse synthetic cohort;</span></li><li><span>conduct independent open-ended JTBD interviews;</span></li><li><span>extract atomic behavioral observations;</span></li><li><span>cluster observations into candidate problem patterns;</span></li><li><span>formulate falsifiable JTBD hypotheses;</span></li><li><span>attack each hypothesis with independent adversarial agents;</span></li><li><span>identify alternative explanations and boundary conditions;</span></li><li><span>prioritize hypotheses by </span><strong><span>information value</span></strong><span>;</span></li><li><span>expose complete provenance;</span></li><li><span>generate a neutral human-research plan;</span></li><li><span>ingest subsequent human-validation outcomes;</span></li><li><span>measure synthetic→human calibration over time.</span></li></ol><h2><span>1.2 System SHALL NOT</span></h2><p><span>The system must not output synthetic results as:</span></p><ul><li><span>population prevalence;</span></li><li><span>customer percentages;</span></li><li><span>market size;</span></li><li><span>purchase probability;</span></li><li><span>willingness-to-pay estimates;</span></li><li><span>demographic truth;</span></li><li><span>PMF evidence;</span></li><li><span>statistically representative customer research.</span></li></ul><p><span>For example:</span></p><p><strong><span>Allowed</span></strong></p><blockquote><p><span>13/36 simulated contexts surfaced delayed expense reconciliation.</span></p></blockquote><p><strong><span>Not allowed</span></strong></p><blockquote><p><span>36% of employees experience delayed expense reconciliation.</span></p></blockquote><p><span>The denominator is an experimental simulation configuration, not a sampled population.</span></p><hr><h1><span>2. High-level architecture</span></h1><div><pre dir="ltr"><code>┌────────────────────────────────────────────────────────────┐
│                     RESEARCHER UI                          │
│ Brief │ Cohort │ Interviews │ Hypotheses │ Validation     │
└──────────────────────────┬─────────────────────────────────┘
                           │
                    REST / GraphQL API
                           │
┌──────────────────────────▼─────────────────────────────────┐
│                   ORCHESTRATION SERVICE                    │
│                                                           │
│ Research State Machine                                    │
│ Run Manager │ Retry │ Budget │ Version │ Provenance       │
└───────┬──────────┬───────────┬───────────┬────────────────┘
        │          │           │           │
        ▼          ▼           ▼           ▼
   Brief Agent  Persona     Interview   Adversarial
                Service      Service      Service
        │          │           │           │
        └──────────┴─────┬─────┴───────────┘
                         ▼
                LLM GATEWAY / ROUTER
              model abstraction + telemetry
                         │
          ┌──────────────┴──────────────┐
          ▼                             ▼
    Foundation Model A            Foundation Model B
                                   [Phase 2]
                         │
                         ▼
┌────────────────────────────────────────────────────────────┐
│                    ANALYSIS PIPELINE                       │
│ Atomic coding → Embedding → Clustering → Hypotheses       │
│ → Contradiction graph → Priority scoring                  │
└──────────────────────────┬─────────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────────┐
│                        DATA LAYER                          │
│ PostgreSQL │ Vector index │ Object store │ Event log      │
└────────────────────────────────────────────────────────────┘</code></pre></div><hr><h1><span>3. Research state machine</span></h1><p><span>The study is an explicit state machine rather than an unconstrained agent conversation.</span></p><div><pre dir="ltr"><code>DRAFT
  ↓
BRIEF_VALIDATED
  ↓
COHORT_GENERATED
  ↓
COHORT_AUDITED
  ↓
OPEN_INTERVIEWS_RUNNING
  ↓
OPEN_INTERVIEWS_COMPLETE
  ↓
ATOMIC_CODING_COMPLETE
  ↓
CLUSTERING_COMPLETE
  ↓
HYPOTHESES_GENERATED
  ↓
STRUCTURED_FOLLOWUP_COMPLETE
  ↓
ADVERSARIAL_REVIEW_COMPLETE
  ↓
BIAS_AUDIT_COMPLETE
  ↓
SYNTHESIS_COMPLETE
  ↓
AWAITING_HUMAN_VALIDATION
  ↓
HUMAN_VALIDATION_IN_PROGRESS
  ↓
CALIBRATED</code></pre></div><p><span>Each transition generates an immutable event.</span></p><p><span>No stage can silently rewrite evidence produced by an earlier stage.</span></p><hr><h1><span>4. Core entities</span></h1><h2><span>ResearchStudy</span></h2><div><pre dir="ltr"><code>{
  "study_id": "STU_20260930_001",
  "title": "SMB expense management discovery",
  "domain": "B2B_SAAS",
  "market_context": "UK SMEs",
  "target_actor": "employees submitting expenses",
  "target_situation": "work-related purchases",
  "initial_problem_hypothesis": "receipt capture causes reimbursement friction",
  "discovery_objective": "discover unmet JTBD and friction",
  "status": "BRIEF_VALIDATED",
  "created_by": "user_id",
  "created_at": "ISO-8601",
  "configuration_version": "cfg_001"
}</code></pre></div><h2><span>Persona</span></h2><div><pre dir="ltr"><code>{
  "persona_id": "PER_017",
  "study_id": "STU_20260930_001",
  "archetype": "DIY_WORKAROUND",

  "context": {
    "role_in_situation": "employee",
    "environment": "hybrid field/office",
    "job_frequency": "2-4 times/month"
  },

  "behavior": {
    "current_solution": "personal card + spreadsheet",
    "experience_level": "moderate",
    "habit_strength": "high",
    "switching_history": "tried one expense app previously"
  },

  "constraints": {
    "time": "high",
    "money": "low",
    "access": "mobile",
    "authority": "cannot select employer software"
  },

  "motivation": {
    "primary_goal": "finish claims with minimal interruption",
    "competing_goal": "complete customer-facing work",
    "risk_orientation": "avoids rejected claims"
  },

  "history": {
    "recent_event": "expense process changed",
    "previous_failure": "claim required resubmission",
    "learned_workaround": "batches claims weekly"
  }
}</code></pre></div><p><span>Avoid ornamental biography.</span></p><p><span>A persona does </span><strong><span>not</span></strong><span> require a name, face, favorite coffee or fabricated family history unless those characteristics causally matter to the research question.</span></p><hr><h1><span>5. Database design</span></h1><p><span>Use PostgreSQL as the system of record.</span></p><p><span>Core tables:</span></p><div><pre dir="ltr"><code>studies
study_configs
research_briefs

personas
persona_dimensions
persona_audits

interview_sessions
interview_turns

atomic_observations
observation_embeddings
clusters
cluster_members

hypotheses
hypothesis_support
hypothesis_challenges

adversarial_runs
adversarial_findings

bias_audits
model_stability_runs

human_studies
human_observations
human_validations

prompt_templates
model_configs
llm_calls

study_events</code></pre></div><h3><span>Evidence relationship</span></h3><div><pre dir="ltr"><code>Persona
  │
  └── InterviewSession
          │
          └── InterviewTurn
                  │
                  └── AtomicObservation
                           │
                           ├── Cluster
                           │
                           └── HypothesisSupport
                                   │
                                   ▼
                              Hypothesis
                               │      │
                        Support│      │Challenge
                               │      │
                               ▼      ▼
                          Evidence  AdversarialFinding</code></pre></div><p><span>Every displayed insight must be traversable back to the exact interview turn that generated it.</span></p><hr><h1><span>6. LLM gateway</span></h1><p><span>All model calls pass through a single abstraction.</span></p><div><pre dir="ltr"><code>generate(    task_type,    system_prompt,    messages,    response_schema,    model_policy,    temperature,    seed,    metadata)</code></pre></div><div></div><p><span>The gateway records:</span></p><div><pre dir="ltr"><code>{
  "call_id": "...",
  "study_id": "...",
  "agent_type": "JTBD_INTERVIEWER",
  "model_provider": "...",
  "model_name": "...",
  "model_version": "...",
  "prompt_version": "...",
  "temperature": 0.7,
  "seed": 12345,
  "input_tokens": 4120,
  "output_tokens": 882,
  "latency_ms": 1430,
  "retry_count": 0,
  "schema_valid": true
}</code></pre></div><h3><span>Model policies</span></h3><p><span>Define three policies rather than hardcoding models:</span></p><div><pre dir="ltr"><code>DISCOVERY_HIGH_VARIANCE
ANALYSIS_LOW_VARIANCE
AUDIT_INDEPENDENT</code></pre></div><p><span>Suggested behavior:</span></p><div><div><div>
Policy | Temperature | Purpose
-- | -- | --
Discovery | 0.7–1.0 | persona/interview divergence
Analysis | 0–0.3 | extraction/classification
Adversarial | 0.4–0.7 | counterexamples
Final synthesis | 0–0.2 | stable reporting

</div></div></div><p><span>Exact values require empirical tuning; the supplied papers do not establish optimal temperatures for this JTBD application.</span></p><hr><h1><span>7. Agent 1 — Brief Normalizer</span></h1><h2><span>System prompt</span></h2><div><pre dir="ltr"><code>You are a product-discovery research-methodology agent.

Your task is to transform a product team's research brief into
neutral exploratory research questions.

Do not assume:
- the stated problem exists;
- the proposed solution is desirable;
- users want a new solution;
- a stated causal explanation is correct.

Detect leading, presuppositional, solution-led, compound, or
demographically stereotyped research questions.

Preserve the team's original hypothesis separately so it can later
be falsified.

The target is early problem discovery and Jobs-to-be-Done research.

Return only the specified structured output.</code></pre></div><h2><span>Output</span></h2><div><pre dir="ltr"><code>{
  "original_hypothesis": "...",
  "framing_flags": [
    {
      "type": "PRESUPPOSITION",
      "text": "...",
      "reason": "..."
    }
  ],
  "neutral_primary_question": "...",
  "secondary_questions": [],
  "behavioral_scope": {
    "actor": "",
    "situation": "",
    "trigger": "",
    "outcome": ""
  }
}</code></pre></div><hr><h1><span>8. Agent 2 — Cohort Designer</span></h1><p><span>This agent creates the </span><strong><span>experimental coverage plan</span></strong><span>, not individual people.</span></p><p><span>Input:</span></p><div><pre dir="ltr"><code>Research brief
+
Required cohort N
+
Allowed persona dimensions</code></pre></div><p><span>Output:</span></p><div><pre dir="ltr"><code>{
  "coverage_dimensions": [
    "job_frequency",
    "experience",
    "current_solution",
    "problem_severity",
    "switching_history",
    "constraint_profile"
  ],

  "archetype_allocations": [
    {
      "archetype": "SATISFIED_INCUMBENT",
      "n": 4,
      "reason": "test whether the problem is already adequately solved"
    }
  ]
}</code></pre></div><p><span>Default MVP:</span></p><p><strong><span>N=36.</span></strong></p><p><span>N=36 is an engineering starting point, not a statistically derived sample size.</span></p><hr><h1><span>9. Agent 3 — Persona Generator</span></h1><h2><span>Prompt contract</span></h2><div><pre dir="ltr"><code>Create ONE synthetic behavioral research persona.

This persona is an experimental scenario used to explore possible
customer problems. It is not intended to represent a demographic
population.

Use the assigned behavioral dimensions.

Do not:
- add irrelevant demographic stereotypes;
- make the persona conveniently suffer from the researcher's
  hypothesized problem;
- make every constraint severe;
- make the persona desire a new product;
- assume dissatisfaction;
- invent elaborate biography unrelated to the job;
- reference the product team's proposed solution.

The persona must be internally coherent.

Some personas should reasonably experience little or no problem.

Return only structured output.</code></pre></div><p><span>Run persona generation independently.</span></p><p><span>Do not generate 36 personas in a single prompt.</span></p><p><span>That reduces cross-persona anchoring and makes failures independently retryable.</span></p><hr><h1><span>10. Persona diversity service</span></h1><p><span>Use two forms of diversity control.</span></p><h3><span>Structural coverage</span></h3><p><span>Represent categorical persona dimensions as vectors and measure coverage.</span></p><p><span>Example:</span></p><div><pre dir="ltr"><code>current_solution:
  NONE                 5
  MANUAL               7
  INCUMBENT_PRODUCT    9
  HYBRID               8
  DIY_WORKAROUND       7</code></pre></div><h3><span>Semantic duplication</span></h3><p><span>Embed the canonical persona descriptions.</span></p><p><span>For personas </span><span data-math-source="i,j" data-math-display="false">\(i,j\)</span><span>:</span></p><span data-math-source="similarity(i,j)=cos(E_i,E_j)" data-math-display="true">\[
similarity(i,j)=cos(E_i,E_j)
\]</span><p><span>If similarity exceeds empirically calibrated threshold </span><span data-math-source="T_p" data-math-display="false">\(T_p\)</span><span>, send the pair to an adjudicator:</span></p><div><pre dir="ltr"><code>Are these personas behaviorally redundant for the current
research question?

Ignore superficial wording differences.</code></pre></div><p><span>Regenerate one if redundant.</span></p><p><span>Do not rely exclusively on embedding distance; semantically similar descriptions can encode experimentally meaningful differences.</span></p><hr><h1><span>11. Agent 4 — Persona Runtime</span></h1><p><span>This is the persona's persistent interview context.</span></p><h2><span>System prompt</span></h2><div><pre dir="ltr"><code>You are participating in a simulated product-discovery interview.

You are not a real person. Within the simulation, respond consistently
with the behavioral profile provided below.

Important rules:

1. Answer from the persona's situation and constraints.
2. Do not try to help the researcher validate their hypothesis.
3. It is valid to experience no meaningful problem.
4. Existing solutions may be completely adequate.
5. Prefer concrete behavior and episodes over abstract opinions.
6. Do not infer that a new product is needed.
7. Do not change your behavioral profile to fit a question.
8. If the profile does not determine something, mark the answer
   as a simulated inference rather than established persona context.
9. Avoid demographic generalizations.
10. Do not speak for other people or populations.

PERSONA:
{{persona_json}}</code></pre></div><p><span>Critical design feature:</span></p><blockquote><p><span>Persona runtime does not receive the original product hypothesis.</span></p></blockquote><p><span>It receives only the neutral research domain/situation required to conduct the interview.</span></p><hr><h1><span>12. Agent 5 — JTBD Interviewer</span></h1><p><span>The interviewer has a separate context.</span></p><h3><span>Interview state</span></h3><div><pre dir="ltr"><code>{
  "phase": "EPISODIC_DISCOVERY",
  "threads": [],
  "current_thread": "expense submission",
  "ladder_depth": 1,
  "unexplored_topics": [],
  "turns_remaining": 9
}</code></pre></div><h3><span>Interview algorithm</span></h3><div><pre dir="ltr"><code>START
 ↓
Recent episode
 ↓
Trigger
 ↓
Desired outcome
 ↓
Actual behavior
 ↓
Friction?
 ├── NO → Why was existing solution sufficient?
 │
 └── YES
      ↓
    Workaround
      ↓
    Consequence
      ↓
    Why? ── max 3 ladder probes
      ↓
Alternative / non-consumption
      ↓
Contradictory episode
      ↓
END</code></pre></div><h3><span>System prompt</span></h3><div><pre dir="ltr"><code>You are an expert qualitative researcher conducting an early-stage
Jobs-to-be-Done interview.

Your goal is to elicit behavior, circumstances, causal mechanisms,
trade-offs, existing solutions, and counterexamples.

Prefer questions about specific past episodes.

Do not:
- pitch solutions;
- ask whether the participant would buy;
- ask leading questions;
- treat hypothetical intent as behavior;
- assume a friction exists;
- reward agreement.

When the participant makes a consequential claim, probe for
the event, mechanism, consequence, or trade-off behind it.

Ask one primary question at a time.

Maximum ladder depth: 3.

Explicitly seek at least one instance where the supposed problem
did NOT occur or was adequately solved.</code></pre></div><hr><h1><span>13. Interview termination</span></h1><p><span>Do not use arbitrary conversational length alone.</span></p><p><span>Terminate when:</span></p><div><pre dir="ltr"><code>recent_episode captured
AND trigger captured
AND desired_outcome captured
AND current_behavior captured
AND current_solution captured
AND either friction OR adequate_solution captured
AND counterexample captured
AND no high-value unexplored thread remains</code></pre></div><p><span>Hard cap: configurable, e.g. 15 substantive turns.</span></p><hr><h1><span>14. Agent 6 — Atomic Evidence Extractor</span></h1><p><span>Run at low variance.</span></p><h3><span>Output schema</span></h3><div><pre dir="ltr"><code>{
  "observations": [
    {
      "observation_id": "OBS_...",
      "persona_id": "PER_...",
      "source_turn_ids": ["TURN_12", "TURN_13"],

      "situation": "...",
      "trigger": "...",
      "job": "...",
      "behavior": "...",
      "friction": "...",
      "workaround": "...",
      "desired_outcome": "...",
      "barrier": "...",

      "polarity": "SUPPORT|COUNTEREXAMPLE|NEUTRAL",

      "provenance": "PROFILE_GIVEN|PROFILE_DERIVED|SIMULATED_EPISODE|MODEL_GENERALIZATION",

      "extractor_confidence": 0.0
    }
  ]
}</code></pre></div><h3><span>Extraction rule</span></h3><p><span>Never upgrade provenance.</span></p><p><span>For example:</span></p><div><pre dir="ltr"><code>Persona profile:
"batches administrative work"

Interview:
"I usually do expenses Friday afternoon."</code></pre></div><p><span>may be </span><code dir="ltr">PROFILE_DERIVED</code><span>.</span></p><p><span>But:</span></p><div><pre dir="ltr"><code>"My manager rejected three claims last quarter."</code></pre></div><p><span>if absent from the supplied profile is:</span></p><p><code dir="ltr">SIMULATED_EPISODE</code><span>.</span></p><hr><h1><span>15. Clustering pipeline</span></h1><p><span>Use embeddings for candidate grouping followed by LLM adjudication.</span></p><h3><span>Pipeline</span></h3><div><pre dir="ltr"><code>Atomic observations
       ↓
Normalize text representation
       ↓
Embedding
       ↓
Candidate clustering
       ↓
LLM semantic adjudication
       ↓
Merge / split
       ↓
Cluster label</code></pre></div><p><span>Candidate representation:</span></p><div><pre dir="ltr"><code>Situation: ...
Job: ...
Friction: ...
Mechanism: ...
Workaround: ...</code></pre></div><p><span>Do not embed persona names or demographics unless relevant to the research question.</span></p><h3><span>Algorithm</span></h3><p><span>Start with HDBSCAN or agglomerative hierarchical clustering.</span></p><p><span>Why not k-means?</span></p><p><span>The number of latent problem themes is unknown a priori, and useful edge cases may legitimately remain singleton observations.</span></p><p><span>Treat algorithm choice as an implementation hypothesis to benchmark.</span></p><hr><h1><span>16. Agent 7 — Hypothesis Generator</span></h1><p><span>Input = one cluster + constituent observations.</span></p><p><span>Output:</span></p><div><pre dir="ltr"><code>{
  "hypothesis_id": "H014",

  "statement": "When ..., users may struggle to ... because ...",

  "jtbd": "...",
  "situation": "...",
  "mechanism": "...",
  "consequence": "...",

  "supporting_observation_ids": [],
  "counterexample_ids": [],

  "novel_relative_to_brief": true,

  "synthetic_status": "UNVALIDATED"
}</code></pre></div><h3><span>Prompt rule</span></h3><p><span>Require:</span></p><p><strong><span>WHEN + ACTOR + JOB + MECHANISM + CONSEQUENCE</span></strong></p><p><span>Reject:</span></p><blockquote><p><span>Users hate expense management.</span></p></blockquote><p><span>Reject:</span></p><blockquote><p><span>Users need automated receipts.</span></p></blockquote><p><span>Accept:</span></p><blockquote><p><span>When employees postpone expense submission until multiple transactions accumulate, reconstructing the business purpose of each transaction may become more difficult because contextual details have decayed.</span></p></blockquote><p><span>That can be tested.</span></p><hr><h1><span>17. Structured follow-up</span></h1><p><span>After hypotheses emerge, send the same targeted questions independently to relevant personas.</span></p><p><span>This implements the open→structured pattern supported by FocusGen: open-ended elicitation broadened the explored space, while structured questioning supports comparison across a common set of dimensions. </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span></p><p><span>Example:</span></p><div><pre dir="ltr"><code>Earlier you described how you handle expenses.

Think about occasions where several days passed before submission.

What information, if any, became harder to reconstruct?

Do not assume anything became difficult.</code></pre></div><p><span>Never expose:</span></p><blockquote><p><span>“Other participants said…”</span></p></blockquote><p><span>That creates synthetic conformity.</span></p><hr><h1><span>18. Adversarial engine</span></h1><p><span>Each hypothesis is attacked independently.</span></p><p><span>Architecture:</span></p><div><pre dir="ltr"><code>                         HYPOTHESIS
                             │
       ┌────────┬────────┬───┼────┬─────────┬─────────┐
       ▼        ▼        ▼   ▼    ▼         ▼
      Null   Incumbent Behavior Context Alternative Boundary
      Agent    Agent    Agent  Agent   Agent      Agent
       │        │        │     │       │          │
       └────────┴────────┴──┬──┴───────┴──────────┘
                            ▼
                   Contradiction Synthesizer</code></pre></div><p><span>Agents do not see each other's answers.</span></p><hr><h1><span>19. Adversarial prompts</span></h1><h2><span>Null agent</span></h2><div><pre dir="ltr"><code>Assume the candidate hypothesis may be false or trivial.

Construct the strongest behaviorally plausible case that the
claimed problem does not meaningfully exist.

Identify:
- adequate current behaviors;
- low-friction cases;
- cases where users simply do not care;
- assumptions required for the hypothesis to hold.

Do not disagree merely for the sake of disagreement.</code></pre></div><h2><span>Incumbent agent</span></h2><div><pre dir="ltr"><code>Determine how existing products, manual processes, social
arrangements, habits, or non-consumption already solve the job.

Identify the residual problem after these alternatives are considered.</code></pre></div><h2><span>Behavioral counterexample agent</span></h2><div><pre dir="ltr"><code>Generate plausible behavioral observations that would contradict
the hypothesized mechanism.

Focus on what a person could DO, not what they could claim to prefer.</code></pre></div><h2><span>Context agent</span></h2><div><pre dir="ltr"><code>Identify environmental or situational changes under which the
problem disappears, reverses, or becomes irrelevant.</code></pre></div><h2><span>Alternative-cause agent</span></h2><div><pre dir="ltr"><code>Assume the observed behavior is real but the proposed causal
mechanism is wrong.

Generate competing explanations that could produce the same
observed behavior.</code></pre></div><h2><span>Boundary agent</span></h2><div><pre dir="ltr"><code>Determine the narrowest conditions under which the hypothesis
could reasonably hold.

Identify actors, contexts, workflows, or constraints to which the
hypothesis should not be generalized.</code></pre></div><hr><h1><span>20. Contradiction synthesizer</span></h1><p><span>Output:</span></p><div><pre dir="ltr"><code>{
  "hypothesis_id": "H014",

  "strongest_support": [],
  "strongest_challenges": [],

  "alternative_mechanisms": [],
  "boundary_conditions": [],
  "existing_solution_cases": [],

  "unresolved_questions": [],

  "recommended_revision": "...",

  "human_validation_priority": "HIGH"
}</code></pre></div><p><span>The synthesizer cannot declare:</span></p><div><pre dir="ltr"><code>TRUE
FALSE
PROVEN
LIKELY TRUE</code></pre></div><p><span>Its task is hypothesis refinement.</span></p><hr><h1><span>21. Evidence graph</span></h1><p><span>Represent reasoning explicitly.</span></p><div><pre dir="ltr"><code>                       H14
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
       SUPPORT       CHALLENGE    ALTERNATIVE
          │             │             │
        OBS23         OBS48         ALT03
        OBS31         INC02         ALT07
        OBS54         CTX04</code></pre></div><p><span>Edge schema:</span></p><div><pre dir="ltr"><code>{
  "source_id": "OBS23",
  "target_id": "H14",
  "relationship": "SUPPORTS",
  "strength": "MODERATE",
  "generated_by": "EXTRACTOR_V3"
}</code></pre></div><p><span>This enables researchers to inspect rather than trust the synthesis.</span></p><hr><h1><span>22. Research-priority score</span></h1><p><span>Do not call it “confidence.”</span></p><p><span>Define:</span></p><span data-math-source="RPS =
w_nN +
w_bB +
w_cC +
w_rR +
w_gG +
w_tT +
w_iI" data-math-display="true">\[
RPS =
w_nN +
w_bB +
w_cC +
w_rR +
w_gG +
w_tT +
w_iI
\]</span><p><span>where:</span></p><ul><li><span data-math-source="N" data-math-display="false">\(N\)</span><span> = novelty;</span></li><li><span data-math-source="B" data-math-display="false">\(B\)</span><span> = behavioral specificity;</span></li><li><span data-math-source="C" data-math-display="false">\(C\)</span><span> = cross-context recurrence;</span></li><li><span data-math-source="R" data-math-display="false">\(R\)</span><span> = resilience to counterarguments;</span></li><li><span data-math-source="G" data-math-display="false">\(G\)</span><span> = existing-solution gap;</span></li><li><span data-math-source="T" data-math-display="false">\(T\)</span><span> = testability;</span></li><li><span data-math-source="I" data-math-display="false">\(I\)</span><span> = expected decision information value.</span></li></ul><p><span>For MVP use equal weights unless the team has empirical justification otherwise.</span></p><p><span>The UI must label:</span></p><blockquote><p><strong><span>Human Research Priority</span></strong></p></blockquote><p><span>not:</span></p><blockquote><p><span>Confidence / probability.</span></p></blockquote><hr><h1><span>23. Bias auditor</span></h1><p><span>Run after adversarial analysis.</span></p><p><span>Output:</span></p><div><pre dir="ltr"><code>{
  "hypothesis_id": "H014",

  "demographic_dependency": "LOW",

  "flags": [],

  "stereotype_risk": "LOW",

  "unsupported_population_generalization": false,

  "recommended_rewrite": null
}</code></pre></div><p><span>Tests include:</span></p><h3><span>Attribute removal</span></h3><p><span>Remove demographic attributes and rerun reasoning.</span></p><h3><span>Attribute swap</span></h3><p><span>Where methodologically appropriate, swap an attribute while holding behavioral context fixed.</span></p><h3><span>Causal inspection</span></h3><p><span>Flag:</span></p><div><pre dir="ltr"><code>DEMOGRAPHIC ATTRIBUTE
        ↓
PREFERENCE / ABILITY / BEHAVIOR</code></pre></div><p><span>when no grounded mechanism exists.</span></p><p><span>FocusGen specifically warns that synthetic demographic conditioning can turn stereotypes into apparently individualized narratives and calls for formal auditing and validation. </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span></p><hr><h1><span>24. Model-dependence test</span></h1><p><span>Phase 2:</span></p><p><span>For top hypotheses, rerun:</span></p><div><pre dir="ltr"><code>Model family A
Model family B
Model family C</code></pre></div><p><span>Compare semantic hypothesis sets.</span></p><p><span>Define:</span></p><span data-math-source="Stability(H)=\frac{\text{independent model families recovering H}}{\text{families tested}}" data-math-display="true">\[
Stability(H)=\frac{\text{independent model families recovering H}}{\text{families tested}}
\]</span><p><span>But expose this as:</span></p><blockquote><p><span>Cross-model stability</span></p></blockquote><p><span>not:</span></p><blockquote><p><span>Human validity.</span></p></blockquote><p><span>High model stability can still reflect shared training-data bias.</span></p><hr><h1><span>25. API specification</span></h1><p><span>Core endpoints:</span></p><div><pre dir="ltr"><code>POST   /v1/studies
GET    /v1/studies/{id}

POST   /v1/studies/{id}/brief/validate

POST   /v1/studies/{id}/cohort
GET    /v1/studies/{id}/personas

POST   /v1/studies/{id}/interviews/run
GET    /v1/interviews/{id}

POST   /v1/studies/{id}/extract
POST   /v1/studies/{id}/cluster
POST   /v1/studies/{id}/hypotheses

POST   /v1/hypotheses/{id}/challenge
GET    /v1/hypotheses/{id}/evidence

POST   /v1/studies/{id}/audit

GET    /v1/studies/{id}/research-queue

POST   /v1/hypotheses/{id}/human-validation
GET    /v1/studies/{id}/calibration</code></pre></div><hr><h1><span>26. Example API transaction</span></h1><h3><span>Request</span></h3><div><pre dir="ltr"><code>POST /v1/studies
{
  "domain": "B2B_SAAS",
  "target_actor": "SMB employee",
  "target_situation": "submitting business expenses",
  "problem_hypothesis": "Employees lose receipts",
  "discovery_goal": "Identify important problems surrounding expense submission",
  "market_context": "UK SMEs"
}</code></pre></div><h3><span>Response</span></h3><div><pre dir="ltr"><code>{
  "study_id": "STU_001",
  "status": "DRAFT",
  "next_action": "VALIDATE_BRIEF"
}</code></pre></div><hr><h1><span>27. Orchestration pseudocode</span></h1><div><pre dir="ltr"><code>async def execute_study(study_id):    brief = await normalize_brief(study_id)    coverage = await design_cohort(        brief=brief,        n=36    )    personas = await parallel_generate_personas(coverage)    personas = await audit_and_dedupe(personas)    interviews = await parallel_interview(        personas=personas,        brief=brief    )    observations = await extract_atomic_observations(interviews)    clusters = await cluster_observations(observations)    hypotheses = await generate_hypotheses(clusters)    followups = await structured_followup(        hypotheses,        personas    )    hypotheses = await update_evidence(        hypotheses,        followups    )    challenges = await parallel_adversarial_review(        hypotheses    )    audited = await bias_audit(        hypotheses,        challenges    )    queue = await prioritize_human_research(audited)    return queue</code></pre></div><div></div><p><span>All parallel functions require concurrency caps, retry policy, schema validation and idempotency keys.</span></p><hr><h1><span>28. Failure handling</span></h1><h3><span>Invalid structured output</span></h3><p><span>Retry:</span></p><ol start="1"><li><span>same model + schema-repair instruction;</span></li><li><span>same model with reduced context;</span></li><li><span>fallback model;</span></li><li><span>mark run failed.</span></li></ol><p><span>Never silently parse malformed outputs heuristically into evidence.</span></p><h3><span>Persona contradiction</span></h3><p><span>If persona contradicts a fixed profile property:</span></p><div><pre dir="ltr"><code>CONSISTENCY_FAILURE</code></pre></div><p><span>Retry the turn once with relevant persona state.</span></p><p><span>Persistent contradiction invalidates that interview.</span></p><h3><span>Interviewer leading question</span></h3><p><span>Run a lightweight post-generation validator before delivering each question.</span></p><p><span>If flagged:</span></p><div><pre dir="ltr"><code>REGENERATE_QUESTION</code></pre></div><h3><span>Empty/saturated cluster</span></h3><p><span>Do not force all observations into clusters.</span></p><p><span>Singletons can represent important edge cases.</span></p><hr><h1><span>29. Observability</span></h1><p><span>Dashboard:</span></p><div><pre dir="ltr"><code>Study success rate
Persona generation failure rate
Interview completion rate
Schema violation rate
Persona consistency failures
Average turns/interview

Token cost/study
Latency/study

Persona semantic diversity
Observation redundancy
Singleton rate
Hypotheses/study

Adversarial challenge density
Bias flags/study
Cross-model stability

Human validation precision
Novel validated insights
Synthetic Discovery Lift</code></pre></div><hr><h1><span>30. Cost controls</span></h1><p><span>Use high-capability models where behavioral reasoning matters.</span></p><p><span>Use smaller/cheaper models for:</span></p><ul><li><span>schema validation;</span></li><li><span>provenance classification;</span></li><li><span>straightforward extraction;</span></li><li><span>deduplication candidates.</span></li></ul><p><span>Cache:</span></p><ul><li><span>embeddings;</span></li><li><span>immutable persona profiles;</span></li><li><span>research brief transformations.</span></li></ul><p><span>Do not cache persona interview responses across studies.</span></p><p><span>A synthetic persona is an experimental configuration, not a reusable customer.</span></p><hr><h1><span>31. Security and privacy</span></h1><p><span>Phase 1 contains no proprietary customer data, simplifying deployment.</span></p><p><span>Still enforce:</span></p><ul><li><span>encrypted transport;</span></li><li><span>encrypted storage;</span></li><li><span>tenant isolation;</span></li><li><span>RBAC;</span></li><li><span>immutable audit logs;</span></li><li><span>model-provider data-retention configuration;</span></li><li><span>deletion workflows;</span></li><li><span>secrets management.</span></li></ul><p><span>When real interview data arrives in later phases, separate:</span></p><div><pre dir="ltr"><code>SYNTHETIC DATA
HUMAN RESEARCH DATA</code></pre></div><p><span>at both logical and storage layers.</span></p><p><span>Never allow generated synthetic biography to become attached to a real participant record.</span></p><hr><h1><span>32. Researcher-facing hypothesis object</span></h1><p><span>This should be the central UI primitive.</span></p><div><pre dir="ltr"><code>H14
────────────────────────────────────────────────────

HYPOTHESIS

When employees batch expense submissions for several days,
reconstructing transaction context may become difficult because
details about business purpose decay.

STATUS
Synthetic — not human validated

DISCOVERED FROM
8 independent synthetic contexts
5 behavioral configurations

SUPPORT
● delayed submissions
● batching behavior
● contextual reconstruction

CHALLENGES
● corporate cards automate capture
● some users annotate purchases immediately
● approval friction may be the actual bottleneck

ALTERNATIVE EXPLANATIONS
1. administrative interruption cost
2. manager approval delay
3. unclear expense policy

BOUNDARIES
Irregular out-of-pocket purchases
Likely weaker for card-integrated workflows

MODEL DEPENDENCE
Not tested

BIAS FLAGS
None detected

HUMAN RESEARCH PRIORITY
HIGH

WHY TEST?
Would change which expense-management problem the team
investigates next.

[Inspect evidence]   [Generate research questions]</code></pre></div><hr><h1><span>33. Human interview handoff</span></h1><p><span>The system converts H14 into neutral research questions.</span></p><p><span>It must </span><strong><span>not</span></strong><span> ask:</span></p><blockquote><p><span>Do you find it difficult to remember transaction details when you delay submitting expenses?</span></p></blockquote><p><span>Instead:</span></p><blockquote><p><span>Tell me about the last expense you submitted.</span></p></blockquote><p><span>Then:</span></p><blockquote><p><span>When did you make the purchase?</span></p></blockquote><blockquote><p><span>When did you submit it?</span></p></blockquote><blockquote><p><span>Walk me through what happened between those two moments.</span></p></blockquote><blockquote><p><span>What information did you need when submitting?</span></p></blockquote><blockquote><p><span>Where did that information come from?</span></p></blockquote><blockquote><p><span>Was anything difficult to reconstruct?</span></p></blockquote><blockquote><p><span>Tell me about an occasion when this process was particularly easy.</span></p></blockquote><p><span>That permits falsification.</span></p><hr><h1><span>34. Human-validation data model</span></h1><div><pre dir="ltr"><code>{
  "validation_id": "VAL_0021",
  "hypothesis_id": "H014",
  "participant_id": "ANON_H17",

  "classification": "PARTIALLY_SUPPORTED",

  "observed_situation": true,
  "observed_behavior": true,
  "observed_mechanism": false,
  "observed_consequence": true,

  "alternative_mechanism": "approval ambiguity",

  "researcher_notes": "...",

  "evidence_refs": []
}</code></pre></div><p><span>This is more useful than a binary confirmation field because a synthetic hypothesis may identify the correct behavior but the wrong causal mechanism.</span></p><hr><h1><span>35. Calibration layer</span></h1><p><span>After enough human studies accumulate, calculate performance separately for:</span></p><ul><li><span>product category;</span></li><li><span>research question type;</span></li><li><span>hypothesis type;</span></li><li><span>model version;</span></li><li><span>persona archetype;</span></li><li><span>synthetic recurrence;</span></li><li><span>adversarial resilience.</span></li></ul><p><span>For example:</span></p><div><pre dir="ltr"><code>                     Human validation
Synthetic class      Supported  Partial  Contradicted
------------------------------------------------------
Workflow friction       ...       ...        ...
Emotional job           ...       ...        ...
Switching barrier       ...       ...        ...
Social job              ...       ...        ...
Edge case                ...       ...        ...</code></pre></div><p><span>Only then should the organization consider assigning empirical predictive meaning to particular synthetic signals.</span></p><p><span>The supplied research reinforces this requirement: FocusGen explicitly calls for calibration against real samples and notes that results must be re-established as underlying models change. </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span></p><hr><h1><span>36. Experiment design for the MVP</span></h1><p><span>The TDS should ship with its own validation experiment.</span></p><h3><span>Four arms</span></h3><div><pre dir="ltr"><code>A — Human product team
B — Product team + generic LLM
C — Synthetic JTBD Panel
D — Synthetic JTBD + Adversarial Panel</code></pre></div><p><span>All receive identical discovery briefs.</span></p><p><span>Do this across approximately 10 projects spanning:</span></p><div><pre dir="ltr"><code>B2C digital
B2B SaaS
Physical product</code></pre></div><p><span>Pool all generated hypotheses.</span></p><p><span>Blind the source.</span></p><p><span>Deduplicate them.</span></p><p><span>Then test the resulting hypothesis pool in real customer interviews.</span></p><hr><h1><span>37. Ground-truth evaluation</span></h1>

## Human Validation Scoring

For every synthetic hypothesis \(H_i\), assign a validation score \(V_i\) based on subsequent human research:

| Human Validation Outcome | \(V_i\) |
|---|---:|
| Human-supported | 1.0 |
| Partially supported | 0.5 |
| Not observed | 0 |
| Contradicted | -1.0 |

The validation score is defined as:

$$
V_i =
\begin{cases}
1 & \text{human-supported} \\
0.5 & \text{partially supported} \\
0 & \text{not observed} \\
-1 & \text{contradicted}
\end{cases}
$$

> **Methodological note:** These weights are a proposed implementation convention, not values established by the underlying research. The scoring rule should be preregistered before evaluating the MVP so that weights cannot be changed after observing the results.

### Primary Outcome: Novel Validated Discovery

The primary outcome measures the amount of **novel insight generated by a discovery method that subsequently receives human support**.

For hypothesis \(H_i\), let:

- \(V_i\) = human-validation score
- \(Novel_i\) = indicator or predefined score representing whether the hypothesis is novel relative to the baseline discovery process

Then:

$$
\text{NovelValidatedDiscovery} =
\sum_i V_i \times Novel_i
$$

### Experimental Comparison

Compare `NovelValidatedDiscovery` across the four experimental conditions:

| Arm | Discovery Method |
|---|---|
| **A** | Human product/UX team |
| **B** | Product/UX team + generic LLM |
| **C** | Synthetic JTBD Interview Panel |
| **D** | Synthetic JTBD Interview Panel + Adversarial Panel |

The comparison tests whether synthetic-persona workflows generate **incremental, human-validated discoveries** beyond conventional product discovery and generic LLM assistance.

### Interpretation

A higher `NovelValidatedDiscovery` score means that a method generated more novel hypotheses that were subsequently supported by human research.

It should **not** be interpreted as:

- the probability that a synthetic hypothesis is true;
- customer prevalence;
- product-market fit;
- the accuracy of an individual synthetic persona; or
- evidence that synthetic participants can replace human research.

The metric evaluates the **discovery utility of the research method**, with human research remaining the external validation layer.

<hr><h1><span>38. Acceptance gates</span></h1><h3><span>Gate 1 — Technical reliability</span></h3><p><span>Require:</span></p><ul><li><span>≥95% successful pipeline completion;</span></li><li><span>≥99% structured-output validity after retry;</span></li><li><span>100% evidence provenance;</span></li><li><span>100% model/prompt version capture;</span></li><li><span>no untraceable final hypothesis.</span></li></ul><h3><span>Gate 2 — Discovery utility</span></h3><p><span>D must outperform B on:</span></p><p><strong><span>human-validated novel insights per researcher-hour.</span></strong></p><p><span>This is the key comparison.</span></p><p><span>Synthetic personas need to outperform </span><strong><span>generic AI-assisted research</span></strong><span>, not merely unaided humans.</span></p><h3><span>Gate 3 — Adversarial value</span></h3><p><span>D should outperform C on at least one of:</span></p><ul><li><span>fewer human-contradicted hypotheses;</span></li><li><span>narrower/better boundary conditions;</span></li><li><span>more alternative mechanisms identified;</span></li><li><span>higher human-validation precision.</span></li></ul><p><span>Otherwise the adversarial subsystem is complexity without demonstrated value.</span></p><h3><span>Gate 4 — Safety</span></h3><p><span>Require:</span></p><ul><li><span>no synthetic percentages presented as population estimates;</span></li><li><span>all demographic-dependent findings flagged;</span></li><li><span>synthetic status visible on every finding;</span></li><li><span>no human-validation state inferred from synthetic evidence.</span></li></ul><hr><h1><span>39. Recommended repository structure</span></h1><div><pre dir="ltr"><code>synthetic-discovery/
│
├── apps/
│   ├── web/
│   └── api/
│
├── services/
│   ├── orchestrator/
│   ├── llm_gateway/
│   ├── persona/
│   ├── interview/
│   ├── extraction/
│   ├── clustering/
│   ├── adversarial/
│   ├── audit/
│   └── calibration/
│
├── prompts/
│   ├── brief/
│   ├── cohort/
│   ├── persona/
│   ├── interviewer/
│   ├── extractor/
│   ├── hypothesis/
│   ├── adversarial/
│   └── audit/
│
├── schemas/
│   ├── persona.json
│   ├── observation.json
│   ├── hypothesis.json
│   └── validation.json
│
├── evaluation/
│   ├── fixtures/
│   ├── synthetic_tests/
│   ├── human_validation/
│   └── benchmarks/
│
├── migrations/
│
└── docs/
    ├── methodology.md
    ├── epistemic_policy.md
    └── experiment_protocol.md</code></pre></div><p><span>Prompts are versioned source code.</span></p><p><span>Changing a production prompt requires:</span></p><div><pre dir="ltr"><code>pull request
→ evaluation suite
→ version increment
→ experiment comparison
→ deployment</code></pre></div><hr><h1><span>40. Definition of done</span></h1><p><span>The MVP is </span><strong><span>not done</span></strong><span> when it can produce convincing synthetic interviews.</span></p><p><span>It is done when an engineer can take:</span></p><div><pre dir="ltr"><code>Research brief</code></pre></div><p><span>and reliably produce:</span></p><div><pre dir="ltr"><code>Behavioral possibility space
        ↓
Independent synthetic episodes
        ↓
Atomic observations
        ↓
JTBD/problem hypotheses
        ↓
Counterexamples
        ↓
Alternative causal mechanisms
        ↓
Boundary conditions
        ↓
Bias/provenance audit
        ↓
Prioritized human research questions
        ↓
Human-validation results
        ↓
Calibration metrics</code></pre></div><p><span>with complete traceability from every conclusion back to its generated source and forward to its human-validation state.</span></p><p><span>The crucial engineering principle is therefore </span><strong><span>separation of epistemic layers</span></strong><span>:</span></p><blockquote><p><strong><span>Simulation generates possibilities. Adversarial analysis tests internal robustness. Humans establish external validity.</span></strong></p></blockquote><p><span>That is consistent with the evidence base supplied for this project. </span></p></body>