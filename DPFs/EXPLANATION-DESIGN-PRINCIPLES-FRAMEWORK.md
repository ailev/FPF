# Explanation Design Principles Framework

**DocID:** `EXD` within **FPF Library**.

Develop or use a warranted explanation of the connection a recipient needs. Choose the question, account, expression and any assistance the intended use requires.

Anatoly Levenchuk, with AI-assisted development and review.

Edition dated 15 December 2026.

**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for original framework content; third-party material retains its own terms.


# Table of Contents

Use the public units for orientation and source access. The pattern index below lists six methods by the question each helps answer. The EXD numbers are stable addresses for the methods. Enter where the task needs an explanation, example, expression, exchange or comparison.

## Public units

| Unit | Reader use |
| :--- | :--- |
| [Readme](#readme) | Follow an explanation through a changed question, a learner's retry and a comparison that separates content repair from a change of form. |
| [Explanation Design Principles Framework Architectural Reference](#explanation-design-principles-framework-architectural-reference) | Find the grounds for an explanation, identify what its recipient can reconstruct and, when a reply is available, use it to decide what the exchange needs. |
| [EXD.Reference:1](#exdreference1---the-practice-and-the-problem-it-solves) | The practice and the problem it solves |
| [EXD.Reference:2](#exdreference2---the-distinctions-that-change-the-work) | The distinctions that change the work |
| [EXD.Reference:3](#exdreference3---obtain-and-carry-the-subject-explanation) | Obtain and Carry the Subject Explanation |
| [EXD.Reference:4](#exdreference4---a-worked-exchange-and-its-consequential-returns) | A worked exchange and its consequential returns |
| [EXD.Reference:5](#exdreference5---why-these-methods-form-a-useful-language) | Why these Methods form a useful language |
| [EXD.Reference:6](#exdreference6---assurance-limits-and-practical-consequences) | Assurance, limits and practical consequences |
| [EXD.Reference:7](#exdreference7---framework-and-subject-suppliers) | Framework and subject suppliers |
| [EXD.Sources:1](#exdsources1---relied-on-contributions-and-their-limits) | Relied-on contributions and their limits |
| [EXD.Profiles - Use profiles](#use-profiles) | Adapt the Methods to instructional, technical/advisory and human–AI explanation. |
| [Explanation Design Principles Framework Sources and Edition Notes](#explanation-design-principles-framework-sources-and-edition-notes) | Recover relied-on research contributions, their limits and conditions for reconsideration. |
| [EXD.Edition - Name and citation](#name-and-citation) | Cite the framework and recover its local naming settlement. |

**Patterns by working question**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [EXD.1 - Establish and Revise What a Recipient Needs Explained](#exd1---establish-and-revise-what-a-recipient-needs-explained) |  Stable  | question, purpose, contrast, changed condition. What needs explaining, and compared with what, if anything? Has the question changed, or did an inference fail? Establish or revise the question and identify a missing premise or policy choice if it matters. | FPF A.2.9; EXD.4 |
| 2 | [EXD.2 - Build and Bound an Explanatory Example](#exd2---build-and-bound-an-explanatory-example) |  Stable  | worked example, correspondence, analogy, counterexample. Which step needs illustration for this reader? Select or construct a case and explain how far the correspondence holds. | EXD.1; HCD.6 |
| 3 | [EXD.3 - Coordinate the Expression of an Explanation](#exd3---coordinate-the-expression-of-an-explanation) |  Stable  | reasoning prerequisite, prose, table, diagram, demonstration, access, cognitive load. Is the missing contribution a relation, a usable form or help? How can the reader reason before we select the form (§4.1.1)? Which form would help the recipient recover the relation? A single form may suffice. Use complementary forms when their different contributions matter. | EXD.1; FPF C.37, C.2.8 |
| 4 | [EXD.4 - Co-Construct and Repair an Explanation in Dialogue](#exd4---co-construct-and-repair-an-explanation-in-dialogue) |  Stable  | dialogue, feedback, changed question, diagnosis, close. What does the recipient’s contribution establish or change? Interpret the reply. That finding can answer a question about the exchange or guide a clarification, correction or close. | EXD.1; FPF A.2.9 |
| 5 | [EXD.5 - Guide a Recipient's Own Explanation](#exd5---guide-a-recipients-own-explanation) |  Stable  | learner explanation, self-explanation, feedback, assistance, retry. Which relation did the recipient use, and with what help? Interpret their explanation. If learning calls for correction, offer relevant feedback and another opportunity. | EXD.1, EXD.2; HCD.9, HCD.10 |
| 6 | [EXD.6 - Compare Explanations for the Recipient's Use and Decide Whether a Repair Is Worthwhile](#exd6---compare-explanations-for-the-recipients-use-and-decide-whether-a-repair-is-worthwhile) |  Stable  | structural recovery, reader, effort, comparison, repair. What can the recipient reconstruct under these conditions? Keep an adequate explanation, identify what remains unknown or compare the gain from a change with its burden. | EXD.1; FPF C.2.8, C.11.CRC, C.11; C.37.CF, HCD.19 |

# Readme

## Practical entries

Explanation Design connects a recipient’s question with a warranted account in a form they can use. An example helps the recipient follow a step in that account. A reply may expose a missing step, change the question or show that the current explanation is sufficient. Select the method that addresses the difficulty you have.

The two cases below illustrate different uses of the six methods in the Table of Contents. See [Obtain and Carry the Subject Explanation](#exdreference3---obtain-and-carry-the-subject-explanation) for the mathematical, causal, technical or advisory basis of an explanation. A missing derivation or recommendation premise needs grounds appropriate to that claim.

Use these methods in the language of the work. A practitioner or service can produce the explanation or use the account directly. An assisting agent can explain or apply a method in the language and terminology the recipient uses. Trace a step in the rendering back to its grounds and forward to what the recipient can infer or choose. If the agent supplied a premise, check that premise before crediting the conclusion to the original account (§3 of the Architectural Reference).

### EXD-CHANGE — Distinguish a changed question from a mistaken inference

**Situation:** A recipient rejects an answer or offers another result. It is unclear whether they have changed the question, missed a relation or disputed a premise.

**Question:** What should the next explanation answer, and which part of the existing account can it reuse?

**Possible result:** the answer to the revised question, a justified correction under the original question, or an account of the disputed premise, including any grounds still needed.

**Start with** [EXD.4 - Co-Construct and Repair an Explanation in Dialogue](#exd4---co-construct-and-repair-an-explanation-in-dialogue) when an actual reply is available. Use [EXD.1 - Establish and Revise What a Recipient Needs Explained](#exd1---establish-and-revise-what-a-recipient-needs-explained) when the question itself needs work, even if the recipient is unavailable.

**Stop or return** when the requested explanatory work is complete. Evidence of the recipient using the relation can settle a question about their understanding. A recipient who understands a recommendation may decline it. If the remaining issue is what to choose, identify who may make that choice.

1. **Recover the relation the question needs.** Hold the requested result fixed. Trace the disputed step back to the rule the recipient used. Would their answer be right for another question? In the [worked exchange](#exdreference4---a-worked-exchange-and-its-consequential-returns), an analyst clarifies that the difficulty is checking a figure. Why does the average over branches fail the requirement to average over people here? Two people have mean 3 and six other people have mean 8. Their total is `2 × 3 + 6 × 8 = 54`. Dividing by eight people gives 6.75. Giving each branch equal weight gives 5.5.
2. **Show that correspondence.** Use [EXD.2 - Build and Bound an Explanatory Example](#exd2---build-and-bound-an-explanatory-example) to help the analyst see why the group size matters. By definition, count times mean recovers the group sum. Use [EXD.3 - Coordinate the Expression of an Explanation](#exd3---coordinate-the-expression-of-an-explanation) when a table showing these quantities and the weighting condition would help. A single clear form suffices. Adding the missing relationship between count, mean and sum changes the content.
3. **Use the reply.** If the recipient says “Each branch should have equal influence regardless of size,” EXD.1 helps distinguish a new question from a change to the report. Equal branch weights give 5.5. Use that figure for the report if its agreed purpose gives each branch equal influence or the holder of that authority adopts it under the applicable decision rule. The result 6.75 still answers the individual-weighting question. If the target remains equal weight per individual but the recipient divides the sum of two branch means by two, EXD.4 helps locate the error. Explain how each group mean and count give its sum, then divide the total of those sums by the number of individuals. If the issue is which policy should govern the report, use the applicable policy or seek a choice from its holder when necessary.
4. **When the learner’s own reasoning is at issue**, use [EXD.5 - Guide a Recipient's Own Explanation](#exd5---guide-a-recipients-own-explanation). Preserve the first attempt and the help received. If you need to see what the learner notices, use their work before the hint or let them try before you point it out, allowing time for any help due. To distinguish a fixed weight from weighting by head count, compare two tasks with different shares of people in the first group and unequal group means in each. For each task only the actual share used as the first group’s weight yields the pooled mean. No fixed weight can do that in both (EXD.5 §5). For later independent selection, include a task better served by another method. Could the learner guess which one from the [order of tasks](https://fpf.tools/NSTD.8:4.1)? Leave the choice open.

In advising, “Why does this assignment fit my present strengths?” and “Why would it develop a missing capability?” call for different grounds. A change to the second question requires the rationale for expected development. If the recipient understands that rationale and prefers another setting, respect their preference and identify its bearing on the choice they actually face.

### EXD-REPAIR — Repair what the recipient cannot use without rewriting everything

**Situation:** An explanation fails in use, and plausible repairs include more subject content, another form or additional help. These changes would contribute different things.

**Question:** Which repair addresses the actual difficulty, and is it worth its burden compared with the available explanation?

**Possible result:** a justified repair, an adequate explanation to retain, or the subject or reader evidence missing for the particular comparison.

**Start with** [EXD.6 - Compare Explanations for the Recipient's Use and Decide Whether a Repair Is Worthwhile](#exd6---compare-explanations-for-the-recipients-use-and-decide-whether-a-repair-is-worthwhile). Begin with what the recipient must understand or be able to do. Identify the connections needed for that use and what would count as a sufficient explanation.

**Stop or return.** Keep a sufficient explanation unless a change is worth its cost. A direct argument about the subject can justify correcting a false claim. For a mathematical error the definitions may suffice. To check what the passage supplies, derive the required step using the knowledge, access, operations and help available to the recipient. Where readings differ, compare what each warrants. For what a reader actually did, examine their work. Make any observation the task requires. Weigh the likely contribution of an optional observation against its cost.

1. **Identify the required relation.** Consider a proposed explanation of active effort on one person’s task. The accounting rule counts time spent working on that task. The draft instead uses the elapsed time from start to handoff. On an uninterrupted task they agree, so that case cannot distinguish the rules.
2. **Choose an example that distinguishes the rules.** Work from 09:00 to 10:00 and again from 11:00 to 12:00 gives two hours of active effort and three hours elapsed, provided the person does no task work in the intervening hour. Use EXD.2 to explain why the rules differ. If a table helps, use EXD.3 to show the intervals and label the two quantities. Correct the rule itself wherever it equates effort with elapsed time.
3. **Identify any remaining difficulty.** If a recipient still counts the interruption, use EXD.4 to find out what their answer means. If they need practice, ask them to explain how each interval enters the calculation. Use EXD.5 to give feedback on that explanation and offer a changed case when useful. Keep any initial answer and the help received. A knowledgeable reader may have corrected the draft from prior knowledge. A later correct answer may depend on the help.
4. **Choose the conclusion the evidence supports.** The accounting rule justifies correcting the draft. Faster reading or better learning with the table requires evidence about those outcomes. If accurate prose already serves the task, you can retain it. Repeated comparison of corresponding intervals might justify another form. When comparing forms, keep the claims and the available help comparable.

If the task changes to concurrent work by several people, establish what total is wanted and how each person’s effort counts. The one-person example does not determine the answer. Use HCD.19 to evaluate instructional material. If the evaluation criteria are missing or unsuitable, start with HCD.18. For the person’s later performance, transfer or retention use HCD.11, HCD.12 or HCD.13 respectively. A correction to the explanation may already finish the present task.

## Using the repertoire

Enter where the required inputs are available. A clear question and a sufficient account may call for an adjustment to expression or no change. Use subject evidence for a missing premise. Use dialogue when the recipient’s contribution can inform the answer. In a one-way explanation, state the consequential conditions and give the intended reader access to the fuller account when their use requires it.

The [Architectural Reference](#explanation-design-principles-framework-architectural-reference) develops the distinctions used above. The [use profiles](#use-profiles) adapt them to instruction, technical and advisory work, and human–AI interaction.

# Explanation Design Principles Framework Architectural Reference

## EXD.Reference:1 - The practice and the problem it solves

Use Explanation Design to explain a connection a recipient needs: how a calculation follows, why an outcome occurred, how something works, why a recommendation follows from its grounds or how an arrangement addresses a problem. Prepare an account or work with the recipient’s contribution in an exchange. The result can be a usable explanation, a finding about what a previous explanation established, or a specific connection that the available subject evidence leaves open.

A well-supported account may be hard for a particular recipient to reconstruct. A fluent account may make an unsupported inference easy to follow. Examine the grounds for the connection and what the recipient can recover under the conditions of use.

Explanation Design draws on the subject methods that justify an account and on evidence about how recipients can use it. If the recipient’s question is unclear, follow their work to a step that might surprise them or leave them unable to proceed (EXD.1 §4.1). Which question remains open there? It may concern a missing premise, an expression, access, preparation, attention, help or possible later learning.

A recipient may use an already understood fact or a complete account directly. Use the relevant subject methods for a scientific finding, the applicable authority for policy choice, a participant’s response for agreement and suitable learning evidence for a claim about human development. An exchange may supply evidence for a particular one of these claims.

## EXD.Reference:2 - The distinctions that change the work

The **subject** is what the explanation concerns. The **question** identifies the connection sought and the **purpose** explains why it matters. The **account** supplies claims, relations and conditions relevant to that connection. Its **expression** might be prose, a formula, a table, a diagram, a demonstration or a combination. The **recipient** interprets the expression under particular conditions of preparation, access, help and effort, and may contribute to the explanation.

When an account uses a model, keep its level of abstraction separate from the recipient's ability to recover its assertions. An abstract model can be precisely expressed. Explaining a term or restoring a missing reference may reveal the same assertions without changing the answers the model admits. If the model itself leaves open a choice needed for the recipient's use, a further determination requires subject grounds; use B.5.MR to test a claimed refinement or abstraction. A missing derivation or operation may instead require new subject content.

When explaining a Method, distinguish the reusable way of working, an actual or stipulated performance and the material used. An analyst derives a group sum from the definition of the mean. An author choosing how to illustrate weighting needs a different operation. [Find when the two proposed rules disagree](https://fpf.tools/EXD.2:4.1). For [two groups that partition the population](https://fpf.tools/EXD.2:5), choose unequal sizes and unequal means. To teach the choice for another pair of rules, show how to work back from different answers to inputs that can occur together (EXD.2 §4.1).
These distinctions support concrete diagnoses:

| What changes | Example | Consequence for the explanation |
| --- | --- | --- |
| Question or purpose | Equal influence per group replaces equal weight per individual observation. | Use the corresponding calculation and label. Keep the result for the original question. |
| Subject account | The relation between a group mean, its count and its sum is missing. | Supply that relation and its mathematical basis. |
| Expression | The same claims about counts, means and sums are placed in a table. | Derive the required relation from each form with the same preparation and help. A claim that readers actually recover more needs evidence of their work with each form. |
| Assistance | A hint directs attention to the unit counted by the denominator. | When attributing the answer to the recipient, identify what help they received and what they supplied. |
| Required outcome | The task changes from following today’s calculation to doing a new one next week. | Use evidence from the required later condition, with the permitted assistance. Identify any consequential performance that remains unobserved. |

[FPF C.2.8](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28---extractablestructuralinformation--structure-this-reader-can-recover) relates a particular expression and the structure it contains to what an observer can recover under specified conditions. Try the recipient’s work. For each step they need to explain or choose, follow the dependence they must use back to the passage, mark or demonstration that conveys it. Check what they can infer there with their preparation, access, help, allowed operations and effort. Count another reading as a reconstruction if it gives the connection the task requires, including any required grounds. An assessment can identify which relations the recipient could recover under those conditions. An observed response can show which relations the reader expressed or used. When a response omits a relation, examine whether the task called for it and gave the reader an opportunity to show it. A reader may have reached the same warranted answer by a different route. A numerical comparison requires a justified scale and comparable conditions.

An expert and a novice may recover different connections from the same text with the same effort. Repetition may support access or retention without adding a new relation to the account. Familiar relations count when the task asks what is recoverable. For human recipients, include attention and memory when they affect the conditions or outcome at issue.

Formal computational epiplexity has a specified model and computational bound. Applying such a result to human understanding requires a justified correspondence. For a practical task under C.2.8, a qualitative account of the relations recoverable under the specified conditions can suffice. Describe an actual recovery when the response establishes it. Subject warrant, effort, retention, transfer, usefulness and agreement each require evidence for the particular claim.

## EXD.Reference:3 - Obtain and Carry the Subject Explanation

**What will let someone else reach the conclusion?** Work back from the recipient’s question to the definition, derivation, causal finding, method or grounds for advice that answer it. Recover the argument from the work and its sources. Keep the alternatives, conditions and limits that affect the answer. For a whole, distinguish a rule valid at each scale, a conclusion carried between a part and the whole, and a result that depends on how the parts work together. When using a less detailed model, establish which distinctions the reasoning still needs.

Now start where the recipient is. Look for a step they have already taken with comparable materials and help. For a first attempt, try the operations their preparation and access would allow and say which abilities you are assuming. Follow a plausible attempt up to the first point where the grounds would let you continue but the reader might stop or go another way. If you have their attempt, look for the distinction they used there. If several readings fit, try answering each. A single reply may serve them all. Where the replies would have to differ, check that point against the recipient’s work or ask them about it (EXD.4 §4.2).

What would let this reader take the step? They may only need a fact. If they have the facts but miss a connection, bring the relevant observations together and show how one changes what follows from the other. When the reader can make that comparison and needs to learn to spot it, let them try before you point it out. If they lack the means, teach the comparison or work through it with them. Follow their route back to the original question. A different route may already give them all the understanding they need.

**For a claim about an assembly**, trace the contribution from where it was established to the point the question concerns. Account for what changes along the way under the operating conditions in question. An observation at the second point can settle the question directly. For instance, an engineer has a bench test of a fuel pump, a subsystem of the aircraft’s engine. To check a minimum pressure at the engine inlet at take-off flow, the engineer can use an applicable inlet measurement. Alternatively, a lower bound on the installed pump’s outlet pressure minus an upper bound on the loss along the line at that flow can establish that the minimum is met. If the question asks for the pressure itself, check whether the available evidence gives it to the precision needed. Naming the fitted pump answers a stores clerk’s question about identity. Apply [the same question about the reach of evidence](https://fpf.tools/EXD.2:4.2) to [a valve test record](https://fpf.tools/EXD.2:5.1).

**For an aggregate**, check the request or governing rule for which units, if any, should have equal weight. For an arithmetic mean over a nonempty set, give each such unit one value. Divide their sum by their count. When people belong to several groups, settle what represents one person before combining the lists. If a person has the same value in every appearance, subtract each extra appearance from the count and its value from the sum. If all values coincide, that value settles the mean even when the amount of overlap is unknown. If the overlap is uncertain, try the possible matches under the counting rule. Bound the mean using sums and counts that can occur together. For a threshold question, check whether every possible mean gives the same answer, taking account of whether equality counts. A bound can settle a threshold decision while leaving the exact mean open.

For instance, the values for two people are 2 and 4. Six other people each have 8. The word *other* allows the analyst to pool the lists directly. The mean per person is `(6 + 48)/8 = 6.75`. Giving each group equal influence gives `(3 + 8)/2 = 5.5`. [EXD.2 §5](https://fpf.tools/EXD.2:5) shows how to choose figures that make the difference visible.

If a consequential connection lacks grounds, identify the missing premise, derivation or other subject contribution. A causal explanation requires suitable evidence about the cause. A recommendation needs the premises and conditions supporting it, including any alternatives material to its rationale. A mathematical step may follow from a definition or a derivation already available. Use a qualified existing result when it supplies the connection. Otherwise state the conditional answer or the limit and seek further subject work when the task warrants it.

**What must survive a shorter explanation?** Try reconstructing what could have happened from the shortened account. Does it invite combinations that were impossible or rule out a live alternative? Recover [what links the choices](https://fpf.tools/A.6.3.RT.OE:4.3) where the reader first needs that connection. When several histories remain possible, work out what follows on each and why. If the reader may learn more later, combine each possible report with the original notes and then with the [shortened notes](https://fpf.tools/B.5.WN:4.4). If readers must request a report, stop before they ask. What would lead them to choose that source? With the shorter notes, try choosing a source and using each reply it could give, including silence. Keep enough of the connection to choose in time where needed and recover the distinctions the later use calls for. To teach the choice, [show how to find a question](https://fpf.tools/EXD.3:4.1.1) that could settle the matter.

Consider [two decisions](https://fpf.tools/B.5.WN:5.5). I chose A first and B later. The options competed only once. On the other occasion the winner stood alone. Before [combining the comparisons](https://fpf.tools/B.5.WN:4.3), try each history. If they competed first, a fixed preference for A fits both choices. If they competed later, a preference for B does. Counting two contests would contradict the note and wrongly exclude a fixed strict ranking. To find which history fits, look for a record of which options were still open when I made either choice. A draft listing both can predate the loss of an option. To establish how I chose, seek evidence distinguishing a comparison of merits from simply taking the first item on the agenda.

**What would sustain a recurring difficulty?** The text shows what this version says. Establish which version reached readers, what they could recover with their knowledge and help, and what evidence bears on their actual use. To explain recurrence, trace how a choice was made and retained. An instruction may shape drafting, a reviewer may accept the result and the accepted text may guide another author. Establish which links operated. Use [C.39.QR:4.1](../FPF-Spec.md#c39qr41---recover-the-question-independently-of-the-proposed-answer) when the material could lead to an answer about a different subject.

**Explain a reusable choice before giving away the answer.** At each decision, hold fixed what the practitioner will know then. Vary what the author knew later. What choices and grounds remain valid throughout? A different recommendation in each case can hide a common course. When a distinction is necessary, trace it back to something the practitioner can establish in time. Explain how to establish it, what to do on each result and why. Where the difference will remain hidden, try an action available in one case. Follow the remaining work in every case they cannot yet tell apart. At each later choice, group the cases afresh by what the chooser can tell by then, including silence. Cases distinguished by the sender can look the same to a receiving service. If one satisfactory course will do, seek one continuation per group. Check these choices together. Carry the same earlier preparation through all the cases it must serve. Can each participant choose their part using only what they can tell in time, and will their actions work together? If someone must remain free to choose, show how they could still recognise and pursue each promised option from the same preparation (C.47 §4, EXD.3 §4.1.1). If that fails, trace the conflict back to an earlier choice and try another course (A.3.2.DE §4.1.1). If you cannot establish a common course, say what the practitioner cannot yet decide.

Write the argument so that it stands when the illustration is removed. If a working case supplied the only grounds for choosing inputs, assigning responsibilities or settling exceptions, recover those grounds and explain their reach. A short incident can raise the question. Use a longer demonstration where readers need help seeing a particular step. [FPF C.39.GA](../FPF-Spec.md#c39ga---restore-a-missing-general-argument) helps restore a missing general inference. Use C.39.WA when the account of the whole still needs to be built.

When revising a section, keep the inference or design choice the reader came to learn in view. An added case can teach a different decision even when both decisions belong to the same discipline and level of model abstraction. Use [EXD.6:4.2](#exd642---identify-the-smallest-material-change) to decide where that case belongs.

With the requested work in view, follow the explanation’s conclusion back to its premises and operations and then forward from them to the answer. At the first consequential gap, identify whether an input is absent, an operation unexplained, an inference unsupported or the connection to the question missing. Select any needed subject work accordingly. A change of expression alone cannot establish a missing premise.

Use F.19 when shaping the passage or an instruction the reader will receive on its own. A reader may understand every sentence and follow it successfully. Compare the work that this would accomplish with the work the chapter was meant to explain. If a ready-made choice has replaced the method for making that choice, recover the missing operation through the subject Method and put it where the reader needs to use it. If the subject and work match, repair only the assertion, reference or wording that obstructs understanding. Reread the changed passage with its immediate consequences.

For an account of a Method, use A.3.2.DE:4.1 to recover who or what acts on which input, what the operation yields and why it is justified. Use C.39:4.2–4.5 to develop a needed operation or connection, working back from the receiving result and forward through the proposed steps. For a language of Methods, E.8.ML:4.1–4.4 explains how independently useful results fit together and why the Methods have their stated boundaries. Carry the applicable contribution and its conditions into the explanation.

**How does a principle guide inquiry before the facts are known?** For a transdisciplinary explanation (L3), say which relation matters, how it changes the inference and what would reveal its presence or absence. In each discipline (L2), identify operations for establishing that relation. In a local practice (L1), find who can perform them and which records, instruments and checks are available. Show how to find or construct the part the author has left to the recipient. If the recipient must build the model, start with what the work must establish. Try to reach the conclusion from the material in hand. At the first step that needs more, vary a participant, observation or choice that the material leaves open. Where the conclusion or its grounds change, represent the difference. Give separate names to things that can vary independently and show which links the argument uses. For example, if agreement between two reports matters, try tracing both to a single observation. Draw a link from each report to the observation that supplied it. Check whether the reader could tell two observations from two copies of one by following those links. When the question concerns an application of a given formula or diagram, follow a value or link back to what supplied it and forward to its use. Try changing the correspondence while keeping the entries fixed. Would the same conclusion about the work still follow? Where two readings predict different entries, show how to check which is obtained. If both still fit, explain what each would warrant and which observation or convention is missing. If the recipient must also find the first question, [B.5.FM:4.2.1](https://fpf.tools/B.5.FM:4.2.1) shows how to try a conceptual scheme and revise it in light of what the inquiry uncovers.

Consider corroboration. What is each report evidence for, and how was it obtained? Trace each decisive assertion to its origin. If one error there could explain the agreement, that agreement cannot exclude the error. Two accounts from different disciplines may describe a single event. An archive editor traces a transcription to its exemplar. A field technician traces a displayed reading to its instrument and observation. Where the origin or correspondence cannot be established, retain that uncertainty in the conclusion.

A disciplinary method can be illustrated by a model of a recurring procedure at one site (L1) or by a model identifying one particular occurrence (L0). Explain the rule at the scope at which the reader will need it. A description of one occurrence can suffice for a question about what happened then. Performing the work and modeling it are different activities. Identify what the reader actually produced. B.5.MR:4.3 names the levels of model abstraction and refinement. For a claim of strict refinement, use B.5.MR:4.2. Show that the proposed model has at least one feasible completion and that every completion it admits, read under the agreed interpretation, satisfies the assertions of the earlier model. Identify an answer the earlier model admits that none of these completions can give.

**To design a revealing comparison**, [look for a case where the proposed rules give different answers](https://fpf.tools/EXD.2:4.1). Establish from the work or the stated assumptions what the inputs mean and whether they can occur together. Could you still justify that reading if you covered the answer you are testing? For probabilistic predictions compare the likelihoods the rules give the observation. Agreement on the answer can still leave different grounds or permissions for later decisions (§§4.2–4.3 of EXD.2).

For instance, a capacity limit and exclusive use agree whenever every request takes all the capacity. To distinguish them, look for two simultaneous demands small enough to fit together. With fixed demands throughout one interval, serving both at once requires their sum to fit within the available capacity. A server with two available cores can run two jobs needing one core each, if the scheduler permits sharing and both jobs can obtain their other resources at the same time. Exclusive use would require the second job to wait. Jobs needing both cores reveal no difference between the rules. Neither do exclusive bookings for a single room.

Use the method appropriate to a gap in the subject account. RMP.2:4.4 helps construct an investigation that could distinguish proposed answers. PSDA.14:4.2–4.4 helps justify a recommendation from its premises, alternatives and comparison, and PSDA.19 addresses conditions of the advising engagement. When a person needs to learn the relation, HCD.6, HCD.9 and HCD.10 guide representative tasks, feedback and assistance. Use A.6.3.NAR when a narrative expression helps connect supplied source relations.

For a research question, a puzzling observation may lead to competing explanations, criticism of those explanations against the available evidence before an experiment, and an initial report of what can already be established. An adequate source may already answer the question. If it remains open, weigh the evidence an attainable study could provide against the burden of obtaining it. Use RMP to qualify the question, select a strategy or a justified stopping point and revise the claims affected by the results.

Use the warranted subject account as the basis for the explanation. The six methods below address questions about the recipient, example, expression, dialogue, learning and comparison. Enter where the remaining task requires a contribution.

## EXD.Reference:4 - A worked exchange and its consequential returns

An analyst asks why the reviewer rejected 5.5, the average of two branch means. The report requires the mean across the eight individuals above. That tells us how to check the figure. To explain the reviewer’s decision we would also need evidence of what the reviewer checked and why. [EXD.1](#exd1---establish-and-revise-what-a-recipient-needs-explained) helps recover which question the analyst wants answered.

The analyst clarifies, “I want to check the figure. I can add and divide, but why do the branch counts matter?” From the definition of the arithmetic mean, recover each branch sum by multiplying the mean by the count. Help the analyst see what equal weighting would change (EXD.2). Add those sums and divide by the total count. The answer is `54/8 = 6.75`. If a table helps the analyst locate the values, use EXD.3 to place count, mean and sum together. A usable prose calculation can also explain the relation.

The analyst now says, “I want each branch to have equal influence regardless of its size.” Use EXD.4 to recognize the additional question and EXD.1 to distinguish its answer from the requirement for the official report. Equal branch weights give 5.5. Individual weights still give 6.75. The explanation can close with both answers and their weighting rules. If the question is which policy governs the report, the initial requirement still governs until its holder changes it.

If the target remains equal weight per individual, dividing the sum of the two branch means by two reveals a different problem. If the learner must find the mistake, let them try before you point it out, allowing time for any help due. To teach the step, explain why the numerator must include each branch’s total and the denominator all individuals. For an instructional task, use EXD.5 to examine the learner’s own explanation and give relevant feedback or a changed case as needed. In written guidance, show where to find the unit specified for the report and how to calculate the mean for each possible unit. If the instructions leave the unit open, who may choose it? A settled weighting rule can be applied directly.

Use EXD.6 to compare a proposed repair with the present explanation. Adding the missing relation among each group’s count, mean and sum changes the account. Rearranging those claims changes the form. Supplying a hint changes assistance. If the analyst can already use the distinction, the current explanation may suffice. The constructed case demonstrates the arithmetic and the design choices. Claims about human attention, learning or a population effect need evidence of those outcomes.

## EXD.Reference:5 - Why these Methods form a useful language

Use EXD.1 to establish what needs explaining, including when preparing an account for a recipient who is unavailable to respond. Use EXD.4 to interpret an actual contribution and determine whether the exchange needs a clarification, correction or close. These are different tasks and have distinct direct entries.

Use EXD.2 to show how an instance illustrates a claim and where that correspondence ends. Use EXD.3 to choose one adequate expression or coordinate complementary forms. With EXD.5, examine the recipient’s own explanation against the task criterion and guide correction or retry when appropriate. Use EXD.6 to compare possible changes with the value and burden for the intended use.

In devising an illustration you may find that the question is ambiguous. Drawing a diagram may lead you to a missing premise. A learner’s answer may change the exchange. Follow the consequence that matters. A comparison can identify a small change of expression or give grounds for keeping the current explanation.

Narrativization and Narrative Studies supplies ways to connect source reasoning, evidence about cognition and the craft of expression. Use the contributions that fit the explanation. A derivation can show how a result follows. A narrative can make a connection memorable. Its subject warrant and its effect on memory require evidence for each claim.

## EXD.Reference:6 - Assurance, limits and practical consequences

An explicit question, a needed connection and clear conditions of use can be enough to recognize a promising explanation. To justify a particular result, apply the criterion for that claim. Check the derivation for a mathematical inference, the recipient’s reconstruction for a claim about understanding, or the applicable premises for a recommendation. A claim about later independent performance requires evidence of that performer’s work after the relevant interval and with the support the claim permits.

A correct number, an approving response or a fluent paraphrase may leave the inference the recipient used uncertain. Look for the part of the answer that shows how they related the facts. A recipient may understand a recommendation and decline it. Preserve what they actually said or did and the help they received. Keep an observed response distinct from a stipulated example or an expected benefit.

Weigh the detail required against the recipient’s effort, guidance against the independent contribution sought, and the value of an optional question against its interruption. Allow time for any required check. Compare the smallest effective change with keeping the available explanation. Keep the existing explanation if it suffices and the gain would not justify a change.

The examples emphasize explicit relations and short exchanges. Tacit, affective, embodied or culturally situated understanding may call for other forms and criteria. Before judging the recipient’s capability, check which terms they knew and whether they could perceive and use the explanation with the help available to them. The human–AI profile explains what a system’s output can establish under the stated conditions.

According to the task, an explanation designer can return a warranted connection, an illustrative example, a usable form, an interpretation of a reply, guidance for a learner or a comparison of possible repairs. If the answer depends on an unestablished subject premise, a choice of policy or stronger evidence of learning, identify the subject work, applicable policy or authorized decision, or learning evidence that could answer the remaining question. Preserve the conclusion already supported.

## EXD.Reference:7 - Framework and subject suppliers

Use an adequate result from the relevant framework or subject practice directly. If an input is missing, the table identifies where to find the operation or evidence that could supply it. The six EXD methods handle the explanatory work.

| Supplying contribution | What it supplies here | Reconsider the affected use when |
| --- | --- | --- |
| C.2.8 | A relation between expressed structure and what a particular recipient can recover under stated conditions, used in this Reference, EXD.3 and EXD.6. | The recipient, recovery criterion, assistance or comparison conditions change. |
| C.37 and C.37.CF | Selection and comparison of representations for the same receiving action in EXD.3 and EXD.6. | A form changes the supplied content, available operations or effort. |
| A.2.9 | The communicative act, its participants and intended use, distinct from the resulting account and expression. | A claim relies on a changed act or an inference about a participant. |
| A.6.3.NAR | Selection and connection of source relations when narrative rendering serves the explanation. | The source relation, connective claim or narrative purpose changes. |
| A.3.2.DE:4.1, C.39:4.2–4.5 and E.8.ML:4.1–4.4 | Recovery of a Method's actions and reasons, construction of a missing operation or join, and explanation of the relations within a pattern language. | The proposed action, missing connection or reason for keeping Methods together changes. |
| F.0.2.MA, A.3.1.CC and F.0.2.RC | In the technical profile, use F.0.2.MA to reconstruct why each source contribution matters to the intended way of working and where the reader can obtain it, A.3.1.CC to compare a maintained claim with its basis and correct it when needed, and F.0.2.RC to check whether readers can recover the promised operation or independently construct it when that design is entrusted to them. | The source is unavailable or does not support the particular claim to be used. |
| C.11.CRC, C.11 and C.11.DUA | Compare an explanatory change with the existing account and weigh the attainable gain from another step against its burden. | The available explanation, proposed change, intended use or burden changes materially. |
| HCD.6:4.2–4.5, HCD.9:4.4–4.6, HCD.10:4.6–4.7 and HCD.19:4.1–4.5 | For human learning, construct representative tasks, offer feedback and another attempt when needed, choose assistance and evaluate the promised route through a learning material. | The required performance, preparation, help or claimed learning result changes. |
| PSDA.14:4.2–4.4 and PSDA.19 | Recommendation grounds and alternatives, together with the conditions of the advising engagement. | A relied-on premise, preference, alternative, resource or authority condition changes. |
| RMP.1, RMP.2:4.4 and RMP.8 | Qualify a research question, develop a way to distinguish proposed answers when needed and establish what evidence warrants retaining or revising a research claim. | The subject question, rival explanation, observations or intended use changes. |
| NSTD Framework Architectural Reference, [NSTD.3](https://fpf.tools/NSTD.3), NSTD.6 and NSTD.8 | Connect source reasoning, cognition and production craft. When a narrative serves the explanation, trace what the recipient can bring together across passages at each point of use. | The needed contribution, order of disclosure or narrative use changes. |

Reconsider the particular conclusion when its premise or evidence changes, when source access affects the proposed use or when a stronger result is requested. Keep independently supported and conditional conclusions within their established conditions.

For the external research sources and their roles, see the [Sources and Edition Notes](#explanation-design-principles-framework-sources-and-edition-notes).

## EXD.Reference:End


# Patterns

## EXD.1 - Establish and Revise What a Recipient Needs Explained

> **Status:** Stable


### EXD.1:1 - Problem frame

Use this method to establish what a recipient needs explained. The required connection, comparison or purpose may be unclear, or a later reply may change it. A teacher, technical specialist, adviser or service can use an existing request or exchange to establish the question.

Begin with what the recipient asks and what they need to do with the answer. If one explanation serves the plausible readings, use it. Where the answers need different grounds, look for the difference in the recipient’s work. Ask a focused question if it would help, or give conditional answers and say what would settle the choice. Return the question, the intended use and any subject input or operation still needed.

A request such as “Show how the total of these eight values gives their mean” can lead straight to the calculation. Seek clarification only when the answer could affect what needs explaining or how the recipient can use it.

### EXD.1:2 - Problem

“Why is this wrong?” can hide several questions. The recipient may have made a calculation error, used a different aggregation rule, questioned a premise or asked whether the result serves a decision. Answering the first interpretation that comes to mind can produce a valid account whose decisive relation is irrelevant to the recipient.

A course title, professional role or fluent acknowledgement may leave it unclear whether a recipient can use a particular relation. Examine the available evidence of preparation when that distinction matters to the explanation. A simple request for an already known result can be answered directly.

### EXD.1:3 - Forces

| Force | Practical tension |
| --- | --- |
| A quick answer and a consequential ambiguity | A short request may already be clear; a small clarification can also prevent a long explanation of the wrong question. |
| The subject and the recipient's purpose | The subject constrains which answers are warranted. The recipient's purpose selects which of those answers is useful. |
| Available knowledge and added burden | An existing attempt may reveal the relation a recipient used. Asking for a new demonstration takes effort and may be unnecessary for a simple request. |
| Continuity and revision | Earlier explanation can remain correct while a changed purpose makes another question current. |

### EXD.1:4 - Solution

#### EXD.1:4.1 - Recover the requested connection and its use

Start from the question as expressed in the available request, material or exchange. Identify what the answer should let the recipient infer, distinguish, predict, calculate or do. “What is the average across these people?” calls for a statistic. “I need a fair comparison of branches” identifies a purpose. Use any applicable weighting rule or identify what remains to be decided.

Read the assignment in the recipient’s terms. What are they to produce, and for which situations? Someone asked to design a procedure must decide matters that someone following the procedure can take as settled. Establish which choices belong to the recipient, what they may rely on and which changes the procedure must accommodate. If the assignment concerns one event, an explanation of that event can answer it in full.

**What could have prompted the question?** Follow the recipient’s work to the first step where the outcome might surprise them or leave them unable to continue. Apply their instructions to what they knew then, or try repeating a move that worked for them before. Compare the prediction with what they report. Keep it as a guess about their expectation until you can check it. What could they still do differently depending on the answer? Before suggesting an answer, try two readings yourself. Would explaining a departure from that expectation settle the question? Would justifying the next move do so? Check the readings against the recipient’s words or work.

When asked why something happened, first check that it did. If the question assumes a difference the evidence rules out, show what the comparison actually gives. If the evidence leaves the event in doubt, identify what would establish it. You can still explain what would follow under a stated assumption.

**Why this outcome?** Try changing the comparison. If the recipient expected a different outcome, follow the reasoning that led to that expectation. Where would the actual conditions change the result? For two actual outcomes, trace both histories. What differed in a way that could account for the divergence? Check the proposed connection against the evidence for each. If you could exchange the outcomes and give exactly the same explanation, you may have explained only what the cases share. Check the kind of reason sought too. The grounds that would justify a decision may differ from the reasons someone acted on.

**Would one explanation suffice?** On each reading, derive the answer and any reasons owed from the same explanation and what the recipient can use (§4.2). If all branches support the conclusion and the reasons owed, show why they cover the possibilities. If the reader needs a particular branch, show how to identify it in time or say what is still missing. Even when the action is the same, the grounds can differ. A branch report can count visits, distinct visitors or returns to the same service. Does the count exceed a threshold? If even the lowest possible count across the three readings exceeds it, we can answer without choosing a unit. To explain whom the service reached, the analyst may need to establish which visitors appear in more than one branch’s records.

Where explanations differ, trace each back to the step at which the recipient would need a different reason or operation. Use existing instructions or evidence of the recipient’s purpose. If noticing the difference is their task, check what would reveal it before you name it (§4.2). For evidence of independent recognition, look for their own work before that prompt. Leave the choice open in any new attempt. When a reply could help, ask briefly about the difference and see which readings the reply still permits ([EXD.4 §4.2](#exd442---interpret-the-recipients-contribution-in-context)). Use a clear reply or an interpretation the evidence supports. When the difference remains open, explain what follows on each reading.

For advice about learning a skill, does the recipient want to know what justifies the recommendation, what the adviser relied on or what evidence supports the expected gain? To explain a reported gain, first establish what the learner could do before and after practice under comparable conditions. For an average, should each individual or each group count equally? Comparing the two averages can suffice. If the task requires a policy choice, identify the rule still to be decided and who can set it.

#### EXD.1:4.2 - Locate usable preparation at the needed grain

Look for the step the recipient needs in the [subject argument](#exdreference3---obtain-and-carry-the-subject-explanation). What do their questions, workings or objections show about that step? In advising, explaining a disputed premise can already answer the request. To find what preparation would suffice, start from the material they have and work out the step using only the operations you assume or teach. If it depends on an uncertain skill, try giving the missing operation or a route that uses what they already know. If their actual command of the skill still affects what to offer, use their work or ask for a small inference. Could the same reply be copied or obtained another way? If so, look for the step in their working or vary an input on which the two routes depend differently.

Before asking, check what your question would supply. “What total does a group of six with mean eight contribute?” lets the learner show how to recover a sum. It has already selected the sum as something worth finding. To see whether the learner thinks of using sums, preserve an attempt with the usual materials before suggesting the operation ([EXD.5 §4.2](#exd542---give-a-focused-prompt-and-preserve-the-first-response)). If you showed the multiplication first, establish what the learner still had to supply.

**When no reply is needed or available**, work from the intended audience, the task and any earlier contributions. State assumptions that matter. If the reader needs to choose between conditional answers, derive the condition for the choice from the material available by then. Show where to look and how to decide. If different choices are required in situations that agree on all that material, give what holds either way and identify the fact or decision still needed. Make the fuller account accessible where a short one leaves out a connection the reader needs.

#### EXD.1:4.3 - Form the question that the subject can answer

State what the recipient needs to understand or use and what the explainer must establish for that purpose. If the reader must construct the explanation, identify which objects, relations and boundaries they must choose and which the commission settles. For example, to explain an equal-per-person rule from group means and counts, show how the count turns each mean back into the total for that group (§5). A reader asked to design a comparison for a reporting purpose must first choose and justify the unit and weighting from that purpose and the available records. For the first task supply the weighting in time. For the second leave the choice open. Teach the designer to trace whose interests the report should represent and compare what happens to each party’s influence if a branch grows or splits. Check which unit the records actually count. Where the purpose leaves a policy choice open, give the conditional results or obtain a decision from whoever is entitled to make it if one is due. [Obtain and Carry the Subject Explanation](#exdreference3---obtain-and-carry-the-subject-explanation) gives the route to the grounds for either use.

If the subject basis is incomplete, identify what the requested explanation depends on. A causal claim needs evidence of the proposed connection, a recommendation its decisive premises, and a mathematical step its definition or derivation. Use an existing qualified result where it answers the question. Otherwise give a conditional answer or state the limit. Further inquiry can supply a missing result when feasible and worth the effort.

#### EXD.1:4.4 - Revise when a contribution changes the target

Check first whether you misread the original request. A correction can restore the question the recipient meant all along. What does the new contribution change for the explanation or your account of the exchange? Under the same question, a premise may be challenged, an error may come to light or the explanation may already suffice. A change of purpose can call for a different question. If a condition changes, check what still follows and on what grounds.

Distinguish a question the recipient is free to ask from a result already owed to someone else. Establish what the new question would help the recipient do. Answer it where it falls within the undertaking or you have the expertise, permission and time to offer that additional help. Otherwise explain the limit or how the question can be taken up. Preserve the result still owed. When the purpose is open to the recipient or its holder changes it, use the revised question and retain the earlier answer within its conditions. For an error under the same target, explain the affected inference. For a disputed premise, establish what the evidence supports or state the limit. In dialogue, use [EXD.4](#exd4---co-construct-and-repair-an-explanation-in-dialogue) to interpret the recipient’s contribution and decide whether a further response is needed.

Finish when the question and its conditions are clear enough for the requested use, or identify the precise ambiguity or missing contribution that the available evidence cannot settle and where that contribution could come from. Record it in a separate form only if the work needs one.

### EXD.1:5 - Archetypal Grounding

**What puzzles the learner?** The same calculation can prompt a question about the rule, its application or the success of an earlier calculation.

An analyst learning to prepare a report asks, “Why is my average wrong?” The task calls for the mean across all eight people. Group A contains 2 and 4, and group B six values of 8. The analyst can add and divide and has written `(3 + 8)/2 = 5.5`.

The instructions tell us what to calculate. Does the analyst want to challenge the rule or apply it? Ask, “What were you trying to give equal weight to?” A reply of “Each branch. Why should larger branches count for more?” calls for the purpose of the report. If the aim is to give each person the same influence, a branch with three times as many people must have three times the weight. If that aim is disputed, who set it and why? Suppose instead the analyst replies, “Each person. I don’t see why I need the group sizes.”

Sharing a group’s total equally gives each person the group mean. To recover the total, multiply the mean by the number of people in that group. The sums are `2 × 3 = 6` and `6 × 8 = 48`. Dividing the combined sum by the combined count gives `(6 + 48)/(2 + 6) = 6.75`. Averaging the two means gives each group half the influence. Here two of the eight people account for only a quarter of the total weight in the required mean.

**“Why did the same shortcut work last time?”** First establish whether the shortcut gave the required answer then. Check the earlier figures and task. For the same task with two equally large groups, the common size cancels from both parts of the fraction. With four people per group and means 3 and 8, `(4 × 3 + 4 × 8)/(4 + 4) = (3 + 8)/2`. Equal means would also have made the two answers coincide. The new figures alone cannot tell us which explanation, if either, fits that earlier report.

**A new purpose.** The analyst now says, “For my report, I want each branch to count equally, regardless of how many people it has.” The request selects another rule for the question now being asked. The explainer can calculate its result immediately.

Under the revised rule, `(3 + 8)/2 = 5.5` is the mean of the two equally weighted branch means. The answer 6.75 still applies to the individuals. These labels and conditions finish an explanation of the two figures. For a report commissioned to give the individual mean, use 6.75 unless the authorized holder changes that requirement. If the report’s purpose was entrusted to the analyst, the new choice can settle it.

The question about weighting already points to a choice of unit. To find out whether the analyst would have thought of checking the weights, look for evidence in the work before the prompt. This constructed exchange illustrates how to choose an explanation. To assess learning, compare what the analyst could do before and after it under comparable conditions.

**A different reason.** An adviser has explained why an assignment fits Mira’s demonstrated strengths and available protected time. If Mira asks why it would teach a missing capability, explain the expected learning on its own grounds or state what remains unknown. Evidence of present strengths may already justify the original answer. If Mira understands the advice and prefers a course’s social setting, her reply establishes a preference relevant to the advice.

### EXD.1:6 - Bias-Annotation

Expert familiarity may make one interpretation look inevitable. Check the requested use and a materially different question where one is plausible. A prepared question bank can prompt alternatives. When interacting with recipients, leave room for their own question and reason.

The instructional case makes a correct answer easy to compute. In technical or advisory work, disagreement about the basis can remain unresolved even after the question is clear.

### EXD.1:7 - Conformance Checklist

Recognize a question-setting task when an ambiguity, changed purpose or relevant prerequisite matters. Use a sufficiently stated question directly.

To assess the question and the grounds for interpreting it, check the applicable points below.

- What does the recipient want to understand, and for what use?
- If a comparison matters, what are they comparing? What establishes the difference to be explained?
- What shows which step the recipient could take with the help available? Which assumptions about their preparation remain?
- What does the new contribution change? Under the same question, revise the premise, help or interpretation where warranted. A reply may confirm that the explanation suffices. If the question changes, what is still owed and who can change it?
- Is the relation to explain clear enough to select the subject account? Where conditions would change the answer, can the reader tell which apply if a choice is required? Identify any remaining ambiguity or missing grounds and, where possible, how to resolve the question.

These checks concern the question and its use. Retention and transfer need their corresponding evidence.

### EXD.1:8 - Common Anti-Patterns and How to Avoid Them

| Failure visible in use | Repair |
| --- | --- |
| Repeating an earlier correction after the recipient changes the question | Find which premise, purpose or comparison has changed. Check who can change the undertaking and what you may answer (§4.4). Consider what this recipient could infer from your reply and other available information (CONF.1 §4.3). Within those limits, explain what changes and preserve any result still due (§5). |
| Taking “I understand” or a qualification as evidence of the needed inference | Derive the inference from the preparation and help assumed (§4.2). If the recipient’s ability still matters, use their work or seek a step that distinguishes the methods at issue. Check what help the recipient had. |
| Treating an elicited list as a complete account of a recipient’s need | Consider what the explanation must support. Use available evidence of the recipient’s purpose and invite other contributions if clarification is needed. |
| Reopening a clear request with an elaborate interview | Use the sufficient question and return to clarification only when a consequential uncertainty appears. |

### EXD.1:9 - Consequences

The question identifies the connection an explanation should address. A changed purpose may call for another account, while the earlier account remains valid within its original conditions. A finding about the change can be the complete result.

Clarifying the question takes attention and can reveal a source gap or a choice outside the explainer’s authority. State that limit and retain independently supported or conditional answers.

### EXD.1:10 - Architectural Rationale

Use EXD.1 to establish the question before preparing a text or to interpret a changed request during an exchange. EXD.4 interprets an actual contribution and can guide the size and content of the next reply, feedback or repair. It can also establish why an earlier exchange ended.

The purpose selects a relevant question. Arithmetic establishes the result under a specified weighting rule. Evidence about what the recipient supplied and what help they received establishes the scope of an independent-use claim. These distinctions determine which part of a proposed explanation, if any, needs to change.

### EXD.1:11 - SoTA-Echoing

[Liao et al., 2021, §§3.4–3.5](https://arxiv.org/pdf/2104.03483) elicit questions about a task and use the intentions behind them to choose which explanations to provide. In §4.1 try the same wording with two purposes. Which explanation would change?

[Schmude et al., 2025, §§3.2–3.4](https://doi.org/10.1016/j.ijhcs.2024.103380) let 24 participants ask their own questions before offering a shortened question bank in a study of two algorithmic decision scenarios. The interviewer could ask what prompted a question. Use a bank to suggest possibilities. Leave room for concerns outside it. The completeness of the list and any general gain in comprehension remain open.

[Galbraith and Khalifa, 2026, §§2 and 5](https://link.springer.com/article/10.1007/s11098-025-02477-8) relate understanding to grasping a correct and complete answer to a question. They leave some epistemic conditions open. Use the question to identify what needs explaining. Seek grounds for the answer in the subject itself.

For a why-question, [van Fraassen, 1980, pp. 141–145](https://home.csulb.edu/~cwallis/382/readings/690/vanfrassen.pragmatic.marked.pdf#page=55) distinguishes the topic, alternatives and kind of reason sought. [Yu et al., 2023](https://aclanthology.org/2023.acl-long.583/) document and correct false presuppositions in questions. In §4.1 check what the question takes for granted before seeking a cause.

[Miller, 2020 preprint, §1](https://arxiv.org/pdf/1811.03163#page=2) distinguishes comparison with a hypothetical alternative from comparison with another actual outcome in causal explanation. An account of the shortcut’s earlier success (§5) needs evidence from that occasion. In an experiment on AI assistance, [Buçinca et al., 2025](https://kgajos.seas.harvard.edu/papers/bucinca2025contrastive.pdf#page=6) tried both predicting a human choice and using a participant’s initial choice. A prediction can help you prepare an explanation. To say what this recipient chose, look for evidence from their own attempt.

“What were you trying to give equal weight to?” directs attention to the difference between the rules in §5. “Why is my average wrong?” leaves that difference open. For a comparison of time taken, use timings from comparable exchanges or obtain them if the difference matters. For first responses allow for what the first question may reveal about the second. Reconsider the proposed questions if they leave out a distinction that changes what the recipient needs.

### EXD.1:12 - Relations

Use [EXD.4](#exd4---co-construct-and-repair-an-explanation-in-dialogue) for a recipient’s actual contribution to an exchange. [The supplied-account entry](#exdreference3---obtain-and-carry-the-subject-explanation) helps establish the subject relations and conditions the answer depends on.

[FPF A.2.9](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a29--uspeechact--communicative-work-and-its-intended-use) helps identify the communicative act and intended use where that distinction matters. [FPF C.2.8](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28---extractablestructuralinformation--structure-this-reader-can-recover) helps establish what a particular observer can recover from an expressed account under specified conditions. Identify the purpose from the task or the recipient’s grounds for seeking the explanation.

### EXD.1:End

## EXD.2 - Build and Bound an Explanatory Example

> **Status:** Stable


### EXD.2:1 - Problem frame

Use this method when a particular instance could help a recipient see how a principle, definition or claim applies. A calculation, comparison, analogy or counterexample can expose a connection that the general statement leaves hard to use. The task may be to assess an existing example or to construct one.

Name the relation the instance must show. Establish what the inputs mean independently of the answer under examination. When a competing rule matters, find out whether the rules could lead to different conclusions and under what conditions. Return the worked correspondence and its conditions, or identify what the available example leaves undetermined.

From what the recipient can start with, follow the direct explanation through the step they need. If they must recognise when to take it, show what in their work calls for it. Stop there if this suffices. Use a contrast when it helps locate that point. Establish separately what a calculation, observation or counterexample in the passage warrants ([E.7 §4.1](https://fpf.tools/E.7:4.1)).

### EXD.2:2 - Problem

An attractive example can make a statement memorable while hiding why it applies. A recipient may copy the numbers or surface features, infer a rule from one convenient success, or carry an analogy beyond its justified correspondence.

Show how the instance relates to the claim and, where a plausible alternative would change the use, which feature distinguishes them. A correct final number can be shared by two rules. Inspect the operation that produced it when that distinction matters.

### EXD.2:3 - Forces

| Force | Practical tension |
| --- | --- |
| Simplicity and discrimination | Easy values reduce calculation burden but may make different rules produce the same number. |
| Familiarity and correspondence | A familiar setting can support the mapping or draw attention to irrelevant similarities. |
| Guidance and independent contribution | A worked relation may supply the whole answer. A learner’s own attempt can show what help is needed or what they can already do under the available conditions. |
| A useful boundary and excess detail | One changed condition can expose the limit, while an exhaustive catalogue can obscure the first connection. |

### EXD.2:4 - Solution

#### EXD.2:4.1 - Select the relation and a discriminating instance

Use [EXD.1](#exd1---establish-and-revise-what-a-recipient-needs-explained) if the current question needs clarification. For a definition, derivation, causal account or recommendation premise, see the [supplied-account entry](#exdreference3---obtain-and-carry-the-subject-explanation). Use the available subject basis directly when sufficient.

Start with a difficulty evident in the reader’s work or trace the argument to a step that calls for a comparison or operation the reader has yet to learn. If another reading could matter, stop just before that step. Try using the most readily available grouping, comparison or operation in the reader’s stated preparation. Which shortcut might seem to work here? Look for a rule that could give the same answer for a different reason. To say which reading the recipient actually used, look for evidence in their work.

Put both rules on the same inputs. Establish what each input stands for from the work, its records or the assumptions of a constructed case. If you can justify an interpretation only by the answer you expect, keep the alternatives open and find what else could settle it.

For a yes-or-no judgement, combine the conditions for a yes under one rule with those for a no under the other. Try the converse. For a quantity, express the difference in terms of what the practitioner can vary. Find what makes it vanish. Choose a feasible combination outside those conditions if there is one (§5).

**Which change reveals the dependence?** Start where the answers agree. Look for a change that leaves one answer fixed and alters the other. What can you vary while preserving the grounds for the first answer? Try the reverse. If both answers change, compare the results and how each was obtained. Where possible, vary one factor at a time. If the answers agree throughout the allowed range, check whether the grounds or intermediate choices still differ ([EXD.3 §5](https://fpf.tools/EXD.3:5)).

**What if the facts are incomplete?** Keep the evidence fixed. Work forward from the observations or back from how the record was made. Fill one gap at a time, carrying the consequences into the other gaps. If they conflict, try a different filling before blaming the evidence. If the evidence is inconsistent, settle the conflict or state the limit. For a decision the reader already faces, look for another compatible case that changes the answer. A bound or an argument covering the whole range may settle the decision without giving the exact value.

To show when another fact matters, look for two questions about the same range. For a threshold you are free to choose, try one that some values meet and others miss. Compare it with one that all meet, where such thresholds exist. What further evidence would settle the first question (§5)?

If you draw on an actual occurrence, say what the observations establish. For a constructed situation, give the assumptions and derive what follows. A reader can find the same inference easier to follow in either setting.

Which step should the reader be able to recognise or perform elsewhere? Select a contrast that makes it visible. If devising one uncovers a missing condition, repair the general account or state the limit. If the direct explanation already suffices, stop.

#### EXD.2:4.2 - Work the correspondence, not only the answer

**Which part of the reasoning needs a demonstration?** Start with the question a reader familiar with the field could ask. Show how to obtain a consequential fact before using it. If the recipient must discover a relation, leave that choice open in the exercise and teach the way to find it in the explanation.

Take the result of the step and work back to what produced it. In the case, find what can serve the same purpose and try the operation on it. If two objects seem to fit, follow each through the next use. Show the correspondence you can justify. Show why each inference follows. Distinguish what the practitioner does in the case from what the explainer did in choosing it. If the reader must learn to design such a contrast, show how to find the conditions that make it work (§§4.1, 5).

**How could the reader find that connection?** Show what would prompt the search before the connection was known. Take a condition the conclusion relies on. Try to explain the available observations with that condition missing. Trace the difference to something the reader could inspect or ask about. Follow it through the operations of the field. For corroboration, [trace each apparent confirmation to its source](https://fpf.tools/E.7:4.1). Could one error have reached both? What would still be warranted? To check the disputed claim, seek evidence independent of that step (§5.1).

To establish what a task leaves for the learner to recognise, follow its clues up to the decision. Could the learner succeed by repeating a supplied move? For evidence of actual recognition use earlier work under suitable conditions or offer an unfamiliar decision before naming the relation. To design a probe of when to check, include work that can be settled without that check. Avoid signalling the occasion by the wording or sequence of tasks. Check what the reader noticed, traced and used, including the possibility of error even if the grounds are independent (§5.1).

**Whose result can I use?** Establish which object a rule covers, which object the evidence identifies and what would justify carrying the result between them. Put the object and its role together in the inference. When the evidence concerns a different object and the rule permits no substitution, seek evidence about the required one. If the question only asks which object the record identifies, that identification can suffice (§5.1).

For a calculation, name the units and what each numerator or denominator counts. For a causal example, separate the observations and the inferred mechanism. For an analogy, identify the relation that carries over and a consequential condition or difference that limits it. Two things can look alike while the relation needed for this inference differs.

When the task turns on what a recipient can supply, use any adequate initial answer with its assistance conditions. For a new diagnostic attempt, ask for a small mapping before supplying the step to be assessed. Then offer guidance where needed. When the purpose is to explain the relation to a beginner, showing the worked relation first may be appropriate.

#### EXD.2:4.3 - Vary the condition that matters

When the reader needs another case, use §4.1 to find the distinction it should reveal. What should stay the same, what should change and why?

When two rules agree, ask whether the inputs give the rules the same grounds for that answer or only the same result. Can one factor mask the effect of another? If so, remove the masking condition and try again (§5).

Use [EXD.5](#exd5---guide-a-recipients-own-explanation) when the learner’s own account, guidance or correction is the teaching task. Use [EXD.4](#exd4---co-construct-and-repair-an-explanation-in-dialogue) to establish what a reply shows and whether the question, a premise or the next explanatory contribution needs to change.

When the promised explanation covers several kinds of ground or use, establish which grounds serve each use. Carry a shared argument across those uses where it holds. If the recipient needs a joint conclusion, explain how the contributions support it together. Separate conclusions may each have sufficient grounds of their own. A mathematical derivation, a conditional causal account and advice under competing preferences each require their own grounds. Use an ordinary case or a revealing contrast where it helps the reader recover a required distinction. A sufficient direct argument can finish the explanation. For human learning across a family of regularities, HCD.6.1:4.2.2 guides the selection of qualified encounters, contextual variation and focused returns. The learner can recognize members of the family without articulating one verbal rule for them all.

A worked instance can reveal a missing condition or suggest a wider explanation. Establish the basis for generalization. It may follow from a definition or argument, have observational support or remain a proposal. Bring that result and its conditions into the explanation. Keep the particular instance’s evidential scope clear.

#### EXD.2:4.4 - Bound the example and stop at its useful result

State the relation the example preserves and where the correspondence ends. What does each rule take as its unit? A change of unit can change the question even when the data and the answer stay the same (§5).

Check the range of the argument and the job of each example. A derivation can establish the result for every admissible grouping while one worked case helps the reader recognize when it applies. If the explanation promises to teach the selection of units or treatment of shared cases, give the reader the grounds and an opportunity to make that choice. When a choice is already settled for the specified use, explain how to apply it.

Continue a worked case when its earlier result or conditions help explain the next relation. Identify what the case contributes at each use. Change or end the case if it hides a consequential alternative, condition or kind of application. An explanation can remain connected through its question and reasoning while its examples change. Changing a number in the same story can test a calculation without testing the wider range of a claimed Method.

Where does the explanation establish the relation, its grounds and the conditions that could change its use? What does the illustration help this recipient understand? To tell what the recipient actually understood, examine their contribution and the help they had. Recalling the story or returning the right number can leave their reasoning open.

### EXD.2:5 - Archetypal Grounding

**Why these figures?** An analyst can average a list but doubts that the unit of weighting matters. Apply §4.1. Take two nonempty groups partitioning the population. Let their means be $a,b$ and the first group’s share of people be $p$. From the definition of the mean, the pooled figure is $pa+(1-p)b$. Giving each group half the weight changes it by $(1/2-p)(a-b)$. Choose groups with **both unequal counts and unequal means**. [Change the proposed weight](https://fpf.tools/EXD.5:5) to design another contrast.

For the analyst, the key step is to recover each sum by multiplying the exact group mean by the count (§4.2). The question asks for the mean across eight distinct people. Each belongs to exactly one group.

| Group | Count | Mean | Reconstructed sum |
| --- | ---: | ---: | ---: |
| A: values 2 and 4 | 2 | 3 | 2 × 3 = 6 |
| B: six values of 8 | 6 | 8 | 6 × 8 = 48 |
| Combined individuals | 8 | 6.75 | 54 |

For each group, count multiplied by mean gives its sum. The sums add to 54 and the counts to eight, so the mean across individuals is 6.75. Assigning equal weights to the two branches instead gives `(3 + 8)/2 = 5.5`.

Vary one condition at a time (§4.3). First reduce B to two values of 8. Each branch contains two observations. The combined sum is 22, the count is four and the mean is 5.5. Here equal group influence gives equal individual influence, so the shortcut agrees. A teaching task may ask the learner to explain that correspondence.

Return to the original counts and give both groups mean 3. Both summaries equal 3 because the weighted terms share the same mean. Equal results for this data do not establish that the weighting rules are identical or that unequal counts always give different answers.

For more groups, divide the sum of the reconstructed sums by the total count, provided the groups still partition the population. Compare with the unweighted mean of the group means. Different contributions can cancel. If the groups overlap, establish which value to count for each person. Sum those values and divide by the number of distinct people, or use other sufficient figures. When each person has the same value at every appearance, we can remove all but one appearance per person and subtract the corresponding contributions (§4.4).

**When is a bound enough?** To design this contrast, allow a repeated entry whose value differs from the mean of all entries. Removing the duplicate then changes the mean. Ask what the recipient can report from two lists, one containing 0 and 12 and the other containing 12 and 12. Each list has one entry per person. If anyone appears on both lists, their value is the same on each. The mean of the four entries is 9. For a mean per distinct person, only a person with value 12 could be on both lists. If the lists are disjoint, the answer is 9. If one person occurs on both, the sum after removing the duplicate is 24 for three people, giving 8. These exhaust the possible overlaps. Choose one threshold both answers meet and another between them. A mean of at least 8 is certain. Deciding whether it exceeds 8.5 requires another fact. Confirmation of overlap would suffice without identifying anyone by name. Use this contrast if the analyst needs to decide whether to seek further records before answering a threshold question.

In the first contrast we varied the inputs to make two rules disagree. In the second we varied the question until the remaining uncertainty mattered (§4.1). Which choice did the learner make? Look at their work and the help they received.

If you need to show how fidelity to a source and the ability to use a guide on its own can come apart, start with one correct entry. A manual gives a batch price of 30 for twelve parts, and the guide shows `30/12 = 2.50` per part. In one version remove the count and give only the documented batch price. From that price alone, a batch of ten and a batch of twelve are both possible. Dividing 30 by the two counts gives different prices per part. In another, keep the count but replace the documented price with 36. The reader can follow `36/12 = 3`, using a false premise. The first guide needs the missing count, the second the documented price. These variations let the explainer show which correction serves which purpose.

#### EXD.2:5.1 - Keep the explanatory Method visible across different subject grounds

In the averaging example, the explainer chooses conditions that distinguish two rules, works the correspondence and varies an important condition. The mathematical definition supplies the answer criterion. Use another subject when the audience needs to recognize the same choice under different kinds of evidence. The next cases show how the choice of contrast depends on the ground for the answer.

**Where did the agreement come from (§4.2)?** Two transcriptions give the same spelling of a surname. Which spelling appears in the letter? An archivist traces the second transcription to the first. An error there could reach both. The archivist can report their agreement. To establish the spelling in the letter, inspect the original or seek independent evidence of its wording.

Can the analyst recognise that dependence elsewhere? For transfer after the transcription example, give the analyst just the task below. To assess independent recognition, offer the task before the example or any cue about dependence. Check whether earlier tasks already suggested that comparison (§4.2). “Two visitor guides agree on a museum’s afternoon hours. What would you check before directing a visitor there?” In the answer, look for the entrance and date each listing covers and how the guide obtained its information. One guide might copy the other. Each might have checked separately. Even independent checks can be mistaken.

**Which object passed (§4.2)?** “The signed sheet records that valve V17 passed the seat-leak test. The *valve tested* field makes V17 the **subject of that result**. We installed V28, and our release rule requires the installed valve to have passed. I therefore need an applicable result for V28.” For a question confined to the serial number, give the number.

Suppose both pumps need power throughout the interval and share their only supply. Why can’t the second keep pumping when that supply fails? Trace the two feeds on a sketch to help the reader see the common dependence. Now give the second pump a supply that survives that failure. This removes one cause of loss. To check whether it can keep pumping, follow the flow from intake to outlet and the controls that start or stop it. Check the supply and required operating conditions on the installation. For instance, one shared shutoff could still stop both pumps.

Suppose a software revision is followed by fewer recorded failures while traffic and logging also change. One explanation is that the revision prevented failures. Fewer opportunities for failure or less complete recording could also account for the lower count. The given evidence establishes the fall in recorded failures and leaves its cause open. Use an adequate existing comparison or further subject inquiry if a causal answer is needed and the work is justified. The contrast illustrates which connection the explanation would have to establish.

In the technical and advisory profile, the recommendation assumes the protected time the coordination assignment requires. Withdrawing that time defeats this premise unless equivalent time is available. A recipient who understands the rationale and prefers a course’s social setting has supplied a different preference. Its effect on the recommendation or choice depends on the decision criteria and other grounds. Explain the change that actually follows.

The examples illustrate the same design operation across different grounds. In each, the explainer selects a consequential correspondence, works its implications and states the scope of the result. The numerical answer, causal limit and recommendation therefore play different roles. Their stipulated outcomes do not measure learning or effectiveness.

### EXD.2:6 - Bias-Annotation

Expert familiarity can hide an intermediate relation a recipient needs. Check the mapping at the level of the actual task. A familiar story can also suggest a cause or norm the subject account does not support. Explain the correspondence that has grounds.

### EXD.2:7 - Conformance Checklist

Recognition asks whether a particular instance or comparison can make the needed connection usable.

For any explanation, check what warrants the claim and under which conditions. In each demonstration check the subject grounds, the correspondence and the result. What does the example make easier to follow? A proof, observation or counterexample in the same passage may also supply grounds. What does each establish?

For a method the reader must use elsewhere, set aside the illustrations, including their questions, hints and worked answers. Derive the choice and its limits from the general account and the stated prerequisites. If one way stalls, check the other available ways. A fact all of them need and none supplies can settle the issue (§5, batch price). Make the grounds and the assumptions they need available in that account. An argument for an arbitrary member can cover a class even when introduced through a particular case.

When interpreting a response, identify which choices the author supplied and which the recipient made. Account for other help. A correct number reached by an inapplicable rule can reveal a gap in the explanation or the recipient's inference.

### EXD.2:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Using only instances where a plausible shortcut gives the right answer | Explain why the intended rule applies. To show a difference, find what makes the answers coincide and try an allowed change that would make them differ (§4.1). For the two groups in §5, both their sizes and their means must differ. If the answers always agree, compare the grounds or the choices the reader had to make. |
| Treating one correct number as evidence of the correct relation | Look for the mapping in the answer or its working. If the available work leaves the rule uncertain, report that limit. If the distinction matters, try a familiar shortcut on the same inputs. When it fits, look for a permitted change that makes the two rules disagree (§4.1). Use it if a further comparison can help. |
| Asking for an independent explanation when the task omits a required input | Check what follows from all the material the recipient may use. If a missing fact is essential, supply it or show where to find it, leaving the inference to the recipient. Give a worked correspondence when teaching it. If the recipient then uses it, interpret the response with that help. |
| Extending an analogy through surface resemblance | State the supported relation and the consequential non-correspondence. |

### EXD.2:9 - Consequences

A worked example can show how the claim applies and, when relevant, where a plausible alternative diverges. Consider the effort of preparing and using additional examples. A different recipient or a broader subject may need another form or condition of support.

### EXD.2:10 - Architectural Rationale

An instance and its bounded correspondence can be a complete design result. Use representation work to express that correspondence when needed. In a learning task, the recipient can try using it. If difficulty is observed, check what the evidence establishes about the subject account, its expression, the support and the recipient's contribution. A cause can remain open.

### EXD.2:11 - SoTA-Echoing

[Hsinmei Liao, 2023](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2023.1241873/full) compared mapping a probability principle to a worked example with mapping two worked examples. In free mapping, students made more comparisons of relations when matching the complex principle to an example than when matching two examples of that principle. For the simple principle the counts were similar. Gains in conceptual and structural knowledge were broadly similar, with differences depending on complexity. All groups tried free mapping before guided mapping. The comparison cannot isolate the effect of adding guidance. In §4.2 we use a first attempt to see which connections a learner makes on a supplied pair. To see who would choose the pair, [start earlier](https://fpf.tools/B.5.WN:4.3).

When a person needs to learn the reasoning, use representative tasks from Human Capability Development and vary the conditions that affect the inference. [Fiorella, 2023](https://link.springer.com/article/10.1007/s10648-023-09769-7) distinguishes the contributions and guidance needs of generated explanations, visualizations and enactments.

When the reader needs to construct a comparison, show how to derive it (§4.1). The [weighting example](https://fpf.tools/EXD.2:5) uses the definition of the mean. Revise the construction if a needed application exposes a different plausible rule, a missing component or an unsupported analogy.

### EXD.2:12 - Relations

Use [EXD.1](#exd1---establish-and-revise-what-a-recipient-needs-explained) to clarify the target question where needed, and [EXD.3](#exd3---coordinate-the-expression-of-an-explanation) to express the worked correspondence. Use [EXD.5](#exd5---guide-a-recipients-own-explanation) to interpret a learner’s own explanation, including any guidance used, or to guide a further attempt when the learning task needs one. Use [EXD.6](#exd6---compare-explanations-for-the-recipients-use-and-decide-whether-a-repair-is-worthwhile) to assess a possible change or an already adequate example.

See the [instructional profile](#exdprofiles1---instructional-explanation) when the example is used for a learning task, feedback or assistance. The [supplied-account entry](#exdreference3---obtain-and-carry-the-subject-explanation) addresses the grounds for the subject connection.

### EXD.2:End

## EXD.3 - Coordinate the Expression of an Explanation

> **Status:** Stable


### EXD.3:1 - Problem frame

Use this pattern to express a supported connection in a form the intended recipient can follow, to coordinate several representations, or to examine how an existing expression presents the connection. The available medium may be words, notation, a diagram, a demonstration or a combination. For a new account or a rewrite, [choose how the reader can reason](#exd3411---choose-how-the-reader-can-reason-before-writing) before settling on the form.

Select the relation the recipient needs and examine what each representation contributes. When preparing an explanation, make the correspondences clear at the point of use. When assessing an existing explanation, identify which correspondences it makes available. One form may already be sufficient. For a proposed or existing arrangement, identify the conditions under which its relations are accessible and any consequential loss.

If an expression exposes a missing premise or derivation, establish that subject contribution where the claim depends on it. State what the existing grounds support while the premise remains open.

### EXD.3:2 - Problem

Working across representations can take time. A formula and table may use different labels, a diagram may omit a condition, or the reader may have to reconstruct an unstated correspondence. Shortening the account can remove the condition that makes its conclusion true.

Judge an expression by whether the recipient can recover the selected relation and its subject meaning under the intended conditions. Brevity, visual layout and interaction can contribute when they serve that use.

### EXD.3:3 - Forces

| Force | Practical tension |
| --- | --- |
| Complementary views and translation burden | Another representation can expose a relation while requiring extra cross-reference work. |
| Economy and completeness | Removing words can reduce reading burden or erase a decisive condition. |
| Guidance and usable preparation | Signals and worked transitions may help one recipient and interrupt another's sufficient reading. |
| Pacing and coherence | A manageable segment needs enough connection to support its inference. |

### EXD.3:4 - Solution

*What must the reader work out? Which step can they already take? Where does it stop working? What could I put together for them, and what must they still choose? Can they follow their choice through to the result?*

#### EXD.3:4.1 - Select each contribution

Identify the question and the claims on which its answer depends. Use FPF C.37 when deciding how to express them or combine forms. Specify what the recipient needs to locate, compare, connect or do.

Use one representation when it suffices. Add another when its contribution justifies the extra work. Identify the claims and conditions in each. What must the reader relate across them? Can the reader obtain and use those contributions together in time ([C.2.8:4.4](https://fpf.tools/C.2.8:4.4))?

To distinguish content, expression and help, first ask what the new account asserts or explains that the old one left open. Check what each still warrants where the old account answered the question. Trace the inference in each arrangement, keeping the assumed preparation and help fixed. To claim preservation across different starting points, show how readers who could use the earlier account can still get the result and make the choices due to them. Losing one route matters if it was itself needed or no adequate route remains (§4.1.1). Then check what a further prompt supplies (§5). Attribute an advantage only as far as the comparison permits.

For an explanation shared between practices, follow the result of each participant’s work into the choices it affects. What must each participant be able to infer from what reaches them? What must they establish together? Show how a choice in one practice can alter the result for another. Identify where each participant can learn of that choice or its effect in time. One shared passage may suffice. Different accessible forms can also serve when the readers can relate the same contributions under the same conditions.

##### EXD.3:4.1.1 - Choose how the reader can reason before writing

*What can the reader already work out? What will the job ask of them? What else would my account make them do? Which way of reasoning can they use throughout, and where will they need to learn another?*

Before drafting, try making the decision with the reader's knowledge and means. If you are revising, first try it with what the existing account supplies. Start before anyone has indicated which cases to compare, which question to ask or which answer to expect. For a direct answer to a settled question, give the answer and the grounds the recipient needs. Develop a way through the argument when the recipient needs to reason with it.

**Find the first operation the explanation takes for granted.** At the point where a conclusion becomes possible, what did you just put together, keep fixed, vary or rule out? Could the recipient do that from what they have there? Cover the first words or marks that give away your choice. What could they still work out? If a familiar term suggested the step to you, unpack it in the language of this work. What happens to which objects under which conditions? What in the situation would let the reader recognise that the term applies? Use the word directly when the reader already knows how to establish and use that relation. If presenting the argument mathematically, show which facts license a substitution and what the result says about those same objects (C.47 §4).

**What would lead a practitioner to use that operation here?** Start with a way the reader already knows. Try to use its result in the work. Where would the reader still have a choice to make without knowing how to make it? Try two moves the reader might make there. Try to carry each move through to the intended result. At the first doubtful step, compare what the move supplies with what the reader would have to know or do there. Turn the gap into a question the reader could ask before you name your method. If they have no move yet, start with what the very next step would need from them. Keep the help they would ordinarily have. If the job already specifies the method, begin with what they still have to decide.

A **reasoning prerequisite of a presentation** is an ability to reason that the account already relies on when the recipient needs to use it. Specify the task, where that ability is first needed and what help is available then. Look for another way through the same account before concluding that a particular operation is necessary. A reader can reach the conclusion by an argument you never thought of. If an earlier passage taught them how to interpret a figure, that ability may be needed at the figure but need no longer be assumed at entry. A reader who has mastered the prerequisite may find it effortless.

**Look for a choice hidden in the wording.** Ask what would count as an answer. What could change from case to case? Would someone have to recognize the case to use the answer?

When timing matters, try choosing for each situation separately. Now try choosing once in advance. Which steps, if any, used information you would lack then? Different initial choices can hide an option that works throughout (§5.1).

**Which choice must be the same?** To guarantee success, someone who must act before receiving any clue needs an arrangement that works in every possible situation. If they can wait for an observation, group together all situations that could give them that observation. An action chosen on that evidence has to work throughout the group. A situation that can produce several observations belongs to each corresponding group.

For finite lists, try choosing once after observing. Establish which observations are possible in each situation and which arrangements would work. Take one observation. Start with every arrangement the participant could choose. For each situation still possible, cross out those the participant could not implement there in time or that would fail there. Repeat from the full list for every possible observation, including silence when relevant.

Why go back to the full list? Different proposals for two situations can hide a third arrangement that works in both. If each list has a survivor and the choices are independent, choose one from each list. The participant needs to know which to use in time. An empty list rules out a guarantee on those terms. Where the choices need common preparation, fix it first and work out which observations and actions it allows. One workable preparation suffices. To rule out a guarantee, cover all permissible preparations by trying each or showing why whole ranges must fail (§5.1).

**Return to the work.** Whose choice is it, and what can that participant tell in time? Keep what they know fixed and try changing what only the author or another participant knows. If that changes the action you prescribe, how could the participant choose it? If the source leaves the rule for choosing unclear, preserve the possible readings or obtain the missing fact. Expanding an ambiguous sentence cannot establish which rule applies.

When several participants each make one choice separately, consider what each can tell in time. Wherever two situations look the same to one participant, keep that participant’s action the same. Can you do this for all of them and still make the combined actions work in every situation? [FPF C.32.LCA:4.4](https://fpf.tools/C.32.LCA:4.4) shows how to try. A diagram can let the reader see everyone's observations at once. If a decision depends on combining them, who can do that in time? [Library.Reference §7.3.4](https://fpf.tools/Library.Reference:7.3.4) shows how a participant can communicate what another needs without sharing a whole calendar.

**Choose a way of reasoning.** Ask what would count as settling the question in the work itself. Which facts could the recipient inspect, which alternatives could they construct, what grounds could they give for accepting one or ruling the others out? Begin with something they can already do ([EXD.1:4.2](#exd142---locate-usable-preparation-at-the-needed-grain)). Where preparation is uncertain, derive the step from a stated starting point or teach the missing operation and give a way to skip it. If the choice still turns on what a particular recipient can do, use earlier work or ask for the relevant part of the inference.

**Which mode of reasoning will you invite?** Say what to treat as one object, how to construct an alternative and what would settle the question ([C.39:4.3.5](https://fpf.tools/C.39:4.3.5)). To choose for a whole family of tasks, look at the reader's *paradigm of thinking*. How do they habitually frame problems, develop methods and justify choices across those tasks? Use [C.39:4.3.4](https://fpf.tools/C.39:4.3.4) to vary what they model, how they compute with it and how they express it separately. A single unfamiliar operation tells you where to look. It leaves open which paradigm the author habitually uses and which the reader habitually uses.

When the first account asks too much of its readers, use the point of difficulty to construct an alternative.

* **Change what the reader follows.** If several checks have to hold for the same candidate, follow one candidate through them. Keep its identity at each check. If a single success suffices, that can settle the question. To rule out success, show how the checks exclude every candidate. When you need different parts that fit together, follow a choice of one part into the choices it leaves for the others. Check the combination as a whole.
* **Can the reader work backwards?** Start from a known result and find an operation with just one missing input. Can the reader undo it with the information available? Carry every admissible answer forward if the inverse leaves alternatives. If several unknown inputs depend on the same quantity, show where it enters each. Express the inputs in terms of that quantity and combine their effects before trying the inverse again. Check the result under all the original conditions. A repeated reference can make an operation hard to undo separately and easy to undo after combining the terms (§5.2).
* **Change how the reader constructs an answer.** If checking candidates one by one would never finish, start from a reason why a candidate must fail. How far does that reason reach? Can it eliminate a whole range or tell the reader where to construct the next candidate? Ask how they will know when they have covered the range. [Library.Reference §7.3.4](https://fpf.tools/Library.Reference:7.3.4) works this out for a choice of time.
* **Change what the reader has to hold in mind.** If they can reason through each part but lose track of what has to remain the same, carry that item into the next part. Bring the relevant entries together or give the reader a way to return to the source. Check who had to decide which entries correspond. [NOT.7:4.2](https://fpf.tools/NOT.7:4.2) helps locate work imposed by a notation.

**Is the prerequisite additional?** Show how to do the same work without it. Preserve the facts available at each choice, the alternatives the reader may select, the grounds for the answer and the cases the method covers. Check also what the reader can still do if a premise changes. You may have helped by grouping cases, matching entries or choosing a method. That can serve a demonstration. If the choice belongs to the reader, try making it with just the information they will have before you show your choice. Give them a way to make that choice for themselves.

Where the two ways differ, try to build a case that one could settle and the other could not. Or keep the facts and change what has to be justified. A procedure that produces one answer may leave the reader unable to discover a second admissible answer or to explain why none exists. Restore the lost part of the method before judging which account is easier. If the loss is confined to a recognizable part of the work, show how to recognize that part while the choice is still open.

**When should the reader think of doing this?** Look for the point where you would stop work or ask someone for more information. Which question did you need the missing information to answer? Could you still do the job without answering it? Give the reader a way to discover which comparison matters before showing its result.

Start from the recipient’s purpose. What substitutions would still count? Which may the decision maker choose? Who would carry out each substitution? Can they do it in time with the information, means and authority they would have? Is there an acceptable choice in each possible situation? Where none exists, information alone cannot help. Otherwise look for one choice that works across the situations the decision maker cannot tell apart. If none works throughout, what would the decision maker need to distinguish? To teach readers to identify the purpose, show how to follow a proposed substitution into the recipient’s next use. Which result would it forfeit, and does the request require that result? In practice leave them to establish the purpose before offering your list of alternatives (§5.1).

**When the reader must invent a question.** For a question intended to secure a decision, work from both ends. Can the respondent answer it? What could the recipient do on each answer? For a guarantee with one timely reply, first fix everything else the recipient will know at the decision. The rule must name one action per reply. Suppose the situations, actions and observations form finite lists, the recipient can implement the rule in time and asking leaves the choices and their effects unchanged (§5.1).

* From the decision, take each action and collect all situations where it will do. Keep overlaps. The recipient can act on a given reply with this guarantee if all situations in which it can arrive fit inside at least one such group. To judge the question’s value, check the other replies and try the choice without asking (§5.1). Different pairs may share different actions while the group as a whole shares none.
* From the source, take each observation the respondent can make. Which situations could give that observation? A reply based on it has to allow for all of them. Trace the conditions that make an action suitable to signs the respondent could actually check. Look for a property whose possible values separate the situations that cannot be served together.
* To construct a question with a fixed number of reply options, try assigning an action to each reply. Allow different replies to call for the same action. For each observation, keep the permitted replies whose action works in every situation compatible with that observation. If the respondent can choose independently for each observation and every list is nonempty, pick one reply per observation. If replies must follow one of a limited set of rules, look for a rule that selects a listed reply for every observation. When no permitted rule works, try another assignment. This covers every successful rule because it too must tell the recipient how to act on each possible reply. With a restricted choice of questions, check what replies each can actually elicit, including uncertain answers. A workable grouping alone cannot make a feature visible or a reply timely.

If the respondent cannot tell what the recipient already knows, the proposed reply must work across those possibilities too. Keep one instruction for each observation the respondent can distinguish. Allow the recipient to act on the combination of that reply and their own information. Check the two instructions together ([C.32.LCA:4.4](https://fpf.tools/C.32.LCA:4.4)).

If asking the question can change what happens next, follow each possible exchange through to the decision. Which evidence will still be available, which actions will still work and what, if anything, did the question itself disclose? Compare with what the participant could do without the exchange.

**What did the reader have to invent?** Trace what the wording, the order of the facts and the available rules already supply. Does the reader have to find a grouping, or only turn a given grouping into a question? To establish what a reader actually devised, use their work before help. In a new attempt give the relevant facts without the proposed grouping or question. Did the reader start from what each action covers, try available features and check their replies, or combine both approaches? Their final question alone leaves its origin open.

**Choose what to teach.** If the extra operation serves only this presentation, an equally adequate route already within reach can save the reader having to learn it. When the unfamiliar way makes valuable work possible, let the reader reach its first useful result from familiar grounds. Show where that starting method ceases to suffice, develop the new operation there and return to the original problem. If mastery of the new operation is the purpose, give the reader a later opportunity to choose and perform it. [HCD.6.1:4.4](https://fpf.tools/HCD.6.1:4.4) distinguishes that achievement from success while the teacher is still supplying the choice.

**Check the account after assembly.** What can a reader who starts with the assumed preparation now do by the end? Did the turns between parts introduce a new prerequisite? Where one way of reasoning takes over from another, show what the earlier work established and why it can be used here ([NSTD.3:4](https://fpf.tools/NSTD.3:4)). For a judgement about the difficulty readers actually encounter, compare their work under the intended conditions (§4.2 and [EXD.6:4](#exd64---solution)).

#### EXD.3:4.2 - Make the correspondence available where it is used

Use consistent names, units and referents. Put a label beside the quantity or feature it names, or give an unambiguous cross-reference when the medium prevents proximity. Make a line, arrow or spatial arrangement's meaning explicit when it could denote different relations.

For human instruction, locate the first obstacle. If readers cannot find a contribution, signal it. If they lose the correspondence, bring the parts together. If they cannot keep up, divide at a point where they can use the result so far. Let them return to it where the medium permits. In a live demonstration without replay, keep the result in view or recall it when it is needed. If they have to learn a concept before they can use it to follow the argument, teach it in time. Each intervention can also do part of the work the reader was supposed to learn (§5).

Check the demands that simultaneous contributions make on attention. Can the recipient use each contribution while following the others? Remove unnecessary duplication when it competes for attention. Retain what the reader needs for access, comparison or later reference.

**Find the operation the reader has to supply.** Start where someone must use the explanation. What must they work out from the expression before they can make the intended inference? A reader of several rules may have to construct one arrangement that satisfies them together. A reader following a procedure may take the author’s choice of arrangement to be the only one the rules allow. To compare the two accounts, try another arrangement the subject permits. Can the reader still find it, and who now makes the choice? Use [C.39:4.3.4](https://fpf.tools/C.39:4.3.4) for what the expression contributes to the Method and [A.6.3.RT.OE:4.1](https://fpf.tools/A.6.3.RT.OE:4.1) for what a condition governs.

**Catch the step you supplied yourself.** Start again with what the intended recipient will have. Take a match you made or a step you inferred. Point to the words, convention or operation that gave it to you. Try replacing the match while keeping the stated facts and the reader’s usual knowledge. If both readings fit, trace the disputed mark to how it was made and used, or leave the interpretation open. If you made a decision for a participant, what could that participant know at the time? Try another reading. Could it give the same answer here but lead to a different explanation or revision? Find the first choice where the difference matters. What could the recipient use there to make that choice? [A.6.3.RT.OE:4.3.1](https://fpf.tools/A.6.3.RT.OE:4.3.1) helps recover the reasoning even when the representation preserves every object and link.

* If the method leaves the choice to the performer, preserve that choice. If the decision depends on a distinction the source leaves unresolved, obtain the missing rule or subject knowledge. If the rule is settled and a fact of this case is missing, show what the agent can already decide and how to obtain that fact in time.
* If a recipient can do the work from a familiar account, compare what each form supplies. Did one give away a premise, group the cases or settle a choice? [C.37.MP:4.4](https://fpf.tools/C.37.MP:4.4) connects the meanings. [C.37.CF:4.3](https://fpf.tools/C.37.CF:4.3) compares what recipients actually do with the forms.
* If a change of wording and a hint came together, try separating them. Keep the same facts. Put the hint in the original account and try the new wording without it. If the hint supplies an intermediate result, try naming just the operation that produced it. What can the recipient now work out? What must they still notice on their own? When the new form itself makes the relation visible, compare the work of preparing it with the work it saves in use. [Library.Reference §7.3.3](https://fpf.tools/Library.Reference:7.3.3) shows how to tell a change of notation from a change in what someone can know when choosing.
* If the reader understands each rule separately, try the first decision that depends on several. Which choices would satisfy all the applicable rules together? Which of those would achieve the intended result? If the rules allow an unsuitable choice, explain how to recognize and avoid it. If a suitable arrangement exists and the reader cannot construct it, show how to find one. To find a conflict, start with the choices that meet one rule and apply the others to those same choices. Where none survive, try relaxing a rule for the diagnosis and see which possibility returns. When you return to the original task, check the proposal against all the rules in force there. Use [EXD.6:4.1](#exd641---fix-the-receiving-question-and-its-criterion) to check whose work the task elicits.

**Does a condition call for action once or govern what remains possible?** Vary the moment at which someone checks. If knowing what holds now is insufficient, try two histories that agree now. What about their past changes the answer? Keep that difference available. Distinguish the time something changed, the time someone could tell and the time they acted (§5). When a duty arises the first time several conditions hold together, start when the rule first applies or establish whether the conditions had already held together before the record begins. Check their initial status. If each status holds until the next change, update changes taking effect together as one step. Retain whether the conditions have ever held together and when they first did if timing matters. To tell whether the duty was met, check the action and any deadline. If each update takes effect at its recorded time and lasts until the next change and no other condition can change in between, a complete finite record gives the conditions at the start and after each joint update. The first occasion must therefore be at the start or at an update. Include expiry among the changes. With a gap, compare histories that still fit. Could the conditions have first held together inside the gap? A later account of the first occasion may still have arrived too late for action (§5). When the reader needs to recover the reasoning itself, [separate the steps they were given from the ones they reconstructed](https://fpf.tools/A.6.3.RT.OE.LR:4.2).

When the form is incidental, express the relation in a way the recipient can already use, preserving the alternatives, grounds and decisions at stake. When the form makes valuable work possible, show that gain. Work through the first unfamiliar reading operation beside a familiar account, then let the recipient use it where the choice affects the answer or its grounds. Use [NOT.3:4.3](https://fpf.tools/NOT.3:4.3) and [NOT.7:4.1](https://fpf.tools/NOT.7:4.1) for a notation's reading demands. A recipient who can already do the work may need only the compact expression.

**When shortening an explanation or exercise**, follow an earlier choice through to the later work that uses it. Could the recipient complete both tasks separately and never face the consequence of that choice? Keep the original decision available for comparison where it matters. For recognition elsewhere, show how the need for the method arises (§4.1.1). Where the method is needed only sometimes, find a change that removes that need and check that the shortened account still gives grounds to distinguish the two. In a recognition exercise let the recipient try a different case before naming the method. Keep the help the work normally permits. [HCD.6:4.2.3–4.3](https://fpf.tools/HCD.6:4.2.3) develops this distinction for human learning.

**Will the reader need to revise a decision?** Try reconstructing the original reasoning from the account. Then use just what will still be available when a premise changes. Could two different situations support the whole argument as written? Apply the same change to both. Would the reader have to answer differently? If so, find the fact that would distinguish the situations. Preserve it, provide a way to obtain it in time or explain the limit. If several answers are acceptable, two different proposals may both work. To promise a usable choice, look for a common option across **all** situations the reader still cannot distinguish ([MMP.8:4.4](https://fpf.tools/MMP.8:4.4)). To teach the search, trace the different answers back to the first premise on which they diverge. Show how to reach evidence for it or a substitute that settles the choice (§4.1.1). For practice let readers face the change before naming what to ask for. [Library.Reference §7.3.4](https://fpf.tools/Library.Reference:7.3.4) shows how to derive what a coordinator needs to keep from a calendar.

**Will the reader need to act later?** Try using the account when the occasion to act arrives. What could the reader recover about earlier work, even if they had never planned to return to it? If they did form an intention, what will they encounter during their other work that can bring it to mind in time? Check whether they can act on it and still finish the work they interrupted ([FPF A.15.8:4.2.1](https://fpf.tools/A.15.8:4.2.1), [C.44:4.2](https://fpf.tools/C.44:4.2)).

#### EXD.3:4.3 - Preserve a usable reading path

Make the question, relation, answer and decisive conditions reachable in the chosen form. A short answer may suffice. To introduce a method, start where the reader still has a choice to make or a conclusion to reach. Before choosing an illustration, say what the reader can use to make that choice or draw that conclusion and why it works. Read the introduction by itself. Would someone facing the same difficulty recognise the method if their circumstances called for a different answer? Where the recipient will need a fuller derivation, indicate when it applies and how to reach it. When a passage changes subject, shifts from a whole to a part, or uses a more concrete model, give the reader enough to recognize what that move will explain by the time they need it. At the return, use what the passage established to answer the question at its original scope. A caption, question or adjoining sentence can supply the connection.

Use labels and correspondences available through the recipient’s channel. Where the channel loses a needed distinction, supply a cue the reader can use. Check whether a different ordering, a display of changes or another channel restores the relation (§5).

#### EXD.3:4.4 - Inspect the specific gain and loss

Check how the specified inference or comparison can be made under the intended conditions. An existing expression, qualified assessment or observation may answer the question. Use [EXD.6](#exd6---compare-explanations-for-the-recipients-use-and-decide-whether-a-repair-is-worthwhile) to choose a further comparison when its possible results could change the choice or resolve a question about use.

Identify changes in content, expression and help. A warranted design comparison can justify a choice under the stated conditions. Identify any uncertainty that makes the choice provisional. A claim of observed advantage needs evidence of the relevant comparison. Identify a missing condition or check the subject source when the representation suggests a different claim. Restore the condition when preparing or repairing the explanation. Stop adding forms when the arrangement suffices.

### EXD.3:5 - Archetypal Grounding

**Example of keeping the question fixed while changing the layout.** Compare two expressions of the same pooled mean. Does each allow the reader to tell whose values are being averaged and how each group contributes?

What is the mean across eight people? Each belongs to just one of two groups and contributes one value. An author might write it this way.

“Multiply each group’s count by its mean to obtain its sum. Group A has two values with mean three, so their sum is six. Group B has six values with mean eight, so their sum is forty-eight. Across the two groups the sum is fifty-four and the count is eight. Dividing the combined sum, fifty-four, by the combined count, eight, gives 6.75. Averaging the two group means gives each group equal influence and yields 5.5.”

Here is the calculation in a table.

| Group | Count | Mean | Sum = count × mean |
| --- | ---: | ---: | ---: |
| A | 2 | 3 | 6 |
| B | 6 | 8 | 48 |
| Combined individuals | 2 + 6 = 8 | 54 / 8 = 6.75 | 6 + 48 = 54 |

Beside the table, state the corresponding condition and result in prose. “Averaging the two group means gives each group equal influence and yields 5.5.” The labels then connect counts, means and sums, and both forms distinguish equal influence per group from equal weight per individual.

The table presents the selected claims in a different form. Removing its sentence about equal group influence would change what it explains. Supplying a derivation omitted from the formula changes the explanatory content. Adding the corresponding verbal account also changes the presentation. Here the table places the count and mean beside the sum. A prompt to multiply can supply the very operation we wanted the reader to find (§4.1).

When a recipient needs help with the mean-to-sum relation, point to one group’s count and mean and work the step. To interpret a response, identify what the recipient did before any hint and what they did after it, where known. A correct calculation after the hint establishes performance with that help.

**Variation on the pooled mean example.** Suppose each group has four members and the means are still three and eight. Both calculations give 5.5. From the number alone you cannot tell whether the reader gave equal weight to each person or to each group. Returning to the unequal counts above separates the answers, but the reader may already have seen both calculations. Asking for the mean across all the people settles the unit. It can leave the calculation to the reader. To assess that choice, use their work before the calculation was supplied, with the usual help accounted for. For a new attempt, give two groups of unequal sizes with different means and ask for the mean across the people before showing the table. To assess choice of unit, give the reporting purpose and the records and leave the unit for them to justify (EXD.1 §4.3). To assess the earlier calculation, look for what the reader actually did then ([C.2.8:4.5](https://fpf.tools/C.2.8:4.5)).

**Back to explanation design.** Use [EXD.2 §4.1](https://fpf.tools/EXD.2:4.1) to find a change that separates the readings. Identical answers can conceal a different choice about what counts.

For example, to test what grouping implies in a diagram, consider a box around three checks. A reader might take them to be parts of one method. Which checks, if any, have to be done together? If the box means “available checks,” say so and identify which question each check answers. A list may convey that information with less effort.

**Example of reading the same record for an event and for a continuing state.** An editor asks to be notified once, as soon as both clearances first hold for a particular revision. Printing that revision is permitted exactly while both clearances hold. The draft says “If both approve, notify the editor and allow printing.” Someone checking the file twice could send two notices. Someone acting only on the second approval could miss a later withdrawal.

Suppose the editor's assistant can see each change as it happens. Follow one revision. The legal team clears it on Monday. Production clears it on Tuesday. The two clearances first overlap on Tuesday, so the assistant sends the notice. Both still hold on Wednesday. Printing remains permissible and no further notice is due. On Thursday the legal team withdraws clearance and permission ends. Try reading the record with the withdrawal moved to Monday evening. The same two approvals now warrant neither the notice nor printing. Return to the original record. If the legal team reinstates its clearance while the other still holds, printing can resume without another notice. A rule about the order in which departments respond would add a restriction the editor never requested.

Now change only what the assistant knows and when. The assistant first hears of Tuesday’s approval on Wednesday. Was the other clearance still in force on Tuesday? Look for when each decision took effect. To decide whether printing can start on Wednesday, check which clearances are still in force, allowing for later changes and expiry. If a first overlap occurred on Tuesday, an assistant who received the decisive information only on Wednesday could reconstruct it later but had no basis for sending the notice on Tuesday. To meet that undertaking, change how the assistant learns of the decisions or who sends the notice. [C.27.RTA:4.4](https://fpf.tools/C.27.RTA:4.4) helps work back from when the notice is due to what the sender could have learnt and used in time.

**What will the reader have to work out?** The history of clearances can settle when the notice fell due. Establishing whether anyone sent it calls for evidence of dispatch. To teach staff to write instructions, you can mark the first instant of permission and the periods of permission on the record. That supplies the distinction. To see if staff notice it for themselves, use their own work before that help or give them another job with the requester’s own words and an unmarked record. Let them decide which instructions to write. Check the instructions against the rule for the first overlap and the rule for continuing permission below. A repeated status check, a withdrawal and renewed permission can expose a difference.

**Which way of reasoning did the author choose in this example?** Suppose each change sets a definite status until the next one. The complete record starts before either clearance took effect and includes expiries. A specialist can find the periods covered by each clearance, intersect them and identify when the first common period began, if there was one.

**What should I keep as I work through the changes?** Go back to Tuesday and to the moment of reinstatement. On both occasions the two clearances hold. Why send a notice on Tuesday alone? The answer depends on whether they had ever held together before. That gives us one more thing to keep besides the current status of each clearance.

Whenever a change takes effect, update the status of the clearance it concerns for this revision. Apply simultaneous changes together. Is printing now permitted? If so, and permission had never held before, the notice falls due. Keep the fact that permission once held, even after a withdrawal. Renewal can restore permission without making another notice due.

**Now try to send the notice in time.** Suppose the assistant notices each change as it happens and can send the notice immediately and reliably. Send it when due and record the dispatch. On taking over midway, recover which clearances are in force, whether printing was ever permitted earlier and whether anyone sent the notice. A missed occasion raises a separate question about what to do now.

Keep the same complete record. Suppose the assistant checks it only between other jobs. Permission could begin and end between checks. Someone checking only the current status could miss the overlap altogether. The next reading of the complete record can establish when the notice fell due, even if nobody had planned to investigate that question. To honour the editor’s request, someone has to notice the first overlap while there is still time to act. Could a signal about this revision reach the assistant during the other job and bring the intention to mind? If the other job cannot be interrupted, could someone else receive the signal and send the notice? Highlighting the entry could help with the later inquiry. Trace where each change is first recorded. Try sending the alert from there to a channel the assistant is already attending to. Allow for delivery and dispatch time. If notice really must be instantaneous, a delayed alert cannot suffice.

**Why do the two ways of finding the first overlap agree?** Apply all the changes that take effect together. If both clearances now hold, their common period includes that instant. If either is absent, that instant lies outside the intersection. Neither status changes until the next event. So the first update that permits printing also identifies the start of the first common period. Reading the history of changes can spare the reader the work of constructing and comparing periods. A request to find *every* period of permission from the records would call for retaining the times of the changes or reading the records again.

**Back to choosing an explanation.** Check the next use before choosing which reasoning to develop. For example, the same word “if” can introduce a supposition, limit an activity to times when it is permitted or call for action on a change. Show what to recover from the expression and when the agent can know it. Use a record of changes when it makes the timing easier to see. If the editor cannot use colour to match the notice to a revision, put the revision number on both. Give the sequence of changes alongside a diagram showing only the present permissions (§4.3).

#### EXD.3:5.1 - What should the clerk ask before sending a replacement?

“Check that a suitable arrangement exists in every situation” can invite two readings. Try “Take each situation in turn. Is there a suitable arrangement for it? You can consider a different arrangement for the next situation.” Compare that with “Is there one arrangement that works in every situation?” Suppose a clerk has just one message to go by, either A or B. For each situation the clerk knows which messages might arrive and which arrangements work. The reader may have found a suitable arrangement for each situation before considering the message. Which arrangement would they use on seeing A? If the proposals differ, look again at the arrangements they passed over. One of those may serve all the situations that can produce A. Then do the same for B. The clerk needs a common choice within each list. The choices for A and B can differ. If a situation allows either message, include it on both lists (§4.1.1).

Suppose I tell a clerk who must select and send one insert, “The label won't tell you which insert to send. Ask for a photo.” What have I assumed about the order? Only two housing versions carry this label. Each originally came with a different type of insert. A third insert fits both and is approved for both. All three types are in stock and ready to ship. If the customer needs any approved working replacement, the clerk can send the third insert. If the customer needs the original type, the clerk must distinguish the versions. What feature would a photo have to show to help?

To teach that choice, I could write “To send one insert, first find out whether the customer needs the original type or a working replacement. Check the marking instructions and revision history for every housing version allowed to carry the label. Retain any further versions the records cannot exclude. For an original, check whether they all took the same type. For a replacement, list all the inserts that fit the first possible version and are approved for it. Cross off any that would be unsuitable or lack approval in another possible version. For either order, keep only types you can actually send in time. What can you send on the strength of the label alone?”

**Back to explanation design.** I supplied the distinction between two customer needs. If discovering what may count as a replacement is itself the skill, start earlier. Let learners inspect the request and see what they would offer. What substitution might the customer refuse, and what would settle whether it is allowed? To tell whether they chose the comparison, observe the choice before naming the alternatives.

**What if the clerk has to invent a question?** Three versions of a housing carry the same label. The first takes only the narrow insert, the last only the wide one and the middle either. All suitable inserts are approved. The clerk must send one insert and can ask one yes-or-no question. In both comparisons below the clerk can ship any of the listed inserts in time. The customer can inspect the housing and will answer accurately in time. A narrow insert will serve the first two versions and a wide one the last two. The question need only separate the first from the last. Both are short and the middle one is long, so “Is it short?” fails. Only the last version has ribs. “Is it ribbed?” lets the clerk send the wide insert for yes and the narrow one for no. Either insert will serve the middle version. A yes-or-no reply could never identify all three versions.

Now change which inserts fit and are approved. Call the three inserts A, B and C. The first housing takes A or B, the middle B or C and the last A or C. Every pair shares an insert. None serves all three. Any reliable separation of one version from the other two now works. With the same question the clerk can send A for yes and B for no. “Is it short?” works too, with A for a short housing and B for the long one. The useful question depends on what can be sent. To see whether the clerk can devise it, present the available inserts and the housings before suggesting what to inspect (§4.1.1).

#### EXD.3:5.2 - Why did working backwards stop working?

Three successive tasks took 18 hours altogether. Setup took 3 and inspection took 10. Processing took the rest. Subtract 3 and then 10 to get 5 hours. Each subtraction recovers one missing input to a sum.

Change one fact. Instead of giving inspection time, say that inspection took twice as long as processing. Subtracting 3 leaves 15 for both. Which time can I subtract next? Neither is known separately. Call processing time one share. How many such shares did the two tasks take together? One for processing and two for inspection make three. Each share took 5 hours. Check that 3 + 5 + 10 gives 18 and that 10 is twice 5.

In `3 + x + 2x = 18`, both occurrences of `x` refer to processing time. Combining them makes the next inverse possible. If a reader already uses equal shares, the verbal account can give them a route to the equation. Giving the equation first supplies part of the modelling. To see whether the reader can supply it, leave the repeated quantity for them to identify. The two answers happen to agree. An answer of 5 alone leaves the reasoning open (§§4.1.1, 4.4).

### EXD.3:6 - Bias-Annotation

Check the recipient’s access and the operations the task requires. A visual or terse form familiar to its author may be difficult for that recipient. Findings from human multimedia instruction apply within their studied conditions. Claims about an AI system’s use of the same material need evidence for that system.

### EXD.3:7 - Conformance Checklist

Use the method when the ability to recover a relation from its expression or the coordination of representations matters to the question. Where the presentation assumes a way of reasoning, identify where the reader first needs it. If you say it is an extra prerequisite, show an adequate way to do the same work without it. If you say it prevented a recipient from using the account, show where that recipient could no longer proceed and how you traced the difficulty to the prerequisite.

For an assessment, identify what each representation contributes, how the labels and correspondences support the needed inference, and whether decisive conditions are present. State any change in content, expression or help. Credit an observed gain only to the difference the comparison supports. For a claim about what a recipient actually recovered, give the supporting observation and the conditions of that response. When an exercise, diagram or excerpt is actually issued separately, read it with the references that travel with it. Follow the inferences the recipient needs from the first step through the promised result. A caption may identify both quantities clearly while leaving the rule for combining them in a chapter the recipient never receives. For a task confined to identifying the quantities, the caption can suffice.

### EXD.3:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Adding arrows whose meaning is ambiguous | State the relation shown and identify what each relevant label and arrow refers to. |
| Calling added explanatory grounds a layout improvement | Identify the new claims before comparing the forms. |
| Shortening an explanation until a condition on the answer disappears | Vary the omitted condition. Where would the reader need it to reach the right conclusion or justify it? Restore it there. For a mean, say what is to count equally before combining the groups (§5). |
| Taking familiar words for a familiar way of reasoning | Locate the first decision that depends on how the words work together. Show how to read the relation or express it in a form the recipient can use. |
| Crediting the original form with an inference supplied by later assistance | Compare what follows with and without the help under the same starting assumptions (§4.1). For what the reader actually inferred, use evidence of their work before and after the help. |
| Adding another medium because more media are assumed to help | Keep a representation when it makes a useful contribution under the recipient’s actual conditions. |

### EXD.3:9 - Consequences

The design can make the needed connections easier to locate. To claim lower effort in use, examine the relevant comparison. When coordinated forms are maintained, update each affected expression of a changed value or condition.

### EXD.3:10 - Architectural Rationale

For an explanation, coordinate the representations around the particular connection the recipient needs. An example can supply an instance and show its limits. Layout, signals and pacing can make those claims accessible. If preparing a form reveals a missing subject premise, establish it on its own grounds.

### EXD.3:11 - SoTA-Echoing

[Larkin and Simon (1987)](https://www.sciencedirect.com/science/article/pii/S0364021387800265) distinguish the information two representations contain from the work of drawing inferences with them. This distinction helps an author ask which operations an explanation leaves to the reader. [Koedinger, Alibali and Nathan (2008)](https://onlinelibrary.wiley.com/doi/full/10.1080/03640210701863933) found a reversal in early algebra. College students did better on simple verbal problems than on corresponding equations, while equations helped on more complex problems in which the unknown was referred to twice. Working backwards from a known result can be useful in the first situation and cease to work in the second. We adapt the test in their Fig. 1 in §§4.1.1 and 5.2. Count the unknown inputs at the step the reader wants to undo. A shared quantity can let the reader combine them. Repetition alone establishes no advantage for equations.

[Mayer, 2024](https://link.springer.com/article/10.1007/s10648-023-09842-1) describes human multimedia instruction, including placing corresponding words and graphics together, signaling, segmentation and preparation of needed concepts. We adapt these alternatives in §4.2 to the step the learner cannot take under the present conditions.

[McNamara and Kintsch, 1996](https://eric.ed.gov/?id=EJ538963) found that success on inference questions varied with readers’ prior knowledge and the coherence of the history text. In §§4.1.1 and 4.2 check which inference your own preparation let you supply. Having the author fill every gap can also take away an inference the reader came to practise.

[Haisjackl and colleagues](https://link.springer.com/article/10.1007/s10270-014-0435-z) report difficulties combining constraints that participants could interpret individually in Declare models. [Andrao, Treccani and Zancanaro, 2025](https://doi.org/10.1016/j.ijhcs.2025.103613) report that non-programmers tended to prefer “when” for events, yet the word gave them little help distinguishing events from states. [Salvaneschi and colleagues](https://www.rescala-lang.com/assets/pdf/2017%20Empirical%20RP%20Comprehension.pdf) found that, after instruction, students answered more comprehension questions correctly about reactive programs than about programs using the Observer pattern. In §4.2 test the combined decision and try histories with the same current state (§5). Compare the operation the expression makes available, including the preparation it costs. The comparisons concern different operations and different groups of readers.

[Lu and colleagues, 2023](https://doi.org/10.1145/3607857) compare difficulties novice programmers encounter when changing languages with different combinations of familiar and unfamiliar syntax and semantics. In §4.2 vary the expression and the operation separately where possible. When a translation supplies part of the solution, its use alone cannot show that the recipient has learned to obtain that part.

[Cromley and Chen, 2025](https://doi.org/10.1016/j.edurev.2025.100730) synthesize 181 studies from 92 articles in Mayer’s 1990–2022 research corpus and examine factors that moderate the findings. Use its findings where the learner, task and presentation conditions apply. A general ranking of prose, tables, diagrams or their combinations requires evidence for that wider comparison.

FPF C.37 and C.37.CF help select representations and compare content and form. Here a clearer layout can supply a correspondence (§5), but a missing rule for deciding requires further work (§5.1). Reconsider the choice if the medium, preparation, access or content changes.

### EXD.3:12 - Relations

Use [EXD.2](#exd2---build-and-bound-an-explanatory-example) when a worked example would clarify the relation or its limits. Use [EXD.4](#exd4---co-construct-and-repair-an-explanation-in-dialogue) to interpret a recipient’s contribution in an exchange, and [EXD.6](#exd6---compare-explanations-for-the-recipients-use-and-decide-whether-a-repair-is-worthwhile) when assessing recoverability or comparing a proposed repair with the present explanation.

Use [FPF C.37](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c37---select-and-use-representations-for-one-action) to choose or combine representations and [FPF C.2.8](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28---extractablestructuralinformation--structure-this-reader-can-recover) to assess which relations an observer can recover under the stated conditions. For claims about human learning or assistance, use the [instructional profile](#exdprofiles1---instructional-explanation).

### EXD.3:End

## EXD.4 - Co-Construct and Repair an Explanation in Dialogue

> **Status:** Stable


### EXD.4:1 - Problem frame

Use this pattern to prepare, conduct or examine an explanatory exchange when a participant’s contribution bears on the question, the account, the help needed or a further inference. A teacher, technical specialist, adviser or assisting agent may take part. Any participant can offer a relevant relation or a correction.

In a live exchange, offer a contribution that addresses the current question at a level the recipient can use and allow a response to change the explanation or complete it. In an existing exchange, identify what the response established under the conditions then available. The result may be a recovered relation, a revised question, a disagreement or an identified gap in the subject account.

A short message can answer a clear lookup. Seek a diagnostic exchange when the question is still open, its possible answers would distinguish explanations or diagnoses that matter, and the exchange is worth obtaining. An earlier exchange can already settle the question.

### EXD.4:2 - Problem

An exchange can contain many turns while leaving the explanation unchanged or the recipient's question unanswered. For example, an acknowledgement can confirm that a message arrived, an objection can show that the recipient understood and disagreed, and a changed question can make the original derivation irrelevant.

Use what the recipient contributed to decide whether a new explanation, a correction or a conclusion is warranted. A completed exchange can establish what was understood with the help given, even when the participants disagree.

### EXD.4:3 - Forces

| Force | Practical tension |
| --- | --- |
| A coherent contribution and timely correction | Enough connected content is needed for an inference, while a long uninterrupted account can hide the point at which the participants diverge. |
| Feedback and its interpretation | A response may concern contact, perception, understanding or attitude. Its content and the circumstances determine which conclusion it supports. |
| Adaptation and subject warrant | Either participant may correct the account, while an appealing contribution still needs its subject basis. |
| Helpful diagnosis and unnecessary burden | A small question may locate the difficulty; repeated checks can obstruct an already sufficient answer. |

### EXD.4:4 - Solution

*What does the recipient need to explain or decide? → What could their reply mean here? → Which difference would change my response? → What can we establish together? → What remains for each of us to do?*

#### EXD.4:4.1 - Offer a contribution tied to the current question

Use the question and subject grounds already available. If the target remains uncertain, use [EXD.1](#exd1---establish-and-revise-what-a-recipient-needs-explained) to identify the distinction that matters. Use [Obtain and Carry the Subject Explanation](#exdreference3---obtain-and-carry-the-subject-explanation) when the proposed connection needs a derivation, causal account or other subject basis.

For a new contribution, offer the claim with the ground, condition or correspondence needed for the inference. Match its detail to the task and the recipient’s preparation. A short derivation may suffice. A demonstration may need an intermediate step that the recipient can identify. In an existing exchange, identify what the participants supplied and whether its detail allowed the intended inference.

Who has the next useful contribution? When participants need a connected argument, complete the part they can use together. When a response casts doubt on what they understood or what they wanted, take up that response before extending the argument. Either participant can change the course of the explanation (§5.1).

Make the explanation accessible through an available channel. A pause, an editable example or access to the underlying account can help the recipient contribute. If a live exchange is unavailable, a one-way explanation can still supply the warranted account and its conditions. Give access to the fuller grounds when the recipient needs them.

#### EXD.4:4.2 - Interpret the recipient's contribution in context

Start with the recipient’s actual words or actions. Reconstruct the exchange up to that moment from their side. Check which version reached them and what they repeated, used or corrected. A later clarification may give them the distinction they lacked then. Which premise, inference, purpose or decision do they question? Use the preceding exchange to identify the readings still possible. A person can understand a proposal and oppose it.

Address the point they raised. Restore access to a missing contribution. For a disputed step, check both the relation and how it was expressed. Examine a challenged premise against its subject grounds. If the intended use has changed, reconsider the question. Treat understanding, agreement and willingness to act as separate conclusions.

When a recipient says their concern was misrepresented, use their correction if it is clear. Recover the kind of work their question calls for and the reach of the explanation. Carry that work through in the reply. What would the recipient still need to establish or change after this reply? If asked how the misunderstanding arose or why it recurs, follow the concern from the recipient’s words through each retelling to the response. Locate where the distinction disappeared and check what the participants actually relied on there. For recurrence, compare those steps across occasions. For a requested repair, restore the distinction at the affected step and follow it through to the response or decision it was meant to inform (§5.1). If a consequential ambiguity remains, restate what you understood and invite correction. Identify what you agree on and what remains disputed or uncertain. Express genuine uncertainty without weakening a warranted claim merely to sound receptive. If the exchange is itself the obstacle, a different time or channel, a pause or closure can serve the explanatory purpose.

**Which question would help?** For each reading still possible, ask what you could say or do that would address the concern (§4.3). If one contribution serves them all, offer it. This can include conditional answers when the recipient can tell which applies or needs the comparison itself. Otherwise find the difference on which the responses depend. Look for the recipient’s own account of that difference. If it is missing, consider asking about the choice, the step they took or what they were trying to establish (§5). Before asking, compare the possible replies below.

Before asking, consider what your choice of question could tell the recipient. Could it name the step they were to notice, or reveal a fact you may not share (§4.4)? If so, try a question you could ask in the other cases too. Would you actually ask it there, at that point? Check what its wording, timing and the fact of asking would disclose together with the earlier exchange. If necessary, change or postpone the question. Try the replies it could elicit. Include what the recipient is allowed and able to tell you. If your question could change their purpose, distinguish what their reply tells you about it now from evidence of what they wanted earlier. For each possible reply, keep every reading compatible with that reply and the earlier exchange. Can you now choose a contribution that works for all the readings left? If the same reply still fits incompatible needs, ask about the remaining difference when another question is worthwhile. A partial answer can narrow the difficulty. With no further answer, state what is established and what still depends on the recipient’s intended meaning. Do not attribute to them a step you supplied in the question.

#### EXD.4:4.3 - Change the part that prevents the next useful move

Choose a further contribution when the exchange reveals a need for one.

| What the exchange has revealed | Construct the next contribution |
| --- | --- |
| A needed term, label or signal was inaccessible | Supply the same contribution through an accessible channel when it is still needed. Check the affected inference if that bears on the conclusion. |
| A relation is missing or the recipient cannot follow it | Identify whether a subject ground is absent, a correspondence is unclear, or the expression is inaccessible. Report what the evidence establishes. Where a further explanation is needed, supply the missing contribution when available, or identify the open premise and retain its conditions. |
| The recipient uses a wrong relation under the same question | Show the specific mismatch, give targeted support and invite the affected inference again when the use warrants it. |
| A condition changed or the recipient seeks a different answer | With a changed condition, return to the question already being answered and establish what follows now. The same answer may still hold for a different reason. If the recipient raises a new question, establish whether it falls within the current undertaking or can be taken up separately. Answer it on its own grounds where appropriate and preserve what remains due. Follow a revised commission when its authorized holder has adopted the change. |
| A subject claim is disputed or unsupported | Use available subject evidence, or identify what the supplying practice would still need to establish. Limit or withdraw a claim whose grounds prove insufficient. |
| The recipient understands the grounds and disagrees with the choice | Identify the disputed preference, trade-off or decision. If a decision is required, the participant authorized to decide can make it or another participant can seek their decision. |

When help affects interpretation, identify what was available, what was supplied or used, and what the recipient contributed at each response. If the recipient repeats a step the explainer supplied, that shows what happened with the step available. To claim later independent use, examine performance under the corresponding conditions.

If you are unsure what a response establishes, trace the last point of contact. Was a contribution offered, could the recipient perceive it and what did they take it to mean? Acknowledging the message can leave its interpretation open. Work out which consequences would differ between the readings. For evidence of what the recipient understood, look for such a difference in what they have already said or done. Invite their own inference if that can still help. Give them room to reject what they understand (§5).

Any participant can supply a missing relation or correct a claim. Check the contribution against the subject evidence. To establish who developed the reasoning or how a group produced an account, trace each contribution from the grounds available to its author through the work that used it. The completed account can settle the subject question while that history remains open (§5).

#### EXD.4:4.4 - Close with the result the exchange supports

State what the exchange supports about the question and the conditions of that conclusion. Give access to the relevant source passage where needed. Identify any unresolved choice or missing connection. Carry out any required check. If the evidence is insufficient, consider another inference or action that could distinguish the live possibilities. Weigh the gain from optional work against its full cost.

Conclude when the exchange has addressed the commissioned work, including when the recipient understands and disagrees. Use earlier correspondence for what it establishes. Where the commission requires discussion with a new participant, establish which grounds you can share with them. Where disclosure is restricted, consider what they could infer from the whole exchange together with what they already know (CONF.1 §4.3). Use the permitted account in the discussion and obtain the participant’s own response before reporting it. For a learning task, select practice or a later independent attempt when the specific learning question and available evidence warrant it.

If a gap remains, give the supported part of the answer, the missing input or decision, and what resolving it would change (§5).

### EXD.4:5 - Archetypal Grounding

**Which correction would help the listener?** If the listener says “I couldn’t hear the number,” restore it. If they say “I understand, but I reject that policy,” find out which choice they dispute. “I don’t see why you multiplied” calls for a different contribution from “I want a different average.” If they have only said “That average is wrong,” use §4.2 to decide what to ask.

In this constructed exchange, group A contains 2 and 4, so its mean is 3. Group B contains six values of 8, so its mean is 8. The initial task asks for the mean across all eight individuals. Suppose the explainer may share all the figures and both calculations below with the recipient and the incoming team, taking account of what each could infer using information already available to them.

| Contribution | What it changes or establishes |
| --- | --- |
| Recipient: “Why is my average of 3 and 8 wrong?” | The task gives us grounds to compare the two calculations. What the recipient meant to average remains open. |
| Explainer: “For the average across all eight people, reconstruct the totals: 2 × 3 = 6 and 6 × 8 = 48. Then 54 / 8 = 6.75. Averaging the two means gives each group half the influence.” | Supplies the mathematical connection and the condition under which the stated answer applies. |
| Recipient: “But for my branch report I want each branch to count equally, regardless of its number of people.” | Introduces a purpose and weighting rule that differ from the initial task. |
| Explainer: “Then the mean of the branch means is (3 + 8) / 2 = 5.5. Label it as giving each branch equal weight. The 6.75 figure is the mean across individuals.” | Answers the revised question and retains the earlier result with its own condition. |
| Recipient: “I will label 5.5 as the equally weighted branch-mean summary.” | The recipient identifies the statistic. Using it in place of a commissioned individual mean requires authority to change the report. The analyst may also present it as a separate answer. |

Here the recipient supplied a new weighting rule. With equal influence per branch the answer is 5.5. With equal weight per individual it is 6.75. If the purpose had remained unclear, “What should have equal influence in the report?” could clarify the present aim. To establish a change in the recipient’s own aim we would also need evidence of their earlier one. “Every person” would retain the original purpose but leave open how the recipient used the means. “What sum does this group mean represent?” could then locate a missing step. A reply of “I didn’t hear how many people there were” still leaves that step untested.

A different recipient says, “I still need the average across individuals, but I do not see why multiplying the count by the mean gives the total.” Use the definition of the mean to show why six values with mean eight sum to 48. If the learning question calls for a further attempt, ask for the total of four values with mean five. A response of 20 gives the correct total under the conditions of that exchange. The learner's working and the help used show which part of the calculation they supplied. For a claim about subsequent independent use, use evidence from that later condition.

Suppose one participant recovers the group counts, another derives the total and a third decides which account to issue. Under §4.3 the published figure alone cannot tell us who supplied the reasoning. If the decision is still open, the team can say “Both calculations are available. We still need to decide which unit receives equal weight.” If a handover requires discussion with the incoming team, take both calculations to them and establish their response (§4.4).

In advisory work, a recipient might say, “I understand why the assignment fits my present strengths. I prefer the course because I value its social setting.” The response identifies a different value that may affect the decision. If the request was to explain why the assignment fits, the exchange can end here. If the question was why the adviser preferred it to the course, recover the adviser’s grounds for that comparison or say what remains unknown.

#### EXD.4:5.1 - Recover the concern before adding another explanation

An engineer explains that a proposed service reduces response time from eight minutes to five. A colleague replies: “You keep treating my objection as resistance to speed. I need somebody available throughout the night.” The comparison of response times does not answer that staffing concern.

Take up the correction the colleague supplied. “You need someone available throughout the night. Let’s look at who can take the call during each shift and at the handover.” Compare the coverage the colleague needs with the duty arrangement. That gives the colleague a way to accept the coverage, identify a gap or ask for a different arrangement.

If asked where the conversation went off course, point to the substitution of speed for coverage. To investigate recurrence, compare how each concern was raised, summarised and put to the people deciding. Find where coverage dropped out. A form that asks only for speed could explain the loss if people actually used it that way. For a requested change, try putting the night rota beside the response times at that step. Agree who will do that and check whether the question entered the decision. Use the correction in §4.2 to select the work the colleague actually requested.

### EXD.4:6 - Bias-Annotation

Interpret a response by its content and the conditions of the encounter. An acknowledgement may confirm reception while leaving an inference unexamined. An objection may show that the recipient understood and has a reason to prefer an alternative.

Take a correction from either participant seriously enough to examine its subject basis. Use it when that basis supports the change.

### EXD.4:7 - Conformance Checklist

Identify the question and the contribution whose meaning affects the explanation. In a completed exchange, inspect the content of the relevant turns.

To assess a performed exchange, examine the contribution and response on which the conclusion depends.

- Identify which question the offered account addresses and whether it answers the question then being asked.
- Interpret feedback at the level its content supports.
- A consequential ambiguity is resolved from the available evidence, examined by a distinguishing question or reported as unresolved.
- Any further explanatory move addresses the identified difficulty or revised question.
- Distinguish what the recipient supplied from any added help when the conclusion depends on it.
- State what the exchange supports, its conditions and any consequential gap. If the original exchange ended without a closing account, report what the available turns establish.

These criteria support conclusions about the exchange. Retention, transfer and an independent capability require evidence of performance under their respective conditions.

### EXD.4:8 - Common Anti-Patterns and How to Avoid Them

| Failure visible in the exchange | Repair |
| --- | --- |
| Repeating the derivation after a reply has changed the question | Use the reply to find the first step where the new question needs different grounds (§4.2). Check what you may answer and what the recipient could infer from the whole reply together with other information available to them (EXD.1 §4.4, CONF.1 §4.3). For the two averages in §5, may you give both, just one or neither? Answer within those limits. Keep any earlier answer still due. |
| Treating “yes” as proof of an inference the reply does not show | Use an existing response that shows the inference, or, if a further answer could change the conclusion, invite the recipient to show the step they took or what follows from it. Choose a question that lets them reveal where the readings differ (§§4.2–4.3). |
| Correcting a recipient who understands the account but rejects its policy | Recover the decision or preference disagreement and return it to the appropriate work. |
| Making an unsupported AI explanation more fluent | Check the facts or mechanism against a qualified source. Give the supported account and identify any unresolved premise. |
| Continuing until the recipient agrees | Close the supported explanatory result and distinguish agreement from that result. |

### EXD.4:9 - Consequences

The explanation can change while the difficulty is still local to a contribution. The participants can revise the target, preserve a useful earlier account and stop with a result whose limits they can name.

A participant may understand an explanation and still disagree. Dialogue takes participants’ attention and may require access to the subject basis. It can identify what remains disputed or what would resolve it. Whether dialogue improved understanding requires evidence of the change and its basis.

### EXD.4:10 - Architectural Rationale

The method connects an explanatory contribution, the recipient’s response and what that response warrants. A prepared account or example may be sufficient. When participants identify a new question or a missing premise, they can change the order and content of the exchange.

Identify the question before or during the exchange as needed. Check a proposed change in the account against the subject grounds. A change of audience, help or intended use may call for a different explanation even when those grounds still hold.

### EXD.4:11 - SoTA-Echoing

The *Social Explainable AI* chapters on [Practices, §5.3](https://link.springer.com/chapter/10.1007/978-981-96-5290-7_5), [Incremental Communication, §§12.3.1–12.3.3](https://link.springer.com/chapter/10.1007/978-981-96-5290-7_12) and [Adaptation, §§13.2–13.3](https://link.springer.com/chapter/10.1007/978-981-96-5290-7_13) describe explaining through situated contributions that the participants can adjust together. §§4.1–4.4 apply this account to the question, each response and any needed repair. Claims about learning require evidence for the recipients and conditions at issue.

[Fisher et al., 2022](https://link.springer.com/article/10.1007/s13218-022-00787-1) found a common opening in eleven recorded consultations. The explainer began with a monologue. Monologue and dialogue alternated, but the phases varied in duration, when they occurred and who initiated them. A script assigning every transition to the explainer would miss some of these exchanges. In §4.1 either participant can make the next contribution. Choosing a preferred sequence for other consultations or claiming a gain in understanding requires further evidence.

[Axelsson, Buschmeier and Skantze, 2022, §2](https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2022.744574/full) distinguish feedback about contact, perception, understanding and attitude. We adapt these distinctions in §§4.2–4.3 to choose between restoring access, repairing an inference and examining a disagreement.

[Fichtel et al., 2025, §§5.4 and 6.4–6.5, Table 3](https://aclanthology.org/2025.sigdial-1.1.pdf#page=8) found more co-constructive behavior with enhanced prompting in their Llama 3.1 70B study. They report no significant difference between settings on either overall measure of objective understanding in their rank tests. Similar averages concealed differences in how the scores were distributed. In §4.4 we therefore ask what the recipient understood and could do. More interaction alone cannot establish either a gain or its absence.

[Yeomans et al., 2020](https://www.mikeyeomans.info/papers/receptiveness.pdf), Study 4 and §6.2, examined how acknowledgement and engagement in written messages affected perceived receptiveness, persuasiveness and intentions to collaborate. §4.2 uses a participant’s correction to identify the particular concern before adding a rebuttal. State genuine agreement, disagreement and uncertainty. The correctness of the account, the recipient’s understanding and later cooperation have their own grounds. Reconsider the response when the participant’s concern is still misrepresented.

In the worked exchange, repeating the pooled-mean derivation would answer the original question. Using the recipient’s new weighting rule gives the branch-mean answer and retains the pooled result under its original condition. Reconsider the move if another response points to a different difficulty.

### EXD.4:12 - Relations

Use [EXD.1](#exd1---establish-and-revise-what-a-recipient-needs-explained) when the question needs to be established or revised. Use [the supplied-account entry](#exdreference3---obtain-and-carry-the-subject-explanation) when the subject basis requires attention.

[FPF C.2.8](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28---extractablestructuralinformation--structure-this-reader-can-recover) qualifies what an observer can recover from an account and its expression under stated conditions. Identify any change of help when interpreting a later response. When a person is learning, Human Capability Development can supply suitable assistance, feedback and a further attempt when needed.

### EXD.4:End

## EXD.5 - Guide a Recipient's Own Explanation

> **Status:** Stable


### EXD.5:1 - Problem frame

Use this pattern when a learner needs to explain a relation or when the task is to establish what the learner contributed to an earlier explanation. A learner might connect a worked step to a principle, explain an error, map a diagram or show how an operation follows. Use the verbal, visual or enacted response that bears on the question.

Identify the relation and what would count as showing it. Examine an existing response with the help available, supplied and used. If you need to know whether the learner can find the relation, look for an attempt before any hint. If there is time for a new attempt, leave the choice open and give any help due in time. A focused prompt can then help them explain it. The result can be the learner’s own account, what they explained with assistance, a supported correction or a limit on what the available response establishes.

Someone who needs a fact or the grounds for advice can use a sufficient answer directly. When the recipient’s own contribution matters, use a sufficient existing response or ask for an explanation appropriate to the task.

### EXD.5:2 - Problem

“Explain it in your own words” may elicit a paraphrase that leaves the relation unclear. An answer can reflect a wrong inference, a copied step or a missing prerequisite. When the learner replies after receiving a correction, identify what the correction supplied and which relation the learner then explained.

Specify what the learner’s response should show. Keep the initial response when one exists. If the task calls for correction, connect the feedback to the affected relation and check a further attempt when it can establish the intended use.

### EXD.5:3 - Forces

| Force | Practical tension |
| --- | --- |
| Productive effort and unavailable knowledge | Constructing a relation can support learning; demanding it without the required basis can produce confusion. |
| Diagnosis and assistance | An unassisted response can show what the learner did under that condition. A worked step may help the learner use the same relation or prepare them to tackle a different one. |
| Focus and expressive freedom | A precise prompt identifies the relation. Several forms of response can meet the same subject criterion. |
| Immediate correction and later use | A response after feedback can settle what happened in that episode. Later independent use requires evidence from the relevant task, delay and assistance conditions. |

### EXD.5:4 - Solution

*What should the learner explain? What could they already do? Which part did I supply? Where does their reasoning first lead elsewhere? What could they try again and what should I leave open this time?*

#### EXD.5:4.1 - Select the target and the product

What must the answer explain? Start with the subject relation and the question as the learner receives it. Look for it in a worked step, a labelled diagram, a correspondence or a demonstration whose actions have an interpretation. Could the learner satisfy the task by explaining just one outcome? If the question concerns different outcomes from the same starting point, ask what accounts for the difference. A general argument or an explanation of what changes under admissible conditions can show the relation. The grounds for a single outcome can suffice for its history.

Choose what to supply by working back from the learner’s first intended decision. What can they take as given? At which step would a supplied classification, pairing or operation settle the very question they need to learn to answer? Keep the evidence accessible. Leave that step for them. If the goal is to practise a later operation, supplying the earlier result can help (§5). For an earlier explanation recover who supplied each part and what help was available.

When the learner must decide what counts, let them identify the units, check for repeated or missing contributions and say whether the evidence suffices. Giving them a grouping can settle that choice before they see it. Assess how they handled any overlap and what grounds they had for proceeding or stopping.

Use [EXD.2](#exd2---build-and-bound-an-explanatory-example) when the instance and contrast need construction. Keep legitimate tools available when the intended performance allows them.

#### EXD.5:4.2 - Give a focused prompt and preserve the first response

What can the learner do already? If independent work matters, use an earlier attempt under the intended conditions or observe a new one before prompting if time allows. Give any help due on time. Where they can state the pieces but lose a connection, ask them to show how the pieces go together. When they can name a rule but its use is unclear, let them carry out the operation and explain what changed. Accept the explanation in any form that shows the required relation unless the form itself matters (§5).

A focused prompt can select the relation while leaving its justification open. To study [how learners find what to question](https://fpf.tools/Library.Reference:9.3.2.2), start earlier. Give them the request and access to the ordinary sources. Check whether your selection of material has already directed them to the discrepancy. To see who chose the form of the explanation, leave that choice open too ([B.5.WN:4.6](https://fpf.tools/B.5.WN:4.6)).

When support is needed, locate the first step the learner cannot yet justify. Supply enough for them to attempt it, then let them complete the reasoning. If the connection itself is missing, show it and ask for a consequence. Identify the help given. For broader decisions about human learning tasks, assistance or progression use Human Capability Development.

#### EXD.5:4.3 - Locate the error and support its correction

Compare the response with the criterion for the question actually asked. A wrong relation, an unavailable prerequisite, an unclear expression and a changed question can produce similar answers. Trace the learner’s steps to what their answer would establish. Compare that with what the question calls for. If a difference in intended purpose would affect the help and their work leaves it open, ask what they were trying to establish. Return to the disputed choice before correcting a later operation (§5). Use [EXD.1](#exd1---establish-and-revise-what-a-recipient-needs-explained) or [EXD.4](#exd4---co-construct-and-repair-an-explanation-in-dialogue) when a change of question or a response in the exchange needs interpretation.

Judge the reader’s response separately from the outcome of the underlying work. A reader may understand the explanation and correctly defer an action while an authorization, resource or other condition is missing. Change the explanation when the needed relation was missing or misleading. When the reader already understood it, locate what the commissioned work now requires of its participants. If the task itself permitted an answer to a different question, repair the task.

When correction is the learning task, ask the learner to locate the wrong relation, explain why it fails, construct a correction and show how to use it. Compare the grounds for that step with the subject criterion. If the learner cannot locate the mismatch, show where their reasoning departs from the criterion and let them try that step again. If they lack a prerequisite, supply or teach it. Return to the first consequence of the correction (§5).

Retain the original response if available and identify what the correction supplied. If the learner can edit the same drawing or calculation, can you still locate their earlier step? Keep enough of the attempt to check what led to it. If the learner must find the first mismatch, can you reconstruct the comparison after that choice? When the check has to start sooner, work out what can be prepared separately and what a change to the display could disclose (NOT.6 §4.5). State what the learner explained under those conditions and identify any contribution that remains unclear.

#### EXD.5:4.4 - Ask for the affected use again

For practice, repeat the step where it broke down. Change the inputs if the learner needs to adapt the operation or could simply repeat the answer. To investigate how the learner chooses, look for another rule that would account for the answers so far. Look for a quantity or relation that stayed the same across the tasks. Try treating it as fixed even where the intended rule would derive it afresh (§5). [Find a case where the rules disagree](https://fpf.tools/EXD.2:4.1). If every permitted case gives the same answer, look for a difference in the grounds or the steps. If devising the test is itself the skill in question, let the learner propose one before suggesting yours (§5).

Use a suitable recorded response if available. A new attempt can show what the learner does after feedback. Establishing what happened earlier requires evidence of the earlier attempt and the help then available.

If the difficulty persists, revisit the explanation and support. Stop immediate correction when the response meets the criterion. For independent selection, look for work where neither the prompt nor the preceding task supplied the choice. If a new attempt is needed, return after intervening work with a fresh request and the usual sources. Where would the learner start? What do they need to find out and why? Follow their search to a warranted answer. Naming the concept can leave its use to them. Picking the documents can leave them to interpret the evidence. Leave both choices open to see whether they can do both (HCD.10:4.4, HCD.12).

Could the learner pass every task by repeating the last method, switching every time or [following another cue in the sequence](https://fpf.tools/NSTD.8:4.1)? Try predicting the next choice from the sequence alone. Include a plausible occasion for another method and vary its position so that following the cue would sometimes give the wrong choice. Change a condition that matters to the choice and leave the learner to discover its consequence. If both methods work, ask what would make one preferable here. Accept an equally good alternative on its merits.

### EXD.5:5 - Archetypal Grounding

To see whether the learner noticed the weighting unaided, look first at their unprompted explanation. If you ask what the written answer describes, you have already directed attention to its meaning. Asking what they weighted equally can help them explain that choice once you have directed attention to it. Use their response to identify what they explained with the help available and which step to try next.

The fixed task asks for the mean across eight different people. Two people in group A have mean 3. The other six people, in group B, have mean 8. The learner's first product is “(3 + 8) / 2 = 5.5, because there are two averages.”

Keep the first response. Could the learner be treating this as a question about the average branch (§4.3)? Ask what the answer is supposed to describe. Suppose the learner says “the average for a person”. Now ask “What does your denominator count, and what should it count here?” The learner answers “Two groups. It should count eight people.” That prompt picked out the denominator for them (§4.2). If the learner cannot locate the mismatch, try “Your denominator counts two groups, but the question asks about eight individuals.” Which step can the learner now explain?

One adequate explanation is “Each group mean summarizes a different number of people. Multiply each mean by its count to obtain the group sums, 2 × 3 = 6 and 6 × 8 = 48. Divide their combined sum of 54 by the number of people, 2 + 6 = 8. The mean is 6.75.”

If the learner needs help recovering the sums, draw one place per person. Which value could we write in every place in a group without changing its total? By the definition of the mean, sharing the total equally gives each person the group mean. Write 3 in each of two places and 8 in each of six. Adding these eight entries recovers the original total. What did the learner supply after seeing the places, and what did you have to show them?

Change the task (§4.1). Ask for the mean per distinct person represented by the eight entries. Leave the number of people for the learner to determine. Keep the counts and means, allow the individual scores to vary and withhold the assurance that the groups are disjoint. Give the learner both lists with personal numbers that identify people uniquely across the two lists. What did they check before adding? With names alone, two people who share a name could look like one.

Suppose exactly one person appears on both lists with the same score of 4. This is possible if the other score in A is 2 and the other five scores in B sum to 44. The equal shares we drew recover group totals. They need not give that person’s score. For a mean over distinct people, remove the actual repeated contribution once. The mean is now (54 − 4)/7 = 50/7. Knowing only that one person appears twice settles the count. Now suppose only the counts, totals and fact of one overlap are available. A shared score of 2 also fits, with 4 for the other member of A and 46 in total for the other five in B. That gives 52/7 instead. The lists with scores distinguish what the totals alone leave open.

For a further attempt, divide twelve different people into two groups, three with mean 4 and nine with mean 8. Ask for the pooled mean and the meaning of its denominator. Here (3 × 4 + 9 × 8) / 12 = 7. A response that uses the total count and reconstructs both sums meets the criterion under the assistance available. Establish independent use after a delay from a performance under those conditions.

For equal influence of the two group means, the answer is (4 + 8) / 2 = 6. Ask the learner to explain the change of target when distinguishing the weighting rules is part of the task.

**Which explanation did the examples leave open?** Take just the two correct pooled means for disjoint groups, 6.75 and 7. The first group had 2 of 8 people in one case and 3 of 12 in the other. Someone who always gives the first mean a quarter of the weight gets both pooled means right. The explanation of how to recover and combine the group sums already tells us more. If the choice still matters, what would settle it?

For group means $a,b$ and first group share $p$, using a quarter instead changes the pooled mean by $(1/4-p)(a-b)$. So vary the **share** and keep the means **unequal**. Exchange the group sizes in the second problem, keeping their means. The new answer is $(9 × 4 + 3 × 8)/12 = 5$. The shortcut still gives 7. To see whether the learner can devise such a test, let them propose and justify a revealing change before suggesting the exchange. Changing only the means while keeping that quarter share would have left the shortcut untested (§4.4).

The prompts and criteria are constructed. Use the evidence of a particular learner’s response and conditions when deciding what assistance or further practice is warranted.

### EXD.5:6 - Bias-Annotation

Judge the response by how it shows the required relation. A brief diagram or demonstration may meet the criterion. Require particular terminology only if using those terms matters to the task. A diagram or different wording can express the same consequential distinction.

### EXD.5:7 - Conformance Checklist

Use a learner’s response when it can show how the learner understands or uses a relation, or when constructing the response can help them develop that understanding.

Check the relation, answer criterion and conditions of the response. What did the learner have a chance to discover before any hint? Identify their own contribution and any help supplied or used. For instruction, judge the fit of the prompt and correction to the difficulty and use a further attempt when needed. Qualify immediate supported performance, independent selection, execution and retention by the evidence for each. Could the learner have chosen by repetition, alternation or another cue in the order of tasks (§4.4)? If two rules still fit the answers, ask whether their results or grounds can differ on the tasks at issue (§4.4). Find a difference or explain why these tasks cannot reveal one. When learners are to devise the comparison themselves, leave that search to them before showing yours. To identify which method they actually used despite matching answers, look at their work.

### EXD.5:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| A generic request produces a fluent paraphrase | Ask for the decisive correspondence when explaining it is the task. When finding that correspondence is the task, give the underlying material and ask the learner to select and justify it. |
| An answer is marked wrong after the question changes | Apply the criterion for the question actually asked. Clarify it before giving corrective feedback if it is uncertain. |
| A repeated solution supplied by the teacher is credited as independent use | Report the demonstrated response and the help given. For an independent-use claim, seek relevant evidence under the required conditions. |
| A learning exercise is assigned to someone who needs only a qualified answer | Supply that answer when it serves the request. Use the learner’s own explanation when the outcome depends on their contribution. |
| A failed retry receives the same prompt indefinitely | Revisit the missing component, representation or diagnosis. |

### EXD.5:9 - Consequences

A learner’s explanation can give evidence for a limited finding about that attempt and for choosing targeted support. Producing another response costs time. Seek it when the learning or assessment task warrants it. A supported correction can complete the present task even when retention or transfer has yet to be established.

### EXD.5:10 - Architectural Rationale

For instruction, choose a prompt and product for the relation to be explained. A historical assessment can use the prompt and product from the earlier work. For human learning, Human Capability Development can supply task design, feedback, assistance and progression. The learner’s product may already meet the subject criterion. An observed discrepancy can guide subsequent work on that relation.

### EXD.5:11 - SoTA-Echoing

[Fiorella, 2023](https://link.springer.com/article/10.1007/s10648-023-09769-7) distinguishes explaining, visualizing and enacting as sense-making activities with different guidance needs. We adapt that distinction in §4.2 to elicit the missing connection. Repeating a rule and explaining its effect during an operation can reveal different difficulties. A learning claim requires evidence of what changed in the learner’s performance.

[Zhang and Fiorella, 2024](https://doi.org/10.1016/j.cedpsych.2024.102326) (§§4.1–4.3, 5.2) began Experiment 2 with 110 undergraduates solving physics problems. They excluded 21 who made no practice errors and 16 who failed to acknowledge an error when shown their answer beside the correct one. Among the remaining 73, students given structured prompts to explain specific errors and how to correct them did better on correction and near transfer than those given ordinary self-explanation prompts or feedback alone. The study found no significant advantage on far transfer. We adapt the prompts in §4.3. To find out whether someone can spot an error unaided, look at their work before showing them the answer or pointing out the discrepancy (§4.2).

[Tetzlaff et al., 2025](https://doi.org/10.1016/j.learninstruc.2025.102142) examine how prior knowledge and conditions affect the usefulness of assistance. Use the learner’s task, preparation and response in §§4.1–4.4 to decide whether to retain, change or fade support. A prompt that helps explain a particular step may conceal how that step was selected (§5). Reconsider the support at the first change in what the learner must do independently.

### EXD.5:12 - Relations

Use [EXD.2](#exd2---build-and-bound-an-explanatory-example) when an example or its boundary needs development, [EXD.3](#exd3---coordinate-the-expression-of-an-explanation) to coordinate a visual or symbolic product, and [EXD.4](#exd4---co-construct-and-repair-an-explanation-in-dialogue) to establish what a response shows, including a change of question, a need for help or grounds to end the exchange. [EXD.6](#exd6---compare-explanations-for-the-recipients-use-and-decide-whether-a-repair-is-worthwhile) supports assessment or comparison of a possible change.

The [instructional profile](#exdprofiles1---instructional-explanation) connects this method to HCD for task design, feedback, assistance, material evaluation and evidence of later human learning.

### EXD.5:End

## EXD.6 - Compare Explanations for the Recipient's Use and Decide Whether a Repair Is Worthwhile

> **Status:** Stable


### EXD.6:1 - Problem frame

Use this pattern to assess what an explanation could make recoverable under specified conditions, establish what a recipient recovered in an episode, or compare a proposed improvement with an available explanation. Identify the question the assessment should answer. A missing relation, costly reconstruction or unsuitable help can justify a repair.

Identify the inference or action needed, the conditions of use and the explanation available. For a question about what a recipient actually recovered, look for their work and the help available at the time. Arrange any required observation before the opportunity passes (§4.3.1). To assess what an explanation supplies, derive what the recipient could conclude or show how they could act with the knowledge and help assumed (§4.1). For a comparison, do this for each explanation. Where could the recipient’s next step, its grounds or the effort it takes differ? When you need to attribute the difference, vary just the suspected feature or help where possible. To design a repair, look also for changes that work only together (§§4.1–4.2). Use the results to decide whether any remaining question calls for further evidence of actual use (§4.3). The answer may be a qualified assessment, an observed finding, a justified repair, a provisional choice or the specific subject contribution still missing.

Keep an explanation that suffices for the intended use unless an alternative offers a worthwhile contribution.

### EXD.6:2 - Problem

A longer explanation may add unneeded information and a shorter one may omit a decisive condition. A new diagram may also introduce new grounds. If an answer improves after a hint, determine which evidence bears on the text, the hint and the recipient’s contribution.

Identify the result in question. Correctness, recoverability, what was actually recovered, effort, retention, transfer and usefulness require different grounds. In a comparison, state what changed.

### EXD.6:3 - Forces

| Force | Practical tension |
| --- | --- |
| A possible improvement and its burden | Additional structure or support may help the use while increasing authoring, reading or maintenance cost. |
| Comparable conditions and realistic use | Holding other conditions steady helps attribute a difference. A practical repair may change content, expression and help together. |
| Immediate evidence and later outcomes | A response can show what the recipient inferred at the time. Independent later use requires evidence from that later condition. |
| Value of further checking | An omitted claim, a wrong calculation, a sufficient existing explanation or an adequate previous observation can settle a question. When deciding whether to seek further evidence, weigh what the findings could change. A commission to observe a particular occasion also calls for that observation. |

### EXD.6:4 - Solution

#### EXD.6:4.1 - Fix the receiving question and its criterion

Reconstruct what the recipient needs to understand or do from the request, its authorized changes and the grounds applicable to that use, before adopting the author’s outline or earlier assessment. For present suitability use the present purpose. Recover an earlier commission when fulfilment of that commission is in question. Then read the actual explanation and any separately issued task with their declared prerequisites. If a choice is needed, identify an available explanation that can serve as the comparison. A mathematical result depends on its derivation, and advice on its grounds and conditions. For a result across groups, decide whether the question concerns each group, the units in their union or an interaction among them. Test the candidate explanation where the same group summaries permit different answers for the required whole. Keep a common bound or operation when it already settles the question.

Compare the task given to the author with the task actually put to the reader. When the author must design a method for the reader to use, inspect the method supplied and whether the reader can apply it. When readers must learn to design it themselves, leave the consequential choices to them, with the resources they will have for that work. Naming supplied parts may require only reading their labels. To judge the explanation, trace a way through the commissioned work from what the reader can obtain in time. For each step use an operation they are assumed to know or show how the explanation teaches it. If you had to add a step, check whether another available way suffices. To establish a gap, show what every permitted way lacks or where the particular method to be taught breaks down.

For a reusable method, set aside the illustrations wherever they occur, including the problems they pose, their hints and pointers to worked answers. Retain the discipline’s evidence, definitions and arguments, including a counterexample when it defeats a claim. Can you find what to compare, work out the choice and justify it from the general explanation? Change a condition that matters to the promised use. The reader may have grounds to keep a decision, change it, choose among several admissible designs or identify a limit. An existing argument that covers the intended range can suffice. Now put the illustrations back. Which step do they clarify? Which choice could the reader make only because the author made it first?

For a claim that the explanation applies in another discipline, start with the operation the argument would justify there. Find what supplies each input, apply the local rules for using it and carry the result to its next use. Look for a permitted local case where a premise fails. Show how far the argument carries. To establish that the account gives a way to construct the model, start before its objects and relations have been selected. Derive how to find and justify them from the local task and the resources assumed. For use of a supplied model, start with the choices still open. For a claim about a particular reader’s skill, use evidence of that reader’s work under those conditions. An appropriate earlier attempt can suffice. For a question about one event, assess the answer about that event.

Before concluding that a reader built a disciplinary model from a transdisciplinary principle, compare the actual assignment and available help with evidence of the reader’s work. Use the first response when the claim concerns a choice made before feedback. A dated working record or an observed design discussion can also establish who made a choice. What did the task already specify that another practitioner would otherwise have to decide? Look for the reader’s choice of units, criteria or relations and the grounds for using them again. A supplied choice can support a test of applying it. An answer available verbatim in the materials settles only what can be checked about that answer unless the reader's own work is also evident. If the design choices needed for the intended judgement were given away, use earlier work or give the reader the purpose and domain materials with those choices open.

For a structural assessment under FPF C.2.8, work back from the recipient’s question to the relations the explanation must make recoverable. Hold fixed the relations the reader can recover from the expression. Vary how its entries or statements correspond to the subject, within the terms of the task. Check whether the same conclusion about that subject still follows (§5). Could the reader recover every selected relation and still lack the grounds the answer needs? In that case, identify the missing connection or explain what the account leaves open. Identify the account, its expression and the observer. Specify the relevant criterion, preparation, operations, access, assistance and budget. Distinguish what can be recovered under those conditions from what a particular recipient has shown. A qualitative account may suffice. A numerical value needs a declared scale and the applicable unit or denominator.

An account can express an intelligible relation whose underlying claim lacks support. If the recipient needs a warranted account, assess both the recoverability of the relation and its subject grounds.

#### EXD.6:4.2 - Identify the smallest material change

If a change is needed, address the identified difficulty. Clarify the question, establish a missing ground, build a distinguishing example, coordinate the expression or guide a learner’s response as appropriate. State what changed in the target, content, expression, preparation or help.

**What has to change together?** Work back from a step the recipient cannot take or must keep repeating. For each way to take it, mark what the reader lacks and when. One way may need both an explanation of a relation and a way to recognise where it applies. Supplying either alone could leave the same difficulty. Try supplying the missing contributions together. Check what the recipient could then do in the time available, what they might no longer have time to do and which choices your help would settle for them. Try withdrawing or replacing a contribution in that revised account. A different way through the argument may need less help ([C.2.8 §4.4](https://fpf.tools/C.2.8:4.4)). What are you trying to reduce, the reader’s effort, the help given or the work of revision? A repair can fail when you remove any part and still have a cheaper alternative. To claim the lowest cost, show why no cheaper permitted change could serve the same uses (§4.4).

When comparing forms, keep the selected claims and receiving conditions comparable. If the practical repair changes several things at once, compare the combined change and limit attribution to what the evidence distinguishes. An inventory can identify shared claims. For every starting point you claim to preserve, show how the revised explanation supports the earlier work with the means then available. To show a loss, give an admissible starting point with a way through the old account and an essential step beyond reach in the new one (§4.1). Was the recipient entitled to choose later? Check that one preparation still allows them to make that choice. Being able to prepare for each answer once you know which they want can fall short. Also read the revised account as instructions. Could someone now follow them and give an answer beyond its grounds, or copy a decision they were to work out for themselves? An old successful way through the text may still be available in either case. Evidence of actual use answers a further question.

In a new explanation, follow the reasoning across the whole section for the original task. When revising an existing section, compare that path before and after the change. Identify the reasoning the reader needs to carry out, in the terms of the discipline. Follow it from the reader’s available facts through the judgement to its grounds. For a proposed insertion, which step would it supply, make easier to find or interrupt? Try moving or omitting the insertion if that would distinguish its contribution. Keep it here if it helps the reader make the assigned judgement. An explanation that serves another decision can go where the reader faces that decision. Where the two decisions genuinely depend on each other, show how one changes what the reader can conclude about the other.

For a judgement about what the text supplies, inspect the reasoning available in the complete passage. For a judgement about what readers actually recover within their working time, use their work under those conditions. If a new observation is warranted (§4.3), give them the section and its ordinary task. A question that names the principle or directs them to the new example can reveal what they do with that cue while leaving open whether they would identify the needed reasoning themselves.

FPF C.11.CRC helps compare the contributions of alternative arrangements, and C.11 helps decide whether the marginal change is worthwhile. For descriptions of methods, use the comparison offered by C.37.CF when relevant. For material intended for human learning, HCD.19 assesses what the material supplies. Inspect its content and conditions or use suitable learner work when the claim depends on a response. Use a suitable existing result directly.

#### EXD.6:4.3 - “Obtain only the evidence that can change the choice”?

An observation can be due even after the choice is settled (§4.3.1). For a decision about an explanation, inspect the subject grounds, the claims expressed and any contradiction that bears on the question. The argument in §4.1 can settle sufficiency as well as show a loss. A successful answer can come from elsewhere. Use a qualified existing response or assessment within its scope. For an unresolved question about actual use, seek a further reading if the attainable evidence warrants the effort. A separate expert assessment can check the reasoning itself. An assignment to observe a particular use has its own completion condition in EXD.6:4.3.1.

Remove the correction and trace what still follows from what was available before it. If the comparison concerns what the recipient actually did then, preserve or recover that initial response where possible. Identify which help was available, delivered or used and what the recipient contributed. A recipient who supplies a missing premise or corrects a false instruction can give a sound answer that the expression alone did not provide.

What carried over from the earlier attempt? Prior exposure or practice may affect a person's response. An AI agent may receive an earlier reply, a retrieved note or a changed instruction. Check what reached the recipient by the time of the next choice. Even with identical wording, help offered only when the old argument fails can tell the recipient when to reconsider it. Vary the timing separately. Would the agent receive the same hint at the same time if the original argument still held? Combine the hint with what the recipient already knew. Can they give the answer without making the inference you set out to explain? Try holding those clues fixed while changing a fact that affects the answer or its grounds. Keep the source of that fact accessible. [C.44:4.6](https://fpf.tools/C.44:4.6) shows how to choose such a comparison. Match the comparison to the claim or report what remains uncertain. A local observation can settle a question about one episode or justify a targeted repair for that use. A general or causal effect needs evidence for that stronger claim.

If an observation is unavailable, give what follows from the content and the stated conditions. Leave the finding that needs the observation open. Could the missing result change which explanation to use? Keep an option justified across the remaining possibilities. Where the choice still turns on the missing evidence, consider a reversible step. What gain do you expect from taking it now? What justifies it despite the uncertainty, and what would make you reconsider? Identify any obligation or decision still outstanding.

##### EXD.6:4.3.1 - Observe the occasion specified in the commission

When the commission concerns one occasion, determine what action or inference the observer must witness, when it can occur and what would show who supplied the decisive information. Arrange access before a prompt, correction or later result can obscure that choice. Report what was observed, what can be reconstructed and what remains unknown. An earlier attempt can tell you where to look. A recording may establish what happened while leaving a commission for direct observation unfulfilled. If you must establish use of the explanation, check what else could have supplied the answer on that occasion. Look for evidence of which source the recipient actually used (§6).

#### EXD.6:4.4 - Choose the result and its stopping condition

For a repair decision, weigh the demonstrated or reasonably expected gain against its cost in the intended use. Retain a sufficient explanation when the alternative offers no worthwhile improvement. If a change is warranted, address the specific missing relation or difficulty. Qualify a subject claim whose grounds are missing and seek those grounds when the task requires them.

If both accounts suffice, where would work be saved? If readers would attempt the same work with either account, compare what the reader must retrieve, reconstruct and check, with the help then available. Include the time to learn a new convention and to keep it usable. For comparable costs, add the savings over the uses in which they can be realised and compare with the extra cost of preparing and maintaining the revision. Count a shared saving once. Where the advantage depends on how often the difficulty arises, find what frequency would cover that cost. If the estimate could fall on either side, ask whether evidence of actual use would change the choice (§4.3). Keep costs to different parties distinct where the decision gives no rule for combining them. Include the cost of any automated preparation or checking in the account of whoever bears it.

**Could the explanation change which work anyone attempts?** Start before the reader sees your advice or an offer of help. Who might have a use for it? Under each arrangement who could begin, finish without asking, seek help or give up before a question reached you? What would let the author notice a missing step? The same questions can reach the author whether the others finished on their own or could never begin.

Where the difference matters, compare the two arrangements from the first choice that could change. Include any work displaced, what a new attempt could achieve and what its preparation, support and use would cost. For a claim about people who need help, what would justify counting them from requests? Look for evidence about those who made none. If the grounds leave several possibilities, work out whether they could reverse the choice before seeking more evidence. A shorter queue can result from losing the opportunity to ask. To teach an author to find such a loss, [return to their work before selecting a complaint for them](https://fpf.tools/C.40.NP:4.3).

Specify which result the evidence supports. A recipient might recover more relations within the same budget, or the same relations with less effort. A response in one episode, retention across a delay and transfer to another task have different conditions. Understanding the grounds for advice, agreeing with it, expressing willingness to act, and an actual choice or action are separate outcomes.

Give the supported finding at its stated conditions. If choosing an explanation or repair, identify the choice, its grounds and any change that would make reconsideration worthwhile.

### EXD.6:5 - Archetypal Grounding

For this comparison, take the complete prose account of the pooled mean and the table with its accompanying sentence about equal group influence in [EXD.3](#exd3---coordinate-the-expression-of-an-explanation). Each person supplies one value and belongs to exactly one of the two groups. On those terms both accounts carry five selected relations.

- count multiplied by group mean reconstructs group sum;
- group sums combine into total sum;
- group counts combine into the total number of individuals;
- total sum divided by total individual count gives the pooled mean;
- averaging group means equally answers a different weighting question.

Equal individual weighting gives 6.75 and equal group weighting gives 5.5. The table aligns counts, means and sums already present in the prose. Its proposed benefit is easier correspondence under the recipient’s preparation and budget. That benefit can be distinguished from adding a new mathematical premise.

A response may show that the recipient did not use the mean-to-sum relation. If the explainer then supplies the step and the recipient answers correctly, identify both responses and the help actually given. The episode can justify attention to that step. Determining whether the table itself works better than the prose requires a comparison that distinguishes their contributions.

With the unit specified, a reader who can follow the instructions and do the arithmetic can recover the required mean from the prose alone. For individuals it supplies the two products, their sum and the count to divide by. For equal branch influence it gives the average of the two means. Neither calculation decides which unit the report should use. For repeated lookup of counts and sums, the table may be chosen on a stated design ground. Report a reduction in reading time only when evidence supports it.

If the report calls for equal branch influence, use that condition to judge the responses. The answer is 5.5. The same account yields 6.75 for equal individual weighting.

These cases use stipulated conditions. To report what a particular reader recovered, identify the observed response, task and help. A qualified estimate of what the reader could recover depends on their access, preparation and conditions.

In advising, a person may understand the premises for a recommendation and prefer another option. Their response can finish the explanatory question. If a decision is required, identify how the preference bears on the choice. A claim of persuasion requires its own purpose and evidence.

### EXD.6:6 - Bias-Annotation

A new explanation can receive undue credit for the effort invested in it, and a fluent response can receive undue credit because it echoes the author’s words. Judge the relation, its subject criterion and the recipient’s actual conditions. For a repair decision, include the available explanation at its established scope and retain it if it suffices and no change would repay its cost.

For a human learning claim, use evidence from the relevant human task and learning conditions. For an AI system, identify its version, inputs, available operations and assistance. Establish what the system did on that run from its inputs, actions and result. A correct answer alone can leave open whether the system used the explanation, retrieved the answer elsewhere or derived it afresh. [SYSE.46:4.2](https://fpf.tools/SYSE.46:4.2) helps separate what was prescribed from what the agent chose. A bounded analysis can instead establish what it could recover under stated conditions.

### EXD.6:7 - Conformance Checklist

Use these criteria for an assessment of recoverability, a finding about actual use, or a decision about retaining or repairing an explanation.

Establish the question and the applicable subject criterion. Compare the required explanation with what the recipient can recover in time from the complete passage and task, given their preparation, actual access and permitted help. Identify the decisive grounds the material supplies and any necessary step supplied only by the reviewer. For a reusable method, also try the choice without the illustrations or their cues (§4.1). If the assignment is to learn a choice, locate the opportunity to make it.

For a claim about actual use, examine what the recipient did and what help they used. For a comparison, identify the alternatives, the consequential difference and what the evidence establishes. Relate a repair to the use it enables or makes easier and the burden it entails.

State when an observation is missing. Leave the claim that depends on it open unless other evidence establishes it. A numerical value for extractable structural information or effort requires its own measurement basis.

### EXD.6:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Crediting added grounds to layout alone | Separate content and expression, or bound the conclusion to the combined repair. |
| Crediting an assisted answer to an unassisted explanation | Check which step the help supplied and whether the account already gave a way to take it (§4.3). For the recipient’s own contribution, use work from before and after the help where available. |
| Measuring words, arrows or messages as recovered structure | Select subject relations and a correctness criterion under C.2.8. |
| Treating a revised question as a failed answer to the old one | Check whether anyone entitled to change the assignment has done so (EXD.4). Address the question now at issue and keep both findings with the premises each depends on. |
| Seeking further improvement when both explanations suffice and no choice remains | Use the adequate explanation already available. |
| Reporting learning or persuasion from a fluent reconstruction | Identify what the response shows. A stronger claim needs evidence of the relevant learning or persuasive effect. |

### EXD.6:9 - Consequences

An assessment can establish a supported use, identify a missing subject input or leave a precise uncertainty about the recipient’s conditions. When a choice is needed, the participant responsible for the choice can retain the existing explanation or choose a repair whose contribution justifies its cost. Generalization requires grounds for the wider use.

### EXD.6:10 - Architectural Rationale

Assess contributions by connecting content, expression and help to the recipient’s intended use. A sufficient explanation can close the work. For a consequential difficulty, use the evidence to identify what needs attention in the account, access, expression, help or receiving work. If its cause cannot be established, report that limit.

### EXD.6:11 - SoTA-Echoing

Use FPF C.2.8 to characterize recoverability, C.11.CRC to compare contributions relative to the arrangement, and C.11 to decide whether a marginal change is worthwhile. C.37.CF addresses representations of method descriptions. HCD.19 assesses material intended for human learning through inspection or suitable evidence of representative learner work. Use the operation and criterion appropriate to the question.

[Mengelkamp et al., 2025](https://doi.org/10.1002/acp.70036) distinguish comprehension from judgements about one’s own comprehension for informative narrative and expository texts under different reading goals. Their results varied by condition. In [Fichtel et al., 2025, Table 3 and §6.5](https://aclanthology.org/2025.sigdial-1.1.pdf#page=8), participants rated the enhanced system more co-constructive. Similar average scores on objective comprehension hid differences at both ends of the distribution. Inspect performance on the inference in question before judging what a recipient understood.

In the worked case, identifying whether an apparent gain came from a new premise, another expression or a supplied step can change which repair is justified. A fluent, extensive or attractive version can still omit the relation the reader needs. The already sufficient explanation can be retained when a proposed change adds no worthwhile contribution. Reconsider the choice if the task, subject grounds, recipient, help, budget or evidence changes.

### EXD.6:12 - Relations

Use [EXD.1](#exd1---establish-and-revise-what-a-recipient-needs-explained) when the receiving question needs clarification. [EXD.2](#exd2---build-and-bound-an-explanatory-example), [EXD.3](#exd3---coordinate-the-expression-of-an-explanation) and [EXD.5](#exd5---guide-a-recipients-own-explanation) can help develop a suitable example, expression or guided learner contribution. Use [EXD.4](#exd4---co-construct-and-repair-an-explanation-in-dialogue) to interpret an actual response in an exchange.

Use [FPF C.2.8](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28---extractablestructuralinformation--structure-this-reader-can-recover) for a question about structural recovery, [FPF C.11.CRC](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11crc---configuration-relative-contribution-comparison) for contributions relative to a configuration, and [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) for the marginal choice. The [source and dependency account](#explanation-design-principles-framework-architectural-reference) identifies Core’s method-development contributions and the uses of HCD for instructional tasks, feedback and assistance.

### EXD.6:End

# Use profiles

These profiles apply the distinctions among subject, account, expression, recipient and evidence to instruction, technical or advisory work, and human–AI interaction. Start from the intended use and select the methods that supply a contribution it needs.



## EXD.Profiles:1 - Instructional explanation

Use this profile to help a human learner reconstruct and use a relation, or to assess an earlier explanation by that learner. Start with the task, its criterion and the help permitted. An accurate imitation may leave the underlying relation unexamined. An existing performance can supply the answer, and someone seeking an immediate answer or its grounds can use an adequate explanation directly.

For human instruction, use the HCD contribution the task needs. HCD.6 helps design a practice task, HCD.9 connects feedback to its criterion and a further attempt when needed, and HCD.10 helps decide whether and how to change assistance. HCD.19 can assess the instructional material itself. Use Explanation Design to choose or make the account, example, expression or prompt the task needs, and to interpret the learner’s own contribution. A judgement about a capability gap or durable learning needs evidence under the relevant conditions.

To locate a possible error in the choice of unit, compare what the learner counted once with what the task counts once. Decide whether to leave the learner that comparison or show them how to make it. Suppose two people have mean 3 and six different people have mean 8. The learner can add and divide and first writes “(3 + 8)/2 = 5.5, because there are two averages.” The question gives equal weight to each individual. EXD.1 helps recover that target when necessary. If finding the mistake is the task, leave the learner a chance to do so before choosing the quantities for them, allowing time for any help due. To teach the step, derive each group’s sum from its count and the definition of the mean. Show why the groups have unequal influence (EXD.2). Place count, mean and sum together if that helps (EXD.3).

Keep the first response and the help available. For an earlier attempt work from its record. A hint about the denominator can itself locate the error. If they need help, ask what it counts and how to reconstruct the sum for the eight people (EXD.5). The mean is 54/8 = 6.75. Identify what the learner supplied and which help they used. A further attempt with three people averaging 4 and nine averaging 8 keeps the first group’s share at a quarter. To distinguish a fixed weight from weighting by numbers of people, change that share with the means still unequal ([EXD.5 §5](https://fpf.tools/EXD.5:5)).

If the learner now wants equal influence per group, the answer to that question is (4 + 8)/2 = 6. Use EXD.4 to identify the change. Return to weighting by person if that is still what the learner needs to master. To judge the learner’s later choice, look for work on requests that call for different weightings without naming the calculation. If that evidence is missing and the choice still matters, offer fresh requests on those terms.

A learner’s product can identify a needed connection, demonstrate a successful use or leave a particular inference open. State what the person did under the documented help conditions. On a changed task, report what the learner actually did and which help they used. To attribute that performance to earlier learning, use evidence that distinguishes the effect of the earlier learning from relevant alternatives such as intervening practice on the new task. A later performance can establish what the learner could do at that date under the observed conditions. C.22.1:8 explains how to assess claims about change, retention and transfer.

Guidance can reduce the work of finding a connection while supplying a step the learner might otherwise have to construct. Choose the task and assistance from the purpose and preparation. Seeking an unassisted first response costs effort and may tell little if the learner still needs a component supplied. If initial independent performance is at issue, use an existing observation or seek a response before giving the decisive step. Where the learner needs the component supplied, it can be provided directly.

Fiorella’s work on explaining, visualizing and enacting, the relational-mapping study, Zhang and Fiorella’s error-focused feedback, and Tetzlaff and colleagues’ synthesis inform choices of examples and support in EXD.2 and EXD.5. Mayer’s multimedia principles and Cromley and Chen’s synthesis inform EXD.3 under their learner and presentation conditions. Use EXD.6 or HCD.19 when the task calls for assessing or repairing the explanation or instructional material. Use the content and conditions of access to assess what the lesson supplies. Use evidence of the learner’s work and help to establish what happened in a particular attempt. A supported finding may leave the material as it is or call for a change in the task or support.



## EXD.Profiles:2 - Technical and advisory explanation

Use this profile when a practitioner or advice recipient needs to understand a technical arrangement or a recommendation, assess its conditions or establish which rationale was used earlier. Identify the question and the premises already available. An omitted relation, unfamiliar expression, changed premise or disagreement can call for different responses. If the recipient also needs permission to act, establish who can decide.

Use the qualifications supplied by the applicable technical or advising practice. Core A.3.2.DE and E.8.ML address a method description and the rationale for a connected set of methods. C.37.CF helps compare their representations. Use Decision Design PSDA.14 for the grounds and alternatives of a recommendation, PSDA.15 when earlier advice needs re-examination, and PSDA.19 when its engagement, authority or feasibility conditions matter.

If the purpose is to teach someone to construct a method across practices, identify what the future practitioner has to choose. Work from what the recipients need to do. Try each job with just the proposed contribution and the recipient’s usual resources. At the first missing input, trace who could supply it in time. Ask which results the participants may choose independently. Hold the common circumstances fixed. Try combining results that are each acceptable for their own job, including changes several participants could make together. Could a step of the combined work then lack an input it needs or give an unwarranted answer? If the combination fails, explain what the participants need to agree on or check together. One contribution can suffice. In a separately issued task, leave the design choices entrusted to the reader open until they can make them. The resulting design or observed choices may show how they worked. Ask for their reasoning when the commission calls for it or when it is needed to interpret their work. An account of how the author made a particular allocation can supply grounds for those choices.

An engineer asks why source allocation, coherence checking and reconstruction have separate entries and proposes combining them. Distinguish the architecture question from the performance of one check. F.0.2.MA asks which source contributions are carried and why. A.3.1.CC tests a maintained method claim against its basis. F.0.2.RC examines whether the promised source contribution can be reconstructed for its stated use. Its result may confirm coverage, identify an omission or leave the basis open. E.8.ML explains how the distinct questions, results and returns can justify separate entries. A diagram can group them for navigation without prescribing a sequence.

For the question whether one maintained claim agrees with the available source, A.3.1.CC can suffice. If a needed source disappears, identify the conclusion that depends on it and retain independently supported findings. EXD.3 helps express these relations. The existing E.8.ML account can suffice. Use EXD.6 to assess a proposed change when the comparison matters. Authorization to publish requires its own basis. A faithful claim about one source can coexist with the omission of another operation promised to the practitioner. Checking the former can finish its own job while reconstruction of the missing operation remains open. A combined entry is also workable if practitioners can reach and complete the separate jobs it must serve.

In a stipulated advising case, Mira asks why a bounded coordination assignment is recommended before enrolment in a management course. She recently succeeded at coordination tasks, a sponsor offers four months of protected time, and the available evidence does not establish that a credential is required. Suppose the adviser cites the earlier work and the protected time as grounds for judging the assignment feasible. If the record contains no further reasoning, the adviser’s reason for preferring it over the course remains open. To recommend it over the course now, establish which outcome Mira values and how the alternatives compare for that outcome.

Mira may understand the rationale and still prefer the course for its social setting or decline the recommendation. With this record we can explain why the adviser thought she could do the assignment. We still do not know why the adviser preferred it. If she wants advice for the current choice, consider that preference under the applicable criteria. If the sponsor has withdrawn the protected time, reassess feasibility, including any equivalent time available. The recommendation may change, remain supported for other reasons, or become conditional.

Check the rationale against its sources and conditions. For a proposed combination of methods, show which tasks can start and finish separately and what they need from each other. For advice, distinguish the grounds for considering an option feasible from the grounds for preferring it. Trace a changed premise to the conclusions it supported. To establish what a recipient understood, examine their response with its help conditions. Agreement, consent, resources and decision authority each have their own grounds.

Use a clear question directly. Further elicitation or justification costs the recipient time when their purpose and the rationale are already known. An unfamiliar request or disagreement can reflect a different intended use or preference. Before inferring a difficulty in the recipient’s understanding, examine what their response establishes. Fisher’s eleven consultations illustrate how both participants can shape the exchange. Axelsson and colleagues distinguish feedback on contact, perception, understanding and attitude. These sources inform dialogue in the examples. Assess any effect on understanding separately. Use the instructional profile when learning is a further purpose.



## EXD.Profiles:3 - Human–AI explanation

Use this profile when a person and an AI system prepare, discuss or revise an explanation, or when an AI system is itself the subject of the explanation. The question might concern its design or how a deployed version produced a particular result. Identify which subject is being explained. An account of a deployed system’s output may need evidence about its version, inputs and operation.

Use the relevant subject grounds and identify the contributions in the exchange. Who proposed the question, supplied a calculation or spotted a missing constraint? Either participant can suggest a change. Trace whose proposal was used, who could adopt it and what each received before choosing. To explain a deployed system’s behavior, use evidence bearing on its actual operation. A fluent self-description or expressed confidence can be reported as an output. Its causal interpretation needs further grounds.

An AI assistant is asked to explain the same two reports: two people have mean 3 and six different people have mean 8. It can use the definition of the mean to recover the total sum and count and give 6.75 for equal individual weighting. If the user changes to equal branch influence, the answer becomes 5.5. Before sharing a result from restricted data, check what the user may receive and what they could infer by combining it with other available information, including any earlier answer (CONF.1 §4.3). Keep 6.75 as the answer to the earlier individual-weighting question. Use EXD.1 or EXD.4 when the intended question needs clarification. The established calculation can answer a direct request.

If the user asks why a deployed predictor returned a particular value, check the record of that prediction. If a comparison matters, did they expect another value or see one on a different run? Follow the request to the model version and input actually used. Check what was changed on the way in and how the reported value was obtained from the output. For a comparison, follow both routes or reconstruct how the expectation was formed. When evidence is incomplete, give the warranted explanation, identify the evidence still needed for an unresolved causal claim and state the limit. The averaging calculation can give the same number without telling us how the predictor obtained it.

For human instruction, an AI assistant can prompt for the learner’s reasoning and preserve the response, any help given and a further attempt when the question needs one. The person’s explanation gives evidence of what they did under those conditions. An assistant can propose an answer to a task in public instructions. Trace each decisive step to the instructions, the task data or the preparation allowed. Try deriving it without anything else the assistant supplied. An added step may be a useful repair. Claims about either performer’s capabilities or mechanisms need evidence about that performer.

For an exchange, identify the current question, its subject grounds and what the participants contributed. For an observed result, identify the performer, its configuration where relevant, and the access and assistance available on that occasion. Distinguish interaction behavior, performance on the immediate task against its criterion, confidence, later retention and decision quality when interpreting evidence.

Social XAI work examines joint question formation, incremental explanation and adaptation. Liao and colleagues and Schmude and colleagues examine ways to recover a user’s task beyond a prepared question bank. Fichtel and colleagues’ 2025 study found more co-constructive behavior with enhanced prompting. The comparison left open whether a particular participant benefited.

Adaptation may help with a changed purpose and may also add turns, reading effort or unsupported claims. Use a correction or existing response to identify what now matters. Give the warranted answer, the repair needed or the open subject question with its conditions. EXD.6 helps assess a worthwhile local change. Use the instructional or technical and advisory profile where a stronger claim depends on its evidence.

## EXD.Profiles:End


# Explanation Design Principles Framework Sources and Edition Notes

## EXD.Sources:1 - Relied-on contributions and their limits

The sources below connect research on explanation, learning and interaction to the stated practitioner use. The worked examples use constructed conditions unless the text identifies an observation from a study.

| Source and access | Contribution adopted or adapted here | Limit on reliance |
| --- | --- | --- |
| [Galbraith and Khalifa, 2026](https://link.springer.com/article/10.1007/s11098-025-02477-8) (especially §§2 and 5) | Their account of how questions shape understanding informs selection and revision of a question in EXD.1 and EXD.4. | The account addresses selected epistemic questions. Assessing whether the explanation is correct, whether a particular recipient grasped it or whether an intervention helped requires grounds for the claim being made. |
| [Fisher et al., 2022](https://link.springer.com/article/10.1007/s13218-022-00787-1) | In eleven consultations the explainer opened with a monologue. Either participant could initiate a later phase. EXD.4 uses this observation when interpreting dialogue. | The timing and duration of phases varied. A preferred schedule or a causal benefit for understanding would require separate evidence. |
| [Axelsson, Buschmeier and Skantze, 2022, §2](https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2022.744574/full) | Feedback can concern contact, perception, understanding or attitude. | Interpret a signal using its content and context. If several recipient states still fit, report the observed signal and the limit on what can be inferred. |
| [Social Explainable AI, 2026, ch. 5](https://link.springer.com/chapter/10.1007/978-981-96-5290-7_5), [ch. 12](https://link.springer.com/chapter/10.1007/978-981-96-5290-7_12), [ch. 13](https://link.springer.com/chapter/10.1007/978-981-96-5290-7_13) | Explaining practices (§5.3), incremental explanation (§§12.3.1–3) and adaptation (§§13.2–3) inform work on contributions from both participants. | Use these AI-oriented accounts for the roles and subject at issue. A learning benefit needs appropriate evidence of learning. |
| [Liao and colleagues, 2021](https://arxiv.org/pdf/2104.03483) and [Schmude and colleagues, 2025](https://doi.org/10.1016/j.ijhcs.2024.103380) | When the user’s purpose is unclear, a question bank or clarification can help identify the needed explanatory support. | The latter study involved 24 participants in two contexts. A prepared list can miss a question material to a different recipient or task. |
| [Fichtel et al., 2025, §§5.4 and 6.4–6.5](https://aclanthology.org/2025.sigdial-1.1.pdf#page=8) | Two prompting conditions with Llama 3.1 70B covered three topics and 277 retained participants. Table 3 separates co-constructive behavior from objective comprehension and ability to apply what was explained. | The Mann–Whitney tests reported no significant difference between conditions on the latter two measures overall. The averages describe the samples. Neither finding establishes equivalent performance. |
| [Hsinmei Liao, 2023](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2023.1241873/full) | Comparisons between a principle and an example and between two examples, with free and component-guided mapping, inform EXD.2. | The groups mapped supplied materials, first freely and then with guidance. [EXD.2 §11](https://fpf.tools/EXD.2:11) distinguishes this comparison from the effect of adding guidance or choosing the materials oneself. |
| [Fiorella, 2023](https://link.springer.com/article/10.1007/s10648-023-09769-7) | Explaining, visualizing and enacting can make different contributions. Modeled, focused and partial guidance inform EXD.2 and EXD.5. | For human learning, choose learner-generated explanation when constructing or revealing the learner’s own reasoning serves the task. |
| [McNamara and Kintsch, 1996](https://eric.ed.gov/?id=EJ538963) | EXD.3 asks what a knowledgeable reviewer supplied when making an inference. | The history-text study motivates a question about preparation. Trace the inference in the intended text with and without the prior knowledge in question. To attribute it to a particular reader, examine what they knew and used. |
| [Larkin and Simon, 1987](https://www.sciencedirect.com/science/article/pii/S0364021387800265) | EXD.3 §4.1.1 compares the operations available to a reader. | Trace the same inference in each form using the information and procedures available. A gain in speed or success requires evidence from the intended users under comparable conditions. |
| [Koedinger, Alibali and Nathan, 2008](https://onlinelibrary.wiley.com/doi/full/10.1080/03640210701863933) | EXD.3 §4.1.1 asks where a change of problem defeats an otherwise useful way of reasoning. | The observed reversal concerns particular algebra problems and students. Establish the boundary anew in another subject. |
| [Haisjackl and colleagues](https://link.springer.com/article/10.1007/s10270-014-0435-z), [Andrao and colleagues, 2025](https://doi.org/10.1016/j.ijhcs.2025.103613) and [Salvaneschi and colleagues](https://www.rescala-lang.com/assets/pdf/2017%20Empirical%20RP%20Comprehension.pdf) | EXD.3 distinguishes familiarity with the wording from the ability to recover a rule's consequences. | The studies concern process constraints, trigger wording for non-programmers and programs after instruction, respectively. Derive what the combined constraints allow, including for different histories that end in the same state (EXD.3 §4.2). Generalizing a finding about performance requires evidence for the tasks and populations concerned. |
| [Mayer, 2024](https://link.springer.com/article/10.1007/s10648-023-09842-1) and [Cromley and Chen, 2025](https://doi.org/10.1016/j.edurev.2025.100730) | Proximity, signaling, segmentation and preparation inform EXD.3’s choices for human instruction. | The synthesis covers 181 studies from 92 Mayer articles from 1990–2022. Use its findings under the applicable learner, task and presentation conditions. The best format or the contribution of repeating information can vary with those conditions. |
| [Zhang and Fiorella, 2024](https://doi.org/10.1016/j.cedpsych.2024.102326) | Guidance to explain a specific error and its correction informs EXD.5. | The [Experiment 2 comparison](https://fpf.tools/EXD.5:11) covers 73 students who acknowledged errors with the correct answer in view. It supports correction and near transfer in that setting. Detecting an error unaided and far transfer remain separate questions. |
| [Tetzlaff and colleagues, 2025](https://doi.org/10.1016/j.learninstruc.2025.102142) and [biochemistry study, 2025](https://link.springer.com/article/10.1007/s10648-025-09993-3) | Task-specific prior knowledge and assistance conditions affect choices of instructional sequence. | The synthesis covers sixty experiments. Decide whether to retain, change or fade help from the particular learner and task. The biochemistry study’s near-transfer results depended on the population. Identify the relevant prior knowledge rather than inferring it from course experience, and seek separate evidence for far transfer. |
| [Mar and colleagues, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8219577/) and [Mengelkamp and colleagues, 2025](https://doi.org/10.1002/acp.70036) | Narrative and expository contrasts and the distinction between comprehension and metacomprehension inform choices of expression and assessment. | Compare genre, content, reading goal and measurement under relevant conditions. Memorability can be an outcome. Subject warrant and an appropriate choice of form have additional grounds. |

Publisher descriptions and contents of books by Brown and Wragg (2001), LeFever (2012), Khalifa (2017) and McCain (2022) identify historical lines of instructional practice, explanatory craft and philosophical inquiry. The sources and limits in the table identify the grounds used for the specific methods.

Use the [Architectural Reference](#explanation-design-principles-framework-architectural-reference) for an explanation of how these source contributions enter the connected practice.

## EXD.Sources:End


# Name and citation



## EXD.Edition:1 - Citation

Anatoly Levenchuk. *Explanation Design Principles Framework*. Cite the edition date. For one method, add its EXD address and title. To identify the wording you used, give a permanent link to the file at the commit you used or to an accessible archived copy. The public framework is available through the [FPF publication repository](https://github.com/ailev/FPF).



## EXD.Edition:2 - Naming settlement

This name applies to the six-pattern Domain Principle Framework and its three use profiles. [FPF E.4.DPF](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e4dpf---domain-and-local-principle-frameworks-whether-and-how-to-author-and-publish) defines its kind. [FPF F.18](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#f18---local-first-unification-naming-protocol) and [FPF F.17](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#f17---make-a-settled-naming-decision-recoverable-for-reuse-unified-term-sheet) supply the naming methods.

**NameCard EXD-NAME-01.** The governed value is the Explanation Design DPF specified by this edition's Architectural Reference, six EXD Methods and Use profiles. Its kind is Domain Principle Framework as constrained by E.4.DPF. Its Tech designation is **Explanation Design Principles Framework**; its Plain designation is **Explanation Design**. **EXD** is the local pattern-address prefix.

The local reference scheme identifies the practice of constructing and adapting explanations for a recipient’s use, including explanatory interaction. It distinguishes the subject, question, purpose, supported account, expression, recipient, contributions and conditions of use. The methods that establish the subject grounds and their results come from the corresponding subject practice. “Explanation Design” names this DPF for that practice.

“Explanation Practice” includes performance but leaves the constructive repertoire less visible. “Explanation and Understanding” names both sides of the relation but suggests a wider subject. The opening scope and dialogue method establish how the chosen name covers both preparation and interaction. Existing FPF and supplying-DPF designations retain their own referents. This is the initial local naming settlement.

Reconsider the name if actual use systematically obscures performed interaction, the governed practice changes or a naming collision makes citations ambiguous. A new citation alone leaves the identity unchanged. If a changed source contribution alters the practice, reconsider the name on those grounds.



## EXD.Edition:3 - Public term row

The [FPF F.17](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#f17---make-a-settled-naming-decision-recoverable-for-reuse-unified-term-sheet) public row gives the designation and prefix needed to cite the framework. Its six method titles retain their ordinary action names. The row states identity, sense, basis, use and currentness claims. The row and the naming settlement are distinct epistemes about the same framework.

| Row field | Value |
| --- | --- |
| UTSRowId; UnificationThreadId | EXD-TERM-01; EXD-NAMING-01, stable local designators. |
| GovernedValueRef; GovernedValueKindRef | This edition's Explanation Design DPF as specified in the Architectural Reference, EXD.1–EXD.6 and Use profiles; Domain Principle Framework under E.4.DPF. |
| SubjectPatternLocator | FPF E.4.DPF. |
| ReferenceScheme | By value: the governed practice constructs and adapts explanations for a recipient's use; subject, question, purpose, warranted account, expression, recipient, contribution and use conditions remain distinct; subject-supplying Methods remain external. |
| UnifiedTechName; UnifiedPlainName | Explanation Design Principles Framework; Explanation Design. |
| NameCardRef | EXD-NAME-01 in Naming settlement, this edition. |
| SenseCellRefs | EXD-SENSE-01: the local scheme above, the expression “Explanation Design”, and the local sense “this Domain Principle Framework for constructing and adapting explanations for recipient use, including performed interaction”. |
| LocalSenseBasisRelation | EXD-SENSE-BASIS-01 relates this edition's account in the Architectural Reference, six Methods and Use profiles to EXD-SENSE-01: that account specifies the named practice, repertoire and boundary. This edition is the basis episteme; its section titles locate the supporting content. |
| RowRationale | The designation supports stable public citation. Its stated scope includes preparation and performed interaction. |
| AdmissibleUse | Refer to this framework and its EXD pattern addresses at this edition and stated scope. |
| RowEditionId | EXD-TERM-01@2026-09-09, an edition designator. |
| CurrentnessCondition | Use the designation while the value and local sense still match the citation. Reconsider an affected use if the practice or repertoire changes or a naming collision prevents identification. Availability of the publication and adequacy of its methods have separate grounds. |

## EXD.Edition:End
