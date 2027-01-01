# Mathematical Modeling DPF

**DocID:** `MMP` within **FPF Library**.

> Methods for constructing mathematical representations of a question, connecting unknown relations, observations and available actions, and revising the resulting models.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Version:** 22 November 2026
- **Status:** Eternal alpha: a growing language of general modeling methods.
- **License:** © 2026 Anatoly Levenchuk. Original framework text: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Cited sources retain their own terms.
- **Publication:** [FPF Library repository](https://github.com/ailev/FPF)

Find the question your model must answer in the Table of Contents. Check the Problem frame for fit and use the Solution. Consult a worked case for a difficult modeling choice or the checklist to test your result. The Readme connects methods through their results. The Architectural Reference explains their rationale and limits.

The code **MMP** names this DPF. Its numbers are stable pattern addresses; § shows position in this edition. References beginning MATH name patterns in [Mathematical Thinking (MATH)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-PRACTICE-DPF.md). References such as C.29 name patterns in [FPF](https://github.com/ailev/FPF/blob/main/FPF-Spec.md). Core also supplies the Method-development constructions cited by their PatternIDs, including C.39.RQ for criteria, C.32.MWA.PP for performance and provision, and B.1.5.CM for a Method whole. Open the cited publication when that contribution is needed. When using another version, revisit a conclusion if its cited operation or condition has changed.

To cite this edition: Anatoly Levenchuk, *Mathematical Modeling DPF*, [FPF Library repository](https://github.com/ailev/FPF). Include the version date shown above.

# Table of Contents

## Public units

| Unit | Title | Use |
| --- | --- | --- |
| Readme | [Mathematical Modeling - Readme](#mathematical-modeling---readme) | Start with the question, even before choosing variables. Follow how one modeling result supplies the next operation. |
| Architectural Reference | [Mathematical Modeling DPF Architectural Reference](#mathematical-modeling-dpf-architectural-reference) | Understand the connected methods, their rationale, sources and limits. |
| MMP.Reference:1 | [Problem frame - Make a mathematical question useful](#mmpreference1---problem-frame---make-a-mathematical-question-useful) |  |
| MMP.Reference:2 | [Problem and forces - Choose what the model must retain](#mmpreference2---problem-and-forces---choose-what-the-model-must-retain) |  |
| MMP.Reference:3 | [Solution - Connect the contributions the question needs](#mmpreference3---solution---connect-the-contributions-the-question-needs) |  |
| MMP.Reference:3.1 | [Form the first account and recover its interpretation](#mmpreference31---form-the-first-account-and-recover-its-interpretation) |  |
| MMP.Reference:3.2 | [Represent admissible objects and construct missing relations](#mmpreference32---represent-admissible-objects-and-construct-missing-relations) |  |
| MMP.Reference:3.3 | [Construct change and observation together when they interact](#mmpreference33---construct-change-and-observation-together-when-they-interact) |  |
| MMP.Reference:3.4 | [Turn uncertainty into a question about available action](#mmpreference34---turn-uncertainty-into-a-question-about-available-action) |  |
| MMP.Reference:3.5 | [Simplify, diagnose and revise for the required consequence](#mmpreference35---simplify-diagnose-and-revise-for-the-required-consequence) |  |
| MMP.Reference:3.6 | [Use the model-forming result across the Suite](#mmpreference36---use-the-model-forming-result-across-the-suite) |  |
| MMP.Reference:3.7 | [Constituent actions in ongoing work](#mmpreference37---constituent-actions-in-ongoing-work) |  |
| MMP.Reference:3.8 | [Compare or construct the way work is performed](#mmpreference38---compare-or-construct-the-way-work-is-performed) |  |
| MMP.Reference:4 | [Archetypal Grounding - A report, an instruction and a changed question](#mmpreference4---archetypal-grounding---a-report-an-instruction-and-a-changed-question) |  |
| MMP.Reference:4.1 | [A total is sufficient until the question changes](#mmpreference41---a-total-is-sufficient-until-the-question-changes) |  |
| MMP.Reference:5 | [Conformance Checklist - Can the result do its intended work?](#mmpreference5---conformance-checklist---can-the-result-do-its-intended-work) |  |
| MMP.Reference:6 | [Common Anti-Patterns and How to Avoid Them](#mmpreference6---common-anti-patterns-and-how-to-avoid-them) |  |
| MMP.Reference:7 | [Consequences, biases and limits](#mmpreference7---consequences-biases-and-limits) |  |
| MMP.Reference:8 | [Architectural Rationale - Organize by model-forming operations](#mmpreference8---architectural-rationale---organize-by-model-forming-operations) |  |
| MMP.Reference:9 | [Source use and currentness](#mmpreference9---source-use-and-currentness) |  |
| MMP.Reference:10 | [Relations to continued inquiry and work](#mmpreference10---relations-to-continued-inquiry-and-work) |  |

## A. Formulate the subject question

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [MMP.10 - Construct and Revise a Mathematical Constraint Formulation](#mmp10---construct-and-revise-a-mathematical-constraint-formulation) | Stable | objects; representation; domains; constraints; recovery; multiplicity; optimization. How can the objects and conditions of a working question be expressed so that mathematical answers still refer to the intended possibilities? | B.5.FM for initial formulation; MATH.1 and MATH.5 for construction and representation; C.29.1 for transferring results; MMP.11 for unknown relations. |
| 2 | [MMP.11 - Construct a Mathematical Model Family from Known Relations](#mmp11---construct-a-mathematical-model-family-from-known-relations) | Stable | unknown relation; family; grounded structure; parameterization; completeness; identifiability. How can an unknown contribution vary without losing known relations, and which remaining ambiguity changes the requested consequence? | MMP.10 for admissible representation; A.3.3.TR for state; C.16.IR for observation-based inference; C.28.MR for intervention; MMP.9 for reduction. |
| 3 | [MMP.8 - Formulate Information-Dependent Choices Mathematically](#mmp8---formulate-information-dependent-choices-mathematically) | Stable | available information; action; policy; decision timing; objective; conditional requirement; average performance. What can be chosen with information available in time, and which conditions must that choice satisfy? | MMP.7 for reports; A.3.3.TR for change; MMP.10 for constraints; MMP.22 for a mathematically constructed change and Core Method development for its wider working conditions. |
| 4 | [MMP.8.SD - Construct a Sequential Decision Model from Information and Consequences](#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) | Stable | sequential decision; sufficient state; belief; policy; transition; accumulated consequence; continuation. What information must a continuing instruction retain, and how do present choices affect later possibilities and results? | MMP.8 for available choices; A.3.3.PI for predictive state and belief; MMP.7 for records; CMP.3, CMP.5 and CMP.9 for policy computation. |

## B. Infer, distinguish and revise

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [MMP.7 - Construct a Probability Model of the Recorded Data](#mmp7---construct-a-probability-model-of-the-recorded-data) | Stable | observation; recorded data; selection; missing records; censoring; noise; probability law. What distribution does the recording procedure produce from the modeled possibilities? | C.16.IR for what an indication resolves. MMP.11 for unknown relations. MMP.13 for statistical inference and prediction. MMP.8 when the record informs a choice. |
| 2 | [MMP.12 - Formulate an Inverse Problem and Choose Whether and How to Use Regularization](#mmp12---formulate-an-inverse-problem-and-choose-whether-and-how-to-use-regularization) | Stable | inverse problem; identifiability; conditioning; regularization; restriction; penalty; target. Which unknowns can the records resolve, and what improvement and loss does a stable reconstruction introduce? | C.16.IR for compatible cases; MMP.11 and MMP.7 for the forward and recording relations; MMP.13 for inferential uncertainty; CMP for solving the formulated problem. |
| 3 | [MMP.13 - Infer Unknowns Statistically under a Stated Observation Model](#mmp13---infer-unknowns-statistically-under-a-stated-observation-model) | Stable | estimator; confidence coverage; prior; posterior; predictive uncertainty; dependence; target propagation. Which inferential construction supports the statement the receiver needs? | MMP.7 for the record law; MMP.12 and C.16.IR for ambiguity; CMP.8 and CMP.9 for numerical computation; MMP.14 and MMP.8 for prediction checks and decisions. |
| 4 | [MMP.14 - Find and Repair a Mathematical Model's Failed Predictions](#mmp14---find-and-repair-a-mathematical-models-failed-predictions) | Stable | model criticism; predictive comparison; residual; conditional response; selection; repair; held-out prediction. Which discrepancy changes the use, what assumption can repair it, and what consequence must be recalculated? | MMP.7, MMP.11 and MMP.13 for comparable predictions; B.5.RR for affected revision; CMP.8 and CMP.9 for numerical error; C.11.DUA for worthwhile further checking. |
| 5 | [MMP.15 - Identify an Intervention Effect from Available Data](#mmp15---identify-an-intervention-effect-from-available-data) | Stable | causal identification; intervention; adjustment; mediation; population transfer; support; partial identification. Which intervention consequence follows from the available laws and causal assumptions? | C.28.MR for intervention meaning; MMP.7 and MMP.13 for recording and estimation; C.16.IR for compatible possibilities; MMP.16 for worthwhile distinguishing observations. |
| 6 | [MMP.19 - Construct and Bound a Mathematical Counterfactual Comparison under a Causal Model](#mmp19---construct-and-bound-a-mathematical-counterfactual-comparison-under-a-causal-model) | Stable | counterfactual; same case; factual inference; common input; joint response; pathway; bounds. What would happen to the same case under another action, and what does the available information determine? | C.28.MR for changed mechanisms; MMP.7 and MMP.13 for factual records and inference; MMP.15 for identification; MMP.10 and MMP.16 for bounds and useful observations. |
| 7 | [MMP.16 - Design Observations to Separate Mathematical Model Alternatives](#mmp16---design-observations-to-separate-mathematical-model-alternatives) | Stable | observation design; discrimination; nuisance; recording law; value of information; feasible design. Which obtainable observation separates a consequential ambiguity, and can its benefit repay its burden? Which tests will suffice if I can send only a short report (§4.5.1)? | MMP.11 for model alternatives. MMP.12 for remaining ambiguity or bounds. MMP.7 for predicted record laws. MMP.13 for inference. MMP.8 and MMP.8.SD for decisions. C.11.DUA for worthwhile further work. Subject methods for realization. |

## C. Change the model while retaining its use

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [MMP.9 - Derive a Reduced Mathematical Model of State Evolution](#mmp9---derive-a-reduced-mathematical-model-of-state-evolution) | Stable | reduction; hidden state; closure; memory; approximation; error; sufficient bound. What contribution is left by eliminated detail, and which replacement preserves the consequence needed? | A.3.3.TR for evolution; C.29.1 for preserved structure; MMP.11 for a replacement family; B.5.RR for affected revision. |
| 2 | [MMP.17 - Construct a Surrogate for Selected Model Responses](#mmp17---construct-a-surrogate-for-selected-model-responses) | Stable | surrogate; selected response; input region; approximation; correction; tail; refinement. Which cheaper construction can supply the model response the next operation needs? | MMP.11 for retained structure; CMP.7 and CMP.6 for learning and updates; MMP.14 for consequential mismatch; MMP.18 for coupled use. |
| 3 | [MMP.18 - Couple Models with Compatible Exchanges and Scales](#mmp18---couple-models-with-compatible-exchanges-and-scales) | Stable | coupling; interface; scale; conservation; closure; shared uncertainty; double counting. How can component models exchange quantities and information without changing the required joint answer? | A.3.3.TR and MMP.10 for joint conditions; MATH.18 for retained consequences; MMP.9 and MMP.17 for missing contributions; CMP.8 and CMP.14 for interacting computation. |
| 4 | [MMP.20 - Obtain a Computable Continuation When Physical Constraints Change](#mmp20---obtain-a-computable-continuation-when-physical-constraints-change) | Stable | multimode DAE; changing constraints; consistent initialization; hot restart; mode-change array; impulse; event. How can a composed physical model continue when its active equations change? | MMP.18 for a joint model; A.3.3.TR for events and continuation; C.29.2 for effective computation; CMP.8 for numerical approximation; subject laws for the transition. |

## D. Compare and construct ways of working mathematically

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [MMP.21 - Compare Interacting Operations through Mathematical Models](#mmp21---compare-interacting-operations-through-mathematical-models) | Stable | order; interaction; shared capacity; retained observation; composition; schedule; counterexample. Which arrangement preserves the receiving result, and what do its joint constraints permit? | MMP.10 for formulation; MMP.18 for exchanges; MATH.17 and MATH.18 for operations and preservation; C.32.MWA.PP for the practical comparison. |
| 2 | [MMP.22 - Construct a Way of Working through Mathematical Transformation](#mmp22---construct-a-way-of-working-through-mathematical-transformation) | Stable | mathematical redesign; factorization; reordering; shared preparation; dependence; reusable rule. Could we do without an expensive step? How can we realise the gain from a mathematical transformation in this work? | MATH.17 and MATH.18 for transformation; MMP.21 for comparison; C.39.RQ and C.32.MWA.PP for criteria and practical arrangements; A.3.1.MV for a Method variant. |

## Links from earlier editions

### “MMP.10:4.3 - Derive structural conditions and translate requirements”

In this edition, [derive the rules for assignments and express the constraints on the objects](#mmp1043---derive-the-rules-for-assignments-and-express-the-constraints-on-the-objects).

### “MMP.10:4.5 - Revise the formulation from the changed requirement”

In this edition, [revisit the formulation when the work or the question changes](#mmp1045---revise-the-formulation-when-the-work-or-the-question-changes).

# Mathematical Modeling - Readme

## Practical entries

Bring the question you need a model to answer. It may concern an unexplained observation, a proposed intervention, a design, a prediction or the way work is performed. A useful result can be a relation that makes calculation possible, a conditional answer, a reason to reject a proposal or a more precise question.

The methods in this language work together through the results they produce. A formulation says which possibilities the model admits. An observation model says which records those possibilities can produce. Recovery and inference determine what can be learned from those records. An information-dependent choice uses the resulting distinctions only when they are available in time. A failed prediction can send the work back to the observing procedure, a model relation or the calculation.

Enter where the difficulty occurs and reuse results you already have. If the question is not yet mathematical, FPF B.5.FM helps choose participants and propose relations; B.5.TU helps interpret an unfamiliar theory. C.29 connects the construction with what it represents. For example, a cart's total distance does not determine its final position. Signed displacements and a starting position answer that question on a straight path; a question about visits along the way needs further information. Once the needed objects are recognizable, MMP.10 expresses their constraints; MMP.11 constructs a family when a relation remains unknown.

Use an adequate model, theorem or argument where its premises hold. Which choices remain yours? [Choose what to represent](#mmpreference31---form-the-first-account-and-recover-its-interpretation) by what the recipient must explain, produce or do. Derive what the model lets you obtain. Vary an admissible condition to look for a missing distinction if needed. To examine your own initial choices, try the exercise before consulting a worked construction.

You can ask an assisting agent: “Explain the result and give feedback in the language of my work, without framework jargon.”


If the active constraints of a coupled physical model change, check whether the state reached at the event satisfies the new equations. When the continuation is in doubt, use [MMP.20](#mmp20---obtain-a-computable-continuation-when-physical-constraints-change). Start with the old and new equations and the values inherited at the event. Obtain a consistent next state and computable segment, or identify what prevents continuation, such as a missing law or incompatible constraints. Its circuit and rope examples include executable code and show what changes when the impact law or event changes.

### MMP-OBSERVATION-TO-ACTION - Turn an observing model into a workable instruction

- **Situation:** A proposed way of working includes an observation followed by a decision, but their combined benefit is unclear.
- **Question:** What instruction can use that report, and which change to the work is worth making?
- **First useful result or blocker:** An instruction with its required information, timing and supported performance, or a contribution still needed before it can be used.
- **Start with:** [MMP.8](#mmp8---formulate-information-dependent-choices-mathematically) to formulate the choice; [MMP.7](#mmp7---construct-a-probability-model-of-the-recorded-data) when its reporting law is missing; B.1.5.CM when the observing and acting methods must be combined or changed.
- **Stop or return:** Use a sufficient instruction. A changed recording procedure reopens the observation model; changed timing, allowed choices or success requirements reopen the decision. Use C.11.DUA when the benefit of further inquiry is uncertain.

#### Worked connection for MMP-OBSERVATION-TO-ACTION

**Who should get a scarce resource?** In [MMP.8 §5.2](#mmp852---decide-which-participant-gets-a-scarce-resource) exactly one of two requests needs it. A report tells us which, with errors. The channel used is unknown. For each request in need, average the reporting probabilities across channels using the channel frequencies for that request (MMP.7). Compare the available instructions using only reports that arrive in time. For average success, use the request frequencies where they can change the comparison. A fixed allocation can win on average and fail one request every time.

Use [FPF B.1.5.CM](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b15cm---construct-and-qualify-a-composite-method) §4.1 to check how observation and action fit together. Who can receive the report and act in time? Here even a fixed allocation requires a prior report. Where permitted, compare acting directly. Weigh the improvement against the cost of obtaining the report (C.11.DUA). If observing changes the situation, derive the changed reporting and outcome laws first (C.28.MR).

### MMP-RECORDS-TO-ANSWER - Reach a usable conclusion from incomplete and noisy records

- **Situation:** A fitted model produces an answer, but ambiguity in the unknowns or in the observing procedure may change what that answer supports.
- **Question:** Which conclusion do the records warrant, and what must be revised when a consequential assumption fails?
- **First useful result or blocker:** A conclusion warranted by the records for the intended use. This can be an estimate of a determined target, a bound sufficient for the decision despite ambiguity, or a difference the available records leave unresolved.
- **Start with:** [MMP.7](#mmp7---construct-a-probability-model-of-the-recorded-data) for the record law, [MMP.12](#mmp12---formulate-an-inverse-problem-and-choose-whether-and-how-to-use-regularization) for recovery and ambiguity, [MMP.13](#mmp13---infer-unknowns-statistically-under-a-stated-observation-model) for inference, and [MMP.14](#mmp14---find-and-repair-a-mathematical-models-failed-predictions) when a prediction needs repair.
- **Stop or return:** Use a sufficient result under its stated assumptions. Make any required checks. Consider further observations or diagnostics if they could change the warranted conclusion, its grounds or its use. A changed target, recording rule or dependence returns to the contribution it affects.

#### Worked connection for MMP-RECORDS-TO-ANSWER

**1. Construct what can be observed.** Suppose two nonnegative contributions, u and v, produce only a total T=u+v in a measuring procedure. The task is to determine whether T is below 10.5 in the stated units. Initially the measuring practice supplies the model y_i=T+e_i for nine complete readings, with independent normally distributed errors of mean zero and known standard deviation 3. Their observed mean is 8.

MMP.7 turns that account into the joint law of what the measuring procedure records. A change of sampling plan would change the calculation. If the procedure samples independent readings until it has enough in range and supplies only those values, use the included-reading law. If it makes nine known attempts and retains four values plus five out-of-range indications, those indications also bear on T. Include the counts or flags and the reporting rule. An unexplained blank may have another cause. MMP.11 is needed earlier if the relation between the unknowns and the observations has yet to be constructed.

**2. Ask what the law can distinguish.** MMP.12 examines changes that leave the law of all possible records unchanged. Replacing (u,v) by (u+h,v-h), while both remain nonnegative, leaves T and the record law unchanged. No increase in the number of these total readings identifies the two contributions separately. Under the original plan, different totals give different expected readings. T remains identifiable, so its estimation need not wait for that unresolved decomposition. A question about u alone would require a restriction, another observation relation or a sufficient bound.

**3. Construct the claim needed for the decision.** Return to the original nine complete readings. Under their stated law, MMP.13 gives a standard deviation of 3/sqrt(9)=1 for the sample mean. The rule “mean plus or minus 2” has about 95.45% repeated-sampling coverage for T. Applied here it gives [6,10]. Its upper end is below 10.5. Whether the interval warrants acting depends on the consequences of a wrong answer and the uncertainty the recipient accepts. Authority to act is a separate condition. The confidence level describes the rule across repetitions, not a posterior probability for this realized interval.

This inference uses the total that MMP.12 found recoverable and the dependence assumptions that MMP.7 made explicit. A different requested claim, such as a posterior probability or the distribution of the next reading, needs the corresponding MMP.13 construction. A regularized split of u and v supplies neither of those claims.

**4. Recalculate after the observation premise changes.** An existing calibration investigation now establishes that all nine readings can share an unknown offset b, with |b|≤2. The measuring practice supplies this bound; a residual plot alone would not establish it. This changes the relation used by MMP.7 to y_i=T+b+e_i.

MMP.12 now exposes ambiguity between T and b. MMP.13 retains the interval for T+b and expands it over the admitted b values, giving [4,12] for T with at least the earlier coverage for each fixed admissible offset. The former threshold conclusion no longer follows. More repeated readings reduce the independent noise but do not determine b. A useful next move is a sufficient existing calibration bound, a qualified narrower answer or a different observation when its benefit warrants the work.

**5. Return to the question that will consume the result.** If an action must be selected despite the remaining uncertainty, MMP.8 formulates that choice using the information available when the action must be chosen. If the question concerns changing the mechanism, FPF C.28 and C.28.MR identify the causal question and replacement: observing a variable at a value differs from forcing it to that value. MMP.15 then determines whether the available laws and causal assumptions identify the requested intervention consequence. An observational fit alone cannot supply that inference. If the original inferential answer is sufficient, the connection ends there.

If instead a consequential difference between predicted and observed records is the unresolved difficulty, MMP.14 compares them under the modeled conditions and helps locate the contribution to repair. A supplied change of premise, as in step 4, can return to the affected construction without that additional diagnosis.

The same joins support other observing procedures. Their general contribution is carrying a model's remaining ambiguity into the inference and its receiving use, then revising only the affected construction when an assumption changes.

### MMP-SUFFICIENT-ANSWER - Answer the working question before reconstructing every detail

- **Situation:** A model omits internal distinctions, and reconstructing them may cost more than the requested answer needs.
- **Question:** Which consequences are shared by the remaining possibilities, and do they already decide the question?
- **First useful result or blocker:** The conclusion supported despite the omitted detail, or the remaining possibilities that lead to different answers. In the example below, the question asks whether a total falls below a threshold.
- **Start with:** [MMP.9](#mmp9---derive-a-reduced-mathematical-model-of-state-evolution) for lost evolution information; [MATH.20](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-PRACTICE-DPF.md#math20---bound-a-mathematical-unknown-by-comparable-constructions) for bounds; FPF C.29 for subject interpretation and C.11.DUA when further inquiry is a live choice.
- **Stop or return:** Use a settled answer under the supplied premises. A changed threshold, observation, law or time horizon returns to the affected comparison.

#### Worked connection for MMP-SUFFICIENT-ANSWER

**1. Make the receiving question specific.** A supplied account has two nonnegative populations with laws x'=-x and y'=-2y, where time uses the unit in which these rates are stated. The initial total is 1, but its split is unknown. Is the total remaining at time 3 below 0.1? This case starts with those laws; establishing a physical or other subject law is a different contribution.

**2. Recover the omitted contribution.** With z=x+y, MMP.9 gives z'=-x-2y. The same z=1 can have derivative -1 or -2, so the current total alone does not determine its rate of change. This result identifies the missing distinction and supplies alternatives for a bounding calculation.

**3. Derive an answer shared by those alternatives.** Put x(0)=a and y(0)=1-a, with 0≤a≤1. The equations give `z(t)=a*exp(-t)+(1-a)*exp(-2t)`. MATH.20 uses this convex combination to derive exp(-2t)≤z(t)≤exp(-t) for t≥0. At time 3, exp(-3)<0.05<0.1. The upper bound settles the question for every initial split. No estimate of a is needed for this answer.

**4. Return the consequence to the work.** C.29 asks what the populations, rates, total and threshold represent and which assumptions permit the interpretation. Under the supplied account, the condition is satisfied at time 3. For an actual population, establish which groups the initial total covers, at what time and on what scale. If it comes from a sample, check which members could have been included and how the estimate was obtained. Check what enters and leaves each group, including transfers. Establish that the decay laws and time unit fit. If the initial one means the entire starting population, compare the bound with a threshold on that same fraction.

**5. Reopen what changes the answer.** Suppose the next question is whether z(1)<0.2. The bounds straddle 0.2. The same formula reduces the decision to a<(0.2-exp(-2))/(exp(-1)-exp(-2)), approximately 0.278. An available bound on a may settle this. Obtaining more about a is useful when it can change the decision enough to justify its cost; C.11.DUA helps make that choice. Changed evolution laws instead return to step 2, since the old enclosure may fail.

To apply the bound to another population or physical decay process, establish the same laws and interpretation. You can reuse the reasoning more widely. Find the distinction lost in reduction, bound its effects and compare the bound with what the recipient needs.

### MMP-INTERVENTION-AND-INFORMATION - Decide whether an observation will improve the next action

- **Situation:** Several actions have different consequences in circumstances that the current record does not fully distinguish.
- **Question:** What can the available data establish about those actions, and is another observation worth obtaining before acting? When the observation supplies a training label, which request and continuation improve the rule's further use enough to justify their cost?
- **First useful result or blocker:** A justified action comparison and an instruction for acting now or after an observation, or an assumption, distinction or timing condition still needed.
- **Start with:** [MMP.15](#mmp15---identify-an-intervention-effect-from-available-data) if the intervention effects still need identifying. For a training label, check [how the rule will use the answer](#obtain-labels-for-a-rule-that-will-be-used-on-further-cases). Use [MMP.16](#mmp16---design-observations-to-separate-mathematical-model-alternatives) to compare obtainable information; [MMP.8.SD](#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) when observing and acting form successive choices.
- **Stop or return:** Use the sufficient existing instruction when further information cannot repay its burden. A changed recording law, effect of observing or available action reopens the affected construction.

#### Worked connection for MMP-INTERVENTION-AND-INFORMATION

**1. Establish what the actions would do.** Estimate how long recovery would take under each procedure in each failure mode. To use the means in [MMP.16 §5.2](#mmp1652---a-useful-signal-is-still-too-costly), suppose earlier randomized work covers both procedures in each mode, with consistent versions, no interference and conditional means that transfer to this service (MMP.15). The example stipulates population means. Finite estimates need an uncertainty account (MMP.13).

**2. Construct the instruction.** For each possible report, multiply the current probability of each failure mode by the chance of that report in that mode (MMP.7). Divide each product by the sum of the products to [update the mode probabilities](#mmp1344---construct-a-posterior-when-conditional-probability-is-needed). Here the report arrives in time, leaves the mode and interventions unchanged and tells us nothing further about losses within a mode. With no later choices, select the lower conditional mean after each report. Before deciding to test, average these losses over the reports (MMP.8.SD). In MMP.16 §5.2, B after a positive report and A after a negative one save 0.6 hours on average over B alone. Test if it takes 0.2 hours. Skip it at 0.7. Check who can test and act in time (C.32.MWA.PP).

**3. Follow a change to the decisions it affects.** If both modes produce a positive report half the time, neither report changes the choice. Use B directly. If the report comes too late, use the information available when the response is due. If testing changes the failure mode or consequences, model that change first.

**4. Recover the comparison if the question changes.** A later inquiry may ask which cases would have benefited from the other response, rather than which response minimizes future expected loss. [MMP.19](#mmp19---construct-and-bound-a-mathematical-counterfactual-comparison-under-a-causal-model) constructs the relation between a case's alternative responses. For an observed case, MMP.7 and MMP.13 first recover what its factual record implies about the underlying conditions; C.28.MR then changes the mechanism while retaining that case information.

Check what the available laws determine. In MMP.19:5.2, two models have the same success probability for each action and give every action–outcome pair the same probability under fair random assignment. Yet for a case observed to succeed under action 1, they give different probabilities of success under action 0. MMP.19 returns that ambiguity; a feasible observation is considered through MMP.16 only if it could resolve a useful distinction. Returning to the future expected-outcome criterion can make the unresolved same-case relation irrelevant. When the expected outcomes already settle the choice, no such inquiry is needed for it.

The connection can stop at a sufficient existing choice. The needed comparison determines whether to construct a report, a continuing instruction or a same-case counterfactual.


#### Obtain labels for a rule that will be used on further cases

The next action can be another query rather than the final subject action. Use this branch when examples are available without their labels and obtaining a label can improve a rule used on further cases. The result is a policy: which label to request now, what to do with each possible answer, when to request another, and what rule to use when questioning ends. Use an adequate existing rule without further labeling when it already serves the receiving work.

**Construct the query and its consequence together.** First name the cases on which the rule will be used, the response it must give and the loss of a wrong response. A query that reveals much about a rare case can be less useful than a less uncertain query that changes many consequential predictions. Learning a rule and estimating the accuracy of a fixed rule are also different purposes; the same selected labels need not serve both.

Recover what is observable before asking. In a pool, the unlabeled cases are already available; in a stream, rejecting a case may lose the opportunity to label it. A synthesized input may be uninterpretable or impossible to label with the available source. Specify the available answer, its reliability and delay, and the full cost of requesting it, including preparation and waiting. If asking changes the object, include that transition as in the diagnostic connection above.

[CMP.7](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp7---construct-a-learner-from-examples-and-feedback) supplies an effective procedure for obtaining and updating the rule from examples. MMP.16 then compares requests through what that procedure and the receiving use would obtain. Establish which labels will be learned from ordinary use before the next decision. For each affordable query, model its possible answers and update the rule under each answer. For expected loss, use the resulting conditional probabilities of labels on the receiving cases to weight the cost of each possible mistake. Keep the estimate conditional on that model. Average over the answers that have not yet been observed; do not use the future true label as if it were available when selecting the query. Include the query's cost in the same comparison as acting now.

Choose the organization that is feasible:

- **One-step adaptive choice:** compare the next query assuming the returned rule is then used. Repeat after each answer arrives if further queries remain possible. This uses feedback but can miss a query whose value lies in its continuation.
- **Conditional continuation:** use MMP.8.SD to compare the present query together with later choices contingent on its answers. Retain the remaining requests, resources, timing and other conditions that change those choices, not just the current probabilities.
- **Fixed batch:** choose a set before receiving its answers. This can avoid waiting between requests, but pays for every member and cannot skip one made unnecessary by an earlier answer. Evaluate the set jointly; the highest individual scores can select redundant cases.

The full comparison may itself be too costly. Uncertainty, disagreement among plausible rules, expected change in a rule and coverage of the receiving cases are possible cheaper indicators. They estimate different things. Use one because its relation to the present use and cost is adequate, not because “most uncertain” defines “most useful.” Retain a way to investigate plausible regimes omitted by a confident but inadequate model. Preparing a sophisticated policy is worthwhile only when its improvement can repay that preparation as well as the queries.

**A finite construction.** A service will classify 100 documents: 95 of observable type X and 5 of type Y. Each wrong classification takes one minute to correct. Three candidate rules assign the following labels, with supplied initial probabilities:

| Rule | Label for X | Label for Y | Initial probability |
| --- | ---: | ---: | ---: |
| h1 | 0 | 0 | 0.45 |
| h2 | 0 | 1 | 0.45 |
| h3 | 1 | 1 | 0.10 |

The case uses the following assumptions. Exactly one rule is assumed true, every document of a type has that type's label, and the available specialist answers without error. Requesting X costs two minutes; requesting Y costs three. These are full costs. At most these two requests are available, and an answer can arrive before the next request and before classification. The service commits all classifications before it sees corrections. Acquisition does not alter the labels or subsequent correction costs.

Construct the learner by retaining the rules consistent with each answer and renormalizing their probabilities. For a type, predict the label with smaller conditional expected correction loss; choose label 0 if the losses tie. Applying the returned rule to the documents is distinct from computing these updates. If an answer leaves no consistent rule, this construction has failed its premises and must return to the model or answer account.

With no request, predict X as 0 and Y as 1. The expected correction time is

`95 × 0.10 + 5 × 0.45 = 11.75 minutes`.

Work backwards from the final classification choice. After each possible first answer, compare stopping with obtaining the remaining label. This constructs the value of a first request from its obtainable continuation rather than from its uncertainty alone.

| First request | Possible answer and update | Best continuation under the stated costs |
| --- | --- | --- |
| X | X=0 has probability 0.9, leaving h1 and h2 at 0.5 each. | X is settled. The expected remaining correction time for Y is 2.5 minutes. Learning Y costs 3, so stop and use the tie rule for Y. |
| X | X=1 has probability 0.1, leaving h3 alone. | Both labels are settled; stop. |
| Y | Y=0 has probability 0.45, leaving h1 alone. | Both labels are settled; stop. |
| Y | Y=1 has probability 0.55, leaving h2 at 9/11 and h3 at 2/11. | Unresolved X costs `95 × 2/11`, about 17.27 expected minutes. Obtain X for 2 minutes, then apply h2 after X=0 or h3 after X=1. |

Thus requesting X first costs `2 + 0.9 × 2.5 = 4.25` expected minutes in total. Requesting Y first with its conditional continuation costs `3 + 0.55 × 2 = 4.10`. Select Y first under these premises and costs.

This choice is not obtainable by treating every first request as the last. Y alone leaves 9.5 expected minutes of correction, so its total of 12.5 is worse than the original 11.75. A one-step comparison chooses X instead. A fixed batch of X and Y costs 5 and settles both labels, but purchases X even when Y=0 already identifies h1. The conditional policy saves that unnecessary request. These numbers compare the stated acquisition and correction costs; if constructing the policy adds material work, add that burden before adopting it over the simpler choice.

**Use the actual answer.** On receiving the answer, record it and take its branch. With timely answers under the stated assumptions, Y=1 leaves h2 and h3 with probabilities 9/11 and 2/11. In that case ask for X and apply the corresponding rule. If Y=0, apply h1 without another query. If Y arrives too late for a second query, the Y=1 branch cannot be completed as planned. Use only what is known when classification is due, including anything the delay reveals. With an uninformative delay, predict X=0 if Y=1 is known but X is still unknown, since h2 outweighs h3. If neither answer is known and no other evidence has arrived, use the initial predictions X=0 and Y=1. Before asking anything, if only one request will be possible and the other premises are unchanged, choose X, whose total remains 4.25. A feasible alternative that returns both batch answers in time can still be compared at its full cost.

**Recalculate what changed.** Suppose the full price of Y rises from 3 to 3.2 minutes. The response probabilities do not change. The Y-first policy now costs `3.2 + 0.55 × 2 = 4.30`, while X-first still costs 4.25, so choose X first. Y remains the more uncertain answer, but that fact no longer selects the better policy. After X=0, stop with Y unresolved: its remaining expected correction time is 2.5, less than the cost of settling it. This is a sufficient economic choice for this use, not knowledge of every label.

Changed proportions of X and Y, correction losses, time available or permissible predictions likewise reopen the affected comparison. Repeating an already answered type adds no information under the noiseless, constant-label premises. Noisy or dependent answers require their actual likelihood and a new update; a second answer cannot be treated as independent merely because it is a second request. A later observation of X=1 and Y=0 contradicts every rule in the example. Check the labels and the type definition, then revise the family or the response model through MMP.14 rather than continuing to report a zero model risk.

**Keep stopping and further-use evidence distinct.** A stopping decision can mean that the present rule is adequate, that additional expected benefit does not repay its cost, or that resources are exhausted while a required result remains unresolved. Return which of these holds. A narrow cost comparison does not establish a broader required accuracy level.

The example's expected losses are conditional on its supplied class, probabilities and constant labels. They are not measured accuracy on actual future documents. For an empirical accuracy claim, use assessment cases and a justified uncertainty account suited to the receiving population. Keep them separate from cases used to fit, select or repeatedly tune the rule. The average error on adaptively requested labels is generally not the receiving population's average: requests were chosen for another purpose. MMP.13 preserves the selection and stopping law in an inference. If assessment is itself adaptive, use a method qualified for that design; an ordinary fixed-sample interval or a naive reweighting does not supply that qualification. MMP.17 supplies a related adaptive construction when queries obtain responses of a costly source model, while keeping agreement with that model distinct from agreement with the world.

[Settles's Active Learning Literature Survey](https://burrsettles.com/pub/settles.activelearning.pdf), §§2–4 and 6, develops query settings, alternative selection criteria and their practical limitations. [Huan, Jagalur and Marzouk](https://arxiv.org/html/2407.16212v1), §5, develop the distinction between fixed designs and policies that use intermediate observations. [Farquhar, Gal and Rainforth](https://sebastianfarquhar.com/assets/papers/farquharStatistical2021.pdf) show why correcting an adaptively selected risk estimate and improving the learned predictor are different questions. The worked calculation uses three possible rules to choose a query and decide what to do with its answer. It does not implement the cited estimators for adaptively selected data.

### MMP-REPLACE-AND-COUPLE - Use cheaper models without losing the combined answer

- **Situation:** A required answer combines expensive model contributions, and cheaper replacements are available.
- **Question:** What must each replacement supply, and which errors or shared dependencies can change the combined result?
- **First useful result or blocker:** A sufficient coupled answer with propagated approximation limits, or the component contribution that still needs refinement.
- **Start with:** [MMP.17](#mmp17---construct-a-surrogate-for-selected-model-responses) for the replacement's target and use region; [MMP.18](#mmp18---couple-models-with-compatible-exchanges-and-scales) for the exchanged quantities and dependencies; MATH.20 for the needed bound.
- **Stop or return:** Keep a sufficient approximation. If the bound leaves the answer open, can the known relations tighten it? Otherwise revisit the affected source model or exchange. Use MMP.14 if observations challenge the model.

#### Worked connection for MMP-REPLACE-AND-COUPLE

Two components contribute distinct amounts u and v to a total, in the same units and over the same interval. The stipulated balance counts each amount once. Under that premise the required combination is u+v. In your own application establish which transfers enter which component accounts and whether one already includes a contribution to the other (MMP.18). MMP.17 selects surrogates for these two amounts on the input region being used.

For the present input, suppose their estimates are 0.42 and 0.48, with supported absolute error bounds 0.03 and 0.04. The resulting total is in [0.83,0.97]. It is below a threshold of 1 throughout that interval. No independence assumption is needed for this worst-case sum bound. Errors measured only on a few training cases would not, by themselves, supply the stipulated bounds.

Now lower the threshold to 0.94. The interval no longer settles whether the total is below it. If obtaining the second component from its source model is worthwhile, and that calculation returns 0.46 with absolute error at most 0.001, retaining the first surrogate gives [0.849,0.911]. That narrower combination settles the new question without replacing both surrogates.

A change of question can change what the two models must exchange. Suppose the recipient now asks when the total first crosses a threshold. With only the two final amounts, an early transfer and a late transfer can fit the same report. If an established law fixes the change within the interval, use it with the reported amounts. If different crossing times remain possible, MMP.18 locates the missing temporal information and MMP.17 changes the response a replacement must preserve.

### MMP-REPRESENT - Why does counting the records overcount the assignments?

- **Situation:** A request can be left unassigned or assigned option 0 or 1. The data format uses a presence bit and an option bit.
- **Question:** Does counting the records count the intended assignments?
- **First useful result or blocker:** A representation with three possibilities per request, or weights that correct duplicate representations. When the presence bit is zero, either option bit denotes the same absent assignment.
- **Start with:** [MMP.10 - Construct and Revise a Mathematical Constraint Formulation](#mmp10---construct-and-revise-a-mathematical-constraint-formulation), §4.3 (worked case in §5.2). For records that each represent one object, check that every intended object is covered. Add the weights of the records for each object and compare with its required weight. For counting, give each object unit weight.
- **Stop or return:** Use a sufficient count or representation. Reopen the translation when requirements or the requested operation change; a representation adequate for finding an assignment can still distort counting.

# Mathematical Modeling DPF Architectural Reference

## MMP.Reference:1 - Problem frame - Make a mathematical question useful

You may know the relevant formulas and still be unable to build a model for the question in front of you. The candidate objects may be unclear. A recorded value may hide part of the observing procedure. A proposed decision may use information that arrives too late. A detailed model may become affordable only after removing something its answer depends on.

Mathematical Modeling develops methods for constructing and revising such mathematical questions. Its subject can be a physical situation, a working method, a computational process or another mathematical construction. The useful result may be a prediction, an explanation, an admissible arrangement, an instruction, a bound or a question that directs further inquiry. Start with what that result would let you understand or do.

This language belongs to the Foundational Thinking DPF Suite alongside Mathematical Thinking, Physical Thinking, Computational Thinking and Notational Engineering. Its four parts address formulation; inference and revision; changes that preserve a needed model use; and mathematical comparison and construction of ways of working. The Table of Contents identifies the methods available here; obtaining a contribution outside them still needs another source or collaborator.

The mathematical account and the subject supply different parts of the reasoning. A relation describing a material, an observing procedure or a permitted action needs its corresponding subject knowledge. A mathematical construction then helps express the relation and derive consequences. The answer returns to the original question with the conditions under which that interpretation holds. The [First Principles Framework (FPF)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md) develops this connection in B.5.FM and the C.29 family; the bodies here develop particular model-forming operations within it. Find a named FPF pattern by its full code in FPF-Spec.md and open its Problem frame and Solution. If GitHub cannot display the large file, use its View raw or Download raw file action, then search that copy.

The needed preparation depends on the operation. Finite arrangements can use sets, functions and elementary counting. Probabilistic recording needs conditional probability and sums or integrals. Evolution and reduction can require differential equations. Each body states its prerequisites and works small cases. When another participant supplies the mathematics, ask for the meaning of its inputs, its conditions and the result the next part of your work can use. You can ask for that explanation in the language of your work.

Begin with the [Readme](#mathematical-modeling---readme) when the useful entry is unclear. Enter a body directly when its operation supplies what your own inquiry still needs. Carry its conclusion back to that inquiry with the conditions on which it depends.

## MMP.Reference:2 - Problem and forces - Choose what the model must retain

A model can answer a mathematically well-formed question that differs from the one the work needs. This often happens before calculation: a convenient variable excludes an allowed arrangement, a mean hides a distinction needed for action, or a fitted relation describes observation while the question concerns an intervention.

Several choices therefore shape the construction:

| Working tension | Consequential choice |
| --- | --- |
| A familiar representation and the intended objects | Which distinctions must variables, domains and conditions preserve? |
| Supported structure and an unknown relation | What may vary, and what must remain true throughout that variation? |
| An event and its recorded description | Which unobserved, selected or combined alternatives can produce this record? |
| Knowing a circumstance and choosing before it is known | Which information can the instruction use when the choice is made? |
| A detailed account and an affordable answer | Which eliminated contribution needs reconstruction, approximation or a bound? |
| Resolving every unknown and settling the present question | Which remaining differences can change the required consequence? |
| Stable recovery and added assumptions | What variation does a restriction suppress, and could the requested target depend on it? |
| An uncertainty label and the claim it supports | Is the needed result a coverage guarantee, a posterior probability or a prediction for a new outcome? |
| Agreement in one use and a changed use | Which premise, mechanism or interpretation must be reconsidered? |

The requested answer determines how far to develop the model. A bound can settle a threshold question while leaving parameters unresolved. Designing a new working method may require representing effects the prediction could omit. For another observation or calculation, ask what each plausible result would allow the recipient to conclude or do, and whether that gain is worth the time and work displaced (C.11.DUA).

## MMP.Reference:3 - Solution - Connect the contributions the question needs

### MMP.Reference:3.1 - Form the first account and recover its interpretation

If there is no mathematical question yet, use B.5.FM: work out which subject distinctions the answer depends on, choose a relation that preserves them and derive a consequence for the receiving use. An argument for a whole class or a sufficient bound can answer the question directly. A small instance can expose a missing distinction. B.5.TU helps when an available theory supplies those relations. Mathematical Thinking provides constructions of objects, operations, representations and arguments when the needed mathematics itself must be developed.

Before choosing variables, describe what the recipient needs to establish, explain or do. Take a step in that work and vary what it receives or when it can act. Use a change in the answer or its grounds to identify the objects, operations and relations to represent. A succession of operations may require matching an output of one to an input of the next. A rate or an average needs a unit. For example, one request can generate several operations and records. Mean elapsed time per request and mean duration per operation answer different questions. If one operation serves two requests, the work done once and the results received by the two recipients have different units. Establish the connections needed for the intended calculation or return the result under the stated assumptions.

Choose the extent of each description separately. A part and its containing system may both matter to the outcome. A method specifies how work may be done, a particular performance has the operations that took place, and a record supplies evidence for a claim about it. To decide where to stop, hold a local result fixed while varying its connection to the whole, then hold the reported whole fixed while varying the contributions in it. Retain a distinction that changes the requested finding, its grounds or the action or explanation required. A common law or bound can cover the range directly. A new use may restore a distinction that the old calculation could safely discard.

Recover what a request to use a model means in this situation. A structure satisfying stated axioms answers a different question from a representation used to predict an observed process. Both can be useful mathematical work. E.10 clarifies the intended use when the word *model* conceals it; keep the subject's established vocabulary when it is already clear.

A drawing, formula, program or learned representation also needs an operation that obtains the requested answer. A person may reason from a diagram; software may solve equations; an experimental arrangement may exhibit a behavior. Make the required interpretation available when another participant must continue the work. A.6.3.RT.OE helps make an expression usable for that operation, and C.29.2 develops a computational formulation when computation is needed. The obtaining procedure can itself become a subject of mathematical investigation.

### MMP.Reference:3.2 - Represent admissible objects and construct missing relations

[MMP.10](#mmp10---construct-and-revise-a-mathematical-constraint-formulation) starts from what the recipient wants to find or choose. Identify the possible objects and what limits them in the subject. Check which of those objects would serve the intended use. Choose a representation, derive the conditions that make it valid and express the question in those terms. These steps matter for sets, sequences, functions and quantitative objects alike. If several records describe one object, a count or probability over records can require correction before it answers the subject question.

[MMP.11](#mmp11---construct-a-mathematical-model-family-from-known-relations) starts with supported relations and an unknown contribution among them. It constructs adjustable families that retain the needed properties and inserts that contribution into the connected model. A known total, a monotone response and a normalized probability law require different mathematical constructions. Their common modeling question is how to permit the unknown variation while retaining what is supported.

Choose the form from the next operation. Direct constraints may already describe all useful candidates. A parameterization can make changes preserve the constraints automatically, but may introduce duplicate descriptions or omit parts of the allowed family. Retain that difference when interpreting a fitted value, an impossibility result or an observed agreement.

### MMP.Reference:3.3 - Construct change and observation together when they interact

For an evolving situation, A.3.3.TR constructs a state-change rule from the contributing relations, including simultaneous constraints, alternatives and events. If situations assigned the same state need different continuations under the same modeled inputs, revise the state or retain the alternatives. The computation's chosen solution order need not be the represented order of physical change.

[MMP.7](#mmp7---construct-a-probability-model-of-the-recorded-data) derives a probability law for the record produced by an observing procedure. Compose the source and recording laws, retain shared unknowns, sum or integrate unrecorded alternatives, and account for selection. The resulting law can supply a statistical inference or prediction method. C.16.IR addresses what a supplied observation relation resolves, including bounds and consequential ambiguity.

[MMP.12](#mmp12---formulate-an-inverse-problem-and-choose-whether-and-how-to-use-regularization) constructs recovery from a forward relation. Vary the unknowns within the model and compare how the target and the ideal record change. In a probability model compare record laws. Can the target differ while the record or its law stays the same? Even when the distinction is visible, look for large changes in the target under small changes in the data. Separately check which candidates fit the particular report and how its errors affect recovery. A restriction or penalty can make a useful reconstruction possible. Derive both the error it suppresses and the target detail it may remove. A bound that already settles the question can end the work before regularization.

[MMP.13](#mmp13---infer-unknowns-statistically-under-a-stated-observation-model) constructs the inferential claim. Choose whether the use needs a repeated-sampling guarantee, a posterior probability or a prediction for a new outcome; derive that result under the record law and the additional assumptions it requires. Propagate joint uncertainty to the quantity the receiver needs. A regularized optimum alone supplies neither a posterior distribution nor a coverage guarantee.

Observation can also change the situation. C.28 and C.28.MR help formulate that intervention and replace the affected mechanism. [MMP.15](#mmp15---identify-an-intervention-effect-from-available-data) asks whether its requested consequence is determined by the available laws and causal assumptions. It derives an identifying expression, a sufficient bound or an unresolved difference between compatible causal accounts. MMP.13 can then estimate an identified quantity from finite records; an observational fit alone does not identify it.

A question about the same case under another action needs a further connection. [MMP.19](#mmp19---construct-and-bound-a-mathematical-counterfactual-comparison-under-a-causal-model) constructs the underlying conditions shared by its alternatives, uses MMP.7 and MMP.13 to recover what the factual record says about them, then applies the changed mechanisms. Separately known intervention distributions can leave their same-case relation ambiguous. The result can be a conditional response or a bound; a choice based only on expected outcomes can remain settled without resolving that ambiguity.

### MMP.Reference:3.4 - Turn uncertainty into a question about available action

[MMP.8](#mmp8---formulate-information-dependent-choices-mathematically) separates circumstances from choices and specifies when information arrives. It then formulates whether the work needs a fixed decision or an instruction depending on an available report, and whether performance is required for each admitted circumstance or on average under a stated probability law.

This formulation can expose a change needed in the work itself: try observing earlier or distinguishing another circumstance. Check who could permit a different action. If a different result might serve, compare what it would let each recipient do with what their work calls for. Ask the recipients about any unresolved use that could change the choice. Take any proposed change of terms to those entitled to agree to it. C.39 develops a missing way to obtain the result; B.1.5.CM constructs and qualifies the proposed composition of observing and acting Methods. Their timing and resource demands return as premises of the mathematical question.

An information-dependent instruction needs both an obtainable report and a participant able to act on it at the stated time. Check this condition for the combined method. A correct reporting law and a correct decision calculation can still describe an instruction that the proposed work cannot perform.

For several choosers, establish what each can observe and do by the time of their own decision. A policy based on pooling their reports requires a way to obtain those reports and direct the actions in time. To use local policies, combine the choices each participant can make on their own information. Check the joint outcome in every case covered by a guarantee. For a risk limit or an average, assess the joint policy under the corresponding law.

[MMP.16](#mmp16---design-observations-to-separate-mathematical-model-alternatives) constructs the records that alternatives would produce under feasible designs. Compare the distinction an observation could resolve with its contribution to the receiving question and its burden. An informative report can still leave the preferred action unchanged. If the observer can send only part of the record, [choose the tests and the report together](#mmp16451---which-tests-and-what-report-will-let-someone-else-decide).

[MMP.8.SD](#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) develops continuing choice: retain a state or belief sufficient for the proposed decisions, construct transitions and observations, and derive how a present choice and its continuation determine the accumulated consequence. This joins observation design to action when timing, information or changes caused by observing matter.

### MMP.Reference:3.5 - Simplify, diagnose and revise for the required consequence

[MMP.9](#mmp9---derive-a-reduced-mathematical-model-of-state-evolution) starts with a source evolution law and quantities to retain. It derives their change, identifies the contribution that depends on removed detail and constructs a replacement through elimination, memory, added state, approximation or a sufficient bound. Initial conditions, inputs and the requested horizon determine whether the replacement serves the question. MMP.11 can supply a family for a still-unknown replacement relation.

[MMP.17](#mmp17---construct-a-surrogate-for-selected-model-responses) constructs a cheaper supplier for selected source-model responses. Choose the responses and input region from their intended use, build the replacement, and refine or return to the source where approximation changes the answer. Retaining a value can be insufficient when the receiver needs a derivative, tail event or explanation.

[MMP.18](#mmp18---couple-models-with-compatible-exchanges-and-scales) connects models through the quantities and conditions they exchange. Translate between their quantities and scales, supply any omitted influence needed by the connection, and retain shared information. Preserving a total amount, a constant field or a joint probability law requires different conditions on that connection. Matching software inputs and outputs does not establish those conditions. If a physical constraint changes, can the model continue from the state it reached? Use MMP.20 to derive a missing restart from the event, balances and new constraints.

[MMP.14](#mmp14---find-and-repair-a-mathematical-models-failed-predictions) helps when available observations reveal a consequential prediction failure, or a proposed use makes a comparison worth performing. Choose a discrepancy relevant to that use, derive predictions for comparable records, locate the mismatch and change the implicated relation or assumption. Recalculate the receiving consequence. Several repairs may explain one discrepancy; predictive improvement alone does not identify its cause. Existing records, an algebraic comparison or a restricted use can be sufficient.

When a premise or question changes, B.5.RR identifies the reasoning that depends on it and derives the revised consequence. If the argument must first be recovered, use B.5.RA. B.5.MPC.R develops the comparison when the difficulty concerns a connection among physical, mathematical and computational accounts. The repair may belong to subject assumptions, observation, mathematical formulation or computation.

These contributions admit several entry points and returns. A changed reporting procedure can require a new probability law while leaving the choice criterion intact. A changed criterion can require another instruction while leaving the reporting law intact. A changed intervention can require revising the model's mechanisms. Preserve each still-useful result and reconsider the part whose conditions changed.

### MMP.Reference:3.6 - Use the model-forming result across the Suite

The [Foundational Thinking Suite Reference](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/FOUNDATIONAL-THINKING-DPF-SUITE-REFERENCE.md) explains the shared architecture and worked combinations. Mathematical Thinking constructs the objects and arguments a formulation needs. Physical or other subject methods supply the supported relations. Computational methods obtain the consequence, and the subject interpretation determines what that consequence lets the work do. Notational methods make these operations recoverable by their participants.

MMP.11 can construct a family respecting supported conditions without selecting one fitted member. MMP.7 supplies a probabilistic recording law when that is the question, while C.16.IR can expose what a supplied indication or bound resolves. The appropriate next step can therefore be inference, a discriminating observation, an already sufficient bound, or action under the remaining uncertainty.

The Readme illustrates two further connections: carrying intervention consequences through a diagnostic report into a continuing instruction, and using cheaper components while retaining a sufficient combined answer. Choose the next method according to the intermediate result you need. General portfolio comparison and improvement remain with the existing FPF methods.

### MMP.Reference:3.7 - Constituent actions in ongoing work

To place a calculation in the modeling work, follow its result into the inference that needs it. Establish which relations make that calculation applicable and who can supply them. For example, while constructing a model of recorded observations, summing over unrecorded alternatives can be part of forming the observation law, within the modeling inquiry already under way. If the observing procedure changes from recording a below-threshold result to omitting the case entirely, that local operation must follow the changed selection rule. Mathematical calculation and knowledge of the subject may both be available while the intermediate description of observation is missing. MMP.7 helps construct the recorded-data law; the applicable conditions of that procedure come from its source or a qualified contributor.

FPF B.1.5.EW helps recover these constituent–whole connections; B.1.5.RS examines a proposed replacement. For a decision about the model, follow the recorded-data law into the inference that uses it. For designing the inquiry, establish whether its method requires the investigators to derive that law themselves or permits an applicable result from the measuring team. To say how a particular investigation obtained its result, identify the derivation or supplied calibration that it actually used. These questions need different evidence even when the reported probabilities agree.

### MMP.Reference:3.8 - Compare or construct the way work is performed

When the proposed operations are already known, MMP.21 compares the consequences of their order, combination and allocation. Identify what each recipient can observe now and in later uses, including what they can learn by combining replies. Represent shared state and each shared resource once. A mathematical bound can reject an arrangement before implementation. A construction shows what works in the model. To use it, match each operation to an available performer, input, time and resource and check that the assignments can hold together. C.32.MWA.PP receives the result together with its practical assumptions and moved burden.

Use MMP.22 to devise a different way of working. Trace the desired improvement back to an operation that limits it. Try combining that operation with a step that uses its result. Can you derive the needed result directly? Map the changed calculation back to what each performer could do (MMP.22 §§4.1–4.4). Sharing a deterministic preparation can preserve results. Copying a reading cannot supply a second independent measurement, even if the worst possible error of the average stays the same. Reordering first-failure checks can save expected effort. To report every failed condition, skip a check only if the remaining evidence establishes its outcome and the check itself is optional. The transformation must therefore retain the full required result and yield operations whose inputs and support are attainable. A.3.1.MV retains a reusable variant, while a changed description or one Work schedule keeps its own subject.

Use the existing way or a cheaper direct construction when it already supplies the needed consequence. Mathematical construction can establish a needed dependency, identify a preserved result or reveal a new possibility.

## MMP.Reference:4 - Archetypal Grounding - A report, an instruction and a changed question

One of two requests, L or R, needs the resource. [MMP.8 §5.2](#mmp852---decide-which-participant-gets-a-scarce-resource) compares four deterministic instructions. Averaging over the unrecorded reporting channel separately for L and R (MMP.7), following the report succeeds with probabilities 0.8 and 0.7 respectively. This meets the 0.65 requirement for each request without guaranteeing success. If instead we maximize average success and L needs the resource 95% of the time, always choosing L wins (0.95 versus 0.795 for following the report).

Change the channels and you must revisit the conditional probabilities. Change only the request frequencies and recompute the average. The procedure still requires a report before allocation. See the Readme’s [observation-to-action entry](#mmp-observation-to-action---turn-an-observing-model-into-a-workable-instruction) for revising that procedure.

### MMP.Reference:4.1 - A total is sufficient until the question changes

To choose a simpler model, a modeller asks which differences could change the answer its recipient needs. Work back from the requested result to a quantity used in calculating it or in checking a limit. Try retaining that quantity. Hold its value fixed and vary the hidden details over the allowed cases. If the next value of that quantity follows from its present value for every such case, it has its own update rule. Check whether it settles the recipient’s question. Even when it leaves the exact answer open, it may provide a sufficient bound. A changed question can bring a discarded difference back into play.

Suppose material passes through two cycles in two intermediate buffers. Each incoming portion retains 80% of its amount. Its fractions going to each buffer are unknown but constant across the cycles and independent of the portion's amount. Initially the amounts are `(10, 0)`. Both buffers have sufficient capacity; the material remains there until a receiver is selected and the later transfer begins. The selected receiver must hold the whole transfer before any material can leave it. Transfer losses are neglected. How much free capacity must be reserved in it?

MMP.10 represents one cycle by `x_next = A*x`, where the two components of x are the amounts in the buffers. Follow one unit from buffer j. Put the share reaching buffer i in row i, column j of A. These shares are nonnegative and sum down each column to 0.8. Multiply them by the starting amounts and add by destination to obtain the two outputs. MMP.11 retains the family defined by those conditions. Direct constraints suffice: choosing one fitted matrix would add information the situation has not supplied.

MMP.9 derives a simpler relation for the total `S = x_1 + x_2`: `S_next = 0.8*S`. After two cycles the total is 6.4, so 6.4 units of free capacity suffice, including in a receiver with 7 units free. The unknown distribution does not need to be resolved for this answer.

A modeller explaining the reduction can say, “Our **state description** is the pair of buffer amounts. My **reduced state** is their sum. For every permitted allocation, each incoming unit contributes the same 0.8 units to the next combined stock. That is what makes two allocations with the same total interchangeable for this receiver-capacity decision.” The 6.4 units is an amount of material. The sum function is the modelling operation that lets us infer that amount without locating the material. Whether it has moved to the receiver is a claim about the transfer itself.

Now transfer only from the first buffer. One admissible model, `A = 0.8*I`, leaves 6.4 there. Another, `A = 0.8*[[0,0],[1,1]]`, leaves none there. Both give the same total. Under the same holding requirement, 7 free units still suffice. The first model rules out a guarantee that capacity 4 suffices for the first buffer. Whether 4 suffices for the actual transfer is still open when either distribution is possible. If unloading during transfer is allowed, the receiver needs space for the peak jointly accumulated amount under the allowed transfers and withdrawals. Return to the retained model family to ask which differences can affect the local amount. An observation may justify its cost if it could establish whether the first buffer’s contents will fit or change the receiver choice (C.16.IR and C.11.DUA). The revised use changes what the model must preserve while leaving the total calculation valid for its original question.

When several records stand for one object, use MMP.10 §4.3 to recover the intended count. For a bound after removing detail from an evolution model, trace what that detail contributed (MMP.9 §§4.2–4.3). To let an unknown response vary while preserving known properties, construct a family under those restrictions (MMP.11 §4.2). Each method shows how to apply the construction in §5.

## MMP.Reference:5 - Conformance Checklist - Can the result do its intended work?

For the combination being used, ask:

- What question does the result answer, and how will that answer be interpreted or used?
- Which units does the subject question count or relate? Which descriptions and operations did the problem supply, and which were chosen for this use? Could two cases merged in a part or in the combined model require different conclusions?
- Which relations come from the subject, which follow mathematically, and which remain hypotheses or adjustable contributions?
- What operation obtains the answer, and what information or capability does its performer need?
- Do the connected contributions agree on the situation, timing, admissible variation and required consequence?
- Does a restriction, ambiguity or approximation still permit the proposed use? If the question changes, which part must be reconsidered?

A small use may already have these answers in one body and its worked argument. Carry that answer forward. Carry out any required checks. For an optional observation or check, weigh what it could add to the answer, its grounds or the decision against the work it would take (C.11.DUA §4.2).

## MMP.Reference:6 - Common Anti-Patterns and How to Avoid Them

The methods address consequential failures visible in their constructions. An encoding with ignored fields can give several records for one object; MMP.10 shows how that affects counting and interpretation. A probability law for the source event can omit the procedure that selected the available records; MMP.7 reconstructs that procedure's contribution. A decision rule can accidentally depend on information unavailable at the time of action; MMP.8 constructs the allowed dependence.

Recovering one best-fitting unknown can also hide a distinction the observations never resolved; MMP.12 separates recovery from the restriction that selects it. MMP.13 distinguishes the meaning of a confidence interval, a posterior probability and a prediction. MMP.14 shows why fitting an overall mean can leave the conditional prediction wrong, and why matching the data used to design a repair is not an untouched test of that repair.

Two further failures concern changing a model. Removing variables can leave a missing contribution in the retained evolution; MMP.9 derives that contribution before choosing its replacement. A flexible fitted function can violate a property known about the modeled relation; MMP.11 constructs the variation within that property and exposes any additional restriction.

More numerical accuracy will not recover an excluded candidate object or an omitted relation. A different equation solver can help when the way the equations are solved is the source of the discrepancy. Locate the consequential discrepancy before deciding what to change.

## MMP.Reference:7 - Consequences, biases and limits

The language makes intermediate modeling results available for subsequent work: an admissible representation, a reporting law, a recoverable target, an inferential conclusion, a repaired prediction, a feasible instruction, a reduced evolution law or a family retaining known relations. Their explicit conditions help collaborators divide the work and change one contribution while retaining others.

Construction costs time and mathematical effort. A familiar adequate model or direct calculation can be sufficient. A reusable model family or derivation becomes valuable when the work needs several cases, revisions or explanations. A remaining ambiguity can also be useful when it shows the model’s user which proposed consequence remains unresolved.

The worked cases favour small constructions whose reasoning is inspectable. Larger instances can require specialist mathematics, computational resources and subject knowledge. A proof of existence, a practical obtaining procedure and a reliable implementation have different requirements. Questions involving additional causal structures or specialist statistical constructions can require further methods and subject knowledge.

Prediction, explanation and intervention can also favour different accounts. Use C.2.8 and Explanation Design (EXD) when the recipient's recoverable understanding is at issue. A predictive success supplies the performance it demonstrates; explaining a phenomenon or changing a mechanism requires the corresponding content. Several models can contribute to the same project, with comparison and improvement supplied by the existing FPF methods.

## MMP.Reference:8 - Architectural Rationale - Organize by model-forming operations

The organization follows difficulties that arise before and during the construction of a mathematical question. An arrangement, a recorded observation and a changing quantity can require different operations. A solver catalogue begins after many of these choices; a universal modeling cycle usually leaves their detailed construction to the reader. Addressable methods preserve that detail while allowing different combinations.

The four parts of the contents group methods by the work they do. [Section 3](#mmpreference3---solution---connect-the-contributions-the-question-needs) connects them by what the next operation needs. For instance, trying to choose an action can take you back to the recording law when the report fails to distinguish situations that call for different actions.

Common reasoning remains in FPF: constructing a first account, applying a theory, connecting a mathematical result to its subject, describing change, replacing a mechanism and revising an argument. Mathematical Thinking develops the mathematical constructions. MMP develops the model-forming operation that uses those contributions; it helps the modeler identify and state the subject premises on which the model relies. This division allows mathematical, physical and computational thinking to support one another while retaining their different questions.

The same division applies to modeling a working method. A function, path or state rule can describe an aspect of that method. Its mathematical properties become useful only through the correspondence with the work: what counts as input, which operations are available, what state can change and what result is returned. C.32.MWA.PP uses the consequence to compare working arrangements; B.1.5.CM constructs a claimed Method whole and A.3.1.MV maintains a reusable variant. A mathematical transformation may preserve returned values while changing time, information or execution demands; include the demands relevant to the proposed use.

A more detailed construction can need its own pattern and further refinements. A profile can combine several methods with additional conditions for a narrower practice, and one method can participate in several profiles. Specialization, composition and reuse describe different relations.

Reconsider a boundary when a recurring difficulty requires an unavailable operation, when two bodies develop the same operation, or when their combination leaves a needed contribution implicit. Preserve still-useful arguments, examples and source qualifications while changing the organization.

## MMP.Reference:9 - Source use and currentness

[Nguyen and Frigg's Scientific Representation](https://www.cambridge.org/core/elements/scientific-representation/A5C2A74998C15C36D4B204E4B3E70B1C), especially its comparison of inference and representation, helps separate deriving a consequence within a model from using it about a subject.

The historical [SIMULA account by Nygaard and Dahl](https://www.cs.tufts.edu/comp/150FP/archive/kristen-nygaard/hopl-simula.pdf), printed pages 457-458, connects system description with simulation programming and reasoning from a description. [Modelica's equations and initialization](https://specification.modelica.org/maint/3.7/equations.html) provide a maintained example in which simultaneous relations and their computational treatment are distinct. These contributions support recovering the interpretation and obtaining operation rather than imposing one representation medium or execution order.

MMP.10 compares direct constraints with representation and refinement work in MiniZinc and Conjure. MMP.7 uses statistical workflow and observation/selection constructions. MMP.8 compares fixed and information-dependent choices. MMP.9 uses closure and reduction research. MMP.11 compares constrained construction with data-driven discovery and hybrid known/unknown relations. MMP.12 compares regularization constructions with unregularized recovery and learned restrictions. MMP.13 and MMP.14 use statistical workflow to connect inference, consequential prediction checks and localized revision; they distinguish mathematical calibration from agreement with the modeled subject. MMP.15 distinguishes identification from estimation using causal identification and population-transfer constructions. MMP.16 combines discrimination and decision-valued observation design. MMP.8.SD develops decision-sufficient state and continuation; MMP.17 compares surrogate and correction constructions; MMP.18 connects interface-preserving maps with coherent shared information. Each pattern gives its sources and limits. The shared construction links what can be recorded to the inference and action it warrants. The worked cases help readers follow those links.

Source changes matter when they alter an operation, its assumptions, its practical cost or the conclusion it supports. Return to the affected body's comparison in that case. A new implementation can change how cheaply a result is obtained while leaving the mathematical relation intact; a newly recognized observation or intervention effect can instead require a different model.

## MMP.Reference:10 - Relations to continued inquiry and work

B.5.QD helps turn a result or obstruction into a further question. A model can expose a distinction or make a comparison possible before it supplies a numerical answer. If the question is fixed, identify which part of its answer this change enables. A bound on all compatible parameter values can settle a threshold while leaving a request for the value in a particular run open. If choosing a new direction belongs to the modeler, assess the further question by the mathematical or practical work it could enable.

For a question about acquiring or transferring modeling capability, identify the performer who needs it and the preparation and support required for later work. Use Human Capability Development (HCD) for a person’s learning, Explanation Design (EXD) when a recipient needs an explanation, and the appropriate development method for another performer. To assess a model choice, establish how to obtain its inputs, derive what follows from the chosen relations and check whether the result under its intended interpretation answers the working question (§§3.1–3.3). For evidence of independent choice, look for work done before a hint or a supplied equation identified which quantities to use or how to relate them. If current ability is still in question and a new observation would help, give the performer the working question and usual evidence. Leave those choices open and check what the performer chose and what help they used. Checking a supplied calculation alone cannot establish independent choice.

For evaluating alternatives and improving them, reuse FPF's characteristic, comparison and development methods. Define the consequences that matter for the question, including approximation, explanatory use, effort and ability to revise the model when relevant. Different models may supply different contributions. The next modeling operation follows the deficiency or opportunity that comparison identifies.

## MMP.Reference:End

# A. Formulate the subject question

## MMP.10 - Construct and Revise a Mathematical Constraint Formulation

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.10:1 - Problem frame

Use this pattern to express mathematically which objects or situations are possible or which would serve the purpose. Start from the restrictions you know or trace how the result would be used to find the limits that matter (§4.1). You may be looking for an arrangement, a quantity, a shape or a rule of action. Representations such as a number for an amount, an ordered list, a set of members and an unknown function support different operations and possible answers.

Start with what the recipient needs to choose, establish or explain. Work out what would count as one candidate for that use. It might be an object, an arrangement of several objects, or a rule for choosing after information arrives. A sample candidate can help identify the variables. Even before you find a feasible instance, follow an operation the candidate must support. Repeated application to its own output, for example, suggests a rule whose outputs can serve as its inputs (§5.1). Separate the conditions for a representation to denote a candidate from the restrictions on the candidate itself.

The result consists of variables with their domains, joint conditions, the requested operation on their solutions and a way to interpret the answer. It can be enough to find one feasible case; another question may require all possible values, a preferred case or a count. The chosen representation must support the requested result.

Start with the original question and what you know of the objects it concerns. You will need elementary logic and the mathematics used to express the relations you find. A mathematical collaborator can construct the expressions while you resolve their intended meaning. When a suitable formulation already exists, use it. When the missing contribution is a physical relation, an observation law or a rule of change, obtain that relation through the relevant method before translating it. B.5.FM supplies the broader first-model construction; MMP.7 and MMP.9 develop observation and reduced-evolution constructions.

### MMP.10:2 - Problem

A convenient variable can leave out the possibility that matters. A single interval cannot represent an activity that may pause. A membership bit cannot record repeated membership. Coefficients of a straight line cannot describe every continuous curve. These restrictions may be useful, but they change which cases the formulation can answer for.

Representation can also add possibilities. A table intended to describe a function can allow two values for one argument unless its conditions exclude that case. Extra fields can create several records of the same object. A calculation over those records can then answer a different counting or probability question.

The difficulty is to construct the mathematical expression of the intended possibilities, including their joint restrictions and the requested result. Solving the resulting equations addresses the problem only after that construction has been made.

### MMP.10:3 - Forces

| Force | Consequence for the construction |
| --- | --- |
| Faithful possibilities and useful operations | A familiar representation may make calculation easy while excluding an intended case or hiding a useful relation. |
| Structured objects and scalar tools | A function, set or sequence may need several scalar variables and additional conditions to represent its structure. |
| Shared restrictions and local descriptions | Separate bounds on individual variables can lose a condition on their combination. |
| Simple answer and rich solution set | A single witness needs less from the representation than counting, sampling or claiming that no witness exists. |
| Reuse after a change | A constraint derived from a premise that no longer holds can exclude cases the revised problem admits. |

### MMP.10:4 - Solution

**Describe what can vary → choose a representation → determine which assignments make sense → express the restrictions on the objects and the question to answer → obtain and interpret the result → revisit the steps that a change affects.**

#### MMP.10:4.1 - Recover what varies and what the question asks

Use any restrictions the problem gives you. For an application, find where the recipient would use the result. Vary what could arrive or when, even before you know how to provide it. If that operation could fail, use the relations of the field to derive limits on what it can use. Check which outcomes the participants value and which rules or agreements apply. Keep proposed limits open to revision on those grounds. Try changing one assignment, moving a step or repeating an entry. Trace which other choices must move with it and whether the result changes. Use that comparison to decide what to represent together before choosing scalar variables. If membership matters, a set can suffice. Multiplicity can require a multiset, and order can require a sequence. For several recipients or periods, identify whether the question concerns each local allocation, one jointly feasible arrangement or a rule for later decisions. Establish which uses can coincide, what each would consume and which restrictions or observations the participants share. The resulting joint object can have properties that no separate allocation records.

Separate supplied quantities from unknowns. Among unknowns, distinguish what is to be inferred, what can be chosen and what can vary independently of that choice. If a choice uses an observation, specify when the observation becomes available; use MMP.8 to model which choices can depend on it and to check what a rule using that information can achieve. An unknown value does not become a freely selectable design variable merely by appearing in the same equation.

State the requested result. A mathematical existence question asks whether an admissible object exists. A theorem can settle it. Supplying a witness, computing it in time and identifying which object actually occurred require the corresponding construction or evidence. Inference asks what a quantity can be across admissible objects. Selection can require one permissible choice or a preference among them. Counting and sampling depend on how individual objects are distinguished.

#### MMP.10:4.2 - Construct variables that represent the object

Choose an expression suited to the result. When a candidate must be delivered, show how to recover one with the required properties. To decide a threshold, a summary or enclosure can suffice if its relation to the subject carries the decision. Give each variable a domain and any unit or reference point needed by its operations. Require a meaning for arithmetic on labels and distinguish counts from divisible amounts before restricting a domain (§5.3). State a finite bound when the task supplies one. Adding a bound solely to finish a search restricts the question to that bound.

For a structured object, compare representations by the operations they support. On a finite domain one variable per input gives direct access to a function’s value. Indicators for pairs expose relations among entries. For a partial function represent the absence of an output. If different expressions favor different representations of the same object, try using both (§4.3).

Keep shared quantities shared. Use one variable or enforce equality between the separate occurrences. Independent variation can introduce spurious possibilities. Equating quantities that can differ can remove real ones.

For a function or shape over an infinite domain, identify the family selected by a finite parameterization. Does it cover all intended candidates, preserve the particular answer, or deliberately restrict the search? A restricted family may supply a witness. Failure inside it leaves the larger problem open unless every solution would give one inside that family (§5.3).

#### MMP.10:4.3 - Derive the rules for assignments and express the constraints on the objects

State what a well-formed assignment represents. It may specify one complete candidate or retain properties shared by several. For a finite function with Boolean graph entries `r_ij`, totality and single-valuedness together require exactly one selected entry per row. For a partial function allow zero or one, with zero meaning no output. Injectivity adds at most one per column.

**Can we use both representations together?** Derive a condition that makes them refer to the same object. With output variables and indicators, require `r_ij=1` exactly when the output at i is defined and equals j. To retain the full set of objects, check both directions. Every intended object must still have a joint representation. Every joint representation must give consistent answers for that object under all operations needed. If you deliberately keep only part of the set, establish what the restricted formulation can answer (§§4.2, 4.4). Include the cost of keeping them consistent (§5.1).

Express the original constraints on that same assignment. Use conjunction for simultaneous conditions, disjunction for allowed alternatives and implication when one choice imposes a condition. An implication alone supplies no timing. Use time quantities or a sequence when order matters. Replacing a joint relation by bounds on its separate variables requires showing that the lost dependence cannot change the answer (§5.3).

For repeated use of a deterministic rule on a finite set with no other state, compose the unknown function with itself. If $p^k$ must be the identity for a positive integer $k$, then $p^{k-1}$ is an inverse. A cycle returns after $k$ steps exactly when its length divides $k$. Thus the elements must form cycles of those lengths. Conversely any such permutation works for that condition. Exclude one-element cycles if every step must change the element (§5.1).

When a bijection between representations is established, MATH.7 supplies transport of operations, relations and compound expressions. Several records may represent one object. Conversely, one record can express a property shared by several admissible objects. C.29.1 supplies the correspondence. Where the record, the conventions for reading it and the facts already established determine an object, apply the original restriction to the decoded object. Otherwise derive what holds over the compatible objects. To give the exact value of a property of the underlying object, establish that at least one object is possible and all give that value. To guarantee a choice on the strength of the record, first establish that some object fits. Look for an available action that secures the intended result for every compatible object and respects any binding terms. A probability of success or an expected gain needs the corresponding probability model and decision criterion (MMP.8:4.3–4.4). Where the requested result still depends on a hidden distinction, establish what further variable or timely observation could distinguish the relevant possibilities. If a condition is rewritten to fit the receiving notation, derive that expression from the original relation and the structural conditions. This is where a missing index, an undefined value or a lost alternative can change the formulation.

When counting or sampling objects through a finite collection of records, identify which records decode to each object. Their weights must sum to the weight required for that object, since any one of them returns it. With $m>0$ records for an object of weight $w$, giving each $w/m$ suffices. Use unit object weights for counting. Recheck coverage before weighting. No reweighting supplies a missing object.

Add a derived constraint when its consequence helps the solver. Try to satisfy the original conditions while violating the proposed addition. A solution shows that the added constraint rules out an assignment. Impossibility establishes that every old assignment satisfies it. If the aim is to keep every object and you can change its representation, take an arbitrary old object and find at least one record of it that meets the new conditions. To show a loss of objects, find one for which no such record remains. Check the weights again when they matter. Keep the premises of the proof so that a revision can reopen it (§4.5). Compare the work each formulation requires. Fewer variables or more constraints need not mean a faster solution.

#### MMP.10:4.4 - Make the answer correspond to the question

Choose the direction of the correspondence from the conclusion the recipient needs. To carry a bound or impossibility result from an enclosing model, cover every relevant subject case and justify how the property transfers. To characterize the possibilities exactly, establish inclusion and attainability. A single case can refute a direction (§5.3).

Match that reach to the requested result:

- To use a witness, recover the object and show that it meets the restrictions of the original problem.
- To infer impossibility from an inconsistent formulation, show that the existence of a solution to the original problem would imply a satisfying assignment. Start with an arbitrary solution. Represent it directly or show how it would yield a solution within the represented family (§4.2).
- To infer all possible values, translate the quantity as well as the admissible cases; C.16.IR supplies the projection question.
- To optimize, translate the objective and preference as well as feasibility. Distinguish a bound from a value attained by an object.
- To count or sample objects, account for multiple representations of the same object. One representation per object is one solution; weighting or grouping representations can be another.

For an auxiliary variable minimized subject to lower bounds, fix the other choices at an optimum. Can you lower the variable to the greatest of those bounds? If the maximum exists and the domain and remaining constraints permit that reduction, any larger value would contradict optimality. A merely feasible value can exceed it. Recover the requested quantity directly whenever equality is in doubt (§5.3).

Choose an obtaining method for the constructed question. Manual substitution may suffice; another problem needs a numerical method, symbolic derivation or search. C.29.2 separates the required mathematical result from the procedure and its execution. Use the conclusion the method supports: finding no case within a time budget differs from establishing inconsistency. Preserve any restriction or approximation when returning the result to the original question through C.29.1.

#### MMP.10:4.5 - Revise the formulation when the work or the question changes

Even if nobody has asked for a change, compare the previous model with the work as it now stands. If a solution is available, try using it. Locate any change in the participants, domain, relations or result sought. Check separately which restrictions in the statement of the problem still apply. Would changing a supplied amount suffice? If work can now be interrupted, can the present variables express its separate intervals of activity? Changing a function from total to partial relaxes the row condition and may require a way to record missing outputs. Dropping injectivity removes one reason for the column restriction. Changing existence to counting can make duplicate records material (§5.2).

Revisit each constraint derived from a changed premise. Keep a restriction that still follows on other grounds. Reconstruct the affected expressions and answer interpretation, retaining the unaffected ones. If a solving tool cannot support the needed object, construct a suitable representation or choose another obtaining method; keep any deliberate restriction visible in the returned conclusion.

Stop with a usable formulation and interpretation, an adequate answer, or a named missing relation or operation. Choose further derivation, observation or computation according to what it can change in the work and its cost; C.11.DUA supplies that decision. When the formulated object is itself a working method, use MMP.22 when the mathematical transformation still needs to be reconstructed as a working rule, then return the candidate to C.32.MWA.PP for practical comparison and A.3.1.MV where it changes a reusable Method. The mathematical model supplies a reason for the change; the working method still has to be performed under its stated conditions.

### MMP.10:5 - Archetypal Grounding

#### MMP.10:5.1 - Construct an unknown rule from requirements on its repetitions

A device has three labeled modes A, B and C. The required rule changes the mode on every use and returns to the starting mode after three uses. The question is to construct a deterministic rule, with no additional internal state. The rule itself is the unknown object.

Let `S={A,B,C}`. Choose one output variable `p_i in S` for each input i. The requirements become `p_i != i` and `p_(p_(p_i)) = i` for every i. Function composition gives the meaning of the repeated application. MATH.1 constructs composable paths; MATH.5 extends an interpretation of their elementary steps to the compounds.

To express the rule by selected pairs instead, choose `r_ij in {0,1}`. Add `sum_j r_ij=1` for each row, `r_ii=0`, and, for all i,j,k, `(r_ij=1 AND r_jk=1) implies r_ki=1`. The row condition makes a function. The implication expresses the return after three uses: the first two selected transitions determine a required third.

Recover p by taking the unique selected column in each row. Conversely, p creates the table by selecting exactly its output pair in each row. These constructions are inverse. The triple-application requirement is therefore the same in both formulations, with MATH.7 carrying that relation. A rule A→B→C→A and its reverse both satisfy it. To use both representations in one calculation, impose `r_ij=1` exactly when `p_i=j`. Without that link the two parts could select opposite cycles (§4.3).

There are precisely two such rules. From `p^3=id`, p is invertible with inverse `p^2`. Its cycles have lengths dividing three. Since a one-element cycle is forbidden, the three modes form one three-element cycle, with two possible orientations. The cycle argument rules out any further solutions.

Change to four modes, retaining the three-use return and no unchanged mode. Four elements cannot form cycles all of length three. Require a return after two uses instead. Now `p_(p_i)=i` and `p_i!=i`. The indicator table must be symmetric, `r_ij=r_ji`. The first mode can pair with any of three others, leaving one pair. Keeping the old three-use implication would exclude all three solutions. The column bound still follows, now from the new inverse (§4.5).

The result is a rule that can be implemented and its stated scope: deterministic changes of the visible mode without hidden state. A proposal with additional state describes a different device and needs a new account of its operation.

#### MMP.10:5.2 - Preserve existence while repairing a count

An optional assignment gives each of two named requests either no selected option or one of options 0 and 1. Different requests may select the same option. This is a partial function from the two requests to `{0,1}`. Each request has three possibilities, so there are nine assignments.

Suppose the storage format gives each request two bits: d says whether an option is defined, and q gives its value when defined. When `d=0`, q is ignored. All sixteen four-bit records denote valid partial assignments. Every assignment has a record. To ask whether a suitable assignment exists, test the decoded choices against the stated restrictions. Ignore q wherever d is zero.

It does not preserve the count. The empty assignment has four records, each of the four assignments defined on exactly one request has two records, and each of the four total assignments has one record. Thus `4 + 4*2 + 4 = 16`. Uniform selection among records gives probability `4/16` to the empty assignment and `1/16` to each total assignment, rather than the `1/9` obtained by uniform selection among assignments.

For a count or uniform assignment sample, one repair is the structural condition `d=0 implies q=0` for each request. There are now three admissible bit pairs per request and nine records, one per assignment. Another is a single variable with domain `{absent,0,1}` per request. If the sixteen-record storage representation must remain, group or weight its records using the multiplicities instead. To sample the nine assignments uniformly, give each record of an assignment with m records probability `1/(9*m)`. The probabilities of all m records then sum to `1/9` for that assignment. Thus each record of the empty assignment receives `1/36`, each record of a one-request assignment `1/18`, and each total-assignment record `1/9`. C.29.1 supplies the required correspondence. Use CMP.9 §§4.1–4.2 to draw from the chosen law. Use MMP.7 if you need to derive the law of the records an observation process produces.

#### MMP.10:5.3 - Keep quantities and domain restrictions together

A preparation requires one litre containing 35 percent solute by volume, using solutions A and B at 20 and 80 percent. Assume solute is conserved and component volumes add in this preparation. Those subject assumptions supply the relations. Let x and y be the respective volumes in litres; choose nonnegative real domains because the amounts can initially be divided freely.

The joint conditions are `x+y=1` and `0.2*x+0.8*y=0.35`. Substitution gives `x=0.75`, `y=0.25`. The mixture gives the specified total volume and amount of solute. Separate bounds `0<=x<=1` and `0<=y<=1` would admit volumes that do not add to one litre.

Now only whole half-litre doses may be used. Change the representation to `x=m/2`, `y=n/2`, with nonnegative integers m and n. The volume equation becomes `m+n=2`. Its possibilities `(m,n)=(2,0),(1,1),(0,2)` give solute amounts 0.2, 0.5 and 0.8 litre. None supplies 0.35 litre. No rounding to whole doses gives both one litre of mixture and 0.35 litre of solute.

For a different target of 50 percent, one dose of each solution works. The volume and conservation rules and the unit stay the same. The target and the set of feasible assignments change. If mixing changes volume or solute, obtain the replacement subject relation before revising its mathematical expression.

**When can a bound answer the question?** If demand never exceeds `U` and `U` is at most the capacity for the same resource and interval, demand stays within that capacity. A larger upper bound alone leaves this open. To refute the claim, exhibit an admissible overload. To decide whether the work can finish in time, locate when inputs become available and when the next operation must receive the results. Compare the work forced into the intervening time with the capacity available then. Eight bench-minutes fit within a total of ten, yet can exceed the seven available between preparation and assembly (MMP.21 §5.2). An unavoidable overload in that interval rules out finishing on time with that capacity. For fixed data, establish feasibility by giving a schedule or showing why one exists. For a guarantee when information arrives along the way, show how one policy can meet the deadline in every allowed case. At each choice it can use only what the person or system choosing can tell by then (MMP.21 §4.1). A maximum of machine numbers tells us nothing about the latest finish if the numbers merely name machines. When minimizing the latest finish, a real variable T used as the objective and constrained only by `T >= f_i` for a finite nonempty list of finish times takes their maximum at an optimum (§4.4). If the latest finish is half an hour and T must be a whole number of hours, its smallest possible value is one. Read the finish from the times themselves.

**What if the representation excludes every solution?** Consider continuous nonnegative functions on `[0,1]` with zero endpoints and integral one. An affine function passing through both endpoints must vanish everywhere. Give each required zero its own factor. On this interval both `t` and `1-t` are nonnegative, and their product has integral `1/2−1/3=1/6`. Multiply by six to obtain `f(t)=6*t*(1-t)` with integral one. This one witness defeats an impossibility claim based on the affine family (§4.2).

### MMP.10:6 - Bias-Annotation

Tool familiarity can make scalar variables appear inevitable and conceal a different object or useful operation. Before choosing variables, describe what would count as one candidate and how you would check it. If you have yet to find one, start from an operation it must support (§4.1). Compare representations when that comparison can change the answer or obtaining effort.

Compactness can hide duplicate records or omitted possibilities. Judge the representation by the requested result and the work needed to obtain it.

### MMP.10:7 - Conformance Checklist

- From the original question or the operation the result must support, describe what would count as one candidate before choosing variables. Separate what is supplied, what is to be inferred, what can be chosen and what can vary independently of that choice (§4.1).
- Do domains, units, shared quantities and definedness express the intended possibilities?
- Which assignments are meaningful? What objects do they represent? How do the facts, rules or assumptions in the original problem restrict those objects?
- Do conditions that must hold together refer to the same assignment? Are alternatives and conditional restrictions preserved?
- Does the correspondence support the direction of inference used here, including recovery of a subject witness, coverage for a bound or impossibility claim, or both directions for an exact feasible set?
- Does the requested value, preference, count or probability survive the representation, including auxiliary values and duplicate records?
- What does the method used to obtain the answer establish? If a premise or the result sought changes, which parts of the formulation and its interpretation need revisiting?

### MMP.10:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Why it changes the result | Repair |
| --- | --- | --- |
| Use separate bounds in place of a joint relation. | The same assignment can violate the lost total or coupling. | Retain the relation with its shared variables. |
| Number labels and use their arithmetic as a subject law. | Addition or order on the labels may describe no operation on the labeled objects. | Supply the intended operation or use names as names. |
| Read an empty restricted search as absence in the original problem. | Intended cases may lie outside the chosen bound or family. | Return the restricted conclusion or extend the representation. |
| Count records as objects after adding auxiliary fields. | Multiple records can describe one object and alter the count or sampling law. | Canonicalize, group or weight by the needed correspondence. |
| Keep a constraint solely because it followed from a rule that has changed. | It can remove the newly allowed cases, as in the changed rule in :5.1. | Re-derive the affected constraints. |

### MMP.10:9 - Consequences

The mathematical problem becomes available for reasoning, computation and revision without leaving the interpretation of its variables implicit. A solver result can be returned as the arrangement, quantity or unresolved distinction that the work needs.

Constructing and maintaining a second representation has a cost. Direct formulation is often sufficient when the objects and their restrictions already have a clear expression. A structured intermediate formulation becomes useful when it preserves meaning across several receiving notations, reveals which constraints depend on a changed premise or exposes a calculation that the first representation hid. Any efficiency advantage depends on the resulting obtaining method.

### MMP.10:10 - Architectural Rationale

Mathematical modeling often starts with choosing how possible objects will be expressed. The choice determines which restrictions must be added and which results can be recovered. Distinguish the rules for representing a candidate, the relations that hold in the subject, the restrictions imposed on the choice and the operation on solutions. A new target can leave the representation usable. A new representation can leave the intended possibilities unchanged.

An operation can itself be the unknown object. The finite-rule case therefore treats repeated action as a requirement on a function and uses composition to express it. The same organization applies to other structured objects, while their mathematics supplies the needed constructions and proofs. MATH.7 explains reversible transport after the maps are available; this pattern develops the modeling choice and construction of those expressions, including cases that need a many-to-one correspondence.

The connection to computation runs in both directions. A mathematical formulation supplies the problem a procedure must answer. The operations supported by a procedure can suggest a different expression of that problem. Meaning is retained through the representation conditions and answer interpretation, while performance is judged on the resulting work.

### MMP.10:11 - SoTA-Echoing

The [MiniZinc Handbook](https://docs.minizinc.org/en/stable/efficient.html) compares derived constraints, alternative models and their joint use. **Adapt** [§§2.7.3–5 of edition 2.10.1](https://docs.minizinc.org/en/2.10.1/efficient.html) in §§4.3 and 4.5. A single scalar formulation can be cheaper. Additional variables and constraints can save search, at the expense of maintaining consistency and revisiting each derivation after change.

[Akgün and colleagues, Conjure (2023), §§2–4](https://www.ijcai.org/proceedings/2023/0765.pdf) separate representation selection from expression refinement and generate structural constraints. **Adopt** that separation in §§4.2–3 when structured objects would otherwise disappear into unexplained scalar choices. The finite combinatorial scope and model-selection heuristic belong to Conjure.

**Adapt** the [Essence distinction between partial and total functions](https://conjure.readthedocs.io/en/latest/essence.html) and its separate cardinality and relation attributes. Check the default. Treating an optional assignment as total would lose the empty assignment in §5.2. The same distinctions apply with ordinary mathematical notation.

**Limit of the comparison.** When a finite family of coefficients restricts the shapes available, obtain a larger family or show why the restriction is harmless for the intended use. Use C.29.1 and §4.4 to decide whether coverage, approximation or one witness suffices (§5.3).

For another practice, find how practitioners would check whether a proposed result will serve. If they have no settled test, follow the next use and vary what it receives to find where it could fail (§4.1). Check the proposed limits against the way the work is done and any binding terms. Choose variables to represent the participants, quantities, choices or relations the checks depend on (§§4.1–4.2). Show how to read the needed distinctions from their values together. Explain what remains open and what any auxiliary variables do. Derive the constraints from the checks. If the same choice admits several records, check whether those extra records would change the answer. Derive any rules needed for the representation separately (§4.3). Explain any approximation. If the correspondence is in doubt, look for a discrepancy, trying both a case that passes the check and one that fails where possible. Establish the direction of transfer the job calls for (§4.4). Reconsider the representation when a change to the test, the answer sought or the way to obtain it affects what you must distinguish or can afford to compute.

### MMP.10:12 - Relations

MMP.21 uses the formulation to compare connected operations, preserved observations and shared capacity. MMP.22 uses a mathematical transformation to construct the changed reusable working rule and its necessary conditions.

- **B.5.FM and B.5.TU:** construct a first account and connect a subject theory to the encountered problem. This pattern translates its candidate objects and conditions into a mathematical formulation.
- **MATH.1 and MATH.5:** construct composable paths and extend an assignment on elementary steps to compounds while preserving operations and equations. MATH.16 chooses a mathematical construction from the maps it must support. MATH.7 transports structure when the required bijections have been constructed.
- **C.29.1 and C.29.2:** supply correspondence, answer recovery and the separation of a mathematical result from its obtaining procedure and execution.
- **C.16.IR:** determines what a compatible set permits one to infer through projection and constancy of the requested quantity.
- **MMP.7 and MMP.8:** construct observation probabilities and information-dependent choices. A formulation's variables retain those probabilistic and temporal meanings.
- **MMP.9:** derives a reduced evolution law when retained quantities depend on eliminated contributions. The resulting law can supply relations used here.
- **C.11.DUA, E.22 and E.23:** choose worthwhile further inquiry and organize evaluation and improvement of a formulation or its obtaining work.
- **MMP.22** constructs a working-rule candidate from a mathematical transformation; **C.32.MWA.PP** compares practical arrangements and **A.3.1.MV** maintains a consequential Method variant. Its performance in the subject remains distinct from the formal properties of its description.

### MMP.10:End

## MMP.11 - Construct a Mathematical Model Family from Known Relations

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.11:1 - Problem frame

Use this pattern when part of a model is supported, but a function or other relation is still unknown. You may know which quantities interact, what must be conserved, or how a response begins and ends, while lacking its form between those conditions. You need candidate models that retain this knowledge while allowing the missing contribution to vary.

Begin by locating the unknown contribution in the relations needed for the question. Say what it takes as input, what it supplies and which properties its variation must preserve. Construct a family for that contribution, then put it back into the model. For a response that rises from zero to one, a family of curves constrained by those properties gives a different starting point from an unrestricted fitted curve.

The first useful result is a family of models, its remaining adjustable parts and the restrictions introduced by its construction. It may already give a sufficient bound. When observations are available, the same construction lets you ask which functions, parameters or consequences those observations can distinguish.

You need the subject grounds for the retained relations and enough mathematics to construct and use the family, or access to that mathematical contribution. You can use a known adequate relation directly. An unknown numerical parameter inside a suitable family normally needs its estimation method. Use this pattern when the family itself needs construction or revision. B.5.FM and B.5.TU help when the missing contribution is the subject account or theory from which a relation should come.

### MMP.11:2 - Problem

A familiar formula can exclude the response being sought. Giving a learner unrestricted freedom can create the opposite problem: the fitted response may violate a known relation. Fitting two interacting contributions independently can also destroy a property that depends on their connection.

Agreement with recorded outputs leaves another difficulty. Several parameter settings may define the same function, and several functions may produce the same observations. Some receiving questions distinguish those alternatives; others need only a consequence on which they agree. Choosing one fitted instance can conceal this difference.

The modeling work is to construct the adjustable contribution in a form that retains the supported relations, then determine what that family can establish for the present question. The construction itself may impose additional restrictions, so its expressive limits belong to the answer.

### MMP.11:3 - Forces

| Force | Tension |
| --- | --- |
| Retained knowledge and flexibility | A structural relation can rule out impossible candidates; an unsupported restriction can remove the needed one. |
| Local fitting and coupled behavior | A contribution can fit its own samples while disrupting the model in which it is used. |
| Simple representation and family coverage | A small parameterization is easier to fit but can omit admissible functions. |
| Parameter recovery and useful inference | Parameters may remain ambiguous while a required consequence is determined. |
| Prediction and intervention | Two accounts can agree during observation and differ after one mechanism is changed. |

### MMP.11:4 - Solution

Locate the missing relation, separate what is retained from what may vary, construct the adjustable family, and derive its contribution to the receiving question. Observation or computation is then selected for what remains unresolved.

#### MMP.11:4.1 - Locate the contribution that may change

State the result wanted from the model. Work back through the operations needed for that result. Stop at the first output the supported relations do not supply. Trace what can affect it to propose the inputs of the missing relation. Keep its inputs, output, domain, units and permitted dependence explicit enough to substitute a candidate into the surrounding relations. A function of present state, a function of its history and a random response law admit different constructions. If equal proposed inputs require different deterministic outputs in the admitted circumstances, revise the inputs or retain those alternatives. Greater flexibility of a single-valued function cannot supply both outputs. For a dynamic model, A.3.3.TR supplies the corresponding reconsideration of state.

Recover the grounds and application range of the relations you retain. A balance may be required by the chosen boundary; monotonicity may hold only over one operating range; a shape assumption may be provisional. Keep an allowed discrepancy when the subject account supplies one.

Use the smallest part that can be varied without silently changing another retained claim. If an adjustable term can absorb a known contribution, include that possibility in the inference question. Section :5.2 shows an ambiguity between two gross transfers even when their net effect is known.

#### MMP.11:4.2 - Construct the permitted variation

Translate each retained property into a mathematical condition, then choose a construction that satisfies it. MMP.10 supplies the general work of representing candidate objects and their conditions. Here the object being constructed is a family of relations to insert into the model. Direct conditions may give a workable representation of that family. Constructing through free elements is useful when their variation should preserve the conditions; compare its obtaining and revision operations with those of the direct representation.

A useful construction separates a fixed part from free variation. If the unknown g must satisfy `L(g)=b` for a given linear operator L, find one particular solution g0 and choose a correction h with `L(h)=0`. Then `g=g0+h` retains the condition. Every solution differs from g0 by such a correction. With further restrictions retain exactly those h for which g0+h is admissible. A few basis functions may miss some of them. Establish the linearity and domain before using this construction.

For a sign, bound or shape condition, construct through a map whose output has that property. Normalize nonnegative weights with a positive finite sum to obtain probabilities. Integrating a nonnegative function can produce a nondecreasing response. Work out the domain and boundary of the resulting family: strict positivity excludes zeros, and an integral of an ordinary integrable function produces an absolutely continuous curve. Section :5.1 develops one such construction and its restriction.

When a property depends on coupling, construct the coupled contribution. Using the same transfer with opposite signs in two balance equations preserves their total. Two separately fitted right-hand sides have no such identity unless their joint conditions supply it. Use A.3.3.TR to assemble a change rule from the interacting relations.

A penalty during fitting offers a different construction: it discourages violations while allowing them. Use it when that allowance fits the question. If the account requires an identity, either build it into the representation or use an obtaining method that enforces it. The size of a training penalty does not by itself establish the identity.

#### MMP.11:4.3 - Choose the representation and its range

Choose a representation whose operations fit the required use and available resources. A table can represent a finite function. A basis expansion or program can retain a useful structure. A neural representation can supply a flexible adjustable function. The meaning of its inputs and outputs, and the retained relations, remain part of the model.

Check two different questions. Does every admitted parameter setting produce a relation that satisfies the retained conditions on the subject (§§4.1–4.2)? Does the construction cover all relations needed for the present conclusion? A witness may need only one candidate; an impossibility claim over all admissible models needs coverage of that whole family or another sufficient argument.

State restrictions introduced by knots, basis functions, regularity, network architecture or domain truncation when they can change the answer. A numerical fit inside the restricted family answers for that family. If its consequence is sufficient, a more flexible family may add only cost. If the missing case matters, change the representation.

**Where could a short formula come from?** Look for a known balance or a setting at which the response vanishes. Try measuring departures from it (§5.2). Compare the terms needed in these coordinates and in the original ones. Derive the response in those coordinates. List the candidate terms, check their units with their coefficients and look for a combination using few terms that meets the required accuracy. If part of the law is supported, retain it and try this search on the remaining contribution. When only a flexible fit works, try expressing its contribution in the proposed terms and put the formula back into the model. What happens to the required prediction? Before rejecting a mechanism, vary the coordinates and the terms. Even an invertible change of coordinates can turn a short formula into one outside the chosen family ([§5.2](https://fpf.tools/MMP.11:5.2)).

Different parameters can denote the same function. Recover the function or consequence needed by the receiving use. Distinguish parameters when the receiving question depends on them. Section :5.3 gives a normalization redundancy. Use MATH.7 when a change of representation has constructed inverse maps; use C.29.1 when correspondence is more general.

#### MMP.11:4.4 - Put the family into the model before using its fit

Substitute the adjustable contribution into the relations that consume it. Derive the resulting observable or answer condition with shared quantities kept shared. An error measured on an isolated contribution and an error in the coupled output are different fitting questions.

**Can we move the correction?** Inserting an unknown relation in a component before simplifying the equations can keep its inputs, outputs and connections in view. Correcting the resulting equations may be simpler. Even an exact simplification of the original model leaves open which changes it can express.

Fix one admissible component law. Carry it through the simplification and derive the correction needed in the resulting equations. For a change of state description, [derive the retained change](https://fpf.tools/MMP.9:4.1) and subtract what the model already supplies. Could identical inputs to the proposed correction require different values? If so, restore the missing distinction or keep the correction in the component. Otherwise the required values define a function on the inputs reached. Check whether one member of the proposed family supplies them all and satisfies the remaining conditions.

Repeat over the component laws you need to preserve. To claim that the new family admits only the original possibilities, also work back from each allowed correction to one admissible component law that accounts for it throughout the range. For a narrower use, check just what it requires. Can the same correction hide two different answers after a proposed change (§§4.5, 5.2)?

Represent how observations are produced. MMP.7 derives a probability law for records when probability is needed; C.16.IR uses the supplied indication relation to obtain compatible cases or bounds. Fitting an unobserved internal term as if it were measured supplies an extra premise. If that premise is unavailable, fit or constrain through the observable relation instead.

For a dynamic or implicitly defined model, obtain the consequence through its coupled equations and conditions. A good component fit does not settle whether the resulting evolution, initialization or constraints are usable. Apply the mathematical and computational method appropriate to the stated consequence; C.29.2 helps formulate its obtaining operation.

#### MMP.11:4.5 - Determine which remaining differences matter

Ask what the available observations constrain: the adjustable parameters, the unknown function over a stated domain, or a particular consequence. Use C.16.IR on the resulting observation relation. The function can remain undetermined away from the observed inputs even when its recorded values are fixed.

Establish that at least one candidate fits. Check that the requested quantity is defined for every candidate still possible. Use a common answer or a bound that settles the question. If a candidate leaves the quantity undefined, establish the missing conditions or qualify the conclusion.

**What can the fit hide?** Make two copies of the observation equations. Keep the inputs and recorded values fixed and change a contribution in the second copy. Solve equality of the records for a compensating change elsewhere. In an observed sum, an increase in one term requires an equal decrease in the sum of the others. Apply the equations at all required inputs together. A single parameter or function must meet every condition imposed on it, including restrictions on its sign, shape and domain. Substitute back in the coupled relations.

Now apply the operation of interest to both candidates. Can the same compensation survive it? Different required answers from two admissible candidates show why the records cannot settle that question. For a choice among several acceptable actions, check whether one action works across the family (MMP.16:4.3). If further discrimination matters, use the conditions that allowed compensation to [design another observation](https://fpf.tools/MMP.16:4.5).

**What must the extra observation register?** For exact linear readings write a change left invisible by the old readings as a vector `d` of differences between admissible candidates. A new row of weights `w` distinguishes this pair exactly when `w·d` is nonzero. To recover a prescribed answer, take every pair still giving different answers. At least one added row must distinguish each pair. This suffices because all candidates giving the enlarged record then agree on the answer. To use that result in choosing a measurement, derive the row from what the instrument registers, including when and over what interval. Check that the readings concern the same unknowns and can be obtained in time (§5.2). If readings are rounded or uncertain, [check whether the candidates could still produce the same record](https://fpf.tools/MMP.16:4.3).

**How much can the available data settle?** For a likelihood model, fix the parameter of interest in turn at each value under consideration. Find the best likelihood still attainable or its supremum, allowing the other parameters **and the unknown function** to adjust together. Holding the fitted function fixed can hide a compensation. The resulting profile shows how much fit each value costs. A confidence statement needs [further grounds](https://fpf.tools/MMP.13:4.3).

Compare the functions from independent fits over the input range explored by the data. Where do the functions differ, by how much, and what changes in the requested output? Check predictive accuracy against independent evidence where available. Repeat the comparison on the intended range, identifying any extrapolation. Agreement of sampled fits leaves uniqueness open. A unique answer needs mathematical or statistical grounds. A failed search can miss a compatible model.

Change the question explicitly when a new use requires it. An intervention may distinguish models with the same observational behavior. C.28.MR supplies the replacement of the affected mechanism under its causal premises. Explanation or modification of a working method can require structure beyond that needed for prediction; characterize the required explanatory use through C.2.8 and Explanation Design (EXD).

#### MMP.11:4.6 - Use the consequence or revise the family

Return the result with the family, input range and conditions that affect its use. It may be a candidate relation, a bound, a conditional prediction, a supported instruction or a located missing contribution. When the model is used to change a working method, C.32.MWA.PP receives the consequence and the conditions the proposed arrangement must preserve; MMP.22 supplies construction when the transformed mathematics does not yet yield a working rule.

Revise the part whose restriction prevents the needed result: the subject premise, permitted dependence, representation, observation relation or obtaining method. Use B.5.RR to carry a changed premise or question through the reasoning. General comparison, portfolios and improvement use the existing C.16, C.11, E.22 and E.23 methods when those questions arise.

Stop when the receiving use has a sufficient answer or the missing contribution is clear enough to obtain. Use C.11.DUA when deciding whether another observation, a richer family or further computation can improve that use enough to warrant its cost.

### MMP.11:5 - Archetypal Grounding

#### MMP.11:5.1 - Construct a response from its known shape

A normalized input u lies in [0,1]. The subject account supports a nondecreasing response r with `r(0)=0` and `r(1)=1`. Its intermediate shape is unknown. Begin with these properties, rather than choosing a straight line as the only candidate.

Choose an integrable h with `h(u)>=0` almost everywhere and `H=integral_0^1 h(v) dv>0`. Define

`r(u)=integral_0^u h(v) dv / H`.

The endpoints follow by substitution. For `u2>=u1`, the difference is the nonnegative integral of h over [u1,u2], divided by H. Thus every member is nondecreasing. These curves are absolutely continuous. Every absolutely continuous nondecreasing response with these endpoints has such a representation using its almost-everywhere derivative, but a jump response is outside this family. The needed regularity must come from the question or remain a declared restriction.

For a small calculable family, use linear segments through (0,0), (1/4,q), (1/2,1/2) and (1,1). Their slopes are `4*q`, `2-4*q` and 1. They are nonnegative exactly when `0<=q<=1/2`. Varying q over this interval gives admissible candidates even before any observations are supplied.

Suppose observations establish only the three values at 0, 1/2 and 1. Every q in that interval agrees with them. The consequence `r(1/4)<=0.6` follows for this whole family; it also follows for every nondecreasing response with the given midpoint. There is no need to identify q for that question.

Now the receiving use asks whether `r(1/4)>0.3`. Candidates q=0.2 and q=0.4 satisfy the same observations and give opposite answers. Another repetition at the three old input values does not distinguish these ideal candidates. An observation near the disputed input may help; its precision and cost belong to that new question. Alternatively, a supported additional shape relation could narrow the family.

#### MMP.11:5.2 - Retain an exchange balance without inventing its mechanism

Two nonnegative amounts x and y exchange a conserved total N. The forward and reverse rates are unknown. Use locally Lipschitz nonnegative rate functions a(x,y) and b(x,y), defined on a neighborhood of the nonnegative states being used, and construct

`q=x*a(x,y)-y*b(x,y)`,

`x_dot=-q`, `y_dot=q`.

Adding the two equations gives zero change in x+y for every admitted a and b. At x=0, `x_dot=y*b(0,y)>=0`; at y=0, `y_dot=x*a(x,0)>=0`. With these regularity conditions the continuous-time solution preserves nonnegativity. These are properties of the coupled construction. The applicability of conserved exchange to the subject remains a premise.

Even complete knowledge of q need not identify the gross transfers. For any nonnegative locally Lipschitz h, define

`a_new=a+y*h`, `b_new=b+x*h`.

The two added contributions to q are `x*y*h` and `-y*x*h`, which cancel. The whole observed evolution is unchanged. Every admissible h preserves q.

For a dimensionless instance, take a=b=1. The alternative h=1 gives `a_new=1+y` and `b_new=1+x`, yet both models have `q=x-y`. At x=2, y=1 they both predict `x_dot=-1`.

Now suppress only the reverse transfer while retaining the forward rate law. Under that causal premise, C.28.MR replaces the reverse contribution by zero. At the same state the first model gives `x_dot=-2` and the second gives `x_dot=-4`. Ordinary observations of x and y under the unchanged mechanisms cannot choose between them. For the new use we need either a sufficient bound or a way to distinguish the relevant transfers.

**Which correction can survive elimination (§4.4)?** For known N put `y=N-x`. Both original laws give `q=2x-N`. A constant and a term in x suffice. A term proportional to x alone cannot give this law on the entire interval when N is positive. Yet for that same fixed N, measure displacement from equal amounts, `z=x-N/2`. Now `q=2z` uses just one term (§4.3).

Allow N to vary between runs. At x=2, totals 3 and 4 require q=1 and q=0. A single function of x alone cannot supply both. Passing N as well restores the net law. Even with N, that law leaves the response to suppression open.

**Which reading would suffice (§4.5)?** Call the two gross transfers at this state A and B. With `q=A-B` known, their remaining changes are of the form `(d,d)`. A simultaneous exact reading `s=αA+βB` changes by `(α+β)d`. When the sum of the weights is zero it tells us only what q already gives. Otherwise `A=(s+βq)/(α+β)`. For the two models at x=2, y=1 the sum A+B would be 3 or 7. With q=1 this recovers A=2 or A=4, the instantaneous rate of loss from x just after suppression. To use this result, trace which direction of flow each sensor registers. Check that you can obtain readings for the same state before suppression with enough precision and in time for their intended use (§4.5). A total accumulated over an interval needs a law connecting it to the rates at that instant. A small sum of weights can amplify even a small error in s. This calculation alone gives no rate law for later states.

For dimensional quantities, a and b have inverse-time units, while h has inverse-amount-inverse-time units. Restoring units prevents treating the added terms as arbitrary dimensionless corrections.

#### MMP.11:5.3 - Construct probabilities while keeping boundary outcomes

A report has three possible outcomes. Let `w_i>=0` and let their sum W be positive. Set `p_i=w_i/W`. Every candidate has nonnegative probabilities summing to one. Conversely, every probability vector on these outcomes is represented by choosing w=p. Thus this construction includes zero-probability outcomes.

The weights (0,1,3) and (0,2,6) both give probabilities (0,1/4,3/4). The parameter vector is redundant even if the probability vector becomes fully determined. There is no need to distinguish those weights when the receiving question uses only the law.

A strictly positive parameterization, such as exponentiating every finite unconstrained parameter before normalization, excludes zero probabilities. It can approximate a zero closely but cannot express it with finite parameters. If the subject account rules out the first outcome, retain that zero in the construction and normalize weights for the remaining outcomes. Whether a very small nonzero value would suffice depends on the receiving question.

The constructed p is a family member, not yet an estimate from data. MMP.7 composes it with selection, rounding or other recording behavior. The appropriate statistical method then determines what the observations support. Changing the recording procedure can change that inference without changing the underlying outcome family.

### MMP.11:6 - Bias-Annotation

Familiar formulas can turn an assumed shape into an unnoticed restriction. Even for a flexible model, check which functions the chosen inputs and architecture allow it to represent (§4.3). If the result depends on how a function was fitted, check the model definition and the fitting records. What data and loss or other criterion did the procedure use? How did it choose among candidates (CMP.7 §4.4)? Leave unsupported choices open.

A subject law can also be applied outside its range or boundary. Preserve its grounds and allowed discrepancy. If no supported structural restriction is available, an unrestricted family can be a reasonable candidate for a bounded use; further structure must earn its place through the subject question.

### MMP.11:7 - Conformance Checklist

- The unknown contribution has interpretable arguments, result, domain and permitted dependence.
- The retained relations have subject grounds and an application range.
- The construction shows why admitted adjustable values preserve the required properties.
- Restrictions introduced by representation are carried into conclusions that depend on family coverage.
- Coupled effects and the relation between the modeled quantities and the observations determine the fitting or inference question.
- For a design, specify the family to test. With observations, distinguish established fit, demonstrated conflict and unresolved compatibility. Keep ambiguities in parameters, functions and consequences that can change use.
- A changed intervention or receiving question reopens the relevant contribution.
- The result can be used, qualified or passed to a named next method without requiring unrelated identification work.

### MMP.11:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Consequence | Repair |
| --- | --- | --- |
| Fit each contribution independently despite a shared identity | The fitted whole can violate the identity. | Build the shared quantity or joint condition into the family. |
| Treat a penalty as an enforced relation | A small fitting loss can conceal a consequential violation. | Match the construction and obtaining method to the allowed discrepancy. |
| Treat a finite fitted family as all admissible relations | A failure inside it becomes an unsupported impossibility claim. | State its restrictions and widen or bound the family when the question needs it. |
| Identify parameters when only a consequence is needed | Work is spent resolving distinctions that do not change use. | Use the observation relation to find which models still fit. Check that some do. Derive the consequence across them. A shared answer or a sufficient bound can settle the question (§4.5). |
| Transfer an observational fit to an intervention without modeling the mechanism change | Models agreeing on observed behavior can imply different intervention effects. | Construct the mechanism replacement and the alternatives it can distinguish. |

### MMP.11:9 - Consequences

The family carries usable knowledge through variation and fitting. It can supply a bound before a particular model is selected, or reveal why more observations of the same kind will leave the important ambiguity intact.

The cost is constructing and checking the representation. Strong restrictions reduce the search but can exclude useful candidates. A flexible family can retain more possibilities while increasing inference cost and leaving more uncertainty. Compare these costs against the result the work needs.

### MMP.11:10 - Architectural Rationale

To see what the construction preserves, substitute an arbitrary permitted choice of the adjustable part into the coupled relations. Derive the property with that choice still open (§§4.2–4.4). A shared transfer preserves a total because the same quantity enters with opposite signs. In §5.1 the response is nondecreasing because each increment is an integral of a nonnegative function divided by the positive total H. Those reasons remain available when coefficients or learned functions change.

Separating function, representation and receiving consequence also permits economical inference. Many representations of the same function need not be distinguished. Functions that agree on the needed consequence may remain as alternatives. A new intervention can make a formerly irrelevant difference decisive.

The insertion point is therefore an architectural choice in the model. It determines what the adjustable contribution can change, which relations constrain it and which results still have the interpretation the work needs. A symbolic expression and a trained network can each participate in this construction when their mathematical role is recoverable.

### MMP.11:11 - SoTA-Echoing

**How much should we leave free?** Adopt the test of coordinates and candidate terms from [Brunton, Proctor and Kutz, Discussion and Appendix B](https://robotics.caltech.edu/wiki/images/a/a3/BPK_PNAS.pdf). Sparse identification can fail when the chosen terms cannot express the law. Adapt [Rackauckas and colleagues, §2.3](https://arxiv.org/html/2001.04385v4) in §§4.1–4.3. Retain known mechanisms and, where necessary, fit the missing contribution flexibly before seeking a short expression for it. This costs an extra fit and a check in the coupled model. Use a small fixed family directly when it covers the needed variations.

**How should a required relation survive fitting?** For the conservation question in :5.2, :4.2 selects a shared transfer with opposite signs over independently fitted change laws for x and y with only a finite conservation penalty. The latter can fit observations while violating the required total elsewhere. The shared construction preserves that total for every admitted choice of its rate functions. Accept the extra derivation and restriction to conserved exchange in return for that identity; obtain the subject grounds for conservation first. When the question allows a specified discrepancy, a penalty or simpler approximate relation can be sufficient at lower construction cost. Carry the allowed discrepancy into the requested consequence. Direct constraints enforcing the relation remain another option under MMP.10.

**Where does the adjustable part enter?** Adopt the two placements in [Dyad’s model discovery guide](https://help.juliahub.com/dyad/stable/analyses/udes.html). [Micluta-Campeanu and colleagues, §§2.1–2.2](https://arxiv.org/html/2603.15943v1), use correction after structural simplification in a thermal application, with options for reduction and symbolic replacement. This can avoid constructing separate component corrections. In §4.4 we derive which variations survive the move. In §5.2 an exact net law still loses the information needed to change just one transfer.

**What does fitting resolve?** Adapt [Loman and Baker, second preprint edition (2026), §§2.4, 3.2, 3.4 and S2](https://arxiv.org/html/2510.14140v2#S3.SS2) in §4.5. A change to the function can cancel a parameter change. Let it vary when assessing the parameter. Compare fitted functions on the data range and check predictions separately. Several fits can expose sensitivity at a cost in computation. Agreement in a finite sample cannot establish uniqueness. For exact observations a single admissible pair can show the ambiguity. We use its compensating changes to derive what else one would have to measure (§5.2).

Revisit the chosen family when new subject knowledge changes its restrictions, a different observation changes what is distinguishable, a new use needs a formerly discarded difference, or another construction supplies the needed result at lower cost.

### MMP.11:12 - Relations

- **MMP.10** constructs representations and the conditions making them admissible. **MMP.9** derives an unknown contribution caused by reduction and can use a constructed family to replace it.
- **A.3.3.TR** composes a rule of change; **C.29.1** relates model consequences to their receiving use; **C.29.2** constructs the needed computation.
- **MMP.7** supplies the recording probability law. **C.16.IR** determines what the resulting indication relation resolves. **MMP.8** uses the available information in a choice question.
- **C.28.MR** constructs the changed mechanism for an intervention. **B.5.RR** revises reasoning after a changed premise or question.
- **C.2.8 and Explanation Design (EXD)** characterize the explanatory contribution needed by a reader. **MMP.22** constructs the working rule from a mathematical change, while **C.32.MWA.PP** and **A.3.1.MV** compare its practical arrangement and retain its consequential variation.
- **C.11.DUA** compares a further modeling contribution with its cost; general model comparison and improvement use the existing framework methods.

### MMP.11:End

## MMP.8 - Formulate Information-Dependent Choices Mathematically

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.8:1 - Problem frame

Use this pattern when a mathematical problem mixes quantities you may choose with quantities you do not control, or when a proposed solution depends on information that arrives too late. A solver can find a configuration for each possible circumstance while leaving you unable to select one in advance. A simulation can show a successful continuation because it chose an environmental value that the acting system cannot choose.

Start with the result the working arrangement must achieve. When the choice is yours to model, identify the participants who can act, the choices available to each, and what each can know in time. A proposal for one action can then be checked directly. For a proposed rule, check whether its prescribed choice can be made from the information available at the time. The rule may assign different actions in circumstances the chooser cannot distinguish. For one chooser who must guarantee success in every case, find which actions work in all circumstances compatible with each possible report. Check that one allowed rule can make these choices together (§4.4). For a probability or expected-loss requirement, evaluate the outcomes of a rule using the timely information and any permitted randomization under that criterion. For joint action, establish that the participants’ own choices can produce the required result together. A conflict can require a different policy, information or decision time. A rule that already meets the requirement can be used as it stands.

The result is a mathematical formulation of the available choices and the requirement they must satisfy, including their dependence on information. It can establish a feasible fixed choice, a policy, a counterexample to the proposal or the missing contribution. This is a general modeling method for design, prediction and control questions. Use it to formulate the question before selecting a solver or a control algorithm.

The finite examples need elementary sets, inequalities and the meanings of 'there exists' and 'for every'. More demanding cases can require optimization, stochastic processes or control theory. If the answer condition and available information are already correctly formulated, use C.29.2 or the applicable computational method to obtain the result.

### MMP.8:2 - Problem

A mathematical unknown can represent a decision, an unobserved state, an external input or a quantity constrained by other relations. Treating every unknown as a free decision lets the solution change the problem's circumstances to make the requested result possible.

Timing introduces another error. A family of solutions indexed by the true circumstance can be mathematically valid while requiring an observation that the acting system never receives. Separately optimizing every future case then grants foresight that the described method lacks.

Which quantities can be chosen, on what information, and what result must the choice achieve? The quantifiers in the formulation must express those dependencies.

### MMP.8:3 - Forces

| Choice | Consequence |
| --- | --- |
| One decision or an adaptive rule | An adaptive rule can use later observations but needs a realizable way to receive and act on them. |
| Possible success or required success | A successful case can support possibility while leaving a guarantee unresolved. |
| Unknown state and random state | An uncertainty set permits several values; probabilities require an additional model. |
| Strong requirement and useful feasibility | A guarantee across an oversized circumstance set can reject useful choices; changing the set changes the claim. |
| Mathematical existence and an obtainable rule | A policy's existence can matter before an affordable construction is known. |

### MMP.8:4 - Solution

*Who can choose what, on which information? What else can happen? What do we have to secure in each circumstance? What may we average? Can one rule meet all the requirements? If it fails, which change would help?*

Separate choices from circumstances, express the relations that must hold and state what information each chooser may use. Construct the policy or establish the requested consequence for the range in the commission. A pair of circumstances that requires conflicting responses can reveal a failure. A common permitted action or a general argument can settle the question directly.

#### MMP.8:4.1 - Name choices, circumstances and consequences

Start from the question in the work. Trace the consequences of a successful and a failed response for each participant. Find out whose losses could be offset by gains elsewhere and which outcomes matter in their own right. Check separately what was promised to each participant. Trace the result sought back to an input or operation that could affect it. Check the instructions or ask the performer which settings they can actually change by the deadline. Distinguish other participants’ choices from environmental conditions and consequences. Let a denote the choice and w the circumstance. Give both their domains and meanings. A choice can be an arrangement, an input, a rule for later actions or another object the work can construct.

Use the subject relations to connect them to a result. For a deterministic model, a consequence may be written y=f(a,w). An implicit relation R(a,w,y) can retain several possible consequences. Additional unknowns can describe forces, flows, internal states or other quantities jointly constrained by the model. Acausal equations can constrain these quantities without making them free controls.

State what the question requires of the result. For a required action, check that at least one outcome exists under each circumstance where it must work. A missing outcome calls for checking the model or rejecting the action. If the question asks whether every permitted behavior meets a condition, a solver's ability to find one favorable y does not settle it. If the work can select among the permitted consequences, represent the mechanism that gives it that choice. A.3.3.TR supplies the relevant state-change or interaction rule.

#### MMP.8:4.2 - Recover the order and availability of information

For each decision, trace the observation from its source to the chooser. Compare the time of receipt and interpretation with the times at which action is still possible. Include missing or late reports among the possibilities when the decision cannot wait. Express the available observation as h(w) when it is a deterministic description of the circumstance. It may reveal only part of w. For a guarantee with a noisy observation, the possible observations at each w may suffice. If risk, expectation or another probability is required, use the relevant conditional law or enough bounds on it to decide the question. An unknown fixed w can index a family P_w of observation laws without having a probability distribution itself. A population average refers to a joint distribution of circumstances and records. Determine which features of that distribution can change the answer. If the conditional risk is at most the same bound in every admitted circumstance, any population average of those risks satisfies the bound too. To claim that protection for every mixture including populations concentrated on a single circumstance, test each circumstance separately (§5.2). MMP.7 constructs the recording law when it is needed.

A deterministic policy pi selects an action from the information available: `a=pi(h(w))`. Two circumstances with the same h(w) must therefore receive the same action. Under a randomized policy based on that information alone they receive the same distribution of actions. This uses MATH.2's condition that an answer remains constant on cases identified by a description. Here the observation determines those groups. The information restriction is often called nonanticipativity: the policy does not use distinctions the decision-maker has yet to observe.

If different participants control parts of the action, first identify the decisions you may prescribe. For those decisions choose a policy for each participant using the observations that participant can receive in time. For two such decisions with local reports h1(w) and h2(w), the joint action has the form (p1(h1(w)), p2(h2(w))) unless timely coordination gives them more information. An action selected from both reports may be possible for a coordinator and impossible for the two local choosers. Which choices must remain open to the same participant or to another? Check that each promised option remains available. Where success is due for any permitted choice, keep the policies fixed and follow every permitted combination. A response can depend only on what the responder can learn about the choice in time.

For repeated interaction, use the observation history available at each decision. A policy may remember earlier observations or actions. Omitting that memory is a substantive model choice. Global termination is unnecessary when the question concerns a continuing response; specify the response or progress condition that matters under the admitted inputs.

If an earlier action changes what can be observed, make h depend on that action and describe the cost and timing of observation. If action also changes the circumstance distribution or evolution, include that relation. C.28 supplies the causal-use question and the policy's permitted pre-action information; C.28.MR constructs the mechanism replacement. A changed distribution cannot be inferred from a favorable selection of historical cases alone.

#### MMP.8:4.3 - State the required quantifiers and performance criterion

For a deterministic success condition G(a,w), these are different questions:

| Working question | Mathematical statement |
| --- | --- |
| Is there some successful combination? | There exist a and w with G(a,w). |
| Does every circumstance have a successful action, if it were known? | For every w, there exists a with G(a,w). |
| Can one action be selected now that succeeds throughout the admitted circumstances? | There exists a such that, for every w, G(a,w). |
| Can an observation-dependent rule succeed throughout those circumstances? | There exists an allowed policy pi such that, for every w, G(pi(h(w)),w). |

Check what was asked or promised. To assess feasibility with the circumstance known, allow the action to vary with it. For a promise made in advance, find out when the action becomes binding and which reports can still reach the chooser by then. Use the first two rows to investigate possibilities or limits even if you cannot justify either of the guarantees in the last two. A stronger claim can require a different action or information source.

When the receiving use permits failures with a stated probability, name the event and the randomness over which that probability is calculated. For unknown fixed w and random observation O, the question may require `P_w(failure of pi(O)) <= epsilon` for every admitted w. If w itself is modeled as random and the question concerns performance averaged over circumstances, the average is taken over w and O together. If the available conditional results already establish the requested value or bound for every admissible mixture, use them. Otherwise obtain the features of the joint law, such as mixture weights, that affect that answer. An expected cost needs the same choice of what is averaged. Listing possible circumstances specifies neither their probabilities nor the objective. Feasibility, expected performance, tail risk and worst-case performance are alternative questions with different consequences. Use the common choice and characterization methods to decide which matters to the work.

Preserve dependence within the circumstance set. Independently combining several ranges can create impossible circumstances and overstate a requirement. Conversely, excluding an inconvenient circumstance changes the range of the conclusion and needs a subject reason or an agreed narrower use.

#### MMP.8:4.4 - Construct or refute a usable choice

For each circumstance w, let A(w) contain the feasible actions meeting the requirement. For a guaranteed result in R, keep a only if some y satisfies R(a,w,y) and all such y meet the goal. For a fixed robust choice, seek an action in the intersection of A(w) over the admitted circumstances. An empty intersection refutes that fixed-choice requirement.

For an observation-dependent guarantee, group circumstances by the observation they produce. For each obtainable observation o, intersect A(w) over the circumstances with h(w)=o. An action in this intersection works throughout that observationally indistinguishable group. For a prescription in a finite problem with no constraints linking the choices, pick one action from each intersection. If the chooser must retain particular actions and success is due whichever they take, each must belong to the intersection for that observation. Solve linked choices together. One empty intersection proves that this observation cannot support the required policy. This construction assumes that the chooser sees the observation defining the group and can carry out the action. For several local choosers, prescriptions for different joint reports must agree in each prescribed component wherever its owner receives the same local report.

For a noisy observation and an all-cases guarantee, construct the pairs (w,o) from the realizations the observation mechanism admits. An admitted error can have probability zero. Keep its consequences in a guarantee covering every permitted occurrence (§5.1). An almost-sure requirement allows a set of failures of probability zero under the specified law.

For a received report o, first check that at least one circumstance is compatible with it. If none is compatible, return the conflict between the report and the observation model under C.16.IR:4.4. A universal statement over an empty set supplies no guarantee for the situation that produced the report. For a guarantee covering every admitted outcome, intersect A(w) over all members of the nonempty compatible set. For a probability-of-success requirement, use the conditional family or joint law chosen in §4.3. The set of allowed pairs alone supplies no probability weights.

**Can we keep a promise to each participant and improve the average?** Suppose a finite set of circumstances, reports and actions, with one decision based only on the report. Try a rule. Hold one circumstance fixed. Consider each report it could generate. Multiply the probability of that report in that circumstance by the chance of success there under the prescribed response. Sum over those reports. Check the required minimum for that circumstance. Use the same rule throughout. A response to one report contributes to every circumstance that can generate it.

With fixed instructions, try one action per report. Where an independent draw is permitted, use a distribution of actions for each report and weight their success probabilities by their shares of the draw. Require the same distribution wherever that report is received. If the aim is also to maximize average success, weight each circumstance by its probability and compare the resulting averages across qualifying rules. To find out whether a distinction in the report is needed, repeat with the same response required wherever the distinction is lost ([C.11 §4.2.2](https://fpf.tools/C.11:4.2.2)).

**How can we find the best draw with two possible circumstances?** Suppose each calls for its own action and only that action succeeds. Both actions are always available. Use a finite set of reports with known probabilities `u` in the first circumstance and `v` in the second. For each report let `x` be the probability of choosing the first action. Assume we can set each probability independently anywhere from 0 to 1 and the draw affects only this choice. To secure chances of success of at least `a` and `b` respectively, we need

$$
\sum u x \geq a, \qquad \sum v x \leq 1-b.
$$

The first sum is success in the first circumstance. The second is failure in the second. How much of that failure allowance should we spend? Take all gains with `v = 0` first. For positive `v`, increase each `x` from 0 to 1 in decreasing order of `u/v`, breaking ties arbitrarily. Stop at the allowance, using a fraction of the last report if needed. This gives the largest possible first sum. If it falls short of `a`, the promises are incompatible.

Why this order? At any fixed expenditure, moving a share of the allowance from a lower ratio to a higher one raises the first sum. Fill the highest ratio first by such transfers, then the next. Equal ratios allow the same transfers without loss. So at every expenditure the ordered construction gives at least as much success in the first circumstance as any rival, with exactly the same success in the second.

To maximize average success, keep the part of this construction satisfying both promises. Weight the two success rates by the frequencies of the circumstances. Between successive full reports, both rates and their weighted average vary linearly with the expenditure. Compare the average at the two ends of the feasible range and at every change of report in between. If the draw is restricted, return to the permitted rules. Rounding the fractions can break a promise (§5.2).

For infinite spaces or long-running interaction, these relations still specify the question, but a usable policy requires the corresponding mathematical and computational construction. A pointwise existence argument does not automatically provide an effective rule. C.29.2 addresses that obtaining work; the present method retains the information restrictions in what it asks the computation to produce.

To refute a given policy’s guarantee for every allowed outcome, show either that the required action cannot be performed or that an allowed outcome violates the requirement. If the work needs control over which outcome occurs, establish the selection mechanism or keep the conclusion conditional.

#### MMP.8:4.5 - Interpret the result and change the working method

Return the action, policy or obstruction to the original requirement. Trace a case or changed condition when its interpretation remains in doubt. A proof covering the permitted information and actions can settle the original order directly. If a planned response depends on a distinction absent from the available observation, revise the observation, defer the decision, choose a more tolerant action or change the stated goal with the responsible party.

Compare these options by what they change and cost. A more informative observation can enlarge the feasible policy set, but it may arrive too late or cost more than a sufficient fixed choice. C.11.DUA supplies that comparison. An infeasible guarantee can still leave a useful bounded, conditional or risk-qualified proposal.

For a working-method change, explain who or what supplies the observation, what result it provides, when it becomes available and what the receiving action does with it. B.1.5.CM constructs the proposed Method whole; C.32.MWA.PP connects its execution with the available performers and provision. These connections show how the participants can obtain the observation and act on it.

### MMP.8:5 - Archetypal Grounding

#### MMP.8:5.1 - Choose a preload before or after learning an external load

An ideal static arrangement has a downward load w, an adjustable upward preload a and a residual y=w-a. A later use requires `abs(y)<=1/4`. The load is either 1 or 2, and a can be any value from 0 to 2. The relation is a supplied illustrative mechanical model; use it here to formulate the choice and the information available before it.

If w=1, acceptable choices form `[3/4,5/4]`; if w=2, they form `[7/4,2]` after the actuator limit is applied. Both sets are nonempty, so each known load has a feasible choice. Their intersection is empty. No one preload chosen before distinguishing the loads can meet the requirement for both.

Suppose a reading available before adjustment reports which of the two loads is present. The policy `a=w` then meets the requirement. A reading received only after the preload is locked cannot support that policy at the relevant decision.

Now the tolerance is relaxed to 3/5. The acceptable intervals overlap from 7/5 to 8/5, so `a=3/2` works before any reading. Additional measurement is unnecessary for this revised requirement.

**Can we ignore an error of probability zero?** Keep the relaxed tolerance. Let the reading be `O=w+E`, with E uniform on [−1,1] and both endpoints admitted. Suppose the controller sets the preload to 2 on a reading of 0 and to 3/2 otherwise. For load 1 and error −1 the residual is −1. That failure has probability zero. For load 2 the reading cannot be 0. The rule succeeds almost surely for each load but fails the requirement covering every admitted error (§4.4). Keeping 3/2 even on a reading of 0 restores the guarantee.

#### MMP.8:5.2 - Decide which participant gets a scarce resource

Two work requests, L and R, may need the only available resource. Exactly one needs it. Allocation succeeds when the resource goes to that request. The instruction must choose L or R deterministically from one report received before allocation.

With no distinguishing report, there are two constant instructions: always allocate to L or always allocate to R. Each fails in one circumstance. A truthful timely report permits an instruction that follows it and succeeds in both. A report arriving after allocation cannot supply that choice.

Now the timely report is noisy. The observing procedure independently chooses one of two channels with equal probability, then sends its L/R report without naming the channel. The model supplies these conditional reporting probabilities; the remaining probability in each row produces the opposite report:

| Channel | Actual request needing the resource | Probability of a correct report |
| --- | --- | ---: |
| 1 | L | 0.9 |
| 1 | R | 0.5 |
| 2 | L | 0.7 |
| 2 | R | 0.9 |

Use MMP.7 to remove the unrecorded channel by summing over it. For fixed circumstance L, `P(report L)=0.5*0.9+0.5*0.7=0.8`. For fixed R, `P(report R)=0.5*0.5+0.5*0.9=0.7`. These conditional probabilities require no assumption about how often L or R needs the resource.

There are four deterministic instructions from one two-valued report:

| Instruction | Success probability in fixed L | Success probability in fixed R |
| --- | ---: | ---: |
| Always allocate to L | 1 | 0 |
| Always allocate to R | 0 | 1 |
| Follow the report | 0.8 | 0.7 |
| Choose opposite to the report | 0.2 | 0.3 |

Suppose we ask for at least a 0.65 chance of successful allocation both when L needs the resource and when R needs it. Following the report achieves this. None of these instructions gives a zero-failure guarantee. The conditional laws are sufficient to make both statements while the circumstance remains unknown and fixed.

Change the question to average success in a stream of requests modeled as L with probability 0.95 and R with probability 0.05, retaining the channel procedure. Following the report gives `0.95*0.8+0.05*0.7=0.795`. Always allocating to L gives 0.95; always allocating to R gives 0.05, and choosing opposite to the report gives 0.205. The instruction with greatest average success among the four is now always L. It still fails in fixed R.

Before adopting an instruction, check whether a gain on frequent requests can offset a loss on rare ones. Look for a separate promise to each recipient before choosing by the average.

**How high can average success be if the dispatcher promises each side at least a 0.65 chance of receiving the resource when that side needs it?** Of the four instructions, only following the report meets the minimum for each request. Its average of 0.795 is then the best we can do with a deterministic instruction on this report. Could we withhold the report and let the dispatcher draw lots? Let `p` be the chance of choosing L with no information about which request needs the resource. We would need both `p ≥ 0.65` and `1 − p ≥ 0.65`. Even this extra freedom cannot meet the promises without some information. The report can thus make service on the agreed terms possible even when it adds nothing to the best average attainable without those terms.

Either report can arise when L needs the resource and also when R needs it. Neither report leaves an action that is certain to work. The promise concerns the chance in each circumstance over the reports it generates (§4.4).

**What could the dispatcher gain by drawing after the report?** Permit an independent draw while keeping the same reporting procedure. For a report of L the two probabilities in §4.4 are `u = 0.8` and `v = 0.3`. For a report of R they are 0.2 and 0.7. Give L priority on reports of L first, since `0.8/0.3 > 0.2/0.7`. Always serving L on that report uses 0.3 of the 0.35 failure allowance in circumstance R. This leaves 0.05. On a report of R, serve L with probability `0.05/0.7 = 1/14` and R otherwise.

Why spend the rest? For each increase in the chance of choosing L on a report of R, the average changes at the rate `0.95 × 0.2 − 0.05 × 0.7 = 0.155`. It increases on reports of L as well. The best permitted rule therefore uses the full allowance. It gives L a success probability of `0.8 + 0.2/14 = 57/70` and R exactly 0.65. Average success rises from 0.795 to about 0.8061. If only the average mattered, both increases would still pay and the dispatcher would always choose L.

For guaranteed success, seek a way to obtain a truthful report in time. If the job allows both requests to be served, consider providing enough resource for both. Compare the cost of those changes with the consequences of accepting a mistaken allocation, using C.11.DUA. A changed channel, recorded channel identity or permission to randomize the instruction changes the information or choice set; formulate the revised question accordingly.

#### MMP.8:5.3 - Find a strategy, rather than an answer chosen with future knowledge

A program repeatedly receives a bit b and emits a bit a. The task is to match the input on every round. If receipt precedes emission, the rule `a=b` works on every round. If emission must precede receipt, each possible future bit has a matching answer, but no deterministic rule using only the earlier history can guarantee a match against every admitted next bit.

To see the failure, hold the earlier history fixed. The rule chooses either 0 or 1. Both next input bits are still admitted, including the opposite one. That continuation refutes the guarantee for this history. Inspecting more successful traces cannot remove it.

Now ask how often the bits match if successive inputs are independent fair bits and the program has no advance information about the next one. Any earlier choice then matches with probability 1/2 in one round, including a randomized earlier choice independent of the next bit. If the next bit remains fair given the full past and the current choice at each round, even after every earlier match, the chance of matching all N is `2^(-N)` by multiplying those conditional chances. These probabilistic claims use the new input assumption. They do not establish success against every input stream.

This is a continuing computational interaction. The same timing constraint applies to a team or controller: a response can use only information available before it acts.

### MMP.8:6 - Bias-Annotation

Optimization tools encourage viewing every variable they can assign as an available choice. Recover the subject meaning of each unknown before interpreting a solution. A second bias is to make robustness the default goal. State the receiving requirement first; a conditional answer or an explicitly accepted risk may be more useful than an infeasible all-circumstances guarantee.

### MMP.8:7 - Conformance Checklist

- Are choices, circumstances and consequences distinguished by what the acting system can change?
- Is each decision assigned to a participant who can take it using the information available there in time? Where choices are distributed, do the local rules work together under the allowed combinations?
- Do the quantifiers express the intended possibility, guarantee, policy or probabilistic question?
- Are dependent circumstances and remaining possible outcomes preserved in the formulation?
- Does a witness, empty intersection, policy or bound have the claimed meaning?
- Does the result answer the question about the choice, support the requested action or change of method, or identify what is still missing?

### MMP.8:8 - Common Anti-Patterns and How to Avoid Them

| Failure in this work | Repair |
| --- | --- |
| A solver picks a favourable circumstance and treats it as the performer’s choice. | Trace what the performer can change by the deadline. One favourable circumstance may settle possibility. For a guarantee, cover every circumstance in scope. For a risk limit, identify the event and which uncertainties the probability covers (§§4.1–4.3). |
| A separately optimal action for every future is presented as one available strategy. | For each chooser, group histories by what that chooser can tell in time. Use one choice per group for a deterministic rule. For a randomised rule, use the same distribution within each group and only draws the choosers can actually use or share. Test the resulting choices together under the promised criterion (§§4.2–4.4). |
| A favourable outcome or an empty set of outcomes passes for guaranteed performance. | Establish feasibility and check the goal over all allowed outcomes. |
| A larger uncertainty set is called safer without examining its subject meaning or cost. | Check which circumstances can occur together. Trace the effects of a failure in each case and check what protection the work calls for and which cases any agreement covers. |
| The team insists on a better observation just to choose an action even though one action already works in every case. | Use the common action if it suffices. Meet any separate observation requirement. Weigh what an optional observation could add against its cost. |

### MMP.8:9 - Consequences

The formulation prevents computation from supplying unavailable control or foresight. It can expose a useful change to observation, timing or the requirement before optimization begins. It can also be harder to solve than its scenario-wise surrogate; that extra difficulty reflects the work’s requirement.

### MMP.8:10 - Architectural Rationale

Quantifier order and permitted dependence express different aspects of the working problem. 'For each circumstance there is an action' concerns a family of possible solutions. An executable policy also needs a way to select its action from obtainable information. For a finite deterministic rule, try one response per distinguishable report for each decision the rule may settle. Keep the response fixed wherever its performer has the same information. Who must remain free to choose? Check that they can still exercise each promised option, even if they made the preparation themselves. For a guarantee, test the combined responses in every admitted circumstance and for every combination of those choices the promise covers (§4.4). If randomisation is permitted, establish which draws the participants can use and how they affect the required probabilities.

This mathematical formulation can describe physical adjustment, resource allocation or computational interaction. Its source premises and available actions differ across those practices. The method keeps those differences explicit while reusing the same reasoning about choices and information. It complements FPF's continuation and computation methods by constructing the mathematical answer condition they consume.

### MMP.8:11 - SoTA-Echoing

[Boyd and Vandenberghe, Convex Optimization, section 4.1](https://www.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf), distinguish the feasible set from the objective and transformations of a problem. Adopt that separation in :4.1 and :4.3. The present finite constructions do not require convexity; the book's convex solution guarantees apply only under their conditions.

[Ben-Tal, Goryashko, Guslitzer and Nemirovski, Adjustable robust solutions of uncertain linear programs (2004)](https://doi.org/10.1007/s10107-003-0454-y), develop adjustable decisions alongside choices fixed before uncertainty is revealed. Use this distinction when formulating information-dependent choices. Their tractability results concern restricted adjustable decisions under the paper’s assumptions. They do not extend to unrestricted policies in general.

[Duchi, Optimization with uncertain data (2018), sections 1 and 6](https://web.stanford.edu/class/ee364b/lectures/robust_notes.pdf), compares uncertainty-set requirements with probabilistic ones and makes choosing the uncertainty set a modeling question. Adopt that choice explicitly; no worst-case objective is imposed by this pattern.

[Vayanos, Georghiou and Yu, Robust Optimization with Decision-Dependent Information Discovery, version 3 (2022)](https://arxiv.org/abs/2004.08490v3), treats actions that affect when uncertainty can be observed. Carry that extension into :4.2 and the return to method design. Its algorithms address the robust optimization problems studied there.

The interval, allocation and bit-response examples are constructed demonstrations of the method under their stated assumptions.

### MMP.8:12 - Relations

B.5.FM and C.29 connect the work's question to its mathematical formulation. A.22.CGUS exposes allowed continuations; A.3.3.TR constructs the behavior relation. MMP.7 supplies a missing observation law for probabilistic uses. MATH.2 explains the identification of cases that preserve a requested answer; here grouping by available information determines which actions a policy can distinguish. C.29.2 obtains a computation for the formulated question and C.29.3 examines realization. C.28 governs causal claims when acting changes the represented world. B.1.5.CM uses the result to construct the composition of observing, deciding and acting Methods; C.32.MWA.PP compares the needed contributions, timing and provision.

MMP.8.SD refines this formulation for continuing decisions. It constructs a decision-sufficient state or belief, transitions and observations, and the relation between a present choice and its later consequences. Use that refinement when the one-step formulation leaves a consequential continuation unresolved.

### MMP.8:End

## MMP.8.SD - Construct a Sequential Decision Model from Information and Consequences

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use.

### MMP.8.SD:1 - Problem frame

**Use this when a choice changes what can be done or learned later, and comparing its immediate result does not settle the useful course of action.** You might reserve a resource for a later request, inspect an unfamiliar document before choosing how to process it, or pursue a target whose attainment depends on several moves.

Start from a later choice or task. Trace what you could learn or use by then. Look for a permitted first action that could change that information, the time left, the stock available or what can still be done. Compare it with another permitted action where there is one. Waiting may be an option. Even a compulsory first action can produce different observations. For each action, write what becomes available before the next choice and what the next choice can change. This small decision tree often reveals the missing resource, remembered event or uncertainty that a proposed “current state” has discarded.

The object being constructed is a **sequential decision model**: a mathematical account connecting available information, allowed actions, subsequent observations and accumulated consequences. Its result lets a reader compare a present action together with an admissible continuation. A continuation is the later policy: a rule for choosing actions from the information available then.

This is the sequential refinement of **MMP.8 - Formulate Information-Dependent Choices Mathematically**. It retains that pattern's separation of chosen quantities, uncontrolled circumstances and information available at each choice. It adds the construction of a state sufficient for the selected decision problem and the relation between current action and remaining consequence. A short history tree is a valid starting model; a compact state becomes useful when the tree repeats questions or grows too large.

A reader can work the finite cases with conditional probability, finite sums and maxima, or with sets of possible outcomes. For continuous, constrained or indefinitely continuing models, the argument requires preparation in stochastic control, decision theory or the applicable field. If you obtain it from another contributor, supply the timing, allowable actions and consequence criterion, and ask for the model and its limits.

**Not this pattern when** the useful comparison is already a single choice with no consequential continuation. Use MMP.8 directly. If the decision model is adequate and only its solution is expensive, the next work is computational. If the difficulty is deciding whose interests or which consequences should count, use the applicable decision or strategy practice to obtain that choice from whoever has authority to make it.

### MMP.8.SD:2 - Problem

A record of the present can omit information that changes a later action's availability or value. A forecast can predict the next reading correctly while omitting an accumulated loss that matters at the end. A plan can also give its future decision maker information that will arrive too late.

These defects can survive accurate computation. Optimizing a model of the latest observation, a guessed hidden state or immediate payoff may return the best answer to a different problem. Conversely, retaining every observation and solving for every possible future can cost more than the decision warrants.

The modeling question is: **what information and consequence account make the present choice and its continuation comparable, under the conditions of use?**

### MMP.8.SD:3 - Forces

| Force | Tension |
| --- | --- |
| Useful memory | A compact state saves work, but merging histories can remove an allowed action or change its consequences. |
| Information timing | Later observations support conditional action, while a plan chosen now cannot depend on their unrealized values. |
| Present and later consequences | A locally attractive move may consume a resource, remove an option or change what can be learned. |
| Criterion choice | Expected total gain, probability of meeting a target and worst possible loss can prefer different policies. |
| Affordable adequacy | Exact reconstruction of the hidden state may be unnecessary; an adequate comparison or bound can settle which action to take. |
| Model and computation | A correct solver can answer a deficient model, and an adequate model can remain computationally difficult. |

### MMP.8.SD:4 - Solution

Construct the information available at each choice, retain what determines the relevant continuation, and derive the accumulated consequence of a policy. Use that derivation to locate the premise responsible when a changed condition alters the answer.

#### MMP.8.SD:4.1 - Fix the decision times and the consequence being compared

Recover from MMP.8 the choices, uncontrolled circumstances and information available before each choice. Mark the order of observation, action, transition and consequence. Include delays, commitments and stopping opportunities when they change what can be done.

For decisions at times `t=1,…,T`, let `H_t` be the available history immediately before action `A_t`. It contains received observations and known previous actions. Include a realized gain or cost in this history only if the decision maker can know it then. A policy `π_t(H_t)` selects an allowed action from that history; randomization is an additional allowed operation when the problem permits it.

State the consequence criterion supplied by the receiving use. One common finite model maximizes

    J(π) = E^π[R_1 + R_2 + … + R_T + G].

Here `R_t` is the gain at decision step t, `G` is a terminal contribution, and the expectation uses the trajectory law induced by policy π and the model. Gains can be negative costs. Their addition presupposes a common meaning and scale. Specify the initial information or distribution under which policies are compared.

An expected sum is one choice of criterion. For a target such as “finish with at least k points,” the consequence can instead be the terminal indicator, equal to 1 when the target is met and 0 otherwise. Its expectation is the attainment probability. For several criteria, retain their comparison or trade-offs until an applicable choice method supplies a selection rule. A scalar “reward” does not decide that rule.

Use a horizon or stopping condition appropriate to the work. Assign the consequences left at the horizon, such as unused stock or unfinished obligations. A discounted sum gives later gains smaller weights; choose that meaning deliberately. Shortening a computational planning window does not make omitted consequences disappear.

#### MMP.8.SD:4.2 - Construct how an action changes the world and the available information

Write the transition and observation account for each allowed action. For a finite stochastic model, choose an underlying state X that retains the information needed for the transition account. One possible representation is the joint law

    K_t(x', y, r | x, a)
      = modeled probability of next state x',
        next observation y and current gain r
        when action a is applied in state x.

This representation assumes that, given x and the applied action a, the omitted history does not further change the law. Retain a missing historical distinction when that assumption fails. Using a joint law permits dependence between the transition, observation and gain. Factor by the chain rule (MMP.7). A shorter conditioning history needs grounds for the omitted dependence to disappear. A deterministic rule or a relation of possible successors can replace probabilities when that is what the available knowledge warrants.

Identify the source of these relations. Take the modeled consequences of applying the action from an applicable subject model. Establish how the observations in this setting are recorded and when they become available, using MMP.7 if their observation model needs constructing. An intervention model through C.28.MR can supply the changed mechanism. A conditional association among logged actions and outcomes is not automatically the law under a new policy.

An action can change both the subject and what the next decision maker will know. An inspection might consume time, disturb an object and produce a reading. Include each effect that changes the policy comparison. If two participants receive different observations, preserve their separate information; a policy using all their private information would require a means of sharing it before the choice.

For a small problem, enumerate the allowed actions and possible next observations at each history. Label branches with probabilities or allowed circumstances and gains. This tree supplies a reference calculation before any compression.

#### MMP.8.SD:4.3 - Retain a state sufficient for the selected continuation

Start with a later choice or a consequence that matters during the work or at the end. Trace what makes it possible back to earlier observations, commitments and resources. Try retaining what the chooser can still know of those conditions, such as the energy left after serving a request (§5.1). Write this proposed summary as `Z_t=s_t(H_t)`. It may be an observed state, a history window, a set of possibilities or a belief: a probability distribution over the hidden state conditional on the available history.

When the retained state is a belief, A.3.3.PI:4.4 supplies its prediction and observation update under a specified model. Use that distribution and update here. Include uncertain fixed parameters or other remembered quantities when they affect future consequences. A point estimate can discard differences that change an action's value. A posterior over physical coordinates alone can also be insufficient when a resource budget or terminal target depends on the past.

For the expected additive criterion in :4.1, a constructive sufficient test compares any two admitted histories at the same decision time having the same proposed Z. For every action covered by the model, determine whether those histories give:

- the same allowed actions;
- the same conditional expected current gain;
- the same conditional law of the next retained state after the action.

At the terminal time, the conditional expected terminal contribution must also depend only on the retained state. Supply an initialization and an update from retained information, the action taken and the next received observation. These conditions let the continuation calculation use Z in place of the full history. A decision may need less information than this sufficient test requires.

The comparison covers the actions and histories for which the policy is to be used, including alternatives to the former policy. A match only along recorded behavior can hide distinctions that another action makes consequential. Predicting irrelevant observations is unnecessary when their differences affect neither the criterion nor future choices.

**Which policies are we keeping?** Even with the same physical transitions, rewards and best expected value, losing a signal can rule out a policy that relied on it. For an earlier deterministic policy, hold the task fixed and try to choose each action from what the performer will still have, including earlier actions and any retained evidence. At each decision, could two histories that now look alike call for different actions under that policy? If so, the performer cannot reproduce it from those observations. If the required action agrees throughout each such group, assign that action to the group. Check that the performer can identify the group and act in time, starting from one feasible preparation. Carry this check through all histories that the policy can encounter under the intended conditions. A choice in the old model also needs an available counterpart with the required consequences. To preserve a choice **among** policies, establish when the choice is made. Can one preparation support every option still due? At each decision group the possible policy choices and histories by what the performer can tell in time. Can they make the required move across each whole group? Instructions for just the next move can suffice. Identify the policy itself where that is also due. For one optimal decision rule, it can suffice to retain the grounds for finding and implementing one that attains the value ([MMP.22 §4.3](https://fpf.tools/MMP.22:4.3)).

When the retained state fails the sufficiency test for expected gain, determine whether the difference affects the requested value, explanation or choice. Restore the missing distinction when it matters to that result. An unspent resource, elapsed time, accumulated amount or belief over an unknown mode can be the needed addition. If the repair is expensive, retain the history tree, restrict the claimed use, or use a bound sufficient for the present comparison. Two histories with different forecasts can still support the same action when that action dominates under both.

For an approximate summary, determine how its errors can change the action comparison. Carry errors in current gains and in expected continuation through the selected horizon, using an applicable bound or model criticism. If computed action values each have justified absolute error at most e relative to the intended model and criterion, a largest value more than `2e` above every rival has the same maximizing action. If the margin test is inconclusive, examine the differences between complete action values under the same admissible errors. An uncertain additive gain common to the alternatives cancels in their difference. Their order may therefore be known even while their individual values remain uncertain. To recommend one maximizing action, it suffices to establish that it does at least as well as every rival throughout the uncertainty. A claim of a unique maximizer also has to exclude ties. If the remaining uncertainty can change the requested conclusion, report it or refine the relevant bound. A small prediction error on a training sample alone does not supply this guarantee.

#### MMP.8.SD:4.4 - Derive current gain plus continuation

First evaluate a policy that selects its actions from the retained state. With a sufficient state, let `V_t^π(z)` mean expected gain from time t onward when the policy is followed, conditional on current retained state z. For a deterministic policy, the finite model gives

    V_(T+1)^π(z) = g(z)
    V_t^π(z) = r_t(z, π_t(z))
               + sum_z' P_t(z' | z, π_t(z)) V_(t+1)^π(z').

Here `g(z)` is the conditional expected terminal contribution, `r_t(z,a)` the expected current gain, and `P_t` the next retained state's law derived from :4.2–:4.3. A randomized rule averages the right-hand side over its action probabilities.

The equation follows by splitting the accumulated gain into the current term and the remaining terms, then conditioning on the next information state. Thus each action is compared with what can follow it, including the information then available.

For a finite state and action problem with nonempty allowed action sets, whose only policy restrictions are those local sets, the best attainable value satisfies

    V_(T+1)(z) = g(z)
    Q_t(z,a) = r_t(z,a) + sum_z' P_t(z' | z,a) V_(t+1)(z')
    V_t(z) = max over a in A_t(z) of Q_t(z,a).

Why can the chooser dispense with the rest of the history? Start at the end, where §4.3 gives the same expected terminal contribution for every history with the same retained state. Suppose that at the next step one rule using the retained state already attains the best remaining value even against rules using the full history. For each current action, the average of those next values bounds what any continuation can add. That same next rule attains it. Add the current expected gain. Both terms agree across histories with the same current state, and the same actions are available. Choose a maximizing action there and keep the next rule. A draw among these actions cannot improve on the largest value. Working backwards supplies one policy for the entire finite horizon. Finite nonempty action sets and finite expected values make these maxima attainable. For more general spaces, determine the relevant existence, measurability and integrability conditions. When a maximum is not attained, distinguish the supremum from any obtained approximate policy.

The order of choice and averaging matters. When a later observation is available before the next action, its branch can use its own continuation. A fixed action sequence cannot use that observation. At a common decision node, selecting a different action for each still hidden state would add unavailable information.

Retain restrictions coupling choices across histories or times. A total resource limit can often be represented by remaining resource in Z; a constraint on the whole policy may instead require a constrained formulation. Independently maximizing every node can violate a coupling that the state has omitted.

These equations define the mathematical continuation problem. CMP.3 supplies sharing and scheduling of repeated subcomputations; CMP.9 supplies a sampling procedure and the error of estimated expectations; CMP.5 can supply a relaxation, a usable policy and an improvement bound when its recovery conditions hold. C.29.2 supplies the wider computational formulation, including a continuing response rather than a terminating answer.

For indefinitely continuing use, first select a finite total, discounted sum, average rate or other well-defined criterion. For example, bounded per-step gains and a discount factor γ with `0≤γ<1` make the infinite discounted sum finite. A fixed-point or limiting equation then needs conditions appropriate to that criterion. A solver's convergence and a policy's consequences remain separate questions.

#### MMP.8.SD:4.5 - Match the continuation to the uncertainty and objective

When the available information is a set of possible circumstances, evaluate a policy over the permitted complete trajectories. Compare its worst consequence, an interval or another requested result without inventing a probability distribution.

A stage-by-stage worst-case calculation is justified only if the retained description preserves which continuations remain possible. In particular, one unknown parameter fixed throughout a run cannot silently take a different worst value at each stage. Retain the possible parameters coupled to the costs already incurred under each, even when those costs were unobserved. Keep whole trajectories if needed. :5.4 shows a choice reversed by losing this dependence.

**Who can act on the next observation?** Separate the choices that can depend on a reading from those that must still agree across branches. An observer who sees a reading can use it to choose the next test. Someone acting on the final report must use one rule wherever the same report and local information arrive. For one final decision on a reliably delivered report, suppose the possibilities are finite, the tests bounded in number and the observer remembers the history. To guarantee success, [keep track of which rules for the recipient still work](#mmp16451---which-tests-and-what-report-will-let-someone-else-decide). For a proposed test, keep rules that work after every possible reading. If the observer can forget, check the observer’s choices across indistinguishable histories too.

Likewise, a terminal threshold depends on the accumulated amount. Retain that amount if it is observed; otherwise retain the uncertainty about it together with the other relevant state. In :5.3, current expected gain is enough to compare one objective but insufficient for another.

For a compressed or learned state, separate three possible claims: performance of a specified restricted policy; an optimum within that policy class; and an optimum among all policies allowed by the available history. Convergence for one memory representation establishes only the result justified for that representation and the policies considered. Evaluate the returned policy under the original information and consequence account, with the uncertainty or approximation relevant to its intended use.

#### MMP.8.SD:4.6 - Return the model and propagate a consequential change

Return the state or belief and its update, admissible policy information, action-dependent relations, consequence criterion and continuation relation. Include a computed policy comparison or bound when it is useful, and state the assumptions that make it applicable. A formula alone can be the right input to a computational specialist; a two-branch calculation can already settle an ordinary choice.

If the recipient needs to see how the choice follows, trace one available history and compare histories the proposed summary would merge. Compare with a serious simpler option: a fixed plan, immediate-gain choice, full history tree or an existing policy with an adequate bound. Added state and computation earn their cost by changing the answer, making it obtainable or preserving a needed qualification.

When an actual premise changes, follow the affected dependency. A delayed observation changes allowable conditioning; changed resource availability changes actions and transitions; a new target changes the consequence account and may change the state. Recalculate the affected continuations. Use MMP.14 when observations reveal systematic mismatch in the proposed model, and the subject method when its action consequences need repair.

Use C.11.DUA to decide whether additional observation, modeling or computation can improve the receiving use enough to warrant its cost. An existing bound can settle the question. Testing a hypothetical change can expose an assumption that affects the decision.

A qualified contributor can construct the model or calculate its consequences. Applying a policy in the subject requires the observations, permitted actions and performing method that the model assumes. Methodological work uses the model to decide, for example, whether to observe before acting, retain a resource or change a method after an informative result; it also supplies the practical conditions under which that sequence can be performed.

### MMP.8.SD:5 - Archetypal Grounding

The following are constructed finite models. Their numbers show what follows from the stated assumptions.

#### MMP.8.SD:5.1 - Reserve a resource for an observed later request

A portable power unit has enough energy to serve one task in either of two slots, with no recharge. Serving the current task in slot 1 yields 4 units on an already selected gain scale. In slot 2 a different task arrives with probability 0.6 and yields 10 if served. Arrival is observed before the slot-2 decision. Unused energy has terminal value zero; the current task cannot be deferred. Serving consumes the whole unit.

Let b be remaining energy, either 0 or 1, and d indicate the later arrival. At slot 2,

    V_2(b,d) = 10*b*d.

Use the retained state `(time, remaining energy, current request)`. The slot-1 comparison is

    serve now: 4 + 0 = 4
    reserve:   0 + 0.6*10 + 0.4*0 = 6.

The resulting policy reserves energy, then serves if the request arrives. It has larger expected gain than immediate service, although it yields zero when no request arrives. If the requirement is a gain of at least 4 in every admitted case, serving now meets it and reservation does not.

Two histories can show the same later request but differ in whether the energy was already used. Merging them would make the slot-2 service appear available after both histories. Retaining b prevents that error.

Suppose the arrival probability changes to 0.3, with the other premises unchanged. Reservation now gives 3 and immediate service gives 4, so the first action changes. If instead the only available probability statement is `0.55≤p≤0.65`, reservation gives expected gain between 5.5 and 6.5 and exceeds 4 throughout. Refining p is unnecessary for that comparison.

#### MMP.8.SD:5.2 - Pay for information only when a later choice can use it

An unfamiliar encoded document uses format A or B, initially with equal probabilities. Two supplied decoders are available: the matching decoder gives a usable output worth 10, and the other gives 0. The model permits one final decoder application. An optional diagnostic costs 1 on the same gain scale and leaves the format unchanged.

The diagnostic returns + with probability 0.8 in format A and 0.2 in format B; the complementary probabilities give −. Its result arrives before decoder selection. The supplied observation model and A.3.3.PI's conditioning give:

| Information before decoder choice | Probability of format A | Best decoder | Expected final gain |
| --- | --- | --- | --- |
| No diagnostic | 0.5 | A or B | 5 |
| Diagnostic + | 0.8 | A | 8 |
| Diagnostic − | 0.2 | B | 8 |

The decision state can be `(stage, p)`, where p is the current probability of A. At the final stage,

    V_2(p) = max(10*p, 10*(1-p)).

Each diagnostic result has probability 0.5 under the initial model. Thus

    skip diagnostic:  V_2(0.5) = 5
    use diagnostic:  -1 + 0.5*V_2(0.8) + 0.5*V_2(0.2) = 7.

The continuation's choice changes with the observation. Fixing one decoder in advance gives 5 before the diagnostic cost, or 4 after it. This is why the extra information has value here.

Now the diagnostic result is delayed until after the final decoder choice. The decoder choice can no longer depend on that result. Using the diagnostic then has net expected gain 4, so skipping it gives the better value 5. This repair changes the information timing rather than the arithmetic of conditioning.

A different changed condition also reverses the comparison: with a timely but weaker symmetric diagnostic that is correct with probability 0.55, using its result gives `-1+10*0.55=4.5`. Skipping still gives 5 and is preferable.

The decoder and diagnostic behavior are premises of this example. Before relying on this comparison in practice, check the reporting accuracy and delays against cases whose formats were established independently. Use existing evidence or permitted trials on comparable files to check which outputs each decoder can deliver in usable form. Keep the single application on the file at hand for the selected decoder. Recompute the choice if the probabilities, diagnostic cost, timing or payoffs differ.

#### MMP.8.SD:5.3 - Retain accumulated progress when the terminal goal changes

In a two-round game, all awarded points are observed immediately. The first move is either A, giving 2 points with probability 0.5 and 0 otherwise, or B, giving 1 point certainly. In the last round, the player chooses Safe, adding 1 point certainly, or Gamble, adding 3 with probability 0.4 and 0 otherwise. The gamble's outcome is independent of the first round.

The objective is initially to maximize the probability of finishing with at least 3 points. Let c be points already earned. The terminal contribution is `g(c)=1` when `c≥3` and 0 otherwise. With zero intermediate contribution, the continuation compares terminal attainment:

| Points before last round | Safe: attainment probability | Gamble: attainment probability | Best continuation |
| --- | --- | --- | --- |
| 0 | 0 | 0.4 | Gamble |
| 1 | 0 | 0.4 | Gamble |
| 2 | 1 | 0.4 | Safe |

Therefore first move A gives `0.5*1+0.5*0.4=0.7`, while B gives 0.4. Choose A and condition the last move on earned points. Retain the state `(round, c)`. The round number alone is insufficient: histories with c=0 and c=2 require different continuations.

If the objective were expected final points, Gamble's expected increment 1.2 exceeds Safe's 1 at every c. Both first moves have expected increment 1, so both then give 2.2 expected final points. That calculation answers a different question from attainment probability.

Now change the requested terminal target from 3 to 4 points. From c=2, Gamble attains it with probability 0.4 and Safe fails. From c=0, neither last move can attain it. Thus A gives `0.5*0.4+0.5*0=0.2`. B followed by Gamble gives 0.4 and becomes preferable. The transition probabilities remain unchanged; the changed terminal criterion alters both the continuation and the first choice.

#### MMP.8.SD:5.4 - Preserve one unknown condition across stages

A two-stage processing route incurs costs w and `1-w`, where an unknown w is fixed for the whole run and belongs to `{0,1}`. Choosing that route commits to both stages. A supplied alternative has total cost 1.5. The question is to minimize worst total cost, with no probability model.

The two possible cost sequences for the route are `(0,1)` and `(1,0)`; both total 1. The route therefore beats the alternative. Adding the worst first-stage cost 1 to the worst second-stage cost 1 gives 2, but combines different possible runs.

For the first choice, the common total 1 already suffices. If the remaining cost is later needed and the first-stage cost is observed, that observation identifies w and determines the remaining cost.

Now the operating condition is allowed to change between stages: costs are `w_1` and `1-w_2`, with all four pairs `(w_1,w_2)` allowed. The pair `(1,0)` gives total cost 2. The route's worst total is now 2, so the fixed-cost alternative 1.5 is preferable. The old conclusion fails because the admitted dependence changed.

### MMP.8.SD:6 - Bias-Annotation

Finite stochastic examples make expectations and recursion easy to inspect, but may encourage a probability model or scalar gain where neither is supplied. Keep non-probabilistic possibilities and multiple criteria when that is what the work supports.

A model with one decision maker can also conceal information held separately by different participants. Represent communication and its timing when the proposed continuation depends on shared knowledge. Learned memory is attractive in large problems; its convenience does not establish sufficiency for a changed action set or criterion.

### MMP.8.SD:7 - Conformance Checklist

- The model states the decision order, information available before each action and allowed policy class.
- Transition and observation relations distinguish applied actions from uncontrolled circumstances and retain consequential dependence.
- The proposed state has an obtainable initialization and update. Its sufficiency or approximation is tied to the selected actions, criterion and horizon.
- The accumulated consequence includes the relevant terminal contribution, resource constraint or remembered progress.
- The continuation relation preserves the order of observation, choice and aggregation over uncertainty.
- The derivation, applicable result or comparison establishes the requested policy consequence, bound or unresolved distinction. A changed premise is followed to the decision it affects.
- Meet any required checks. A sufficient result can be used directly. Weigh optional data or computation against what they could add to the required comparison, explanation or choice.
- The mathematical model, computed policy and subject performance have distinct claims and required contributions.

### MMP.8.SD:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | What goes wrong | Repair |
| --- | --- | --- |
| Latest reading called the state | Histories with different resources or beliefs become indistinguishable. | Compare the available actions and continuations on histories sharing that reading. Restore what matters to the requested choice, value or explanation. A common action can suffice despite different forecasts (§4.3). |
| Future knowledge used now | A policy selects a branch before its observation arrives. | Place observations and commitments on the same decision timeline. |
| Immediate score treated as total value | Resource use or information acquisition changes the future comparison. | Include the continuation under each current action. |
| Every objective written as a sum of immediate rewards | A terminal target or policy constraint changes meaning. | Preserve the criterion and augment the state or formulation where it needs history. |
| Independent worst values substituted for one fixed unknown | The calculation creates a trajectory excluded by the model. | Keep the same unknown throughout each admitted trajectory (§4.5). A larger set can yield a conservative bound. Before using its exact worst case as the answer, justify that case for the original task or agree a changed task. |
| Convergence treated as decision sufficiency | A solver can converge for a representation that loses relevant history. | Identify the solved problem and evaluate the returned policy under the intended model. |

### MMP.8.SD:9 - Consequences

The reader obtains a model that explains why a present action is useful together with what can follow it. It can reveal that a resource should be retained, that a reading is worth obtaining only before a commitment, or that a changed target requires remembering different information.

The construction also locates missing contributions: an observation law, an action consequence, a criterion, a retained distinction or a computational procedure. A small bound may close the comparison before any large policy computation.

A sufficient state can greatly reduce repeated reasoning, but constructing it and solving the resulting problem can still be costly. More detailed modeling can worsen the work when it cannot change the receiving decision.

### MMP.8.SD:10 - Architectural Rationale

The construction begins with available histories because they expose which information the decision maker has before choosing. A state is then a justified reduction of the decision problem. Starting from a convenient list of current features reverses that order and can hide lost memory.

Prediction contributes the distribution or set needed to describe a continuation. Decision modeling additionally specifies allowable actions and how consequences are accumulated and compared. In :5.3, identical transition knowledge supports different policies after a change of goal. In :5.2, identical diagnostic accuracy has different value after a change of timing.

A full history tree is a serious alternative to state compression. For a small problem it is often the clearest and cheapest model. For a feasibility question a fixed plan can suffice if it works throughout. To claim it is optimal, rule out a better admissible plan, including another fixed plan as well as any policy using later information (§§4.4–4.5). For a proposed observation, check which choices could still use it when its result arrives (§5.2). For larger problems, a justified compact state makes repeated questions reusable by computational methods.

The continuation relation describes the mathematical problem consumed by those methods. It does not prescribe a solver or the worth criterion. This keeps model construction usable in physical operations, investigation, computational work and method design without replacing their subject methods.

### MMP.8.SD:11 - SoTA-Echoing

The practice question is how to retain enough information for a useful sequential choice without demanding an unnecessarily complete reconstruction.

| Question and comparison | Adopted or adapted contribution and limit |
| --- | --- |
| Can a compact summary replace the full history tree? | **Adopt** the information-state line of Subramanian, Sinha, Seraj and Mahajan, [*Approximate Information State for Approximate Planning and Reinforcement Learning in Partially Observed Systems*](https://jmlr.org/papers/volume23/20-1165/20-1165.pdf), JMLR 23 (2022), §§2.2–2.3 and 3.2, especially Theorems 5 and 9. Preservation of expected gain and the next summary's law supports the reduction in :4.3–:4.4; approximate preservation needs a consequence bound. A full history tree remains preferable when small. This line saves representation and computation only when its conditions are obtainable; prediction fit alone supplies less. Reopen when a newly relevant action, history or criterion changes the equivalence between merged histories. |
| What if compact memory is useful but not sufficient? | **Adapt** Sinha and Mahajan, [*Agent-state based policies in POMDPs: Beyond belief-state MDPs*](https://arxiv.org/html/2409.15703v1), arXiv v1, 24 September 2024, §§II-C–II-D and III. Its comparison of policy classes supports :4.5: evaluate a restricted controller as such, rather than assuming an arbitrary recurrent memory admits the continuation equation in :4.4. Direct policy search is an alternative when sufficient-state construction is too costly. Preserve whether its result is locally optimal or best within a restricted policy class. Reopen when memory, available computation or required policy class changes. |
| Does convergence of a modern learning algorithm close the state question? | **Reject that inference**, using Sinha, Geist and Mahajan, [*Convergence of regularized agent-state-based Q-learning in POMDPs*](https://arxiv.org/html/2508.21314v2), arXiv v2, 2 September 2025, §§II-B–IV and Theorem 1. Under its learning-rate and visitation assumptions, the limit is for a regularized model that depends on the behavior policy's limiting distribution. The result sharpens :4.5's separation of numerical convergence from the intended policy comparison. Regularized learning remains a computational option; it brings its objective and representation conditions. Reopen when a proposed solver claims a stronger use than its result supports. |
| What if probabilities are unavailable and the criterion is worst consequence? | **Adapt** Dave, Venkatesh and Malikopoulos, [*Approximate Information States for Worst-Case Control and Learning in Uncertain Systems*](https://arxiv.org/html/2301.05089v2), arXiv v2, 6 April 2024, §§II–III. Conditional ranges and a criterion-specific continuation provide a worst-case comparison when probabilities are unavailable. The paper derives continuations for maximum instantaneous and terminal cost. For accumulated costs, :4.5 and :5.4 preserve the allowed complete trajectories. The trade-off is a worst-case comparison in place of a probabilistic average; reopen when the uncertainty set or its cross-stage dependence changes. |

### MMP.8.SD:12 - Relations

- **MMP.8 - Formulate Information-Dependent Choices Mathematically** supplies choices, uncertainty, information timing and admissible policies. This nested refinement constructs their sequential state and continuation.
- **A.3.3.PI - Retain the Information Needed for Prediction**, especially :4.4, supplies prediction and hidden-state belief updates. This method consumes them in action and accumulated-consequence comparisons.
- **MMP.7** supplies the recording law and available observations. **MMP.13** can supply inferred model quantities with their uncertainty; neither contribution alone establishes the effect of a new action policy.
- **C.28.MR** supplies intervention through a changed mechanism. A subject method supplies or justifies the resulting action and observation relations used here.
- **MMP.14** supplies criticism and repair when comparable predictions fail. A detected failure here identifies which state, information or consequence premise must return to modeling.
- **C.29.2 - Computational Formulation** specifies the computational answer or continuing response and the procedure needed to obtain it.
- **CMP.3 - Share and Schedule Repeated Subcomputations** organizes repeated evaluations of the continuation. **CMP.9 - Construct a Randomized Estimator or Sampling Procedure** estimates expectations with a computational error account. **CMP.5 - Bound an Optimum or Recover a Feasible Candidate through a Relaxed Problem** supplies relaxation, candidate recovery and improvement bounds for the chosen formulation.
- **C.11.DUA** helps decide whether further information or computation is worth obtaining. FPF choice and portfolio methods and the applicable development, Strategy or Core Method-development contribution supply criteria, compare the returned alternatives and organize their practical use.

### MMP.8.SD:End

# B. Infer, distinguish and revise

## MMP.7 - Construct a Probability Model of the Recorded Data

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.7:1 - Problem frame

Use this pattern when inference depends on how events, responses or quantities become records, and that procedure has not yet been expressed in the probability model. A feedback log may contain successes more often than failures. A timed trial can end before its event occurs. Several readings can share one calibration error. In each case, fitting a familiar distribution to the visible numbers can answer a different question from the one you intended.

Start with one possible event and follow what the observing procedure would record. Include the possibility that it leaves no record, reports an interval or shares an influence with another observation. Repeat for a contrasting event. Use the contrast to look for a lost distinction. Derive the full set of possible reports from the recording procedure before choosing their distribution.

The result is a probability law for the recorded outcome under stated assumptions, together with its relation to the quantity being inferred. It can supply a likelihood, a distribution of future records or a reason the intended inference remains ambiguous. This pattern develops probabilistic formulation within mathematical modeling. The subject practice supplies the meaning of the event, the observation procedure and plausible relations among quantities.

You need conditional probability and sums over alternatives; continuous cases also use densities and integration. A collaborator can supply those operations when you can describe the observation procedure and interpret the returned law. If an existing model represents that procedure and answers the question, use it. When only compatible ranges are needed, C.16.IR can provide a sufficient answer without probabilities.

### MMP.7:2 - Problem

The distribution of a subject property and the distribution of its records can differ. Selection changes which cases appear. Coarsening combines several possible values into one report. Observations can be independent at each fixed value of a shared influence and dependent when that influence varies between groups of observations. These transformations remain part of the inference even when a dataset presents every row in the same format.

A formula such as independent errors around a predicted value makes assumptions about those transformations. If those assumptions remain implicit, more data and more accurate computation can reinforce a mistaken interpretation.

The difficulty is to construct the law of the observations from the modeled subject and its recording procedure, preserving the dependencies that matter to the question.

### MMP.7:3 - Forces

| Choice | What changes in the inference |
| --- | --- |
| Target population and included cases | A result about reported cases may require a selection model before it describes the target population. |
| Retain or remove unobserved quantities | Keeping them can clarify construction; summing or integrating them out can simplify computation. |
| Separate and shared influences | Averaging a joint law over one shared quantity can induce dependence even when the conditional law factors. |
| Rich observation model and obtainable information | Extra parameters can represent real effects while leaving the desired answer less identifiable. |
| Probabilistic answer and sufficient conditional answer | A likelihood can be useful before choosing an estimator or a prior. A bound may settle the action. |

### MMP.7:4 - Solution

Construct the possible recorded outcomes from the observation procedure. Combine the subject and recording laws, remove the unobserved alternatives by the appropriate probability operation, and inspect what the resulting law permits you to infer. Return to the procedure or assumptions when its output does not answer the working question.

#### MMP.7:4.1 - Choose the target and the recorded outcome separately

State what the answer concerns: a rate in a population, a property before measurement, a future response, or another quantity selected by the work. Specify the population, conditions and time range when they change its meaning. Use C.16 for the characteristic being measured and C.16.MR for the relation from the property to an indication. For a count, rate or proportion, establish what contributes one unit to the target and which observations that unit can produce. If the target is per recipient and one recipient may generate several reports, model that relation before using a report count as the denominator. A complete report total can be the answer when reports themselves are the requested unit.

Describe one complete outcome of the observing procedure. It may contain a value and an inclusion flag, a duration and a timeout flag, or several related readings. The mathematical outcome space must distinguish every report the procedure can produce that affects the inference.

State what the observation plan fixes. Following a known cohort produces information about excluded cases that a sample drawn only from submitted reports may lack. Stopping after a specified time, after a specified number of records, or after an event can produce different data laws. Trace a candidate case from eligibility through selection to what would be recorded. Before inferring an outcome from a missing report, establish how a report is linked to that case and which outcomes would necessarily have left a matching report. Use the rules of the procedure or independent evidence of its coverage. If the link or coverage is uncertain, retain the alternatives (§5.1). For a proposed plan, try histories on which different stopping rules would stop at different points. For an existing file, check the stopping instruction against the run history or other evidence of how the run ended. If several plans fit, carry their differences into the calculation before treating any count as fixed.

#### MMP.7:4.2 - Construct the joint law from the modeled dependencies

Introduce variables for the quantities used by that procedure. Explain their domains and meanings before assigning distributions. Let Z denote an underlying event or value and O its recorded outcome. Parameters theta describe quantities held fixed in the proposed probability model. When these laws are represented by probability masses or by densities under an appropriate reference measure, write the subject law as p_theta(z) and the conditional recording law as k_theta(o given z). Their joint expression is:

`p_theta(z,o) = p_theta(z) k_theta(o given z).`

Each factor needs an interpretation. The first describes variation in the subject under the stated conditions; the second describes how the procedure records it. For a deterministic recorder, fix all its inputs. It then assigns probability one to its specified output and zero to the others. If z leaves an input open, average over that input given z when its law is available (§4.3), or keep it explicit. This accommodates rounding and threshold reports as well as random response or selection.

Use a sequence of conditional laws when more stages matter. Multiplication follows the chain rule. If you use **the same law** after dropping a conditioning variable, show why it is unchanged across the values of that variable still possible. Otherwise derive the new law by averaging over those values given the information retained (§4.3). Separate rows in a file give no grounds for independence.

Keep an unknown fixed parameter as unknown. Give it a probability distribution only when that additional modeling choice is justified for the intended inference. A shared but unknown calibration offset can remain a parameter in a joint likelihood. A distribution over possible offsets supports a different, explicitly extended model.

#### MMP.7:4.3 - Obtain the law for what was actually recorded

The general operation averages the chance of an observed event over the underlying cases. Let K_theta(B given z) be the chance that the report falls in a set B, given underlying value z. Then:

`P_theta(O in B) = integral K_theta(B given z) P_theta(dz).`

To average over the law P_theta of Z, use a weighted sum for discrete cases or an integral for continuous ones. A deterministic recorder O=g(Z) has K equal to one when g(z) lies in B and zero otherwise. This constructs its output law even when the joint pair (Z,O) has no ordinary joint density (§5).

When the masses or densities used in :4.2 are available, the same averaging operation gives the mass or density for an individual report. For discrete unobserved alternatives, sum:

`p_theta(o) = sum_z p_theta(z) k_theta(o given z).`

For continuous alternatives, integrate the product of the subject density and the recording factor. A report produced exactly when Z lies in a fixed set A has recording factor one inside A and zero outside. Its probability reduces to the integral of the density over A. If the procedure chooses which set to report, retain that choice in k_theta(A given z). Merely checking that A contains z can overlook the other truthful reports the procedure could have chosen (§5).

For an individually observed continuous value, use a density with respect to the stated measurement convention. A point density and the probability of an interval have different meanings.

**Which quantity was selected, and which did you see?** If sampling supplies an included case, let S=1 denote inclusion. For a subject value Z with probability mass or density p_theta(z) and inclusion probability s_theta(z) given z, its law among included cases is

`p_theta(z given included) = p_theta(z) s_theta(z) / P_theta(included).`

The denominator sums or integrates the numerator over z and must be positive. Divide by it even when it is constant in theta. The conditional law then has total probability one. For likelihood ratios at a fixed record, a positive factor common to the parameter values compared can cancel (§4.4). If the record instead gives a noisy reading Y, derive the joint law of **that reading and inclusion**. For a density or mass use

`p_theta(y given S=1) = p_theta(y,S=1) / P_theta(S=1).`

Start with the unselected joint contribution `p_theta(z) p_theta(y given z)`. Multiply by the probability of inclusion given both z and y, then sum or integrate over hidden z to get the numerator. If inclusion is independent of Y given z, the multiplier is s_theta(z). If the instrument selects exactly when Y lies in a set A, the multiplier is one for y in A and zero elsewhere. Applying s_theta(z) as well would count selection twice.

Recover what the sampling plan fixed (§4.1). A given number of independent draws from included cases yields the product of their conditional laws. For a known cohort or observed stopping history, first model the joint report, including the flags, counts or identities that were observed. Conditioning away a random count can lose evidence about theta (§5.1).

**Which cases can have a chance to appear?** Suppose we can choose which results to record for a known finite group. What evidence would disappear once someone helped with the work? Work back from that moment and from the deadline for finishing the work itself (C.39 §4.3.4.12). For each proposed set, establish how to secure those observations and still deliver even when several calls for help coincide. When the sets are known in advance and we may draw one, give each feasible set a probability. The probabilities must be nonnegative and sum to one. For each case, add the probabilities of the sets containing it. These are exactly the inclusion chances the draw can give us. To secure a minimum chance for each case, require every such sum to reach it. If choices must start before the cases are known, construct feasible rules for choosing on the information then available (MMP.8.SD). A collection that fits in hindsight may be out of reach.

Suppose the draw merely selects which fixed contributions we see and each case has a known positive chance of inclusion. Add up the observed contributions, dividing each by its own chance. In expectation over the draw each contribution then counts once, even when some cases can never be observed together. For a nonempty group divide by its known size for an estimate of the mean. This estimate can fall outside the range of the individual values. The estimate alone need not tell us the contribution of a case left out. With zero chance of inclusion the calculation cannot recover that contribution. If the help, the choice of cases or the expectation of observation can change the results themselves, first reconsider what comparison can be made (MMP.15).

**What varies together?** For any shared fixed parameter, use a single value throughout the joint law. If the model instead draws one B for a group and the readings are independent given B, multiply their conditional factors first. Average the product once over the law of B for that group. Multiplying the averages would model fresh independent draws. For a contrast, first check whether the shared term cancels in the quantity requested. For a prediction, establish whether the next reading shares the earlier offset. For a shared random B, average the next reading's conditional law over the distribution of B given the earlier records. For an independent recalibration, use the new offset law.

#### MMP.7:4.4 - Connect the law to inference and prediction

When the observation laws have a common probability-mass or density representation, insert the recorded outcome o into p_theta(o). As a function of theta, this gives a likelihood, up to a positive factor independent of theta. It need not sum or integrate to one over theta. Estimation or a posterior distribution requires the chosen inferential method and its assumptions (MMP.13). The observation law is the input to that work.

**Can you omit the recording mechanism for this inference?** Compare the likelihood of the actual record, including the pattern of missing values, with the proposed shorter likelihood. To preserve all likelihood ratios, check that the shorter likelihood is a positive constant times the full one across the parameter values compared. This includes agreement on which values give zero.

One sufficient case is *realised missing at random* with distinct parameters. For the observed missingness pattern and the values actually seen, suppose every possible completion gives that pattern the same probability at each fixed recording parameter. Then this factor comes outside the sum or integral over completions. If the recording and subject parameters can vary independently and the factor is positive, it cancels in ratios comparing subject parameters at that recording parameter. If this argument fails, check the joint likelihood directly. Even when the ratios agree, prediction of the next pattern or repeated-sampling performance can require the recording law.

Before drawing an inference, check whether the recording rule admits the entire received report for at least one parameter value and one compatible history. A continuous reading can be admitted even though its single-point probability is zero. Determine admissibility from the modeled observation mechanism and the cases it permits. If no admitted case produces the report, return the conflict and locate which assumptions or recording steps need reconsideration, using C.16.IR:4.4. A deterministic rule gives the same output whenever all its inputs repeat. Different outputs then rule out a model that requires those inputs to be identical on every repetition (§5).

Identify how the requested quantity depends on theta or on a future outcome. Two parameter settings can induce the same law for every possible record while assigning different values to the target. Constructing such a pair shows that this observation model cannot identify that distinction. C.16.IR supplies the corresponding compatible-case reasoning; numerical fitting alone cannot resolve it.

**What can still be decided?** With a known law of the records, consider the target over **all** joint laws that produce it under the stated assumptions. For finite cases, give each allowed subject–report pair a nonnegative probability. Sum over subject cases for each report and equate the sum to that report's probability. Impose the recording rule and any other restrictions, including common parameters across reports. No solution means the assumptions conflict. With solutions, minimize and maximize the target over them or bound it in the direction that matters. To claim endpoint values, exhibit laws that attain them. Keep track of excluded endpoints when the decision uses equality.

For a binary result that is either reported truthfully or missing, add the probability of a reported success to the probability of a missing result multiplied by the success rate among missing cases. This gives the overall success rate. Use zero for the missing contribution if none are missing. Without further restrictions, assigning all missing cases to failure or all to success attains both limits. If the procedure or the subject law restricts the assignments, rederive the limits. When comparing two actions, hold the underlying assumptions fixed across the comparison. Use each admissible law for both if the actions leave it unchanged. If an action changes how outcomes or reports arise, derive the law under each action from the same account of the mechanisms (§4.4, C.28). A bound on their difference across admissible laws can settle the choice even when their separate ranges overlap or neither total is known (MMP.22 §4.5).

A finite sample usually leaves the record law itself uncertain. Use MMP.13 to account for sampling when drawing population conclusions. A known count in a fixed cohort can settle a question about that cohort directly.

For a future record, specify whether its recording procedure is the same. For the underlying population quantity, return through the subject law rather than interpreting a selected-case rate as the population rate. A proposed intervention requires its changed relations under C.28; changing a predictor value in a fitted association is insufficient when the intervention changes how the data arise.

#### MMP.7:4.5 - Test a consequence and revise the construction

Establish normalization from the recording law on its stated domain. If its treatment of an actual recording step is in doubt, trace a distinguishing case, enumerate the finite outcome space or pass generated outcomes through the recorder, then compare the result with the probabilities or summaries the law predicts. C.29.2 supplies a computational construction when enumeration or integration needs further work.

When the inclusion rule, timeout, shared calibration or receiving question changes, revise the affected relation and carry its consequence through the calculation. Compare a plausible alternative condition when the comparison can change the intended use or returned claim. Under unchanged conditions, a sufficient construction can be used directly.

A simulation can check whether the formula reproduces the behavior of the recorder under the model. An available observation can challenge those assumptions; selected domain assurance determines which empirical comparison is worth performing. C.11.DUA helps choose between further observation, a conditional answer and acting with remaining uncertainty. Preserve a sufficient result without demanding another dataset merely because an influence remains unknown.

### MMP.7:5 - Archetypal Grounding

**Which reports can the recorder produce?** If a device copies a continuous value Z exactly, the pair (Z,O) lies on the diagonal O=Z. That line has zero area, so the pair has no ordinary two-dimensional density. Section 4.3 still gives the probability of any report set B. It is the probability that Z lies in B.

Now let Z be equally likely to be 0 or 1. A truthful recorder always reports {0,1} for Z=0. For Z=1 it reports {0,1} half the time and {1} otherwise. The chance of receiving {0,1} is `1/2 + (1/2)(1/2) = 3/4`, although the chance that Z lies in {0,1} is one. The choice of report matters.

**When do two different bits contradict a model?** Suppose a device compares the same fixed signal plus a constant offset directly with an unchanged threshold. It uses a fixed rule at equality and there is no other source of variation. Every choice of the signal and offset gives a constant sequence, so mixed bits exclude the entire family (§4.4). If each reading also has independent noise of either sign, a signal plus offset at the threshold can give both bits. Check what enters the comparison before ruling out the signal.

#### MMP.7:5.1 - Infer a success rate from a selectively submitted log

A team wants to estimate the probability that an attempt succeeds under current conditions. In a proposed model, each attempt succeeds with probability p. Every success is logged; each failure is logged independently with probability 1/4. Initially the team has a fixed-size sample of independent draws from the distribution of logged attempts, with no information about how many attempts produced the source log.

The event variable Y is success or failure. The recording flag R says whether the attempt enters the log. Their joint probabilities are:

| Outcome | Probability |
| --- | --- |
| Success, logged | p |
| Failure, logged | (1-p)/4 |
| Failure, unlogged | 3(1-p)/4 |

The included-case success probability is `q = p / [p + (1-p)/4] = 4p/(1+3p)`. If the observed fraction of successes is 1/2, the likelihood estimate of q is 1/2, and transforming it gives `p_hat = q_hat/(4-3q_hat) = 1/5`. Sampling uncertainty remains; this calculation corrects which rate is being estimated.

Suppose instead that a failure is logged with an unknown probability `0 < r ≤ 1`. Then `q=p/[p+r(1-p)]`. If we knew the **law** gave q=1/2, solving for p would give `p=r/(1+r)`. Every rate in `(0,1/2]` is possible, and none outside that interval. Observing half successes in a finite sample does not impose this upper bound. Even at p=3/4 and r=1, a sample of two has a positive chance of one success.

Now a register names a fixed cohort of N independent attempts, each with the same success probability p, and links every submitted report to its attempt. Since every success is logged, each unreported attempt is a failure. For N positive, k success reports give the cohort's success fraction k/N exactly.

With the original failure-reporting probability 1/4, the likelihood for p is proportional to `p^k (1-p)^(N-k)`. Its maximum is at k/N for `0 ≤ p ≤ 1`. If failures are logged independently with probability r(p) depending on p, include `r(p)^j (1-r(p))^(N-k-j)` for j logged failures. This can move the maximum while leaving the cohort fraction unchanged. Analyzing just the submitted entries loses the information in the register.

This is a change in the team's observing method. Use A.3.2.DE to describe the proposed rule for whoever can decide whether to introduce it. Show how to match each report to a single attempt in the register and count each success once. Could an attempt succeed without leaving a matching report? Check how the procedure ensures coverage or compare the log with an independent account of outcomes for the cohort. Where coverage is uncertain, qualify the inference from missing reports. Use C.32.MWA.PP to compare who can carry out and support the two recording procedures. To decide whether to introduce the register, consider what knowing the cohort fraction and any gain in estimating p would change in the team's work.

#### MMP.7:5.2 - Preserve a common influence across readings

Two sensors measure quantities x1 and x2 with one shared calibration offset b. Their readings are `Y1=x1+b+E1` and `Y2=x2+b+E2`, with independent zero-mean errors of variance sigma squared. Begin by retaining b as a common parameter. The joint conditional law factors given b; each factor uses that same value.

For the difference, `Y1-Y2=x1-x2+E1-E2`: the offset cancels. Its error variance is `2 sigma^2`. A measurement of the difference can therefore be useful while either absolute value remains uncertain.

For repeated measurements of one x, suppose a common random offset B has mean zero and variance `tau^2` and is independent of the errors. Each pair of distinct readings has covariance `tau^2` because only the offset varies in common. The average still contains B once, while its independent noise has variance `sigma^2/n`. Its total variance is therefore `tau^2 + sigma^2/n`. Drawing a fresh independent offset for each reading would give `(tau^2+sigma^2)/n`.

If the instrument is independently recalibrated before every reading, the arrangement changes. A separate-offset model can then be appropriate. The governing operation is to trace which influences are shared and preserve that sharing in the probability construction.

#### MMP.7:5.3 - Use a timed-out trial as an interval report

A test asks how long an event takes. Each independent trial is observed until its event or a fixed timeout c. Record both `V=min(T,c)` and a flag D indicating whether the event occurred before timeout. As an illustrative subject assumption, let T have exponential density `lambda exp(-lambda t)` for t at least zero, with lambda positive.

An event at time t before c contributes the density `lambda exp(-lambda t)`. A timeout contributes `P(T>=c)=exp(-lambda c)`, obtained by integrating the density over the unobserved tail. For m completed trials and total observed time S, including the timeout durations, the likelihood is proportional to `lambda^m exp(-lambda S)`.

With completions at times 1 and 2 and one timeout at 4, `S=7` and `m=2`. Maximizing this illustrative likelihood gives `lambda_hat=2/7`. Treating the timeout as a third event instead gives 3/7; dropping it gives 2/3. The flag determines which operation is correct.

If the sample consists of a fixed number of independent draws from completed trials, use the density before c divided by `1-exp(-lambda*c)`. For the two times 1 and 2 with c=4, the derivative of the log likelihood is `2/lambda - 3 - 8/(exp(4*lambda)-1)`. It is negative at 2/3. Even under this changed design, merely deleting the timeout from the first calculation misses the estimate. If the count over a fixed period is also known, check what its law contributes. Another duration law supplies its own event density and tail probability.

### MMP.7:6 - Bias-Annotation

The visible dataset invites treating its rows as the whole observation procedure. Begin from how a row, absence or interval report is produced. A second temptation is to add one independent error to every row; trace shared influences before factorizing. More detailed modeling can also conceal missing knowledge, so retain uncertainty in the recording mechanism when the available information does not determine it.

### MMP.7:7 - Conformance Checklist

- From the question, specify the unit and scope of the target. Trace how the procedure can record or omit each unit. If two reports are treated alike, show why their difference cannot affect this inference (§§4.1–4.4).
- Do the subject and recording factors describe the stated procedure, including what it fixes and what it reveals?
- How did you account for unobserved alternatives? Justify the sum, integral or conditioning step you used.
- Was selection based on a hidden value, a noisy reading or both? Does the law normalize the reports actually sampled? Why would omitting a recording factor preserve the inference?
- Which influences stay fixed or vary together? Does a future reading share them? What do the records tell you about excluded cases?
- Does the conclusion concern a particular sample, the law of reports or the underlying population? If several laws fit, do their differences change the decision?
- What can you return under which assumptions? Distinguish a likelihood, an estimate, a prediction, a bound and a distinction the records leave open.
- Can the formulation be changed when the observing procedure or receiving question changes?

### MMP.7:8 - Common Anti-Patterns and How to Avoid Them

| Failure in this work | Repair |
| --- | --- |
| Reported-case frequency is substituted for population frequency despite selective reporting. | Derive the included-case law and relate it to the population rate under the recording assumptions. A one-sided bound can settle a threshold question. Find the full range when required. Account separately for sampling uncertainty. |
| An interval report is replaced by an event at its endpoint. | Sum or integrate the joint subject-and-recording law over the underlying values that can produce the report. |
| A shared influence is averaged out independently for each reading. | Keep a fixed parameter common to all affected readings. For a shared random influence, check whether it cancels in the requested contrast. Otherwise average their joint law over the same draw. |
| A likelihood is read as a probability distribution over the unknown parameter. | For a fixed record, compare how likely it is under different parameter values (§4.4). To obtain a posterior law for the parameter, supply a justified prior and update it with that likelihood (MMP.13). |
| A fitted model is trusted because its simulator reproduces its own assumptions. | Separate computational agreement from the subject comparison needed for the use. |

### MMP.7:9 - Consequences

The constructed law allows computation to answer the intended observation question and can expose an ambiguity before expensive fitting. A changed reporting procedure becomes a model change that can be analyzed. The work may also show that the target needs assumptions or information absent from the records; a narrower conditional answer can remain useful.

### MMP.7:10 - Architectural Rationale

The observation procedure connects the subject to the data used in inference. Keeping that connection explicit makes deterministic coarsening, random selection and shared uncertainty instances of one construction. It also separates modeling choices from the later choice of an inference algorithm.

The factors are chosen for the procedure and question. Their order as a probability factorization does not establish a causal direction in the represented world. Several factorizations can describe one joint law; the subject account and intervention question determine any causal interpretation.

This method uses C.16's measurement and resolvability work while supplying the probability operations those patterns leave to statistical modeling. Trace what each underlying case can produce. Average the chance of the requested report over the law of those cases (§§4.2–4.3). The sampling plan tells you whether to condition on inclusion or keep the count as evidence. A random influence shared by several readings enters their joint calculation once. A fixed timeout gives a tail probability when reaching that time without the event is exactly what the report records.

### MMP.7:11 - SoTA-Echoing

[Gelman, Vehtari and McElreath, Statistical Workflow (2025), sections 1.1-1.7](https://sites.stat.columbia.edu/gelman/research/published/Statistical_Workflow_article.pdf), emphasize measurement, assumptions, shared information and the distinction between model parameters and inferential targets. **Adopt** this link between the question and the model. When the target changes, check whether the same observations and assumptions still support the new inference (§4.5). Retain the law if it suffices, or revise the affected relations before choosing how to infer the target (MMP.13).

[Manski, *Partial identification with missing data: concepts and findings*](https://doi.org/10.1016/j.ijar.2004.10.006) motivates retaining the range of answers allowed by the data law and assumptions. **Adapt** that question to §4.4. The two extremes for a missing binary result follow by allocating the unobserved probability mass. A narrower range needs grounds for excluding allocations.

[Rubin, *Inference and missing data* (1976), §7](https://doi.org/10.1093/biomet/63.3.581) and [Seaman, Galati, Jackson and Carlin, *What is meant by “missing at random”?*, equation (7)](https://arxiv.org/pdf/1306.2812#page=7) give the basis for the sufficient likelihood argument in §4.4. **Adopt** the distinction between conditions at the observed record and claims about other possible samples. A mechanism may be irrelevant to this likelihood ratio and still matter for another question.

[Mandel, Farr and Gair, *Extracting distribution parameters from multiple uncertain observations with selection biases*](https://arxiv.org/pdf/1809.02063#page=3) derive selection using noisy data. **Adapt** the conditioning to what selected each report (§4.3). If selection acts on the reading, use the inclusion chance given that reading and the underlying case. When only the underlying case matters, its inclusion chance suffices. For the law of included readings, divide the joint contribution of the reading and inclusion by the probability of inclusion. At a fixed record, a shorter likelihood gives the same likelihood ratios if it passes the proportionality test in §4.4. Return to the joint law when the sampling plan or the observed counts can change the ratios.

The [Stan User's Guide 2.39, *Truncation and censoring*](https://mc-stan.org/docs/2_39/stan-users-guide/truncation-censoring.html) gives the single-observation tail probability and code using `N_cens * normal_lccdf` for independent upper-censored observations with a common normal law and limit. **Adapt** the product of tail probabilities in §5.3 to the specified duration law. For a fixed number of independent draws from completed trials, normalize over the retained range. If the report instead gives the number completed out of a known number of attempts along with their completion times, use the joint law of the count and those times. Check which factors cancel for the inference you need. Both laws can also be computed directly without Stan.



### MMP.7:12 - Relations

C.16.MR constructs the relation from a sought property to its indication. MMP.7 constructs the law of the records. C.16.IR identifies what the resulting observations can resolve. MMP.13 uses the law and the inferential assumptions to estimate the target or make a prediction. C.29.2 constructs a computation for marginalization, estimation or prediction when needed, and C.29.3 addresses its realization. C.28 governs a causal use of the result. MMP.8 uses the observation model to determine the information available to a decision. B.5.MPC.R coordinates a repair spanning subject interpretation, mathematical formulation and computation. MMP.22 uses a mathematical transformation to construct a changed observing rule. C.32.MWA.PP compares its practical conditions and A.3.1.MV retains a consequential Method variant.

### MMP.7:End

## MMP.12 - Formulate an Inverse Problem and Choose Whether and How to Use Regularization

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.12:1 - Problem frame

Use this pattern when you can predict records from a proposed state or model, but recovering the needed unknown from the records is ambiguous or too sensitive to their errors. A mixture can reveal its total while scarcely distinguishing its components. Accumulated activity can be known much more reliably than its instantaneous rate. You need to decide what can be recovered and what additional structure a usable reconstruction would impose.

Begin with the quantity the next use needs. Write how the proposed unknowns and other influences produce a record under the observation plan. Vary them together within the allowed conditions so that the target changes. In a deterministic model, can the ideal record stay the same? In a probability model, can the **law** of the records stay the same? If the answer for your model is yes, the observations cannot identify the distinction. A particular report may fit several candidates even when their laws differ. Look also for substantial target changes that produce only small differences in the data. Determine what the actual report and its uncertainty allow you to recover. Introduce regularization only when the remaining task warrants its extra assumptions.

**Regularization** constructs a controlled reconstruction by restricting candidates or discouraging selected variations. Its practical gain is a usable answer whose dependence on that restriction is visible. It can suppress error amplification while also suppressing real detail. The result may be a conditional estimate, a sufficient target bound, or a reason the requested reconstruction needs another contribution.

This is the inverse-formulation branch of mathematical modeling. It constructs the reconstruction problem and the added structure that shapes its answer. Statistical inference supplies probability claims when needed; computational methods obtain solutions to the stated problem. The examples use linear equations, norms and elementary differentiation. More difficult operators require suitable mathematical preparation or a collaborator who can supply their inverse and stability analysis. A conclusion about the subject requires grounds for the forward relation and for any restriction attributed to that subject. A restriction chosen to construct a nominal input instead needs its selection purpose.

Use an adequate direct inverse when its propagated error is acceptable. If an available range or comparison settles the receiving question, return it through C.16.IR without reconstructing every unknown. Solver implementation alone calls for the corresponding computational method.

### MMP.12:2 - Problem

Matching the data can select the wrong kind of answer. Several unknowns may produce the same records, or the best fit may follow noise in a direction the observations barely constrain. More accurate solution of those fitting equations can make the reconstruction more extreme.

Additional structure can help, but it changes the grounds of the answer. A small norm favors small unknowns in a chosen representation. A smoothness penalty favors slow variation. A learned penalty favors features represented by its training and construction. Each can remove a feature the receiving question needs.

The problem is to formulate recovery so that the required target, observation relation, error account and added selection are distinguishable, and then to determine which improvement and loss the regularization produces.

### MMP.12:3 - Forces

| Force | Tension |
| --- | --- |
| Needed target and full reconstruction | A stable total or comparison can be sufficient even when individual components are unresolved. |
| Fit and sensitivity | Exact fitting retains recorded detail, including errors amplified by inversion. |
| Additional structure and lost alternatives | A restriction can make recovery usable while excluding a consequential subject case. |
| Strong regularization and bias | Suppressing weakly observed variation reduces sensitivity but can systematically displace the target. |
| Mathematical recovery and computation | Solving the selected objective accurately does not establish that it recovers the subject quantity accurately. |

### MMP.12:4 - Solution

Construct the forward relation for the requested target and determine what the existing information can settle. Where the target remains unstable or ambiguous and a reconstruction is wanted, choose and justify the additional restriction or preference and its strength. Return the consequence and explain how it depends on that choice.

#### MMP.12:4.1 - Construct the forward relation from the modeled situation

Name the unknown x, the target q=T(x), and the records y. The unknown may be a parameter vector, a function or a collection of relations. State its domain and the units and scales used to compare changes. A target can be a total, a value at one time or a threshold; it need not be x itself.

Follow a candidate x through the modeled process and recording operation. Write the resulting ideal record as F(x,z), where z contains influential unknowns that are not the target. Keep known inputs fixed and retain shared unknowns across records. MMP.11 constructs a missing model family; C.16.MR supplies a missing measurement relation. If probabilities matter, MMP.7 constructs the recording law.

For an additive bounded-error account, one possible formulation is

`y_delta = F(x,z) + e, with ||e||_Y <= delta.`

Here delta bounds error in the chosen record norm. Use this form only when the recording procedure supports additive error. For an implicit forward relation, retain its equations and jointly unknown outputs rather than forcing it into a single-valued map. A likelihood from MMP.7 can instead supply the data discrepancy appropriate to a probabilistic account.

Include consequential uncertainty in calibration and in the forward approximation. A fixed but unknown offset remains an unknown; setting it to zero can make recovery appear better determined. A noise bound and a standard deviation have different meanings and support different conclusions.

#### MMP.12:4.2 - Locate the part that needs regularization

Use C.16.IR to establish what the available records resolve. For a given report, retain all admissible candidates that could produce it under the stated error account. If an enclosing interval straddles a decision limit, seek feasible cases giving different decisions. A tighter calculation can settle the question if the enclosure included impossible values.

Separate that compatibility question from **identifiability**. Hold the observation plan fixed. Can two admissible candidates with different targets give the same ideal record or, in a probability model, the same law for all possible reports? Vary the unknowns and nuisance quantities together, respecting any values they share across observations. Such a pair rules out identification. One shared possibility does not establish equality of the laws (§5). For probabilistic conclusions about a finite sample use MMP.7 and MMP.13.

For a linear relation `y=A*x`, a change h with `A*h=0` is invisible. If both x and x+h are admitted and T differs between them, recovering that target needs another premise. To show that an invisible direction cannot affect the answer, check T over all the relevant pairs.

**Can we recover just the target?** In finite real coordinates, for a scalar target `c^T*x`, try weighting the observations. Solve `A^T*w=c` as in [C.16.RM §4.3](https://fpf.tools/C.16.RM:4.3). Then `w^T*y=c^T*x`. For unrestricted x the condition is necessary too. If c lies outside the row space of A, its component h perpendicular to that space satisfies `A*h=0` and `c^T*h≠0`. On a restricted domain this change may be unavailable.

With `y_delta=A*x+e`, subtract the required target from the weighted observation:

`w^T*y_delta - c^T*x = w^T*e + (A^T*w-c)^T*x.`

For fixed w, bound the first term over the admitted errors. On a norm ball of radius delta its largest absolute value is `delta*||w||_*`, where the dual norm is the largest absolute weighted error on the unit ball. To minimize worst-case error on this ball among solutions of `A^T*w=c`, choose one with smallest dual norm. For other weights also bound the second term over the admitted x. If errors and states are linked, their separate worst cases may be incompatible. Before rejecting a reconstruction on that sum of bounds, check the error over jointly possible pairs.

Next examine changes that are visible but weak. In finite dimensions, after meaningful scaling, singular values of A describe the response to orthogonal input directions. A small nonzero singular value sigma means that direct inversion multiplies the corresponding record error by 1/sigma. Estimate the effect on T, not merely on an unnecessarily detailed reconstruction. For nonlinear models, a derivative can reveal local weak directions; it does not establish global uniqueness or exclude another branch.

Distinguish poor conditioning from a discontinuous inverse. An invertible finite matrix has a continuous inverse, although its error amplification may be unacceptable. In a function-space problem, data changes tending to zero can produce target changes that do not tend to zero. The spaces and norms determine this claim; :5.3 gives an example. Refining a finite discretization can expose progressively larger amplification.

If the supported target bound is sufficient, stop. If the premises are inconsistent, return to their diagnosis through C.16.IR. A penalty cannot make an incompatible observation account true.

#### MMP.12:4.3 - Turn the added structure into a reconstruction problem

Take a change that the observations miss or barely register (§4.2). Trace what would have to happen to produce it. Check whether the process rules it out or gives grounds to expect a smaller change. For a nominal input, use the simulation or other intended use to decide which departures to discourage. A known nonnegative quantity can justify a hard domain restriction. A supported slowly varying response can justify discouraging rapid changes. A reference state can justify penalizing departure from it. When the structure is only a preference for selecting one nominal model, say so; the selected model then remains one conditional representative.

A useful variational formulation is

`(x_lambda,z_lambda) in argmin over (x,z) in C of D(F(x,z),y_delta) + lambda*R(x,z).`

In C keep the pairs (x,z) admitted by the domain restrictions and any additional limits imposed on the reconstruction. Identify which limits follow from the process and which you chose for this use. D measures discrepancy in records. R is the regularizer. A larger value makes the candidate less attractive at positive weight. Choose `lambda ≥ 0`. At zero weight minimize D alone on C. Explain each term's subject meaning and scaling. Adding squared errors with different units, or changing units without changing the weights, changes the problem.

Choose R by deriving which variations it penalizes. For a quadratic penalty on transformed deviations from a reference, write

`R(x) = ||L*(x-x0)||^2.`

The reference x0 and operator L determine the preference. L=I penalizes distance from x0; a difference operator penalizes changes between neighboring values. The latter permits constant shifts unless another condition fixes them. A sparsity penalty is appropriate only when concentrating the unknown in relatively few components fits the intended representation and subject question.

For a finite, unconstrained real linear problem with scaled squared discrepancy, differentiating the quadratic objective gives

`(A^T*A + lambda*L^T*L)*x = A^T*y_delta + lambda*L^T*L*x0.`

For lambda>0 this has a unique minimizer when the null spaces of A and L intersect only at zero. Thus adding a penalty does not by itself guarantee unique recovery. Constraints and nonlinear or nonconvex choices require their own existence, uniqueness and obtaining arguments.

An alternative is to minimize R subject to a justified discrepancy ceiling. This makes the acceptable fit explicit. It can agree with a penalized formulation for suitable parameters, but the correspondence must be established for the problem being used.

A learned regularizer is another way to construct R. Its training examples and training objective supply additional structure, whose relevance to the current subject and observation conditions must be justified. Compare it with the simpler available restriction on the same required target and with its training and obtaining costs included. A visually plausible or numerically precise reconstruction can still lose the feature the target asks for.

#### MMP.12:4.4 - Select strength from the required sensitivity and tolerated loss

Work out how the added structure changes recovery before choosing its numerical strength. For the unconstrained linear problem of §4.3 with L=I, x0=0 and a singular value sigma>0, quadratic regularization replaces division by sigma with multiplication by

`sigma/(sigma^2 + lambda).`

At zero weight the multiplier is `1/sigma`. The data leave components in the null space of A free. For positive weight the multiplier is smaller, reducing noise amplification in this direction. With exact data, the recovered component is `sigma^2/(sigma^2+lambda)` times the true one. The penalty also selects zero for each component invisible to A.

Choose the strength for the required target. For each candidate strength, bound how much the data error can change the reconstructed target. Then apply the reconstruction to exact data from the admitted unknowns. How much of the required detail can it lose? If these contributions have separate limits, retain the strengths meeting both. If several survive, use the stated preference among them. A change in the error allowance can admit direct inversion (§5.1).

**Searching by discrepancy.** Keep the data, domain, discrepancy D and regularizer R fixed. Compare two nonnegative strengths `a<b`. Let `D_a, R_a` and `D_b, R_b` be the finite values at their respective global minima of §4.3. Trying each solution in the other problem gives

`D_a+a*R_a ≤ D_b+a*R_b` and `D_b+b*R_b ≤ D_a+b*R_a`.

Adding yields `(b-a)*(R_b-R_a) ≤ 0`, so `R_b ≤ R_a`. The first inequality then gives `D_a ≤ D_b`. Thus a larger strength can reduce the penalty value at the expense of fit. This argument need not hold for two local solver returns.

Different global minimizers at one weight can yield different discrepancies. Decide which must meet the ceiling. You may need one attainable solution, the solution selected by a specified rule, or all permitted solutions. To use this ordering, establish existence across the candidate weights and finiteness of D and R at the relevant minima. At each weight tested, resolve the question you chose. The ordering above holds between **any** such minimizers at different weights, so a pass at a larger weight implies a pass at each smaller one under any of these criteria.

If you want the largest weight lambda that meets a discrepancy ceiling, sort the distinct candidate weights in increasing order. For a finite list you can use the order proved above when the ceiling applies to D or D is a strictly increasing function of the residual being tested. For a nonempty list, check the ends first. None passes if the smallest already fails. All pass if the largest does. Otherwise keep the passing and failing endpoints. While they are separated by other weights, test a middle weight and replace the endpoint with the same outcome. Once the endpoints are adjacent the lower weight is the last that passes. If the aim is to minimize a bound on target error, compare those bounds separately. If you cannot establish whether a weight passes, keep the unresolved range open. A residual threshold used to select a weight can exceed the observation error allowance. Check compatibility under §4.6 before claiming it.

For a smoothing scale or a stopping time, derive how the scale affects both contributions. If a bound on total error is the criterion, compare it across feasible choices. Check interior candidates and what happens as you approach each boundary. Can you use a setting that attains the least bound? If the limit is out of reach, look for an available setting that meets the required accuracy and report how close it comes when that matters. On a grid compare the available values on both sides of a continuous minimum when the bound decreases up to that minimum and increases thereafter. A smaller upper bound need not mean a smaller actual error. To establish optimality among estimators, look for one record compatible with targets so far apart that no estimate can improve the guarantee. See §5.3 for choosing a time gap and §11 for a matching lower bound under the stated signal and sampling assumptions.

Repeat the comparison when the reference, penalty or observations change. An empirical selection rule needs evidence for the intended use. A few numerical trials can reveal a failure. A guarantee needs an argument covering the stated variation.

If no supported strength gives the needed sensitivity and tolerable loss, check whether a less sensitive quantity would serve and obtain agreement to any change of the promised result (§4.6), or identify what is missing. A stronger penalty can make outputs nearly constant while leaving them useless for the question.

#### MMP.12:4.5 - Separate recovery error from solving error

For a linear reconstruction rule H_lambda and exact data y, the triangle inequality separates two contributions:

`||H_lambda*y_delta - x_target|| <= ||H_lambda*(y_delta-y)|| + ||H_lambda*y - x_target||.`

The first term bounds propagated data error. The second measures displacement even with exact data. Choose the target explicitly. Recovery of the true unknown, a specified minimum-norm solution and a particular feature have different error claims. For a linear feature of a linear reconstruction, combine their weights as in §4.2. Count numerical error in the computed result separately (MATH.20, CMP.8).

**What if you choose the strength from the data?** Let Q(y) denote the entire procedure, including selection of the strength and recovery of the target. At a fixed error allowance, add and subtract Q(y), where y is the exact record. Bound `||Q(y_delta)-Q(y)||` and `||Q(y)-x_target||`. Apply the same rule to each record, allowing the selected strength to change. The gain at a fixed strength omits the effect of switching. Include all permitted ties or specify how the rule resolves them. If numerical error can change which strength passes a test, account for the possible change of choice as well.

For a fixed regularization strength, establish only the stability supported by the formulation. A unique minimizer in a general nonlinear problem is not automatically a quantitative stability bound. If the claim concerns recovery as noise tends to zero, specify how strength and any discretization change with that noise. Fixed-strength bias may persist. Classical regularization analysis supplies conditions for this limit.

Keep that limit separate from iterations of a solver converging at fixed data and strength. The solver can converge to the exact minimizer of a biased problem. Conversely, early stopping can itself be a regularization choice when its stopping rule has an appropriate noise-dependent justification. Additional iterations then need not improve the subject reconstruction.

For ordinary finite use, obtain only the error or settled distinction the receiver needs. A limiting theorem need not be proved anew when an applicable result and a sufficient finite bound are available.

#### MMP.12:4.6 - Return the useful target and the choice it depends on

Return T(x_lambda) with the forward relation, consequential error assumptions and added restriction needed to interpret it. State what remains unresolved and how much the target changes under the relevant data and regularization variations. Before calling the reconstruction compatible, check its forward residual against the observation error and all other restrictions. Preserve a compatible range when it is needed alongside a nominal reconstruction. A penalty-selected point alone supplies neither a confidence interval nor a posterior distribution.

Regularization changes the grounds for selecting an answer; it creates no new observation from the old records. When a different premise, observation relation or target would remove the difficulty, name that contribution. Further computation helps only if the remaining problem is computational.

You can propose a formulation, calculate its consequences and compare alternatives under stated assumptions. For the intended use, establish the needed subject relation and mathematical argument yourself or obtain them from a qualified source. If a premise remains open, state which conclusion depends on it and what would settle it. B.5.RR carries a changed premise through the reasoning; B.5.MPC.R helps coordinate a revision spanning subject, mathematical and computational contributions.

For two cases that the records fail to distinguish, trace a difference to something you can observe, directly or through its effects (MMP.16). For instance, count the units dispatched from a store even when its stock is unchanged (§5.2). Check the proposed recording rule on both cases and then over the required range. If recovery is unstable, follow the next calculation to see whether it uses only a total, difference or other less sensitive quantity (§5.3). Check that the receiving work can use the proposed answer. If a different result was promised, seek agreement before changing it.

### MMP.12:5 - Archetypal Grounding

**Can one report distinguish the laws?** A single Bernoulli trial produced a success. Any success probability greater than zero admits this report. Two distinct probabilities assign different chances to it, so the law identifies the probability even though this one report leaves its value open (§4.2).

#### MMP.12:5.1 - Recover a split whose contrast is weakly observed

Suppose two nonnegative loads x1 and x2 have exactly known total s=3. A second channel measures a small contrast:

`d=x1-x2; z=0.01*d+e; |e|<=0.02.`

All values are expressed in fixed normalized units. The recorded z is 0.03. The inverse relations are `x1=(3+d)/2` and `x2=(3-d)/2`, so nonnegativity gives -3<=d<=3. The error account gives 1<=d<=5; jointly, the compatible contrasts are 1<=d<=3.

If the question concerns the total or whether d is positive, the known total and the compatible contrast range answer it. A simulation that needs one nominal split must introduce a selection. Suppose its stated reconstruction requirement is to limit the contribution of channel error to at most 1 contrast unit, while accepting at most one-half shrinkage toward balanced loads. This is a modeling preference for the nominal input, not additional evidence that the loads are equal.

Use the objective

`J_lambda(d)=(0.01*d-0.03)^2 + lambda*d^2; -3<=d<=3.`

Its unconstrained minimizer, whenever it lies in that interval, is

`d_lambda=0.01*z/(0.0001+lambda).`

The data-error contribution is bounded by `0.01*0.02/(0.0001+lambda)`. The bound is attained at d=1 and e=0.02 for any nonnegative strength, since both estimates with and without error lie in the admitted interval. Limiting this contribution to 1 therefore requires lambda>=0.0001. The exact-data shrinkage fraction is `lambda/(0.0001+lambda)`; making it at most one-half requires lambda<=0.0001. These two declared requirements select lambda=0.0001.

The nominal result is d_lambda=1.5, hence (x1,x2)=(2.25,0.75). Its predicted contrast record is 0.015, leaving residual 0.015 within the supplied error bound. For this fixed strength, the interior reconstruction gain is 50, compared with 100 for direct inversion. Projection onto the admitted interval cannot increase that gain.

Could we increase the weight lambda until the residual reaches 0.02? At `lambda=0.0002` the reconstructed contrast is 1 and the residual is 0.02. This fits the measurement, yet loses two thirds of an exact contrast. It violates the nominal input requirement.

Return to the selected weight `lambda=0.0001` and examine its bias. If the underlying contrast were d=1 and the error e=0.02, direct inversion would return 3 and this regularized rule would return 1.5. If the underlying contrast were d=3 with e=0, the same observed record would make direct inversion correct and the regularized rule would understate the contrast by 1.5. These are two constructed compatible cases.

What if you may report any real number and want the smallest worst-case absolute error for this record? The compatible interval is [1,3], and both ends are attainable. Any number lies at least half the interval length from one of the ends, since the distances to the two ends sum to at least that length. The midpoint 2 reaches this lower bound. Its maximum error is 1, compared with 1.5 for the nominal value 1.5. The earlier choice answered the separate requirements on channel error and shrinkage.

**Changed condition.** A new acquisition reports the same z=0.03 with supported error bound 0.002. The compatible interval is now [2.8,3]. Direct inversion has data-error contribution at most 0.2, already below the allowed 1. Among weights meeting the error limit, choose lambda=0 if you want the least shrinkage. Direct inversion then returns d=3. Report the compatible interval [2.8,3] alongside it. To minimize worst-case absolute error over that interval, use its midpoint 2.9, with maximum error 0.1.

Keeping the old strength `lambda=0.0001` would return d=1.5 and residual 0.015, incompatible with the new error bound. The smaller measurement error changes which rule can serve the original use.

#### MMP.12:5.2 - A circulation selected away by minimum norm

Three stores exchange material around a directed cycle. Let the nonnegative transfers be a from the first to the second, b from the second to the third, and c from the third to the first. Their stock changes are

`F(a,b,c)=(c-a, a-b, b-c).`

Observed zero stock changes allow every (a,b,c)=(t,t,t) with t>=0. Minimizing a^2+b^2+c^2 selects t=0. The minimizer is unique, yet a circulation of one unit gives exactly the same records. Minimum norm has supplied a nominal no-circulation choice, not evidence that no transfer occurred.

A question about net stock change is already settled. A question about gross transported amount 3\*t remains unresolved unless the subject account supplies another restriction or observation. If the stores can circulate material during unchanged stocks, using the minimum-norm answer as measured throughput would erase the quantity being sought.

#### MMP.12:5.3 - An accumulated quantity with an unstable derivative

In a continuous model on the normalized time interval [0,2\*pi], accumulated activity is N(t), and its rate is r(t)=N'(t). Consider

`N(t)=2*t; N_k(t)=2*t + sin(k*t)/k`

for positive integers k. Their maximum difference is 1/k, tending to zero. Their rates are 2 and `2+cos(k*t)`, whose maximum difference remains 1. Both accumulated curves are nondecreasing. Thus nonnegativity of the rate does not remove this instability in the maximum norm.

A justified bound on rapid rate variation, or a penalty on changes in the rate, can suppress the oscillatory alternative. It also risks suppressing a real short surge. Specify which temporal detail the receiving use needs before selecting that structure.

If the use needs only the total over this interval, both curves give 4\*pi. Recover that target from the endpoints without differentiating. For a fixed sampling interval a finite-difference inverse is continuous, but its error amplification grows as the interval shrinks; this differs from the discontinuity of the function-space inverse just exhibited.

**If the current rate is needed, how far back should we look?** Suppose the errors in the readings of N are each bounded in magnitude by delta. Suppose also that `|r(t)-r(s)| ≤ M*|t-s|` over the interval in use. If you have a reading at t and another at t−h with h positive, estimate r(t) by

`[N_delta(t)-N_delta(t-h)]/h`.

The reading errors contribute at most `2*delta/h`. A common additive offset cancels. With exact endpoints the quotient is the average rate. The difference from the rate at t is bounded by the average of `M*(t-s)` from t−h to t, which is `M*h/2`. Add these two contributions to bound the error in the current rate (§4.4).

For fixed positive delta and M the derivative of `2*delta/h + M*h/2` with respect to h is `-2*delta/h^2 + M/2`. The bound falls up to `h=2*sqrt(delta/M)` and rises thereafter. In a finite set of available gaps, take that gap if present. Otherwise compare the bound at the nearest smaller and larger available gaps, using the one available side if necessary. With zero reading error and M positive, take the shortest gap. With M=0 a longest gap suffices. If the bound is too large, try tighter joint information about errors or rates. The bound alone does not establish that every estimator would fail. Section 11 gives conditions under which the optimal gap also attains a lower bound for the entire signal class.

### MMP.12:6 - Bias-Annotation

The quadratic case makes sensitivity and shrinkage calculable. A smoothness preference can remove discontinuities; a sparsity preference depends on the representation; a learned preference can lose features absent from its construction cases.

The derivations in §5 establish consequences of stated premises. For a claim about a physical or organizational situation, establish those premises in the field. A consequential use may require stronger evidence or a validated bound on the target.

### MMP.12:7 - Conformance Checklist

- The target and forward relation are recoverable, including consequential unknown influences, units and record-error assumptions.
- Compatibility with one report is distinguished from equality of ideal records or record laws. Which changes in the unknowns leave the target unresolved even with ideal data? Which change the data so little that uncertainty can mask a consequential target difference? If a target can be recovered directly or bounded closely enough, the remaining unknowns need not be reconstructed.
- Each hard restriction or penalty has a subject justification or an explicit nominal-selection purpose. Its excluded or discouraged variation is identifiable.
- The strength choice exposes both sensitivity reduction and target loss. A changed observation condition is carried through that choice.
- Existence, uniqueness, stability, vanishing-noise recovery and solver convergence are claimed only at the scope established for the formulation.
- For a claim of compatibility, the forward residual meets the measurement and model error conditions and all other restrictions hold. Report what remains uncertain and which features depend on the chosen regularization.

### MMP.12:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| A unique penalized minimizer is reported as an identified subject value. | Check what the records identify and whether the minimizer fits the observation limits. Show what the penalty favours, which alternatives remain possible and what the choice assumes. |
| A smaller residual is treated as a better reconstruction. | Compare propagated error and regularization bias for the required target, as in :5.1. |
| An old penalty is retained after the noise or forward relation changes. | Recalculate its discrepancy, sensitivity and lost target detail under the changed condition. |
| A smooth or learned reconstruction is used for a feature its construction suppresses. | Change the restriction or return the feature as unresolved. Section 5.3 proves instability and explains why smoothing could hide a surge. |
| A solver's convergence is offered as stability of recovery. | State the fixed computational problem solved and separately establish sensitivity or the noise-dependent limit. |

### MMP.12:9 - Consequences

The practitioner obtains a reconstruction problem with visible reasons for its additional structure. Some questions become cheaper because a stable total or bound replaces full reconstruction. Others gain a useful nominal estimate at the cost of explicitly accepted bias.

The formulation also locates a failed use: unsupported regularity, an unresolved invisible direction, an inadequate forward relation or insufficient numerical control call for different contributions.

### MMP.12:10 - Architectural Rationale

The forward relation determines what the records respond to. The target determines which unresolved variations matter. Regularization determines which remaining variations the reconstruction discourages. Keeping these three contributions separate explains why one fitted answer can be useful for a nominal simulation yet inadequate as evidence about the subject.

This method extends compatible-case interpretation by constructing the recovery rule, choosing its strength and analyzing its induced loss. The distinction from computational approximation preserves the ability to solve the chosen equations accurately while still revising their recovery assumptions.

### MMP.12:11 - SoTA-Echoing

**How should a needed reconstruction be stabilized at the available accuracy?** Compare direct inversion or least squares, a sufficient bound (C.16.IR) and regularization. Start with the quantity the recipient will use. If a bound settles the question, stop there. Otherwise compare how much each rule amplifies the admitted errors and what it loses even on exact records (§§4.2–4.5). In §5.1 a bound settles the sign without selecting a split. Direct inversion has gain 100. When the measurement error bound drops to 0.002, its contribution to the contrast error is at most 0.2, within the unchanged limit of 1. We can then obtain a nominal split without shrinkage. To minimise worst-case absolute error for a given record, compare estimates over all compatible target values. For a closed bounded interval of real values, its midpoint attains that minimum when any real estimate is permitted.

**Adopt** the separation of propagated error and bias in [Clason, *Regularization of Inverse Problems*, Chapter 4, (4.2) and (4.4), Chapters 6–7](https://arxiv.org/pdf/2001.00617v4#page=35). A discrepancy rule with threshold `tau*delta` for `tau>1` can accept a residual larger than delta. This is why §§4.4–4.6 distinguish selection, compatibility and the target criterion. Check the assumptions on the forward operator for the result you use. Justify the penalty by properties of the subject or by the stated purpose of a nominal selection. Reopen the choice when a simpler recovery suffices or a change in errors or model defeats the selected strength.

**When can a learned regularizer change that choice?** **Adapt** the distinction between reconstruction fit and recovery guarantees from [Bednarski and Roith, *Introduction to Regularization and Learning Methods for Inverse Problems*, arXiv:2508.18178v1, §§1.3–1.4, 2.3 and 3.2–3.3](https://arxiv.org/html/2508.18178v1). Its comparison of classical and data-dependent regularization shows how the training distribution and parameter rule affect the resulting guarantee. In §§4.3–4.5 check those conditions for the data used to learn R and the observations on which you plan to use it. If a simple penalty loses a required feature, compare a learned alternative on that feature and include its preparation cost.

[Haimovich et al., *Differentiator for Noisy Sampled Signals with Best Worst-Case Accuracy*, Algorithm 1 and Theorem 1](https://arxiv.org/pdf/2106.05320#page=3) consider measurements at times `0,T,...,kT` with positive T and integer k ≥ 1. **Compare** their worst-case guarantee with §5.3. Use their full class of differentiable signals whose derivatives have global Lipschitz constant at most M and arbitrary errors of magnitude at most delta at each sample. Here M and delta are positive. Additional restrictions on the initial value, the sign of the rate or the joint errors can change the conclusion.

Let K be the smallest positive integer satisfying `K(K+1) ≥ 4*delta/(M*T^2)`. This is where the bound in §5.3 first stops decreasing. Increasing the gap from `j*T` to `(j+1)*T` changes it by `M*T/2 - 2*delta/(T*j*(j+1))`. With `h = min(k,K)*T`, write `B = M*h/2 + 2*delta/h`. Theorem 1(a,c,d) gives width `2B` for the possible current derivatives when all readings are zero. A point estimate using only readings up to the present cannot guarantee absolute error smaller than B over this class. On that record, an interval of smaller radius around the estimate would fail to cover all possibilities. Applying the difference quotient in §5.3 to the current reading and the one h earlier already guarantees error at most B. To repeat the estimate at each tick, keep access to the reading the required number of steps back.

For a **particular history**, additional readings can narrow the interval. You can intersect the bounds from several gaps ending at the current sample. Algorithm 1 uses constraints across the sample history to enclose the current derivative. For a compatible history use the midpoint for an error bound of half the enclosure width. The theorem gives a worst-case guarantee, while a claim of the tightest interval for these particular readings needs its own justification.

[Hertrich et al., *Learning Regularization Functionals for Inverse Problems: A Comparative Study*, arXiv:2510.01755v2, §§5.1–5.5, especially Figure 3](https://arxiv.org/pdf/2510.01755v2#page=21) compare reconstructions across imaging tasks and training conditions. They report evaluation times for their first experiment. In Figure 3, reconstructed geometry can look plausible and differ from ground truth. **Reject** using the ranking on these images to select a regularizer for a different task. In §4.3 compare recovery of the required feature under your observation conditions. Reconsider the choice if a learned alternative preserves that feature better at an acceptable total cost or if the observation model or subject domain changes.

### MMP.12:12 - Relations

- **Uses MMP.11** to construct the model family from which the forward relation is assembled, and **MMP.7** when a probability law of records is needed.
- **Uses C.16.MR** for a missing measurement relation and **C.16.IR** for compatible alternatives and sufficient target bounds. Adds regularized formulation, strength selection and analysis of induced sensitivity and loss.
- **Uses MATH.20** for error and target bounds. **CMP.6 and CMP.8** supply an iterative obtaining method or controlled approximate computation for the selected problem.
- **Supplies statistical inference** with the target, observation account and unresolved dependence on added assumptions when an estimate's probability or uncertainty is needed. **Supplies observation design** with the distinctions an additional observation would need to resolve.
- **Returns to B.5.RR and B.5.MPC.R** when the required result changes the mathematical, subject or computational contribution. C.39 can use that result to construct a missing contribution to obtaining or using observations; C.32.MWA.PP compares its working arrangement.

### MMP.12:End

## MMP.13 - Infer Unknowns Statistically under a Stated Observation Model

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.13:1 - Problem frame

Use this pattern when a probability model describes how records arise, and the work needs an estimate, an interval or a probability about something not directly known. The wanted quantity may be a failure probability, a mean before measurement error, a response for a different mix of cases, or a future outcome.

Start by writing the sentence the result must support. “This procedure covers the fixed unknown in at least 95% of its modeled repetitions” differs from “the unknown lies here with 95% posterior probability under these assumptions.” A probability about the next observation is another question. Choose the inferential construction that supports the required sentence.

The result is an estimator or posterior and its consequence for the requested target, with an interpretable account of uncertainty. It exposes which assumptions make the conclusion possible and which change would require recalculation. Reporting a fitted coefficient and a number labeled “error” can otherwise leave the question unanswered.

This is statistical inference within mathematical modeling. MMP.7 supplies the law of the records; MMP.12 supplies unresolved recovery ambiguities and any regularization choices. The present method constructs what may be concluded under that law and additional inferential assumptions. To choose an action, trace its consequences for those affected. Find out which gains and losses they care about, who can act on the result and what rules or commitments apply. Use MMP.8 to compare the choices available on that information.

The reader needs conditional probability, expectations and quantiles; continuous models also use integration. A mathematically qualified collaborator can supply those operations when the practitioner can specify the observation process and interpret the target.

Use an existing sufficient inference directly. If a compatible range settles the question, C.16.IR can end the work without a probability model. A missing observation law returns to MMP.7; constructing a numerical sampler for an already specified posterior belongs to CMP.9.

### MMP.13:2 - Problem

The distribution of the observed records does not itself choose an estimator, an uncertainty statement or a prior. Those additions can produce different useful conclusions from the same data.

The inferential target may also differ from the fitted parameters. A nonlinear function of parameter estimates can give a different answer from averaging that function over a posterior. Shared uncertainty can remain after many repeated readings. A narrow interval for an expected response can coexist with a wide distribution for the next response.

The problem is to construct the inference needed by the receiving use while preserving its sampling, conditioning and approximation assumptions. When an assumption changes, trace it through the calculation. Reuse an unchanged result if you can show why the change has no effect on it.

### MMP.13:3 - Forces

| Force | Tension |
| --- | --- |
| Target and parameterization | The model can contain many unknowns while the use needs only one function of them. |
| Conditional probability and repeated-use performance | A posterior probability and confidence coverage answer different questions. |
| Convenient defaults and supported assumptions | Independence, a prior or a normal approximation can simplify the calculation while changing its meaning. |
| Joint uncertainty and simple summaries | Separate standard errors can lose covariance needed by the target. |
| Inferential precision and computational precision | More accurate integration can leave the subject uncertainty unchanged. |

### MMP.13:4 - Solution

Specify the target and the intended uncertainty claim. Combine the record law with the inferential assumptions needed for that claim, derive the estimator or posterior, and propagate it to the target. When a premise or target changes the result, revise the affected calculation. Make any required comparisons. For an optional comparison, ask whether a plausible alternative assumption could change the claim, its grounds or its use (§4.6). Return the sufficient result at the scope the calculation supports.

#### MMP.13:4.1 - Fix the target before choosing a fitting routine

Write q=g(theta), where theta denotes the unknowns in the observation model. It can index a distribution or unknown function, not just a finite vector. State the population, conditions and time range that make q meaningful. Distinguish unknowns needed only to explain the records from the target being returned. When the target aggregates contributions, choose their weights from the population and quantity requested. A mean giving equal weight to each site and a mean giving equal weight to each person can differ when site sizes vary. When people occur at several sites, establish how often each is to contribute. A site average can answer a site question directly. Before reusing group estimates with new weights, trace how the mix could affect each group’s outcome or how it was observed. If the earlier estimates no longer apply, obtain the affected terms for the new conditions (§5.3).

For prediction, instead name the new outcome Y_new and its observing conditions. A conditional mean of Y_new is a function of theta; the realized Y_new also varies under the model. A proposed intervention requires a supplied causal identification argument before a fitted association can be interpreted as its effect.

Select the simplest result that supports the required claim or decision. It may be a point estimate with a stated error property, an upper confidence bound, a posterior probability of a threshold, or a predictive distribution. A threshold action still needs its loss or decision rule; a probability or confidence level does not choose that action by itself.

#### MMP.13:4.2 - Recover the law and the assumptions being added

Take the joint law P_theta of the records Y from MMP.7. Retain its inclusion, censoring, dependence and stopping conditions. Where a common probability-mass or density representation exists, inserting the observed y gives the likelihood L(theta;y)=p_theta(y).

The likelihood compares how parameter values account for the same records. It is not a probability distribution over theta merely because it can be plotted or maximized. Likewise, records in separate rows are not necessarily independent observations.

Use the existing ambiguity result from MMP.12 or C.16.IR. If two parameter values give the same observation law and different q, the records cannot distinguish that target. A prior or restriction may support a conditional answer, whose dependence on that addition remains visible.

Choose the inferential branch by the claim required. Frequentist construction assesses a data-to-answer rule across the specified observation law at fixed unknown values. Bayesian construction adds a prior law and conditions their joint model on the observed records. Both branches require grounds for the observation model they use.

If the same data choose a model, tuning value or prior hyperparameter, include that adaptation in the inference being claimed. Treating an estimated quantity as externally known can understate uncertainty. A sensitivity comparison can instead hold the data fixed and show the consequence of several explicitly conditional assumptions.

#### MMP.13:4.3 - Construct an estimator and its frequentist uncertainty when needed

An estimator is a rule q_hat=T(Y), chosen before its repeated-use properties are assessed. Derive it from the target and observation law: for example, invert an observable expectation, solve an estimating equation, or maximize a likelihood and obtain the required function of the fitted values. State the selected property, such as a controlled error probability or mean squared error. Likelihood maximization alone supplies no interval. For a fixed group whose observed members are chosen by a draw, MMP.7 §4.3 shows when to divide each observed contribution by its chance of inclusion. That calculation gives the right total on average over draws. For the spread of the estimate, work out which cases can be observed together. On a small finite list, calculate the estimate each feasible draw would give at the same underlying values and weight its squared deviation from the total by that draw’s probability. For unknown values, check which of those comparisons the data or further assumptions can support.

One general confidence construction chooses, for each admitted theta, an acceptance region A_theta of possible records such that

`P_theta(Y in A_theta) >= 1-alpha.`

After observing y, retain those theta for which y lies in A_theta, and map them through g. The resulting set C(y) has coverage

`P_theta(g(theta) in C(Y)) >= 1-alpha`

under the stated law. To construct such a region, try the estimator from the start of this section as a statistic. Compare its distributions under parameter values giving different targets. Which outcomes would count against the proposed target in the direction that matters? Keep the excluded probability within alpha at each admitted theta. For an upper bound on a rate, check how the count changes with the rate. In §5.1 higher rates make small counts less likely. For each proposed rate in that model, exclude the largest lower tail with probability below alpha, keeping ties together. If you count the complementary events instead, reverse the tail. A target-specific statistic can make this much cheaper than constructing a set for every nuisance parameter. The binomial inversion in :5.1 is a small example.

Coverage describes the procedure across repetitions allowed by the model, at fixed theta. It does not assign posterior probability to the parameter in the one observed interval. Nor is a confidence set the set of all logically possible values: a value outside it may still assign a small positive probability to these records.

Use an exact distribution or justified pivot when available. An asymptotic approximation needs its sample-size, regularity and boundary conditions. A bootstrap needs a resampling unit and mechanism that represent the dependence and the fitted procedure; resampling individual readings cannot reproduce an omitted common calibration error. Report approximate coverage as such unless a stronger guarantee is available.

The observation plan belongs to the guarantee. An interval justified at a fixed sample size need not preserve its coverage when repeatedly inspected until it looks favorable. Use a method valid for the actual stopping plan. For countably many looks, one conservative construction allocates error probabilities alpha_j with sum at most alpha to valid per-look intervals; the union bound gives simultaneous coverage. An applicable confidence-sequence method can provide a less conservative construction. This is a choice of inferential guarantee, not a requirement to collect more data.

#### MMP.13:4.4 - Construct a posterior when conditional probability is needed

Supply a prior probability law Pi with its subject meaning. To propose one, use earlier evidence or a specialist’s assessment of plausible ranges and their chances before seeing the records at issue. Compare the outcomes it predicts through the observation model with that knowledge. Keep unsupported choices conditional (§5.1). Reweight that law by the observed likelihood and normalize, preserving any point masses and continuous parts. For a set A to which the prior assigns a probability,

`Pi_y(A) = integral_A L(theta;y) Pi(dtheta) / integral L(u;y) Pi(du).`

Pi_y denotes the posterior law. Integration against Pi means combining values under the specified prior: a sum for discrete unknowns, integration against a density where one exists, and both contributions for a mixture. A function-valued unknown requires a specified prior law and likelihood on that space, not an assumed ordinary density.

The denominator must be finite and positive; an unnormalized expression alone does not establish a posterior probability law. For a real vector theta whose prior has a density pi(theta) with respect to ordinary volume dtheta, the posterior density is

`pi(theta | y) = L(theta;y)*pi(theta) / integral L(u;y)*pi(u) du.`

This density formula is a representation of the preceding law construction under that condition. A uniform prior depends on the parameterization, and an improper prior requires a separate argument that the posterior exists.

For example, give a failure probability p prior mass 1/2 at p=0 and a uniform distribution on [0,1] for the remaining 1/2. One failure-free Bernoulli observation has likelihood 1-p. The unnormalized atom has mass 1/2; the weighted continuous part has mass 1/4. Normalizing by 3/4 leaves posterior mass 2/3 at zero. The remaining 1/3 has conditional density 2\*(1-p) on [0,1]. Using only the ordinary density would lose the atom.

Retain joint dependence when removing nuisance unknowns. Sum or integrate the joint posterior over them, or calculate g(theta) from joint posterior draws. Independently combining draws from marginal distributions changes the joint law unless independence is established.

Derive the posterior of q through that transformation. For a set B,

`P(q in B | y) = integral 1{g(theta) in B} Pi_y(dtheta).`

A credible set has its stated posterior probability under this model and prior. A posterior mean, median or quantile is a chosen summary of that law. In general, `E[g(theta)|y]` differs from `g(E[theta|y])`; :5.1 computes the difference.

A penalized optimum from MMP.12 can coincide with a posterior mode when its objective represents the chosen likelihood and prior. That optimum still does not supply the posterior spread. If a prior resolves an otherwise unidentified difference, preserve that source of the resolution in the returned result.


#### MMP.13:4.5 - Propagate uncertainty to the actual receiving quantity

For a posterior predictive result, construct the law of the new observation under its specified conditions and average it over the posterior law:

`P(Y_new in B | y) = integral P(Y_new in B | theta,y) Pi_y(dtheta).`

In the density case of :4.4, Pi_y(dtheta) is pi(theta | y) dtheta. For a mixed posterior, include its atoms as well as its continuous contribution.

This includes both uncertainty in unknowns and the modeled variation of a new outcome. Where variances exist, the decomposition is

`Var(Y_new|y) = E[Var(Y_new|theta,y)|y] + Var(E[Y_new|theta,y]|y).`

The second term alone concerns uncertainty in the conditional mean. It gives the full predictive variance only if the expected conditional variance is zero.

For a frequentist prediction set, construct a region of past and future records with at least the required probability under each admitted parameter value. Given the observed past, return the future values paired with it in that region. The set covers the future exactly when the pair belongs to the region. This gives repeated-sampling coverage over the pair. Coverage conditional on a particular past needs a separate argument.

One construction subtracts a predictor based on the past from the future value. Substitute the observation laws before bounding this error. A shared calibration term with the same coefficient cancels. A fresh one can add variation (:5.2). Add the error limits back to the predictor to obtain the prediction limits.

For a posterior of a real parameter vector theta with covariance V, the linear target q=a\^T\*theta has posterior variance a\^T\*V\*a. A frequentist covariance calculation instead uses the sampling covariance of the joint estimator, retaining its repeated-use interpretation. For a nonlinear target, propagate the joint posterior or derive uncertainty from the estimator's sampling law; an approximation needs its own conditions. A confidence set for theta can be mapped through g to obtain a confidence set for q; projecting a large joint set can be conservative. A marginal interval for each coordinate does not automatically give simultaneous coverage for a function of them.

Then obtain the numerical answer with the needed accuracy. To preserve a one-sided coverage guarantee, use the exact endpoint or round outward. CMP.8 supplies controlled approximate computation; CMP.9 supplies a sampler or randomized computational estimator. The posterior distribution, a confidence procedure and the algorithm approximating their consequences are different results. More posterior draws can reduce Monte Carlo error in a computed mean while leaving the posterior uncertainty about q unchanged.

#### MMP.13:4.6 - Test the claimed consequence and revise the assumption that matters

Check the derivation at the level needed for its use. In a finite model, normalization, enumeration or an exact calculation may suffice. For an approximate frequentist procedure, simulation at fixed parameter values can expose bias or coverage failures under the assumed law. For a posterior computation, a suitable simulation-based calibration check draws parameters and data from their joint model and tests the inference computation. These are different checks. Agreement under a model does not establish that the model describes the subject.

Follow any prescribed checking procedure. Where only the claim needs establishing, an applicable exact result can suffice. Choose further checks for what remains unresolved. Data generated for a simulation add no observations of the subject.

When a premise or target changes, recalculate the affected target and uncertainty; reuse unaffected results. For an optional sensitivity check, compare a plausible alternative dependence, prior scale, inclusion probability or target-population weight only if it could change the claim, its grounds or its intended use. State whether an altered result comes from changed records, changed assumptions or a changed target, and keep a material disagreement visible.

If predictions fail, use MMP.14 to locate the discrepancy and test a revision. Draw on the subject method and MMP.11 for a change to the model family. If an intervention effect still needs identification, use MMP.15. Consider a new observation when the existing result is insufficient.

#### MMP.13:4.7 - Return the conclusion at its established meaning

Return the target, the estimate or distribution, the meaning of its uncertainty, and the assumptions whose variation changes its use. Identify a numerical approximation limit separately. Say whether the claim concerns an unknown quantity or a future outcome. For either target, state what varies across repetitions in a coverage claim or what prior and records a posterior probability depends on (§§4.3–4.5).

Use the sufficient result. C.11.DUA helps compare another observation, a changed formulation, more computation or action with remaining uncertainty when that choice is live. B.5.RR carries a changed premise through the reasoning; MMP.8 receives inference when a choice needs its consequences and preferences.

A methodological use can revise how a working method treats uncertainty: retain a shared influence, compute the requested derived quantity, or stop demanding an unidentified parameter when a sufficient consequence is available.

### MMP.13:5 - Archetypal Grounding

#### MMP.13:5.1 - Zero recorded failures: two different uncertainty claims

A device is tested for a fixed four operations. All failures are recorded, and the supplied model gives independent Bernoulli outcomes with one unchanged failure probability p. No failures occur, so K=0 and the likelihood is proportional to (1-p)^4.

Suppose the requested target is the probability of at least one failure in two further operations under the same condition:

`q=1-(1-p)^2.`

The future operations are assumed independent conditional on the same p.

**Frequentist construction.** The likelihood estimate is p_hat=K/4=0. Inserting it into the familiar normal standard-error expression gives zero estimated standard error and the interval [0,0]. At p=0.2, zero failures occur with probability 0.8^4=0.4096, and [0,0] excludes the true p on every such occurrence. This alone rules out 95% coverage.

For a one-sided 95% binomial upper confidence procedure, invert the lower-tail probability: for k<4 choose U(k) satisfying

`P_(p=U(k))(K<=k)=0.05,`

and set U(4)=1. Binomial test inversion gives coverage at least 95%, allowing conservatism from discreteness. At k=0,

`(1-U)^4=0.05, U=1-0.05^(1/4) < 0.5272.`

Since q increases with p, its upper confidence limit is

`1-(1-U)^2=1-sqrt(0.05) < 0.7764.`

Both decimal bounds round upward. The 95% concerns coverage under repeated sampling. A posterior probability needs a prior.

**Bayesian construction.** Choose a uniform prior for p on [0,1]. Multiplying and normalizing gives posterior density

`pi(p|K=0)=5*(1-p)^4; 0<=p<=1.`

Thus E[p|K=0]=1/6, and the posterior 95% upper quantile of p is `1-0.05^(1/5) ≈ 0.4507`. Transforming that quantile gives a posterior 95% upper quantile of q of `1-0.05^(2/5) ≈ 0.6983`. Its smaller value does not make it a uniformly better confidence limit; it expresses a different conditional claim with a prior.

To obtain the probability of a failure in the next pair, average q itself:

`E[q|K=0] = 1 - integral_0^1 (1-p)^2*5*(1-p)^4 dp = 2/7.`

Using the posterior mean of p first would give `1-(5/6)^2=11/36`, a different value. The posterior predictive probability is 2/7; the event of a failure in that pair remains a binary future outcome.

**Changed assumption.** Hold the four records fixed but replace the uniform prior with density `9*(1-p)^8`, favoring lower failure probabilities. The posterior becomes `13*(1-p)^12`. The posterior probability of p<0.2 changes from `1-0.8^5=0.67232` to `1-0.8^13 ≈ 0.94502`; the predictive probability for a failure in the next pair becomes 2/15.

These changes come entirely from the prior. The same four observations support both conditional calculations. The relevance of the new prior needs its own grounds. If its relevance is unresolved, return the conditional results and their difference. The frequentist bound remains available without that prior under the original fixed-sample observation model.

#### MMP.13:5.2 - A common calibration error survives averaging

Four readings in fixed units are 9, 10, 10 and 11, giving mean 10. Initially suppose

`Y_i=mu+epsilon_i; epsilon_i independently Normal(0,1).`

The noise variance 1 is supplied, not estimated from these four values. The sample mean is an estimator of mu with variance 1/4. An exact normal 95% confidence procedure uses `mean(Y) +/- c/2`, where c is the 0.975 standard-normal quantile, approximately 1.96. The realized interval is approximately [9.020,10.980].

A prediction interval for one independent future reading uses the error `Y_new-mean(Y)`, whose variance is `1+1/4`. Its realized 95% interval is approximately [7.809,12.191]. Uncertainty about the mean and variation of the future reading require different intervals even before any model revision.

Now revise the calibration account:

`Y_i=mu+B+epsilon_i; B~Normal(0,1).`

B is independent of the individual errors, shared by all readings in one setup, and drawn afresh across the repeated setups used to define the coverage claim. Then

`Var(mean(Y))=1+1/4.`

The confidence interval for mu widens to approximately [7.809,12.191]. Treating B as a fresh independent error on each row would instead give variance 2/4 and understate the uncertainty. More readings in this same setup reduce the individual-noise term but leave the calibration term.

Prediction also depends on what stays shared. A new reading in the same setup has the same B, which cancels in `Y_new-mean(Y)`; the prediction-error variance remains 1+1/4. A reading in a new setup with independent B_new has variance `1+1+1+1/4=3.25` for that error, giving approximately [6.467,13.533].

These are coverage statements over the stated repeated-observation law. If B is only an unknown fixed offset with no bound or probability law, these normal intervals for mu do not follow. MMP.12 then retains the unresolved separation of mu and B; assigning B a distribution is an additional modeling contribution.

#### MMP.13:5.3 - Infer the rate for the receiving workload

Two classes of requests have different probabilities of finishing by a deadline. For class A, seven of eight observed requests finish; for class B, one of eight finishes. Assume fixed sample counts, independent Bernoulli outcomes within each class, independent class data, and independent uniform priors for p_A and p_B.

The posterior densities are proportional to `p_A^7*(1-p_A)` and `p_B*(1-p_B)^7`: Beta(8,2) and Beta(2,8). Their means are 0.8 and 0.2, and each variance is 4/275. The posteriors are independent under the stated construction.

For a future workload selecting the two classes equally, the conditional completion probability is `q_old=(p_A+p_B)/2`, with posterior mean 0.5. Now change only the receiving workload: its known class proportions are one-quarter A and three-quarters B. The target becomes

`q_new=p_A/4+3*p_B/4.`

Its posterior mean is 0.35 and its posterior variance is

`(1/4)^2*(4/275)+(3/4)^2*(4/275)=1/110.`

No new fitting is needed for this changed target. Carrying forward 0.5 would answer for the old mixture. If the target were an individual future completion indicator, its posterior predictive probability would be 0.35 and its variance 0.35\*0.65, rather than 1/110.

The transfer assumes that the within-class probabilities remain applicable. Check whether the classes compete for the same staff or equipment. Even with unchanged service times, the new mix can change how long each class waits. If so, derive or estimate completion chances under that load before transferring the calculation. Uncertain class proportions or a shared influence on the two probabilities require joint uncertainty, rather than the independent weighted-variance calculation above.

### MMP.13:6 - Bias-Annotation

The worked laws are simple enough for exact calculations. Real records can have selection, dependence, weak identification or model mismatch that a convenient binomial or normal family conceals. The reported uncertainty depends on the assumptions used in the inference. It does not automatically account for an omitted mechanism.

Bayesian and frequentist results are compared by the conclusions they support. A narrower interval alone cannot rank different probability meanings. The choice of prior, coverage domain and receiving target is part of the inference, even when software supplies defaults.

### MMP.13:7 - Conformance Checklist

- The unit, weighting where relevant, conditions and scope of the inferential target fit its receiving use. Distinguish the target from the other unknowns in the observation model and from any later choice of action. Check whether uncertainty in those unknowns affects the target (§§4.1–4.2).
- The observation law retains consequential recording, dependence and stopping assumptions.
- The estimator's repeated-use claim or the posterior's conditioning assumptions are recoverable; normalization or coverage has an applicable basis.
- Joint uncertainty is propagated to the target. Parameter uncertainty, future-observation variation and numerical error are distinguished.
- A change affecting the result is carried through the affected target and uncertainty calculation. Any required sensitivity comparisons are complete. An optional comparison addresses a plausible change that could affect the claim, its grounds or its use. An unchanged inference sufficient for that use needs no further comparison.
- The returned conclusion is sufficient for its use or names the missing contribution.

### MMP.13:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| A confidence interval is read as posterior probability for the observed interval. | State which object varies under the probability law and which claim the construction supports. |
| A likelihood curve or penalized optimum is treated as a posterior distribution. | Supply and normalize the prior-likelihood construction before using posterior probabilities. |
| A derived result is computed only from parameter means or separate standard errors. | Transform the joint inference; retain nonlinear effects and covariance. |
| More readings are assumed to remove a shared uncertainty. | Trace the shared term through the quantity you need. It may cancel in a difference or persist in an average. If it is random, use its joint law. For an unknown fixed offset, check what the observations can distinguish (§§4.2, 4.5 and §5.2). |
| Smaller Monte Carlo error is reported as less subject uncertainty. | Qualify the computed summary separately from the distribution it summarizes. |
| The prior or fitted model is changed without recalculating the receiving conclusion. | Carry the revised assumption through the target and uncertainty calculation. |

### MMP.13:9 - Consequences

The receiver gets an estimate or distribution with a usable meaning for its uncertainty. A needed probability, bound or prediction can be obtained without recovering every parameter, and a changed target can sometimes reuse the existing joint inference.

The method also makes the cost of assumptions visible. Another record, another prior and another numerical approximation change different parts of the answer. A sufficient inference can be used while a stronger claim remains unresolved.

### MMP.13:10 - Architectural Rationale

The observation model describes how records vary. The inferential construction determines how those records support conclusions about unknowns. Target propagation determines which consequence reaches the receiving use. Their separation permits a computation to be correct while its prior, target or observation assumption is still reconsidered.

This preserves the distinction from inverse-problem regularization, numerical computation, causal identification, model criticism and decision making. These methods can supply inputs to statistical inference or use its results. Each requires its own operation.

### MMP.13:11 - SoTA-Echoing

**Carrying fitting into the required conclusion.** **Adopt** target-specific propagation of joint uncertainty rather than reporting a coefficient table or substituting parameter means. [Gelman, Vehtari and McElreath, *Statistical Workflow*, §§1.3–1.6 and 1.10, author manuscript dated 5 December 2025 for the 2026 article](https://sites.stat.columbia.edu/gelman/research/published/Statistical_Workflow_article.pdf) explains how dependencies, derived quantities and calibration affect both Bayesian and non-Bayesian workflows. This changes :4.1 and :4.5–4.6. A claim that the chosen model fits the subject still needs evidence for that model. In :5.1 and :5.3 the extra calculation is small and produces the requested probability or workload estimate. Reopen when another construction gives the same target meaning and uncertainty at lower effort, or when changed dependencies defeat the propagation.

**Uncertainty near a parameter boundary.** A common default is the normal standard-error interval, which collapses in :5.1. Check the distribution of the statistic at and near the boundary under the actual observation plan (§4.3). For a fixed number of independent trials with one common event probability, **adopt** binomial tail inversion when its coverage is wanted. **Retain** a posterior alternative when the requested probability conditions on the data under a stated prior. [NIST/SEMATECH e-Handbook, §7.2.4.1](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm) supplies the explicit comparator and small-sample construction. The few tail calculations cost little here and repair the degenerate result; discreteness can make coverage conservative. A posterior requires the additional prior and can change materially with it. This comparison governs :4.3–4.4 and :5.1, not a universal preference for exact intervals. Reopen for a changed sampling law or a justified approximation that meets the same coverage need more efficiently.

**Inference when observations determine stopping.** **Adapt** the simultaneous coverage construction in :4.3 when the observation plan allows a data-dependent stopping time. The guarantee concerns the chance that the intervals each contain their respective target simultaneously over the times considered. [Howard et al., *Time-uniform, nonparametric, nonasymptotic confidence sequences*, §1 and equation (1), arXiv:1810.08240v9](https://arxiv.org/html/1810.08240v9) supplies the stronger guarantee and its cost in interval width. Check that the sampling process meets the assumptions of the particular sequence you use. A fixed-time method can suffice for the observation plan it covers. Reopen when the actual stopping rule changes or a narrower valid construction improves the needed inference at comparable effort.

### MMP.13:12 - Relations

- **Uses MMP.7** for the law of recorded outcomes and **MMP.11** for the model family when that family needs construction.
- **Uses MMP.12 and C.16.IR** for unresolved recovery distinctions and sufficient target bounds. Adds estimator or posterior construction and the meaning of inferential uncertainty.
- **Uses CMP.8 and CMP.9** to obtain numerical consequences of the selected inference, with computational error separate from inferential uncertainty.
- **Supplies prediction and model criticism** with conditional consequences that can be compared with relevant observations. A causal interpretation additionally needs its identification argument under C.28.
- **Supplies MMP.8** with estimates or distributions used in a decision; **C.11.DUA** compares the value of further information or computation when needed.
- **Uses B.5.RR** to propagate a changed premise. C.39 can use the resulting inference to construct the changed contribution to obtaining or interpreting records; A.3.1.MV distinguishes a Method variant from an implementation correction.

### MMP.13:End

## MMP.14 - Find and Repair a Mathematical Model's Failed Predictions

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.14:1 - Problem frame

Use this pattern when a mathematical model's predictions leave a consequential feature of the observations available for comparison unexplained, or when a proposed use makes such a discrepancy worth examining. A model may reproduce an overall average while missing conditional responses, bursts, extremes or the records that a selection rule permits.

Start with one needed prediction and a feature whose failure would change its use. For overload, compare relevant tails or sequences, not only the fitted mean. Construct that feature under the model on comparable records. The first result can be a localized discrepancy, a repaired calculation, or a sufficient reason to retain a narrower use.

When the model changes, identify the revised assumption and the consequence to recalculate. A supported restriction of use or an unresolved choice between repairs can also be the useful result. A small residual is not a certificate of adequacy; a nonzero residual is not automatically a model failure.

This is model criticism within mathematical modeling. MMP.7 supplies the recording law, MMP.11 the available model family, and MMP.13 inference within a stated model. Here the work constructs and interprets comparisons that can change that model. A physical, biological, economic or other subject method supplies the meaning and admissibility of the proposed repair. Predictive improvement alone identifies neither a causal mechanism nor an intervention effect.

Under unchanged conditions, an established calculation, bound or checked prediction may suffice. C.11.DUA selects further checking when its possible outcomes can change the answer, claim or warranted use.

### MMP.14:2 - Problem

An optimizer can improve fit without repairing the needed prediction. A model can fail a broad diagnostic while retaining a sufficient narrower answer. Apparent disagreement can also come from comparing latent quantities with selected records, numerical approximation, or ordinary model-permitted variation.

Even a real discrepancy rarely names its cause. Large residuals might reflect a missing predictor, varying noise, dependence, selection or an erroneous observation. Wholesale replacement hides the changed assumption; making every observed feature look ordinary can fit chance patterns.

The working problem is to construct a comparison that can expose the relevant mismatch, trace it to a revisable part of the model, and establish what the revision changes without treating reused data or simulated agreement as new external evidence.

### MMP.14:3 - Forces

| Force | Consequence for the method |
| --- | --- |
| Intended use versus overall fit | The discrepancy must retain distinctions on which the receiving prediction depends. |
| Sensitivity versus ordinary variation | A useful diagnostic can reveal systematic failure without declaring every unusual observation erroneous. |
| Localization versus ambiguity | A pattern of failure narrows repairs but often does not uniquely identify the defective assumption. |
| Adaptation versus evaluation | Data used to choose a repair cannot also supply an untouched assessment of that choice. |
| Flexibility versus retained structure | A repair must preserve needed constraints and account for the additional estimation or regularization it introduces. |
| Assurance versus effort | Use available comparisons first; acquire more evidence only for a consequential unresolved claim. |

### MMP.14:4 - Solution

**Choose a discrepancy that could affect the use → compare like predictions and records → trace any mismatch → if a repair is justified, recalculate and compare its consequences → return the supported use or the remaining uncertainty.**

#### MMP.14:4.1 - Choose the prediction and the discrepancy together

Use the specified prediction target, horizon and circumstances when these are given. To find them, trace how the recipient would use the forecast. Vary the load, timing or mix of cases. Trace how the change could affect what the recipient does or what they can conclude from the forecast. Identify what they need to predict for that use and how far ahead. Distinguish the unit observed from the unit to which the forecast or a decision applies. A prediction for one member of a group can require different evidence from a prediction about the whole group (§5.1).

Recover the model and its observation law. Retain units, inputs, initial conditions, exposure, recording rules and material dependence. Separate unknown parameters from assumptions such as constant response, independent errors or complete recording.

**What if all the comparisons agree?** Start with what the prediction will be used for. What would have to change to reverse a decision or invalidate its grounds? Try changing that feature while keeping the reported comparisons fixed. Can the observation rule hide the change? Could two effects offset each other? Use the proposed change to construct a rival account. If it fits the subject, derive what each account predicts for a record a practitioner could obtain, including how that record would be selected. Agreement can suffice if the remaining differences cannot matter for the assigned use.

Where a check is still needed, choose a discrepancy $D$ that could reveal the failure that matters for this use.

- Conditional bias can be exposed by mean residuals within relevant input ranges, rather than a mean over all inputs.
- A tail count $D(y)=\sum_i 1\lbrace y_i>u\rbrace$ asks whether the model accounts for excursions beyond the consequential level $u$.
- A run length or $D(r)=\sum_{i=2}^n r_i r_{i-1}$, with residuals in observation order, can expose dependence hidden by a histogram.
- A distribution of recorded categories can reveal that predictions concern unfiltered events while observations concern selected records.

Compare the information the prediction needs with the summary used in fitting. Vary a feature absent from that summary, compensating elsewhere to keep the summary fixed if necessary. For a fitted overall mean, try exchanging a timely outcome in one group for a late one in another while keeping the total and group sizes fixed. Calculate how the observed group rates would differ. Use a conditional plot, statistic or bound sensitive to that variation. A statistic that fitting nearly forces to agree has little power to expose the omitted structure. Identify which repair could change the chosen feature.

If the calculation needs specialist help, ask for a way to generate comparable records or derive the reference distribution. Before relying on it, recover the target, the assumptions and the interpretation of the conditional distributions or bounds.

#### MMP.14:4.2 - Generate the comparison the question requires

Compare quantities with the same meaning. Replicated physical states are not yet rounded, censored or selected records. Carry them through MMP.7's recording law.

For a **posterior predictive comparison** with a replicate independent of the original data given the inputs and parameters, obtain joint parameter draws from MMP.13 and generate records conditionally:
$$
 \theta^{(s)}\sim\pi_M(\theta\mid y,x),\qquad
 y^{\mathrm{rep},(s)}\sim p_M(y^{\mathrm{rep}}\mid x,\theta^{(s)}).
$$
Here $M$ names the model and $x$ the retained input and recording conditions. Compare $D(y)$ with $D(y^{\mathrm{rep},(s)})$. If the discrepancy depends on parameters, calculate $D(y,\theta^{(s)})$ and $D(y^{\mathrm{rep},(s)},\theta^{(s)})$ at the same draw.

Decide what repeats. When continuing a dependent series, condition the new observations on the relevant observed history as well. New observations for existing groups with their inferred effects differ from new groups with regenerated effects. Retain or regenerate effects according to the questioned prediction. Do not independently redraw an effect that should be common to an entire batch.

A **non-Bayesian comparison** can use a specified parameter value, an exact conditional reference distribution that eliminates a nuisance parameter, or a fitted-model simulation. State which is used. When the reference concerns a statistic of a fitted procedure, reproduce the fitting step on each simulated dataset; a simulation that holds its fitted coefficients fixed generally answers a different question. A parametric bootstrap can give an approximate reference distribution.

For an exact conditional comparison on discrete records, factor the record probabilities. Collect the counts, sums or other features that enter the factors involving the unknown parameter. Try them as a summary. Within each group with that summary the probabilities must be known nonnegative weights times one common factor containing the unknown parameter. Condition on that summary when it has positive probability. Divide each weight by the sum of the weights in the group. The common factor cancels. Check whether the discrepancy can still vary within the group. Conditioning away the difference under investigation leaves the comparison powerless to detect it.

For a **held-out comparison**, match the information available when predicting. Withhold new observations within a known group, a whole group for prediction in a new group, or future records beyond each forecast date, as appropriate. Keep the records being predicted out of preprocessing, fitting, tuning and selection. To use a more convenient partition, show why its bias and variability allow the intended conclusion.

Write a held-out predictive law as $Q_M(y_H\mid y_T,x)$, where $T$ is the available training information and $H$ the withheld portion. Compare the models on the same $H$, target and scoring convention. Use a joint block prediction when the question depends on within-block dependence. Pointwise scores can still answer a declared marginal prediction question; they do not test all joint behavior.

Exact enumeration or algebra may replace simulation. If a deterministic prediction and an observation each have established error bounds, compare their admissible ranges. Disjoint ranges expose an incompatibility under those bounds; overlapping ranges do not prove the model.

#### MMP.14:4.3 - Interpret the difference at the comparison's actual strength

Inspect where discrepancies occur, not just whether one aggregate score changes. Compare direction, size, input region and persistence with the variations that the reference construction permits.

A posterior predictive tail fraction describes a conditional comparison under the fitted model. It is not generally a frequentist p-value with a uniform null distribution. An exact conditional tail probability, a fitted bootstrap approximation and a held-out loss have different interpretations. None is the probability that the model is false.

Account for the construction's resolution when it can change the result. Zero exceedances in finitely many simulations does not establish a zero tail probability. Approximation error, poor sampling or an inaccurate held-out calculation can create an apparent discrepancy. CMP.8 and CMP.9 supply the relevant numerical error account. Checking recovery on data generated by the model can expose computational faults; success there does not establish the model's correspondence with the subject.

A pattern found after searching many views remains a useful clue, but its nominal tail area is not automatically calibrated for that search. If a repeated-error guarantee matters, account for the selection or use a suitable untouched comparison. Exploratory diagnosis need not claim that guarantee.

A discrepancy can warrant restricted use, examination of one component, or rejection of a prediction. If the check finds no discrepancy, qualify that finding by what the check can detect at its resolution.

#### MMP.14:4.4 - Change the part that explains the consequential mismatch

First trace the disputed prediction through its calculation and observation meaning. A wrong unit, event label, numerical solution or censoring convention can require correction without changing the underlying subject relation.

Then formulate a small number of plausible revisions. Show the changed mathematical component and why it can affect the discrepancy:

| Located feature | Possible construction to examine |
| --- | --- |
| Residual means vary with an omitted input | For an omitted input $z$, try $m_0(x)+b\thinspace h(x,z)$ with a subject-admissible $h$. Estimate $b$ where the records support it and recalculate the conditional response. If $z$ will be missing at prediction time, average over its law given the information then available or qualify the forecast (§4.2). |
| Dispersion varies by input while the mean remains adequate | Replace constant error scale by a positive function $s(x)$; compare conditional spread and the receiving tail probability. |
| Residual sequences have dependence absent from the model | Model joint errors. A covariance can suffice for the variance of a sum. For tail risk, derive the block or horizon law, for instance from a recurrence $e_t=\rho e_{t-1}+\eta_t$ with specified initial and innovation laws. |
| Available records exclude outcomes the prediction includes | Change the recording or selection component using the established inclusion rule; predict the retained records, keeping the latent law separately visible. |

The same symptom can have several explanations. Do not delete observations or inflate noise until everything passes. Use subject knowledge and existing discriminating observations to choose, retain conditional alternatives, or return the missing distinction.

Use MMP.11 to preserve support, constraints and known relations when extending the family. Use MMP.13 to infer the revised unknowns; MMP.12 supplies a justified restriction when added flexibility makes recovery unstable. Changed priors, constraints or noise laws can change the answer without adding information to the records.

If a new observation is worthwhile, use MMP.16 to find a feasible way to distinguish the accounts. A predictive repair does not identify an intervention effect. For that question use MMP.15. Obtain the subject assumptions and practical means each inquiry needs. A narrower supported use can finish without either continuation.

#### MMP.14:4.5 - Recalculate the consequence and examine the repair

Recalculate the original discrepancy and the receiving quantity under the revision. Show what changes and what remains unchanged.

Compare the revised consequence with the previous one on the same relevant basis. Compare another available model or a narrower use when it can change the choice of repair. A simpler model can be preferable when its retained result suffices and the added component contributes only estimation noise or cost. A better average score can coexist with a worse consequential tail or subgroup prediction; inspect that conflict directly.

**What did we assess?** The data that prompted a repair show what it accommodates. To assess a fixed forecast, apply it to suitable records untouched during development. Once you tune on them, they belong to development too.

To assess the whole procedure, make the split of §4.2 before choosing the repair. Within each training portion repeat diagnosis, selection and fitting, including any internal comparisons. Score the resulting predictions on the corresponding withheld portion. For a procedure that learns during use, predict and score in order. Release each outcome for later updates only when it would have been available. Compare the resulting scores at the scale and with the weights of the intended use (§5.1).

You can recalculate with available held-out records, derive the affected consequence, retain a conditional result or restrict use. C.11.DUA determines whether resolving the remaining limitation is worth its cost. If a claim depends on a comparison that has yet to be made, leave that claim open.

#### MMP.14:4.6 - Return the model and its changed use

Return the changed relation or distribution, retained assumptions, relevant comparison, and consequence to use or recalculate. Include ambiguity where it affects use. A short explained calculation can suffice.

If the available records can reveal the disputed difference, say how. For a methodological use show how to choose the discrepancy, produce comparable predictions and find which component to reconsider. If the recording rule hides the difference, explain why and what use remains supported. If the answer is still open, identify the missing contribution. Keep any observation the work itself requires.

Start from a consequential disagreement or from a use for which agreement so far could hide a costly error. What would the observation process have let you see? Assurance depends on the claim: algebra establishes a recalculated consequence; a computational check establishes its numerical execution; an appropriate comparison with observations supports the bounded subject use. Reopen when the target, regime, recording law, relevant evidence or consequential error requirement changes.

### MMP.14:5 - Archetypal Grounding

The following cases use constructed observations to demonstrate the calculations.

#### MMP.14:5.1 - A correct overall mean conceals failed conditional predictions

Two message routes, A and B, are used under ordinary load. The target is the chance of timely delivery for each known route. In this small example every message has a complete binary record, the deadline is unchanged, and outcomes are assumed independent with a stable probability within each route and load regime.

In this constructed comparison we use only fitting and diagnostic records to develop the model. In an actual assessment, partition before fitting and withhold the assessment records until both forecasts are fixed.

| Portion | A: timely / total | B: timely / total |
| --- | --- | --- |
| Fitting | 8 / 10 | 2 / 10 |
| Diagnostic | 9 / 10 | 1 / 10 |

The original model $M_0$ ignores route: $Y_i\sim\mathrm{Bernoulli}(p)$. Its maximum-likelihood estimate from the fitting portion is $\hat p=1/2$. Its expected diagnostic total equals the observed total: 10 timely deliveries out of 20. That agreement does not answer the route-specific question.

Choose $D=|K_A/10-K_B/10|$, where $K_A,K_B$ are the timely counts in the diagnostic portion. Observed $D=0.8$. Under the common-probability model, condition on the observed total $K_A+K_B=10$. Then
$$
 P(K_A=k\mid K_A+K_B=10,M_0)
   =\frac{\binom{10}{k}\binom{10}{10-k}}{\binom{20}{10}}.
$$
This reference retains the two sample sizes and removes the unknown common $p$. The exact two-sided tail for $D\ge0.8$ is
$$
 \frac{2(1+100)}{184756}
 =\frac{101}{92378}\approx0.001093.
$$
It exposes a discrepancy in the common-probability account under its independence and stability assumptions. It does not identify a causal route effect. A shared disturbance confounded with route could demand a different repair.

Suppose the subject account permits route-specific response probabilities. Construct $M_1$: $Y_i\mid g_i\sim\mathrm{Bernoulli}(p_{g_i})$. Using the same fitting records gives $\hat p_A=0.8,\hat p_B=0.2$. The changed component is the relation between the known route and the response probability, not the binary recording rule.

Recalculate the original discrepancy under the fitted $M_1$, retaining the same total of 10. Conditional replicate counts have weights
$$
 w_k=\binom{10}{k}^{2}16^k,\qquad
 P(K_A=k\mid K_A+K_B=10,\hat M_1)=w_k/\sum_{j=0}^{10}w_j,
$$
where $16=(0.8/0.2)/(0.2/0.8)$ is the fitted odds ratio. Summing $k=0,1,9,10$ gives $P(D\ge0.8)=0.37348$. The revised point model accommodates the diagnostic contrast. This calculation is conditional on its fitted probabilities; it neither calibrates a test of the estimated family nor independently confirms the repair.

Fix both point forecasts. The separate assessment records have 8 timely deliveries out of 10 on route A and 2 out of 10 on B. The sum of log probabilities of the 20 individual outcomes, using natural logarithms, is
$$
 L_0=20\log(0.5)=-13.86294,\qquad
 L_1=16\log(0.8)+4\log(0.2)=-10.00805.
$$
Thus $M_1$ gains $3.85490$ on these constructed records. This paired difference for the fixed forecasts gives neither a future guarantee nor a parameter-uncertainty interval. We used the diagnostic records to propose the repair and excluded them from the assessment.

Suppose the team had compared both forecasts on these last 20 records to choose the better. The scores would still describe those predictions. Reporting the winner’s score as an independent assessment of that selection procedure would reuse the evidence that picked it. To assess the procedure, set aside a further batch before comparing these two, then score the chosen forecast there (§4.5).

For three future independent A messages under the same regime, the point forecast of at least one late delivery changes from $1-0.5^3=0.875$ to $1-0.8^3=0.488$. If uncertainty about the probabilities matters, propagate it into that forecast (MMP.13).

**Changed condition.** The supplied operating condition now specifies high load. Before any refitting, a supplied high-load batch has 5/10 timely outcomes on each route. The ordinary-load forecasts give
$$
 L_1^{H}=10\log(0.8)+10\log(0.2)=-18.32581,
$$
whereas the common $0.5$ forecast still gives $-13.86294$. Carrying over the repaired forecast loses $4.46287$ on this batch. The earlier assessment concerned ordinary load and does not establish transfer. Keep that use boundary and examine invariance if a high-load forecast is needed. A high-load common-rate fit of $0.5$ is a possible new model; its fit here is not an untouched assessment. Its three-message late-delivery forecast would again be $0.875$, conditional on that rate and independence.

For the narrower question of expected timely deliveries with equal numbers of A and B under ordinary load, both fitted models give one half of the total. If only that expectation is needed and its basis suffices, this case does not require adopting the richer model or obtaining new observations. It does not make the two models' conditional or joint predictions equivalent.

#### MMP.14:5.2 - Repair the law of the exported records

A candidate latency model assigns $X$ uniformly to the integer values 1 through 6. An export contains only values 1, 2 and 3. Comparing these records with unconditional replications of $X$ suggests too few large values.

The documented export rule, supplied independently of that discrepancy, retains exactly the records with $X\le3$. The failed comparison omitted selection. Compose the candidate event law with the actual rule:
$$
 P(R=j\mid\mathrm{retained})
 =\frac{P(X=j)}{P(X\le3)}=\frac13,\quad j=1,2,3.
$$
The predicted mean of exported values is 2, not 3.5. Their probability of exceeding 2 is $1/3$, not $2/3$. Construct comparable replications by applying the same filter, or draw directly from this conditional law. Do not reduce the latent model's tail merely to make the unfiltered comparison agree.

If the documented export cutoff changes to 4, the corresponding mean becomes 2.5 and the probability of an exported value exceeding 2 becomes $1/2$, with no alteration to the candidate uniform latent law. These are recalculated consequences of the changed recording rule, not new empirical confirmation of that law.

Agreement within the retained range does not establish the distribution among unrecorded values. If the target is only the distribution of exported records, that unresolved tail may be irrelevant. If the target needs latent large-latency probabilities, return the missing information or assumption through MMP.12 and C.16.IR; the selection correction has not recovered it.

#### MMP.14:5.3 - A failed numerical prediction need not require a new subject model

A normalized quantity is modeled by $u'(t)=-u(t)$, $u(0)=1$. A record at $t=1$ is $0.370$, with an established absolute recording error at most $0.005$. A forward-Euler computation with step $h=1$ predicts 0.

Before replacing the decay law, compare the numerical result with the model's exact consequence $u(1)=e^{-1}\approx0.367879$. Euler steps $h=1/2$ and $h=1/4$ give $0.25$ and $0.316406$; the sequence of approximations exposes a material computational error. The exact value lies in the observed admissible interval $[0.365,0.375]$. Here the repair belongs to CMP.8, while this observation supplies no reason to change the decay relation.

That interval overlap establishes compatibility for this record under the error bound, not the correctness of the decay model at every time. If a relevant observation instead excludes the accurately computed consequence, the subject relation or observation account becomes live again. Numerically precise evaluation and adequate subject prediction remain separate achievements.

### MMP.14:6 - Bias-Annotation

Familiar diagnostics favor failures that are easy to display. Aggregate scores can hide sparse but consequential regimes; selecting the most striking plot can exaggerate ordinary variation. A preferred causal story can make one repair appear uniquely compelled when several produce the same records.

Preserve the intended use, the role of each data portion and the compatible alternatives. Do not transfer support to unrepresented conditions.

### MMP.14:7 - Conformance Checklist

- The reader can recover the prediction at issue, what difference would matter and how the records could reveal it, what prevents that or what remains to establish.
- Observed and predicted quantities share the relevant inputs, recording meaning, unit and dependence conditions.
- Any replication, conditioning or withholding used supports the stated interpretation.
- Computational error and ordinary model-permitted variation have not been silently treated as subject-model failure.
- A proposed repair names the changed mathematical component and its subject basis; unresolved alternatives remain visible where consequential.
- The conclusion reaches the intended use. Recalculate the consequence of any repair and state where reuse of the data limits assessment.
- The result gives a warranted use, restriction or missing contribution, without imposing new evidence acquisition on a sufficient existing answer.

### MMP.14:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Fit the overall mean and infer adequacy for every conditional forecast | Which conditions define the requested forecast? What could vary enough to affect its use while the overall mean stays fixed? Compare that feature in predicted and observed records under those conditions, allowing for the expected variation (§§4.1–4.3). |
| Call every residual an error in the model | Compare with the model's permitted variation and relevant numerical or recording error. |
| Simulate latent states and compare them with selected records | Pass replications through the recording law that produced the observations. |
| Treat a predictive tail fraction as the probability that the model is wrong | Retain the reference distribution and the probability statement it supports. |
| Tune repeatedly on a “test” set and report an untouched test result | Treat that set as development data; qualify or separately assess the adaptive procedure. |
| Replace an inconvenient observation or inflate noise until a check passes | Examine the observation basis and competing model components; preserve legitimate unusual outcomes. |
| Improve prediction and claim the causal explanation is established | Retain the predictive claim; obtain identification and subject grounds for the causal claim. |
| Require a new experiment after every mismatch | Use C.11.DUA to choose among available repair, narrower use, conditional continuation and worthwhile inquiry. |

### MMP.14:9 - Consequences

The practitioner can replace “the model fits badly” with a calculable failed prediction and an explicit revised assumption. Downstream users can see which consequence changes, which remains sufficient, and which use is unsupported.

Comparable predictions cost work. Adaptive repair consumes assessment information, and extra parameters can weaken estimation. Improving one feature can leave another failure unresolved. State which use the revised prediction supports.

### MMP.14:10 - Architectural Rationale

B.5.TC aligns competing accounts; B.5.RR carries a changed premise into its consequences. Here the practitioner constructs a comparison sensitive to a failure of the prediction in use. A direct comparison of bounds can suffice. For statistical predictions, §4.2 gives ways to condition, replicate or withhold records.

MMP.13 determines inference under a model. This method examines where that model fails a needed prediction and whether a component needs changing. A narrower use can remain sound without refitting. MMP.7 prevents a change in recording from being mistaken for a change in the subject. MMP.11 supplies admissible replacement relations, while the subject method determines what those relations purport to represent.

A discrepancy alone leaves its cause open. Compare the conditional predictions, reproduce the selection rule or bound the numerical error to locate the failure.

### MMP.14:11 - SoTA-Echoing

**Working question.** How can a practitioner find the model component that spoils a needed prediction and repair it without confusing better fit, statistical surprise and external confirmation?

**Selected line.** Combine discrepancy-directed predictive criticism with evaluation appropriate to the intended prediction. Use an exact conditional comparison, fitted simulation, posterior replication or held-out prediction according to the claim.

- Gelman, Vehtari and McElreath, [*Statistical Workflow*](https://sites.stat.columbia.edu/gelman/research/published/Statistical_Workflow_article.pdf), §§1.7–1.8 and 1.10–1.11. The cited text is the author manuscript dated 5 December 2025 for the 2026 article. Its operative contributions here are localizing misfit through predictive comparisons, understanding changes through related models, and separating computational calibration from subject adequacy. Adopt those in :4.3–:4.5. Adapt the wider workflow to a consequential local question; fitting increasingly flexible models until no anomaly remains can absorb legitimate rare patterns.
- [Stan User's Guide 2.39](https://mc-stan.org/docs/2_39/stan-users-guide/posterior-predictive-checks.html), [“Posterior and Prior Predictive Checks”](https://mc-stan.org/docs/stan-users-guide/posterior-predictive-checks.html). **Adopt** the replicated-data construction and the choice of effects to retain or regenerate in §4.2. The posterior tail fraction need not be classically calibrated. Fitting may already force the statistic to agree. Use an exact conditional comparison or a deterministic bound when it answers the question directly.
- Aki Vehtari, [*Cross-validation FAQ*](https://avehtari.github.io/modelselection/CV-FAQ.html), §§3, 5 and 7–11. **Adapt** the separation of prediction task, partition and loss in §§4.2 and 4.5. Repeating selection inside the training portion costs extra fits. It keeps the evidence used for choosing the winner out of its assessment. Alternative partitions can trade bias for variance. Comparing scores alone need not locate the component to repair.

**When would the simpler method suffice?** The pooled fit in §5.1 costs less and suffices for the expected total under the stipulated mixture. It can conceal errors in opposite directions within groups. Compare a feature that separates the predictions, then assess the repair on the intended use. Here this costs an extra fitted probability and leaves uncertainty and transfer to another regime open.

Reopen the choice when the target becomes a new group, a different horizon, a tail or an intervention; when dependence or selection changes; or when the error requirement makes an approximate comparison insufficient.

### MMP.14:12 - Relations

- **B.5.TC / B.5.RR:** align accounts and revise dependent reasoning; this method supplies the model-criticism constructions.
- **MMP.7:** constructs the law of recorded data used for comparable predictions and repairs to selection or measurement assumptions.
- **MMP.11 / MMP.10:** supply admissible model families and constraint formulations when the failed prediction requires a changed relation.
- **MMP.13 / MMP.12 / C.16.IR:** supply inference, regularized recovery and the limits of what records resolve; a repaired fit does not remove those limits.
- **CMP.8 / CMP.9 / MATH.20:** obtain predictions and discrepancy calculations with the relevant numerical error or bound.
- **MMP.15** asks which intervention effect follows from the available laws and causal assumptions. **MMP.16** designs distinguishing observations. Obtain the subject premises and means of observing from a suitable source or collaborator.
- **C.11.DUA and the subject method:** select worthwhile checking and establish the subject meaning of a repair. The receiving practice uses the revised prediction or restriction.

### MMP.14:End

## MMP.15 - Identify an Intervention Effect from Available Data

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.15:1 - Problem frame

**Use this when** the work asks what changing an action, operating condition or working method would do, and available observations or experiments might already determine the answer. A fitted association, even a precise one, does not by itself say what would happen under that change. Start by writing the intervention and the quantity needed, then ask which available probability laws and causal assumptions can determine it.

The practical gain is an expression that can be estimated from the available records, a useful bound, or an explanation of the remaining ambiguity. Identification can spare an unnecessary experiment or prevent an unsupported intervention claim.

This is a method of mathematical modeling within causal reasoning. It constructs the connection from available laws to an intervention target. C.28.MR supplies the meaning and consequences of replacing a mechanism in a given causal model; here the model's relevant mechanisms may remain unknown. Subject methods must justify what the intervention changes, which influences may be shared, and which relations remain applicable. The method applies to physical, biological and computational systems and to the methods used to carry out work.

Preparation requires conditional probability, expectation and the ability to follow a mathematical argument about assumed causal relations. For a graphical derivation, establish which paths remain open under conditioning and intervention. An applicable derivation in a record, an inspectable tool result or a qualified collaborator may supply this step. Whether you derive it yourself or use a supplied result, retain the target, assumptions, required observable quantities and derivation or obstruction. A software result that omits these grounds is insufficient.

Reuse an applicable identification result when it answers the unchanged question. Use MMP.13 for estimation under an already identified expression, and C.28.MR for a consequence inside a fully supplied causal model. Design another experiment only when the existing result is insufficient and further evidence is worth obtaining. For a question about the same observed case under another action, or a joint or nested comparison of its responses, MMP.19 constructs the common-case relation and determines what the available information fixes.

### MMP.15:2 - Problem

Several causal models can produce the same observable distribution and different intervention consequences. Selection adds another limitation: an experiment can identify an effect among its participants without identifying the effect in the receiving population.

The task is to determine whether the requested causal quantity follows from the available laws and stated assumptions. Failure to find an adjustment set is not failure of identification. Fitting, choosing a prior or simulating one compatible mechanism does not prove that all compatible models give the same answer.

### MMP.15:3 - Forces

- **The requested effect versus an unnecessarily complete model.** An average contrast may be determined while individual responses or the full intervention distribution remain unknown.
- **Usable assumptions versus attractive fit.** Temporal ordering, excluded pathways and invariance across populations carry causal meaning that goodness of fit cannot supply.
- **Available information versus convenient information.** Separate experimental, selected and population laws cannot be treated as one complete joint distribution without a derivation.
- **Simple sufficient construction versus broader search.** Adjustment is often enough. Mediated identification or a general identification algorithm can succeed where adjustment does not, at the cost of additional structural reasoning.
- **A conditional answer versus another investigation.** An explicit bound or assumption-dependent result may already suffice. New observations must answer an unresolved consequential question.

### MMP.15:4 - Solution

Define the target, recover the available laws and describe the admitted causal models. Derive a common expression for their intervention consequence, or demonstrate how they disagree. Limit the returned conclusion to what that argument establishes.

#### MMP.15:4.1 - Specify the causal quantity and what counts as the same intervention

For an action level $a$, let $Y(a)$ denote the outcome under the specified intervention setting the action to $a$. For a target population $T$, a common request is

$$
\mu_a=E_T[Y(a)], \qquad \Delta=\mu_1-\mu_0.
$$

Define the action, comparator, outcome, population and time horizon far enough to distinguish the question being asked. A contrast of average outcomes differs from the chance that a particular unit would benefit. Identifying both marginal laws of $Y(1)$ and $Y(0)$ does not ordinarily identify their joint law or the distribution of individual differences.

For a unit receiving the specified version of action $a$, consistency says that its observed outcome agrees with $Y(a)$. Compare what was done, when and with what support against the proposed intervention. Use that comparison to justify the assumption or make the conclusion conditional. Different doses, implementations or accompanying actions may give the same label different meanings. If one unit's outcome depends on other units' actions, represent the relevant joint assignment or policy; the notation $Y(a)$ must not silently discard that dependence.

For static interventions, $P(Y\mid do(A=a))$ denotes the corresponding intervention law. C.28.MR defines the change of mechanism that gives this notation its meaning. Identification below seeks that law or its required function without assuming all the changed model's numerical mechanisms are already known.

#### MMP.15:4.2 - Recover the available laws and the admissible causal models

Use MMP.7 to recover how records arise. With inclusion indicator $S$, selected records supply a law such as $P(A,Y,L\mid S=1)$, not automatically $P(A,Y,L)$. Keep assignment, actual action, measurement and inclusion distinct when those distinctions affect the target. State which variables were jointly observed, which interventions were performed, and which population each source concerns.

For identification, provisionally treat these population laws as known. This asks what unlimited data of those kinds could determine. MMP.13 handles finite-sample estimation.

Describe the admitted causal relations. An acyclic causal graph is a useful representation: directed arrows allow direct causal influence, and a shared unobserved cause can be represented explicitly or by a bidirected edge. The absence of an arrow excludes a possible influence relative to the represented variables. A good observational fit does not justify that exclusion. Time-indexed variables can express feedback across time; a theorem for acyclic graphs must not be applied unchanged to an equilibrium model with unresolved cycles.

When these causal relations or material rival mechanisms still need construction, C.28.CM develops the model family, its subject meanings and the consequences that could distinguish its members. Bring that result back to the identification question. Use an existing family directly when it suffices.

Identification asks whether, whenever two admitted causal models induce the same available laws, they give the same requested quantity. If the assumptions themselves conflict with the available laws, return that conflict rather than declaring a result identified through an empty model class.

#### MMP.15:4.3 - Derive an expression, using the simplest sufficient route

Begin with a relation that replaces an unobserved intervention quantity by available quantities under an explicit assumption. Then combine it with ordinary conditioning, multiplication and averaging. Every final factor must come from an available law or an earlier justified step. Displayed sums concern discrete variables; for continuous or mixed variables, average against their probability laws.

For example, let $L$ be measured before action. For a mean effect in the same population as the data, suppose that within each relevant $L=l$, action assignment does not select a different mean potential outcome:

$$
E[Y(a)\mid L=l]=E[Y(a)\mid A=a,L=l].
$$

This mean exchangeability assumption, consistency and positive probability of each required action in the relevant strata give

$$
\mu_a
=\sum_l E[Y(a)\mid L=l]P(L=l)
=\sum_l E[Y\mid A=a,L=l]P(L=l).
$$

The first equality averages over the target strata. The second uses exchangeability to compare the same potential outcome, then consistency to replace it by an observed outcome. Average both actions with the same target weights. The different distributions $P(L\mid A=a)$ generally answer an association question instead.

A common graphical justification is the back-door criterion: choose pretreatment variables that block every path into $A$ capable of linking it to $Y$ through other causes. In checking a path, conditioning on an intermediate non-collider blocks it; a collider, where two arrowheads meet, blocks it unless that collider or a descendant is conditioned on. Thus adding every available covariate can open a path rather than remove bias. This criterion is sufficient, not the only way to justify adjustment or identify an effect.

When adjustment of $A$'s effect is unavailable, derive other observable intermediate quantities. In a simple front-door construction, a measured mediator $M$ carries every directed path from $A$ to $Y$; $A$ to $M$ has no open back-door path; and conditioning on $A$ blocks all back-door paths from $M$ to $Y$. Under these conditions and the required support,

$$
P(Y=y\mid do(A=a))
=\sum_m P(M=m\mid A=a)
   \sum_{a'} P(Y=y\mid M=m,A=a')P(A=a').
$$

The outer factor identifies the effect of action on the mediator. The inner adjustment identifies the outcome law under intervention on the mediator. The pathway restrictions license combining them for the action's total effect. Merely including a post-action measurement in a regression does not perform this construction. These classical conditions are sufficient; their failure does not establish that this functional or another identifying expression is impossible. [Front-door criteria and their extension](https://arxiv.org/html/2604.15288v1), §§2.1.5–3.

For a more involved graph or several input laws, derive a sequence of intermediate distributions using the rules of do-calculus and probability. Each exchange between observation and intervention needs the corresponding separation condition in the modified graph. A suitable identification implementation can carry out that search: provide the graph, the target and the available input laws, then recover the returned derivation and check its required factors. The historical ID algorithm covers a specified acyclic model class with latent common causes and an observed joint law; generalized search can use several incomplete or experimental laws. Do not replace those inputs by a joint law that the records never supplied. [ID algorithm](https://ftp.cs.ucla.edu/pub/stat_ser/r327.pdf), Figure 3; [generalized search](https://arxiv.org/html/1902.01073v5), §§2–3.

##### MMP.15:4.3.1 - Use a binary instrument for a specified local effect

Use this branch when a binary assignment or encouragement $Z$ changes actual action $A\in\lbrace0,1\rbrace$, and an instrumental-variable argument might identify an effect of $A$. The effect of offering an action and the effect of performing it are different targets. If the receiving question requires the population average effect, determine whether the local quantity below answers it before using the result.

Let $A(z)$ be the action a unit would take under assignment $z$. Start with $Y(z,a)$ for its outcome under assignment $z$ and action $a$. Use the simple argument only under these assumptions:

- **Consistency and stable versions:** observed $A=A(Z)$ and $Y=Y(Z,A)$; the specified interventions have fixed meanings and no interference between units.
- **Assignment independence and support:** $Z$ is independent of the potential actions and outcomes, and both assignment levels have positive probability in the population supplying the law.
- **Exclusion:** $Y(z,a)=Y(a)$; assignment has no effect on the outcome except through the action taken.
- **Monotonicity:** $A(1)\geq A(0)$ for each unit. Assignment 1 never discourages a unit that would act under assignment 0.
- **Relevance and finite means:** $\delta_A=E[A\mid Z=1]-E[A\mid Z=0]>0$, and the required outcome expectations exist.

These premises can be more demanding than random assignment alone. Randomizing an offer can support assignment independence without establishing exclusion or monotonicity. To examine exclusion, keep the action fixed and change only the offer. Trace what information, time or means the offer could change for the performer or others. Could that affect the outcome even with the action fixed (§5.4)? To examine monotonicity, take any unit that would act without the offer. Could the terms or timing of the offer prevent it from acting? An unresolved route of either kind leaves the premise to justify. The offer itself can still be compared under the random assignment. This is the binary local-effect argument of [Angrist, Imbens and Rubin, 1996, §§2–4](https://www.math.mcgill.ca/dstephens/AngristIV1996-JASA-Combined.pdf).

The response pair $(A(0),A(1))$ separates always-takers $(1,1)$, never-takers $(0,0)$, compliers $(0,1)$ and defiers $(1,0)$. These are potential-response groups; observing one assignment and action generally leaves the unit’s group open. Monotonicity excludes defiers.

To derive the result, use exclusion and the binary-action identity $Y(a)=Y(0)+a\lbrace Y(1)-Y(0)\rbrace$. Independence and consistency give

$$
\delta_Y=E[Y\mid Z=1]-E[Y\mid Z=0]
=E[(A(1)-A(0))(Y(1)-Y(0))].
$$

The same argument gives $\delta_A=E[A(1)-A(0)]$. Under monotonicity, that difference is one for compliers and zero for the other admitted groups. Consequently,

$$
\frac{\delta_Y}{\delta_A}
=E[Y(1)-Y(0)\mid A(1)>A(0)].
$$

This Wald ratio identifies the local average treatment effect for compliers under the named instrument and population. It is neither automatically the effect for everyone who took the action nor the population average effect. Changing the encouragement can change the complier group.

If $\delta_A=0$, the ratio is undefined. A small nonzero population first stage can still identify the local quantity under the assumptions, while finite-sample uncertainty and sensitivity to premise violations can be large; MMP.13 must supply suitable inference for the receiving use. If defiers are possible, the numerator and denominator instead mix oppositely signed response-group contributions. A direct $Z$-to-$Y$ route, assignment dependence or interference also requires a different argument. Conditional instrument validity, continuous action and transport to another population need their own derivations; the simple unadjusted ratio does not supply them.

#### MMP.15:4.4 - Carry selection, transport and support through the expression

Identify which population supplies every average. For example, an experiment in $S=1$ may supply action-specific outcome means by pretreatment $L$, while an existing inventory supplies the target distribution $P_T(L)$. If the intervention has the same meaning, experimental assignment is exchangeable given $L$, and the conditional potential-outcome means agree between the experimental and target populations, then

$$
\mu_a=\sum_l E[Y\mid A=a,L=l,S=1]P_T(L=l).
$$

This is a transport assumption followed by trial identification and target averaging. For $\mu_a$ the trial arm receiving $a$ must cover the relevant target population. A difference of two such means requires coverage by both arms. Equal variable names, similar marginal distributions, or randomization within the experiment do not establish the transport assumption. Selection after action or outcome requires its own recording and causal argument; it cannot automatically use this pretreatment bridge. [Generalizing trial results](https://arxiv.org/html/1709.04589v2), §§3–4.

If only the mean difference matters, subtract the two potential outcomes within each stratum before averaging over the target. Provided the stratum differences transfer and are identified where the target puts weight, their target-weighted average gives the target effect. An unknown common shift of both means within a stratum cancels, so this argument can work even when neither mean transfers.

Inspect the support needed by the chosen expression. Positivity means that a required conditional law is defined on the relevant target support; in the discrete adjustment example, $P(A=a\mid L=l)>0$ whenever the target weights that stratum. In general, the target must assign zero weight to every set of covariate values that has zero probability for the relevant trial arm. The same range can hide a point mass present only in the target. A fixed intervention value in a continuous action space may also need a continuity or other structural restriction: the observed law determines conditional responses only almost everywhere. An empty cell in a small sample does not prove a population probability is zero. A known structural exclusion is different: the missing conditional response cannot be learned there from that source.

Failure of support invalidates that expression at the excluded values. Another source, another identifying argument or an explicit structural restriction may still answer the question. Extrapolation through a response model can produce an assumption-dependent answer, but fitting or regularizing that model does not create observations at the missing support.

#### MMP.15:4.5 - Distinguish a proof of ambiguity from an unfinished search

To demonstrate nonidentifiability, construct two causal models that satisfy the stated assumptions and reproduce all the available laws but give different values for the requested quantity. To look for a pair, trace what the intervention could make happen that the observed assignment rule prevents. Try varying the response in those circumstances alone, respecting any restrictions linking it to observed responses. C.28.MR can calculate each model's intervention consequence. Show both the observational agreement and the difference after intervention, as in :5.2.

A complete identification algorithm can also return an obstruction; check its class and query. Ambiguity somewhere in the class leaves open whether the particular laws now known still permit two answers. A time limit or exhausted search without an applicable completeness result leaves the derivation unresolved. Failure to identify a full intervention distribution also does not by itself prove failure to identify a particular mean or contrast. [ID completeness](https://ftp.cs.ucla.edu/pub/stat_ser/r327.pdf); [scope of search completeness](https://arxiv.org/html/1902.01073v5), §3.4.

When a point is not identified, use the assumptions to bound the requested quantity. Optimize it over compatible models, or derive an inequality valid for all of them. One compatible model witnesses an attainable value. A bound on every model needs an argument covering the class. If a bound is claimed sharp, show that compatible models attain or approach its endpoints. A bound that already settles the receiving question needs no complete reconstruction of unknown mechanisms.

For a bounded outcome in $[y_-,y_+]$ and a discrete action $a$, consistency fixes the contribution of the units on which the specified action was taken. Use the units and weights of the target population. If an action applies to a group, check which members its outcome represents (§5.1). For a complete finite population with equal unit weights, sum the observed outcomes of the units receiving $a$ and divide by the size of the whole population. In general, use $s_a=E[Y\,\mathbf{1}_{A=a}]$. Let $q_a=P(A\ne a)$. The missing responses contribute between $q_a y_-$ and $q_a y_+$, so $s_a+q_a y_-\le\mu_a\le s_a+q_a y_+$. With consistency and the range alone we can assign all missing responses to either endpoint without altering the observed records. For a difference, put the missing responses under one action at one end and those under the other at the opposite end. If a shared restriction links the responses, vary them together and check whether those assignments are still possible (MMP.19:4.5).

**What did the two models disagree about?** With two different effects in hand, return the ambiguity and any required bounds if the effect itself was requested. For a further decision, find where the recipient would use the effect. Work out the answer to that same question in each model. For a target level after intervention, compare each model’s predicted level with the target. If the model gives a change from a baseline, use the baseline from that same model. If they give different answers, the same pair establishes ambiguity for this question too. If they agree, try to make their common answer fail. Which parts of the calculation did the observations fix? How far could the other parts move while preserving the observations and the causal assumptions? If even the most favourable value allowed by a bound would fall short, you can rule out reaching the target. To show it can be reached, exhibit a compatible construction or give another existence argument. If only an intermediate value would do, [check whether it is attainable](https://fpf.tools/MMP.19:4.5).

A prior or added restriction may select among compatible answers; state which assumption selects the answer.

#### MMP.15:4.6 - Return the sufficient result and propagate consequential changes

Return the target and the assumptions under which its identifying expression, bound or ambiguity result holds. Make the data factors recoverable for estimation and uncertainty under MMP.13. Numerical evaluation belongs to an appropriate computational method; a completed optimization or simulation is not an identification proof.

For identification, follow the derivation across all models admitted by the premises. For ambiguity, verify that two admitted models agree on the available laws and differ on the target. A finite calculation can establish the latter claim by exhibiting such a pair. Whether the assumptions describe the subject requires evidence about the subject.

When a change admits a direct pathway, changes an intervention's version, alters selection, or changes the target population, propagate it through the affected derivation and calculation. Compare an alternative assumption when that comparison can change the intended use. Do not invent a sensitivity exercise for an already sufficient result under unchanged conditions.

C.11.DUA selects whether remaining uncertainty warrants more evidence, an explicitly conditional answer, a narrower agreed question or no further work. MMP.16 can design an observation if that further work is chosen. A mathematical identification result does not authorize or physically carry out the intervention.

### MMP.15:5 - Archetypal Grounding

These constructed population probabilities make the calculations inspectable. Each case assumes fixed intervention meanings and no interference between its units. Finite records add estimation uncertainty to the assumption dependence shown here.

#### MMP.15:5.1 - Separate a production action from the batches receiving it

A production team asks whether enabling a stabilization mode $A=1$, rather than $A=0$, increases the probability of a conforming item $Y=1$. Incoming batch condition $L$ is recorded before mode selection. The batches are equal in size, both modes leave their sizes unchanged, and all items are in the target. Half the batches, and hence half the items, have $L=0$ and half have $L=1$. Mode 1 is used on 80% of $L=0$ batches and 20% of $L=1$ batches.

| Batch condition | $P(Y=1\mid A=0,L)$ | $P(Y=1\mid A=1,L)$ |
| --- | --- | --- |
| $L=0$ | 0.10 | 0.20 |
| $L=1$ | 0.70 | 0.80 |

The subject account asserts consistency and mean exchangeability given $L$; both modes occur in both strata. Adjustment therefore gives $\mu_0=0.5(0.10)+0.5(0.70)=0.40$, $\mu_1=0.5(0.20)+0.5(0.80)=0.50$, and $\Delta=0.10$.

The selected groups instead give $E[Y\mid A=1]=0.8(0.20)+0.2(0.80)=0.32$ and $E[Y\mid A=0]=0.2(0.10)+0.8(0.70)=0.58$: an association of $-0.26$. Its sign differs because the two modes receive different batch mixtures.

This positive average effect is conditional on the causal account; the table does not prove exchangeability. An already supported account and sufficient estimate need no new experiment.

If batch sizes differ, the fractions of batches alone do not give the two item-level means. Weight each batch by the number of target items it represents. Check whether the table and the causal assumptions still apply to items on that basis. If they do, the within-condition increases are both 0.10. For the same target population of items under both modes, every mixture of the two conditions therefore gives the same increase. The question about improvement can be settled even when the two separate probabilities remain unknown. If the mode also changes which items are produced, specify the population whose improvement is at issue.

#### MMP.15:5.2 - Use a mediator, then withdraw a pathway exclusion

A service's command $A$ can activate a retry mechanism $M$, which affects successful completion $Y$. Unrecorded load can affect both command selection and completion. The initial causal account permits $A\to M\to Y$ and an unobserved common cause of $A,Y$, but no other arrows: in particular, no direct effect of $A$ on $Y$ and no hidden common cause of $A,M$ or $M,Y$.

All three variables are binary. The available joint law has $P(A=1)=0.5$, $P(M=1\mid A=0)=0.25$, $P(M=1\mid A=1)=0.75$, and:

| Mediator and command | $P(Y=1\mid M,A)$ |
| --- | --- |
| $M=0,A=0$ | 0.10 |
| $M=1,A=0$ | 0.70 |
| $M=0,A=1$ | 0.30 |
| $M=1,A=1$ | 0.90 |

There is no observed pretreatment adjustment variable for the shared load. The front-door conditions nevertheless hold. First adjust the mediator's effect over $A$: the inner means are $h(0)=0.5(0.10)+0.5(0.30)=0.20$ and $h(1)=0.5(0.70)+0.5(0.90)=0.80$. Then average over the mediator law induced by each command:

$$
\mu_0=0.75(0.20)+0.25(0.80)=0.35,\qquad
\mu_1=0.25(0.20)+0.75(0.80)=0.65.
$$

Thus $\Delta=0.30$. Directly comparing observed commands instead gives $0.75-0.25=0.50$.

**Changed condition.** Inspection of the service reveals that the command can also change completion through a path bypassing retry. The revised account permits a direct $A\to Y$ arrow. Retaining the previous formula is no longer justified.

The same full observational law now admits at least two answers. To demonstrate this, let unobserved $U$ be a fair binary variable, let observational command selection be $A=U$, and generate $M$ with probability $0.25+0.50A$ using independent random variation. In two alternative models, generate completion with respective probabilities

$$
\text{Model I: }0.10+0.60M+0.20U,\qquad
\text{Model II: }0.10+0.60M+0.20A,
$$

using a further independent random draw. Every probability lies between zero and one. Because $A=U$ observationally, both models give every cell of the supplied joint law.

Under $do(A=a)$, $U$ remains fair. Model I gives $\mu_0=0.35,\mu_1=0.65$; Model II gives $\mu_0=0.25,\mu_1=0.75$. Their effects are 0.30 and 0.50. Both satisfy the revised account, which permits the listed influences without requiring every permitted influence to be nonzero. Model II was excluded by the original no-direct-effect premise.

The two models prove that the revised assumptions and available law do not identify the average effect. These are ambiguity witnesses, not discovered service mechanisms. More precise estimation of the same law cannot distinguish them. A substantive restriction might; further evidence is chosen by its value for the use.

**Still in this example, what can we say about improvement?** An operator asks whether the gain exceeds 40 percentage points. The two models disagree, so the available information leaves that question open. Both predict a gain. Can we at least conclude that the command helps on average?

Start with the half of the population that received command 1. Among them the success probability is $0.25(0.30)+0.75(0.90)=0.75$. Under command 1 that half therefore contributes $0.375$ to the population mean by consistency. The contribution from the other half lies between zero and $0.5$. Likewise, the half that received command 0 had success probability $0.75(0.10)+0.25(0.70)=0.25$. Under command 0 it contributes $0.125$ to the population mean. Thus

$$
0.375\leq\mu_1\leq0.875,\qquad
0.125\leq\mu_0\leq0.625,\qquad
-0.25\leq\Delta\leq0.75.
$$

**Can one model attain the two extremes needed for the lower bound together?** Keep $U$, the command selection and the retry mechanism as above. Keep Model II's completion probabilities whenever $A=U$. For $A\ne U$ set completion to zero if $A=1$ and to one if $A=0$. The observational command rule never gives $A\ne U$. These changes therefore preserve the entire observed law, including retries. Under intervention they give $\mu_1=0.375$ and $\mu_0=0.625$. Interchange zero and one on just those assignments. Now $\mu_1=0.875$ and $\mu_0=0.125$, attaining the upper bound. These constructions use the permission for completion to depend on both command and load in the revised account.

**Return to the question.** The command could lower average success by 25 percentage points even though both initial models predict improvement. We can also rule out a gain above 75 points. To decide what one comparison settles, apply the proposed conclusion to each model. If the answers differ, the observations leave that question open. To establish an answer that holds throughout the class, find what constrains even the models you have yet to construct.

#### MMP.15:5.3 - Transfer an experiment to another mixture of sites

An ecological model asks for the effect of a specified irrigation change $A$ on establishment of a seedling $Y$, averaged across a target collection of sites. Soil stratum $L$ is known from an existing inventory. A selected experiment randomized both irrigation levels within each stratum, recorded every outcome, and used the same irrigation implementations as the target question.

Suppose the subject account supports equality of conditional potential-outcome means between experimental and target sites. Experimental sites are 80% $L=0$ and 20% $L=1$; the target inventory is 25% $L=0$ and 75% $L=1$.

| Soil stratum | Experimental mean under $A=0$ | Experimental mean under $A=1$ | Difference |
| --- | --- | --- | --- |
| $L=0$ | 0.20 | 0.50 | 0.30 |
| $L=1$ | 0.60 | 0.70 | 0.10 |

The experimental average effect is $0.8(0.30)+0.2(0.10)=0.26$. The target means are $\mu_0=0.25(0.20)+0.75(0.60)=0.50$ and $\mu_1=0.25(0.50)+0.75(0.70)=0.65$. The requested effect is 0.15. Randomization identifies the comparisons inside the experiment; the transport assumption and target inventory justify the different outer average.

Now suppose the source is found to contain experimental outcomes only for $L=0$; the supplied $L=1$ values were extrapolations, with no justified response relation supporting them. Retain the target inventory and transport within the covered stratum. With no outcome restriction for $L=1$ beyond binary outcomes, its mean effect $\delta_1$ lies in $[-1,1]$. Therefore

$$
\Delta=0.25(0.30)+0.75\delta_1\in[-0.675,0.825].
$$

The endpoints are attainable by making every uncovered site respectively harmed or helped: $(Y(0),Y(1))=(1,0)$ or $(0,1)$. Those choices do not alter any available experimental outcome. The bound is sharp under these assumptions, and the sign of the target effect is not identified. The effect 0.30 remains available for the covered stratum if that is the agreed receiving question; it must not silently replace the original population target.

#### MMP.15:5.4 - Distinguish an offer effect, a local use effect and an overall effect

A team considers offering help with a work procedure. Let $Z=1$ mean an independently randomized offer, $A=1$ actual use, and $Y=1$ successful completion. Assume fixed versions, no interference, exclusion, monotonicity and complete outcome recording. The following constructed population supplies one possible basis:

| Response group | Population share | $A(0),A(1)$ | Mean $Y(0)$ | Mean $Y(1)$ |
| --- | --- | --- | --- | --- |
| Always-takers | 0.2 | $1,1$ | 0.10 | 0.60 |
| Compliers | 0.4 | $0,1$ | 0.40 | 0.65 |
| Never-takers | 0.4 | $0,0$ | 0.30 | 0.30 |

Randomization is independent of response group and potential outcomes. The action rates are 0.2 without the offer and 0.6 with it. The outcome means are

$$
E[Y\mid Z=0]=0.2(0.60)+0.4(0.40)+0.4(0.30)=0.40,
$$
$$
E[Y\mid Z=1]=0.2(0.60)+0.4(0.65)+0.4(0.30)=0.50.
$$

The offer effect is 0.10. The first stage is 0.40, so the ratio gives $0.10/0.40=0.25$, the complier mean effect. Under the stipulated full table, the population effect is instead $0.2(0.50)+0.4(0.25)+0.4(0)=0.20$.

The observational law does not reveal the full table. Change the never-takers' mean $Y(1)$ from 0.30 to 0.80 while retaining all other quantities. Their action remains zero under both assignments, so this change leaves the full observed law of $Z,A,Y$ unchanged and preserves the assumptions. The overall effect becomes 0.40; the identified complier effect remains 0.25. This pair of models shows why the available law does not identify the overall effect under these premises.

Now change the offer itself: it teaches a technique that can improve success without use of the help. Exclusion no longer holds. Retain the randomized offer-effect question, but withdraw the former interpretation of the ratio as the complier use effect until a revised model supplies a valid argument. Observing the same four means would not restore the missing exclusion premise.

### MMP.15:6 - Bias-Annotation

Predictive success invites reading inputs as controls. Readily measured variables invite unjustified adjustment, while unmeasured common causes disappear for lack of a data column. Construct the causal account from the subject process.

Failure of a familiar criterion can instead encourage unnecessary data collection. If further search is worthwhile, locate the step that failed. Could a measured intermediate outcome or another available study connect the intervention to the outcome under the stated assumptions (§§4.2–4.4)? Check whether a bound settles the question. Say which step remains unjustified if the search is inconclusive (§4.5). Check that calculation has not substituted a convenient population or intervention version for the requested one.

### MMP.15:7 - Conformance Checklist

- The intervention, comparator and receiving quantity are defined, with consistency and interference handled where relevant.
- A local instrumental-variable effect retains its assignment, response group and assumptions; a different requested population effect remains a different target.
- The derivation uses the laws supplied by the recording and selection procedures.
- Every causal substitution has an assumption or applicable graphical argument; every final data factor is available on its required support.
- The witness or complete-method obstruction covers the target and scope claimed, including the given laws for a claim about those laws. An unfinished search is reported separately.
- Justify a returned bound for every compatible case. To show it is sharp, show how to attain it or approach it arbitrarily closely. Claim attainment only in the first case.
- Estimation uncertainty, causal assumption dependence and computational approximation retain their different meanings.
- The result reflects changes that affect its derivation or use. A sufficient existing result does not trigger an obligatory new study.

These conditions recognize a constructed identification result. They do not establish the subject truth of its causal assumptions or authorize an intervention.

### MMP.15:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Consequence | Repair |
| --- | --- | --- |
| Change a predictor value and call the prediction an effect | Conditions on naturally selected cases rather than specifying an intervention | Define the intervention target and derive its relation to the available law |
| Adjust for every recorded variable | Can block part of the requested effect or open a collider path | Justify the selected variables for that target |
| Treat no adjustment set as nonidentifiability | Misses mediated or other identifying constructions | Check the paths through measured intermediates or try an identification procedure with the graph, target and available laws (§4.3). For a claim of ambiguity, seek compatible models that disagree on that target or establish an applicable obstruction (§4.5). |
| Pool experimental, selected and target records as one population | Changes the probability law behind the expression | Retain source conditions and derive the transport or selection correction |
| Fill unsupported cells by regression and claim data-only identification | Hides extrapolation assumptions | State the additional response restriction or return a bound |
| Treat a prior, fitted mechanism or simulation as fresh causal evidence | Conceals disagreement among compatible causal models | Show which assumption selected the answer and what the records distinguish |

### MMP.15:9 - Consequences

Estimation concentrates on the required observable quantities. Nonidentifiability becomes an explicit limitation of assumptions and information, not an unexplained numerical failure.

The causal argument may demand subject knowledge unavailable in the dataset. More elaborate identification does not strengthen an unjustified premise. A conditional answer or bound can be useful without recovering every mechanism.

In methodology, this changes how a proposed improvement to a working method is assessed. Define the method change and relevant outcome, recover how cases and results were recorded, and distinguish its effect from differences in which cases received it. The reasoning applies whoever performs the procedure. Use the result without a new population experiment when it suffices for the intended use.

### MMP.15:10 - Architectural Rationale

Mechanism replacement gives intervention semantics within a model. Identification adds a different construction: showing that the needed intervention consequence is common to the causal models compatible with available laws and assumptions, or exposing where it is not.

The target-first construction avoids demanding a complete causal model when a mean, contrast or bound suffices. Separating derivation from estimation lets one identifying expression support different appropriate inferential methods. Separating source laws prevents mathematical convenience from turning selected records into information about an unobserved population.

### MMP.15:11 - SoTA-Echoing

The governing question is whether the available laws and defensible causal assumptions determine the requested intervention quantity. A serious default is justified covariate adjustment; another is to fit a response model and predict after changing its action input. Adjustment is retained when it supplies a valid, economical derivation. Prediction under a fitted response model is accepted as an intervention answer only when its structural assumptions identify that meaning.

**Historical completeness anchor.** Shpitser and Pearl, *Identification of Joint Interventional Distributions in Recursive Semi-Markovian Causal Models* (AAAI 2006, UCLA report R-327), Figure 3 and the soundness/completeness argument, supply an algorithm that can return an expression or a graphical obstruction in its specified model class. This supports :4.3 and :4.5: failure of adjustment is not the general stopping rule, and a negative algorithmic result requires the matching completeness conditions. Check the model class before using such a result for a cyclic or selected model. [Source](https://ftp.cs.ucla.edu/pub/stat_ser/r327.pdf).

**Several available laws rather than an invented joint law.** Tikka, Hyttinen and Karvanen, *Causal Effect Identification from Multiple Incomplete Data Sources: A General Search-based Approach* (2021; arXiv v5, 27 August 2021), §§2–3.4, develops do-search by retaining known distributions and deriving new ones with justified rules. This is adopted in :4.2–:4.3 when one adjustment formula or one complete observational law does not fit the information actually available. Its broader search costs more than a sufficient specialized derivation; its negative output has only the completeness scope established for the problem being solved. [Read version](https://arxiv.org/html/1902.01073v5).

**What can still be decided under ambiguity?** [Imai, *Partial Identification*, slide 3](https://imai.fas.harvard.edu/teaching/files/bounds.pdf#page=3) separates the observed contribution to each intervention mean from the unknown response of the remaining population. We use that argument in :5.2 and construct the endpoints under the extra restrictions on the retry mechanism. [Duarte et al., *An Automated Approach to Causal Inference in Discrete Settings*](https://arxiv.org/abs/2109.13471) give a way to optimize over compatible processes when shared restrictions make separate bounds too loose. For a threshold question, a pair crossing the threshold or an outer bound that settles it can save that work.

**Current extension of a familiar sufficient criterion.** Wu and Robeva, *Generalization of Pearl's Front-Door Criterion* (arXiv v1, 16 April 2026), §3, gives weaker sufficient graphical conditions for the same front-door functional and worked derivations outside the classical criterion. This reinforces the broader derivation route in :4.3 instead of rejecting an effect merely because a familiar criterion fails. The simple case in :5.2 needs only the classical sufficient conditions. The newer result concerns a particular functional in its stated graphical setting; it neither removes the need for subject justification nor supplies a complete test for every causal target. [Read version](https://arxiv.org/html/2604.15288v1).

**Population scope is part of identification.** Dahabreh and colleagues, *Generalizing causal inferences from individuals in randomized trials to all trial-eligible individuals* (2019; arXiv v2, 29 October 2019), §§2–4, separates within-trial exchangeability from the conditional-mean and participation assumptions required for generalization. That distinction is adapted in :4.4 and :5.3: the target mixture can differ even when the experimental comparisons are valid. Its nested-trial setup is not presumed for arbitrary selected records. [Read version](https://arxiv.org/html/1709.04589v2).

**A local effect under a binary encouragement.** The serious alternative to :4.3.1 is reporting the randomized offer's effect, or seeking a population effect of actual use under additional assumptions. Adopt the narrower response-group derivation when its local target serves the receiving use: it needs no fully specified outcome mechanism, but does require substantive exclusion and monotonicity. The historical [Angrist–Imbens–Rubin argument, 1996, §§2–5](https://www.math.mcgill.ca/dstephens/AngristIV1996-JASA-Combined.pdf) supplies that identification result, not a complete modern inference method for weak instruments. The calculation and two compatible populations in :5.4 expose what the local result leaves undetermined. Reopen when assignment can affect outcomes directly, response types change, or the receiving population or target differs.

Reopen the chosen derivation when the target, available laws, causal exclusions, population bridge or support changes. Consider a different identification method when it answers the same question under more defensible assumptions or with materially less effort.

### MMP.15:12 - Relations

- **C.28** supplies the causal-use question and the distinction between identification, estimation and realizability. **C.28.MR** supplies intervention semantics and calculations within a specified causal model. **C.28.CM** constructs missing causal relations and material alternatives before their identifying implications are assessed.
- **C.16.IR** supplies compatible-case and sufficient-target reasoning; this pattern constructs the causal identification expressions and ambiguity witnesses.
- **MMP.7** supplies the observation law, including selection and missingness. **MMP.11** supplies an explicit model family when its restrictions are needed.
- **MMP.12** handles inverse ambiguity and justified regularization. A restriction used here remains an added causal or response assumption, not new evidence.
- **MMP.13** constructs inference for the identified expression or explicitly assumption-dependent target. **MMP.14** investigates failed model predictions; observational checks alone need not distinguish observationally equivalent causal models.
- **MMP.19** constructs and bounds history-conditioned, joint and nested counterfactual comparisons; an intervention mean can remain sufficient for a choice based on expected outcome.
- **MMP.16** addresses a chosen need for additional observation design. **C.11.DUA** governs whether that work is worthwhile.
- **Computational Thinking**, including **CMP.8 and CMP.9** where their numerical methods apply, obtains numerical values without supplying the missing causal argument. Subject methods justify and realize the intervention and the asserted invariances.

### MMP.15:End

## MMP.19 - Construct and Bound a Mathematical Counterfactual Comparison under a Causal Model

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative unless marked informative

### MMP.19:1 - Problem frame

Use this pattern when the question concerns the same case under another action, a joint comparison of its possible responses, or a specified pathway through which a change would act. A population average may be available while the case-specific or pathway question remains unanswered.

Start with the intended use, the observations about the case or population, and a causal account of the relevant mechanisms. Construct what remains common across the alternatives, carry factual information into that construction and calculate the consequence or range it supports. A useful first result can be two compatible models that give different answers: the supplied information then leaves this distinction unresolved.

The mathematical prerequisites are function evaluation and the probability operations used in the chosen construction. A qualified contributor can supply them. The meaning of the variables, observations and interventions still needs subject knowledge. Small finite cases can be calculated by hand.

For a population question settled by the separate intervention laws, use MMP.15 and C.28.MR directly. A choice maximizing expected realized outcome under each action can also need only those intervention distributions, conditional on the information available before acting. Constructing a joint counterfactual law is useful when the receiving question depends on it.

### MMP.19:2 - Problem

An intervention distribution describes results across the selected population. Information about an observed case can select different underlying conditions. Reusing the population distribution then answers another question.

There is also a difference between knowing each alternative's distribution and knowing how their results correspond for the same unit. Two causal accounts can agree on every available observation and intervention yet disagree about whether this unit would have succeeded under both actions. Independent simulation of the two distributions silently chooses one such correspondence.

A pathway question adds another dependency: a variable may be set to the value it would have had under a different action. Substituting its population mean can erase the case relation that the question needs.

### MMP.19:3 - Forces

| Force | Consequence for construction |
| --- | --- |
| Case information and population variation | Infer the case's conditions under the factual account before changing its mechanisms. |
| Marginal agreement and joint ambiguity | Recover or bound the dependence across alternatives when the target uses it. |
| Mechanistic detail and obtainable information | A supplied model can determine a conditional consequence that the data alone do not identify. |
| Pathway meaning and interactions | State which nested comparison is intended; different decompositions can answer different questions. |
| Useful decisions and unresolved counterfactuals | A sufficient action comparison may finish without recovering the whole joint law. |

### MMP.19:4 - Solution

**Specify the comparison → construct the common case → use its factual information → evaluate the alternative mechanisms → identify or bound the target → return the consequence to use.**

#### MMP.19:4.1 - State what the comparison must answer

Name the unit, relevant time and population. State the action or mechanism alternatives and what would count as their outcomes. C.28 distinguishes the causal-use question; C.28.MR supplies the meaning of mechanism replacement.

Distinguish the targets that the question could need. Common examples are a mean under an intervention, the response under another action given what happened to this case, and a joint property such as succeeding under one action while failing under another. For a pathway question, name which mechanism's input is to be changed and which other route remains as specified.

Recover what the recipient will do with the answer. A future choice based on expected outcome and action cost can depend only on each action's marginal distribution. A probability of benefit, an explanation of an observed result or a nested pathway contrast can depend on more. C.11 and MMP.8 retain the decision criterion; the mathematical construction must address the criterion the recipient will use.

#### MMP.19:4.2 - Construct one common basis for the alternatives

In a structural model, write the relevant variables as functions of their parents and underlying inputs U. Recover the joint law p(u), given input values, or a set of admissible input laws and mechanisms. U can include shared disturbances and persistent characteristics; its meaning depends on the subject account.

For each action a, let Y_a(u) denote the output of the modified model at the same underlying input u. A response-type representation can instead give a joint vector such as (Y_0,Y_1) directly. Its joint distribution states which responses belong to the same modeled unit. Having the two marginal distributions alone does not supply this dependence.

Trace each proposed input back to what produced it. Keep a condition of the same case fixed across the alternatives when the subject account warrants this. If the action can change it, model how it arises under each action. In the routing model (§5.1), the same residual latency U is used for both routes. To check that assumption in practice, separate time already spent before routing from any waiting time that the choice of queue could change. Two runs with independently drawn U describe different modeled cases. Reusing a random seed is a numerical way to implement a specified coupling; the seed does not justify that coupling in the subject. Repeating work later with changed conditions likewise needs an account of which inputs persist and which are newly drawn.

Use a model with well-defined responses for the requested inputs. In the finite acyclic case, evaluation in dependency order suffices. Continuous, cyclic or multiple-solution models require their own existence and solution-selection conditions; a solver's returned trace does not settle an unspecified response relation.

#### MMP.19:4.3 - Infer case conditions from the factual observations

Let e denote the factual record available for this question. An outcome learned later can narrow a retrospective explanation. To assess a choice on the information then available, reconstruct what reached the chooser before acting and condition only on that information. Use the model and recording procedure that produced it, including the actual action regime. MMP.7 constructs the recording law; MMP.13 supplies the needed conditioning.

For a finite supplied input law and record likelihood k(e given u), form

```text
w(u given e) = k(e given u) p(u) / sum_v k(e given v) p(v).
```

The denominator must be positive. An exact deterministic record has a likelihood of one for compatible inputs and zero for incompatible ones. A noisy or selected record needs the likelihood for that recording procedure. For a continuous measurement, condition on the recorded range. At a point of probability zero, justify which conditional law to use there, for instance by continuity.

This operation uses the factual mechanisms. Conditioning after replacing them can select a different set of cases. If the supplied account cannot produce the record, return the conflict; changing an assumed mechanism or observation model is a separate justified repair.

A probability law need not be invented when only possible inputs are supported. Retain the inputs compatible with the record and derive the range of responses they permit. If there is no factual conditioning in the query, use the selected population law or set directly.

#### MMP.19:4.4 - Evaluate the compared responses with that common basis

Replace the selected mechanisms using C.28.MR. At each retained u, evaluate all the responses needed by the question before averaging. For a finite conditional comparison,

```text
P(Y_a=y, Y_b=z given e)
    = sum_u w(u given e) 1[Y_a(u)=y and Y_b(u)=z].
```

Here the indicator is one when both conditions hold. A single response or expected difference uses the corresponding function inside the same sum. The shared u preserves the modeled relation between alternatives. Use integration when the model supports a continuous version of this operation.

For a nested response Y_(a,M_b)(u), first compute the intermediate value M_b(u) under b. In the second model set A to a and M to that computed value for the same u, then evaluate Y. Averaging M_b before this replacement generally changes the target. The construction defines a model consequence even when no available physical procedure can jointly realize every term; C.28:4.5 governs a separate claim about obtaining samples.

To split a total change into two pathway contrasts, insert and subtract the response obtained by changing the action while holding the mediator at its original case value, or change the mediator first if that is the comparison requested. State both contrasts and check their sum against the intended total (§5.4). Interactions can make another choice of reference mechanism give different components. A component's numerical size does not by itself establish the adequacy of the explanation or the feasibility of a proposed physical intervention.

#### MMP.19:4.5 - Determine what the available information fixes

For each compatible model, first check whether the comparison has an answer. Can both alternatives be evaluated where needed? Does the conditioning event have positive probability, or is there a justified way to condition here (§4.3)? Keep any failure with the model it affects. A calculation within one model gives a consequence conditional on that model. Identification asks whether all admissible models agreeing with the available information give the same target. Use MMP.15's distinction between a proof of ambiguity and an unfinished search on the counterfactual construction now specified.

Two compatible models with different target values prove non-identification under their shared assumptions and available laws. More samples from those same laws cannot distinguish them. A narrower quantity can nevertheless be identified.

For a finite response-type construction, assign a nonnegative mass to each admitted type, with total mass one. Constrain the masses by the known marginal, joint and regime laws, retaining dependencies across responses. Add a structural restriction only when the causal account supports it. Bound the target over compatible masses. For conditional probabilities preserve the conditioning mass. If it varies, bound the ratio with numerator and positive denominator from the same model. A model with zero denominator leaves that conditional undefined. MMP.10 helps formulate the constraints and an appropriate computational method can solve them.

To justify tight bounds, rule out values beyond them and show how to attain each endpoint or approach it arbitrarily closely. Two different values from a search establish ambiguity. They need not be the extremes. Uncertainty from estimating an input law with finite data is a separate question for MMP.13.

**Can the answer lie between two attainable values?** For a proposed conditional probability `q`, seek compatible masses with numerator `N` and denominator `D` satisfying `N = qD` and `D > 0`. If the two event probabilities are linear in the masses and every mixture of two feasible allocations is allowed, the ratio changes continuously between their values as the mixing fraction varies. The denominator stays positive. Every intermediate value is then attainable. Check whether mixing preserves the subject assumptions. If only particular mechanisms are allowed, a mixture may introduce another. One compatible construction establishes possibility. To exclude the value, rule it out in every permitted family (§§5.2–3). Use [the decision that needs the distinction](https://fpf.tools/MMP.15:4.5) to decide how far to go.

#### MMP.19:4.6 - Use a sufficient consequence and reopen the affected assumption

Return the target's meaning, the supported value or range, and the assumptions that determine its use. The calculation can already carry these facts; a separate record is needed only by a receiving use.

First establish that a compatible model exists for which the target is defined. Use a common answer where it suffices. Different answers can also support the same action or explanation. Where the target has no value in a compatible model, a conclusion based on the calculated values covers only the models that supplied them. To recommend an action throughout, give grounds for that case too or narrow the recommendation. If the distinction matters, identify what would change it: a defensible restriction on mechanisms, informative existing records, a feasible different observation, or a different question. MMP.16 and C.11.DUA compare the value and burden of obtaining that contribution. Unavailable evidence can leave a bounded answer and a choice under uncertainty.

A revised recording rule changes the factual conditioning. A revised intervention changes the response functions. A changed criterion can make joint dependence irrelevant. Recalculate the affected contribution while retaining the rest.

An investigator can build a counterfactual comparison by conditioning on the observed case and evaluating the changed mechanisms. Use the case record and the applicable causal account to establish what is observed and what may change under intervention. A recorded route and a given equation may already determine the conditional result. Calculate it or use a qualified calculation. Obtain further subject evidence when the interpretation needed for the case remains open.

### MMP.19:5 - Archetypal Grounding

These are constructed cases with supplied mechanisms or exact probability laws. They demonstrate the mathematical operations and limits.

#### MMP.19:5.1 - Change the route for an already observed processing case

A routing model gives latency in ticks as Y=2A+U. Route A=1 adds two ticks; residual latency U is 0 or 1 with equal probability. The recorded case used A=1 and had Y=3.

Under the factual equation only U=1 is compatible. Keeping that input and replacing the route by A=0 gives Y_0=1. Drawing a fresh U from the population instead gives mean latency 1/2. That is a new-case mean, not the requested alternative for the observed case.

If the record is noisy, use its likelihood rather than selecting U with certainty. If an exact Y=4 is reported under the unchanged model, neither admitted U is compatible; return the conflict instead of calculating a posterior with zero denominator. Whether the same residual condition would persist under a real route change is a subject premise of this model.

#### MMP.19:5.2 - Expose a coupling that experiments do not determine

Let a randomized binary action A be independent of the response type U=(Y_0,Y_1). Consider two possible type distributions:

| Type (Y_0,Y_1) | Model S | Model T |
| --- | ---: | ---: |
| (0,0) | 3/8 | 1/8 |
| (0,1) | 1/8 | 3/8 |
| (1,0) | 1/8 | 3/8 |
| (1,1) | 3/8 | 1/8 |

Each action succeeds with probability 1/2 in both models. With a fair random assignment, all four observed (A,Y) combinations have probability 1/4 in each model.

For a case observed with A=1,Y=1, only types (0,1) and (1,1) remain. In S, the probability that it would also succeed under A=0 is (3/8)/(1/2)=3/4. In T it is (1/8)/(1/2)=1/4. Both models fit the supplied observational and intervention laws, so these laws do not identify the answer. If the only possibilities are S and T, the answer cannot be 1/2. If we also admit every mixture of the two type distributions, equal mixing gives 1/2 and all values from 1/4 to 3/4 become possible (§4.5).

For a future choice scored only by expected success, the actions tie at 1/2 under both models. If A=1 adds a positive cost and no other consequence, A=0 is sufficient for that criterion. Resolving the counterfactual ambiguity would not improve this choice.

#### MMP.19:5.3 - Bound benefit without inventing a joint law

Suppose binary success probabilities under actions 1 and 0 are p1=7/10 and p0=2/5. Let b=P(Y_0=0,Y_1=1), the probability of succeeding only under action 1. The four type masses must be

```text
P(0,1)=b                 P(1,1)=p1-b
P(1,0)=p0-p1+b           P(0,0)=1-p0-b.
```

Nonnegativity gives max(0,p1-p0) <= b <= min(p1,1-p0), hence 3/10 <= b <= 3/5. At b=3/10 the masses in order (00,01,10,11) are (3/10,3/10,0,2/5); at b=3/5 they are (0,3/5,3/10,1/10). Both attain the supplied marginals. Substituting any intermediate b also gives nonnegative masses summing to one with those marginals. This whole interval is attainable in the unrestricted class (§4.5).

Now suppose assignment A is independent of the response pair (Y_0,Y_1), P(A=1)>0, and a case is observed with A=1,Y=1. The probability that this case would fail under action 0 is P(Y_0=0 given A=1,Y=1)=b/p1, hence between 3/7 and 6/7. Conditioning retains the types with Y_1=1; the independent assignment probability cancels from numerator and denominator. The same endpoint distributions attain these conditional bounds, since their denominator is the fixed positive p1=7/10.

The mean effect is p1-p0=3/10 in every compatible model. An expected-success criterion with an action-1 cost of 1/10 therefore has net gain 1/5 without identifying b. A criterion that requires b to exceed 2/5 remains unsettled by these bounds.

If subject knowledge warrants that action 1 never changes a success into failure, P(1,0)=0 fixes b=3/10. That is an additional monotonicity assumption; it was not learned from the two marginal probabilities.

#### MMP.19:5.4 - State which mediated contrast is being calculated

Take the supplied mechanisms M=A+U and Y=3A+2M+AM, with U=0 or 1. Compare actions 0 and 1 for the same u. The total change is 6+u.

First retain the mediator at M_0=u while changing A: Y_(1,M_0)-Y_(0,M_0)=3+u. Then change the mediator to M_1=1+u while retaining A=1: Y_(1,M_1)-Y_(1,M_0)=3. The components sum to 6+u.

Reversing that decomposition gives mediator change 2 at A=0, followed by direct change 4+u at M_1. These components also sum to 6+u. The interaction AM makes the two decompositions different. A request for “the part caused through M” must select its intended contrast. Knowing the total effect alone supplies neither decomposition; observing data that identify it is a further question.

### MMP.19:6 - Bias-Annotation

The examples use finite inputs and simple structural functions. Their transparency helps inspect a comparison but does not show that such a causal account is obtainable for every subject. Subject ambiguity can remain after a numerical method computes a definite answer.

The same-unit relation is part of the model. Its appropriateness in a physical, organizational or human setting depends on what is held common and what each action changes. A purely numerical pairing can be useful for variance reduction while lacking the interpretation required by the causal question.

### MMP.19:7 - Conformance Checklist

- The target states the unit, alternatives, relevant factual information and receiving use.
- Common conditions and changed mechanisms have a subject interpretation.
- Factual conditioning uses the factual mechanism and recording law.
- Joint or nested responses use the specified common-case dependence.
- A model-conditional calculation is distinguished from identification across admissible models.
- The claim covers the models in which the comparison is defined. Any extension to the remaining cases has its own grounds. Bounds, attainable values and estimation uncertainty are distinguished where they affect use.
- A sufficient action can finish without recovering an irrelevant joint law.

### MMP.19:8 - Common Anti-Patterns and How to Avoid Them

| Recognizable failure | Repair |
| --- | --- |
| Use the population law for a comparison that depends on what was known about the case. | For an explanation now, use the relevant case evidence. To assess a choice as it stood, use only what reached the chooser in time. Condition under the factual account before changing the mechanisms (§4.3). |
| Independently simulate two marginals and interpret the pairs as the same units. | If the question depends on pairing, use the same underlying input for both actions in the model. Account for any evidence about the case (§§4.2–4.4). Given only the marginals, vary the pairing within those laws and any further restrictions to bound the requested comparison (§4.5). |
| Replace a nested intermediate value by its population mean. | Compute the intermediate response for each common input before evaluating the outer mechanism. |
| Report a uniquely identified answer because one chosen model yields a number. | Examine the target across the admissible models, or report the result as conditional on that model. |
| Demand a benefit probability for a choice determined by expected outcomes. | Recover the criterion and use the sufficient marginal comparison. |

### MMP.19:9 - Consequences

The recipient obtains a comparison whose case relation and assumptions can be inspected, changed and used. A proved range exposes what remains unresolved without replacing the result by a generic request for more data.

Constructing a common causal account and solving its constraints has a cost. Its value depends on whether the joint, conditional or pathway distinction changes the explanation or decision. An intervention mean or conditional outcome prediction can remain the sufficient result.

### MMP.19:10 - Architectural Rationale

The hard step is often the relation between calculations, rather than each calculation separately. Ordinary conditioning recovers case information; mechanism replacement constructs an alternative; the common input or response-type law connects them. Maintaining that relation permits a joint question and exposes assumptions invisible in separate marginal fits.

The same construction supports historical explanation, probabilities of benefit and nested pathways. Their targets remain distinct. In particular, a decision based on realized outcomes can use less structure than a question about how those outcomes would differ for the same unit.

### MMP.19:11 - SoTA-Echoing

[Correa and Bareinboim (2025)](https://proceedings.mlr.press/v267/correa25a.html), Definitions 1.1–1.3 and §2.1.1, supply the shared-input and nested-response semantics used in :4.2–:4.4. The finite examples here use those definitions; the richer graphical calculus has further conditions and operations.

[Mueller and Pearl (2023)](https://ftp.cs.ucla.edu/pub/stat_ser/r513.pdf) separate average effects from probabilities of benefit or harm. [Dawid and Senn (2025, v2)](https://arxiv.org/pdf/2301.11976), §§2–4, supply a serious alternative: intervention distributions suffice for maximizing expected realized outcomes under the stated information and constraints. Adopt the target distinction in :4.1/:4.6. In :5.2 the same two models require a joint account for the historical question but no such recovery for the stated future choice. The changed question justifies the more elaborate construction.

[Raghavan and Bareinboim (2026, preprint)](https://arxiv.org/html/2602.23541v1), §§2 and 4–5, distinguish identification, partial identification and physically realizable counterfactual sampling. Adapt those distinctions in :4.4–:4.5. Their available-action, finite recursive and positivity assumptions limit the algorithmic results. If physical samples from the counterfactual distribution are needed, establish whether the available interventions and observations can produce them.

[Duarte et al., note 2](https://doi.org/10.1080/01621459.2023.2216909) caution that the possible values in a discrete causal problem can form a disconnected set. In §4.5 we ask when mixtures fill the interval and how to test a proposed value directly. The two choices of model family in §5.2 yield different answers even with the same observational and experimental evidence.

Reopen the selected construction when a supported additional mechanism or information source changes the compatible comparisons, or when another method obtains the required answer with less unsupported structure or burden. The worked finite constructions establish their stated mathematical consequences; practical validity still depends on the subject account.

### MMP.19:12 - Relations

- **C.28** governs causal-use questions and support; **C.28.MR** constructs mechanism replacements and their consequences.
- **MMP.7 and MMP.13** supply the recording and inferential operations used to recover factual case information. **MMP.15** identifies intervention effects from available laws and supplies the identification/ambiguity distinction reused here.
- **MMP.10** formulates compatible response-type constraints. **MMP.16** constructs a worthwhile distinguishing observation; **MMP.14** repairs an account contradicted by appropriate records.
- **MMP.8**, **MMP.8.SD**, **C.11** and **C.11.DUA** connect the consequence to choice, continuation and proportionate further inquiry. **EXD.1** recovers what connection an explanation must supply.

### MMP.19:End

## MMP.16 - Design Observations to Separate Mathematical Model Alternatives

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.16:1 - Problem frame

Use this pattern when several mathematical accounts remain possible and the next useful answer depends on a difference between them. You can choose which cases to observe, under which conditions, or how to record them. The difficulty is to find an attainable observation that exposes the relevant difference.

The desired result may be a better decision, a supported prediction, a distinction between proposed mechanisms, or a new research direction. For example, two response laws agree at all previously tried inputs but imply different behavior in the intended use. Repeating those inputs more accurately may leave the disagreement untouched.

Work out what to observe, what records the alternatives could produce and how the records would affect the answer. You may find that no available observation resolves the distinction. Use an existing record if it settles the question. For a new observation, design the readout (PHY.9) and test (PHY.10) as needed. If only the design is requested, say what access it would take and how the team could interpret the record. If the observation itself is due, secure the necessary access and permission before carrying it out (§4). Interpret the record using the procedure actually followed (§4.6). If someone else must decide from a short message, [which tests would give them enough to act](#mmp16451---which-tests-and-what-report-will-let-someone-else-decide)?

Start with the receiving question, the alternative models and how each alternative constrains the record the observer can obtain. Disjoint sets of permitted readings can distinguish alternatives without assigning probabilities to them. Use the observation law from MMP.7 when the design depends on the probabilities of possible records. Probabilistic design also needs conditional probability and the inferential meaning chosen in MMP.13. An analyst can supply that mathematics while another participant supplies the observing conditions and interprets the result.

Use the present answer directly when the remaining alternatives make no consequential difference. A new observation is only one possible response to uncertainty. C.11.DUA supplies the comparison with using what is already known, changing the claim or taking another feasible step. Use the existing design when it suffices for a prescribed measurement.

### MMP.16:2 - Problem

A model can predict a large difference that the actual record cannot show. An instrument may saturate, a log may aggregate away timing, or an unknown offset may account for the apparent difference. Conversely, overlapping distributions can still support a useful distinction; requiring one observation to identify the model without error can reject worthwhile designs.

An observation can also be highly informative about something irrelevant to the requested result. Choosing a design by parameter uncertainty, fit or model label can therefore direct effort away from the question that made the modeling useful.

The problem is to construct a feasible observation whose possible records support a consequential comparison, with the uncertainty and cost that this use can tolerate.

### MMP.16:3 - Forces

| Force | Tension |
| --- | --- |
| Visible contrast and recorded contrast | Models can disagree about an unobserved quantity while predicting the same available record. |
| Model identity and receiving result | Different models may support the same answer; a single model family may contain the important disagreement. |
| Discrimination and uncertainty | One certain separating observation is attractive, but useful statistical distinctions often retain error. |
| Informative design and model adequacy | A design can be excellent within an inadequate model family. |
| Learning and available work | A better distinction can cost more time, access or computation than its contribution warrants. |
| Immediate gain and continued inquiry | One observation may prepare a later useful test without answering the final question itself. |

### MMP.16:4 - Solution

Derive which records a feasible observation design could produce and whether they distinguish the possibilities that matter to the recipient. For a design commission, return the design and its warranted resolving power or limitation. For a decision about discretionary acquisition, compare its attainable benefit with the work involved. If the order includes making the observation, check access and permission, then check whether the case, equipment and time the design calls for are available. Make the observation when those checks allow it. Report what prevents it otherwise. A result already known can answer an inquiry within its scope.

#### MMP.16:4.1 - Locate the consequential disagreement

Write the answer that would differ. It may be a threshold response, a predicted event, an intervention consequence or which conjecture to develop next. For a numerical target, write it as q(h,theta), where h selects a model and theta contains its remaining unknowns. Different theta within one model can matter as much as different model labels.

Recover what the present observations and assumptions leave possible. MMP.11 constructs the family of models; MMP.12 exposes a recovery ambiguity; MMP.13 supplies probabilistic conclusions when used. Group alternatives by the answers they allow. Within a group retain each alternative’s predictions for the tests under consideration (§§4.2–4.3).

Ask which remaining disagreements change the intended answer or a worthwhile later inquiry. If all retained alternatives support the answer the recipient needs, give it with the grounds for their coverage. If the commission also calls for an observation design, use the agreed purpose to specify what to observe and how to interpret it. A separately commissioned observation still needs to be carried out by the observing practice.

#### MMP.16:4.2 - Construct the law of the obtainable records

Let d denote a feasible design: the selected inputs or cases, preparation, observing times and recording procedure. For each alternative derive either:

- a set R(h,theta,d) of possible records under its bounded uncertainties; or
- a probability law P(Y | h,theta,d) for the records Y.

The record includes what the procedure would actually retain. Compose the modeled response with the selection, measurement, censoring, rounding or aggregation operation. If an intervention changes the subject, derive its response under that intervention; an observational association alone supplies no such law.

When readings share an unknown, use the same value for it throughout the joint record. Permitting unrelated values can create a false overlap between record sets. Try solving one reading equation for the shared quantity and substituting in the others. For a common additive offset, take differences. Retain the uncertainty of the readings used. Repetition can reduce independent noise while leaving a common ambiguity intact ([§5.1](https://fpf.tools/MMP.16:5.1)).

A probabilistic comparison integrates unknowns only under a supplied probability law. Otherwise retain them as conditional possibilities or compare performance across their admitted range. Choosing a convenient nuisance value separately for each model can make a design look more discriminating than it is.

For an adaptive design, later observation choices depend on the records already available. Follow each admitted history through the next choice it permits. This builds the possible records of the whole design for a guarantee or discrimination question. For a claim about probabilities, derive the features of their joint distribution needed for that conclusion, including the effect of the stopping or sampling rule.

#### MMP.16:4.3 - Find what a design can distinguish

For a unique required answer, group the remaining pairs `(h,theta)` by that answer. Take the union of R(h,theta,d) within each group. If those unions are pairwise disjoint, each possible record determines its answer. A record in two groups leaves the answer open. To use an actual record, derive the answer from it or find an admissible model and parameter choice that could give that record. Once separation is established, its answer will do. For a complete finite list and a test you can carry out, try each candidate until one fits. Check that you can do this in time. If none fits after an exhaustive search, revisit the model and the observations. Running out of time leaves the search open. If several actions are allowed, ask instead which actions work for **all** pairs admitting the record (MMP.8). A common action can make identification unnecessary.

Equal sets alone do not establish equal statistical information: probability laws can weight the same possible records differently. In a probabilistic model, compare the full record laws or a statistic whose retained information suffices for the requested result. Differences between means are one possible contrast.

An impossibility conclusion needs its scope. Two alternatives that give the same record law under every currently feasible design, yet different required answers, demonstrate a distinction unavailable through those designs. For repeated or adaptive observations establish agreement of the joint laws, including the stopping rule. Equal single-reading laws can hide different dependencies. Changing the observation type or access may make the distinction obtainable. Changing the target may remove the need for it. Failure of a numerical search to find a good design establishes only that search result.

**Could a narrower target still be obtained?** For each feasible record compare the values of the requested quantity across all compatible parameter assignments. A unique value on each record suffices even when the assignments themselves remain unresolved. For a total, check whether the changes still possible in its terms always cancel.

#### MMP.16:4.4 - Construct the design criterion from the receiving use

For a required distinction with controlled statistical error, construct a rule T(Y) that returns the answer or an unresolved result. **Which thresholds meet the error limits for two specified hypotheses?** Let their record densities be p0(y;d) and p1(y;d) relative to the same measure. For a chosen positive threshold c, a likelihood ratio test selects H1 on the region A={y: p1(y;d)>c\*p0(y;d)} and H0 otherwise. For this rule calculate P0(A), the chance of selecting H1 under H0, and P1(A-complement), the opposite error. Keep the thresholds that meet both error limits for a design. Increasing c shrinks or preserves A, so the first error can only fall or stay fixed and the second can only rise or stay fixed. Find where both conditions hold and compare the feasible designs ([§5.2](https://fpf.tools/MMP.16:5.2)). For a composite hypothesis, the claimed protection across its parameter range requires controlling the error across that range. A check at one fitted value gives a local result.

If a [randomised test](https://fpf.tools/MMP.8:4.4) is permitted, an observation exactly at the threshold can select H1 with probability `r`. Add `r` times the probability of equality under H0 to the first error and subtract `r` times the probability of equality under H1 from the second. Look for one `r` from 0 to 1 meeting both limits (§5.2). If the rule can abstain, price an unresolved answer or require a minimum frequency of answers and specify how to measure their error. Otherwise a rule can avoid every wrong decision by making none.

When probability, actions and losses are appropriate, let pi be the current joint law of the unknowns, a an available action, and L(a,h,theta) its loss. Suppose the set of actions is finite, prior commitments are fixed and the observation changes only what the chooser knows. Let Y be the record the chooser can distinguish in time. If the separate choices after each record can all be carried out under one rule, compare the expected losses before and after observing Y.

~~~
R0 = min_a E_pi[L(a,h,theta)]

R(d) = E_Y[min_a E[L(a,h,theta) | Y,d]]

value of sample information = R0 - R(d).
~~~

For each Y the inner minimum uses what the chooser then knows. Average those losses over the records the design could produce. If the chooser receives only a summary, condition on that summary. If a booking or an obligation links the responses, [compare complete rules](https://fpf.tools/C.11:4.2.2) and any [commitments still open](https://fpf.tools/C.11.DUA:4.2.3). Separate minima can promise a loss no single arrangement can attain ([calibration before or after booking](https://fpf.tools/C.11.DUA:5.2)). When ignoring the record and acting as before remains feasible, R(d) cannot exceed R0. Subtracting the full cost of obtaining and using the information can still make the design unattractive (§5.2).

If the experiment itself changes the state, available actions or their consequences, include those effects in the decision model. The simple information-only comparison above is then insufficient. MMP.8.SD constructs the continuing state, information and consequence model.

An information criterion is another branch. For a selected unknown Q, expected information gain is the mutual information I(Q;Y | d) under the supplied joint law. Choosing Q as the model label, all parameters or a wanted prediction defines different design problems. Use this criterion when resolving that uncertainty serves the stated inquiry. It does not measure every practical consequence of the observation.

The comparison need not be a probability calculation. A guaranteed separation, an ordinal improvement, or a change in attainable answers can suffice. Use the existing FPF choice and portfolio methods when several gains and burdens remain incomparable. Use the modeled consequences as inputs to that comparison.

#### MMP.16:4.5 - Construct and compare attainable designs

**Solve for the design that would expose a difference.** Leave an input, preparation, observation time or recording choice in `d` free. For two alternatives requiring different answers, equate their complete records (§4.2). Allow each alternative its admissible unknowns, respecting the dependencies within it. Which settings admit a solution? Exclude those settings for guaranteed separation. The same setting must escape every such conflict. Include the possibility of no record when acquisition could fail. Vary how you record the response if distinct responses have already become indistinguishable in storage.

For two attainable closed intervals of readings, with endpoints `L₁(d), U₁(d)` and `L₂(d), U₂(d)`, solve `U₁(d) < L₂(d)` or `U₂(d) < L₁(d)` within the feasible range. Equality admits a shared endpoint. Apply saturation and rounding before this comparison. Disjoint outer bounds suffice. Where the bounds overlap, establish that a common record is attainable before excluding the setting. With a second reading, require the same unknowns to explain both where the preparation preserves them. A change of input can defeat the compensation found in MMP.11:4.5.

**To secure one acceptable action**, look for a choice that remains feasible and succeeds for every case compatible with the record (§4.3). For finitely many actions, try the following construction on the complete list. For each action derive the records possible when that action would be unavailable or would fail, taking account of what the design itself consumes or changes. Exclude settings where one record belongs to all those sets. At that record every choice could fail. Otherwise each possible record leaves an action that works throughout its compatible cases. Check that the decision maker can implement those choices together. For a statistical objective compare the record laws under §4.4 even when exact separation is impossible.

For a small set of designs, calculate the selected criterion directly. For a large set, use the applicable search or numerical method from Computational Thinking. Count the cost of evaluating a design as part of the work. If approximate criteria cannot reliably order close candidates, return that uncertainty, retain several designs, or refine the calculation where a changed ranking matters.

**Could the information repay its cost?** In the expected-loss comparison of §4.4, first allow the action to depend on every fact that determines its loss, with the same actions available and no charge for the information. Minimise the loss separately in each possible situation and then take the expectation. This is a lower bound on the loss attainable with any observation alone. Even a rule using its record must choose an action from that same set in each situation. Subtract this bound from `R0` to obtain the [expected value of perfect information](https://doi.org/10.1080/01621459.2018.1562932) (Jackson and colleagues, p. 1438), an upper bound on the benefit. If obtaining and using the information costs more and the inquiry is optional, acting now wins on that criterion. For a [required check](https://fpf.tools/C.11.DUA:4.2), compare permitted ways of establishing the result. If the procedure itself is required, include it in every plan to which that requirement applies. For other benefits or a trial that changes the available actions use the broader comparison in C.11.DUA and §4.4.

For a sequence of observations, decide whether the immediate comparison represents the intended horizon. An apparently uninformative first step may enable a later separating observation. Even with two [readings of the same accuracy](https://fpf.tools/C.11.DUA:5.2), their joint law can determine whether to buy both or neither. Use [MMP.8.SD §4.5](#mmp8sd45---match-the-continuation-to-the-uncertainty-and-objective) to preserve which continuations remain possible. A sufficient one-step design can settle the question.

##### MMP.16:4.5.1 - Which tests and what report will let someone else decide?

An observer chooses tests, sees the readings and sends one reliable message. A recipient acts once, knowing only that message and some local information. The observer may have to report before the recipient knows what to ask for. When can the observer stop testing? What must the recipient be able to do on each message?

We want a guarantee with finitely many possibilities and a bounded number of tests. Suppose the observer retains the private information available at the start, every earlier choice and everything learnt along the way. Include in each reading all the clues the observer can use at the next choice, even a failure to get a reply in time. Two histories the observer could tell apart will then stay distinguishable. Assume the observer can combine the choices for these histories in one plan. If both roles depend on a shared setting or the permitted rules restrict which choices go together, compare the available pairs of rules as in the case of forgetting below.

From each possible start follow each feasible test through all its possible outcomes. Include what it costs and what it leaves for action. At each choice group the histories by what the observer knows then. Within each group keep the actual circumstances, remaining means and possible local information together for each history.

**Work back with the recipient’s rules.** A rule says what to do for each combination of message and local information that can reach the recipient. Use the same list of possible rules throughout. Picture each as a table with one row per message and one column per local observation. Include all the combinations, even those possible only after a different test. A blank forbids the combination. [Agree what each row will mean](https://fpf.tools/C.39:4.3.4.13). A private reading can guide the choice of row. What would tell the recipient to switch tables?

1. **Could we stop here?** Keep a table if the observer can send one message in time that works for the entire group. For each history and each local observation possible there, the action in that row and column must still be available and succeed. The same row may prescribe different actions in different columns. With no tests left these are all the tables that work.
2. **What would another test buy?** Take a test the observer can perform throughout the group. For each reading the test could yield, collect all the resulting histories consistent with it. Find the tables that work there with one fewer test available. Keep the **intersection** across readings. Remembering the reading lets the observer follow a different plan in each branch. The recipient must still be able to use one table ([§5.1](https://fpf.tools/MMP.16:5.1)).
3. **Which test should we choose?** Take the **union** of these sets over the available tests and include the tables that let us stop now. For each table retained, keep a test that works or a message to send now. At the start pick a surviving table and follow the choices that kept it. If the observer starts with private information, use a table common to all possible initial groups.

Why is that enough? Whenever the observer takes a test, the chosen table still works after every possible reading with a smaller allowance. Eventually the observer can send a row that settles the choice. Conversely, any successful plan supplies a single table from the recipient’s actions. In each group it either stops or chooses a test after which that table still works on every reading. Starting at the ends of that plan and working back, we must therefore retain the table all the way to the start. If no other condition changes, the first allowance that works, starting at zero, gives the minimum number of tests needed in the worst case.

One workable table and plan suffice for feasibility. Ruling out a guarantee requires covering all the options. If the recipient can also see when testing stopped, include that in the local information. If tests compete for an earlier reservation, choose that reservation before allowing the continuations to differ.

**What if the observer forgets?** Even a complete test log can omit what the observer knew before the first test. When histories become indistinguishable again, continuations chosen separately may prescribe different tests or messages at the same choice. In that case choose the observer’s rule together with the recipient’s. For each situation the observer can recognise, assign one next test or a decision to send a particular message. Use it on every visit. Require the assigned move to be feasible on every history that reaches it. Check that every course finishes within the allowance and succeeds with the same table ([C.32.LCA §4.4](https://fpf.tools/C.32.LCA:4.4)).

#### MMP.16:4.6 - Use the result and reopen the implicated assumption

Return enough for the observation to be performed and interpreted: the selected conditions, records to retain, comparison rule, and the consequence of an unresolved or conflicting result. A design calculation remains a prediction about possible records; it is not an observation already obtained.

After observing, use the inference and comparison that match the actual procedure. If access, stopping or recording changed, revise the affected law before interpreting the result. Apply the new recording rule to each possible observation. Could the same record now stand for outcomes requiring different answers ([§5.1](https://fpf.tools/MMP.16:5.1))?

**Which answer does each record support?** Trace it through every model and parameter assignment still compatible with it. Evaluate each at the conditions the question concerns. The ordering of responses at the observation point can reverse there. If no possibility remains, reopen the assumptions. For a definite answer, check that all the remaining possibilities support it and that the recipient’s rule actually returns it. If the answers differ, check for an action that works across the remaining cases (§4.3) or apply the agreed statistical rule with its error limits (§4.4). If the requested result is still open, consider another observation or a narrower claim.

Model discrimination compares the alternatives supplied. If every alternative fails to explain an important record, MMP.14 returns to the relevant subject or observation assumption. Selecting the least poor alternative can support a limited approximation, but its winning score alone does not establish adequacy.

Where the intended use covers different conditions from the selected observations, carry that difference into the receiving prediction. Recent work on active learning under model misspecification shows why concentrating observations for parameter information can worsen prediction elsewhere. Compare alternative observation regions or model families when this vulnerability can change the design or receiving prediction.

### MMP.16:5 - Archetypal Grounding

The cases use stipulated models and costs so that the design can be reconstructed.

#### MMP.16:5.1 - The largest response difference disappears in the readout

A team has two candidate response laws for a calibrated device assumed valid over the input range 0 to 2:

- H1: y=x;
- H2: y=x^2.

Both agree at the previously inspected inputs 0 and 1. The team needs to know whether the modeled response at x=2 is below or above 3. The laws answer differently: 2 and 4. Their applicability across the range is an assumption supplied for this case.

With a numerical readout r=y+e and a known error bound -0.1 <= e <= 0.1, the design x=2 gives:

| Design | H1 records | H2 records | Consequence |
| --- | --- | --- | --- |
| x=2, numerical readout | [1.9,2.1] | [3.9,4.1] | Disjoint intervals separate the alternatives. |

Now recover a missed feature of the actual instrument: it saturates at 1. Its record is r=min(1,y+e). At x=2 both alternatives always record 1. The large latent response difference gives no distinction at all.

To separate the ranges below saturation, seek an input with `x − x² > 0.2`. On `[0,1]` the gap peaks at `x = 0.5`, where neither reading can reach 1. This gives

| Design | H1 records | H2 records | Consequence |
| --- | --- | --- | --- |
| x=0.5, saturating readout | [0.4,0.6] | [0.15,0.35] | Both ranges lie below saturation and are disjoint. |

This design separates the supplied alternatives without replacing the instrument. A record 0.27 retains H2; a record 0.52 retains H1. A record 0.37 fits neither under the given error bound, so it reopens the response or observing assumptions rather than forcing a label.

**What if only an alarm survives?** Suppose it sounds exactly when the reading exceeds a threshold. To distinguish the two ranges, keep it silent through 0.35 and make it sound by 0.4. Any threshold from 0.35 inclusive to 0.4 exclusive works. At 0.45 both laws allow silence. Even at 0.375, the alarm alone cannot flag the unexpected 0.37 as inconsistent with both laws ([§4.6](https://fpf.tools/MMP.16:4.6)).

The result at x=0.5 supports the answer at x=2 through the supplied response families. If those families were justified only up to x=1, this design would not establish the requested extrapolation. The next work would concern that range extension or access to a suitable direct observation.

**Who sees the readout?** Suppose the observer tests at 0.5, can send only “tested” and the recipient has no other clue. Either range lets the observer answer. Follow each range back to its law ([§4.6](https://fpf.tools/MMP.16:4.6)). The lower range identifies H2. At x=2 it gives 4, so “tested” would have to mean **above 3**. The higher range identifies H1. At x=2 it gives 2, so “tested” would have to mean **below 3**. The order reverses because x² is smaller than x between 0 and 1 and larger than x above 1. The two sets of rules have empty intersection (§4.5.1). Two messages suffice under the assumed alternatives. Now allow an unexpected reading and require the recipient to recognise when neither range fits. Reserve a third message. The three required answers now force three different messages.

If the only available inputs were 0 and 1 and the record error law were the same under both accounts, the available designs would not separate them. That conclusion concerns the stated access; it does not say the response question is unanswerable under every possible instrument.

**Could two inconclusive readings suffice?** Now use inputs 0 and 0.1 with the same instrument. Suppose the only error is one fixed calibration offset in [−0.1, 0.1]. Neither reading saturates. The first reading is the offset under both laws. The second alone leaves overlapping ranges, yet subtracting the first from it gives 0.1 under H1 and 0.01 under H2. If the offset can vary freely within those bounds between readings, the pair (0, 0.05) is possible under either law. Check which errors actually persist ([§4.2](https://fpf.tools/MMP.16:4.2)).

#### MMP.16:5.2 - A useful signal is still too costly

A service team must choose one of two recovery procedures. It models two possible failure modes H0 and H1 with current probabilities 0.5 each. The loss is remaining recovery time, in hours:

| Procedure | H0 | H1 |
| --- | --- | --- |
| A | 0 | 10 |
| B | 4 | 0 |

With current information, expected losses are 5 for A and 2 for B. The team chooses B.

A proposed diagnostic produces either "+" or "-". Its supplied law is P(+ | H1)=0.8 and P(+ | H0)=0.2. Each signal has marginal probability 0.5. Bayes conditioning gives P(H1 | +)=0.8 and P(H1 | -)=0.2.

To **identify the failure mode**, try the threshold in [§4.4](https://fpf.tools/MMP.16:4.4) with c = 1. Only “+” favours H1. The chance of declaring H1 under H0 is 0.2. The chance of declaring H0 under H1 is also 0.2. Could we limit the first error to 0.15 and the second to 0.4? A strict threshold admitting “+” already gives at least 0.2 for the first error. Always selecting H0 makes the second error 1. At c = 4 the likelihood ratio for “+” equals the threshold. If a draw is allowed, choose H1 on “+” with probability 3/4 and always choose H0 on “−”. The errors are 0.2 × 3/4 = 0.15 and 1 − 0.8 × 3/4 = 0.4. To **choose a procedure**, return to the original signals. How does the time lost on a wrong choice affect that decision?

After "+", A has expected loss 8 and B has 0.8, so the team chooses B. After "-", A has expected loss 2 and B has 3.2, so it chooses A. Expected loss with the signal, excluding diagnostic cost, is therefore:

~~~
R(d) = 0.5*0.8 + 0.5*2 = 1.4 hours.
R0 - R(d) = 2 - 1.4 = 0.6 hours.
~~~

If obtaining, interpreting and waiting for the diagnostic adds 0.7 hours to recovery, its total expected loss is 2.1 hours. Using current information is better under these conditions. At an all-inclusive cost of 0.2 hours, the diagnostic gives 1.6 hours and improves the choice. The example assumes the diagnostic does not change the failure mode or the two procedures.

**What if the team receives only the verdict of the randomised test?** With equal prior chances, a verdict of H0 still leaves probability 0.4/(0.4 + 0.85) = 0.32 for H1. That makes A cost 3.2 hours on average against 4 × 0.68 = 2.72 for B. A verdict of H1 favours B even more. We would always use B. The test meets both error limits, but the loss of the original signal costs the whole 0.6 hours of potential saving ([§4.4](https://fpf.tools/MMP.16:4.4)).

A different test might reveal a device identifier perfectly. If that identifier is independent of the failure mode and losses in this model, its information gain about the identifier does not reduce this recovery loss. Selecting all available uncertainty as the target would misdirect the design.

Now change the current probability of H1 to 0.95. The "-" posterior is 0.19/(0.19+0.04), approximately 0.826, and the "+" posterior is 0.76/(0.76+0.01), approximately 0.987. B remains the better procedure after either result. The diagnostic still changes beliefs about the mode, but its sample-information value for this choice is zero.

A later method-development investigation could use the same signal for another target, such as learning how failure modes arise. That research value needs its own question and horizon; the zero above applies to the specified recovery choice.

### MMP.16:6 - Bias-Annotation

The worked cases make the candidate models and observing conditions unusually explicit. In practice, deriving the record law can be the hardest contribution. The mathematical design must retain uncertainty about that law rather than quietly treating a convenient simulator as the subject.

A small named model set also favors choosing a winner. Keep the possibility that all proposed accounts fail the receiving use. Look for further alternatives when a discrepancy or consequential vulnerability makes that search useful.

### MMP.16:7 - Conformance Checklist

A constructed design supports its intended use when:

- The design states the agreed purpose of the observation and how the resulting records will serve it. For a question about distinguishing alternatives, it identifies the answer that could differ or establishes why the alternatives give the same answer.
- its predicted records follow from the alternatives and the actual selection and recording procedure;
- shared unknowns and adaptive choices retain their dependencies;
- when action depends on a report, the rule for acting uses only what the recipient can tell in time from the report and any other available evidence, and the plan for testing, reporting and acting achieves the claimed performance under the stated conditions;
- the claimed separation, error property or expected improvement follows from a reconstructible comparison;
- any criterion based on information names the unknown being learned and its receiving use;
- the proposed design is feasible within the required resources. For a decision about whether to observe, its burden and attainable benefit are compared with using present information;
- the result explains what could be learned from the design, including answers that would leave a choice unchanged, and when a record would challenge the assumptions. A claim about an observation actually obtained uses the corresponding performance or record.

These conditions concern the mathematical design and its stated assumptions. They do not establish that the observation was performed, that its subject assumptions hold, or that access is authorized. Stronger assurance belongs to the intended use.

### MMP.16:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | What goes wrong | Repair |
| --- | --- | --- |
| Maximize a difference before deriving the record | Saturation, selection or aggregation can erase it | Apply the recording procedure to each possible response (§4.2). Compare the resulting sets or laws for the distinction at issue (§4.3). See :5.1 for a contrast lost on recording. |
| Demand disjoint supports for every useful test | Discards informative but uncertain observations | Where the same record can arise under different hypotheses, try alternative responses to it (§4.4). Trace each error or delay into the recipient’s work. Check the applicable limits for each kind of error, including separate rates where specified. Where expected loss guides the choice, compare the proposed rules by that loss, including the cost of obtaining and using the observation. Include acting without it when allowed. |
| Average away an unknown without a probability basis | Hides the assumption deciding which design looks best | Retain conditional cases or supply the probability law |
| Maximize information about every model parameter | Can favor learning that leaves the receiving question unchanged | What must the recipient establish or choose? Group the remaining cases by the answers or actions they allow (§4.1). Which observations could help the recipient tell when a different answer or action is needed (§§4.3–4.5)? |
| Treat the best candidate as an adequate account | A closed comparison can select a poor explanation of the subject | Check each candidate against the records that matter to the use (§4.6). If all fail, use MMP.14 to reexamine the subject or recording assumptions. |
| Require new data whenever models disagree | Spends effort even when the answer is already sufficient | Compare with the attainable use of current information |
| Interpret an adaptive sample as if it were fixed in advance | Can invalidate the claimed uncertainty or error property | Derive the law for the actual choices and stopping rule |

### MMP.16:9 - Consequences

The next observation becomes a constructed part of modeling: a specified change in available information with a stated consequence. A no-separation result can redirect effort from repeated measurement to a different readout, access route or question.

Good designs depend on assumptions about records and their use. A computed optimum can change when the observer, cost, model family or research horizon changes. For expensive searches, a sufficient feasible design may be more useful than a more precisely optimized proposal.

In methodology, the same construction helps compare alternative accounts of a working method. From the same starting information, derive what each account allows the performer to do and what would follow. Different prescriptions can settle a question about the accounts themselves. To find out what a performer actually does, look for existing records that would distinguish those possibilities before designing a new observation (§§4.1–4.5). The construction applies regardless of who performs the procedure. The subject method supplies what can be changed and observed.

### MMP.16:10 - Architectural Rationale

The general contribution is the construction of discriminating observations from models and their receiving use. It is separate from performing a physical test, deriving an estimator after observations, or choosing among all possible projects.

Separating the predicted response from its recording prevents a mathematical contrast from being mistaken for an observable one. Separating information from decision consequence lets exploratory research retain its own value while avoiding an automatic demand for more evidence in ordinary work.

The deterministic and probabilistic branches share that construction. Their guarantees differ, so the pattern does not reduce every use to one statistical test or one information metric. Existing FPF choice, resource and improvement methods receive the consequences produced here.

### MMP.16:11 - SoTA-Echoing

**Design according to its goal.** Huan, Jagalur and Marzouk, *Optimal experimental design: Formulations and computations* (Acta Numerica, 2024), §2.2 and the goal-oriented and model-discrimination formulations, distinguish information targets and decision utilities. The adopted contribution is the explicit selection of what an observation should improve in :4.4. A design maximizing information about every parameter is a reasonable starting point when that is the aim; it is replaced when the receiving target differs. Numerical optimization methods are delegated to the applicable computational construction. [Source](https://arxiv.org/html/2407.16212v1).

**Information that can change a decision.** Heath and colleagues, *Simulating Study Data to Support Expected Value of Sample Information Calculations: A Tutorial* (2022), “Background and Notation,” gives the pre-observation comparison of decisions after possible records. Its loss-form equivalent is used in :4.4 and the original recovery example in :5.2. The model's costs and consequences must describe the receiving work; the source's health-economic conventions are not generalized into mandatory monetary valuation. [Source](https://journals.sagepub.com/doi/10.1177/0272989X211026292). The [Neyman–Pearson test, §3.1](https://stat210a.berkeley.edu/fall-2024/reader/hypothesis-testing.html) allows randomisation at the likelihood-ratio threshold. For two simple hypotheses we use that option in §4.4 when a draw is admissible. A test meeting both error limits can still be costly for the decision in §5.2.

**An informative design can misdirect learning.** Tang, Sloman and Kaski, *Representative, Informative, and De-Amplifying: Requirements for Robust Bayesian Active Learning under Model Misspecification* (arXiv v2, 2026), §§2–4, studies prediction under a fixed, potentially inadequate model family. Its analysis separates approximation error, estimation error and their interaction under the intended input distribution. This motivates the explicit receiving conditions in :4.6. Before using their acquisition rule, establish its assumptions and justify the quantities it uses. The adopted general move is to compare consequential model inadequacy and observation placement, rather than assuming that higher information gain implies better prediction. [Read version](https://arxiv.org/html/2506.07805v2).

These sources develop statistical branches. The bounded-error construction in :5.1 is an elementary set-valued derivation; it needs no prior distribution. Reopen the selected design when the target, record law, feasible access, receiving population or substantive model alternatives change. A newer optimization technique matters when it improves that same construction at worthwhile effort.

**Deciding from someone else’s observations.** [Dave, Venkatesh and Malikopoulos, *On Decentralized Minimax Control with Nested Subsystems*, Definition 3](https://arxiv.org/pdf/2109.06328v4#page=5), use a prescription that maps one subsystem’s information to its action. In §4.5.1 a row plays this role. We let the observer select a row by sending a message. The argument for retaining whole tables uses the single report and the recipient’s one decision. It requires no assumption that the recipient sees the observer’s private readings.

### MMP.16:12 - Relations

- **MMP.7** constructs the law of what is recorded; **MMP.11** constructs the admitted model family.
- **MMP.12** exposes recovery ambiguities; **MMP.13** supplies inference and uncertainty claims that match the chosen observation procedure.
- **MMP.14** investigates failed predictions and returns to the implicated subject or observation assumption.
- **MMP.15** supplies causal identification when the target is an intervention effect. A new association does not by itself identify that effect.
- **MMP.8** formulates the receiving choice; **MMP.8.SD** constructs a longer observation-and-action sequence when continuation changes the design.
- **C.11.DUA** appraises an evidence demand and its attainable contribution; **C.11** and the applicable portfolio methods compare attainable gains with resources and other consequences.
- **C.16.IR** supports a sufficient answer despite unresolved distinctions. **B.5.TC** relates a test to the theoretical comparison it is meant to change.
- **PHY.9** constructs a physical readout and **PHY.10** a physical test. Other subject practices realize the corresponding access and observation.
- **Computational Thinking** supplies the selected search, sampling or approximation procedure. **MMP.17** consumes an informative-case design when constructing a surrogate.

### MMP.16:End

# C. Change the model while retaining its use

## MMP.9 - Derive a Reduced Mathematical Model of State Evolution

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.9:1 - Problem frame

Use this pattern when a supplied model describes how a state changes, but predicting the quantities you need would be easier with less state, shorter memory or a simpler update. After removing detail, the proposed update still depends on something you removed. You need to derive what can replace that contribution while retaining a useful answer.

Start with the required output. Derive its change from the supplied model. Can two states with the same proposed summary and the same input give different changes? Express the next value or rate in terms of the summary and the input as far as possible. Try retaining the combination of hidden quantities that supplies the missing contribution and derive its own change (§4.3). Stop as soon as you can obtain the requested answer or a sufficient bound.

The result can be a smaller evolution law, a history-dependent rule, an approximation with a stated error, or bounds sufficient for the question. Keep the initial information, inputs and time range on which it depends. A model that is affordable and sufficient can be used directly. If the original change law is missing, recover or construct it in the subject practice before using this reduction method.

You need the mathematics used by the supplied law: substitution and recurrence for discrete changes; differentiation and integration for differential equations; expectations when reducing a probability distribution. A mathematical collaborator may perform those operations from your stated question and model. This is reduction within mathematical modeling. A.3.3.PI supplies the general test of which information a prediction needs; C.29.1 supplies the comparison that transfers the reduced result back to the source question.

### MMP.9:2 - Problem

A description can retain today's quantity while losing what determines tomorrow's. Differentiating a mean can introduce higher moments. Solving for an unobserved component can make its past influence explicit. Dropping a quickly decaying component can retain a lasting change it caused before decaying.

The missing contribution is often called an **unclosed term**: the proposed retained state does not determine it. A **closure** supplies a way to obtain or approximate that contribution from the information the reduced model carries. Its choice changes the resulting evolution.

Finding the unclosed term locates the difficulty. The remaining work is to derive a usable replacement and determine what that replacement permits the model to answer.

### MMP.9:3 - Forces

| Choice | Consequence for the construction |
| --- | --- |
| Smaller state and longer memory | Eliminating coordinates can replace present-state work with a history calculation. |
| Detailed trajectory and selected result | A bound on one output can be cheaper than a replacement for the whole trajectory. |
| Additional moments and finite closure | Deriving another moment can expose yet another missing moment. |
| Short-lived component and lasting effect | A small or fast component can make a consequential accumulated contribution. |
| Fit to supplied trajectories and use inside a new evolution | Once the replacement supplies the next state, its errors can change the states it later receives. |
| Several adequate replacements and available effort | An existing bound or larger model can cost less than developing a new closure. |

### MMP.9:4 - Solution

**Choose the retained result → derive its change → expose the unclosed contribution → construct a replacement or bound → use it over the required horizon → revise the part that changes the answer.**

The work may end at a useful bound. It may also show that the smaller description would cost more than continuing with the source model.

#### MMP.9:4.1 - Express the retained result and its change

Name the source state z, its initial possibilities and the admitted inputs u. Specify the answer and horizon. Can two histories reach the same z at the same time yet require different answers? If so, the current state alone cannot supply the answer. Write the requested result as a function of the path. Split the path at the current time. Which part of the past does the expression still need when the next segment is appended? Try retaining that quantity. Derive its initial value or allowed range from the starting information and its update by appending one more segment. If the update still distinguishes histories the summary merges, retain the missing difference or keep the required history. Add this memory to the source state before applying the formulas below, or evolve it separately alongside the retained quantities. Carry uncertainty in the initial memory into the prediction.

Use z below for the state including any such additions. Start the retained description `x=r(z)` with the quantities needed to read out the answer. [A.3.3.PI §§4.1–4.2](https://fpf.tools/A.3.3.PI:4.1) tests whether source states merged by the description can still give the required prediction. Use a sufficient result directly.

For a discrete source update z_next=F(z,u), substitute it into the retained description:

`x_next = r(F(z,u)).`

For a differentiable r and a differential law z_dot=F(z,u), the chain rule gives:

`x_dot = Dr(z) F(z,u).`

Dr is the derivative of r. If r also depends explicitly on time, include its time derivative. A discontinuous readout or event needs its own change relation rather than this differentiable formula. A.3.3.TR supplies composition of the relevant changes.

Rewrite the **whole** change using x and the inputs. Simplify it using the restrictions on admitted states. Terms containing hidden variables can cancel or have a known sum. Hold fixed the time, inputs and everything else the proposed rule can use, including any retained history. Vary the compatible source states. Different changes expose an unclosed contribution. Agreement throughout each group defines a change on the retained information. Find a way to compute it and to initialize and update that information.

For instance, subtract the part `f0(x,u)` you can already compute from the derived rate. The remainder `c(z,u)` in `x_dot=f0(x,u)+c(z,u)` shows what else you need. Different decompositions can make different combinations easy to recover.

For a closed update, check that it reproduces the required evolution from the admitted starts (A.3.3.PI, C.29.1). For a differential equation, check that solutions exist over the required horizon. Verify by substitution that each projected source solution satisfies the reduced equation. To predict a unique trajectory, establish uniqueness under the conditions of use. For a narrower question it can suffice to show that every permitted solution gives the required answer. A missing instantaneous rate can still leave a later decision settled by a bound.

#### MMP.9:4.2 - Derive the discarded contribution before approximating it

Try to express the discarded variables through their own evolution, initial conditions and the retained history. In a discrete law, iterate the discarded update and substitute each earlier term until the dependence has a usable form. In a differential law, solve or integrate the discarded equation under the supplied retained history, then substitute the result into the retained equation.

For constant compatible matrices and supplied initial values, consider:

`x_dot=A*x+B*y`, `y_dot=C*x+D*y`.

Solving the second equation while treating x(s) as its input gives:

`y(t)=exp(D*t)*y0 + integral_0^t exp(D*(t-s))*C*x(s) ds`.

Substitution gives the retained law:

`x_dot(t)=A*x(t)+B*exp(D*t)*y0 + integral_0^t B*exp(D*(t-s))*C*x(s) ds`.

The first added term carries the discarded initial condition. The integral carries the past influence of x through y. With a forcing term in the discarded equation, its propagated contribution also appears in the integral. These terms identify what a proposed memory approximation would replace. Unknown y0 remains an initial uncertainty; it cannot be set to zero solely because y is being removed.

Look for a less costly way to compute the derived expression. To sum convolutions of the same history over the same interval, try adding the kernels before computing the convolution. For several outputs from that same history, try expressing their kernels as linear combinations of a small set of kernels. Convolve the history once with each of these and combine the results with the corresponding weights for each output (§5.1). Equal decay modes can be combined. A sum of exponentials can be updated through auxiliary variables, one per distinct decay rate for a scalar input. For example, `v(t)=integral_0^t exp(-lambda*(t-s))*x(s) ds` satisfies `v_dot=x-lambda*v`, v(0)=0. This replaces storage of the whole history with an evolving value. Carry a nonzero initial contribution separately or incorporate its matching initial condition. Count the required auxiliary values and update work before claiming a computational saving.

For nonlinear discarded dynamics the same elimination question remains, but the response to retained history may require solving a nonlinear problem. Use the derived dependence to select an approximation, retained variable or bound; an implicit formula that still requires the original computation has not yet supplied a cheaper model.

#### MMP.9:4.3 - Choose and construct a useful replacement

Use the expression just derived to decide which information or calculation earns its cost.

**Find additional quantities to keep.** Compare source states that agree on what you already retain. If even one common input gives different next values or rates, an exact update for that input must distinguish the states. If the model must say which inputs are available, also compare the sets of allowed inputs.

For a common set of inputs, hold the state fixed and express the next value, rate or remainder from §4.1 as a function of the input. For a finite input set you can take the value of this function at each input as a candidate state quantity. If the expression is a sum of known functions of the input multiplied by state quantities, simplify on the allowed inputs. Express dependent functions in terms of independent ones and collect the coefficients. These coefficients determine the function. By linear independence, different coefficient vectors give different answers for at least one allowed input. Keep only what you cannot derive from the other retained quantities.

Derive the change of each added quantity by §4.1 and repeat the comparison. Check that you can obtain the required initial values or bound their effect. The iteration can close, recover the whole state or expose a growing hierarchy.

For a linear law `z_dot=A*z+B*u` with constant matrices, start R with independent rows spanning the requested linear outputs. One row r gives the quantity `r*z`. Its rate needs `(r*A)*z` in addition to the known input term. Express `r*A` as a combination of the rows already in R. If that fails, append `r*A` or its remainder after subtracting a linear combination of the retained rows. Examine each new row in turn. At most as many independent rows as state components can enter. When `R*A=H*R`, advance `x=R*z` by `x_dot=H*x+R*B*u` from `R*z(0)`. Recover each output by its row combination.

Why is this enough, and when is it necessary? The rate formula proves closure. With every initial state allowed and the same prescribed input, a row outside the retained span distinguishes two states that agree on the retained rows. Their difference can lie in the null space of the retained matrix and give a nonzero value on that row. Thus any constant linear description that recovers the outputs and determines its own rates for the same inputs must span the output rows and then every row generated above. This gives the least dimension **among such descriptions**. Restricted starts, a single forecast time or a tolerance can permit fewer quantities.

For a finite population with fixed nonnegative weights `w_i` summing to one and member rates `Z_i_dot=F_i`, start from a moment `q_j=sum_i w_i*Z_i^j` needed for the answer. For integer j ≥ 1 the chain rule gives

`q_j_dot=sum_i w_i*j*Z_i^(j−1)*F_i`.

For j=1 the factor preceding F_i is just w_i. Substitute the member laws and try to express the **whole sum** in the retained quantities and inputs. If it still differs between admitted populations that agree on those quantities and inputs, find which additional combination would determine it. Derive that combination’s update, approximate its contribution or seek an output bound (§5.2).

**Compute the effect through memory.** Use the history expression from §4.2. Write the lag as s. For a kernel K(s), suppose `||x(t-s)|| ≤ X` over the history in use. Discarding lags greater than `h ≥ 0` introduces an error of at most

`X * integral_h^t ||K(s)|| ds`

in the **rate** when t exceeds h. For `t ≤ h` this truncation introduces no error. This follows by bounding each contribution under the integral. Use a compatible matrix norm. For `||K(s)|| ≤ B*exp(-a*s)` with `a>0`, extending the upper limit to infinity gives `B*X*exp(-a*h)/a`. If you also approximate K on the retained interval, add X times the integral there of the norm of the kernel difference. Include the discarded state's initial effect and any forcing separately. Use §4.4 to choose h for the **output** tolerance. Compare the storage and work with updating a few auxiliary variables when an exact representation is available.

**Bound the requested output.** From the source law, express the output at the requested time in terms of the admitted starts and inputs. Find how far it can vary. For a population, solve or bound each member's response to its initial value. For a monotone response, its values at the ends of the permitted interval bound the response of each member. Combine the bounds using known ranges, moments or conservation laws. Use C.29.1 §4.5 to determine whether the range settles the question.

Suppose a finite group has equal weights and a common concave response function. Only the mean is prescribed, and each initial value can lie anywhere in the same closed bounded interval. By concavity the response at that mean bounds the mean response from above. Equal starting values attain it. To find the minimum, take any two interior values. Add a shift to one and subtract it from the other. Allow either sign while keeping both in the interval. The sum of their responses is concave in the shift, so one endpoint of the allowed shifts gives a sum no greater than the original one. At least one more member is then at a boundary. Repeat while two interior values remain. At most one value is now interior. For the given group size, the total fixes how many lie at each endpoint and the remaining value, if any. For a convex response reverse the bounds. Extra restrictions on the members may exclude these extremal groups.

**Can you omit a transient or keep just its lasting effect?** Identify the parameter and the class over which smallness is claimed: initial values, inputs, horizon and required error. Derive or bound the contribution integrated over that horizon. A small coefficient can multiply a large hidden value, and a fast transient can shift the later state. If the accumulated contribution settles to a finite shift, try adding that shift to the initial value. Compare the resulting trajectory with the source, since the retained dynamics may also respond to the adjustment. Bound the remaining error over the times of interest, including the effect of any uncertainty in the adjustment (§4.4). If the starting time is free, find a time from which the error bound stays within tolerance for the rest of the required horizon across the admitted starts and inputs. For a decreasing bound it suffices to check its value there (§5.3).

A learned closure is another possible approximation to the missing contribution. Specify what its inputs contain and how its output enters the retained update. Pairs of retained inputs and source contributions can support fitting, but different hidden states can give different contributions at the same retained input. A fitted conditional mean then answers a distribution-dependent question; it is not an all-cases replacement of those contributions. When probability is needed, MMP.7 helps construct the law of the sampled or recorded training cases. Use the resulting closure at its intended inputs and horizon before drawing the corresponding predictive conclusion.

Compare the candidates through the existing characterization and choice methods: the required output or bound, obtaining cost, initial information and conditions. There is no need to develop every alternative. Use C.11.DUA to weigh what further derivation, data or computation could add to the required answer or decision against the effort.

#### MMP.9:4.4 - Evaluate the replacement inside the retained evolution

Write the model that will be used, including its initial values, any auxiliary variables, input rule and observation interpretation. Construct the requested output from that model. Substituting the closure into known source trajectories tests a different computation from letting it generate successive retained states.

Compare the source and reduced results for the same admitted source start and prescribed external input. Initialize the reduced model using the information it will have about that start. Under feedback apply the same control rule to each model's **own observations**. The resulting commands can differ. For an identity, use the derivation to establish equality. For an approximation, propagate the discrepancy to the requested output and horizon (C.29.1 §4.5). Include numerical errors where they can change the answer. A.3.3.PI §4.5 gives the repeated-use and changed-condition questions.

**From a rate error to a forecast error.** Compare the retained variables along the two trajectories. Over an interval where their changes are integrals of their rates, write G for the approximate rate rule, including any feedback. Apply G to the history of the retained variables from each admitted source trajectory. Suppose the source rate of those variables differs from the result by at most b(t) in norm at time t. Now apply G to the reduced model's own history. Suppose that whenever these two histories differ by at most E in maximum norm, the two values of G at t differ by at most `L*E` in norm, with L nonnegative. Check this condition with the controller included. A switching rule can invalidate it.

Write x and x_red for the retained states along the source and reduced trajectories. Let E(t) be the supremum of `||x(s)-x_red(s)||` through time t, including the initial histories. Insert G on the source history between the two rates. The first difference in rates is bounded by b(t), the second by `L*E(t)`. Integrate and take the supremum up to t. The bounds on both contributions are nonnegative, so

`E(t) ≤ E(0) + integral_0^t [b(s)+L*E(s)] ds.`

Call the right side U(t). Since `U' ≤ b + L*U`, multiply by `exp(-L*t)` and integrate the derivative of `exp(-L*t)*U(t)`. For integrable b this yields

`E(t) ≤ E(0)*exp(L*t) + integral_0^t exp(L*(t-s))*b(s) ds.`

For an output with sensitivity at most C per unit of this state error, allow `C*E(t)` plus any direct output error. Apply the decision rule to the entire resulting range (§4.5). If the range touches a threshold, check which decision includes equality. If the outcome depends on reaching that endpoint, try to establish whether it is attainable. When the range leaves the decision open, identify the dominant error terms. Try a longer memory when truncation contributes too much. For a switch or a first crossing, check which events are still possible within the bounds or compare the separate regimes directly.

For a probabilistic model, choose the distributional feature the work needs. Agreement of a mean can coexist with different variance, correlations or event probabilities. A further observable is worth checking when it can change the planned use. State which result the comparison supports rather than extending one fitted statistic to the whole model.

When inputs are chosen from observations, retain the information the choice rule uses. If reduction removes that information, formulate the revised choice under MMP.8 before claiming that the same intervention or control method remains available. A changed intervention also requires the corresponding source law or mechanism under C.28.MR.

#### MMP.9:4.5 - Return the result and revise the construction when needed

Return the reduced law, sufficient bound or located obstacle with the assumptions that affect its use. An existing derivation and calculation can carry this information. Explain which discarded contribution was replaced, how to initialize and run the replacement, and which question it answers.

If a bound settles the working question, use it. If the result is too weak, locate why: uncertain initial influence, unresolved higher moment, long memory, error amplification, or information unavailable to an action. Improve that contribution or retain more of the source model. A mathematical construction can also show that the proposed simplification offers no saving.

Reopen the mathematical construction when the source law, initial class, inputs, observations, time horizon or required output changes. Keep conclusions whose conditions still hold. If a validated bound gives the same decision for every admissible value under the stated threshold rule, use it for that decision. If the bound allows both decisions, identify which missing quantity or estimate of error could settle the choice. Tighten the bound where the work warrants it, or report what remains open. A different way of displaying the same bound can make it easier to read without narrowing it.

If the reduction suggests a different way of working, use MMP.22 to construct the new rule. Use MMP.21 for a mathematical comparison of proposed arrangements. Use C.37 when a choice remains about which representation supports a needed reading or calculation and what information its use loses. For use in the field, check that the source law applies under the operating conditions and trace each required initial value and input to the readings, records or settings available in time. In §5.1 a single meter could supply the initial sum if it covers the same components at the same instant in matching units. Check any measurement error against the output tolerance.

### MMP.9:5 - Archetypal Grounding

**When must a summary remember the path?** The sampled paths (0,0,0) and (0,2,0) end at zero. Only the second has a recorded value above 1. To report the first such index, start with an empty entry before reading the first sample. At each sample, if the entry is empty and the value exceeds 1, store its index. Keep that index through later returns below the threshold. A continuous crossing between samples requires additional information. For a cumulative sum, the same construction in §4.1 starts from zero before the first contribution and adds each contribution once. Compare the cost of updating the memory with keeping the full history.

#### MMP.9:5.1 - Replace many response components by two evolving quantities

Suppose a dimensionless model has an observed x and n hidden response components:

`x_dot=-x+sum_i y_i+u(t)`, `y_i_dot=c_i*x-2*y_i`,

where the nonnegative c_i sum to one. Initial values and a prescribed input u(t) are supplied. The question asks for x over a finite horizon; each y_i separately is irrelevant to that result.

The first retained row selects x. Subtract the known terms `-x+u(t)` from its rate. The remaining row selects `sum_i y_i`, so §4.3 tells us which combination to try next. We can also recover its effect through memory (§4.2). Solve each hidden equation and sum:

`sum_i y_i(t)=exp(-2*t)*sum_i y_i(0)+integral_0^t exp(-2*(t-s))*x(s) ds`.

All hidden contributions have the same decay kernel. Define v=sum_i y_i. Differentiating the sum gives the two-variable model:

`x_dot=-x+v+u(t)`, `v_dot=x-2*v`, `v(0)=sum_i y_i(0)`.

The derived equations and initial sum preserve x for every supplied input for which these linear equations have their solution. For n>1 this uses two evolving quantities instead of n+1. The required hidden initial information is their sum. Arbitrarily setting v(0)=0 would change x_dot(0) when the initial sum is nonzero.

The initial sum requires n terms once. Each subsequent evaluation of the reduced right-hand side uses x, v and u(t); it no longer recomputes n component contributions. This saves repeated arithmetic when those components would otherwise be advanced separately.

Now component 1 decays at rate 3 instead of 2. Summing gives `v_dot=x-2*v-y_1`. When the same x and v allow different values of y_1, this rate distinguishes them. Retain y_1 and use `y_1_dot=c_1*x-3*y_1`, initialized with its own starting value. Equivalently, keep the two decay groups. If n=1, v already gives y_1. If both c_1 and y_1(0) vanish, y_1 stays zero.

Different kernels can also share an exact calculation. If several kernels act on the same input, convolution with their sum gives the sum of their convolutions. Seek a small set spanning the required kernels and account separately for any initial contributions.

#### MMP.9:5.2 - Answer about a nonlinear population without a closed mean equation

Each member of a finite population has a value `X_i` that changes according to `X_i_dot=-X_i^2`. All members have equal weight. We know `0 ≤ X_i(0) ≤ M` and the initial mean m0. What can we infer about the mean m(t)?

For the moments `q_j=mean(X_i^j)`, substitution in §4.3 gives `q_j_dot=−j*q_(j+1)`. Each higher moment enters through the quadratic rate. For a linear decay `X_i_dot=−X_i` the same substitution would give `q_j_dot=−j*q_j`. With the given quadratic decay the mean satisfies

`m_dot=-mean(X_i^2)=-m^2-Var(X_i)`.

Replacing this by m_dot=-m^2 sets the variance contribution to zero. Populations with the same mean can have different variance, so the initial mean alone need not determine the later one. Derive what it does determine before proposing a different output. With two equally weighted members `m±d`, keeping `q=mean(X_i^2)` would close the equations. Expanding the cubes gives `mean(X_i^3)=m^3+3*m*d^2=3*m*q−2*m^3`. But the initial mean and bounds need not supply the initial value of q.

Each member has `X_i(t)=X_i(0)/(1+t*X_i(0))` for t>=0. Since X_i(0)<=M, averaging gives the lower bound `m0/(1+M*t)`. The response `a/(1+t*a)` is concave for nonnegative a and t>=0; the mean of the responses is at most the response of the mean. Thus:

`m0/(1+M*t) <= m(t) <= m0/(1+m0*t)`.

With M=2, m0=1 and t=1, the bounds are 1/3 and 1/2. Starting every member at 1 attains 1/2. If the group can split evenly between 0 and 2, it attains 1/3. Thus these bounds alone cannot supply the exact mean. They do establish that m(1) is at most 0.55.

**What if we know the size?** For three equally weighted members the extreme group from §4.3 starts at 0, 1 and 2. After one time unit the smallest possible mean is `(0+1/2+2/3)/3=7/18`. So it must exceed 0.35. The equal split in an even group would defeat this conclusion. Does the mean exceed 0.4? The group starting at 0, 1 and 2 falls below it. One starting at 1, 1 and 1 exceeds it. Replacing every initial value by the mean predicts 1/2 in both cases. With just one member the initial mean already fixes its entire trajectory.

#### MMP.9:5.3 - Decide whether a fast transient can be omitted

For a dimensionless model with epsilon>0,

`x_dot=y`, `epsilon*y_dot=-y`,

the solutions for t>=0 are `y(t)=y0*exp(-t/epsilon)` and `x(t)=x0+epsilon*y0*(1-exp(-t/epsilon))`.

If `|y0| ≤ Y`, the approximation `x(t) ≈ x0` has absolute error at most `epsilon*Y*(1-exp(-t/epsilon))` at time t and at most `epsilon*Y` at any time. With epsilon=0.01 and Y=1 this meets tolerance 0.02. At y0=1 the error eventually exceeds 0.001. The initial class matters. Allowing `y0=1/epsilon` would leave a later change approaching one.

When y0 is known and the use concerns only later times, a different approximation is constant `x0+epsilon*y0`. Its error is at most `epsilon*Y*exp(-t/epsilon)`. For tolerance `0<eta<epsilon*Y`, it meets that tolerance at all times starting from `t_start=epsilon*log(epsilon*Y/eta)`. With epsilon=0.01, Y=1 and eta=0.001, starting at 0.0231 suffices. The adjusted value captures the lasting change at the price of an initial error of `epsilon*|y0|`.

If both y0=1 and y0=−1 are still possible with the same x0, then at 0.0231 the two possible values of x differ by more than 0.018. No single prediction using only x0 can be within 0.001 of both. Use the interval from the full range of y0 if it suffices. If you can instead estimate y0 with absolute error at most D, add `epsilon*D` to the error bound for the adjusted value and check the tolerance again.

### MMP.9:6 - Bias-Annotation

Compact equations can conceal transferred effort. Removing variables may require a history integral, extra initial information or an expensive closure. Compare the work needed to obtain the requested result. A familiar equilibrium substitution or learned fit is a candidate construction whose lost contribution must remain visible in that comparison.

### MMP.9:7 - Conformance Checklist

- Which starts must the source model cover? How do the available data determine or bound the initial state of the reduced model, including retained history or a changed starting value?
- What change does the full law give? Could the same retained information and input give different changes once all restrictions and cancellations are included?
- Which contribution is unavailable from the proposed retained information, and how does the replacement obtain, approximate or bound it?
- Does an added variable have its own usable update and initialization? If a hierarchy remains, where is the closing assumption?
- For a memory or small-parameter approximation, what bounds the omitted effect on the requested output over the stated horizon?
- Does each model advance from its own successive states over the entire required horizon? Do both models receive the same prescribed external inputs? Under feedback, does each apply the same rule to its own observations to generate the next command? Does the comparison include numerical errors and changes in how the output is observed?
- Does the resulting law or bound settle the working question? If not, which changed contribution could do so at worthwhile cost?

### MMP.9:8 - Common Anti-Patterns and How to Avoid Them

| Observed difficulty in the construction | Repair |
| --- | --- |
| Using the response at the mean without checking the mean response. | Derive their difference on the admitted family. It can vanish or already follow from the mean. Otherwise retain, model or bound its effect. In §5.2 an upper bound settles one threshold question. |
| Hidden state is eliminated together with its initial effect. | Carry the initial-condition term in the memory formula or initialize the corresponding auxiliary value. |
| A small coefficient is used as the entire error argument. | Bound the multiplied state, accumulated contribution and admitted initial class, as in :5.3. |
| A closure for repeated use is judged only on source trajectories or on recorded control commands. | Advance the reduced model from its own successive states. Under feedback, feed its observations into the control rule. Compare the requested result at the intended horizon under the same external conditions. |
| Adding a moment is presented as completing a model although its equation needs another moment. | Continue the derivation until a usable closure or sufficient bound is obtained; otherwise retain the unresolved contribution. |

### MMP.9:9 - Consequences

A reduced model can expose which information determines the answer and make repeated calculation cheaper. Bounds can support a decision before a full reduced trajectory is available. Derivation also identifies a reusable limitation: which initial conditions, inputs or new questions require restoring discarded content.

The cost can move into initialization, memory, closure construction or verification at the required horizon. Where that cost exceeds using the source model, the larger account remains a useful option.

### MMP.9:10 - Architectural Rationale

Reduction is organized around the requested result and the source law's unclosed contribution. This makes the choice between retained state, memory, approximation and bounds depend on what each construction obtains. Beginning with one favored approximation would select what to discard before establishing its effect.

A.3.3.PI supplies the question-relative information test. This method develops the subsequent mathematical construction of a replacement contribution. C.29.1 supplies the common exact-or-bounded transfer and error propagation; those rules also apply to constructions outside model reduction.

Linear response, nonlinear aggregation and fast transients require different constructions. For a new source law, derive its discarded contribution. If the derivation needs another subject method, account for the mathematical contribution it must supply.

### MMP.9:11 - SoTA-Echoing

The practice question is how to replace unresolved dynamics economically while retaining the needed result. **Adopt** construction from the source law and evaluation within the reduced evolution, including memory, initial information and question-relative outputs. Fitting an instantaneous term on source trajectories can suffice when only those inputs matter. In repeated use the closure can change its own future inputs.

[Ovchinnikov and colleagues, *CLUE*, Algorithms 1–2](https://arxiv.org/pdf/2004.11961#page=5) construct a smallest invariant row space for exact linear combinations in polynomial differential systems. **Adapt** the row construction in §4.3 to a constant linear law with a prescribed additive input. When every start is admitted, this gives the minimum dimension for a closed linear description retaining the requested linear outputs. A history calculation or an output bound may cost less for a narrower question.

[Sanderse, Stinis, Maulik and Ahmed, Scientific machine learning for closure models in multiscale problems, version 2 (2024), sections 2.1-2.2, 3.2 and 7.1](https://arxiv.org/html/2403.02913v2), is a comparative synthesis of closure constructions. It distinguishes an unclosed term from its replacement, and fitting the term from testing the evolving reduced model. **Adapt** these distinctions in :4.1-4.4. Its memory discussion supports preserving initial and historical effects during elimination. An exact elimination identity still needs an affordable way of obtaining its result; :4.2 makes that cost question explicit. The linear elimination, population bounds and transient estimates above are elementary derivations developed here.

[Freitas, Um, Desbrun, Buzzicotti and Biferale, A posteriori closure of turbulence models: are symmetries preserved? (2026 preprint), sections 3-5](https://www.geometry.caltech.edu/pubs/FUDBB26.pdf), provides a current countercase. A learned shell-model closure reproduces selected statistics while missing other correlations and scale-invariance properties. **Adopt** its consequence in :4.4: select the observables that the receiving use needs instead of extending fit of one statistic to all requested behavior. The authors propose missing memory as an explanation for that case.

The selected method spends effort on the omitted contribution and the use it can change; it need not reproduce every property of the detailed model. A sufficient analytic bound can be cheaper than training or testing another closure. Reopen the comparison when changed inputs, initial conditions, horizon or requested observables expose a consequential error, or when another construction obtains the same needed result at lower cost.

### MMP.9:12 - Relations

- **A.3.3.TR and A.3.3.PI:** compose source changes, determine the information needed for the future question and update the retained account. MMP.9 constructs a remaining closure or bound after those operations expose the gap.
- **C.29.1 and MATH.2:** compare the retained construction with the source and determine which answers survive identification; use their exact or bounded transfer where applicable.
- **MMP.7 and MMP.8:** construct observation laws and information-limited choices when a learned or controlled reduced model uses them. Their conditions determine which data law or action rule is being compared.
- **C.28.MR and B.5.MPC.R:** reconsider the relevant mechanism or connected accounts when an intervention or model change alters the source law.
- **C.11.DUA:** decide whether further derivation, observation or comparison is worth its cost for the prediction, explanation or decision at hand.
- **E.22 and E.23:** frame the question for evaluating a candidate, then organize repeated improvement under that evaluation when needed.
- **EXD and C.2.8:** EXD develops an explanation for the recipient's question; C.2.8 compares what structure that recipient can recover from its expression under stated conditions. Prediction and explanation can require different retained results.
- **MMP.22:** use the mathematical result to construct a changed working rule; return its practical arrangement to C.32.MWA.PP.

### MMP.9:End

## MMP.17 - Construct a Surrogate for Selected Model Responses

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.17:1 - Problem frame

**Use this when** repeated use of a model is too costly or cumbersome, and the next calculation needs only some of its responses. You may need values at many inputs, a probability of exceeding a limit, a field over a region, or a response used inside an inverse problem. Begin with one receiving question: which response must the replacement supply, over which inputs, and what error would change the answer?

A **surrogate** is a replacement constructed to reproduce selected responses of a source model. It may be an interpolation table, a constrained formula, a reduced representation of outputs, a learned function, or a correction to a cheaper model. The practical gain is a less costly response with a usable account of where substitution holds and where to return to the source.

This is a method of mathematical modeling. It applies to computational, physical, biological and organizational models; a differential equation or a neural network is one possible case. It governs the construction and use of a replacement, while the subject practice supplies the meaning and grounds of the source model. Agreement with that model and agreement with the world remain different questions.

Preparation requires functions, interpolation and an error comparison suited to the receiving calculation. The derivative branch uses elementary differentiation; the output-basis branch uses orthogonal projection and singular value decomposition. The stochastic branch requires expectation, variance and the meaning of interval coverage. For a learned replacement, CMP.7 supplies the learning rule and its further-use conditions, with CMP.6 supplying iterative computation when needed. A specialist can construct a harder approximation, but must return an evaluable replacement and the conditions under which its response can be substituted.

For a few inexpensive queries, evaluate the source or reuse computed answers. If a prescribed numerical approximation supplies the response and sufficient error control, CMP.8 may finish the work. Surrogate construction becomes useful when selecting the responses, cases and retained structure changes what can be obtained at affordable cost.

### MMP.17:2 - Problem

A replacement can fit its construction cases and fail at the inputs or operations that matter next. Average accuracy can conceal a wrong threshold crossing, a lost dependence between outputs, or a derivative with the wrong sign. A source model can also be wrong in a way that its accurate surrogate faithfully reproduces.

The modeling problem is to construct a useful substitution without silently enlarging its promise: choose what to reproduce, obtain informative cases, build the replacement, and act on consequential discrepancies or lost structure.

### MMP.17:3 - Forces

| Force | Tension |
| --- | --- |
| Selected response | Reproducing less can save work, while a later question may need something discarded. |
| Construction cost | More source evaluations can improve the replacement, but may consume the saving it was meant to provide. |
| Known structure | Conservation, bounds and symmetries restrict useful candidates; a convenient restriction can also exclude the needed response. |
| Local and broad use | Concentrating cases near a decision can improve that answer while leaving other inputs poorly represented. |
| Several error sources | Source computation, surrogate approximation and uncertain source premises can each limit use and require different repairs. |
| Continued use | Reuse makes construction worthwhile, but changed inputs or questions can invalidate the substitution. |

### MMP.17:4 - Solution

Construct the replacement around the response needed for the intended use. Carry the source conditions into that substitution, and refine only where the remaining difference matters.

#### MMP.17:4.1 - Select the response and the input region

Let $M$ be the source model and let $Q$ extract the required response. Write the target as

$$
r(x)=Q(M(x)),\qquad x\in D,
$$

where $x$ contains the inputs and $D$ is the intended region of use. The input may be a number, a vector, a history, a function or a discrete configuration. State enough of its meaning to distinguish materially different conditions. If an omitted regime gives different responses for the same listed input, check which difference can affect the requested answer. An envelope valid across the regimes can suffice for a threshold or tolerance. To reproduce distinct exact responses, supply the distinguishing input or an equivalent way to recover it.

Choose $Q$ from the receiving operation. A mean, a tail probability and an entire probability law are different targets. So are a field value, its spatial derivative and a quantity integrated over that field. For a random source output $Y_x$, a mean surrogate targets $\mathbb E[Y_x]$. Before fitting again, check whether the retained source relations and the existing surrogate already determine the requested response to the accuracy needed (§5.3). Recovering a particular draw may also require the random input used for it.

Determine how response error affects the receiving result. For a comparison with a limit, the distance to the limit matters. For a ranking, the gap between alternatives matters. If the receiver will differentiate the response, compare derivatives over the region used. For iteration, propagate the deviations over the steps the receiver will take. For inversion, find how far apart inputs could be while their responses still agree within the error. A low average value error can coexist with a wrong derivative or threshold decision.

#### MMP.17:4.2 - Obtain construction cases that can distinguish useful replacements

Reuse source results whose inputs, output meanings and computation are compatible with the target. Choose further cases to expose consequential variation: the region the receiver will visit, boundaries or changes of regime, and places where plausible replacements disagree about the receiving answer.

For a scalar interval, an initial set of endpoints and interior points may suffice. For many inputs, a full grid can be unaffordable; use known structure to reduce the varying inputs, or distribute a finite set across the relevant region before concentrating additional cases. A design concentrated near one operating point supports a local construction unless another argument supports wider use.

Each case supplies an input and the selected source response. If the source response is itself approximate, carry its error into the construction. For a stochastic source, establish how the runs were obtained from their protocol, logs or other available grounds. Repetition, dependence, shared random inputs and selection can change what an average or fitted probability estimates. Use MMP.7 if the corresponding observation model needs constructing. If the recording conditions are unresolved, qualify the conclusion accordingly. Use an uncertainty result that covers those runs, or use MMP.13 to derive one under the conditions actually supported.

Choose case placement and assessment together. Cases used to fit, select or repeatedly tune the replacement are construction cases. If the further-use claim depends on held-out performance, retain assessment cases suited to that use and do not count their later reuse for tuning as untouched assessment. For trajectories, repeated runs or grouped inputs, the unit that must be held out follows the claim; randomly separating nearby points does not by itself test a new trajectory or regime.

A query to the source model adds information about that model's response. An observation of the world may also challenge the model. Keep those contributions separate. Use existing bounds or observations when they answer the question.

#### MMP.17:4.3 - Construct an evaluable replacement with the needed structure

Start with a representation that can express the required response at the available construction cost. Use MMP.11 to preserve justified relations and to expose what remains adjustable.

For ordered scalar cases $(x_i,r_i)$, one complete construction is piecewise linear interpolation:

$$
\widehat r(x)
=\frac{x_{i+1}-x}{x_{i+1}-x_i}r_i
+\frac{x-x_i}{x_{i+1}-x_i}r_{i+1},
\qquad x_i\leq x\leq x_{i+1}.
$$

The rule supplies a response between distinct neighboring inputs. It needs no iterative training. Its adequacy between the cases still depends on the response's variation and the receiving tolerance.

**How far apart may the evaluations be?** On an interval $[a,b]$ suppose $r$ is continuous and twice differentiable in the interior with $|r''|\le M$. Subtract the chord through the true endpoints to obtain an error $e$ that vanishes at both ends. Put $u(x)=M(x-a)(b-x)/2$. Both $e-u$ and $-e-u$ have nonnegative second derivative, so each lies below or on its zero chord. Hence $|e(x)|\le u(x)\le M(b-a)^2/8$. With uncertain endpoint values, add their error bounds using the same nonnegative interpolation weights. For a uniform nonnegative allowance $\epsilon$ left after that addition and $M>0$, a spacing at most $\sqrt{8\epsilon/M}$ suffices. If the endpoint uncertainty alone exhausts the allowance, moving nodes closer may leave the question open.

For a field or a large output vector, one can instead construct

$$
\widehat y(x)=y_0+\sum_{j=1}^{k} a_j(x)\phi_j.
$$

Here $y_0$ and the retained output shapes $\phi_j$ come from known structure or computed cases. For example, take $y_0$ as the mean case vector, stack the centered case vectors as columns, retain selected left singular vectors of that matrix, and project each centered case onto those orthonormal vectors. Then interpolate or learn the coefficient functions $a_j(x)$ from the inputs and the computed coefficients. A small reconstruction error over sampled fields can still discard a localized feature that controls the receiver's maximum or threshold. If only $Q(y)$ is needed, compare approximating that response directly with reconstructing the full field.

When a cheap model $L$ already follows much of the response, construct a correction from paired cases:

$$
d_i=r(x_i)-L(x_i),\qquad
\widehat r(x)=L(x)+\widehat d(x).
$$

Pair the same inputs and corresponding outputs. This construction still evaluates $L$ at each new input. It is useful when the discrepancy is easier to approximate than the whole response; if the cheap model misses the consequential regime, adding many cheap cases may help little.

For a learned function, supply CMP.7 with the target, construction cases, function family and loss that reflects the required response. Obtain its effective fitting procedure through CMP.6 or another suitable computation. Writing an objective without a way to obtain and evaluate its candidate leaves the replacement unfinished. Optimization progress, fit on construction cases and accuracy at further inputs are separate results.

Preserve a justified relation by construction when possible. If two delivered quantities must sum to an input $d$, construct one and define the other as $d-\widehat q_1$, while also enforcing any required nonnegativity or capacity limits. A small penalty for violating a relation permits violations; it does not implement the relation as an identity.

#### MMP.17:4.4 - Locate errors and losses that change the receiving use

Compare the replacement with the source in the quantities the receiver consumes. A deterministic bound, an empirical error on selected cases and a statistical interval support different conclusions.

When bounds are available in the same response norm, propagate them. For the linear interpolation in §4.3 the same convex weights combine the case errors. If interpolation of accurate case values differs from $r$ by at most $e_{\mathrm{int}}$, and each supplied case value has error at most $e_{\mathrm{case}}$, a convex combination of case errors has norm at most that same bound. By the triangle inequality the interpolation error is at most $e_{\mathrm{int}}+e_{\mathrm{case}}$. Other fitting rules need their own propagation: a poorly conditioned fit can amplify errors in its cases. CMP.8 supplies that numerical approximation and conditioning work.

For a scalar test $r(x)\leq b$, a justified bound $e(x)$ gives an immediate rule:

- if $\widehat r(x)+e(x)\leq b$, the bound supports the test;
- if $\widehat r(x)-e(x)>b$, the bound rules it out;
- otherwise this bound alone leaves the test open. Try constructing two responses consistent with all the case data and constraints, one meeting the limit and one exceeding it. Two such responses show that the premises leave the comparison open. To rule one side out, trace what a response on that side would imply at the known inputs. When an exact value attains a bound, check what equality forces in its derivation. Under the second derivative bound in §4.3 with exact endpoints, compare the response with the chord plus or minus the pointwise allowance. The distance below the upper curve and the distance above the lower one are both concave and nonnegative. If either vanishes at one interior point, it vanishes throughout the interval. If the gap were positive at another interior point, join that height to zero at the far endpoint on the other side of the contact. At the contact the joining line would still be positive, yet concavity puts the gap on or above that line (§5.1).

An observed maximum error at finitely many cases is not automatically a bound over $D$. A statistical coverage result retains its sampling and calibration conditions and its pointwise, marginal or simultaneous meaning. A fitted uncertainty indicator can guide the next query without supplying such a result.

Test lost operations as well as values. On $[0,1]$, $r(x)=x$ and $\widehat r(x)=x+0.01\sin(1000x)$ differ in value by at most $0.01$. Yet $r'(x)=1$, while $\widehat r'(\pi/1000)=-9$. If a receiver follows the derivative, this substitution can reverse the proposed direction. A justified monotonicity constraint can preserve a direction. For derivative values, bound derivative error or keep the source calculation.

A discrepancy with the source calls for examination of case coverage, representation or fitting. A discrepancy with observations can instead require MMP.14 to revise the source or its observation model. Agreement with the source cannot close that second question.

#### MMP.17:4.5 - Refine, combine or return where the difference matters

Choose the next change from the unresolved receiving result. With piecewise interpolation and a bound on curvature, subdivide intervals whose error bound can change that result. With an empirical construction, inspect informative new source cases, a different family or a local correction. Adding cases everywhere can cost more than repairing the affected region.

For adaptive case selection, make a finite candidate set in the allowed region, compare its points by the expected relevance of their unresolved responses and an error or disagreement indicator, and query the chosen source cases. Retain coverage of plausible unexplored regimes; a confident but misspecified replacement can otherwise prevent its own correction. Refit after adding the cases and assess the changed replacement under the conditions needed for the claim. The indicator is a reason to investigate a point, not evidence that the source response there has already been obtained.

A useful combination may keep the source near a threshold or regime boundary and use the surrogate elsewhere. It may keep a cheap model with a learned correction, or different replacements for different response questions. Base the choice on information the caller has before running the expensive calculation. For example, use a bound on the surrogate’s error to enclose the source response. For a threshold decision, use the surrogate where the entire enclosure gives the same verdict. When a query is outside the supported region or the needed error control is unavailable, call the source if it can answer, restrict the claim, or return the unresolved response.

Compare total effort: case generation, fitting, checking, each later evaluation, and repairs after relevant changes. A source call can finish a single difficult query more cheaply than improving a reusable approximation. Stop when the receiving question has sufficient support at acceptable cost. Use the existing FPF choice and improvement methods when several worthwhile replacements or refinements remain.

#### MMP.17:4.6 - Carry the substitution into continued use

Make the evaluation rule, input meanings and region, selected responses, and consequential limits available with the replacement. The receiver must be able to obtain its response and recognize when the fallback applies. A function with its conditions in the surrounding model may suffice.

When the surrogate enters an inverse problem or an uncertainty calculation, propagate its approximation in the observation metric and into the requested conclusion. A small forward-response error can matter greatly along a poorly resolved direction. Use an existing bound if it settles the requested conclusion throughout the intended range. If an inverse problem remains open, MMP.12 helps determine what ambiguity survives and what regularization changes. Use MMP.13 where the conclusion still needs an inference or uncertainty analysis under the supported assumptions. Treating the replacement as an exact likelihood or forward relation can give a tighter answer than its construction supports.

Reopen the construction when the input region, source assumptions or receiving operation changes. A new question about an intervention may need causal identification or a mechanism supplied by the subject practice, even if the old predictions remain accurate. A new request for explanation needs the relevant relations, not only the same output number. Trace the step the reader needs to explain. If the fit is your only ground for a proposed relation, try changing that relation while keeping the fitted responses fixed. For routing, two rules could match the fitted deliveries yet split demand differently when a channel fails. Derive the step from the replacement and what the reader already knows (C.2.8). Where the same fit permits a different conclusion, supply the missing grounds from the source and the operating practice (EXD) or leave the explanation open.

### MMP.17:5 - Archetypal Grounding

#### MMP.17:5.1 - Refine an interpolation only until it settles the comparison

A repeated calculation needs the response $r(x)$ of a costly reference model for $0\leq x\leq1$. The present question is whether $r(0.4)\leq0.3$. Available analysis of the reference model gives $|r''(x)|\leq2$. Take the available reference values as exact. They are $r(0)=0$ and $r(1)=1$.

The first surrogate is the line $\widehat r(x)=x$. For linear interpolation on an interval of width $h$, the curvature bound gives an error at most $2h^2/8$. With $h=1$, the response at $0.4$ is therefore enclosed by $0.4\pm0.25$. The enclosure crosses 0.3. Both answers really are possible with just the two endpoint values and this curvature bound. The responses $r(x)=x$ and $r(x)=x^2$ both satisfy those premises and give 0.4 and 0.16, respectively, at the requested input.

For a surrogate that will also be used at other inputs, query the reference model at $x=0.5$, obtaining $r(0.5)=0.25$, and use the two half-intervals. In the first half, $\widehat r(x)=0.5x$, so $\widehat r(0.4)=0.2$. The bound is now $2(0.5)^2/8=0.0625$, giving

$$
r(0.4)\in[0.1375,\thinspace 0.2625].
$$

The upper endpoint is below $0.3$. One added case and a specified interpolation rule settle the comparison under the curvature premise. The three values alone would not justify the bound.

Now the limit is $0.18$. The interpolation enclosure crosses it, but the three exact values and the curvature bound give a stronger answer. The chord from 0 to 1 gives 0.5 at the midpoint. The error there reaches the full downward allowance of 0.25 (§4.3). Try the lower curve from that proof, the chord minus the error bound at each input. Here it is $x-x(1-x)=x^2$. Put $g(x)=r(x)-x^2$. Since $g''(x)\leq0$, $g$ is concave. Its endpoint values are zero, so $g\geq0$ between them. It is also zero at the midpoint. Any strictly positive value to the left would put the chord from that point to the right endpoint above zero at the midpoint. A strictly positive value to the right gives the same contradiction using the left endpoint. Thus $r(x)=x^2$ throughout, and $r(0.4)=0.16$ meets the tighter limit without a further reference run.

If the supported curvature bound is instead $|r''|\leq5$, the same three exact readings permit both $r(x)=x^2$ and $r(x)=x^2+x(x-0.5)(x-1)$. The second has $r''(x)=6x-1$. At $0.4$ the two responses are $0.16$ and $0.184$. Now a sufficiently accurate reference evaluation at the requested input can distinguish the two threshold outcomes. If the supplied node values themselves have numerical error, carry their error bounds through the comparison before treating them as equalities.

These calculations establish agreement with the reference model under its stated smoothness and case-accuracy conditions. Whether that model's response represents the subject phenomenon remains a separate modeling question.

#### MMP.17:5.2 - Correct a cheap allocation model, then change its regime

A network model returns delivered quantities $q_1(d)$ and $q_2(d)$ through two channels for demand $2\leq d\leq4$. In the normal regime all demand is served, so $q_1+q_2=d$. A cheap approximation splits it equally: $L(d)=(d/2,d/2)$.

The source supplies $q(2)=(1.2,0.8)$ and $q(4)=(3,1)$. The first-channel discrepancies from $L$ are $0.2$ and $1$. Linear interpolation of that discrepancy gives

$$
\widehat d_1(d)=0.4d-0.6,\qquad
\widehat q_1(d)=0.9d-0.6,\qquad
\widehat q_2(d)=d-\widehat q_1(d).
$$

At demand $3$, the replacement returns $(2.1,0.9)$. It preserves total delivery and nonnegativity throughout the declared interval. Those properties follow from the construction; agreement between the cases has not yet been established.

The receiving question is whether the first delivery stays at or below $2.25$ at demand $3$. The provisional value $2.1$ is only $0.15$ below the limit, and there is no supported error bound for this interpolation. A source query at $3$ returns $(2.4,0.6)$, ruling out the proposed limit. That source answer completes the decision at demand $3$. If the recipient also needs a surrogate for later demands, include the first-channel discrepancy $2.4-1.5=0.9$ from the cheap equal split and interpolate separately over $[2,3]$ and $[3,4]$. The new surrogate matches all three cases and preserves the balance. Further-input accuracy remains an empirical question or requires a separate bound.

Now channel 2 becomes unavailable. The normal-regime fit does not describe this input. Suppose the changed source account states that channel 1 serves all demand up to $3$ units and any excess remains unserved. The needed output now includes unserved demand $u$:

$$
q_1=\min(d,3),\qquad q_2=0,\qquad u=d-q_1.
$$

At demand $4$, the result is $(3,0,1)$. The balance has become $q_1+q_2+u=d$. This branch follows from the newly supplied operating rule, not from extrapolating the normal-regime cases. Its formula is cheap enough to use. The caller can retain the normal-regime surrogate for its supported questions and use this formula for the stated unavailable-channel regime.

#### MMP.17:5.3 - Reuse stochastic cases when the requested response changes

A stochastic loss model returns either $0$ or $5$. Its source structure states that the probability $p(x)$ of loss $5$ is affine for $0\leq x\leq1$; the two endpoint probabilities are unknown. All 2,000 runs in the construction are independent: 1,000 runs give 100 losses of $5$ at $x=0$, and another 1,000 give 300 at $x=1$.

Fit the endpoint proportions and interpolate:

$$
\widehat p(x)=0.1+0.2x,\qquad
\widehat\mu(x)=5\widehat p(x)=0.5+x.
$$

The affine premise comes from the source structure, not from the two observed proportions. The mean surrogate is evaluable without rerunning the stochastic source.

At $x=0.5$, the estimated mean is $1$. A simple uncertainty calculation illustrates what must accompany that value. Each endpoint proportion has variance at most $1/(4{,}000)$. Independence gives variance at most $1/(8{,}000)$ for their average, an unbiased estimator of $p(0.5)$ under the affine premise. Chebyshev's inequality therefore gives coverage of at least 95% for a half-width of $0.05$ around that average. The resulting probability interval is $[0.15,0.25]$, and the corresponding mean interval is $[0.75,1.25]$. For a receiver using this 95% confidence procedure, the upper endpoint supports the mean-at-most-$1.4$ comparison; it is not a deterministic bound. MMP.13 permits sharper uncertainty calculations when the receiving use needs them.

The receiver now asks whether $\Pr(Y_{0.5}>4)\leq0.18$. The mean alone cannot answer: a constant loss of $1$ has the same mean but a different tail. Here the retained two-point support supplies the relation $\Pr(Y_x>4)=p(x)=\mu(x)/5$. Reuse the same cases and the probability surrogate; no new fit is needed. The interval $[0.15,0.25]$ crosses $0.18$, so this uncertainty result leaves the new comparison unresolved.

The interval concerns the fixed input $0.5$ under independent runs, the stated support and the affine probability law. It is not a simultaneous guarantee for all inputs, and it does not cover error in those source premises. A sharper inference, a useful bound, more runs or a qualified unresolved answer are different possible continuations; choose among them for the receiving question.

### MMP.17:6 - Bias-Annotation

Convenient source cases can overrepresent smooth central behavior and miss a boundary, rare response or minority regime. Begin with the receiving consequence, then check whether the construction and assessment expose it.

A family with a smooth uncertainty indicator can understate error where all its members share the same missing structure. Source comparisons outside the currently attractive region can reveal that failure. The indicator's numerical precision does not strengthen its grounds.

Construction cost can be hidden by reporting only evaluation speed. Compare the reuse expected in this work, including source queries and repair, before attributing a practical saving.

### MMP.17:7 - Conformance Checklist

Use these questions when relying on or passing on the replacement. The answers can remain in the model and its explanation.

| Check | Required content |
| --- | --- |
| Target | The source, selected responses, receiving operation and input region are recoverable. |
| Cases | Their obtaining conditions and any source-computation or sampling uncertainty fit the construction. |
| Construction | The representation and obtaining rule produce an evaluable replacement; justified coupled constraints are retained. |
| Consequential error | The error comparison addresses the receiving result and states whether its grounds are a bound, empirical comparison or statistical result. |
| Lost structure | A required derivative, dependence, regime or explanatory relation has not been inferred from value fit alone. |
| Continued use | The caller can identify unresolved queries and use the supported refinement, restriction or source return. |
| Effort | Construction and continued-use costs justify the substitution for the intended work. |

### MMP.17:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Declare success from small average error while a limit crossing is wrong. | Compare the response and error in the receiving operation, including the affected input region. |
| Treat an optimization objective as the constructed surrogate. | Supply the fitting procedure and the evaluator; inspect computational failure separately from inadequate cases or family. |
| Add cheap cases whose model misses the needed regime. | Examine the cheap-to-source discrepancy and compare correction with source-only construction at the same total effort. |
| Differentiate or invert a value surrogate without carrying its approximation. | Include the required operation in construction and error analysis, or keep the source for that operation. |
| Use the same cases repeatedly for tuning and claim untouched assessment. | Treat them as construction information and qualify the remaining further-use result. |
| Read a fitted interval as a guarantee against missing source structure. | Retain its conditions and return to source-model criticism or the subject account when those conditions change. |

### MMP.17:9 - Consequences

Selected responses can become cheap enough for repeated comparison, simulation or inference. Known constraints can remain usable even when most of the source calculation is replaced, and a local source return can resolve the few queries that remain difficult.

The saving comes with a narrower promise and construction cost. Different responses may need different replacements. A changed question can reuse a fitted response through a known relation, as in the tail-probability calculation in §5.3, or require a changed source account, as in the unavailable-channel example.

### MMP.17:10 - Architectural Rationale

The response and the receiver's operation are chosen before the representation because they determine which differences matter. Reconstructing an entire model can waste effort; reproducing only a convenient summary can remove what the next operation needs. Selecting $Q$ and $D$ specifies which responses the replacement must supply and where.

MMP.11 constructs families from known relations. MMP.17 adds the substitution question: which source responses to retain, which cases make their replacement informative, and where to refine or return when the replacement changes a receiving answer. CMP.7 and CMP.6 supply learning and computation when those are the chosen construction, while CMP.8 supplies numerical approximation control. The interpolation branch shows why a surrogate need not require a learner.

The source remains distinguishable from its replacement because a source call can repair approximation without repairing the model's account of the world. MMP.14 governs the latter discrepancy. Likewise, fast predictive use can coexist with a separate explanatory model; neither role earns the other's conclusions by sharing outputs.

### MMP.17:11 - SoTA-Echoing

The practice question is how to obtain a reusable response at lower total effort without losing what the receiver must do with it. The selected answer is a response-specific construction with informative cases, retained structure, and refinement or source return where the receiving consequence remains unresolved.

**Adaptive construction versus a fixed case budget.** [Winovich et al., *Active operator learning with predictive uncertainty quantification for partial differential equations*, v4 (2026), §§2 and 5](https://arxiv.org/html/2503.03178v4) compares uncertainty-guided construction with alternatives that differ in accuracy and training cost. **Adapt** this experimental line in :4.2 and :4.5: target informative queries while counting the guidance cost. Fixed distributed cases remain a serious alternative when guidance is unreliable or expensive. The PDE experiments establish neither general superiority nor error bounds at arbitrary inputs. Reopen the choice when consequential errors escape the indicator or the cost balance changes.

**Combined models versus a single replacement.** [Brunel et al., *A survey on multi-fidelity surrogates for simulators with functional outputs: unified framework and benchmark* (2025), §§3 and 6.6](https://arxiv.org/html/2408.17075v2) compares correction, mapping and fusion; its benchmark has no universal winner. **Adopt** paired correction in :4.3 and **adapt** the comparison in :4.5: retain the cheap model when its discrepancy is easier to represent than the whole response at comparable total effort. Interpolation or single-source construction can otherwise win. The functional-output results inform this branch, not the method's domain boundary. Lost features or weak correspondence reopen the choice.

**Structural restriction versus expressive universality.** [Kovachki, Lanthaler and Mhaskar, *Data Complexity Estimates for Operator Learning*, v2, introduction and main results](https://arxiv.org/html/2405.15992v2) supplies a theoretical counterweight to choosing an expressive learner first. Their general operator classes can require exponentially many examples, while more restricted approximation classes permit better rates under their assumptions. **Reject** expressive capacity as sufficient grounds for affordable construction; **adapt** the consequence in :4.1–:4.3 by reducing the target and using justified structure before expanding the learner. The results concern specified classes and access models, not the sample count for an arbitrary engineering model. Reopen the restriction when it excludes a consequential response.

For the scalar bounded case in :5.1, interpolation answers the needed comparison with one added case and a supplied curvature bound. An operator learner or statistical uncertainty model would add assumptions and construction work without improving that answer. For coupled outputs or large response families, the retained contemporary branches can instead justify their extra cost.

### MMP.17:12 - Relations

- **MMP.11** supplies families constrained by known relations; MMP.17 consumes them to reproduce selected source responses.
- **MMP.7 and MMP.13** supply the obtaining law and qualified inference for stochastic construction cases. **MMP.12** supplies ambiguity, stability and regularization when the replacement enters an inverse problem.
- **MMP.14** finds and repairs predictive discrepancies that can require a changed source model; a surrogate-to-source discrepancy can often be repaired within the present construction.
- **CMP.7, CMP.6 and CMP.8** supply, respectively, a learning rule with further-use conditions, iterative computation where needed, and numerical approximation or error propagation. Select the model response for the receiving calculation.
- **C.2.8 and EXD** distinguish recoverable structure and explanatory work from predictive agreement. **C.28.MR** supplies intervention consequences inside a stated causal model; agreement of surrogate outputs does not identify that model.
- **C.11 and C.11.CRC** compare worthwhile choices and contributions; **C.18** governs retention and Pareto-front claims; **G.5** declares a selected set when that is the needed result. **E.22 and E.23** frame and conduct improvement. MMP.17 supplies the candidate replacements and their response/error/cost consequences, not another portfolio or improvement method.

### MMP.17:End

## MMP.18 - Couple Models with Compatible Exchanges and Scales

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.18:1 - Problem frame

Use this pattern when the required answer combines models whose shared quantities, representations or scales differ. One model may return an average while another needs a distribution. Two simulations may exchange a flow at different times. Two statistical analyses may reuse the same prior or observations.

Begin at one exchange that affects the answer. To find one, trace the quantities in the required result back to the models that supply them (§4.1). Identify what the supplying model returns, what the receiving model uses it to mean, and the relation needed to connect them. A matching variable name or software interface leaves that relation to be constructed.

The result is a joint formulation: component models with their shared quantities, interface relations and the assumptions needed to use their combined answer. It may expose a missing closure, incompatible conditions or a dependency that an available simulator cannot realize. The first useful result can be that obstruction, or a restricted coupled answer sufficient for the work.

This is mathematical coupling across models. A.3.3.TR supplies joint relations and change rules; MMP.10 supplies their constraint formulation. The additional work here constructs exchanges between representations, preserves the quantities the use depends on, and accounts for shared information. Subject methods supply the meaning and applicability of those exchanges.

The reader needs the mathematics used by the components and their connection. Algebra suffices for the first coupling steps; time-dependent, spatial or probabilistic branches require the corresponding integration, mapping or probability knowledge. A collaborator can construct the mathematics from supplied models and a recoverable subject question.

Use an adequate joint model directly. Merely keeping several alternative models in a portfolio does not require coupling them into one model. Use portfolio and improvement methods when the alternatives serve complementary questions without exchanging modeled quantities or information.

### MMP.18:2 - Problem

Locally useful models can give an unusable combination. An exchange may be counted twice or disappear between different time steps. Components may share an unknown while their combined calculation treats its values as independent. An average may conceal a variation needed by a nonlinear response. A sequential software call may insert a delay into relations intended to hold together.

The difficulty is to construct the joint model without silently changing what the components mean or the answer they are meant to support. Compatibility at the interface and adequacy in the subject remain separate questions.

### MMP.18:3 - Forces

| Force | Tension |
| --- | --- |
| Reuse and joint meaning | Existing components save work but may describe their common quantity differently. |
| Local accuracy and combined behavior | Accurate component calculations can lose a balance or destabilize feedback through their exchange. |
| Different scales and required detail | A coarse result can omit the variation, timing or dependence another component needs. |
| Separate uncertainty and common information | Independent treatment can count shared evidence twice or remove correlation. |
| One joint solve and separate execution | Separate solvers retain existing tools but introduce exchange approximations and synchronization work. |
| More coupling and sufficient use | Recovering every interaction can cost more than the question warrants. |

### MMP.18:4 - Solution

Choose the combined answer. Recover the meaning and conditions of each consequential exchange. Construct interface relations that preserve what the receiving use needs, then impose them with the component models. Obtain and interpret a joint result, distinguishing a formulation defect from an approximation in its computation. Reopen only the exchange or component whose changed assumption affects that result.

#### MMP.18:4.1 - Identify what the models share and what they exchange

Start from the required result and trace which component supplies each quantity it uses. Recover the quantity's referent, unit and reference point, as well as any time interval, spatial region or probability conditioning that changes its meaning. Choose the component boundary from that use. Try varying the organization of the parts while keeping their local outputs fixed. Could a route, shared input or timing relation change the whole result? If so, include that relation. A model that supplies an input to another can describe the same physical system from a different viewpoint. The exchange of model results alone establishes no physical part–whole relation.

Distinguish a shared quantity from a transferred result. If both models describe the same unknown offset, retain one common offset or a justified relation between their coordinates. If one supplies an estimated offset to the other, specify whether the receiving calculation uses its uncertainty or only an approximation by a point value.

Locate overlapping subject effects. If both component laws already include the same interaction, composing them may count it twice. Decide from the subject model which contribution is being retained and which is a second description of it. A.3.3.TR and C.29.BB supply the resulting joint change and balance relations.

Also recover the operating conditions. A component calibrated for one boundary condition may cease to apply when connected to a responsive neighbor. Replacing a supplied input by another model's output can therefore require a changed component law, even when the variable types match.

#### MMP.18:4.2 - Construct the interface relation

Follow one event or state through both descriptions. Express what each reports from the same underlying quantities, allowing for any delay, loss or conversion between the events they concern. Vary the permitted circumstances to derive which reported values can occur together. A deterministic map is appropriate when the supplied result determines the needed input. Use a broader relation or conditional law when several inputs remain possible.

For a conversion, translate the quantity and its reference point. For an aggregate, state the operation over the specified region or interval. For example, an amount over [t0,t1] is the integral of a rate over that interval; a rate at t0 alone determines that amount only under an additional evolution assumption.

Let x range over values expressed by the supplying model and y over those used by the receiving model. A relation H(x,y) states the compatible pairs. A.3.3.TR supplies composition with other relations, and MMP.10 expresses the joint possibilities. MATH.18 helps determine which operations and consequences the interpretation preserves. Equality of numerical values is one possible relation, not the default.

Derive the property the map must preserve. For amounts at locations, a linear map b=W\*a preserves their total for every a when every column of W sums to one. For values of an intensive field, a map preserving a constant field instead has every row sum to one. If amounts must remain nonnegative, nonnegative weights are an additional sufficient condition. To see which sums matter, put one unit in one source cell. The delivered amounts form the corresponding column. For a uniform field put one in every source cell. Each target value is then its row sum. Choose the map for the required result.

Can one matrix do both on the same numerical entries? If all its columns sum to one, adding up its entries gives the number of source cells. If all its rows sum to one, it gives the number of target cells. With different cell counts these requirements conflict. Is the work asking you to preserve total amount and a constant density? Represent the amount in each cell by its density times its positive volume. Then it is the sum of those amounts that must be preserved. For two partitions of the same region, assume uniform density within each source cell. Send the cell’s amount in proportion to its volume of overlap with each target cell. This distributes its entire amount once. Divide the amount received by each target cell by its volume. A uniform density then gives the same density in every target cell.

#### MMP.18:4.3 - Restore what the receiving scale needs

Apply the receiving operation to the proposed supplied description. If the result still depends on discarded detail, identify that dependency before choosing a closure.

For example, a component supplies only the mean of x over a region, while a neighboring response requires the mean of x^2. The missing contribution is the variance:

~~~
mean(x^2) = mean(x)^2 + variance(x).
~~~

Two fields with the same mean can therefore yield different received responses. Supplying the squared mean silently sets the variance to zero. Retain the needed statistic, obtain it from the finer model, supply a justified closure or return bounds sufficient for the question. MMP.9 derives reduced evolution and closures; MMP.17 constructs a surrogate when that is the chosen supplier.

A time-scale change can create memory. An interval average need not determine a response at an intermediate instant. A rapidly changing component can also leave an accumulated effect after its local state has relaxed. Recover the information needed by the receiving answer instead of assuming that a small or fast component has no relevant contribution.

Use a coupled approximation only within the conditions supporting it. If feedback drives a surrogate or closure into a different regime, revise that contribution or return to a suitable supplier. Good behavior on isolated component inputs does not establish behavior on inputs generated by the coupled system.

#### MMP.18:4.4 - Impose the joint conditions before choosing execution order

Combine the component relations and interface conditions for the same modeled situation. Shared boundary values and initial conditions must satisfy that joint formulation. Redundant equations can express a useful invariant; contradictory equations expose incompatible assumptions or a failed identification of the shared quantities.

Compare the jointly attainable outcomes with the outcomes allowed by the proposed simplification. Computing each range separately can admit combinations that no common state permits. In the two-buffer account in MMP.Reference:4.1, each amount after two cycles can lie between zero and 6.4, yet their sum is exactly 6.4. Treating the two ranges as independent would admit a total of 12.8 and lose the guarantee that 7 free units suffice when the receiver retains the entire transfer. Such an enlarged range can still give a sufficient upper bound. To claim an overload is possible, exhibit an attainable joint case or give an argument establishing one.

Feedback can require a joint solve. Suppose the selected same-instant relations are x=1+y and y=x/2. Substitution gives x=2 and y=1. Starting from y=0 and calling the first model once, then the second, returns x=1 and y=0.5; those values fail x=1+y. That call order is only one unfinished computation of the joint relation.

Choose between a common solve and separate interacting computations from the available capabilities and error needed by the answer. For time-dependent components, specify which inputs are held, interpolated or extrapolated between communication times, how events are synchronized, and whether a proposed step can be repeated. These choices describe the computation. To attribute a delay or sampling pattern to the subject, give its basis there or state it as a subject assumption.

Compare the obtained exchange against the joint conditions and the required result. A residual can reveal a mismatch. Turning a small residual into an error bound needs the relevant conditioning or stability argument; CMP.8 supplies that approximate-computation work. CMP.14 supplies interaction between computations. More iterations cannot repair an incompatible physical or statistical premise.

#### MMP.18:4.5 - Combine uncertainty without duplicating information

When components are probabilistic, identify the joint event or quantity the recipient needs. Construct enough of the dependence between shared and component-specific quantities to obtain or bound it. Marginals determine the sum of expectations for integrable contributions regardless of their dependence. A probability that both exceed their limits can depend on their joint law. Use a supported mechanism, conditional law or bound for the dependence that matters. For finite possibilities, place one weight on each jointly possible combination. Sum over combinations to recover each given marginal, then bound the total weight of combinations in the event of interest, such as both quantities exceeding their limits (MMP.19:4.5).

For components sharing z, one possible factorization is:

~~~
p(z,u1,u2) = p(z) * p(u1 | z) * p(u2 | z).
~~~

It assumes conditional independence of u1 and u2 given z. If independence is unavailable, use a joint conditional law where the calculation needs it. For a given pair of observed outcomes, the relative likelihoods may suffice. Bounds on them can already settle a decision. A common random quantity is sampled or integrated once as that same quantity; two independent draws would describe a different model.

For two analyses using the same positive prior pi(z) and conditionally independent data D1,D2, their posteriors satisfy q1(z) proportional to pi(z)\*L1(z) and q2(z) proportional to pi(z)\*L2(z). The combined posterior is proportional to q1(z)\*q2(z)/pi(z) on the common prior support. Use this posterior only if the product after division has a finite, positive integral. Zero calls for reviewing the data and their assumed joint law. Multiplication without the division counts the prior twice.

Trace each analysis back through copies and summaries to the original readings or events. Check their identities and acquisition times to find shared observations, then locate their contributions to each likelihood. Dividing out a prior does not remove a duplicated observation. If component priors disagree, selecting a common prior or a pooling rule changes the model and needs a stated basis. MMP.7 supplies the record law and MMP.13 the resulting inference; a computational sampler obtains values from that law.

A point estimate can suffice for the receiving use. To replace a distribution by a point, establish that the omitted uncertainty does not alter the required result at its chosen tolerance. Keep a consequential dependence when a nonlinear operation or tail probability needs it.

#### MMP.18:4.6 - Return the coupled result and localize a failure

Return the combined formulation with the exchanged quantities and assumptions needed to reproduce the required result. Use the recipient’s units, reference points and rules for interpreting the exchanges (§§4.1–4.3) to derive what follows in their work. Carry through any approximation or unresolved contribution that changes that conclusion.

Check the consequence at the scope of the claim. An interval balance gives the net transfer. For a question about the first time a level was reached, apply the time laws already available to the receiver. First check that at least one history fits the joint conditions. On each such history find the times of attainment. They may be absent or have no earliest member. An exact time is warranted if every history first reaches the level at that time. A guarantee of reaching it by a deadline needs only that every history reaches it by then. A joint posterior likewise accounts for the supplied data under its dependence assumptions. Using it for a particular physical process requires grounds for those assumptions in that process.

If a result fails, locate whether the problem lies in the quantity identification, map, closure, component law, dependence or computation. Repair that contribution and its affected consumers. For a physical question, B.5.MPC.R coordinates a change crossing the physical, mathematical and computational accounts.

Stop with the sufficient coupled answer or the missing contribution that prevents it. C.11.DUA governs whether obtaining that contribution is preferable to a restricted answer or a different method.

### MMP.18:5 - Archetypal Grounding

These constructed cases keep the model assumptions visible so that the reader can change the exchange and recompute its consequence.

#### MMP.18:5.1 - Preserve a transfer across different time resolutions

Two components model stores A and B. Material flows from A to B with the supplied rate q(t)=k\*t, where t is time since the interval's start and k=1 unit per minute squared. The stores have enough material and capacity for the stipulated transfer over T=1 minute. Initially A=10 units and B=0.

The donor computes the interval amount:

~~~
Q = integral from 0 to T of k*t dt = k*T^2/2 = 0.5 units.
A(T) = 10 - 0.5 = 9.5 units.
~~~

The receiving simulator takes the initial rate q(0)=0 and holds it throughout the minute. It obtains B(T)=0. The combined stores now total 9.5 units, although the model contains no external removal.

The error is in the exchange. Both components must use the same transferred amount over the same interval. Sending Q=0.5 units and applying A(T)=10-Q, B(T)=Q gives a total of 10 units. C.29.BB supplies the balance; this construction makes the exchange between the two component representations satisfy it.

Now change the requested result: when does B first reach 0.125 units? Under the supplied continuous rate, B(t)=k\*t\^2/2, so it reaches the threshold at t=0.5 minutes. A receiver that inserts the entire amount only at T=1 minute reports a different crossing time despite preserving the final balance.

The receiver can reconstruct the crossing from the same transmitted amount Q when it knows that the rate is proportional to elapsed time on this interval. With zero initial receiving stock and duration T, the cumulative stock is Q(t/T)². Knowing Q fixes the coefficient even if the sender did not transmit k. If all the receiver knows is that the stock grows continuously from 0 to 0.5 in one minute with zero initial rate, both 0.5t² and 0.5t³ fit, with t in minutes. They first reach 0.125 at 0.5 minutes and about 0.630 minutes respectively. Continuity guarantees that the level was reached by the end. An exact crossing time needs a justified time law or a record that distinguishes the remaining times. For an actual transfer, establish that the law or record applies to that run.

A nonlinear receiver can likewise need more than an averaged input. Suppose two equally weighted fine cells supply x values (0,2), and the receiver requires the average of x^2. The mean input is 1, but the required response is (0+4)/2=2. Sending only the mean and squaring it gives 1. Supplying variance 1 restores 1^2+1=2; a justified closure could supply the same missing contribution in a larger model.

#### MMP.18:5.2 - Join two analyses without counting their prior twice

Two analyses concern the same binary condition z. Both start from P(z=1)=0.2 and P(z=0)=0.8. Each has one positive observation with the supplied law:

~~~
P(positive | z=1) = 0.75
P(positive | z=0) = 0.25.
~~~

The two observations are distinct and conditionally independent given z. Each separate posterior gives:

~~~
P(z=1 | one positive) = (0.2*0.75)/(0.2*0.75 + 0.8*0.25) = 3/7.
~~~

Multiplying the two posterior mass functions and normalizing gives 9/(9+16)=9/25=0.36. This has counted the shared prior twice.

Construct the joint model from one prior and the two likelihood factors:

~~~
P(z=1 | two positives)
 = (0.2*0.75^2)/(0.2*0.75^2 + 0.8*0.25^2)
 = 9/13, approximately 0.692.
~~~

The same result is recoverable from the separate posteriors by dividing their product by the common prior before normalizing. That operation preserves their intended contributions under the supplied conditional independence.

Now discover that the two reports contain the same observation, copied into two analyses. There is only one likelihood factor. The correct result under the original observation model is again 3/7; the 9/13 calculation is no longer supported. For two distinct reports with unknown dependence, let a and b be the probabilities that both are positive given z=1 and z=0, respectively. For the observed pair the posterior is `a/(a+4b)`. With each positive marginal equal to 3/4 when z=1, at least 1/2 and at most 3/4 of the probability can lie in their intersection. For the two 1/4 marginals when z=0 the intersection can range from 0 to 1/4. Thus the posterior can range from 1/3 to 1. To attain the whole interval, take disjoint negative events when z=1, giving a=1/2, and vary the overlap of the positive events when z=0 from 1/4 down to zero. Even without a point estimate, a decision requiring at least 1/3 is supported under these assumptions.

The exchange therefore includes the identity and dependence of the contributing information, not just two numbers labeled “probability.” In a method assessment, the same problem appears when two models of performance use overlapping case records.

### MMP.18:6 - Bias-Annotation

Coupling is often presented through physical simulations, which can suggest that every interface carries a conserved flow. Statistical components instead require coherent shared distributions and dependence. Both cases need an explicit relation between components; the relation's governing property comes from the modeled quantity.

The examples use small equations with known solutions. A large coupled formulation may be well defined but expensive to compute, or locally accurate but poor for the receiving use. Preserve that distinction when choosing a simpler interface or component.

### MMP.18:7 - Conformance Checklist

The coupled construction supports its stated use when:

- the receiving question determines which component contributions, connections and joint conditions are needed. The answer returns to the subject under the correspondence or bound that supports its use;
- shared quantities retain their subject meanings and relevant units, reference points and conditions;
- each consequential exchange has a relation that connects what is supplied to what is used;
- aggregation or scale change retains, obtains or bounds the information the receiving operation needs;
- jointly applicable component and interface conditions hold for the claimed solution;
- computational exchange approximations are distinguished from delays or events in the subject;
- shared uncertainty and evidence have the dependence and multiplicity asserted by the joint model;
- the result retains a consequential limit and a usable return to the contribution that failed.

These conditions recognize the coupled model. Establishing its subject applicability or a numerical error guarantee needs the corresponding subject or computational argument when the use requires it.

### MMP.18:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Failure | Repair |
| --- | --- | --- |
| Connect equal names as equal quantities | Different intervals, references or populations become silently identified | Follow the same event or state through both models. Derive which reported values can occur together as the circumstances vary (§4.2) |
| Use an interpolation because the tool offers it | A total or constant field may be altered | Derive the preservation condition from the receiving use |
| Pass an average into an arbitrary nonlinear operation | Retained means may allow different responses | Vary what the mean leaves open (§4.3). Use a sufficient bound or obtain the missing contribution from the finer model or a justified closure |
| Treat software call order as the subject law | Inserts a delay or leaves same-instant relations unsatisfied | Formulate the joint conditions, then choose their computation |
| Infer a trajectory from the final balance alone | Different time courses can give the same balance | Use any supported time law with the balance. Vary the remaining histories and compare what each establishes about the requested event or time (§4.6). |
| Multiply fitted component distributions | Can duplicate a prior or shared records | Recover and combine the actual likelihood and dependence contributions |
| Reuse an isolated closure under changed feedback | The coupled system can leave the closure's supported regime | Revise its supply conditions or use a suitable richer component |

### MMP.18:9 - Consequences

A component can be replaced without rebuilding the entire model when its replacement supplies the same required exchange under the same conditions. MATH.18 gives the mathematical comparison; the present method identifies what the neighboring models require.

Coupling may reveal that a previously useful component is insufficient or incompatible. The resulting repair can add a shared state, a closure or a joint solve. It can also remove unnecessary detail when the receiving answer depends only on an aggregate already preserved.

For working methods, this helps model the interaction of distinct procedures: a scheduling account may consume a resource or duration distribution supplied elsewhere. The coupling explains that mathematical dependence. If the mathematics suggests a different working rule, use MMP.22 to construct it and C.32.MWA.PP to account for how it can be performed and supported in practice.

### MMP.18:10 - Architectural Rationale

The general relation-composition method supplies the way to impose conditions together. Model coupling adds the construction needed when those conditions use different representations, scales or overlapping information. It makes the supplier's result usable by the receiver.

A separate interface relation keeps three possible repairs distinguishable: change a component, change how its contribution is represented, or change the computation of their joint conditions. Without that distinction, solver adjustments can conceal a subject-model error, while a harmless numerical approximation can provoke an unnecessary redesign of the subject account.

Conservation and probabilistic coherence are different preservation questions. Both require a relation that preserves what the receiving model needs. The appropriate mathematics remains with its governing pattern or specialist method.

### MMP.18:11 - SoTA-Echoing

**Interoperable components still need a coupling construction.** The Modelica Association's *Functional Mock-up Interface* 3.0.2, §§3–4, distinguishes exchanging model equations from co-simulation and leaves the coordinating solver to the importer. This supports :4.4: an interface format does not select the numerical interaction or establish its error. Reusing existing simulators remains valuable when their exchange capabilities support the required result; a joint solve is the alternative when independently advanced components do not. [Specification](https://fmi-standard.org/docs/3.0.2/).

**Choose a map by what it preserves.** The current preCICE documentation, “Mapping configuration,” distinguishes sum-preserving maps, constant-field interpolation and weighted integral preservation. The adopted move in :4.2 is to derive the required map property from the exchanged quantity. The documentation gives specialized algorithms for mesh data. A cheap nearest-neighbor map can suffice when its error and preserved quantities fit the use. [Source](https://precice.org/configuration-mapping).

**Combining Bayesian models through a common unknown calls for a coherent joint distribution.** Goudie and colleagues, *Joining and splitting models with Markov melding* (2019; arXiv v3), §3, constructs combinations through shared variables and addresses inconsistent marginal priors. This supplies a serious alternative to informal transfer of fitted summaries. The simple common-prior case in :4.5 and :5.2 is adopted here; more general pooling requires its additional assumptions. [Read version](https://arxiv.org/html/1607.06779v3). Manderson and Goudie, *Combining chains of Bayesian models with Markov melding* (2023), extends the construction to distinct shared quantities along a chain while retaining their dependence. That extension matters when one shared variable cannot represent all interfaces; an arbitrary network or dependent evidence still requires its own joint construction. [Source](https://arxiv.org/html/2111.11566v2).

**Scale interfaces can need learned or derived closures.** Sanderse and colleagues, *Scientific machine learning for closure models in multiscale problems: a review* (2024), §2, locates the missing contribution when reduction and evolution do not commute. That result supports :4.3's return to MMP.9 or a suitable surrogate. A learned closure is one candidate alongside derived memory, retained state and sufficient bounds; its isolated fit does not settle its coupled use. [Source](https://arxiv.org/html/2403.02913v2).

Revisit the coupling when a component, exchange representation, shared data, scale or receiving result changes. A new numerical or learned method is useful when it improves that same coupling under its applicability conditions and available resources.

### MMP.18:12 - Relations


- **A.3.3.TR** constructs joint change rules and **A.3.3.PI** tests whether retained information suffices for the needed continuation.
- **C.29.1** transfers a result between mathematical accounts. **C.29.BB** constructs a balance whose exchange this pattern may need to preserve.
- **MATH.18** compares mathematical accounts and the consequences their interpretations carry.
- **MMP.10** formulates constraints on the combined possibilities; **MMP.9** derives reduced evolution and closures.
- **MMP.7** supplies the observation law and **MMP.13** the inference under the combined probabilistic assumptions. **MMP.14** investigates a failed model prediction.
- **MMP.17** constructs a surrogate for a needed contribution. Its approximation conditions remain relevant inside the coupling.
- **[MMP.20](#mmp20---obtain-a-computable-continuation-when-physical-constraints-change)** obtains a consistent continuation when the active constraints of the composed physical model change, including a restart derived from its history and impact law.
- **CMP.8** controls numerical approximation, while **CMP.14** constructs interactions between computations. These obtain a result from the formulation rather than supplying its subject meaning.
- **PHY.5** selects effective physical descriptions by scales and couplings; **PHY.6** supplies physical evolution from balances and response laws.
- **B.5.MPC.R** coordinates repairs across physical, mathematical and computational accounts when the receiving question is physical; **C.11.DUA** compares further coupling work with an adequate restricted answer.
- **MMP.21** compares arrangements using the coupled model; **MMP.22** constructs a working-rule candidate from a mathematical transformation. **C.32.MWA.PP** receives the practical conditions, and **B.1.5.CM** judges a claimed Method whole.

### MMP.18:End

## MMP.20 - Obtain a Computable Continuation When Physical Constraints Change

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative within the stated use

### MMP.20:1 - Problem frame

**Use this when** component equations describe a physical system in several modes, but changing the active constraints leaves the next computation undefined, inconsistent or dependent on an unexplained reset. A diode starts conducting, a loose rope becomes taut, or two rotating shafts engage. The task is to obtain the next admissible state and the equations that can evolve it.

The mathematical object is a physical model whose active differential and algebraic equations change with the mode. A differential-algebraic equation system (DAE) combines evolution laws with constraints that must hold at the same time. Here the working question is how that model can continue through a change of constraints.

The result is a conditional continuation: a processed system for each used mode, a restart relation tied to the preceding state, and the conditions under which integration may resume. A missing impact law or a contradictory switch can instead be the useful result. A model with a justified reset and suitable numerical realization can be used directly.

The reader needs the component laws, elementary differential equations, differentiation of constraints and linear algebra. The worked cases below need only small systems. Larger models need symbolic structural analysis and suitable numerical solvers. Obtain the structural analysis and numerical continuation from a capable contributor or tool where needed. Establish which physical assumptions and requested outputs are given, which the commission leaves you to choose and whose evidence or decision is needed for a remaining question. A restart calculated under a supplied impact law gives a consequence of that law. Choosing the law for the actual contact takes further grounds.

### MMP.20:2 - Problem

Joining the component equations can determine motion in each mode while leaving the transition between them undefined. A velocity inherited from free flight can violate the tangency required by a newly taut rope. Finding a point that satisfies the new equations then leaves a further question: is it the state produced by the preceding motion and the specified impact?

A consistent initializer can solve the new constraints while changing quantities that the physical transition must preserve. Conversely, imposing continuity on every stored variable can make an admissible impulse impossible. The missing construction connects the previous trajectory, the active physical laws and the new consistency conditions before numerical evolution resumes.

### MMP.20:3 - Forces

| Force | Consequence for the construction |
| --- | --- |
| Component equations are reusable, but their dependencies change with the mode. | Recover constraints and solvable unknowns for the active equation set. |
| The old trajectory fixes event data; the new mode imposes additional conditions. | Separate inherited values from variables the restart may determine. |
| A short physical interaction can have a finite integrated effect. | Preserve impulse balance while taking the event-duration limit. |
| A numerical state must be both determined and physically admissible. | Check the actual equations and mode inequalities as well as their structural matching. |
| An ideal constraint can admit several impact laws. | State the physical choice or return the missing specification. |

### MMP.20:4 - Solution

Start at one such event. Write the equations active before it, the equations intended to hold afterwards, and the values fixed by the preceding trajectory. Try those values in the new mode's consistency conditions. A failed condition locates the restart problem.

Use an existing justified restart when it supplies the needed continuation. Otherwise perform the following construction on the affected modes. The small cases in :5 show both a continuous restart and an impulse derived from the event equations.

#### MMP.20:4.1 - Compose equations and recover the constraints on a start

Write component laws and connection balances together, retaining their units and sign conventions. Distinguish equations common to the modes from equations activated by a mode. A mode is a selected set of equations and inequalities over an interval. The choice of that set does not choose an order in which to calculate its variables.

For an active DAE, F(z,z_dot,t)=0, identify the highest derivative of each variable appearing in each equation. An equation–variable incidence graph can expose a missing determination or an overconstrained subsystem. When a constraint must hold throughout an interval, differentiate it to obtain the additional relations needed to solve for the leading derivatives and algebraic variables. Keep the undifferentiated and lower derivative constraints as conditions on a consistent start.

For example, a mass m>0 on a taut rope of length L has position q=(x,y) and velocity v. With downward gravitational acceleration g, its equations are

~~~
q_ddot + lambda*q + (0,g) = 0,
q·q = L^2.
~~~

Here lambda is a force coefficient: the tension magnitude is m\*L\*lambda on the circle. Differentiating the circle constraint within the taut mode gives q·v=0, then v·v+q·q_ddot=0. Substitution yields lambda=(v·v-g\*y)/L\^2. The position and tangency conditions constrain initialization; the last equation determines the coefficient used in the acceleration. Require L>0 and lambda≥0 for a rope that can pull but cannot push.

Differentiation applies on the smooth segment. Differentiating a position constraint across an impact while silently assuming continuous velocity would remove the very jump that needs explanation.

For larger DAEs, the Sigma or Pantelides methods organize this index reduction. They use equation–variable incidence and derivative orders to select differentiations and solution blocks. Obtain the transformed equations, consistency conditions and reconstruction of requested outputs from the implementation. An equation count or a perfect matching alone cannot establish solvability at the parameter values in the case: the equations a+b=1 and 2a+2b=2 have a perfect structural matching but a singular numerical Jacobian.

A cold initializer chooses values satisfying the initial specification and these constraints. A hot restart additionally has to respect the preceding trajectory and the physical effects concentrated at the event. Replacing a physical initial value is a model change; replacing a numerical starting guess is part of solving the same model.

#### MMP.20:4.2 - Preserve the preceding state while constructing the event

Substitute the trajectory of the current mode into each enabling condition. Check initial activation, the required direction and which conditions can hold first. For a continuous strictly monotone event function with opposite signs at the ends of an interval, a unique zero lies inside. If you can decide the sign at each midpoint, halve the interval, keeping the part that brackets the zero until the required time accuracy is reached or an exact zero is found. With arbitrarily refinable error bounds alone, the sign test can stall at zero. Instead evaluate at both points dividing the time interval into thirds. Refine both bounds until one excludes zero. Under strict monotonicity at most one point can be a zero, so at least one bound will exclude zero. Its sign lets you discard at least one third while keeping the event inside (MATH.21 §4.2). If the error cannot be reduced far enough, retain the unresolved time range. To use it as the first event, exclude earlier activations of this or any competing condition. Equal endpoint signs alone can hide a contact or several crossings. Overlapping time bounds can leave the order open. Refine them, apply the rule for established simultaneous events or carry forward the orders still possible.

At the event retain a copy of the preceding values. Recover any equality implied by the event, such as q·q=L^2 when the rope first reaches full extension. A time command to tighten a rope does not imply that equality.

Derive continuity from the balances. With bounded current, charge is continuous. With fixed positive capacitance, so is the voltage. An impulse of current can change both. Similarly bounded net force preserves continuity of momentum and, for fixed positive mass, of velocity. A force impulse can change them.

If the inherited values satisfy the new consistency conditions, solve for the new algebraic variables and derivatives and check the new mode's inequalities. This can produce a continuous restart even when some algebraic readouts jump. If inherited values conflict with a newly imposed constraint, preserve the common physical balances and construct the effect needed at the event. A numerical projection onto the new constraint set is suitable only when that projection follows from the specified physical transition.

#### MMP.20:4.3 - Construct and rescale a mode-change array when an impulse is needed

The method in [Benveniste et al., v1, §§2–7](https://arxiv.org/abs/2512.10580v1) uses a small formal interval epsilon to relate derivatives to successive values, for example v_dot=(v_next-v)/epsilon. Combine finitely many shifted copies of the new mode's equations and their necessary differentiated constraints. Add these Euler identities. This finite system is a mode-change array; it is used to derive an event relation, not to select the eventual integration step size.

Values determined by the previous mode are data. Event equalities involving only those data can be removed from the unknown solve when their validity follows from the guard and previous smooth trajectory. Record that reason: an inconvenient equation with a small residual is not automatically such a fact.

The array must retain the dynamics common to the two modes and all the new mode's equations at its final instant, including the consistency conditions and the equations for leading derivatives. Some new constraints that conflict with the inherited state may be postponed at earlier instants of the array. This is the constrained construction in the source, not permission to delete whichever equation prevents a solve. Match the dependent variables to equations while retaining all equations required to be active. A structurally underdetermined part identifies values still lacking a determining relation.

Start with a balance across the event. A finite nonzero change over epsilon in a single Euler step needs a rate of order 1/epsilon. Follow that term through the coupled equations to find which others must balance it (§5.2). For a general array find the orders of the potentially impulsive quantities as follows. If z grows as epsilon\^(-mu), replace it by z_bar=epsilon\^mu\*z and scale its equations accordingly. The source solves conditions that preserve a matched term of maximal order in each equation; for the linear occurrences of impulsive quantities these reduce to difference constraints on the offsets. Its general procedure also chooses bounded array heights and diagnoses underdetermined portions.

A usable result needs finite offsets, finite restart variables, and enough array values to express the scaled quantities without introducing an unavailable later value. A nonlinear function of an impulsive variable can defeat this construction. Failure of that test is a limitation of the proposed restart construction; further physical specification or another mathematical treatment may be needed.

After scaling, set epsilon to zero. Solve the remaining restart equations using the preceding values as inputs. Check existence, local uniqueness and conditioning for the given data, the new consistency constraints, conserved quantities and the physical inequalities. Local uniqueness does not exclude other branches. For a single restart exclude them or apply an established physical selection law. Otherwise keep the alternatives or use a conclusion common to them. Reconstruct the new mode's algebraic values and leading derivatives. Resolve further immediate events before advancing time. If a mode requires a negative rope tension or a negative conducting diode current, it is not the admissible continuation.

For automatic processing of a larger array, the cited paper supplies the construction in §5, the rescaling problem and goodness conditions in §6, and the bounded-height and offset results in §7. The derivation below makes the limit construction explicit for one small model. It assumes an outward crossing and a specified following interval. Grazing contact, simultaneous impacts and an accumulating sequence of events require further event semantics and analysis.

#### MMP.20:4.4 - Choose and use a sufficient realization

Choose support for the question about the composition. Incompatible constraints that must hold on the same connection can rule out a consistent initial state regardless of the number of other components. To predict a particular transition, use hand reduction or a tool that supports the selected mode equations, event location and restart semantics. To determine how a configured implementation actually handles that transition, exercise it or use an existing record that establishes its behaviour there.

[Modelica's reinit operator](https://specification.modelica.org/master/equations.html#reinit), as described in its development specification, applies a supplied state reset at an event. [ModelingToolkit's event API](https://docs.sciml.ai/ModelingToolkit/dev/API/model_building/#Event-handling) provides event effects and DAE reinitialization options. These are ways to execute and reconcile a specified update; the cited API descriptions do not establish that they derive the impulse law above from every multimode DAE. When computing a reset in a callback, preserve the pre-event values before updating any component, then solve the new algebraic conditions.

If an instantaneous idealization is unsuitable, model a finite contact duration, compliant rope or nonideal diode. That changes the physical or mathematical model and can introduce stiffness. Compare the answer needed at the receiving time scale as the added parameters vary. For a real contact, compare the predicted departures with evidence from the same type of contact under comparable approach conditions. For instance, motion back into the circle would challenge the proposed taut continuation (§5.3). Without grounds to choose, retain conditional predictions. Reducing a solver's step alone does not supply the omitted contact law.

What could change the proposed continuation? Examine the relevant equation and constraint residuals, signs that admit the mode, conserved or dissipated quantities, event location and numerical sensitivity. When admissibility must hold between computed points, try bounding the quantity that enables a change of mode using the segment solution (§5.1) or a balance that holds throughout the segment (§5.2). Where the bound leaves a change possible, return to event location (§4.2). Structural regularity and numerical solvability for the given data answer different questions.

**How accurate does the trajectory have to be?** Identify the decision it supports. Can the system stay in this mode until the next observation? A balance may settle that without an accurate final position. To report that position within a tolerance, include uncertainty in the event time and restart state. Two integrations can start from the same wrong state and agree.

For a segment reduced to `x′ = f(t,x)`, one way to bound the error is to put the computed motion back into the equation. Compare at the same times, in a common scale for the state components. Take an interval of length h on which this mode applies. Join the computed states by a continuous, piecewise smooth curve z. Bound the discrepancy `‖z′ − f(t,z)‖` by R throughout each smooth piece. For a straight join use its constant slope and bound the rates the equation gives along the join. Suppose changing the state by distance d at a fixed time changes f by at most Ld throughout a region known to contain both motions. Over a convex region an upper bound on the operator norm of the Jacobian of f with respect to the state gives such an L by integration along the straight line between states.

On any closed interval from the start over which both motions stay continuous in this mode, let E be their greatest distance and e a bound at the start. Their rates differ by at most `R + LE`. Integrating up to any point gives `E ≤ e + h(R + LE)`. When `hL < 1`, the error throughout is at most `(e + hR)/(1 − hL)`. Carry that bound to the next interval. Subdivide if needed. Include rounding in the bounds ([CMP.8 §§4.3–4.5](https://fpf.tools/CMP.8:4.3)). If a switch is in doubt, apply the argument only up to the first possible event and return to §4.2. A bound that rules out that event protects the whole interval.

**How do we carry the error through a switch?** Suppose the event must occur at some time in `[a,b]`. Compare states at a common time. If the incoming state at a (before any switch there) is within r of the computed one and its speed up to the event is bounded by V, its value just before the event is within `r + V(b − a)` of that same computed state. Restrict the possibilities further by the event condition. Apply the restart relation to each admissible time and incoming state, keeping their dependencies. Suppose all the resulting states are within s of one reference state and no further event can occur by b. If speed after the switch is bounded by W, every post-switch state at b lies within `s + W(b − a)` of the reference state. For an event at b this covers the restart. Use the incoming bound for the value just before that same event. Both travel allowances follow by integrating bounds on the norm of the rate of change of the full state in the chosen scale. To compare after the switch, add the distance between the reference state and your computed post-switch state at b. Use this bound as the initial error for the next interval. Check each speed bound in the coordinates of its own mode. If different departures require different modes, carry them separately. For an observation inside the time window, allow for all modes then possible. For an observation a fixed duration after the event, measure the duration from each possible restart. A time-dependent law must use the corresponding clock time. A short time window alone cannot bound the size of a jump.

Comparing two step sizes measures sensitivity to that change. To turn the difference into an error bound, establish that step halving converges to the intended solution and that each further difference is at most a fraction q of the previous one, with `0 ≤ q < 1`. For a last difference d in magnitude, the remaining differences sum in magnitude to at most `d(q + q² + …) = dq/(1 − q)`. Two values alone give no such q. The physical assumptions behind the segment and restart need their own grounds.

### MMP.20:5 - Archetypal Grounding

Use the circuit to follow why stored energy can remain continuous across a change of readouts. Use the rope to see which impact law fixes the velocity jump. The executable realization in §5.4 gives the event and the following short trajectory for both cases.

#### MMP.20:5.1 - A mode change that needs no storage-state jump: RLDC2

Use the RLDC2 balance and component equations below. For each k=1,2, i_k is the diode current, u_k its signed voltage, v_k the capacitor voltage, and j_k the current through the resistor–inductor branch. The diode convention is i_k≥0, u_k≤0, i_k\*u_k=0. Set V=u1+v1=u2+v2, R=(10,15) ohm, L=(1,1.5) H and C=(0.1,0.15) F. The common equations include

~~~
i1+i2+j1+j2 = 0,
Lk*j_k_dot = V-Rk*j_k,
ik = Ck*v_k_dot.
~~~

A conducting diode imposes u_k=0; a blocking diode imposes i_k=0. The modes require different reductions. When both conduct, v1=v2 and differentiation gives v1_dot=v2_dot. When both block, j1+j2=0 and differentiation supplies the relation used to find V. With only one conducting, only its capacitor voltage is tied to V. Preserve the reduced state's reconstruction of the eliminated voltage or current.

Begin with v1=0.5 V, v2=0.7 V, j1=-0.2 A and j2=-0.3 A, with only the first diode conducting. Then V=v1, i1=-(j1+j2)>0 and u2=v1-v2<0. Use `J=j1+j2=−C1*V_dot`. Add the two current equations after dividing each by its inductance. Since R1/L1=R2/L2=10 s^-1, this gives `J_dot=(1/L1+1/L2)*V−10*J`. Substitute for J and divide by −C1 to obtain

~~~
V_ddot + 10*V_dot + (50/3)*V = 0,
V(0)=0.5, V_dot(0)=5.
~~~

The two characteristic roots r,s solve r\^2+10\*r+50/3=0. Write V=A\*exp(r\*t)+B\*exp(s\*t), with A=(5-0.5\*s)/(r-s) and B=0.5-A. In this initial mode V rises from 0.5 V at zero to about 0.77723 V at 0.1 s if the mode continues. Its derivative is positive at both ends (5 and about 1.11 V/s) and stays positive between them by the two-exponential argument below. Thus [0,0.1] brackets the first crossing of 0.7 V. To recover the individual currents, set J=-C1\*V_dot and D=L1\*j1-L2\*j2. The component equations give D_dot=-10\*D, hence D=0.25\*exp(-10\*t), j1=(D+L2\*J)/(L1+L2), and j2=(L1\*J-D)/(L1+L2).

The second diode reaches u2=0 while u2 is increasing at t≈0.055317579971 s. At the event, V=v1=v2=0.7 V, j1≈-0.088645906588 A and j2≈-0.154950677682 A. The capacitor voltages and inductor currents are a consistent start for the mode with both diodes conducting. Set

~~~
V_dot = -(j1+j2)/(C1+C2),
i1 = C1*V_dot, i2 = C2*V_dot.
~~~

This yields i1≈0.097438633708 A and i2≈0.146157950562 A, both admissible. Just before the event the currents were approximately (0.243596584270,0) A. Their finite jump changes neither capacitor voltage nor inductor current. Both modes satisfy the energy balance

~~~
E = (L1*j1^2+L2*j2^2+C1*v1^2+C2*v2^2)/2,
E_dot = -R1*j1^2-R2*j2^2.
~~~

One millisecond after the switch the closed form gives V≈0.700967203954 V and j1+j2≈-0.240011099724 A. Both diode currents are positive throughout that millisecond. In this mode each current equals its positive capacitance times `V_dot`. The derivative is positive at restart and at the reported endpoint. Between them it is a sum of two exponentials with distinct real exponents. Dividing by one exponential leaves a constant plus a monotone exponential term. It therefore stays positive between the endpoints. The implementation below uses the closed form on each segment and brackets the first crossing for these initial data.

When the R/L ratios change, return to the joint equations for V,j1,j2 and choose a numerical solution or a new reduction. The displayed scalar closed form uses the equal ratios. The mode equations and continuity argument remain available. A changed connection that instantaneously ties unequal capacitor voltages can instead require a charge-transfer impulse or a model of the intervening resistance. Use the equations of that new connection to determine it.

#### MMP.20:5.2 - Construct an impact and continue the motion

Take a unit mass, L=1 m, and g=9.81 m/s^2. During free flight the initial values are q0=(0.4,-0.74905) m and v0=(2,-0.019) m/s. The trajectory

~~~
q(t) = (0.4+2*t, -0.74905-0.019*t-g*t^2/2),
v(t) = (2, -0.019-g*t)
~~~

first reaches the circle at t=0.1 s, with q_minus=(0.6,-0.8) and v_minus=(2,-1). The radial component is outward: q_minus·v_minus=2. The new taut mode requires q_plus·v_plus=0, which continuity of the old velocity would violate.

Specify an inelastic capture into a taut interval. Keep q continuous. To display the event limit, use the inherited limiting position and velocity as the earlier array values and set q_epsilon=q_minus+epsilon\*v_minus. Using the source's past-determined Euler values instead changes these data by O(epsilon) and gives the same limit here. Here `q_epsilon·q_epsilon=1+4*epsilon+5*epsilon^2` in the stated units. Thus the position constraint holds only in the limit. Use the common force equations and the velocity Euler identity, imposing tangency at that next position:

~~~
a + lambda*q_minus + (0,g) = 0,
v_epsilon-v_minus = epsilon*a,
q_epsilon·v_epsilon = 0.
~~~

These are five scalar equations for a_x,a_y,lambda,v_epsilon_x,v_epsilon_y. This reduced calculation gives the limiting impulse. For the full array in §4.3 (source Figures 2–3), retain the final constraints at the array endpoint. The calculation below reconstructs the leading derivatives at restart through lambda_plus.

Acceleration and lambda can be O(1/epsilon), while both velocities remain finite. Set a_bar=epsilon\*a and alpha=epsilon\*lambda, multiply the force equations by epsilon, and take the limit q_epsilon→q_minus, v_epsilon→v_plus:

~~~
v_plus-v_minus + alpha*q_minus = 0,
q_minus·v_plus = 0,
q_plus = q_minus.
~~~

The Jacobian of the first three scalar equations with respect to v_plus_x,v_plus_y,alpha has determinant -(x_minus^2+y_minus^2)=-L^2. For L>0 this system has the unique solution

~~~
alpha = (q_minus·v_minus)/L^2,
v_plus = v_minus - alpha*q_minus.
~~~

Here alpha=2 s\^-1 and v_plus=(0.8,0.6) m/s. The impulse is radial; the scalar angular momentum per unit mass x\*v_y-y\*v_x is 1 m\^2/s both before and after. Kinetic energy falls from 2.5 J to 0.5 J. In general, the loss for this inelastic capture is m\*(q_minus·v_minus)\^2/(2\*L\^2).

Now compute the taut-mode coefficient using the new velocity: lambda_plus=8.848 s\^-2. It is positive, so a taut interval is locally admissible. Parameterize q=L\*(sin(theta),-cos(theta)); then theta_dot=omega and omega_dot=-(g/L)\*sin(theta). The restart gives theta=atan2(0.6,0.8), omega=1 s\^-1. Integrating those equations for another 0.1 s gives theta≈0.712977020833 and omega≈0.380685005685 s\^-1.

The ideal equations also settle whether the rope can lose tension between integration steps. After capture the scaled mechanical energy $H=E/(mL^2)=\omega^2/2-(g/L)\cos\theta$ is conserved during unforced taut motion. Differentiating gives $\dot H=\omega[\dot\omega+(g/L)\sin\theta]=0$. At this restart $H=0.5-9.81(0.8)=-7.348\,\mathrm{s}^{-2}$. The force coefficient is $\lambda=\omega^2+(g/L)\cos\theta=1.5\omega^2-H\geq7.348\,\mathrm{s}^{-2}$. The release condition cannot occur while these premises hold. The numerical minimum in §5.4 checks the values at the step endpoints. For changed forcing or another restart, establish a bound for the new motion or locate a possible release between samples.

#### MMP.20:5.3 - Change the impact law or event and return to the affected construction

The rope constraint and common force direction do not select an impact law. Add a coefficient of restitution e with 0≤e≤1 and radial relation q_minus·v_plus=-e\*(q_minus·v_minus). The same impulse balance now gives

~~~
v_plus = v_minus - (1+e)*(q_minus·v_minus)*q_minus/L^2.
~~~

For e=0.5 the initial event above yields v_plus=(0.2,1.4), radial component -1, and kinetic energy 1 J. The ball moves inward and the next interval is free flight. Imposing the taut interval's tangency condition together with this restitution relation would contradict the nonzero incoming radial velocity. Preserve the free-flight equations and replace the event law and selected next mode.

Without a restitution or capture law, radial impulse balance leaves alpha free. Here `q_minus·v_plus=2−alpha` and `v_plus·v_plus=5−4*alpha+alpha^2` in the chosen units. Requiring the first to be nonpositive (inward or tangent departure) and the second at most 5 (no energy gain) still allows every alpha in [2,4]. The values alpha=2 and alpha=4 give different valid departures under different impact assumptions. Report the missing law instead of choosing an arbitrary nearby consistent state.

Changing the guard can require a different model as well. If a time command imposes the length L=1 when q_minus=(0.5,0), the event no longer supplies q_minus·q_minus=L^2. Position continuity and the new circle constraint cannot both hold. Obtain a law for reeling, finite compliance or another specified physical action. Reusing the boundary-impact reset would silently change the situation.

#### MMP.20:5.4 - Run the two small models

Save the following code as `mode_changes.py` and run `python mode_changes.py` with Python 3. It uses the standard library. The default circuit event is near 0.055317579971 s; its voltage 1 ms later is near 0.700967203954 V. The rope event is at 0.1 s, with inelastic restart velocity (0.8,0.6) m/s. A further 0.1 s of taut motion gives theta near 0.712977020833 rad and omega near 0.380685005685 s^-1.

The code uses the reductions derived above. Its root brackets and horizons belong to these initial data. To change the event or parameters, establish a bracket for the first enabled crossing and follow the relevant return in :5.1 or :5.3. The final calls demonstrate rejection of a missing impact law and an event away from the rope boundary. The two step sizes check sensitivity of the final angle and angular velocity to that change of step. Both runs start from the same computed impact. An error in that restart can survive the comparison. The code checks residuals and balances and reports numerical estimates. For a specified accuracy use §4.4. For continued tension between steps the energy argument in §5.2 already settles the question.

~~~python
"""Small-model realization: RLDC2 event and a specified rope impact (SI units)."""
from math import atan2, cos, exp, sin, sqrt


def first_root(f, lo, hi):
    assert f(lo) < 0 < f(hi)
    for _ in range(60):
        mid = (lo + hi) / 2
        if f(mid) < 0:
            lo = mid
        else:
            hi = mid
    return (lo + hi) / 2


def voltage(v0, dv0, capacitance, t):
    # Applies here because R1/L1 = R2/L2 = 10 and L = (1, 1.5).
    d = sqrt(100 - 4 * (1 + 1 / 1.5) / capacitance)
    r, s = (-10 + d) / 2, (-10 - d) / 2
    a = (dv0 - s * v0) / (r - s)
    b = v0 - a
    return a * exp(r * t) + b * exp(s * t), r * a * exp(r * t) + s * b * exp(s * t)


te = first_root(lambda t: voltage(.5, 5, .1, t)[0] - .7, 0, .1)
V, dV = voltage(.5, 5, .1, te)
J = -.1 * dV
D = .25 * exp(-10 * te)
j1, j2 = (D + 1.5 * J) / 2.5, (J - D) / 2.5
assert J < 0 and abs(V - .7) < 1e-14
di = [(V - 10 * j1), (V - 15 * j2) / 1.5]
for cap_rates in ([dV, 0], [-J / .25, -J / .25]):
    i1, i2 = .1 * cap_rates[0], .15 * cap_rates[1]
    assert i1 >= 0 and i2 >= 0 and abs(i1 + i2 + J) < 1e-14
    energy_rate = j1 * di[0] + 1.5 * j2 * di[1] + V * (i1 + i2)
    assert abs(energy_rate + 10 * j1**2 + 15 * j2**2) < 1e-14
print('RLDC2 event:', te, V, j1, j2, 'diode currents after:', -.1 * J / .25, -.15 * J / .25)
Vr, dVr = voltage(V, -J / .25, .25, .001)
assert dVr > 0  # Both diodes continue conducting on this short segment.
print('RLDC2 1 ms later:', Vr, 'J:', -.25 * dVr)


def dot(a, b):
    return sum(x * y for x, y in zip(a, b))


g, length = 9.81, 1.0


def flight(t):
    return (.4 + 2 * t, -.74905 - .019 * t - g * t * t / 2), (2, -.019 - g * t)


def impact(q, v, restitution):
    if restitution is None:
        raise ValueError('Specify an impact law before computing its reset.')
    if not 0 <= restitution <= 1 or abs(dot(q, q) - length**2) > 1e-12:
        raise ValueError('This reset requires a boundary impact and 0 <= e <= 1.')
    radial = dot(q, v) / length**2
    if radial <= 0:
        raise ValueError('This entry requires outward approach to the boundary.')
    return tuple(v[k] - (1 + restitution) * radial * q[k] for k in range(2))


tb = first_root(lambda t: dot(flight(t)[0], flight(t)[0]) - length**2, 0, .2)
q, vm = flight(tb)
vp = impact(q, vm, 0)
assert abs(dot(q, vp)) < 1e-12
assert abs(q[0] * vm[1] - q[1] * vm[0] - (q[0] * vp[1] - q[1] * vp[0])) < 1e-12
assert abs((dot(vm, vm) - dot(vp, vp)) / 2 - 2) < 1e-12
print('ball event:', tb, q, vm, 'inelastic restart:', vp)


def taut_segment(h):
    theta = atan2(q[0], -q[1])
    omega = (q[0] * vp[1] - q[1] * vp[0]) / length**2
    initial_energy = .5 * length**2 * omega**2 - g * length * cos(theta)
    min_sampled_lambda = float('inf')
    for _ in range(round(.1 / h)):
        k1 = omega, -g / length * sin(theta)
        k2 = omega + h * k1[1] / 2, -g / length * sin(theta + h * k1[0] / 2)
        k3 = omega + h * k2[1] / 2, -g / length * sin(theta + h * k2[0] / 2)
        k4 = omega + h * k3[1], -g / length * sin(theta + h * k3[0])
        theta += h * (k1[0] + 2 * k2[0] + 2 * k3[0] + k4[0]) / 6
        omega += h * (k1[1] + 2 * k2[1] + 2 * k3[1] + k4[1]) / 6
        min_sampled_lambda = min(min_sampled_lambda, omega**2 + g / length * cos(theta))
    assert min_sampled_lambda > 0
    energy_error = abs(.5 * length**2 * omega**2 - g * length * cos(theta) - initial_energy)
    return theta, omega, energy_error


coarse, fine = taut_segment(.001), taut_segment(.0005)
assert max(abs(coarse[k] - fine[k]) for k in (0, 1)) < 1e-10
print('ball after 0.1 s taut:', fine, 'step-halving difference:', max(abs(coarse[k] - fine[k]) for k in (0, 1)))
ve = impact(q, vm, .5)
assert abs(dot(q, ve) + 1) < 1e-12 and abs(dot(ve, ve) / 2 - 1) < 1e-12
print('changed restitution e=0.5:', ve, 'radial velocity:', dot(q, ve), 'new mode: free')
for args in [(q, vm, None), ((.5, 0), vm, 0)]:
    try:
        impact(*args)
    except ValueError as exc:
        print('required model return:', exc)
    else:
        raise AssertionError('An unsupported reset was accepted.')
~~~

### MMP.20:6 - Bias-Annotation

Ideal diodes and an inextensible rope concentrate the question on equation changes. Real switching and contact can involve resistance, compliance and a finite interaction time. Choose that idealization from the physical question and the time scale on which the answer will be used.

A numerically convenient reset can conceal a physical choice. Recover the physical law and admissible signs before accepting it. For a different component, obtain its balances, event and consistency conditions before transferring either derivation.

### MMP.20:7 - Conformance Checklist

Use this checklist when deciding whether the computed continuation can answer the physical question.

| Check | What to establish |
| --- | --- |
| CC-MMP.20.1 | The active equations, mode inequalities, sign conventions and quantities inherited from the preceding trajectory are explicit. |
| CC-MMP.20.2 | The processed mode equations determine the required leading derivatives and algebraic variables. Any differentiated constraints retain their lower conditions at a start; the actual solve is sufficiently determined and conditioned. |
| CC-MMP.20.3 | The event direction and any equality treated as a fact follow from the guard and preceding trajectory. |
| CC-MMP.20.4 | Continuity or a jump of each affected stored quantity follows from its governing balance and the specified transition. |
| CC-MMP.20.5 | An array used to derive an impulse preserves the common dynamics and final constraints, admits finite rescaling, and uses no unavailable later value. |
| CC-MMP.20.6 | The restart satisfies the new consistency conditions, physical inequalities and relevant conserved or dissipated quantities. Any additional impact law is stated. |
| CC-MMP.20.7 | Establish that the accuracy of the event time and the following trajectory suffices for their use. Show what bounds the error where a guarantee is due. Identify any remaining estimate and its grounds. Settle further immediate events before advancing time. |
| CC-MMP.20.8 | A changed law, guard or reduction assumption returns to the affected construction; an absent determining law is reported as a model question. |

### MMP.20:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Effect | Repair |
| --- | --- | --- |
| Keep every stored variable continuous at an impact | Excludes the velocity change required by the new constraint | Derive the jump from the impulse balance and impact law |
| Project to any nearby consistent state | Can change momentum or energy without a physical cause | Derive which projection, if any, the transition permits |
| Drop a conflicting equation solely to obtain a square system | Can remove the common balance or a required final constraint | Preserve those equations and use the constrained array construction |
| Treat a perfect matching as numerical invertibility | Misses parameter-dependent or algebraic singularities | Examine the actual Jacobian and the resulting solve |
| Treat a time command as a boundary crossing | Introduces a geometric fact the event did not supply | Reconstruct the event or obtain the missing physical action |
| Reuse a reduction without checking a parameter relation it relies on | The reduced law may no longer follow from the mode equations | Substitute the changed parameters into the joint equations. Check the elimination again. If it fails, solve those equations directly or derive another reduction (§5.1). |
| Reduce the integration step to select an impact law | Adds precision without determining the physical continuation | Specify the law or resolve a finite contact model |

### MMP.20:9 - Consequences

The model can supply a next state together with the equations and conditions that make its continuation meaningful. A failure can be localized to the component laws, event, consistency constraints, structural processing or numerical computation.

A change to the event law can change which mode can follow (§5.3). A change to a premise used in eliminating variables calls for checking that reduction (§5.1). A tighter numerical tolerance can require a more accurate computation while leaving a justified physical restart intact. An unresolved impact law remains a modeling question even when a solver returns a consistent point.

The construction costs more than executing a supplied reset. Use it where that reset or its admissibility is missing. Large arrays require appropriate symbolic and numerical support, and a singular or unsupported event can require a richer physical model.

### MMP.20:10 - Architectural Rationale

The preceding trajectory and the new mode contribute different information. Treating both as freely adjustable initialization data loses the relation between the event and its physical history. Treating both as simultaneously smooth can suppress a real jump. Keeping inherited values separate from restart unknowns exposes the determining relation.

A mode-change array preserves the time relation long enough to identify the concentrated effect. Scaling before taking the limit retains the finite impulse that would disappear from an unscaled calculation. The final constraints then connect that event result to ordinary evolution in the new mode.

Separate physical specification, mathematical processing and numerical realization so that a change returns to the operation it affects. An improved numerical solver can compute a determined answer more accurately; choosing a different impact law changes the answer being computed.

### MMP.20:11 - SoTA-Echoing

**Mode-dependent structural processing.** Benveniste, Caillaud and Malandain, *The Mathematical Foundations of Physical Systems Modeling Languages* (2020/2021), §12, uses RLDC2 to show that dependencies and differentiations change with the diode modes. This pattern adopts that structural lesson. The example in :5.1 uses the declared complementarity directly and permits finite jumps of algebraic diode currents. The source's continuous-diode-current assumption would exclude this event. The printed auxiliary convention s=i when conducting, s=−u when blocking, with conduction selected by s≥0, would classify a constant blocking state i=0,u=−1 as conducting. Its fixed initial currents j1=2,j2=1 also require i1+i2=−3 under the displayed balance, contradicting i_k≥0. Use the explicit convention and consistent initial data in :5.1. The source's discussion of particular compiler versions is historical. [Source, §12](https://arxiv.org/abs/2008.05166).

**Derive the restart before integrating it.** Benveniste et al., *Structural Methods for handling mode changes in multimode DAE systems*, v1 (December 2025), §§2–7, develops the array, permitted postponement, rescaling and restart construction used in :4.3 and :5.2. The source supplies general structural procedures and conditions for a well-defined limit. The small derivation here exposes the physical balances and the finite system an engineer can solve directly; automatic treatment of larger arrays needs the source's height, matching and rescaling algorithms. [Source](https://arxiv.org/abs/2512.10580v1).

**An impact choice remains a physical input.** The January 2026 revision adds a restart constraint T and an elastic-impact example in §9. This supports the explicit-law alternative in :5.3: a different restitution can require a different following mode. Adopt that distinction when specifying the transition; a mode declaration alone leaves the impact choice unresolved. [Revision v2, §9](https://arxiv.org/html/2512.10580v2#S9).

**Use the simplest adequate realization.** A supplied, justified reset can be executed with an event update, such as the Modelica or ModelingToolkit facilities cited in :4.4. Deriving a mode-change array is useful when the reset itself is missing. A finite contact or switching model is another choice when its duration or internal behavior matters; it adds parameters and possibly stiffness, while retaining the transient physics the instantaneous idealization removes. Compare those alternatives against the same physical question and required time scale.

### MMP.20:12 - Relations

- **MMP.18** supplies a joint formulation when the component models still need compatible exchanges. This pattern processes an already composed model when its active constraints change.
- **A.3.3.TR** uses the resulting mode equations, event and restart relation to describe and compose the continuation. Its supplied-reset case can be used directly when that relation is already justified.
- **C.29.2** connects mathematical equations with an effective computation; **CMP.8** controls the numerical approximation of the answer determined here.
- **MMP.10** helps revise an inconsistent constraint formulation. The subject practice supplies the component and impact laws whose meaning the formulation must retain.
- **MMP.9** can reduce a determined evolution and **MMP.17** can replace selected responses when their preservation conditions hold.
- **MMP.14** investigates a failed prediction when the discrepancy, rather than an already identified changed premise, is the unresolved question.

### MMP.20:End

# D. Compare and construct ways of working mathematically

## MMP.21 - Compare Interacting Operations through Mathematical Models

> **Status:** Stable

> **Type:** Method pattern
>
> **Normativity:** Normative within the stated use

### MMP.21:1 - Problem frame

**Use this when** the interaction of operations can decide whether a proposed arrangement lets the recipient do the work, whether the participants can honour their commitments or which of several arrangements to use. The order in which results become available, the resources several tasks need together, or information lost in a summary can affect the recipient’s answer.

Identify which consequence could decide the question. Model the operations and conditions needed to derive that consequence for a given arrangement, or to distinguish alternatives if the choice is open. The result may be a feasible construction, a property, a bound or an obstruction. Show what it establishes for the work.

This method refines C.32.MWA.PP's comparison of arrangements. Here an arrangement concerns how contributions are connected for the selected work; it need not form one Method whole. The mathematical model represents the relevant operations, observations and shared resources. C.29 supplies the correspondence to the working situation. B.1.5.CM supplies the separate judgment about whether participant Methods and their whole relations obtain.

Preparation requires the ability to describe the proposed work and its criteria, elementary algebra, and reasoning about functions, inequalities or finite sequences. A larger concurrent model may require a specialist using CMP.14. The specialist's result must expose the property, assumptions and decisive construction or counterexample needed by the method decision.

Use the existing C.32.MWA.PP assessment or comparison directly when its grounds already settle the question. Two diagrams of one arrangement may support the same conclusion. If the question concerns the status of a proposed Method whole, use B.1.5.CM. Designing or introducing a changed way of working requires its own construction or realization.

### MMP.21:2 - Problem

Locally adequate contributions can fail together. Their inputs may have incompatible meanings, their conditions may not survive another contribution's operation, or their combined demand may exceed an available resource. Conversely, arrangements that look different can preserve everything the receiver needs.

A mathematical model can resolve these questions only if it retains the distinctions that matter. A proof about a reduced description may otherwise conceal the difference that should have changed the decision.

### MMP.21:3 - Forces

| Force | Tension |
| --- | --- |
| Useful simplification | A small model makes comparison affordable, while omitted observations or shared resources can reverse it. |
| Local and combined adequacy | Each contribution can satisfy its own conditions while their connection fails. |
| Result and history | Equal final values can accompany different intermediate answers, delays or failures. |
| Composition and allocation | Independent operations can overlap in principle while competing for the same equipment or attention. |
| Mathematical and practical grounds | A derivation establishes what follows from the model; reliance on the work requires the correspondence and assumptions to hold. |
| Comparison and development | A result can reject or retain an arrangement without constructing a replacement or requiring a new trial. |

### MMP.21:4 - Solution

MMP.10 supplies the mathematical formulation and its answer correspondence. MMP.18 supplies compatible exchanges when component models must first be coupled. This Method uses those contributions for a different choice: which proposed connection, order or allocation of working operations preserves the receiving consequence under shared conditions? Its construction below retains the observations and capacities needed to distinguish the arrangements and derives the conditional comparison. You can use an existing formulation that represents the conditions needed to answer the question.

Select the consequence the recipient needs, model the relations that can affect it and derive what follows. For a prescribed arrangement, check what follows for the recipient and which of the applicable terms can be met. When the choice is between arrangements, derive the differences that can affect the choice.

#### MMP.21:4.1 - Fix the receiving question and the actual alternatives

Recover the result and criteria from the receiving work or a sufficient existing account (C.39.RQ). Identify what has already been fixed and which choices of order, allocation and result use remain open. For a comparison, use the serious alternatives already developed (C.32.MWA.PP) or construct the ones the commission leaves to you. For a prescribed arrangement, follow what reaches the next operation and when. Ask what that operation must establish or do. Vary what it receives or when it receives it to see which differences matter. If only a summary arrives, try changing the underlying data while keeping that summary fixed (§4.2). Check whether the arrangement supports that use and assess any agreed terms on their own grounds. A feasible incumbent belongs in an open comparison when it remains an option.

Choose the property that matters now. Examples include preserving an answer after regrouping work, completing before a deadline with the available capacity, preventing an obsolete result from being used, or ensuring that a required response eventually occurs. Name the inputs, variations and operating conditions over which it is required.

A feasible schedule for each future need not give a policy that meets the deadline as events unfold. For a prescribed schedule, check that schedule. To find a policy, use [MMP.8 §§4.2–4.4](https://fpf.tools/MMP.8:4.2). In a finite problem with deterministic policies, group the occasions for each participant to act by what that participant can distinguish in time. Include the stage of work and earlier observations only as far as the participant can know and remember them. Assign one decision variable to each group. It specifies the same action throughout the group.

Choose the values of these variables together. For a small finite problem you can try the assignments in turn. From every admitted start, follow each possible response to the chosen actions. At every reachable decision check that the action is available and use the observations actually revealed by the earlier actions (MMP.8.SD §4.2). For a guarantee in every case, check every resulting history. For a promised proportion or risk limit, test it over the agreed cases or distribution (MMP.8 §4.3). Check any individual guarantees as well. Keep an assignment that meets all the requirements. One such policy suffices to establish feasibility. If the result is promised whatever the participants independently choose, cover every jointly possible combination of their permitted choices. One coordinated assignment can succeed while that guarantee fails.

Retain each alternative's status. A proposed allocation, available tool, performed operation and obtaining Method relation are different facts. Carry a proposed arrangement's unconfirmed conditions into the result.

#### MMP.21:4.2 - Represent the operations and the distinctions the receiver uses

Use C.29 to say what the mathematical objects represent. Define the relevant inputs, state, operations, outputs and conditions. For sequential work, a function or partial function may suffice. Include in the state what later work can read, change or rely on. For a shared resource include its availability and use.

When alternatives use different representations, start from the quantities and distinctions the recipient needs. Interpret each representation in those terms (MATH.18). Establish which subjects and conditions correspond. For a numerical comparison, recover the required quantities on a common scale. If one representation merges cases that require different answers, recover the missing distinction or limit the comparison.

Identify what each recipient can observe and what each is entitled to receive. Retain an intermediate answer if another step uses it, even when it disappears from the final store. Retain case identity or version when using the wrong case or version changes the result. If probability, timing or cost matters, represent that quantity and the assumptions supporting it; a plain set of possible outputs does not supply its distribution or duration. If the rules restrict what recipients may infer, check the replies together with earlier answers and other information available to them. Include what recipients can learn by combining their information.

Distinguish what is known from what the model assumes. A measured duration, a proposed upper bound and a convenient constant have different grounds. A transition rule can represent a performer in this calculation if it corresponds to that performer’s capability and operating conditions.

**Can the work use local summaries?** Write the result required of the whole. Split its calculation at the boundaries between teams or batches. Check which occurrences each part represents. If the same item appears in several parts, use its intended multiplicity to assign contributions or retain enough to reconcile them (§5.1). Try keeping the local terms that the final operations combine, such as the numerator and denominator before division. Express the result using only the proposed summaries and other information the recipient can obtain in time. For a reusable combination rule, derive the summary of two joined parts from their separate summaries (MATH.17–18). When regrouping is allowed, show that both groupings of any three parts preserve what is needed. Apply this to successive joins. Include the empty case if needed. A fixed final calculation can require less.

Hold fixed what the recipient can know by the time the answer is due. Vary the parts and, when further inputs are allowed, the continuations consistent with that information. If the required exact result differs, recover the missing distinction or change the summaries. When one acceptable response suffices, find a response common to every case in each indistinguishable group (MATH.2 §4.3, MMP.8 §4.4). If the recipient must retain a choice, check that each promised option can still be selected and carried out. Derive how to compute the answer or implement the choice and check the cost.

#### MMP.21:4.3 - Construct the connection, including shared resources

For sequential functions, form $g\circ f$, meaning first $f$, then $g$. Check that every relevant output of $f$ is an allowed input of $g$, including its meaning and conditions. With partial functions, determine the inputs on which the composite is defined. MATH.17 supplies the operation collections and closure argument.

Associativity permits regrouping a fixed sequence. To test a change of order, start with any state the preceding work can leave. Check where each order can run. A replacement must work wherever the promise requires it. Follow both orders, recording the replies to each participant and the states left for subsequent work. Carry the comparison through the operations that use those replies and states. For equivalence, establish agreement on every observation the claim covers. For each remaining requirement check both orders against its own criterion, even when the specified observations agree. If only compliance is required, different replies can both qualify.

To prove equivalence by adjacent swaps, establish the same equivalence at each swap on the states then reachable. For deterministic continuations under the same external conditions, it suffices that the observations required so far match and the two orders leave the same state for subsequent work. Include any replies, elapsed time or other information that can affect that work in this state. Different states can also suffice if the permitted continuations cannot distinguish them in any required result. If other actions can intervene, include those possibilities (§5.3). Use CMP.14 for interleavings and for claims about which choices remain available as work proceeds.

**What must fit together?** Represent shared state and each shared resource once. When one operation writes a value that another can read, use the version available to that reader at the time of the read. Describe when work can begin, what it reads or changes and when it occupies or releases capacity. If the work must leave evidence of what a participant could do unaided, locate the first hint that could supply the required step. Which work must wait until the attempt is recorded? Which preparation can be done earlier without reaching the participant? Derive the remaining load after that point for each combination of requests that may need help together. If only some attempts can be observed while keeping the delivery promise, those combinations constrain the sampling plan (MMP.7 §4.3). A reusable resource can serve successive operations. For a consumable, check at each withdrawal that consumption up to and including that withdrawal fits within the initial stock plus the deliveries available by then. For simultaneous withdrawals count their joint demand. Specify whether deliveries at that instant can supply them. If events have a prescribed order, check the balance in that order.

**Can we fit the operations into the available time?** For uninterrupted work let operation $i$ start at $s_i$, last a fixed time $d_i$ and occupy a constant amount $r_{ik}$ of reusable resource $k$. If $j$ must wait for $i$ to finish and may start immediately on release,

$$
s_j\geq s_i+d_i.
$$

If the available capacity is $c_k(t)$, then at every time $t$,

$$
\sum_{i:\ s_i\leq t<s_i+d_i}r_{ik}\leq c_k(t).
$$

For piecewise constant capacity, divide the schedule at starts, finishes and calendar boundaries. Check each interval of constant load and capacity, and check the boundary instants under the applicable rules. The formula releases capacity before reuse at the same instant. Represent preparation, interruptions, rework and uncertainty when they matter.

**Can a deadline be ruled out before placing the work?** For fixed nonnegative durations and mandatory finish-to-start links with nonnegative delays, represent each repeated visit as a separate operation. Check the resulting links for cycles. Around a cycle, adding the start inequalities would require a start to be at least itself plus the sum of all durations and delays on the cycle. A positive sum rules out that combination of links (OPS.10.2 §4.2). With zero sum the inequalities force simultaneous starts. Combine those starts for the time calculation only if the event rules permit coincidence. Check separately that each operation can proceed (§4.4).

With acyclic links, or after grouping permitted simultaneous starts, work forward in precedence order from the release times. Add durations and required delays along prerequisites. Each operation must wait for its release and for the latest of the times obtained from its predecessors. Work back from deadlines, subtracting durations and required delays and taking the earliest limit from all successors. Retain the start bounds this gives, including any limits imposed directly on starts. Inconsistent bounds rule out every placement under those conditions. For operations competing for one resource, try a window covering their start and finish bounds. The bounds need not themselves be attainable. Try a smaller window around a busy period using individual release and completion limits or changes in capacity.

For each mandatory uninterrupted operation with finite start bounds, compute its overlap with this window for a start at each bound. Sliding a fixed interval across the window first increases the overlap as it enters and then decreases it as it leaves, with possible flat portions. Thus the smaller endpoint overlap bounds the required duration inside the window from below, even if some starts between or at the bounds are unavailable. For one resource, multiply each such duration by the operation's demand and add the products. Compare with available capacity times duration, summed over the constant portions of the window. Excess rules out the deadline (§5.2).

Capacity can overstate what the available work can use. For indivisible demands, list all activities that might be present on each portion. Find the largest sum of a subset of their demands that fits within capacity. Use that upper bound on simultaneous use to tighten the comparison. Passing a load test leaves open whether the placements fit together.

For a candidate order on each exclusive resource, add the corresponding precedence constraints and check again for cycles. With continuous availability, simple finish-to-start links and an acyclic order, start each operation at the latest of its own ready time and the finishes of its predecessors plus their required delays. Check all demands and deadlines on the resulting schedule. If competing demands break a capacity limit, delaying some work may help. If even these earliest starts miss a deadline, rule out this order. Other orders may still work. [OPS.10.2 §4.3](https://fpf.tools/OPS.10.2:4.3) develops placement with calendars and the conclusions supported by a partial search.

Use CMP.14 when communications or interleaved updates need a computational interaction model. It supplies allowed steps, interference, coordination and progress arguments. For ordinary schedules or algebraic combinations, the simpler construction can be sufficient.

#### MMP.21:4.4 - Derive the property or the separating case

Carry out the mathematical operation that can settle the question. Compose the functions, derive the resource bound, build a schedule, or explore the allowed transitions. A model name or a diagram is not yet that result.

Choose when the claimed property has to hold. For an invariant, establish its initial truth and preservation by every permitted step. For a promised result at handover, relate the entry and handover states. An intermediate change matters if it affects the result or is observable at a point the promise covers. For modular reasoning, establish what each contribution guarantees under its assumptions, then check that the connected contributions and environment supply those assumptions. Two contributions that each wait for the other's result can both satisfy a conditional promise while neither starts. Progress requires an enabling basis and any needed scheduling or delivery assumptions.

To reject a guarantee, establish an admitted input or sequence with the prohibited consequence, or give an argument establishing that such a case must exist. To rule out every admissible arrangement, give grounds covering them all. A necessary condition that none can meet can settle that question directly. For a model counterexample, establish its relevance to the work. An enlarged model can admit an unrealizable sequence, and a model that omits an interaction can miss a real failure. CMP.14 and the applicable mathematical interpretation help restore the distinctions the claim needs.

For a finite construction, exhaustive exploration can establish the property over the explored state space. A few simulation runs establish their observed outcomes. A bound may settle the question without enumeration; if even an optimistic capacity bound misses the deadline, searching more schedules under the same conditions cannot repair that alternative.

Keep the scope of equivalence explicit. Equality of final outputs can be sufficient for a final-output question. Equality of histories, distributions or burdens requires those distinctions in the comparison. A later receiving operation may distinguish arrangements that were equivalent for the earlier use.

#### MMP.21:4.5 - Compare the consequences without hiding moved burden

Return the result in the quantities and conditions chosen in :4.1. For an assessment of one arrangement, explain which requirement it meets or fails and which question remains open. For a choice between arrangements, show where they differ on the receiving criteria. If they trade off time, effort, retained information or another criterion, keep those consequences available to C.32.MWA.PP and the applicable C.11 choice.

For each local saving, follow the changed inputs and outputs to the participants and resources that must supply, retain or use them. Include any new demands they share with other operations. A saving at one step can settle a question about that step. To claim a saving for the whole operation, account for the shifts that could change that conclusion (§§5.2–5.4).

Compare the chosen model with a cheaper sufficient argument. A two-step trace can expose an ordering failure without a model checker. A workload lower bound can rule out a schedule without detailed simulation. Use a larger construction when it can change an unresolved consequence or support a broader claim that the decision needs.

The outcome may support retaining an incumbent, rejecting one proposal, preserving several alternatives, or selecting a bounded trial. It need not rank every arrangement. Existing FPF choice, Pareto and improvement methods govern those results.

#### MMP.21:4.6 - Interpret the result and reopen the affected premise

State the mathematical conclusion, what it establishes about the work and which assumptions connect them. If a decision is needed, say what choice the result supports. To show that no allowed arrangement works, rule out every permitted choice (§5.2). To refute a particular arrangement’s guarantee, one permitted history that violates it can suffice (§5.3).

For reliance on actual work, examine the correspondence where a wrong premise could change the finding, the decision or its grounds. Carry out any required checks. Existing observations or a subject argument may suffice. If uncertainty remains about setup time, operator availability or a possible edit, seek further clarification when what it could establish warrants the effort. C.11.DUA governs that choice. A mathematical comparison does not create a requirement for an experiment.

Trace a changed premise back to the operation or constraint that uses it. Check which other conditions still limit the work (§5.2), which new histories become possible (§5.3) and whether the information retained still supports the required result (§5.4). Preserve conclusions whose conditions remain unchanged.

Use B.1.5.CM when the receiving claim concerns an actual Method whole and its participant relations. Mathematical composition alone establishes neither those relations nor a performed trial. If the comparison reveals a needed change of procedure, return the candidate's required behavior for construction; if it only reveals a different description of the same behavior, say so. A comparison can finish with its conditional decision and return condition.

### MMP.21:5 - Archetypal Grounding

The following constructed cases expose different comparison questions.

#### MMP.21:5.1 - Compare centralized calculation with combined local summaries

Two teams must report the mean of all their measurements. The proposed arrangements are to send every measurement to one calculator, or to compute a summary in each team and combine the summaries. All values have the same meaning and units, and every included measurement has equal weight.

Represent a finite list $x=(x_1,\ldots,x_n)$ by

$$
T(x)=\left(\sum_{i=1}^{n}x_i,\ n\right).
$$

Combine pairs by $(s,n)\oplus(t,m)=(s+t,n+m)$. For concatenation of lists $x$ and $y$,

$$
T(x\thinspace y)=T(x)\oplus T(y).
$$

Both components follow from adding the sums and counts. Pair addition is associative, so repeated regrouping preserves the summary. For a nonempty combined list, recover the mean as total sum divided by total count. This supplies the composition and recovery needed by the parallel arrangement.

With lists $(0,4)$ and $(10)$, the summaries are $(4,2)$ and $(10,1)$. Their combination is $(14,3)$, giving $14/3$, the same mean as central calculation. Averaging the two local means instead gives $(2+10)/2=6$, answering a different weighting question.

What if the lists overlap? To count each measurement once, assign each shared measurement to one reporting team before summing. The pairs alone cannot locate duplicates. Lists (0,4) and (4) give pairs (4,2) and (4,1). If both teams recorded the **same** measurement of 4, the mean over distinct measurements is 2. With two different measurements of 4 it is 8/3. Check how the teams identify measurements and whether they apply the agreed rule. The derivation uses exact addition. For rounded computation check the effect of regrouping on the required accuracy.

Return to the disjoint lists $(0,4)$ and $(10)$. Now the recipient asks how many measurements exceed $3$. Replacing $(0,4)$ by $(2,2)$ leaves the local sum-and-count pair unchanged, and leaves the combined pair $(14,3)$ unchanged, but changes the requested count from two to one. No rule using only that pair can distinguish the cases. The earlier mean-equivalence remains valid; the new question needs another retained quantity or a return to the measurements.

#### MMP.21:5.2 - Compare parallel checks with their shared capacity exposed

A team considers one automated test bench versus two independent benches. Two preparations can run independently from time zero, each with its own analyst. Preparation A takes three minutes; preparation B takes two. Each subsequent check occupies a bench for four minutes. Both completed check results are required for one minute of final assembly.

For this calculation, durations are fixed, the work is nonpreemptive, and setup and transfer times are zero. Benches and the final assembler are available when needed, with no competing work. Checks initially require no continuously attending operator. The required completion time is at most ten minutes.

With two benches, check A runs from minute 3 to 7 and check B from 2 to 6. Assembly runs from 7 to 8. The model admits completion at minute 8.

With one bench the checks cannot overlap. They need eight bench-minutes. Assembly takes one minute. To finish by minute 10, both checks must fit between minutes 2 and 9. Only seven bench-minutes are available. More generally, the earliest check can start at minute 2, so completion needs at least 2+8+1=11 minutes. Run B from 2 to 6, A from 6 to 10 and assembly from 10 to 11. This attains the bound.

The one-bench arrangement fails the ten-minute criterion under these premises. The two-bench arrangement passes that criterion in the constructed schedule. Whether acquiring or allocating another bench is worthwhile remains a choice involving its availability and other burdens. The calculation does not supply those missing facts.

**Changed premise.** Both checks now require one qualified operator throughout, and only one such operator is available from minute 2 onward. Add a capacity-one operator constraint to the model. Two benches no longer permit overlap: there are still eight exclusive operator minutes, no check can begin before minute 2, and assembly follows both checks. The eleven-minute lower bound applies again and the same serial schedule attains it.

A hardware-only proposal therefore does not repair the deadline when both benches depend on one operator for the full length of each check. Look for an arrangement that eases the constraint on operator time, for example by scheduling a second qualified operator if one is available. Before proposing a later deadline, trace when the next operation needs the result and check who can agree to the change.

#### MMP.21:5.3 - Compare orders by the result a later action consumes

A publication team proposes two arrangements for an edit and a review: edit then review, or review then edit. The required result is that the released artifact is the revision to which the review result applies. Review quality is a separate criterion; this comparison concerns revision correspondence.

Use state $(v,c,p)$: $v$ is the working revision, $c$ the reviewed revision, and $p$ the released revision. Initially the state is $(0,\bot,\bot)$, where $\bot$ means none. Model an edit $E$ as incrementing $v$, a completed review $K$ as setting $c=v$, and release $P$ as setting $p=v$. No other operation occurs in the initial model.

| Proposed order | States after its steps | Required result |
| --- | --- | --- |
| $E;K;P$ | $(1,\bot,\bot)$, $(1,1,\bot)$, $(1,1,1)$ | $p=c$ holds. |
| $K;E;P$ | $(0,0,\bot)$, $(1,0,\bot)$, $(1,0,1)$ | $p=c$ fails. |

Both orders finish with working revision 1. A model retaining only $v$ would make them look equivalent and lose the distinction needed by release. The separating trace rejects the second ordering for the stated criterion.

Now the environment permits an additional edit after review but before release. Even the first ordering admits

$$
(1,1,\bot)\ \longrightarrow\ (2,1,\bot)\ \longrightarrow\ (2,1,2).
$$

Its earlier result depended on excluding this intervention. The team also offers an arrangement that retains an immutable copy of the reviewed revision and releases that copy. In the same situation it releases revision 1, giving $p=c=1$, while the workspace contains revision 2. This arrangement satisfies the revision-correspondence criterion if the copy and its review association are preserved. Include the work and storage needed to preserve the copy while the newer revision awaits review (§4.5). Is releasing revision 1 still useful and permitted, or does the receiving work require revision 2? C.39.RQ and C.32.MWA.PP retain that criterion and trade-off.

The comparison supplies a condition for the release arrangement, not evidence that anyone performed the review or retained the copy. If source-copy retention or release selection needs implementation, that construction remains to be done.

#### MMP.21:5.4 - Use a mathematical construction to change how work is divided

- **Situation:** A repeated calculation gathers all measurements in one place, while the measurements are already available to several teams.
- **Question:** Can the teams return smaller contributions that preserve the required answer, and what must change when the recipient asks a different question?
- **First useful result or blocker:** A proposed distributed procedure with a derivation of its preserved answer and its resource consequences, or the information the proposed summaries lose.
- **Start with:** C.39.RQ for the criterion set by the intended use, [MMP.21](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp21---compare-interacting-operations-through-mathematical-models) for the comparison, and [MMP.22](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp22---construct-a-way-of-working-through-mathematical-transformation) to turn the mathematical construction into a changed procedure.
- **Stop or return:** Retain the current procedure when the new one has no worthwhile benefit. A changed required answer returns to the summary and recovery construction; if a team's capability or support changes, reconsider the affected allocation or support before relying on the procedure.

**1. Choose the answer to preserve.** The recipient needs the mean of all included measurements, each with equal weight. The records have the same units and meaning. Retain those conditions (C.39.RQ) when a team proposes sending local means instead of individual measurements.

**2. Compare the mathematical constructions.** Start with the two disjoint batches (0,4) and (10) in §5.1. Each team now also has a second batch of distinct measurements with the same values as its first. The lists are (0,4,0,4) and (10,10), with means 2 and 10. Doubling both lists preserves the discrepancy in §5.1. It changes the cost comparison below. Use the sum-and-count rule proved in §5.1 (MATH.17, MATH.18).

**3. Construct the changed way of working.** Assign each included measurement to one team. Check the access and disclosure rules for the teams and recipients. Work back from the deadline through delivery and local calculation to the time by which each team needs its records. Compare this with when it can obtain them. If the rules also protect individual values against inference, consider what the recipient already knows. Suppose the recipient knows that one batch contains all the measurements of a smaller batch, unchanged, plus one more. Subtracting the smaller batch’s exact sum from the larger batch’s exact sum reveals the extra value. If one measurement replaces another, subtraction alone gives the difference between their values. Other information may still reveal either value. Where the exchange is permitted, have the teams check that each measurement is counted exactly once and send their pairs. Add the pairs component by component. Check that the total count is positive, then divide the total sum by that count (MMP.22).

For k nonempty teams and N scalar measurements, one delivery per team transmits 2k scalar values instead of N, apart from identifiers and communication overhead. The teams send fewer values when N exceeds 2k. Here four values replace six. Sums and counts may require different widths from individual measurements. Compare the actual transfers, local calculation, storage and coordination under both arrangements (MMP.22 §4.4, C.32.MWA.PP, C.11.MV). Account for rounding where it matters.

**4. Decide what to introduce.** Existing evidence can settle the choice. If a trial could change the decision enough to warrant its cost, design it for that question (A.3.1.WT). For a selected change, describe the procedure and its conditions for the teams (A.3.2.DE). Arrange its introduction when authorized (A.3.1.MI). Establish any claim that the participants' Methods form a Method whole separately (B.1.5.CM).

**5. Reopen the construction when the required result changes.** The recipient now also needs the number of measurements greater than 3. Replacing the first list by (2,2,2,2) preserves its sum and count, hence the overall mean, but changes the total above 3 from four to two. The old pair cannot supply the new answer.

For a local calculation each team needs the measurements or a summary that supplies the new count. If the teams can share their counts above 3, add those counts. For a fresh calculation, three values per team would again transmit six scalars. If the recipient still has the pairs for these same batches, only the two extra counts need sending. Another option is to recover the answer from the original records where access permits. Compare the work and disclosures for each option. The mean calculation remains valid. If the threshold can change, establish which further answers to preserve (C.39.RQ) and revise the instruction accordingly (A.3.2.DE).

### MMP.21:6 - Bias-Annotation

A familiar notation can make its retained quantities seem like the only relevant ones. Start with the receiving consequence before selecting a function, graph, schedule or simulation.

Model the phases that actually need shared attention, access or preparation. Charging a participant's time to one task throughout can exclude other work during an unattended phase. When a task consumes a supply, finishing the task does not replenish that stock.

A favorable trace or convenient parameter choice can conceal an allowed failure. Conversely, an overly permissive environment can manufacture an obstruction. Preserve the assumptions that make the example or counterexample relevant.

### MMP.21:7 - Conformance Checklist

When the comparison is used for a decision, the following content must be recoverable from the calculation and its explanation.

| Check | Required content |
| --- | --- |
| Working question | The result and criteria, fixed conditions, open choices and alternatives compared. Who chooses, using which information at that time? |
| Correspondence | What the model represents, with decision-changing omissions and assumptions. |
| Connection | Compatible inputs and outputs, admissible order or overlap, shared state and resources each represented once, capacity at each use and stock available at each withdrawal. |
| Mathematical result | A derivation, construction, bound or reproducible counterexample at the stated scope. |
| Result strength | What solution has been shown to exist, and what holds for every admitted input? Distinguish one feasible schedule, an implementable policy and a guarantee under independent choices. State which joint histories are covered, which runs were observed and what warrants relying on the model. |
| Comparison | Consequences and moved burdens are returned to the receiving criteria without an invented aggregate score. |
| Continuation | The supported decision, unresolved premise or changed-condition return; Method-whole claims remain with B.1.5.CM. |

### MMP.21:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Compare pictures whose underlying arrangements are identical. | Identify the changed relation or finish with a change of description. |
| Infer combined adequacy from isolated component success. | Trace what each operation needs back to what the others or the environment can supply in time (§§4.2–4.3). Derive what follows for the combination. Where completion matters, check what lets the work start and progress (§4.4). |
| Treat associativity as permission to reorder work. | Check where both orders can run. Compare the replies and the states left for subsequent work, even when there is no immediate reply. Verify the required agreements and check every other obligation. |
| Give each branch a private copy of shared state or resources. | Follow all reads and changes to the same state. Recompute the combined load on reusable capacity and the running balance of consumables. |
| Infer a guarantee from one successful run or from different plans for futures the chooser cannot distinguish. | For a report of what happened, limit the conclusion to the runs observed. For a guarantee, cover every required input and continuation. For a deterministic policy, make the same local choice wherever the chooser still has the same information. Check each response and every combination of choices covered by the guarantee. |
| Treat a model's counterexample as an observed work failure. | Check the correspondence and state whether the result is a possibility, an impossibility under assumptions, or an observation. |
| Turn mathematical composition into Method parthood. | Return the mathematical consequence to C.32.MWA.PP; use B.1.5.CM for whole identity and obtaining relations. |

### MMP.21:9 - Consequences

A comparison can expose an impossible deadline, justify regrouping work for a selected result, or locate the interaction that makes one arrangement fail. Some alternatives can be discarded before costly implementation, while others remain useful under different conditions.

The result is narrower than a complete endorsement of a way of working. Unmodeled quality, capability or access can still decide the choice. Additional mathematical detail is worthwhile only when it changes a needed consequence or its support.

### MMP.21:10 - Architectural Rationale

C.32.MWA.PP selects the structures and alternatives that matter to a Method decision. This method adds the construction that makes an interaction calculable: compatible operation domains, retained observations, combined resource demand, and a property or counterexample of the proposed connection.

MATH.17 and MATH.18 supply operations on operations and comparison through interpretations. CMP.14 supplies computational interactions when shared state or communication makes ordinary sequential composition insufficient. C.29 connects those mathematical results to the working situation.

A conditional impossibility can rule out a proposed arrangement under accepted conditions, while an uncertain premise can identify the clarification that matters. Neither result needs a claim that the mathematical components are parts of one Method. B.1.5.CM handles that separate question.

### MMP.21:11 - SoTA-Echoing

The practice question is how to compare interacting method contributions without reducing the decision to isolated scores or expanding every case into a large simulation. The selected line uses a property-specific model, explicit composition conditions and the least costly adequate derivation. The cases in :5.1–:5.3 show why different receiving questions need different retained structure. In :5.4, a change in the requested statistic changes the proposed procedure.

[Flanagan and Godefroid, *Dynamic Partial-Order Reduction for Model Checking Software*, Definition 1](https://patricegodefroid.github.io/public_psfiles/popl2005.pdf#page=3) require independent transitions to preserve each other's availability and commute. **Adapt** the adjacent swap argument in §4.3. For a proposed replacement check whether it can run on the required starts and preserves what recipients can observe and use under the promise. A particular observation can survive the swap even when the operations are dependent.

**Resource composition versus isolated timing or unrestricted simulation.** [Arronategui, Bañares and Colom, *Large scale system design aided by modelling and DES simulation: A Petri net approach* (2025), §§2.2, 4–5](https://onlinelibrary.wiley.com/doi/full/10.1002/spe.3374) develops interpreted components, shared-resource composition and structure-preserving execution. It also distinguishes properties preserved by construction from failures that composition can introduce. **Adapt** this approach in §§4.2–4.4. For a system modeled with Petri nets, interpret each component and establish which properties survive their connection. Use a bound when it settles the question, as in §5.2. When direct analysis is impractical, consider simulating selected conditions if the observed results or a counterexample could change the decision. State which runs you observed and which assumptions they used. A counterexample within the claim’s scope can refute a guarantee. Extending a successful result to other runs needs separate grounds. Reopen the representation when omitted resource or timing behavior changes the comparison.

[Araujo et al., *Strong Bounds for Resource Constrained Project Scheduling: Preprocessing and Cutting Planes*, constraints (9)–(10)](https://arxiv.org/pdf/1909.02737#page=12) distinguish a project supply from renewable capacity in each period. In §4.3 we also account for deliveries during the work. [Cloutier and Quimper, *Augmenting the Cumulative Overload Check with Integral Resource Usage Reasoning*, §3](https://drops.dagstuhl.de/storage/00lipics/lipics-vol379-cp2026/html/LIPIcs.CP.2026.13/LIPIcs.CP.2026.13.html) show how indivisible demands can leave capacity unusable. **Adapt** this stronger check when the simpler load comparison leaves the decision open and the tighter bound warrants its cost.

**Compositional contracts versus whole-model verification.** [Dewes and Dimitrova, *Contract-based Design and Verification of Multi-Agent Systems with Quantitative Temporal Requirements* (AAAI 2025), §§4–6](https://arxiv.org/html/2412.13114v1) supplies a contemporary construction for local obligations, shared requirements and modular verification. Its experiments show a trade-off: smaller component checks can avoid the memory burden of a whole-model check, while their overhead can lose on small specifications. **Adapt** :4.4–:4.6 to check assumption compatibility and reopen dependent conclusions after changes. Retain a short whole-model argument when it suffices. You can check compatibility and revisit dependent conclusions without adopting the paper’s temporal logic, quantitative combination rule or assumptions about computational agents.

For operation regrouping and interpretation, MATH.17 and MATH.18 provide the general mathematical constructions used in :5.1 and :5.3.

These sources supply mathematical and computational modeling methods, not empirical proof that a proposed organizational arrangement improves work. C.39.RQ supplies the situated criteria, and C.29 governs application of the derived consequence. Reopen the comparison when a new source method answers the same practical question with less effort or when a material work distinction defeats the present model.

### MMP.21:12 - Relations

- **MMP.10** supplies the required formulation and answer interpretation; **MMP.18** supplies a joint model when component exchange or shared dependence is still unresolved. Reuse either result within its scope.
- **MMP.8 and MMP.8.SD** construct choices using information available to each participant, including the effect of earlier choices on later observations.
- **C.39.RQ** supplies criteria for this use and their subjects. **C.32.MWA.PP** supplies the broader comparison and receives the derived consequence, moved burden and qualification.
- **B.1.5.CM** resolves a proposed Method whole into supported obtaining relations or a prospective account. Equality or composition of mathematical descriptions does not perform that work.
- **MATH.17** constructs admissible operations and their composition laws. **MATH.18** constructs interpretations and tests what transfers between mathematical accounts.
- **C.29**, with **C.29.1–.3** where needed, supplies subject correspondence, result transfer, computational formulation and realization.
- **CMP.14** constructs and checks computational interaction when shared state, messages or progress matter. Its environment assumptions remain visible in the receiving Method comparison.
- **C.11 and C.11.CRC** supply choice and contribution comparison; **C.18** governs Pareto or retained-alternative treatment; **E.22 and E.23** supply evaluation and improvement. **C.11.DUA** governs whether another observation or trial is worth its burden.
- **MMP.22** addresses construction of a changed Method from a mathematical transformation. Here you can finish with the comparison or with an account of what the change would have to achieve. Check the changed Method separately once you have constructed it.

### MMP.21:End


## MMP.22 - Construct a Way of Working through Mathematical Transformation

> **Status:** Stable

> **Type:** Method pattern
>
> **Normativity:** Normative within the stated use

### MMP.22:1 - Problem frame

Use this pattern to find a different way of doing recurring work by transforming its mathematical description, or to try a transformation you already have in mind. Factoring a repeated operation may let several contributions share preparation. Changing a decision rule may avoid unnecessary work. Replacing an operation by a different construction may make a previously unavailable result obtainable.

Begin with the working difficulty, the contribution you need and what makes it hard to obtain. Where could you split the calculation, share an operation or use another one (§4.2)? Recover what the mathematical objects describe in the work. Derive the changed construction, then turn its operations and conditions into a candidate way of working.

The result is a candidate with a stated practical change, its mathematical grounds and the conditions still needed in the work. A useful result can also be a changed description of the existing method, or a reason that the proposed transformation cannot supply the desired improvement. Such a conclusion can finish the present question.

This method designs through a mathematical model. C.39.RQ supplies criteria for this use, C.32.MWA.PP and MMP.21 compare arrangements, and B.1.5.CM distinguishes a proposed way of working from a Method whose relations obtain. The mathematics is supplied by MATH or the relevant mathematical practice. The additional work here is to construct a practicable change from that mathematical result.

The reader needs an account of the work and enough mathematics to interpret the chosen transformation, or a collaborator who can explain its assumptions and consequence. Use mathematics that expresses the needed dependency; a small equation can be sufficient.

Use an already suitable method without deriving another. When the candidates are already constructed, compare them through C.32.MWA.PP. When only one execution's dates or assignments change under an unchanged rule, the result belongs to planning that Work; it does not yet establish a changed reusable method.

### MMP.22:2 - Problem

A transformed mathematical description can look like an improved method while omitting the action that would realize it. Conversely, a useful transformation may remain an equation because nobody reconstructs the resulting work.

A mathematical argument about preservation has a chosen scope. Two constructions may produce the same final value while requiring different information, changing intermediate results or using the same resource at incompatible times. A mathematical improvement can also depend on a preparation, capability or permission the performers do not have.

The method engineer must recover the proposed working change and determine which conclusions follow from the mathematics, which depend on its correspondence to the work, and which remain unresolved.

### MMP.22:3 - Forces

| Force | Tension |
| --- | --- |
| Mathematical freedom and working constraints | A mathematically valid transformation of an expression may require an unavailable operation or a prohibited change of order. |
| Preserved result and changed means | Output agreement can coexist with different effort, intermediate access or failure behavior. |
| Reuse and independence | Sharing a contribution saves work but can introduce a common failure or stale information. |
| General rule and particular execution | A new reusable procedure differs from moving one task in a schedule. |
| Formal derivation and situated judgement | Mathematics exposes a consequence under assumptions; actual feasibility needs its own grounds. |
| Further assurance and useful completion | A conditional design can answer the current question without an obligatory trial. |

### MMP.22:4 - Solution

*What would we like to change? → What choice or result must survive? → Which operations can we transform together? → What would each performer then do, retain or send? → What changes for the recipient, and at whose expense?*

MATH.17 and MATH.18 supply the transformation of an operation and its preservation or recovery relation. MMP.10 supplies a constraint formulation where one is needed, and MMP.18 helps represent shared contributions and their dependence. The construction here returns from those mathematical results to a reusable working rule. Recover what performers now do, which intermediate contributions remain necessary, and which new inputs, capabilities or support make the change obtainable. Use a supplied correct transformation directly. An equal expression alone is not the changed work.

Relate the existing way of working to its mathematical account. Transform that account, then reconstruct the proposed working operations and their conditions. Establish the claimed mathematical consequence and the correspondence needed to use it. Return the candidate at the strength those grounds support.

#### MMP.22:4.1 - Choose the working change and what must survive it

State the gain sought. If the step to change is still open, trace the desired result back to an operation whose output or cost limits what can be achieved (§4.2). Try changing what that step supplies and trace the consequences for later operations. Compare what they rely on with any promises made. Identify which outcomes must stay the same, which limits apply and where you may offer a different result. A change in one can affect how you test the others.

Identify which performances must constitute the commissioned work, which results can come from elsewhere and what must be available before the end. Which judgements must be independent? Two assessors may each judge the same supplied record if they must form their own conclusions but may share the evidence. For independent observations, establish what has to be independent and why. Trace how each reading is produced. Could shared preparation, equipment or judgement introduce the same error into both? If the calculation relies on statistically independent errors, check the grounds for that assumption too. Repeating a reading can reduce random variation in an average while leaving a shared bias intact. Recover the source of each observation before treating a repeated result as a separate observation (§5.1).

Recover the allowed variation. The method may permit a different order or performer while requiring an independent second observation. A proposed change of that requirement is a separate decision under C.39.RQ; omitting it from the model does not amend it.

#### MMP.22:4.2 - Recover the mathematical operations and their working meaning

If you know which operation you cannot perform or want to avoid, start there. For a new capability, work back from the result or choice you want to offer. Try to obtain it with the available inputs and means to find the first missing operation. For a proposed transformation, locate the operations it changes. Follow each use of each affected result. What must that use be able to distinguish? Recover each operation's input, result and relevant state, including information available when it is performed. If an operation alters its input or the surroundings, include that effect in the account used for the transformation.

**What could replace the operation?** Split it where the result of one step can serve several uses. Try computing a common part once and completing the calculation separately for each use. If the part is itself hard to obtain, compose it with the steps that use it. Can you derive their results directly? For a proposed substitute, try two inputs that give the same substitute value. If a use needs different answers and has no other way to distinguish them, restore the missing distinction. For an exact answer, establish that it is determined by the values available at each use. If several actions would do, [which one still works given only those values](https://fpf.tools/E.18.1:4.2)? Derive the rule and check that all the uses can be served together (§4.4).

Try other combinations of steps whose inputs and outputs fit (MATH.17). Before dropping a variant as equivalent, check what the comparison preserves (MATH.18, MMP.21). Copying a value can differ from obtaining a second observation. Commuting two pure functions can differ from interchanging actions on a shared object. Parallel branches in a mathematical representation do not provide two available performers.

Choose a richer account only when the omitted distinction can change the candidate or its use. A deterministic function can be sufficient for transforming a fixed-data calculation. Stochastic observations need their dependence; shared-state actions need their effects.

#### MMP.22:4.3 - Perform the transformation and derive its scope

Apply the mathematical construction with its conditions. A transformation may preserve an answer, establish a one-way refinement, give a bounded approximation or construct a new family of operations. State which of these conclusions is obtained.

For a preservation claim, compare the original and transformed constructions over the admitted inputs. If R extracts the required result from a construction's outcome, the condition may be:

~~~
R(new(x)) = R(old(x)) for every admitted x.
~~~

The equality covers that result. Include intermediate responses, errors and resource interactions where they matter. Where the new rule has to guide actual work, construct a way to act using what each performer can know in time. Check that the rule can be followed on every input in scope. For a guarantee of success on every occasion, check every behaviour it allows. For a limit on risk, evaluate the rule under the law or bounds that the claim covers (MMP.21 §4.1). Check separately any instruction to perform a particular step. To claim that it narrows the choice, check something further. On the same inputs the old rule must have allowed every behaviour the new rule allows. For strict narrowing find a possibility that was lost. For an extension reverse the inclusion and identify what was gained. Compare whole courses of action when earlier choices constrain later ones. For approximation derive the error bound over the required range.

**When is the choice of a rule fixed?** Suppose each setting determines a function of the input. To claim that the new family allows only functions already available, take any new setting. For each input find the old settings that give the same required result. One old setting must work across **all** those inputs. It exists exactly when these sets intersect. Any matching function supplies such a setting, and any setting in the intersection gives the required function. Test every new setting this way. Once inclusion holds, an old function with no new match proves strict narrowing (§5.1).

If the setting can depend on advance information, repeat the intersection within each group of inputs the performer must treat alike. If one implementation must translate settings, check that it can actually select and install each match in time. Reuse of the same setting across several operations requires their conditions together. Separate matches at successive steps can be incompatible.

**When can a change of order save work?** At each point keep all outcomes consistent with the evidence so far. If none remain, resolve the conflict in the evidence or assumptions before using the model to decide the case. Otherwise stop when the required answer follows for all remaining outcomes and every separately required action and report has been secured. If a later answer cannot change the final decision but could still change a timely warning, include that warning in the required result (C.43 §4.1.1).

For a finite procedure with additive effort, take each step with a positive chance of being reached and multiply its expected cost conditional on reaching it by that probability. Sum over the steps. This works because an unperformed step contributes zero. Count a shared preparation once and include each repeated use at its actual cost. Recompute the probabilities and costs for the proposed order. A change in effort can leave elapsed time unchanged or increase it. For each possible course also determine what must be stored at once and what must pass between performers (§4.4). A smaller expected effort can still leave a method unusable at a peak.

For two checks that can run in either order at fixed costs `c_i` and `c_j`, compare the orders among cases reaching the pair. How often will the second check actually run? Let `q(j after i)` be that fraction when i goes first, and `q(i after j)` the corresponding fraction in the reverse order. Compare `c_i + q(j after i)*c_j` with `c_j + q(i after j)*c_i`. A known dependency can make a second result predictable. A separate requirement to perform the check can still make it necessary (§5.2).

Suppose both checks must pass, their outcomes do not depend on order and **in either order the second check runs exactly when the first passes**. Then those fractions are the pass probabilities `p_i` and `p_j` for the same incoming cases. Starting with i costs `c_i + p_i*c_j` on average. Comparing with the reverse gives `c_i*(1-p_j) <= c_j*(1-p_i)` for i first to cost no more. On the left is the cost of i saved when j goes first and rejects, weighted by the chance of that rejection. On the right is the corresponding saving from starting with i. This comparison requires no independence between the outcomes. A different prefix can change the relevant pass probabilities. Under this continuation rule, with positive costs put the greater conditional chance of rejection per unit of cost first. To extend that ordering to a whole list, check that swapping an adjacent inverted pair leaves the rest of the work unchanged and that one common ordering satisfies the pairwise comparisons after every permissible prefix. With free reordering, successive swaps then produce an order no more costly than any starting order. If the comparisons change, when must you choose? For an order fixed in advance, compare the total expected effort of the permitted orders on the same incoming cases. If you can choose later, compare the remaining work using the information you will then have (§5.2). Use one choice across cases you still cannot tell apart. You can minimize separately in each group when the choices are independent and their costs add. With a shared setting or preparation, compare the complete rules you can implement together, counting the cost of obtaining and retaining the information.

A familiar algebraic rule is usable when its assumptions fit. If a proposed rewrite fails, return the failed condition; do not present the transformed expression as a viable candidate. Consider another construction when a promising alternative remains.

#### MMP.22:4.4 - Construct the changed way of working

Start at a changed step in the calculation. Trace each input to its source. Who could make it available, with what means and authority? Follow the output to its next use. Try assigning the step to a performer with access to the inputs and time to deliver the result. If the same value serves two uses, check whether they may share one preparation. Where practical, compare preparing it at one user’s site or at a shared service with preparing it separately (§5.1). Repeat for the affected steps. Name the change to the reusable rule: what is obtained once or repeatedly, what information is retained, when a branch is selected, or how a contribution is allocated.

Recover the resulting dependencies. Shared preparation needs a usable result, access for its consumers and a rule for when that result ceases to apply. If you move a decision earlier, try making it with what the performer can tell by then. What can you settle across all cases that still look alike? What could you leave until the next reading? For instance, can you choose the form of command now and leave the setting open ([B.5.MPC.IC §4.2](https://fpf.tools/B.5.MPC.IC:4.2))? A removed operation may have supplied a useful intermediate result even if the final calculation no longer uses it. Before withdrawing a measurement, work back from the effect to the commands or settings actually available (B.5.MPC §4.3). For each condition still possible without that reading, which commands meet the limits in every allowed execution? What can the operator set or send in time to obtain one of those commands? Group the conditions by what the operator can tell at the time of choice. Within each group keep the choices that work throughout it. One setting may do this even when it means different commands in those conditions. If the form can be chosen later, check that the same preparation leaves every promised form available to whoever is entitled to choose. Check the other uses of the reading too, including intermediate checks and later changes the team must handle (§4.1 and B.5.MPC §4.8).

**What must be kept or sent?** For each use find when the result could arrive and still leave time to obtain access and check it. Can it arrive exactly at the limit? A schedule can work even if there is no latest permitted arrival. If the time of use is still open, try the plan across the possibilities the sender cannot yet distinguish. Locate every copy and when its holder can release it. Across overlapping intervals add the sizes held in each store. Include temporary copies during a handover. [Find the peak](https://fpf.tools/C.29.BB:4.3) and compare it with available space. Count how much must cross each connection, to whom and in how many transmissions, including repeats. Check when they can all pass. Compare keeping a result, sending it again and repeating the operation where needed. Repetition must still give the required result on the permitted inputs.

Compare the work saved with the extra work of storing, sending and checking under each rule. Identify who gains and whose load increases. Keep effort, peak storage, transferred amounts and completion time separate unless the use supplies a common comparison (§5.1).

Keep the Method question separate from surrounding changes. The candidate may require a tool, capability, permission or assignment; those are conditions for using it. Changing only such a condition can enable the same Method rather than create a new one. A.3.1 determines Method identity; B.1.5.CM constructs and qualifies a claimed Method whole.

Write the proposed rule in the language of the work, with the mathematical account available for deriving or revising it. Read the rule with the operations and conventions available to the engineer. From it derive what the performer would do differently, when and on what grounds. Compare that procedure with the transformation in §4.3. In particular, would the words let someone change a setting that has to stay fixed, or take away a choice the performer must retain? Restore how to make the choice wherever the procedure still depends on an unexplained formula.

#### MMP.22:4.5 - Compare the candidate and return what is supported

For a commissioned transformation, establish that the candidate supplies the required work and justify any claimed gain against its stated basis. For a recommendation among alternatives, compare the incumbent and the serious alternatives with the candidate under the same working requirements. If the change calls for a purchase, [what could we achieve by changing the method with the means already available](https://fpf.tools/C.11.CRC:4.2)? Reuse a sufficient comparison of working arrangements from C.32.MWA.PP. Use MMP.21 where a mathematical comparison could change the choice or is itself required.

Separate the derived consequence from its working assumptions. A formula can establish the expected number of operations under a supplied distribution. It cannot by itself establish the distribution, actual preparation time or a performer's capability.

If earlier checks screened out cases, [work out which outcomes could be recorded](https://fpf.tools/MMP.7:4.3). Which cases would reach the check in its new position? Some may have skipped it before, leaving their outcomes on that check unknown. If order leaves the outcomes unchanged, compare both orders under the same joint law using each order’s own continuation rule (§4.3). If doing one check changes what another would find, model that effect for each order on the same incoming population before comparing. [Bound the difference in expected effort](https://fpf.tools/MMP.7:4.4) over all laws consistent with the recording procedure and available evidence. Allow for sampling uncertainty when the records are a sample. For each law, cancel any finite contribution to expected effort that is the same in both orders. A check may cost the same each time it runs yet contribute more in the order that calls for it more often (§4.3). If the bound settles which order costs no more throughout, the comparison can stop there. Calculate the two totals when the work also requires them. If the answer depends on the missing outcomes, identify which information could settle the choice.

Choose further work through C.11.DUA. An existing result may support retaining the incumbent, adopting a bounded change where authorized, or keeping a conditional candidate for later use. When a trial can change the decision enough to warrant its cost, A.3.1.WT and A.3.1.FT supply the appropriate trial and fit judgement. A.3.1.MI handles a selected introduction.

A.3.1.MV preserves the candidate and its consequential changes when later comparison needs that lineage.

Reopen the affected transformation when an input, dependency, required result or realization condition changes. Retain the parts of the argument and the work that the change leaves valid.

### MMP.22:5 - Archetypal Grounding

These constructed cases demonstrate changes to reusable procedures. Their numerical assumptions are supplied for the calculation; using the candidates in a project requires the corresponding working facts.

#### MMP.22:5.1 - Share preparation while preserving the receiving results

Two engineering analyses use the same fixed set of measurements. Each first converts the source into a common unit and coordinate convention, then derives its own result. Let f be the deterministic conversion, g the first analysis and h the second. The required pair is:

~~~
old(x) = (g(f(x)), h(f(x))).
~~~

The transformation obtains y=f(x) once and distributes that unchanged value:

~~~
new(x) = let y=f(x) in (g(y), h(y)).
~~~

The required results agree for every admitted x when the same conversion and input apply and neither consumer changes y. The proposed working rule is to prepare one shared converted dataset for this pair of analyses, identify the input and conversion used, and let both consumers read that result.

Suppose the conversion offers two settings and we must choose one for the whole batch (§4.3). Can a replacement reproduce every old conversion? Suppose a later request requires the converted field itself. Keep just one binary field. The old settings copy the bit or reverse it. The new settings give a constant zero or a constant one. On either input both families can return either value. But for constant zero the old setting must copy at zero and reverse at one. No single old setting does both. Neither new setting can copy both inputs either. The families are incomparable for a setting fixed in advance. If a performer sees the bit and can reset freely for every item, the two families offer the same outputs item by item.

Suppose conversion takes 12 minutes, the two analyses take 3 and 5 minutes, and preparing access to the shared result takes 1 minute. Summed effort changes from 12+3+12+5=32 minutes to 12+1+3+5=21 minutes under those assumptions. The total effort alone does not determine the completion time when the operations can overlap.

Now put the analyses at different sites. Both already hold the raw data. A third site also holds the same raw data and can do the conversion. Count the storage and transfer of the converted results. In the old plan each can convert locally, store its own 8 MB result and discard it on finishing. Under the new rule the third site stores one 8 MB preparation and sends it separately to each analyst. Suppose it retains that copy until both analysts finish. Each analyst keeps the full copy until finishing. Both receive it before either finishes. At one point the three sites must hold 24 MB altogether, 8 MB at each. If the first analyst can extract what is needed and release the full copy before the second receives it, the three full copies need never coexist. Two messages carry 16 MB in total, excluding overhead. Can the third site hold its copy and deliver both messages in time? If each delivery adds six minutes of staff effort beyond the one for access, the new effort is 33 minutes, one more than before. We save effort exactly when the deliveries together cost less than eleven extra staff minutes (§4.4). Could one analyst prepare for both? If either site can send the result to the other in time on the same terms, a single 8 MB delivery costs six minutes. If the first analyst still needs the copy when the second receives it, the two hold 16 MB between them. The work takes 27 staff minutes.

Now suppose the second analysis receives corrected measurements. Identify what the correction can change in h(f(x)). If both versions yield the same prepared value, it can be shared. Even when the prepared values differ, h may provably use only an unchanged field. Reuse the result whose equivalence is established for this commission, or repeat the affected work. A request for a fresh execution requires that execution.

Suppose instead the work calls for two independent measurements of the same quantity. Copying the first reading does not take the second measurement. Which uncertainty matters? With independent errors of equal variance `s² > 0`, the error of the average has variance `(s² + s²)/4 = s²/2`. Averaging two copies leaves the original error, with variance `s²`. Yet if each error can be −1 or +1 and both can have the same sign, the worst absolute error of the average is 1 either way. The bound alone cannot tell us whether the change is permissible. Recover the dependence with MMP.18 and check the required work under §4.1.


#### MMP.22:5.2 - Change the order of checks without changing the required decision

An administrative procedure accepts a case if and only if checks A and B both pass. The checks do not change the case or each other's outcomes. Either may be performed first, and the procedure stops after the first failure. At first, passing either check leaves the other result open. A takes 6 minutes and passes 90% of cases; B takes 2 minutes and passes 50%. These are supplied proportions for the same incoming population, unaffected by check order. Times are fixed.

With A first, expected effort is 6+0.9\*2=7.8 minutes. With B first it is 2+0.5\*6=5 minutes. Both return the same acceptance decision for every case. The candidate rule is to do B first and run A only after B passes.

The comparison in §4.3 gives the same order directly. Doing B first avoids six minutes of A work on half the cases. Doing A first avoids two minutes of B work on only a tenth. Suppose earlier work also tells us which of two equally frequent classes the case belongs to. In one class A passes 98% and B 2%. In the other, A passes 82% and B 98%. All four combinations occur in each class. The overall pass rates are still 90% and 50%. In the first class B first costs 2.12 minutes on average, against 7.96 for A first. In the second class A first costs 7.64, against 7.88 for B first. If we can choose separately and switching costs nothing, we average 4.88 minutes. A single order chosen before we learn the class still costs at least 5. If finding out the class would add more than 0.12 minutes per incoming case on average, this saving alone would not pay for it.

Now require a report of every failed condition. Without a dependency that determines the other outcome, run both checks, taking 8 minutes. Set the two classes aside. Take a different population with the same overall pass rates. This time passing B guarantees passing A. Per hundred cases, 50 pass both checks, 40 pass only A and 10 pass neither. For the acceptance decision alone, B now suffices in two minutes. If B passes, both conditions hold. If it fails, reject. For the complete report, compare the orders. With A first, failure also implies failure of B. After a pass we still need B, giving `6 + 0.9*2 = 7.8` minutes. Now put B first. If B passes, neither condition failed. If B fails, run A to finish the list. With the given costs and proportions the complete report costs 2+0.5\*6=5 minutes on average. The original decision also took five minutes on average with B first, but A ran on the opposite branch. If the applicant also ordered both actual tests, their performance still takes 8 minutes. Keep the requested report and any separately required performances in the comparison.

If the requirement instead remains the first-failure decision but A supplies information needed to perform B, the proposed order is unavailable. Add the preparation that would make B independently executable and recompute its cost, or retain A first. A lower algebraic value is not a usable method while its required input is unavailable.

The changed reusable screening rule belongs to method design. Scheduling a particular person's A check on Tuesday under the unchanged rule would be a Work-planning result.

### MMP.22:6 - Bias-Annotation

Algebra makes repeated calculation easy to see, which can hide the distinct contributions of people, instruments and organizations. Recover whether repetition provides independence, learning, accountability or access before treating it as duplicate computation.

The small cases use fixed costs and simple outputs. In continuing work, feedback, queues and changing inputs can alter the comparison. Use the corresponding modeling and computational methods when those interactions change the selected transformation.

### MMP.22:7 - Conformance Checklist

The proposed transformation supports its stated use when:

- the working difficulty and desired change are recognizable;
- the mathematical operations have recoverable meanings in the work;
- the transformation's assumptions and retained or changed result are stated;
- the claimed gain follows under a supplied comparison basis;
- the candidate identifies the reusable rule and what each performer can do under it. Where designing the change was commissioned, the proposal explains the choices made in constructing the rule. An application of a supplied rule establishes the contribution it actually produces;
- the revised rule still supplies what other uses of each removed or moved step require,
- under the stated assumptions, the performer can choose each necessary setting in time with the information then available. The settings and other commitments can be met together, and simultaneous demands on each resource fit its capacity,
- the proposal distinguishes established conditions for carrying it out from those still to be met or checked, including access to information, capacity for copies and the capabilities of the performers,
- a derived model consequence is distinguished from an observed working consequence;
- a changed requirement or dependency has a usable return to the affected argument.

These conditions recognize a constructed candidate. Acceptance for a particular use follows from the evidence and decision appropriate to that use.

### MMP.22:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Failure | Repair |
| --- | --- | --- |
| Treat an equal expression as an implemented change | No performer has a different reusable rule | Trace a transformed operation from its inputs to its users. Identify who could do what differently on future occasions and what that would take (§4.4). If the work stays the same, report what the new description gives you. |
| Preserve only the final value | An early result, explanation or independent contribution can disappear | Follow every use of the steps you would change. Check what must reach whom and by when, including grounds for an explanation and any work someone must perform independently (§§4.1–4.2). |
| Remove a repeated operation without recovering its role | Shared failure or stale input replaces an independent or updated contribution | Trace what each repetition contributes (§4.1). Check whether the users may share its result, need fresh evidence or must each reach their own judgement. Retain any required performance even if its outcome is known (§4.3). |
| Read a parallel expression as available capacity | The candidate assumes resources that cannot perform the work together | From the steps in each branch, find who could perform them, with what resources and for how long (§4.4). Try assignments and orders that fit the available times. If demands conflict, could you separate the step that needs the shared resource? Check combined loads, deadlines and costs (MMP.21 §§4.3–4.5). |
| Choose a smaller model cost with missing inputs | The preferred ordering cannot be performed | Recover the prerequisite and recompute the alternative |
| Demand a new trial for every conditional design | Further evidence can cost more than it changes the decision | Use C.11.DUA and return the supported candidate or incumbent |

### MMP.22:9 - Consequences

Mathematical reasoning can produce a new method candidate. When a transformation fails, the failed condition identifies what would have to change.

The method can reduce repeated work, change information timing or expose an unavailable operation. It may also require new support or transfer burden to another participant. A transformed rule becomes useful only at the scope where its correspondence and realization conditions hold.

A candidate can redistribute operations among performers. The mathematical construction exposes the required contribution; capability and authority still determine who can provide it.

### MMP.22:10 - Architectural Rationale

Methods are the subject of this design activity. Mathematical operations supply a studied way to represent, transform and reason about them. A working operation and its mathematical representation therefore remain connected without becoming the same object.

The construction has two returns that must remain distinguishable. A mathematical transformation can improve the description or computation of an existing method. It can also suggest changed working operations. Reconstructing those operations, dependencies and conditions is what turns the latter into a method candidate.

Use MMP.21 to derive consequences of proposed arrangements. Use this pattern to turn a mathematical transformation into a candidate working rule. MATH retains the mathematical constructions; C.39.RQ supplies criteria for this use, C.32.MWA.PP compares practical arrangements, and A.3.1.MV preserves a consequential variant and its evidence.

### MMP.22:11 - SoTA-Echoing

**Where can we reuse a known way of working?** We **adapt** [Ralytė and Rolland’s assembly method, §§3–4](https://cui.unige.ch/~ralyte/publications/CAISE01%28Ralyte-Rolland%29.pdf#page=5). The authors select method chunks for the project and check the coverage of the assembled method. Here select each contribution for what it would supply to the work. Try the combination with the inputs and help each performer would have. Check both what reaches the recipient and which steps the performers must carry out themselves (§§4.1, 4.4). If direct assembly suffices, stop there.

**Can we move a check forward?** We **adapt** Reijers and Limam Mansar’s [comparison of redesign practices, §§4.3.1–4.3.3](https://hreijers.win.tue.nl/H.A.%20Reijers%20Bestanden/BPRpractices.pdf). The rejection chance per unit of effort guides the pairwise choice. In §4.3 use the chances after the actual earlier work and derive when the rule orders a list. First establish when the second check must run in each order. Change the required report or the inputs and the cheaper order may no longer suffice (§5.2).

**Which family of rules remains?** **Adapt** [Khatri and colleagues, *On the Anatomy of Attention*, v2, Definition 3.1 and Appendix A.2](https://arxiv.org/pdf/2407.02423v2). In [§5](https://arxiv.org/pdf/2407.02423v2#page=8) the authors combine operations for preparing and applying attention, limit the diagrams considered and use two rewrites to remove redundant variants before training. Section 4.2 uses that way of generating alternatives. A rewrite that saves a step can also remove an observation we need (§5.1). Filling an open operation can restrict the functions expressible by the whole. For an actual family, §4.3 checks a single setting across the inputs to which it must apply. Pointwise agreement on available outputs misses that restriction (§5.1). Check any shared settings explicitly (Remark A.32). Neither formal specialisation nor equality proves equal training, learned parameters or performance on another task.

**Which savings reach the user?** We **adopt** the distinction between volume moved and message count from [Ballard and colleagues, *Minimizing Communication in Linear Algebra*](https://arxiv.org/abs/0905.2485). Their lower bounds depend on the computation model. In §4.4 trace the copies and their lifetimes under the proposed working rule. We **adapt** the resource and timing questions in [Dijkman, *Business Process Optimization* (2025)](https://research.tue.nl/en/publications/business-process-optimization/) to the choice between storing, sending and recomputing. Combining these checks with §4.3 can rule out a change that saves operations (§5.1).

The serious alternative is to adapt a familiar method directly or use a redesign heuristic without a mathematical model. Keep that cheaper route when it settles the consequence. Mathematical construction earns its effort when it exposes a consequential dependency, establishes a useful preserved result or produces a candidate otherwise difficult to obtain. A new source or technique reopens this choice when it changes those possibilities under the working conditions.

### MMP.22:12 - Relations

- **MMP.10** supplies a constraint formulation and its answer interpretation; **MMP.18** supplies a joint model when component exchange or shared dependence is unresolved. Reuse either result within its scope.
- **C.39.RQ** supplies criteria for this use and appraises a disputed criterion.
- **C.32.MWA.PP** compares arrangements; **MMP.21** constructs and interprets their mathematical comparison.
- **B.1.5.CM** distinguishes a candidate account from obtaining Method relations.
- **MATH.17** constructs operations and transformations of them; **MATH.18** compares accounts and preserved consequences.
- **C.29** supplies correspondence between a mathematical account and its subject. **C.29.1** transfers the consequence at the justified scope.
- **MMP.11** supplies a family for an unknown relation; **MMP.8** formulates information-dependent choices.
- **CMP.12** constructs transformations of computations, and **CMP.14** constructs interactions between them when those are the operations being changed.
- **A.3.1.WT and A.3.1.FT** supply a selected trial and fit judgement; **C.11.MV** evaluates worth, **A.3.1.MV** maintains consequential candidate lineage, and **A.3.1.MI** handles introduction.
- **C.11.DUA** chooses worthwhile further inquiry; the existing portfolio and improvement methods retain complementary candidates and their development.

### MMP.22:End
