# Computational Thinking DPF

**DocID:** `CMP` within **FPF Library**.

> A pattern language for constructing, understanding, analyzing and transforming algorithms, including their interpretation and interaction.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Version:** 22 November 2026
- **Status:** Eternal alpha: a repertoire open to correction and extension.
- **License:** © 2026 Anatoly Levenchuk. Original framework text: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Cited sources retain their own terms.
- **Publication:** [FPF Library repository](https://github.com/ailev/FPF)

Computational Thinking here means algorithmics within computer science: reasoning about effective ways to obtain and transform representations and to maintain required behavior. Begin with what the work needs to obtain or do, even when no algorithmic problem has yet been recognized. The Readme shows how to enter that inquiry. The Architectural Reference explains computation, its grounds, and how the methods work together; the Table of Contents gives direct entries to their complete constructions. A description can itself be an input to an interpreter, translator, analyzer or learner. A useful computation can return an answer or continue responding to an environment.

The reference code **CMP** names this DPF. Its numbers are stable pattern addresses; § shows position within a Part. Numerical algorithms are one application alongside symbolic, discrete, randomized and learning procedures. A computing device enters when its operations or physical limits matter to the algorithm or its realization.

This publication belongs to the [Foundational Thinking DPF Suite](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/README.md). Its [Reference (Foundational)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/FOUNDATIONAL-THINKING-DPF-SUITE-REFERENCE.md) explains the mathematical, physical, computational and methodological connections. References such as C.29.2 and B.5.MPC name patterns in [FPF Core](https://github.com/ailev/FPF/blob/main/FPF-Spec.md). Open a supplier when its contribution is needed; revisit a receiving conclusion when that contribution changes.

To cite this edition: Anatoly Levenchuk, *Computational Thinking DPF*, [FPF Library repository](https://github.com/ailev/FPF). Include the version date shown above.

# Table of Contents

## Public units

| Unit | Title | Use |
| --- | --- | --- |
| Readme | [Computational Thinking - Readme](#computational-thinking---readme) | Work from the observations a computation must produce to the operations it needs. Follow worked connections between methods. |
| Architectural Reference | [Computational Thinking DPF Architectural Reference](#computational-thinking-dpf-architectural-reference) | Understand the connected methods, their rationale, sources and limits. |
| CMP.Reference:1 | [Problem frame and the algorithmic difficulty](#cmpreference1---problem-frame-and-the-algorithmic-difficulty) |  |
| CMP.Reference:1.1 | [A description specifies a family of possible processes](#cmpreference11---a-description-specifies-a-family-of-possible-processes) |  |
| CMP.Reference:1.2 | [Mathematical, physical and algorithmic grounds cooperate](#cmpreference12---mathematical-physical-and-algorithmic-grounds-cooperate) |  |
| CMP.Reference:1.3 | [Build a whole, introduce a level, and generalize deliberately](#cmpreference13---build-a-whole-introduce-a-level-and-generalize-deliberately) |  |
| CMP.Reference:1.4 | [Descriptions can be computed with, and ways can be obtained](#cmpreference14---descriptions-can-be-computed-with-and-ways-can-be-obtained) |  |
| CMP.Reference:1.5 | [A computation can be part of a larger computational practice](#cmpreference15---a-computation-can-be-part-of-a-larger-computational-practice) |  |
| CMP.Reference:1.6 | [Use the grounds to choose and revise a method](#cmpreference16---use-the-grounds-to-choose-and-revise-a-method) |  |
| CMP.Reference:2 | [Forces that shape the construction](#cmpreference2---forces-that-shape-the-construction) |  |
| CMP.Reference:3 | [The methods and their connections](#cmpreference3---the-methods-and-their-connections) |  |
| CMP.Reference:3.1 | [Construct an algorithm](#cmpreference31---construct-an-algorithm) |  |
| CMP.Reference:3.2 | [Control error and computational cost](#cmpreference32---control-error-and-computational-cost) |  |
| CMP.Reference:3.3 | [Interpret, transform and compose computations](#cmpreference33---interpret-transform-and-compose-computations) |  |
| CMP.Reference:3.4 | [Constituent actions in ongoing work](#cmpreference34---constituent-actions-in-ongoing-work) |  |
| CMP.Reference:4 | [Worked connection - One best selection becomes every best selection](#cmpreference4---worked-connection---one-best-selection-becomes-every-best-selection) |  |
| CMP.Reference:5 | [Use checks, assumptions and recurring failures](#cmpreference5---use-checks-assumptions-and-recurring-failures) |  |
| CMP.Reference:6 | [Consequences and Architectural Rationale](#cmpreference6---consequences-and-architectural-rationale) |  |
| CMP.Reference:7 | [Shared sources, alternatives and relations](#cmpreference7---shared-sources-alternatives-and-relations) |  |

## Part A - Construct an algorithm

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [CMP.1 - Solve One Problem through Another or Transfer a Limit (Computational Reduction)](#cmp1---solve-one-problem-through-another-or-transfer-a-limit-computational-reduction) | Stable | reduction; solver reuse; input conversion; answer recovery; computability; complexity. Can this problem be solved through another one, and in which direction does a limit transfer? | C.29.2 for the required answer and computational model; MATH.17/.18 for composition and interpretation. |
| 2 | [CMP.2 - Derive a Recursive Procedure from a Problem Decomposition](#cmp2---derive-a-recursive-procedure-from-a-problem-decomposition) | Stable | recursion; decomposition; induction; sufficient return; termination. What must smaller problems return so that their answers construct the required whole? | MATH.4/.12 for inductive or extracted constructions; C.29.2 for the computational formulation. |
| 3 | [CMP.3 - Share and Schedule Repeated Subcomputations](#cmp3---share-and-schedule-repeated-subcomputations) | Stable | memoization; dynamic programming; sharing; dependency order; effects; storage; recomputation. Which repeated subcomputations can share an answer, in what order, and what should be retained or recomputed within the memory limit? | CMP.2 for the recurrence; CMP.10 for representation and operation costs. |
| 4 | [CMP.4 - Construct Computational Search with Justified Exclusions](#cmp4---construct-computational-search-with-justified-exclusions) | Stable | search; branch and bound; pruning; witness; completeness; interruption. Which alternatives can be excluded while preserving the requested answer? When can I discard an unsuccessful program that I might still extend? If I change a working program, what might I lose the ability to try (§4.3.1)? | MATH.20 for bounds; CMP.5 for relaxation; MMP.10 for a subject constraint formulation when needed. |
| 5 | [CMP.5 - Bound an Optimum or Recover a Feasible Candidate through a Relaxed Problem](#cmp5---bound-an-optimum-or-recover-a-feasible-candidate-through-a-relaxed-problem) | Stable | relaxation; feasible recovery; upper and lower bounds; approximation. How can an easier problem improve or bound an answer to the original problem? | MATH.20 for comparison; CMP.4 for bounded search; CMP.8 for controlled approximation. |
| 6 | [CMP.6 - Derive an Iterative Computational Update from Local Information](#cmp6---derive-an-iterative-computational-update-from-local-information) | Stable | local search; iterative update; neighborhood; step choice; noisy feedback; stopping. What does an admissible local change improve, and what follows on stopping? | MATH.10/.20/.21 for variation, bounds or convergence; CMP.7 for learning that needs an update. |
| 7 | [CMP.7 - Construct a Learner from Examples and Feedback](#cmp7---construct-a-learner-from-examples-and-feedback) | Stable | learning algorithm; rule class; inductive restriction; feedback; training fit; generalization. How does the learner select a rule from training examples? What warrants its use on new inputs? | CMP.4/.6 for selection or updating; MMP.7 for a modeled data source; C.11.DUA for consequential additional inquiry. |

## Part B - Control error and computational cost

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [CMP.8 - Construct an Approximate Computation with Controlled Error](#cmp8---construct-an-approximate-computation-with-controlled-error) | Stable | approximation; scaling; discretization; finite stopping; rounding; conditioning. How can a permitted error reduce computation while retaining the answer quality needed next? | MATH.20/.21 for bounds and convergence; CMP.3/.10 for shared computation and representation. |
| 2 | [CMP.9 - Construct a Randomized Estimator or Sampling Procedure](#cmp9---construct-a-randomized-estimator-or-sampling-procedure) | Stable | randomized algorithm; sampling; estimator; proposal; dependence; stopping time. Which random procedure supplies the required law or finite-run estimate? | A supplied probability target, with MMP.7 where modeled; CMP.10 for access and storage. |
| 3 | [CMP.10 - Choose a Computational Representation for Its Access and Update Operations](#cmp10---choose-a-computational-representation-for-its-access-and-update-operations) | Stable | data structures; representation; queries; updates; conversion; arithmetic; memory. Which representation makes the required operations affordable? | CMP.2/.3 for compositional summaries and shared work; MATH for preserved structure. |
| 4 | [CMP.11 - Derive a Computational Lower Bound from Indistinguishable Inputs](#cmp11---derive-a-computational-lower-bound-from-indistinguishable-inputs) | Stable | lower bound; adversary; indistinguishable inputs; decision tree; communication; error. What must every algorithm in this model observe or communicate? | MATH.19/.20 for argument and bound; CMP.1 for reduction; C.29.2 for the cost model. |

## Part C - Interpret, transform and compose computations

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [CMP.12 - Construct an Interpreter or a Meaning-Preserving Translation](#cmp12---construct-an-interpreter-or-a-meaning-preserving-translation) | Stable | interpreter; compiler; semantics; binding; environment; control; observable behavior. How does an expression execute, and what must its translation preserve? | MATH.5/.17/.18 for expression composition and interpretation; C.29.3 when realizing the primitives. |
| 2 | [CMP.13 - Construct a Computational Abstraction for the Property Being Asked](#cmp13---construct-a-computational-abstraction-for-the-property-being-asked) | Stable | abstract interpretation; reachable states; sound approximation; fixed point; refinement. Which cheaper computation supports this property, and can its counterexample occur? | MATH.2/.18 for identification and interpretation; CMP.3/.4 for scheduling and exploration. |
| 3 | [CMP.14 - Compose Interacting Computations through Their Required Observations](#cmp14---compose-interacting-computations-through-their-required-observations) | Stable | concurrent algorithm; shared state; protocol; atomicity; interference; progress. Which interactions preserve the required whole behavior? | CMP.3/.10/.12 for dependencies, representation and semantics; C.29.3 for implementation assumptions. |
| 4 | [CMP.15 - Compose Independent Extensions of Data Variants and Operations](#cmp15---compose-independent-extensions-of-data-variants-and-operations) | Stable | expression problem; independent extension; data variants; operations; open recursion; joining implementation; dispatch; separate compilation. How can separately added forms and operations work together without changing old modules? | CMP.12 for interpretation; CMP.14 when interactions change observations; NOT.2 and NOT.3 for new expression structure and meaning. |
| 5 | [CMP.16 - Construct Computational Units and Operations for a Required Whole](#cmp16---construct-computational-units-and-operations-for-a-required-whole) | Stable | computational abstraction; units and operations; constructors; invariant; closure; refinement; composition. How can the units and allowed operations be changed together so that the required whole can be obtained and justified? | C.29.2 for the computational question; MATH.17/.18 for composition and interpretation; CMP.2/.10/.12/.14 for recursive construction, storage, execution meaning and interaction. |

# Computational Thinking - Readme

## Practical entries

Bring a need to obtain something, distinguish alternatives, maintain a response or change the way work is done. The computational question is how available operations could produce the required observations across the intended cases. The operations, representation and organization may themselves need to be invented. A mathematical description of the desired answer, a working device and one successful execution each leave different questions open.

Think of a computational description as a way of specifying a family of possible processes. Inputs, retained state, primitive operations and interactions determine which processes can occur; an interpretation says what their observations mean. The description can then be implemented, analyzed, transformed or supplied as data to another computation. This view includes numerical and symbolic work, search and learning, and ongoing interaction. It lets you change the way a result is obtained instead of only executing an existing recipe faster.

If the computational question is not yet clear, use FPF C.29.2 to connect the receiving need to represented information, required observations, available operations and resources. Then follow the difficulty that the formulation exposes. An adequate known algorithm can finish the inquiry. A missing way to assemble useful operations may need [CMP.16](#cmp16---construct-computational-units-and-operations-for-a-required-whole); a missing argument or an unavailable physical operation may need a different supplier. CMP.Reference:1 explains these grounds and their consequences before the method-family map in :3.

The examples below show how one method's result makes another method usable, including where to branch or return when a condition changes. Use the Table of Contents and the patterns' own `Use this when` and `Problem frame` for other questions. A sufficient existing answer can settle the question. Consult a method when you need its contribution.

For example, [CMP.10 - Choose a Computational Representation for Its Access and Update Operations](#cmp10---choose-a-computational-representation-for-its-access-and-update-operations) can settle how to make one membership query in an existing unsorted list: a scan may suffice, with no new index to build. Many later queries or a different update workload can change that choice.

You can ask an assisting agent, “Explain this and give me your comments in the language of my work, without framework jargon.” For a question about a run, ask it to follow the input through the operations and say what observation answers the question. For help designing the computation yourself, give it the recipient's use and the operations already available. Try your own choice of units and connections. At a join, hold fixed everything the next operation can use by then, including retained state and other observations. Vary an allowed input or interaction. If that operation would have to give incompatible results, it needs more to go on (CMP.16 §§4.1–4.5). An agent can help look for such a pair. When several answers would serve, ask it to find one that the next operation can produce and use across all the cases it cannot yet distinguish (CMP.11 §4.2). When entrusting design to a capable agent with the needed access, ask for the construction and its grounds over the commissioned cases.

### CP-DESCRIPTION-TO-BEHAVIOR - A notification rule becomes an ongoing service

- **Situation:** You want messages from a named sender to trigger an immediate notification, while other messages wait for a later digest. A rule can be stated, but that statement does not yet define the behavior of the service.
- **Question:** What information and operations make the rule executable, and which changes require another computational organization?
- **First useful result or blocker:** An executable rule connected to its message and notification operations, with explicit conditions on identity, repetition and timeliness, or the unavailable information or operation that prevents that behavior.
- **Start with:** C.29.2 for the computational question. Use [CMP.16](#cmp16---construct-computational-units-and-operations-for-a-required-whole) if the units and operations still need construction; use [CMP.12](#cmp12---construct-an-interpreter-or-a-meaning-preserving-translation) when a rule description needs interpretation. A known adequate implementation can be used directly.
- **Stop or return:** Stop when the required behavior is available with adequate grounds. A different source of messages, required observation or failure condition reopens the construction that depends on it.

Start with an admitted event containing a sender identifier, message identifier and content. Suppose sender identity is supplied reliably, events arrive once in order, and a notification operation is available. An interpreter can read a description such as `If(SenderIs(Vasya), Notify, AddToDigest)`: test the supplied identifier and perform the selected action. CMP.12 derives the meaning of those constructors and their composition. Defining the description as data also permits a later tool to translate or analyze rules.

Find out what the recipient means by *immediate*. Check separately what, if anything, the service promises and which event starts the clock. Decide whether the receiver needs an eventual response, a bound after receipt, or a bound after the message was sent. The last bound also depends on message transport. Start from what the recipient must still be able to do. Work back through that action to find when notice could still help. Allow time for delivery and recognition. Check whether reaching the limit exactly is too late. Check whether the service records dispatch, receipt or actual display. An interpreter that selects the correct action does not establish any of these timing guarantees by itself. C.29.3 connects computational operations to an actual executor and readout; the receiving work supplies the useful deadline and the consequences of missing it.

Now the transport may repeat a message. Re-executing `Notify` can duplicate an external effect, even if rule evaluation is a pure function. A message identifier and retained delivery state can support a changed operation, but recording before or after sending leaves different crash cases. CMP.14 develops the interaction and failure conditions; the Readme's retry case below shows why a repeated logical request needs a different argument from a cached function result. CMP.10 helps select storage only after the required identity and retention conditions are known. Deleting delivery state after an arbitrary interval cannot preserve a promise covering later repetitions.

If messages must instead be classified by urgency inferred from content, the known sender test no longer supplies the decision rule. An agreed content rule may already define urgency. Interpret it and establish what to return on the admitted messages. Where the receiving work instead calls for learning a rule from examples or feedback, CMP.7 constructs the learner, its candidate rule family, feedback and conditions of further use; CMP.4 or CMP.6 can supply its search or update. Better training fit does not establish the future error rate, and classifier quality does not establish delivery behavior. A change to inference can therefore preserve the notification protocol while reopening the evidence for classification.

This one use can involve an interpreted description, learned behavior and an interacting realization without making all three compulsory. Their connection follows from what the service must do and what its environment supplies. The full methods explain the respective constructions.

### CP-INDEPENDENT-EXTENSIONS - A new data form and a new operation must work together

- **Situation:** One contributor adds a data variant while another adds an operation; their separate extensions leave the joint case undefined.
- **Question:** Who supplies the missing behavior, how is it selected, and which old uses remain unchanged?
- **First useful result or blocker:** A composition covering the required pairs, with an explicit joining implementation, or a named unsupported or conflicting pair.
- **Start with:** [CMP.15 - Compose Independent Extensions of Data Variants and Operations](#cmp15---compose-independent-extensions-of-data-variants-and-operations). Use CMP.12 when the interpretation itself still needs construction; use CMP.14 when shared state or changes during execution affect the result.
- **Stop or return:** Keep a sufficient closed design when independent extension adds no useful freedom. A new required pair, changed meaning or changed dispatch rule reopens the affected composition.

For example, one extension supplies nonrecursive lexical `Let` and its evaluation, while another supplies free-variable analysis for the old arithmetic forms. Combining the modules leaves `FreeVariables(Let)` to be written. The binding covers only the body. Remove the bound name from the body's free names before combining them with the free names of the value expression. CMP.15 §4.3 derives the rule. Section 5.1 identifies where it is needed, and §§5.2–5.3 show an executable assembly and a typed alternative. Successful registration alone cannot establish that meaning.

### CP-TRANSLATION-SCOPE - A translation works on test inputs; which executions does it preserve?

- **Situation:** Expressions have been translated to a machine with different arithmetic, and a few successful tests do not settle the permitted input range.
- **Question:** Under which input conditions does the translated program preserve the required result?
- **First useful result or blocker:** A source-to-target correspondence with an established input condition, or a concrete mismatch or unresolved condition preventing that claim.
- **Start with:** [CMP.12 - Construct an Interpreter or a Meaning-Preserving Translation](#cmp12---construct-an-interpreter-or-a-meaning-preserving-translation). If the correspondence depends on a property of possible executions, use [CMP.13 - Construct a Computational Abstraction for the Property Being Asked](#cmp13---construct-a-computational-abstraction-for-the-property-being-asked) to obtain that premise.
- **Stop or return:** Use a sufficient correspondence on its established scope. Changed inputs or machine operations reopen the affected premise. An abstract warning alone is not a demonstrated failing execution.

For example, the source computes `(x + 1) * (x - 2)` with unbounded integers. The target uses unsigned 8-bit arithmetic, wrapping modulo 256. CMP.12 specifies evaluation and translation: evaluate each operand in order, pop the right operand before the left, and append the expression's result without changing an existing stack prefix. At `x = 5`, both executions produce 18. That test does not establish correspondence for other inputs.

Suppose the allowed integers satisfy `2 <= x <= 16`. CMP.13 can compute ranges at the expression's intermediate steps: `x + 1` lies in `[3,17]`, `x - 2` in `[0,14]`, and their product in `[0,238]`. These ranges cover every source execution under the stated input condition. No arithmetic intermediate overflows the target range. This discharges the arithmetic premise of CMP.12's correspondence argument. The code must also preserve operand order and earlier stack entries. It needs three free stack entries at its peak (CMP.12 §5.1).

Now allow `x = 17`. The source returns 270 and the target 14. The changed range calculation warns that wrapping is possible; this concrete execution establishes a mismatch. Return to CMP.12 to choose wider arithmetic, retain a justified input restriction, or explicitly change the intended arithmetic. Do not “repair” the analyzer by removing a real input. For a different abstract warning, CMP.13 checks the proposed execution against the original computation. If reconstruction establishes that a lost distinction produced an impossible path, refine that distinction; failure to resolve a path is not proof that it is impossible.

The same connection can supply a premise about control, binding, errors or effects, but it needs an abstraction for that property and the actual execution rules. A range argument establishes none of those other properties by itself. The direct patterns give those constructions beyond this arithmetic example.

### CP-ANSWER-UNDER-LIMITS - Obtain the answer the work needs within available resources

- **Situation:** A finite selection problem is expensive; changing from one best selection to every best selection can invalidate a shortcut.
- **Question:** How can construction, sharing, bounds and retained information preserve the answer now required?
- **First useful result or blocker:** An answer-producing procedure with justified exclusions and sufficient reconstruction information, or the specific resource limit it cannot meet.
- **Start with:** [CMP.2](#cmp2---derive-a-recursive-procedure-from-a-problem-decomposition), then [CMP.3](#cmp3---share-and-schedule-repeated-subcomputations) when subproblems repeat. A useful bound from [CMP.5](#cmp5---bound-an-optimum-or-recover-a-feasible-candidate-through-a-relaxed-problem) can justify exclusions in [CMP.4](#cmp4---construct-computational-search-with-justified-exclusions).
- **Stop or return:** Stop at the answer sufficient for the work. Changed data, completeness or permitted error reopen the choices that depended on them; a faster value computation need not retain every witness.

Do you need a value, one best selection, all best selections or an approximation? Have the smaller problems return enough to assemble that answer. For maximization compare an attained value `L` with a proven branch upper bound `U`. A feasible point of a relaxation alone supplies no such bound. For one optimum prune at `U ≤ L` if you can recover a selection attaining `L`. For all, prune by this bound only at `U < L`. Equality can hide another selection. Preserve tied choices and item identities or a way to reconstruct them. Recheck the bounds when options change.

[CMP.Reference §4](#cmpreference4---worked-connection---one-best-selection-becomes-every-best-selection) derives the recurrence, bounds and cost of retaining or recomputing choices (CMP.10). Listing the answers alone can cost more than computing their value. For an allowed approximation use [CMP.8](#cmp8---construct-an-approximate-computation-with-controlled-error). For a lower bound on what any algorithm must spend, establish the access and cost model under [CMP.11](#cmp11---derive-a-computational-lower-bound-from-indistinguishable-inputs).

### CP-RETRY-AND-RECOVER - Share calculations without merging requests or repeating their effects

- **Situation:** Requests repeat expensive calculations, replies can be lost, and a restart can erase some remembered results.
- **Question:** Which work may be shared while each logical request still has its required effect and reply?
- **First useful result or blocker:** Distinct reuse and request identities, a retention rule and a composed procedure, or the missing atomic operation or delivery condition.
- **Start with:** [CMP.14](#cmp14---compose-interacting-computations-through-their-required-observations) for required observations; [CMP.3](#cmp3---share-and-schedule-repeated-subcomputations) for reusable calculations; [CMP.10](#cmp10---choose-a-computational-representation-for-its-access-and-update-operations) for retained records. Return their results to CMP.14's interaction argument.
- **Stop or return:** Keep a sufficient existing procedure. Changed effects, record retention or failure conditions reopen the affected claim. At-most-once effects alone promise neither a reply nor a deadline.

**Which result may you reuse?** Each request adds `f(x)` to a counter and returns the value just after its addition. Independent requests can share the pure calculation of `f(x)` when its inputs and version make the amount interchangeable (CMP.3). Losing a cache entry costs recomputation. Losing a completion record can cause a second addition (CMP.10).

Give each logical addition a fresh identifier. Retry with the same identifier and payload. A lost reply leaves the effect unknown. In one atomic operation recover the original reply for a completed request, or add the amount and record the identifier, payload and reply for a new one. Send the reply afterwards. A retry must recover its old reply even after another addition.

Keep effect and completion together across restarts. Retain the record while any duplicate can arrive. For an external effect establish the service’s guarantee across the crash interval. [CMP.14 §5.2](#cmp1452---a-retry-must-refer-to-the-same-logical-operation) derives the retry rule and the delivery and processing conditions for eventual response.

# Computational Thinking DPF Architectural Reference

## CMP.Reference:1 - Problem frame and the algorithmic difficulty

Use this language when you need to obtain, understand, analyze or change an effective way of computing. The work can concern a finite answer, a continuing response, a learning rule, or several processes whose interaction matters. A practitioner may design the way, inspect one proposed by an AI agent, explain its grounds, or change the division of computation among descriptions, implementations and performers. The first difficulty can precede a recognizable algorithm: what should count as an input, an operation, a state or a useful observation is still open.

The domain is algorithmics within computer science. Its connected subject is effective computation: how descriptions and operations generate possible processes, how those processes obtain meaningful results, how computational ways can themselves be obtained and changed, and what limits their use. A repertoire of named algorithms supplies examples and reusable means; it does not replace this subject. A physical mechanism, an organizational responsibility and a subject model need their own explanations when the computational account depends on them.

### CMP.Reference:1.1 - A description specifies a family of possible processes

Distinguish a computational description from an execution. A description gives rules for operations, choices, state change and interaction under a computational model. An execution is one process admitted by those rules with particular inputs and environmental behavior. The same finite description can admit indefinitely many inputs and executions. It can describe a calculation that returns, a generator that yields further values, or a service that remains available for events. A nondeterministic schedule or random choice can admit several executions even for one input.

This distinction makes an algorithmic guarantee possible and limits it. A guarantee concerns an admitted family, not just the trace that was inspected. One test can expose a counterexample; a general claim needs an argument appropriate to that family. Conversely, a failure outside the admitted conditions does not establish a failure within them, although it may show that the conditions do not serve the actual work. CMP.1 transfers obtainability or a limit only through its justified conversion; CMP.11 derives a resource limit from what every allowed computation must distinguish.

An effective operation is available at a stated level. Comparing two bounded words, evaluating a supplied function, requesting a remote result and choosing a mathematically existing witness are not interchangeable primitives. If a needed operation is missing, its name is a construction obligation. Another algorithm may implement it, a physical system may supply it under qualified conditions, or no suitable means may yet be known. C.29.2 develops that formulation and returns to it when the proposed operations do not obtain the required answer.

The recipient determines the relevant observations. A final number can suffice for one calculation. Another use needs an attaining object, the order of emitted events, an error, an exception, termination, or continued responsiveness. For interaction, identify who must still be able to choose each next action. An abstract step can correspond to several implementation steps, but a correspondence that ignores visible intermediate behavior can fail in an interacting context. CMP.12 develops the execution meaning; CMP.14 handles consequential interaction. Keeping those observations explicit prevents a successful value calculation from being mistaken for the required whole behavior.

### CMP.Reference:1.2 - Mathematical, physical and algorithmic grounds cooperate

Mathematical thinking constructs objects, operations and relations, and establishes consequences under assumptions. It includes synthesis and constructive proof, not only checking a finished proposal. A definition or existence proof can nevertheless leave an effective obtaining operation unspecified. MATH.4 and MATH.12 supply constructive arguments; CMP.2 uses such arguments to obtain base cases, recursive questions and a sufficient join. The computational contribution includes whether the stated choices can be carried out and what their unfolding costs.

Physical thinking investigates possible and actual processes, the interactions and conditions that produce them, and the observations that support or challenge an account. It too constructs explanations and arrangements. A device's physical evolution becomes a realization of a computation only through a justified relation among preparation, evolution and interpreted readout. C.29.3 develops this relation. A formal instruction to perform an indivisible update does not establish that a particular device or service supplies it; a fast measured response does not establish all of the algorithm's permitted behaviors.

Algorithmic thinking concentrates on effective organization: which operations obtain the wanted observations, how their composition and interpretation work, which ways can be generated or transformed, and how information and resource conditions constrain the result. Its arguments can be mathematical, and its implementations physical. These contributions overlap and answer different questions.

For example, a mathematical account can prove that a composed operation preserves a quantity. The algorithmic account must obtain that operation from available steps, cover its admitted inputs and account for progress and cost. A physical account must establish that the prepared arrangement supplies those steps and observations at the intended scale. A changed arithmetic primitive, communication delay or observable event can invalidate one connection while leaving the other arguments useful. B.5.MPC coordinates the contributions; C.29 connects the modeled result to the subject work that will use it.

### CMP.Reference:1.3 - Build a whole, introduce a level, and generalize deliberately

Decomposition proposes parts whose results might help. Synthesis constructs their connection so that the required whole is obtained. Ask both directions: what does the whole require from each contribution, and what can the available contributions produce together? A set of individually correct components can lose a needed distinction at their join or rely on incompatible states, observations or progress conditions. CMP.2 develops this question for recursive answers; CMP.14 for interacting computations; CMP.15 for independently extended forms and operations.

Abstraction establishes a useful level of objects and operations. The level retains distinctions needed by its uses while hiding how those operations are obtained below it. It can introduce a compound unit and new operations rather than merely remove detail. A queue, an expression with binding and a summary of a sequence have different useful operations; none is selected just by counting stored fields. [CMP.16](#cmp16---construct-computational-units-and-operations-for-a-required-whole) develops the joint construction of units, admissible operations and their whole behavior. CMP.10 can then compare stored representations for those operations. CMP.13 has a distinct purpose: a cheaper analysis that soundly approximates the behavior being investigated. An analysis may deliberately admit extra possibilities; a replacement implementation must preserve the observations its users rely on.

Generalization extends the claim to a family of cases on a stated ground. An invariant, structural argument or qualified statistical account can support such an extension; a broader name or another successful example cannot. For chunk summaries, first check the individual chunks and, if an assembly with no chunks is allowed, the result for that case. Show that combining two correct summaries gives a correct summary of the joined material, usable in any further permitted join. Induction then covers every admitted finite assembly. This still leaves out a new observation that the summary discarded. If an interaction argument assumes one writer, adding writers changes a premise rather than simply making the old example larger. CMP.7 develops the separate statistical question of further use of a learned rule.

Levels can be nested: an operation treated as elementary in one algorithm may be a composite algorithm at another level; an interpreter can itself be interpreted. Composition, generalization and abstraction remain different relations. An implementation is not a smaller subtype of its specification, and representing something does not make that thing a part of the representation. Keep the relation that supports the particular inference instead of using one hierarchy for all of them.

### CMP.Reference:1.4 - Descriptions can be computed with, and ways can be obtained

A computational description can be represented as data. An interpreter executes its rules; a translator produces another description; an analyzer obtains a claim about possible executions. These are different results. CMP.12 constructs interpretation and meaning-preserving translation, while CMP.13 constructs a sound approximation for an analysis question. Binding, state, control and the chosen observations determine their connection.

This enables more than repeated execution. A search can explore descriptions of candidate algorithms, and a learner can obtain a rule from examples or feedback. The outer computation needs an effective candidate representation, ways to propose or change candidates, and a criterion it can evaluate. The resulting rule has another use with its own inputs and consequences. CMP.4 supplies justified search exclusions; CMP.6 develops updates from local information; CMP.7 connects the learner, its selected rule and further use. A good update is one contribution to a learner, not a guarantee about every later prediction or action. The Suite Reference's §3.10 develops this connection for learned controllers and changing computational organizations.

Universal execution, approximation, learning and practical accessibility answer different questions. A universal interpreter can simulate the computations expressible in its admitted model; that claim does not supply a solver for every stated problem or a favorable runtime. An approximation theorem can establish that a representation of sufficient quality exists while leaving its size and obtaining procedure unsettled. A learner's useful generalization depends on restrictions and evidence connecting observed and future cases. A physically available arrangement adds its own preparation, accuracy, energy, storage and communication conditions. Do not use any one of these claims as a substitute for the others.

General search and learning can reduce how much behavior must be specified for each case. They still embody choices of representation, feedback, interaction and resources. More computation can improve a result only through a way that can use it; it cannot recover information absent from the available observations or validate an unrelated objective. A failed attempt can therefore call for another algorithm, another representation, a better source of evidence or a changed useful question. It need not call for a larger run of the same method.

### CMP.Reference:1.5 - A computation can be part of a larger computational practice

Reasoning about one algorithm can isolate its input, operations and result. Reasoning about many computations must also explain their dependencies, communication, effects and joint progress. Development by several contributors introduces another question: what independently supplied descriptions and implementations can be combined without leaving a semantic case missing? CMP.14 addresses interacting execution; CMP.15 addresses independent extension. Multiple authors do not necessarily imply concurrent execution, and multiple executing processes do not establish independent development.

A computational contribution requires established operations, interpretation and support. A person following a rule, an AI proposing a description, and a machine running that description make different contributions. The preparation needed to learn a method, access a performer or maintain a working arrangement remains part of the receiving practice; a description's availability does not supply it. Core's Method-development and provision methods handle those questions when they matter.

Algorithmics forms a connected discipline because its knowledge constrains its reusable practice and the results of practice can challenge that knowledge's application. An invariant determines permissible composition; a counterexample can expose an inadequate observation or a false preservation claim; measured costs can challenge a cost model; new algorithms can change what is practically obtainable. A method replacement preserves the field's central inquiry when these connections remain, even if the repertoire changes. Adding unrelated computer topics under one title would not supply that connection. Likewise, use of a mathematical or physical result does not by itself make one discipline a constituent of another; an actual larger assembly needs an explanation of what their connection makes possible.

### CMP.Reference:1.6 - Use the grounds to choose and revise a method

Start with elementary preparation: following operations on inputs and retained state, recognizing an observation, and distinguishing one execution from the intended family. Individual methods supply additional constructions. Recursion needs a progress relation and an inductive argument; randomization needs a probability account; a numerical update can need variation and error bounds. Obtain a missing contribution from the practice or participant that can supply it before relying on the result it supports.

If you have no procedure yet, start with an observation the recipient needs. Which available operation could produce it, and could you obtain the inputs to that operation (C.29.2 §§4.1–4.3)? To try another solver, compare what it promises to return with what you need to recover. Use CMP.1 to construct and check the query and the procedure for recovering the required answer. If smaller answers fail to combine, use CMP.2 to find out whether to change the join, what the calls return or the decomposition itself. If the available units and operations make the whole awkward or unobtainable, CMP.16 constructs another organization. If repeated work dominates, CMP.3 asks what can be shared. When storage makes operations expensive, CMP.10 compares keeping the present representation with changing it. These choices follow from the problem exposed by the common account, not from the order of the Parts.

If the computation exceeds the available resources, check whether a bound would settle the original question. For a less precise answer or a statistical estimate, establish what the recipient could still do and who could agree to any change of terms. Use CMP.8 or CMP.9 as appropriate. A semantic mismatch calls for CMP.12 or the subject interpretation, not merely more computation. A failed shared history calls for CMP.14. A learned rule failing on new cases returns to the conditions of CMP.7; a noisy proposed update can remain unresolved under CMP.6 rather than being declared an improvement. When a required guarantee is impossible in the chosen model, CMP.1 or CMP.11 can justify changing the model, obtaining information or negotiating another result instead of repeatedly searching for the same guarantee.

Bring the local answer back to the whole. Determine whether it supplies the receiving operation under the same meaning, observations and resource conditions. Keep the constructions whose premises still hold. Revise the affected connection or boundary when a premise fails. The result can be a complete computation, a useful qualified contribution, or a precise missing operation. Use a known method directly when it supplies the required result and grounds. Carry out any prescribed operations.

## CMP.Reference:2 - Forces that shape the construction

| What matters in the computation | How it affects the choice |
| --- | --- |
| A useful answer | A decision, one witness, every witness, an approximation and a continuing response can require different procedures. |
| Feasible resources | Conversion, preprocessing, memory, communication and output can dominate the apparent main computation. |
| Sufficient retained information | Sharing or summarizing work saves resources while potentially discarding a later-required distinction. |
| A justified conclusion | Small executions help expose a failure; a general guarantee needs an argument covering its admitted inputs and operations. |
| Useful results under uncertainty | A conditional answer, bound or heuristic candidate can suffice. What assurance is due? What would a stronger result add, and at what cost? |
| Reuse in a changed setting | A different primitive, observation, input promise or interaction can invalidate a formerly correct construction. |

Use C.29.2 to establish what the data represent, which answer is required and what operations and resources are available. Use the CMP methods to construct the part of the computation you need. The work can reveal a reason to revise the formulation. If a unit, observation or operation changes, revisit the claims that depend on it. A proof, a benchmark or evidence of a particular run can itself be due even when the next action is settled. If the task requires only a finding, applicable evidence may suffice. If a procedure is prescribed, use it unless a substitute is authorized. Preserve evidence needed later while it is still available and you are allowed to do so. For optional work, weigh what it could add to the answer, its justification or its use against the cost and delay (C.11.DUA §4.2).

## CMP.Reference:3 - The methods and their connections

The grounds in §1 explain why these methods belong together. Their connections depend on the result being constructed, not on every method being used. In particular, a change to what counts as an operation can alter a cost bound, an interpretation and a composition argument together. CMP.16 develops that constructive change; the other methods supply the specific obtaining, analysis and interaction contributions it can require.

### CMP.Reference:3.1 - Construct an algorithm

[CMP.1](#cmp1---solve-one-problem-through-another-or-transfer-a-limit-computational-reduction) connects a new computational problem to a solver for another one. Its conversion and answer recovery also determine the direction in which an impossibility or resource result can travel. [CMP.2](#cmp2---derive-a-recursive-procedure-from-a-problem-decomposition) constructs a recursive procedure by choosing smaller problems, sufficient returned information and a reason for progress. [CMP.3](#cmp3---share-and-schedule-repeated-subcomputations) turns repeated subcomputations into a shared dependency structure, choosing evaluation order and what to store or recompute.

[CMP.5](#cmp5---bound-an-optimum-or-recover-a-feasible-candidate-through-a-relaxed-problem) obtains a tractable relaxation and connects its bound or solution back to the original problem. [CMP.4](#cmp4---construct-computational-search-with-justified-exclusions) uses such bounds, or other justified conditions, to exclude search branches without losing the requested result. A feasible candidate can be useful before search finishes; its quality claim depends on the remaining alternatives and available bound.

[CMP.6](#cmp6---derive-an-iterative-computational-update-from-local-information) constructs an admissible iterative change from local information. The neighborhood and progress argument decide what stopping establishes. [CMP.7](#cmp7---construct-a-learner-from-examples-and-feedback) constructs the procedure that selects or updates a rule from examples and feedback. It separates that procedure from the resulting rule and separates successful optimization from what the rule supports on further cases. Search or iterative updating can supply its obtaining operation.

### CMP.Reference:3.2 - Control error and computational cost

[CMP.8](#cmp8---construct-an-approximate-computation-with-controlled-error) turns a permitted approximation into an effective computation with an error and stopping account. Mathematical convergence supplies part of the reasoning; the algorithm still needs usable operations and a finite return condition. [CMP.9](#cmp9---construct-a-randomized-estimator-or-sampling-procedure) constructs sampling and estimation, retaining the target law, dependence and stopping conditions. A random output, a sample distribution and an estimate have different uses.

[CMP.10](#cmp10---choose-a-computational-representation-for-its-access-and-update-operations) derives a data representation from the required access and update operations. It exposes costs moved into conversion, maintenance or output. [CMP.11](#cmp11---derive-a-computational-lower-bound-from-indistinguishable-inputs) bounds what any procedure in the model must spend. For an exact deterministic guarantee, show why every strategy within the proposed budget can leave inputs indistinguishable with no answer acceptable for all of them. For randomization or average cost, use the corresponding probability argument (CMP.11 §4.4). Changes to access or tolerated error can reopen the conclusion.

These methods can change the construction in Part A. A prohibitive shared table can motivate scaling, another representation or a weaker answer. A lower bound can redirect the question rather than motivate another attempt at the same impossible guarantee. A randomized construction remains subject to the output conditions the receiving work needs.

### CMP.Reference:3.3 - Interpret, transform and compose computations

[CMP.12](#cmp12---construct-an-interpreter-or-a-meaning-preserving-translation) constructs an evaluator or a translation by specifying expression meaning, binding, primitive operations and control. The preservation relation follows what the recipient must be able to observe and choose. [CMP.13](#cmp13---construct-a-computational-abstraction-for-the-property-being-asked) constructs a cheaper abstract computation for a selected property, with operations that justify its conclusions and a way to reconstruct or refine an apparent counterexample. [CMP.14](#cmp14---compose-interacting-computations-through-their-required-observations) constructs the shared-state or communication behavior needed when computations interact, including the assumptions under which progress follows.

[CMP.15](#cmp15---compose-independent-extensions-of-data-variants-and-operations) applies when independently added data variants and operations must work together. It supplies the required combinations, explicit joining implementations, recursive binding and preservation conditions. Use CMP.12 to derive an interpretation that a joining body still needs; use CMP.14 when shared state or changing visible methods introduces interaction. An adequate closed interpreter can remain unchanged when independent extension is unnecessary.

[CMP.16](#cmp16---construct-computational-units-and-operations-for-a-required-whole) constructs units and admissible operations from the required whole behavior. It tests a proposed assembly, changes the information or protocol at a failed join, and connects the resulting abstraction to its implementation. Its result can supply the operations assumed by a recurrence, a representation choice or an interpreter. CMP.13 instead constructs an approximate analysis of a given computation; CMP.14 establishes the joint behavior when the new operations interact. The methods can cooperate without supplying the same result.

The returned operations can themselves become objects of further work: an algorithm can interpret another algorithm's description, a translator can transform it, and an abstract procedure can inspect its possible behavior. Mathematical Thinking supplies constructions of operations and interpretations. CMP adds effective execution and its consequences under the chosen computational model.

These methods do not form a compulsory sequence. A reader with an adequate formulation can enter at a missing bound or representation. A representation failure can return to the recurrence; a semantic failure can return to interpretation; a communication failure can return to composition. Keep the required result and the assumptions of these connections visible when different agents supply the contributions.

### CMP.Reference:3.4 - Constituent actions in ongoing work

Follow the result of a local operation to the step that uses it. Establish what the algorithm must preserve through that step and any repetitions and why the resulting behavior serves the enclosing task. To identify which actions actually did that work, trace the uses back through the execution (FPF B.1.5.EW §§4.2–3). For example, updating a visited set can be part of executing a graph-search algorithm while a route-finding task is under way. Changing the required answer from any route to a route with the fewest edges changes which frontier-selection discipline suffices; a successful visited-set update alone does not establish the stronger result. The practitioner needs to connect the local update, the algorithm's invariant and the route requirement, while retaining its representation and memory conditions. Knowing set operations and the desired route can leave that intermediate algorithmic reasoning missing.

If the task is to design the route calculation, first ask what the traveller counts. Fewest links in a supplied unweighted graph and fewest vehicle boardings can select different routes. A single ride can pass several stops. For the latter use, represent being aboard a particular journey where that affects the remaining options. Count entering a vehicle as one boarding and continuing aboard as zero. Allow a transfer only where and when it can be made. Minimize the sum over feasible journeys and recover the boardings from the chosen path. For a question limited to the fewest edges of the given graph, its vertices and edges already specify the units. Count one per edge. Keep arrivals in separate states when the possible continuations or their costs differ, for instance with arrival time. If the resulting graph is finite, one way to obtain a best route is to start with cost zero at the origin. Repeatedly settle a reached but unsettled state of least recorded cost. For each outgoing step, add its cost and record the total and the step at its endpoint on first reaching it or on a strict improvement. Just before each selection, the first unsettled state on any route to the state being selected has a recorded cost no greater than the cost of getting that far along the route. Further steps cost zero or more, so the cost just settled is final. Trace the steps back from the first settled destination. If all reached states are settled and none is a destination, there is no route. FPF B.1.5.EW and B.1.5.RS help when the practitioner must determine which executions contributed to the service or whether different operations can supply it.

## CMP.Reference:4 - Worked connection - One best selection becomes every best selection

Suppose a finite list contains individually identified options. Each may be chosen at most once. Costs are positive integers and values are nonnegative integers. A selection's cost and value are the respective sums for its chosen options. Its cost must fit the nonnegative integer capacity W. The first request is the maximum value and one selection achieving it. These are stipulated model conditions; whether they describe an actual investment, experiment or production choice is a separate modeling question.

Use three options: A costs 4 and has value 7; B costs 3 and has value 5; C costs 2 and has value 3. Capacity is 5.

**Construct what a smaller problem must return.** Apply CMP.2 by asking whether the selection takes the last option. Each feasible choice leaves a shorter list and a known capacity. Define R(i,b) as the best value using the first i options with remaining capacity b. The base is R(0,b)=0. If option i costs w_i and has value p_i, the two choices give the following recurrence.

`R(i,b) = R(i-1,b)` when `w_i > b`;

`R(i,b) = max(R(i-1,b), p_i + R(i-1,b-w_i))` otherwise.

Every selection either excludes or includes option i, so these branches cover its possibilities. Both use a smaller i. To recover one witness, store a maximizing choice or arrange to recover it later. For A, B and C, the final values at capacities 0 through 5 are `0, 0, 3, 5, 7, 8`; recovering the choice at capacity 5 gives B and C.

**Share subproblems and compare cost.** CMP.3 computes each needed pair `(i,b)` once in dependency order. A full table has `(n+1)(W+1)` cells and takes `O(n(W+1))` updates for `n ≥ 1`. This counts table operations. Arithmetic cost depends on the size of the values. For `W ≥ 1`, W occupies only `1 + floor(log₂ W)` binary digits. Work proportional to W can thus be exponential in that part of the input length.

**What must survive until the selection is needed?** With two value rows and one decision bit for each cell after row zero, recover one optimum by walking backward through the n options. Reduce the remaining capacity by the item's cost on inclusion. This takes n decisions. To save the bits, keep the input and rebuild the previous value row whenever the choice is needed. Recomputing from the start for each successive prefix of lengths `n−1, …, 0` takes at most `O(n²(W+1))` table work and two rows besides the input and output. CMP.10 compares such trade-offs. Other reconstruction procedures may use less work (CMP.3 §4.5).

**Use a cheaper bound when it settles the request.** CMP.5 allows fractional choices solely to obtain an upper bound. At capacity 5, take all of A and one third of B: the relaxed value is 26/3. The corresponding fractional optimum follows by considering value per unit cost, or by the bound derived in CMP.4's worked case. Original values are integers, so they are at most 8. The feasible B+C selection reaches 8. CMP.4 can therefore finish the optimality question without searching every remaining branch. When a bound does not settle it, the search retains the unresolved alternatives.

**Change the requested answer and a supplied option.** Add D, costing 4 with value 8, and request every optimal selection. The new final value row is `0, 0, 3, 5, 8, 8`. D and B+C both attain 8. D cannot be combined with another option within capacity; the earlier argument bounds all selections omitting D. The old fractional bound does not cover the changed list: the new relaxation can take D and one quarter of A, giving 39/4. That bound alone leaves the integer value 9 unresolved.

A search for one optimum can discard a branch whose best possible value equals the incumbent. A search for every optimum must retain a branch that may contain a different equal-valued witness. Similarly, a table storing only the minimum cost for each value keeps D at cost 4 for value 8 and can discard B+C at cost 5. Recovering all ties in that compressed table cannot recover a selection already discarded for being heavier.

Return to the original recurrence. After computing R, recover every optimal selection by following each branch whose value equals R(i,b), retaining the distinct choices. At (4,5), both exclusion, R(3,5)=8, and inclusion, 8+R(3,1)=8, qualify. They recover B+C and D. CMP.4 supplies the changed exclusion condition; CMP.3 supplies the retained dependencies or recomputation; CMP.10 exposes what a compressed representation lost. The value calculation survives, while the witness procedure changes. Enumerating all witnesses can require exponential output even if the value table is small.

If the work later permits a near-optimal value, CMP.8 can trade a quantified rounding loss for a smaller computation. That different request does not supply every optimizer of the unrounded problem. Select the answer the work needs before choosing the shortcut.

The same connected method can be used with other finite recurrences and search constructions. Independent additivity and integer capacity belong to this example. A different problem may require different state, recurrence and bounds while preserving the need to connect answer, construction, retained information and cost.

## CMP.Reference:5 - Use checks, assumptions and recurring failures

The worked cases use small inputs and explicit operations so that a reader can reconstruct the method and change a premise. A physical machine can provide different arithmetic, atomicity or memory behavior. An empirical data source can violate the probability or feedback assumptions used by an algorithmic argument. Where the conclusion relies on one of these assumptions, check the machine operation or the way the data were obtained. If they differ from the model, rework the argument for the executions or observations that can actually occur.

For a combination of methods, check these questions:

- Does each recipient need a value, a witness, complete enumeration, an approximation or a continuing response? If observations must describe the same run, or requests must be served together, which relations must the computation preserve among them? Which choices belong to each participant, and what can that participant know and do when each choice is due?
- Can each contribution obtain what the next one consumes, under the same input, meaning and resource conditions?
- What is retained or discarded by sharing, compression, relaxation, sampling, learning or translation, and can that change the requested answer?
- Which argument covers correctness and which covers termination or continuing progress? Are their operations and assumptions available in this setting?
- When a condition changes, which dependent conclusion must be revised and which earlier work remains useful?

Use the relevant body's checks where its operation enters; an unchanged supplier need not be rederived. Whole-computation costs can include simultaneously retained tables, repeated conversions or shared communication, even when each local operation is affordable.

| Failure invited by the construction | Practical correction |
| --- | --- |
| Memoization identifies calls by visible arguments while ignoring changing state or effects | Hold the arguments fixed and vary what the call reads. Could the result change? What would skipping the call omit? Include the context the result depends on and preserve required effects, or avoid that reuse (CMP.3 §4.2). |
| An optimum value is taken to supply every optimal witness | Preserve or reconstruct every required choice; account for output size. |
| Local improvement or training fit is treated as a guarantee about a different target | Recover the actual neighborhood, feedback and performance claim. |
| A stationary sampling law is treated as a finite-run independent sample | Establish the law of the run or use an applicable dependence bound. For a finite run of a finite Markov chain with known initial law and transitions, calculate a path’s probability by multiplying the initial probability of its first state by the transition probabilities along the path. Sum over paths giving the observations in question. To check independence, compare the joint law of the observations with the product of their individual laws. If using a bound, check what it covers about dependence and what still depends on initialization (CMP.9 §§4.2–3). |
| A translation or composition is checked only by its final value | Include the intermediate observations, failures and progress on which its context relies. If a participant is promised a choice, check that they can still recognize and exercise each option with the information and means available when they choose (CMP.12 §4.5). |
| A model-specific limit is treated as an unrestricted impossibility | State the access and cost model, error and input promises, then find the step of the argument that relies on a restriction. Would a permitted change defeat that step? Check the resulting bound or construction afresh (CMP.11 §§4.1–3). |

When the input promise, required output or execution rule changes, follow the changed premise through the construction and its justification (CMP.16 §4.7). The original argument may still cover the new cases. If it breaks, look for a permitted execution that fails or a different argument for the same step. To assess a performer’s transfer of the method, use available work under the changed conditions. If it leaves a consequential question open and a new attempt could settle it, choose a change that tests the skill in question. If the skill is adapting an operation, choose a case where retaining the operation would lose a required result. If the skill is adapting the argument, choose a case where its earlier grounds no longer suffice. To see if the performer can find the affected step, keep the change in the task and leave that step open. If they must also notice when revision matters, could the selection of work have prompted them? Look for their judgement before a revealing hint. Include work where the original grounds still suffice. Use an attempt or a record of it to establish who recovered the construction and what assistance they used. Attribute the result to the performer whose contribution the changed task exposed. If the question concerns a learner’s own skill, identify what the learner did with the permitted help. To establish development, compare with the same learner's earlier work under comparable assistance. A team that can now use a new solver may have acquired a capability through that provision. To credit a teaching intervention, ask what else could explain the observed change, including any change in help. Establish which effects the comparison can support (C.28 §4.16). For a population-risk claim, justify transfer under the data law, sampling conditions and rule family. A generalization bound can settle a threshold under its stated assumptions. Examine performance on a further sample when the commission calls for that observation. If the bound leaves the question open, consider whether another sample or a tighter argument could settle it at an acceptable cost.

## CMP.Reference:6 - Consequences and Architectural Rationale

The repertoire makes a computational contribution discussable before a finished program exists. A practitioner can construct a recurrence, identify a missing return, derive a bound, change a representation or expose a failing interaction. These results support implementation, explanation, reuse and further inquiry. Their cost ranges from tracing a few states to constructing a substantial new algorithm or proof.

The organization follows recurring algorithmic work across branches. A catalogue arranged by familiar algorithms is useful when a reader already recognizes the problem and needs an implementation. A textbook organized by mathematical topics can develop deeper theory. This language serves the choice and construction between those points: what operation is missing, how its result will be obtained, and which downstream use it supports. Its methods are a selected repertoire; a specialized graph, geometric, cryptographic or other algorithm can require additional subject techniques.

Several apparent overlaps are useful distinctions of work. CMP.5 constructs a relaxation and recovery, while CMP.4 decides which search branches its bound can exclude. CMP.3 shares equivalent subcomputations, while CMP.13 deliberately summarizes possibilities for a selected conclusion. CMP.12 preserves the execution meaning needed by a translation, while CMP.14 supplies the interactions needed by the combined computation. Their outputs can be connected without making those methods interchangeable.

Mathematical Thinking supplies objects, operations, arguments and limits; Mathematical Modeling connects a subject question with those constructions. CMP develops effective obtaining procedures and their algorithmic consequences. Physical Thinking and C.29.3 connect required operations to physical interactions, preparation and readout. The computational and physical models must correspond where a claim about execution depends on both. A computational lower bound and a physical performance bound can therefore constrain different aspects of the same proposed system.

Notations and methods of work also matter. An expression can hide binding or evaluation rules that CMP.12 needs to expose. A mathematical model of a working method can use CMP.14 to compare orders and interactions, while the actual organizational roles and responsibilities still require a methodological account. FPF's B.5.MPC coordinates the mathematical, physical and computational contributions; Core's Method-development family develops the corresponding changes to ways of working.

This arrangement permits several routes and several performers. An AI agent can propose code, a specialist can supply a bound and another procedure can check a property. Their contribution remains usable only with the meaning and conditions its receiver needs. A new source or capability can change one construction and the affected connections without replacing the whole language. An unsupported operation becomes a useful next inquiry when resolving it could change what the work can do.

The broad account and the local bodies have different jobs. The account explains why execution meaning, construction, learning, composition and limits constrain one another. A body's complete method obtains a particular contribution. Neither can substitute for the other: a field-level assertion does not provide a missing join, while a set of correct local procedures can leave the receiving whole unavailable. CMP.16 gives one constructive return from what the recipient needs to observe or do to the units and operations of a computation that can supply it.

This arrangement preserves ordinary direct use and substantial synthesis. A reader can solve one membership query without studying every branch, or develop a new interacting computational way whose semantic, mathematical and physical dependencies require several full contributions. The explanation should support both grains without turning the easier entry into the boundary of algorithmics.

## CMP.Reference:7 - Shared sources, alternatives and relations

Erickson's [algorithm construction material](https://jeffe.cs.illinois.edu/teaching/algorithms/) and Morin's [Open Data Structures](https://opendatastructures.org/) support the connection between a problem, its representations, a constructed procedure and its argument. The bodies retain explicit conversions, recurrences and operation costs. Direct use of a known algorithm remains preferable when constructing another one adds no needed capability.

The approximation and learning sources cited in CMP.5-.9 connect a deliberately weakened or data-dependent answer to the procedure that obtains it. They also expose limits: a recovered relaxed solution needs feasibility and quality arguments; an optimized training criterion leaves generalization conditions to be established. CMP.8 compares its transparent scaling construction with a stronger recent knapsack scheme. CMP.7 compares historical assessment with adaptive assessment under temporal change. Those comparisons justify reopening the corresponding method when another construction changes cost or supported use.

[SICP's evaluator and compiler construction](https://sicp.sourceacademy.org/chapters/4.1.html) supplies an explicit historical demonstration of programs that interpret and transform programs. CMP.12 combines that construction with current behavior-preservation distinctions. Cousot's [Principles of Abstract Interpretation](https://mitpress.mit.edu/9780262044905/principles-of-abstract-interpretation/) develops computable summaries from the properties they must support; CMP.13 compares direct exploration, coarser abstractions and targeted refinement. These approaches answer different questions: a useful overapproximation can deliberately introduce behaviors that a meaning-preserving translation would have to treat differently.

Lamport's [A Science of Concurrent Programs](https://lamport.azurewebsites.net/tla/science-book.html) and the composition, memory and crash studies discussed in CMP.14 support its separation of observable behavior, permitted interaction and progress. When interference is excluded, a sequential argument can save the work of checking interleavings. More detailed composition arguments earn their place when shared observations or failures change what the whole computation can do. Each body gives the adopted contribution, serious alternative and conditions that would reopen its selection.

The [Suite Reference (Foundational)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/FOUNDATIONAL-THINKING-DPF-SUITE-REFERENCE.md) locates the related publications and explains their shared architecture. C.29.2 supplies computational formulation; C.29.3 physical realization; C.29.1 the transfer between mathematical accounts; C.29 the model-to-subject correspondence. B.5's inquiry methods support the next question when a limit or failure makes the old one insufficient. Notational Engineering supplies methods for constructing expression forms and their interpretations. Use NOT.2 and NOT.3 when those contributions are needed; CMP.12 develops computational execution of the expressions.

Wing's [2008 account of computational thinking](https://www.cs.cmu.edu/~CompThink/papers/Wing08a.pdf) is a historical foundation for relating abstraction, its levels and automation beyond one programming notation. Here that relation is developed through explicit operations, interpretation and conditions of use. [SICP's elementary language account](https://sicp.sourceacademy.org/chapters/1.1.html) and [data-abstraction barriers](https://sicp.sourceacademy.org/chapters/2.1.2.html) give historical constructive foundations: primitive means, combination and named abstractions support changes at different levels. CMP.16 develops a construction problem that needs those connections, while CMP.12 supplies interpretation of descriptions themselves.

Cybenko's [1989 approximation theorem](https://papers.baulab.info/papers/Cybenko-1989.pdf) illustrates a necessary boundary. Its stated approximation conditions and existence result do not provide a training algorithm or a feasible network size; the paper separately identifies constructive and resource questions. Sutton's [2019 historical argument about general search and learning](http://incompleteideas.net/IncIdeas/BitterLesson.html) motivates methods that can exploit additional computation rather than prescribing every domain answer. CMP.7 keeps the representation, evidence and further-use conditions that a practical learning claim needs.

A specialized algorithm, physical realization or learning result can remain external while supplying a consequential operation. Reopen the affected account when such a result changes an obtainable answer, a justified limit or the useful organization of the computation.

The three Parts group the presentation. The bodies form a repertoire of related Methods, usable individually or in combinations selected for the question. A particular connected use can describe a composite way of working, but membership in this publication alone does not make every method a mandatory step of that work.

## CMP.Reference:End

# Part A - Construct an algorithm

## CMP.1 - Solve One Problem through Another or Transfer a Limit (Computational Reduction)

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.1:1 - Problem frame

Use this pattern when an unfamiliar computational problem might be solved through another problem, or when you need to determine what an assumed solver would make possible. The useful connection must turn admitted inputs into usable queries and recover the answer required by the original question.

To solve problem A, start with how you would recognise a correct answer. Look for a problem B whose solver supplies something you could use to construct that answer (§4.2). To test a proposed solver for B, look for a problem A whose known limit such a solver might overcome (§4.4). In either case, start with one revealing A-input. Construct the query for B and show how to use each possible reply to answer A. Even one permitted reply that breaks the proposed conversion can tell you what to repair. To use the reduction or transfer an impossibility result, establish the conversion across the stated range.

A **computational reduction from A to B** is an effective way to solve A using a solver for B. The single-query reduction below constructs a query and an answer-recovery procedure; an adaptive reduction can choose its next query from an earlier answer. The reader needs elementary algorithms, finite representations, function composition and arguments about termination. The graph example explains its representation and assumes a suitable shortest-path solver. The undecidability example uses the stated halting result as a mathematical premise.

Use an available solver directly when its admitted inputs and answers already fit the question. C.29.2 supplies ordinary computational formulation. The present method develops the missing reduction and what follows from it. Approximate, randomized or physically realized computations require the corresponding answer and resource guarantees when they enter this connection.

### CMP.1:2 - Problem

Two problems can have similar names or output shapes while admitting different inputs or requiring different guarantees. A conversion can lose the distinction that determines the answer, create a target input outside the solver's domain, or leave no effective way to recover the original output.

A reduction can also be used backwards. Solving A through B supplies an A-solver when B is solvable; a known impossibility for A then constrains B. Reversing that implication can rule out a useful algorithm without justification.

The task is to construct the connection, establish its answer relation and effective execution, and carry only the consequence that its direction and resource conditions support.

### CMP.1:3 - Forces

| Force | Tension |
| --- | --- |
| Reusing a solver and preserving the question | The solver may answer a translated problem while the original output or a negative case remains unresolved. |
| Mathematical definition and effective construction | A conversion can be well defined while computing it requires the answer being sought. |
| Computability and resource use | An effective reduction can create instances too large for the intended budget. |
| General limit and restricted use | A universal impossibility can coexist with algorithms for a narrower input class or a weaker answer. |

### CMP.1:4 - Solution

**Local mantra:** specify both answers; construct the queries; show how the replies yield the original answer under the required guarantee; establish direction and cost; use the consequence; revise the changed condition.

#### CMP.1:4.1 - Specify the two problems and the intended conclusion

Call A the problem to be answered through B. State each problem's admitted inputs and required outputs. An output might be a value, a satisfying witness, a decision including negative cases, or an approximation with a stated guarantee. Choose the forms needed.

For a decision problem, write `A(x)` for the proposition to be decided on input x. A solver must return a correct yes or no and terminate on every admitted input. If a proposed procedure only eventually confirms positive cases, retain that different capability in the problem statement.

For a witness problem, let `Ans_A(x,y)` mean that y is an acceptable answer for x. Specify what the procedure should do when no witness exists if that case is admitted. Use C.29.2 when the answer, representation or available elementary operations still need formulation.

Name the intended use of the reduction: build an algorithm from an available solver, transfer a known impossibility, or derive a resource consequence. This selects what effectiveness, return and cost arguments are needed.

#### CMP.1:4.2 - Construct a query from the available input and operations

Build a terminating procedure f that maps each admitted A-input x to an admitted B-input `f(x)`. Work from the information present in x and the operations available to the conversion.

Write one condition the B-solver guarantees about its output. Match it to a condition required of the A-answer. Use the matching terms to propose what each part of the query should represent. Carry repeated terms through the other conditions and check for conflicting uses. Keep any information needed for answer recovery. When the input contains a program, a conversion can assemble a new program description with that program embedded in it. Constructing the description and executing the embedded program are different operations.

Check the solver's input conditions. A graph procedure accepting only nonnegative edge weights cannot be used unchanged when the conversion creates negative edges. A procedure specified for finite explicit inputs needs a suitable finite representation.

If producing `f(x)` assumes an answer to A(x) that the available operations do not obtain, the proposed conversion has not supplied the reduction. Replace that assumption with an effective construction from the available input, or retain it as the unresolved computational contribution. When obtaining the answer during conversion is effective, include that work in the cost and usefulness comparison.

#### CMP.1:4.3 - Construct answer recovery and establish correctness

For a single-query witness reduction, give a recovery procedure `r(x,z)`. For every admitted x and every answer z the B-solver is permitted to return, establish:

`Ans_B(f(x),z) implies Ans_A(x,r(x,z))`.

The recovery must terminate under those conditions. Include negative outcomes, failure reports or approximation bounds when the A-contract needs them. A single fortunate B-answer is insufficient if the solver may validly return another answer that the recovery cannot use.

For a yes/no-preserving decision reduction, establish both directions:

`A(x) iff B(f(x))`.

Then the B-answer is the A-answer. If recovery reverses or otherwise changes the returned answer, state that rule and prove the resulting correspondence. If all we have is `A(x) implies B(f(x))`, a no for B rules out A. A yes for B leaves A open.

When several queries are needed, construct the calling algorithm. State how a returned answer determines the next query and retained state, why every query is admitted, and why correct target answers lead to termination with the required A-answer. An adaptive reduction is a procedure using the solver, rather than one fixed input map.

**Recover a witness from existence answers.** Can you ask the same question after restricting the possible answers? After establishing existence, cover the remaining candidates by a finite list of permitted restrictions. To build such a list, try taking one undecided part of the witness and grouping its possible values into finitely many alternatives. Check that you can express each restriction as an admitted query and that it returns yes exactly when that group contains a witness extending the choices already made. Query the groups in turn and keep the first with a positive answer. Coverage ensures some query succeeds, so the retained set always contains a solution. Choose restrictions that strictly decrease a nonnegative integer measure of what remains to specify until you can read off a witness. Include the cost of constructing and answering the restricted queries. An existence answer on the original input alone need not support this construction.

Compose reductions by composing their conversions and recovery procedures. Intermediate answers must satisfy the next procedure's conditions. MATH.17 and MATH.18 support the mathematical composition and interpretation questions; the present work additionally establishes effective execution under the selected computational model.

#### CMP.1:4.4 - Follow the direction of the consequence

For an established reduction from A to B:

- A suitable B-solver, together with the reduction, gives a suitable A-solver.
- If no such A-solver can exist under the stated model and guarantee, no B-solver with the assumed capability can exist.

Write the constructed A-procedure before using the second conclusion. It shows what the assumed B-solver would enable and where the contradiction arises.

Keep the scope of a limit. An impossibility for a total decision procedure on an unrestricted input class leaves other questions open: positive-case recognition, bounded execution, a restricted class, or a different computational model. Choose an alternative only when it supplies a useful answer for the work. The finite-state return in :5.2 shows such a change.

For a complexity consequence, use a reduction with the required resource bound. An unboundedly expensive input conversion supplies no efficient A-algorithm merely because B has one.

#### CMP.1:4.5 - Derive the resource cost of the reduction

When cost matters, include input conversion, query size, solver calls and answer recovery under a named computational model. If conversion costs `T_f(n)`, its output has size at most `m(n)`, B and recovery cost at most `T_B(m(n))` and `T_r(n,m(n))` over all sizes up to that limit including the returned answer size relevant to it, the one-query construction has the corresponding total bound:

`T_A(n) <= T_f(n)+T_B(m(n))+T_r(n,m(n))`.

If the answer size is not bounded through these arguments, include it explicitly. For several queries, sum the costs of their construction, calls and recovery, including any adaptive work between calls. Analyze peak simultaneous storage separately from total work.

The representation matters. A quantity written with n bits can have a value exponential in n; enumerating that many states changes the cost claim. Exact rational operations also have costs depending on operand length when bit complexity is the model.

Report the cost under those assumptions. If a choice is due, use it to judge whether the reduction fits the available resources. Another solver, a smaller representation or a different computational construction can preserve the answer while changing cost. C.29.2 supplies the surrounding resource and accuracy formulation.

#### CMP.1:4.6 - Return a usable construction or a bounded limit

For solver reuse, return the input construction, solver conditions, recovery and relevant cost. A user should be able to follow an input through to its original answer.

For a limit, return the reduction argument, its computational assumptions and the excluded guarantee. If a usable alternative is also needed, consider revising the question or allocation of work. A failed implementation attempt supplies neither this limit nor a reason to stop searching for a valid reduction.

When the input class, answer guarantee, representation or available solver changes, revisit the affected connection. Retain the earlier consequence for the conditions under which it was established.

### CMP.1:5 - Archetypal Grounding

#### CMP.1:5.1 - Solve difference constraints through a graph problem

A programmer already has a graph solver. Can it be used to answer a question posed as inequalities? A reduction has to translate the question into a graph and show how *each* possible solver answer settles the original question. Here each variable will give a vertex, and each bound will constrain what can happen along one directed edge. The input is a finite set of variables and inequalities of the form:

`x_v <= x_u+w(u,v)`,

with rational weights. The required answer is an assignment satisfying all inequalities or a correct infeasibility report.

Construct a directed graph with one vertex per variable and an edge u to v of weight `w(u,v)` for each inequality. Add a new source s with a zero-weight edge to every variable vertex. Use a solver that permits negative edge weights and returns either shortest-path distances from s or a reachable negative cycle.

A negative cycle proves infeasibility: sum its inequalities. Every variable cancels, leaving `0 <= sum of cycle weights`, which is false for a negative total.

If there is no negative cycle, all vertices are reachable from s and their shortest distances are finite. For every edge, the shortest-path condition gives:

`d(v) <= d(u)+w(u,v)`.

Thus `x_v=d(v)` recovers a satisfying assignment. This proves the required return for either solver outcome.

For example, take `x_b<=x_a+3`, `x_c<=x_b-2` and `x_a<=x_c+1`. Distances `(d(a),d(b),d(c))=(-1,0,-2)` satisfy all three. If the final bound changes to `x_a<=x_c-2`, the directed cycle has weight `3-2-2=-1` and proves infeasibility.

For n variables and m inequalities, construction adds n+1 vertices and m+n edges. Reading or assembling those lists and copying back an assignment takes O(n+m) operations under the explicit-graph model. Add the selected solver's cost on that graph and the rational-arithmetic costs appropriate to the representation.

The graph is a computational construction for the given inequalities. For a schedule, a wait of at least t from u to v gives `x_u <= x_v - t`. Check that each vertex denotes the right event, that the clock origin can be chosen freely or is fixed appropriately, and that other limits such as a shared operator are covered separately if needed. Flows and other uses need their own interpretation. The reduction has established the answer for the supplied mathematical constraints.

#### CMP.1:5.2 - An event decider would decide halting

A team asks for a procedure that always decides whether an arbitrary deterministic program with unbounded working memory will eventually emit a designated event. The input is a finite program description, its finite initial data and the event to be recognized. The guarantee includes terminating with “no” for a program that never emits it.

Use the halting problem as A: given a program P and input x, decide whether P(x) terminates. Under the ordinary Turing-computable model, no total algorithm decides this for all programs and inputs.

Construct a program Q with x and P's description included. Q simulates P on x, suppresses the simulated program's output, and emits the designated event if and when the simulation halts. The description of Q is obtained by placing the supplied data inside this fixed wrapper; constructing it does not run P(x).

If P(x) halts, Q emits. If P(x) does not halt, Q never reaches its emitting step. A supposed total event-decider applied to Q would therefore decide A in both cases. This contradicts the halting result, so the requested universal event-decider is unavailable under these assumptions.

The direction matters: halting was reduced to event decision. The argument constructed a halting decider from the assumed event decider.

Now change the admitted system to a fully represented deterministic finite-state machine with effective transitions and a decidable emitted-event label on each transition. Starting from its initial state, follow transitions while remembering visited states. Return yes upon the event; return no if the machine halts without it or repeats a state before emitting it. At most the number of reachable states can be visited before such repetition or termination. Determinism and complete state make the future repeat as well.

This supplies a usable decision procedure for the changed class. If an environment can add unrepresented inputs or the “state” omits a changing counter, restore those inputs or state before applying this finite-state result. C.29.2 and A.3.3.TR supply that formulation work. The original universal impossibility and this restricted procedure remain compatible.

#### CMP.1:5.3 - A small description can create an expensive search

An input describes b Boolean state variables. A conversion that explicitly constructs every possible state may produce `2^b` vertices. Even a solver linear in the resulting graph size then gives an exponential dependence on b.

The construction may still be effective and useful for small b. For a larger budget-constrained use, keep the original answer condition and seek a representation or method that avoids explicit expansion, or derive a suitable restriction of reachable states. Include the cost of expanding the input when comparing the complete procedures.

#### CMP.1:5.4 - Recover a witness through adaptive decision queries

The required answer is the lexicographically least satisfying assignment of a Boolean circuit C on n ordered input bits, or `UNSAT`. An available solver decides whether a supplied circuit has any satisfying assignment and terminates on either answer.

First query C. A negative answer gives `UNSAT`. After a positive answer, retain a prefix with a satisfying extension. Try its next bit as 0 and query the circuit with that prefix fixed. Keep 0 if the answer is yes; otherwise keep 1. The retained prefix still has a satisfying extension. After n bit choices it is a complete satisfying assignment; preferring 0 at each position makes it the least one.

For `C(a,b,c)=(a or b) and (not a or c)`, the answers are:

`C: yes -> prefix 0: yes -> prefix 00: no -> prefix 010: yes`.

The recovered answer is `010`. For circuit size N, copying each restricted circuit takes O(N) work. There are at most n+1 calls, giving total work bounded by `(n+1)T_B(O(N))+O(nN+n)` and sequential-call space `O(N+n+S_B(O(N)))`.

If the solver only recognizes satisfiable inputs and may diverge otherwise, the query at prefix `00` can fail to return. This construction then lacks its required guarantee. Obtain a total decider or use finite enumeration, whose worst-case work is `O(2^n N)`.

### CMP.1:6 - Bias-Annotation

The solver's familiar name can draw attention away from its admitted inputs and returned guarantees. Follow the conversion and recovery, including the negative branch the original problem requires.

An impossibility argument can also be overextended. Keep its input class, computational model and answer guarantee visible, then examine a changed useful question at those same points. A resource estimate is conditional on the representation used.

### CMP.1:7 - Conformance Checklist

For the reduction being used:

- Both problems have stated admitted inputs and required answers.
- The conversion is effective from the supplied input and produces admitted queries.
- For each reachable query, account for every reply the solver may give under its specification. Show how the procedure recovers the required result with the claimed guarantee (§4.3).
- The correctness argument covers the needed directions and termination conditions.
- The consequence follows the direction of the constructed solver reuse.
- A resource claim includes conversion, calls, recovery and relevant representation sizes.
- The result supplies the requested construction, a useful restricted alternative, a cost estimate with its assumptions or a bound identifying the guarantee it excludes.

### CMP.1:8 - Common Anti-Patterns and How to Avoid Them

**Assuming an unavailable answer to construct the query.** Trace each part of the query to the input, earlier replies and available operations (§4.2). Show how to build it without assuming the missing answer. If you can compute that answer already, include the cost. In §5.2 the conversion writes a program without running it.

**Using only the successful branch.** Take each permitted reply, including a negative one where admitted. Show what the original procedure will return or ask next and why it finishes when required. Recognising a positive case alone can leave a decision procedure waiting forever (§§5.2, 5.4).

**Reversing the reduction.** Write the A-procedure using the B-solver before transferring an impossibility or an algorithm. Its calls determine the direction.

**Hiding conversion cost behind the solver's bound.** Bound the size of each query in terms of the original input. Include construction, calls and recovery, and check peak storage separately (§4.5). Explicitly listing `2^b` states from b bits can already cost exponential time (§5.3).

### CMP.1:9 - Consequences

An unfamiliar problem can acquire a usable algorithm through a constructed connection to another. The same form of reasoning can establish a limit by showing what an assumed solver would imply.

The construction must cover its converted inputs, recovered answers and resource costs. A new solver or representation can improve it; a changed answer guarantee or input class can invalidate only part of its earlier use.

### CMP.1:10 - Architectural Rationale

Effective conversion and answer recovery make reduction a computational method. Mathematical correspondence supplies the relevant implication, while computability and cost determine whether the connection can be used under the stated conditions.

Solver reuse and impossibility belong together because the latter follows by assuming and then constructing the former. State which guarantee the assumed solver would transfer and in which direction. The shortest-path and program-wrapper cases demonstrate different uses of that shared method.

C.29.2 already supplies the computational question, representation and ordinary progress account. This pattern develops a missing reduction, its answer relation and the consequence of an available or assumed solver. More specialized algorithm constructions can supply the conversion or the target solver.

### CMP.1:11 - SoTA-Echoing

Erickson's [Undecidability notes](https://jeffe.cs.illinois.edu/teaching/algorithms/models/07-undecidable.pdf), §§7.4-7.5 and 7.9-7.10, supply a foundational account of effective program construction and the direction of reduction arguments. The adopted contribution is the explicit construction that turns an assumed solver into another solver. The event-wrapper example here uses the halting result under its stated computational model.

Erickson's [Shortest Paths](https://jeffe.cs.illinois.edu/teaching/algorithms/book/08-sssp.pdf) supplies the directed-graph and negative-cycle machinery used in the solver-reuse case. The recovered inequalities and their infeasibility argument explain what that machinery answers in the source problem.

A direct algorithm is preferable when conversion adds effort without improving the needed result. When a reduction is useful, the choice among ordinary computability, bounded-resource, approximate or randomized reductions follows the answer guarantee being transferred. A preserved decision alone leaves an approximation ratio, probability or practical runtime to its corresponding argument.

### CMP.1:12 - Relations

- **C.29.2** specifies computational answers, representation, progress, accuracy and resources.
- **C.29** establishes a subject correspondence when the computational problem describes something beyond the mathematical construction.
- **MATH.17 and MATH.18** develop operations on operations, interpretations and their preserved consequences.
- **MATH.4 and MATH.12** supply induction and constructive argument methods when the reduction needs them.
- **A.3.3.TR** recovers state and continuation distinctions, including those needed by finite-state restrictions.
- **C.39 and C.40** help develop a missing computational way or explore alternatives when a construction remains unresolved.

### CMP.1:End

## CMP.2 - Derive a Recursive Procedure from a Problem Decomposition

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.2:1 - Problem frame

**Use this when** you can state the answer required from a finite input, but a procedure for obtaining it is missing or unaffordable. Parts of the task resemble the whole, or a transformation produces another instance whose answer could help. You need to choose those subproblems and determine what they must return.

A practitioner may recognize a recursive formula yet be unable to turn an unfamiliar problem into one. A common difficulty appears at recombination: each part returns a correct answer to its own question, but those answers omit information needed for the whole. Another appears at progress: a call changes its input without bringing computation closer to a return.

You can derive a recursive procedure with usable base cases, a reason its calls return, a justified join and an initial account of cost. Where a proposal fails, you can identify a missing operation, an unjustified step or a cost that rules it out. The reader needs to follow finite case distinctions, functions and a simple inductive argument. MATH.4 can supply that argument; C.29.2 supplies the relation between a computational answer and the question it is meant to settle.

Use a suitable existing procedure directly when it already answers the question within the available resources. This method develops recursion for obtaining a finite answer. A server, stream or other intentionally continuing process needs a progress condition appropriate to that behavior.

### CMP.2:2 - Problem

How can one discover a recursive algorithm whose subproblems are obtainable, whose answers suffice to reconstruct the requested result, and whose unfolding has an acceptable cost?

Choosing a familiar equation or writing a self-call does not settle those questions. The designer must connect the meaning of a subproblem to the operation that uses its answer.

### CMP.2:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Small subproblems and sufficient answers | A short returned value can omit the boundary information needed for recombination. |
| Natural structure and useful decomposition | Following input syntax makes some arguments easy; a different split may reduce work or expose the needed result. |
| Generality and effective choice | A mathematical existence argument can leave the next branch or object unavailable to computation. |
| Progress and branching | Every call may become smaller while their number grows too quickly. |
| Simple cost model and actual representation | Counting additions can hide copying, growing integers or expensive access. |
| Reuse and changed questions | A summary adequate for one result may discard information needed by a later result. |

### CMP.2:4 - Solution

**State the answer → propose smaller questions → derive the join → strengthen the result if needed → establish return → compare the work.**

#### CMP.2:4.1 - Fix the question and the available operations

Describe an input `x`, the information available about it, and what a returned answer must allow its recipient to do. Asking for an optimum value, one attaining object, or every attaining object gives different result requirements. State the empty and degenerate cases when they belong to the input family.

List the operations available on this input: inspect a constructor, split an interval, compare keys, compute a remainder, test a condition, or call a supplied procedure. A proposed step such as “choose the correct partition” remains a construction task until the partition can be obtained.

#### CMP.2:4.2 - Choose a decomposition by asking how answers would join

Try a representative input. Where can you take it apart? Follow its constructors, remove one element or split it into smaller pieces. Ask how a solution could use each piece. Alternatively, start with the last choice in a solution. For each possible choice, work out what remains to be solved and what information about the choice the smaller problem needs. When the input does not split naturally, look for a transformation that preserves the answer or lets you recover it from a simpler instance.

For each proposed decomposition, assume correct answers to the smaller questions. Write how to obtain the whole answer for an arbitrary input in each case. Show that the cases cover what the question requires. To find a maximum, for instance, bound every competing value and show how to attain the best one. To return every maximizer, also account for every way of attaining it.

Distinguish what the caller still has from what it must recover. It may be able to inspect the original parts as well as the returned answers. Count that access. A scan at every join can justify the answer yet make this decomposition too costly.

#### CMP.2:4.3 - Strengthen the returned result when the join needs more

Write out the expression for the whole. Pick out any term that depends on just one part and cannot be obtained cheaply from what the caller has. Give the term a meaning on an arbitrary subproblem and ask that subproblem to return it too. For a term that depends on several parts, follow its operands back to the split. Try returning what each part can supply on its own. If a choice in one part restricts the others, try separate returns for each relevant restriction, as for the lengths in §5.1. If a decision depends on context, pass the context down when it is known or delay the decision until the contributions meet.

Now apply the same decomposition to **each added result**. Derive its base values and its expression in terms of the smaller results and available local data. Continue until every call can build the entire promised result for its caller. At the root take the answer originally requested. This is the computational use of strengthening an induction hypothesis (MATH.4). If the extra requirements keep growing or cost too much, reconsider the split, the work done locally or the form of the answer returned by a call.

**Can we process a later piece before we know the earlier result?** In a finite sequence of deterministic updates, leave the incoming state of the later piece as a variable. Try returning the effect of that piece as a function of the variable. Start with one update. Substitute the first of two successive functions into the second. Can we represent the result in the same form, obtain the representations from each piece alone and combine them within budget?

For an affine update `h ↦ Ah + b` with coefficients available locally, return `(A,b)`. If the next update is `h ↦ Ch + d`, together they give `C(Ah + b) + d`. Return `(CA, Cb + d)`. The empty piece leaves the state unchanged. The coefficients may vary with the inputs to each piece. If they depend on the incoming state, this way of preparing the pair needs another argument.

Suppose all inputs to the updates except the states are ready. To obtain every intermediate state, combine neighbouring pieces up a balanced tree, keeping their order. Give the root the starting state. At each split pass the parent's incoming state to the left child. Apply the left child's stored function to that same state to obtain the right child's incoming state. Apply the update at each leaf. In exact arithmetic this works because both groupings of any three successive functions give the same function. Starting at the root, each child therefore gets the state it would have received in sequence. If the next input must be generated from the current output, only the work with inputs already available can start this way. With rounding, check the error against the permitted tolerance for the outputs due. Include the time to obtain the inputs, the cost of the joins and the storage for the tree.

A failed formula alone does not show that the parts returned too little. To test whether information is missing, hold fixed everything the join can observe and vary the underlying parts (CMP.16 §4.5). Different required exact answers rule out every deterministic join with just those observations. If several answers are allowed, look for one acceptable for the entire group of inputs consistent with those observations (CMP.11 §4.2). Even when such an answer exists, give a procedure for obtaining it at the required cost.

#### CMP.2:4.4 - Supply base cases and a decreasing measure

Give a direct result for every stopping case, including any added fields. Cover the remaining inputs with effective branch tests and calls. Require finite local work and finitely many calls at each node. Show that each call stays in the promised domain and moves down in an order admitting no infinite descent. If a later call uses an earlier return, establish both properties for every return allowed at that point.

Look for what remains to process. A proper subterm of a finite tree, a count of unresolved choices or the distance to a stopping boundary may give the decrease. For a nonnegative integer measure, check a strict decrease on every recursive branch under its branch condition. If it never grows but some branches leave it unchanged, try a second such measure that decreases on those branches. The second may grow where the first falls. The pair then decreases in lexicographic order. An infinite path would eventually stop decreasing the first component and have to decrease the second forever, which is impossible.

Use induction in that order to prove return and correctness together (§4.5). Each smaller call returns a valid answer by the induction hypothesis. That justifies using it to construct any later call. With finite local work and finitely many calls, the join can finish. On a failed termination check, look for a missing branch fact, invariant or measure. If an admitted execution can run forever, repair the procedure or report which part of the finite-answer requirement remains unmet.

#### CMP.2:4.5 - Establish the result and expose its computational cost

Use the base and smaller-call assumptions to establish the returned property. Recombination must work for every smaller answer allowed by its specification, including the selected tie behavior. When deriving a program from an existing proof, MATH.12 recovers the operations hidden in that proof.

For one invocation, add the work of testing, dividing, joining and delivering the result to the work of every call it actually makes. Count repeated calls each time, and charge the direct work at leaves. To bound the sum, group calls by depth and bound the work at each depth, using the sizes of the parts and the costs of their operations. A recurrence for the returned values alone leaves this sum open.

For peak space, follow the evaluation order. Count what must coexist, including unfinished calls, earlier results waiting for a join, copies and output. A different order or representation can change that peak without changing the answer. Compare both bounds with the available resources. CMP.3 can share repeated work, CMP.4 can justify excluding alternatives, and CMP.10 can change the cost of access, storage and updates.

#### CMP.2:4.6 - Use the result and revisit the assumption that changed

Recover the requested answer from the return and use it. When the question changes, work back from the new answer to the cases, observations and choices the join needs. Revisit the affected bases, progress and cost. If you try a run, choose one on which the disputed condition matters. A proof covering the promised domain can settle the general claim. For a claim about an implementation, check how it realizes the construction under the conditions of use.

The result may be a working procedure, an unaffordable but informative construction, or a missing operation you can now identify. If construction must continue, use that difference to choose the next move. Supply any proof or test the task requires. Focus further checks on uncertainties that matter to the answer or its use.

### CMP.2:5 - Archetypal Grounding

#### CMP.2:5.1 - A join that initially loses the answer

Find the largest sum of a nonempty contiguous segment of a sequence of integers. A request for the segment itself also needs endpoints. Exclude empty inputs for now. Allowing the empty segment would change the answer on an all-negative input.

Split `[-2,3,-1,4,-5]` into `[-2,3,-1]` and `[4,-5]`. The best sums are 3 and 4, but the segment `[3,-1,4]` crosses the split and gives 6. Replace the left part by `[-1,3,-2]`. Its length and best sum are unchanged, yet the answer is now 5. No join given only the two lengths and best sums can answer both questions correctly.

Every nonempty segment lies on one side or joins a nonempty left suffix to a nonempty right prefix. Either boundary choice can accompany any choice on the other side, so their separate maxima suffice for the crossing sum. Ask each side for its best prefix and suffix too. A prefix of the whole that crosses the split takes **all** of the left part, so it also needs that part's total. A suffix has the reverse requirement. This gives four quantities for each nonempty part:

- `T`: the sum of the whole part;
- `P`: the largest sum of a nonempty prefix;
- `S`: the largest sum of a nonempty suffix;
- `B`: the largest sum of a nonempty contiguous segment.

For a left summary `L` and right summary `R`, construct:

```text
T = L.T + R.T
P = max(L.P, L.T + R.P)
S = max(R.S, R.T + L.S)
B = max(L.B, R.B, L.S + R.P)
```

A singleton `v` returns `(v,v,v,v)`. Split every longer interval into two shorter nonempty intervals. Length decreases on both calls. These formulas recover all four quantities, so induction on length covers every nonempty input. For one attaining segment, carry original endpoints with each selected prefix, suffix and best segment, breaking ties consistently. For all winners, retain or reconstruct all tied alternatives, including all attaining pairs at a winning crossing.

For the original split, the strengthened summaries are `L=(0,1,2,3)` and `R=(-1,4,-1,4)`, ordered as `(T,P,S,B)`. The join yields `(-1,4,1,6)`. With attaining endpoints retained, it returns the segment from the second through fourth element.

With interval views and constant-cost arithmetic, finding one best segment takes constant work per node. For balanced splits the recurrence `W(n)=W(floor(n/2))+W(ceil(n/2))+O(1)` gives `O(n)` work because there are `n` leaves and `n−1` joins. Any binary split down to singletons gives the same node count. Balance controls depth. With balanced splits, depth-first evaluation keeps `O(log n)` fixed-size summaries on the stack. Copying all elements at every split adds linear work per full level. Growing integers can change the cost per addition. Listing all winners can itself take quadratic space if all segments tie and the output stores every pair of endpoints.

**Changed condition.** Limit the length to at most two elements. The earlier winner has length three. The best crossing sum now uses just the last left and first right elements, giving `−1+4=3`. The best internal sum is 4, attained by `[4]`.

Why keep more information? The left parts `[5,4,1,2]` and `[5,4,2,1]` both return `(12,12,12,12)`. Even their best internal sums of length at most two are equal at 9. Append the same right part `[10]`. The new optima are 12 and 11. The limit couples the two boundary choices, so the caller needs to know what each side can contribute within the length left by the other.

For one fixed limit `k ≥ 1`, keep the part's length and total, its best internal sum of length at most `k`, and prefix and suffix sums for each **exact** length from 1 to the smaller of the part's length and `k`. A singleton initializes all the sums with its value. A prefix of length `t` within the left part is already available. A longer one uses the whole left total and the right prefix of length `t − left length`. Reverse the sides for suffixes.

Compare the two internal best sums with all crossings whose two positive lengths add to at most `k`. If no crossing qualifies, use just the internal results. This covers all allowed segments. Direct pairing takes `O(k²)` work per join. For one best sum, build running maxima of right prefix sums in order of length. For each left suffix length `i < k`, look up the best right prefix fitting in `k−i`, capped at the right length. The same comparison now costs `O(k)` per join, including construction of the tables, under the same arithmetic assumptions. This gives one bounded optimum. Reporting every attaining pair also costs the work of recovering and emitting them.

#### CMP.2:5.2 - A subproblem obtained by a transformation

For nonnegative integers with `b>0`, the call in Euclid's algorithm `(a,b) → (b,a mod b)` decreases the second component because `0≤a mod b<b`. The first component may increase relative to its old value. It is the selected measure that must decrease. At `b=0`, return `a`, with the intended convention for `(0,0)` fixed separately.

To compute `gcd(48,18)`, replace the pair by `(18,12)`, then `(12,6)`, then `(6,0)`, and return 6. The equality `gcd(a,b)=gcd(b,a mod b)` follows because a common divisor of either pair divides both entries of the other pair. The remainder operation and decreasing second component turn that equality into a returning procedure.

If the next use also needs coefficients `u,v` with `u*a+v*b=gcd(a,b)`, the returned number alone is insufficient. At `b=0` use `u=1, v=0` when the answer is `a`. Suppose the smaller call supplies `d=u'*b+v'*r`, with `r=a-q*b`. Substitution gives `d=v'*a+(u'-q*v')*b`. Return the updated coefficients too. For the original pair, `6=(-1)*48+3*18`. The same recursive decomposition supports a stronger output through a changed join.

### CMP.2:6 - Bias-Annotation

Familiar syntax can make one decomposition appear inevitable. Compare its join and cost with another plausible decomposition when those differences can change the choice. Conversely, an elegant asymptotic bound can hide operations that the representation in use makes expensive.

To see what crosses the split, trace which operands the join reads. For the general result, justify the base, the join and progress, then obtain any further assurance the intended use requires.

### CMP.2:7 - Conformance Checklist

- The input and wanted result distinguish a value from any witness or continuation information that is needed.
- Each call can be constructed from the data available at that point. Its input is in the promised domain for every permitted earlier return.
- Each node does finite local work and generates finitely many calls. Every recursive path decreases in a well-founded order and ends in a covered base case.
- Bases and joins produce every required field, including any needed by another join. The join works for all allowed returns given the observations available to it, including boundaries and the chosen treatment of ties.
- The cost account includes the branching, recombination and representation costs needed for the requested bound or comparison.
- A changed requirement is followed through the returned information and affected clauses before the procedure is reused.

### CMP.2:8 - Common Anti-Patterns and How to Avoid Them

| Misstep exposed by the method | Consequence and repair |
| --- | --- |
| Assume that the final value for a part suffices for the whole | Try to derive the join with the data it can read. When indistinguishable cases require incompatible answers, look for an extra observation the caller can afford, change what the parts return or reconsider the split. |
| Treat a changed input as a smaller input | Calls can continue indefinitely. State a well-founded decrease and check every recursive branch against it. |
| Treat termination as affordability | An exponential call tree can terminate correctly. Count calls and local work; share repeated subproblems when useful. |
| Reuse a summary without checking a changed question | Work back from the new answer. Keep the summary if the join can still obtain that answer at acceptable cost. Otherwise revisit the missing information and how to obtain it. |

### CMP.2:9 - Consequences

The method makes recursive algorithm design available as a sequence of inspectable choices. It exposes a useful link between mathematical construction and algorithmics: strengthening what a subproblem returns can make a previously unavailable or costly computation possible.

The resulting algorithm need not be the fastest one. Its explicit subproblem and join create opportunities for sharing, new representations, parallel execution or replacement by another algorithm. Those improvements retain their own correctness and resource questions.

### CMP.2:10 - Architectural Rationale

Subproblem meaning, recombination, progress and cost belong together because changing one can force a change in the others. Starting from a recursive syntax would obscure the discovery of the required question and summary. Starting from an induction proof alone can leave the effective decomposition and cost unresolved.

MATH.4 supplies witness construction by induction; MATH.12 supplies extraction from a proof. This pattern constructs and compares recursive obtaining procedures, including decompositions that do not follow the input's constructors. CMP.3 changes how repeated calls are evaluated without silently changing what they ask. C.29.2 retains the common computational formulation and its connection to the receiving question.

### CMP.2:11 - SoTA-Echoing

[Erickson, *Algorithms*, chapter 1](https://jeffe.cs.illinois.edu/teaching/algorithms/book/01-recursion.pdf) develops recursion through reductions to simpler instances and separate correctness and running-time arguments. Adopt the local design question about a correct smaller answer. Adapt it by making the information required at the join explicit and testing a changed output request. A remembered recurrence alone supplies less help when the decomposition itself is missing.

[Ji and colleagues, Definition 3.1, equation (9)](https://arxiv.org/pdf/2202.12193#page=12) require a combination rule that produces both the original result and the auxiliary result at the next level. Their synthesis starts with a program, a constructor and specified languages for the candidate operations. In §4.3 you can use this condition to derive results by hand while the decomposition is still open. It gives no guarantee of a cheap summary.

The available inputs to a join matter. [Hong and Aiken, §1](https://theory.stanford.edu/~aiken/publications/papers/pldi24.pdf#page=2) show how a recursive step can use both the original tail of a list and the result computed for it. Keep a simple return when it suffices on its own or with affordable local access or recomputation. Compare that cost with computing, storing and combining extra fields at every node. A change in representation, memory budget or demand for witnesses can reverse the choice (CMP.3 §§4.4–4.5).

The [Lean reference on recursive definitions](https://lean-lang.org/doc/reference/latest/Definitions/Recursive-Definitions/) distinguishes structural recursion, well-founded measures and forms of partial or continuing behavior. Adopt the distinction between a missing syntactic decrease and an absent termination argument. For a difficult decrease, [Bulwahn, Krauss and Nipkow, §3](https://www21.in.tum.de/~nipkow/pubs/tphols07.pdf#page=5) compare candidate measures at each recursive call in Isabelle/HOL. Try those comparisons by hand in §4.4. An unknown comparison may need proof even when the call decreases. Formal checking can justify its cost for a consequential construction.

### CMP.2:12 - Relations

- **C.29.2 - Computational Formulation:** supplies the requested computational result, elementary operations and connection to use.
- **CMP.1:** supplies reuse through an effective reduction; recursion constructs the repeated same-family reduction and its return.
- **MATH.4 and MATH.12:** supply inductive construction and the obtaining operations recoverable from proof.
- **CMP.3:** shares repeated calls and chooses their evaluation and storage. **CMP.4** handles exclusions among alternative extensions.
- **CMP.11 §4.2 and CMP.16 §§4.4–4.5:** distinguish missing information from a faulty join and explain when a summary can be used again.
- **MATH.20:** supplies bounds used when comparing cost or consequences. The general resource and portfolio methods choose among the constructed alternatives.

### CMP.2:End

## CMP.3 - Share and Schedule Repeated Subcomputations

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.3:1 - Problem frame

**Use this when** a procedure repeatedly obtains the same intermediate answer, or retains so many intermediate values that it cannot finish within the available memory. You need to determine which work can be shared, when to perform it, and what to retain for later use.

The situation occurs in dynamic programming, symbolic evaluation, database computations, program analysis and differentiation of computational graphs. The repeated unit is a subcomputation with stated inputs and a needed result. Similar-looking calls may still require different answers because their data, assumptions or effects differ.

The gain is an evaluation procedure that performs less repeated work or fits the available storage while preserving the requested answer. The reader needs to understand a function call and a directed dependency graph; the graph is explained here as a set of intermediate results with arrows from each prerequisite to its consumer. CMP.2 can supply the original recursive procedure.

Direct recomputation is often best for a cheap, seldom-repeated operation. Apply this method when sharing or storage choices can change the feasibility or cost of the computation. A changing environment requires the meaning of reuse to be established before previous results are used.

### CMP.3:2 - Problem

How can repeated computations be identified and reorganized without merging cases that need different answers, using an evaluation order and storage policy that support the requested result?

“Cache the answer” leaves three questions open: what counts as the same question, which answers must already be available, and whether the retained information suffices for the eventual output.

### CMP.3:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Sharing and distinctions | A coarse reuse key saves work but can conflate different continuations. |
| Demand and predictable order | Computing only requested states avoids unused work; a regular order can simplify access and scheduling. |
| Time and storage | Retaining values avoids computation but can exhaust memory or increase data movement. |
| Value and witness | A small working table can retain the optimum value while losing the path attaining it. |
| Reuse and change | An answer remains usable only while the data and conditions on which it depends still apply. |
| Mathematical equality and execution effects | Repeating a pure calculation and repeating an observation or state change can produce different behavior. |

### CMP.3:4 - Solution

**Name the repeated question → retain its determining information → expose dependencies → choose evaluation order → choose retained values → recover the required output.**

#### CMP.3:4.1 - State what a subcomputation means

Describe the result of one subcomputation as a function of its inputs and fixed environment. Which data, operations or costs did you hold fixed when you named the question? Try changing what you held fixed. If a change affects the answer or how the next step can use it, keep that information in the question or restrict reuse to where it stays fixed (§5.1).

For optimization, distinguish the best remaining value from accumulated cost already incurred. If two histories lead to the same remaining problem but have different past costs, share the remaining answer and combine it with each history's cost. Merging the complete histories may lose a better total. When history changes the allowed future choices, retain that history information in the state.

Even before implementation, trace a proposed calculation back from the answer. Where it branches, look for inputs to one branch that another branch must also obtain. If the split is still open, try the alternatives for the last step and work back to what each would need (CMP.2). Check whether one answer can serve the different calls (§4.2). If the pattern of calls is unclear, try varying the input to see where the question recurs. A recursion tree can then be designed around those questions instead of optimized after the fact.

#### CMP.3:4.2 - Define reuse by the answer the continuation needs

Choose a representation of subproblem identity, often called a key. For each key, check every answer the cache could supply against every call that could receive it. Each continuation must still get an acceptable result. If calls allow different sets of answers, try computing and storing only answers they can all use (CMP.2 §4.3). The key can contain input values, an immutable object's identity, a data revision, parameters and relevant assumptions. A cache local to one fixed computation may keep some of these implicit in its scope.

**What can we share when the answers differ?** Write each answer in terms of the common data and the request. Look for an earlier result the calls can share. Try moving an operation on every stored item to the request side of the expression. Can we do it once per request? What still needs doing for each item?

In attention, suppose a head scores each stored column vector `x` by forming its key `Kx` and taking the inner product with the query `q`. In exact real arithmetic `qᵀ(Kx) = (Kᵀq)ᵀx`. When the head uses the same linear map `K` for every item, transform its query once and score the common store of vectors. Heads may keep different maps. If the head also uses one linear value map `V`, the weighted sum of the vectors `Vx` equals `V` applied to the same weighted sum of the original vectors. If each key `Kx` then undergoes a rotation `Rᵢ` that varies with position, the transformed query `KᵀRᵢᵀq` can vary too. Try sharing the part of the calculation that stays fixed and count the remaining work at each position.

When would the common store save space? For each retained item compare the size of `x` with the combined size of the keys and values it would replace. Count shared data once on each side. If both designs must keep `x` for another use, count only the extra space each scheme needs alongside it. Check how many items must be live together (§4.4). Compare the costs of preparing and reading each representation and processing each request. One stored copy may still be read separately by every head.

**Could we answer later requests without revisiting the items?** Try writing what each item contributes to a scalar total as a sum of products. In each product one factor should depend only on the request and the other only on the item. Look for the same request factor in several terms and collect them. A dot product already has this form, with one product per coordinate. Taking its exponential need not preserve that separation.

How can we find such a split from a finite table of contributions? Put the items in columns. Each row gives the contributions to one request. Start with no rows selected. Work down the table. Try to express each row as a linear combination of the selected rows. With none selected you can produce only a zero row. If you cannot, select it too. For each column write one equation requiring the combination to give its entry. Solve these equations together by elimination in exact arithmetic. Each selected row now gives one factor as a function of the item. For each request the coefficients that reproduce its row give the request factors. This works because adding rows leaves each earlier combination available. Why is that the least number of products? A split with fewer products cannot give the whole table. Its item factors would have to span all the selected rows, which are linearly independent. This limit concerns exact sums of products on that table. For requests or items outside it, derive the split from the rule for their contributions.

Now add up each item factor as the items arrive. At a request, multiply each running sum by its request factor and add the results. Expanding these sums gives each item’s contribution once. Check whether the factors are available in time and whether calculating them, keeping the sums and combining them costs less than reading the items again.

**Can a recurrent block do the work of attention?** Write the weighted average as a sum of weighted values divided by a sum of weights. Look for a split of each unnormalised weight into a fixed number of products as above. For each product keep two sums, starting from zero. Add the item factor to one and the item factor times the item’s value vector to the other. Apply the request factors to form the denominator and numerator respectively. Divide once. This gives the same average in exact arithmetic for a positive total weight. For fixed vector sizes the number of accumulators stays fixed. Check how much precision they need as the history grows. If the value of an old item can change, what must we keep to subtract the old contribution and add the new one? Check too which items each request may use. A sum that includes forbidden items needs a way to exclude them.

If the split approximates the weights, suppose both sets of weights are nonnegative and both totals positive. Subtract the approximate average from each value. The sum of those differences with the approximate weights is zero. With the exact weights it is the difference between the averages times the exact total weight. Subtract the zero sum. Each difference now carries just the error in its weight. Its length is at most the largest distance between two values, since the approximate average is a convex combination. An upper bound on the error in the average is therefore that distance times the sum of the absolute weight errors divided by the exact total weight. Can we use the bound without reading all the items? If each absolute weight error is at most a fraction of its exact weight, the sum of the errors in absolute value is at most that fraction of the total. Multiply the fraction by a known diameter bound for the values.

To keep recent items separate, add older items to the sums as they leave the recent window. Combine both groups’ numerators and both denominators on the same scale before dividing. Which work can proceed before the next request arrives ([CMP.2 §4.3](#cmp243---strengthen-the-returned-result-when-the-join-needs-more))?

**Could we read only the best matches?** Check rounding and which items the search returns. Keeping only the items with the largest scores can change the answer even if the scores are exact. With softmax over finite scores, split the items into two nonempty groups. The full answer mixes the two weighted averages of the value vectors in proportion to the groups’ total weights. Renormalizing on the retained group gives just its average. Subtracting, the error in any norm is the omitted fraction of the total weight times the distance between the two averages. To bound that distance, use an upper bound that covers every pair of a retained and an omitted value vector. The difference of the averages is itself a weighted average of these pairwise differences. If a search index bounds each of the `m` omitted scores by `u`, their unnormalized weight is at most `m exp(u)`. Divide that bound by itself plus the retained unnormalized weight to bound the omitted fraction. Check whether the bounds needed for the promised accuracy are available within budget.

MATH.2 supplies the reasoning behind an identification: the operation used after identification must give the same required result whichever representative was used. An implementation also needs an effective way to recognize the keys. A hash narrows candidates; resolve collisions before treating different data as identical.

Distinguish completed answers from computations that have merely begun. Reading an unfinished entry as a result can introduce circular reasoning. In parallel evaluation, decide whether repeated demand waits for one producer or safely computes another copy; preserve the meaning of completion in either case.

For operations with effects, ask what would happen a different number of times. Would reuse change what is observed, what is done or how the results depend on each other? If it would, separate obtaining the inputs from the pure calculation on them. Check which occurrences the recipient needs to keep (§5.2).

#### CMP.3:4.3 - Construct the dependency graph and an evaluation order

For each distinct subproblem, identify which other results are needed to obtain its answer. Make the direction from prerequisite to consumer explicit. Count distinct states and the work needed to combine each state's prerequisites and alternatives; the number of states alone does not establish the total cost.

For finitely many required states with acyclic dependencies and finite work at each state, two standard constructions are available. An acyclic chain of ever new prerequisites need never return.

| Construction | How it obtains results | Useful condition |
| --- | --- | --- |
| Memoized evaluation | On a call, return a completed stored answer if present; otherwise obtain prerequisites, compute the result and store it. | Only part of the possible graph is expected to be reached. |
| Ordered table evaluation | Obtain a topological order, in which prerequisites precede their consumers, and compute states in that order. | The needed state region and dependency order are known and regular access helps. |

To order a finite graph, direct each dependency from prerequisite to consumer. Take any state with no incoming edges, enter it in the order and remove its outgoing edges along with that state. Continue among the remaining states. Each enters after all its prerequisites. If states remain but none is ready, follow a remaining incoming edge backwards at each step. Finiteness forces a repeated state, exhibiting a cycle.

These methods can be combined by regions. Independent ready states can also be evaluated concurrently, provided the sharing and combination operations preserve the result.

A directed cycle prevents this simple ordering. Determine whether it is an erroneous recursive dependency, a finite-horizon problem missing its horizon coordinate, or a genuine fixed-point problem. For a genuine cycle, provide the iteration, ordering or other solving method and its result conditions. Adding memoization alone does not solve mutually dependent equations.

#### CMP.3:4.4 - Retain what remains live, and recompute selectively

A value is live along an execution path while a later operation on that path still needs it. Include uses in reconstructing the requested output. For a fixed schedule, find the last consumer and release the storage after that use. When the schedule or the next branch is still open, work back from each permitted later read to where its value must come from. At a choice still open, preserve a way to obtain every value a permitted continuation can need until that choice or another observation rules the need out. A live value can also be discarded earlier if it can be obtained again when needed at an acceptable cost and with the required meaning.

Compare full retention, a moving set of recent values, and selected stored checkpoints from which intervening work is recomputed. Include key storage, lookup, copying, arithmetic size and transfer costs where they affect the required cost estimate or choice. The mathematical dependency graph can be unchanged while these execution costs differ substantially.

Recomputation must reproduce the needed value from retained inputs and conditions. If it repeats an external effect or uses changed data, its meaning needs separate treatment. A stored checkpoint is useful only if it contains enough information to restart that part of the computation.

#### CMP.3:4.5 - Recover the value, witness or continuation actually requested

For each return, ask what the recipient must obtain. A dynamic program may return only an optimum value, one attaining sequence of choices, a count, or all attaining sequences. Store a selected predecessor when one witness is required, retain all relevant alternatives when their multiplicity matters, or provide an additional reconstruction procedure.

**How can we recover one optimal path after discarding predecessors?** On a finite acyclic graph with additive costs, find a set of states that every feasible path must visit. In a topological order (§4.3), coincident endpoints need only the empty path and a finish before the start is unreachable. Otherwise cut the order between start and finish. Take the heads of all edges crossing the cut. Every path has to cross. Give the start cost zero. In topological order, give each other reachable state the least sum of the cost to a predecessor and the cost of the edge from it. Work back from zero at the finish in reverse order, using outgoing edges and the costs from their heads to the finish. At each such state obtain the least cost to reach it and the least cost to finish from it. Keep only states reachable from the start and able to reach the finish. If none remain there is no path. Otherwise minimize the sum, counting each cost once. Every path costs at least that much. Joining minimizing parts attains the bound if the state carries everything needed to make the two parts compatible (§4.1).

Repeat on the two parts when both parts are smaller. Otherwise solve directly or change the split. Release the stored costs before descending. Count the work of the extra passes and the space for outstanding calls, as well as what the computation must retain for each pass. A tie permits a choice when any optimal path will serve. To reproduce a particular choice, preserve the tie rule across the split (§5.1).

**What changes when we use the answer again?** Check the requested result and key first. Invalidate affected consumers, recompute them or establish why the change cannot affect them. For a fixed, deterministic calculation on immutable inputs for each run, with all reads recorded and no other effects, check the old reads in their original order. Unchanged answers imply the same next read or return. Upon the first changed answer, [recover which inputs the calculation now needs](https://fpf.tools/A.6.3.RT.OE:4.5). A later read from the old run may no longer be valid. Retain the new dependencies even when the returned value agrees. Continue reusing that value wherever agreement settles the whole receiving question (§5.2). Rebuilding a small calculation can cost less than tracking these dependencies.

#### CMP.3:4.6 - Compare the resulting procedure with the original

Compare both procedures for the whole requested result, including its recovery. Establish why reuse and the storage policy preserve that result throughout the claimed range. To probe a doubtful dependency, vary an input or use that could break the proposed identification or storage policy. Check returned content as well as operation counts. The method's result is the changed computation and its resource consequence.

A theoretical bound can guide an initial implementation. Measurements can distinguish alternatives whose constant factors or memory use matter. Obtain the observations and arguments the task requires. For optional work, use C.11.DUA §4.2 to compare what a measurement, argument or experiment could establish with the cost of obtaining it.

### CMP.3:5 - Archetypal Grounding

#### CMP.3:5.1 - Obtain a sequence-editing answer without expanding repeated calls

Let `D(i,j)` be the smallest number of unit-cost insertions, deletions and substitutions transforming the first `i` characters of fixed sequence `A` into the first `j` characters of fixed sequence `B`. Matching characters cost zero. Then:

```text
D(0,j) = j
D(i,0) = i
D(i,j) = min(D(i-1,j)+1,
             D(i,j-1)+1,
             D(i-1,j-1) + (0 if A[i]=B[j] else 1))
```

The original characters that survive keep their order. Align them with their final positions. Each changed survivor costs at least one substitution, each lost original a deletion and each new character an insertion. Editing by columns attains that cost. Thus an optimal alignment suffices even when edits occur in any order. Its last column consumes A’s last character, B’s or both. Removing it gives a smaller prefix problem. Appending it to an optimal smaller alignment gives the corresponding candidate. Positions start at 1.

Naively unfolding this recurrence repeatedly requests the same prefix pairs. Within one fixed pair of sequences and one cost rule, use `(i,j)` as the key. Each dependency lies in the previous row or earlier in the current row, so increasing rows and then columns works. The decrease in `i+j` also permits evaluation in increasing order of that sum.

For `A=CAB` and `B=AB`, the complete table is:

| Prefix of A | Empty | A | AB |
| --- | --- | --- | --- |
| Empty | 0 | 1 | 2 |
| C | 1 | 1 | 2 |
| CA | 2 | 1 | 2 |
| CAB | 3 | 2 | 1 |

The result is 1; deleting the initial C attains it. There are `(m+1)(n+1)` states for lengths `m,n`, with constant work per interior state under constant-cost character comparison and small-integer arithmetic. Full retention uses `O(mn)` cells. If only the distance is required, the preceding and current row suffice, giving `O(n)` working cells.

**Changed output.** The recipient now needs an edit script. To see what the last two rows can lose, compare editing `CAA` and `ABA` to `AA`. Both end with rows `2,1,1` and `3,2,1`. A one-edit script must delete the first character in one case and the second in the other. The rows alone cannot choose the position. Storing a minimizing predecessor in each cell would let us trace a path back from `(m,n)`.

**If we can reread the strings**, apply §4.5. Every edit path visits the middle row because each step advances at most one row. Compute costs to that row from both ends, using the suffixes for the backward pass. Choose a column minimizing the sum. Discard the rows and reconstruct the two paths [recursively](https://fpf.tools/CMP.2:4). Solve directly if either string is empty or the first has length one.

Splitting the first string as evenly as possible gives each part at most two thirds of its length for $m\ge 2$. The two widths sum to $n$, so the total area still to process falls by at least a third per level. With constant work per cell, the passes together take $O(mn)$ time for positive lengths. Empty sides need only the edits they emit. Rolling rows take $O(n+1)$ cells and the stack takes $O(1+\log m)$ entries with ranges into the given strings. The allowed edits stay the same.

**Changed reuse scope:** for `A=CB`, `B=AB`, the value at `(2,2)` is 1; for `A=CA`, `B=AB`, it is 2. A global cache keyed only by `(i,j)` would conflate them. Restrict the cache to a fixed pair of strings with fixed edits and costs or include the input identity and any differences in permitted edits or costs that affect the answer.

#### CMP.3:5.2 - Share an expression while preserving its interpretation

For `f(x,y)=(x+y)*(x+y)+(x+y)`, build one node `t=x+y` with three uses, then obtain `t*t+t`. With `x=2,y=3`, the result is 30. This replaces three additions of `x+y` by one and shares its stored value until the final addition.

If `y` changes to 4, `t` and its consumers change. The new result is 42. But suppose each occurrence of `y` means “read the next measurement”. Reuse can replace three different measurements by one. Repeating a random draw and sharing one sample can also give different dependencies. Share the pure addition only where the intended inputs permit it (§4.2).

Now obtain `y` from one of two records selected by a flag. Switch the flag when both records say 4. The answer stays 42. The next change to the newly selected record must reach the addition, even if the former record has since been removed (§4.5).

In differentiation of a longer expression graph, intermediate values may be needed again in reverse order. Keeping all of them can exceed memory. Retain selected restart values and recompute intervening pure operations when needed, comparing the extra work with reduced storage. This applies the same method to a different receiving algorithm.

### CMP.3:6 - Bias-Annotation

Visible repetition can encourage indiscriminate caching. The profitable unit may instead be a larger common subproblem, or no shared unit at all when lookup costs dominate. A small count of stored cells can also hide large objects, metadata and movement between memory levels.

Results obtained from fixed data invite overgeneralization to changing environments. State where a key's omitted parameters are held fixed, and revisit that boundary when the result is reused elsewhere.

### CMP.3:7 - Conformance Checklist

- Two questions sharing a key in its scope can use the same stored answer, including any required recovery of witnesses.
- Equal keys justify the required reuse, including relevant effects, randomness and changed inputs.
- Dependencies determine an evaluation order, or a separate method resolves the genuine cycles.
- Completed results are distinguished from work still being evaluated.
- Storage and recomputation choices preserve the final value, witness or continuation that is required.
- The resource comparison counts relevant transitions, arithmetic, access and storage as well as states.
- The changed-condition use follows the dependency or output requirement that changed.

### CMP.3:8 - Common Anti-Patterns and How to Avoid Them

| Misstep exposed by the method | Consequence and repair |
| --- | --- |
| Key a subproblem by its position across changing inputs | The same indices can name different pairs of prefixes. Bind the key to the input and conditions or narrow the cache's lifetime. |
| Treat an in-progress entry as an answer | A cyclic dependency can return unsupported content. Keep completion explicit and supply the appropriate cycle-solving method. |
| Discard predecessors while promising a witness | The retained values alone may leave the attaining object undetermined. Retain choices or construct a reconstruction pass. |
| Share effects as if they were pure calculations | Observations, updates or random dependence can change. Identify the fixed data calculation that is interchangeable. |

### CMP.3:9 - Consequences

Many repeated call trees become a much smaller graph of distinct questions. Evaluation order and retention become design choices, making time, memory and output reconstruction comparable.

The transformation creates responsibilities for identity and change. Its benefit depends on repetition, graph size and access costs; a dependency graph can itself be enormous. A correct shared computation can still be unaffordable, which may call for a changed representation, approximation or problem formulation.

### CMP.3:10 - Architectural Rationale

Identity, dependencies, evaluation and lifetime form one method because changing the result being shared can alter all four. Separating “add a cache” from the required continuation would hide the main correctness question. Including selective recomputation prevents storage minimization and computation minimization from being treated as the same objective.

The mathematical identification is supplied by MATH.2, the subproblem construction by CMP.2, and common computational formulation by C.29.2. This pattern supplies the algorithmic reorganization. It can serve numerical, symbolic and learning procedures.

### CMP.3:11 - SoTA-Echoing

[Erickson, *Algorithms*, chapter 3, especially §3.7](https://jeffe.web.engr.illinois.edu/teaching/algorithms/book/03-dynprog.pdf) develops memoization, deliberate evaluation order, space saving and reconstruction of sequence-editing answers. Adopt the progression from a meaningful recurrence to distinct subproblems and their evaluation. Extend the identity question explicitly to changing inputs and effectful operations. Section 5.1 shows what the last two rows allow us to infer.

[Hirschberg, Algorithm C](https://ics.uci.edu/~dhirschb/pubs/p341-hirschberg.pdf) reconstructs a longest common subsequence in linear space. **Adapt** the split to additive path costs in §4.5 and to edit scripts in §5.1. It saves the predecessor table at the cost of repeated passes. It relies on access to the inputs and on being able to join both paths at the chosen state.

The [JAX checkpointing guide](https://docs.jax.dev/en/latest/gradient-checkpointing.html) shows what to save, transfer to host memory or recompute for differentiation. **Adopt** that choice in §4.4. The best schedule depends on the compiler and hardware. For a changed input, **adapt** [rustc’s ordered dependency checks](https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation.html) in §4.5. Revisiting an obsolete branch first can attempt an answer that is no longer defined (§5.2).

Compare the cost of repeated passes with storing and retrieving the answers (§§4.3–4.5). Full retention is simpler when memory is ample and reconstruction would dominate. Prefer recalculation for cheap or rarely used answers. Reconsider the choice when effects change what can be shared, the requested witness or readout costs change, or a competing method improves the trade-off.

### CMP.3:12 - Relations

- **CMP.2:** constructs the subproblems and their combination; this method changes how repeated questions are evaluated.
- **MATH.2:** supplies identification under operations; **A.3.3** helps restore state information when equal retained states allow different continuations.
- **C.29.2:** supplies computational result and resource conditions. **C.29.3** applies when realization changes the relevant execution assumptions.
- **MMP.8:** supplies information restrictions for adaptive choices; a computation used to obtain such a policy must preserve the observations and history on which its choices depend.
- **C.11.DUA §4.2:** identify the checks and measurements due. Weigh the value of further evidence or optimization against its cost.

### CMP.3:End

## CMP.4 - Construct Computational Search with Justified Exclusions

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.4:1 - Problem frame

**Use this when** an answer must be constructed by choosing among alternatives, direct enumeration is too costly, and information about a partial choice can eliminate some of its completions. You need a search procedure that saves work while retaining the answers its recipient needs.

Examples include finding an assignment satisfying constraints, selecting a best combination, constructing a counterexample and exploring possible program states. The general difficulty is deciding which alternatives may be omitted. A promising search order can find an answer quickly while providing no reason to exclude the alternatives visited later.

The gain is a search with explicit coverage, useful exclusion rules and a result that remains interpretable if computation is interrupted. The reader needs finite sets, logical conditions and inequalities; MATH.20 supplies a more developed bound argument. C.29.2 supplies the wanted computational answer.

Use direct construction or enumeration when it already solves the problem at acceptable cost. Heuristic search is also useful when a good candidate is enough. Justify exclusions against the requested result. A satisfactory candidate can suffice without a proof of global optimality.

### CMP.4:2 - Problem

How can a procedure omit whole sets of candidates and still return a valid witness, a justified optimum or a warranted statement that no required answer exists?

The exclusion must concern every relevant completion represented by the omitted branch. Failure of one attempted completion or poor predicted performance alone does not establish that result.

### CMP.4:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Coverage and early progress | Broad exploration retains alternatives; informed order may obtain a useful witness sooner. |
| Cheap and strong exclusions | A weak inexpensive bound can save more total work than a costly tight bound. |
| One answer and all answers | A rule preserving one optimum can discard other attaining objects. |
| Current candidate and remaining possibility | A feasible result establishes what can be done; a branch bound constrains what remains possible. |
| Reuse and assumptions | A learned conflict can remain useful across branches but fail after constraints change. |
| Return time and strength of conclusion | An interrupted search can still supply a candidate and a bound, while exhaustion supports a stronger conclusion. |

### CMP.4:4 - Solution

**Represent the alternatives → cover them by extensions → derive exclusions → choose exploration order → retain the remaining possibility → return the supported answer.**

#### CMP.4:4.1 - Define a partial choice and its completions

Decide what counts as one complete candidate and how to check admissibility. Do you need a feasible witness, just the optimum value, one optimal witness, every optimum, a count or a counterexample? For optimization, state the criterion and its direction. For enumeration or counting, decide when two constructions represent the same answer.

Try building a candidate one decision at a time. At a pause, vary the earlier decisions. Keep enough in the representation `s` to reconstruct the required answer and to recognise what can still be added, at what cost. Explain which complete candidates it represents and what information is still undecided. Include past choices when they change future feasibility or cost. If several histories have the same remaining question, CMP.3 can share that question while preserving the history-dependent contribution.

Start with a state covering the full question. Pick an undecided choice and give a child to each remaining possibility. For any required completion, show which child can still produce it. When a partial choice can itself finish the job, consider stopping there **as well as** extending it. An answer available now may leave longer answers to find.

For a count, add the counts for stopping and for the children only when their sets of requested answers are disjoint. Two paths, or two different assignments to auxiliary variables, can name the same answer. Give each answer one construction by fixing the order and resolving remaining duplicates, or identify the answers and count each once. To use symmetry, show how to get the required answers from the representatives. Count distinct images when a symmetry can fix an answer.

#### CMP.4:4.2 - Derive an exclusion that applies to the entire branch

Select a reason for omitting `s` according to the result required:

| Reason | Required argument | What it allows |
| --- | --- | --- |
| Infeasibility | No completion of `s` can satisfy the original conditions. | Discard `s` when looking for admissible answers. |
| Bound | A valid bound on every admissible completion meets the pruning test for the required result. | Discard the branch for that objective and request. |
| Dominance | For one optimum a retained choice can replace the discarded one if it is feasible and at least as good on every relevant continuation. | For all optima preserve ties with the required multiplicities. To count all feasible answers, also account for strictly worse ones. |
| Equivalent completions | A retained representative accounts for the answers required from `s`. | Share or omit duplicate work with the appropriate treatment of identity and multiplicity. |

**Propagate the constraints.** For a variable with a finite domain, take a possible value and one constraint involving it. Can this value and some combination of remaining values for the other variables satisfy that constraint together? If no such combination exists, remove that value from the variable’s domain. Any solution using that value would have supplied such a combination. Reconsider constraints affected by a deletion. An empty domain proves a conflict. Support in each constraint separately can come from incompatible assignments, so surviving values can still need search. When you backtrack, undo restrictions that depended on the abandoned choices (§4.3).

**Construct a replacement.** For dominance, take an arbitrary admissible completion of the branch you would drop. Try to carry its remaining choices over to the retained branch. Check that the resources, restrictions and accumulated score permit that continuation or give an explicit substitute with at least as good a final score. Keep a route to the substitute. Two equivalent branches cannot justify dropping each other. For all optima, recover distinct tied answers as well.

**Bound the remaining possibility.** For maximization, a verified feasible candidate with value `L` establishes a lower bound on the optimum. The best feasible candidate found so far is the *incumbent*. Derive an upper bound `U(s)` on all admissible completions. With an additive score, include the contribution already fixed and bound the rest under the resources still available. You can enlarge the remaining feasible set and bound its optimum from above (CMP.5 §4.2). A feasible point of the enlargement alone gives no such guarantee.

If only the optimum value is required, `U(s)≤L` rules out any improvement in this branch. You can retain the established bound without keeping the candidate itself. If you must also return one optimal witness, use this exclusion when you can still deliver a feasible candidate worth at least `L`. If every attaining candidate is required, equality can still hide another answer. Use `U(s)<L` for this exclusion by score alone. When a better incumbent appears, replace the old list of winners. When another candidate ties, keep it or a way to recover it if the request needs it.

For minimization, reverse the bound directions: a lower bound on every completion is compared with the cost of a known feasible candidate. A candidate score and a bound on all completions have different roles even when their numerical values coincide.

#### CMP.4:4.3 - Reuse consequences within their conditions

Trace a contradiction back to the decisions and conditions that forced it. For an empty domain, account for every value ruled out. Follow each inferred restriction back through the earlier restrictions and constraints that justified it. Their joint premises rule out the combination even on another path. To shorten that conflict, drop a premise only if you can still establish the contradiction. A shorter explanation can exclude more branches.

Use such a forbidden combination (a *nogood*) wherever the constraints and assumptions used to derive it hold. If all but one of its assignments are forced, exclude the remaining assignment. Keep any temporary assumption in the condition or limit use to its scope. In particular, failure to beat a target under a score cutoff leaves open whether the original constraints have a solution.

After a domain, constraint or objective change, recheck the affected inferences. Adding a restriction alone preserves a proved infeasibility for that branch. Relaxing one can reopen it. Before reusing a bound, check that its grounds still hold, including the feasibility and score of any candidate it relies on. If a conflict or bound loses its justification, restore or regenerate the branches it excluded unless another argument still covers them.

An observation that a branch was unpromising can guide ordering. Turning it into an exclusion requires the corresponding all-completions argument or an explicitly weaker heuristic conclusion. This is particularly relevant when a learned model proposes branches or estimates their value.

##### CMP.4:4.3.1 - What can I still build from two unsuccessful programs?

*What does each program leave in each case? Could the same next instruction expose a difference? What would be enough to choose between finished programs?* You can ask this after a success too. If a new version stops with the right answer, which ways of carrying on would you lose by keeping only that version?

Use this when constructing a program from a finite set of operations. You want one sequence that works on a finite group of possible inputs. You can later ask which earlier observations would let you use different sequences for different groups ([C.39:4.3.4.2](https://fpf.tools/C.39:4.3.4.2)). You need the construction below only if a simpler argument leaves the choice open.

**Construct the effects before comparing the verdicts.** Suppose each instruction acts on a finite state and has a unique successor wherever it is available. Include any past facts that affect availability, the next state or the required result. The finite-state bound below applies to the enlarged states, so check that there are still only finitely many. At the end, the acceptable states can differ by input. Instructions can be freely concatenated subject to availability. Count one step per instruction. There is no further observation or branching within the sequence.

1. Make one row for each possible input in the group. Write its starting state, what would count as success for this row and its current state. Start with the empty program. Its column of current states is the starting column.
2. Explore columns in order of increasing program length (breadth-first search). Test for success on every row, starting at length zero and including any allowed length limit. At the first success, follow the predecessors back and reverse the instruction list to obtain a shortest sequence. Continue if you need other reachable effects.
3. Unless the length limit has been reached, try each instruction available on **every** row. Apply it down the column. Compare successor columns row by row. Queue each newly reached column once and keep its predecessor and instruction. If some rows prevent using an instruction, a group excluding those rows may admit it. Search again on that group before ruling it out.

With `n` states and `m` rows there are at most `n^m` columns. Every permitted sequence follows a path from the starting column. Once two paths reach the same column, the same instructions are available and each will produce the same successor. The shorter path leaves at least as much of the length allowance. Keeping the first visit therefore suffices for a shortest witness. Exhaustion without a successful column establishes impossibility for the group under the stated limits. For a different cost measure, justify the exploration order and the comparison of paths again.

To recover **all** shortest instruction sequences, store every predecessor and instruction reaching a column at its shortest length. This includes repeated visits at that length. Two different instructions from the same predecessor can both count. Finish generating and checking the entire first successful length. Recover all paths to every successful column at that length. Ignore longer paths even if you have already put them in the queue. Every prefix of a shortest solution is shortest for its column, since replacing it by a shorter prefix would let the same suffix finish sooner.

**Why keep the row identities?** When different starts call for different results, two programs can reach the same set of states and assign them to different inputs. When every row has the same goal and only the current states matter, a set of possible states can suffice. If you later want to split the inputs, you may have to recover the correspondence.

**Can I keep less?** Try replacing each state by the answer to “Would stopping here work?” This can settle whether to use a *finished* program. To build on a prefix, try the same next instruction after both prefixes. Two failures can now yield a failure and a success. To find exactly which distinctions matter for each row, apply [MATH.2:4.3.1](https://fpf.tools/MATH.2:4.3.1) with that row's success test and the available instructions. Refine groups of states whenever the same instruction would take members to different groups. Keep the instruction and the earlier reason for the split. Together they give a continuation that exposes the difference. A split made because an instruction is unavailable on one side already has its witness.

The resulting groups preserve that row's answer and availability after every continuation. They may distinguish more than necessary for one bounded search or one group of inputs. To check whether a distinction matters **for the group**, apply the same refinement to the graph of columns with the joint success test and jointly available instructions. For a remaining limit of `k` steps, compare stopping now, then compare which instructions can run next and the results of the comparison for `k−1` steps after each. At zero compare only stopping. This bounded test preserves the ability to try the same suffix and obtain the same verdict within the allowance.

**Must we preserve successful continuations or every opportunity to try?** A replacement may have to support every successful continuation of the old program, even ones nobody has tried. Extra capabilities are allowed in this comparison. To test this one direction, keep the input group fixed and assume the finite, deterministic conditions above. Establish which instruction in the replacement, if any, corresponds to each old instruction. Use one fixed correspondence. Compare an old and a new column, with the corresponding inputs. Use the agreed success test on each side. For a promise to reproduce the old outputs, compare the outputs on corresponding rows as well. Keep two questions apart. Must every permitted sequence on the old side still run? Or must every sequence that would end in success on the old side still run and succeed?

Start with the pair of columns after the two prefixes. Check that both prefixes run on their intended inputs. If the replacement must also accept the old prefix, check that separately. Explore a common allowance of further steps, or all reachable pairs if there is no limit, in order of increasing length. Include stopping immediately. From each pair try every instruction available on all the old rows. Follow its counterpart on the new side, if still available. A missing counterpart counts as a failure to run. If it fails to run on even one new row, record that the new continuation is unavailable and carry that fact forward as you extend the old side.

* To find a lost opportunity to try, look for the first such failure to run. You can stop there if that is the only question.
* To find a lost success, look for a pair where all old rows succeed and the new sequence is unavailable or fails the joint success test. If the same outputs are due on success, include a difference on any row as a failure. Keep going after loss of availability to see if the old sequence can reach success. A lost operation can be irrelevant to this second promise.

Keep the first visit to each pair and how you reached it. A repeat would allow the same instructions, lead to the same pairs and leave no more of any length allowance. The pairs include those with the new side unavailable. Include any output that affects the test in the state. There are finitely many. Thus the earliest failure of the selected promise gives a shortest sequence to reconsider, and exhaustion within the allowance establishes that promise. If a different sequence may do the job, first recover what the user has to obtain and try the earlier construction with that goal. If the user can choose a next request after observing the result, [establish which choices and outcomes must survive](https://fpf.tools/C.39:4.3.4.18) before comparing commands.

**What survives a change?** With unchanged instructions, try the new goal on the retained columns. Do the recorded states still determine success for every input? Are the distinctions dropped when merging columns still irrelevant? Rebuild any lost alternatives the new goal needs. Even if the old mergers remain valid, a stop at the first success may have left columns unexplored.

**For a revised task**, check which premises an earlier exclusion used. Reuse it where those premises still hold. If you grouped programs by tests on a sample, a new input can separate members of an old group. Before ruling out a solution on the enlarged domain, recover or regenerate any candidates whose exclusion you can no longer justify. Compare the cost of keeping alternatives with the cost and feasibility of rebuilding them ([CMP.10:4.3](https://fpf.tools/CMP.10:4.3)).

#### CMP.4:4.4 - Choose the exploration order for the next useful result

Start with the whole problem pending. If memory for pending branches is scarce, try depth-first search with one child generated at a time. At each unfinished ancestor, keep enough information to restore the state and resume with the next child. Count the space for these records along the current path. Include any other storage for generating children, tracking visited states, retaining conflicts and returning answers. To improve the remaining bound, try the branch that currently limits it. To obtain an incumbent early, try a promising feasible completion.

For each selected state, propagate the applicable constraints and use any justified exclusion. Check a candidate available by stopping here. Record what the request needs from it. If that settles the request, stop. Otherwise generate the remaining extensions, together or as needed in the chosen order, even after a success.

Keep the following coverage throughout. Every answer that could still matter is either accounted for or represented in unfinished work. Include work taken out of a queue for processing. During a split, keep the parent or its unprocessed remainder until the children and exclusions account for it. A child can inherit a valid bound on its parent before you spend work tightening it. On resumption avoid counting completed work twice.

For exhaustion, show that each expansion finishes and the work runs out. Finite branching with strict descent as in CMP.2 §4.4 suffices. On a finite graph, justify merging states for this request and limit repeated expansion. A finite graph can have infinitely many walks. To reach every finite witness in an infinite, finitely branching tree, one option is to finish each depth before going deeper. This gives no general stopping test for absence.

Compare the cost of an exclusion with the work it is likely to avoid. It can be rational to skip a difficult bound and explore the branch.

#### CMP.4:4.5 - Preserve the meaning of bounds during computation

A mathematical bound must retain its direction in the arithmetic that computes it. For a maximizing search, an upper bound rounded downward without justification may exclude a better answer. So may rounding the incumbent up. Compare a safe upper bound for the branch with a guaranteed lower bound on the value attained. Check the direction through intermediate calculations as well as the final comparison. Enclose intermediate results with outward rounding, derive an error allowance or use exact arithmetic. Verify feasibility under the original constraints before relying on a score. Keep uncertain cases open. A score predicted by a model is an estimate unless a suitable bound property has been established.

Keep a branch open if excluding it could lose a required answer or leave a gap in the proof. Stronger arithmetic or an independent check may settle the question. Report a qualified result when the task allows one. Perform any required checks. If the choice is open, compare the cost of checking the exclusion with the cost of exploring the branch. What would the check add to the answer or its proof? See C.11.DUA §4.2.

For maximization take the largest lower endpoint among verified feasible candidates as a guaranteed lower bound. For the upper bound, take the maximum over both groups below.

- Include the upper endpoint of each evaluated contender still needed to account for possible winners.
- Include valid upper bounds covering **all** unfinished branches, including interrupted expansions and candidates awaiting a feasibility test.

Omit an empty group. A branch without a known finite upper bound can leave this side open. Without a feasible candidate this calculation supplies no lower bound backed by a witness. For exact scores and incumbent value `L`, the upper bound reduces to the largest of `L` and the pending bounds. Reverse the comparisons for minimization.

#### CMP.4:4.6 - Return the strongest result actually obtained

A verified feasible candidate maximizes the objective if its guaranteed lower endpoint meets or exceeds every **other** contender's upper endpoint and every unfinished upper bound. Its own exact score can still be unknown. For all winners, establish which contenders actually tie and account for every branch that could add a distinct winner. Even with an empty queue, overlapping intervals can leave the winner open. Refine the decisive comparisons, use other proved relations between the scores or return the unresolved alternatives.

On interruption, return the available witness, its grounds for admissibility, its value or interval and the remaining bounds as applicable. A verified satisfactory candidate may already settle the request. Failure to find one establishes infeasibility only if the search accounted for every possible feasible answer and ruled each one out. Ruling out every strict improvement establishes optimality for a feasible incumbent. It leaves possible ties open.

Check the conclusion against the requested output. Changing the request from one optimum to all optima can expose an exclusion that was sufficient only for naming one. Use such a contrast when the scope of the argument is open. A general exclusion applies throughout the domain its premises cover.

### CMP.4:5 - Archetypal Grounding

#### CMP.4:5.1 - Select a best subset and interpret an interrupted search

Choose a subset of three items within capacity 5. Their `(weight,value)` pairs are `A=(4,7)`, `B=(3,5)` and `C=(2,3)`. Values and weights are positive integers. A partial state fixes which items are included or excluded; the next undecided item supplies the two covering extensions.

An initial candidate `{A}` is admissible with value 7. To bound the root, allow fractions of items. Filling by value per weight takes A and one third of B, giving `7+5/3=26/3`. To derive a bound, price each unit of weight at the last item’s rate, B’s `5/3`. A can contribute more per unit, up to its full allowance. C contributes less. To check the bound, let a, b and c be the selected fractions. For `0≤a,b,c≤1` and `4a+3b+2c≤5`,

`7a+5b+3c=(5/3)*(4a+3b+2c)+a/3-c/3≤25/3+1/3=26/3`.

The displayed fill attains the bound. Every integral subset is included in this relaxed set, so it too has value at most `26/3`. Since integral subset values are integers, 8 is also a valid upper bound.

If the run is interrupted here, it has established `7≤optimum≤8`, together with candidate `{A}`. Even if the root has left the queue and only the include-A branch has been examined, keep 8 as an upper bound for the unprocessed exclude-A branch.

In the include-A branch, neither B nor C can also fit, so its best completion is A with value 7. In the exclude-A branch, B and C fit together and give 8. This meets the global upper bound, establishing that `{B,C}` is optimal. The algorithm obtained both a usable subset and a stopping reason.

**Ask for all winners after adding another item.** Here `D=(5,8)`. Subsets without D still have upper bound 8. Including D uses the full capacity and gives exactly 8. The fractional proof also survives a fresh calculation. With fraction `d` of D, the weight term inside the parentheses increases by `5d`, and the correction acquires `−d/3` since `8−5·(5/3)=−1/3`. So `26/3` still bounds the relaxation. In CMP.Reference §4, D weighs 4 and the relaxed value reaches `39/4`. For that variant, split on D again. Including it leaves only one unit of capacity, and excluding it restores the old problem. This rules out value 9.

Here, with `{B,C}` already retained, equality pruning could lose `{D}`. The two branches above establish the complete list because among A, B and C only B and C together attain 8. In a larger search, retain the unresolved equality branches or run a separate complete enumeration at the proved optimum value.

#### CMP.4:5.2 - Use a conflict, then revise its assumptions

Tasks A, B and C each need one of slots 0 and 1. Every pair must use different slots. Initially each slot has support in each pair separately. Choose `A=0`. This rules out 0 for C directly and also forces `B=1`, which rules out 1 for C. C has no slot.

Trace the two deletions back. The first used the A–C conflict. The second used the B–C conflict, the A–B conflict and B's two-slot domain. Together with C's two-slot domain these reasons exclude `A=0` wherever they hold, regardless of any other choices. Swapping the slots excludes `A=1`. Those are all of A's options, so no assignment exists.

If all three tasks can now also use slot 2, the earlier impossibility no longer applies. Choosing `A=0` no longer forces `B=1`, and the two deletions would no longer exhaust C's domain. The construction `A=0, B=1, C=2` is feasible. Reuse the earlier conflict only where its two-slot assumptions still hold.

#### CMP.4:5.3 - Keep the difference between failures

**Example of extending a program.** A display advances by one position round the cycle `0, 1, 2, 3, 4, 5, 0`. It starts at 2 and must finish at 1 or 4 in at most two steps. The empty program leaves 2. One advance leaves 3. Both fail if we stop. Suppose we keep only the shortest program for each verdict. We discard the program reaching 3 as soon as we generate it, so we miss the second advance to 4.

With no steps left, positions 2 and 3 give the same verdict. With even one step left, the same advance takes 2 to 3 and 3 to 4. Keep that distinction while extending the programs. [Library.Reference §7.3.5](https://fpf.tools/Library.Reference:7.3.5) varies the starting position and the observation available before the first move. Its second goal uses the display's two acceptable positions, 1 and 4.

**Example of losing a fact about the path.** A counter cycles from 0 through 5 and back to 0. Starting at 0 with at most six steps, we must finish at 0 having visited 3. Stopping at once and making one circuit leave the same number. Here the verdicts already differ **at the stop**. Only the circuit has visited 3, and it has no steps left. A search that kept only the shortest way to each number has dropped the solution. Record whether 3 has been visited as part of the state and repeat the search.

### CMP.4:6 - Bias-Annotation

An early good answer can make unvisited alternatives seem irrelevant. That is a valid stopping choice when the recipient needs only a satisfactory candidate; it does not itself justify an optimum claim. Conversely, insisting on exhaustion can waste resources after further improvement no longer matters.

Examine a bound’s direction and scope. The relevant distinction is what the bound establishes about possible completions, including the arithmetic and assumptions used to obtain it.

### CMP.4:7 - Conformance Checklist

- A partial state covers specified completions. Stopping and extension together cover the answers that must be retained. The search can recover each answer it promises.
- Each exclusion applies to every relevant completion represented by the omitted state.
- The use of equality, symmetry, dominance and duplicates matches the request for one answer, all answers or a count.
- Any score used as an attained value comes from a verified feasible candidate. Each bound has the required direction in the arithmetic used. If only the optimum value is requested, you can keep the established bound without retaining the candidate. If witnesses are requested, can you still return them, including any required ties?
- Learned consequences retain assumptions that limit their reuse.
- When merging partial programs, check what the same continuation could do after each, within the remaining allowance. Can a discarded program still lead to a required answer that would otherwise be lost?
- Interrupted expansions and unresolved feasibility or score comparisons are accounted for, even with an empty queue. A claim of exhaustion explains why the work runs out.
- Which checks are required? Would further pruning or verification be worth the work?

### CMP.4:8 - Common Anti-Patterns and How to Avoid Them

| Misstep exposed by the method | Consequence and repair |
| --- | --- |
| Exclude a branch because one completion failed | Another completion may work. Derive a conflict applying to the entire represented set or continue branching. |
| Use a predicted score as a bound | A better answer may be discarded. Keep the prediction as an ordering heuristic unless its bound property is established. |
| Prune ties while enumerating all optima | Distinct attaining answers disappear, as in the added-D case. Retain equality branches or use a separate complete enumeration. |
| Treat an interruption or an empty queue as proof of impossibility | Account for work still in progress and unresolved tests. Report any answer and bounds already justified. For impossibility, rule out every required completion. |
| Reuse a conflict after its domain changes | A newly feasible answer can be excluded. Reconsider the consequence with its original conditions. |

### CMP.4:9 - Consequences

The search can avoid large parts of a combinatorial space and still support a precise result. If a run stops early, report what the search established and what remains possible. Include any bounds that matter to the recipient.

Exclusions may be weak, expensive or scarce, and the remaining space may still grow exponentially. A changed formulation, relaxation, shared subproblem or weaker requested conclusion can then be the next useful move.

### CMP.4:10 - Architectural Rationale

Coverage and exclusion are complementary: a complete branching scheme loses its guarantee if an unsupported pruning rule is added, while sound pruning cannot recover alternatives that the branching never represented. Exploration order is kept separate because it can improve time to a witness without changing which branches are valid to omit.

MATH.20 supplies the mathematical bound. CMP.5 constructs a relaxed problem that can provide one; CMP.3 can share repeated remaining questions. This pattern combines such contributions into the algorithmic construction and interpretation of search. C.40 concerns broader exploration and further problem development; its interests and stepping stones need not be reducible to a fixed search objective.

### CMP.4:11 - SoTA-Echoing

[Erickson, *Algorithms*, chapter 2](https://jeffe.cs.illinois.edu/teaching/algorithms/book/02-backtracking.pdf) develops recursive exploration of choices. Adopt the separation between a partial choice, its extensions and the recursively obtained answer. [Boyd and Mattingley, pp. 2–3](https://web.stanford.edu/class/ee364b/lectures/bb_notes.pdf#page=2) combine bounds over a covering partition for minimization. In §§4.4–4.6 keep that coverage even during an unfinished split, reversing the direction for maximization. A bound on the best value can settle a comparison while leaving other winners undiscovered.

[Mackworth, §6](https://www.cs.ubc.ca/~mack/Publications/AI77.pdf) revises domains for binary constraints. In §4.2 a constraint involving more variables needs support from a tuple satisfying that constraint. For reuse, [SCIP's account of conflict analysis](https://scipopt.org/scip/doc-10.0.0/html/CONF.php) traces inferred restrictions back to their reasons. Keep enough of the explanation to check §4.3's assumptions. Recomputing a cheap inference can cost less than keeping and revisiting it.

[Shabana and Volkov, §6](https://arxiv.org/pdf/2002.01045#page=29) describe a search over sets of possible states with a transition only where every member admits it. Their synchronization goal asks to reach a singleton. In §4.3.1 different inputs can have different final tests, so keep the correspondence between inputs and states when a set would erase it.

[Alur, Radhakrishna and Udupa (2017)](https://arjunradhakrishna.github.io/publications/tacas2017.pdf#page=8) retain which input points a term covers when building a decision tree. [Frankel et al. (2026)](https://steuwer.info/files/publications/2026/FMCAD-2026.pdf#page=5) keep programs grouped by observations and refine the groups as new counterexamples arrive. For §4.3.1 distinguish three uses. Where a completed candidate succeeds helps select it. What each prefix leaves on each input determines how it can be extended. Recoverable alternatives matter if the comparison changes. The finite construction here uses the full stated input group. Passing on a sample alone gives no such guarantee.

[*The SCIP Optimization Suite 10.0*](https://arxiv.org/pdf/2511.18580#page=7), §3.1, describes an exact solving mode for mixed-integer linear programs. This mode combines rational arithmetic with directed rounding. For the maximization test in §4.5, check both bounds after accounting for intermediate rounding. The upper bound must cover every feasible value in the branch. The lower bound must be no greater than the score of a verified feasible candidate. When the choice of arithmetic is open, weigh the extra cost of exact solving (§3.1.9) against what it would establish about the comparison.

For §§4.2–4.6, compare justified exclusions with simpler exhaustive exploration and heuristic ordering alone. A bound is useful when the branches it safely avoids repay the work of obtaining and maintaining it, or when its conclusion settles the task before exhaustion. If finding a satisfactory candidate is enough, cheap ordering can win without proving a stronger bound. Retain ordinary conservative arithmetic when it supports the required comparison. Stronger arithmetic can be worth its cost when it settles feasibility, a comparison or an exclusion that matters to the result. Reopen this selection when the requested output, admitted assumptions, cost of bounds or evidence for their soundness changes. In particular, asking for every optimum changes the usefulness of equality bounds.

### CMP.4:12 - Relations

- **C.29.2:** states the wanted computational answer and its resource conditions.
- **CMP.2:** supplies recursive decomposition; **CMP.3** identifies repeated remaining subproblems and schedules their evaluation.
- **CMP.5 and MATH.20:** construct useful relaxed bounds and justify the corresponding inequalities.
- **MMP.10:** supplies the admissible problem when search serves a modeled subject question.
- **C.11.DUA:** guides the value of further exploration, stronger bounds or additional checking.
- **C.40:** supports the wider development of alternatives and problems, including situations in which the search space or objective itself is being changed.

### CMP.4:End

## CMP.5 - Bound an Optimum or Recover a Feasible Candidate through a Relaxed Problem

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.5:1 - Problem frame

**Use this when** an optimization problem is difficult to solve directly, but weakening some of its restrictions or costs gives a more accessible problem. Its solution may help construct a candidate for the original problem, or bound how much better the current candidate could become.

The situation occurs in combinatorial selection, scheduling, routing, program synthesis and continuous optimization. A relaxed solution can make an inaccessible search informative, but it may violate the original conditions. For example, fractional choices are useful for reasoning about an indivisible selection even though the fractions cannot be implemented as that selection.

The gain is a useful bound, a recovered admissible candidate, or both, together with a reason they apply to the original question. The reader needs feasible sets, an objective and inequalities. MATH.20 supplies further bound reasoning; a solver for the selected relaxed problem may be obtained as a separate contribution.

Use an available direct method when it already produces the needed result at acceptable cost. Approximation alone does not make a problem a relaxation: this method needs the correspondence and inequality that support its bound. A good heuristic can still be used without that bound, with its result stated accordingly.

### CMP.5:2 - Problem

How can solving an easier problem help obtain or assess an answer to the original one, without treating the easier problem's admissibility or optimum as the original result?

The designer must construct both directions of use: how original candidates are represented in the relaxed problem, and how the relaxed output yields a bound or a candidate that the original recipient can use.

### CMP.5:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Easy and informative relaxation | Removing many restrictions may simplify solution but leave a weak bound or hard recovery. |
| Relaxed value and admissible candidate | The easier optimum can be unobtainable under the original conditions. |
| Solver effort and useful improvement | Tightening a bound can cost more than exploring or using the current candidate. |
| Recovery and lost quality | Rounding or repair can restore feasibility while worsening the objective. |
| Mathematical and computed bounds | Approximate optimization and arithmetic can weaken or invalidate a claimed bound direction. |
| One criterion and several interests | A scalar optimization result answers its stated criterion; other objectives retain their own comparison. |

### CMP.5:4 - Solution

**State the original question → build the easier comparison and establish its relation to the original problem → derive the required bound, recover and verify a feasible candidate, or supply both when the answer requires them.**

#### CMP.5:4.1 - State what the original candidate must satisfy

Name the original feasible set `F`, objective `f`, and whether it is minimized or maximized. For a choice to be implemented, trace how a candidate would be used. If no plan is available yet, work back from what must be delivered to the operations and resources it would take (MMP.10 §4.1). Vary the load or available resources to find what limits those operations. Represent the limits that matter for this use in `F` and include any restrictions imposed by the applicable rules. An abstract numerical optimum can leave implementation, uncertainty or other subject conditions outside this particular problem; keep that boundary visible through C.29 and MMP.10.

What must you establish about the original problem? You may need a better candidate, a proof of infeasibility, a bound on possible improvement or an answer within a given tolerance. That requirement guides how much work to spend on the relaxation and recovery.

If several criteria matter, use the existing characterization and Pareto methods to preserve their trade-offs. The scalar constructions below address the chosen optimization question.

#### CMP.5:4.2 - Construct the relaxation and derive the bound direction

For minimization, give a relaxed feasible set `R`, objective `g`, and a way of representing each `x` in `F` by `i(x)` in `R`, such that `g(i(x))≤f(x)`. An empty R therefore proves F empty. Where minima exist, this yields `min_R g≤min_F f`. For maximization, use the reversed objective inequality so that the relaxed optimum is an upper bound on the original optimum.

Common constructions include:

| Construction | Why the comparison can hold | Main design risk |
| --- | --- | --- |
| Drop a constraint or allow fractions instead of integral choices | Every original feasible point remains available with the same objective. | The relaxed optimum may be far from any original feasible candidate. |
| Make transitions or costs more permissive | Every original path remains represented at no greater cost in a minimizing problem. | The relaxed route may use operations forbidden in the original problem. |
| Replace a coupling constraint by a multiplier term | The signed term gives a bound on the objective for original feasible points, while the relaxed computation may separate into smaller problems. | A wrong sign or an unsupported minimizing step reverses or loses the bound. |

For the last construction, consider minimization with constraint `h(x)≤0`. For `λ≥0`, `f(x)+λ*h(x)≤f(x)` on original feasible points. Minimizing this expression over a larger, simpler set therefore supplies a lower bound if that minimum is obtained or bounded from below. The returned point can violate `h(x)≤0`; its usefulness as a bound does not make it an admissible answer.

Choose a relaxation by both its solving cost and its receiving use. A tighter mathematical description can be computationally worse, or make recovery harder. Existing portfolio and improvement methods can compare several candidate relaxations.

#### CMP.5:4.3 - Obtain a result with the strength its next use requires

Select an obtaining procedure for the relaxed problem. It may return an optimum, a candidate with a bound, a dual bound, or a heuristic estimate. Retain that distinction when using the result.

For minimization, a feasible relaxed point with value `P` gives an upper bound on the relaxed minimum. It does **not** by itself give a lower bound on the original minimum. To support such a lower bound, obtain the relaxed optimum or another justified lower bound `L`, for example from a feasible dual construction. MATH.20 supplies the bound argument; the relevant solver or proof supplies its computed value.

With an original feasible candidate of value `C`, the useful comparison is `L≤original optimum≤C`. A relaxed candidate's value `P` may lie on either side of the original optimum. Keep it separately when it guides recovery.

Check the computational bound direction when rounding, stopping tolerances or incomplete solving can change an exclusion or conclusion. A conservative weaker bound can be preferable to an expensive stronger one. C.11.DUA selects extra computation or assurance according to its possible effect.

#### CMP.5:4.4 - Construct an admissible original candidate

Give an effective recovery operation when a candidate is needed. Rounding, selecting a subset, scheduling fractional allocations, repairing violated conditions or searching near the relaxed answer can serve this role. Test the original conditions after recovery and explain why the operation preserves or restores them.

Rounding upward can violate a capacity limit, while rounding downward can leave coverage incomplete. For a fractional choice, try its neighbouring allowed values. Recalculate the margins in the affected constraints. Where a constraint fails, substitute the trial value and see which changes in the other variables could cover the shortfall or relieve the excess. Test the changes together against all the original constraints. Failure of these repairs leaves other candidates open.

For a covering problem, suppose each requirement lists at most `k` eligible items and requires at least one. In the relaxation the fractions on that list sum to at least one. Select each item with fraction at least `1/k`. Every list contains such an item, since otherwise the sum would be below one. For nonnegative additive costs, each selected item costs at most `k` times its fractional cost. Summing once per item gives the same factor for the total. This secures coverage. Check any further restrictions on the joint selection separately.

Track objective change through recovery. If every recovered candidate has cost at most `α` times an attained minimizing relaxation value `R*`, then `C≤α*R*≤α*original optimum` for nonnegative costs and the stated approximation factor. If the relaxed solver returns only a feasible value `P`, the first inequality may still hold with `P`, but the comparison to the original optimum needs a separate bound on `P` or a direct comparison of `C` with a justified lower bound.

Recovery can fail or produce no better candidate. Retain an already admissible better candidate. A useful bound alone can still guide search or show that further improvement is too small to matter.

#### CMP.5:4.5 - Return to the original problem and choose the next move

Return the conclusion the bound supports about the original objective. A bound on a relaxed problem can decide a threshold for every original candidate. If the commission requires an admissible candidate, return one and establish its feasibility. If it also requires a performance guarantee, supply the corresponding bound. For minimization, an additive gap `C-L` bounds how much the candidate can still improve. A ratio uses additional conditions, such as a positive denominator; a zero or negative lower bound does not support a generic ratio claim.

Use the result to adopt the candidate, stop at an adequate gap, guide a branch of CMP.4, tighten the relaxation, revise recovery or choose a different algorithm. When the choice is open, weigh what a stronger relaxation could establish or save against the extra work.

When the question or allowed operations change, recheck the representation `i`, bound direction and recovery. A bound from a more restrictive former problem may cease to constrain the new one. A bound that remains valid may also become too weak to be useful.

### CMP.5:5 - Archetypal Grounding

#### CMP.5:5.1 - Recover indivisible choices from a fractional solution

In weighted vertex cover, a graph represents pairs that must be covered. Selecting a vertex covers its incident edges and incurs nonnegative cost `w(v)`. The original problem minimizes `sum w(v)*z(v)` with `z(v)` equal to 0 or 1 and `z(u)+z(v)≥1` on every edge.

Allow `0≤z(v)≤1` instead. Every integral cover remains feasible, so the fractional minimum is a lower bound. Obtain a fractional solution `x` and select every vertex with `x(v)≥1/2`. Each edge has an endpoint at least one half, so the selected vertices cover every edge. This derives feasibility of the rounding rule.

For each selected vertex, `w(v)≤2*w(v)*x(v)`. Summing over selected vertices, and using nonnegative weights for the remaining terms, gives `C≤2*sum w(v)*x(v)`. If `x` attains the fractional minimum, the recovered cover costs at most twice the original optimum. A merely feasible fractional point gives the displayed cost comparison but does not alone establish that approximation factor.

Consider a triangle with unit vertex costs. Setting every fractional value to one half gives value 1.5. Adding the three edge inequalities gives `2*sum x(v)≥3`, proving that 1.5 is the fractional minimum. Threshold rounding selects all three vertices with cost 3. Removing one vertex leaves a valid cover with cost 2, improving the initial candidate. Original costs are integers, so the lower bound 1.5 also implies an original cost of at least 2. The recovered cover is therefore optimal for this instance.

**Changed constraint:** add “select at most one vertex.” The fractional vector with all values one half violates this new constraint, and the recovered two-vertex cover is also inadmissible. If the cardinality constraint is deliberately dropped in the relaxation, 1.5 can remain a lower bound for feasible original solutions, but it provides no feasible cover. On a triangle one selected vertex always leaves the opposite edge uncovered, so the new original problem is infeasible. The previous recovery rule cannot be reused as a solution.

#### CMP.5:5.2 - Use a relaxed answer as a search bound

A robot moves on the finite grid with coordinates `0≤x≤2`, `0≤y≤1`. It can move one horizontal or vertical step at unit cost. The task is to go from `(0,0)` to `(2,0)`; cell `(1,0)` is blocked.

Ignore blocked cells in the relaxed problem. The distance is `abs(dx)+abs(dy)`, here 2. Every permitted original route is also a relaxed route with the same cost, so 2 is a lower bound. The straight relaxed route is unusable. An admissible detour through `(0,1),(1,1),(2,1)` costs 4, giving an initial comparison `2≤optimum≤4`.

CMP.4 can use the relaxed remaining distance at each partial route, together with the distance already traveled. Alternatively, the blocked direct row implies that a valid route must include an upward and a downward move in addition to two horizontal moves, proving a lower bound of 4. That stronger argument closes this small case. The admissible detour supplies a route. The relaxed distance supplies a bound.

**Changed operations:** allow diagonal moves at unit cost. The earlier Manhattan distance can overestimate: reaching `(1,1)` from `(0,0)` can cost 1 rather than 2. Relax the new movement problem instead. Each step now changes either coordinate by at most one. With both diagonal and axial moves available on the unobstructed grid, advance along both axes together until one coordinate is right, then finish on the other. Thus `max(abs(dx),abs(dy))` is the relaxed distance and a lower bound for the original route.

### CMP.5:6 - Bias-Annotation

An elegant relaxed formulation can redirect effort toward solving the surrogate problem ever better while original feasibility remains unresolved. Keep the recipient's candidate or decision in view when choosing solver effort and recovery.

The word “bound” can also conceal a direction error. A convenient relaxed candidate is informative, but its objective value carries only the inequalities established for it. Calling a result approximate does not remove the need to state which conclusion the approximation supports.

### CMP.5:7 - Conformance Checklist

- The original feasible set, objective and question to be answered are clear.
- Every original candidate has the required representation in the relaxed problem, with the inequality in the needed direction.
- The relaxed solver's returned candidate, optimum, bound or estimate is used at its actual strength.
- Recovery is effective and its feasibility is established under the original conditions when an original candidate is promised.
- Loss through relaxation, incomplete solution and recovery is kept distinguishable where it affects the conclusion.
- Any additive or multiplicative comparison has its required sign and denominator conditions.
- A changed constraint or operation is followed through the relaxation and recovery before their result is reused.

### CMP.5:8 - Common Anti-Patterns and How to Avoid Them

| Misstep exposed by the method | Consequence and repair |
| --- | --- |
| Use a feasible relaxed objective as a minimizing lower bound | It can exceed the original optimum. Obtain an optimum, a dual lower bound or another justified bound. |
| Return the relaxed point as the original answer | Fractions or forbidden transitions can make it unusable. Construct and check recovery under the original conditions. |
| Round without examining the constraint | Coverage or capacity can fail. Try each rounding direction. Where would it leave a shortfall or exceed a limit? Look for a compensating change and check the combination (§4.4). |
| Reuse the old relaxation after adding allowed operations | Can every newly feasible choice still be represented at no greater cost for minimization, or at no lower value for maximization (§4.2)? Keep the bound if its grounds still hold. Otherwise rederive it before pruning (§5.2). |
| Tighten a bound after it has answered the only question at issue | What would further work establish for the required finding, its justification or a decision? Complete any required checks. Refine further only if the gain warrants the cost. |

### CMP.5:9 - Consequences

A difficult problem can yield useful information and better candidates before it can be solved directly. Bounds can support early stopping, guide search and distinguish an unattained relaxed ideal from an original feasible result.

Weak relaxation or costly recovery can limit the gain. The method exposes these limitations as choices that can be changed: which conditions are relaxed, what result the easier solver supplies, and how the original candidate is reconstructed.

### CMP.5:10 - Architectural Rationale

The method joins two constructions that are often separated: making an easier problem informative and making its result usable in the original problem. Keeping recovery beside the bound prevents an easier optimum from replacing the task that motivated it.

MMP.10 supplies the formulated feasible problem when it arises from modeling; MATH.20 supplies mathematical inequalities. CMP.5 contributes the algorithmic construction of a relaxed obtaining problem and its recovery operation. CMP.4 can consume the bound without requiring a recovered candidate from every branch. Approximate subject models and general surrogate selection retain their own correspondence and portfolio methods.

### CMP.5:11 - SoTA-Echoing

[Williamson and Shmoys, *The Design of Approximation Algorithms*](https://designofapproxalgs.com/book.pdf), especially the introductory rounding constructions and later linear-programming methods, develops the link between relaxation, recovery and approximation bounds. Adopt the obligation to construct both feasibility and objective comparison. The triangle is a small worked instance of the familiar cover construction; its simple instance-specific optimality does not generalize to every graph.

The primary [SCIP 10.0 report](https://optimization-online.org/wp-content/uploads/2025/11/scipopt-100.pdf) adds a current computational consideration: relaxed bounds used in optimization can require rational or directed-rounding support to retain their direction. Adopt that consideration where the conclusion depends on it. A cheap conservative bound or direct candidate can be preferable to the additional solving and certification work.

The connection with relaxed path costs shows another use of the same construction. Here recovery is a separate route search, while the relaxed result supplies an optimistic cost.

For :4.2–4.5, compare relaxation and recovery with a direct algorithm, a cheaper feasible-candidate heuristic, and an already available valid bound. Prefer the lighter construction when it supplies the required candidate, bound or comparison. A tighter bound may itself settle the question. For further refinement, compare what it could save in the search or add to the recovered result with the work it takes. Check the recovered choice separately. In §5.1 a change can leave the relaxed bound valid and the recovered cover infeasible. Reconsider the selection when a new feasible-set relation, recovery guarantee, competing construction or resource limit changes that trade-off.

### CMP.5:12 - Relations

- **MATH.20:** supplies the bound and inequality reasoning; **MMP.10** supplies the feasible problem in a modeled receiving use.
- **CMP.1:** transfers answers through effective problem reductions. The present relaxation can instead preserve a one-sided bound and require separate candidate recovery.
- **CMP.4:** uses relaxed bounds to exclude or prioritize search branches and to describe remaining improvement.
- **C.29 and C.29.2:** preserve the relation between the original subject question and the computational result being returned.
- **C.11.DUA and the general characterization, Pareto and improvement methods:** guide comparison of solver effort, candidate quality and further work.

### CMP.5:End

## CMP.6 - Derive an Iterative Computational Update from Local Information

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.6:1 - Problem frame

**Use this when** a desired result is hard to construct directly, but local information suggests a change you can compute. It might come from a possible replacement, a derivative, a violated condition or feedback about a proposed change. You need to turn that information into an update rule and determine what repeated updates can establish.

This is an algorithmic design problem. It occurs in discrete local search, iterative equation solving, optimization and learning procedures. The input need not be numerical: swapping two choices or changing one symbol can be the available operation. The difficulty is connecting an accessible local signal to a useful change of the whole candidate.

The gain is an executable update, an appropriate step or acceptance rule, and a stopping or progress account suited to the requested result. The reader needs to follow the candidate's admissible changes and comparisons. Differentiation is a prerequisite only for the derivative-based branch; MATH.10 supplies the corresponding mathematical variation.

Use a direct construction when it already gives the required result affordably. An existing iterative method can also be used directly when its hypotheses fit. This pattern is needed when the update or its justification must be constructed or changed.

### CMP.6:2 - Problem

How can local information generate an admissible sequence of computational changes with a justified improvement or termination claim, without confusing local progress, convergence and the original objective?

A direction that improves an infinitesimal model may fail at a finite step. A locally unchangeable candidate may still be globally poor. An indefinitely improving sequence may never return the finite answer its recipient needs.

### CMP.6:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Cheap information and useful direction | A local signal is accessible but can omit interactions determining the effect of a change. |
| Large progress and model validity | A large step may save iterations or leave the region where its prediction applies. |
| Feasibility and improvement | An improving unconstrained move can violate the original conditions. |
| Local and global conclusions | A local stopping test needs additional structure to establish a global optimum. |
| Iteration count and work per iteration | A stronger update may require more information or computation. |
| Computed and receiving criteria | Decreasing a surrogate or training loss can leave the intended use unchanged or worse. |

### CMP.6:4 - Solution

**Choose the comparison → construct the available changes → derive a useful update → control its extent → establish progress → return the result at its supported scope.**

#### CMP.6:4.1 - State the candidate, criterion and wanted conclusion

Describe the current candidate `x`, its admissible set and the result wanted. A criterion `J(x)` can measure an objective, a residual or a potential used to establish progress. State which it is. A potential that decreases helps analyze the algorithm; its relation to the recipient's requested answer still needs to be established.

Separate possible conclusions: one improved candidate, no improving change in a specified neighborhood, a point meeting a residual tolerance, a global optimum, or a sequence converging under stated conditions. Select the conclusion the work needs now.

When the iteration serves a model or learner, retain its target through C.29.2 and the relevant modeling or learning method. Optimization error, error in the subject model and performance on later cases are different questions.

#### CMP.6:4.2 - Construct local changes and their obtainable consequences

Which part of the comparison could a change affect? Trace that part to an adjustable decision. Hold the other decisions fixed and vary this one within the permitted operations. If a constraint blocks the move, work out what else could change to keep it satisfied. Try the linked changes as one move. Check the other constraints too. Specify what may change at one step. Examples include flipping one binary choice, exchanging two assignments, updating a coordinate, adding a vector direction or replacing a violated part of a construction. MATH.10 supplies the comparison under admissible variation; the present task is to obtain a useful change by a finite computation.

Determine what information is available about a proposed change:

- a directly computed difference in `J`;
- a local approximation, such as a derivative or a small model of the objective;
- a response or estimate obtained from samples or feedback.

Choose a procedure that uses this information. A discrete local search can examine neighbor changes and select one with positive gain. A smooth minimization can use a negative gradient. A coordinate method can solve a smaller update problem while holding other coordinates fixed. A residual correction needs a relation showing how that correction changes the residual or another progress measure.

If obtaining the direction calls another hard problem, include its algorithm and cost or accept an approximate direction with an appropriate result condition. Writing an argmin expression identifies the desired update; it does not automatically supply an algorithm for obtaining it.

#### CMP.6:4.3 - Make the finite update admissible and useful

For discrete replacements, compute the whole finite difference when it is affordable. Apply only changes that retain the required constraints, or pair the change with a specified repair whose effect is included in the comparison.

For a direction `d`, construct `x'=x+η*d` with step size `η`. The local information must support that finite change. A known upper model can determine a suitable step; otherwise a trial-and-reduction rule can search for a step whose observed effect supports acceptance. Include every trial evaluation in the cost.

For example, suppose a differentiable minimizing objective satisfies

`J(x+s)≤J(x)+grad J(x)·s+(L/2)*||s||²`

on the relevant region, with known `L>0` and Euclidean norm. To make this upper bound as small as possible, complete the square in `s`. The term depending on `s` becomes `L/2` times the squared distance from `s` to `-grad J(x)/L`. If `s=-grad J(x)/L` is feasible and covered by the bound, it gives

`J(x+s)≤J(x)-||grad J(x)||²/(2L)`.

This derives a finite descent step from a bound on the local model's error. There is also a way to proceed without that bound. Suppose the directional derivative is negative and all sufficiently small positive steps are feasible. Try a positive step, multiplying it by a fixed factor strictly between zero and one until the step is feasible and yields a decrease. With exact tests this terminates. The difference quotient tends to a negative number, so every sufficiently small positive step decreases the objective. At finite precision require a decrease large enough to distinguish from evaluation error. A trial limit or unresolved comparison can leave the direction useful even when no step has been accepted.

For constrained problems, use an admissible parameterization, projection or other constraint-preserving update. Reestablish the progress account for that update. Simply clipping a coordinate can change the original unconstrained argument.

With noisy feedback, first choose what the next action must establish. A comparison of two fixed candidates can support accepting a particular change. A noisy direction can support progress in expectation over a sequence. These require different constructions. Follow the required sampling plan. For an optional repeat or a larger sample, ask what the additional information could establish about the comparison, the step or its warranted use. A noisy sign alone cannot establish deterministic monotone descent.

##### CMP.6:4.3.1 - Decide a proposed change from uncertain comparisons

For minimization, fix the current candidate x and one admissible proposal y while collecting evidence about `Delta=J(y)-J(x)`. Construct observations whose mean is that difference. For example, if `J(x)=E[l(x,Z)]` and both candidates can be evaluated on a fresh case Z, use `Y=l(y,Z)-l(x,Z)`. This paired difference retains the same target; its variance can differ from that of two independently estimated means. An observation of only the chosen action's consequence does not supply the unchosen value: obtain a compatible observation or estimation procedure before using this construction. MMP.7 supplies a missing account of the observation law.

Use CMP.9 to obtain an interval `[a_n,b_n]` for Delta with the error guarantee needed by the decision. For a fixed sample count, use its fixed-count construction. For repeated inspection, use its simultaneous intervals or another bound valid at the chosen stopping time. Known bounds on Y, independence and a stable target are conditions of that particular construction, not conclusions obtained from the sample itself.

Choose a useful decrease threshold tau >= 0 before inspecting the comparison. Accept y when `b_n < -tau`; on the interval's coverage event, this establishes `J(y)<J(x)-tau`. If `a_n >= -tau`, this comparison rules out a decrease greater than tau. Otherwise it is unresolved: obtain further information when worthwhile, try another proposal, or retain x with that unresolved comparison. A time limit supplies a finite return without pretending that an inconclusive test rejected the proposal.

Repeated adaptation needs error control across comparisons as well as within each comparison. Number proposed comparisons j=1,2,..., assign failure budgets `delta_j=delta/(j*(j+1))`, and let CMP.9 construct a simultaneous interval using delta_j for each. Choose that comparison's candidates from the earlier history, then collect fresh observations satisfying its stated law conditional on that history. The conditional failure bound is at most delta_j; summing these bounds gives probability at least `1-delta` that all comparisons used in the adaptive sequence are covered. Reusing observations to select the proposal and then treating them as fresh comparison evidence needs a different valid argument.

On this joint event, every accepted move decreases the same J. A finite candidate set cannot revisit a candidate through such moves. This does not guarantee that each noisy comparison resolves in finite time, especially at equality. A tau-local conclusion additionally needs every neighbor's comparison to rule out a decrease greater than tau at the returned candidate, or a bound covering the remaining neighbors. Without that coverage, return the current candidate, any improvement you established and the alternatives still open. A changed objective, admissible set or feedback law reopens the affected comparisons.

##### CMP.6:4.3.2 - Construct progress from a noisy direction

When checking each move costs too much, a stochastic update can trade that per-move claim for an expected result. Derive the trade-off from the information supplied. Consider an unconstrained differentiable J with the upper model above and a lower bound `J_low`. Let H_t denote all information available before drawing feedback at iteration t, including x_t. Suppose an obtainable gradient estimate g_t satisfies

`E[g_t | H_t]=grad J(x_t)` and `E[||g_t-grad J(x_t)||^2 | H_t] <= v`.

The first condition concerns the current candidate and its history; an estimate unbiased only before adaptive selection is insufficient. Derive the conditions from the feedback mechanism or use a justified supplier. For example, uniform independent sampling of component gradients from a fixed finite average has the required mean. For an expected loss, interchanging differentiation and expectation needs its own conditions. An empirical variance is not automatically a valid bound v.

Choose a fixed step `0<eta<=1/L` and compute `x_(t+1)=x_t-eta*g_t`. Substituting this step into the upper model and taking conditional expectations gives

`E[J(x_(t+1)) | H_t] <= J(x_t) - eta*||grad J(x_t)||^2 + (L*eta^2/2)*E[||g_t||^2 | H_t]`

`<= J(x_t) - (eta/2)*||grad J(x_t)||^2 + (L*eta^2/2)*v`.

Here `E[||g_t||^2 | H_t] <= ||grad J(x_t)||^2+v`; the zero conditional mean of the error removes its cross term. The term involving v allows for noise in the descent estimate. A realized update can increase J, and the displayed bound need not certify expected decrease close to a stationary point.

Average the inequality over the possible histories at step `t`. Averaging the conditional mean on the left gives `E[J(x_(t+1))]`. Sum over `t=0,...,T-1`. Each intermediate expected objective cancels against its occurrence on the other side. Bound the final one below by `J_low`, then divide by `eta*T/2`. With a known `D >= J(x_0)-J_low`, the result is

`(1/T)*sum_(t=0)^(T-1) E[||grad J(x_t)||^2] <= 2*D/(eta*T) + L*eta*v`.

This is a finite stationarity result, not a global-optimum or distance-error guarantee. For a positive epsilon, to request an expected squared gradient norm at most epsilon^2, choose `eta<=1/L` and, when v>0, `eta<=epsilon^2/(2*L*v)`; choose an integer `T>=max(1,4*D/(eta*epsilon^2))`. Return x_R for an index R chosen uniformly from 0,...,T-1 independently of the update randomness. Its expected squared gradient norm equals the average bounded above. CMP.9's reservoir construction can retain one such iterate without storing the whole trajectory. Selecting the last iterate or the smallest noisy observation does not inherit this particular bound.

If b conditionally independent estimates at the same current candidate each have the stated conditional mean and error second moment at most sigma^2, their average has `v<=sigma^2/b`. Compare a smaller step and more iterations with a larger batch and its extra work; count all Tb gradient observations, not only updates. A batch chosen adaptively using its own observed errors needs an argument preserving the assumed mean and second-moment bound. Known L, D and v give the displayed budget; if they are unavailable, this formula does not invent them. Use a qualified estimate for an exploratory run, a supported bound, or the comparison route above according to the receiving claim.

A constraint-preserving parameterization can make this construction applicable to its unconstrained parameters, with J and L expressed there. Arbitrary clipping or projection does not preserve the displayed derivation; use the corresponding constrained progress result. If feedback has a conditional bias, retain its extra inner-product term and rederive the second-moment bound or repair the estimator. More samples of the same biased signal do not restore the omitted zero-mean condition.

#### CMP.6:4.4 - Establish what repeated updates imply

Select a progress argument appropriate to the state space and update:

| Available structure | What can be established | What remains to be supplied |
| --- | --- | --- |
| A finite candidate set and strict improvement at every accepted change | Accepted changes cannot revisit a candidate, so only finitely many can occur. | A terminating way to find or rule out the next improving change, and a useful bound on the search cost. |
| A decreasing nonnegative integer potential | At most its initial value many decreases of at least one. | The potential's encoded magnitude can be large, and one iteration may be expensive. |
| A contraction or another quantitative convergence relation | A finite error bound after a chosen number of updates. | An initial error bound where the estimate depends on it, a way to compute the required update and connect that error to the requested result. |
| A descent estimate with a bounded-below objective | Bounds on accumulated improvement and, under appropriate assumptions, stationarity measures. | Convergence to one point or global optimality requires its own additional conditions. |
| A conditionally unbiased gradient estimate with bounded conditional mean squared error, the smooth upper model and an objective bounded below | The finite expected stationarity bound in :4.3.2 for the specified output. | Justify the feedback law. To set the budget, bound the initial gap above a lower bound on the objective and supply the upper model’s coefficient and the noise bound. Check the update, step size, sampling cost and output selection. |

Use MATH.20 for the bound and MATH.21 for the convergence construction when needed. If each step improves but there is no useful stopping guarantee, return that limited procedure or change the method. Equal-value moves need their own cycle handling; strict-improvement reasoning does not cover them.

#### CMP.6:4.5 - Choose a stopping test that supports the receiving answer

Derive the test from the wanted conclusion. Checking every neighbour and ruling out improvement at each establishes local optimality for that neighbourhood. For a bound on the whole objective, try writing the inequalities that hold at a local stop. Can you combine them to bound every feasible alternative? Account for how often each contribution appears and which signs the comparison needs (§5.1). A residual threshold settles whether the residual is small enough. To infer how close the candidate is to a solution, establish a bound on distance in terms of the residual over the region in which the candidate lies. Small successive changes can result from a tiny step even while the candidate remains poor.

For a constrained optimum, the full gradient need not vanish. Use the absence of a feasible improving variation, a suitable projected update or the relevant constrained condition. Report that condition at the scope it establishes.

For noisy comparisons, distinguish a resolved interval test from an exhausted sampling budget. For stochastic directions, the fixed budget in :4.3.2 supports its expected result for the selected output, not an observed certificate for a particular last iterate. If a separate assessment is required, perform it under the specified conditions. Otherwise weigh its possible contribution against its cost. Distinguish the evidence for the assessment from the samples used to choose the update.

When time runs out, return the best admissible candidate you can identify so far or your current approximation. Give any supported bound and the limits of the comparison. A tolerance or resource limit belongs to the use that needs the result.

#### CMP.6:4.6 - Revisit the source of a failed improvement

When a step fails, compare the proposed step with the one actually tried, including any change made to restore feasibility. Compare the predicted change with what you can establish from the available feedback. Check what the feedback measured and which objective the user needs. Vary the step size along the same direction if possible. Revise the first unsupported link or keep competing explanations open. If local moves repeatedly stop at unsatisfactory candidates, enlarge or change the neighborhood, restart from another candidate, use CMP.4 to explore alternatives or obtain a bound through CMP.5.

Compare alternatives by the quality and cost relevant to the receiving use, using the existing characterization and improvement methods. Faster iteration is valuable only in relation to the result it obtains.

### CMP.6:5 - Archetypal Grounding

#### CMP.6:5.1 - Construct a discrete local-improvement algorithm

Divide the vertices of a finite undirected graph without loops into two groups, allowing an empty group, to maximize the total nonnegative weight of edges crossing between groups. Start with any partition. At a vertex v, let `I(v)` be the weight of its edges to vertices in the same group and `C(v)` the weight to vertices in the other group. Flipping v changes the cut value by `I(v)-C(v)`.

Compute these differences and flip a vertex whenever its difference is positive. Each flip is an admissible partition change and strictly increases the criterion. Because there are finitely many partitions, the algorithm eventually reaches one with `I(v)≤C(v)` at every vertex.

At this stopping state, `C(v)` is at least half the incident weight at v. Summing over vertices counts every cut edge twice, so the cut value is at least half the total graph weight. The total graph weight bounds any cut, giving a factor-two bound relative to the maximum cut. This is a property derived from the chosen neighborhood and nonnegative weights, rather than an assertion that every local optimum is globally optimal.

For a four-cycle with unit weights, start with all vertices in one group. Flipping vertex 1 produces a cut of value 2. Flipping the opposite vertex 3 produces value 4, which is optimal because all four edges cross. Only incident edges need updating after each flip. Finite termination alone does not make the general algorithm polynomial in the encoded input size; the number and cost of flips require a further account.

**Changed condition:** allow negative edge weights. Take four vertices with weights -3 on edges 1-2 and 3-4, and weight 1 on the four edges between those pairs. With all vertices in one group, each single flip changes the cut by -1, so the algorithm stops at value 0. Moving the pair {1,2} together to the other group produces value 4. Finite termination survives, but the former factor-two guarantee fails. A two-vertex neighborhood opens an improving move; its cost and eventual quality need their own comparison.

#### CMP.6:5.2 - Derive a step and change its constrained stopping condition

Minimize `J(x)=(x-3)²` over real x. Its derivative is `2(x-3)`. The update `x'=x-2η(x-3)` multiplies the error `x-3` by `1-2η`. Thus `0<η<1` contracts its magnitude; with `η=1`, the error oscillates without decreasing.

Choose `η=1/4`. From `x=0`, the iterates are `1.5, 2.25, 2.625, ...`; the objective values are `9/4, 9/16, 9/64, ...`. After k steps from the initial point, the distance to 3 is `3/2^k`. For a positive tolerance epsilon, double the denominator until the bound meets it. No finite iterate here reaches zero error.

**Changed constraint:** require `0≤x≤1`. Projection of the same proposed first step onto this interval gives `x=1`. Further projected steps remain at 1. The derivative there is -4, so a full-gradient-zero stopping test would never recognize the constrained optimum. Every feasible point in the interval has `J(x)≥4=J(1)`, establishing the result. The changed feasible set requires a changed stopping argument, even though a related update can still be used.

#### CMP.6:5.3 - Change from exact information to noisy feedback

Keep `J(x)=(x-3)^2`, but replace the exact derivative by `g(x)=2*(x-3)+zeta`, where each fresh zeta independently equals -2 or 2 with equal probability. Its conditional mean is the derivative and its error variance is 4. With `eta=1/4`, the error `e=x-3` becomes `e'=e/2-zeta/4`, so

`E[e'^2 | e] = e^2/4+1/4`.

At e=0, either outcome increases J from zero to 1/4. A claim that every accepted stochastic step improves J would therefore be false. Repetition obeys `E[e_T^2]=4^(-T)*e_0^2+(1/3)*(1-4^(-T))`: the noise contribution remains near 1/3. More iterations with the same step cannot give an arbitrarily small mean squared error.

Average b fresh gradient estimates at the current x before each update. The noise term becomes `1/(4*b)`, giving

`E[e_T^2]=4^(-T)*e_0^2+(1/(3*b))*(1-4^(-T))`.

For x_0=0, the receiving requirement `E[e_T^2]<=0.1` is met by b=4 and T=5: the bound is `9/1024+(1/12)*(1023/1024)`, about 0.092041. This uses 20 gradient observations. Unlike the general stationarity result, this quadratic recurrence directly supports the last iterate's squared-error claim; its special structure supplies that stronger result. A larger batch, a smaller step or another justified construction can compete on total work.

**Change the feedback condition.** Suppose the signal becomes `g(x)=2*(x-3)+1+zeta`. Its mean is the derivative plus 1. The same update now centers on x=2.5, not x=3. Even unlimited averaging removes only zeta's variation, leaving squared error 1/4 at that center. If the offset 1 is known from a valid calibration, subtract it before updating and recover the earlier argument. If it is unknown, obtain its relation to the target or return the unresolved bias; choosing a smaller sampling error does not repair the target.

The comparison route supports a different receiving choice. Suppose a current candidate and one proposal can be compared through fresh bounded loss differences in [-1,1]. A valid simultaneous interval [-0.18,-0.04] permits the proposal for tau=0.02; [-0.05,0.03] leaves that comparison unresolved; [-0.01,0.08] rules out a decrease greater than 0.02. If further proposals are selected from these results, apply the per-comparison budgets in :4.3.1. A fixed-count interval repeatedly inspected until it favors a proposal does not supply the same claim.

### CMP.6:6 - Bias-Annotation

A familiar update formula can displace the question of which local information is available. A gradient-based method, for example, needs a computable gradient or a justified estimate; a symbolic derivative on paper can still leave costly evaluation.

Visible improvement can also be mistaken for sufficient progress. Retain the relation between the improved criterion and the requested result, including the distinction between a finite-state termination argument and an affordable run.

### CMP.6:7 - Conformance Checklist

- The candidate, admissible changes, comparison criterion and requested conclusion are stated.
- The local information and the operation obtaining an update are available under the stated inputs.
- The finite step or replacement has the required feasibility and improvement account.
- Repetition has the claimed termination, convergence or limited progress conditions.
- The stopping test supports the wanted answer rather than merely detecting small changes.
- The cost comparison includes direction construction, trials, state updates and consequential arithmetic or information costs.
- A changed condition is followed through the update and its result claim before reuse.

### CMP.6:8 - Common Anti-Patterns and How to Avoid Them

| Misstep exposed by the method | Consequence and repair |
| --- | --- |
| Turn an improving direction into an arbitrary finite step | The iterates can oscillate or diverge. For minimization, choose a feasible step whose upper bound beats the current value, or keep reducing a trial step until you establish feasibility and a decrease. Check when this search will finish and what precision it needs (§4.3). |
| Stop solely because successive values barely change | A tiny step can hide a large unresolved error. Connect the stopping quantity to the result by a bound. |
| Demand zero full gradient at a constrained optimum | At a boundary, directions of decrease may all be infeasible. Check the feasible variations or the appropriate projected condition (§5.2). |
| Infer global optimality from a local stop | The neighborhood may miss a better distant candidate. Derive a global comparison or retain the local conclusion. |
| Treat finite termination as a useful runtime bound | The finite state space or potential may be enormous. Account for encoded magnitude and work per step. |

### CMP.6:9 - Consequences

The designer obtains a rule that makes a next computational change from available information and can explain what repeated use achieves. The method connects discrete improvement, continuous optimization and feedback-driven updates through their progress arguments without identifying their different guarantees.

It can also reveal that the available local information is insufficient. A new neighborhood, stronger model, additional observation or different algorithm may be required. Locating the failure can show which part of the formulation needs revision.

### CMP.6:10 - Architectural Rationale

Update construction, finite-step control and stopping belong together because each changes what the algorithm can return. MATH.10 derives conditions from variations and MATH.21 constructs objects through convergence. CMP.6 supplies the effective rule, its repeated execution and the finite answer required from it.

CMP.5 can furnish a bound or an easier update subproblem; CMP.4 explores alternative candidates. CMP.7 can use the update to construct a learner, while keeping optimization progress distinct from performance on further cases.

### CMP.6:11 - SoTA-Echoing

[Williamson and Shmoys, *The Design of Approximation Algorithms*](https://designofapproxalgs.com/book.pdf), chapter 2 and later local-search constructions, derives global comparisons from specified local neighborhoods. Adopt that style of argument rather than equating local improvement with global success. The cut example makes the neighborhood and nonnegative-weight assumption explicit; a more powerful neighborhood can require more work per update.

[Bottou, Curtis and Nocedal, *Optimization Methods for Large-Scale Machine Learning*](https://leon.bottou.org/publications/pdf/tr-optml-2016.pdf) develops obtaining procedures, step control and the distinction among optimization and statistical errors. Adopt the error-bound-to-update construction and the accounting for inexact information. Its smooth and stochastic analyses have stated assumptions; they do not govern every discrete or learned update.

For the smooth branch, compare a preset step with the upper-model or trial-controlled construction in :4.3 using the same available objective and derivative operations. A known useful L makes the derived step inexpensive; without that information, trial control spends extra evaluations to avoid an unsupported finite step. The quadratic case exhibits a concrete failure of a preset value. Retain a fixed step when its bound already supports the required result; choose trial control when its information gain warrants those evaluations.

For noisy feedback, :4.3.1 composes CMP.9's intervals with a finite-change decision and an error budget across adaptive proposals. It is the appropriate alternative when the receiving work needs a warranted decision about each accepted change. Its sampling can be expensive or leave equality unresolved. In :4.3.2, **adapt** the conditional expected-decrease argument and finite stationarity bound of [Bottou, Curtis and Nocedal, sections 4.1 and 4.3](https://arxiv.org/pdf/1606.04838) to obtain an executable noisy-direction procedure and its budget. This established mathematical line trades per-step improvement for an expected finite-output result. Exact information remains the simpler choice when it is affordable. Larger batches, better estimators or variance-reduction methods deserve comparison when they improve the same requested result per total work. A changed conditional mean, variance bound, feasible region or output selection reopens the affected argument.

For a finite discrete neighborhood, direct gain calculation may be simpler than fitting a continuous model. At a local stop, write the inequalities for the permitted changes. Can you combine them into a bound on every competitor? Check the signs and how often each term is counted (§4.5). For the cut in §5.1 this is why the vertex tests together can bound the final cut. Revisit the chosen direction, acceptance or stopping rule when feedback, admissible moves or a required progress bound changes, or when another construction obtains the same required result at lower total cost.

### CMP.6:12 - Relations

- **C.29.2:** states the obtaining task, operations and resource conditions.
- **MATH.10:** constructs admissible variations; **MATH.20** supplies bounds; **MATH.21** supplies convergence and finite-approximation reasoning.
- **CMP.4 and CMP.5:** can provide alternative exploration, a relaxed update problem or a useful comparison bound.
- **CMP.7:** uses updates in a learning algorithm while retaining a separate account of further-case performance.
- **CMP.9:** constructs estimates and intervals for noisy comparisons, and a uniform retained iterate when the expected-output argument needs one; **MMP.7** supplies a missing observation law.
- **C.11.DUA and the general improvement methods:** select the value of additional computation, information or a more costly update.

### CMP.6:End

## CMP.7 - Construct a Learner from Examples and Feedback

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.7:1 - Problem frame

**Use this when** the receiver needs a procedure that can turn specified kinds of examples or feedback into a rule for further cases. Design it from the intended use, the permitted evidence and how the learner will obtain that evidence. To fit a rule now, use the actual available examples or feedback. An existing procedure may need revision for a different target, kind of feedback or resource limit.

The situation occurs when learning a classifier, estimating a response, constructing a surrogate, discovering a program or updating a policy. The output may be a symbolic rule, a function represented by weights, a distribution or a retained set of candidate rules. Its required form follows from the intended use.

A receiver commissioning a learning procedure needs its inputs, selection or update operations, and grounds for what they produce under the stated conditions. When a trained rule is due, deliver a rule that fits the agreed inputs, restrictions and use. Use a suitable existing fit where the terms allow it. Carry out the specified training when a new run is commissioned or the required fit is still missing. The necessary mathematics depends on the selected rule family and how candidate rules will be compared. Probabilistic guarantees require the corresponding additional probability model.

Use an existing rule directly when it already serves the purpose. Use an established learner when its inputs, target, restrictions and costs fit. This pattern is needed when those choices or their connection to further use must be constructed or revised. Explaining a learned rule and teaching a person to apply it are distinct tasks, supplied by the explanation and development methods when required.

### CMP.7:2 - Problem

How can a computation turn examples and feedback into a useful rule for further cases, with a clear distinction between fitting the observed examples, obtaining the rule affordably and justifying its further use?

Many rules can agree on the available examples and disagree elsewhere. Faster optimization can obtain one of them more accurately while leaving that disagreement unresolved.

### CMP.7:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Expressive rules and learnability | A large rule family can represent more targets while requiring more information or search. |
| Available feedback and target use | Recorded labels or rewards may differ from the response the recipient needs. |
| Fit and generalization | Low loss on used examples leaves questions about unseen cases and changed conditions. |
| Statistical and computational efficiency | A class can be learnable in principle while obtaining its selected rule remains unaffordable. |
| Stability and adaptation | Retaining past information helps under stable conditions but can obstruct a changed target. |
| Point prediction and retained ambiguity | One chosen answer is convenient; unresolved alternatives can matter to the next action. |

### CMP.7:4 - Solution

**State the further use → identify available feedback → restrict the rule family → construct selection or update → establish what the procedure delivers → fit, apply or revise the rule as the receiving work requires.**

#### CMP.7:4.1 - State what a further application must obtain

If the task specifies what the learned rule should produce, identify the output and how it will be assessed. To choose a target for a practical use, work back from what the recipient wants to accomplish. Find a step that depends on information still missing, a solution to be devised or an action still to be chosen. For a prediction, vary an unknown quantity or event on which that step depends. See what the recipient could do or establish differently if they knew it in time. Try different prediction errors. For a rule that proposes a solution or selects an action, vary what it proposes or does and trace the consequences through the task. Where timing matters, try a late reply as well. Trace who would gain or lose and use those consequences to propose a measure of performance. Compare outcomes that score equally and ones the measure ranks differently. Would that treatment preserve what matters to those affected? Use their stated priorities. Consult them about unresolved differences or for any agreement required. Describe the inputs available to the rule when it must respond. Include the region, population, time or interaction conditions when they affect the interpretation of an input or a response. Predicting an observed label, estimating a latent property and predicting the consequence of an intervention answer different questions.

Separate the learning algorithm from the learned rule. In a batch setting, write `A(S)=h_S`: algorithm A consumes the examples S and returns rule `h_S`. A later application computes `h_S(x)` on a new input x. In an online setting, the learner also carries state and updates it as feedback arrives. The cost of obtaining a rule and the cost of applying it may favor different constructions.

Distinguish supplying one rule or several alternatives from supplying what a rule produces. Does the recipient need a prediction, an account of uncertainty, proposed solutions or a choice of action? The output type changes what the learner must retain. A rule can be useful under a qualified assumption without an unconditional guarantee over all possible inputs.

#### CMP.7:4.2 - Recover the examples and feedback actually available

Identify the supplied inputs, labels, rewards, demonstrations or other observations and how they were obtained. For missing labels, delayed feedback, selection effects or dependence between examples, state what the learning procedure can observe. Distinguish the information available when the rule must respond from feedback that can inform only later responses. If a probability model of the records is needed, use one that fits their actual selection and recording, or use MMP.7 to build it.

Choose the feedback regime before deriving the update. In supervised learning, the supplied target response can evaluate a candidate prediction directly. In bandit feedback, only the consequence of a chosen action is observed; an update requiring all unchosen consequences is unavailable. A self-produced label remains the output of another rule and can propagate its errors. When another model tries to reconstruct internal responses, which input and component does each position refer to after a change of order? Keep missing observations distinct from measured zeros (§4.9).

State which conditions are fixed during the learning claim. Independent examples from one distribution, an arbitrary sequence generated by one stable target rule, and a changing target support different arguments. Data rows alone do not supply any of these assumptions.

#### CMP.7:4.3 - Construct the rule family and inductive restriction

Which inputs ought to give the same response? Vary a feature that the subject account says is irrelevant. Try leaving it out of the rule. Could the remaining inputs then coincide where the required responses differ? Try combinations of omissions too. To build a first family on finitely many distinguishable inputs, give each group one entry for the response. Leave open the entries you want feedback to settle. Carry any conditions relating entries across the whole table. If there are too many entries or you must handle new inputs, look for a relation you can apply across inputs (MMP.11). Choose a family H of candidate rules and a representation in which they can be compared or updated. It may contain thresholds, programs, trees, parameterized functions or another suitable construction. Give the operations needed to apply a rule and obtain its response.

The restriction expresses which unobserved continuations the learner will consider plausible. It can come from subject structure, invariances, a simplicity preference, regularization or a previously learned representation. State the basis and the limit of the restriction. Choosing a rule family is an inference commitment, not merely a software parameter.

MMP.11 can supply a subject-grounded function family. For a surrogate, state the source responses and input region that the learned rule must serve. This pattern supplies the algorithmic way of obtaining a member or a supported collection of members from examples. If no candidate can serve the target, improve the family or representation rather than trying to optimize within it indefinitely.

#### CMP.7:4.4 - Give an effective selection or update procedure

Choose how data and feedback change the candidate:

| Construction | Effective operation | Principal condition |
| --- | --- | --- |
| Select from a finite family | Evaluate each rule on the relevant examples and select by the stated criterion, with an explicit treatment of ties. | The family and evaluations must be affordable. |
| Retain consistent candidates | Remove rules contradicted by newly observed feedback; use or combine the survivors. | Every observed label used for elimination must agree with one fixed target rule in the initial family. |
| Optimize a parameterized criterion | Construct updates or search using CMP.6 or CMP.4, including initialization, constraint handling and stopping. | Optimization progress and the meaning of the learning criterion both need their stated conditions. |

For empirical risk minimization, a typical criterion is the average loss `L_S(h)=(1/n)*sum loss(h(x_i),y_i)`. Regularization or another restriction can change the criterion. An argmin expression specifies the desired rule; the learner needs a procedure for obtaining it, including what it does when the minimum is not obtained or several rules tie.

Look for shared work and useful ordering. For thresholds, sorting examples once can let successive threshold scores be updated from counts rather than reevaluated on the whole dataset. CMP.3 supplies sharing when its identity conditions hold. For a parameterized learner, compare the work of one update, the updates needed and the later cost of applying the result.

#### CMP.7:4.5 - Establish the learning result at the strength available

Distinguish three results:

1. **Obtaining:** the algorithm returns the stated rule or collection under its inputs and computational limits.
2. **Fit or update performance:** the returned rule achieves the stated empirical criterion, or the online procedure has the stated behavior on feedback.
3. **Further-use performance:** a bound, comparison, assumption or observation supports the response on the receiving cases.

Prove or check only the result needed for the use, with additional work selected through C.11.DUA. For example, a finite fixed H with a realizable target and independent examples from the receiving distribution permits a sample-based generalization argument. A finite online candidate family can instead support a mistake bound for an arbitrary sequence under a stable realizable target with the correction available before the next prediction. For binary labels, if a majority prediction is allowed, predict by majority among the survivors, using an agreed rule for ties. Discard the rules inconsistent with each true label as it arrives. A mistaken majority prediction then removes at least half the survivors. See §5.2 for the update, proof and effect of a delayed label. Independent sampling is unnecessary for that bound.

In a statistical argument, retain the class, loss range, dependence and selection conditions used by the theorem. Repeatedly choosing rules against the same assessment examples changes what that assessment supports. In a changed environment, all historical observations need not have the same relevance to the future query.

When available examples leave candidates disagreeing at a consequential input, return that ambiguity or choose a rule under an explicit selection basis. To seek a useful response, look for an input on which the surviving rules would predict differently. Could you obtain the answer before the prediction is due, and which disagreements would it settle (§5.1)? Compare its likely effect with the cost of asking, delaying or acting under the remaining uncertainty.

#### CMP.7:4.6 - Apply the result and revise the part that fails

For a decision on a new case, use a suitable existing output or, when a new prediction is needed, apply the learned rule to the specified inputs available by the prediction cutoff (§4.2). What does the output say about the target? Apply any governing rule for acting on it. To devise a response, follow the work to where the predicted condition could affect the recipient’s goal (§4.1). Check the operating instructions or ask the performer which inputs, resources or steps the recipient can still choose or change in time. Use what is known about the operation or evidence from comparable interventions to assess the consequences of each option. Compare them with one another and with the goal. Include continuing as planned when feasible. At each choice, group cases by what the decision maker can tell in time. For a guarantee, seek an action for each group that lets the work succeed throughout it. Follow the possible consequences together. If the next agent cannot tell which earlier choice was made, its response must work across those earlier choices too. For a limit on the chance of failure, assess the rule for choosing actions using probabilities or bounds for the circumstances the limit covers (MMP.8 §§4.1–4.4). Leave unsupported effects open.

A commission to design a learning procedure or establish a generalization guarantee can be answered before the future use, given sufficient grounds for its assumptions. A discrepancy can come from the rule family, data law, target definition, optimization, representation or application. Trace a disputed case from the input through the fitted rule to its use and any available feedback (MMP.14 §4). At which step would changing the data, target or operation account for the discrepancy? Check what more examples or further optimization could remedy before requesting either. Test the proposed repair against the required result.

If the target changes over time, which earlier observations still bear on it? Where possible, assess the same cases against the earlier and current targets. Try retaining comparable observations, limiting the time window or changing the weights. Justify what the retained data and any adaptation support for the new use (§4.5). C.11.DUA helps decide whether a discrepancy warrants more examples or a changed procedure; the common portfolio methods can retain several useful rules. This pattern constructs the learning operation used in that arrangement.

Return the learning procedure and its assumptions when the receiver will use it to fit a rule. If a trained rule was commissioned, deliver that rule with its application method, the conditions material to its use and the reason to revisit it.

#### CMP.7:4.7 - Train a primer for a fixed responder

Use this when a capable responder can produce worthwhile alternatives, yet direct requests repeatedly elicit similar answers. Keep a direct request and an adequate hand-written prompt as baselines. The adjustable component is a policy that writes an additional prompt, the *primer*. The original task and primer go to the fixed responder. Its response is what the recipient uses.

For a first policy, compare several usual responses. Find a recurring choice the task leaves open, such as which operation supplies a needed result. Try asking for a solution without that choice or for one that uses a different source of the same effect. Use only variations that leave the task open. During training, sample several primers per task and several responses to each primer. When the aim is to obtain many distinct usable alternatives, fix the number of responses per primer. Count distinct answers in each group after applying the stated tests of quality and novelty. Give this count to the primer that elicited the group. To choose among a finite set of primer policies, compare the mean counts on the same training tasks and reference collection. Retain a maximizing policy (§4.4). This rewards a primer only once for repeated versions of one accepted answer. Keep the responder fixed during the comparison.

**What does one recipient need in one delivery?** Assess the groups the service would deliver. You can use that same criterion in training or check how well a cheaper training measure predicts it. If several primers serve one request, pool the answers to that request before counting distinct usable ones. If the recipient needs at least two, compare the share of requests meeting that condition. A higher mean count can come entirely from extra answers on requests that already had enough. To train directly for the threshold, reward each successful delivery once. For a joint delivery, a comparison of primers needs to account for the answers the other primers already supply. For a pair of replies, count a success only when both qualify and they differ in the required respect. The frequencies of individual answers across requests can leave open which answers arrived together.

To compare actual performance, use available responses on held-out tasks if they support the comparison. Where evidence is missing and the comparison warrants it, or a new run is required, apply the trained primer policy and the same responder to held-out tasks. For comparison with direct generation and the adequate hand-written prompt, give each task the same reference collection and acceptance criteria. Keep responses that meet both the quality criterion and the required difference from that collection, then count the semantically distinct responses among those retained. Report quality losses that matter to the recipient. Use comparable sampling budgets. Count policy training, responder samples, scoring and both calls at use. If an adequate supplied primer still fails, examine the responder's capability. A search over prompt text through an API is another implementation with its own update and cost.

[Albalak et al.](https://arxiv.org/html/2611.11740v1) used a reference set fixed before training. A distance from that set can reward repeated discoveries made after it was frozen. For a claim about continuing novelty, retain a common comparable set of tasks and update each practice’s own history under a stated rule. At each observation, establish how many different responses meet both its quality and novelty criteria. Compare those results and their costs under the same task conditions. Distances from different histories express different comparisons. Use a shared reference as well when the judgement requires novelty relative to the same prior collection. The extra cost of two-stage generation can make direct generation preferable for the intended use.

#### CMP.7:4.8 - Generate with restricted topic knowledge and refine with a knowledgeable model

Use this when familiar answers dominate and there is a way to assess proposals that depart from them. Specify which knowledge is restricted in the generator and how to check the restriction. Retain its ability to express a coherent proposal. In [D’Ambrosio et al.](https://arxiv.org/html/2611.11725v1), filtering topic material during training and continued training that induces partial forgetting were distinct interventions. Delaying access to documents or asking a knowledgeable model to simulate unfamiliarity makes a different intervention. Keep a knowledgeable generator as a comparator.

Give a knowledgeable reviser the original task and proposal. Trace a difference from familiar proposals to what the new one could do or explain. Ask the reviser to retain the distinctive operation or idea and what it contributes while correcting errors and supplying missing premises. For each restriction the reviser adds, trace it to the task, show why the proposed design depends on it or mark it as a new proposal. Keep both versions. Judge originality, fitness and feasibility separately. Revisit generation for an incoherent proposal and revision for a lost idea. A replacement can start a new branch. Compare the whole arrangement with direct expert generation and with knowledgeable generation at matched revision and assessment budgets. Count model preparation, generation, revision, judgement and testing.

**Which idea survived?** First check whether the revised conditions admit a design at all. Does the revision require the distinctive feature, exclude it or leave it open? Can we meet the revised conditions both with and without the original feature? Then the revision leaves it open. In [D’Ambrosio et al., Appendix G, Table 4](https://arxiv.org/pdf/2611.11725#page=29), AAS proposes changing network architecture during training. IL-AAS also evolves the rules for changing it.

Test the distinction on two proposed variants. First, require a unit to be added halfway through training under a fixed rule. The architecture must change even though the rule never evolves. Second, a proposal to evolve architectures between generations while changing only weights during training excludes the original operation. Neither proposal requires rules themselves to evolve.

What actually happened? Identify the operation that would realise the proposed feature. If two histories can end alike with that operation present in only one, look for evidence at the step where they differ. For the proposals above, trace the architecture during training. A unit added then removed can escape a final comparison. For evolution of the rules trace their variation, selection and inheritance. The benefit of either operation needs separate evidence.

The experiments used model judgements of proposals. A feasibility judgement can select a trial. Feasibility in the intended practice needs its own demonstration. The study found no scoring advantage in neuroevolution at 1B or backpropagation at 7B under the reported conditions. Check the intended domain and the generator's capacity before paying for training.

#### CMP.7:4.9 - Train a function while changing its internal representation

Use this when current predictions fit but later changes or generalization matter, and the learner's internal computation can be examined and changed. Define the next task and any earlier responses that must survive. Compare ordinary training and an adequate familiar regularizer under stated budgets. Decide whether you need generalization to new inputs, adaptation within the present family, retention through an update or learning a new family. For retention, follow each protected response through the proposed change. The same deterministic computation on the same inputs, parameters and state preserves that response. Where the computation changes, compare the resulting responses. For claims about success in training, use comparable runs already available before deciding what further evidence is needed.

A Unified Factored Organizer (UFO) is a low-capacity nonlinear autoencoder used during training. Choose the primary network's internal quantities, such as node activations or attention weights, and normalize them across the training batch by component. Specify the treatment of zero variation, for instance centring a constant component at zero without division. For intracomponent regularization, each vector records one component's responses at fixed input positions. Preserve those positions across batches. In the reported finite-domain experiment, absent inputs occupy zero-filled positions and contribute no reconstruction loss. Reordering a minibatch must preserve which input each position denotes. An intercomponent vector records one input's responses across a layer's fixed components. For attention, identify heads and query/key positions consistently. The reported fixed-length sequences preserve these roles; variable lengths require a further construction. Choose coordinates and storage that are feasible for the domain. Train the primary network on task loss plus a weighted reconstruction loss. Hold the organizer's parameters fixed in that update while passing the gradient through it. In a separate update, keep the primary network fixed. For the squared-error rule (C.40 §4.7), keep at least one input in each selection. Within each intracomponent vector, select the present inputs with the smallest squared errors. For intercomponent regularization, select complete vectors within each layer by the smallest sums of squared errors. The organizer receives the complete vectors; selection determines which reconstruction errors contribute to its update. Specify the selection rule and how the reconstruction weight increases from its initial value. The primary network can then perform the task without running the organizer.

Compare the ability to solve the declared next task, retention of protected responses, successful runs and total training cost, including the organizer, its activations and both updates. A reduction in steps to a threshold can still be costly per step. Reconstruction loss alone cannot establish the ability to learn a different family. [Sheppard et al.](https://arxiv.org/html/2611.11862v1) give the training construction and its experimental conditions. [Lehman and Stanley](https://arxiv.org/html/2611.11020v1) separately compare how compatible and incompatible changes and the size of an update affect retention. Use a change whose required effect you can identify to decide whether the next intervention belongs in the representation, the update or the new training task.

### CMP.7:5 - Archetypal Grounding

#### CMP.7:5.1 - Construct a batch selector and expose an unresolved continuation

On nonnegative integer inputs, consider the two rules `f(x)=x` and `g(x)=x mod 2`. The supplied examples are `(0,0)` and `(1,1)`. Both rules have zero squared loss on those examples.

A learner can evaluate both rules and return the minimizing set `{f,g}`. The returned set retains the ambiguity. It can also return one rule under a declared preference, but the zero training loss alone gives no reason to prefer f over g at input 2. Their predictions there are 2 and 0.

Suppose a prediction at 2 is due before its response is revealed. The two original examples leave both 2 and 0 possible. Give a point prediction under a stated selection rule, or return both if the recipient can use that answer. With a fixed noiseless target in {f, g}, look for an input you can try in time on which the rules differ. At 3 they give different answers. A response of 3 selects f and predicts 2 at input 2. A response of 1 selects g and predicts 0 there. Once the response at 2 arrives, it can answer a request for the observed value and update the rule for later inputs. To evaluate the prediction, compare the answer recorded before the deadline with the response subsequently observed at input 2.

**Changed response:** consider only the original two observations and a response of 1 at input 2. Each rule has mean squared loss 1/3 on these three observations. If an exact fit is required, revisit the two-rule family or the noiseless-target assumption.

#### CMP.7:5.2 - Construct an online learner and derive its mistake bound

Let H be a finite family of binary prediction rules and suppose one fixed rule in H gives every true label that will arrive. Retain the set V of rules consistent with all labels seen so far. On a new input, predict the majority label among rules in V, using a fixed tie rule. Obtain the true label and drop the mistaken rules before the next prediction. This needs permission to predict by majority, which can be a rule outside H.

On each mistaken prediction, at least half of V is removed. The true rule remains, so after M mistakes `1≤|H|/2^M`, giving `M≤log2|H|`. This establishes a bound on mistakes for an arbitrary input sequence under these assumptions. With delayed labels the same majority can be wrong repeatedly before any elimination. It does not require independent random examples. Evaluating all survivors on each input costs up to `|H|` rule evaluations; the mistake guarantee alone does not make an enormous family affordable.

For a concrete instance, let inputs be integers 0 through 4 and let H contain six threshold rules `h_t(x)=1 if x≥t else 0`, for `t=0,...,5`. Break ties by predicting 1. At input 2, three rules predict each label, so predict 1. If the true label is 0, retain thresholds 3, 4 and 5. At input 3, the majority now predicts 0; if the true label is 1, retain only threshold 3. The two mistakes are within `floor(log2 6)=2`; subsequent predictions follow `h_3` correctly as long as the assumed target remains `h_3`.

**Changed feedback:** a later example gives label 1 at input 2. It contradicts the previously received label at 2. Eliminating the last rule would leave an empty set. The stable noiseless-target premise has failed: retain the discrepancy and choose a treatment for noise or change, such as weighting errors or using a recent-data learner. The earlier mistake proof cannot be carried through that change unchanged.

### CMP.7:6 - Bias-Annotation

Training loss and benchmark performance are visible and easy to optimize. The recipient may instead need a response in a different region or after an intervention. Keep that target explicit so that improving the visible criterion does not silently replace it.

A broad function class or large pretrained model can hide a strong inductive restriction in its representation, training history and obtaining procedure. The relevant question is which continuations it favors and how that choice fits the receiving use.

### CMP.7:7 - Conformance Checklist

- The future application, output type and relevant loss or gain are recoverable.
- Available examples and feedback match the operations the learner performs.
- The candidate family or other inductive restriction has a stated basis and boundary.
- Selection or update is effective, with tie, failure and stopping behavior specified.
- Obtaining, fit and further-use claims retain their distinct conditions.
- Statistical or online guarantees use the sampling, target and class assumptions they require.
- A contradictory or changed case leads to the relevant data, family, target or update revision rather than automatic extra training.

### CMP.7:8 - Common Anti-Patterns and How to Avoid Them

| Misstep exposed by the method | Consequence and repair |
| --- | --- |
| Use zero training error as a prediction argument | Look for a future input on which two exact fits disagree (§5.1). Retain the ambiguity or supply the selection basis relevant to further use. |
| Treat an optimization formula as the learning algorithm | The chosen rule can remain unobtainable. For a small finite family, try scoring each rule and resolving ties. Otherwise construct an affordable search or update and account for its cost (§4.4). |
| Use feedback that the agent never receives | A bandit update can silently assume labels for unchosen actions. Match the operation to the actual observation regime. |
| Keep eliminating candidates after the fixed-target premise fails | Check whether any one candidate still agrees with all the feedback. Conflicting labels for one complete input rule out a fixed deterministic rule for both. Even consistent labels can rule out the entire chosen family. Check the family and the assumptions about the inputs, labels and target before revising the update and its guarantee (§§4.5–4.6, §5). |
| Assume more data or computation always resolves the failure | An inadequate family or wrong target can survive both. Locate the changed dependency before choosing more work. |

### CMP.7:9 - Consequences

Learning becomes an explicit algorithmic contribution: a reader can say what is supplied as feedback, how it changes a candidate, what rule is obtained and how that rule is used. The construction can be delegated or changed without leaving an unexplained “learn” step between modeling and computation.

The method can also expose a limit that further optimization cannot remove. New information, a better family, another target or a different receiving decision may be needed. The result remains useful when it identifies that choice without demanding unnecessary evidence.

### CMP.7:10 - Architectural Rationale

The learning algorithm and learned rule must remain distinct because their costs, inputs and failure modes differ. Inductive restriction belongs with the algorithm's construction: without it, agreement on examples leaves the future rule unspecified. Base the performance argument on the feedback and use in question.

MMP provides methods for modeling the subject and how the data were obtained. Obtain the observations from their source. Use CMP.4 or CMP.6 when a search or update procedure needs constructing, and combine the actual inputs and procedures into a learner under CMP.7. Further model assessment, explanation, development and portfolio choice use their existing methods.

### CMP.7:11 - SoTA-Echoing

[Shalev-Shwartz and Ben-David, *Understanding Machine Learning*](https://www.cs.huji.ac.il/~shais/UnderstandingMachineLearning/understanding-machine-learning-theory-algorithms.pdf), chapters 2-5 and 21, supplies empirical selection, inductive restriction and online learning under different information assumptions. For a manageable finite family of rules, suppose one fixed member gives every true label. Start with all rules in the family. In the binary case (§§4.5, 5.2), predict by majority among the survivors with a fixed tie rule. Check that this is allowed even if the resulting predictor lies outside the family. Obtain the true label and discard every inconsistent rule before the next prediction. Had we followed an arbitrary survivor, a mistake might have eliminated only that rule. We can extend the halving guarantee to any number of labels if we may predict a most frequent label. After a mistake only rules predicting the true label survive. That group is no larger than the disjoint group predicting the chosen label, so at most half remain. Include the extra work of evaluating the surviving rules and counting their predictions. When enumeration is unaffordable or feedback is noisy, this finite-family construction requires replacement or qualification.

For a large parameterized family, [Bottou, Curtis and Nocedal](https://leon.bottou.org/publications/pdf/tr-optml-2016.pdf) supplies optimization procedures and separates their error from statistical error. Adopt an affordable update through CMP.6 when direct rule enumeration fails; retain the unclosed generalization question after numerical progress.

For changing environments, [Han, Huang and Wang, *Model Assessment and Selection under Temporal Distribution Shift*](https://proceedings.mlr.press/v235/han24b.html) develops adaptive recent-history comparison instead of treating all historical assessment data as equally representative. Adopt reconsideration of data relevance and the selected assessment window when time changes the target. The benefit trades reduced historical mismatch against fewer effective observations and depends on the paper's assessment conditions; it is not a guarantee under arbitrary unobserved change.

Revisit the learning construction when the assumed feedback ceases to be available, the target or admissible family changes, or another obtaining procedure improves the required result at comparable resources. Revisit only the affected selection, update or performance argument.

### CMP.7:12 - Relations

- **C.29.2:** supplies computational formulation and application conditions; **C.11.DUA** selects worthwhile additional information or computation.
- **MMP.7:** supplies the law of recorded data when probabilistic inference is used; **MMP.11** can supply the subject response family.
- **CMP.4, CMP.6 and CMP.3:** supply search, updates and reusable intermediate work for obtaining the rule.
- **C.2.8, EXD and the development DPFs:** address what a reader or learner must understand or acquire when using and explaining the resulting method.

### CMP.7:End

# Part B - Control error and computational cost

## CMP.8 - Construct an Approximate Computation with Controlled Error

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.8:1 - Problem frame

**Use this when** computing the requested answer without approximation is unavailable or too expensive, and a cheaper computation can retain enough information for the receiving task. You need to construct that computation, determine what it loses, and control the loss through a parameter or a stopping rule.

This occurs in discrete optimization, compressed computation, function evaluation and numerical solution. Rounding item values to shorten a dynamic program and discretizing a continuous equation are different instances. The shared difficulty is obtaining a useful finite answer with a warranted relation to the original computational question.

The result is an algorithm, its approximation controls, and an answer accompanied by the error, bound or settled distinction it supports. The reader needs to follow the original problem and its comparisons; calculus is required only for a construction that uses it.

Use an existing adequate algorithm directly when no new approximation choice is needed. A faster procedure that preserves every requested answer may need only a representation or scheduling change. Choosing an approximate description of the subject itself belongs to modeling; this method starts from the computational question that description supplies. CMP.5 develops relaxation and recovery; the present method develops adjustable loss, finite arithmetic and stopping, including constructions that use no relaxation.

### CMP.8:2 - Problem

How can a finite computation be made affordable by discarding or approximating information while retaining the answer quality needed next?

A small internal change can produce a large output change. A small residual can coexist with a poor answer. Two refinements can agree because both omit the same contribution. Refining everything can spend the budget without reducing the error that matters.

### CMP.8:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Cheap computation and useful distinctions | Coarsening reduces work but can merge alternatives whose difference decides the answer. |
| Mathematical convergence and finite return | Eventual convergence may supply neither an affordable stage nor a recognizable stopping condition. |
| Local error and composed error | A small loss at every operation can accumulate or be amplified downstream. |
| Objective quality and admissibility | An excellent approximate objective value can accompany an infeasible returned object. |
| Precision and conditioning | More accurate arithmetic helps only the errors it controls. |
| Strong guarantees and obtaining cost | A computable conservative bound can be more useful than an inaccessible sharp one. |

### CMP.8:4 - Solution

**State the needed distinction → construct the cheaper computation → bound the lost contribution → include arithmetic and recovery → refine the limiting part → return the qualified answer.**

#### CMP.8:4.1 - Choose what approximation means for this answer

State the original input, admissible answers and receiving use. Use a specified comparison and tolerance where they apply. To choose them, vary the returned value or object and trace the change through the recipient’s calculation or action. Find which deviations would alter the conclusion or prevent the action. Use that dependence to select and justify a comparison and an acceptable error. Possible comparisons include absolute error in a value, relative error away from zero, distance between objects, an optimization ratio, or agreement on a named finite observation. An approximate optimum usually still needs an admissible witness.

For a threshold decision, an enclosure entirely on one side can settle the question even when it is wide. If the enclosure crosses the threshold, return the unresolved decision or refine it. Equality may require another method; do not promise that arbitrary refinement will decide every equality case.

Separate the computational target from any claim about a modeled subject. A result close to the solution of the supplied equations does not by itself establish that those equations answer the physical or organizational question. Preserve the subject interpretation through C.29 and the applicable modeling method.

#### CMP.8:4.2 - Construct a family of cheaper procedures

Trace the expensive part of the computation to the distinctions it keeps. Try combining nearby values or dropping a term. Follow the change into the requested answer (§4.3) and estimate the work saved. Choose what to simplify and specify how to obtain the simplified answer. Possibilities include rounding values to reduce the number of states, truncating a series with a bounded tail, evaluating on a finite grid, retaining a compressed summary, or stopping an iteration once a sufficient bound is reached.

Let a parameter control the discarded information. It can be a rounding interval, polynomial degree, mesh size, retained rank, iteration count or arithmetic precision. Describe how changing it alters both the algorithm and the information retained. One parameter need not control every source of error.

If the construction changes the feasible set, determine which inference the change permits. An outer bound may settle a question about the optimum. When an original feasible solution is commissioned, supply a recovery procedure and its feasibility argument. If it changes only the objective used to select an answer, establish how that selection compares under the original objective. CMP.2 and CMP.3 can construct and schedule the resulting subproblems.

Try the simplest family that can meet the receiving requirement. A parameterized approximation scheme is unnecessary when one cheap direct calculation or an available bound settles the question.

#### CMP.8:4.3 - Carry error through the operations actually used

Relate the computed intermediate object to the original target. MATH.20 supplies comparison arguments; MATH.21 supplies approximation and convergence. The present task must make their sufficient stage obtainable.

For example, if an intermediate approximation has distance at most e from its target and the next operation G obeys `d(G(u),G(v))≤L*d(u,v)` on the relevant inputs, this contribution to final error is at most L\*e. Add another error term only when it measures a comparable discrepancy and an argument, such as a triangle inequality, permits that addition. A probability of failure and a numerical error are different quantities.

For a claim about how well a feasible candidate performs, compare its original objective with the original optimum. For a value or threshold question, propagate the bounds on that value in the direction the question needs. Follow every inequality in its proper direction. Rounding values can bound objective loss while leaving constraints unchanged; rounding constraint coefficients needs a separate admissibility argument.

Suppose we maximize a sum of at most `n` terms per feasible candidate, with `n>0`. Round each term down to a multiple of `h>0`, keeping feasibility unchanged. The original maximizer loses at most `n*h` in the rounded score. The best rounded score is at least that high, and its winner’s true score is at least its rounded score. Thus the loss is at most `n*h` with no second rounding allowance. For relative loss at most `ε` take `h≤ε*B/n`, where `B` is any established positive lower bound on the optimum, such as the value of a known feasible candidate. Rounding in both directions can also inflate the winner’s score. Include that error when comparing the two.

When several approximations are composed, carry their bounds through the downstream operations used. Allocate finer resolution where it changes the final bound most usefully. An unbounded sensitivity or a lost discontinuous distinction can require another formulation rather than further use of the same family.

#### CMP.8:4.4 - Include finite arithmetic and the sensitivity of the question

An implementation with finite representations can introduce further approximations. Identify consequential rounding, overflow, underflow, cancellation and approximate comparisons. Trace a discrepancy back to where a change that matters to the answer first disappears in the computed values. If later subtraction needs that difference, try an equivalent expression that carries the small term separately (§5.2). Check the new expression on the intended domain and in the arithmetic you will use. Use integer or rational operations, higher precision, a stable reformulation or directed bounds where they improve the required answer affordably.

**Conditioning** describes how the mathematical answer responds to changes in the problem data. **Forward error** compares the returned value with the requested answer. **Backward error** asks how much the data would need to change to make the returned value an answer to the changed problem. Fix the permitted data changes and the measure of their size; those choices determine the claim.

A small backward error supports a small forward error only with suitable sensitivity control. A stable calculation cannot recover a distinction already absent from uncertain input data. Conversely, a well-conditioned question can be computed poorly by an unstable expression; :5.2 demonstrates a local repair.

Use a cheap bound when it establishes the required accuracy or settles the requested comparison. An estimate of sensitivity can guide the choice of what to refine. When even the error bound is computed approximately, preserve the direction needed for its use.

#### CMP.8:4.5 - Derive refinement and stopping from the receiving requirement

Choose a stage from an a priori bound or monitor an enclosure. To promise a finite answer, show how to recognise a sufficient stage and why refinement will reach it (MATH.21 §4.5). Include the work and storage needed to reach that stage. A bound polynomial in a numeric magnitude can still be exponential in that magnitude's encoded length.

Identify what currently limits the answer: approximation loss, arithmetic, insufficiently known input, or an unresolved subject assumption. Try tightening one input or error bound and trace the change through to the requested result. Check combinations where several contributions matter. For each case consistent with the data, apply the comparison from §4.1 to that case and keep the answers it admits. Look for an answer common to all those sets. For example, with absolute tolerance e on a scalar, intersect the intervals from each possible value minus e to that value plus e. To rule this out, exhibit cases that admit no common answer. A loose bound alone may call for a better estimate of the error. Refine where the tighter information would help. Comparing two resolutions can reveal failure or help estimate a rate, but their agreement alone is not a bound on the unresolved remainder.

Stop when the result and its justification meet the request and the required checks are complete. If uncertainty remains, use C.11.DUA §4.2 to compare the benefit of optional refinement with its cost. Can the recipient act on the present evidence? If you cannot meet the requirement, return what the calculation supports and identify the remaining gap.

#### CMP.8:4.6 - Use the result and revise the affected construction

Return the value or witness together with the approximation meaning needed by its recipient. Distinguish a proved error bound, an empirically estimated error and an unbounded heuristic approximation.

A changed tolerance can require a different stage. A changed requested property can invalidate the error measure. A changed arithmetic format can invalidate an implementation argument while preserving the mathematical scheme. Reopen that part, retaining the constructions and comparisons that still hold.

### CMP.8:5 - Archetypal Grounding

#### CMP.8:5.1 - Round profits to construct a shorter discrete computation

Choose a subset of items within capacity W to maximize total profit. After removing items individually too heavy, suppose there are n items with positive integer weights and nonnegative integer profits `p_i`. If no positive profit remains, the empty subset is optimal. Otherwise let `P=max p_i`; at least that one item is feasible, so `P≤OPT`.

For `0<ε<1`, set `K=ε*P/n` and scaled profits `q_i=floor(p_i/K)`. Keep weights and capacity unchanged. Construct a dynamic program `D(j,q)` returning the minimum weight of a subset of the first j items with total scaled profit q:

```text
D(0,0) = 0; D(0,q) = infinity for q > 0
D(j,q) = min(D(j-1,q), w_j + D(j-1,q-q_j))
```

An out-of-range index is infeasible. Retain enough choices to recover a subset, and select the largest q with `D(n,q)≤W`. Including zero, there are at most `n*floor(n/ε)+1` scaled-profit positions. The straightforward table therefore takes `O(n³/ε)` arithmetic operations; weight arithmetic and witness storage have their own costs. Compute the rounding reliably when ε is supplied as a finite rational value.

Let A be the returned subset and O an original optimum. Because A maximizes the scaled profit among the same feasible subsets,

`p(A) ≥ K*q(A) ≥ K*q(O) > p(O)-n*K ≥ (1-ε)*OPT`.

The strict middle inequality follows from losing less than K on each of at most n selected items. Thus the returned object remains feasible and its loss is controlled, without knowing OPT in advance.

For A=(weight 5, profit 12), B=(3,7), C=(2,6), capacity 5 and `ε=1/2`, K=2 and scaled profits are 6,3,3. A and {B,C} tie under the scaled objective; a rule retaining A returns profit 12 although the optimum is 13. The approximation claim permits this. With `ε=1/4`, K=1 and the scaled objective distinguishes profit 13 from 12, returning {B,C}.

If the requested result changes to every optimal subset, the former error guarantee is insufficient. K=1 restores the original integer objective and lets this table obtain the optimal value, but can restore the large table the approximation was designed to avoid. Enumerating every optimum also requires reconstruction of every feasible subset attaining that value, including alternatives discarded by the minimum-weight entry. For example, with capacity 2 and two items of weights 1 and 2, each with profit 5, either singleton is optimal, although the minimum-weight entry retains only the first. The number of optimal subsets, and hence enumeration output, can be exponential. CMP.4 offers search with bounds; the cost and output requirement decide the choice.

#### CMP.8:5.2 - Repair an unstable evaluation without changing its target

Compute `f(x)=sqrt(1+x)-1` for a small positive x. Under binary64 round-to-nearest arithmetic, take `x=10^-16`. The addition can round `1+x` to 1, so the direct expression returns zero. The positive mathematical answer is about `5*10^-17`.

Rationalizing gives the same real-valued function:

`f(x)=x/(sqrt(1+x)+1)`.

Even when the computed square root is 1, this expression returns approximately `5*10^-17`, preserving the small contribution through the numerator. Near positive zero, the relative condition number is `(sqrt(1+x)+1)/(2*sqrt(1+x))`, which tends to 1. The failure of the direct expression therefore comes from its evaluation, not a large relative sensitivity to x.

This repair assumes the receiving requirement concerns f(x). If it instead asks for an accurate derivative obtained by subtracting nearby rounded function values, that is a new computation. The value repair alone supplies no error bound for that differentiation.

### CMP.8:6 - Bias-Annotation

Numerical language can conceal discrete approximation. The subset construction keeps feasible objects while coarsening selection values; the function construction changes arithmetic while preserving the real function.

### CMP.8:7 - Conformance Checklist

- The receiving answer and approximation comparison are stated, including feasibility or a required witness.
- A finite procedure obtains each selected stage; its loss is related to the original computational target.
- Composed error follows the operations and comparisons used.
- Consequential arithmetic error is distinguished from sensitivity to input and from subject-model discrepancy.
- The stopping or refinement rule has an appropriate warrant and affordable execution.
- The returned qualification distinguishes a bound, an estimate and an unbounded heuristic.

### CMP.8:8 - Common Anti-Patterns and How to Avoid Them

| Tempting move | Failure | Useful repair |
| --- | --- | --- |
| Treat a good objective value as an admissible answer | Rounded constraints can admit an invalid object. | Preserve constraints or construct and justify recovery. |
| Stop because adjacent refinements agree | Both can omit the same contribution. | Bound the unresolved tail or use a justified enclosure. |
| Increase precision for every failure | Input uncertainty or subject-model error can dominate. | Suppose the arithmetic were exact. Would one answer meet the requirement in every case consistent with the data (§4.5)? |
| Use a relative error at a zero target | The ratio is undefined or unstable. | Select an absolute or otherwise meaningful comparison. |
| Transfer an approximation guarantee to a changed output | Two results within the old tolerance can require different answers to the new question. | Vary what the computation discarded. Trace the change through the new operation and check whether one answer still satisfies the new exactness or error requirement for every remaining possibility (§§4.1, 4.3, 4.5). |

### CMP.8:9 - Consequences

Approximation becomes a controllable part of algorithm design. The reader can trade computation against a stated loss, distinguish a local implementation repair from a changed problem, and return a useful answer before exhausting every possible refinement.

Some requested distinctions remain too costly or are unsupported by the input. The construction exposes that limit and the specific stronger operation or premise needed to cross it.

### CMP.8:10 - Architectural Rationale

An adjustable approximation joins a mathematical comparison to an effective algorithm. Convergence alone supplies no running procedure; a fast procedure alone supplies no relation to the desired answer. Keeping obtaining, loss, representation and use together makes each approximation step inspectable and replaceable.

Feasibility, accuracy and the receiver's decision are separate obligations because one can survive while another fails. The same distinction permits composition with relaxation, iterative updates, probabilistic estimation and subject modeling without imposing one error measure on all of them.

### CMP.8:11 - SoTA-Echoing

How should an approximation become an affordable algorithm with a selected error? **Adopt** the scaling-and-bound construction illustrated in [MIT's advanced algorithms notes on approximation schemes](https://courses.csail.mit.edu/6.854/21/Notes/n20-approx.html): connect rounding loss to the original objective and to the size of the resulting dynamic program. Sections :4.2–4.5 and :5.1 make those connections explicit. A direct unrounded computation is preferable when its state range is already affordable; the scaled construction deliberately accepts a weaker answer in return for a range controlled by ε.

In [version 3 of their paper](https://arxiv.org/html/2308.07821v3), Chen, Lian, Mao and Zhang combine proximity and approximate profit-function composition to obtain a substantially stronger bound. **Adapt** the comparison lesson: retain the transparent table for a small construction or a suitable workload, but reconsider its representation and composition when its `n³/ε` cost becomes limiting. The stronger asymptotic result does not establish an implementation advantage for every small input. A competing scheme meeting the same output requirement at lower total application effort reopens that choice.

For the numerical branch, **adopt** Higham's separation of [conditioning](https://nhigham.com/2020/03/19/what-is-a-condition-number/) and [backward error](https://nhigham.com/2020/03/25/what-is-backward-error/) in :4.4. Compared with increasing arithmetic precision without locating the error, a local stable reformulation can retain the answer with less work; :5.2 derives one such case. Backward error is useful only for the permitted perturbations and with the sensitivity needed by the output. A changed input uncertainty, output operation or arithmetic implementation reopens this numerical choice.

### CMP.8:12 - Relations

- **MATH.20 and MATH.21:** supply bounds, convergence and sufficient finite observations; this method supplies the executable approximation and its cost.
- **CMP.3:** constructs shared computation and storage for finite stages; **CMP.5** supplies relaxation and recovery; **CMP.6** supplies iterative updates.
- **C.29.2:** fixes the computational answer, representation and resource conditions.
- **C.29 and MMP.9:** preserve the separate subject correspondence and model-reduction question when this algorithm computes a model's consequence.
- **C.11.DUA:** compare the cost of another computation with what a tighter error bound could let the recipient decide or guarantee. If the present bound already settles that use, stop unless another obligation applies.

### CMP.8:End

## CMP.9 - Construct a Randomized Estimator or Sampling Procedure

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.9:1 - Problem frame

**Use this when** a computation needs a sample from a specified law, or an estimate that would be expensive to obtain by enumeration, and the sampling or estimation procedure must be constructed or changed. Available random bits, a stream, a convenient proposal distribution or local transitions can supply the starting operations.

The algorithm must connect those operations to the requested distribution or statistic. A random-looking output is insufficient: it may sample records in proportion to their multiplicity, favor high-degree states, or omit a rare but consequential contribution.

The gain is an effective sampler or estimator with its target, bias and dependence understood sufficiently for the receiving use. The reader needs elementary probability, expectations and the stated computational access. The method applies to discrete choices, data streams, simulation and learned procedures; a physical noise source is one possible realization.

Use a direct deterministic computation or an already suitable sampler when it meets the need affordably. Choosing a probability model for observations is a separate modeling task, supplied by MMP.7 when applicable. The target can also be a mathematically specified set.

### CMP.9:2 - Problem

How can available random operations produce the desired law or an informative estimate under finite time and storage, and what conclusion remains warranted after changing the sampling or stopping procedure?

More samples reduce some variation but do not repair a wrong target or a missing region of support. Correct stationary probabilities do not establish rapid convergence from the chosen start. An interval valid for one fixed sample size may not remain valid when repeatedly inspected to decide when to stop.

### CMP.9:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Accessible randomness and target law | The easiest draws may have different probabilities from those the task needs. |
| Broad coverage and informative samples | Oversampling useful regions helps only with an appropriate correction and retained support. |
| Cheap transitions and useful information | Correlated steps may be inexpensive but add little information. |
| Unknown stream length and fixed storage | A representative sample must remain valid as unseen records arrive. |
| Adaptive effort and stated error | Stopping according to observed values changes some uncertainty guarantees. |
| Reproducibility and independent repetitions | Reusing a seed repeats a calculation; it does not create another independent draw. |

### CMP.9:4 - Solution

**Name the target law or quantity → choose obtainable random operations → derive the output law or correction → account for variation and dependence → choose effort and stopping → return and revise the qualified result.**

#### CMP.9:4.1 - Separate the target, access and output

State whether the result is a random object, a subset, an expectation, an event probability, or another statistic. For sampling, specify the target probabilities, item identity, replacement rule and any order requirement. For estimation, define the quantity, such as `μ=E_p[f(X)]`, before designing how X will be obtained.

Describe access: an indexed collection, a one-pass stream, evaluable weights, a generative operation, or neighbors of a current state. An evaluable probability density does not necessarily provide a cheap sampler. An unnormalized density does not supply its normalization constant.

For observations, choose the sampling unit from the intended use and show that the procedure gives it the promised probability. If each recorded event is to be equally likely, a uniform draw of rows works when every event has the same positive number of rows and the selected row identifies the event to return. With unequal multiplicities, a uniform row gives an event with three rows three times the probability of an event with one row. Grouping by a reliable event identity and drawing uniformly from the groups is one repair. If you must draw from the original rows, [divide each event’s probability among its rows](MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp1043---derive-the-rules-for-assignments-and-express-the-constraints-on-the-objects) (MMP.10 §4.3). All events in a period form a different population if some can leave no record. MMP.7 supplies the recording and inclusion law when that connection matters. For several draws, construct their joint law too. Sending both recipients the outcome of the same uniform draw gives each a uniform result. With more than one possible outcome, it does not give them independent draws.

#### CMP.9:4.2 - Construct the random operation and its output law

Start with a random primitive whose assumptions are explicit, such as independent uniform bits or uniform integers in a bounded range. A finite generator supplies a particular implementation. Its period, correlations, state reuse or exposure to an adversary matter when the receiving claim depends on them.

For a finite list of rational probabilities, take a common denominator m. Assign each outcome as many consecutive integers as its numerator over m and draw uniformly from 0 to m−1. Counting those integers gives the required law. More generally, partition a unit interval into successive pieces of the required probabilities and locate a uniform draw, if those comparisons are available. When generating a uniform integer from b bits for a range of size m, simply taking the remainder can bias the result unless m divides `2^b`. One repair accepts only bit values below `floor(2^b/m)*m`, then takes their remainder; rejected draws are repeated. For `2^b≥m` the acceptance probability exceeds one half. With independent draws this procedure terminates almost surely, with fewer than two attempts on average. It gives no fixed upper bound on attempts when rejections are possible. For a hard deadline, a cap introduces an outcome with no draw. Account for that probability if the commission permits failure. If every execution has to return a uniform choice using at most B independent fair bits as its only random source, extend every shorter bit history to length B. The resulting `2^B` equally likely histories must divide evenly among the m outcomes. Equal allocation is possible exactly when m divides `2^B`.

**One uniform record from a stream.** After `t` arrivals each record must have probability `1/t` of being kept. Keep the first. On arrival `t>1` replace the retained record with the new one with probability `1/t` independently of the previous choice. Each earlier record then has probability `1/(t−1) * (t−1)/t = 1/t`. This establishes the law at each fixed prefix (§5.1). If the stopping decision uses the retained value, establish the law at that stopping time separately.

For a proposal law q different from p, first identify the output. For an expectation, can you establish the same mean and required accuracy directly? If necessary weight contributions. For samples from p establish the output law, for instance by an acceptance rule.

**Preserve a target law by pairing flows.** For finite states with positive target weights `π(x)` and proposal probabilities `q(y|x)`, the proposed flow from x to y under the target is `π(x)*q(y|x)`. For each distinct pair keep the smaller of the two opposing flows in both directions. Divide by the proposed flow to find the acceptance probability for a proposed move. On rejection stay put. For each state the accepted inflow now equals its outflow, so the target law is stationary. A move with no reverse proposal is always rejected. Check connectivity after this change. Stationarity alone gives neither convergence from the chosen start nor independent samples (§5.3). For one draw within a fixed number of steps, compute the distribution at each step from that start under the chosen transition rule. To get the next distribution, send the mass of each state to its successors in the transition proportions and add what each successor receives. Could you choose the readout time independently of the walk? Give each allowed time a nonnegative weight, with total weight one. Require the weighted sum of the probabilities of each state to equal its target probability. Sample a time with those weights if you can solve these equations and realise the draw with the available means. If no weights satisfy the equations, no independent choice among these times can give the target law. Other ways to sample remain open.

#### CMP.9:4.3 - Derive the estimator and its error sources

For independent draws from p, the mean of `f(X_i)` estimates `E_p[f(X)]`. Its expectation equals the target when the expectation exists. With finite variance σ², the mean's variance is `σ²/n`.

For independent draws from q, use contributions `Y_i=f(X_i)*p(X_i)/q(X_i)` when the ratio is computable and q is positive wherever `f*p` contributes. Then `E_q[Y_i]=E_p[f]`. To propose q, look for contributions that are large but rarely drawn. If you can sample p and an alternative that visits them more often, try a mixture with a positive share of p. Use the mixture probabilities in the correction and compare cost at the accuracy you need (§5.2). Inspect the second moment under q: a poor proposal can greatly increase variance. If an unknown normalizing constant leads to a self-normalized ratio of sums, its finite-sample bias and uncertainty require their own account.

For dependent draws, the variance of a mean includes covariance terms:

`Var(mean Y_i)=(sum_i Var(Y_i)+2*sum_(i<j) Cov(Y_i,Y_j))/n²`.

This identity does not require stationarity. A chain's approximate equilibrium, correlation and initial transient cannot be assessed just by counting iterations. Use an applicable mixing argument, a justified dependence-aware uncertainty method, or retain a weaker empirical conclusion.

Keep computational variation distinct from uncertainty in the target model. Sampling an assumed distribution accurately improves its computed consequences; it does not by itself validate that distribution for the subject.

#### CMP.9:4.4 - Choose sample effort and a compatible stopping rule

Choose the error statement the question requires. If the known bounds force each contribution to equal `a`, the mean is `a`. Equal observations alone cannot establish this. For independent, identically distributed contributions `Y_i` with `E[Y_i]=μ`, suppose `a ≤ Y_i ≤ b` with `a < b`. For `e > 0`, Hoeffding's bound gives

`P(|mean Y_i-μ|≥e)≤2*exp(-2*n*e²/(b-a)²)`

for any fixed positive sample count `n`. For `0 < δ < 1`, choosing `n≥(b-a)²*log(2/δ)/(2*e²)` suffices for error at most `e` with failure probability at most `δ`. If a random positive count is independent of the entire sequence of contributions, apply the bound conditional on each count. Meeting the threshold at every possible count then gives the same guarantee overall.

When the count can depend on the observations, justify the guarantee under that stopping rule. One option is to cover all possible inspection times together. At each `n ≥ 1`, give the fixed-count interval failure budget `δ_n=δ/(n*(n+1))`. For the bound above, center it at the sample mean with radius `(b-a)*sqrt(log(2/δ_n)/(2*n))`. The probability that any interval misses `μ` is at most the sum of the budgets, `δ`. Thus all intervals cover together with probability at least `1-δ`. Coverage conditional on stopping at a particular count needs its own argument. If the sampling plan permits early stopping, stop when the interval settles the question and all required observations are complete. At the observation limit report the interval and what remains unresolved. More efficient confidence-sequence methods can replace this construction under their stated hypotheses.

Generating more draws is one possible improvement. A better proposal, stratification, fewer redundant transitions or an affordable deterministic calculation can improve the answer more per unit work. Include the cost of drawing, evaluating, weighting and retaining the results. Use C.11.DUA §4.2 to decide whether optional computation is worthwhile. For exploration, obtain a formal interval when the intended claim or procedure calls for one.

#### CMP.9:4.5 - Return the useful result and identify what a change invalidates

Return the sample or estimate with the target and qualification its recipient needs. Distinguish samples without replacement, independent repeated draws, correlated states and weighted observations. A retained seed can support replay; for uncertainty across repetitions, use the joint law of the draws (§4.3). To count repetitions as independent, justify that independence under the generator model.

Check a finite case by deriving or enumerating its output probabilities. A frequency experiment can expose an implementation error, but agreement on a small run does not establish a claimed law for every input.

A changed inclusion rule, target statistic, proposal, random source or stopping rule can invalidate a different part of the construction. Revise that part. Reuse useful samples only with the correction and dependence account that their new use requires.

### CMP.9:5 - Archetypal Grounding

#### CMP.9:5.1 - Keep one uniform record from a stream of unknown length

Store the first record. At record t, use a fresh uniform integer in 1 through t to replace the stored record with probability `1/t`. The guarantee below concerns each fixed input prefix. It also applies conditional on a completed stream when the input and its endpoint are independent of the sampler's random choices.

After t records, the new record has probability `1/t`. Every earlier record had probability `1/(t-1)` before this step and survives with probability `(t-1)/t`, giving `1/t` as well. This establishes the invariant inductively for each fixed prefix. If a sender ends a stream of distinct records A, B immediately after the second record whenever A is retained, and otherwise sends C, every observed stream of length two ends with A retained. Uniformity at a fixed prefix alone cannot establish uniformity conditional on this stopping event. A different stopping policy can preserve uniformity if its effect is accounted for. The procedure needs one record, a counter and one update decision per arrival. Counter and record representation costs remain visible.

For the stream A, A, B, the resulting value is A with probability 2/3 and B with probability 1/3. This is correct uniform sampling of record positions. If the new request is uniform sampling of distinct values, the old invariant answers a different question. One construction keeps a set of already seen values and applies the same update only on a first occurrence. That requires storage for the distinct-value set or another algorithm with its own access and error assumptions.

#### CMP.9:5.2 - Concentrate draws without changing an expectation

The target is the mean of values 0,0,0,4 under the uniform law on four identifiable outcomes, so μ=1. Direct draws have variance 3 per contribution.

To give the nonzero contribution more draws without losing any outcome, mix the uniform draw equally with always selecting the fourth outcome. This gives `q=(1/8,1/8,1/8,5/8)`. The corrected value on outcome 4 is `4*(1/4)/(5/8)=8/5`; the other corrected values are zero. Its expectation is `(5/8)*(8/5)=1`, and its variance is `(5/8)*(8/5)²-1=3/5`. At the same number of independent draws, this construction reduces variance by a factor of five; the proposal and weighting cost decide the actual work benefit.

Using the unweighted sample mean instead has expectation `(5/8)*4=5/2`, the wrong target. Increasing the sample count would concentrate that wrong answer. If the required statistic changes to a different function on the four outcomes, retain the proposal only after recomputing its support, corrections and variation for that function.

#### CMP.9:5.3 - Correct a local walk before using it as a sampler

Sample uniformly from three states connected in a path, `0—1—2`. A walk that chooses an adjacent state uniformly spends stationary probabilities `(1/4,1/2,1/4)`: the middle state has twice as many incident choices. Uniform selection among neighbors does not imply uniform selection among visited states.

Correct a proposed move x to y by accepting it with probability

`min(1, π(y)*q(x|y)/(π(x)*q(y|x)))`,

where π is the target and q the proposal probability. A rejection retains x. For positive target weights on connected states, the probability flow on either direction of an edge becomes the same minimum of the two proposed flows, so detailed balance holds. Normalizing constants cancel in the ratio.

For this uniform target, accept an end-to-middle move with probability 1/2 and a middle-to-end move with probability 1. The transition matrix, in state order 0,1,2, is

```text
1/2  1/2   0
1/2   0   1/2
 0   1/2  1/2
```

Its rows and columns each sum to one, so the uniform law is stationary. The finite chain is connected and has self-transitions, hence converges from any start. Its other eigenvalues are 1/2 and -1/2; for this small matrix, powers give an explicit decreasing transient. For instance, starting at 0 gives `(1/2,1/2,0)` after one step and `(1/2,1/4,1/4)` after two, which is not uniform.

Now change the target weights to `(1,2,1)`. Their normalized law is `(1/4,1/2,1/4)`, which the uncorrected neighbor walk preserves. Starting at 0, however, that walk is at the middle state after every odd step and at an endpoint after every even step. No fixed number of steps from 0 gives the requested single draw. A walk initialized with the target law preserves it at every step.

For this three-state problem there is also an exact readout from the stated start. Independently choose step one or step two with equal probability. Step one gives the middle state. At step two the walk chooses either end with equal probability. The readout therefore gives the three states with probabilities `(1/4,1/2,1/4)`. Reusing observations from one trajectory for an estimate still requires accounting for their dependence.

### CMP.9:6 - Bias-Annotation

A large sample count is an easy proxy for quality. Derive what the available draws give you (§§4.1–4.3). For a sample, compare its law with the target, including any effect of the starting state. For an estimate, check what the contributions average to and how dependence and stopping affect the error (§4.4). In §5 you can follow the derivations for a stream, a weighted estimate and a local walk. A large state space may require stronger analysis or a narrower conclusion.

Randomness here is an algorithmic resource. Whether a physical source or pseudorandom generator adequately supplies it depends on the claim and environment, including adversarial use.

### CMP.9:7 - Conformance Checklist

- The target law or statistic, sampling unit and available access are explicit.
- Random primitives and the transformation, invariant or transition law determine the stated output.
- An estimator includes the needed correction and support condition.
- Bias, variance, dependence and target-model uncertainty are distinguished where they affect use.
- Sample effort and stopping support the stated error claim.
- A changed target or sampling condition has a local consequence for the procedure and its qualification.

### CMP.9:8 - Common Anti-Patterns and How to Avoid Them

| Tempting move | Failure | Useful repair |
| --- | --- | --- |
| Sample a convenient law and average without correction | The sampled mean targets the expectation under that law. Agreement for the chosen quantity needs grounds. | Establish agreement and error for the required estimate or derive a suitable correction. |
| Call repeated rows independent draws | Shared randomness or chain state can preserve dependence. | Model their joint generation and its error consequence. |
| Assume stationary means already equilibrated | The initial transient can remain large. | Establish sufficient mixing or qualify the finite result. |
| Inspect a fixed-n interval until it looks decisive | Its original coverage need not survive optional stopping. | Fix the sample size or use a compatible sequential bound. |
| Treat a uniform draw of records as a uniform draw of entities | On one uniform draw, each entity’s chance is proportional to its record count. | Check that each eligible record identifies one target entity. Keep the draw if every target entity has the same positive count. With unequal positive counts, draw uniformly over groups by entity or divide each entity’s probability among its records. If some entities are missing, obtain coverage or narrow the claim (§4.1). |

### CMP.9:9 - Consequences

An expensive enumeration can be replaced by a controlled random computation, and a sample can be maintained despite limited access or storage. The same derivation exposes a wrong target before more computation reinforces it.

A valid construction can still be inefficient. Support, weight variability, mixing and evaluation cost identify different routes to improvement; they do not all yield to a larger sample count.

### CMP.9:10 - Architectural Rationale

Sampling and estimation share the construction of an output law but return different things. An estimator can correct biased sampling without turning the retained draws into unweighted samples from the target. A transition can preserve a distribution without supplying independent draws. Distinguish these results when using the draws or estimate for learning, search or modeling.

The general method derives probability statements from effective operations. Probability modeling supplies a target where needed; algorithmics supplies how to obtain, transform and use finite draws under resource limits.

### CMP.9:11 - SoTA-Echoing

How can a stream yield a uniform sample without knowing its length? **Adopt** the invariant-based construction in [Vitter, *Random Sampling with a Reservoir*, §2](https://www.cs.umd.edu/~samir/498/vitter.pdf), specialized to one stored record in :5.1. A two-pass method is simpler when counting and revisiting the input are cheap; reservoir updating removes that access requirement. Vitter also derives alternatives that skip records between updates. Changed access costs, weighted sampling or a distinct-entity target reopen the choice.

When useful events are poorly represented by direct draws, **adopt** [Owen's importance-sampling construction, §§9.1–9.3](https://artowen.su.domains/mc/Ch-var-is.pdf), in :4.3 and :5.2: correct the contribution and compare variation together with drawing and weighting cost. Direct sampling remains preferable when a proposed correction costs more than the information it gains or produces unstable weights. A changed integrand, support, normalization or proposal can reverse the selection.

For local state exploration, **adopt** the separation of stationary-law construction and mixing developed in [Levin and Peres, *Markov Chains and Mixing Times*, second edition, chapters 3–4](https://pages.uoregon.edu/dlevin/MARKOV/). Sections :4.2–4.3 and :5.3 retain that distinction instead of treating every random walk as a suitable sampler. Direct draws avoid a transient when available at comparable cost; local transitions are useful when direct generation is expensive and their finite-time behavior is adequate. A changed target, proposal, connectivity or mixing bound reopens that comparison.

When the stopping time follows the observations, **adapt** [Howard, Ramdas, McAuliffe and Sekhon's confidence-sequence framework](https://arxiv.org/abs/1810.08240) in :4.4. A fixed-n bound remains the lighter choice for a fixed-n claim; a simultaneous bound pays extra interval width to retain the claim under repeated inspection. The elementary failure-budget construction gives one transparent implementation, while the paper supplies sharper alternatives under explicit assumptions. Changed dependence, contribution bounds or stopping use requires a new compatible comparison.

### CMP.9:12 - Relations

- **MMP.7:** constructs the law of recorded data when the sampling target comes from observations.
- **C.29.2:** supplies the computational result, access and resource conditions; **MATH.20** supplies bounds used in the probability argument.
- **CMP.7:** uses generated examples or estimated feedback in a learning procedure; **CMP.6** uses stochastic feedback in an update.
- **CMP.3:** supplies storage and recomputation choices; shared draws must retain their dependence when reused.
- **C.29.3:** connects a computational procedure to its physical realization.
- **C.11.DUA:** chooses worthwhile additional sampling or a conditional result at the available effort.

### CMP.9:End

## CMP.10 - Choose a Computational Representation for Its Access and Update Operations

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.10:1 - Problem frame

**Use this when** a computation spends too much effort finding, updating, combining or storing information, and changing its representation could improve those operations. The mathematical objects may already be understood; the missing choice is how to obtain the needed answers from their stored form.

A sequence can be stored directly or through partial aggregates. A graph can be represented by a matrix or by lists of neighbors. The same relation can have very different computational consequences under those choices. Conversely, a compact representation can lose the multiplicity, ordering or state distinction needed after an update.

The result is a representation with effective read and update operations, a meaning-preservation argument, and a cost comparison for the intended workload. The reader needs the object's relevant operations and elementary algorithm analysis.

Keep the existing representation when it serves the work affordably. Choosing what the subject model should describe is a separate task. Here the target distinctions are sufficiently known to ask how different representations support their computation; a discovered missing distinction returns to that formulation.

### CMP.10:2 - Problem

How can a representation be constructed around the operations that matter, so that cheaper access or update retains the information and behavior required by the computation?

An encoding can be reversible yet expensive to query. A small stored summary can answer one question while making a later question impossible. An update can be cheap locally but invalidate a shared aggregate, index or cached interpretation.

### CMP.10:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Read cost and update cost | Precomputed answers accelerate queries but need maintenance when inputs change. |
| Compactness and accessible distinctions | Fewer stored bits can require expensive decoding or discard required identity. |
| Local operations and global invariants | A changed element can affect several summaries or indexes. |
| Initial conversion and repeated use | A better per-operation bound may never repay construction cost. |
| Abstract operation count and realization | Bit growth, memory transfer and output size can dominate a word-operation estimate. |
| Generality and workload fit | A versatile structure can cost more than a simpler one for the actual operation mix. |

### CMP.10:4 - Solution

**Name the operations → choose retained distinctions → construct representation and invariants → derive reads and updates → compare total work → use and revise the choice.**

#### CMP.10:4.1 - Start from the operations and their conditions

List the operations needed by the computation, including their inputs and returned results. Distinguish membership, enumeration, selection by order, aggregation, insertion, deletion and value replacement when their requirements differ. Include whether answers need original identities or only values. For each update, establish what the caller sends, which source data can still be read and whether the operation is promised valid. Having to reject an invalid request can require retaining information a valid update would never use.

Describe the anticipated operation sequence or range of workloads. A fixed dataset with many queries differs from a changing stream. If the mix is unknown, compare alternatives over the plausible range instead of inventing one universal average.

State which resources constrain the work: storage, worst-case response, total running time, memory transfers or communication. Include the required output size; listing k distinct items takes work to produce those k items under an ordinary explicit-output model.

#### CMP.10:4.2 - Choose what the representation must distinguish

Define how a stored state represents the abstract object or the observations required of it. State the invariants that make reads meaningful. A sorted array needs an order invariant; an aggregate tree needs each stored aggregate to agree with the segment it represents.

Suppose several source states leave the implementation with the same information. For exact observations they must agree on each required answer, now and after every common sequence of valid operations giving the implementation the same inputs. When availability itself must be reported, that too is an observation. If any of several answers will do, the one returned must work for the entire group (CMP.11 §4.2), and leave the implementation able to continue. For a deliberate approximation use the qualified answer relation in CMP.8.

Keep consequential identity, multiplicity and ordering. A set removes duplicates; a sequence retains positions. A zero numeric value need not mean an absent relation. An object reference and a copied value respond differently to later mutation.

#### CMP.10:4.3 - Construct operations from the representation's structure

Start with a direct implementation. Follow a costly or time-critical operation through the data it examines and changes. Which work recurs across queries? When the same test repeatedly selects a few records from many, group records by the key used in that test and choose a way to reach each group. In a sorted array, comparison with the middle key lets binary search exclude one side at a time. Grouping by source vertex makes outgoing edges accessible together.

When many queries combine overlapping parts, look for partial results they could share. Choose pieces from which each query can be assembled. Mark the pieces affected by a single update. If each read visits too many pieces, store larger combinations. If each change invalidates too many combinations, split them or organize them in a hierarchy. Derive the join and any extra information it needs as in CMP.2 §4.3. Discard the proposal if no affordable assembly and maintenance procedure results.

**Which operations on summaries suffice?** An associative operation permits regrouping in the original order. Changing the order needs a separate justification. An identity can represent an empty piece. To remove a known prefix aggregate `p` from a total `p · r`, hold both observations fixed. Must the required remainder `r` be the same on every attainable pair? If so, derive and cost the operation that recovers it. Left cancellation gives uniqueness. With associativity and an identity, a computable left inverse of `p` lets you recover `r` by applying that inverse on the left. If the observations allow incompatible remainders, use other data or combine pieces of the requested range directly.

**Derive the update.** Write the meaning of each stored field on the changed source. Substitute the update into that expression. Reuse unchanged terms and look for terms available in the old state, the message or an allowed lookup. If one is missing, retain or reconstruct it and derive the update for that extra information too. Continue until you can initialize and maintain every field, including shared indexes, or change the design. If you postpone repairs, show how to recognize stale data and restore the needed result before use. Include that work in the cost of the operation that performs it (CMP.3 §§4.4–4.5).

**What comes with the change?** Look for the first update that might undo a conclusion you have stored. What fact would tell you whether to reverse it? If the update supplies that fact, derive the new answer from it and what you keep. If it only names the item that changed, ask where the old contribution will come from. Try keeping just enough to retrieve or reconstruct it. If you can also change the update operation, design both sides together. Compare the cost of obtaining and sending that information with the cost of keeping it or reading the source again. See §5.3 for how changing what a deletion tells you changes the storage bound, and what you can store to meet the bound for valid deletions by known ID.

To test a proposed saving, take two possible inputs that you plan to store alike. Can a sequence of identical update messages, valid for both and with the same replies from any available lookups, force different answers? If so, distinguish them in storage or obtain further information. CMP.11:4.2–4.3 uses a family of such conflicts to bound storage. Suppose any of finitely many states can be the known start. There is a finite list of named deterministic operations. If **only their names** arrive thereafter, MATH.2 §4.3.1 constructs the coarsest grouping preserving exact answers and the availability of each operation at every step. A later observation can let you store less. For a finite table of inputs, later reports and required answers, C.29.1 §4.4 derives what a single saved message must distinguish when neither the message nor your actions affect the report or the required answer.

**Check the whole operation.** Show how initialization or conversion creates a valid representation. From any such state and an admitted operation, follow the concrete steps. Check the result sent to the caller, the effect on the represented object, what must stay unchanged and the invariant for the next operation. This step, repeated by induction, covers any finite sequence (CMP.16 §§4.4–4.5). If clients can change shared data outside these operations, include those changes or control that access.

#### CMP.10:4.4 - Count the complete computation under an explicit cost model

Compare construction and conversion, the intended reads and updates, reconstruction or output, and peak storage. A useful first comparison is `construction cost + sum of operation costs` for the workload. Count how often the procedure accesses each part of the data, including what it rereads after a pause or return. Keep several resource dimensions separate when no accepted trade-off combines them.

State what one elementary operation costs. Arithmetic on a bounded machine word can be treated as constant in an appropriate model; multiplying or comparing integers whose encoded lengths grow needs the corresponding bit cost. A symbolic expression that shares subexpressions can be small while its fully expanded output is large.

Include growth and rebuilding. With an initially empty array of capacity one, doubling capacity on overflow copies `1 + 2 + 4 + …` elements up to the last old capacity. For `n > 0` appends that sum is less than `2n`. With constant-cost moves, copying adds constant amortized work per append. One append can still copy the entire old array. A latency limit can favor incremental rebuilding or another representation. Count both arrays while they coexist.

If transfers dominate, follow accesses in order. Group addresses into blocks, state which blocks can remain in memory and count a transfer when a required block is missing. Include writing changed blocks back when the model charges it. In a cold sequential scan of `N` contiguous words with `B` words per block, alignment can add at most one block to `ceil(N/B)`. Scattered reads can each need a transfer. Use measurements on the relevant implementation when the comparison depends on costs the model leaves open.

Include invalidation and synchronization when shared updates are part of the workload. An operation that is correct in sequential use does not acquire a concurrent guarantee merely because its representation is shared.

#### CMP.10:4.5 - Compare alternatives at the receiving use

If the present representation already meets the need and no further comparison is required, keep it. Otherwise include the simplest credible design among the options. Compare raw storage with a precomputed index, full retention with reconstruction, or a compact representation with an expanded one according to the workload. First check hard limits, including peak space during conversion and deadlines for individual operations, even rare ones.

Require preservation of the needed answers before treating reduced cost as improvement. For a deliberate approximation, retain its qualified result and the loss it buys. Use the existing characterization, Pareto and improvement methods when choices trade storage, latency, update work and precision.

For one cost measure, subtract each proposed operation's cost from the old cost on the **same** sequence. Add the differences, including any extra maintenance or recovery. Convert for a net saving when the sum exceeds the extra setup cost and the risks are acceptable. If each query saves `s > 0`, each update adds `u` and setup adds `C`, then `q` queries and `r` updates save work when `q·s > C + r·u`. For variable costs use the individual differences or justified bounds on the total. Two upper bounds alone need not rank actual costs. If the decision changes within the plausible workload, give the conditions for each choice.

#### CMP.10:4.6 - Return a usable representation and reopen it locally

Return the structure, its meaningful state, read and update procedures, and the resource consequence that motivated the change. Explain why updates maintain the invariant. Trace a change through to the next read to help a reader see where the invariant matters.

Reconsider the choice when the query mix, update pattern, output identity, data magnitude or physical access cost changes. Preserve the abstract object and valid algorithms where they remain applicable. A newly required distinction that the old representation discarded may require returning to the source data, not merely rebuilding an index from the insufficient summary.

### CMP.10:5 - Archetypal Grounding

#### CMP.10:5.1 - Design stored aggregates for mixed queries and updates

Keep `n > 0` integers. Replace the element at position `i` (counting from 1), or find the sum of the first `k` elements for `0 ≤ k ≤ n`. Assume that word operations have constant cost and the values, intermediate sums and differences all fit. A raw array takes one write per replacement. A scan from zero uses `k` additions per query. Store all prefix sums instead, including zero for the empty prefix. Each query now takes one lookup. A change at `i` adds the difference between new and old values to each of the `n−i+1` affected sums. Retrieve the old value from the raw array or two consecutive prefixes before changing them.

For a workload, compare the sum of the query lengths with the sum of the affected suffix lengths plus the initial build, accounting for the different costs per step and per operation. Even frequent updates can be cheap near the end. Short prefixes can make scans cheap. For a single fixed prefix, keep just its sum alongside the array and adjust it only when a replacement falls within it.

If long scans and long repairs both matter, try a hierarchy of sums. A prefix that ends in the right half can use the sum of the entire left half at once. To repeat this shortcut on smaller segments, take the smallest power of two `p ≥ n` and append `p−n` zeros. Split each segment with more than one element into two equal halves until each leaf holds one value. In this balanced binary tree over consecutive segments, work up from the leaves, storing the sum of the two child values at each internal node. The `p` leaves and `p−1` internal nodes give fewer than `4n` nodes because `p < 2n`. Building the sums takes `p−1` additions, hence `O(n)` work.

To replace an element, change its leaf and recompute every ancestor from its two children. To query a prefix, use a fully included segment's stored sum. Ignore an excluded segment. At a partially included segment descend into its children. Only the boundary path is partially included, so at most a constant number of nodes per level are visited. Both operations take `O(1+log n)` additions/accesses, with integer bit costs counted separately.

For `[3,1,4,2]`, the two half sums are 4 and 6 and the root is 10. The prefix of length three combines the left half's 4 and the third leaf's 4, returning 8. Replace the second value by 5. Its leaf becomes 5, the left sum 8 and the root 14. The same query now returns 12.

If updates disappear and many long queries remain, the prefix array may be preferable. Now change the aggregation to concatenation. For leaves A,B,C,D, the prefix of length three must be ABC. Regrouping into AB and C is valid, but reversing them gives CAB. Copying growing strings changes the cost of a join.

To recover a range from two prefixes, remove the known initial string from the longer one by its length. This works without a group inverse. For maxima, both `[5,1]` and `[5,3]` give 5 for the first prefix and 5 for the whole. The second elements differ. Here the two prefix maxima cannot answer the range query. Build the tree with the requested operation and combine the pieces covering the range in order. Omit padding from the query or pad with an identity for that operation. Zero could change a negative maximum.

#### CMP.10:5.2 - Choose graph access by the question, retaining edge meaning

For a simple directed graph with n indexed vertices and m edges, a Boolean adjacency matrix supports a membership test by one entry lookup. Enumerating a vertex's outgoing neighbors scans n entries. An adjacency list stores one entry per outgoing edge. Enumerating those edges scans the list, and a membership test on a plain list can require the same scan. The matrix reserves `n²` entries. Lists with one head per vertex require `O(n+m)` space in words.

Count the work of finding `u→v` both for membership tests and for deletion. If that search is costly or time-critical, consider a hash index on the outgoing edges of `u`, keyed by destination. Use the hash to narrow the search and compare the destination keys to resolve collisions (CMP.3 §4.2). Compare the search costs with and without the index. Include the space and work to build and maintain it (§4.5).

Mark each vertex on discovery and scan its outgoing neighbors once. In depth-first search, save the next position before descending and resume there on return. Restarting the scan can reread a long prefix for every child. A single pass over each adjacency list reads at most `n` heads and `m` edge entries, giving `O(n+m)` accesses. A single pass over each corresponding matrix row reads `n` entries per reached vertex, up to `n²` in all. Both counts exclude construction and output. Repeated pair-membership questions on a dense graph can favor the matrix.

Now allow parallel edges. One bit per pair still answers a presence query. Delete one edge of a given pair. The bit alone cannot tell whether another remains. A count per pair suffices if each deletion is valid and supplies the endpoints. To delete by edge ID, recover its endpoints. To enumerate the edges or find the next cheapest after removing the cheapest, keep or recover the individual data those operations require.

Weights raise another question. If zero is used both for an absent edge and for an existing zero-weight edge, those two states become indistinguishable. For edges `0→1` with weight 0, `1→2` with weight 2 and `0→2` with weight 5, treating zero as absence deletes a path of cost 2 and leaves the apparent direct cost 5. Repair the representation with a separate presence indication or an absent value outside the admitted weights. Changing the shortest-path algorithm cannot recover an edge already discarded by its input representation.

#### CMP.10:5.3 - What a deletion has to tell you

**Example of deriving storage from a possible reversal.** We want the list of all methods that work on every task currently in a collection. A row records which methods work on one task. Rows can be added or removed without changing any other row. We require the exact list, receive valid updates and cannot reread the source or consult an earlier output.

With additions alone, start with every method and cross out those that fail each new task. Adding a row cannot bring a method back. With deletions, ask what would put a method back on the list. Removing its **last** failing task would. This gives two different designs.

* When deletion supplies the old row, keep a count for each method of the active tasks it fails. Increment on adding a row the method fails, decrement on removing one. A zero count means the method qualifies. With at most `n` active tasks and `m` methods, fixed-width binary counters take `m · ceil(log₂(n+1))` bits. Someone must be able to supply that old row. Count that work and the transfer as well as our storage.
* When deletion supplies only the task ID, ask which tasks could account for a count of one. With a single known task the count identifies the failure. With two active tasks A and B, the method could fail just A or just B. Deleting A brings it back only in the first case. To bound the required storage, let the initial `n` tasks and `m` methods have known names, and let any yes/no table be possible. Take two different tables. Keep one row on which they differ and delete all other tasks by ID in the same order. The remaining list reveals that row, so it must differ between the two tables. This works for any pair of different tables. Even before the first deletion a fixed-length store needs at least `n · m` bits to distinguish the `2^(n·m)` tables.

Why can the counters take less space than this bound? With old rows supplied, deleting the same IDs from different tables may deliver different messages. Those messages can restore distinctions omitted from the counters.

Suppose additions can introduce new IDs, each active task has a distinct ID and a deletion gives only the ID used when adding that task. One option is to keep a dictionary of active rows keyed by ID. On addition, insert the row and update the failure counts. On deletion, look up the row and use it to update the counts before removing it. Include the dictionary's storage, lookup and update costs in the comparison.

**Meet the bound for fixed IDs.** Give each of the `n` possible names one `m`-bit row. On deletion write an all-yes row. On addition write the supplied row. Return the columns containing only yes. An inactive name imposes no restriction, exactly the effect of all yes. The stored table takes `n · m` bits with known positions. A read can inspect `n · m` entries. For frequent reads, maintain failure counts as well, using the stored row before overwriting it.

**What if the store must reject an invalid deletion?** Now an absent task and an active all-yes task must be distinguished. For each known name there are `2^m` possible active rows and one absent state. If every configuration is allowed, all `(2^m+1)^n` configurations must be distinguishable. A deletion request tests presence wherever the active sets differ. With identical active sets, delete all but a differing active row as before. Adding a presence bit to each stored row gives one simple implementation. Asking for only one usable method, limiting the possible tables or allowing another source lookup changes the argument.

**Return to the design choice.** Identify the update that can reverse the answer, derive the information it needs, then decide where that information will still be available. Charging both ends of the update can reverse a preference suggested by local storage alone.

### CMP.10:6 - Bias-Annotation

Derive the structure from what the computation must read and what each update supplies. Even a deletion can require different stored information when it names only the item to remove. The costs here assume sequential computation. Establish the corresponding costs for other realizations.

### CMP.10:7 - Conformance Checklist

- Required reads, update messages, validation duties, output identity and workload conditions are stated.
- Stored states have an interpretation and the invariants needed by those operations.
- Reads and updates are effective and preserve the required distinctions.
- Cost includes construction, maintenance, recovery, output, peak storage and consequential growth. An amortized bound covers the stated sequence. Check individual deadlines separately.
- Keeping the present representation settles the request, or the choice follows from comparing credible designs on the same workload, including the simplest one that could serve it.
- A changed operation or lost distinction leads to a specific reconstruction or source-return step.

### CMP.10:8 - Common Anti-Patterns and How to Avoid Them

| Tempting move | Failure | Useful repair |
| --- | --- | --- |
| Choose the smallest encoding | Decoding or updates dominate the computation. | Compare the required operations including conversion. |
| Treat all integers as constant-cost values | Operand lengths grow beyond the cost model. | Count bit operations or bound the admitted magnitudes. |
| Update only the changed leaf | Dependent aggregates or indexes retain obsolete answers. | Restore the affected invariants or mark invalid data and repair before use. |
| Reorder associative aggregates | Associativity alone does not permit exchanging operands. | Preserve order or establish commutativity for this operation. |
| Encode absence and a value such as zero alike without checking later operations | A read, update or validity test may require different answers. | Keep a way to distinguish the cases whenever an operation needs it. Otherwise the shared encoding can suffice. |

### CMP.10:9 - Consequences

Algorithmic cost becomes changeable through a deliberate representation choice. A reader can replace an expensive access pattern, expose hidden maintenance or decoding work, and retain the original computational meaning through the change.

The best choice can vary with workload and realization. A new operation can reveal that a previously adequate summary is insufficient, so check whether the richer source is still available and what to retain for the new operation. To see whether a different answer would serve, follow it through the recipient’s next operation (CMP.11 §4.5). Ask the recipient about any unresolved use. Obtain agreement from those entitled to change the commission before changing it.

### CMP.10:10 - Architectural Rationale

A computational representation is useful through what its operations obtain. Reversible encoding, mathematical equivalence and fast access are distinct properties; none implies all the others. Invariants connect them by explaining how stored states support the required observations and updates.

The method therefore places operation design and resource comparison together. It uses mathematical preservation and general portfolio comparison while retaining algorithmic responsibilities for effective conversion, access, maintenance and output.

### CMP.10:11 - SoTA-Echoing

Which representation serves a required mix of operations? Adopt the interface-to-implementation comparison in Morin's [*Open Data Structures*, chapters 2](https://opendatastructures.org/newhtml/ods/latex/arrays.html) and [12](https://opendatastructures.org/newhtml/ods/latex/graphs.html) for §§4.1–4.5 and §5.2. Compare the operations on an array or matrix with those needed to build and use an additional index. Savings on queries can be outweighed by storage and maintenance costs. Section 5.1 derives a balanced aggregate construction with those obligations. A changed query/update mix or required identity reopens the comparison.

[Cornell's account of abstraction functions and representation invariants](https://www.cs.cornell.edu/courses/cs3110/2009fa/Lectures/lec08.html) compares an operation on stored data with its intended abstract effect. Use that comparison in §§4.2–4.3. For the tree in §5.1, the [AtCoder Library segment tree](https://atcoder.github.io/ac-library/production/document_en/segtree.html) specifies an associative operation with identity and states the cost assumption on each combination. Check that assumption again if the summaries grow.

When memory transfers dominate, adapt the external-memory and cache-oblivious analysis developed in [Demaine's survey](https://erikdemaine.org/papers/BRICS2002/paper.pdf#page=7) to §4.4. Its competing cost model exposes a limit of equal-cost memory accesses. A blocked or recursive layout can reduce transfers while adding construction complexity. Choose it only when that saving matters for the receiving work. Use the survey for the transfer model. A ranking on current hardware needs its own grounds. A changed memory hierarchy, data layout or measured bottleneck can reverse the practical selection without invalidating the abstract operation argument.

For §4.3 adapt [Liu, *Efficiency by Incrementalization*](https://www3.cs.stonybrook.edu/~liu/papers/IncEff-HOSC00.pdf) on deriving a new result from an earlier computation and the change to its input. [*Making aggregate views self-maintainable*](https://www.sciencedirect.com/science/article/abs/pii/S0169023X99000166) asks what auxiliary information lets an update proceed without consulting the source. Include the cost of updating those auxiliary results as well. Section 5.3 works out what changes when a deletion carries different information. The memory bound follows from the stated input family and allowed deletions.

### CMP.10:12 - Relations

- **C.29.2:** supplies computational formulation and the elementary resource model.
- **MATH.2, MATH.17 and MATH.18:** supply identification under operations, operations as objects and preservation through interpretation.
- **CMP.2 and CMP.3:** construct recursive operations and shared intermediate results.
- **CMP.8:** supplies a controlled approximation when the representation intentionally loses information.
- **C.29.3:** establishes relevant physical realization conditions.
- **C.11.DUA and the general characterization, Pareto and improvement methods:** compare the useful effect of conversion, measurement and further optimization.

### CMP.10:End

## CMP.11 - Derive a Computational Lower Bound from Indistinguishable Inputs

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.11:1 - Problem frame

**Use this when** attempts to accelerate a computation leave a question about what any algorithm could achieve with the available observations. State what an input may be and what output the recipient will accept. A useful limit follows when a procedure can still see the same query replies on inputs for which no one answer works.

The gain is a lower bound tied to an explicit computational model, or a concrete change of access or requested answer that escapes that bound. This can stop fruitless optimization, reveal a needed index or observation, and separate an intrinsic restriction of the chosen model from a poor implementation.

The reader needs to follow the input family, allowed observations and the demanded answer. Counting, elementary probability or a mathematical adversary argument is used according to the branch. The adversary is a proof construction: it keeps several inputs consistent with what an algorithm has learned.

Use a known applicable bound directly when no new argument is needed. Timing one program establishes its performance, not a lower bound for every program. Undecidability through an effective reduction uses CMP.1; physical energy or transport limits use their physical formulation. The present method establishes computational information requirements under specified access.

### CMP.11:2 - Problem

How can one establish a minimum amount of computational work without enumerating every possible algorithm, and use the result without extending it beyond the model that made the proof valid?

An algorithm can make adaptive choices, preprocess data, exploit a promise or use randomization. A proof that ignores an allowed operation can forbid a working procedure. A lower bound valid for a comparison model can disappear when keys have an accessible integer encoding.

### CMP.11:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Universal algorithm claim and bounded model | The proof must cover every admitted procedure without claiming more access restrictions than the task has. |
| Adaptive queries and remaining alternatives | Later queries depend on earlier answers, so the argument must survive that choice. |
| Strong answer and affordable observation | Exact identification can cost more than approximation or a promise-restricted decision. |
| Worst-case and expected cost | A hard input for each deterministic rule need not be one hard input distribution for randomization. |
| Preprocessing and online response | A cheap query can hide information acquired earlier. |
| Usefulness and scope of a lower bound | A bound can settle what is impossible under given assumptions while leaving other models or guarantees open. Which demand does it rule out? |

### CMP.11:4 - Solution

**Fix access and answer → construct indistinguishable alternatives → bound how fast observations separate them → respect the cost and error quantifiers → state the limit → change the assumption that constrains the work.**

#### CMP.11:4.1 - State the computational model and the claimed quantity

Specify the admitted inputs, promised structure, allowed queries or operations, prior information and required output. Count what the claim concerns: number of input probes, comparisons, transmitted bits, retained states, total time or another defined resource.

Include preprocessing and advice where they depend on the input. If preprocessing builds an index, distinguish its cost from a subsequent query's cost. An operation that reveals an entire vector is different from one that reads one bit, even if both are written as one function call.

State whether the bound concerns worst-case or expected cost, deterministic or randomized computation, and exact or error-tolerant answers. For randomization, say whether the error guarantee holds on every input and which randomness is available. These quantifiers determine the argument.

Distinguish three promises about the number of observations. Will the new procedure use fewer on average? Will it lower the largest count? Will it save observations on some inputs without using more on **any** input? For the last question, start with what the current procedure uses on each input ([MMP.8:4.3](https://fpf.tools/MMP.8:4.3)).

#### CMP.11:4.2 - Construct alternatives that the available observations have not separated

A transcript is the sequence of replies, messages and observations available to the procedure at its next choice. Consider the admitted inputs consistent with that transcript. For an exact value, two such inputs with different values prevent a deterministic procedure from returning a correct value on both. For a choice among several acceptable outputs, a single output returned at this point must be acceptable on every input still possible.

Construct those alternatives rather than simply counting unknown data. For a bit query, place a decisive difference at an unread position. For a comparison algorithm, retain different orders compatible with the observed comparisons. For a communication or streaming algorithm, find different earlier inputs that lead to the same message or stored state but require different outputs after one common continuation.

For a guaranteed choice, take the intersection of the acceptable output sets for the entire group of possible inputs. Suppose three devices accept formats {A,B}, {B,C} and {A,C} respectively, and the available replies leave all three devices possible. Every pair accepts a common file format. No format works for all three. A timely reply that separates the third device from the first two suffices for this choice. Send B in the first group and A for the third. A device identification is unnecessary. If risk is allowed, use its specified error criterion and probability assumptions.

An unused reply pattern entails no obligation to return an answer for the stated input family. If it actually arrives, check how the reply was read and whether the input promise holds. For a current reachable transcript, an available common output can finish the task. To deliver an algorithm for the entire family, give one procedure that reaches a decision on every admitted input within the promised budget. Before it stops it may request another permitted observation. Whenever it stops, the output must work for every input compatible with the transcript at that stopping point. Its existence as a permissible value on each input alone gives no running-time or computability result.

#### CMP.11:4.3 - Turn indistinguishability into a resource bound

Use the form that fits the access:

- **Adversary:** for every allowed deterministic query strategy limited to the proposed budget, exhibit a reachable stopping point, or follow its queries until it uses up the budget, with no common acceptable output for the remaining inputs. Two inputs requiring different exact values are sufficient. Failure of a particular querying strategy establishes a limit for that strategy.
- **Counting:** for inputs with the same initial information, a deterministic procedure making at most q observations with at most b replies each has at most `b^q` completed transcripts. If N of those inputs need mutually different answers and `b ≥ 2`, then `q ≥ log_b N`.
- **State or message collision:** with fewer than N distinguishable retained states or messages, two of N necessary input classes collide. A shared continuation then forces an error.

Establish that each constructed transcript is consistent with at least one admitted input. An adversary that combines incompatible answers proves nothing about the admitted inputs. What could one reply sequence settle? Among N inputs with the same starting information, suppose each answer is acceptable on at most k of them, with k positive. A deterministic procedure with the same starting information gives the same answer after the same replies. One completed sequence can therefore serve at most k inputs. To answer correctly on all N, the procedure must reach at least N/k different completed sequences, rounded up. To find such a k for a small finite table, count the inputs accepting each answer and take the largest count. This argument can work even when every pair of inputs shares an answer (§4.2). If no answer is acceptable on some input, the specification itself cannot be met.

When an algorithm already provides an upper bound in the same model, compare the two. Matching orders of growth can establish asymptotic optimality for that model. A gap locates remaining room for a better construction or a stronger argument; it is not itself proof that the current algorithm is improvable.

**Can I save a question on one input without asking more on another?** Suppose you need to identify exactly which of a finite set of inputs you have. The procedure is deterministic. Each test gives a reliable yes or no, determined by the input and the tests performed so far.

First group the inputs by what you already know when you start counting. Work within one group at a time. From then on, the only clues you get are the replies to the tests you count. Count each test once.

Give each input a limit on the number of questions. To try to improve on a procedure, start with its actual counts. Lower one positive count by one and leave the others unchanged. Can any procedure meet all these limits? If this fails, restore the old counts and try lowering another. Any improvement that saves questions somewhere without costing more elsewhere will meet at least one of these sets of limits.

**Why does stopping early matter?** Imagine all strings of yes/no replies as long as the largest limit. If a procedure that meets the limits stops after d replies, every string with that beginning leads to the same answer. No other input in the group can use any of those strings. Stopping there takes up a fraction `1/2^d` of all the strings. To finish within k questions on a given input, allow at least `1/2^k` for it. If these fractions add up to more than one, no choice of yes/no questions can meet the limits. This is the binary Kraft inequality applied to the limits.

When the fractions for the old counts already sum to one, **saving a question on any one input means asking at least one more on another**. You can see this directly when, at every question the old procedure asks, both replies are still possible among the inputs that fit all earlier replies. Follow any string until the procedure stops. Each successive reply still fits some input, so the completed sequences account for every string. If instead a reply was predictable, check whether you can omit that test. Performing it might still make a later observation possible.

**Derive questions from the limits.** If you can test membership in any subset in one question and the fractions sum to at most one, you can construct a procedure. Take the inputs in order of increasing limit. For each input, assign a string of k bits, where k is its limit. Choose one that starts with none of the strings already assigned. Each earlier assignment excludes a whole number of k-bit strings, and the remaining fraction is at least `1/2^k`, so at least one string is still free. For each bit position in turn, ask whether the unknown input belongs to the group with a 1 in that position. Keep the matching group and repeat until only one input remains.

**Can the performer make those observations?** With a restricted choice of tests, work out what each test would leave to do. Each reply has half the strings available when you ask a question. Add the fractions for the inputs giving that reply. If either sum exceeds one half, try a different test.

For a test that fits, reduce each remaining limit by one. Repeat the check separately for each possible reply, using the tests available after that reply. Stop when only one input remains. If a limit reaches zero with two or more inputs still possible, or no test works, go back and try another choice. Estimate the work across the tree and peak storage. Even finite branching and depth can make construction prohibitive. To rule out all procedures cover every allowed choice, by a general bound where possible. To devise a new test, find where the available choices fail. Which groups would fit on each side there? Check how you could finish in each group (§5.4).

#### CMP.11:4.4 - Handle randomization and average cost with their own argument

Fixing random choices gives a deterministic procedure, but its hard input may depend on those choices. That alone does not establish a bounded-error randomized lower bound on a fixed input.

One route chooses a distribution on inputs before the random choices. If every deterministic procedure within the allowed budget has error greater than δ under that distribution, averaging gives the same obstruction for any mixture of them. A randomized algorithm with error at most δ on every input would contradict it. Use the matching cost convention; a worst-case budget argument does not automatically establish a claim about expected budgets.

Couple two terminating runs on different inputs using the same random choices. Until observations differ, a procedure with access only through these observations makes the same choices in both runs. If the allowed answers are disjoint, on every run with identical observations at least one answer is wrong. The probability of seeing no difference is therefore at most the sum of the two error probabilities. This gives the probability of distinguishing the inputs that the access budget must allow. Apply the requirement to every competing input against one fixed input. Charge each query for the alternatives it can distinguish (§5.1). Overlapping observation laws can require a statistical bound.

Keep quantum queries or stronger observation primitives outside a classical-query conclusion unless the proof covers them. Their admissibility is a model choice, not an implementation detail that can be ignored.

#### CMP.11:4.5 - Return the limit with a useful continuation

State the bound, input family, access, error and cost conditions together. Indicate whether it rules out the requested budget, establishes optimality within an order, or leaves a gap.

Which premise forces the bound? If it rests on inputs that the procedure cannot tell apart, keep those inputs. For an exact value, trace the difference in values to the input facts that determine them. If each input admits a choice but no output works throughout, trace each candidate’s failure to an input that excludes it (§4.2). Look for a stage that can still inspect those facts. Try retaining their contribution there, changing the representation or supplying a further observation. To consider a different form of answer, follow the distinctions the procedure misses into the recipient’s work. Try reporting only what they use, such as whether a value exceeds a threshold. Check the proposed answer against that use and any limits on error. To guarantee a correct reply at that point, one answer must serve throughout the group. Before adopting a change to the agreed task, obtain the consent of those entitled to change it. For a limit on what one step can reveal, derive the split a stronger test would have to make (§4.3). [Connect a reachable intermediate result to a way of finishing](https://fpf.tools/C.39.INV:4.4.1) with the proposed change. Justify any restriction on inputs or relaxation of accuracy or error probability. Account for preparation, storage and access under the new cost model. Losing the old argument for a bound leaves the attainable cost open.

A sufficient lower bound can settle the question or justify changing the task. Supply any further argument the task requires. For an optional tighter bound or an extra observation, weigh what it could change in the conclusion or the design against its cost (C.11.DUA §4.2).

### CMP.11:5 - Archetypal Grounding

#### CMP.11:5.1 - Determine whether any bit is one

An unknown n-bit input is accessed one bit at a time. Return whether it contains a one. For a deterministic always-correct algorithm, answer zero to every query. Before all n distinct positions have been read, both the all-zero input and an input with a one at an unread position remain possible. Their correct answers differ. Therefore some input requires n queries. A complete scan attains that bound.

Allow a randomized algorithm that uses at most q queries on every run and errs with probability at most `δ<1/2` on every input. Couple its runs on the all-zero input and on the input with just position j set to one, using the same random choices. Unless the zero-input run queries j, both runs have the same transcript and output. Let `p_j` be the probability it queries j on the zero input. Consequently,

`P(output 1 on singleton j) ≤ P(output 1 on zeros)+p_j ≤ δ+p_j`.

Correctness on the singleton requires the left side to be at least `1-δ`, so `p_j≥1-2δ`. Summing over j gives

`q ≥ sum_j p_j ≥ n*(1-2δ)`.

For `δ=1/3`, this gives `q≥n/3`. It applies to the maximum number of queries per run.

Now change the promise: either all bits are zero or at least half are one. Query k independently chosen uniform positions, returning one if any query finds it. On a nonzero promised input, the probability of missing every one is at most `2^-k`; zero inputs always receive the correct answer. For `0<δ<1/2`, choosing `k=ceil(log2(1/δ))` therefore achieves the error requirement independently of n, subject to generating and accessing those positions. For n>2, the singleton inputs used in the earlier bound are excluded. This explains why the new algorithm escapes that growth in cost.

#### CMP.11:5.2 - Bound comparison sorting and identify its escape

Sort n distinct opaque keys, with their order available only through pairwise comparisons. A comparison has two possible outcomes. The `n!` possible input orders require different output permutations, so a correct decision tree needs at least `n!` leaves. A binary tree of height q has at most `2^q` leaves. Thus the worst case needs at least `ceil(log2(n!))` comparisons, which grows as `Ω(n log n)`.

This bound is about comparison sorting. If each key is an integer in `0..K-1` and direct array indexing is an allowed elementary operation, count occurrences in K counters and emit keys in index order. That construction uses `O(n+K)` counter/access operations and corresponding output work. It escapes the comparison bound by observing the encoding through indexing. Large K, long integers or a requirement to preserve distinct record identity can change its storage and reconstruction costs.

A practical consequence is to compare representations and access before spending effort trying to make an ordinary comparison procedure sort arbitrary distinct keys in fewer than order `n log n` comparisons. If comparisons themselves are expensive, a matching comparison count still leaves their internal cost to reduce.

#### CMP.11:5.3 - Expose information hidden in a message

One agent has an n-bit string x and sends one fixed-length binary message to another agent holding y. The receiver must decide whether x=y with no error. If two different strings x and x' produce the same message, take the common receiver input y=x. The receiver sees identical information in both cases but must answer differently. All `2^n` strings therefore need distinct messages, requiring at least n bits. Sending x achieves it.

If a one-sided error is allowed, fix the two inputs independently of the public random choices. In each of k rounds the agents share a fresh uniform n-bit mask with independent fair bits. The sender transmits the parity of x on the selected positions. The receiver compares it with the parity of y on those positions. A mismatch certifies inequality. For a fixed unequal pair, condition on all mask bits except one where the strings differ. The remaining fair bit makes the parities agree with probability 1/2. Equal strings always pass. An unequal pair passes all k independent rounds with probability `2^-k`. This protocol uses k message bits, kn shared random bits and local parity computations. If inputs may be chosen after seeing the masks, the per-pair bound no longer follows. If sending x itself fits the budget, the agents can obtain an exact answer without random choices.

#### CMP.11:5.4 - Improve the worst case or protect each case?

For example, exactly one of four records A, B, C and D has changed. The task is to identify it. The initial report leaves all four possible. A query checks one record for change. Check A, then B, then C, stopping at the first yes. Three negative replies identify D. The counts by changed record are `1, 2, 3, 3`.

Can we save a query on any record without spending an extra query on another? The fractions in §4.3 add up to `1/2 + 1/4 + 1/8 + 1/8 = 1`. Even unrestricted yes/no queries cannot deliver that improvement.

Now aim to finish in two queries for every record. The four fractions are each `1/4`. Every possible first check of a single record leaves three records after a no. Their combined `3/4` exceeds the half available. This tells us what to build. A first query must separate two pairs. If a change index can report whether either A or B changed, check A after a yes and C after a no. All counts become two. The worst count falls from three to two, but A now takes two queries instead of one.

Suppose instead that the initial report already tells you which pair contains the changed record. Now one query suffices within each pair. Count the work of preparing that report when comparing total costs. For a claim about time saved, include the time spent maintaining the index and answering each kind of query (§4.1).

### CMP.11:6 - Bias-Annotation

**Which restriction did the proof use?** Change it and try constructing a procedure with the new access. Match the model’s inputs and permitted operations to the subject and the means available. In a service, trace what its device can read in one operation, including any index it has already built. For a time bound, find which steps must run in sequence or how many can run at once. Add lower bounds on the durations of successive steps that cannot overlap. If at most k steps can run at once, with k positive, dividing a lower bound on total processing time by k also gives a lower bound on elapsed time.

### CMP.11:7 - Conformance Checklist

- Inputs, promises, observations, preprocessing and required outputs are specified.
- Specify the cost and error guarantees, including what is bounded on every run and what is averaged over a stated distribution. Distinguish a common observation limit from a separate limit for each input.
- For a deterministic query lower bound, cover **every** allowed strategy. At a reachable stop or when the query budget is exhausted, exhibit compatible inputs with no common valid answer. A counting argument can also show that too few complete transcripts are possible to separate the required answers. For randomised claims bound the probability of error under the stated resources. Computing or writing a known answer can have a separate cost.
- The adversary, counting or collision argument covers adaptive behavior allowed by the model.
- Randomized claims use an argument valid for randomization and the stated cost convention.
- The conclusion names both its restriction and a useful continuation or unresolved gap.

### CMP.11:8 - Common Anti-Patterns and How to Avoid Them

| Question | Risk | Useful repair |
| --- | --- | --- |
| Does one slow implementation establish a lower bound for all algorithms? | Another algorithm may avoid its work. | Fix the cost measure and proposed worst-case bound. For each admitted correct procedure, show that some input requires at least that cost. For a deterministic guarantee, try varying unseen inputs while keeping a possible history of observations fixed. Can you rule out a common answer until the bound is reached (§§4.1–4.3)? |
| Can we just count inputs or check that each pair has an answer in common? | Several inputs may share an output, and different pairs may rely on different outputs. | Test whether the whole group can accept one answer. Use counting when the required outputs really are distinct. |
| Can an adversary give replies that rule out every admissible input? | That would leave no actual problem instance to support the argument. | Retain a nonempty compatible input family. |
| Can we fix the random choices and then pick a different hard input for each seed? | This can miss a successful randomized algorithm. | Use one prior input distribution or a valid coupled argument. |
| Can we ignore input-dependent preprocessing or stronger access? | The algorithm may already have access to the supposedly missing information. | Charge or expose that resource and restate the model. |

### CMP.11:9 - Consequences

A failed search for a faster algorithm can become a specific limit or a more promising problem. The bound identifies which observations, distinctions or access restrictions determine the remaining cost and helps decide whether to optimize, reformulate or change the requested answer.

The conclusion is conditional. It can remain correct while a new representation, promise or randomization changes what is achievable in the practical task.

### CMP.11:10 - Architectural Rationale

Lower bounds complement construction by studying what a successful construction must distinguish. Transcript-based reasoning handles entire classes of algorithms because identical observed information forces identical deterministic behavior, or bounds the separation of randomized behavior.

The access model belongs in the claim because it determines the observations available. This connects computational complexity to representation and mathematical argument.

### CMP.11:11 - SoTA-Echoing

How can a performance limit cover procedures not yet invented? **Adopt** the decision-tree construction in [Morin's comparison-sorting analysis](https://opendatastructures.org/newhtml/ods/latex/sorting.html), in :4.2–4.3 and :5.2. It overcomes the limit of timing or analyzing only the current algorithm by counting distinctions every comparison procedure must make. Direct performance analysis remains the cheaper sufficient method when the question concerns only that implementation. A new access primitive, key promise or output requirement reopens the universal comparison claim.

**Adapt** [Gallager’s treatment of the Kraft inequality and its converse, Theorem 2.3.1](https://ocw.mit.edu/courses/6-450-principles-of-digital-communications-i-fall-2006/5fd6b5c839a76dd0c52d8480c3dad224_book_2.pdf#page=8) to different query limits on individual cases (§4.3). A completed reply sequence serves as a codeword. [Filmus and Mehalel](https://arxiv.org/abs/2106.01737) ask which sets of questions suffice to minimize an expected count. Here we check the questions a performer can ask against a separate limit for each case. The code construction alone settles feasibility when arbitrary subset queries are available. Restricted access calls for the additional test in §4.3.

For randomized access, **adopt** the explicit separation of deterministic, zero-error, bounded-error and expected-cost models in [Blais's *Randomized Complexity*, query-complexity treatment](https://cs.uwaterloo.ca/~eblais/cs860/w25/queryseparations), for :4.1 and :4.4. The coupled proof in :5.1 supplies its own bound rather than transferring a deterministic adversary unchanged. A direct coupling is lighter than a general minimax argument when it settles the limit; an input-distribution or stronger information method is useful when the simple pair does not. Changed promises, error or cost quantifiers reopen that selection.

The same course's [communication-complexity treatment](https://cs.uwaterloo.ca/~eblais/cs860/w25/communication), following Rao and Yehudayoff's 2020 account, supplies the transcript and public-randomness distinction adapted in :5.3. A full string is the simple zero-error choice; random parity accepts bounded error to reduce communication while retaining local computation and shared randomness. A changed requirement for zero error, private randomness or adaptive adversarial inputs changes the comparison.

### CMP.11:12 - Relations

- **MATH.19 and MATH.20:** supply argument construction and bounds.
- **CMP.1:** transfers algorithms or impossibility through effective reductions; this method derives a limit directly from available information.
- **CMP.9:** constructs random operations and their probability qualifications.
- **CMP.10:** changes representation, access and preprocessing while retaining the required answers.
- **C.29.2:** states the computational problem and cost model; **C.29.3 and PHY.3** address physical realization and physical limits separately.
- **C.11.DUA §4.2 and C.40:** consider what further evidence could establish and when to seek another resource or revise the problem.

### CMP.11:End

# Part C - Interpret, transform and compose computations

## CMP.12 - Construct an Interpreter or a Meaning-Preserving Translation

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.12:1 - Problem frame

**Use this when** a calculation, rule language or program description has an intended meaning, but an effective way to execute it is missing, too costly or must change. You need to construct evaluation rules, translate the description into another executable form, or repair a translation that changes the result or behavior on which its user relies.

The reader can distinguish the admitted expressions and the operations they describe. The task is to turn those distinctions into an algorithm for evaluation or translation. Programs become inputs and outputs of that algorithm: a reader can examine how a rule is executed and change the rule's representation without silently changing its use.

The result is an interpreter or effective translation, with the correspondence needed to use its output. Depending on the question, the preserved observation may include returned values, state changes, interaction, failure or termination. An interactive use can also require that a choice remain in the user's hands. A compiler for a programming language, an evaluator for symbolic expressions and an interpreter for a decision language are different applications of this method.

Use an existing suitable evaluator or translator when it provides the needed behavior affordably. If you still need to decide what users must distinguish or do with the notation, compare cases in their work that could require different answers, evidence or actions, or leave different choices to the user (NOT.1 §§4.1–4.2). Once the task is clear, use NOT.2 for missing rules of formation, grouping and binding. If you know the question and the subject matter but lack a way to answer it from the expression, use NOT.3 to interpret the parts and read them together. Choosing a physical realization follows the computational construction and its actual resource requirements.

### CMP.12:2 - Problem

How can expression meaning be turned into effective evaluation and translation rules, so that the resulting computation preserves the observations needed by its user?

A mathematical interpretation can assign a meaning without providing an algorithm for obtaining it. A text substitution can preserve printed names while changing what they refer to. A translation can return the right value on a simple test while evaluating an unwanted branch, capturing another binding or failing to terminate on a previously terminating input.

### CMP.12:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Meaning and obtaining | Knowing what answer an expression denotes leaves the effective evaluation work to be constructed. |
| Local syntax and surrounding bindings | The same expression can refer to different values in different environments. |
| Equal final values and observable behavior | Order, effects, failure and termination can matter even when a returned number agrees. |
| Repeated interpretation and prior translation | Translation can save later dispatch work while adding construction time and retained code. |
| Compositional reasoning and execution context | A correct component must retain its meaning when combined with neighboring components. |
| Abstract operations and finite resources | Arithmetic range, stack capacity and foreign operations can change the admitted execution. |

### CMP.12:4 - Solution

**Recover the expression structure and observations → derive effective rules for evaluation or translation → establish the behavior the recipient needs → deliver the procedure or carry out the commissioned execution.**

#### CMP.12:4.1 - Recover the expression structure and the intended observations

Identify the constructors of admitted expressions and how their parts bind and compose. Work with a parsed structure when precedence, grouping or scope matters. Trace a name occurrence to its declaration or external input under the applicable rules. If several parses remain admissible, derive what they imply for the requested observations. Agreement can settle that use. Where they differ, a language rule or supplied context may select a reading. An evaluator asked to report all permitted results must cover the alternatives. Report unresolved ambiguity when a single intended reading is needed and its selection is still open.

Specify what evaluation receives and what its user can observe. Inputs can include the expression, name bindings, stored state and external responses. Outputs can include a value, changed state, a sequence of interactions or a failure. Distinguish a language-defined error from the absence of a defined operation. A translator can be required to preserve the former without being required to assign a meaning to the latter.

For a direct interpreter, specify which observations its evaluation must produce under the source language rules. For a translation, choose the required relation between source and target observations. Equal returned values may suffice for a terminating pure expression. An interactive program may require the same ordered events. Who chooses among permitted behaviors? An implementation may be free to supply any one allowed result. Keeping all results possible across runs is a stronger demand. A user entitled to choose needs a way to exercise each promised option when the decision falls due. Timing, memory use or a probability law belongs in this relation only when the receiving question uses it.

#### CMP.12:4.2 - Derive effective evaluation rules for each constructor

For each constructor, start with the effect it must have in the current environment and state. Which parts must be evaluated to obtain it? In what order, under which bindings and under what conditions? Write the next action using just the information available at that point. Pass the state produced by an action to the next action that uses it. Specify what happens on failure or a request for external input.

A literal supplies its value. For a name, obtain its binding. For a strict operation, evaluate the required operands in the specified order and apply the available primitive. For a conditional, evaluate its test and then only the selected branch when that is the language's rule.

Give binding an explicit operation. With a nonrecursive call-by-value binding and immutable lexical scope, evaluating `let x=a in b` first obtains a's value in the current environment, then evaluates b in an environment extended with that binding. The extension's scope ends with b. Nested use of the same printed name need not change the earlier binding.

For a function expression, construct an applicable value containing the parameters, body and the bindings its later execution needs. Such a value is a **closure**. To apply it under lexical scope, extend its saved environment with the argument bindings and evaluate its body there. If variables can change, distinguish names, storage locations and current contents so that a captured reference continues to designate the intended location.

State what operation the primitive performs. An instruction to select an element satisfying a condition needs a search or other obtaining procedure. An unbounded search must retain its possible nontermination. If the implementation language has different arithmetic, truth values or evaluation order, translate those operations deliberately rather than inheriting its defaults.

#### CMP.12:4.3 - Make control, progress and resource use executable

**Derive the continuation.** At each point where the evaluator must evaluate a part, write what to do when the answer arrives. Identify the values already computed, unevaluated parts, bindings and return destination that this remaining work will use. A recursive evaluator can keep that information on its call stack if the host provides the needed control and capacity.

For an explicit machine, make a frame for each distinct kind of return. Save the needed data in that frame and start the part. On return, inspect the frame, supply the result and perform the remaining operation or arrange the next evaluation. Start with a destination that delivers the final result. When the next evaluation does all the remaining work, it can use that destination directly. Returning to the caller's lexical environment need not undo changes to shared storage. For an exception, follow the language's handler and unwinding rules, including which effects persist.

Distinguish termination of translation from termination of execution. A compiler can finish by visiting a finite syntax tree even when the code it emits loops. For a promised finite evaluation, justify progress of the calls and primitives as well as the traversal of syntax (CMP.2 §4.4). Finite program text alone gives no bound on repeated calls.

Reaching a step limit establishes a cutoff. To return a resumable computation, preserve its control position, outstanding work, bindings, state and any interaction already committed. Resuming must not accidentally repeat an effect. CMP.1 supplies the limit on general termination decisions.

Count dispatch, lookup, live continuations, arithmetic, storage and recovery of the output. For a choice between interpretation and compilation, compare the costs of the intended runs. Charge compilation and any recompilation, storage of generated code and execution of that code. Compare with the setup and repeated work of the interpreter. Compilation can save repeated analysis until a rule changes. If only conversion is commissioned, report the translator's cost and the conditions its output requires.

#### CMP.12:4.4 - Construct translation from the evaluation structure

When only execution is needed, a suitable direct evaluator can suffice. For translation, choose a target with defined execution rules. State how it will represent source values, environments, control positions and observations. Include input conversion and recovery of the result. Check that admitted values fit its arithmetic and storage. CMP.8 supplies the qualified relation for a deliberate approximation.

**Can the target decide what to do?** Fix a request. At each decision, group the admitted originals consistent with everything the performer then knows. If none fits, investigate the mismatch. A guarantee of valid requests can narrow the group. If the performer must check validity, the verdict must agree throughout the group. Likewise, an exact answer must agree across the possibilities still open when the answer is due. When any one response will do, find one acceptable throughout that group. When all alternatives must survive, check coverage in the reverse direction too. For a choice kept by the user, apply §4.5.

To implement the answer, try the existing operation on the translated data. Compare it with performing the source operation and translating the outcome, including the required effects. When an intermediate correction is moved or omitted, NOT.4 §4.3 derives that comparison at the permitted stopping points. If the operation fails the test, construct another from available instructions or identify the missing capability.

**What information reaches the next operation?** Before acting, choose an instruction that works for all the cases the performer cannot yet distinguish. Follow every possible outcome. When writing the next record, group the histories again by the evidence the writer can use at that moment, including any new observations. Include the possibility of no visible change. The same evidence must support one update that works for every history in that group. Check the next request with the resulting record and the inputs then available. Show that one procedure works for every permitted continuation. If a needed distinction is lost, preserve it in the translation or obtain it in time (NOT.5 §§4.3–4.5).

**Derive the code from what follows.** At the exit from a fragment, write where the continuation expects its inputs, which earlier values it still needs and where control must go. Choose target instructions that establish those conditions from the results of the source parts. Work back to what each part must deliver. Arrange for the emitted instructions to execute in the order the source semantics requires. If a later part could overwrite a needed result, save it or choose another location. Preserve effects that should remain visible.

Use fresh names or scoped addresses to avoid capture. Place branch code behind the appropriate transfer of control. At each join, arrange for every incoming path to supply the state the next fragment expects. For a call, agree on argument locations, access to the saved environment, the return destination and handling of failures. Reordering or sharing an operation requires a reason that its order and number of executions still meet the observation requirement.

For several translation passes, show that each pass supplies the next one's premises and that composing their relations suffices for the final observation. Give a terminating conversion on the promised inputs. If conversion can reject a case, distinguish what successful translation preserves from which inputs the translator accepts.

#### CMP.12:4.5 - Establish the correspondence at the scope needed

For a direct evaluator, derive the required observation from its rules for the constructors, bindings and execution contexts the language admits. For a structurally recursive translation of a terminating expression language, use induction on expression construction. Include the context that surrounding code can supply, such as an arbitrary admitted environment, earlier stored values and the continuation after the translated fragment. A claim that works only with an empty stack may fail when two fragments are composed. Section 5.1 derives a claim that supports this composition.

**Which executions have to match?** To rule out extra target behavior, start with an arbitrary execution of the translated program. Show that some permitted source execution accounts for it. If every source behavior must remain possible, also start with each such behavior and find a matching target execution. Check the relation in the intended surroundings, including external inputs and calls. One favorable execution in each program proves neither inclusion for a nondeterministic language.

**Can execution start?** For each admitted input and environment, use the entry and calling rules to construct a valid initial state wherever a start is required. Checking all runs that have started would pass even if none could start. Count every possible startup failure as an outcome and check that the specification allows it, even when a successful start is also possible.

One sufficient argument for excluding extra behavior applies when the source has no undefined behavior on the admitted inputs and environments. Use it for ordered events and outcomes, including whether execution finishes.

1. Relate the control positions, pending work, bindings and stored values needed on the two sides. Match every possible target start with a permitted source start for the same input and external conditions.
2. From related states, match **each possible target step** by a finite sequence of source steps with the same visible events in order. Show that the resulting states are again related. For interaction, match the permitted replies as they become available.
3. At a target return, defined error or other allowed stop, show that the source can reach the corresponding outcome with no extra visible events. Rule out any other halt, undefined operation or stuck target. Distinguish a permitted wait for input from a failure to progress.
4. If you match some target steps with zero source steps, justify why the target cannot take such steps forever. One way is to assign related states a nonnegative integer that strictly decreases on each such step. It may reset when the source advances. Then an infinite target run has a matching infinite source run.

These obligations exclude an extra silent loop before a required result. If the promise depends on scheduling, timing, memory or probabilities, also establish the corresponding conditions. Alternatively, describe sets of terminating, diverging, failing or interacting behaviors. Derive the required inclusion or equality directly when the composition laws make that simpler and the sets capture what matters.

**Who can still choose?** At each reachable decision, list the options the source promises the user. Include target states reached by hidden steps. For each option, try the commands the user can issue in time. Follow a proposed command from every situation the user cannot yet distinguish. For a choice to be exercised in one command, the target must accept that command throughout the group and give only responses the choice allows. For a longer procedure, follow every possible intermediate response and select each next command using only what the user can tell by then. Check that the whole procedure delivers the promised effect. Start from the admitted initial states. After every possible response, show that the resulting states again support the required choices and responses. This lets the same procedure serve through repeated decisions. Check progress separately (CMP.14 §§4.2–4.6).

For an editor, compare paths from the same start to the same settings, including doing nothing. If the promise is to retain exactly the same opportunities for work, check them on every return. For exact restoration compare the resulting source models themselves, including details absent from the views. For independently editable settings, use C.37.MM.IE §§4.1–4.5 to construct replies and determine what the editor must remember under its stated conditions.

Separate a general preservation claim from a check on selected translations. A small comparison can expose a defective rule or settle a bounded receiving case. A claim covering every admitted expression needs an argument covering that class. Carry out the validation the task requires. For any remaining question, use C.11.DUA §4.2 to decide whether further testing, validation of a particular translation or a general proof would add enough to justify its cost.

#### CMP.12:4.6 - Run the construction and revise the failed correspondence

Return the commissioned result. When the evaluator or translator is itself a deliverable, supply it with the input, binding, execution and recovery conditions its recipient needs. For a requested execution, obtain and return the required observation. A trial on a meaningful input can also help resolve an outstanding design question. If a comparison fails, locate the changed constructor, binding, primitive, control rule or value correspondence.

A changed language feature or execution context reopens its dependent translations. Preserve unaffected rules. Adding assignment requires revisiting captured bindings; changing integer arithmetic requires revisiting arithmetic correspondence; allowing externally supplied code requires examining the contexts with which translated components interact.

### CMP.12:5 - Archetypal Grounding

#### CMP.12:5.1 - Derive an arithmetic interpreter and stack translation

Expressions are integer literals, names and binary addition, subtraction or multiplication. An environment ρ supplies every free name. Both source and target use unbounded integers. The source evaluator returns a literal, looks up a name, or evaluates the left operand and then the right operand before applying the operator.

The target stack is written from bottom to top. `PUSH n` appends n; `LOAD x` appends ρ(x). For `ADD`, `SUB` or `MUL`, pop the right operand b and then the left operand a, and append respectively `a+b`, `a-b` or `a*b`.

Ask what the next instruction needs. The arithmetic instruction needs the right operand on top of the left, above any stack already there. The first fragment must leave its result available while the second runs. Compile each expression to append one value. This gives the following compiler C.

- `C(n) = PUSH n`.
- `C(x) = LOAD x`.
- `C(a op b) = C(a); C(b); OP`, where OP is the matching target operation.

The useful induction claim is: for every admitted ρ and every initial stack S, running `C(e)` leaves `S · [eval(e,ρ)]`, with earlier entries unchanged. Literals and names append the required value. For a binary expression, the induction hypothesis for a gives `S · [eval(a,ρ)]`; applying the hypothesis for b to that whole stack appends `eval(b,ρ)`. OP replaces just those two entries by their required combination. This proves the claim and supplies the composition condition.

With ρ(x)=5, compile `(x+1)*(x-2)` to:

```text
LOAD x; PUSH 1; ADD; LOAD x; PUSH 2; SUB; MUL
```

Starting above an earlier stack value 99, push 5 and 1 and replace them by 6. Push 5 and 2 and replace them by 3. Multiplication leaves `[99,18]`. Each syntax-tree node emits one instruction. Arithmetic costs depend on the sizes of the integers.

How much room does the claim about an arbitrary earlier stack require? Let `p(e)` count extra stack entries at the peak. A literal or name needs one. For a binary expression, `p(a op b) = max(p(a), 1 + p(b))`. One earlier result stays live during b and the final instruction pops before pushing. Here the stack needs three free entries above 99. For a bounded stack, include this capacity in the premise or implement the computation another way.

**Changed arithmetic.** Suppose the target uses unsigned eight-bit wraparound. For `x+1` at x=255 it returns 0, while the source returns 256. A wider word can cover this case. For a fixed width, justify a range covering the admitted inputs and required intermediate results. To support unbounded integers exactly, use a representation that can grow and account for its resource demands. Changing the required result to modular arithmetic changes the question.

#### CMP.12:5.2 - Preserve a function's binding when its call site changes

Extend the evaluator with nonrecursive call-by-value `let`, immutable lexical bindings, function values and function application. Evaluate:

```text
let x = 2 in
  let f = (lambda y: x + y) in
    let x = 100 in f(3)
```

The name `x` is free in `lambda y: x + y`. Creating `f` saves the function body, its parameter `y` and the environment in which `x` is 2. Calling `f` extends that environment with `y = 3`. Looking up `x` there gives 2, so the body `x + y` returns 5. Looking up `x` in the caller's environment would give 100. The body would then return 103 under that different binding rule.

The closure makes a rule available as a value without discarding its needed surroundings. A procedure can return it, receive it as an argument or construct a new closure that composes it with another rule. Each later application follows the saved bindings and the new arguments.

**Changed feature:** now permit assignment to the original captured x after creating f and before entering the inner `let x = 100`. If the language specifies capture of that variable's location, assigning it 7 makes `f(3)` return 10. Keeping a copied value 2 would instead return 5. Represent the environment as names mapped to locations and obtain current values from the store. A later shadowing declaration must allocate a different binding. Revise the capture and lookup rules without changing the arithmetic rule.

#### CMP.12:5.3 - Preserve which operation is executed

Let `ifzero(test,a,b)` evaluate test and then only a when the result is zero, otherwise only b. Use exact rational division with a defined error on a zero divisor. The expression `ifzero(x,0,10/x)` returns 0 at x=0 and 5 at x=2.

A translation that evaluates all three parts and then selects a value raises the unwanted division error at x=0. Instead generate fresh labels and conditional control:

```text
LOAD x
JZ zero
PUSH 10; LOAD x; DIV
JMP end
zero: PUSH 0
end:
```

`JZ` pops the test and jumps on zero. Otherwise execution continues. `JMP` transfers control unconditionally. `DIV` pops right then left, signals the specified error on a zero divisor and otherwise appends the exact quotient of left by right. Resolve each fresh label to its instruction position. At x=0 the program skips the division and pushes 0. At x=2 the other path pushes 5. Both paths reach `end` with one new value above the original stack. The nonzero branch needs room for two additional entries. At x=3 it must return `10/3`. A target that truncates to 3 would pass the two earlier comparisons.

For commands with the same branch rule, use these control transfers with code for each command. Check the required effects and stack at the join. A command may leave no value.

If the source requires evaluation of both branches, derive the permitted order and the required effects and failures from that rule. Revise the preservation claim and change the code wherever it would violate that claim. For instance, if `ifzero` evaluates both alternatives before selecting a value, the code above still returns 0 at `x=0`. A correct translation under that rule must signal the division error there.

#### CMP.12:5.4 - Preserve completion through internal steps

The source instruction is `return 7`. The receiving use requires that return. The caller supplies a nonnegative integer k and can enter the translated code with its counter set to k. The target takes k internal steps and then returns 7. Relate each of those internal positions to the source just before its return. Each target step matched by no source movement reduces the remaining count by one. At zero the target returns and the source can match that return. For every finite k the counter proves that the internal phase finishes, so the target supplies the required result.

Change the target to `loop: goto loop`, leaving `return 7` after this loop. Each internal step goes back to `loop`, so the return is unreachable. The target can now take infinitely many steps with no matching source advance. A correspondence that allows arbitrarily many silent steps without a completion argument would hide this failure. Restore a finite internal phase to meet the required return. A missing entry point would defeat the same promise even earlier. In that case there is no first step to check.

Internal steps can also take a choice away without delaying completion. After a return to the same settings, a program either preserves the effects of two buttons or silently exchanges them. Both effects remain possible either way. The user sees the same display and has one press to obtain a chosen effect. Neither button reliably gives the requested effect. Keep the assignment fixed or reveal it before the choice.

Could the editor reset those buttons to the standard assignment and then undo the reset? One reset instruction works for either starting assignment. Suppose it reports reliably whether it changed the assignment. Save that bit in the undo record. On undo, swap the buttons back if the bit records a change. Otherwise leave them alone. If the reset leaves only the standard assignment and no other information about the earlier state, an exact undo is impossible. The same remaining data would have to yield two different assignments.

### CMP.12:6 - Bias-Annotation

A familiar implementation language can silently supply truth tests, numeric limits, scope or evaluation order. Recover the intended operation before reusing that default. The arithmetic, closure and conditional cases each show a different observation lost by an apparently straightforward implementation.

### CMP.12:7 - Conformance Checklist

- Expression formation and binding support the requested observations across the readings the language and its context admit. A choice of one reading has the grounds the use requires.
- Every required evaluation step has an available operation and an explicit control rule.
- A promised translation terminates on the descriptions it must translate. For each admitted input and environment, verify that execution can start when required. Check that the specification permits each possible startup failure under those conditions, even when a successful start is also possible.
- A direct evaluator implements the required source observations. A translation accounts for every target behavior in scope and, when required, preserves every source possibility. In either case execution, including internal steps, meets the progress requirement.
- Users can recognize and exercise each promised option with the information and means available when they choose. Every possible reply respects their choice and preserves the required continuation. Any record needed for later decisions can be updated from evidence available to its writer at the time.
- The preservation argument includes the surrounding state or context needed for composition.
- The cost comparison covers the commissioned work under the stated arithmetic and storage assumptions. When choosing how to run a program, include both translation and subsequent execution on the translated path.
- A changed rule or failed comparison leads to a specific reconstruction.

### CMP.12:8 - Common Anti-Patterns and How to Avoid Them

| Tempting move | Failure | Useful repair |
| --- | --- | --- |
| Copy the implementation language's defaults | The interpreted language acquires unintended arithmetic, scope or order. | Implement the source operation and its conditions explicitly. |
| Substitute names by spelling alone | A new binder captures an unrelated occurrence. | Preserve binding through fresh names, locations or scoped addresses. |
| Evaluate every child before choosing a branch | In a language with selective evaluation an unchosen branch may fail or produce an effect. | Follow the source control rule in the interpreter or emit code that transfers control to the selected branch. |
| Prove a stack fragment only from an empty stack | The result cannot justify embedding after another fragment. | Establish its effect above any admitted earlier stack. |
| Treat a timeout as a divergence result | A terminating run may simply need more steps. | Report the cutoff. Supply a suspension only with enough state to resume, or give a separate argument for divergence. |

### CMP.12:9 - Consequences

Descriptions of computations become material for further computation. A reader can construct an evaluator, remove repeated interpretation work, combine translated fragments and diagnose a changed result through its binding, control or representation rule.

Preservation is relative to the observations and contexts selected. A useful translation may leave a reverse translation unavailable, settle a choice left to the implementation, or preserve values while having different resource costs.

### CMP.12:10 - Architectural Rationale

An expression, its mathematical meaning, an evaluator and one execution are different objects in this work. Keeping their correspondence visible lets operations themselves become inputs to constructive transformation. MATH.17 and MATH.18 provide the mathematical composition and interpretation; algorithmics supplies an effective evaluator or converter and explains its execution.

The preservation claim includes composition because translated fragments are normally used together. The arbitrary earlier stack, captured environment and selected branch are three forms of context that change what a local construction must retain. State-based and behavior-based descriptions offer different ways to carry that argument across a larger language.

### CMP.12:11 - SoTA-Echoing

[SICP's evaluator](https://sicp.sourceacademy.org/chapters/4.1.1.html) makes constructor cases and the environment used at application explicit. Use this approach in §§4.2–4.3 to recover decisions that an implementation language can silently make. [SICP §5.5.4](https://sicp.sourceacademy.org/chapters/5.5.4.html) checks which registers a later sequence needs and an earlier one changes. Use that comparison in §4.4 to derive the saves required by a continuation. [Bahr and Hutton's compiler derivation](https://people.cs.nott.ac.uk/pszgmh/ccc-appendix.pdf#page=4) shows how the remaining code and stack enter the claim used to calculate a translation. Compare interpretation and compilation again if execution frequency, primitives or invalidation costs change.

The [CompCert manual, §1.2](https://compcert.org/man/manual001.html) limits its guarantee to successful compilation. For source programs free of run-time errors the compiled behavior is one of the permitted source behaviors. Its treatment of undefined behavior can allow a more defined result. Time and memory use lie outside that observation. In §5.3 division by zero is a defined error when executed, so the translation must honor that rule. CompCert's [backward simulation conditions](https://compcert.org/doc/html/compcert.common.Smallstep.html#bsim_properties) distinguish existence of an initial state from matching possible starts. Its [definition of program behavior](https://compcert.org/doc/html/compcert.common.Behaviors.html#program_goes_initially_wrong) counts absence of an initial state as failure. Use these distinctions with the step, final state and progress checks in §4.5.

For interactive replacement, [de Alfaro and Henzinger, *Interface Automata*, §4, definitions 11–15](https://web.cs.wpi.edu/~heineman/html/teaching_/CS562/p109-de_alfaro.pdf#page=9) give the two directions used in §4.5 for shared services. The implementation must accept the specified inputs and issue only permitted outputs. The comparison includes internal steps and the states reached next. Also establish what the user can distinguish and do, and the progress and resource guarantees the use requires.

For larger compositions, [*Denotation-based Compositional Compiler Verification*, §7](https://arxiv.org/pdf/2404.17297#page=27) develops refinement of sets of behaviors, including terminating and diverging executions. Use that approach when the language's operations on behaviors preserve the relevant failures, interactions and outcomes and simplify the proof. Direct induction or a state correspondence can suffice for smaller fragments. Changed control features, module interaction or proof costs can reverse the choice.

### CMP.12:12 - Relations

- **NOT.2 and NOT.3** supply expression structure and intended meaning. **NOT.4 §4.3 and NOT.5 §§4.3–4.5** test which operations and distinctions survive a transformation or translation.
- **MATH.5, MATH.17 and MATH.18:** supply extension through expression construction, operations on operations and interpretation/composition arguments.
- **CMP.1:** supplies effective conversion and answer recovery for computational reductions; interpretation here also retains the required execution behavior.
- **CMP.2, CMP.3 and CMP.10:** supply recursive construction, sharing and computational representation choices used by an evaluator or translator.
- **CMP.8:** qualifies deliberate approximation of represented values.
- **CMP.15:** composes independently added expression variants and operations when new required combinations need their own implementation and preservation conditions. A sufficient closed interpreter does not require that extension architecture.
- **C.29.2 and C.29.3:** supply the surrounding computational formulation and physical realization questions.
- **C.11.DUA §4.2:** distinguish required validation or proof from extra work that could improve the answer, its grounds or its use.

### CMP.12:End

## CMP.13 - Construct a Computational Abstraction for the Property Being Asked

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.13:1 - Problem frame

**Use this when** computing every relevant state or execution is unaffordable, but the question needs only some of their properties. You want to calculate with ranges, classes, relations or other summaries and determine what their answers establish about the original computation. Use it also when such a calculation reports an impossible path or loses a distinction needed for the answer.

The reader can describe the admitted inputs, elementary transitions and requested observation. Examples include asking which outcomes a rule system permits, whether a procedure can reach a failing state, or which dependencies can affect a returned value. The method constructs another computation over descriptions of possibilities, then relates its result to the question.

The first useful result is an effective abstract operation or small abstract execution with a justified conclusion about the original process. Extending that result across loops or interacting components requires the corresponding closure or composition argument. A finite reachability example can be done by hand; building an analyzer for a programming language requires its semantics and suitable algorithms for its representations.

Use direct computation when it answers the question affordably. If the required change is a numerical error allowance, CMP.8 supplies that construction. If the problem is whether the original process describes the intended subject, return to that modeling question: a sound calculation about the process retains its subject assumptions.

### CMP.13:2 - Problem

How can a calculation discard detail yet retain a justified answer to the property being asked, and recover the distinctions that an inconclusive answer exposes?

A summary can combine possibilities that never occur together. A sequence of individually possible transitions can then appear to be an executable path. Conversely, retaining every distinction may make the supposedly cheaper calculation as difficult as the original. Loops add another difficulty: successive summaries can keep changing even when each update is easy.

### CMP.13:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Useful loss and needed distinctions | A small summary is useful only if it retains enough to answer the current question. |
| Possible and realizable | An overapproximation can exclude an outcome conclusively while leaving an included outcome unconfirmed. |
| Local operations and whole executions | Each transition must respect the interpretation, and loops require closure over repeated transitions. |
| Precision and completion | More detailed states and slower extrapolation may improve an answer while increasing the obtaining cost. |
| Separate summaries and correlation | Cheap independent properties may lose the relation that determines the result. |

### CMP.13:4 - Solution

**Choose the property and direction of inference. Build operations that preserve the required coverage or realizability. Derive the answer at that scope and restore any distinction its use still needs.**

#### CMP.13:4.1 - Choose the observation and the direction of inference

Specify the original states, initial possibilities and transitions. Include the program location or phase when the same stored values permit different next steps there. Identify what the answer concerns: a reachable value, a path, termination, an interaction or another property. A set of reached states usually loses the order needed for a path question.

Trace the observation back through one transition. For example, a test of equality may need a relation between two variables, while a test against a limit may need only a range. Try varying the states within a proposed group to see what the test could still report. Choose what an abstract value represents. Write `gamma(a)` for the original possibilities represented by abstract value `a`. It can be a set of integer values, environments, graph states or complete traces. The concrete domain in this construction is the process being analyzed; it need not consist of physical objects.

For an overapproximation, every original possibility must remain among the represented ones. If the calculated possibilities exclude a bad outcome, that outcome is excluded from the original process. An included bad outcome may require reconstruction before it supports a counterexample. For an underapproximation, represented possibilities must be realizable: a retained witness can establish existence, while a missing witness leaves other executions unresolved. Choose the direction for the question and maintain it through the operations. For an existence claim, build from a permitted starting state and retain the choices that make the whole proposed path possible. Adjacent abstract steps may each have a realization yet require incompatible values in the shared intermediate state. Establish a single permitted realization of the complete witness. Its existence can settle that question even when other runs were omitted. Sections :4.2–4.4 develop coverage for the outer approximation and the return of its results.

#### CMP.13:4.2 - Derive computable operations on the summaries

For an original operation `f` and abstract input `a`, construct `f#(a)` so that it covers every allowed result of applying `f` to an input represented by `a`. If `post(X)` collects the one-step successors of states in `X`, the condition is:

`post(gamma(a)) ⊆ gamma(post#(a))`.

This is the soundness direction: the abstract step may add possibilities, but it must retain every original successor. Handle branch restrictions, failure and the arithmetic of the original computation under the same interpretation. For example, an interval operation justified over unbounded integers needs revision for wraparound arithmetic.

Provide a way to combine incoming possibilities. An abstract join of `a` and `b` covers `gamma(a) ∪ gamma(b)`; it may include additional states. Implement the comparison used to recognize that a new result is already covered. Choose a representation whose operations and comparisons are affordable; an arbitrary logical formula may express the wanted property while making those operations difficult to compute.

A constructive starting point is to apply the original operation conceptually to the represented inputs, identify the property of all resulting outputs, and derive a formula for that property. The derived formula performs the abstract calculation without enumerating those inputs. Independent ranges, relations between variables and partitions by selected conditions provide different choices. Use the stronger choice where the receiving question needs the distinction it retains.

#### CMP.13:4.3 - Compute a result closed under the admitted transitions

For a finite graph of program points, associate an abstract state with each point. Initialize it from the admitted inputs. Recompute a successor when a predecessor summary changes and join its new contribution with the old one. CMP.3 supplies dependency scheduling and reuse. Use an order in which moving up retains every represented possibility. Require the join to be at least as high as either argument and enqueue further work only on a strict increase or first visit. If it has no infinite strictly increasing chain, each point can change only finitely often. A fair worklist with finite updates therefore stabilizes. Their number and cost still determine feasibility.

An infinite or very long increasing chain may need extrapolation. A **widening** combines successive approximations into a covering value and is chosen so the widening iteration stabilizes. For intervals, a bound that keeps moving outward can be replaced by an infinite bound. Apply such extrapolation where cyclic dependencies need it. Call context, retained relations and placement of widening can change precision, so a larger summary language alone does not guarantee a better computed answer.

Check the resulting closure. If `I` is the initial set and `a` the proposed result, the sufficient conditions are:

`I ⊆ gamma(a)` and `post(gamma(a)) ⊆ gamma(a)`.

Every reachable state is then represented: induction on execution length uses the first condition for the start and the second for each step. An implemented abstract transformer can establish the second condition by showing its result is covered by `a`. Such an `a` is often called a post-fixpoint. A prematurely interrupted growing approximation need not contain every reachable state.

If the closure is too broad, use restrictions from guards, a more discriminating representation, or a narrowing operation with its own soundness conditions. A proposed smaller set is useful only while retaining the initial possibilities and closure. Directly checking these two conditions is often enough for a small construction. An all-executions termination or response-time claim needs a corresponding argument; a closed set of reached states alone supplies neither.

#### CMP.13:4.4 - Recover the conclusion and examine a reported witness

Apply the requested observation to the closed result. If its represented states all satisfy the property, use that conclusion with its original input and transition assumptions. If the result includes an unwanted outcome, can you still give the answer and grounds the task requires? Report the uncertainty when that suffices. A path from an admitted start through the original transitions can establish reachability. A sound refinement may rule the outcome out (§4.5).

When an actual path matters, reconstruct consecutive original states, starting from an admitted initial state. For abstract path `a0, a1, ..., ak`, propagate the original steps. For labelled paths restrict `post` at each step to transitions bearing that label.

`X0 = I ∩ gamma(a0)`;

`X(i+1) = post(Xi) ∩ gamma(a(i+1))`.

If some `Xi` is empty, the abstract path is spurious: its steps cannot be joined into one original execution. If the last set is nonempty and these sets were computed without adding possibilities, retained predecessors can recover a concrete path. If this reconstruction is itself approximate, qualify its result with that approximation's direction; a nonempty overapproximation still leaves feasibility unresolved.

Loops and infinite-path properties require their own path and recurrence conditions. A finite prefix reaching a bad state settles finite reachability; repeating an abstract cycle does not by itself produce an infinite original execution.

#### CMP.13:4.5 - Refine the lost distinction and continue from the affected computation

Locate where the reported execution or answer became impossible. Trace a disputed observation back to the inputs each step used. Look for shared inputs or a property established at entry and preserved by every update. Check whether retaining that relation rules out the extra result (§§5.2–5.3). You may need to separate merged states, retain a relation, distinguish a calling context or make an abstract operation more precise.

**How can we exclude this whole false path?** Suppose a finite graph has its states partitioned into classes. A labelled edge between classes exists exactly when some original edge with that label connects their members. Identify the final states that would establish the reported outcome, including a violation when that is what the path is meant to show. If no member of the last class qualifies, that path cannot establish the outcome. If only some qualify, append a step with a fresh label from just those members to one new goal state in a class of its own. Test the extended path. The original sequence of classes may still be possible with a different outcome. Use the exact sets of §4.4. For a false path starting in an initial class, find the first step that leaves the set empty. The preceding class groups states reached along the reported path with others that supply the outgoing edge. Even after separating them, an earlier merge could still let the path reach those sources.

For each position up to the failure, separate the members of `Xi` from the rest for that visit. For a repeated class, put two states together only if they agree on membership at every visit. Rebuild the edges from the original transitions and mark each class containing an admitted start as initial.

**Why does this suffice?** Every initial subclass of the first class lies wholly in `X0`. From a subclass inside `Xi`, a matching edge to the next class must land in a subclass meeting `X(i+1)`, hence wholly inside it. At the first empty set there can be no matching next edge. Every original execution still has its path through the finer classes. This construction can use more distinctions than necessary. Check the requested property again since another path may reach the same destination.

Recompute affected dependencies and reuse results whose inputs and interpretation remain valid. An outer approximation must still cover the required original behaviors. To establish that it refines the previous approximation, also check that each behavior it now permits, read in the earlier terms, was permitted before. If the change rules out the reported path but admits a new one elsewhere, the new approximation can still settle the property in question. A separate exclusion proved with the earlier sound approximation can still be used within its scope. For an inner approximation, check that the witnesses used for the claim have compatible realizations in the original process.

Choose further refinement by what it can change in the receiving work. A coarse result can settle the question. If a permitted execution violates the property, report it. To enforce the property, revise the computation or restrict its use. Refining the analysis cannot exclude a real violation. When refinement remains too costly or inconclusive, return the unresolved property and the condition under which another calculation or direct execution would help. C.11.DUA governs the worth of that additional work.

### CMP.13:5 - Archetypal Grounding

#### CMP.13:5.1 - A graph summary invents a path

The original graph has vertices `a,b,c,d`, edges `a->b` and `c->d`, and initial vertex `a`. The question is whether `d` is reachable. Merge `b` and `c` into abstract vertex `q`, while keeping `a` and `d` separate. An abstract edge exists when any original edge connects the corresponding classes.

The abstract graph has `a->q` and `q->d`. Searching it returns the path `a,q,d`. Each edge has an original witness, yet the first edge arrives at `b` and the second leaves `c`.

Reconstruction gives `X0={a}`, `X1={b}` and `X2=empty`, since `b` has no successor. Split `q` into `{b}` and `{c}`. The recomputed reachable set is `{a,b}`, so `d` is unreachable. The useful result is both the answer and the reason the original summary could not establish it.

**Changed condition:** add edge `b->c`. The abstract path `a,q,q,d` now reconstructs to `a,b,c,d`; this is a real path. The shorter path `a,q,d` still has no consecutive realization, but its failure no longer excludes reachability. The transition change requires the affected search and reconstruction to be updated.

#### CMP.13:5.2 - Obtain a loop property without enumerating its iterations

Consider unbounded integers, positive integer `N`, and:

```text
x = 0
while x < N:
    x = x + 1
```

At the loop head, a set `X` of possible values is transformed by `F(X)={0} ∪ {x+1: x∈X and x<N}`. An interval hull supplies an abstract transformer. Starting at `[0,0]` produces `[0,1]`, `[0,2]` and so on until `[0,N]`; this takes a number of expansions proportional to `N` even though `N` can be written with logarithmically many bits.

Widen the increasing upper endpoint of `[0,0]` and `[0,1]` to obtain `[0,+infinity]`. It contains the initial value and is closed under the guarded update. It establishes that `x` is never negative.

Suppose the receiving question instead asks for the value on exit. Apply the guard to `[0,+infinity]`: the integer inputs admitted by `x<N` are `[0,N-1]`; adding one and joining the initial value gives `[0,N]`. This smaller interval is itself closed under `F`, and contains 0. The exit condition `x>=N` then leaves `[N,N]`. Therefore every terminating execution exits with `x=N`.

For a termination conclusion, add a different argument: while the guard holds, the nonnegative integer `N-x` decreases by one, and the arithmetic is unbounded. This proves termination from 0 for the stated positive `N`. It explains why the exit value is obtained, rather than merely describing it if obtained.

**Changed condition:** replace the update by `x=x+2`, retaining `N=5`. The guarded interval calculation now gives `[0,6]`; exit intersection gives `[5,6]`. If that bound is sufficient, stop. If the final value is needed, look at what the update cannot change. Adding two leaves the remainder on division by two unchanged. Since the start is zero, retain that `x` is even as well. The exit result becomes `{6}`. The old answer 5 was tied to the former update.

#### CMP.13:5.3 - Independent ranges lose the determining relation

Let input `b` be either 0 or 1. Execute `x=b; y=b`, then test whether `x!=y`. Independent intervals give `x∈[0,1]` and `y∈[0,1]`. Their product contains `(0,1)`, so it cannot exclude the unequal branch.

Recover the construction: both assignments use the same `b`. Retain `x=y`, or keep the two input cases separate. Each choice excludes the unequal branch. The shared equality is the needed distinction; refining both independent endpoint ranges cannot recover it.

If the second assignment becomes `y=1-b`, both inputs take the unequal branch. A retained relation must be derived again from the changed operation. The earlier equality is an invalid assumption in the new computation.

### CMP.13:6 - Bias-Annotation

An alarming abstract result can draw attention away from whether its states form an executable case. Trace reconstruction tests that inference. A preference for simpler summaries can hide correlations; a preference for stronger analyses can spend resources recovering distinctions that the current answer does not need. Compare the result and cost under the requested observation.

### CMP.13:7 - Conformance Checklist

- The initial possibilities, transitions and requested observation identify the computation being analyzed.
- Each abstract value has an interpretation, and the inference direction supports the claimed conclusion.
- For an outer approximation, the abstract operations and joins cover the original steps they represent. For an inner approximation, the behaviors used as witnesses have compatible realizations in the original process. The obtaining algorithm justifies the result returned at its stopping point.
- A whole-reachability conclusion uses initial containment and transition closure.
- A claimed concrete counterexample has a consecutive realization; a failed reconstruction identifies the lost distinction or remaining uncertainty.
- A revised outer approximation still covers every required original possibility. A revised inner approximation preserves the realizability of the witnesses it claims. Choose the distinctions the receiving question needs.

### CMP.13:8 - Common Anti-Patterns and How to Avoid Them

| Tempting move | Failure | Useful repair |
| --- | --- | --- |
| Treat every abstract path as executable | Different steps can use incompatible representatives of one class. | Reconstruct the consecutive original states. |
| Return a growing partial result as all reachable states | Unprocessed transitions can add states. | Establish closure or report the limited exploration performed. |
| Strengthen independent ranges to recover a correlation | The relation is absent from the representation. | Retain a relational property or separate cases. |
| Widen at every combination | Extrapolation discards useful information where a finite join would suffice. | Locate the cyclic dependencies and choose a terminating update strategy there. |
| Keep an invariant after changing the transition | The invariant may exclude new executions. | Recalculate the affected operation and closure. |

### CMP.13:9 - Consequences

The reader obtains a computation over properties, together with the direction in which its answers apply. A false abstract counterexample becomes a constructive guide to a better representation. An adequate coarse result can end the work.

The result depends on the original semantics and on the abstract operations, evaluation strategy and observation. A sound representation can still yield an answer too imprecise or expensive for use. Some properties remain undecidable or require a different form of reasoning.

### CMP.13:10 - Architectural Rationale

The construction combines two methods of thinking: choose a mathematical account of possible states, then build an effective algorithm on that account. MATH.2's quotient preserves specified operations independently of representative. Here a summary may deliberately combine different successors, so its justification is inclusion of possibilities rather than equality of returned classes. MATH.18 supplies the direction-sensitive comparison between accounts.

Find the first step where a needed distinction disappears. Did we join incompatible representatives along a path, widen a set across iterations or discard a correlation? Repair the abstraction or the algorithm there. Establish the physical or organizational interpretation separately.

### CMP.13:11 - SoTA-Echoing

How can a cheaper computation answer a selected question about executions? **Adopt** the calculational approach organized in Cousot's [*Principles of Abstract Interpretation*](https://mitpress.mit.edu/9780262044905/principles-of-abstract-interpretation/): choose the property semantics and derive effective abstract operations. Its scope includes dataflow, dependency and typing as well as numerical properties. Direct finite exploration remains a serious cheaper alternative when its state space is manageable; a changed property or obtaining cost reopens the choice.

When independent summaries lose a needed relation, **adapt** the combination of algebraic and logical abstractions in [Cousot, Cousot and Mauborgne](https://www.di.ens.fr/~cousot/publications.www/CousotCousotMauborgne-JACM-59-6-32p-2012.pdf), especially their sound-transformer and reduced-product constructions. Combine complementary restrictions when that recovers the answer more cheaply than one uniformly rich domain. Solver-backed relations accept solver and representation costs; simple precomputed operations accept reduced expressiveness. The paper reports historical implementation comparisons. Reconsider the chosen abstraction and refinement when a lost correlation or unsupported machine semantics prevents the required conclusion.

For a reported abstract counterexample, **adopt** the reconstruct-and-refine step from [Clarke and colleagues](https://www.cs.cmu.edu/~emc/papers/Papers%20In%20Refereed%20Journals/Counterexample-guided%20abstraction%20refinement.pdf), sections 4.3–4.4. CMP.13 §4.4 uses their finite path test (Lemma 4.10 and Figure 7). Section 4.5 uses membership in the successive reachable sets as a sufficient refinement when several merges interact. Uniformly increasing precision is the rival; it can resolve more future questions but pays for distinctions this path may not need. Infinite-path properties require the additional loop conditions rather than reuse of the finite-path test alone.

How should cyclic abstract computations be scheduled? **Adapt** the question raised by [Yang and colleagues' 2025 interprocedural ordering method](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ECOOP.2025.34): distinguish actual recursive dependencies from spurious cycles introduced by merged call contexts, then choose where widening and narrowing operate. A simple global worklist remains suitable when it produces an adequate result at lower construction cost. The reported advantages concern the paper's recursive-program analyses. Lost call correlation or iteration cost can trigger reconsideration.

### CMP.13:12 - Relations

- **MATH.2 and MATH.18:** supply operation-preserving identification and interpretations between mathematical accounts; the overapproximation here has its stated one-way consequence.
- **CMP.3 and CMP.4:** supply dependency reuse and search; closure over cycles and reconstruction of abstract witnesses are developed here.
- **CMP.8:** supplies controlled numerical approximation; inclusion of possible executions answers a different question from numerical closeness.
- **CMP.12:** supplies effective interpretation of the original expressions and operations whose semantics this abstraction uses.
- **C.29.1 and C.29.2:** supply the surrounding interpretation and computational formulation; applying the result to its intended subject returns to C.29.
- **C.11.DUA:** selects further analysis by the receiving action or conclusion it could change.

### CMP.13:End

## CMP.14 - Compose Interacting Computations through Their Required Observations

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.14:1 - Problem frame

**Use this when** computations that work separately must run together, but shared state, communication or scheduling can change their results. You need to construct their interaction, repair a failing interleaving, or replace a component while retaining the behavior on which the rest relies.

Start from what the recipients must observe and what may occur between their observations. If the components are given, recover their operations and interaction. When their boundaries are yours to design, try dividing the work, then let each part meet its local promise. What state, event or responsibility must they share to make the combined observation possible? Move a boundary, keep a common revision, or add an interaction where the separate results lose that relation. This applies to concurrent algorithms and protocols, including computations performed by cooperating software agents. The implementation language, machine and operating environment determine which operations are available and which failures the composition must allow for.

The first useful result is a composed procedure with a trace or invariant explaining how it obtains the required observation, or a counterexample that identifies the interaction to change. A small shared-state example needs only a few explicit steps. A general guarantee over an implementation needs the corresponding memory, scheduling and failure assumptions.

Use ordinary sequential composition or dependency scheduling when completed outputs suffice and no relevant interference remains. If the algorithms are already adequate and only their physical communication or timing is unresolved, trace a message from the sending operation to the point where the recipient can use it. Use C.29.3 to check whether the actual connection supplies the delivery and timing assumed in the argument. An organizational division of work needs its own account of actual roles, capabilities and authority; a computational model can help compare it once that correspondence is established.

### CMP.14:2 - Problem

How can separately useful computations be connected so that their possible interactions produce the required behavior, and what must change when one component's assumptions fail?

Two correct increments can lose an update. Retrying a request can repeat its effect. Individually finite operations can wait forever for one another. A replacement that returns the same final value can expose a different intermediate state to its neighbors. These failures concern the composition, so executing each component alone does not expose them.

### CMP.14:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Local reasoning and interference | A component's facts must survive the environment steps allowed between its own steps. |
| Independence and coordination cost | Isolation can simplify reasoning while synchronization, copying or serialization adds work. |
| Final result and observed history | Calls, replies and intermediate effects can distinguish executions with equal final values. |
| Excluding failure and ensuring progress | An execution can avoid every prohibited state yet never return a required answer. |
| Abstract operation and available primitive | A convenient atomic step requires an implementation or a justified coarser observation. |

### CMP.14:4 - Solution

**Choose the observations; expose the interactions; construct compatible steps; find the failing order or invariant; repair the protocol; establish progress under its actual assumptions.**

#### CMP.14:4.1 - Specify what the combined computation must make observable

State the allowed inputs and required results. Include the observations a receiving component can make while work is in progress, such as returned values, shared-state reads, messages, failures or completed operations. Distinguish a request from each attempt to transmit or execute it when retries are possible. Which observations must refer to the same revision, request or execution? Try the recipient’s operation with an intervening update. If the two observations can each be correct yet give a wrong result together, identify what has to agree. Preserve that connection or reconstruct it before use. If a person moves between teams, reports taken on opposite sides of the transfer can count that person twice or miss them altogether. To count people at one instant, use a revision that covers both teams at that instant or reconstruct both rosters for it. Count each person present then once. Separate reports as of each team’s own observation can still satisfy their respective promises.

Choose the required ordering. For a concurrent object, **linearizability** compares a history of calls and responses with legal sequential behavior. A finite history can contain pending calls. Append responses to any selected pending calls, then omit those still pending. Keep every originally completed operation, including its arguments and returned value. Seek a legal sequential order of the retained operations that respects every case where one operation returned before another was called. Each retained operation appears to take effect between its call and response in this extended history.

The appended responses belong to this comparison; they do not establish that the pending operations will return. Section :5.4 shows a pending call whose effect another operation has already observed. Other applications may accept weaker order, duplicate-tolerant combination or eventual agreement; use the property the receiving computation needs.

Also state required eventual events, such as a pending operation returning. An acceptable state or finite history does not alone settle that question. For a **safety property**, every violation has a finite prefix that no continuation can repair. For a **liveness property**, every finite prefix has some continuation satisfying the property. To guarantee a response, show that every execution allowed by the scheduling and delivery assumptions eventually supplies it for each call the promise covers (§4.5).

#### CMP.14:4.2 - Expose steps, shared state and the environment

Give each component its local state and point of execution. Identify shared variables, owned data, channels and the operations that connect them. For each elementary action, specify when it is enabled, what it reads and changes, and which other values remain unchanged.

Choose the granularity supported by the computational model. A source statement that reads and then writes a value may allow another component's step in between. If a compare-and-swap or transaction is assumed atomic, its availability and scope are part of the construction.

Under an interleaving shared-memory model, form the combined state from the components and shared store, and let an enabled component take one step at a time. Message passing adds channel states and send/receive transitions; rendezvous requires the participating steps together. Include the admitted environment transitions, such as message loss, duplication, restart or input arrival, where the required claim depends on them.

A real language or memory model may permit observations absent from simple interleaving. Recover its ordering and visibility rules before transferring the argument. The method can then change the synchronization or the model instead of concealing the missing premise.

#### CMP.14:4.3 - Derive a compatible invariant or interaction rule

Take an observation the recipient requires. Work back to the changes it must reflect and the events that count as committing them. Try interposing a neighbouring step between each read and its use. Use any resulting mismatch to propose a relation the combined steps must maintain. For example, the shared counter must equal the number of committed increments, a request identifier must have at most one committed effect, or a waiting computation must request only a resource later in an acquisition order.

Establish that relation initially and inspect each allowed transition that can affect it. Local predicates must survive permitted environment steps. **Rely/guarantee reasoning** makes this explicit: a component assumes a stated interference relation from its environment and establishes a stated relation for its own steps. Its neighbors' possible steps must fit that assumption. Check the step-level conditions and their initial basis; mutually assuming that the other component eventually succeeds supplies no initial progress.

When finite exploration is the chosen proof or diagnostic method, follow enabled interleavings until the required counterexample or a closed set covering the permitted runs is obtained. An established invariant may already prove the safety property over that entire set. CMP.4 supplies search and CMP.13 supplies a qualified abstraction when the state space is too large. A counterexample should retain enough state and ordering to reproduce the offending interaction.

When operations commute under the observations of interest, exploit that property: some orders can be combined or avoided in exploration. Check that both orders remain possible and leave the same relevant continuations. Include intermediate observations in the comparison. For progress claims, also account for any schedules and fairness conditions the reduction could hide. Equality of the final store is insufficient if a neighboring read distinguishes the swapped operations.

#### CMP.14:4.4 - Change the interaction that causes the failure

Construct a repair from the failed premise. Common choices have different costs:

| Exposed difficulty | Constructive choice | Cost or condition to retain |
| --- | --- | --- |
| An intervening write invalidates a read | Use a single indivisible operation if available, or validate and update atomically. On mismatch reread and recompute. | The primitive must cover the relevant state; retries have a progress cost. |
| Intermediate state is observed inconsistently | Serialize the affected operation, protect its critical region or publish an immutable result. | Waiting, ownership or retained copies replace the former interference. |
| A repeated message repeats an effect | Identify the logical request and combine effect application with remembering its result. | Keep the identifier and result while any attempt or duplicate can still arrive. Rely on repeatability alone only if intervening work cannot make the retry change the required effect or reply. |
| Components wait in a resource cycle | Order all resources and require each new acquisition to rank strictly above every resource still held. In a cycle each wait would lead to a higher rank and eventually back to the starting rank. | Cover every participating acquisition. Fair access and eventual release need their own grounds. |
| The cost of the proposed coordination threatens the intended use | Determine whether a cheaper implementation can still supply the promised observation. If the observation itself must change, establish what the existing commission already permits. For a change outside those terms, obtain the decision of whoever holds that right, including a joint decision when required. | Establish what the receiving algorithm can conclude under the agreed result specification. |

For a repair, use the original failing trace to explain the changed behavior when that trace is available and informative. Justify the property over the interaction family the receiver needs. A new composition may admit a direct argument from its transition rules before any run has taken place.

#### CMP.14:4.5 - Establish the progress actually promised

Identify what can enable and execute each required next step. A component may wait for another component, a message or a resource. A finite dependency with an available first move differs from a cycle in which every participant waits.

Choose only scheduling and delivery assumptions the intended use can support. **Weak fairness** excludes postponing an action forever once it remains continuously enabled. **Strong fairness** also excludes postponing an action forever when it becomes enabled infinitely often. Name the action or action family: fairness for an entire process does not make every branch of its code fair.

Use those assumptions with a progress measure or a dependency argument. From a state with the call pending, what can happen before the reply? Suppose the graph is finite and every path can continue until it either runs for ever or has no next step, and all such executions are allowed, with no fairness restriction. Follow every step until this call gets the promised reply. Keep reply steps as successful exits. Count a cancellation as a reply only if the promise accepts that response. Keep tracking the obligation even if the system loses its record of the call. A reachable state with no next step at all while a reply is still owed, or a reachable cycle that can repeat while it remains owed, defeats the promise. Include waiting as a step if it can last indefinitely. In the absence of both failures the graph before the exits is acyclic. Working back from the replies, bound the steps to a reply by one plus the largest bound after a possible next step, counting zero steps after a reply. Check every way the call can become pending. Where scheduling restricts paths, check that a proposed failure is still admitted. Even with eventual service, postponement can have no uniform bound. A bound on elapsed time additionally needs timing and resource bounds. With a retry limit, the caller can return failure after the final unsuccessful attempt if each attempt ends or times out. That failure return leaves open whether the requested effect occurred.

Test the relevant lost-progress case: an unavailable participant, an indefinitely lost reply, a stopped lock holder or an unfair scheduler. Return the supported result or the unresolved execution status. If a delivery or scheduling premise is removed, check the newly admitted runs. Retain a promise of eventual response only if you can still show why every such run supplies it.

#### CMP.14:4.6 - Compare replacements through the composed observation

Relate the detailed execution to the promised higher-level operation. Some implementation steps may leave the chosen observation unchanged. To hide such a step, show that the coarser description still accounts for what can be observed or chosen afterwards (CMP.12 §4.5). Also check whether infinitely many hidden steps can prevent a required response.

For replacement, ask whether the new component introduces an observation the allowed context could not obtain before. Also check that any required outcomes remain available. When another participant chooses the next operation, use CMP.12 §4.5 to check each promised option at every relevant decision, including after hidden steps. Include context interactions, failure and progress when they are part of the required behavior. A final-value comparison is sufficient only for a receiving use governed by that value.

Return the constructed coordination procedure, the result it supports and the assumptions the next user must retain. If a supplier changes its operation, memory rule, failure behavior or response promise, reopen the dependent composition. Provide the required evidence and run any prescribed experiment. For optional work, use the common result-cost comparison and C.11.DUA §4.2. What would another experiment, proof or implementation add to the answer, its grounds or its use?

### CMP.14:5 - Archetypal Grounding

#### CMP.14:5.1 - Two increments need an operation that survives interference

Initially `x=0`. Two components each perform `r=x; x=r+1` once. Reads and writes are atomic, arithmetic uses unbounded integers, but the pair is not atomic. The required final result after both operations is 2.

One admitted execution is:

```text
A reads 0
B reads 0
A writes 1
B writes 1
```

The final value 1 violates the required result. Replace each increment by:

```text
repeat:
    v = read(x)
    if compare_and_swap(x, v, v+1) succeeds:
        return
```

Compare-and-swap tests the current value and, only if it equals `v`, changes it to `v+1` in one atomic action. A failed attempt leaves `x` unchanged.

The invariant is `x = number of successful compare-and-swap actions`. It holds initially; each success increases both sides by one, while reads and failed attempts change neither. Each component returns after its first success. Thus, when both return, `x=2`. A successful action supplies the point at which its increment takes effect in the sequential account.

If A and B both read 0, A can succeed first; B's stale attempt fails. B then reads 1 and succeeds with 2. For these two one-shot callers, each failed attempt is attributable to the other caller's success, so there can be at most one failed attempt before that caller completes. With both callers continuing to receive steps, both finish. A system with an unlimited stream of competing callers needs a different per-caller progress argument.

**Changed condition:** the environment supplies only a separate comparison and write. The old failing order is possible again. Use a primitive that combines them atomically or protect the read-modify-write region.

#### CMP.14:5.2 - A retry must refer to the same logical operation

A sender requests that a receiver add 5 to a stored counter. Initially the counter is 0. Messages may be lost or duplicated; the receiver continues running and retains its state. The receiver performs the addition, but the reply is lost. Blindly repeating the addition can leave 10 even though the sender requested one increment.

Assign a fresh identifier `k` before the first transmission of each logical request. Retry the original pair `(k, add 5)`. At the receiver, process the following as one atomic state transition:

```text
if k is already in completed:
    result = completed[k]
else:
    counter = counter + 5
    result = counter
    completed[k] = result
send reply(k, result)
```

Only the state-changing conditional must be atomic; sending the reply can occur afterward. The first request changes the counter to 5 and stores `completed[k]=5`. Every duplicate returns 5 without another addition. The invariant relates a remembered identifier to its one committed effect. Two separate requests to add 5 need different identifiers even though the payloads coincide.

At-most-once effect needs no promise that a message is eventually delivered. To promise a returned answer as well, suppose the sender keeps retrying, delivered requests are eventually processed, and each direction is a fair-loss channel: a message sent infinitely often is delivered infinitely often. The receiver answers each delivered request. These conditions ensure a reply eventually arrives. The result is a delivery-and-processing argument, not a deadline.

**Changed condition:** after applying the effect, the receiver can restart with the counter retained but `completed` lost. A later retry can again produce 10. Preserve the effect and its identifying result together across the admitted failure, for example through a durable atomic state update, or establish the retry condition in §4.4. Setting a value to 1 twice in succession leaves 1. A retry after another writer set 2 undoes that writer’s change. If another service performs the effect, it too must provide the guarantee. A local record alone leaves a gap at a crash.

#### CMP.14:5.3 - An acquisition order removes a waiting cycle

Two computations need exclusive resources `L` and `R`. A obtains L and waits for R; B obtains R and waits for L. Both acquisitions were locally valid, but neither computation can proceed to release its first resource.

Choose one strict total order, `L<R`, and require both computations to acquire L before R. More generally, each computation acquires resources in strictly increasing order and releases them after its finite protected work. It waits only for these resource acquisitions.

A resource-wait cycle would require a strictly increasing sequence of resource positions to return to its starting position, which is impossible. The construction therefore excludes deadlock of this acquisition form. A waiting computation can still be postponed indefinitely by unfair grants. A starvation-freedom claim additionally needs a suitable grant policy and progress by holders; a bounded waiting time needs further bounds on their work and scheduling.

**Changed condition:** introduce a callback while holding R that tries to acquire L. This violates the shared order and can restore a cycle. Move the callback outside the protected region or redesign the acquisition protocol and its argument.

#### CMP.14:5.4 - Include an observed effect of a pending call

An initially empty FIFO queue has this history: A calls `enqueue(7)` at t=1; B calls `dequeue()` at t=2 and receives 7 at t=3; A has not returned by t=4. Comparing only completed operations would leave a dequeue from an empty queue.

For the comparison, append A's response at t=5. The sequential order `enqueue(7); dequeue() returns 7` is legal. For example, their effects can be placed at t=1.5 and t=2.5, within their call/response intervals. This is a witness for the finite history; it supplies no promise that A will eventually respond when the program runs.

If there is no enqueue call at all, appending responses cannot invent one: a dequeue returning 7 from the empty queue remains invalid. If A instead returned at t=2 before B called at t=3, the sequential order must keep A before B. Pending-call completion thus preserves both the observed values and the order already imposed by completed calls.

### CMP.14:6 - Bias-Annotation

Sequential intuition can hide an interleaving between a read and its use. An atomic-looking API can hide a smaller implementation primitive. A successful retry demonstration can hide the uncertainty introduced by a lost reply or restart. Recover the transitions and observations the implementation permits before assigning the result of a simpler model to them.

### CMP.14:7 - Conformance Checklist

- The combined result includes the intermediate observations and eventual responses its recipients need. Observations that must refer to one revision, request or execution retain that connection in the joint history.
- The model states atomicity, visibility, communication and admitted environment changes where they affect the argument.
- Initial conditions and each relevant component or environment step support the shared invariant or protocol relation.
- A proposed repair changes the offending interaction and its general transition family.
- Progress uses named scheduling, delivery and failure assumptions; a finite timeout has its own qualified outcome.
- A replacement preserves the observations, choices and progress required by its receiving context, with physical realization checked where that correspondence matters.

### CMP.14:8 - Common Anti-Patterns and How to Avoid Them

| Tempting move | Failure | Useful repair |
| --- | --- | --- |
| Compose isolated correctness results | Another component invalidates a locally established fact. | Test the permitted interference against that fact. |
| Treat a read-modify-write statement as indivisible | Interleaving can lose an update. | Construct or justify the required atomic operation. |
| Infer failure of the effect from a missing reply | The effect may have happened before the reply was lost. | Use the request ID or other evidence linking the operation to this request. Return any established result and say what is still pending or unknown (§4.5). Retry only if the required effect and reply are preserved even if the earlier attempt completes (§4.4). |
| Infer eventual response from absence of a bad state | All participants may keep waiting. | Establish an enabled progression and its fairness conditions. |
| Assume each component progresses because the other does | The circular assumptions may admit no first move. | Derive progress from initial enabling and justified dependencies. |
| Hide a changed memory or crash model in an implementation detail | The former permitted executions no longer cover the implementation. | Reconstruct the affected interaction and preservation argument. |

### CMP.14:9 - Consequences

The reader can construct an interaction protocol, locate a failed order, and explain which whole-computation property follows. An invariant, counterexample or progress argument supports division of algorithmic work while exposing the assumptions shared across components.

Coordination can add waiting, retries, retained state or stronger primitives. Sometimes changing the required observation admits a cheaper useful composition. The improvement is conditional on the receiving computation accepting that changed result.

### CMP.14:10 - Architectural Rationale

Mathematical composition supplies an operation for combining descriptions. Computational composition must also establish how the resulting process runs and what other processes can observe. Interference makes a component's admissible context part of its meaning.

Which interaction can defeat the result? Trace a required observation to the steps that supply it. Try inserting another allowed step where it can upset their agreement. If it can, change the interaction that permits the mismatch (§§4.3–4.4). An atomic conditional update can prevent the use of a stale value. Remembering the request and result together with the effect can protect a retry. A common acquisition order can prevent a resource cycle. Justify allowed histories and progress separately. To compare working methods, trace what each participant reads, changes or waits for. Look for intervening changes and cycles of waiting. Where a request can be retried, follow it through assignment, action and acknowledgement. Check what another attempt could repeat and how the participants could recognise the first attempt and its effect.

### CMP.14:11 - SoTA-Echoing

How should local computations be combined without losing the required whole behavior? **Adopt** the separation of state/action description, refinement, progress and environment-dependent composition in Lamport's [*A Science of Concurrent Programs*](https://lamport.azurewebsites.net/tla/science-book.html), chapters 3, 4, 6 and section 8.2. It supports :4.2–4.6. Its composition discussion exposes the circularity of proving each component's eventual success by assuming the other's. A direct global invariant remains a serious simpler choice for small interacting systems; a component proof becomes useful when its explicit environment assumptions reduce repeated reasoning. The accepted cost is recovering those assumptions. Changes in observed behavior or progress premises reopen the choice.

When reasoning about a concurrent implementation by using an abstract atomic specification, **adapt** the composition-sensitive account in [Oliveira Vale, Shao and Chen](https://flint.cs.yale.edu/flint/publications/ctlinear-jacm.html). It relates linearizability, locality and observational refinement through explicit composition operations. For the observation and replacement questions in :4.1 and :4.6, identify the client context and establish that its observations with the implementation are permitted by the abstract specification. The specification may permit additional behavior. A short history/linearization-point argument is sufficient for :5.1; the richer algebra is useful when it reduces the work of proving the composition correct. It does not automatically preserve progress or supply an implementation. A new interaction context can reverse the choice.

Which interference may a component assume? **Adopt** the memory-model parameterization demonstrated by [Lahav and colleagues' rely/guarantee treatment of causally consistent shared memory](https://arxiv.org/abs/2305.08486) as a boundary on :4.2–4.3. Sequential interleaving is a convenient comparator, while weaker visibility needs a compatible semantics and reasoning rules. Retaining the simpler model is justified when the implementation supplies its conditions. Otherwise synchronization, the algorithm or the claimed observation must change.

When restart is admitted, **adapt** the explicit crash-aware observation in [*Linearizability with Crashes*](https://flint.cs.yale.edu/flint/publications/crashlin.html) for :4.2 and :5.2. A no-crash history can omit the retained-state distinction that recovery needs. A durable coordination protocol incurs persistence and recovery costs. If the task permits an uncertain result, returning it can cost less. Another option is to justify safe repetition under §4.4. The framework distinguishes forms of crash-aware correctness. Change the failure model or the effect's location and reconsider the corresponding claim.

### CMP.14:12 - Relations

- **MATH.17 and MATH.18:** supply composition of operations and interpretation between accounts; this method constructs their interacting computational execution.
- **CMP.3 and CMP.10:** supply dependency scheduling and data representations; interference can change the operations those representations must support.
- **CMP.4 and CMP.13:** supply exploration and qualified abstraction for the composed state or trace system.
- **CMP.12:** supplies interpretation and behavior-preserving translation when the component's executable description changes.
- **C.29.2 and C.29.3:** supply computational formulation and realization, including whether the modeled primitives and resource conditions are available.
- **C.11.DUA:** governs the worth of stronger analysis or testing for the proposed use.

### CMP.14:End

## CMP.15 - Compose Independent Extensions of Data Variants and Operations

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.15:1 - Problem frame

**Use this when** different contributors must add new forms of data and new operations on those forms without repeatedly changing one another's modules. An expression language may gain a binding construct while an independently developed analysis gains an operation for finding free variables. Each addition works with the old core; using the analysis on the new construct still needs a meaning and an implementation.

Start by choosing the combinations the receiving application must support. Find the first required combination whose implementation is absent or whose selection is unclear, and provide the joining contribution that knows both additions. The useful result is a composed set of operations with explicit coverage, selection rules and preservation conditions. A small composition can be assembled and examined directly; a promise about arbitrary future additions requires stronger interfaces and checking.

This method concerns computational data variants and operations. The reader can follow a recursive function and distinguish a data constructor from an operation that processes it. CMP.12 explains how to derive an interpretation and its correspondence with the intended meaning. The construction here keeps independently supplied additions composable.

Keep a closed representation and ordinary functions when one owner can maintain the required cases affordably. If only the data variants change, methods attached to those variants may suffice. If only the operations change, functions over a stable closed data type may suffice. Independent extension on both axes earns its additional machinery when those simpler arrangements obstruct changes the application needs.

### CMP.15:2 - Problem

How can independently added data variants and operations be used together while preserving established combinations, detecting unsupported or conflicting combinations, and keeping the cost of extension bounded?

A new data variant and a new operation create a possible intersection that neither author knew. An automatic loader can connect an existing implementation, but that intersection may have no implementation yet. A generic traversal can return a value of the right type while computing the wrong meaning. A new dispatch rule can also redirect an old call without changing any old source file. The construction must address these different failures instead of treating successful registration as sufficient composition.

### CMP.15:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Independent contribution and shared meaning | Contributors can edit their modules independently. Each new intersection still needs a definition that works for both modules. |
| Openness and coverage | A receiving application needs known behavior for its admitted inputs; future contributions can introduce cases outside that promise. |
| Reuse and recursive reach | An old handler should remain reusable when a new form occurs below it, while recursive calls must reach the assembled implementation. |
| Early checking and late composition | Static interfaces can expose missing capabilities before execution; late selection permits further combinations and introduces visibility and loading conditions. |
| Extension and preservation | Adding a body is easy; showing that old calls still select equivalent behavior depends on the dispatch and effect model. |
| Flexibility and total cost | Generic interfaces, joining bodies, diagnostics and deployment can cost more than maintaining a closed set of cases. |

### CMP.15:4 - Solution

Construct the semantic intersection before relying on the mechanism that binds it. Identify the required combinations. If the application fixes the representation, work out how to supply and select the missing bodies there. Otherwise choose a representation that supports those combinations. Assemble the contributions and establish what they guarantee. When choosing or comparing designs, consider whether a simpler one would meet the same requirements (§4.7). Section 5 develops one binding example in executable and typed forms.

#### CMP.15:4.1 - Select the two extension axes and required combinations

Name the data variants and the operations separately. For an expression language, `Literal`, `Variable`, `Add` and `Let` are variants; evaluation and free-variable analysis are operations. A variant description gives its fields and their meaning, including which fields contain further expressions and where a name is bound. An operation description gives its inputs, result and intended meaning.

Choose the receiving application before requiring every conceivable combination. An evaluator may accept `Let` while an exporter intentionally accepts only arithmetic expressions. That restriction can be adequate if inputs are checked before export and the unsupported case is reported. If the exporter promises the full language, the missing `Let` case is an unfulfilled obligation.

For finite sets of variants `V` and operations `O`, let `R` be the required pairs drawn from `O × V`. Obtain `R` from admitted inputs and reachable calls, not just the constructors seen at the roots of sample expressions. An old `Add` can contain a new `Let`. An operation can invoke another operation, so its dependencies may enlarge the required set. For each included pair, cover the calls its body can make on all admitted arguments and in every context in which the pair can be reached. If a new argument or binding can make the same body call another operation, revisit it for that possibility. To get a finite upper bound, you can include every pair the body could call in any context, then do the same for each newly included pair. When the starting calls are covered and every included pair calls only included pairs, induction on the sequence of calls gives coverage. This can include more implementations than actual executions need. To obtain a result, show why the calls terminate or solve their joint recurrence (CMP.3). Mutual calls on the same input can loop even with both implementations present.

A conservative complete set is often cheaper than proving that a difficult pair is unreachable. When reachability depends on arbitrary program behavior, a small collection of successful runs does not settle it. Where the application permits it, restrict the input language, require an explicit capability before the call or report a checked failure before consequential effects. State what remains supported. If an excluded input still requires a result, supply that case or seek an agreed change in scope.

Reuse adequate constructor meanings and operation rules. If these remain unclear, use CMP.12:4.1–4.2 to construct the interpretation; NOT.2 and NOT.3 supply expression structure and meaning when the notation itself is being designed. Return the resulting rules to this composition rather than inferring them from a dispatch key.

#### CMP.15:4.2 - Assign and provide the joining contribution

A data-extension author supplies the new variant and the operations that the extension promises. An operation-extension author supplies that operation for the variants it promises. For a required intersection unknown to both authors, obtain a body whose behaviour satisfies both agreements. Either author or an integrator can supply it. Several contributors can also produce it together when the meanings of the variant and the operation reach the implementation and its check. Establish how the application obtains the body and why its behaviour follows from those meanings.

Supply the implementation and show why its behaviour follows from the variant and operation meanings in the required context, including the operations it calls. To distinguish it from a plausible alternative, look for a permitted input on which the two differ. Try an old rule on the new variant, varying a field whose meaning that rule ignores (§4.3). If the old rule still gives the required behaviour throughout, it may already supply the implementation. Place the joining contribution in a module that can depend on both additions without making either old module depend on its future users. The original contributions remain independently usable on their established cases.

Shared construction can replace many individually written bodies when its law applies. A structural fold, for example, combines results already obtained for children. It is useful when that summary suffices for the operation. Binding, control, object identity or effects can require additional information or a different recursion. If a child needs context that its parent will determine later, try returning a function of that context. Check when the parent supplies it and whether delaying the work preserves the required effects (§5.3). Establish what the generic rule preserves before deriving a new intersection from it.

Check whether the implementation environment permits the intended contribution. Some languages restrict implementation of an externally defined interface for an externally defined type. A local wrapper, an explicit object containing the operations, or a contribution maintained by one interface owner can then provide the join. These choices change representation, calling conventions or maintenance; they do not remove the semantic obligation.

When the contributions will be supplied as independently maintained extensions, use SYSE.27 to arrange a reproducible contribution, its dependencies and its support. Bring that obtainable implementation back here. Package availability is necessary for execution but does not establish the meaning of its operations.

#### CMP.15:4.3 - Derive the new operation from the variant's meaning

Start with what the operation must return or do on the new variant. From the variant’s meaning, determine how its parts contribute to that result or effect. For structured data, identify the fields used, their order and the bindings or state each needs. Pass that context to the operations on those fields. Before combining the results, apply the changes that concern only particular fields. Moving a transformation past the combination requires that the combined information still determine the required answer.

To find missing information, hold the proposed summaries and other inputs to the combination fixed. Can the required result still differ? If so, any rule on these inputs would have to give the same answer to both. Retain the relevant distinction in the field results or supply it as context. If no such difference is possible, still give an effective way to obtain the answer from those results.

Consider the nonrecursive lexical construct `Let(name, value, body)`. The value is evaluated in the incoming environment; the name is then bound locally while evaluating the body. The binding does not govern occurrences inside its own value expression.

Free-variable analysis returns the names with lexically free occurrences. It is not, in general, the smallest set of external values on which a particular execution depends. For the old forms its rules are:

```text
FV(Literal(k)) = {}
FV(Variable(n)) = {n}
FV(Add(a,b)) = FV(a) union FV(b)
```

To derive the missing rule, divide the occurrences by field. Every free occurrence in `value` remains free in the whole `Let`, because the new binding does not reach that field. In `body`, the new binding captures free occurrences of its own name; other free occurrences remain free. Therefore:

```text
FV(Let(n,v,b)) = FV(v) union (FV(b) minus {n})
```

For `let x = 2 in x + y`, the value contributes no free names and the body contributes `{x,y}`; removing the body's bound `x` leaves `{y}`. Unioning every child's result would return `{x,y}`. Both results are sets of names, so an ordinary result-type check cannot choose between them.

The location of the subtraction matters. For `let x = x + 1 in x + y`, the `x` in the value refers to the incoming environment. The whole expression has free names `{x,y}`. Subtracting `x` after unioning both fields would incorrectly return only `{y}`.

For another constructor, repeat this derivation from its rules. A recursive binding has different scope; a branch may require preserving which child is evaluated; a graph analysis may require identity and a fixed-point computation. Use the relevant CMP.12 interpretation or other supplied operation to obtain those facts, then implement the intersection. A common syntax shape alone does not justify copying this `Let` rule.

#### CMP.15:4.4 - Bind one applicable body and keep recursion open

Assemble contributions under an explicit selection rule. The simplest rule uses an exact pair `(operation, variant)`. Reject two bodies for the same pair unless the composition explicitly selects one before assembly. Silently letting the last loaded body win makes loading order a semantic decision.

If selection uses subtyping or predicates, determine which bodies apply and how one is chosen. No applicable body means missing support. Several applicable bodies can be acceptable when one is uniquely more specific under the declared rule; incomparable best candidates leave ambiguity. An explicit body for their intersection, a restriction of applicability or an explicit composition-level choice can resolve it. Each repair still needs a semantic justification.

For recursive data, pass recursive requests through the assembled operation. One simple interface is:

```text
run(operation, expression, context):
    body = select(operation, expression.variant)
    return body(run, expression, context)
```

The body receives `run` as its recursive entry. Thus an old `Add` handler can process a `Let` child using the new body selected by this composition. Calling a private old evaluator from that handler would close recursion over the old cases and defeat the extension. For an algebraic construction that receives already interpreted children, the parameterized algebra performs the corresponding composition during term construction; CMP.15:5.3 shows that alternative.

Connect dependencies between operations in the same manner. If an analysis calls a printer, choose which printer it uses, its required variants and the result it returns. If the analysis still calls its obsolete private printer, redirect that dependency to the selected printer.

Keep the composed selection stable for the execution being qualified. With a copied exact-key table, later additions to a source collection need not alter that table. Shared mutable state inside a handler still can alter behavior. If the application replaces methods during an execution, qualify visibility and interaction through CMP.14 rather than assuming that a successful assembly settles them.

#### CMP.15:4.5 - Choose checking and binding conditions separately

Choose when contributions become connected and when the required obligations are checked. These are distinct decisions: dynamic composition can carry static constraints, and early registration can still leave semantic errors until execution.

| Needed guarantee | What must support it |
| --- | --- |
| Old source modules remain unchanged | The extension and joining modules use published interfaces; composition happens outside the old modules. |
| Modules can be checked and compiled separately | The language and build arrangement expose sufficient interfaces, constraints and dependency information without requiring all implementation sources together. |
| A required missing body is found before execution | A static capability requirement or a complete composition check covers the admitted combinations and their dependencies. |
| Old behavior is preserved | Old calls retain suitable bodies and assumptions, with an argument over the observations promised. |

A static realization can express each operation as an implementation of a constructor signature. A term using `Let` requires that extended signature. An implementation of only the old signature cannot be supplied to it without failing the relevant type requirement. CMP.15:5.3 gives the bodies and the rejected combination. This establishes availability and type compatibility only to the extent enforced by the chosen language; an unchecked cast can conceal the missing obligation. Correctly typed but wrong `FV(Let)` remains possible.

A dynamic realization can collect explicit bodies, reject conflicts and compare their keys with `R` before running any handler. Missing pairs then fail during composition rather than halfway through an effectful operation. The check is complete for `R`; it covers the application only if `R` covers its reachable uses. Guard calls outside that scope. Loading another extension requires constructing or qualifying another composition.

Keep three failures distinct:

| Failure | Diagnosis and useful repair |
| --- | --- |
| No applicable implementation | Supply the missing body, make an existing body available, or state the narrower use you can support. If that leaves a required case out, seek agreement to revise the scope (§4.1). |
| No unique selected implementation | Resolve the conflict or ambiguity by a stated selection, applicability or intersection rule. |
| One selected implementation returns the wrong meaning | Repair its semantic rule and dependent uses; availability and ordinary types have not established correctness. |

Malformed input, an unbound variable and a language-defined arithmetic error are errors of the represented language or its inputs. A loaded method that is not visible to the running computation is a binding or visibility issue. Diagnose those conditions separately from a missing semantic implementation.

The historical *expression problem* asks for stronger properties than practical plug-in loading alone, including static type safety and extension without recompiling existing code. [Wadler's formulation](https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt) supplies those comparison criteria. Use the name as a search cue; state which properties the construction achieves.

#### CMP.15:4.6 - Establish preservation on the promised old uses

Preserve the old meanings as well as the old files. For each established operation, compare which body an old input selects after extension and which dependencies that body invokes. A new, more specific method can redirect an old call in a subtype-based dispatcher. Disallow that override, explicitly retain the earlier selection, or treat it as a behavior change requiring its own correspondence.

For a pure tree interpreter with exact keys, a useful preservation argument is available. Suppose the old keys still select the same bodies, the old expressions contain only old constructors, and primitives, environments and dependent operations retain their meaning. A leaf obtains the same result. At a compound old node, induction gives the same child results, and the unchanged body combines them in the same way. Every finite old expression therefore retains its result. This argument depends on those premises; unchanged source text alone does not prove them.

If the input grammar admits a new form under an old constructor, establish what that combination means. Old-use preservation only covered expressions admitted before the extension. A trace of the new call or an argument about all reachable calls can show how recursion reaches the intended implementation. A flat family of forms may require only its admitted operation–form pairs.

When effects, failures or concurrent replacement matter, use the observations and correspondence from CMP.12 and the interaction method in CMP.14. Preserving a returned number may leave an extra effect or a changed failure observable. Selected tests can expose such differences; a promise for an entire class of executions needs an argument at that scope.

#### CMP.15:4.7 - Bound the cost and choose an adequate composition

When you need to estimate or compare costs or check a resource limit, count the work that the architecture moves as well as the work it removes. Independent authors avoid editing a central list, but each required intersection still has to be written or derived. Allow for connecting dependencies, diagnosing rejected compositions and supporting the result. A generic derivation can reduce the number of bodies. Its applicability and exception handling still have a cost.

For an exact-key table with `H` supplied bodies and `Q` required pairs, insert each body once and look up each required pair. This takes order `H + Q` dictionary operations and order `H` table space, apart from the inputs and any diagnostics. Count any extra copies too, such as a set built from the required pairs. If insertions take amortized expected constant time and lookups take expected constant time, assembly and checking take expected time of order `H + Q`. Each recursive dispatch adds a lookup. Count execution of the bodies separately. Evaluation may copy environments. For free-variable analysis, suppose a set of up to `K` names can be copied or combined with another such set in time `O(1 + K)`. A bounded number of these operations per node over `N` visits then costs `O(N*(1 + K))` in total. Repeated copying of large sets can dominate traversal. Large-integer arithmetic and representation conversion have their own costs.

A static representation can move selection into compilation or construct terms through operation dictionaries, but it can introduce interface complexity, generated instances, code size, specialization and build dependencies. A dynamic representation adds assembly, visibility, possible runtime failures and often indirect calls. To decide which costs less, measure or derive the relevant totals for the same workload.

To test a closed design, check what changes the application must allow. For a required or anticipated extension, trace which modules the developer would have to edit and who can make those edits. If contributors must be able to extend the design independently, can each add the promised variants or operations without editing the others’ modules? Rule out a design that fails a required change and show where it fails. If a comparison is due, compare the viable alternatives on the same cases. For four stable variants, two fixed operations and one maintainer, two exhaustive functions may be easier to understand and maintain than a registry and its coverage description. They still need the correct `Let` rule. Conversely, repeatedly editing another team's module for each new operation or variant gives independent composition a concrete benefit. Use SYSE.23 when the broader engineering choice needs comparison of anticipated changes and their complete cost.

When one adequate construction suffices, prefer a simple one. You can stop once you have established that it provides the required operations under the admitted inputs and extension conditions. If a minimum is required, state the measure of size and rule out smaller admissible constructions. Identify unsupported cases so that users know the limits of the composition. Reopen the selection when a new required pair, operation dependency, binding rule, loading condition or change workload invalidates it.

### CMP.15:5 - Archetypal Grounding

#### CMP.15:5.1 - Find the absent intersection before connecting it

Start with integer expressions `Literal`, `Variable` and `Add`, together with evaluation. Contributor A adds nonrecursive lexical `Let` and its evaluation. Contributor B independently adds free-variable analysis for the original forms.

| Variant | Evaluation after A's extension | Free-variable analysis after B's extension |
| --- | --- | --- |
| Literal | Return its integer. | Return the empty set. |
| Variable | Look up its name in the incoming environment. | Return its name as a singleton set. |
| Add | Evaluate both children and add their values. | Union the children's free-name sets. |
| Let | Evaluate the value in the incoming environment, then the body with one local binding. | Not yet supplied. |

If the application accepts all four variants for both operations, seven available bodies leave one required pair absent. The joining contributor derives the eighth body as in CMP.15:4.3. For `let x = 2 in x + y`, evaluation under `y = 4` is 6 and free-variable analysis is `{y}`.

Changing the question to evaluation alone makes the seven-body composition sufficient for that operation. This is a legitimate narrower use, not a repair of the still-unsupported analysis. Changing the binding to recursive `Let` reopens both its evaluation and free-variable rule.

#### CMP.15:5.2 - Assemble and run the contributions with exact keys

The following Python 3 implementation handles finite, well-formed expression trees within the available recursion and memory limits. Tuple tags stand for already parsed constructors. It has no parser, effects, method replacement or static type checking. Environments are maps from names to integers; missing names raise `UnboundName`. Set-valued results are compared by membership.

Each contribution is a sequence of explicit bodies. The assembler copies them into a private table, rejects repeated keys and checks any declared required pairs before invoking a handler.

```python
class MissingCase(Exception):
    pass

class MissingCoverage(Exception):
    pass

class ConflictingCase(Exception):
    pass

class UnboundName(Exception):
    pass

def lookup(environment, name):
    if name not in environment:
        raise UnboundName(name)
    return environment[name]

def compose(*contributions, required=()):
    bodies = {}
    for contribution in contributions:
        for operation, variant, body in contribution:
            key = (operation, variant)
            if key in bodies:
                raise ConflictingCase(key)
            bodies[key] = body
    missing = set(required) - bodies.keys()
    if missing:
        raise MissingCoverage(frozenset(missing))

    def run(operation, expression, environment=None):
        key = (operation, expression[0])
        if key not in bodies:
            raise MissingCase(key)
        context = {} if environment is None else environment
        return bodies[key](run, expression, context)
    return run

base = [
    ("eval", "lit", lambda r, e, env: e[1]),
    ("eval", "var", lambda r, e, env: lookup(env, e[1])),
    ("eval", "add",
     lambda r, e, env: r("eval", e[1], env) + r("eval", e[2], env)),
]
data_extension = [
    ("eval", "let",
     lambda r, e, env:
         r("eval", e[3], {**env, e[1]: r("eval", e[2], env)})),
]
operation_extension = [
    ("free", "lit", lambda r, e, env: set()),
    ("free", "var", lambda r, e, env: {e[1]}),
    ("free", "add",
     lambda r, e, env: r("free", e[1]) | r("free", e[2])),
]
joining_contribution = [
    ("free", "let",
     lambda r, e, env: r("free", e[2]) | (r("free", e[3]) - {e[1]})),
]
wrong_join = [
    ("free", "let",
     lambda r, e, env: r("free", e[2]) | r("free", e[3])),
]

old = ("add", ("lit", 2), ("var", "x"))
term = ("let", "x", ("lit", 2),
        ("add", ("var", "x"), ("var", "y")))
required = {
    (operation, variant)
    for operation in ("eval", "free")
    for variant in ("lit", "var", "add", "let")
}

baseline = compose(base)
partial = compose(base, data_extension, operation_extension)
assert baseline("eval", old, {"x": 3}) == 5
assert partial("eval", term, {"y": 4}) == 6

try:
    partial("free", term)
except MissingCase as error:
    assert error.args[0] == ("free", "let")
else:
    raise AssertionError("The absent body was not reported.")

try:
    compose(base, data_extension, operation_extension, required=required)
except MissingCoverage as error:
    assert error.args[0] == frozenset({("free", "let")})
else:
    raise AssertionError("Coverage checking admitted an absent pair.")

incorrect = compose(base, data_extension, operation_extension,
                    wrong_join, required=required)
assert incorrect("free", term) == {"x", "y"}

complete = compose(base, data_extension, operation_extension,
                   joining_contribution, required=required)
assert complete("free", term) == {"y"}
assert complete("eval", term, {"y": 4}) == 6
assert complete("eval", old, {"x": 3}) == baseline("eval", old, {"x": 3})

embedded = ("add", term, ("var", "x"))
assert complete("eval", embedded, {"x": 10, "y": 4}) == 16
assert complete("free", embedded) == {"x", "y"}

outer_name = ("let", "x",
              ("add", ("var", "x"), ("lit", 1)),
              ("add", ("var", "x"), ("var", "y")))
assert complete("eval", outer_name, {"x": 10, "y": 4}) == 15
assert complete("free", outer_name) == {"x", "y"}

shadowed = ("let", "x", ("lit", 2),
            ("let", "x", ("add", ("var", "x"), ("lit", 1)),
             ("add", ("var", "x"), ("var", "y"))))
assert complete("eval", shadowed, {"y": 4}) == 7
assert complete("free", shadowed) == {"y"}

try:
    compose(base, data_extension, operation_extension,
            joining_contribution, wrong_join, required=required)
except ConflictingCase as error:
    assert error.args[0] == ("free", "let")
else:
    raise AssertionError("Two bodies for one pair were accepted.")
```

The absent pair can be found at use or, when `required` is supplied, during assembly. The wrong join passes coverage and returns a set, yet fails the semantic requirement. Supplying both joins fails before any handler runs.

An operation can also depend on another operation rather than only on its own recursive calls. Suppose `IsClosed(e)` asks whether `FreeVariables(e)` is empty. For each admitted variant, its body calls the assembled free-variable operation: `lambda r, e, env: not r("free", e)`. The required set for this use contains both `IsClosed` and `FreeVariables` on all four reachable variants; evaluation is unnecessary. Supplying every `IsClosed` body without `FreeVariables(Let)` must therefore fail coverage before execution. This dependency closure is chosen from the bodies' calls; the assembler does not infer it.

For `let x = 2 in x`, the correct free-variable join returns the empty set, so `IsClosed` returns true. The wrong union returns `{x}`, so `IsClosed` returns false even though all required bodies are present. Both the missing dependency and the wrong meaning propagate into the receiving operation. Calling a private older analysis would evade the selected join instead of repairing either failure.

The `embedded` case sends a new `Let` through an unchanged `Add` body. Its sibling variable `x` still reads the outer value 10 because the `Let` handler extends a copy of its incoming environment. The `outer_name` and `shadowed` cases distinguish the binding rules: the value expression sees the incoming binding, while the body sees the new one.

For this grammar, all recursive calls stay within the declared eight pairs. Coverage checking therefore settles absence for these two operations over well-formed trees of the four constructors. It establishes neither the meaning of a body nor static type safety. Arbitrary supplied Python functions could mutate external state or call other operations; those would need an enlarged dependency account and preservation conditions. The induction in CMP.15:4.6, rather than the finite assertions alone, explains preservation for all old trees under the stated pure semantics.

#### CMP.15:5.3 - Express the same obligation through a typed signature

A static alternative represents a term by its use of constructor operations. Instead of first constructing a stored tree and then dispatching on it, the term receives an algebra: a collection of constructor functions whose common result type `R` is chosen by the interpretation.

The notation below is typed pseudocode. `Base<R>` and `LetPart<R>` are records of functions; `&` requires both sets of fields. It specifies the constraints a realization must enforce.

```text
Base<R> = {
    literal: Integer -> R,
    variable: Name -> R,
    add: (R, R) -> R
}
LetPart<R> = {
    let_: (Name, R, R) -> R
}

old<R>(a: Base<R>): R =
    a.add(a.literal(2), a.variable("x"))

extended<R>(a: Base<R> & LetPart<R>): R =
    a.let_("x", a.literal(2),
           a.add(a.variable("x"), a.variable("y")))

withLet<R>(base: Base<R>, part: LetPart<R>):
        Base<R> & LetPart<R> =
    {literal = base.literal, variable = base.variable,
     add = base.add, let_ = part.let_}
```

For evaluation with all free names bound to integers, choose `R = Environment -> Integer`. The result of constructing each subexpression is a function awaiting its environment. This delays lookup until the expression's binding context is known. Let `extend(env,n,k)` return a new environment that maps `n` to `k` and otherwise agrees with `env`.

```text
evalBase: Base<Environment -> Integer> = {
    literal = k -> (env -> k),
    variable = n -> (env -> lookup(env,n)),
    add = (f,g) -> (env -> f(env) + g(env))
}
evalLet: LetPart<Environment -> Integer> = {
    let_ = (n,v,b) -> (env -> b(extend(env,n,v(env))))
}
```

For free-variable analysis, choose `R = Set<Name>`:

```text
freeBase: Base<Set<Name>> = {
    literal = k -> {},
    variable = n -> {n},
    add = (a,b) -> a union b
}
freeLet: LetPart<Set<Name>> = {
    let_ = (n,v,b) -> v union (b minus {n})
}

old(freeBase) = {"x"}
extended(withLet(freeBase, freeLet)) = {"y"}
extended(withLet(evalBase, evalLet))({y = 4}) = 6
```

The expression `extended(freeBase)` lacks the required `let_` field and is rejected in a realization that enforces these record constraints. The operation author can keep `freeBase` unchanged; the joining contributor supplies `freeLet`, and the application assembles them with `withLet`. A wrong `freeLet` returning `v union b` has the required type, demonstrating the same semantic limit as the dynamic example.

Here `withLet` copies only the old constructor functions and supplies one new field, so it does not silently override an old field. A richer composition with overlapping signatures needs its own explicit selection rule. Interface union alone does not combine implementations. The chosen language must also support any promised separate compilation; satisfying these mathematical signatures does not establish how a build system handles dependencies.

This representation suits operations expressible through the supplied constructor algebra. Context-sensitive evaluation works because its result is an environment-taking function. An operation needing raw child identity, multiple interacting analyses or cyclic data can need richer results, additional operations or a different representation. Previously serialized trees require a reader that recognizes the extended syntax and applies the right constructor functions; adding `LetPart` does not update an old parser.

#### CMP.15:5.4 - Stop when independent extension has no useful payoff

Start with the three original forms of §5.1 and two exhaustive functions for evaluation and free-variable analysis. A maintainer allowed to change the closed type and both functions can add `Let` to the type, implement its case in each function and check both cases against the binding rule. Keep this closed design if it suffices. If independent authors must now add variants and operations without changing each other’s modules, those edits cease to be available. Reconsider the interfaces and who can supply each new intersection (§4.7).

### CMP.15:6 - Bias-Annotation

The worked construction favors explicit finite syntax and pure operations because their dispatch and preservation can be inspected directly. Opaque foreign data, cyclic structures, effects and live method replacement need additional representation or interaction arguments. Do not transfer the tree induction to them solely because their implementation also uses handlers.

The method also makes integration work visible. Contributors who each test only their own extension can underestimate the cost of intersections that appear only in the receiving application. Conversely, anticipated openness can be overvalued when stable requirements make a closed representation adequate.

### CMP.15:7 - Conformance Checklist

- The data variants, operation meanings and admitted receiving uses determine the required combinations, including nested forms and dependent operations.
- For each required new intersection, the application can obtain a body with grounds covering the variant and the operation, or its available uses explicitly exclude that combination.
- Generic derivation is justified by the operation's meaning, with binding, control or identity distinctions retained where material.
- The composition defines selection, reports missing support and rejects or resolves conflicts without accidental loading-order semantics.
- Recursive and dependent calls reach the implementation selected for the composition. A required answer comes from terminating calls or a justified solution of their cycle.
- Unchanged sources, separate checking and compilation, early coverage and behavior preservation have distinct stated grounds.
- A semantic counterexample can distinguish a present, uniquely selected but wrong body from a correct one.
- Old-use preservation covers the promised observations and assumptions. Where the new combinations admit nesting, its meaning and reachable calls are accounted for.
- If you compared designs, which ones meet the extension requirements? If you compared costs, did you count all the work each alternative requires? What needs revisiting if a required pair or binding rule changes?

### CMP.15:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Why it fails | Useful correction |
| --- | --- | --- |
| Register first, assume the new intersection exists | Neither independent author necessarily supplied the joint case. | Identify and obtain the joining body before qualifying the combination. |
| Fold every child by default | Binding or control can change how child results contribute. | Derive the rule from the constructor and operation meanings. |
| Recurse through the old private evaluator | A new form works at the root but fails under an old constructor. | Route recursive calls through the assembled operation. |
| Let import order select behavior | Deployment changes can silently change meaning. | Reject duplicate keys or make selection explicit. |
| Treat a successful lookup as correctness | A unique body can return a well-typed wrong result. | Use distinguishing semantic cases and a scope-appropriate argument. |
| Equate unchanged files with unchanged behavior | New dispatch rules or dependencies can redirect old calls. | Compare selection and observations on established uses. |
| Promise arbitrary future combinations from today's coverage check | Future variants and operation dependencies were not included. | Qualify the declared set and reassemble when it changes. |
| Buy openness for an unchanged closed problem | The extra interfaces and support have no receiving benefit. | Retain the exhaustive closed construction while it suffices. |

### CMP.15:9 - Consequences

Independent additions can remain useful without edits to their original modules, while the receiving application chooses the combinations it supports. Missing and conflicting combinations become diagnosable at a stated point. Semantic joining work has an explicit location instead of being hidden in a loader or left to each user.

The price is additional interfaces, composition and qualification. Static checking can move some failures earlier; dynamic composition can admit later choices. Neither removes the need to establish the operation's meaning. A closed design that meets the extension requirements may cost less to maintain across the changes you expect.

### CMP.15:10 - Architectural Rationale

The two-axis construction separates knowledge that can evolve independently from knowledge that must meet. A variant author knows the new form's structure; an operation author knows the analysis or transformation. Their future intersection becomes implementable when one contribution can use both. Keeping that contribution outside the old modules preserves their original dependency direction without pretending that the new meaning follows automatically.

The receiving composition bounds the promise. Requiring every possible pair would overstate some applications and make useful partial support expensive. Checking only examples would understate applications that admit arbitrary trees. The required set and its recursion dependencies connect those alternatives to the actual input language.

Exact-key dispatch is the simplest realization in the executable example because it makes absence, conflict and preservation easy to inspect. Subtyping and algebraic interfaces can remove other burdens but require their own resolution or typing conditions. The method therefore selects guarantees independently of binding time.

The semantic rule remains necessary under every realization. Derive what the operation must do on the new variant before relying on a successful lookup or a type check (§4.3). In §5 the scope of the binding determines which names remain free. The wrong union still returns a set in Python and has the required type in the typed version. CMP.12 remains the source of interpretation construction; this method organizes independently supplied extensions of that construction. CMP.14 becomes necessary when effects or changing visible methods alter the composed observations.

### CMP.15:11 - SoTA-Echoing

**How can both axes extend while missing capabilities remain visible?** For a language representable through constructor functions, **adapt** object algebras and typed tagless-final interpretation as the static line used in CMP.15:5.3. [Oliveira and Cook, 2012, sections 5 and 7](https://www.cs.utexas.edu/~wcook/Drafts/2012/ecoop2012.pdf) supply parameterized constructor signatures and explicit combination of implementations. [Kiselyov, sections 2.2–2.3](https://okmij.org/ftp/tagless-final/course/lecture.pdf) exposes the missing interpretation through constraints and treats deserialization separately. When independent changes are unnecessary, a closed data type with exhaustive functions may cost less. Include the cost of switching if a design is already in use. The algebraic construction in §5.3 lets contributors add new bodies without editing a central case definition. Reconsider it when raw structure access, cyclic data or interface complexity defeats the chosen representation.

**Can later composition retain static guarantees?** **Adapt** the separation of binding time from checking time in modern compositional programming. [Ye, Sun and Oliveira, 2024](https://yzsun.me/files/ICP-paper.pdf) develop operation dependencies and explicitly supplied extensions for imperative analyses. [Sun, Huang and Oliveira, 2025, sections 3.4 and 6.6](https://yzsun.me/files/CPC-paper.pdf) combine dynamic inheritance through merging with static checking and an implementation of separate compilation through interfaces. These are current research alternatives to treating every late-bound registry as the only open design. They motivate the independent guarantees in CMP.15:4.5; their language proofs do not prove arbitrary user operations correct, and the latter paper distinguishes the core formalization from further implementation features. Reopen a concrete realization when tool support, required effects or compilation obligations differ from those the chosen language supplies.

**How should overlapping bodies be resolved?** **Adopt** explicit resolution rather than import-order selection in CMP.15:4.4. The [Julia method documentation](https://docs.julialang.org/en/v1/manual/methods/) supplies a practical comparator: incomparable applicable methods need a disambiguating method, and newly defined methods have execution-visibility conditions. The exact-key table deliberately uses the simpler rule of rejecting duplicates. [Xu, Huang and Oliveira, 2025](https://sec-r.github.io/papers/oopsla25apartness.pdf) supply a serious research alternative to rejecting all overlap: apartness and guarded subtyping permit overlap that remains distinguishable at use. Those mechanisms still require supplied behavior. Compare again when useful compositions are rejected by the simpler rule or when a new method changes an established call.

**How does an independent join become available?** **Adapt** explicit extension modules from the current [Julia package-extension mechanism](https://pkgdocs.julialang.org/v1/creating-packages/#Conditional-loading-of-code-in-packages-(Extensions)) as a dynamic realization of CMP.15:4.2 and CMP.15:4.5. Loading the parent package and the specified dependencies triggers the extension. Its author must still supply the meaning and implementation of the new combination. When choosing how to supply a fixed set of extensions, compare assembly in advance with conditional loading. What work would you save if some dependencies never load? The [Rust coherence rules](https://doc.rust-lang.org/reference/items/implementations.html#trait-implementation-coherence) supply a limiting comparator: foreign-interface and foreign-type combinations are restricted, so a wrapper, explicit dictionary or owner-supported contribution may be necessary. A production guarantee for the assembled application needs grounds that cover the selected extensions and their behavior together. Reopen the packaging choice when ownership, compatibility or visibility changes.

### CMP.15:12 - Relations

- **CMP.12:** use its interpretation rules and correspondence argument when deriving a body or qualifying preserved behavior; return those results to the chosen composition.
- **CMP.14:** use its interaction construction when handlers share state, produce effects or change visibility during execution. Pair coverage alone leaves those observations unresolved.
- **CMP.2 and CMP.10:** supply recursive construction and representation cost analysis when the extension changes decomposition, storage or access.
- **NOT.2, NOT.3 and NOT.4:** supply expression structure, meaning and permitted transformations when a notation is being designed; the computational implementation here consumes those rules.
- **SYSE.23:** compares the engineering value and full cost of changeability when choosing an open architecture.
- **SYSE.27:** supplies the reproducible extension contribution and support arrangement when separately maintained modules are needed; the joining semantics remains the computational work described here.

### CMP.15:End

## CMP.16 - Construct Computational Units and Operations for a Required Whole

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### CMP.16:1 - Problem frame

**Use this when** you can state behavior that a computation must obtain, but the available units and operations do not yet give a workable way to obtain it. The difficulty can appear before implementation or after a change: separately sensible steps do not compose, a small unit discards information the join needs, or every client must repair the same invalid intermediate arrangement.

Design the computational units and their permitted operations together. Assemble the required whole and establish what its clients can do with it. If a join fails, determine what it needs and revise the unit, the operation or the conditions of assembly. Connect the chosen abstraction to an obtainable implementation. The result is a usable set of operations with grounds for the behavior of the whole.

For example, deciding whether each text fragment is locally balanced loses information needed to decide whether their concatenation is balanced. A richer fragment meaning can make the join both simple and general. In a continuing service, exposing separate count reads and writes can invite invalid combinations; a state-changing operation with an explicit admission rule can make a capacity condition maintainable. Neither remedy is selected by choosing a storage format alone.

The reader can follow operations on a state and an elementary invariant argument. C.29.2 supplies the computational question and the available model. MATH.17 supplies composition and its closure conditions; MATH.18 supplies interpretation between levels. CMP.2, CMP.10, CMP.12 and CMP.14 develop particular recursive, storage, interpretation and interaction contributions when the construction below needs them.

Keep units and operations that serve the work. Use CMP.10 directly when the operations are sufficiently known and only their representation needs improvement. Use CMP.13 when the question is how to obtain a cheaper sound analysis of a computation. This method instead constructs the units and operations used to obtain the behavior itself. It does not replace the subject inquiry that determines what behavior is useful.

### CMP.16:2 - Problem

How can units, operations and their assembly be constructed together so that the required computational whole can be obtained, understood and changed without inventing a missing connection at every use?

Starting only from small familiar operations can make the whole unnecessarily difficult. Starting only from an elegant abstract interface can hide an unimplementable operation or an excluded case. Work back from what a client should be able to do to the contributions that would make it possible. Then assemble the available operations and check what the client could do with their combined result.

### CMP.16:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Small units and sufficient meaning | A simpler unit can make composition cheaper or discard the distinction needed to compose correctly. |
| Valid construction and required coverage | Restricting constructors can preserve an invariant while excluding a case the work still needs. |
| A useful level and an obtainable implementation | Hiding detail helps a client only when the promised operations can be supplied below that boundary. |
| Local guarantees and shared behavior | Individually valid transitions can interfere or fail to make progress when combined. |
| Generality and cost | A universal interface can impose more work than a restricted one suited to the receiving use. |
| Preservation and deliberate change | Another representation can preserve behavior; another observation or operation can require a new abstraction. |

### CMP.16:4 - Solution

Construct a whole with proposed units and operations and establish what its clients can obtain under its implementation conditions. If the first construction suffices, its justification can complete the design. When a join or a permitted use reveals a missing contribution, revise the units and operations together. An existing interface can suffice if its operations support those uses within the available resources and any agreed restrictions.

#### CMP.16:4.1 - Recover the behavior and the freedom to change its construction

State what a recipient must observe or do with the result. Include consequential continuations: a value may later be updated, an object traversed, a description interpreted, or an event acknowledged. Distinguish a finite answer from continuing behavior. For a continuing computation, state what must always hold and what response must eventually occur under which environmental assumptions.

Recover the admitted cases and the available operations through C.29.2. Separate required behavior from an inherited implementation choice. A requirement to preserve order does not require an array; a capacity limit does not necessarily require exposing a mutable counter. Trace which connections the equipment permits, which format the parties agreed to exchange and which observations existing clients rely on. Check the proposed construction against each restriction that applies. If it would change what a client can observe, try the client's next operation with the changed result and check what the agreement allows.

Begin with a whole use that exposes the difficulty. Trace the uses that could coincide or depend on an earlier result. Establish from the clients’ work and any promises which must succeed together, which may be served independently and what results or resources they share. Hold a proposed unit fixed and change an allowed input, continuation or interaction that could change one of those uses. Keep distinctions whose loss would change the required observation or prevent its timely production. A direct argument covering the uses can already settle the choice. If a proposed change would answer a different question, return that difference to the receiver.

#### CMP.16:4.2 - Try the whole before fixing the units

Take a use from §4.1 and follow it from the first input to the required observation. Where one step supplies another, try treating what the next step needs from it as one unit. Include what must be passed on to another participant or remembered across a pause when either can occur. Sketch the operations needed to produce and use it. For a proposed operation on the new unit, sketch what it would receive and what it might return or change. Follow the next use to find what the caller has to be able to rely on, including when the operation could fail. Do not yet assume that the operation exists or costs one step.

Suppose each proposed part has supplied exactly its promised result. Attempt the next join or continuation. At the first missing contribution, identify the distinction or action that would make the join possible. Typical remedies have different grounds:

- Enrich a returned summary when the join needs information the part discarded. CMP.2 develops this for recursive construction.
- Introduce a compound unit when a relation between smaller items must be preserved by every permitted assembly. Check that the new constructor still covers the required cases.
- Change the operation boundary when separately exposed updates permit invalid states or repeated repair. Include the boundary's interruption and visibility assumptions.
- Pass context or postpone a choice when a part cannot correctly decide without information available at the join.
- Change the decomposition when obtaining the missing contribution would repeat the original difficulty or exceed the resource limit.

When the choice is still open or a comparison is commissioned, try a simple alternative alongside the favored design. Keeping the original units and checking the final result can be cheaper when invalid assemblies are rare and harmless. A stronger constructor is useful when it makes repeated use or reasoning materially easier.

#### CMP.16:4.3 - Give the proposed unit a meaning through its uses

Describe what a unit represents and which operations clients may perform. Include constructors, observations, transformations and combinations needed by the whole. State conditions of use: an operation can be partial, require ownership of a token, depend on an environment, or report failure. Such conditions must be obtainable and respected by the client, not hidden in a proof that the client cannot satisfy.

Decide which distinctions can be hidden. If two lower-level states represent the same unit, the permitted observations and continuations must respect that identification on the promised scope. A summary that forgets the order of items cannot support an arbitrary future order query. A mutable object and an independent copy may have the same current values but differ after a change. MATH.2 and MATH.18 supply the mathematical identification and interpretation questions; the construction here chooses what the computational client needs them to preserve.

For pure composition, state the operations and the laws the intended assembly uses. Associativity permits regrouping in order. An identity supplies an empty case. If you must undo a contribution, derive how to recover the remainder. An inverse is one way. CMP.10 §4.3 checks when the available summaries suffice without one. For stateful behavior, state admissible transitions and observations instead of forcing it into a pure algebra. For a language of descriptions, specify constructors and meanings. CMP.12 develops the corresponding interpreter or translation.

This is an abstraction boundary only when clients can use the stated operations without depending on hidden detail. If a client bypasses it by editing internal state or inspecting an undocumented encoding, trace which operation depends on that access. Give the client a supported way to perform any required operation before removing the bypass. Alternatively, agree on the access and account for its effects in the implementation argument.

#### CMP.16:4.4 - Obtain the operations and establish usable composition

Construct each required operation from available steps, or obtain a sufficiently qualified supplier. For a constructor, show how it produces a valid unit from admitted input, or how it detects and reports an unsupported input before the client relies on validity.

For an update, write the required effect on what the client can observe and the invariant on the next state. Hold fixed everything the operation must leave unchanged. Solve the resulting conditions for the fields the operation can write. Substitute the proposed values back into both requirements. Which current states and requests permit this update? Derive a test from the information available before it acts. If a concurrent change could invalidate that test, protect the relevant state until the update takes effect or validate and apply the change together (CMP.14). For a required request outside the resulting domain, try another update or representation.

Then establish the whole-forming claim. For a pure assembly, show that the join of admissible contributions has the required meaning and remains usable in the next join. Account for base and empty cases. For a transition system, show that initialization establishes the state condition and every permitted transition maintains it; include the environmental actions that can affect that condition. Induction can then cover arbitrary finite assemblies or execution prefixes under those premises. It does not by itself prove eventual response or cover an omitted operation.

Check coverage separately. Can every required input or behavior be obtained with these constructors and operations? Restricting a unit to internally balanced fragments, for example, would exclude valid whole texts split inside a nested expression. An invariant can be perfectly preserved while that restriction makes the construction unsuitable. Broaden the unit, change the assembly or report the limitation.

The construction may depend on a supplied primitive. Keep that dependency visible and return to C.29.3 when its realization is unsettled. CMP.14 establishes the permitted interference and progress when an operation must remain indivisible or coordinate participants. An abstract operation is a useful design result before that realization is available, but it is not yet an executable promise in that environment.

#### CMP.16:4.5 - Relate the new level to its implementation

For a deterministic state abstraction, let `I(c)` state that a concrete state `c` is valid, and let `alpha(c)` give its abstract meaning. Explain how initialization obtains a state satisfying `I`. For each abstract operation, begin with a related state and an admitted argument, follow its concrete implementation, and show that the resulting state remains valid and represents a permitted abstract result. Include the observation returned to the caller. This argument can be ordinary prose and equations; a formal notation or proof assistant is chosen when it earns its cost.

For a pure summary `h` and a source composition `*`, a useful obligation is:

`h(x * y) = combine(h(x), h(y))`.

Derive `combine` from what each summary means. If your rule fails, try to find two permitted joins with the same input summaries and different required output summaries. No rule on just those inputs can work for both. Retain the missing distinction or restrict the use. Otherwise the error may lie in the rule alone. If the join may return any acceptable result, group the permitted joins by everything available to the implementation at that step. Which results will work throughout each group, including in the next permitted use? Compare the entire group even if every pair shares a result (CMP.11 §4.2). Show how to obtain such a result. If clients must be able to select what happens next, check that they retain those choices (§4.1). CMP.12 develops behavior preservation and CMP.14 supplies the interaction conditions.

Also connect progress and resource claims. A lower-level operation can preserve every completed observation while looping forever before producing one. A correct response can miss the required deadline. A finite sequence of abstract operations can expand into unaffordable work. Do not transfer termination, responsiveness or unit cost merely because a value correspondence holds.

At the physical boundary, preparation, actual evolution and readout must supply the relation assumed here. A new physical unit may require an engineering change. Use C.29.3 to obtain that connection and carry any unresolved condition back to the promised whole.

#### CMP.16:4.6 - Compare the complete work and preserve the useful level

Count constructing and converting units, performing their operations, maintaining their invariants, communicating and obtaining the final observations. Include the information retained for later operations. CMP.10 compares concrete storage and access choices; CMP.3 handles shared subcomputations. A cheap abstract join can still require large construction or output work.

Choose a sufficient implementation without unnecessarily exposing it above the boundary. This permits a later replacement when it preserves the operations and observations on which clients rely. A change from a list to a tree can preserve a sequence interface while changing costs. Unordered delivery can reverse messages whose order a client relies on.

When no arrangement satisfies all demands, return the precise conflict: a missing observation, an unsupported operation, an unaffordable construction or an unavailable realization. CMP.1 and CMP.11 can establish relevant impossibility or lower-bound claims; a failed design alone does not establish them. Identify what a weaker result would still let the client do (§4.1). Report any unmet obligation and obtain agreement from those entitled to change it before narrowing the promise.

#### CMP.16:4.7 - Change a condition and reconstruct the affected whole

Vary an input family, required observation, operation, interaction or resource limit that could alter the design. Follow its effect through the abstraction and back to the whole. Ask whether the old unit still retains enough information, whether the allowed operations still preserve its meaning, and whether their implementation still meets the conditions of use.

Preserve unaffected constructions. A new query can require another summary while leaving the source composition intact. A concurrency requirement can preserve abstract operations while invalidating a sequential implementation. A changed subject interpretation can leave an algorithm correct for its earlier mathematical question but unsuitable for the receiving work.

Finish with the usable units and operations, their construction, the reason their permitted assembly obtains the required behavior, and the implementation and resource conditions on which that use depends. It must let the recipient perform the intended whole without privately inventing its missing join.

### CMP.16:5 - Archetypal Grounding

#### CMP.16:5.1 - Construct a fragment meaning that makes concatenation usable

A text is a finite sequence of opening and closing parentheses. The required answer is whether its parentheses are balanced: every prefix has at least as many openings as closings, and the totals agree at the end. The text arrives as independently obtained fragments, which must be combined in their original order.

The first proposal records only whether each fragment is balanced. Neither `(()` nor `())` is balanced alone. In that order the concatenation `(()())` is balanced. In reverse order a closing parenthesis is unmatched in the first fragment. The same two local answers allow different answers for the whole. Requiring every fragment to be balanced would change the admitted splits rather than solve the original problem.

Recover what the whole needs from a fragment. Treat an opening as `+1` and a closing as `-1`. Let `d` be the total change in balance and `m` the minimum of all prefix balances, including the empty prefix with balance zero. The pair says both where the fragment leaves a caller's balance and how far below that starting balance it can go. For a caller entering with balance `b`, the fragment never becomes negative exactly when `b + m >= 0`; its ending balance is `b + d`.

If fragment `A` is followed by `B`, each prefix lies inside `A` or consists of all of `A` followed by a prefix of `B`. Therefore:

```text
combine((dA,mA),(dB,mB)) = (dA+dB, min(mA, dA+mB))
empty = (0,0)
open  = (1,0)
close = (-1,-1)
```

The formula follows from the prefix calculation above. It gives the summary of concatenation. Consequently it is associative on summaries of fragments: either grouping describes the same ordered text and the same prefix minimum. It is not commutative. Combining `open` with `close` gives `(0,0)`; reversing them gives `(0,-1)`. The identity `empty` follows from including the empty prefix.

For `(()`, the summary is `(1,0)`; for `())`, it is `(-1,-1)`. Their join is `(0,0)`, so the whole is balanced. A whole summary is balanced exactly when its total is zero and its prefix minimum is nonnegative. A possible implementation is:

```python
def combine(left, right):
    dl, ml = left
    dr, mr = right
    return dl + dr, min(ml, dl + mr)

def summarize(text):
    result = (0, 0)
    for char in text:
        if char == "(":
            piece = (1, 0)
        elif char == ")":
            piece = (-1, -1)
        else:
            raise ValueError("unsupported character")
        result = combine(result, piece)
    return result

def is_balanced(summary):
    total, minimum = summary
    return total == 0 and minimum >= 0
```

Character summaries provide the constructors; `combine` supplies the effective join. Its arguments must be summaries of admitted fragments; an arbitrary supplied pair has not acquired that meaning merely by having two integer fields. The semantic equation connects this small computational algebra to arbitrary finite texts. CMP.2 can organize recursive construction, and CMP.10 can choose an aggregate tree when later edits matter. In a word model with sufficiently wide counters, scanning takes linear work and a join takes constant work. Unbounded text length needs a corresponding account of growing counters; the pair is not literally constant storage in every bit model.

**Changed observation.** Now return the position of the first negative prefix, if one exists. The two texts `)()(` and `())(` have the same length four and the same summary `(0,-1)`, but their first negative positions are one and three. The existing pair cannot answer this query. No faster decoding of the pair recovers the lost distinction.

One remedy retains the composition tree, each child's length and pair, and the leaf characters. Enter the root with balance zero. If a left child's minimum plus the incoming balance is negative, descend left. Otherwise add its total to the balance, skip its length and descend right. At a negative leaf, the accumulated position identifies the first offending character. If the root minimum is nonnegative, there is no negative prefix; a positive final total instead reports unmatched openings. A balanced tree gives a descent proportional to its height after the summaries have been maintained. The storage and update obligations belong to the remedy, not to the old two-number claim.

The original balance decision remains valid. The stronger observation changes the retained unit and its operations. This distinguishes generality over all finite admitted fragments from adequacy for every possible later query.

#### CMP.16:5.2 - Construct an operation boundary for a continuing capacity condition

A service limits simultaneous use to `K` resource slots, for a fixed nonnegative integer `K`. Track outstanding grants and refuse another when `K` are active. For the limit on grants to bound use, each occupied slot needs its own active grant throughout use. Cooperating clients obtain a distinct ticket for each slot and release it only after use ends. Preventing a caller from releasing another caller's ticket requires access control. Enforcing the physical limit against uncooperative users needs control of the resource itself.

Exposing `read_count` and `write_count` leaves each client to reconstruct admission and release. A more useful unit is the grant service itself, with `acquire` and `release(ticket)` operations. In an initially sequential model, retain a set `active` and a monotonically increasing ticket number. `acquire` returns `Busy` if `len(active) == K`; otherwise it obtains a fresh ticket, adds it to `active` and returns it. `release` removes a ticket only if it is active, otherwise reports that no active grant matches it. The ticket, rather than an unqualified decrement, identifies what can be released.

Initialization establishes `active = {}`. An admitted acquisition changes its size from a number below `K` to at most `K`; release cannot increase it. Thus every permitted sequence preserves `0 <= len(active) <= K`. Fresh tickets ensure that a delayed second release of an old grant cannot release a later grant. For `K ≥ 1`, the sequence `acquire -> 0`, `release(0)`, `acquire -> 1`, `release(0)` leaves ticket 1 active: the final release reports no matching active grant.

This is a safety argument for the stated operations. It does not establish that a waiting caller eventually receives permission; that requires available releases and a selection policy. Nor does it settle retry after a lost acquisition reply. If the required behavior gives one grant per logical request, request identity and the retry protocol must be added through CMP.14. The old operations still explain their narrower behavior but not that stronger service.

**Changed execution condition.** Two callers now execute the acquisition body concurrently. With `K = 1`, both can observe an empty set before either inserts a ticket, then insert different tickets. The concurrent implementation no longer supplies the atomic transition required by the invariant argument. One remedy serializes the check and insertion through an available exclusive mechanism. CMP.14 develops its permitted histories and progress conditions; C.29.3 establishes whether the chosen executor supplies the required operation.

The ticket implementation also has conditions. A bounded counter can wrap, and a restart can forget active grants. Restricting the lifetime, preserving state or changing the ticket construction needs an argument covering the actual use. Those conditions can select another representation without changing the abstract service, or reveal that its former promise cannot be maintained. This is a continuing computational abstraction, not a terminating calculation whose final count alone defines success.

### CMP.16:6 - Bias-Annotation

Familiar abstractions can bias the designer toward a representation before the required observations are understood. A successful small assembly can conceal an excluded case or an expensive constructor. Conversely, fascination with general interfaces can replace a sufficient direct computation with unnecessary machinery. Use a consequential changed condition and a simple alternative to expose these biases.

An implementation specialist may privately supply an atomic operation, a stable identity or an invariant repair that the description omitted. Keep that contribution explicit. A mathematically convenient model and a physical or organizational arrangement can differ at precisely the step the abstraction hides.

### CMP.16:7 - Conformance Checklist

Recognition asks whether the units and operations themselves need construction for the required whole. An existing adequate interface or a pure storage choice can end that question without this method.

For assurance of the selected construction, establish the consequential claims:

- the required observations and continuations, including the conditions under which results must be obtained together and the argument covering those conditions,
- obtainable constructors and operations, including any required external primitive;
- the reason their permitted assembly preserves meaning and any claimed invariant;
- progress and resource conditions distinct from value correspondence;
- the action or representation that must change under a consequential variation, or the ground showing the existing construction still serves the changed use.

Use evidence suited to the conclusion. A trace can refute a claim; a general preservation claim needs its applicable argument; an actual realization needs its implementation basis.

### CMP.16:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Divide the task and assume the parts reconstruct it | Attempt the join and supply its missing information or operation. |
| Preserve an invariant by excluding required inputs | Check which required inputs or behaviours the construction leaves out (§4.4). Revise the unit or assembly, or report the limitation. Narrow the promise only with the agreement of those entitled to change it (§§4.1, 4.6). |
| Call a complex operation primitive and count it as free | Obtain its implementation and include its relevant cost and progress conditions. |
| Hide a state distinction that a later continuation observes | Retain or recover what the later operation needs. Identify which uses still work without it. To restrict a continuation, check that the agreement allows it or obtain consent from those entitled to change it (§§4.1, 4.6). |
| Treat separate correctness as a joint guarantee | Establish the permitted composition and interference for the components operating together. |
| Treat a new encoding as a new physical arrangement | Obtain the preparation and realization that the proposed operation requires. |

### CMP.16:9 - Consequences

The construction can make a whole easier to obtain, explain and change by moving a repeated obligation into suitable units and operations. A client can then reason at that level while implementations vary within the established correspondence. It can also expose that a proposed abstraction loses coverage, needs unavailable support or costs more than direct work.

The burden is designing and maintaining the boundary, its operations and their grounds. Its useful result can be one sufficient construction or a precise unresolved join; a local failure does not prove that no computational way exists.

### CMP.16:10 - Architectural Rationale

To choose a unit, derive what its neighbours must know or be able to do. Try the next operation with what the units supply and any other information it can use in time. If the units alone must suffice, try it without that help. If the assemblies that still look alike admit no common result that would let the work continue, find which extra distinctions would suffice (§4.5). If an intervening step can invalidate a choice, change which actions can occur separately. In §5.1 a balance change and a worst prefix deficit suffice for the balance test. In §5.2 an indivisible check and grant prevents two callers from taking the last place. Another design could divide the places in advance. Try composing the units again. Where does an interaction still escape the description? Justify preservation for the full range of permitted compositions.

Choosing a data structure is a serious alternative when the operations are already adequate; CMP.10 supplies it. Recursive decomposition is useful when subproblems and sufficient returns yield a finite answer; CMP.2 supplies that construction. Direct validation of a complete candidate can be cheaper than restricting every intermediate state. The present method is needed when units and operations must change together to make the whole obtainable or its repeated use tractable. CMP.13's approximate analysis can help establish a property, but it has a different result from the computational interface being designed.

The method permits several levels and several implementations. Reveal the detail that the receiving observation or resource argument needs; keep a boundary only where its promised independence is justified.

### CMP.16:11 - SoTA-Echoing

[Dijkstra's Notes on Structured Programming, EWD249](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD249/EWD249.html) provide a historical argument for developing data organization and operations together and for reasoning across levels while constructing a program. This construction also applies when the units perform concurrent work, as in :5.2.

[SICP's abstraction barriers](https://sicp.sourceacademy.org/chapters/2.1.2.html) give a historical worked account of clients using operations independently of a selected lower representation. Here the boundary is selected from the required whole and includes consequential continuing behavior. A simpler direct representation remains preferable when the boundary adds no useful independence.

The maintained [Verified Functional Algorithms chapter on abstract data types](https://softwarefoundations.cis.upenn.edu/vfa-current/ADT.html) makes interfaces, operation specifications and implementation proof obligations explicit through executable formal examples. It supplies a stronger checking option when those obligations warrant mechanization. A module signature can enforce the exposed structure; the stated behavioral laws still need their proofs.

MATH.17 and MATH.18 supply the composition and interpretation grounds used here. CMP.12 and CMP.14 carry the developed alternatives needed when control, effects or interaction change those grounds. Reopen a design when a new required observation, affordable implementation, admissible operation or execution condition changes the balance among these alternatives.

### CMP.16:12 - Relations

- **C.29.2** obtains the computational question and model; a changed primitive or observation returns to that formulation.
- **MATH.2, MATH.17 and MATH.18** supply identification under operations, composition and interpretation. Their applicable premises govern the computational construction.
- **CMP.2 and CMP.3** construct recursive joins and shared work when these supply operations of the proposed level.
- **CMP.10** chooses representations and accounts for their reads, updates and retention once the needed operations are known.
- **CMP.12** supplies interpretation and preservation when units are descriptions or implementations cross execution levels; **CMP.13** supplies approximate analysis for a selected property.
- **CMP.14 and CMP.15** establish interacting behavior and independently extensible combinations under their respective conditions.
- **C.29.3** connects operations to an actual prepared executor and interpreted readout. **C.39** supplies the broader construction and change of a way of working when the computational result is only one contribution.

### CMP.16:End
