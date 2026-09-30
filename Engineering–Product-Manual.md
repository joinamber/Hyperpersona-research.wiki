<head></head><body><h1><span>Engineering–Product Manual</span></h1><h2><span>Synthetic JTBD Interview Panel + Adversarial Panel</span></h2><p><strong><span>Purpose:</span></strong><span> A build specification for Product, UX Research and Data Science teams using synthetic personas to accelerate </span><strong><span>early problem–solution discovery</span></strong><span> across B2C digital, B2B/SaaS and physical products.</span></p><p><strong><span>Phase 1 assumption:</span></strong><span> no proprietary customer data.</span></p><p><strong><span>Decision boundary:</span></strong><span> the system generates and stress-tests </span><strong><span>research hypotheses</span></strong><span>. It does </span><strong><span>not</span></strong><span> estimate market prevalence, purchase probability, TAM, PMF, or what demographic groups “believe.”</span></p><p><span>The architecture adapts three findings from the supplied research: parallel independent personas can expand the exploration space; open-ended elicitation generates greater diversity than imposing predefined dimensions; and synthetic outputs require subsequent human validation because persona faithfulness and population representativeness remain unresolved. </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span><span> </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span></p><hr><h1><span>1. Product definition</span></h1><h3><span>Input</span></h3><p><span>A researcher supplies:</span></p><ul><li><span>product/domain description;</span></li><li><span>target situation;</span></li><li><span>initial problem hypothesis, if one exists;</span></li><li><span>geography/market context;</span></li><li><span>known alternatives or workarounds;</span></li><li><span>discovery objective;</span></li><li><span>exclusions and constraints.</span></li></ul><p><span>Example:</span></p><blockquote><p><strong><span>Domain:</span></strong><span> expense management for SMBs</span><br><strong><span>Target situation:</span></strong><span> employees purchasing something for work and later claiming reimbursement</span><br><strong><span>Initial hypothesis:</span></strong><span> reimbursement is painful because employees lose receipts</span><br><strong><span>Market:</span></strong><span> UK SMEs, 20–200 employees</span><br><strong><span>Objective:</span></strong><span> discover important jobs, frictions and workarounds surrounding employee expenses.</span></p></blockquote><h3><span>Output</span></h3><p><span>The system returns a </span><strong><span>Problem Discovery Map</span></strong><span>, not a market-research report.</span></p><p><span>Every finding follows:</span></p><p><code dir="ltr">Situation → Trigger → Job → Current behaviour → Friction → Workaround → Desired outcome → Barrier → Counter-evidence</code></p><p><span>For example:</span></p><blockquote><p><strong><span>H-014</span></strong><br><span>When employees make irregular purchases away from their normal workplace, they may need to reconstruct transaction context later because expense approval requires information they did not capture at purchase time.</span></p><p><strong><span>Synthetic evidence:</span></strong><span> 11 independent scenarios</span><br><strong><span>Counter-evidence:</span></strong><span> 7 personas reported that card-linked systems remove most of the problem</span><br><strong><span>Status:</span></strong><span> Candidate hypothesis</span><br><strong><span>Human validation:</span></strong><span> Required</span></p></blockquote><p><span>This language is deliberate. Never output:</span></p><blockquote><p><span>“61% of SMB employees struggle with expense reporting.”</span></p></blockquote><p><span>Synthetic sample frequency is </span><strong><span>simulation frequency, not population prevalence</span></strong><span>.</span></p><hr><h1><span>2. System architecture</span></h1><p><span>The MVP should contain </span><strong><span>seven modules</span></strong><span>:</span></p><div><pre dir="ltr"><code>             ┌─────────────────────────┐
             │  1. RESEARCH BRIEF      │
             └────────────┬────────────┘
                          ↓
             ┌─────────────────────────┐
             │ 2. PERSONA GENERATOR    │
             │ behavioral/contextual   │
             └────────────┬────────────┘
                          ↓
             ┌─────────────────────────┐
             │ 3. JTBD INTERVIEWER     │
             │ open-ended discovery    │
             └────────────┬────────────┘
                          ↓
             ┌─────────────────────────┐
             │ 4. INSIGHT EXTRACTOR    │
             │ code + cluster + dedupe │
             └────────────┬────────────┘
                          ↓
             ┌─────────────────────────┐
             │ 5. ADVERSARIAL PANEL    │
             │ challenge / falsify     │
             └────────────┬────────────┘
                          ↓
             ┌─────────────────────────┐
             │ 6. EVIDENCE SYNTHESIS   │
             │ hypothesis registry     │
             └────────────┬────────────┘
                          ↓
             ┌─────────────────────────┐
             │ 7. HUMAN VALIDATION     │
             │ research hand-off       │
             └─────────────────────────┘</code></pre></div><p><span>Do </span><strong><span>not</span></strong><span> allow personas to see one another's responses during stages 2–4.</span></p><p><span>That independence matters. FocusGen uses a parallel-divergent architecture in which personas independently generate alternatives rather than converging around one artifact. </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span></p><hr><h1><span>3. Module 1 — Research Brief Compiler</span></h1><h3><span>Product objective</span></h3><p><span>Turn a potentially leading product-team question into a neutral research specification.</span></p><h3><span>Required schema</span></h3><div><pre dir="ltr"><code>{
  "research_id": "R001",
  "domain": "",
  "target_actor": "",
  "target_situation": "",
  "geography": "",
  "problem_hypothesis": "",
  "discovery_goal": "",
  "known_alternatives": [],
  "known_constraints": [],
  "excluded_topics": [],
  "research_questions": []
}</code></pre></div><h3><span>Research-question transformation</span></h3><p><span>Product teams often submit:</span></p><blockquote><p><span>Why do customers need an AI budgeting assistant?</span></p></blockquote><p><span>The compiler should flag this as presuppositional and transform it to:</span></p><blockquote><p><span>How do people currently manage budgeting decisions?</span></p></blockquote><p><span>Then probe:</span></p><blockquote><p><span>When does budgeting become difficult?</span><br><span>What happens immediately before that?</span><br><span>What do they currently do?</span><br><span>What works adequately already?</span><br><span>When do they abandon the task?</span><br><span>What outcomes matter?</span><br><span>Under what circumstances is no additional solution necessary?</span></p></blockquote><h3><span>Engineering requirement</span></h3><p><span>Run a </span><strong><span>leading-question detector</span></strong><span> before persona generation.</span></p><p><span>Flag terms such as:</span></p><ul><li><span>“need”</span></li><li><span>“would benefit”</span></li><li><span>“would use”</span></li><li><span>“would pay”</span></li><li><span>“prefer our”</span></li><li><span>“how useful”</span></li><li><span>“why is X frustrating”</span></li></ul><p><span>unless the research objective specifically requires them.</span></p><hr><h1><span>4. Module 2 — Behavioral Persona Generator</span></h1><p><span>This is one of the most important design decisions.</span></p><h2><span>Do not generate demographic stereotypes</span></h2><p><span>Bad persona:</span></p><blockquote><p><span>Sarah, 28, female, millennial, $55K income, likes technology.</span></p></blockquote><p><span>Better persona:</span></p><blockquote><p><span>An employee who makes infrequent business purchases, normally pays personally, submits expenses several weeks later, works partly away from the office, has previously had claims rejected, and prioritizes minimizing administrative work over rapid reimbursement.</span></p></blockquote><p><span>Social Simulacra explicitly notes the value of behavioral rather than demographic persona construction as a response to stereotyping concerns. </span><span><span><span>    Social_Simulacra_Creating_Popul…</span></span></span><span> FocusGen demonstrates the other side of the problem: demographic conditioning can generate surprising directions but can also reproduce stereotypical associations. </span><span><span><span>    FocusGen_Expanding_Visual_Desig…</span></span></span></p><h3><span>Persona schema</span></h3><p><span>Use approximately 8–12 orthogonal behavioral dimensions.</span></p><div><pre dir="ltr"><code>{
  "persona_id": "P017",

  "context": {
    "role_in_situation": "",
    "environment": "",
    "frequency_of_job": ""
  },

  "behavior": {
    "current_solution": "",
    "experience_level": "",
    "habit_strength": "",
    "switching_history": ""
  },

  "constraints": {
    "time": "",
    "money": "",
    "access": "",
    "authority": ""
  },

  "motivation": {
    "primary_goal": "",
    "competing_goal": "",
    "risk_orientation": ""
  },

  "history": {
    "recent_event": "",
    "previous_failure": "",
    "learned_workaround": ""
  }
}</code></pre></div><h3><span>Cohort construction</span></h3><p><span>For MVP:</span></p><p><strong><span>N = 36 personas per study.</span></strong></p><p><span>Use deliberate behavioral coverage rather than random character generation.</span></p><p><span>Suggested distribution:</span></p><div><div><div>
Behavioral archetype | N
-- | --
Frequent struggler | 5
Occasional struggler | 5
Satisfied incumbent user | 4
DIY/workaround user | 4
Expert/power user | 4
Recent switcher | 4
Abandoner | 3
Non-consumer | 3
Resource constrained | 2
Extreme/edge context | 2

</div></div></div><p><span>The first production milestone is therefore </span><strong><span>not “a synthetic focus group.”</span></strong></p><p><span>It is:</span></p><blockquote><p><strong><span>A hypothesis-generation engine with explicit provenance, adversarial falsification, and a human-validation feedback loop.</span></strong></p></blockquote><p><span>That framing is important technically and scientifically. The supplied studies support synthetic agents as mechanisms for widening an early exploration space and cheaply testing variations; they do not establish that synthetic personas faithfully represent individual people or demographic populations. </span></p></body>