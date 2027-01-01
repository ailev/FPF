# Notational Engineering DPF

**DocID:** `NOT` within **FPF Library**.

> A pattern language for designing expressions that their users can interpret, manipulate, translate and use together.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Version:** 15 December 2026
- **Status:** Eternal alpha: a repertoire open to correction and extension.
- **License:** © 2026 Anatoly Levenchuk. Original framework text: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Cited sources retain their own terms.
- **Publication:** [FPF Library repository](https://github.com/ailev/FPF)

What must the reader distinguish, trace, change, translate or perform? Find that task in the Table of Contents. Check the Problem frame for fit and use the Solution for that task. Consult a worked case for a difficult step or the checklist to check your result. The Readme connects methods in use. The Architectural Reference explains their organization.

The reference code **NOT** names this DPF. Its numbers are stable pattern addresses; § shows position within a Part. Expressions can use written symbols, spatial arrangement, sound, gesture or a combination. Each method states what its reader must already know or be able to obtain.

This publication belongs to the [Foundational Thinking DPF Suite](https://github.com/ailev/FPF/tree/main/DPFs/Foundational%20Thinking%20DPF%20Suite). Its [Reference (Foundational)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/FOUNDATIONAL-THINKING-DPF-SUITE-REFERENCE.md) explains the mathematical, physical, computational and methodological connections. References such as A.6.3.RT.OE and C.2.8 name patterns in [FPF Core](https://github.com/ailev/FPF/blob/main/FPF-Spec.md). Consult the cited pattern when you need its method, and revisit a dependent conclusion when that contribution changes.

To cite this edition: Anatoly Levenchuk, *Notational Engineering DPF*, [FPF Library repository](https://github.com/ailev/FPF). Include the version date shown above.

# Table of Contents

## Public units

| Unit | Title | Use |
| --- | --- | --- |
| Readme | [Notational Engineering - Readme](#notational-engineering---readme) | Follow connected notational work. |
| Architectural Reference | [Notational Engineering DPF Architectural Reference](#notational-engineering-dpf-architectural-reference) | Understand the connected methods, their rationale, sources and limits. |
| NOT.Reference:1 | [Problem frame and the work of designing a notation](#notreference1---problem-frame-and-the-work-of-designing-a-notation) |  |
| NOT.Reference:2 | [Forces that shape the choice](#notreference2---forces-that-shape-the-choice) |  |
| NOT.Reference:3 | [The methods and their connections](#notreference3---the-methods-and-their-connections) |  |
| NOT.Reference:3.1 | [Design what can be expressed and done](#notreference31---design-what-can-be-expressed-and-done) |  |
| NOT.Reference:3.2 | [Translate, combine and improve notations](#notreference32---translate-combine-and-improve-notations) |  |
| NOT.Reference:3.3 | [Constituent actions in ongoing work](#notreference33---constituent-actions-in-ongoing-work) |  |
| NOT.Reference:4 | [Worked connection - A formula, graph and table must change together](#notreference4---worked-connection---a-formula-graph-and-table-must-change-together) |  |
| NOT.Reference:4.1 | [Construct the expressions and their interpretation](#notreference41---construct-the-expressions-and-their-interpretation) |  |
| NOT.Reference:4.2 | [Translate only as far as the receiving question allows](#notreference42---translate-only-as-far-as-the-receiving-question-allows) |  |
| NOT.Reference:4.3 | [Interpret an edit before propagating it](#notreference43---interpret-an-edit-before-propagating-it) |  |
| NOT.Reference:4.4 | [Change the operation and revisit the affected construction](#notreference44---change-the-operation-and-revisit-the-affected-construction) |  |
| NOT.Reference:5 | [Conditions of use, checks and recurring failures](#notreference5---conditions-of-use-checks-and-recurring-failures) |  |
| NOT.Reference:6 | [Consequences and Architectural Rationale](#notreference6---consequences-and-architectural-rationale) |  |
| NOT.Reference:7 | [Shared sources, alternatives and refresh](#notreference7---shared-sources-alternatives-and-refresh) |  |
| NOT.Reference:8 | [Relations to other frameworks](#notreference8---relations-to-other-frameworks) |  |

## Part A - Design what can be expressed and done

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [NOT.1 - Choose the Distinctions and Operations a Notation Must Support](#not1---choose-the-distinctions-and-operations-a-notation-must-support) | Stable | notation design; reader operation; consequential distinction; expression gallery; intended use. What must a reader distinguish, infer or change using this notation? | C.2.8 for recovered structure; A.6.3.RT.OE for an expression under available rules; NOT.2/.3/.7 for construction and repair. |
| 2 | [NOT.2 - Define Expression Rules for Recoverable Binding and Composition](#not2---define-expression-rules-for-recoverable-binding-and-composition) | Stable | syntax; grammar; grouping; binding; scope; reference; composition. Which rules let users form expressions and recover their grouping, name bindings and connections? | NOT.1 for the operation; A.6.3.RT for relation and expression distinctions; NOT.3/.4 and CMP.12 for interpretation and transformation. |
| 3 | [NOT.3 - Give Expressions an Operative Interpretation](#not3---give-expressions-an-operative-interpretation) | Stable | semantics; interpretation; tacit operation; diagram reading; consequence; evaluator. Which operations let a prepared reader obtain a result from these signs? | NOT.2 for formed expressions; MATH.18 for mathematical interpretation; CMP.12 when an effective interpreter is needed. |
| 4 | [NOT.4 - Construct Transformations of Expressions That Preserve Their Use](#not4---construct-transformations-of-expressions-that-preserve-their-use) | Stable | rewrite; substitution; graph transformation; side condition; preserved observation; equality saturation. Can I replace this part in context or postpone a repeated correction? | NOT.2/.3 for binding and meaning; MATH.17/.18 for composition and interpretation; CMP.12 for executable transformation. |

## Part B - Translate, combine and improve notations

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [NOT.5 - Translate between Notations while Tracking Lost Distinctions](#not5---translate-between-notations-while-tracking-lost-distinctions) | Stable | translation; abstraction; many-to-one mapping; information loss; complement; round trip. Which answers, arguments and operations survive translation? What must I keep for a later request? | NOT.3 for the interpretation; MATH.2/.7/.18 for identification and preserved relations; NOT.6 for continued joint use. |
| 2 | [NOT.6 - Coordinate Complementary Representations through Shared References](#not6---coordinate-complementary-representations-through-shared-references) | Stable | multiple representations; shared reference; linked view; synchronization; update intent; constraint conflict. Do we still need both views? How do I combine views, recover the intended edit and preserve independent observations? | NOT.5 for translation limits; MATH.18 and C.29 for correspondence; C.37.MP when representations describe a working method. |
| 3 | [NOT.7 - Redesign a Notation around the Reader's Difficult Operations](#not7---redesign-a-notation-around-the-readers-difficult-operations) | Stable | notation redesign; cognitive dimensions; dependency; editing burden; preparation; comparison. Which change makes the difficult operation easier, and where does it move effort? | NOT.1–.6 for the reader’s tasks and the rules for interpreting and changing expressions; C.2.8, EXD and HCD for recovery, explanation and capability questions. |
| 4 | [NOT.8 - Construct Temporal or Embodied Notation with a Reading Procedure](#not8---construct-temporal-or-embodied-notation-with-a-reading-procedure) | Stable | temporal notation; embodied notation; rhythm; gesture; frame; segmentation; replay; enactment. How can I record and read movement or rhythm in time to act? When may I give a cue? | NOT.1–.7 for design and interpretation; CMP.12 for an effective interpreter; B.5.MPC for physical realization. |

# Notational Engineering - Readme

A notation should let its users do something with an expression: derive a consequence, follow a dependency, change an assumption or instruct another performer. The methods in this language connect that work to the expression's structure and interpretation, then help carry the result between forms and through changes. They apply to symbolic, graphical, verbal, gestural and executable expressions. The subject practice supplies what the expressed distinctions mean and which consequences matter.

Bring the work the reader must do and what they will have in hand. An existing expression can locate a reading or editing difficulty. When you are designing a notation from scratch, start from the items the reader will work on and the result they must obtain. Vary how the items are assembled or used, and see which differences a sign or a combination of signs must let the reader recover. Obtain needed subject knowledge from a collaborator where appropriate. Keep conventions that already work. If several forms work, [is each worth keeping?](#not6---coordinate-complementary-representations-through-shared-references) A.6.3.RT.OE supports constructing an expression under adequate existing rules.

You can ask an assisting agent, “Explain this and give me your comments in the language of my work, without framework jargon.” For an existing expression, ask for the reading or change and the convention that supports it. If the task is to develop a notation, a capable designer or service can choose the signs, their referents and the operations readers need. Identify what it developed and what the recipient still has to interpret or decide. To practise choosing the conventions yourself, bring the recipient's task and try a representation before requesting a design. Trace the needed reading or edit using the signs, conventions and tools available then. Look for two originals that would look the same to the recipient but call for different answers (NOT.5 §4.4). An agent can help search for such a pair.

## Practical entries

These selected connections show how results pass between methods. Enter where the difficulty occurs and stop when the needed result is available. The Table of Contents and each pattern's `Use this when` provide direct access for other questions. The [Architectural Reference](#notational-engineering-dpf-architectural-reference) explains the repertoire and develops the first connection in greater detail.

When shortening a calculation or a score, find the first point at which someone might need the missing detail. For a familiar step on the shortened record, try [NOT.4 §4.3](#not443---establish-where-replacement-preserves-the-needed-consequence). For a new way to do the work from what remains, try [NOT.5 §4.4](#not544---expose-distinctions-the-target-collapses). If several participants can change the record, find what each requested or which instructions each service followed. Where the request remains unclear, keep its possible meanings in view when looking for compatible changes ([NOT.6 §4.5](#not645---propagate-the-intended-change-and-expose-conflicts)).

### NT-CHANGE-TOGETHER - Carry a changed request through several representations

- **Situation:** A group uses a formula, operation graph and table for different operations, and a local request changes what their users should read or do.
- **Question:** What does the request change, and how can the useful forms remain connected?
- **First useful result or blocker:** The request expressed as a constraint on the shared construction, followed by its affected expressions or a conflict between requirements.
- **Start with:** [NOT.6 - Coordinate Complementary Representations through Shared References](#not6---coordinate-complementary-representations-through-shared-references) when the forms are already interpreted; [NOT.1 - Choose the Distinctions and Operations a Notation Must Support](#not1---choose-the-distinctions-and-operations-a-notation-must-support) when the required operation is still unclear.
- **Stop or return:** Keep unaffected interpretations. Return to the changed assumption, discarded distinction or incompatible requirement; an adequate existing representation needs no redesign.

#### Worked connection for NT-CHANGE-TOGETHER

1. **Give the forms something definite to express.** A stipulated rule is `r(q,b) = q + q + b` over real numbers. Both q occurrences use one supplied input; b is one shared parameter. The work is to obtain outputs and revise b. If grouping or references are unclear, [NOT.2 - Define Expression Rules for Recoverable Binding and Composition](#not2---define-expression-rules-for-recoverable-binding-and-composition) supplies those rules. Its result lets [NOT.3 - Give Expressions an Operative Interpretation](#not3---give-expressions-an-operative-interpretation) specify the reading: add q to itself, then add b. In the operation graph, q feeds both inputs of the first addition; that result and b feed the second. At b=1 and q=0, 1, 2, the outputs are 1, 3, 5.

2. **Use the interpretation to justify a useful change of expression.** [NOT.4 - Construct Transformations of Expressions That Preserve Their Use](#not4---construct-transformations-of-expressions-that-preserve-their-use) can replace the formula by `2*q + b`. Real arithmetic establishes the same output for every admitted q and b. The graph exposes the dependence; the compact formula makes the shared parameter easy to locate.

3. **Give a translation only the work it can support.** [NOT.5 - Translate between Notations while Tracking Lost Distinctions](#not5---translate-between-notations-while-tracking-lost-distinctions) produces the table `(0,1), (1,3), (2,5)` at b=1. This supports lookup at the listed inputs. The table alone does not determine the output at q=3: `2*q + 1` and `2*q + 1 + q*(q-1)*(q-2)` agree on all three rows but give 7 and 13 there. At b=1, an independently established constant slope in q supplies the missing premise for other q values (NOT.Reference:4.2). For another b, a known direction of change may settle a limit. The edit in step 4 uses the dependence on b in the supplied rule. If only the three listed answers are required, stop with the table.

4. **Interpret the request before propagating it.** The group asks for r(1,b)=4 while retaining the coefficient 2. NOT.6 uses the correspondence between that table row and the formula to obtain `2*1 + b = 4`, hence b=2. Set the graph parameter to 2 and recalculate the table as `(0,2), (1,4), (2,6)`. The unedited old cells were derived values, not instructions to hold them fixed. If the request also keeps r(0,b)=1, it requires b=1 and conflicts with b=2. Return the two requirements to the group for a decision. If a separate record says that an output of 3 was observed at q=1, keep that observation beside the new prediction of 4. A parameter change does not revise the past event.

5. **Reopen the relevant rule when an occurrence changes meaning.** Suppose each q occurrence now means a fresh sensor read. With successive readings 4 and 5 and b=1, `read() + read() + b` gives 10; `2*read() + b`, using the first reading, gives 9. Return to NOT.3 for the meaning of an occurrence and NOT.4 for the transformation's conditions. If one sample is intended, bind that sample once and reuse it. If two observations are intended, retain both. Even equal returns can conceal a second read advancing the instrument to its next sample. Trace what the next operation will receive. The measurement method supplies the meaning of a read; [Construct an Interpreter or a Meaning-Preserving Translation (CMP.12)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp12---construct-an-interpreter-or-a-meaning-preserving-translation) supplies an effective interpreter when software must execute the expression.

6. **Repair the remaining burden only if it matters.** If common parameter changes are still laborious, [NOT.7 - Redesign a Notation around the Reader's Difficult Operations](#not7---redesign-a-notation-around-the-readers-difficult-operations) compares one accessible definition of b with repeated independent entries. The shared definition makes a common edit local but adds reference-following for individual readings. Keep the table for frequent lookup if that benefit warrants its maintenance. A later local exception returns to the sharing assumption: it cannot be expressed by a global parameter change alone.

The result can be the new expressions, a sufficient table, an exposed conflict or a missing interpretation. Applying the rule to a physical quantity requires the corresponding subject account; the arithmetic construction supplies no observation of that subject.

### NT-CARRY-A-SEQUENCE - Keep a sequence usable when its reader or reference frame changes

- **Situation:** A spoken or gestured instruction must also support later inspection, comparison or execution by another reader.
- **Question:** Which references and intermediate results must survive the change of carrier or reader?
- **First useful result or blocker:** A recoverable ordered account with its reference frame and interpretation, or the missing information or performer capability.
- **Start with:** [NOT.8 - Construct Temporal or Embodied Notation with a Reading Procedure](#not8---construct-temporal-or-embodied-notation-with-a-reading-procedure) for the reference and reading route; use NOT.5 when an interpreted sequence is available but the proposed translation loses what its receiver needs.
- **Stop or return:** Stop at the required reading. A changed frame returns to the interpretation; a request for enactment requires the performer's method and the observation needed to establish its result.

#### Worked connection for NT-CARRY-A-SEQUENCE

1. **Retain the references needed after a sign has passed.** A plan describes successive completed displacements on a grid. East is positive x, north positive y; the starting position is (0,0) and the performer faces north. `R` means one unit to the performer's right without turning; `F(2)` means two units forward without turning. The spoken score is `R; F(2)`, where the semicolon means complete the first displacement before starting the second. To inspect it later, use NOT.8 to construct a persistent companion with the same ordered signs, starting pose and frame convention. NOT.6 connects each spoken occurrence to its position in that score.

2. **Carry the interpreted state to the next operation.** Use NOT.3's reading procedure: recover the facing direction, convert each displacement to grid coordinates, update the position, then read the next sign. Here R gives (1,0); F(2) then gives (1,2). No turn occurs. The intermediate position lets a receiving reader ask where the first displacement ends. The score leaves duration and the continuous path within each displacement open. Speaking it more slowly changes the delivery time, but supplies no new movement duration or distance.

3. **Test the translation against its receiving question.** An endpoint-only description gives (1,2). It is sufficient for the final-position question under this starting pose. It loses the order needed to recover the intermediate position: `F(2); R` has the same endpoint but passes through (0,2) rather than (1,0). NOT.5 therefore retains the ordered displacements when the receiver needs that distinction. A richer display of the endpoint alone cannot restore it. If a proposed abbreviation changes order while preserving only the number of signs, NOT.4 must return to the observation that the transformation was meant to preserve.

4. **Propagate a frame change, or change the score for a different intention.** Now the performer starts facing east, with the same body-relative signs and no turns. R moves south to (0,-1); F(2) moves east to (2,-1). NOT.6 updates the derived grid account from this changed premise. If the request is to retain the old grid displacements instead, define grid-relative signs `E(1)` and `N(2)` as one unit east and two units north, each without turning, and write `E(1); N(2)`. This restores the specified waypoints (1,0) and (1,2). Construct these new sign rules through NOT.2 and use NOT.3 to recover their different reading. The continuous path cannot be recovered from the old score alone, because it was never specified.

5. **Pass the right result to a performer.** A program receiving the ordered account still needs CMP.12's input representation and effective interpretation. Physical enactment additionally needs an applicable motion method, physical meaning for a grid unit, timing choices and control. A prepared person may already possess the required movement method. FPF B.5.MPC connects the mathematical, physical and computational contributions when the work needs all three; interpreted observation is needed to establish what movement occurred. The decoded endpoint is already a useful answer to the reading question.

This connection applies whenever changing medium or reader can remove references needed for later operations. A rhythm, laboratory signal or interaction trace needs its own relevant time references and subject rules.

## Continue with the contribution the work needs

A notation can support thinking by keeping an assumption, dependency or alternative available for another operation. It can support methodology by making the descriptions of a working method usable together. When those descriptions serve different users, [FPF C.37.MP - Maintain a Method Representation Profile](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c37mp---maintain-a-method-representation-profile) selects and relates the claims those uses need; NOT.6 constructs their notational correspondence.

A missing inference belongs to the mathematical, physical, computational or other subject method that supplies it. A reader who lacks an available operation may need explanation or capability development. Change the notation when its form, references or interpretation cause the difficulty; obtain the other contribution when that is what prevents the next result.

# Notational Engineering DPF Architectural Reference

## NOT.Reference:1 - Problem frame and the work of designing a notation

Use this language to design or revise conventions so that the intended users can work with an expression. You can also use it to decide which of several working forms to keep. The work may involve mathematical reasoning, a model, an algorithm, a diagram of a method, a movement score or another structured expression. Its subject supplies the distinctions and correct consequences; notational engineering supplies ways to make those distinctions expressible and usable.

A reader can recognize all the signs and still be unable to compose them, recover a dependency or perform the next transformation. Two displays can look consistent while referring to different objects. An abbreviated instruction can rely on preparation that its new reader lacks. These difficulties become especially visible when a new reader has to use a description prepared under different conventions or assumptions.

Begin with what the reader must obtain. If that is unclear, follow the next task to the first point where a distinction could change what the reader does. If the task itself remains unclear, look at the work in progress or ask the reader what they need to do next. If there are no entries yet, sketch what the reader has, group items by what would change them and see what the reader could now work out (NOT.1 §4.1). For an existing notation, identify the expression and the reading, change or action in question. For a new one, take an inference or action the user must perform. What would they have to distinguish to do it? Try distinct marks for parts they need to refer to separately and an arrangement showing how those parts enter the inference or action (§3.1). When several participants use an expression, establish what each writes, reads or acts on. Two services may read the same marks independently or one may pass a result to the other. Establish which readings and changes must agree and which decisions or observations remain independent. For the same container, correcting its intended destination should update the dispatch views that take the destination from that entry. A receipt recording where the container actually arrived retains its own meaning. Examine a person's own use when the question concerns their interpretation or skill. Obtain the subject rule or result needed to judge those uses. Binding, interpretation, permitted transformations, time references and the performer's available actions enter where the uses require them.

Keep a sufficient notation when its conventions already serve the work. If one form suffices, [NOT.6](#not6---coordinate-complementary-representations-through-shared-references) helps you weigh what a second form adds against the effort of learning it, switching between forms and keeping them in agreement. A.6.3.RT.OE in FPF helps construct an expression around a needed operation under available conventions. Return to the conventions when they leave a consequential distinction, interpretation or operation unsupported. If the notation exposes a mistake in the subject account, correct that account using the relevant subject knowledge.

## NOT.Reference:2 - Forces that shape the choice

| Design aim | How it affects the choice |
| --- | --- |
| Express the needed distinctions | More detail can support one inference while obscuring another. |
| Make a frequent operation easy | A form convenient for lookup can make revision or composition expensive. |
| Preserve meaning during change | A compact rewrite can hide binding, side conditions or an observable intermediate result. |
| Retain complementary strengths | Several forms can aid different operations while adding correspondence and update work. |
| Fit the reader's preparation | A familiar shorthand can depend on acquired skills or an interpreter unavailable to the next reader. |
| Fit the medium | A persistent inscription, a sound and a gesture make different inspection and replay operations available. |

A notation's quality is relative to the work, reader and access conditions. C.2.8 helps establish which relations readers can recover with their preparation and resources. For instance, can they trace a displayed destination back to an instruction to dispatch or to an independent report of arrival? Use that common account when comparing expressions; the number of symbols or successful recognition of their names does not by itself measure useful understanding. C.11.DUA helps decide when an additional comparison can change the choice enough to warrant its cost.

## NOT.Reference:3 - The methods and their connections

### NOT.Reference:3.1 - Design what can be expressed and done

[NOT.1](#not1---choose-the-distinctions-and-operations-a-notation-must-support) uses cases that call for different responses to find what the reader must be able to tell apart when performing the operation. [NOT.2](#not2---define-expression-rules-for-recoverable-binding-and-composition) constructs formation, grouping, scope and reference rules. [NOT.3](#not3---give-expressions-an-operative-interpretation) gives the resulting expressions a meaning and a route by which a prepared reader obtains a consequence. These contributions connect what the work needs, what can be written and what the reader can do with it.

Sometimes only the difficulty is known. Trace the intended operation under the available rules. Where do they leave a needed choice unresolved or force repeated work? For an actual breakdown, look for the step at which the reader got stuck or had to redo work. If there are no entries yet, sketch the information available and group together what would change in the same operation (NOT.1 §4.1). With two similar entries, compare how each came about and what the reader can do next with it. With one entry, vary its possible origin or the next request. Try the operation on both cases and keep a way to tell them apart if a different response is required.

**What counts as a part of the expression?** Try replacing a stretch of writing, a group of strokes or a gesture while leaving its neighbours in place. Under each plausible reading, where does the replacement begin and end? Does a name now refer to another object, a line reach another input or a gesture fall on another beat? Find the first consequence on which the readings differ. Check the convention and the work that produced the marks. A repeated shape may stand for two observations. Two different shapes may refer to one item whose name must change in both places.

**How could a reader recover the intended relation?** Start from what must be changeable separately and what must stay together. Try giving each independently replaceable part a boundary and a way to show how it fits into the whole. A bracket can group an argument, a port can identify its role, a beat can locate a gesture. See which of these relations the reader can already recover from the surroundings. Derive the effect of the change using the proposed rule and what the reader will have. For a family of expressions, show how to locate and change the intended parts in each allowed construction. An expression with two possible groupings can expose a failure. If two readings still fit, find what would decide between them. A fact about the work may settle the matter. Where the choice is yours, compare the changes each convention lets the reader make separately with those it forces the reader to make together.

[NOT.4](#not4---construct-transformations-of-expressions-that-preserve-their-use) constructs changes to expressions, with their applicability conditions and preserved observations. A mathematical argument may justify a rewrite. A computational procedure may apply it. A surrounding physical or organizational use determines whether the preserved observation is sufficient. The same marks can therefore admit one transformation in a pure calculation and require another treatment when each occurrence performs an interaction.

### NOT.Reference:3.2 - Translate, combine and improve notations

[NOT.5](#not5---translate-between-notations-while-tracking-lost-distinctions) constructs a translation with the receiving question in view. It identifies losses, needed supplements and the limits of returning to the source. [NOT.6](#not6---coordinate-complementary-representations-through-shared-references) helps decide which forms to use together. It connects their referents and dependencies, then interprets an edit before propagating its consequences. A derived display value and an independently observed value can require different treatment even when they occupy similar cells.

[NOT.7](#not7---redesign-a-notation-around-the-readers-difficult-operations) locates a reading or editing burden, changes the expression or editing arrangement there, and compares both the intended improvement and effort moved elsewhere. [NOT.8](#not8---construct-temporal-or-embodied-notation-with-a-reading-procedure) adds the origins, frames, segmentation and available replay or enactment operations needed when signs unfold in time or bodily action. A temporal score can need the same formation, interpretation, translation and redesign methods as a static diagram.

**What must survive a change of notation?** Work back from the next answer or action. Hold fixed everything the participant can use by then, including earlier choices they remember and help they can obtain. Vary how that situation could have arisen. If two possible histories require different exact answers, the participant would have to give both on the same evidence. Find what would let them tell the histories apart in time. If any one acceptable action will do, look for one available move that serves every remaining history. Show how to find and make the move from what is available then (NOT.5 §4.4). A different good move in each history may leave the participant unable to choose. If another participant is to choose later, keep the alternatives available to them.

Before committing to that move, follow what it makes possible at the next choice. A correction can wait only if the intervening work still succeeds and the correction remains possible in time. A translation can support a different way to obtain the result. A joint edit may require asking which earlier decision to revise. A cue may make a performance possible while taking a discovery away from the reader. Enter where the difficulty occurs. When a translation loses a distinction, try the reader’s next step without it. If that step fails, trace the difference back to the source. For a failed edit, check which item and revision it referred to. A reader may need to learn an operation before an extra sign can help. Stop when the participant can do the required work with the available means and the remaining differences cannot affect it.

### NOT.Reference:3.3 - Constituent actions in ongoing work

Defining an operator's binding rule can be part of constructing an expression grammar while a notation for working calculations is being designed. If users must transform an expression without changing its meaning, visually convenient grouping is insufficient: the interpretation of the transformed expression must remain recoverable. Symbol recognition and subject knowledge can both be present while the intermediate ability to follow binding and transformation rules is absent. The notation design must provide those rules and support their use; a successful reading of one expression does not establish the whole notation's suitability.

When a drawing groups several operations in a box, ask what the enclosing box is meant to denote. It may name a reusable method, identify a run that actually took place or simply save space. Decide from the work whether the reader needs to open the box, recover a relation across its boundary, or use its result as a whole. A rule for expanding the box establishes what a reader sees on expansion. A claim about which operations actually ran also needs evidence linking the description to that execution. Use FPF B.1.5.EW or B.1.5.RS when the constitution of the work or replacement of an operation affects the conclusion.

The same question arises for a recorded argument. To check it now, recover the premises, the steps that depend on them and the alternatives left open. To identify how the author found the step, look for evidence from the occasion, including what was supplied and when. Several routes may justify the same line. A later reconstruction can establish one of them without settling which was taken.

## NOT.Reference:4 - Worked connection - A formula, graph and table must change together

### NOT.Reference:4.1 - Construct the expressions and their interpretation

A group uses a simple rule, `r(q,b) = q + q + b`, over real numbers. Here q is one supplied input value and b is a shared parameter. The immediate work is to obtain values, inspect dependence on b and change that parameter. Here we stipulate the arithmetic meaning. Applying the rule to a price or a measurement requires a separate subject interpretation.

How should I draw the two occurrences of q? Try changing just one input. If the two places denote successive observations, a change to the second can leave the first intact. Here one supplied value must reach both places. Show the reader which uses a change to that value affects. The same b applies throughout this use of the rule. A list of outputs permits lookup at listed inputs. It can leave open how to change the rule or obtain a value at an unlisted input (NOT.1). Make the references and the grouping of the operands recoverable from parentheses or graph connections (NOT.2).

For an operation graph, connect the input q to both inputs of one addition, then connect its result and b to a second addition. NOT.3 interprets those connections as addition of the supplied real values. With b=1 and q=0, 1 and 2, the outputs are 1, 3 and 5. A reader can obtain them by following the graph without a software implementation.

NOT.4 permits the transformation `q + q + b` to `2*q + b` under that interpretation. The arithmetic identity supplies preservation for every admitted q and b. A shorter inscription may be useful for changing or explaining the rule, but its symbol count does not establish that every reader will find it easier.

### NOT.Reference:4.2 - Translate only as far as the receiving question allows

NOT.5 translates the rule at b=1 into the table `(0,1), (1,3), (2,5)`. Lookup at those three inputs survives. To test whether the table determines the value at q=3, change the rule by adding a term that vanishes on its three rows. Use one factor per listed input. For example, both `2*q + 1` and `2*q + 1 + q*(q-1)*(q-2)` agree on its rows, but give 7 and 13 respectively at q=3.

Suppose the team has independently established that at b=1 the output has a constant slope over all the q values under consideration. With exact values, the rise from 1 to 3 between inputs 0 and 1 fixes the slope at 2. The intercept is 1, the third pair fits, and the output at q=3 is 7 for b=1. The table together with that constant-slope premise determines the rule in q at this setting. Joining the points by straight segments supplies no premise about the slope beyond the plotted inputs.

To change b, consider what is known about the new setting. Both `2*q + b` and `2*q + 2*b - 1` give the same values for every q at b=1. Suppose the output at q=3 is known to be nondecreasing in b between 1 and 2. Together with the value 7 established at q=3, b=1, this gives a lower bound of 7 at q=3, b=2. For an exact prediction, check whether the rules still possible agree at the new input. The two rules above give 8 and 9 at q=3, b=2. To find a setting that guarantees a requested output, substitute the specified q in one possible rule and solve for the values of b that meet the request. Only those values remain candidates. For a proposed b, establish that it works under every rule still possible.

For lookup at the three listed inputs, the table alone suffices. When the order calls for the generating rule itself, supply it in the agreed form.

### NOT.Reference:4.3 - Interpret an edit before propagating it

Now a participant asks that the output at q=1 become 4 while the coefficient 2 remains fixed. NOT.6 treats this as a constraint on the rule, not as an isolated replacement of a displayed cell. Here the supplied rule in :4.1 gives `2*1 + b = 4`, hence b=2. The alternative rule in :4.2 would require b=1.5. Its agreement at b=1 cannot justify the same edit. The graph receives the new parameter; the table becomes `(0,2), (1,4), (2,6)`. Its former values were derived outputs, so they are recalculated.

If another participant also requires the old output at q=0 to remain 1, that requirement gives b=1. It conflicts with b=2 under the retained rule. The useful result is the conflicting pair of requirements and the assumption on which it depends. Silently choosing one edit would conceal the decision that the group must make.

An independent measurement record is different again. If its row says that an observed output was 3, a parameter change does not change that past observation. Keep the record and updated prediction separately so that the difference can inform the subject inquiry. Suppose a note at q=1, b=1 says only “3”. The old formula and a reading of 3 could each account for it. Before replacing the entry, find the calculation that produced it or the observation it reports. If its origin remains open, enter the new prediction alongside the note and leave the question of agreement with observation open.

### NOT.Reference:4.4 - Change the operation and revisit the affected construction

Suppose a later description replaces each occurrence of q with a fresh sensor read. This changes the operation assumed in :4.1. If consecutive reads return 4 and 5 while b=1, `read() + read() + b` returns 10; `2*read() + b` using the first reading returns 9. The former rewrite is still correct for a single supplied q, but it cannot be transferred to this new interpretation merely by replacing the printed name.

NOT.3 restores what an occurrence now does; NOT.4 reopens the transformation's condition. If the intended operation is to take one sample and reuse it, explicitly bind that sample once. If two observations are required, retain them. CMP.12 provides the algorithmic interpretation when implementing those instructions. The physical measurement method supplies what each read obtains and under which conditions.

Finally, NOT.7 can compare the group’s editing arrangements. A single named b avoids separately editing every derived row, while a table remains useful for direct lookup. Keeping both requires the correspondence already constructed in NOT.6.

The connected result is a usable rule, its complementary expressions and an account of what the change affects. An adequate answer may be the new table, the conflict, or the need for a different reading operation. This combination also applies to other expression families: the arithmetic and sensor supply the worked conditions, while the transferable work is to recover references, interpretation, loss and intended change.

## NOT.Reference:5 - Conditions of use, checks and recurring failures

When a combined use needs checking, ask whether its participants can recover the same subject references, whether each operation has the inputs and interpretation it consumes, and whether a change reaches every dependent expression that matters. Keep independent observations, intended constraints and derived values distinguishable. An unchanged source can retain its previous interpretation; a new receiving question can make a formerly harmless loss important.

Three failures need different repairs. More explicit syntax repairs ambiguous grouping or binding. A restored interpretation repairs an unknown operation. A translation supplement repairs a discarded distinction. Use the method that changes the difficulty observed.

Prepared readers can fill gaps from experience. To establish what a prepared reader can recover, derive the needed consequence from the signs using the available conventions and support. To check what a cue contributes, repeat the derivation without it. A failed route leaves other routes open. Two readings still allowed on the same evidence that require different exact answers rule out guaranteed recovery (§3.2). For a claim about what readers actually did, use evidence of their work. If the effect on performance matters, compare otherwise similar occasions with the cue changed or absent (NOT.7 §4.5). For a claim about a first reading, use evidence from the first encounter, with the usual help and before any extra explanation of the relation. The first explanation can affect a later reading even if the cue has been removed. For a design commission, give the designer the receiving work and leave open the choices they must make about referents, grouping, reading and change. An independently issued task should carry that same commission and the context its recipient can use. A completed legend handed to the learner supplies its design choices. Their subsequent reading can show how they use it. Earlier work may already show their own design decisions. EXD supplies methods for explanation. HCD supplies learning methods when a human reader needs to develop the capability.

Temporal and embodied uses require further care. Recover the reference that determines when or where a sign applies. A pause may be a specified rest or an observation gap; turning a body changes the room direction of body-right. NOT.8 carries these distinctions through decoding and keeps a correctly interpreted instruction separate from the capability to enact it. Its rhythmic and movement cases offer different ways to test that general method.

Additional assurance should serve the next use. A small construction and its changed-condition case can settle a local design choice. A claim about faster human learning or broad usability requires more than that construction. Seek the corresponding evidence when that stronger claim matters; retain the useful bounded result meanwhile.

## NOT.Reference:6 - Consequences and Architectural Rationale

This repertoire makes the expression and its interpretation available for deliberate work. Practitioners can expose a tacit step, preserve a useful rewrite, return from a lossy summary, coordinate complementary forms or redesign an expensive operation. They can hand a named contribution to another user and make available any conventions that user cannot recover unaided.

The organization follows operations across media. A catalogue organized by mathematical symbols, programming languages, diagrams, music and dance is valuable for finding established conventions. It would repeat several design problems here while hiding their common structure. The methods let practitioners reuse existing notations and preserve or construct different conventions where their practices need different distinctions or operations.

Formation, interpretation and transformation have distinct results. A well-formed expression can still lack an interpretation; an interpreted expression can lack an effective evaluation algorithm; a valid result can be expressed in a form that makes its revision difficult. Keeping those questions separate lets their methods connect without crediting syntax for a mathematical proof, a computational construction or a performer's preparation.

Translation and coordination also differ. A one-way translation may deliberately discard information irrelevant to its receiver. Continued joint use needs correspondence and an update policy, sometimes retaining several noninterchangeable accounts. Redesign then asks whether the resulting reading and editing operations justify their combined burden. NOT.8 specializes these operations where temporal or embodied carriers change the references and access conditions.

The two Parts group this presentation. A narrower mathematical, programming or performance profile can reuse several bodies and add the rules peculiar to its practice. Such a profile must state which new operation or distinction it adds.

## NOT.Reference:7 - Shared sources, alternatives and refresh

The following sources inform both the methods and their organization.

| Source line | Contribution and comparison |
| --- | --- |
| Blackwell and Green's [Cognitive Dimensions account](https://www.cl.cam.ac.uk/~afb21/publications/BlackwellGreen-CDsChapter.pdf), especially activities and notation/environment distinctions | This historical framework makes the operation being assessed and design trade-offs discussable. NOT.1 and NOT.7 connect those observations to a construction and a comparison. A list of desirable dimensions alone does not decide a redesign. |
| [NotaScope](https://ieeevis.b-cdn.net/vis_2023/pdfs/v-full-1328.pdf) and the [2024 Programming User Experience method](https://ppig.org/files/2024-PPIG-35th-brazauskas.pdf) | Matched expression galleries and structured expert observations can expose design differences. The metrics and the small expert study support comparisons within their respective scopes. Neither supplies a universal measure of understanding. |
| Expression rules, binding and graphical reasoning in NOT.2–.4 | Use Dutilh Novaes on how the arrangement of signs enters reading and on practice with external aids. Macbeth shows how to reason through inscriptions. Piedeleu and Zanasi give rules for composing and interpreting a class of diagrams. To justify a particular manipulation, establish the applicable rule and interpretation. |
| [Bidirectional programming](https://janis-voigtlaender.eu/papers/ThreeComplementaryApproachesToBidirectionalProgramming.pdf) and [partial states](https://link.springer.com/chapter/10.1007/978-3-032-22723-2_2) | These constructions expose information loss, retained complements and different meanings of an update. NOT.5–.6 adapt those questions to coordinated representations; automatic two-way copying is inadequate when a target edit is ambiguous or conflicts with a retained condition. |
| Ainsworth's [DeFT account](https://www.inf.ufpr.br/alexd/REPRESENTACOES_EXTERNAS/Ainsworth_2006.pdf) and the [recent meta-analysis of multiple representations](https://link.springer.com/article/10.1007/s10648-024-09958-y) | Complementary forms can constrain interpretation and support different operations, but coordination and preparation cost matter. These contributions support a conditional choice of several forms, not an assertion that adding forms always improves learning. |
| Solkattu, Takadimi, movement-notation and auditory-notation sources compared in NOT.8 | Different conventions reveal the importance of temporal reference, segmentation and the distinction between a score and its realization. The synthesis keeps the different meanings these conventions assign to syllables, gestures and silences. |

Current rewriting and binding research can improve how expressions are transformed; bidirectional methods can change which updates are recoverable; empirical studies can revise the assumed burden for particular readers and media. Reopen the affected method when such a contribution changes its construction or supported use.

## NOT.Reference:8 - Relations to other frameworks

[Mathematical Thinking (MATH)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-PRACTICE-DPF.md) supplies objects, compositions, arguments and interpretations used when the represented construction is mathematical. [Computational Thinking (CMP)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md) supplies effective procedures, including interpreters and translations. Use NOT to design the expression conventions for those methods. When the work requires a computed consequence, it also needs an effective procedure for obtaining it.

[Mathematical Modeling (MMP)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md), [Physical Thinking (PHY)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/PHYSICAL-THINKING-DPF.md) and FPF C.29 connect a subject with mathematical constructions and interpreted observations. B.5.MPC coordinates mathematical, physical and computational contributions when they are jointly needed. NOT.5–.6 help express those correspondences while keeping the related objects and claims distinguishable.

In FPF Core, C.37.MP relates the claims needed when different uses of a working method require complementary descriptions. Explanation Design (EXD) develops explanations; Human Capability Development (HCD), in the Human Capability Engineering Suite, develops and assesses human capabilities. They remain external contributions, used when the work needs that result. A notation repair can help any of them, while an operation missing from the method or from the reader's preparation needs the corresponding method or learning contribution.

The [Suite Reference (Foundational)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/FOUNDATIONAL-THINKING-DPF-SUITE-REFERENCE.md) locates the publications and their shared architecture. Use the cited body's operative rules when its question arises. If an available edition changes those rules or no longer supplies the result your use needs, revisit that dependency even if the PatternID is unchanged.

## NOT.Reference:End

# Part A - Design what can be expressed and done

## NOT.1 - Choose the Distinctions and Operations a Notation Must Support

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### NOT.1:1 - Problem frame

**Use this when** you are choosing or designing a notation and cannot yet say what its users must be able to express, recognize or do with an expression. A candidate may name all the right objects while hiding their order, dependence or duration. Another may express the distinction but make a frequent change require rebuilding the whole description.

Start from the user's work. If the operation is unclear, compare how two similar entries arose and what the user might need to do with each. Without entries, sketch the information the user has (§4.1). Group cases the user cannot tell apart with the signs and help available at the time. Within a group, try varying how an entry arose, the order of events or how long they lasted. Follow the consequences for the next step. For an exact answer, check whether it could differ within such a group. If any one acceptable action will do, find one the user can take throughout the group. If the user must be free to choose later, preserve the means to identify and take each promised option. The proposed expressions and the knowledge available to their reader may already suffice.

The reader needs enough knowledge of the practice to explain why the cases differ and what a useful result would be. The designer can supply that knowledge or obtain the needed distinctions and inferences from a collaborator or an established source.

The result is a choice of distinctions and operations to support, with grounds showing how the proposed notation makes them available. For a class of expressions, show how to recover the distinction and carry out the operation under the stated conventions (§§4.2–4.4). A single construction can settle a question about one expression. An observation can establish what someone did on that occasion. The work may also justify keeping an existing notation, preserving an unresolved choice or obtaining a missing subject account before adding symbols.

If a suitable notation already exists and only one expression needs repair, construct that expression under its rules using A.6.3.RT.OE. Return here when the rules themselves lack a needed distinction or make the required operation impractical.

### NOT.1:2 - Problem

How can a notation designer determine what the notation needs to make possible before committing to its symbols and rules?

A list of concepts leaves the work underdetermined. The same concepts can enter different compositions, questions and changes. A notation sufficient for recognizing an object may be insufficient for constructing it; a description sufficient for one question may discard what another question needs. Designing from familiar examples alone can conceal these differences until a new case exposes the missing distinction.

### NOT.1:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Discrimination and economy | An explicit distinction may cost more to write and less to read. Omitting it can prevent the required conclusion. |
| Reading and changing | A compact finished description can be expensive to revise. |
| Shared conventions and reader preparation | Familiar conventions save explanation for one group while imposing learning or translation on another. |
| Expression and environment | A distinction may be carried by marks, layout, an interaction or available context. Changing the medium can remove that support. |
| Present work and discovery | Trying a notation can expose a useful operation absent from the initial requirements. |

### NOT.1:4 - Solution

**Start with the operation and what the reader will have at that point → identify the distinctions it needs → find what carries them → establish what the reader can do across the intended uses (§4.4) → keep what works or revisit the signs or the operation where a use fails.**

#### NOT.1:4.1 - Choose an operation and the conditions for performing it

Describe what the user starts with, what they do and what they need to obtain. Prefer a question such as “after exchanging these two operations, what changes in the result?” to an aim such as “make the notation intuitive”. The former exposes what an expression must support.

Specify the preparation and access on which the operation relies. A mathematician may use established algebraic conventions. A performer may recognize a learned gesture. A program may receive only serialized text. What can an AI agent inspect? A rendered page, extracted text and an editor's internal structure can expose different relations. Include the context the intended user can access.

**What if the operation is still unclear?** Follow the work to a point where someone has to decide how to continue. If there are no entries yet, make a first sketch of the available information and the possible next moves. Regroup the entries by how they were obtained, by what they concern or by what would change them. What can you answer now that the original arrangement left unclear? Which comparison, substitution or return to an earlier step made a difference? Try a different grouping on the same evidence. If it supports another conclusion, check the competing groupings against the work that produced the entries. Obtain any missing premise from the subject. Where the author can choose, mark the choice and show what would change under the alternative.

Give the next reader the means to perform the operation. If finding the grouping is their task, keep the original entries available for a first attempt before showing the comparison.

One operation can settle a commission limited to that use. For a family of uses, trace each intended use and any separately promised use to the distinctions and reading rule it needs. A composition or decoding rule can cover an entire family of expressions. Use contrasting cases when they help discover a distinction the reader needs or test a disputed distinction. For a shared expression, vary a local part while keeping the proposed summary fixed. Can another reader still recover the needed effect on their part or on the whole? When several readers can edit the expression, determine which choices they can make separately and which must identify the same item, revision or agreed change. One argument about the shared convention can cover several uses.

#### NOT.1:4.2 - Find cases whose difference changes the work

Start with what the reader must obtain. For an exact answer, see whether two possible situations can give different answers. If the answer is fixed by what the reader already knows, the same expression may serve the entire group. Two arrangements of the same components can have different outputs. Two performances with the same starting times can have different sustained intervals. For a choice of any acceptable action, consider the alternatives that the reader would still group together and the actions each permits.

Try the proposed notation with the context available at the moment of use. The reader has to work from the same evidence in all the situations they cannot tell apart. Different required answers within that group reveal a loss. If any one acceptable action will do, look for one the reader can take throughout the group. Three possible editions might allow {A,B}, {B,C} and {A,C}. Every pair allows an action, while no action serves all three.

**Who gets to choose?** If the reader must know all the options, the set itself is the exact answer. One common action could conceal a lost alternative. For a promise of free choice, check each option the reader is entitled to take. Can the reader tell when it applies? Using the available signs and controls, can they carry it out in a way that works throughout the group? If the choice comes after an edit, use what will still be available then.

When a needed distinction is missing, add a distinguishing reference, an accessible query or a reading rule backed by subject knowledge. If the context already supplies what the reader needs, the expression can stay as it is. [NOT.5:4.4](#not544---expose-distinctions-the-target-collapses) gives the corresponding test when translating an expression.

Conversely, two visibly different cases may be interchangeable for the present operation. Keep their shared representation if that simplification preserves the needed result. The question determines which differences matter.

A deliberately unfinished choice can itself matter. If the work permits an unspecified order or duration, retain a way to leave it unspecified and a way to recognize when the next operation needs it settled. A convention that silently chooses a value would change the work being described.

#### NOT.1:4.3 - Locate the information and operations behind the marks

Follow the user through the proposed operation. At the first step that uses a name, a relation or a transformation, trace how the reader can recover it from the marks, conventions, surrounding account or tools. If the contribution of a cue is unclear, try hiding or replacing it while keeping the task and other support fixed. Can the reader still recover what that step needs? Trace any remaining ambiguity to the first step it affects.

This examination can reveal three different needs:

- The difference is known but cannot be expressed or recovered under the available rules. Design a way to carry it.
- The expression carries the difference, but obtaining or changing it is too costly. Change the arrangement or the supported operation; NOT.7 develops that redesign.
- The practice has not supplied the needed distinction or inference. Obtain that contribution from the relevant practitioner or method before prescribing how it must be expressed.

Test the whole expression and its usable context. A symbol may be ambiguous in isolation yet clear in a composition. A diagram may be clear to a prepared human reader while its plain-text export loses the grouping on which that reading depends. Preserve the effective context or revise the notation for the receiving conditions.

#### NOT.1:4.4 - Try a design choice through use

Propose a change capable of supporting the selected operation. It could mark operand groups, refer to a shared component, expose event duration or distinguish an unresolved alternative. Establish how a reader can recover the needed distinction under the proposed convention and the context available to them. A decoding rule can settle that question throughout its domain. When a difference could still be lost, construct the contrasting expressions and follow the operation through each.

Where modification matters, change an input, component or relation and follow the resulting edits. A contrasting case can expose a failing rule. For a reusable design, explain which construction or subject condition preserves the required operation throughout the intended expressions and changes. Trace an edit to show the reader what changes and what stays fixed.

Separate the notation's contribution from supplied subject knowledge. In a diagram for composing functions, arrows can expose the order of application; the functions and the ability to apply them supply the numerical result. If the result cannot be obtained because an algorithm or physical law is missing, return that question to the corresponding practice.

Trace each step of the proposed reading back to a sign, a convention or a skill the user can draw on at that point. Show how to perform the steps together in the time available. If a skill must be assumed, give the conclusion for users with that skill. If two cases with the same available signs require incompatible actions before further information arrives, the notation alone cannot guarantee correct performance in both. For a claim about a particular user’s skill or performance, start with evidence from comparable work or from the occasion in question (C.2.8 §§4.3–4.5). Obtain any evidence the assignment requires. For an optional inquiry, weigh what it could add to the finding, the design or the grounds for use against its cost, the delay and the work it would displace (C.11.DUA §4.2).

#### NOT.1:4.5 - Compare the work enabled and the work displaced

Compare candidate notations on the selected operations under comparable conditions. Look for a practical trade-off: a shared definition may make one update cheap while requiring the reader to follow references; expanded expressions may be easy to read locally while repeating changes in several places.

**Would one form suffice?** Try the required operations with each form alone. Try them together where one supplies something the other lacks. Can the reader move between corresponding parts when needed, including after a change? Keep both with a usable correspondence if only the combination supports the work ([NOT.6 §§4.3–4.5](#not643---construct-the-relations-that-let-results-be-combined)). When one form already suffices, what would the second add? Weigh that gain against the cost of adopting it, moving between forms and keeping them in agreement.

State what will decide the choice and compare the alternatives on the characteristics that matter for it. One contrast can settle a local choice when it rules out every candidate but one and you have shown that the remaining form supports the intended operations with the available preparation and access and meets any agreed terms.

Another designer can reuse a documented observation when the notation, operation and working conditions still match. To compare two admitted profiles under a declared comparator, use A.19.CPM. A.19.SelectorMechanism governs selecting a set from those results. One notation may make a needed expression easier to read while another makes its next alteration easier to perform. Establish each advantage in the intended work. If the effort for one operation is still unknown and could change the ordering, indicate what remains open. Whoever holds the choice can use an established trade-off to select a notation for the intended work, or retain both for their different uses. A trade-off vocabulary helps identify what to examine. Ground a claim about the reader’s ability in evidence of the operation under its intended conditions.

Trying a candidate can reveal that the original question was incomplete. Revise the selected operations or cases when the newly visible distinction changes a useful next move. Try the revised operation with the proposed notation on the affected cases. If the convention is meant for a class of uses, repeat the argument for that class (§4.4). This is a development of the problem and its proposed solution, for which C.40.CD supplies the common method.

#### NOT.1:4.6 - Retain the decision at the scale needed for the next construction

State the operation to support, the distinction it needs, how a candidate carries it and the burden or unresolved choice that remains. A short explanation beside the candidate can suffice.

Keep the contrasting cases needed to construct, teach or revise the rule. A pair can show why two answers must differ. To show why no single action will do, keep the argument or enough cases to rule out every option. Before dropping a case, try the remaining group. If an action would then work throughout, the case matters to the argument (§4.2).

Stop when the next notation construction or choice is clear enough to undertake. Detailed expression formation, interpretation and transformation can then be developed where needed. Reopen the affected choice when the operation, the distinctions it needs or the conditions for using the notation change. Even for the same operation, could the reader still find the distinction with the means now available?

### NOT.1:5 - Archetypal Grounding

#### NOT.1:5.1 - Same components, different composition

A team is designing a diagram notation for constructing pipelines of functions. Its first sketch shows the input value, a place for the unknown output and an unordered collection of function names. The current operation is to determine the result and then swap two functions while keeping the resulting connections clear.

Use the supplied functions `f(z) = z + 1` and `g(z) = 2z`, with input `3`. Applying `f` then `g` gives `g(f(3)) = 8`. Applying `g` then `f` gives `f(g(3)) = 7`. Both cases have the same named components. The unordered sketch therefore loses a difference that the operation needs.

The designer tries directed connections, with the rule that a connection passes the output of one function to the input of the next:

```text
3 -> f -> g -> result     gives 8
3 -> g -> f -> result     gives 7
```

Now the reader can recover the composition order and derive each result from the supplied functions. Exchanging the two functions changes their connections; merely dragging a box on the page must either preserve those connections or expose that it changed them. The design has acquired both an expression requirement and a question about the editing operation.

If the diagram is only an inventory of available functions, the original unordered sketch can remain adequate. If later work needs branching or shared intermediate results, try those operations before deciding how their connections and identities will be expressed. Success with this linear case leaves those questions open.

#### NOT.1:5.2 - Same starting times, different durations

A notation for a sequence of signals lists their starting times in units of a shared pulse. Two sequences both start signals at `0` and `2`. In sequence A each signal lasts one unit; in sequence B each lasts two. The intervals are half-open: the signal is active at its start and inactive at its end.

For the question “when should each signal begin?”, the list `0, 2` suffices. For “is a signal active at time 1.5?”, it does not: the answer is no for A and yes for B. The omitted duration now changes the answer.

Try pairs of `(start, duration)`. Sequence A becomes `(0, 1), (2, 1)` and B becomes `(0, 2), (2, 2)`. Add each duration to its start and check whether 1.5 falls within the interval. A timeline with interval bars might help with repeated overlap questions. If a text channel strips the spaces that align the bars with the time scale, the pairs still convey the intervals. Check the possible reading advantage of the bars before keeping both forms.

If a performer's action determines the duration later, retain that unresolved value and identify which questions remain answerable. Suppose the first signal's duration is still to be chosen between 1 and 2. Write `(0, d)` with `d in {1, 2}, not yet chosen`. In either case the signal is active at 0.5. At 1.5 the answer remains open. Choosing `d = 2` makes the latter answer yes. The starting-time question remains answerable throughout.

What if the performer can see both values but the playback device always stops the signal after one pulse? If the performer chooses before playback, give them a duration control and check both settings. If they can decide during the first pulse, check how late the device can still act on their choice. Use [NOT.8 §4.4](#not844---construct-the-readers-route-through-the-expression) to check how much time is available to act.

### NOT.1:6 - Bias-Annotation

Fluency can hide a notation's demands. A designer who knows the answer may supply order, grouping or duration from memory while believing the expression carries it. Test the selected operation with only the expression, declared conventions and available context. C.2.8 distinguishes this expert judgement from an actual reader's recovery.

A successful notation for one audience can require unavailable preparation in another. Apply a reading result to its audience, operation and access conditions. A human reading and a program’s interpretation may depend on different inputs or operations. Check the receiving conditions that can change the choice.

### NOT.1:7 - Conformance Checklist

Use these questions to examine the design decision when its adequacy matters.

- Can the intended user identify the working operation, its starting information and the result they need?
- Which differences would change the required answer, including the set of options if the reader needs them all? If any one acceptable action will do, which action works throughout each group of cases the reader cannot tell apart?
- Which choices belong to the reader? Can they recognize and exercise each option in time? What allows different cases to share an expression?
- Is the necessary information available in the expression, its declared conventions or an accessible interaction?
- For this task, can the intended reader use the expression and, if needed, change it? For a promise of reuse, how does the reading or editing rule cover the admitted family?
- Are the subject knowledge and reader preparation needed for that use recoverable?
- Is it clear what to construct next, what remains uncertain and who takes on extra work? What would another designer need to check or revise the decision?

### NOT.1:8 - Common Anti-Patterns and How to Avoid Them

| Failure | What changes the next move |
| --- | --- |
| Choosing symbols from a concept inventory | Add the relation or operation that distinguishes cases. The pipeline inventory names both functions but loses their order. |
| Validating recognition while relying on manipulation | Try the required change. A reader's ability to name a diagram's boxes leaves the effect of moving or reconnecting them unresolved. |
| Requiring every difference to be written | Try the operation with the difference omitted (§4.2). Keep the simpler expression if the available context and signs still support the required answer or action and leave the user every promised choice. |
| Completing an unknown to fit the notation | Express the unresolved choice or narrow the answerable question. A supplied duration would change the partly designed signal sequence. |
| Treating a familiar layout as shared context | Check which parts of the layout reach the reader. Text export can remove grouping used in the displayed diagram. |

### NOT.1:9 - Consequences

The next notation decision becomes a choice about work that can be attempted. A designer can explain why a distinction, convention or editing operation is needed and can recognize when a simpler notation suffices.

Establishing a notation requirement can take analysis of an existing rule, construction of contrasting expressions or observation of use. It can also reveal a gap in the subject account that notation design alone cannot settle. Keep the operations and conditions the grounds cover. A new use may depend on a distinction that was dispensable for the earlier one.

### NOT.1:10 - Architectural Rationale

A notation provides ways to form and use expressions. What to support depends on what the user needs to obtain or change. Starting with that operation connects the subject matter, reader preparation and representation.

To see whether an omitted distinction matters, try to construct a contrast. If cases indistinguishable to the reader require different exact answers, no rule on that information can always answer correctly. When any acceptable action will do, test for one that works throughout each such group. If the reader must be free to choose, check every promised option (§4.2). Where the information falls short, recover the difference, obtain additional information or qualify the use. A decoding or cost argument can establish what the representation permits under its assumptions. For a claim about what intended readers actually did and what it cost them, use evidence of their work under the relevant conditions.

The method derives a notation requirement from the work the expression must support. A general argument, a decisive contrast or observations of use supply different grounds for choosing a scheme. NOT.2-.4 develop formation, interpretation and transformation rules. A.6.3.RT.OE addresses a different starting condition: the scheme is available and an operative expression must be built under it. C.2.8 characterizes what a prepared observer can extract; the present method uses that question to construct or choose a scheme.

### NOT.1:11 - SoTA-Echoing

| Source and contribution | Adoption and limit |
| --- | --- |
| Blackwell and Green, [Cognitive Dimensions of Notations](https://www.cl.cam.ac.uk/~afb21/publications/BlackwellGreen-CDsChapter.pdf), historical foundation, especially the activity and system analysis sections | Adopt analysis relative to activity, notation, environment and medium. The method uses concrete operations to expose costs and trade-offs. It retains the source's warning that the dimensions are not a checklist yielding a universally best notation. |
| Brazauskas and Blackwell, [PUX Explorer](https://ppig.org/files/2024-PPIG-35th-brazauskas.pdf), PPIG 2024, §§2, 4.2 and 6 | Adapt the co-development of design problem and solution and the activity/experience comparison. Its study involved six specialist music-notation researchers. This supports a design aid at that scope, not general performance gains. Its trade-off weights were assigned from textual descriptions; they are not measured universal effects and are not imported here as quality scales. |
| Ross and colleagues, [Affordances of Sketched Notations for Multimodal UI Design and Development Tools](https://arxiv.org/abs/2508.09342), preprint abstract. [VL/HCC 2025, pp. 314–324](https://doi.org/10.1109/VL-HCC65237.2025.00042) | Retain the distinction between isolated-symbol recognition and interpretation of a whole contextual sketch in AI-assisted work. The abstract motivates checking the receiving context. It does not establish a general advantage of a particular design or interpreter. |
| Kruchten, McNutt and McGuffin, [Metrics-Based Evaluation and Comparison of Visualization Notations](https://ieeevis.b-cdn.net/vis_2023/pdfs/v-full-1328.pdf), IEEE VIS 2023, §§3–4 and [gallery limitations, PDF p. 9](https://ieeevis.b-cdn.net/vis_2023/pdfs/v-full-1328.pdf#page=9) | Reuse matched examples and their metrics to locate differences for closer reading when comparing working notations. The method assumes expressions implementing the shared tasks. Its metrics do not capture the whole user experience or supply a universally best notation. |

**Choosing the design move.** Cognitive Dimensions and PUX can suggest another activity to try. In §4.1 use the work to find a particular operation within that activity. What could someone do after grouping the entries one way that they could no longer do after grouping them another way? In §4.2 the answer can turn on one missing option even when both arrangements allow a successful next move.

A gallery of matched examples lets us look for repeated costs once we know which tasks the examples must support. What work would disappear from the comparison if we kept only tasks already expressed in every notation? Account for that difference before using the gallery. Building it takes work, but it can expose repeated editing costs hidden by a single success. [NOT.7 §4.5](#not745---compare-the-same-operation-and-the-burden-it-moves) shows how to investigate the remaining trade-offs when a single contrast leaves the choice open.

Here we use these comparisons to decide what a notation must support. In §5 the missing order prevents a calculation, while a duration can remain open for some questions. When the question is what a prepared reader recovers, use C.2.8. If trying the notation changes the question itself, use C.40.CD.

### NOT.1:12 - Relations

| Pattern | Contribution to the working method |
| --- | --- |
| A.6.3.RT and A.6.3.RT.OE | Choose a representation and a medium that support the intended operation. If using an existing notation, construct the expression under its formation and interpretation conventions. Develop a missing convention here when it prevents the required construction or reading. |
| C.2.8 | Characterizes recoverable structure for a prepared reader with stated access and effort; use it when extraction difficulty changes the notation choice. |
| C.40.CD | Develops a problem and candidate ways of dealing with it together when a notation trial changes the useful question. |
| C.11.DUA | Weigh another comparison against its cost. Seek a further reading for an open question about actual use when existing work leaves a consequential difference unresolved, or when the reading is required. |
| A.19.CPM and A.19.SelectorMechanism | Govern reusable comparison and set selection under declared conditions; preserve trade-offs instead of forcing one winner. |
| MATH.17/.18 and CMP.12 | Supply mathematical constructions and interpretations, or an effective interpreter and translation. They develop consequences and operations whose needed expression can be selected here. |
| NOT.2-.4 | Develop the chosen expression-formation, interpretation and transformation rules. |
| NOT.5/.6 | Develop translation and complementary representations when the needed operations call for more than one notation. |
| NOT.7/.8 | Develop redesign around difficult operations and notation whose distinctions unfold in time or embodied action. |

### NOT.1:End

## NOT.2 - Define Expression Rules for Recoverable Binding and Composition

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### NOT.2:1 - Problem frame

**Use this when** a notation needs rules for combining expressions or referring to their parts, and the proposed marks leave those rules unclear. Readers may disagree about an operation's operands, the declaration an occurrence of a name uses, or which connections join two components.

The working question is “How can another user construct and recover the intended arrangement under these rules?” Start with the arrangement the user must produce or read. Identify its components, their roles and the connections that affect the intended operation. An expression with two plausible readings can reveal a distinction the rules must preserve.

The result is a set of formation, binding and connection rules sufficient for the admitted expressions and their intended operations. A fixed form may need only named places and their meanings. For a language with reusable constructors, establish how the rules determine the reading of their permitted combinations. A worked reading can show how to use them. Repeated automated processing may warrant a fuller grammar or a parser.

The reader must know what the relevant components and operations mean, or have access to an account that supplies those meanings. The examples below require elementary arithmetic and the stated conventions. Theory of formal languages and category theory are optional tools for extending or proving properties of a scheme.

Use the rules already provided by a suitable notation when they settle the question. A.6.3.RT.OE helps construct an operative expression under such a scheme. Use NOT.1 first if the work has not yet determined which distinctions or operations the notation must support.

### NOT.2:2 - Problem

How can the rules for forming an expression expose its components, references and permitted composition well enough to support the required reading or change?

A printed formula can conceal two groupings. The same letter can name an external parameter and a locally introduced variable. Diagram ports with the same value type can have different roles. Correctly recognizing the individual signs therefore leaves open which whole has been expressed.

### NOT.2:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Compact writing and recoverable structure | Omitting delimiters saves space but can hide an operand boundary. |
| Local naming and larger composition | A useful short name inside one component can collide with a name supplied by its surroundings. |
| Equal types and different roles | Two admissible inputs may occupy different positions in an operation. |
| Flexible presentation and stable interpretation | Layout may change while connections remain; another layout change may alter the expression. |
| Partial construction and usable interpretation | An unfinished expression can retain a missing part, provided the reader knows which operations remain available. |

### NOT.2:4 - Solution

**Identify the constructors and their places → make grouping recoverable → resolve references and define permitted connections → establish how the reader recovers the required arrangement → abbreviate only what that reader can recover.**

#### NOT.2:4.1 - Identify the expression constructors and their operands

Take the needed operation and distinctions from the working question or NOT.1. Follow the operation from its inputs. Try changing one input or exchanging two where the operation permits it, including two of the same type. If inputs must vary together, change them together and follow the effect of each role. Give separately replaceable parts places of their own and distinguish any roles the exchange affects. Describe the resulting elementary expressions and how to combine them. For each construction, identify the required parts and what may occupy each place.

Which parts must users be able to change independently? See §5.1 for the scope of a locally declared name and §§5.2–5.3 for operand roles and grouping.

State the restrictions that the intended use needs. The restrictions may concern the kind of an operand, the number and order of connections, or a relation between component interfaces. Keep a missing part visible when partial construction is allowed. Identify the operation that requires the part to be supplied.

#### NOT.2:4.2 - Make the composition structure recoverable

Choose how a user can determine which parts belong to each construction. Text may use delimiters, indentation or precedence; a diagram may use enclosures, named ports or connections. A notation unfolding in time may use a learned boundary gesture or a segmentation convention. Explain the selected rule where its effect is not already established for the intended reader.

If the grammar admits nesting, recover the outer operation and its immediate parts, then repeat that reading within each part. This is a useful structural reading for tree-like expressions. When a component is shared or a connection returns to an earlier component, expose its reference or connection so the reader can distinguish a shared component or cycle from nested copies.

Choose the structural distinctions needed by the operation. Some schemes identify several bracketings or drawings as the same expression. Establish the relevant equivalence before omitting their differences. If alternatives are intentionally unresolved, show that unresolved choice and postpone only the operation that needs it decided.

#### NOT.2:4.3 - Define which declaration or external value a reference uses

Identify the constructions that introduce local names and the parts in which those names apply. State how a name occurrence reaches its declaration or an input supplied from outside. For a moving label, try transferring it between two uses. Establish from the intended operation whether the second use should follow the label or still address the original item. Place the lookup accordingly (§5.4). A stored referent may stay fixed across uses while a lookup at use can follow the label. The visible extent of a box or line becomes a scope boundary only through an established rule of the notation.

For a notation with lexical scope, a common rule resolves a name at its nearest enclosing declaration with that name; if there is none, the value must come from the declared external context. Adopt that rule only when it fits the intended interpretation. Other schemes can make references available through earlier statements, explicit identifiers or connections. Define their resolution accordingly.

Where the grammar permits names to repeat or an input to remain free, determine how each such reference resolves. A trace through an expression can expose a disputed binding. Here a free input is one whose value must be supplied from outside the expression. If insertion, copying or renaming changes which declaration an occurrence reaches, expose that change before treating the result as equivalent. NOT.4 develops transformations that preserve the intended use.

For a reusable component, distinguish its locally introduced names from the inputs and results made available at its boundary. Compose components by those boundary references. A displayed label can be repeated without identifying its occurrences as the same declaration; the reference rule must settle that question.

#### NOT.2:4.4 - Define the permitted connections between components

Specify which component places can be connected and what the connection means for forming the expression. If a connection passes a result to an operand, include the operand's position or role as well as its accepted kind. Two inputs of the same kind may still be ordered.

Construct the compound expression and determine its remaining external inputs and outputs. Check each newly connected boundary; an unconnected required input remains an input to be supplied. If the scheme permits shared values, show how repeated references obtain that value. If it describes resources whose copying requires an operation, include that operation rather than deriving copying from a forked line alone.

A connection that forms a cycle needs a rule admitting and interpreting that cycle. Depending on the practice, it might describe an equation, feedback through time or a repeated computation. Choose the intended construction before using one picture for these different operations. NOT.3 develops its interpretation, and CMP.12 supplies an effective evaluator when one is required.

Formation rules establish a permitted expression. Whether its described mathematical construction exists, its algorithm terminates or its physical realization works remains a question for the corresponding methods. The rules should expose the information those questions need.

#### NOT.2:4.5 - Construct and read the cases that challenge the rule

Read a finite nested expression from the outside in. Find the constructor that governs the whole expression using the grouping and precedence rules. Locate its operands. For each operand, pass on the declarations that apply in that position, including any hiding of earlier names. Repeat inside each operand until you reach elementary expressions. Resolve each reference where it occurs. Reassemble what you found and compare it with the intended structure. If the rules still allow several readings, retain the alternatives that can affect the operation. For a shared or cyclic structure, use the connection rule in §4.4. For the converse task, start with the intended references and build outwards from the parts. Mark grouping or qualify a name where the reader could recover the wrong structure. Read the completed expression under the agreed rules and perform the proposed operation on it.

Establish that the formation and reading rules cover the expressions the user must handle. For all finite trees, start with the elementary expressions in any permitted context. Then take any constructor. Assume the reading works for its parts with the declarations it passes to them. Show how the marks and rules recover that constructor, its operand boundaries and those declarations, or precisely the alternatives the work leaves open. This covers every depth of nesting. For shared parts or cycles check the reference and connection rules separately (§4.4). A contrast can expose a mistaken rule where an alternative reading would change the result. Depending on the chosen construction, change the grouping, reuse a name inside another scope, exchange two ports or introduce a shared component. Select the challenge because its interpretation can change the result.

When two readings differ, decide whether both are allowed for this task. For a required distinction, trace the divergence to its first cause. Check access to the rule before changing a delimiter, binding or connection. Make any intended equivalence explicit.

#### NOT.2:4.6 - Retain usable conventions and controlled abbreviations

Keep the rule at the scale required by its next use. A legend and a worked construction can suffice for a local diagram; repeated automated processing can justify a grammar, parser or structural editor. A user must be able to recover any omitted structure that changes the operation.

For an abbreviation, give the expansion or another way to establish its meaning. If several expansions are allowed, show why the difference does not affect the intended use. NOT.4 handles the corresponding preservation argument. Retain a visible distinction when no such argument is available and the choice matters.

The method finishes with rules that permit the required construction and make its use recoverable, or with a specific unresolved formation or interpretation question. For a proposed use, derive the reading or edit with the available conventions and aids (§4.5). For a claim about an actual use, look first at the work done and the help then available. A conclusion about learning also needs a basis for comparing what that reader could do before and afterwards under the relevant conditions. Learning and explanation methods can help when the work calls for teaching or for comparing reading costs.

### NOT.2:5 - Archetypal Grounding

#### NOT.2:5.1 - A sum with a local index and an external parameter

A team is designing a compact notation for repeated addition. Its proposed expression is:

```text
sum i=1..2 of i + p
```

The notation has not specified where the summation body ends. At external parameter `p = 10`, two readings give different results: `(1 + 10) + (2 + 10) = 23`, or `(1 + 2) + 10 = 13`.

Choose a constructor `sum(index, lower, upper, body)`. It introduces the index only within `body`; bounds use the surrounding context. Choose `add(left, right)` for addition. These rules express the first reading as:

```text
sum(i, 1, 2, add(i, p))
```

The occurrence of `i` in `add(i, p)` reaches the local index declaration. The occurrence of `p` has no local declaration and uses the external value 10. Substituting the two index values gives 11 and 12, then 23. The second reading has a different construction:

```text
add(sum(i, 1, 2, i), p)
```

Its outer operation adds the external parameter once and gives 13. The notation now makes the two operand structures recoverable.

Naming also matters. The expression `sum(p, 1, 2, add(p, p))` is a valid expression under the chosen lexical rule, but both occurrences in its body refer to the index. It gives 6 and no longer uses the external parameter. To rename the index while preserving that parameter, choose a name such as `j` that does not capture it: `sum(j, 1, 2, add(j, p))` still gives 23. Trace each occurrence to its declaration before and after the edit (NOT.4).

#### NOT.2:5.2 - Two ports of the same type with different roles

A diagram notation describes a ratio operation. It has two numeric inputs, `numerator` and `denominator`, and a numeric output. The supplied rule divides the numerator by a nonzero denominator. Source A supplies 6 and source B supplies 3.

The first drawing joins both sources to an unlabeled box. Knowing that both connections carry numbers leaves their operand positions undecided. Choose named input ports and preserve their identities when the box is moved or redrawn:

```text
A: 6 -> ratio.numerator
B: 3 -> ratio.denominator
ratio.result -> answer
```

The result is 2. Reversing the two input connections is another well-formed construction with result 0.5. Port names make that change visible even though the input types remain the same.

Now enclose the ratio in a reusable component. Its exposed inputs refer to those two ports, and its output refers to `ratio.result`. Renaming the internal ratio box or changing its position can preserve those boundary connections. Swapping the connections changes the expressed operation. A rule permitting the redraw need not permit the swap.

The same design question arises whenever compatible participants occupy different roles in a relation or operation. More elaborate diagram calculi can give the permitted connections and drawing equivalences mathematical definitions.

#### NOT.2:5.3 - Scope in a structured sequence

Suppose `sequence(A, B)` means perform A and then B, and `repeat(n, S)` means repeat S n times. Then `repeat(3, sequence(A, B))` contains three performances of each action. `sequence(repeat(3, A), B)` contains three of A and one of B. A written delimiter, spoken grouping cue or learned gesture can carry this boundary if the receiver can reliably use its convention. The temporal realization and effort of perceiving or performing it are further questions for NOT.8.

#### NOT.2:5.4 - Resolve a movable label at the time of its use

Three physical cups have permanent numbers 1, 2 and 3, volumes 20, 10 and 0 ml, and capacity 50 ml each. Removable tags A, B and C initially mark cups 1, 2 and 3 respectively. An instruction H says to transfer 5 ml from A to B. Each letter refers to the cup bearing that tag when the transfer is performed.

Write `H; swap-tags(B, C); H`, where the swap moves only tags. The first H gives volumes `(15, 15, 0)` by permanent cup number. After the swap, B marks cup 3. The second H therefore gives `(10, 15, 5)`. Both transfers have sufficient source volume and destination capacity.

The abbreviation H retains a lookup to perform, not cup numbers fixed when H was defined. If the intended instruction instead bound A and B permanently to the original cups, the same two transfers would give `(10, 20, 0)`. The designer must choose the rule matching the work. Changing the tags is an action on the represented situation; renaming a letter in the notation while preserving its reference is a different change.

### NOT.2:6 - Bias-Annotation

A designer can mistake their own intended grouping for a rule already available to the reader. Recover the expression from its declared conventions before relying on the intended result. Moving `p` inside the sum changes how often it contributes. Renaming the index `p` captures the external reference.

Familiar programming conventions can also be imported into another notation without justification. State the resolution policy that fits the represented work. An arrow, enclosure or repeated name acquires its binding and composition role through that policy.

### NOT.2:7 - Conformance Checklist

Use the applicable questions when the construction rules need checking.

- Can the reader recover the components and the places they occupy from the expression and available conventions?
- Are the groupings that change the operation distinguishable, or explicitly retained as unresolved alternatives?
- Does each needed reference reach its declaration, external input or unresolved place according to the stated policy?
- Do composition rules account for the roles of connected participants and the resulting external boundary?
- Do the formation and reading rules preserve the required grouping, reference and connection over the admitted expressions? Use a contrasting construction if it can distinguish disputed readings.
- Can an abbreviation be expanded or otherwise interpreted without losing a distinction needed by the operation?

### NOT.2:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Supplying a constructor list without binding rules | State which constructors introduce names and where those names apply. The sum's index declaration governs its body. |
| Treating a repeated spelling as the same reference | Resolve the occurrence through its context. Local `p` can hide the external parameter in the sum example. |
| Checking input types but ignoring operand roles | Identify ordered or named places. The ratio receives numbers in either arrangement but computes different answers. |
| Letting layout imply an undocumented operation | Define which spatial or temporal relations carry grouping and connection; preserve those relations when changing presentation. |
| Dropping delimiters without recoverability or equivalence | Retain them until the precedence rule or an appropriate equivalence justifies their omission. |

### NOT.2:9 - Consequences

Users can construct expressions whose parts and references can be recovered, and can locate where a change alters the described operation. The same rules provide an input to interpretation, translation and automated processing.

Explicit structure can make an expression longer or impose conventions to learn. Controlled abbreviations and alternative views can reduce that burden once their interpretation is established. A scheme can also require a richer account of scope or interfaces than the first examples revealed.

### NOT.2:10 - Architectural Rationale

Formation, binding and composition answer connected questions. Formation identifies how an expression is built. Binding determines how its references obtain their values or participants. Composition determines how component boundaries are joined. A grammar that answers only the first question can leave the other two undecided.

This method develops the missing rules. NOT.1 selects what the work needs them to support; NOT.3 gives the interpretation and reading operations. A.6.3.RT.OE supplies construction under an available scheme. MATH.17/.18 can describe the operations and their interpretations mathematically, while CMP.12 constructs an effective interpreter or translation when required. The general notation-design result remains usable without first constructing all of those formal accounts.

Different graphical presentations or local names can express the same construction under the chosen rules. Treating them as equivalent requires the corresponding argument; it cannot be inferred from visual similarity. Conversely, giving two ports the same type cannot identify their roles. Keeping those questions explicit allows the notation to help reasoning about the construction itself.

### NOT.2:11 - SoTA-Echoing

| Source and contribution | Adoption and limit |
| --- | --- |
| Gheri and Popescu, [A Formalized General Theory of Syntax with Bindings](https://www.andreipopescu.uk/papers/bindings.pdf), §2 | Constructors alone leave binding positions undecided. Sections :4.1/.3 add the required binding rules; :5.1 works the sum and capture contrast. The source's alpha-equivalence, freshness and substitution theory supports formal development when needed. |
| Piedeleu and Zanasi, [An Introduction to String Diagrams for Computer Scientists](https://arxiv.org/abs/2305.08768), §2 | Sections :4.2/.4 use typed, ordered interfaces and drawing equivalence under stated equations; :5.2 shows why the same numeric type does not distinguish the two ports’ roles. Symmetric monoidal categories supply one mathematical class of schemes. |
| Wehmeier, [Binding in classical and dynamic predicate logic](https://link.springer.com/article/10.1007/s10849-026-09472-0), 2026, introduction and §2 | Shared surface syntax can have different semantic binding behaviour. Section :4.3 therefore selects a resolution policy that fits the interpretation. That policy can differ from nearest lexical binding. |
| Dutilh Novaes, [Towards a Practice-based Philosophy of Logic](https://journals.openedition.org/philosophiascientiae/pdf/719#page=16), 2012, pp. 85–86, historical foundation | A convention can tell readers in what order to scan marks or which spatial relations to read. Consider both when choosing how to express a grouping or connection (§§4.2, 4.6). To tell which drawings form valid expressions, supply the formation rules, as in the diagram calculus above. |
| Zwaan and van Antwerpen, [Scope Graphs: The Story so Far](https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.EVCS.2023.32), 2023, §§1–2 and 5 | Scopes, references and declarations can be related by paths with visibility and precedence policies. This is a developed alternative when static name resolution crosses nonlexical boundaries. Its expressiveness and execution costs remain relevant. |

**Choosing the rule design.** Retain familiar conventions when they already determine the needed grouping, reference and connection. A constructor list or an implicit layout is cheaper to state, but the sum and ratio cases show the price when it leaves two consequential readings. For that local difficulty, add the missing scope, delimiter or operand role and try the changed expression. This costs more signs or conventions to learn, while preserving a first use through a legend and worked construction.

When static references cross imports or other boundaries that simple nested environments do not handle conveniently, a scope-graph model can make the resolution policy explicit and reusable. It requires constructing those scopes, paths and priorities, and assessing the available implementation. Use that richer account when the reference problem calls for it. Likewise, choose a formal binding theory or diagram calculus when its laws are needed for repeated transformation or reasoning.

Revisit the retained choice when a user cannot recover the references or composition of a needed expression, the interpreted operation changes, or a less costly available scheme preserves the same needed distinction.


### NOT.2:12 - Relations

| Pattern | Contribution to the working method |
| --- | --- |
| NOT.1 | Selects the distinctions and operations the notation must support. |
| A.6.3.RT and A.6.3.RT.OE | Change the representation when this enables the intended operation. Construct the needed expression under the formation and interpretation rules already available. |
| NOT.3 | Develops the interpretation and reader operations that use the constructed expressions. |
| NOT.4 | Develops transformations with the necessary preservation, binding and side conditions. |
| MATH.17 and MATH.18 | Supply operations on operations and interpretations for formal accounts of composition and binding. |
| CMP.12 | Constructs effective evaluation and translation of an admitted expression structure. |
| NOT.5 and NOT.6 | Develop translations or complementary expressions while retaining needed references. |
| NOT.7 and NOT.8 | Develop redesign for difficult reader operations and notation carried through time or embodied action. |
| C.2.8 | Characterizes what the prepared reader can recover under the access and effort available for the reading. |

### NOT.2:End

## NOT.3 - Give Expressions an Operative Interpretation

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### NOT.3:1 - Problem frame

**Use this when** a notation can form expressions, but its users lack a clear way to obtain the consequence those expressions are supposed to support. A legend may explain the signs while leaving the reader to invent how to combine, inspect or manipulate them.

Start with one question an expression should help answer. Give its relevant parts an interpretation, supply the operations needed to read them together, and follow that reading to a result. A useful first result can also be a located gap: a value, interpretation rule or reader capability that must be supplied before the question can be answered.

An **operative interpretation** here connects what an expression stands for with what a prepared reader can do to obtain a needed consequence from it. Reading can involve calculation, inspection of a diagram, rule-based manipulation or enactment. The operations and preparation depend on the intended reader.

The designer needs the intended subject account and the operations on which the reading depends. The first example uses elementary Boolean reasoning, explained in the case; the temporal example uses addition and interval comparison. A machine implementation is a further construction when required.

Use an existing interpretation directly when it already supplies the needed reading. A.6.3.RT.OE addresses building an operative expression under an available scheme. Use the present method to develop or repair the scheme's interpretation and its reading operations. NOT.2 addresses missing grouping, binding and connection rules.

### NOT.3:2 - Problem

How can a notation's interpretation give its intended reader a usable way to obtain a consequence, while keeping the conditions of that consequence recoverable?

Assigning names to marks can leave their combined use unexplained. Assigning a mathematical meaning can specify an answer without providing a way to obtain it. A familiar reader may bridge either gap from experience while a new reader cannot tell which operation is missing.

### NOT.3:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Meaning and obtaining | An expression can denote a result that the available reader cannot compute or recognize. |
| Local rules and whole expression | A reading of each component must account for their composition and context. |
| Useful tacit skill and recoverable preparation | A trained perceptual or manipulative operation can be efficient but unavailable to another reader. |
| Several reading routes and one required consequence | Different routes can expose different structure or cost different effort while agreeing on the intended answer. |
| Represented condition and actual occurrence | A model can imply a result without establishing that the described situation obtained. |

### NOT.3:4 - Solution

**Choose what the reader must obtain → interpret the parts and their composition → construct the reading operations → derive the required answer or establish the procedure for the promised expressions → retain its conditions of use.**

#### NOT.3:4.1 - Choose what the reading must produce

State the question, the expression and the information available outside it. Identify what would count as a useful result. Examples include the value of a formula, a permitted next action, whether two intervals overlap, or a consequence of a diagram's relations.

Distinguish obtaining the expressed answer from establishing its use in the subject matter. Reading an interval from a schedule can answer what is planned; establishing what happened requires relevant observations and grounds for interpreting them. The interpretation should identify which question it answers.

Specify the reader's available operations. It may be reasonable to presuppose arithmetic, following a visible connection or a trained movement. Expose a less familiar operation if the intended reader could otherwise mistake its absence for a defect in the expression. A short prerequisite explanation can suffice; a capability that requires practice belongs in the appropriate learning method.

#### NOT.3:4.2 - Interpret components, composition and context

For the parts used by the question, specify what they denote or instruct and how their combination is interpreted. Include grouping and reference rules from NOT.2. An arrow may supply an input to an operation, express a precedence condition or prescribe a movement; try each plausible reading on a use that separates them. An ordering alone can leave the second operation free to use a different input. For an existing scheme, check its convention and evidence of use. If designing the scheme, choose the role that lets the reader perform the required operation.

Give the interpretation of a compound expression in terms that permit its use. For a compositional mathematical scheme, interpret the parts and then apply the corresponding operation to their interpretations. MATH.5 and MATH.18 develop that construction and its preservation questions. When context contributes to interpretation, include the relevant context among the inputs.

**When can the reader stop early?** Keep the observations already made. Allow every reading of the observed parts and every completion of missing or unread parts consistent with those observations and the rules. Use a bound, a logical implication or the composition rule to find what they settle together. For an exact answer there must be at least one such completion and all must give that answer. For a decision it can suffice that one available action works throughout. If no completion fits, revisit the inputs or the interpretation. If the required answers conflict or the acceptable actions have no common member, compare the completions that make the difference. Inspect what can distinguish them and repeat. If no such evidence is available, give the common consequences and leave the stronger question open.

#### NOT.3:4.3 - Construct the reading operations

Work back from the result to a step the reader knows how to perform. Locate its inputs in the expression or the available context. If an input itself needs deriving, repeat for that input. Then follow the proposed reading forwards, checking how the reader recognises when to apply each rule. For each indispensable step, identify what is inspected or changed and how the next step uses what was obtained. The procedure may reuse an established method rather than explain that method again.

For a formula, this can mean resolving a parameter, evaluating selected subexpressions and combining their values. For a diagram, it can mean identifying a boundary, following the admitted connections and applying the corresponding inference. For a performed notation, it can mean recognizing a cue and executing a learned action. Choose operations that the reader can perform under the stated conditions.

Before omitting the rest, check what reading it would do. An acquisition, notification or required check can still matter after the value is known. If a reading changes what the next one will encounter, follow the permitted execution order and compare the effects too (CMP.12, MMP.22 §4.3).

**What reasoning can I recover?** Start with the conclusion. Find which premises and rules would license each step. Carry the same earlier choices through all the steps that depend on them. An assumption made inside one alternative can justify a step there. Outside that branch, keep the conclusion conditional until you can establish the assumption, justify the conclusion independently or cover every other possible branch with grounds for the same conclusion. To revise a premise, retrace the dependent steps and seek another surviving justification before withdrawing the conclusion (§5.1). See [C.39.SC §4.3](https://fpf.tools/C.39.SC:4.3) for connected steps and [§4.4](https://fpf.tools/C.39.SC:4.4) for results from several branches.

If several arguments fit, give what each would warrant. To attribute a route to a participant, look for a record that distinguishes the routes at the point of choice. Which alternatives were still live then? For an earlier proposal, check whether it had been set aside and whether anything brought it back before the choice. Ask what the participant then had to find and what the notation or someone else had supplied. [A.6.3.RT.OE.LR §4.1](https://fpf.tools/A.6.3.RT.OE.LR:4.1) develops the reconstruction. B.5.RC and B.5.RA help with unfamiliar constructions and arguments. A trained reader may use a rule fluently. To change it, establish what it preserves (NOT.4).

If a mathematical interpretation leaves the required obtaining procedure unavailable, name that remaining problem. CMP.12 constructs effective evaluation when the expression's operations admit it; other CMP methods can help construct the needed algorithm. Denotation alone does not establish computability or affordability. For a human reading, identify the cues the reading rule uses and the skill it presupposes. Derive the result for someone who can use those cues and that skill (§4.3). For reliance on a particular person, check the evidence of their preparation and access.

#### NOT.3:4.4 - Perform the reading and locate where it depends on additional knowledge

For a requested reading, start with the expression and the inputs actually available. Derive what they settle for this question. For a reading procedure, establish how its rules produce the required interpretation throughout the permitted family. At a step that cannot be performed, distinguish a missing input, an undefined interpretation and an unavailable operation. These lead to different repairs.

Check the result against what the subject permits. Several different next actions may all qualify. Trace an inadmissible answer to the inference that produced it. Repair the rule, the reader’s preparation or their access as appropriate. An unsettled subject question returns to the relevant practice.

When more than one reading route is offered, decide what agreement the recipient needs. A relation between the operations can establish agreement across the admitted cases. Where that relation is in doubt, use a case that could distinguish the routes. A route that returns only the final value may lose a dependency another operation needs.

#### NOT.3:4.5 - Change one condition that matters to the interpretation

When the order, context or intended question can vary within the promised use, determine which changes affect the answer and how the rules handle them. A changed expression can expose a missing rule. For a request about one fixed expression, return its reading once the available premises determine it.

For a formal family, a general argument can establish that the reading operations implement the interpretation across that family. MATH.18 supplies interpretation-preservation questions; CMP.12 supplies executable translation and evaluation. For human or embodied use, C.2.8 can characterize what the prepared reader recovers and distinguish an expert walkthrough from observed use. Choose further checking when it can change the interpretation or permitted reliance.

#### NOT.3:4.6 - Keep the operative reading available to its users

Provide the interpretation, the indispensable reading operations and their prerequisites where the intended user can find them. A legend, one worked reading and a reference to a known method may be enough.

Stop when the required consequence can be obtained at the declared scope, or when the missing contribution and the next way to obtain it are clear. Retain a slower explanatory route alongside a fluent route when users need to learn, justify or change the operation. A further notation redesign belongs to NOT.7 if the reading works but imposes avoidable difficulty.

### NOT.3:5 - Archetypal Grounding

#### NOT.3:5.1 - Turn a condition diagram into a reading procedure

A team designs a notation for combinations of conditions. Labels `P`, `Q` and `R` refer to conditions with supplied truth values. An `ALL` enclosure holds exactly when every enclosed condition holds. An `ANY` enclosure holds exactly when at least one enclosed condition holds. The conditions are stable while the expression is read, and reading them has no side effects.

Consider:

```text
ALL {
  P
  ANY { Q R }
}
```

The legend defines the operators, but a new reader still needs a way to apply them to a nested expression. Supply this reading procedure: resolve each condition label from the given inputs; evaluate the innermost enclosure; replace it by its Boolean result; continue outward.

With `P = true`, `Q = false` and `R = true`, the inner enclosure is true because R is true. The outer enclosure combines true with true, so the whole condition holds. This result concerns the supplied conditions. Establishing their truth for a particular project is separate work.

A second route examines only values that can still change the answer. For `ALL`, one false child settles the result as false; for `ANY`, one true child settles it as true. With the same inputs, the reader checks P, then Q and R, and obtains the same result. If P changes to false, the outer `ALL` is false without inspecting Q or R. The stable, side-effect-free condition premise makes this omitted reading legitimate.

Now change the inner operator from `ANY` to `ALL` while keeping the original inputs. The inner result becomes false and therefore the outer result becomes false. We applied the same interpretation rules to the changed expression. Replacing a label without resolving its value would leave a different gap: the input is missing, not the nesting rule.

The two reading routes expose a choice about obtaining the answer. They agree on these Boolean results; one shows every intermediate value, while the other can avoid work. A user who also needs all intermediate values should retain the first route or extend the second to produce them.

With P false and the values of Q and R not supplied, the whole expression is still false. The value of `ANY { Q R }` is still open. One true input would settle it. To conclude it is false from the individual values, we need both to be false. A request for the input values themselves needs both.

Now let P, Q and R all be true. Either inner operator gives a true result. Withdraw the evidence for Q. With inner `ANY`, P and R still justify the conclusion. With inner `ALL`, we need grounds for Q too. Even a record of the first expression and its true result would leave open whether the reader inspected R. A trace of the tests actually made could settle that question.

#### NOT.3:5.2 - Recover what an interval notation means before using it

A signal plan contains the pair `(2, 4)`. The notation designer must say whether the second component is an ending time or a duration. Under the first interpretation, the planned active interval is `[2, 4)`; under the second it is `[2, 6)`. Half-open intervals include their start and exclude their end.

Choose `(start, duration)`. Give the reader two operations: add duration to start to obtain the end, then test whether a queried time is at least the start and less than the end. At time 5 the planned signal is active, because `2 <= 5 < 6`. If duration changes from 4 to 2, the new end is 4, and the signal is inactive at time 5.

The pair's two numeric entries did not establish this interpretation by themselves. The chosen convention and the comparison procedure make the answer obtainable. A timeline can support another reading by locating the queried point against a drawn interval, provided its scale and endpoints carry the same values.

This answers a question about the plan. To determine whether a device actually emitted the signal at time 5, look for a recording of the device output. Check that it covers time 5 on the same clock or with a known conversion, allowing for timing uncertainty. A command log alone may still be consistent with a failed emitter. The notation can retain that observation or a model of the device, but the planned interval alone supplies neither.

### NOT.3:6 - Bias-Annotation

Expert familiarity can conceal a reading step. A fluent reader may move from a symbol to a consequence without noticing the convention or skill used. Recover that step when it changes what another reader needs to know or be able to do.

The opposite bias treats every interpretation as a complete algorithm awaiting transcription into code. A mathematical meaning can leave an obtaining problem unsolved, and a practiced perceptual operation can lack a suitable machine realization. Keep these different contributions visible when allocating work among agents.

### NOT.3:7 - Conformance Checklist

When the interpretation needs checking, ask the following questions at the scope of the proposed use.

- Is the consequence to be obtained distinguishable from the subject claims on which it depends?
- Do the used parts, their composition and relevant context have an interpretation?
- Can the intended reader identify and perform the indispensable reading operations, or locate the missing input or capability?
- For a reading procedure, do its rules and available premises justify the promised result? For an account of what a reader actually recovered, which indispensable inferences did that reader make with the available help?
- If a premise is withdrawn, which conclusions still follow? What distinguishes the argument offered now from the one used on the occasion?
- Does a consequential change lead to the corresponding new result or to a located interpretation question?
- If several routes are offered, is their agreement or difference established for the observations the user needs?

### NOT.3:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| A legend names signs but leaves composition unused | Work back from the consequence to the operations the reader can perform on the parts and their connections. Supply the missing rule for combining them and follow the reading to its result (§§4.2–4.3). |
| Treating a denotation as an available computation | Identify the operation that obtains the denoted answer and its conditions, or return the missing algorithmic problem. |
| Hiding a learned reading skill | Explain the operation or name the preparation needed to perform it. Trace what follows with that skill and access. For a consequential doubt about a particular reader, check available evidence of their work before seeking a new observation. |
| Reusing a shortened reading after its premise changes | Recheck which observations it preserves. Short-circuit reading in the first case presupposes stable conditions without reading effects. |
| Reading a plan as a report of events | Obtain the observations needed for the event claim; the signal schedule alone states what is planned. |

### NOT.3:9 - Consequences

The notation acquires a path from expression to a useful consequence. Users can distinguish a missing input from a missing rule or capability and can allocate those contributions among the contributors able to supply them.

Providing an operative interpretation can require more work than defining symbols. Several reading routes may be worth retaining because users need different intermediate results or have different preparation. A successfully performed small case supports that use; wider claims need the corresponding argument or experience.

### NOT.3:10 - Architectural Rationale

The interpretation connects representation with work. It identifies the meaning relevant to a question and the operations through which a reader can obtain a consequence.

The separation between interpretation and obtaining preserves generality. MATH.18 can establish a mathematical interpretation. CMP.12 can construct an effective evaluator under its algorithmic conditions. NOT.3 asks what reading the notation is to support and supplies the missing connection for its intended user. It can therefore include a manual or embodied route.

Several useful readings may expose the same structure differently. Choosing among them can change the work needed to recover an answer or the intermediate structure made available. This is one reason to design notations around operations, and the intermediate results a user needs.

### NOT.3:11 - SoTA-Echoing

| Source and contribution | Adoption and limit |
| --- | --- |
| Macbeth, [Seeing How It Goes: Paper-and-Pencil Reasoning in Mathematical Practice](https://doi.org/10.1093/philmat/nkr006), 2011, opening discussion and treatment of Peirce's alpha graphs, historical foundation | Adopt the distinction between recording an answer and working through signs to obtain or expose reasoning. Her different readings of a graph motivate retaining useful reading routes. Their mathematical case does not establish equal accessibility to every reader. |
| Dutilh Novaes, [Mathematical Reasoning and External Symbolic Systems](https://logiqueetanalyse.be/archive/issues221-224/221/04dutilh.pdf#page=7), 2013, pp. 51–52 and [p. 58, note 24](https://logiqueetanalyse.be/archive/issues221-224/221/04dutilh.pdf#page=14), historical foundation | Practice with a physical abacus precedes mental use in the account of *anzan*. Place value can ease calculation with symbols. Other systems allow calculation too. Ask what the user can do with the signs and what preparation that takes. A learning advantage or transfer to another kind of agent needs separate evidence. |
| Piedeleu and Zanasi, [An Introduction to String Diagrams for Computer Scientists](https://arxiv.org/abs/2305.08768), mathematical syntax/semantics account | Use compositional interpretation when the notation and target operations admit it: the whole interpretation follows the specified combination of parts. This offers a formal alternative to a merely demonstrated reading. The required obtaining procedure and the reader's access still depend on the intended use. |

**Choice between approaches.** If a known formal interpretation and an available evaluator already answer the question, use them. When the difficulty is obtaining the consequence from a new notation, the present method supplies that route and locates its tacit requirements. A trained reading can be useful before a full formal calculus exists; a broader preservation or automation claim can justify constructing that calculus through the mathematical and computational suppliers.

### NOT.3:12 - Relations

| Pattern | Contribution to the working method |
| --- | --- |
| NOT.1/.2 | Supply the required operations and the formation, reference and connection rules. |
| A.6.3.RT.OE | Constructs an operative expression when the scheme and reading operations are already available. |
| MATH.5 and MATH.18 | Construct and compare mathematical interpretations, including consequences preserved through composition. |
| CMP.12 | Constructs an effective interpreter or meaning-preserving translation when the obtaining problem is algorithmic. |
| B.5.RC and B.5.RA | Recover the construction or argument needed when a reading contains an unfamiliar step. |
| NOT.4 and NOT.5 | Develop use-preserving transformations and translations once the relevant interpretation is available. |
| NOT.7 and NOT.8 | Develop an easier reading or a temporal or embodied notation where the available route remains difficult. |
| C.2.8 | Characterizes recoverable structure under the reader's preparation, access and effort conditions. |
| C.29 and B.5.MPC | Connect an interpreted mathematical consequence with its physical subject and the work needed to use it. |

### NOT.3:End

## NOT.4 - Construct Transformations of Expressions That Preserve Their Use

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### NOT.4:1 - Problem frame

**Use this when** an expression is difficult to read, derive from or change, and you need a rule for turning it into a more useful expression without losing the consequence on which the work relies. Examples include naming a repeated construction, exposing a hidden intermediate step, regrouping a diagram, or replacing a long sequence by an expandable abbreviation.

Start with the reader operation the transformation must support. Construct the manipulation from the expression’s formation and interpretation rules. State where it applies and establish what it preserves. Deliver the rule when this settles the commission. Where the reader needs a particular transformed expression, produce it under those conditions. The inquiry can also establish why the proposed transformation fails.

The reader needs the notation's interpretation and the subject laws used in the manipulation. NOT.2 supplies grouping and reference rules; NOT.3 supplies interpretation and reading operations. Elementary arithmetic and ordered sequences suffice for the worked cases. More specialized laws can be supplied by a collaborator.

Apply an existing transformation directly when its rule and conditions already answer the question. Use this method when that rule must be constructed, extended or repaired. A change of notation calls for NOT.5's translation and recovery work. Constructing an effective interpreter or compiler calls for CMP.12. Choosing a different physical process or working method requires the corresponding subject methods as well as a way to express the change.

### NOT.4:2 - Problem

How can a notation provide useful transformations whose applicability and preserved consequences remain understandable when the expression or its context changes?

A visually simpler expression can hide a necessary distinction. Reusing a name can bind an occurrence that previously referred elsewhere; combining repeated signs can combine two actions that were meant to occur separately. A valid equality may hold only under a local assumption. Without those conditions, a transformation can preserve one displayed answer while changing the work it is supposed to support.

### NOT.4:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Easier use and retained distinctions | A compact or regular expression can discard information needed by another operation. |
| Local manipulation and surrounding context | Replacing a part must respect the names, connections and assumptions supplied by its surroundings. |
| One useful result and a reusable rule | A successful instance supports that instance; a rule for a family needs an argument covering that family. |
| More alternatives and search cost | Keeping several equivalent forms can enable a later move while increasing the work of finding and comparing them. |
| Meaning and execution | Equal mathematical values can come from computations or actions with different effects and costs. |

### NOT.4:4 - Solution

**Choose the use to preserve → construct the manipulation → establish its conditions and consequences → supply the justified rule or the transformed expression the reader needs.**

#### NOT.4:4.1 - Choose the operation and the observations to preserve

Identify the expression, its interpretation and the next operation that should become easier. The aim may be to see a shared construction, carry out an inference, change one definition, or recover a step in a sequence. A shorter expression is useful only insofar as it helps such work.

What does the next user have to recover or do? Distinguish obtaining a value from recovering how it was obtained. If someone must change a shared part later, preserve which occurrences depend on that part even when the current values agree.

If the expression directs work, check what will actually happen. Reusing the result of an operation can suppress another occurrence of that work. Compare the inputs, observations and effects required on each occasion (§5.1). CMP.12 develops the corresponding question for execution. For a purely mathematical reading, equality of values under the stated interpretation may suffice.

#### NOT.4:4.2 - Build a rule from the structure causing the difficulty

Follow the reading or edit to the first point of difficulty. Try supplying the disputed grouping, reference or intermediate inference separately. If the reader still lacks an input or a way to use it, return to NOT.3 before attributing the difficulty to the expression. Propose a manipulation using the available constructors and interpretation laws. For repeated subexpressions, try a named definition and references to it. For a long regular sequence, try an abbreviation with a defined expansion. To expose an inference, try expanding a definition or introducing an intermediate expression justified by a subject law.

Describe the matched form and its replacement, including which parts may vary. Preserve the surrounding expression and the connections through which it uses the replaced part. A diagram rule needs the relevant input and output places, not only similar-looking boxes. NOT.2 supplies those structural distinctions.

Where can you define a repeated expression once? Trace each input to its binding at each use. Choose a scope that reaches those uses and a place where the definition gets the right inputs each time it is evaluated. If a local input varies, you can keep the definition within that input’s scope so the value is computed afresh there. To move the definition outside, pass the input at each use if the notation allows it. To avoid capturing a reference, choose a fresh name or rename a conflicting declaration together with just the occurrences it binds. Check separately which evaluations can share a result (§5.1).

For a growing rule family, construct several candidates and reuse previously established laws. Automatic enumeration or an AI proposal can help generate candidates. For each rule you use, establish why it holds under the interpretation or use a derivation from established rules. The search and validation algorithms belong to the applicable computational methods; this method determines the notation operation they must realize.

#### NOT.4:4.3 - Establish where replacement preserves the needed consequence

Interpret the matched form and the replacement under the same allowed inputs and context. Follow the meaning of their parts and composition far enough to obtain the required agreement. Use a known law where its premises hold; derive the missing law when that is the unresolved mathematical contribution. MATH.17 and MATH.18 supply operations-on-operations and interpretation reasoning.

Where did you establish each condition of the rule? At each occurrence check what the names refer to, whether both operations are defined and which connections must retain their order. If a condition follows from taking a branch, use it only where that branch is known to hold (§§5.1, 5.3–5.4).

**May I replace this part here?** Start with the use of the whole expression. Follow it inwards. Which values, references, effects and conditions does each enclosing operation need from its parts? Work back out. Show that the replacement supplies what the immediate operation needs, so its result still meets the next demand. Repeat to the outside. A difference hidden by this particular enclosure can be harmless here. A reusable rule needs the argument for every enclosure it admits.

For a shared part, follow all its uses together. Replacing two reads by one can change their relation even when either read alone gives an admissible value. For a loop, show that the needed agreement holds at entry, survives each pass and supports the same required exits and effects. Include termination when the work depends on it.

**May I leave a repeated correction until the end?** Compare correcting before every step and once at the end with correcting only at the end. Take a correction `N` that can be made whenever proposed and leaves a corrected record unchanged. Give both runs the same finite sequence of instructions. Each step `f` includes its inputs and has a definite outcome on a given record. We require the same availability of each step and the same final corrected record. For now, nobody uses an intermediate display or depends on a separate effect.

Start from the admitted records. Include the records reachable by the steps and corrections, continuing from the new records too. For every such `x` and every proposed `f`, check that the step is permitted and feasible on `x` exactly when it is on `N(x)`. If the user must distinguish a refusal from a practical obstacle, compare those verdicts separately. Wherever the step is available require

`N(f(x)) = N(f(N(x)))`.

If we may start at any of these records, try any instruction and stop after one step, the comparison itself proves necessity. For sufficiency consider any two records with the same corrected form. Both agree with that form on step availability. After the same available step their results correct to the result of acting on that form and correcting again. Inserting the correction itself leaves the agreement intact. Repeating the argument proves it for any finite sequence. We can even omit some intermediate corrections and keep others (§5.5).

**What if only certain sequences occur?** A failing test outside the promised work need not matter. Start both runs at each admitted start. Advance the records together through each permitted next instruction, correcting at the proposed places in one run. Compare the required verdicts on the way and the corrected records at every possible finish. Carry each reachable pair forward with its remaining instructions. A difference at a compulsory intermediate step may disappear before the first permitted finish.

If a participant chooses the next operation, include the observations and alternatives they need at that point. Can they still recognise the choice, act in time and obtain the required effects? Follow every choice the work leaves open (§5.5, NOT.8 §4.4). To design a different operation on a summary, use NOT.5 §4.4.

For a single bounded use, a direct derivation can suffice. For every expression in a family, establish the corresponding general argument. A separating case can refute the proposed rule; agreement on examples alone establishes a family-wide law only if the examples cover the family. Choose additional checking when uncertainty about the rule can change its permitted use.

#### NOT.4:4.4 - Construct and use the transformed expression

For a commission to construct a transformation rule, establish what may be replaced and why the replacement preserves the required consequence in every admitted context. To deliver a transformed expression, match the rule to the selected expression, instantiate its varying parts, satisfy its side conditions and reconnect the replacement to its surroundings. Carry out the reading or edit as well when it is part of the commission.

For a claim about the work saved, compare the relevant operations before and after. A named definition can remove repeated edits while adding reference-following. An expanded derivation can be longer while making a missing inference accessible. If only the combination supports all the required operations, keep both forms and make the connections usable through the intended changes (NOT.6). If one form suffices, compare the gain from the second with the cost of adopting it, switching between forms and maintaining their correspondence ([NOT.1 §4.5](#not145---compare-the-work-enabled-and-the-work-displaced)).

If the new form loses information needed to continue, restore that information or narrow the claim to the uses it still supports. Retaining a link to a derivation or an expandable definition can be enough.

#### NOT.4:4.5 - Challenge the condition most likely to fail in reuse

If reuse is intended, vary a binding, assumption, input class or observation that might affect the result. Derive what the rule still preserves and where its grounds cease to apply (§§5.1, 5.3). A derivation that covers the promised range can settle the question directly.

**How much must I keep between steps?** Suppose the records and possible instructions form finite sets. The record and instruction determine availability, any required verdict and output, and the successor for each available step. The record must suffice on its own for any finite continuation. Group records by the corrected result due if we stop now. For each instruction split a group if its members give different required verdicts, differ in availability or lead on success to different groups. Split also when a step must return different outputs, even if the successor records belong to the same group. Repeat with the finer groups until none splits. Only finitely many splits are possible. To apply this test to a finite part of a larger record, check that the part, the instruction and any other inputs you retain determine the required responses, the next value of the part and any updates the rest of the record needs (§5.5).

Each separation has a witness. Stop now, try one instruction, or follow that instruction by the test that already distinguished the successor groups. Thus no two surviving groups can share a mark for this task. Conversely, a group determines the report, the required verdicts and outputs and the next group for each available step. Keep one mark per group if the user can assign and update it in time. With other evidence or a narrower choice of continuations fewer marks may do (§5.5, NOT.5 §§4.4–4.5).

If a transformation is to run automatically, give CMP.12 the admitted expression structures, matching and replacement rules, and observations to preserve. An algorithm for repeatedly applying rules also needs a search strategy and a stopping condition. The availability of several valid rewrites does not imply that applying them in arbitrary order terminates or finds the most useful form.

#### NOT.4:4.6 - Retain a useful rule or a useful set of forms

Keep the rule, the conditions that matter to its use and a recoverable reason for the preserved consequence. A short explanation beside a simple rule is enough when no larger account is needed. Reopen the affected rule when its interpretation, allowed context or required observation changes.

For a commission to apply the rule to one expression, an adequate transformed expression can complete the work. When committing to one form repeatedly blocks other useful transformations, retain alternatives and defer the choice. Equality saturation is one computational way to represent many equivalent forms and select from them. It requires a suitable expression theory, valid rules, a selection criterion and resource limits. If parts perform actions, follow the effects through the selected expression. Two attractive parts may require opposite orders for the very same actions. For a finite combination, list all the actions, identifying occurrences shared by several parts. Combine the ordering constraints from all the parts. Choose an occurrence with no remaining predecessor, put it next in the sequence and remove it from consideration. Repeat until you finish or no choice is possible. A cycle rules out that combination. Alternatively, restrict the search to transformations known to preserve the required order. In either case check timing and resources where they matter. If one ordering fails, other permitted orderings may still work.

Compare retained forms by the work they support, using NOT.1's comparison and NOT.7's redesign where needed.

### NOT.4:5 - Archetypal Grounding

#### NOT.4:5.1 - Name a repeated construction without capturing another input

A reader wants to see and change the repeated construction in `(x + 1) * (x + 1)`. The expression denotes ordinary integer arithmetic with a fixed input x. Introduce a local definition: `let v = x + 1 in v * v`. Here `let` gives v the value of its defining expression within the following body.

At x = 3 the original expression gives `4 * 4 = 16`. The new one first obtains v = 4 and then the same result. For any integer x, substituting v's definition recovers the original expression. To change the repeated construction to x + 2, change the one definition. At x = 3 the new value is 25. Expansion shows that both occurrences received the change.

**What if the input changes within the expression?** Sum `(x + 1) * (x + 1)` for x = 1 and x = 2. One local definition suffices, as in `sum(x, 1, 2, let v = x + 1 in v * v)` (NOT.2 §5.1). The two terms use v = 2 and v = 3, giving 13 in all. Outside the sum, x would lose its local binding. If functions are available, you can instead define `f(t) = t + 1` outside and use `f(x) * f(x)` inside. The calls share a definition. Each still receives the x of its own term. Changing + 1 to + 2 in either definition changes the sum to 25.

Now use a larger expression `u + (x + 1) * (x + 1)` with external inputs u = 10 and x = 3. Introducing `let u = x + 1 in u + u * u` is wrong: it turns the external u into a local reference and produces 20 instead of 26. A fresh v gives `let v = x + 1 in u + v * v`, which produces 26. The repair changes the binding choice, not the arithmetic law.

Now replace each occurrence of the whole factor `x + 1` by a fresh sensor read. Two reads may return 4 and 5, whose product is 20. Reusing the first value twice gives 16. Sharing a value preserves the arithmetic result when the input is fixed. To consolidate observations, establish that the intended use permits it.

#### NOT.4:5.2 - Compress a sequence while preserving its order

A notation describes ordered cues A and B. The sequence `A; B; A; B` is to be shortened without changing the order of cues. Define `repeat 2 { E }` to expand into two copies of the entire finite sequence E, preserving its order. Then:

```text
A; B; A; B  ->  repeat 2 { A; B }
```

Expansion returns A, B, A, B. The third cue remains A. A reader changing B in every repeated unit can now change it once in the repeated body. If only the final B must change to C, expand or separate that occurrence: `A; B; A; C`. The earlier abbreviation no longer expresses the intended two identical units.

The tempting form `repeat 2 { A }; repeat 2 { B }` expands to A, A, B, B. It preserves counts but changes the third cue to B. Counts are insufficient for the selected ordered reading. No rule for exchanging cues was supplied.

This notation states cue order. If intervals, accents or bodily actions distinguish the repetitions, retain those distinctions in E or choose a different abbreviation. The order-preservation result alone supplies no claim about those further observations.

#### NOT.4:5.3 - Keep a cancellation inside the condition that permits it

For real x, consider `if x != 0 then x/x else 0`. Only the selected branch is evaluated. Within the first branch, division is defined and the quotient is 1, so the expression can become `if x != 0 then 1 else 0`.

At x = 2 both expressions return 1. At x = 0 both return 0 without evaluating the quotient. More generally, the two branches cover all real inputs and give the same result in each. Replacing the whole expression by 1 would fail at zero. Replacing an unrelated occurrence of x/x outside that guarded branch would also need its own domain condition. The useful transformation follows the local assumption through its scope. This is the scope test in §4.3.

#### NOT.4:5.4 - Reconnect an ordered pair after removing two swaps

A diagram carries an ordered pair of integer values on two wires: port 1 carries a and port 2 carries b. A swap exchanges the two values. Its output is (b, a); a second swap restores (a, b). Replace the two swaps by straight connections preserving port numbers. This argument holds for every integer pair.

The enclosing operation subtracts port 2 from port 1. In compact diagram notation:

```text
(1:a, 2:b) -> swap -> swap -> subtract(1, 2)
(1:a, 2:b) -> straight     -> subtract(1, 2)
```

Both forms return a - b. The replacement makes the source of each subtraction input directly traceable. If the replacement's outgoing wires are accidentally crossed, the enclosing operation instead receives (b, a) and returns b - a. Inputs (5, 2) then give -3 instead of 3; inputs (2, 5) give 3 instead of -3. Retaining two ports without retaining their correspondence loses the required use.

The diagram describes pure value operations, and the enclosing operation consumes only the ordered pair. That interpretation justifies this replacement in its context. Physical wire length or signal delay would be additional observations requiring a different preservation argument.

#### NOT.4:5.5 - Decide when to discard part of a duration

A machine log keeps elapsed minutes. The report calls for the number of whole hours in the total. Correction rounds the accumulated duration down to a whole hour. When every addition is a whole number of hours, each increases the corrected total by exactly that number. By §4.3 the clerk can round before each addition or only at the end. If the clerk must also decide at each handover whether fewer than ten minutes remain to the next full hour, a display of whole hours cannot distinguish 45 minutes from 55. Keep the minutes available at handover even though the report can wait.

Now allow additions of fifteen minutes. Starting from 50 minutes and adding 15 gives one whole hour. Rounding before the addition gives zero. The single step refutes the earlier permission. If the order were to count whole hours in each session separately, the clerk could start at zero and add the whole hours of each session. Two half-hour sessions would contribute zero, while the total-duration report would show one hour.

What must the clerk carry forward if the log may start at any whole minute and the clerk may add any number of fifteen-minute periods, one at a time? Keep the complete hours and the number of complete quarters in the remaining minutes. Each addition advances that count by one, carrying an hour after four. The leftover minutes stay below fifteen and never change that carry. For the same hour count, any two different quarter counts can be distinguished. Add just enough quarters to bring the larger to the next hour. The smaller still falls short. All four quarter counts can occur for any given whole-hour total, so four marks in addition to that total suffice and fewer cannot work without further information. The argument in §4.5 applies to the finite set of remainders when the step must also report each carry. Each carry updates the whole-hour total separately. The same record would be insufficient for a request to sound an alarm at the exact minute the next hour is reached. Starting at 45 or 50 minutes gives the same mark but leaves 15 or 10 minutes to go.

### NOT.4:6 - Bias-Annotation

A familiar algebraic identity can be applied under a different interpretation without notice. Integer or real arithmetic, finite machine arithmetic and effectful actions can admit different replacements. Recover the interpretation that the expression uses before transferring a rule.

The preference for a short final expression can hide the operation a learner or collaborator needs to recover. Retain an expandable or explanatory form when it enables that work. Conversely, keep a fluent compact form when repeated expansion only adds effort to an already understood operation.

### NOT.4:7 - Conformance Checklist

When the proposed transformation needs checking, examine the questions that bear on its intended use.

- Is the reading or edit to improve stated, together with the consequence to preserve?
- Can the matched structure, replacement and their connection to the surrounding expression be recovered?
- Do references, local assumptions and side conditions remain valid at each place where the rule is used?
- Does the preservation argument cover the stated family, or is the conclusion limited to the instances examined?
- For a commissioned expression or edit, does the result support its intended use? For a reusable rule, do its construction and grounds cover the expressions and contexts in which it may be applied?

- If a repeated correction is deferred, what makes the same next steps possible and preserves the final result? Who needed an earlier observation? If information is retained between steps, what determines its next value? Which continuations actually require it?
- If a condition essential to reuse is changed, what restricts the rule or still justifies the result? A boundary case or a derivation under the stated conditions can establish the answer.
- Can the work stop with this result, or does a stated further use justify retaining or searching additional forms?

### NOT.4:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Choosing a fresh-looking spelling without checking its scope | Trace each occurrence to its binding before and after the change. Rename the declaration and only what it binds. Keep outside references free of capture (§4.2, §5.1). |
| Sharing repeated signs that denote distinct actions | Retain the distinct executions or observations unless their consolidation preserves the needed behavior. |
| Keeping counts while changing order | Expand the sequence rule and inspect the ordered result; :5.2 separates these observations. |
| Promoting a branch-local equality to a global rule | Carry the assumption to each permitted use, as in guarded cancellation. |
| Treating one equality check as a rule for every context | Establish the context-sensitive argument, or keep the conclusion at the checked scope. |
| Applying transformations indefinitely because each is valid | Choose the needed form or use a bounded search with a stopping and selection rule. |

### NOT.4:9 - Consequences

The notation gains a usable way to derive, expose or change expressions. A reader can apply the rule, recognize a failed condition and preserve a useful earlier form when the new one supports different work.

Constructing the rule costs interpretation and sometimes a mathematical argument. More forms can improve choice while making reading, search and maintenance harder. Preserving one consequence leaves other observations to their own conditions; widening use can therefore require retaining additional structure.

### NOT.4:10 - Architectural Rationale

Transformation rules are operations on expressions with an interpretation. Their useful content includes both the replacement and the conditions under which it preserves the relevant consequence.

Mathematical construction and computational realization supply different contributions. MATH.17 and MATH.18 establish laws for the transformed operations and interpretations; CMP.12 makes a translation or evaluator effective. The present method constructs a notation-level manipulation for an intended reading or edit. It can be used manually, in an editor or in an automated transformation.

The retained observation determines the strength of the rule. Identifying expressions by the same value can discard a derivation, evaluation order or history that another use needs. Selecting that equivalence and respecting it in surrounding constructions makes the limitation explicit. A richer needed result calls for a richer interpretation or another retained form.

### NOT.4:11 - SoTA-Echoing

| Source and contribution | Adoption and limit |
| --- | --- |
| Piedeleu and Zanasi, [An Introduction to String Diagrams for Computer Scientists](https://arxiv.org/abs/2305.08768), §§2 and 6.1 | Adopt rewriting relative to declared structural laws and matching that respects the expression's boundaries. Their graphical rewriting constructions concern specified categorical structures; an arbitrary diagram does not inherit those equations. |
| Willsey and colleagues, [egg: Fast and Extensible Equality Saturation](https://arxiv.org/abs/2004.03082), POPL 2021, §§2.2, 4 and 5 | Use the distinction between committing to one rewrite and retaining equivalent forms for later selection. Conditional rules and binding analysis show why syntax matching alone can be insufficient. An e-graph relies on supplied valid equations; its compact storage does not establish those equations or guarantee affordable saturation. |
| Hou, Laddad and Hellerstein, [Towards Relational Contextual Equality Saturation](https://arxiv.org/abs/2507.11897), 2025 work in progress, §§1–3 | Retain the distinction between context-local and general equality in :4.3. The proposed contextual reasoning still has implementation and cost questions; it supplies no completed general engine here. In §5.3 cancel only where the guard ensures that the divisor is nonzero. |
| Pal and colleagues, [Equality saturation theory exploration à la carte](https://arxiv.org/abs/2609.14527), 2026 extended preprint, §6.3.1 and §8 | Rule generation can combine guided search and LLM proposals with separate validity checks and derivability from prior rules. The study remains domain-specific; its discussion leaves conditional rule inference partly open. Plausibility alone does not establish the soundness of a generated rule system. |
| Flatt and colleagues, [Efficient Extraction for Effectful E-Graphs](https://arxiv.org/pdf/2609.31887#page=2), 2026 preprint, §1 | Their extraction method distinguishes alternatives by the sequences of effects leading to their parts. In §4.6 check that one order works for the whole selection. The algorithm relies on its representation of effects and makes a greedy cost choice. It gives no general cheapest ordering for an arbitrary diagram. |

**Choice of method.** Prefer a directed, justified manipulation when one known operation needs a better expression. An automated search that retains many forms becomes useful when early commitment repeatedly prevents later improvements and the expression theory admits such search. Equality saturation addresses that alternative. Its cost and supplied validity conditions still matter; the current [egglog scheduling tutorial](https://egraphs-good.github.io/egglog-tutorial/04-scheduling.html) shows why deriving a needed condition before expanding alternatives can avoid wasted work. Reopen the choice when the number of interacting rules or repeated uses makes the small direct route inadequate.

Before rewriting, check which bindings, order, branch assumptions and port connections the surrounding expression uses.

**When to correct (§§4.3, 4.5, 5.5).** Checking the present value alone misses distinctions a later operation can expose. We adapt the one-step completeness equation of Giacobazzi, Ranzato and Scozzari, [Making Abstract Interpretations Complete](https://www.math.unipd.it/~ranzato/papers/jacm00.pdf#page=14), Definition 3.2(i). They use closure operators on complete lattices and can use different ones on input and output. Here a step acts on a record we can correct again, so we use the same correction on both sides. The direct argument for finite continuations needs a repeatable correction that leaves its results fixed. It includes feasibility and separates final agreement from decisions along the way. Splitting groups takes extra work but can tell us exactly what to retain when early correction fails. Reconsider that expense when the permitted operations, intermediate observations or available records change.

### NOT.4:12 - Relations

| Pattern | Contribution to the working method |
| --- | --- |
| NOT.1 | Supplies the operation to improve and the comparison of work enabled and displaced. |
| NOT.2/.3 | Supply expression structure, binding, interpretation and reading operations. |
| MATH.17/.18 | Construct operations on operations and establish the interpretation or composition laws used by a transformation. |
| CMP.12 | Constructs an effective interpreter or translation and relates source and target execution where automation is needed. |
| C.2.8 | Characterizes what a prepared reader can recover from the transformed expression; a formal equality alone does not establish reader accessibility. |
| NOT.5/.6 | Develop translation between schemes and coordination of retained complementary representations. |
| NOT.7/.8 | Develop reader-operation redesign and temporal or embodied notation where those are the affected demands. |

### NOT.4:End

# Part B - Translate, combine and improve notations

## NOT.5 - Translate between Notations while Tracking Lost Distinctions

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### NOT.5:1 - Problem frame

**Use this when** work must continue in another notation and you need to construct or repair the translation. A diagram may need a textual form, an ordered performance may need a compact score, or an expression may need a representation accepted by another reader or tool.

Start with the operation the receiving notation must support. Construct its expression from the source's interpreted parts and connections, then use it to answer the source question. Look at the originals that could yield the same target expression. For a value, can it differ between two of them? If any one solution will do, can the recipient carry out one that works across the whole group? If they must retain a choice, can they still recognise and exercise each promised option (§§4.3–4.4)? Retain the necessary distinction in the target, supply accessible context or specify the questions this translation supports.

The first result is a usable translation with an answer-recovery procedure, or a demonstrated loss and a concrete way to repair it. Recovering a needed answer, reproducing the source expression and carrying a target edit back are different demands; choose the ones the work requires.

The reader needs the two notations' formation and interpretation rules, supplied by NOT.2 and NOT.3 where they are missing. Subject knowledge establishes which consequences matter. The examples need directed connections, ordered sequences and elementary arithmetic.

Use an established translation directly when its conditions meet the need. NOT.4 handles transformations within one notation. NOT.6 handles continuing coordination of several representations and their changes. CMP.12 develops an effective translator and its execution-preservation argument when software must perform the translation. A.6.3.RT governs the underlying representation change and the claims it can preserve.

### NOT.5:2 - Problem

How can a change of notation make the next operation possible while keeping its answer connected to the source and exposing distinctions that can no longer be recovered?

Two source expressions can produce the same target expression. The target may still answer a useful question, but a reverse converter cannot infer which source was used from that target alone. A familiar default can conceal this loss. Conversely, requiring complete reversibility can exclude a cheap summary that is sufficient for the question at hand.

A target edit adds another difficulty. There may be several source changes consistent with it, each preserving different features of the earlier source. Successful conversion in one direction does not choose among them.

### NOT.5:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Receiving operation and source detail | A simpler target can make one operation easier while removing distinctions needed by another. |
| Meaning and expression form | The same consequence can survive different layouts or spellings; some work also needs those forms retained. |
| Recovery and retained information | Keeping extra source information enables a return but adds storage, access and maintenance work. |
| Forward translation and backward change | A forward rule can determine the view without determining which source update the user intended. |
| Composition and accumulated loss | A locally usable conversion can remove information that a later conversion needs. |

### NOT.5:4 - Solution

**Choose the receiving operation → construct the translation → obtain and return an answer → expose collapsed distinctions → repair the needed loss → establish the required return.**

#### NOT.5:4.1 - Choose what must remain possible

Name the source notation, target notation and intended reader operation. Specify the source expressions admitted for this use. Which features convey meaning under the relevant conventions? What else must the reader have to interpret them? Include that context (§§5.1–5.2).

Decide what the recipient must return: a value, a construction, an explanation, a reconstructed expression or a proposed change. These demands can require different information. An answer expressed in target units or names needs a way back to the source question.

If a source choice is unresolved, preserve the alternatives or the unresolved status that matters to the question. A default introduced by the translation is an added decision. Accept it only when making that decision is part of the intended work and its basis is available.

#### NOT.5:4.2 - Construct target expressions from interpreted source structure

Work back from what the reader must recover. For a translation by parts, take each needed source operation and try expressing its result with the target’s available signs and rules. Give the target construction for each required kind of part and a rule for combining the translations. If only the answer is required, a different operation on a summary can suffice (§4.4). Preserve operand order, connections, scope and reference where the interpretation uses them.

If you translate by parts, follow the construction of the source expression. Translate each part together with the relations that identify where it belongs. Use the composition rule to construct the whole. Check references after reassembly (§5.1). NOT.2 supplies the formation and reference rules and NOT.3 supplies the reading operations.

When a source ingredient has no target counterpart, check what the recipient can still do without it (§4.4). If the translation supports the intended operation and any promised return without that detail, you can omit it. Make the scope of the translation clear. Otherwise extend the target, carry an annotation, leave a visible unresolved part, or limit the admitted source expressions. Make any loss that could affect the next operation visible where it occurs. Guessing a counterpart can hide that loss.

For a mathematical interpretation, MATH.18 develops preservation and reflection of the required constructions and assertions. For a bijective change of mathematical representation, MATH.7 transports the operations through the inverse. Use those arguments when their conditions hold.

#### NOT.5:4.3 - Perform the receiving operation and recover its answer

For one expression, perform the target operation and interpret its result. Relate each part of the answer back to the corresponding source item (§5.1). Give the return rule and show how to apply it to the expression. If the target numbers the parts, use the numbering convention or a retained key to identify the source part for each number. Check the correspondence after combining expressions, especially if numbering starts again in each part. A reusable translation must give this return for every admitted expression, including where expressions are combined. If it gives only a bound or a set of possibilities, state what that still lets the recipient conclude.

Compare this result with what follows from the source under its declared interpretation. A mismatch locates a failed translation rule, a missing premise or a target operation that answers a different question. Repair the affected correspondence before relying on that answer.

**Does the translation have to preserve a way of reaching the answer?** If so, start where the next choice is still open. Which participant can make it, using what information? Carry out the corresponding operation in the target notation. It may take several steps. Translate the result back at the next point where someone must choose, justify a step or revise it. Can the same participant still make the intended distinctions without using information that comes later? Follow each choice through its consequences. Keep the premises and choices carried into each branch with its results. Two locally plausible translations can rely on incompatible earlier choices. Try withdrawing a premise. Can the recipient still tell which steps need repair and which other argument, if any, still works (NOT.3 §4.3)?

Check both directions for the work at hand. Could the translation silently settle a choice the reader needed to make? Could it admit a continuation the source rules out? Keep alternative procedures when the commission leaves the procedure open. [A.6.3.RT.OE:4.3.1](https://fpf.tools/A.6.3.RT.OE:4.3.1) shows how to express and reconstruct the reasoning when that too matters. Agreement on the answer, or even the ability to reconstruct a valid argument, can leave its origin unsettled. Use [A.6.3.RT.OE.LR §4.1](https://fpf.tools/A.6.3.RT.OE.LR:4.1) when the translation must let a reader distinguish the route actually taken from another possible route.

**Does the target admit extra possibilities?** Check the rule for admitting a target value. A column capable of storing fractions may still be restricted to whole counts. If every source possibility has a corresponding target and the property carries back, establishing it for the entire larger range settles it for the source. To return a particular feasible choice, find an admissible source counterpart for that choice. Extra possibilities can prevent the universal argument from succeeding even when the claim holds throughout the source (§5.1).

One successful expression establishes that case. A reusable translation needs an argument for its admitted family, such as a rule-by-rule construction over expressions. A separating example can refute a proposed general claim. Additional checking is warranted when its result can change the use or repair of the translation.

#### NOT.5:4.4 - Expose distinctions the target collapses

Keep the target expression fixed. Vary a source feature that matters to the receiving question. If necessary, offset the change elsewhere so that the same translation rule produces that expression. Check that both proposed originals are allowed and repeat the translation to verify the match. When the recipient needs an exact value or verdict, two such originals with different correct answers show that the target alone cannot determine that answer. Section :5.2 makes this failure visible through cue order.

If no admitted original fits the target under the supplied conventions, investigate the mismatch. For a value or verdict, show that the answer is the same within each group of source expressions that the recipient cannot tell apart. MATH.2 supplies the construction through equivalence classes when that form is useful. For a request to construct any admissible solution, return one that works for every source possibility in the group. Two originals may allow different sets of solutions with an option in common. Across three or more possible originals, each pair can have a solution in common while no solution works for the entire group. A request for all solutions would require recovering the full set. Establish the necessary property for each group covered by the translation.

Include assumptions, unfinished choices, references and reading context whenever they can change the answer. Compare what the reader can distinguish under the conventions in use. The same visible string can support several readings, and different layouts can support the same one (§5.1).

**Can I perform the next operation using only the translation?** Fix the instruction and everything the recipient can use by the time a response is due. Group the possible originals accordingly. If the recipient must decide whether the source step is available, that verdict must agree within each group. Include any required distinction between permission and feasibility. A guarantee of valid requests can narrow the group. A recipient asked to check validity cannot assume that guarantee.

For every eligible original, carry out the source step and translate its result. If a single translated answer is due, all the answers in the group must agree. The recipient must give the same answer on the same evidence. Conversely, assign the common answer to that evidence. One can tabulate the assignment in a finite case or calculate with any compatible original when one is obtainable. For a choice among acceptable outcomes, find one that works throughout the group (§5.2).

This gives a rule for the answer. Which available target operation can deliver it? Try the original instruction where it is available. If it is missing or fails the comparison, construct a replacement from the common answers. Check the proposed operation on every group for the answer, effects and timing required. A rule for the answer can exist even when the target provides no permitted means to enact it.

**Will the rule still work after an edit?** Carry forward the choices and obligations left by the edit. Try the next request with only the information that will survive to that choice. A supplement may still describe the old original. Different future demands can share a response. If no response works throughout a group, find what the recipient must be able to tell apart by then (§4.5). For a sequence of choices, check that one procedure works for every permitted sequence, using only what is available at each choice. Include what the editor can observe and update at each step. NOT.4 §§4.3, 4.5 show when the old operation itself still works and how to find the missing distinctions for a finite family. For a chain of translations check each step against the final use. A later format can restore a discarded distinction only with additional information.

#### NOT.5:4.5 - Repair the loss needed by the work

Choose the least burdensome repair that restores the operation. Retain the original expression when an occasional return is enough. Add the missing distinction to the target when that expression must support the operation on its own. When the performer can consult a permitted key or other supplement in time, give them the supplement and a usable recovery rule. A person working independently may use such a key.

A *complement* supplies information that, together with the target, permits the required recovery. Specify what to retain and how to use it. If only some original features must remain fixed after editing, say who can decide what else to change (§§5.2–5.3).

Keep the target and its supplement associated with the same source. After an edit, check whether the supplement still identifies the intended parts and allows a valid reconstruction. Find out who can revise it. If it must stay fixed, try the same mark through every change. If it can be rewritten, give the editor a way to obtain the next mark from what they will then have. If the rule fails, seek an authorised repair from adequate evidence or state what remains unresolved. Two different earlier choices can lead to the same current display. Try a later request that needs the difference (NOT.6 §4.5).

**Can I decide what to leave out before I know which source will still be available?** A later note can complete a translated record. What will identify the note, its subject and its place in the earlier record? Try losing just that identification (§5.4).

**Which mark will suffice?** For each possible history, identify what the writer can observe when marking and what evidence the reader could have later, including a missing note. Include the later request in that evidence if it can vary. Give the same mark whenever the writer has the same observations. First suppose the choice of mark leaves the other evidence unchanged.

* **For an exact answer**, including a complete set of options, take any two histories that require different answers but can leave the same later evidence. The writer must distinguish them and give their observations different marks. If the observations coincide, no mark based on them can work. Separating every such pair suffices. Given the mark and the later evidence, all remaining histories then agree on the answer (§5.4).
* **For any one acceptable action**, try an assignment of marks. For each possible combination of mark and later evidence, collect all the histories that fit both. Which actions work in every one of those histories? If there is one, assign it to that combination. Otherwise every choice fails in some history. Even when every pair shares an action, the whole group can still fail ([C.29.1 §4.4](https://fpf.tools/C.29.1:4.4), §5.5).

**How many different marks?** For a finite, nonempty list of possible writer observations, suppose you can assign marks freely and decide whether an assignment passes. Try one mark for all, then all assignments with two marks, and so on. The first size that passes is the minimum. One common mark needs no distinguishing message. If even a distinct mark for each observation fails, regrouping can only combine histories the reader already has trouble telling apart. This argument relies on the other evidence staying fixed. If marking affects what is kept, sent or discovered, work out the possible histories and evidence under each proposed rule and test the resulting groups. Check that both participants can use the rule in time.

Could you lose access to the source, or lose the link between a surviving note and its subject? Try a different supplement before deciding you need a full copy. If the record has to teach the reader how to discover a relationship, check what your supplement has already worked out for them ([EXD.3:4.1.1](https://fpf.tools/EXD.3:4.1.1)).

A narrower use may already suffice. Retain what the target establishes and identify the extra information needed for a stronger return.

#### NOT.5:4.6 - Establish the return that the work requires

For an unchanged round trip, translate and reconstruct the source at the required level. Must the reader recover the original expression, its interpreted structure or a particular consequence? Show which returns are possible (§§5.1–5.3).

**Which source change will produce the requested view?** Write the translation rule with the source left open. Substitute the requested values on the view side, leaving fields free where the recipient accepts variation. Work backwards through the rule. For a copied value, constrain its source. For a many-to-one operation, keep all the ways its inputs could produce an acceptable result. Intersect those conditions wherever they concern the same input. Include the source’s own validity conditions and anything the edit must preserve (MMP.10).

If other views also constrain the change, combine their conditions before choosing a revision (NOT.6 §4.5). For an ordinary return with no further change requested, keep a source that already meets the whole request. Where a choice remains, use the agreed update policy or return the choice. A contradiction establishes incompatibility. Show the editors which changes conflict and what you held fixed. Follow any applicable rejection rule or take the alternatives to those who can decide what may change. An unsuccessful search alone leaves compatibility open. Translate the selected revision forward and check the requested view. With an unchanged view and no further requirement, this procedure returns the source unchanged. Section 5.3 illustrates the choice of policy.

When several views constrain a shared source, distinguish the user's changed requirement from values merely copied from the earlier view. NOT.6 handles their propagation and possible conflict. An unchanged value in a submitted view is not necessarily an instruction to freeze it.

Include any effects of conversion on the reader or the world in the return claim when they matter. Asking a reader for a missing fact can itself suggest the distinction they were to discover. Follow each message or prompt to whoever could receive it. Check what reached them before their choice. Look for evidence of their earlier work before attributing an answer to independent discovery. Before repeating a conversion, check what another prompt or message would do. To claim reversal, check whether the relevant earlier state was restored, including what the recipients knew. Restoring a value alone settles neither question (§5.3). CMP.12 supplies the computational correspondence for an executable implementation.

Stop once the chosen operation and required return work within their stated conditions. Retain the translation rule, any supplement and the loss that changes later use where the recipient can find them. Reopen the affected construction when the receiving question, source interpretation or admitted edits change.

### NOT.5:5 - Archetypal Grounding

#### NOT.5:5.1 - Translate a dependency drawing without inventing geometric meaning

A drawing has named nodes A, B, C and D. An arrow X→Y means that Y takes X's result as its direct input. Box positions carry no meaning. In one drawing the arrows are A→B and B→C; D is isolated. The receiver must determine C's direct input using ordinary text.

Construct this textual notation:

```text
nodes: A, B, C, D
direct-input pairs (supplier, receiver): (A, B), (B, C)
```

The reading rule selects the pair whose receiver is C and returns its supplier, B. Translating back draws one node per declared name and one arrow per pair. This recovers the named directed structure, including isolated D. It need not recover the original layout. A reader can say, “Here B is the supplier whose result C needs directly. Moving B’s box above C would change the picture only.” If A, B and C represent planned manufacturing operations, the drawing can tell the planner which input to arrange for C. The receiving worker or a handover record can establish whether the input actually arrived.

**Example of two operations on the same pairs.** To trace where a change at B could propagate, start with B as supplier and follow its outputs. To find what must be ready for C, start with C as receiver and follow its inputs. Both readings visit the pair B→C. Showing that pair in the answer leaves the direction of inquiry open. Add the single pair D→C. Tracing possible effects from B still leads only to C. Tracing dependencies back from C now also leads to D.

**Return to the translation.** If the recipient needs the inquiry itself, preserve its starting question and the rule for continuing from each pair.

Return to the original drawing with D isolated. A list of node names alone fails. The second drawing with A→B and A→C would give the same list but a different answer for C. Retaining the pairs repairs that loss. Retaining only pairs would create a different loss: isolated D would disappear from a reconstructed drawing.

Now suppose horizontal position additionally records a planned start time. The earlier translation still answers the direct-input question, but it cannot reconstruct that timing. Add a start-time value for each node if timing is now needed. That extension follows a changed interpretation or question; it is not evidence that the original drawing already specified times.

**Return a bound or return a plan (§4.3)?** Suppose a planning calculation admits every real value from zero to three for the number of direct inputs. The source permits only whole counts in that range. A proof that every admitted value is below four covers all those counts. A proposed plan using one and a half inputs has no counterpart. Conversely, that value refutes the claim that every value in the calculation is an integer, although every source count is one.

#### NOT.5:5.2 - Keep cue counts and recover order when needed

A toy score is a sequence of four equally spaced cue positions. D and T name two distinct sounds; there are no rests. Translate a score into the counts of D and T. Both `D T D D` and `D D T D` become `D:3, T:1`.

The target answers how many sounds are required: four. It cannot answer which sound occurs second. In the first score it is T; in the second it is D. No reverse choice made from the counts alone can recover both originals.

For this family with one T, retain its position as a supplement. Counts plus `T-position:2` reconstruct `D T D D`: place T at position 2 and fill the remaining positions with D. This permits both the count and the second-cue question. If the score may contain several T cues, retain their positions, check that they are distinct and within the score, and check that their number agrees with the count. If rests or unequal intervals become relevant, the chosen description needs further distinctions.

The counts suffice for inventory. Recovering tempo would require a time scale the score never supplied.

**Edit the counts without the score (§4.4).** Suppose the desk knows only the counts. Replacing every D by T changes the counts to zero D and four T for either score. To replace only the second cue by D, the first score requires four D and no T. The second still needs three D and one T. The desk must learn whether T was second. With a single T its position also lets the desk carry the change through to the score. Remove its position from the supplement if no T remains (§4.5).

Now admit “replace the second cue by D” only when that cue is T. The first score permits it and the second does not. A desk asked to check the request cannot do so from the counts. Given `D:3, T:1` and a guarantee of a valid request, the desk can report four D.

Finally rotate the cues by one place. The inventory stays the same for every score. A desk that can edit only counts has no positions to rotate. Leaving the counts alone answers the inventory question. It does nothing to move the cues in the performer’s score.

#### NOT.5:5.3 - Choose what a backward update preserves

A plan describes two successive phases by `[A:3; B:5]`, in whole minutes. A summary notation shows only their total, 8. The recipient changes that total to 10. Several source plans fit: `[A:3; B:7]` and `[A:5; B:5]` both do. The new total does not choose between them.

Suppose the work requires A to remain fixed. Retain A's duration, 3, and reconstruct B as `new total - 3`. The requested total 10 gives `[A:3; B:7]`. Returning the unchanged total 8 recovers `[A:3; B:5]`; summing the updated plan returns 10. If instead B must remain fixed, the other update policy gives `[A:5; B:5]`.

Assume phase durations must be nonnegative. A requested total of 2 is incompatible with retaining A at 3. Report that conflict. If the total can change, a total of at least 3 permits A to stay fixed. To keep 2, check whether shortening A to at most 2 is permitted and would still let its work be done. Substituting B = -1 would preserve the sum while violating the admitted source plan.

If submitting the edit also sends the team a message, changing the total back to eight cannot by itself recall that message. Check what the team has received and whether it already acted (§4.6).

#### NOT.5:5.4 - Recover the source of each entry from a surviving note

Take the [archive exercise](https://fpf.tools/NSTD.3:5.5) and change the task from [establishing the connection](https://fpf.tools/NSTD.3:4) to retaining it. Ada read a date and a surname directly from a letter. For each entry Ben either read it directly or copied Ada's entry. I can see both source notes now. All four histories are possible. Later I must recover which source Ben used for **each** entry. I will have my mark and exactly one of the two notes. The note will say only which entry it concerns and which source Ben used for it. Either note can survive in every history. I cannot choose which.

What would defeat a mark that just records the source of the date? I could get the date note again. Vary the surname's source alone. These two histories need different marks. Vary the date's source alone and the same argument works with the surname note. Can I reuse a mark when **both** sources change? Yes. Whichever note I receive will distinguish the histories. Mark whether Ben used the same source for both entries. The labelled note gives me one source. My mark says whether to keep it or switch for the other entry. Two marks suffice and one cannot.

**Now drop the entry label.** The surviving note says only “direct” or “copied”. A mixed history could give either word. It therefore needs a mark of its own, distinct from that of every other history. There are two mixed histories. The two uniform histories can share a third mark because the word then identifies both sources. If every history also allows both notes to disappear, I need four marks. The same silence could accompany any of the four histories.

Suppose I see only the date note now. Two histories could differ just in the surname's source and leave me the date note again. I could neither mark them differently now nor distinguish them later. The two-mark construction depended on my access to both notes when writing.

If the reader is to discover whether Ben used different sources, a mark that says “same” or “different” would give the discovery away. Leave both labelled notes available for comparison. With just one and no other evidence, the other entry could have either source. Thus the surviving note alone cannot settle the question. To assess who actually discovered the relation, look for the first attempt before the mark was shown and what help was available then (NOT.7 §4.5).

#### NOT.5:5.5 - How many marks suffice for one acceptable action?

Take the editions in NOT.1 §4.2. I can see which edition is in force. Later you have only my mark. The first two editions allow {A,B} and {B,C}. You can choose B without a message. Admit the third edition, {A,C}. No action now works throughout. Two marks suffice. Keep B for the first two editions and mark the third separately for A. To recover **all** the options you need three marks because the three sets differ.

Suppose you will choose one action and may later have to answer “Is A allowed?” The mark for the first two editions would hide the answer. Could I still use just two marks? Group the first and third editions for A and keep the second for B. Now the first mark also gives “yes” and the second “no”. If I kept only the old mark, I could not always tell which new mark to write.

### NOT.5:6 - Bias-Annotation

A familiar target can look more definite than its source. Preserve the source's unresolved choices and restrictions where they affect the receiving use. A translator's chosen default is additional content.

Conversely, fear of information loss can make every conversion retain a complete original. Start with the question the translation must answer. The cue inventory needs counts; an editable score needs more. Retain the extra information when it opens a needed operation.

### NOT.5:7 - Conformance Checklist

When the translation needs checking, use the questions relevant to its declared use.

- Can the target be constructed from the source parts, connections and required context? If the recipient is to construct it, can they do so with the agreed support?
- Can a target result be returned as an answer to the source question at the stated strength?
- For an exact value or verdict, could two source cases give the same target and require different answers? For a request to supply any one acceptable solution, does the offered solution work in every source case that the recipient cannot distinguish here?
- What can the writer distinguish when choosing a supplement? Given the mark and later evidence, what rule lets the reader recover the required answer or choose one action that works throughout the remaining group? Can they associate the supplement with the right source?
- Can the recipient carry out the operation with the available means, update the supplement and still make the choices required next?
- When reasoning matters, can the recipient recover the required dependencies and distinguish a possible argument from evidence of the route taken?
- Is the round-trip claim about expressions, interpreted structures or selected consequences?
- For an edited target, is the backward policy explicit, including incompatible edits?
- Does a changed question or translation stage require a distinction already discarded?

### NOT.5:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Matching labels while losing their connections or scopes | Translate interpreted structure; the node/pair construction in :5.1 retains the required relation. |
| Recovering an arbitrary source and calling it the original | Exhibit the collapsed alternatives and retain the information needed to distinguish them. |
| Treating a useful summary as a complete substitute | Keep its successful use and add the missing information for the new question. |
| Returning a target answer outside the source's admitted cases | Restore the source restriction and the return argument. |
| Accepting a target edit by silently changing a protected source feature | Declare the backward policy and expose incompatible edits, as in :5.3. |
| Assuming a later format restores an earlier loss | Trace the needed distinction through the translation sequence or return to a retained source. |

### NOT.5:9 - Consequences

The recipient gains a usable expression and can tell which answers, reconstructions and changes it supports. A loss becomes a reason to choose a supplement, a richer notation or a narrower use instead of an unexplained conversion failure.

Retained information has an access and maintenance cost. A more restrictive reverse policy can protect a source feature while excluding useful edits. These trade-offs remain choices about the work; a round-trip law alone does not settle them.

### NOT.5:10 - Architectural Rationale

Translation changes the means through which an operation is performed. Its success therefore depends on both interpretation and the receiving operation. Two expressions may be interchangeable for counting and different for performing an ordered sequence.

One reading must serve every original the recipient cannot distinguish. An exact answer can fail on a pair. For a choice of action the failure can require a larger group. A supplement helps when the recipient can use it to obtain the required result.

Backward change is a further construction. Keeping one source feature fixed and changing another can realize the same target edit as a different policy. This is why two-way translation needs its own use conditions, and why continuing coordination of shared views belongs with NOT.6.

### NOT.5:11 - SoTA-Echoing

| Source and contribution | Adoption and limit |
| --- | --- |
| Foster, Matsuda and Voigtländer, [Three Complementary Approaches to Bidirectional Programming](https://janis-voigtlaender.eu/papers/ThreeComplementaryApproachesToBidirectionalProgramming.pdf), 2012, §§2–3 | Retain the historical construction of recovery from a view and a complement, and its treatment of partial backward updates. This grounds :4.5–4.6 without requiring complete invertibility of the forward view. Its pure-function setting does not cover every interactive conversion. |
| Xie, Schrijvers and Hu, [Effectful Lenses: There and Back with Different Monads](https://lirias.kuleuven.be/4268513), ICFP 2025, §§2.1–2.2 and 2.5 | Their effect-sensitive round-trip relations extend the pure setting. Use the consequence in :4.6: state which effects the return claim covers. Recovering the same values need not reverse external actions. Implementing the authors’ formal framework is a separate computational construction. |
| Matsuda, Nguyen and Wang, [Lenses for Partially-Specified States](https://link.springer.com/chapter/10.1007/978-3-032-22723-2_2), ESOP 2026, §1 | Their shared-source problem shows why a copied value and an intended update constraint differ. Preserve that distinction in :4.6 and return multi-view coordination to NOT.6. The paper's stronger compositional results need its formal partial-state construction; this pattern does not infer them for arbitrary notations. |
| Meng and Ramamoorthy, [Quantum advantage in zero-error function computation with side information](https://arxiv.org/pdf/2402.01549#page=3), 2025 revision, Definition 1 and [Definition 3](https://arxiv.org/pdf/2402.01549#page=5) | Adapt their classical separation of observations and assignment of labels to a single message of fixed length for an exact answer (§4.5). First check whether the writer's observation and the reader's later evidence together determine that answer. For a choice among acceptable actions use the test for a common action across the group in §4.5. Pairs can miss a conflict (§5.5). This count of marks leaves rates over repeated messages open. |

**Choosing the translation method.** A bijection with transported operations is a strong choice when both notations express the same required information and a suitable inverse exists. It unnecessarily restricts a useful summary that deliberately omits detail. For that case, construct the receiving answer and retain only the information needed by the required return. A lens-style backward policy becomes useful when edits must propagate; it adds conditions and design choices that a one-way question need not carry. The pure view-and-complement account remains adequate for pure single-view conversions. The stronger approaches can help when the return must account for an external effect or an update must reconcile constraints from several views.

**Which loss can a later edit expose?** We use the same distinction in both directions. To operate on a summary, find a result that works for all the originals the user still cannot distinguish. If the task calls for every alternative, recover the entire set (§4.4). To change the original, retain every revision meeting the intended requirements until the preservation policy selects among them (§4.6). A correct answer today can leave either return unavailable tomorrow. Reopen the choice when the receiving operation, access to a supplement, edit conditions or external effects change.

### NOT.5:12 - Relations

| Pattern | Contribution to the working method |
| --- | --- |
| A.6.3.RT | Governs representation changes, preservation of the claimed content and disclosure of loss or narrowed use. |
| NOT.1–.3 | Supply the needed operations, expression construction and operative interpretations used by the translation. |
| NOT.4 | Supplies justified transformations within a notation that can be combined with translation. |
| MATH.2/.7/.18 | Supply quotient-based independence, reversible transport, and preservation/reflection through mathematical interpretations when those constructions apply. |
| C.29.1 | Supplies correspondence and result return when using a mathematical representation for the original problem. |
| CMP.12 | Constructs an effective interpreter or translator and the required relation between executions. |
| NOT.6 | Maintains complementary representations and propagates changes through their shared references. |
| NOT.7/.8 | Develop reading-effort redesign and temporal or embodied representations when the target has those demands. |

### NOT.5:End

## NOT.6 - Coordinate Complementary Representations through Shared References

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### NOT.6:1 - Problem frame

**Use this when** readers need a reliable way to combine results from several representations or carry changes between them. Use it also when deciding whether keeping several forms in use is worth the work. A formula can support derivation, a table direct lookup and a diagram recognition of a relationship. Their usefulness together depends on knowing what corresponds and which claims each supplies.

Start with the result or change the reader needs. Try each form alone. What can the reader find or check more easily by using them together? Trace the relevant signs to the objects, quantities or relations they refer to. Construct the correspondence and use it for the joined reading. When changes must carry across, follow a requested change through it (§4.5).

The result can be grounds for keeping one form, a way to obtain a joint answer or locate a disagreement, or a rule for updating the affected contributions together. An incompatibility can identify a subject decision still to be made.

The reader needs the interpretations of the participating representations and the subject relations used to connect them. NOT.2 and NOT.3 supply missing formation and reading rules; NOT.5 supplies a needed translation. A name or explicit correspondence beside the two representations can suffice for a small use.

If one form suffices, [weigh what the other saves or helps readers avoid](https://fpf.tools/NOT.1:4.5) against the effort of learning it, switching between forms and keeping them in agreement. Keep just the first form if the gain is too small. Use NOT.5 for a one-time translation whose target alone supports the remaining work. This method is for continuing joint use, including representations that cannot be fully translated into each other. When different uses of a working method need complementary descriptions, C.37.MP relates the claims those uses require; this construction supplies their notational connections.

### NOT.6:2 - Problem

How can several representations jointly support reading, reasoning and change without requiring every reader to reconstruct their correspondence or silently reconcile their disagreements?

Side-by-side placement leaves that work unresolved. Equal names can denote different things; one thing can have different names. A table cell may be calculated from a model or measured independently. A displayed value may be old context or a constraint that a proposed edit must preserve. These differences determine which results can be combined and what should change next.

Forcing all representations into one form can remove the different operations that made them useful. The task is to construct the necessary connections while retaining those useful differences.

### NOT.6:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Local usefulness and joint reading | A representation can work well alone while making its connection to another hard to recover. |
| Shared references and different subjects | An object, its model and its encoded value can be related without being the same thing. |
| Redundancy and maintenance | Repeated content can aid comparison but must follow relevant changes. |
| Automatic propagation and intended edits | Updating every displayed value can erase a constraint or alter independently obtained information. |
| More operations and coordination effort | An additional representation earns its place through useful work, while it adds learning and navigation demands. |

### NOT.6:4 - Solution

Decide what each form contributes → recover referents → construct correspondences → perform the joined reading or propagate the intended change, as the work requires → keep the forms that earn their place.

#### NOT.6:4.1 - Select representations for the operations they support

Name the working question and the operations required to answer it. For each candidate representation, show what the reader can obtain directly and what they would have to derive. Which of those contributions does the joint task need (§5.1)?

A representation can add a needed distinction, rule out a plausible misreading or make an operation possible. It can also make the same operation easier or more reliable. Try the work with each form alone and with the proposed combination. Which searches, calculations or checks change? Include the work of finding the corresponding entry and keeping it current. A change of medium alone establishes no gain.

The representations can overlap partially. They need not carry every fact or support identical operations. Identify the overlap needed for this use and the information that remains available only in one of them. Use NOT.5's loss and recovery construction when movement between them needs a translation.

#### NOT.6:4.2 - Recover what each sign refers to

For the joined operation, follow the relevant labels, positions and references back to how they were assigned. Trace a displayed value through its formula to a parameter choice, through a measurement record to the item observed, or through an instruction to the work it prescribes. Establish whether two occurrences concern the same thing, different parts or versions of it, or things connected by a model or measurement relation.

Give the correspondence a form the reader can follow: shared labels with a declared meaning, a small pairing table, a drawn connection or an explicit mapping rule. Use stable identifiers when names or positions can change independently. For a temporary two-item comparison, a direct explanation may be enough.

Include the context that makes a reference determinate. Where a position or value is relative, recover the origin, unit and range in which to read it. To join a table to a plot, match each column to its axis and use the scale and unit on that axis to place or read the point. To match a repeated cue, identify the cycle as well as the position within it. Distinguish actual, planned and modeled values where they make different claims (§§5.2–5.3).

One source item can correspond to several target items, or several items to a summary. Show that multiplicity where it affects the operation. NOT.5 identifies what such a projection loses.

#### NOT.6:4.3 - Construct the relations that let results be combined

Give a rule for moving from the contribution in one form to its counterpart in another. Identify the inputs, the relation that supplies the result and the parts of the other form to which it applies. When there is no unique counterpart, keep the possibilities relevant to the next operation (§§5.1–5.3). To use a procedure with a flow diagram, match each instruction to the operation or sequence it describes. Follow inputs and results across the connections, including the conditions on each alternative path. Two uses of the same instruction may consume results from different steps.

Distinguish a derived representation from an independent contribution. Agreement with its source can test a derivation or rendering. To count it as independent support for the source claim, establish what separate evidence it brings (§5.1). For the correspondence between a prediction and an observation, use C.29.

Decide how a change will be handled. When a value is derived, give its source and transformation. When either side can be edited, give the backward policy or the condition under which a further choice is needed and who can make it. Preserve information that the other representation cannot reconstruct.

For a chain of correspondences, follow the connection through the intermediate representations. If two routes should reach the same result, determine what agreement the work requires. Use the precision available to the next operation. If only a rounded display is available, carry through the values still possible under the rounding rule and the other evidence. Check whether the results agree as closely as that use needs. Where identity matters, follow both routes back to the item and revision (§5.2). MATH.18 supplies the mathematical argument for formal structures.

#### NOT.6:4.4 - Perform the joined operation

Start with the result the recipient needs. At each change of representation, establish which references identify the same item, which name different items and which relation connects them. Use revisions valid together for this question. If the claim concerns what happened, identify the evidence of work or observation needed in addition to any specification (§5.3).

If the connection exists only in the author's memory, add the missing reference or operation. If the correspondence is clear but the subject inference is missing, obtain that contribution from the subject method or a collaborator.

For a reusable correspondence, vary the context in which each identifier occurs. Can the same label pick out two different items? Find a difference both records supply, such as the unit or production batch. Check that it has the same meaning on both sides or translate between the two conventions. Add it to the label, then check that across the promised range the combined reference picks out the intended item on each side. If no such difference is available, obtain an explicit correspondence or keep the alternatives open. For a required relation between different items, recover that relation separately. Matching names cannot supply it. If every item must be covered, check completeness as well (§5.3).

When matching events, try exchanging the partners in a proposed match. Would the records still fit? Would you change a different item or credit a different action? Look for an identifier, a timing constraint or another participant's record that settles the pairing. Check who can get it before relying on the match. A swap can reveal ambiguity. To rely on an answer, account for every matching still possible and retain what holds across them (§5.4).

For an immediate use, one established match can settle the question when it supplies the only link the recipient still needs. When three or more representations contribute to one result, trace their references to the same item, revision and conditions wherever the inference requires it. Separate successful matches for each pair can concern different items. A shared key with the required scope, or another justified correspondence, can establish all the matches at once. Whether readers can use the arrangement with their usual preparation is a further question for C.2.8.

#### NOT.6:4.5 - Propagate the intended change and expose conflicts

**What did the editor mean to change?** Start from the forms the editor saw, the change they made and any result they requested. An unchanged entry may fix a decision, display a result to recompute or leave a choice open. Which did the editor intend? To find out what turns on the difference, try a revision that would change that entry. Trace the entry to its source. Check what the revised inputs imply and what the editor actually specified. If the scope is still undecided, show how changing just this occurrence and changing its source would affect the other views. The editor may first decide what to keep on seeing the difference. Keep an independent observation as evidence (§§5.1–2).

The editor may simply have copied the old entry. Try another action that would leave the same display. Where would its consequences differ? Look for evidence at that point in the instruction, the action record or the editor's account (§5.4). A policy may prescribe what to do with an ambiguous edit. To say what the editor intended still takes evidence.

Express each established request as conditions on the underlying subject. Keep the revisions that satisfy it, including less preferred ones. If the intent is unclear, establish what the applicable policy already authorizes or requires. A rule can settle the next action while the original intent remains open. For a choice left to the editor, ask for the missing distinction or take a step that every remaining reading admits and that preserves the choices still owed. If the same edit could apply to different originals, who will apply it and what can they tell when they act? Check that they can apply one instruction that works for all the originals they cannot distinguish ([C.37.MM §4.4](https://fpf.tools/C.37.MM:4.4)).

**Can the edits be made together?** For each view work back to the conditions its request puts on the source (NOT.5 §4.6). Combine those conditions on one source before applying a preference for any single view. Match shared fields by item and revision. A revision must meet them all. A conflict between two preferred updates may disappear if one view admits another update. If the joint conditions are inconsistent and you can decide consistency for each subset, isolate conflicting requirements by testing one requirement at a time and dropping it whenever inconsistency still follows without it. This leaves an irreducible conflict in a finite list of fixed requirements. Other conflicts can involve requirements you set aside. Once removing a requirement would restore consistency, removing it after further deletions would still do so. Before proposing a change, restore the full list. Identify which requests can be revised. Try relaxing one of the conflicting restrictions and check the resulting edit against all the others (§5.1). If another conflict remains, a single change may not suffice. Agree on any amendment with those entitled to make it.

**Apply the choice.** If several joint revisions survive, use the agreed policy or refer the choice to whoever may make it (§4.3). Trace affected references and derivations, revise the correspondence where it has changed and recompute dependent entries. Then read the revised forms together against all the requests. Mark a view that still awaits revision before anyone relies on it. Keep independent contributions unless the subject work warrants their revision.

If a model and an observation disagree, check the object, occasion, conditions and units. Keep the reading and how it was obtained. A new calibration can change the value inferred from it. Return to the subject method to decide what to revise (§5.2).

**Will the next edit still be possible?** Try the next permitted requests from the revised forms. An update that works today can remove a distinction, an editing right or a future choice. For a finite list of choices that can each be reset in any order, one at a time under fixed rules, use [C.37.MM.IE §4.1](https://fpf.tools/C.37.MM.IE:4.1) to determine which combinations must be reachable, what an updater must know and whether different edit sequences ending at the same settings must restore the same source. If a mark can be rewritten after each edit, [§4.4 of that method](https://fpf.tools/C.37.MM.IE:4.4) shows how to count the values it needs when the editor also knows the current model. For a single reconciliation without that promise, check the present requests against the agreed preservation policy.

**When can a reviewer check a step the learner must still devise?** Start with what the learner is to supply (EXD.5 §§4.1–4.2). Work out how they could find it from the ordinary entries. Give the reviewer the references needed to check the step, tied to the learner’s actual entries and revision. Can the check wait? If so, keep the attempt before adding the comparison. If it must be ready earlier, try computing it separately. Hold the task and the learner’s entries fixed and vary the reviewer’s advice. Could the learner tell which step to inspect from a changed mark, a rejected edit or the timing of a reply before making that choice? Even highlighting a relation the learner could have derived from the entries alone can do that step for them. Where the learner must make that choice, postpone the cue until afterwards. If help is due sooner, say which step they must still supply.

Now allow the learner to revise the work. Keep the earlier attempt for any claim about that attempt. Trace the edit to the inputs of the separate check. If the reviewer can still obtain those inputs, recalculate only the affected results. Otherwise look for two revisions that would appear the same to the reviewer but need different findings (NOT.5 §4.4). For a definite finding, [work out what to record before the edit](https://fpf.tools/Library.Reference:1.4.25). Compare the time to retain and relate the revisions with that of reconstructing the check after the attempt. Work back from the learner’s next use. When could the feedback still help? Allow time for each remaining operation. If a step must finish strictly before a limit, keep that restriction when working back to its possible starts (NOT.8 §4.4). A late check may allow a single form to serve both purposes. If waiting would be too late, prepare what is independent of the learner's choice and allow time to check what they actually supplied. Putting back the original display cannot undo advice already seen.

**How much must I keep for the reviewer alone?** A reviewer needs one definite finding. Which pairs of cases must show the learner the same mark until the attempt? In NOT.5 §5.4, you might require the same mark for identical transcripts until the learner opens the source notes. Suppose one writer marks the work once and can assign labels freely on a finite, nonempty list of cases. The reviewer sees the same mark and can also receive a second one privately. Assume recording and delivery leave the work and other evidence unchanged.

Link cases where the writer has the same information. Also link those where the learner must see the same mark. A visible mark must agree along each chain ([A.6.3 §4.1](https://fpf.tools/A.6.3:4.1)). Give each connected group its own mark. The writer can tell which group applies. If all cases in that group with the same other evidence for the reviewer require the same finding, the reviewer can recover it.

Where findings still differ, use NOT.5 §4.5 inside each group. Find how many different labels the writer needs there for a second mark seen only by the reviewer. If even the writer’s full information combined with the reviewer’s evidence leaves the finding open, seek another source. Otherwise the largest of those numbers suffices across all the groups. The reviewer can reuse the labels because the visible mark identifies the group. Fewer would fail in the group that needs the most, since no permitted visible mark could split it. One label means no separate message. Check the cost of making, matching and reading both marks in time.

This settles only the specified differences. In NOT.5 §5.4, once the learner has both labelled notes, a mark saying whether the sources agree conveys no new fact. It still does the comparison for the learner. Try reading the actual mark in place of the step you want to leave open.

#### NOT.6:4.6 - Retain the combination at the needed effort

Keep the participating interpretations, references and change rules available where the joint work happens. For a small construction, shared labels, one mapping rule and a worked change can suffice. Repeated edits or many interdependent elements can justify automated propagation, but the software needs the same declared correspondence and conflict behavior.

Stop when the requested comparison, joined reading or update is settled, or the unresolved decision is located. Before dropping a form, check that every required use will still be possible, including after the planned changes. If so, drop it when its benefits no longer justify the extra work. NOT.7 helps redesign a connection that is correct but difficult to use.

Reopen the affected correspondence when the subject identity, version, unit, interpretation, reader operation or permitted edit changes. Unaffected representations may remain useful for their own questions even when a particular combined answer is temporarily unavailable.

### NOT.6:5 - Archetypal Grounding

#### NOT.6:5.1 - Combine a formula, sample table and plot without freezing old values

A mathematical account defines `f(x) = 2x + b` for real x. A table stores its values at x = 0, 1 and 2, and a plot shows those same sample points with x horizontally and f(x) vertically. With b = 1, the table values are 1, 3 and 5.

The formula supports a value outside the table: f(3) = 7. The table supplies direct sample lookup; the plot exposes the relative positions of the samples. Connect each row's x to the formula input and each plotted point to that row's pair. The plot is generated from the table. Its agreement is not additional evidence that the formula describes some physical phenomenon.

Now the user requests f(1) = 4 while keeping the coefficient 2 fixed. The relation `2*1 + b = 4` gives b = 2. Recompute the table as 2, 4, 6 and move the plotted points accordingly; the formula now gives f(3) = 8. The old values at 0 and 2 were earlier derived values, not constraints freezing those points.

If the user also requires f(0) = 1 and f(2) = 5 to remain, the three requests conflict. Try dropping the last. The first sample fixes b = 1 and the middle one requires b = 2. Keep those two as a conflict that neither creates alone. Would relaxing the first sample settle the matter? Return to all three requests. The last sample still forces b = 1. With the slope fixed the user must relax both end values to obtain the new middle value (§4.5).

**Can two views agree even if their first proposals do not?** Start again and now permit the slope to change. The table requires only f(1) = 4. Its editor prefers to keep the slope and proposes 2x + 2. The plot requires only f(2) = 5. Its editor prefers to keep 2x + 1. For a common line ax + b the requirements give a + b = 4 and 2a + b = 5. Hence a = 1 and b = 3. Both displays can use x + 3 if those preferences can yield (§4.5, NOT.5 §4.6).

Suppose the plot's point at (2, 5) instead records an observation. Its presence alone puts no condition on the line. Requiring the new line to pass through it is an additional request. Preserve the point under either decision and label the predicted value separately.

Finally, the three samples alone do not establish the formula for other inputs. Their generating formula is supplied here. If the table instead contains measurements, recover that different status before treating interpolation as a derivation.

#### NOT.6:5.2 - Link a component label, an adopted dimension and a mesh

A drawing identifies a beam as B9. A dimension note gives its adopted modeling length as 2.00 m. A one-dimensional model uses the variable L for that length, and a computational representation divides it into twenty equal segments. A correspondence states that B9's adopted length supplies L and that segment length is `L/20`.

The reader can now identify which beam a segment calculation concerns and obtain 0.10 m per segment. B9, the variable L and a segment-array entry are different things connected by the stated construction.

An accepted model revision changes B9's adopted length to 2.02 m while keeping twenty equal segments. Update L to 2.02 and recompute the segment length as 0.101 m. The component reference remains B9. A display rounded to hundredths can keep 0.10 if the needed precision remains accessible. Using 0.10 as the segment length in the calculation would still give only 2.00 m.

Suppose instead that 2.02 m is a new measurement of B9. Record the reading and how it was obtained. The model still uses 2.00 m. To give the nominal length, consult the specification. Each model segment is still 0.100 m. Dividing the measurement by twenty gives 0.101 m, the length a segment would have if the model adopted that measurement. Both results display as 0.10 m to two decimal places. Compare the unrounded lengths. The modeler decides whether to revise L. Keep the original observation in either case.

#### NOT.6:5.3 - Follow a connection across a drawing and a schedule

A connector drawing numbers terminals separately on each unit. Terminal 4 occurs on two units. A cable schedule names both ends of a conductor. A reference to terminal 4 alone still leaves the unit open. The installation plan for the compatible revisions assigns end A of conductor 6 in cable C to terminal 4 on unit U. The drawing and schedule together now identify the requested connection. For a claim about the installation, trace that end on the unit or use an inspection record identifying both the conductor end and the terminal for that installation (§§4.2–4.4). For repeated use include the unit with each terminal number and the cable with each conductor number. If these numbers restart by batch, include the batch on both sides or supply the cross-reference. To check the entire schedule, account for every required end and any conflicting assignment. Finding the one requested end settles only that connection.

#### NOT.6:5.4 - Decide what disappeared from a work list

A job has disappeared from the display of unfinished work. Completion calls for recording the delivered result. Cancellation releases the commitment. Someone could also have deleted the entry in error while the commitment still stands. The display alone settles none of these. Check what caused the entry to disappear. Use reliable records or the account of whoever handled the job. If a service removed it, what instruction did the service follow? Until then the clerk can flag the discrepancy without closing the commitment (§4.5). A log of the deletion establishes which operation removed the row. A signed cancellation instruction tied to that job could establish why it was to be removed. If cancellation was only requested, check whether it took effect before releasing the commitment.

Now two jobs have disappeared. We have one report for each, a completion and a cancellation. Neither carries a job number. Either pairing fits the list. Swapping the reports leaves the count unchanged but changes which customer is due a result. A separate dispatch record tying a delivered result to one job can distinguish the pairings if only the completed job could have generated it. Until then the clerk can report the count of displayed jobs and leave both assignments open.


### NOT.6:6 - Bias-Annotation

Visual agreement can be mistaken for independent support. Two displays generated from the same source can reproduce the same error. Use the correspondence to distinguish repeated presentation from independent evidence.

The opposite tendency treats every difference as inconsistency. A nominal dimension and a measured dimension, or a prediction and an observation, can legitimately differ. Recover their claim and subject before choosing an update.

### NOT.6:7 - Conformance Checklist

When the combination needs checking, use the questions that bear on the required finding or decision.

- Does each retained representation support a named operation or needed distinction?
- Can the reader recover the referents and the relation between their occurrences?
- Are derived values distinguished from independent contributions and different claim kinds?
- Can the reader obtain the requested result by following the correspondences? For a recurring use, what makes each required match identify the appropriate items, versions and relations throughout its promised range? Could a different pairing of events fit the records and change the answer?
- Does a change preserve the requirements of the intended edit rather than every value copied from an earlier display?
- Which evidence distinguishes the intended change from another change with the same appearance? Can the editor select a joint revision and recover the independent observations afterwards?
- Are incompatible edits or interpretations exposed at the affected contribution? If further edits are promised, are those choices still available?
- Can the reader stop with the forms that support the work? Which savings or avoided mistakes justify keeping an extra copy in step with the others?

### NOT.6:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Placing representations together and leaving their connection implicit | Construct the referent mapping and perform a joined reading. |
| Treating a shared label as identity between an object, its model and its encoding | State the relation between those different things, as in B9, L and the mesh. |
| Treating two generated displays as independent confirmation | Trace their common source and identify which new question a comparison can test. |
| Freezing all old displayed values during a local edit | Separate the changed requirement from earlier derived context; :5.1 shows the difference. |
| Erasing an observation to make it agree with a prediction | Preserve the observation and return the discrepancy to the subject account. |
| Adding another representation to every explanation | Retain it for a useful operation and compare the added navigation or maintenance burden. |

### NOT.6:9 - Consequences

Different representations can contribute to one answer while retaining differences in their information and referents. Readers can move between their useful operations and find where a changed assumption affects the combination.

The connections cost interpretation and upkeep. More automatic propagation can reduce repetitive work but makes the update policy consequential. Some disagreements locate a genuine subject decision; notation design cannot settle that decision by synchronizing appearances.

### NOT.6:10 - Architectural Rationale

Two textual forms can support different work. A text and a picture can carry the same information yet require different searches for the same answer. The useful whole consists of contributions and the relations through which they can be combined.

Reference and derivation are distinct relations. A variable may represent a quantity of a component; a table value may result from evaluating that variable's formula. Retaining those relations allows a change to reach the right contribution without making the representations or their subjects identical.

Update intention is also content. A finished state can conceal whether an unchanged value is fixed by the user or merely carried forward. Making that intention recoverable permits local propagation and reveals conflicting demands before one silently replaces another.

### NOT.6:11 - SoTA-Echoing

| Source and contribution | Adoption and limit |
| --- | --- |
| Ainsworth, [DeFT: A conceptual framework for considering learning with multiple representations](https://www.inf.ufpr.br/alexd/REPRESENTACOES_EXTERNAS/Ainsworth_2006.pdf), 2006, §§3–4, 5.1.1 and 7.5 | Use the historical distinction between a representation's task contribution and the effort of relating it to another. Even with the same information, grouping related items can ease a search. In §§4.1 and 4.4 compare that gain with the work of moving between forms. Linked displays do not by themselves show that a reader has learned the correspondence. |
| Rexigel, Kuhn, Becker and Malone, [The More the Better?](https://link.springer.com/article/10.1007/s10648-024-09958-y), 2024, cognitive-load analysis, discussion and limitations | The synthesis reports benefits in studied STEM settings but also heterogeneous effects, publication-bias concerns and a small underlying basis for some load comparisons. Use this to bound the learning claim in :4.4, not to impose a number of representations or promise a gain for every reader. |
| Matsuda, Nguyen and Wang, [Lenses for Partially-Specified States](https://link.springer.com/chapter/10.1007/978-3-032-22723-2_2), ESOP 2026, §§1–2 | Adapt their distinction between whole displayed state and update intention into :4.5 and :5.1. Partial constraints can expose a compatible propagation or conflict. Their compositional guarantees depend on the formal construction; the ordinary method here does not confer them on arbitrary manual correspondences. |
| Daniel Wagner, [Symmetric Edit Lenses](https://www.cis.upenn.edu/~bcpierce/papers/wagner-thesis.pdf#page=166), 2014, discussion of deletion across records | Passing the edit along can preserve information lost in the final displays. In his example even the gesture leaves open how to match the resulting record. In §4.5 use the edit as evidence and distinguish an alignment policy from evidence of intent. |
| Salamatian, Cohen and Médard, [§II, Definitions 1–2](https://arxiv.org/pdf/1601.06882#page=2), and [Meng and Ramamoorthy, Definitions 1 and 3](https://arxiv.org/pdf/2402.01549v4#page=3) | In §4.5 adapt the grouping by common information to the distinctions a visible mark must leave undisclosed (A.6.3 §4.1). A label sufficient for the reviewer alone could give away a comparison. Apply the separation test of NOT.5 §4.5 within each group to derive how many labels the reviewer alone needs. Reconsider the two views if giving a label changes the work. The calculation leaves open what the learner actually noticed. |

**Choice of coordination.** A single sufficient representation avoids the effort of maintaining correspondence. Several can supply different parts of the answer or make a recurring operation easier. Manual labels and a direct rule can then be enough. Repeated edits across shared information can justify a maintained transformation; the 2026 partial-state approach addresses an important failure of replacing whole views indiscriminately. It also requires a model of update intentions and admissible merging. Choose that added construction when propagation and conflicts matter, rather than adopting it merely because several displays exist.

Starting with the references and conventions available to the reader, show how to find each corresponding entry and derive the joint result (§4.4). To assess actual navigation effort, use records of comparable work first. A convenient comparison can still lose an intended edit. Reopen the arrangement if a needed operation is inaccessible, the cost of navigation or upkeep outweighs its gain, or an edit exposes a missing distinction (§4.5).

### NOT.6:12 - Relations

| Pattern | Contribution to the working method |
| --- | --- |
| NOT.1–.3 | Supply the operations, expression rules and interpretations on which the joined reading relies. |
| NOT.5 | Constructs translations, answer recovery and retained information where one representation omits needed distinctions. |
| MATH.18 | Establishes the formal preservation and compatibility needed when mathematical accounts are compared. |
| C.29 | Relates a mathematical model to its subject and governs the return of a modeled result. |
| C.37.MP | Relates the claims needed for different uses of a working method; NOT.6 supplies their notational correspondences. |
| C.2.8 | Characterizes recoverable structure for the intended reader, preparation, access and effort. |
| NOT.7/.8 | Develop difficult reading-operation repair and temporal or embodied coordination. |

### NOT.6:End

## NOT.7 - Redesign a Notation around the Reader's Difficult Operations

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### NOT.7:1 - Problem frame

**Use this when** a notation can express the required content, yet reading or changing that content is unnecessarily difficult. A reader repeatedly loses a dependency, has to reconstruct a grouping, or must change the same assumption in several places. Another symbol or a shorter inscription may leave the difficult operation unchanged.

Begin with the operation whose cost or reliability matters. Find what the reader has to locate, infer, remember or alter. Change the convention or editing arrangement at that point. Check what the change saves, what it takes to adopt and maintain it and which other required operations may become harder. Use the rules for reading and editing to show which steps the change saves (§4.1). For actual difficulty, consult earlier work and observe a new attempt only if the remaining uncertainty matters to the choice. If you need to know how the reader found a relation, preserve their first attempt before pointing out the connection.

The result is a repaired notation with a reason to prefer it for the intended work, or a decision to retain the existing form. A useful diagnosis may instead identify missing subject knowledge, an unavailable operation or inaccessible content that a notation change cannot supply.

The reader needs the subject criterion for a correct result and enough knowledge of the existing notation to inspect its interpretation. NOT.1 helps identify the operation readers need to perform and the distinctions it depends on; NOT.2–.3 supply formation and interpretation. A sketch and a worked comparison can be enough for a local repair.

Keep a sufficient familiar form when no consequential reading or change difficulty is present. If the underlying account is wrong, repair that account. Use EXD.1–.3 when the needed work is to construct an explanation; use the instructional method appropriate to the missing capability when the reader cannot yet perform the required subject operation.

### NOT.7:2 - Problem

How can a notation be made easier to use without removing the distinctions, dependencies or operations on which its usefulness depends?

Shortness, visual neatness and familiarity can each help with some tasks, but none identifies the difficult operation. A repeated value may be easy to read and costly to change. A shared name may make the change local while sending readers elsewhere to recover the value. A new arrangement must be judged through those operations.

The repair also has to separate expression from assistance. An author can explain the missing connection during a trial, making an unchanged notation appear successful. A trained reader can reconstruct a relation that the expression never supplies. Those contributions may be useful, but they change what the notation itself has achieved.

### NOT.7:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Ease of one operation and another | Making a dependency explicit can consume space; sharing a definition can add a lookup. |
| Familiarity and better construction | A new convention can reduce later work while imposing an initial learning cost. |
| Local repair and general reuse | One expression can be fixed cheaply; a rule used across many expressions needs broader comparison. |
| Simplification and preserved meaning | Removing detail helps only when the needed distinctions remain obtainable. |
| Observation and intervention | Assistance or practice can improve a trial independently of the changed notation. |

### NOT.7:4 - Solution

**Locate the difficult operation → explain its burden → construct a targeted alternative → preserve the required meaning → compare use and displaced effort → retain or revise.**

#### NOT.7:4.1 - Locate the operation and its failure

Identify the operation at issue and the conditions under which a reader must perform it. For a claim about the work imposed by the notation, follow its reading and editing rules. For a claim about a reader’s difficulty, recover what the reader actually did, including what they looked for, the references they followed and any mistake, delay or extra work even when the final result was right.

The available editing operations can settle a design question directly. If values can only be changed one field at a time, changing one shared parameter requires one edit and changing the same value in n independent fields requires n edits. Time taken and mistakes made by readers require evidence of their use. When plausible responses could lead to different repairs, observe the operation under the intended conditions or state the remaining uncertainty.

State the relevant preparation, permitted help, display or access conditions and effort limit. A reader who knows the local grouping convention faces a different question from one learning it. A page that hides half a diagram can create a different difficulty from the diagram's structure.

Keep the intended result in view. If the reader has correctly recovered the notation but lacks the subject inference, obtain that inference or capability. If an interpretation is ambiguous, NOT.2 or NOT.3 repairs the rule before comparisons of ease can settle its use.

#### NOT.7:4.2 - Explain which work the current form imposes

Describe the burden through operations: repeated searching, uncertain grouping, reconstruction of an unstated dependency, simultaneous retention of distant values, or many edits for one intended change. Establish which operations the form requires and which the reader chose in the observed case, when that case is the subject.

**Where does the extra work first arise?** Trace one reading or edit. At each return to an earlier entry, identify the value or link the reader still needs. For a step performed without looking back, check what the reader has to remember. Try obtaining that information directly from the expression, a known convention or an available tool under the same conditions.

Try a change that would separate two possible causes. If the relation is already expressed, keep the marks and the reading rule fixed and change what the reader can see together. Which search or act of recall would that remove? A change to the editor may suffice. If the same expression and context would still fit two different dependencies, find what distinguishes them in the work before devising a sign for the difference. If the reader needs both a new sign and an explanation of its use, assess that combination (§4.4).

The Cognitive Dimensions framework suggests other costs to look for. In revising an expression, which extra edits repeat the original change? Which restore consistency elsewhere? Making a definition available in one place can remove repeated edits while leaving the work of updating its dependents.

Retain successful uses of the current form. They identify what the repair must preserve and may reveal why an apparently awkward convention exists.

#### NOT.7:4.3 - Construct a change at the source of the burden

Try placing the missing result or relation at the point of use. To see if a tool can supply it, derive it from the available entries and their rules. If different dependencies fit the entries, try an allowed edit on each reading. If no single update serves all the readings, obtain the missing distinction from the author or the work before automating that edit.

**Which occurrences should change together?** Trace each to the decision, definition or observation it expresses. If two rules fit the current values, try a later change that would separate them. Check what the source establishes. If that leaves the choice open, who can settle it and for which uses? If the choice belongs to a later user, keep both options available. Try changing how the notation names the occurrences or how the editor selects them. What can the reader still edit separately? Compare what each alternative asks the reader to do. The following constructions give starting points.

| Difficult operation | Possible construction | Other work to inspect |
| --- | --- | --- |
| Matching an item to its corresponding value or next step | Align the participating entries, give them shared references, or place the relation beside them. | Reading across another ordering, crowding and maintaining repeated entries. |
| Recovering the extent or operands of an expression | Make grouping or operand roles visible and keep their formation rule available. | Added space and the reader's ability to construct the grouped expression. |
| Changing one assumption repeated in many places | Introduce a named common definition and make its uses recoverable. | Following references and expressing a legitimate local exception. |
| Reconstructing a long nested operation | Expose useful intermediate results with their inputs and continuation. | Additional names and the possibility of losing the connection between stages. |
| Exploring a construction before every choice is known | Permit a clearly marked partial expression and show which operations it already supports. | Distinguishing an unresolved choice from a completed value. |

A local label, grouping mark or rearrangement can suffice. Use NOT.4 when an expression transformation needs a preservation argument, NOT.5 when the alternative omits distinctions, and NOT.6 when both forms will remain in joint use.

Keep the alternative small enough to inspect. If construction reveals that the original question was wrong or incomplete, return to NOT.1 and try the newly identified operation or case with the proposed notation.

#### NOT.7:4.4 - Preserve what the work needs from the expression

Identify the meaning and operations that must survive the change. A construction or decoding rule may already show that the required differences are recoverable across all admitted expressions. To investigate a possible loss, work through a consequential contrast such as reversing a dependency, inserting a local exception or changing a group. Establish which results the new form supports. If users must be free to choose, try each promised option under the new rules. Could they still recognize and exercise it after the change ([NOT.1 §4.2](#not142---find-cases-whose-difference-changes-the-work))?

If the repair adds a claim that was absent before, treat it as a content addition. If it supplies a new procedure or teaches a missing convention, include that contribution in the comparison. A useful combined repair is allowed; attribute its effect to the combination used.

Preserve the path from a compressed form to the detail needed for its use. A shared definition needs a resolvable reference; an intermediate name needs its construction; an omitted branch needs a rule showing when it can be omitted. Compression is useful when it reduces the relevant work, not merely the displayed size.

#### NOT.7:4.5 - Compare the same operation and the burden it moves

Compare what the old and new forms let the recipient recover or do under the required conditions. Their rules may directly establish a difference in recoverability or the number of required edits. For a claim about readers’ actual effort or success, compare evidence of their work under comparable conditions. Measure what matters to that use, such as searches, missed references, edits or elapsed time. C.2.8 distinguishes structure recovered from the effort of recovering it.

Follow any burden the change could move into another required operation. A shared parameter may make a global change easy and a local exception harder. An outgoing-dependency index may improve downstream search while an incoming-dependency list remains better for finding prerequisites. Try the affected operation if the comparison is unresolved and matters to adoption. An established property of the representation can settle it directly. For work confined to one operation, compare that use and its necessary preparation and upkeep.

**What did the layout let the reader do?** A shortcut that works throughout the intended use can be a reason to keep the layout. Before a trial, try getting the answer without the operation you want to observe. If you find a shortcut, look for a case within the intended use where the two routes give different answers (§5.1). If they always agree, the answer alone cannot tell you which route the reader took.

Work out which relations follow from the original material with the permitted tools and reading rules. For a claim about independent discovery, look for an earlier attempt under those conditions. If another observation could settle the choice, let the reader try with their usual tools and displays before you supply the relation. Check what your selection and grouping of the material already reveal. The observer may need links, a pairing or an answer key to interpret that attempt. If so, can the observer reconstruct them from the learner’s work after the choice? When the observer needs a separate view, keep it tied to the right attempt and trace what each update could already disclose to the learner (NOT.6 §4.5).

Record what the reader saw and could infer from the arrangement. Retain the first response before explanation or correction (NOT.8 §4.4). A correct answer with links available establishes success under that condition. To find out whether the reader used a link, look for evidence of that step. To examine independent recognition, use the earlier attempt (NOT.5 §5.4). If the same reader sees both forms, practice can contribute to the second result. For a local decision, that limitation may be acceptable. A general superiority or learning claim requires a comparison that supports that stronger conclusion. EXD.6 and, for instruction intended to develop human capability, HCD.19 supply the corresponding evaluation methods.

**When would a gallery help?** If a single contrast settles the local choice, stop there. For a recurring comparison, take the tasks from the intended work. Which tasks can each notation support? A required task that only one notation supports may decide the choice. Keep that difference visible when comparing the tasks they share.

If the comparison warrants building a gallery, match examples by task. For each shared task, hold the inputs, intended result and requested changes fixed across notations. Express the task as a practitioner would in each notation. Include work done in advance or moved to a tool. Use a measure related to the suspected burden to find an unusual expression or edit. Trace what caused the difference. A shorter expression may still be harder to understand. To judge understanding, compare what readers could explain or do under comparable conditions.

#### NOT.7:4.6 - Choose the repair at the needed scale

Weigh the demonstrated or reasonably expected gain against the additional work, including the cost of switching to the new notation. Keep an adequate existing form when the gain is too small. If the reader needs both forms to do the work, preserve both and check that the reader can follow the correspondence through the required changes (NOT.6). If one form suffices, what does the second add? Include the cost of switching between forms and keeping them in agreement ([NOT.1 §4.5](#not145---compare-the-work-enabled-and-the-work-displaced)).

Use the existing contribution and choice methods in C.11.CRC/C.11 when cost or competing improvements affect the decision. When the work needs maintained comparison and selection rules, use A.19.CPM for comparison and A.19.SelectorMechanism for selection. This method supplies notation changes and the differences they make to the reader’s work.

Leave the needed convention, reference or operation available with the retained expression. A repair that works only while its author explains it has not supplied a self-sufficient notation for that reading condition.

When other participants need to use the changed notation, apply C.36.RP to arrange learning, tools or capable help and keep the variants their work needs.

Stop when the present use is adequately supported and further comparison would not change the choice. Reopen when the operation, preparation, access, scale of use or meaning changes, or a reader’s response contradicts the claimed benefit.

### NOT.7:5 - Archetypal Grounding

#### NOT.7:5.1 - Turn prerequisite lookup into downstream search

A small dependency account gives the immediate inputs of four tasks:

| Task | Immediate inputs |
| --- | --- |
| A | None |
| B | A |
| C | A |
| D | B and C |

This form answers “what does D need?” directly: B and C. The new working question is “after A changes, which tasks may need reconsideration?” With only this table, look for each changed input among the prerequisites and mark affected tasks. Here the rows already follow dependency order, so one pass can suffice.

Construct the reverse index: `A → {B, C}`, `B → {D}`, `C → {D}`, `D → {}`. Here an arrow goes from a supplied input to a task using it. Starting at A, follow arrows and retain newly reached tasks until none remains. The resulting set is {B, C, D}; D is retained once even though two paths reach it.

The repair changes the lookup arrangement and supplies a reading procedure. Every arrow comes from an entry in the original table. To find the immediate inputs of D from the index alone, look for D in the sets on the right. If that search matters, compare the work saved by keeping the table with the work needed to keep both views current (NOT.6).

Now remove C from D's input list. Remove the arrow from C to D as well. A still reaches D through B. A reader who merely drops D from the downstream set has confused removal of one path with removal of every path.

The index gives direct access to dependents. Compare actual reading times on the intended displays before claiming a speedup.

The original table also supplies a search for any starting task. Repeatedly mark rows listing that task or a newly affected task as an input until no more can be marked. Listing all rows below A happens to give the same answer for A. After B changes, that shortcut would include C and D, while only D depends on B. This rules out the shortcut as a general method. To learn how a reader actually found D, look for their search steps with the original table and usual tools before any hint or index was given (§4.5).

#### NOT.7:5.2 - Share a parameter while retaining a local exception

Three quoted amounts use the same tariff, 3 units per item, for quantities 2, 5 and 7. The expressions are `3*2`, `3*5` and `3*7`. Their intended common assumption is known, but the written expressions repeat it independently.

To make a common tariff change local, introduce `p = 3` and write `p*2`, `p*5` and `p*7`. A change to p = 4 then gives 8, 20 and 28. There is one tariff definition to change, while a reader of an individual expression now follows p to that definition. The definition must remain accessible.

Instead, suppose only the first and third quotes should rise to tariff 4. Changing `p` alone would change all three. With `p = 4`, keep `p*2` and `p*7` and write the second quote as `3*5` for this calculation. The amounts are 8, 15 and 28.

**What should happen at the next change?** If the second quote has a fixed tariff of 3, record that meaning with `3*5`. If it skips only this increase and then takes the prevailing tariff, mark the exception for this revision and restore the reference to `p` at the next change. If `p` then becomes 5, the second amount will be 15 under the first rule and 25 under the second. The amounts 8, 15 and 28 fit both rules. Check the agreement to find out which applies. If several exceptions follow one rule, give that rule its own name.

For work dominated by common tariff changes, the shared parameter can be useful. For independently negotiated quotes, the assumption of a common tariff may be wrong. The notation repair therefore needs the subject's sharing relation; identical printed numbers alone do not establish it.

### NOT.7:6 - Bias-Annotation

A designer's fluency can hide the work a new reader performs. Recover an actual route or state the preparation assumed by a design estimate. When the author supplies missing information during use, include it among the enabling contributions.

Optimizing a visible measure can also remove the method's value. A shorter inscription can hide the dependency needed for a change. Compare the operation and its result before treating size or edit count as an improvement.

### NOT.7:7 - Conformance Checklist

When the repair needs checking, use the questions that bear on the required finding or decision.

- Is a concrete difficult operation identified, with its intended result?
- Does the repair change the cause of that difficulty?
- Can readers still recover the needed distinctions and references and carry out each operation the work requires?
- Are content, notation, preparation, help and access changes distinguished where they affect attribution? Could the arrangement have supplied the very connection the reader was to discover?
- Which other required operations could become harder? Could these costs, preparation or upkeep change the choice?
- Does the comparison support the claimed scope of benefit?
- Can the work stop with a sufficient local repair or a justified choice to retain the current form?

### NOT.7:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Replacing symbols while leaving the same search or reconstruction work | Change the arrangement or operation responsible for the difficulty. |
| Hiding a repeated value behind a name whose definition cannot be found | Provide the reference and include its lookup cost in the comparison. |
| Treating equal printed values as a common parameter | Recover the subject's sharing relation; :5.2 exposes the local-exception consequence. |
| Claiming a notation succeeds after its author supplied the missing explanation | Retain what the initial expression supplied and what the assistance added. |
| Declaring a universal winner from symbol count or one favorable task | Compare the relevant operations and their trade-offs. |
| Requiring an empirical study before a bounded useful correction | Use sufficient current evidence or a reversible, qualified design estimate. |

### NOT.7:9 - Consequences

A repair can make a needed relation or operation available with less reconstruction, or make an intended change less error-prone. It also makes the reason for keeping a familiar convention explicit when a proposed alternative would burden important work.

New conventions require learning and migration. Complementary views add maintenance. For a broader claim, establish which operations, expressions and readers its grounds cover. A rule can cover a family of edits. A claim about their cost in practice also depends on the working conditions and evidence of use. Some failures return to subject knowledge or explanation rather than notation.

### NOT.7:10 - Architectural Rationale

The unit of redesign is the reader's operation on meaningful content. Appearance matters through what it makes available, distinguishable or changeable in that operation. This lets the method apply to formulae, diagrams, programs and other notations.

Meaning preservation and ease of use answer different questions. A transformation can preserve the result while making its construction harder to inspect. Conversely, a helpful explanation may add missing content. Keeping those contributions separate lets the designer compare each contribution and consider useful combined repairs.

The existing characterization and contribution methods compare the relevant gains and burdens. Notational engineering supplies the constructions and the operation-level differences those methods need.

### NOT.7:11 - SoTA-Echoing

| Source and contribution | Adoption and limit |
| --- | --- |
| Blackwell and Green, [Notational Systems: The Cognitive Dimensions of Notations Framework](https://www.cl.cam.ac.uk/~afb21/publications/BlackwellGreen-CDsChapter.pdf), 2003, §§2 and 4 | This historical account relates trade-offs to the activity, medium and tools. Its treatment of viscosity distinguishes repeating the same change from restoring consistency elsewhere (see NOT.7 §4.2). Check which changes the editing environment can already make for the user. Study actual use to establish the effort involved. |
| Kruchten, McNutt and McGuffin, [Metrics-Based Evaluation and Comparison of Visualization Notations](https://ieeevis.b-cdn.net/vis_2023/pdfs/v-full-1328.pdf), 2023, §§3–4 and [gallery limitations, PDF p. 9](https://ieeevis.b-cdn.net/vis_2023/pdfs/v-full-1328.pdf#page=9) | Their comparison of visualization specifications holds the dataset and intended mapping fixed and includes data preparation. In §4.5 we use the same idea to compare reading and editing operations. A gallery covers only the tasks represented in it. Use the metrics to find cases for closer reading. |
| Brazauskas and Blackwell, [PUX Explorer and PUX Matrix study](https://ppig.org/files/2024-PPIG-35th-brazauskas.pdf), 2024, §§5–7, especially §§6.3–6.4 | Ask which proposed changes the designer would reconsider after trying another way to express the work (§4.3). Three of six specialist music notation researchers reported considering a reformulation. Feedback on finding new issues was mixed. Use such feedback to propose a repair. For a claim about time saved, compare readers’ work under §4.5. |

**Choice of repair method.** A local walkthrough can settle an explicit lost dependency or burdensome edit. Activity-based diagnosis helps discover the trade-off when the trouble is less obvious. Matched galleries become useful for recurring comparisons across a family, but add construction and interpretation cost. Derive what can be recovered using the available conventions and aids (§4.4). If the choice still depends on how people actually read or edit, use existing work first and observe further attempts only where the result could alter that choice. None of these methods replaces subject correctness.

The synthesis connects those notation-design methods with C.2.8's qualified structural comparison and the existing marginal-choice methods. Keep design estimates, measured responses and formal preservation arguments at their own scopes. Reopen when observed use defeats the proposed mechanism, a newly important operation changes the trade-off, or stronger evidence changes a claimed benefit.

### NOT.7:12 - Relations

| Pattern | Contribution to the working method |
| --- | --- |
| NOT.1 | Defines or revises the operation and distinction the notation must support. |
| NOT.2–.3 | Repair formation, binding and interpretation when those prevent a determinate operation. |
| NOT.4–.6 | Supply use-preserving transformation, loss-aware translation and continuing coordination of forms. |
| C.2.8 | Compares the selected structure recoverable by the intended reader under stated conditions. |
| C.11.CRC / C.11 | Relate the proposed gain to its burden and the current improvement choice. |
| A.19.CPM / A.19.SelectorMechanism | Supply comparison and selection of alternatives when those maintained rules are needed. |
| EXD.6 / HCD.19 | Evaluate explanation repairs and instructional material for their respective receiving uses. |
| NOT.8 | Constructs temporal and embodied reading operations whose difficulties may motivate this repair. |

### NOT.7:End

## NOT.8 - Construct Temporal or Embodied Notation with a Reading Procedure

> **Type:** Method
> **Status:** Stable
> **Normativity:** Normative

### NOT.8:1 - Problem frame

**Use this when** a notation carries important distinctions through timing, sound, gesture or bodily position, and recognizing its individual signs does not yet let a reader follow or perform the intended sequence. The reader may lose the cycle, confuse a gesture's reference frame, or recognize a command without knowing how to enact it.

Start with the distinction the work needs: an onset within a beat, two simultaneous events, a body-relative direction or another stated relation. Choose how the carrier expresses it, provide its reference and segmentation, then construct the procedure by which a reader recovers and uses it.

The result is a temporal or embodied expression with a usable interpretation and reading procedure. It states what a prepared reader can obtain, what remains for performance or control, and how a consequential change affects the reading.

Rhythm, movement, laboratory signals and interaction traces supply different subjects; their subject methods determine which timing or motion relations matter. The notation designer needs that subject meaning and the relevant capabilities of the intended reader. NOT.1–.3 supply the general design, formation and interpretation methods.

Reuse a familiar adequate convention when it already supports the operation. An ordinary static expression may suffice when no temporal or embodied distinction matters.

### NOT.8:2 - Problem

How can a reader recover and manipulate relations that unfold in time or action, including those no longer immediately present when the next sign arrives?

A sequence of recognized sounds can lack a known starting point or grouping. A pause can mean a specified rest, an unobserved interval or a wait for an event. A gesture to the right can refer to the performer's body, a room or a drawing. These interpretations permit different continuations.

The carrier's behavior also matters. Playing a recording faster changes its audible duration, but need not change the duration represented by a coded timestamp. A score can specify a desired action while leaving its bodily or algorithmic realization to the performer. The reading procedure must make the relevant convention available.

### NOT.8:3 - Forces

| Force | What must be reconciled |
| --- | --- |
| Transient expression and continued use | A reader may need an earlier sign after it has ceased to be perceptible. |
| Relative and absolute reference | A beat, body direction and clock time support different comparisons. |
| Recognizable sign and interpretable relation | A clear tone or gesture can still have uncertain scope, participant or timing. |
| Compact direction and adequate preparation | A short score can rely on skills or an interpreter that must be available. |
| Replay and live enactment | Pausing or slowing can aid analysis while changing the physical process or coordination. |

### NOT.8:4 - Solution

*What must I pick out, keep track of or do? Where am I in the movement or cycle? What sets that reference? What can change while I read? What must I still know from earlier? By the time I can tell what comes next, can I still do it? What could I prepare before I know?*

#### NOT.8:4.1 - Select what is expressed and what the reader should do

Identify the subject relation and the needed operation. The work may be to recognize an order, reproduce a rhythm, compare two movements, locate a missing event or construct instructions for another performer. Choose the distinctions that operation consumes.

Say whether the expression describes an observed occurrence, proposes a future performance or presents a construction for analysis. The same cue sequence can serve these different uses, but a plan does not establish that its events happened.

Which properties of the sign carry the relation? Change the way of presenting it while keeping the intended meaning. What must the reader adjust for? Distinguish a sign’s identity from the duration or position it may specify. In a demonstration, establish which movements carry instructions, which give a reference and which belong to the performance being taught. A movement can do several of these jobs.

What must the reader already be able to perceive, maintain and coordinate? A reader who can tell two sounds apart in isolation may lose the distinction while keeping a pulse. Check the required discriminations in the combination in which they will occur. For a computational reader, identify the inputs it can receive and the operations it can perform on them.

#### NOT.8:4.2 - Establish the references that locate an occurrence

Give the origin, unit, frame or recurring reference needed to interpret the signs. For cyclic time, identify the cycle and position within it when occurrences across cycles must be distinguished. For movement, identify the participant, body part, spatial frame and starting condition that affect the interpretation.

**Which time should survive a change of speed?** Identify what fixes the occurrence. If it is a fraction of a cycle measured in elapsed time, multiply that fraction by the duration of that cycle and add its start time. To recover the fraction, subtract the start time and divide by the positive duration. Keep track of the cycle as well as the fraction when counting occurrences. Changing duration preserves the fraction only if the elapsed offset changes in proportion. A deadline in seconds needs a separate check (§5.1).

A mark can prescribe a position without saying when the current cycle will end. For a live response, use only the timing information that reaches the performer in time (§4.4). For analysis afterwards, a later reference may settle the duration.

**What lets participants align their references?** Find a pulse they can follow together, an event they can each identify or a common clock. For separate records, match marks to the same occurrence using a shared identifier or a distinctive sequence (NOT.6 §4.4). Allow for missed or delayed signals. Use calibration data or shared events to relate the clocks.

Suppose the destination clock advances by a constant positive amount r for each unit on the source clock. If you know r, a simultaneous pair of readings at one shared event fixes the alignment. From any source reading subtract the source reading at that event, multiply the difference by r and add the destination reading at the event. At equal rates, r = 1 and the fixed offset is the destination reading minus the source reading at that event. To find an unknown r from shared events, use two such pairs separated in time. Divide the elapsed destination time by the elapsed source time.

If the rate ratio changes, find what you can establish about its variation over the interval you need. Keep all alignments still possible given the evidence, including uncertainty about when each participant could perceive the event. Infer order from separate records only where all admissible alignments give that order.

**Which way is the frame facing at this step?** Establish the axes at the instant the convention uses. To compare successive displacements in one fixed frame, express each along those fixed axes before adding it. After a turn, update the axes for the next body-relative instruction. Work back from the intended displacement to the available signs when choosing what to write. Can they express the required route from each allowed start? If the writer must choose before knowing the start, try the same sequence from all of them (§5.2).

#### NOT.8:4.3 - Segment and encode the needed relations

Choose units the reader can recognize and state how they combine. Mark a beginning, boundary or return to a cycle where losing it would change the reading.

Assign signs and their temporal or spatial arrangement to the selected distinctions. Make order, overlap and duration recoverable when the work needs them. Writing two signs successively does not express simultaneity unless a grouping or interpretation rule supplies it.

Where absence matters, distinguish an instruction to omit an event from evidence that it did not occur. For the latter, establish whether the observation covered the interval and would have detected the event. Give an uncovered interval a distinct mark or keep a coverage record that the reader can align with it. Compare the marks for an instruction to omit the event, a covered interval with no event and a gap in observation. Check whether the reader can tell which they have (§5.1).

At the intended speed, work out what can reach the reader given overlap, background sound, viewing direction or sensor coverage. Use the stated limits of perception or detection. Where those limits are unknown, give the reading conditional on the distinction the reader must be able to make (§4.5). Where a contrast disappears, can the reader get it from another available source? Where the distinction is needed, change the encoding or access until the reader can recover it, or state which uses remain possible. For each possible reading, find the first decision it changes and work back to when preparation for that decision is still possible (§4.4).

Work back from the required result to the constraints on movement. Establish which endpoints the task allows. Follow a possible route from the given start and check its intermediate positions, timing and contact with supports. Where the route is open, try changing it while keeping an allowed endpoint fixed. Specify the restrictions that rule a route out and leave the remaining choices to the performer unless the task assigns them elsewhere. Where different realizations would lead to different answers, identify who is to make the choice and what they will know (§5.2).

#### NOT.8:4.4 - Construct the reader's route through the expression

State how the reader establishes the reference, identifies the current part, combines it with retained information and obtains the next result. Make the necessary repetition, count, comparison, transformation or enactment available. A legend naming sounds or gestures may need this additional procedure.

For a transient carrier, choose how earlier parts remain usable: replay, a persistent companion record, a repeated reference, trained retention or another available means. Use only what the receiving conditions permit. NOT.6 connects a score, sound and event table when several forms remain necessary.

**How early must I be able to tell?** Start from the event the performer must bring about. Work back through the movements and preparation it requires. Compare the preparations for the instructions that the performer cannot yet tell apart. Try a shared step, such as readying a control. Keep it only if it is allowed before the cue and leaves every required response possible. Defer any commitment that would rule one out. Include the time to perceive and interpret the cue. Reading a sign correctly when the event is due can be too late.

Try one common preparation at a time. Suppose the prepared performer can wait, and after recognizing an instruction needs a fixed time to carry it out. Suppose the only remaining constraint is when to finish. For each instruction, subtract its execution time from its finish limit. The performer must recognize the instruction by the resulting time, or strictly before it if the finish must precede the limit. To admit any of several instructions at one recognition time, keep times that work for them all. Compare preparations by what they leave possible, including recovery for the next event ([RHY.11 §4.4.1](https://fpf.tools/RHY.11:4.4.1), §5.2).

What if the cue leaves several readings open? Try a next action that works for all of them (NOT.1, NOT.5 §4.4). Follow each possible continuation, including the absence of a cue where possible. At the next choice, group histories again by everything the performer can still tell. They may have lost an earlier distinction. Choose the same next action in histories the performer cannot distinguish. Include what each action reveals or conceals. For a finite task with finite lists of actions and histories, assign actions together at all choices, using only what each participant can distinguish then. Test each assignment on every permitted start and every continuation it can encounter. Any workable rule supplies such an assignment. If none succeeds, reconsider the early preparation, move a cue earlier or change the permitted movement or tempo.

Connect the decoded instruction to a method available to that performer. If keeping the reference and carrying out the movement compete for attention, try practising each separately and then together. Which parts can the performer already supply? What must an interpreter compute, what must it remember and which movements could a controller actually produce? Keep the choice of trajectory with the controller when every admitted route serves. If support or contact along the way matters, encode that constraint or supply it through a linked model and check it during the movement. CMP.12 constructs an effective interpreter. B.5.MPC connects the abstract construction to preparation, execution and interpreted observation.

If a demonstration supplies a missing convention or shows how to apply it, keep it available and specify which step depends on it. Trace how that step can be performed with each combination of training and aids you plan to support. Compare records of performance if the question concerns actual use. Someone who knows the convention may use the expression without that help.

**When may I give a cue?** A teacher or controller may have to let someone try unaided and still help them make the next move. Which sending times leave the attempt free of help? Include any advance sign that could give the answer away. Work back from the next move to when the performer must understand the cue. With a fixed delay from sending to understanding, subtract that delay. If the cue must be understood strictly before the limit, send it strictly before the resulting time. If equality suffices, sending at that time still works for the next move.

For one cue with no other constraints, mark the sending times that meet both requirements in each possible situation. A single preset time works exactly when it belongs to [all those sets](https://fpf.tools/C.45:4.6). For a finite list of nonempty closed intervals, take the latest opening. Any earlier time would be premature in at least one situation. If this opening falls after any closing, every later time misses it too. Otherwise it works. A sender who can see the attempt end may be able to act on that event instead. Check when the sender can actually tell and how long it takes to respond (§5.1).

**Could the timing itself cue the performer?** Could every time still early enough to help on one possible course be too early to intervene on another? What could the teacher or controller detect in time to tell them apart? Now take the performer’s side. If the player knows that any wrong entry would already have brought a signal, silence alone confirms the entry. Use [C.43 §4.6](https://fpf.tools/C.43:4.6) to find a way for the sender to choose when to signal using those observations while keeping the agreed alternatives open for the performer. If how to help is also undecided, [choose the offer and timing together](https://fpf.tools/C.45:4.6).

Where the performer can revise an earlier choice, follow the return signal as well. Find when they could still change course. Allow for detection, matching the signal to the right occurrence, transmission and the performer's response. If the demands conflict, separate the trials or change the timing. Record which help reached the performer before attributing a result to unaided work.

#### NOT.8:4.5 - Challenge the relation with a meaningful change

For a specified signal, derive what the reader can recover from the marks, timing rule and available reference. For a convention, establish the required distinctions throughout the range claimed. A derivation covering all admitted cases can suffice. If a reading is disputed, choose a change that could distinguish the readings. Try shifting a sign, turning the frame or delaying access to the reference (§§5.1–2). Can two uses requiring different readings still look or sound the same? Can the performer still act if the reference arrives later? Hold the other conditions fixed where possible. Where changes depend on one another, find which combinations can occur and check the reading and action under those conditions.

Distinguish reading from successful physical performance. A correctly decoded sequence can still be infeasible for a particular body or controller. Locate that missing realization contribution rather than changing the meaning until the observed performance appears correct.

For replay, establish which relation the replay preserves. A change of speed can aid segmentation. Return to the original timing for claims about speed or coordination. Check what continues to change while the reader pauses. Align the live processes on their own timing evidence before claiming that they stayed together.

A worked interpretation supports its stated use. Claims about human fluency, learning or transfer require their own basis. C.2.8 and the applicable capability-development method characterize the relevant recovery or performance. Keep a sufficient result for the question it answers. Carry out any required trial. For a question about actual performance, use earlier work under comparable conditions first. Consider an optional trial only if the remaining uncertainty can change the choice and the expected gain warrants the cost (NOT.1 §4.4).

#### NOT.8:4.6 - Retain the expression with its operative convention

Keep the reference, segmentation, interpretation and needed reading procedure available with the expression. A short local convention may suffice; reusable performance material may also need a demonstration, an interpreter or an accessible alternative carrier.

Where the expression leaves a choice to the performer, say which alternatives remain available. Where evidence is missing, identify which parts can still be read and what information could settle the rest. Specified endpoints can support a check of the destination while the route remains open. Use the observed segments of a recording and leave the order inside an uncovered interval open unless other evidence settles it.

Stop when the selected operation is supported or the missing contribution is located. Use NOT.7 if the interpretation is determinate but difficult to follow. Reopen the affected convention when the reference frame, timing, medium, required observation or reader capability changes.

### NOT.8:5 - Archetypal Grounding

#### NOT.8:5.1 - Recover a cue's place in a beat

Choose a beat divided into four equal positions. In the Takadimi convention these positions are voiced as ta, ka, di and mi. For this example, a dot in the written grid means no new onset at that position; it does not specify how long an earlier sound continues.

| Position within the beat | 0 | 1/4 | 1/2 | 3/4 |
| --- | --- | --- | --- | --- |
| Position syllable | ta | ka | di | mi |
| First onset pattern | ta | . | di | . |
| Shifted onset pattern | . | ka | . | mi |

Following §4.2, establish a steady beat, divide it into four and keep the beat's start identifiable. The first pattern has onsets at 0 and 1/2. A shift of one quarter-beat, within this one-beat example, yields onsets at 1/4 and 3/4. The new syllables identify the new positions. Repeating the same two spoken syllables without their reference would not express this change of placement.

At a beat duration of one second, the first onsets occur at 0 and 0.5 seconds; the shifted ones at 0.25 and 0.75 seconds. At a beat duration of half a second, the corresponding times halve while the relative positions remain. A requirement for an onset at an absolute 0.5 seconds is therefore a different requirement.

If the sound between two known positions is unrecorded, do not replace that gap by a written dot claiming no onset. Use `?` for an uncovered position in the observation record. Keep the prescribed pattern available separately. If the next operation asks how long notes are held, add the needed duration convention: the onset grid alone does not answer it.

A held tone might indicate how long to sustain a movement. Here the syllable locates the beginning of a sound. Stretching the recording changes its audible length. A timestamp in the original record still gives its original time (§4.1).

The grid gives the onset positions. Voicing the pattern requires maintaining the beat and coordinating speech. The teacher can mark the beat by hand while the learner speaks. To check timing, compare the learner’s onsets with their intended positions on the beat grid, using the help allowed in that performance. To find out which beat the learner can sustain without the hand signal, use a passage performed without it. In either comparison give the observer a timing reference. Check which other cues the learner could use. Vary those cues if their contribution is in doubt. For a claim about unaided performance before the demonstration, use evidence from an earlier unaided attempt. For a performance on an instrument, observe the strokes. To investigate the choice of strokes, ask the player how they chose them. Correct syllables alone leave that contribution open (§4.4).

**Can I compare two recordings?** Suppose the same beat starts at readings 3 and 10. Calibration tells me that the second clock advances two units for each unit on the first throughout the passage. Reading 5 on the first corresponds to `10 + 2 × (5 − 3) = 14` on the second. Without that calibration the single pair would also fit equal rates and give 12. If the rate ratio is constant, two distinct shared beat starts determine it (§4.2). With varying rates their readings give only the ratio of elapsed times over that interval.

Suppose the learner must first locate a beat without help. A hand signal can then help with a later entry. In one exercise the unaided response is recorded at 0.40 seconds and the signal must be understood by 0.65. In another the times are 0.62 and 0.82. From sending to understanding takes 0.10 seconds. The teacher may signal as soon as the response is recorded. The two windows for sending are 0.40–0.55 and 0.62–0.72 seconds. No single preset time works. To respond to the recording, the teacher has at most 0.15 seconds in the first exercise and 0.10 in the second. Can the teacher tell in time that the response has been recorded and still signal by the deadline? Include any delay before the teacher can tell. Check before relying on a hand signal. Waiting 0.12 seconds after recording works in the first exercise but misses the second deadline by 0.02 seconds. An earlier signal could help the entry and spoil the observation.

#### NOT.8:5.2 - Read a movement relative to a changing body frame

A tabletop movement score uses two signs. `R` means move one grid unit to the performer's right without turning; `F(2)` means move two units forward without turning. The signs describe successive completed displacements. The starting position is (0, 0), with east as positive x and north as positive y.

A performer initially facing north reads `R; F(2)` as an eastward unit displacement followed by two northward units. The endpoint is (1, 2). The reading procedure first recovers the starting orientation, translates each body-relative direction into the grid frame, updates the position and continues from there.

Now the performer starts facing east. The same score yields one unit south and two units east, ending at (2, -1). Treating R as page-right would give a different route. If the intended task is to preserve the original ordered displacements in the grid frame regardless of orientation, the current signs cannot do it. Facing east, neither sign moves north. Use the grid-relative instructions in the Readme or extend the movement vocabulary.

Now allow the performer to turn between displacements. Starting north and turning to face east just after the first move gives (3, 0). The same signs and initial orientation no longer settle the endpoint. To leave the turn free while allowing a reader to reconstruct the result, record the orientation used for the second move (§4.2).

A player can use the score to move a token. A robot following the same instructions needs a trajectory and speed. Suppose it must now carry out just one of the two moves. Its controller learns which at 0.3 seconds and must finish by 0.6. From rest it needs 0.2 seconds for R and 0.4 for F(2). The controller can wait. It must perform just the requested move and may begin as soon as it recognises the cue, never earlier. Recognition by 0.4 works for R, but F(2) needs the cue understood by 0.2. Reading the cue at 0.3 tells the controller exactly what to do and still leaves one command too late.

What if the controller can prepare before the cue? A setting chosen at the start can shorten F(2) to 0.3 seconds while leaving R unchanged. Suppose the setting is ready before recognition and imposes no other constraints. Now the same cue time works for either move. A setting that also slowed R to 0.4 would fail. Compare the whole choice the score is supposed to leave open (§4.4).

### NOT.8:6 - Bias-Annotation

Expert fluency can conceal the reading procedure. A musician or dancer may supply pulse, segmentation and bodily realization without noticing those contributions. Recover them before expecting another reader to use the same expression.

A familiar carrier can also invite the wrong relation. Spoken order can be mistaken for event order, silence for a rest and a facing gesture for a room-fixed direction. Use a consequential contrast to determine which reference the notation supplies.

### NOT.8:7 - Conformance Checklist

When the expression needs checking, use the questions that bear on the required finding or decision.

- Are the represented relation and intended reading or performance operation recoverable?
- Are the needed origin, unit, cycle, participant and frame available?
- Can the reader segment occurrences and distinguish the relevant order, overlap or duration?
- Is a specified absence distinguishable from missing information where it matters?
- Does the reading procedure identify the retained state or replay that it needs?
- Can the performer perceive and interpret the cue in time to prepare and act, or prepare before the cue and still choose the right continuation?
- If someone must wait for an unaided attempt, what lets them tell when it is over? Can they still give useful help then?
- Does a meaningful change preserve the intended relation or reveal the required repair?

### NOT.8:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Providing a list of sounds or gestures without their temporal or spatial reference | Establish the beat, origin, participant or frame needed to interpret occurrences. |
| Equating recording silence with a specified rest | Distinguish an observed silence from an unrecorded interval. Use the score to establish a prescribed rest. |
| Reading body-right as page-right | Recover the frame and transform directions, as in :5.2. |
| Counting correct sign recognition as successful enactment | Connect the decoded result to a capability or control method that can realize it. |
| Claiming original-speed competence from slowed replay | Limit replay to the property it preserves; inspect performance under the required timing when that claim matters. |
| Giving every score maximal movement detail | Express the constraints the receiving use consumes and retain the performer choices compatible with those constraints. |

### NOT.8:9 - Consequences

Temporal and embodied expression can become a manipulable part of reasoning: readers can locate occurrences, vary a relation, compare performances or hand an interpretable instruction to another agent. A score can retain useful constraints while allowing more than one realization.

The method exposes preparation and access costs that a fluent practitioner might leave tacit. Additional references can burden performance; a persistent companion representation can help analysis while requiring coordination. Some expressions remain useful only with a trained performer or an available interpreter.

### NOT.8:10 - Architectural Rationale

Temporal or embodied expression adds reference and availability problems to ordinary formation and interpretation. What a sign means can depend on phase, orientation or the reader's retained state. The convention specifies which phase, orientation or retained state to use. Its value for a given reading can come from the pulse, starting pose or earlier signs.

Segmentation serves the receiving operation. An action can be described by its intended result, selected intermediate constraints or a detailed movement account. Those descriptions require different contributions from a performer. Keeping that distinction permits transfer between people and machines while exposing what must be reconstructed.

Reading and enactment are connected methods. To connect them, decode what the score requires, determine what the performer must supply, obtain that method and interpret the resulting action. This retains the relation between mathematical structure, algorithms and physical realization.

### NOT.8:11 - SoTA-Echoing

| Source and contribution | Adoption and limit |
| --- | --- |
| Nelson, [Solkattu Manual](https://www.weslpress.org/9780819574480/solkattu-manual/), Introduction, pp. 2–3 | We adapt the distinction between speaking a pattern against a recurring hand reference and learning how to play it. In §§4.2, 4.4 and 5.1 identify who supplies the reference and what still has to be learned for the instrument. A fixed substitution of strokes for syllables would miss that work. |
| [Takadimi Basics](https://www.takadimi.net/basics.html) and [Teaching with Takadimi](https://www.takadimi.net/teachingWithTakadimi.html) | We adopt the relation between an attack point and its syllable for simple metre in §5.1. In §4.2 distinguish position within a beat from elapsed time. The convention assigns positions. Learning and live coordination still need evidence. |
| Salaris, Abe and Laumond, [A Worked-Out Experience in Programming Humanoid Robots via the Kinetography Laban](https://doi.org/10.1007/978-3-319-25739-6_16), 2016, §1 and pp. 346–348 | We adapt the move from a scored action in physical space to tasks for a controller. In §§4.3–5 separate what the movement must achieve from the means of producing it. In §5.2 we add a test of cue timing across possible commands. The reported simulation tests the implementation under its model of the humanoid. A physical performance needs its own evidence. |
| Djukić, Oros, Penčić and Lu, [Application of domain-specific modeling in kinetography and bipedal humanoid robot control](https://pubmed.ncbi.nlm.nih.gov/40567678/), 2025, abstract | The authors extend movement descriptions with details of the foot, sensors and actuators. In §4.4 decide which constraints must reach the controller and which choices it can supply. The construction leaves open whether a particular performer can meet a cue deadline. |
| Guerreiro, Amaral and Goulão, [Unleashing the Power of Sound](https://arxiv.org/abs/2304.08654), 2023, §§III and VI.D–E | Use auditory context and discrimination to propose alternatives in §4.3. In §VI the baseline was designed to violate the proposed principles. Participants preferred the baseline for Association Class, and the comparison for Composition was inconclusive after adjustment for multiple tests. For a claim about perception in use, check the evidence for those contrasts at the required timing (§4.5). These judgements of preference and relevance leave comprehension of the sequence open. |

**Choosing a form for the same operation.** In :5.1 the reader must locate and shift two onsets within a beat. Compare a static position grid with a sounded score, for a reader who knows the syllables and can count the four positions. The grid already answers the question and remains available for inspection. Keep it when that is the whole task; adding voiced practice would cost effort without improving this answer. A familiar convention also needs no extra account when its references and reading operations are already available to the reader.

To follow the onsets in performance, readers of either form must keep their place. In §§4.2 and 4.4 we combine Nelson’s recurring reference with the positional reading of Takadimi. A legend can identify each syllable yet leave the performer unable to locate it in the current beat. A prepared reader may keep the reference while reading the grid. Where a sounded or embodied reference helps, weigh that gain against the attention or practice it requires. Then work back from execution to find when that reference must be available. If the next cue arrives too late, a different preparation can sometimes keep every choice open (§5.2). If the reference reveals a distinction the performer must make independently, when could you give it after their attempt? Which sending times also let the performer understand the cue in time to act (§4.4)? Separate demonstrations can preserve both uses at the cost of another trial.

The beat calculation in :5.1 shows the information gained from the reference; it does not compare human performance speeds. The source table supplies the limits of transferring this reasoning to movement and audible interfaces: a recovered instruction still needs its performer method, and preferred sounds need not improve interpretation. Reopen this choice if a simpler available convention supports the same operation and timing with less burden, or if the chosen reference or reading procedure fails under the receiving conditions.

The synthesis uses these different practices to expose recurring design operations. A position syllable, a stroke-associated syllable and a motion sign can carry different relations. Reopen the construction when a relevant contrast is not perceptible, a reader lacks an assumed operation, a new realization cannot supply the omitted work or a receiving use needs a previously unexpressed relation.

### NOT.8:12 - Relations

| Pattern | Contribution to the working method |
| --- | --- |
| NOT.1–.3 | Supply distinction selection, expression formation and operative interpretation. |
| A.6.3.RT.OE | Constructs an expression around the operation it should make possible. |
| NOT.4–.5 | Preserve selected temporal or embodied uses during transformation and expose translation losses. |
| NOT.6 | Coordinates transient expression with a score, event record or other complementary form. |
| NOT.7 | Repairs difficult reading or manipulation after the interpretation is established. |
| CMP.12 | Constructs the effective interpreter or translation when a computational reader is needed. |
| B.5.MPC | Connects abstract relations and computation to preparation, physical execution and interpreted observation. |
| C.2.8 | Characterizes structure recovered under the intended reader's preparation, access and available operations. |

### NOT.8:End
