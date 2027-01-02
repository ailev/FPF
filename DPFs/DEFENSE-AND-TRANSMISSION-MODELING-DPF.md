# Defense and Transmission Modeling DPF

**DocID:** `DTM` within **FPF Library**.

A pattern language for explaining how practices continue and spread, how they help or impair work, and how protective action changes those outcomes.

- **Version:** 23 September 2026
- **Edition:** 1
- **Status:** Stable
- **Publication:** [FPF Library — Defense and Transmission Modeling](https://github.com/ailev/FPF/blob/main/DPFs/DEFENSE-AND-TRANSMISSION-MODELING-DPF.md)

Original framework text: © 2026 Anatoly Levenchuk, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party material retains its own terms.

# Table of Contents

## Public units

| Unit | What it helps you do |
| --- | --- |
| [Defense and Transmission Modeling DPF Readme](#defense-and-transmission-modeling-dpf-readme) | Choose a direct entry or retain a longer cross-pattern inquiry. |
| [Defense and Transmission Modeling DPF Architectural Reference](#defense-and-transmission-modeling-dpf-architectural-reference) | Understand the language, its connected use, assumptions and external contributions. |
| [DTM.Reference:1](#dtmreference1---the-working-problem-and-field) | The working problem and field |
| [DTM.Reference:2](#dtmreference2---how-the-language-holds-the-problem-together) | How the language holds the problem together |
| [DTM.Reference:3](#dtmreference3---a-connected-worked-inquiry) | A connected worked inquiry |
| [DTM.Reference:4](#dtmreference4---which-operations-belong-to-the-work-being-protected) | Which operations belong to the work being protected? |
| [DTM.Reference:5](#dtmreference5---what-counts-as-a-useful-result) | What counts as a useful result |
| [DTM.Reference:6](#dtmreference6---rationale-synthesis-and-alternatives) | Rationale, synthesis and alternatives |
| [DTM.Reference:7](#dtmreference7---external-methods-and-publication-use) | External methods and publication use |

## Part I — Dependence, transmission and continuation

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [DTM.1 - Distinguish Dependence, Cooperation and Parasitic Use](#dtm1---distinguish-dependence-cooperation-and-parasitic-use) | Stable | useful dependence; who benefits; whose harm; copied description versus method | FPF A.6.P.RI, C.36, D.3/D.4 |
| 2 | [DTM.2 - Build a Transmission Law from Exposure and Uptake](#dtm2---build-a-transmission-law-from-exposure-and-uptake) | Stable | contact is not adoption; reinforcement; reconstruction; source and recipient | DTM.1; MMP.7/.11 |
| 3 | [DTM.3 - Couple Change Within Carriers to Spread Between Them](#dtm3---couple-change-within-carriers-to-spread-between-them) | Stable | learning changes spread; partner composition; mean hides differences | DTM.2; MMP.18 |
| 4 | [DTM.4 - Find Conditions for Variant Invasion, Persistence and Return](#dtm4---find-conditions-for-variant-invasion-persistence-and-return) | Stable | threshold; persistence; return after intervention; initial conditions | DTM.2/.3; mathematical analysis |

## Part II — Competition, coexistence and diversion

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 5 | [DTM.5 - Separate Selection Within and Among Collectives](#dtm5---separate-selection-within-and-among-collectives) | Stable | within-group gain; aggregate change; counted unit; differential continuation | DTM.1/.2; MMP.16 |
| 6 | [DTM.6 - Model Competition and Facilitation between Variants](#dtm6---model-competition-and-facilitation-between-variants) | Stable | shared capacity; compatibility; joint adoption and continued use after help ends (§4.3); facilitation; indirect release; long-run effects from different initial allocations (§4.4) | DTM.1/.2; MMP.11/.16 |
| 7 | [DTM.7 - Locate Diversion of a Shared Control or Cooperation Mechanism](#dtm7---locate-diversion-of-a-shared-control-or-cooperation-mechanism) | Stable | proxy versus result; access and support; unintentional diversion. What could keep support in place even without a fresh signal? | DTM.1/.2; FPF C.30.LCA; MMP.16 |

## Part III — Protective action and its consequences

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 8 | [DTM.8 - Compare Protective Actions against Continuing or Spreading Activity by Target and Remaining Effects](#dtm8---compare-protective-actions-against-continuing-or-spreading-activity-by-target-and-remaining-effects) | Stable | contact; established activity; consequence; restoration; feasible protection | DTM.1–3; FPF C.32.MWA |
| 9 | [DTM.9 - Model Damage and Feedback from Protective Responses to Continuing or Spreading Activity](#dtm9---model-damage-and-feedback-from-protective-responses-to-continuing-or-spreading-activity) | Stable | costly response; memory; differential sensitivity; protection backfires | DTM.3/.4/.6/.8; MMP.9 for reduction, MMP.18 for coupling; FPF C.30.LCA |

## Links from earlier editions

### “DTM.7:4.5 - Design the smallest consequential correction”

[DTM.7:4.5 - Find where a correction would change the result](#dtm745---find-where-a-correction-would-change-the-result).

# Defense and Transmission Modeling DPF Readme

## Practical entries

These are selected examples. Bring the work, the question and any difficulty you have already observed. If none fits, use the Table of Contents and the direct patterns.

Start with what you need to do with the answer. You might need to explain why an existing practice continues, recommend a change that protects a useful contribution, or establish what the participants actually did. Identify which choices remain yours and what result another participant is to supply. If you use an assistant, describe the work in your own terms. Trace the proposed explanation to the effects on the work and the grounds for them. For a count, check which event each entry represents. Mark any relation the assistant has proposed for you to check. A short causal argument can settle a question. Use a quantitative model when its assumptions and distinctions support the required conclusion.

### DEPENDENCE — A useful service is being called a parasite

- **Situation:** Your work depends on an external contribution, and that dependence is being treated as proof of harm.
- **Question:** What changes for the participants while support is available, if it disappears, and under an available substitute?
- **First useful result or blocker:** A comparison that separates current usefulness, interruption exposure and replaceability, or an identified unknown that changes the decision.
- **Start with:** [DTM.1](#dtm1---distinguish-dependence-cooperation-and-parasitic-use).
- **Stop or return:** Stop if that account settles the question about dependence or the choice at hand. Study spread only when continued uptake or changing dependence remains material.

### Practical-Use Cards

These examples retain longer inquiries across several methods. The repeated wording helps keep their intermediate results and returns together; each pattern supplies the operation itself.

#### INNOVATION — A useful change meets protection

- **Situation:** A proposed practice appears useful, but existing checks or exchange conditions restrict its use.
- **Question:** Which restriction protects needed work, and which change could preserve that work while allowing the useful contribution?
- **First useful result or blocker:** An account of the restriction and the work it protects. For a commission to design a change, a way to retain that work while enabling the proposed contribution, or the unresolved condition that prevents such a design.
- **Mantra:** Trace what the check protects. Try supplying that result another way. Compare who could adopt the change, what they could still do and what it would cost. Distinguish the predicted effects from what actually continued.
- **Start with:** DTM.1 for the work and consequences. Use DTM.2 or DTM.3 when use or a capability to use the practice matters, DTM.6 for interaction, DTM.8 or DTM.9 for protection and DTM.4 for persistence. Follow the dependency that still affects the commission.
- **Stop or return:** An absent capability is not resistance. Return to the subject learning or engineering method; stop the harmful-variant branch if the alleged harm is ruled out. For uncertain consequences compare conditional accounts (DTM.1 §4.4).

#### DIVERSION — Could continuing support conceal a loss?

- **Situation:** A procedure keeps receiving support. Could the basis for continuing it conceal a loss to its users? Look also where users have already reported one.
- **Question:** What could still secure support if the procedure stopped serving its purpose? Is that happening? Does the arrangement help the procedure persist? If it also spreads, what accounts for that?
- **First useful result or blocker:** Identify how a loss could escape notice or what would reveal it. To explain actual persistence, distinguish diversion from the alternatives or say what the evidence leaves open. For a proposed response, compare changes that address the supported cause.
- **Mantra:** Which result is at risk? What sustains support? What could reveal the loss? For an actual loss, distinguish the explanations. Compare responses when a change is needed. Check what persists afterwards.
- **Start with:** DTM.1 → DTM.7 or DTM.5; use DTM.6/.3 for consequential interactions and spread, DTM.8/.9 for response, and DTM.4 for return.
- **Stop or return:** Retain competing explanations if the observation does not distinguish them. A protection proposal needs the actual means and authority to perform it.

#### RECOVERY — Restore a capability without restoring everything

- **Situation:** Removing a harmful arrangement also removes a contribution on which useful work depended.
- **Question:** How can the needed function be recovered and sustained through another tool, method or division of work?
- **First useful result or blocker:** A feasible replacement contribution, its acquisition need and the conditions for its continued use.
- **Mantra:** Follow the work until it needs the lost contribution. Try supplying it from another source or changing how the next step is done. Check access and time through the changeover. To establish recovery, trace what the work actually obtained under the new conditions.
- **Start with:** DTM.8 with FPF C.36.RP; DTM.2/.3 connect acquisition and transmission, and DTM.4/.6 test continuation under the changed arrangement.
- **Stop or return:** A feasible design can complete an order for a replacement arrangement. To establish actual recovery, trace the contribution through the work that depended on it. Records of ordinary work can settle that question. Arrange a further trial when the existing evidence leaves a consequential uncertainty or the trial itself was commissioned.

# Defense and Transmission Modeling DPF Architectural Reference

## DTM.Reference:1 - The working problem and field

A practice can spread without producing its advertised result. A useful tool can create dependence without harming its users. A protective response can preserve one function while disabling another. These situations become difficult when local performance, further transmission and the consequences for different participants are treated as the same thing.

Defense and Transmission Modeling helps researchers, designers and practitioners construct and compare accounts of those relations. It covers recurring mechanisms of continuation, interaction and protection in engineering and cultural work. It is a repertoire of methods used in different combinations, not one compulsory nine-step process.

The relevant object may be a working procedure, learned operation, tool-use arrangement or another variant with a stated continuation criterion. The participant in which it is realized is sometimes called its carrier. That term does not classify the participant as diseased or passive. A person, AI agent, team or technical system may actively reconstruct what it receives; their learning and operating mechanisms remain different.

The language foregrounds the connection between local effects and continued use elsewhere. It abstracts from most technical details of the subject practice. It does not supply clinical interventions, biological experimental procedures, a complete cultural-engineering program or universal rules for controlling populations.

The practical gain is a better located modeling or intervention question: what continues, through which relation, with what consequences, and what a feasible change would leave unresolved. Modeling effort, observation cost and uncertain causal relations limit that gain. If a subject method already supplies the needed answer, use it directly.

## DTM.Reference:2 - How the language holds the problem together

The first part establishes what is being compared and continued. DTM.1 separates dependence from consequences. DTM.2 constructs the transmission event and any reconstruction of the variant. DTM.3 relates change within a participant to further spread and to conditions changed by that spread. DTM.4 distinguishes establishment, maintained use and return after intervention.

The second part explains why variants continue differently. DTM.5 separates changes within groups from their different contributions to what continues. DTM.6 builds the interaction through an actual intermediary. DTM.7 is narrower: it investigates whether a shared recognition or support relation sustains a result incompatible with its intended work. Neither competition nor disagreement automatically makes that last method applicable.

The third part distinguishes protective choices. DTM.8 locates the target of each action; DTM.9 models the response itself, including formation, memory, cost and indirect effects. A changing variant returns to the earlier continuation and interaction questions rather than forcing an endless escalation of protection.

A useful connection carries a result, not just a PatternID. An uptake account supplies an event and its conditions; a coupling supplies how participant state changes that event; a regime analysis supplies a conditional continuation; a protection comparison supplies feasible changes and their residual consequences. When passing the result on, keep those conditions with it. Can the next participant tell whether they still hold?

**Will the protection leave a way to revise it?** Work back from the next decision. Whose work would count as evidence for changing the restriction? Which of those attempts would also show newcomers how to do the work? Compare keeping the restriction, changing who can work together and supplying help with the disputed operation. For each arrangement follow the same assignments through delivery, what each participant could see and what the reviewer could establish in time. Charge the help and the review to the time and means actually available. A successful delivery may teach a method without showing that anyone could yet use it alone. Follow what the next group can do when the help ends. Use DTM.2 §4.4 for changes in who learns from whom and DTM.9 §4.5 for the prospect of changing the restriction.

The actions that make up a team’s work, the contacts through which its members exchange procedures and the units counted in selection or reproduction can have different boundaries. A group in a statistical partition need not be a reproducing collective.

## DTM.Reference:3 - A connected worked inquiry

Consider a group of engineering teams deciding whether to adopt a new method with a different exchange format. Existing conversion permits exchange with old-method partners, but at a cost. Some participants call the resulting delay resistance to innovation; others describe the new format as a threat.

DTM.1 starts with the work and recipients. Suppose the benefit to a switching team is 2 units over the chosen horizon, adoption costs 0.5, and conversion costs 3 times the share of its relevant partners still using the old method. These are constructed values, with all conversion cost borne by the switching team. The unchanged arrangement is the comparison, not a claim of zero existing benefit.

DTM.2 separates hearing about the method from being capable and authorized to use it. If no eligible team encounters it, an attractive gain does not produce adoption. If teams cannot execute the method, a better announcement does not supply that capability.

DTM.3/.6 connect partner composition to the gain from switching. With f the share of relevant partners already using it, the gain is 2−0.5−3(1−f). It is −0.9 at f=0.2 and 0.9 at f=0.8. Before using f for your team, check what you pay to convert (DTM.3 §4.4). One partner might send most of the files. The relation is compatibility-mediated facilitation, not proof that participants irrationally reject novelty. DTM.4 identifies the positive-gain threshold f>0.5, while keeping that comparison separate from a dynamic law of adoption.

An available adapter costing 0.4 and reducing the conversion coefficient to 0.2 gives gain 0.94 at f=0.2. Its engineering method must establish the promised exchange and cost. A change in who bears conversion cost requires recomputing the consequences for both sides.

If an admission check rejects the new format to preserve a required exchange result, [compare retaining the restriction, providing the adapter or changing the receiving work](https://fpf.tools/DTM.8:4.4). Which commitments would still have to be met? If the check changes what its users can learn about compatibility, [could they still justify revising it?](https://fpf.tools/DTM.9:4.5) Use DTM.9 when the response has consequential memory, costs or effects on other useful activity.

Return the answer to the teams’ decision. If a team seeks a positive gain over the stated horizon and one fifth of its partners have switched, the unchanged format is preferable to conversion on the stated terms. A verified adapter can reverse the recommendation if it preserves the required exchanges at the stated cost and the team can use it. What if no team gains by going first? For each team, which of its partners would have to change with it? [Find who could switch together](#dtm643---build-the-dependence-from-the-relation). Check what each could prepare before counting on the others. For a commission confined to explaining the threshold, the conditional comparison already supplies the result. To report adoption, establish who actually changed their work.

## DTM.Reference:4 - Which operations belong to the work being protected?

Which operations constitute this work, and which results or conditions does it use? Follow the result to where someone uses it. Trace back which operations produce it and what each draws on. Where a customer commissioned the work, check what they asked the team to deliver or do. For example, suppose this order requires the team to deliver a result and perform a fresh check on the procedure used in this delivery. The check, the decision it informs and the observation it needs can then be related within that work. The roles in the table describe this arrangement.

| Work in this arrangement | Contribution that must be available | Condition imposed by the whole |
| --- | --- | --- |
| Delivering the required customer result | Subject execution, resources and coordination | Protection must preserve an acceptable way to obtain that result. |
| Selecting and controlling procedure use | Observation, interpretation, decision and authority | A restriction must distinguish what matters under the actual conditions. |
| Carrying out the check | A usable comparison, instruments or data, and competent interpretation | The check must fit the time and capacity available during delivery. |
| Obtaining and interpreting the observations | Sensing or retrieving the data and recognizing the consequential difference | The check cannot assume a distinction that no performer can make under the working conditions. |

Change the commission while keeping the team and time fixed. A check performed for next month’s order might compete for the same specialist without forming part of today’s delivery. A suitable earlier finding may supply the decision about today’s procedure. Using it is part of the current work, while the inquiry that produced it can belong to a different order. Where one operation supplies another with a means of observing, deciding or acting during the work, establish that functional relation before describing layers of the method. Earlier training may have established capability that is available now.

For example, a reviewer may know the difference between a valid and invalid result, yet lack a way to observe it before the delivery deadline. Increasing the number of reviews will not supply that missing operation. Alternatively, the operation may exist but consume the same scarce capacity needed for delivery. Those are different acquisition and operational questions.

FPF B.1.5.EW and C.32.MWA recover which actions constitute the work and where it needs concurrent support. Human capability development, AI training, technical implementation and operational methods supply their own missing contributions. Use the parts and supporting relations established for the work in question.

The reference of protection remains explicit throughout: who is protected from whose action, which result is preserved, and who bears the response's cost. Incoming and outgoing harm are useful questions in safety/security discussions, not an exhaustive definition of those terms. An aggregate collective advantage does not automatically settle a constituent's interests.

## DTM.Reference:5 - What counts as a useful result

A first result can be a bounded relation with a discriminating next observation. To choose the observation, trace what the proposed relation would change in the work or its continuation. Would you be able to observe a difference from what another account allows? For an interaction, try modelling the same work without the proposed link (DTM.6 §§4.4–5). More detailed modeling can help when it changes the explanation, prediction or choice.

For a connected use, follow the result of one inquiry to where the next uses it. Compare what the earlier account establishes with the event or quantity the next account takes for granted. For a team adopting a procedure, follow what reaches the team into its work and any further exchange. For example, a download can precede first use by a month. Then ask:

- Does the account distinguish the continuing variant, its realization and a copied description?
- Does the transmission law refer to the receiving event actually counted?
- Does a coupling retain the participant differences and timescales that can alter the result?
- Are an accounting decomposition, a causal claim and a value judgement kept distinct?
- Does the response act on the proposed target, and are the necessary distinction, means and authority available?
- What result returns to the larger work, and which observation or changed condition would reopen it?

The pattern checklists supply their local tests. These questions concern the combination: independently acceptable pieces may use incompatible events, horizons or resource assumptions.

Common failures have different repairs. Popularity mistaken for usefulness returns to DTM.1. Contacts mistaken for adoption return to DTM.2. A mean participant hiding nonlinear effects returns to DTM.3. Any unfavorable outcome labeled capture returns to DTM.7's alternatives. Stronger protection assumed to be better returns to DTM.8/.9.

The numerical examples demonstrate deductions under stipulated assumptions. They do not establish empirical rates, effective organizational policies or comparative learning gains. A real intervention requires evidence for the subject relations, appropriate authority and the relevant practice's assurance.

## DTM.Reference:6 - Rationale, synthesis and alternatives

The language connects several questions that are often answered in isolation: whether a dependence helps, how a variant is acquired and reconstructed, how local activity affects transmission, why contributions differ across groups, and what protective action changes.

It retains distinct methods because their first results and return conditions differ. An exposure law cannot supply the consequences of supported work. A decomposition of selection cannot identify a diverted control relation. Distinguishing intervention targets cannot replace modeling a response's memory. Their composition makes it possible to revise one account without discarding the others.

A supplied population model is a serious cheaper alternative when its entities, event law and parameters already fit the question. Use it. Generic mathematical modeling is sufficient for representation, analysis and testing once the consequential subject relations are supplied. DTM helps when constructing and connecting those relations is itself the repeated difficulty.

Biological and epidemiological sources contribute mechanism distinctions, not classifications of cultures or people. The source comparisons in the relevant pattern bodies identify what is adopted, adapted and limited:

| Contribution to the synthesis | Where it changes the method | Retained limit |
| --- | --- | --- |
| Separate coupling or replication from contribution to useful work | DTM.1; competing positions on cognitive offloading are compared there | State labels and chosen scores do not establish harm. |
| Distinguish contact, uptake, reconstruction and interaction between change within participants and spread among them | DTM.2/.3/.6 | Human learning, AI training and biological establishment need different subject laws. |
| Separate counted units and causal selection | DTM.5 | Contribution counts are not automatically reproduction of collectives. |
| Recover a shared control or support relation | DTM.7 | An architectural analogy does not prove capture or intent. |
| Separate protection targets and include response effects | DTM.8/.9 | Lower local consequence need not mean lower transmission or lower harm elsewhere. |
| Relate continuation to compatibility and allocation of costs | DTM.3/.4/.6 | Historical equilibrium results do not supply a current adoption mechanism. |

The synthesis does not presume independence is always preferable, novelty is harmful, collective growth overrides individual consequences, or every defense is an obstacle. These are possible biases in the question being modeled. Restoring affected parties and feasible comparisons makes them inspectable.

Reopen a method when a relied-on source changes a consequential claim, a supported mechanism no longer fits the practice, an omitted interaction reverses the choice, or an existing subject method resolves the whole question with less burden. A new publication date alone is not a reason to replace a working account.

## DTM.Reference:7 - External methods and publication use

These contributions remain external to DTM. The links return to the supplying public frameworks; search the stated PatternIDs within them. Use the currently available body that still supplies the described result, and revisit the combination if that relied-on content changes.

| Supplying framework | Content relied on | Receiving use and condition |
| --- | --- | --- |
| [FPF Core](https://github.com/ailev/FPF/blob/main/FPF-Spec.md) — A.6.P.RI, C.36, C.36.RP, D.3/D.4 | Reference restoration, cultural continuation and recovery, ethical claims about affected parties and responses to conflicts between those claims | Establish the participant, consequence and cultural relation before characterizing harm or recovery. |
| FPF Core — C.30.LCA, C.32.MWA, B.1.5.EW | Layered control and simultaneous Method participation | Needed when the explanation or action depends on those relations; a contact network alone does not establish them. |
| [Mathematical Modeling (MMP)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md) — MMP.7/.9/.11/.16/.18/.19 | Observation model, state and law construction, distinguishing explanations, coupling, reduction, counterfactual comparison | Supplies the modeling operations. A subject-supported mechanism and the conditions of causal comparison must still be available. |
| [Mathematical Thinking (MATH)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-PRACTICE-DPF.md) and [Computational Thinking (CMP)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md) | Construction, analysis and computational execution of the chosen model | Use the methods needed by the actual representation; a qualitative first result need not require a simulation. |
| [Economic Reasoning and Coordination (ECO)](https://github.com/ailev/FPF/blob/main/DPFs/ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md) — ECO.8 | Coordination, authority and cost-bearing distinctions | Relevant to the compatibility and institutional cases; utility comparison does not establish permission to change an arrangement. |
| [Operations Management (OPS)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md) — OPS.10/.19 | Usable capacity under the required service conditions; reconciliation with other operating work | Use these results in DTM.8 when limited resources change the protective effect or displace other commitments. |
| [Human Capability Development (HCD)](https://github.com/ailev/FPF/blob/main/DPFs/Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md) — HCD.6/.9 | Representative human practice, an attempted action, feedback and retry | Use when acquisition requires more than exposure. The subject movement or work method supplies the technique; HCD.11/.13 address performance and retention or tool dependence when stronger capability claims are needed. |

The subject practice must additionally supply the actual work method, observation, technical feasibility and limits. A model can identify a missing contribution; it cannot create a skill, sensor, adapter or permission by naming one.

DTM is published as its own domain framework in FPF Library. It supplies methods for inquiry and intervention concerning how practices persist and spread. It relies on FPF Core and the Foundational Thinking methods; it does not change their general definitions. Its Parts group publication content rather than declaring three new disciplines.

This file contains the framework's practical entry, whole-language account and nine pattern bodies. Cite a body by its DTM PatternID, retaining the edition when a changed body could affect the use.

## DTM.Reference:End

# Part I — Dependence, transmission and continuation

## DTM.1 - Distinguish Dependence, Cooperation and Parasitic Use

**Type:** Method
**Status:** Stable

### DTM.1:1 - Problem frame

**Use this when** a spreading practice, component or tool relies on other participants' resources and someone concludes that this dependence makes it harmful—or that its popularity makes it beneficial.

A team using an external reasoning service may deliver better results while losing an alternative way to obtain them. A new exchange standard may help its users while imposing conversion work elsewhere. A teaching technique may be copied widely without producing the ability its learners wanted. In each case, determine what continues or spreads and what changes for those who support and use it.

The first result is a small account of the dependence and its consequences under a stated comparison. It lets the participants distinguish useful support, cooperation, extraction at another's expense and an unresolved relation before choosing a response.

For a routine purchase with known service conditions and no question about continuation or spread, use the applicable procurement or operational method. This method is useful when the relation itself is being misclassified.

### DTM.1:2 - Problem

Dependence, replication advantage and useful work are different relations. A method description can be copied while competent performance disappears. A provider can gain more customers while those customers also gain. A variant can persist because it brings benefits, because alternatives are inaccessible, or because its continuation is rewarded even when the work suffers.

Classifying the whole situation as “parasitism” conceals which of these mechanisms would have to change. Conversely, calling it “cooperation” can conceal a cost transferred to someone outside the comparison.

### DTM.1:3 - Forces

| Force | Tension |
| --- | --- |
| A decision is needed | Consequences may be partly known and differ by participant or horizon. |
| External support extends capability | Losing access or replaceability can also remove a needed capability. |
| Variants must be recognizable | A copied description, learned operation and installed device preserve different things. |
| A collective result matters | It does not automatically override the interests of its members or neighbours. |

### DTM.1:4 - Solution

**Name what continues, recover what supports it, compare the consequences, then characterize the relation.**

#### DTM.1:4.1 - Identify the variant and its continuation

Choose the unit whose continuation is in question. For a working practice, distinguish the method used, a description of it, its competent execution and the participants capable of teaching it. For a device or program, distinguish installed instances from the design and its revisions.

To decide what counts as continuing the practice, take the work someone will rely on. Could they get the same output while skipping a step they must perform or learn? Include that step in deciding which later attempts count. For a question about circulation of a text, use the text itself. A short operational distinction may suffice: “a report prepared with this procedure and checked against independent measurements,” rather than “the same culture.” Where learning changes the method, retain that change for DTM.2.

Who performs the work? What lets them continue? Trace how the provider, allocated time, communication channel or archive contributes where it matters.

#### DTM.1:4.2 - Recover the enabling relation

Follow the recipient’s work with the available inputs, leaving the disputed support out. If the work stalls, trace what the first blocked step used back to the source. If it still finishes, try each later choice the recipient was to retain. Could the team prepare once and then honour whichever of those choices the recipient makes? Find where the missing support first limits the options or forces an earlier commitment. Consider other ways to finish the work too. Describe the resulting loss and whether another available contribution could replace it. Distinguish dependence on one supplier from dependence on the kind of contribution.

If a substitute exists, check whether the recipient can transfer what it needs to use it. Where portability is the obstacle, consider changing the representation. The recipient may also change the practice or accept the dependence for this use (§5.1).

**Could we still check the work ourselves?** Take a result the supplier would normally return. Which errors or changes of circumstances must the team detect? Could the team receive the same answer in one situation where they could use it safely and another where they must correct it? Trace what else they could use in time to distinguish those cases, decide what to do and act (DTM.8 §4.4). A second supplier may rely on the same evidence. A participant may know how to check and lose access to the records. Which checks must each participant be able to make? If the supplier stopped during the work, could the team still combine the contributions in time?

To design a change, find where a needed operation first becomes impossible or passes to someone else. If using AI leaves no occasion to practise that operation, try changing the order of work. A learner who must choose what to verify could do so before seeing the suggestion. Where the check is prescribed, what part of carrying it out or correcting the result must the learner still do? Keep any help due. If only the grounds are missing, try changing what the supplier must return. Could a different division of work keep the needed skill in use? For a second supplier, trace both services back to anything that could disable them together. Compare these arrangements with continuing as before and with doing without the service. Which could the team prepare **before** it knows what it will lose? Check the work due during the change as well as what the team could do afterwards (DTM.8 §4.5).

When withdrawal would disrupt the work, ask what follows from the terms, capacities and alternatives already established. Check which uses the terms would still permit after withdrawal and which the recipient could actually carry out with the resources left. For a result that already reached its recipient, ask whether the proposed change could still affect its use. Where the model leaves consequential alternatives open, use a justified comparison, narrow the conclusion or state the remaining uncertainty. A conclusion about dependence under withdrawal and a claim of harm during supported use have different premises.

#### DTM.1:4.3 - Compare results for the affected participants

Recover whose result matters, for which work and over what horizon. A.6.P.RI helps repair expressions such as “our benefit,” “the system is safe” or “they are dependent.”

Choose a feasible comparison: continuing the present arrangement, using an available alternative, or changing one contribution. For each materially affected participant, retain useful output, required expenditure, exposure to failure and capacity for later work where those differences matter to the comparison or the choice. The relevant domain methods define and measure these quantities.

A difference is meaningful only against that comparison. If a provider bears a conversion cost in one arrangement and the customer bears it in another, keep both allocations visible. Do not place the cost in an unnamed total and then attribute the resulting advantage to each participant.

For a claim about use, start from the occasions on which the practice could make a difference. For a mean per occasion, divide the occasions into disjoint groups that together cover them all. Weight each group's mean by its share of the occasions (DTM.3 §4.4). A change in the mix can alter the result even when each group's mean stays fixed. Include occasions where a missing partner prevents use. For a rate over disjoint groups with additive outputs and exposures, weight each group’s rate by its share of the denominator. Multiplying a group rate by its positive denominator recovers that group’s contribution to total output. Resolve overlaps and any undefined rates before using this calculation (§5.2).

**What changed in the participants’ ability to do the work themselves?** Compare the same tasks with the same permitted help. Vary the results of independent work in each group as far as the evidence allows, keeping the shares of users fixed. Reconstruct the overall result each time (§5.2). If it can rise or fall relative to the earlier practice, the shares leave the direction open. To draw that conclusion about a full history of use, keep that history fixed too. An improving mean can still hide losses for some participants. Compare what those participants could decide, check and change before and afterwards, including what they had to do before any suggestion. Use HCD.11 and HCD.13 for human capability.

To distinguish a change in training from a change in how participants use AI, compare the training arrangements under the same way of working and the ways of working under the same training, where feasible. Could either effect depend on the other choice? To attribute a change, establish what would have happened under the relevant alternative (C.28). If only the combined change is supported, limit the conclusion to that combination. If the team can still check the result, correct errors and change suppliers, what other commitments could suffer? If the only objection is that the practice is unfamiliar, that alone supplies no reason to suppress it on grounds of harm.

When consequences remain unknown, identify the missing relation that changes the conclusion. It may be sufficient to proceed under two conditional accounts. Complete any required check. For optional investigation, weigh what it could add to the finding or decision against its cost.

#### DTM.1:4.4 - Relate continuation to consequences

Now compare the variant's continuation with the effects just recovered.

| Observed or modeled relation | Working characterization and consequence |
| --- | --- |
| Continuation depends on another contribution, while effects are unresolved | Dependence is established; usefulness and harm remain open. |
| Participants support one another’s work | Identify who contributes what to whose result and how they work together. Two beneficiaries of the same supplier may each cooperate with the supplier and have no part in one another’s work. |
| A variant or participant gains continuation through another's resources while impairing that other's stated work | Parasitic use is a candidate explanation of this relation. Identify the causal extraction or diversion; disadvantage alone does not establish it. |
| Effects change with access, scale, time or allocation of costs | Retain a conditional relation; model the condition that changes its character. |

These are not permanent types of people or organizations. Several relations may coexist: cooperation between two participants can impose harm on a third. The description also does not settle what intervention is legitimate; the applicable agreements, rights and decision methods do that work.

The minimal output can be one sentence: “This procedure depends on the shared service, improves current output while the service is available, and leaves the team without a tested substitute.” That is already enough to consider a substitute or a different assurance arrangement without calling either participant a parasite.

#### DTM.1:4.5 - Choose the next modeling question

Use DTM.2 when the uncertainty concerns adoption or further transmission; DTM.3 when participants change through use and thereby change transmission. Use DTM.5 for a conflict between within-group and between-group change, and DTM.7 only when a shared mechanism may be serving a different result.

If the comparison removes the alleged harm, stop the harmful-variant branch. If only the choice among already understood arrangements remains, return to the existing selection and improvement methods. A new dynamic model is not required to preserve an already sufficient conclusion.

### DTM.1:5 - Archetypal Grounding

#### DTM.1:5.1 - A service improves work but concentrates dependence

Consider a hypothetical team whose old process yields 10 acceptable analyses per week. With a service it yields 14 at an additional cost affordable for the work. During an outage of that service, the old process could still deliver 10 under the stated conditions. The new process delivers 4 without a substitute. A tested substitute can deliver 9.

The method produces three separate comparisons. Current supported output improved by 4. Current outage exposure is larger than before. Replaceability would reduce that exposure, but would not preserve all normal output. None of these differences alone proves exploitation. Trace which of the recipients’ tasks could still proceed with four analyses a week and which with nine. Check the deadlines, any service commitments, the terms of supply and the cost of substitution before recommending a change.

If the supplier benefits from continued use, that fact also does not settle parasitism: both parties may benefit. Evidence that a supplier deliberately obstructs portability would introduce a further causal claim, not retroactively change these numerical comparisons.

#### DTM.1:5.2 - The same spread permits opposite evaluations

Suppose 30%, 25% and 45% of a team use three different ways of working. The manager wants to know how the team’s output compares with the previous arrangement on two tasks. In this comparison every participant spends the same time on each task, so the population shares also give the shares of working time. For each task, take the old number of accepted results per hour as its own baseline of 1. On the first task the three modes deliver 1, 0.5 and 0.1 times that baseline. Weighting those rates by the shares of hours gives 0.47 of the old rate. On the second task, with the same shares of hours, rates of 1, 1.4 and 0.9 times its baseline give 1.055 of its old rate.

Output per hour falls on the first task and rises on the second. For each actual task, weight each mode’s rate of acceptable results by its share of hours on that task. If the time spent differs, a head count can give the wrong weights.

#### DTM.1:5.3 - A remembered movement is not the promised capability

A learner can recall a turn sequence and depend on a teacher's cues while still failing to coordinate balance and timing. Separate the transmitted description, the cue-supported execution and independent execution under the intended conditions. The dependence may be useful temporary support. Calling it harmful before comparing learning outcomes would obscure the missing coordination method.

The next inquiry concerns the relevant bodily, rhythmic and learning methods. DTM does not infer a physical cause from the learner's difficulty.

### DTM.1:6 - Bias-Annotation

The word “parasite” can turn a disputed comparison into an apparent natural classification. Keep the claim about a specified relation and its effects. An evaluator's preferred independence is not automatically the participant's objective.

A focus on immediate output can hide future exposure; a focus on unaided performance can hide the value of reliable tools. Compare both only when the receiving work requires them.

### DTM.1:7 - Conformance Checklist

- The account distinguishes the continuing variant, its realization and the participants or means supporting it.
- Withdrawal or substitution bears on dependence; a separate comparison bears on usefulness or harm.
- Each material consequence has a recipient, horizon and feasible comparison.
- A parasitic-use claim names the enabling or diversion mechanism and the impaired work, rather than relying on unfamiliarity or popularity.
- Unknown effects and conditional changes remain visible; the next action does not require a settled moral label.

### DTM.1:8 - Common Anti-Patterns and How to Avoid Them

**Dependence is damage.** Replace the inference with the enabling relation and a comparison of supported, interrupted and alternative work.

**Spread is approval.** Adoption can follow from lack of alternatives (§2). For a claim of approval, look for an attributable endorsement of this use. For a claim of benefit, compare the work with and without it under §4.3.

**The organization benefits, so everyone benefits.** Restore recipients and cost allocation before combining outcomes.

**Classify first, explain later.** Describe the enabling relation and effects first; retain an unresolved characterization when the evidence does not select one.

### DTM.1:9 - Consequences

The participant can choose what to preserve, replace or investigate without treating every dependence as failure. The account can also expose a conflict hidden by an aggregate improvement. It costs more than assigning a label, but may finish with a few sentences instead of a population model.

### DTM.1:10 - Rationale

Continuation and useful work answer different questions. Their separation makes it possible to understand cooperation, exploitation and changing relations with the same method while retaining the differing causal mechanisms. The comparison is supplied by the actual work, not by an assumption that autonomy or collective growth is always preferable.

### DTM.1:11 - SoTA-Echoing

[Solé et al., *Large-Language Models as a Cognitive Virus* (2026 preprint)](https://arxiv.org/abs/2609.03344) distinguish dynamics of coupling states from an illustrative competence measure. This method adopts that separation, without taking their state names as diagnoses or their chosen scores as universal measurements.

[Fields and Levin, *Cognitive Offloading Is a Cognitive Universal* (2026 preprint)](https://www.preprints.org/manuscript/202607.0507) provide a competing starting point: external support is not inherently a defect. The method uses that challenge to the independence default; it does not require the paper's stronger universal physical claims.

[Koonin, *The first major transition* (2026 preprint)](https://arxiv.org/abs/2608.22348) distinguishes replication autonomy from contribution to a collective in its early-life model. This supports keeping the two questions separate; it does not establish the corresponding cultural relations.

The subject-level synthesis here compares enabling dependence, continuation and consequences. C.36 supplies cultural relations, and A.6.P.RI the reference repair. D.3 helps explain which ethical claims about the affected parties are in tension. D.4 helps assess responses to that conflict. None alone establishes the subject-specific effects, which remain a modeling and evidence question.

### DTM.1:12 - Relations

- **DTM.2** constructs adoption and variant-change laws after the continuing unit is identified.
- **DTM.3** connects participant change and further spread.
- **DTM.5** distinguishes selection within and among collectives; **DTM.7** investigates a particular diversion mechanism.
- **DTM.8/.9** use the identified consequences to model protective action and its feedback.
- **C.36**, **A.6.P.RI**, **D.3/D.4** retain their general cultural, reference and conflict contributions.

### DTM.1:End

## DTM.2 - Build a Transmission Law from Exposure and Uptake

**Type:** Method
**Status:** Stable

### DTM.2:1 - Problem frame

**Use this when** a model predicts the spread of a way of working from contacts, messages or downloads, yet these events do not reliably produce use.

A standard can reach a group that lacks permission to adopt it. A demonstration can reach a learner who cannot yet perform its coordinated movement. A prompt can be copied into an AI workflow and then altered before it is executed. These differences change both the amount transmitted and what continues.

Build a law connecting observable exposure, uptake and the resulting variant. The first result is a defensible expected flow or transition probability, with the unresolved factors retained. It can be qualitative when the next decision needs only the missing condition.

A reliable count of recorded views can settle how many such views the notice received. To establish that a person in the intended group saw it, check what the counter registers, whose views it can include and whether the record or another observation establishes exposure for that group. Do not expand it into a model of competence or use unless the receiving question needs that result.

### DTM.2:2 - Problem

A single “transmission rate” can combine contact, exposure, opportunity, willingness, successful performance and later continuation. It may fit one data series while giving the wrong answer when teaching, permissions, compatibility or access changes.

Adoption and faithful copying also differ. Two practices can have equal uptake and very different future composition because recipients reconstruct or combine what they receive.

### DTM.2:3 - Forces

| Force | Tension |
| --- | --- |
| Few parameters are convenient | A parameter that combines different mechanisms may not survive the proposed change. |
| Contacts supply information | Repetition, independent endorsement and conflicting advice can change its effect. |
| A variant needs a traceable identity | Learning and adaptation may be productive transformations rather than copying errors. |
| Events must be observable | Available records often show publication or access, not performance. |

### DTM.2:4 - Solution

**Define the receiving event, reconstruct the path to it, then compose uptake with the resulting variant.**

#### DTM.2:4.1 - Name the event to be predicted

Choose an event that answers the work question: first trial, successful execution under named conditions, continued use over an interval, or ability to teach another participant. Distinguish these when one may occur without the next.

Specify who can undergo the event and the opportunity over which its probability or rate is measured. For a weekly adoption count, identify the groups not already using the practice and what counts as a first use during that week. For a transition between two working methods, identify both starting and receiving states.

Return to DTM.1 if “the variant” sometimes means the description and sometimes the performed method. MMP.7 and MMP.16 help model what records actually reveal and choose observations that distinguish competing event definitions.

#### DTM.2:4.2 - Recover exposure and the conditions of uptake

Trace how a recipient encounters an actionable variant. A contact matters only through what it makes available. Identify any condition whose absence prevents the receiving event: a needed capability, usable tool, compatible interface, time or authority, for example.

For one period let E be relevant exposure, G the required opportunity or support and U the uptake event through this route. If U requires both and P(E∩G) = 0, then P(U) = 0. Otherwise, when U requires both, use the chain rule

~~~text
P(U) = P(E) × P(G | E) × P(U | E,G).
~~~

Each factor refers to the recipients reaching that step. If independent invention or another channel can produce the same first use, count that use once. Distinguish exclusive paths, including joint contributions, or estimate the probability of their union.

A brief account such as “the group saw the method but cannot run the required tool” may finish this step. Estimate numerical terms only when they change the next use.

#### DTM.2:4.3 - Choose a contact law that matches the mechanism

Track those who have yet to adopt. If, in each of n periods, a recipient’s probability of uptake conditional on no earlier uptake is p, allowing for missed opportunities, the chance of still having no uptake is multiplied by 1−p each time. Uptake by period n has probability 1−(1−p)^n. One sufficient model is n independent opportunities, each of which would lead to uptake with probability p if the recipient had yet to adopt. A rate among those who attend can miss absences and exits.

When uptake needs reinforcement, use the relevant history: distinct supporting neighbours, repeated successful demonstrations, trust, resource availability or a shared commitment. Give repeated and independent sources the effects supported by the case. Repetition may cease to add information, and another contact can discourage uptake.

For a threshold, group the possible histories by whether they reach it. To predict uptake, average the conditional chances of uptake over the distribution of histories. For discrete histories, add the probability of each mutually exclusive history multiplied by its conditional chance of uptake. To predict only whether the threshold is reached, use the probability of the qualifying group. For a fixed number of independent yes-or-no opportunities with equal probability, all sequences with the same count have equal probability. Multiply the probability of one such sequence by the number of ways to place its successes.

For an eligible recipient, the first-use hazard h gives probability approximately hΔt in a short interval Δt. At constant h with no other exit this gives 1−exp(−hΔt). A competing exit shortens the opportunity. With only uptake and one competing exit, constant hazards h and d per unit time and h+d positive, the probability of uptake by t is the probability of leaving eligibility times the share leaving through uptake, `(1−exp(−(h+d)t)) h/(h+d)`.

To construct the population flow, count the eligible recipients once. In an illustrative fixed population of N participants, with fraction f already using the variant, homogeneous mixing may support an eligible recipient's hazard h=βf. Then:

~~~text
eligible recipients S = N(1−f)
new-uptake flow J = S h = N(1−f)βf          [events per unit time]
flow of population share j = J/N = βf(1−f) [share per unit time].
~~~

For example, if an eligible recipient encounters others at instantaneous rate c, a fraction f of those encounters are with users and the chance of uptake on such an encounter is q, the resulting uptake hazard is c f q. Here β = c q. The factor 1−f belongs to the eligible population, not again inside its per-recipient hazard. This is one two-state construction, not a universal law. Network, institutional or broadcast exposure may require recipient-specific hazards; sum those over the actual eligible set. New participants, departures and return to eligibility require their own transitions.

If competing variants or mechanisms could explain the same uptake, compare their predictions under the proposed change. Keep the rivals and any conclusion they support in common. If distinguishing them matters, use MMP.16 to check what existing records settle and which further observation, if any, could resolve the question. A fitted contact coefficient does not establish the missing mechanism.

#### DTM.2:4.4 - Describe what the recipient obtains

After determining uptake, specify whether the recipient preserves, reconstructs or combines variants. Compare what reached the recipient with what they took up or could reconstruct on the assumptions of the model. For the proposed procedures, derive the moves each allows from the same starting material. A move permitted by only one shows a difference. Where continuation depends on who chooses or teaches a step, follow what reached each participant before that choice. Could the recipient select the step on fresh work with the help that will remain, or only carry out a selection supplied this time? Use that distinction when deciding which variant to count (§4.1). For a claim about actual use, look for evidence of such a choice in the work. A move both allow can leave attribution open. Consider a new task only if it could settle a worthwhile remaining question. Check what the instructions or a helper supplied before attributing a revision to the learner. State which source, circumstances of reception and event your account of the change covers.

For discrete alternatives let K(i|j) be the probability that uptake from source variant j yields recipient variant i. Include an unclassified outcome whenever it is possible, or restrict both K and the incoming flows to classified uptake. Each source column sums to one. With accepted flows, failure before uptake has already reduced those flows. Include refusal in K only if starting instead from encounters before acceptance.

Use the source mix among accepted events. The source population alone need not have that mix (§5.1). Before forecasting a change, check who would now take up each source variant and with what help. If groups reconstruct it differently, divide the accepted events into groups so each event counts once. For each source and group multiply the expected number of accepted events by the chance that such an event gives the receiving variant under the new conditions. Use the chance over accepted events, so occasions with more events count for more. Skip combinations with zero expected count. Add the products. This gives the expected number of receptions of that variant. Retain an old chance only with grounds for its use there. For a group previously absent, try the full range of plausible responses before deciding whether you need a new estimate. Let j identify the source variant or combination and, when needed, the recipient group. With expected accepted flows a_j and each uptake counted once, the expected receiving flow is:

~~~text
b_i = Σ_j K(i|j) a_j.
~~~

This does not require copying fidelity or a fixed biological analogue. A revised procedure may be a useful result. When several sources jointly produce one method, replace the single-source column with a rule conditional on that combination. An unchanged title does not demonstrate an unchanged method.

#### DTM.2:4.5 - Connect observation and further transmission

Trace a recorded view or attempt to what triggered the entry. Check who could have made it, whether retries create more entries and which attempts could go unrecorded. State which records support each count or estimate. A download can identify access, a trial can identify attempted execution, and an independently checked result can support a performance claim. None automatically supplies the next event.

If uptake changes the recipient's ability or incentive to transmit, hand that dependence to DTM.3. If recipients stop using the variant, represent that transition separately from failure to adopt. The output is the event account plus the resulting law and its source of uncertainty; it is not a requirement to estimate every possible parameter.

Stop when the law supports the intended comparison. Return to the event path if a proposed intervention changes a factor that the current rate had combined with others.

### DTM.2:5 - Archetypal Grounding

#### DTM.2:5.1 - Transmission can reconstruct the practice

Suppose 100 eligible groups face a modeled one-period uptake probability of 0.3. Count one source per first use. Given uptake, suppose the source uses A with probability 0.6 and B with probability 0.4. We expect 30 first uses in all, 18 from A sources and 12 from B sources.

Among first uses from A, suppose the recipient retains A with probability 0.9. Among first uses from B, the probability of producing A is 0.2. The other outcomes yield B. The receiving flows are:

~~~text
A: 0.9 × 18 + 0.2 × 12 = 18.6
B: 0.1 × 18 + 0.8 × 12 = 11.4.
~~~

These are expected counts, not fractions of a particular person. Thirty uptakes do not mean thirty faithful copies. If accepted encounters favour one source differently, use their composition rather than the source population's composition.

Tool access may change uptake. Teaching the operation that distinguishes A from B may change K, the probabilities of reconstructing either variant. Check the two effects separately.

#### DTM.2:5.2 - Reinforcement is a different law

In a constructed three-neighbour case, each neighbour independently provides a relevant endorsement with probability 0.4. If one endorsement is sufficient, the chance of reaching that threshold is 1−0.6³=0.784. If two are required, it is 3×0.4²×0.6+0.4³=0.352.

Both numbers concern the specified endorsement condition, not actual adoption. A recipient may still lack resources or choose not to proceed. Without independence the three individual probabilities alone no longer justify the binomial calculation. Use the probabilities of the joint histories (§4.3). Three repetitions from one source need not be independent endorsements.

The useful result is a choice between mechanisms to investigate, rather than adjusting one transmission coefficient until both stories appear to fit.

#### DTM.2:5.3 - A demonstration reaches learners without supplying coordination

A dance workshop distributes a turn demonstration. A view count records what the platform calls a view. It can measure exposure among these learners if its coverage and counting rule support that interpretation. A learner's attempt, successful execution with a cue, uncued execution and later teaching provide different events.

If learners miss the coordination, more views may leave performance unchanged. Use HCD and the movement method to arrange practice and feedback. Assess the change in the selected task, keeping the help available explicit. Distinguish difficulty performing the turn from unwillingness to try.

#### DTM.2:5.4 - A recipient hazard becomes a population flow

Suppose N=100, f=0.2 and β=0.5 per week. There are 80 eligible recipients, each with current hazard 0.1 per week. The instantaneous new-uptake flow is therefore 8 events per week, or 0.08 of the population per week.

If the total expected flow stays close to 8 first uptakes per week over 0.1 week, expect about 0.8 in that interval. With constant uptake hazard and no other exit during that interval, it is 80[1−exp(−0.01)], approximately 0.796. Counting the remaining fraction again would incorrectly reduce the instantaneous flow to 6.4 events per week. If uptake materially changes f during the interval, evolve the changing state rather than holding its initial hazard fixed.

### DTM.2:6 - Bias-Annotation

A convenient event can displace the intended result: copied prompts and watched demonstrations are easier to count than retained competence. Preserve the receiving event even when its measurement is harder.

Do not treat every reconstruction as decay. Compare what the new variant enables before assigning a copying-error interpretation.

### DTM.2:7 - Conformance Checklist

- The predicted event, eligible population and interval are stated.
- Exposure, opportunity and uptake remain separable where an intervention can change them differently.
- Multiplicative factors have appropriate conditional meanings; contact independence is not silently assumed.
- The resulting variant is linked to accepted source flows, including reconstruction or combination when relevant.
- Observed records are connected to the events they actually establish.
- The output states the conditions under which the law can be reused and what change requires reconstruction.

### DTM.2:8 - Common Anti-Patterns and How to Avoid Them

**One click equals adoption.** Select the receiving event before choosing a convenient record.

**Every repetition is an independent trial.** Recover the source and history of the encounters.

**Uptake means copying.** Add the resulting-variant rule after uptake; do not hide it inside a contact count.

**A fitted rate explains the mechanism.** Trace the events behind the rate. Could different chances of reaching each step give the same total (§4.2)? Keep accounts that predict different effects of the proposed change.

### DTM.2:9 - Consequences

The model can distinguish increasing access from enabling performance or changing what is learned. It also shows when an intervention cannot affect the bottleneck it claims to address. More event distinctions require evidence; keep only those that alter the receiving comparison.

### DTM.2:10 - Rationale

A law of transmission connects a source opportunity to a recipient change. Exposing that construction makes it possible to revise the appropriate factor when conditions change. Composing uptake with reconstruction preserves the possibility of cultural development instead of reducing it to faithful replication.

### DTM.2:11 - SoTA-Echoing

[Centola, *The spread of behavior in an online social network experiment* (2010)](https://pubmed.ncbi.nlm.nih.gov/20813952/) is a historical experimental counterexample to universally treating social adoption as independent simple contagion. It motivates the reinforcement branch, not a universal threshold or the illustrative numbers above.

[Zilio et al., *Co-circulation and co-infection: parasite interactions across scales* (2026)](https://doi.org/10.1016/j.tree.2025.12.002) distinguish contacts, transmission and establishment and examine their coupling. The method transfers that separation of events; it does not transfer biological event probabilities into cultural practice.

C.36 supplies creation, transmission, reconstruction and selection as distinct cultural relations. MMP.7/.16 supply the observation-model work. The contribution here is to construct the subject-specific event path and compose uptake with the resulting variant, using those providers.

### DTM.2:12 - Relations

- **DTM.1** identifies the continuing variant and affected participants.
- **DTM.3** connects the adopted practice with changes in participants and further spread.
- **DTM.4** analyzes the resulting dynamic regimes.
- **DTM.6** handles interaction that changes exposure, uptake or persistence.
- **C.36**, **MMP.7/.16** and the applicable learning methods retain their distinct cultural, measurement and capability contributions.

### DTM.2:End

## DTM.3 - Couple Change Within Carriers to Spread Between Them

**Type:** Method
**Status:** Stable

### DTM.3:1 - Problem frame

**Use this when** a practice changes its participants, and those changes affect whether, what or how they pass it on—or when wider adoption changes the conditions under which participants can use it.

A learner becomes able to demonstrate a method only after practice. Growing adoption can overload shared teaching support. An installed standard changes which exchanges need conversion. A model that holds these conditions fixed can therefore predict the wrong continuation even if its separate local descriptions are reasonable.

Identify how a change in a participant affects spread, how spread affects participants, or how both effects interact. Trace each effect that matters over the chosen period to the state or event it changes (§§4.1–4.3). The resulting account may be two connected ordinary sentences or a small mathematical model. Use MMP.18 for the general work of reconciling mathematical descriptions once these subject relations have been identified.

If participant change has no material effect on the receiving question over its horizon, retain the simpler transmission model.

### DTM.3:2 - Problem

Two common reductions erase the relation that drives the result. One treats every carrier as an unchanged source of identical transmission. Another computes a detailed participant trajectory but assumes its population consequences are just that trajectory multiplied by the number of participants.

“Carrier” here names the person, group, device or other participant in which the relevant variant is realized or retained for this model. It does not imply disease. A carrier's state, its resources, the method it uses and the contact network remain different objects.

### DTM.3:3 - Forces

| Force | Tension |
| --- | --- |
| A participant model can be detailed | The receiving spread model may need only one output, but it must be the right output. |
| A mean makes computation cheaper | Nonlinear uptake and unequal contact can make the mean misleading. |
| Events unfold at different speeds | Replacing a process with its equilibrium can erase startup, delay or memory. |
| Several operations make up one performance | Identify separately the contacts through which others can learn those operations. |

### DTM.3:4 - Solution

**Find the relation crossing each modeling boundary, construct its effect on an event, then test what the chosen aggregation loses.**

#### DTM.3:4.1 - Identify the participant state that can change transmission

Start from a receiving event defined by DTM.2. Ask what changes its occurrence or resulting variant: the source's capability, time available to teach, quality of a demonstrated result, retention, equipment compatibility, or the receiver's current preparation, for example.

Before dropping a difference in participants’ state, follow it through the proposed changes and the period of interest. Could it alter uptake, what someone could pass on later, or which intervention would be feasible? Two teams may do the same work today while only one could teach it without outside help. Keep the state that matters to this comparison. Recover how that state changes through use, learning, wear, recovery, support or another mechanism of the actual practice. Describe the process before choosing its equation.

A person's ability to coordinate a turn and a robot controller's learned parameters can each affect a demonstration. That does not give them the same learning law. Obtain the internal process from the relevant human-development, movement or engineering methods.

#### DTM.3:4.2 - Convert the state into a transmission contribution

Work back from the question the next model must answer. Could the same count come from one participant or many? For a claim about individual capability, trace performances to the participants and the help they had. To estimate who still needs help, compare what each can do with what their next task requires. For a forecast of uptake from comparable offers, check how many accepted among all those who received such an offer. Use evidence of need if it helps explain uptake. Other contributions to a receiving model include demonstrations per period that meet a performance criterion, an uptake probability conditional on readiness, the composition of reconstructed variants, or the cost of exchange with an adopter.

Preserve the event selected in DTM.2. If each encounter is eligible for a repeatable success, the expected success count is the sum of its event probabilities. With n comparable encounters and common probability p, that count is np; this expectation does not require independence.

First uptake by a recipient is different: after it occurs, later encounters cannot create that recipient's first uptake again. For n periods with the same probability p of first uptake conditional on no earlier success, including those who miss a contact or leave, the probability of uptake is 1−(1−p)^n. More generally, let p_k be the chance of first uptake at opportunity k conditional on no earlier uptake and the stated history. For each k, find the probability of reaching that opportunity without earlier uptake. If it is positive, multiply it by the average of p_k over the histories of those who reach it without earlier uptake. Add the contributions across opportunities. Each first use enters once. For discrete histories you can instead multiply the probability of reaching each such history by its p_k and sum. That probability already allows for no earlier uptake. Alternatively, update the eligible recipient set as events occur.

Aggregate first-uptake probabilities over distinct eligible recipients, not encounters. For a continuous-time model, sum their hazards to obtain the population flow as in DTM.2. This preserves the quantity passed to DTM.4.

Use DTM.2's conditional factors and resulting-variant rule where needed. Give the readiness scale on which a response law holds. Recoding readiness can change the shape of that law. Do not multiply a capability score by a contact count without explaining how that score changes the selected event probability or rate.

Then name the observation that could establish or challenge the proposed state-to-event relation. If two mechanisms still fit but predict different outcomes for the same state, keep both in view. Use MMP.16 if distinguishing them matters to the requested explanation, prediction or decision. Complete required checks. Weigh the gain from any optional test against its full cost.

#### DTM.3:4.3 - Recover the feedback from wider spread

Ask what changes for a participant when more, fewer or different others use the variant. Common possibilities include access to compatible partners, demand on shared support, availability of teachers, recognition rules and a protective response.

Build only the feedback supported by the case. For example, increasing adoption may create more teachers and also consume their time. The net effect is a question about those quantities, not an automatic positive feedback.

Where the influence is one-way over the chosen horizon, state that reduction and its reason. A diagram with arrows in both directions is not a requirement to invent the second mechanism. Where both directions matter, trace the loop far enough to see which state or event the returning effect changes.

C.32.MWA helps keep the structures separate: the actions that make up one performance, resource provision, control, contacts and units of selection need not share the same boundaries.

#### DTM.3:4.4 - Choose an aggregation that preserves the needed effect

Choose among individual states, a few relevant classes, a distribution over state or age since adoption, and a justified common state. Use the least detail that preserves the comparison.

Choose the population result from the question. For a mean event contribution q(x), average the contributions over the relevant events with their appropriate weights. A total requires their sum. For a practice that two groups must carry out together, establish whether their conditions hold together. Separate averages can describe the groups while leaving their ability to act together open. Weights come from the modeled events: an individual making many demonstrations can contribute more exposure than an individual making none. Population shares alone need not be the weights.

Who counts as a partner? If each exchange can require conversion, group the exchanges by the partners involved and the formats each can use then. Weight by the work at stake. One frequent correspondent can account for most of it. If the team instead pays once to qualify a partner, count the qualifications. To estimate what a proposed change could enable, include the exchanges that could not take place under the old arrangement ([C.36 §4.2](https://fpf.tools/C.36:4.2)).

To predict beyond one step, check whether the summary also determines how the composition changes. A time-since-adoption description is useful when newcomers and experienced users produce materially different events. An average state is more defensible when the effect is approximately linear over the relevant range or when variation is small enough for the decision. Compare the prediction using the summary with that for the different groups. Try two compositions with the same summary. Could they draw on shared resources differently and thereby change the next event?

Return to MMP.18 if shared quantities, units, conservation, state boundaries or incompatible assumptions prevent composition.

#### DTM.3:4.5 - Decide whether a fast process may be reduced

If local adjustment is much faster than changes in adoption, a local equilibrium may provide the needed output. First identify the relaxation time and the population-change time over the conditions being compared. Examine startup and interventions, not only a final stationary point. Starting from admissible initial states, compare or bound the difference in the receiving result with and without the adjustment period. Keep the dynamics if that difference could defeat the conclusion (§5.2).

Retain the local dynamic state when learning delay, fatigue, memory, periodic loading or loss of support changes the prediction. A fast measured response does not establish the absence of slower memory.

The result states what is passed across the boundary, the conditions under which it can be summarized, and the change that would require restoring detail. DTM.4 then investigates persistence and return using that coupled model.

### DTM.3:5 - Archetypal Grounding

#### DTM.3:5.1 - Equal average readiness can imply different spread

With at least one user, each team yet to adopt sees one demonstration per period by a uniformly chosen current user. Suppose the probability of first use is q(x) = x², where x is that user’s readiness on a scale from 0 to 1.

Average the probabilities across demonstrators. Mean(x²) = mean(x)² + variance(x), with population weights. If everyone has readiness 0.5, the probability is 0.25. With half at 0.1 and half at 0.9, the same mean hides a variance of 0.16. First use now has probability 0.41.

Here the mean and variance suffice for the next prediction, as does the mean of q. Record readiness instead as z = x² and the same law reads q = z. The information needed depends on what the reported mean averages.

Readiness measurements alone cannot establish the law. For a claim about actual uptake, look for comparable demonstrations at each readiness level, including those followed by no uptake. Compare the observed proportions of first uses among eligible recipients with the probabilities predicted at those levels. Seek further observations under §4.2 only where the distinction matters.

#### DTM.3:5.2 - Growth can reduce the support available to each learner

Suppose local readiness follows the conditional model:

~~~text
x' = α(f)(1−x) − δx
α(f) = α₀/(1+kf).
~~~

Here f is the share of teams already using the method. Support per user α falls as that share grows, with k describing the load. Readiness decays at rate δ. Revise the law if new users contribute more support than they consume.

Hold f fixed. For α+δ positive, setting x′ to zero gives x = α/(α+δ). The deviation from this value decays by a factor exp(−(α+δ)t) in time t, since its derivative is −(α+δ) times the deviation. With α₀ = 1, δ = 0.25 and k = 3, readiness settles near 0.714 at f = 0.2 and 0.541 at f = 0.8. At these common readiness levels the first-use probabilities in §5.1 are about 0.510 and 0.292.

With a fixed population and no departures, the expected increase in the adoption share per period is (1−f) times the mean of q across current users. Adoption changes support, support changes readiness, and demonstrators’ readiness affects further adoption. Use the stationary values when the error they introduce over the period is small enough for the comparison (§4.5). Fast adjustment helps, but check the starting states too. After an influx of beginners use their actual distribution.

A trial to increase adoption might therefore need additional teaching support. The equation does not prove that such support exists or how to teach the missing operation; those are provider questions.

#### DTM.3:5.3 - Spread changes compatibility without changing a learner

Consider a group comparing two exchange standards. Suppose conversion would cost the same for each relevant partner over the comparison period. Suppose exactly those partners who use the new standard can make the exchanges in question without conversion after the switch. Let f be their share. Over the same horizon, the group compares switching with continuing. Suppose it pays conversion costs while its old-standard partners keep their process unchanged. Let b be the gain over continuing before charging for the switch and for conversion under the new arrangement. With switching cost c and total conversion cost l if all partners stayed on the old standard, the net gain is b−c−l(1−f). For unequal additive costs use shares of conversion cost instead (§4.4).

Here the feedback is through compatible exchanges. No readiness state or training equation is needed. DTM.2 constructs the actual adoption event; the resulting adoption changes f and thus the gain available to later groups. A broadcast announcement is not the same as an authorized, affordable transition.

Use ECO.8 to retain the coordination and cost-bearing relations. Use the engineering compatibility method to establish that an adapter actually works. The spread model couples those supplied results rather than replacing them.

#### DTM.3:5.4 - Repeated opportunities do not create repeated first uptake

For one initially eligible recipient, suppose two assured, independent and comparable opportunities each succeed with probability 0.8. The probability of first uptake during those opportunities is 1−0.2²=0.96. It can also be obtained as 0.8+0.2×0.8: the second term includes only the recipients still eligible after the first opportunity.

The product 2×0.8=1.6 instead gives the expected number of successes when both attempts are actually performed and success is repeatable. It is not a first-uptake probability. Either quantity can be useful, but they feed different receiving models. The participant-state coupling must preserve that distinction even when the same internal readiness supplies both probabilities.

### DTM.3:6 - Bias-Annotation

A biological source can make “within” suggest a single organism and “between” a population of organisms. Recover the actual participant boundaries instead. A shared provider or a network may cross organizational boundaries.

A detailed internal model can also attract attention away from the only output the receiving question needs. Detail is justified by a changed prediction or decision, not by anatomical or organizational completeness.

### DTM.3:7 - Conformance Checklist

- The account names the event whose law changes and the participant state that changes it.
- Each boundary-crossing quantity has a subject interpretation, units where relevant, and an identified receiving use.
- Any feedback from spread is a stated mechanism; an omitted feedback has a bounded reason.
- Event-weighted contributions are distinguished from unweighted participant averages.
- A stationary reduction has a timescale and startup boundary; material delay or memory remains represented.
- A change in aggregation or participant boundary returns to the relevant modeling provider.

### DTM.3:8 - Common Anti-Patterns and How to Avoid Them

**Everyone transmits like the average participant.** Average the event contributions under the relevant contact weights and compare with the proposed reduction.

**Confusing the parts of a performance with the contacts that spread a practice.** Separate the actions that formed part of the performance from the contacts through which another participant encountered the practice.

**Fast equilibrium from the first moment.** Check newcomers and changed conditions before discarding internal time.

**Always draw two arrows.** Keep one-way coupling where justified; construct reverse influence only from an actual mechanism.

### DTM.3:9 - Consequences

The model can explain why a locally successful method fails to spread, or why its spread changes the conditions that made it successful. The cost is additional state or data when simple aggregation fails. Some cases become simpler after the correct interface quantity is identified.

### DTM.3:10 - Rationale

Connect change within a participant to spread among participants when a change in one affects the other. For example, as more learners take up a practice, they may have to share a fixed supply of teaching time. How much support each receives can in turn affect further uptake. The subject method must identify those quantities; general mathematical composition cannot choose them from a shared vocabulary alone. Explicit aggregation and time assumptions make the connection revisable.

### DTM.3:11 - SoTA-Echoing

[Zilio et al. (2026)](https://doi.org/10.1016/j.tree.2025.12.002) motivate separating within-carrier interaction from co-circulation and the feedback through transmission conditions. Their biological mechanisms are not used as universal cultural laws. The readiness and compatibility examples above are separate conditional constructions.

The historical [Katz–Shapiro model of compatibility and network effects (1985)](https://idv.sinica.edu.tw/kongpin/teaching/io/KatzShapiro1.pdf) supplies a contrasting mechanism in which others' adoption changes a user's outcome. Its equilibrium approach does not by itself provide the adoption or learning dynamics used here.

MMP.18 connects the models. MMP.9 tests what a simpler description of their evolution would retain. C.32.MWA preserves distinctions between structures. DTM adds the construction connecting participant state, transmission contribution and conditions changed by spread.

### DTM.3:12 - Relations

- **DTM.2** identifies receiving events and variant changes; **DTM.4** examines the resulting regimes.
- **DTM.6** supplies interaction mechanisms that can change local or population conditions.
- **DTM.8/.9** add protective interventions and response dynamics where they matter.
- **MMP.18**, **MMP.16** and **C.32.MWA** supply mathematical composition, distinguishing observations and structural correspondence.
- **HCD**, relevant movement methods and engineering methods supply their own acquisition or physical mechanisms; DTM does not replace them.

### DTM.3:End

## DTM.4 - Find Conditions for Variant Invasion, Persistence and Return

**Type:** Method
**Status:** Stable

### DTM.4:1 - Problem frame

**Use this when** early growth, a fitted trend or a single threshold is being used to claim that a practice will establish itself, disappear, or return after an intervention.

A method may decline when few groups use it yet persist once compatible partners or supporting capabilities become common. A brief reduction can be followed by return to the same regime. A favorable gain from switching may still produce no uptake when no capable, authorized recipient receives the proposal.

Start with the continuation in question. Is it growth from rarity in a specified environment, persistence from an established position or return after a change? Follow the practice from the relevant starting conditions using the model of spread that applies at each stage. Give the conditions for the continuation at issue (§§4.2–4.5). Use the relevant mathematical methods to establish the properties of the chosen model; this pattern selects and connects the questions that a spread claim must answer.

For an immediate one-off choice with no reliance on persistence or later return, a comparison of the available actions may be sufficient.

### DTM.4:2 - Problem

“Increases now,” “can establish,” “persists under present conditions” and “cannot be reversed” are different claims. Local growth does not settle long-term coexistence. A stable regime need not attract every admissible initial condition. A mathematical equilibrium at zero remains possible even when a nonzero introduction would grow.

A threshold without its governing event law, surrounding state and admissible initial conditions can therefore support the wrong intervention.

### DTM.4:3 - Forces

| Force | Tension |
| --- | --- |
| A decision needs a useful prediction | The available model may establish only a conditional possibility. |
| A rare-variant test is inexpensive | Reinforcement or several interacting variants can require a finite introduction. |
| Local stability summarizes nearby behavior | Large changes and delayed feedback can cross its boundary. |
| A response changes current prevalence | It may also change the environment in which another variant can establish. |

### DTM.4:4 - Solution

**State which continuation of the practice the recipient needs to assess, over what interval and under which conditions. Use the reasoning that distinguishes the live possibilities for that question.**

#### DTM.4:4.1 - Preserve the law and the surrounding conditions

Recover the transmission and uptake construction from DTM.2 and the relevant feedback from DTM.3. Identify the variables being varied and those held fixed, the feasible state region, units of time and the environmental conditions. Keep the counted event and eligible population unchanged across that handoff. A per-recipient probability or hazard, a repeatable-event count and a population flow are different inputs; convert them using the stated receiving event before analyzing regimes.

State the practical question before solving: establishment from a small introduction, persistence of an existing variant, coexistence, reduction to a desired range, or return after a temporary change. “What happens?” is too broad when those questions depend on different initial conditions.

If a capability, permission or resource required for uptake is absent, preserve that absence in the law. A favorable comparison is not itself an event.

#### DTM.4:4.2 - Test a rare variant in a specified resident regime

Place the proposed variant at a small positive amount in an otherwise specified regime. Determine its initial growth from the modeled receiving events and losses.

For one rare quantity y, a local form y'=r y plus smaller terms gives growth when r>0 and decline when r<0. This sign describes an instantaneous change. For a step `y_next ≈ m y`, compare m to one. To estimate the chance of retaining the practice by a particular date, model the transitions and possible loss of all practitioners up to that date. If r=0 in continuous time, m=1 in the step model, or the neglected terms can dominate at the relevant scale, the first-order test does not decide.

With several linked rare states, use the appropriate coupled linearization or generation-to-generation operator supplied by the mathematical modeling method. Do not assign one scalar “reproduction number” until its construction and threshold apply to that model.

A zero initial amount can remain zero in a deterministic model with no external introduction. The rare-variant test asks about a small positive amount; it does not predict that an introduction will occur.

#### DTM.4:4.3 - Find what can maintain the variant

Find admissible stationary or recurring regimes and determine their relevant stability. Retain coexistence, oscillation or continued replacement if the model supports those forms; persistence need not mean a constant population share.

Where reinforcement or compatibility matters, examine finite initial amounts as well as rarity. A rare variant can decline while a sufficiently established variant persists. In that case, identify what separates the continuations and whether the proposed action can cross that boundary.

Could the partners needed for that start actually switch? When a participant's gain depends on which partners switch, [compare individual and joint starts](#dtm643---build-the-dependence-from-the-relation) before using a proposed initial state. A feasible start can still lead to decline when temporary help ends. [Who could still gain by continuing together](#dtm643---build-the-dependence-from-the-relation)?

**Which way will the practice move?** For a single share with a continuous net rate depending only on that share, take a closed bounded interval it cannot leave and assume unique solutions. Subtract the rate of losses from the rate of gains. A starting share at a zero of this net rate stays there. Otherwise follow the sign from the starting share to the first zero in that direction. To justify a proposed limit, show that the rate vanishes there and keeps the required strict sign from the start up to it. Continuity and the invariant interval ensure there is such a zero. A trajectory cannot pass through a stationary solution. A nonzero rate at a proposed limit would keep the share moving by an amount bounded away from zero per unit time nearby. Thus the limiting share is a zero. For temporary support start the calculation again at the share reached on withdrawal, using the law that then applies.

**What if the opportunity to change comes and goes?** Suppose all terms in the rate for a share have the same nonnegative multiplier, such as the amount of teaching available. Divide the work into the direction and rate of change per unit of opportunity, and the accumulation of those opportunities. Solve the same scalar law per unit of opportunity and read its solution at the accumulated amount. The chain rule gives the original rate, including intervals when the amount stops increasing. Check that the multiplier applies to losses too. If people can leave even while teaching stops, separate those losses.

To carry the long-run prediction back to calendar time, can opportunities accumulate without limit? An eventual positive lower bound on their rate suffices. If instead the accumulated amount tends to a finite value, use the scalar solution there, where continuous. A rate that tends to zero can still supply an unlimited total. When the multiplier depends on the state, use the direction of change already established to bound it along the possible courses.

With several amounts growing at rates `xᵢ gᵢ(x)`, a stationary candidate has each amount zero or its per-unit rate zero. Solve those conditions together. Reject inadmissible candidates. Test a feasible small return of each missing contribution as well as perturbations of those present. A strictly positive continuous per-unit rate at the candidate implies growth from a small reintroduction while the state stays nearby. A zero rate there leaves the response to a perturbation open.

Which starting conditions could the group actually have? A locally stable regime can attract nearby starts while others lead elsewhere. For two activities competing for the same capacity, try [narrowing their possible long-run ranges together](#dtm644---compare-independent-and-coupled-results). For a deadline ask how far the work could get by then. A limiting value can leave that question open.

Before comparing numerical runs, derive what you can from the rates, constraints and event rules. Use a validated calculation where it can settle an outstanding comparison (MMP.20 §4.4, CMP.8 §§4.3–4.5). Agreement of two end values at two step sizes can coexist with a common error. Even exact agreement with a stationary value at a fixed time would leave the behaviour from other starts to establish.

#### DTM.4:4.4 - Distinguish a temporary displacement from a changed law

Model what the contemplated action changes. A one-time alteration of current use changes an initial condition. Continuing support, a compatibility adapter or a revised recognition rule can change a rate or a dependence. A newly available variant changes the candidate set.

Follow the trajectory during the action and after its removal. Establish which contributors and resources would still be available after withdrawal. Compare them with what the previous calculation assumed. Use the law supported for the new conditions to check whether the practice returns to its former regime or takes another course (§4.3).

For an intended return, identify the route and means needed to realize it. Lowering a parameter is insufficient if a necessary alternative has been lost or an endpoint is invariant under the model. Use C.36.RP and the relevant domain method to obtain an unavailable contribution; do not invent it as a free change in the state variable.

#### DTM.4:4.5 - Express the result as conditional continuations

Give the conditions and consequences that establish the requested result. Depending on the commission these can include

- the surrounding regime in which a rare variant grows or declines;
- the maintained regimes relevant to the question;
- initial conditions or interventions that distinguish reachable continuations;
- the observations or changed assumptions that would defeat the account.

Use the existing comparison and portfolio methods when several actions remain viable. DTM.1 preserves whose consequences are being compared. DTM.6/.9 reopen the law when another variant or protective response changes the surrounding regime.

Stop with the weakest supported claim that answers the practical question. A useful conditional threshold need not become an unconditional prediction, and a qualitative return may be enough to reject an ineffective intervention.

### DTM.4:5 - Archetypal Grounding

#### DTM.4:5.1 - Rare growth and persistence give different answers

Consider a constructed reversible uptake model for the share f using a practice. The modeled adoption flow is s f²(1−f): encounters must provide the reinforcement represented by f². The modeled abandonment flow is s θ f(1−f): access to alternative users contributes to departure. Thus:

~~~text
f' = s f(1−f)(f−θ),    0≤f≤1,    s>0,    0<θ<1.
~~~

The two flows are nonnegative on the stated region. Their forms are hypotheses for this example, not universal properties of social learning. With θ=0.4 and s=1 per chosen time unit, the fixed points are 0, 0.4 and 1.

For 0<f<0.4 the derivative is negative; for 0.4<f<1 it is positive. The endpoint regimes attract interior states on their respective sides, while 0.4 separates them. At f=0.2 the rate is −0.032; at f=0.6 it is +0.048.

The rare-variant test reports decline near zero. It does not establish that an existing majority will disappear. The model instead gives persistence from the higher initial range. The first useful result is this distinction, before any choice of intervention.

#### DTM.4:5.2 - A temporary reduction can be followed by return

In the same model, suppose an admissible action temporarily changes f from 0.8 to 0.5. When the action ends and the old law resumes, f increases again because 0.5 remains above 0.4. A displacement to 0.3 would instead place the trajectory in the lower range.

These statements do not establish an available or legitimate way to change f. They tell the project what a claimed temporary intervention would need to achieve under the model. Changing ongoing support would require a revised law, not a fictitious one-time jump.

The endpoints in this model are invariant: departure is absent at f=1 and uptake absent at f=0. If the actual practice permits independent departure, outside introduction or invention, add those processes before using the endpoint predictions. A change in the underlying event account may remove the threshold or replace the two regimes.

#### DTM.4:5.3 - Compatibility changes a threshold but does not guarantee uptake

Suppose a switching group bears conversion costs while old-standard partners keep their process unchanged. Over one horizon, its gain relative to continuing is g(f)=2−0.5−3(1−f), where f is the adopter share. Assume equally weighted encounters in a homogeneous population, so f also gives the group's relevant partner share on the new standard. The gain is positive only above f=0.5.

An available adapter costing 0.4 and reducing the conversion coefficient to 0.2 gives gₐ(f)=2−0.5−0.4−0.2(1−f). At f=0.2, g=−0.9 while gₐ=0.94.

This is a threshold of the group's comparison, not yet a population stability result. Add the explicit event rule that a fraction e of the remaining groups receive a feasible, authorized offer and adopt when the gain is positive. Then one step gives:

~~~text
f_next = f + (1−f)e × indicator(g>0).
~~~

For f=0.2 and e=0.25, the share remains 0.2 without the adapter and becomes 0.4 with it. For e=0, neither positive gain nor a favorable threshold produces uptake.

This constructed rule omits departure, unequal partners and changing expectations. To conclude persistence or reversibility, supply those mechanisms where they matter and repeat the corresponding question. ECO.8 retains the coordination and allocation of costs; the engineering method establishes compatibility.

### DTM.4:6 - Bias-Annotation

The term “invasion” denotes growth from a small positive presence in a specified model. It assigns neither moral value nor an instruction to spread something.

An attractive tipping-point narrative can encourage modelers to choose reinforcement in advance. Compare a simpler uptake law when the evidence does not establish it, and preserve the resulting difference in continuation.

### DTM.4:7 - Conformance Checklist

- Which question about establishment, persistence or return is being asked, under which conditions and over what interval?
- The resident state, feasible region and event law are identifiable.
- A rare-variant result is conditional on a specified surrounding regime and a nonzero introduction.
- Maintained regimes are distinguished from a trajectory's transient values; finite-introduction effects are examined where relevant.
- Where a change is proposed, the account identifies how it changes an initial condition, law, resource or variant set explicitly.
- Where the commission extends beyond removal of an action, what can continue and what contribution would a return require?
- A comparison threshold is not presented as proof of uptake, stability or authority.

### DTM.4:8 - Common Anti-Patterns and How to Avoid Them

**A positive trend proves inevitability.** Recover the surrounding regime and test the continuation that the claim actually needs.

**Rare decline proves eventual disappearance.** Examine persistence from established states when reinforcement or compatibility supplies a different regime.

**One successful reduction proves durable change.** Follow the post-action law and reachable state.

**A profitable transition occurs automatically.** Include exposure, means and authority in the event rule.

### DTM.4:9 - Consequences

The result can reject an intervention that only displaces the state temporarily, or reveal that a failed small introduction does not rule out persistence under different conditions. Its value depends on the event law and feasible actions; precise calculation cannot repair a missing mechanism.

### DTM.4:10 - Rationale

Establishment, persistence and return are related questions on one dynamic account, but they use different evidence. Keeping them together prevents a local calculation from answering a more expansive question by implication. Mathematical methods supply the analysis; the subject method keeps its conditions connected to the intended change in practice.

### DTM.4:11 - SoTA-Echoing

[Solé et al. (2026 preprint)](https://arxiv.org/abs/2609.03344) provide a current example of reinforcement producing multiple stable coupling regimes. This motivates examining establishment and persistence separately; the one-variable construction above is a different illustrative model, not a reduction or empirical validation of that paper.

The historical [Katz–Shapiro compatibility analysis (1985)](https://idv.sinica.edu.tw/kongpin/teaching/io/KatzShapiro1.pdf) shows why outcomes may depend on other adopters. A gain comparison does not supply an adoption process. The worked adapter construction adds its own explicit event rule and leaves stronger dynamic claims open.

The pattern uses existing mathematical stability and continuation methods. Its contribution is the linked subject inquiry from rare growth through maintained regimes to feasible return.

### DTM.4:12 - Relations

- **DTM.1** preserves the participants and consequence comparison.
- **DTM.2/.3** supply the event law, internal change and feedback.
- **DTM.5/.6** can change the resident composition or selection conditions.
- **DTM.8/.9** supply protective actions and their dynamic effects.
- **MMP**, relevant mathematical and computational methods perform the selected analysis; **C.36.RP** helps recover a contribution needed for an otherwise unavailable return.

### DTM.4:End

# Part II — Competition, coexistence and diversion

## DTM.5 - Separate Selection Within and Among Collectives

**Type:** Method
**Status:** Stable

### DTM.5:1 - Problem frame

**Use this when** a variant becomes more common within each participating group, yet its overall prevalence changes differently—or when a claimed advantage of a collective is being used to explain which variants continue.

A shortcut can gain users inside every team while teams that use it less contribute more of the next period's procedures. Conversely, a practice can be costly to a current member while supporting a group's continued operation. These situations require distinguishing units of continuation and the processes that change their weights.

Trace the receiving units to their sources. That can settle a question about origins even when the shares of credit remain open. To explain an aggregate change, separate shifts in contribution weights from changes in what was passed on. Establish which parts, if any, have a supported selection mechanism. The decomposition alone does not establish causation or justify privileging a higher level.

For comparing the current performance of two organizations without a question about differential continuation, use the existing evaluation and choice methods.

### DTM.5:2 - Problem

An overall mean mixes changes within groups with changes in the groups' contributions to what continues. Calling either component “group success” leaves its unit unclear: more copied methods, more learners, survival of the same organization, or more successor organizations.

The same arithmetic can also arise without selection. Reconstruction, unequal exposure, recruitment or a changed measurement can alter the mean. A useful account must therefore distinguish the bookkeeping identity from the causal explanation.

### DTM.5:3 - Forces

| Force | Tension |
| --- | --- |
| Groups influence continuation | A chosen grouping can create an apparent group effect without a group-level cause. |
| Aggregate change is observable | Its contributing events may have different sources or mixed parentage. |
| Within-group advantage matters | It may conflict with what makes a collective continue or contribute. |
| Selection language is compact | It can conceal changes of counted unit and normative recipient. |

### DTM.5:4 - Solution

*What continues? → What did each source contribute? → What changed in what it passed on? → Would the explanation survive another defensible allocation? → What can we usefully change?*

#### DTM.5:4.1 - Decide what the next population counts

Name the earlier population, the receiving population and the interval or transition connecting them. Specify the continuing unit: an executed method variant, a learner retaining it, a transmitted procedure instance, or a collective with an identified successor relation.

A group can supply many transmitted instances without producing a new group. Count instances for variant continuation and successor groups for collective reproduction. To infer one count from the other, establish the number of instances contributed through each successor, how joint contributions enter the count and which contributions travel outside that route (§5.3). Check what survival, revenue or an evaluation score actually measures before using it for either question.

C.36 supplies the cultural relations; DTM.1 identifies the variant and affected work. Return to DTM.2 if the available record shows only copies of descriptions while the claim concerns continued execution.

#### DTM.5:4.2 - Recover contribution weights and within-group change

Establish the source relation at the detail the question requires. For a particular procedure, follow a step back through the versions its authors used. Look for the proposed source in drafts and in the exchanges that preceded the change. A match alone leaves independent invention possible. For a change in a population mean, supported group counts and means, or bounds on them, can suffice even when individual continuations cannot be identified. Equal membership gives no grounds on its own for equal contribution.

**How many sources and how many results?** Identify the sources of each distinct receiving unit. For a question about participation, count that unit once for every source that helped produce it. For the number of results, take the union. If only the separate counts survive, check which results might be shared. With free overlap among sets of distinct results, [count each result once](https://fpf.tools/C.44:4.6). The total ranges from the largest individual count to the sum, capped by the size of the population if known. For [two contributions in a known population](https://fpf.tools/C.36:4.2), what else can the totals tell you? Knowing who contributed can settle one question and leave the division of credit open (§5.5).

For an additive decomposition of a total, account for every receiving unit once. Allocate a shared unit's weight according to a rule justified for that use. A convention can settle an accounting question. Actual inheritance or borrowing requires evidence of the source relation. Where shares remain unresolved, preserve the known sources and any justified bounds. Distinguish the part attributed to the identified groups, any external part and gaps in coverage.

Locate the first difference between what reached the recipient and what they reconstructed, retained and passed on. Could recruitment or observation alone change the recorded distribution? Follow the source through to the choice while alternatives were still available. A difference introduced during reconstruction needs no preference for the changed form (§5.2).

#### DTM.5:4.3 - Decompose the aggregate change

For a property with meaningful differences and weighted means, let π_g be the source population's weight in group g, z_g its initial mean, w_g its contribution per source unit to the covered part of the receiving population, and Δz_g the change in the corresponding transmitted mean. Divide the contribution credited to each group by its original amount in the same source units used to form π_g. Thus π_g w_g is the group’s credit per unit of the whole source population. For example, if source units are equally weighted people and the credits count procedures, divide each group’s credited procedures by its original head count to get w_g. Use groups with positive source weight. The weights π_g sum to one. For this calculation the mean contribution w̄ must be positive. The source-attributed contributions must cover that part without omission or double counting.

For a group assigned zero continuation weight in this decomposition, the weighted transmitted mean and `Δz_g` for that group are undefined. Keep its initial weight and mean in `z_old` and the covariance, with `w_g = 0`. Sum transmitted means and changes only over groups with positive contribution. A known source may receive zero weight under an accounting convention. If the weight denotes an observed count, a missing record warrants zero only when the evidence establishes absence.

The covered mean and its difference from the initial mean satisfy:

~~~text
z_cov = Σ_{g: w_g > 0} π_g w_g (z_g + Δz_g) / w̄
z_cov − z_old
  = Cov_π(w,z) / w̄ + Σ_{g: w_g > 0} π_g w_g Δz_g / w̄.
~~~

First keep the old group means and give each group its share of the contributions, `π_g w_g / w̄`. Subtracting the old mean gives the first term because the covariance is the weighted mean of the products minus the product of the weighted means. Then replace each contributing group’s earlier mean by its transmitted mean. This gives the second term. The intermediate mean enters once with each sign and cancels (§5.1). With complete coverage, `z_new = z_cov`.

**Could changing the division of credit reverse the first term?** Keep the receiving units, their weights and values fixed. Imagine assigning each unit its sources’ **earlier** means in the proportions credited to them. The weighted average of those assigned values is just the intermediate mean above. This lets us bound it before committing to one allocation (§5.5).

If each unit’s credit can be allocated independently to any of its eligible sources, take the smallest eligible earlier mean for each unit and average with the receiving weights. Repeat with the largest. No split among those sources can give a value outside their range, and choosing the respective extremes attains both bounds. Subtract the old mean from each bound. For the second term subtract those first-term bounds from the observed change in the covered mean, reversing their order. The two terms must still add to that change. If both terms matter together, use the same allocation for both.

If each allocation must respect minimum shares, first check that they fit within one unit of credit. Allocate them, then place the remaining weight at the appropriate extreme if permitted. If sources have common limits across units, find both extremes with those limits enforced jointly. A common sign over the entire range can settle the direction. If the possible values include both signs, find which assignment would change the answer and what could establish or exclude it. An allocation rule used for bookkeeping can settle the calculation while leaving the mechanism open.

For partial coverage, let c be the covered fraction of the receiving population (0 < c < 1) and z_ext the mean property in the rest, using the same counted unit and weighting convention. Include the contribution from outside the coverage.

~~~text
z_new = c z_cov + (1−c) z_ext
z_new − z_old = c (z_cov − z_old) + (1−c)(z_ext − z_old).
~~~

An unknown external composition requires its own bounds. For a binary variant share and known c, the possible new share lies between c z_cov and c z_cov + 1−c until the external composition is constrained (§5.4). If the receiving population is nonempty and entirely external to the identified groups, its mean is the external mean. If there are no receiving units at all, the count of continuations is zero. A mean property among those continuations and a change to that mean are undefined. MMP and the relevant mathematical methods supply the calculation.

In the decomposition of `z_cov − z_old`, call the covariance term the between-source change and the weighted mean of the transmitted changes the within-contribution change. For partial coverage, scale both by c and account for the external part separately. The decomposition does not establish what caused the observed contributions or changes. If the units are collectives, redefine z and w for collective continuation before using either term (§5.3).

For a question needing no scalar aggregate, retain the corresponding source and change table. Do not invent a total score solely to use the formula.

#### DTM.5:4.4 - Test the proposed selection mechanisms

Did any units arrive from outside the groups? Account for their contribution to the mean separately ([§4.3](#dtm543---decompose-the-aggregate-change), [worked example in §5.4](#dtm554---external-arrival-changes-the-receiving-mean)). For within-group selection, identify the process by which variants contribute differently under the group's conditions. For a between-group explanation, identify what group property changes survival, contribution, recruitment or successor formation.

Could a difference in access, support, age or observation completeness produce the same decomposition? Trace the occasions available to each group, how choices were made within them and what was actually observed. Check contact with the source separately from exposure to the material (§5.1 and [C.36 §4.2](https://fpf.tools/C.36:4.2)). Use MMP.16 and the applicable research method to compare the predictions with existing records. Seek further evidence if the remaining explanations imply different answers to a question that matters and the observation could distinguish them.

**Where could a change matter?** Hold the opportunities to contribute fixed and compare choices and results within them. Then keep those responses fixed where justified and change who gets the opportunity. Which change could account for the difference? When access itself changes responses, compare them under the new conditions. Before recommending an intervention, establish what could bring about the required change and which other contributions depend on the same support (§5.1).

#### DTM.5:4.5 - Return the decomposition to the work question

For a question about who supplied a practice, return the identified source relations and any material uncertainty about their coverage. For a question about aggregate change, state the counted units, source weights, population covered, components of the change and any supported explanation. If coverage or external composition is unresolved, return the supported range or restrict the claim to the covered part. If the commission includes changing the practice, ask which feasible change addresses the relation that matters.

A practice favored within teams but associated with lower total contribution can persist locally. A collective's growth can also coexist with costs to its members. Ask who bears those costs and which outcomes the participants value. If claims to the same hours for members’ own work and for sustaining the collective compete, use D.3 to explain the conflict and D.4 to compare responses. A count of contributions alone cannot decide priority.

Use DTM.3/.4 to examine dynamic continuation and DTM.6 when another variant changes the contribution mechanism. Stop with the descriptive decomposition when causality remains unresolved and that description is sufficient for the receiving use.

### DTM.5:5 - Archetypal Grounding

#### DTM.5:5.1 - Within-group increase is canceled by changing contribution weights

Take two equally weighted source groups. Their initial shares of variant B are 0.2 and 0.8. Along each group's transmitted contribution the B share increases by 0.1. The groups supply relative transmitted-instance counts of 2 and 1.

The initial overall B share is 0.5. The receiving share is:

~~~text
(2 × 0.3 + 1 × 0.9) / 3 = 0.5.
~~~

Before allowing either share to change, reweight the earlier values to get `(2 × 0.2 + 0.8) / 3 = 0.4`. The contribution-weight change is −0.1 and the within-contribution change is +0.1. They cancel. An unchanged aggregate conceals both changes (§4.3).

The weights count transmitted instances, not new organizations and not usefulness. The result does not establish why the low-B group supplied twice as much. Better results, broader access or a sampling difference are possible explanations requiring different follow-up.

If the two groups instead supply equal counts at the same transmitted shares, the new B share becomes 0.6. Return to the original 2:1 contribution counts. Suppose the first group had twice as many invitations to demonstrate and the same uptake per invitation as the second. Changing the learning method could leave that difference in opportunity intact. With equal invitations and twice the uptake, look for what differed at the demonstrations and how recipients chose. Check what would still hold if the audiences changed (§4.4).

#### DTM.5:5.2 - A copied method can change without being selected

Give each teaching group equal weight. Count one reconstruction of its procedure with that same weight. Suppose the reconstructed procedure omits a timing check that the teacher performs. With no change in weights, any change in the mean belongs to the within-contribution term. Under the rules for reading the notation, could a procedure without the check meet every instruction? If so, those instructions alone permit the omission. To explain this omission, examine what the learner had seen, what they could infer and what they actually did. Even access to a demonstration need not establish a deliberate choice (§4.2).

The next action is to study reconstruction with DTM.2 and the relevant learning or notation method. Calling the change selection would direct attention away from how the recipient obtained the new variant.

#### DTM.5:5.3 - Counting successor collectives answers another question

A project network may form successor teams with different arrangements. If the question is which arrangement becomes common among successor teams, count those teams and recover their formation relations. To find which procedure most workers later use, count workers using each procedure over the stated period. Frequent use by one worker can dominate a count of executions.

Most workers could use one source team’s procedure in just a few large successor teams. Suppose each worker belongs to one team and uses one procedure. Given the worker counts and procedure shares within each team, we can multiply each share by the size of that team and add to recover a count of users. Knowing only the number of teams that use the procedure leaves their sizes and the extent of use in each open (§4.1).

#### DTM.5:5.4 - External arrival changes the receiving mean

One procedure instance A continues from the identified source, with B-share z_old = z_cov = 0. One instance B arrives from outside that source set. The receiving population has two instances, so c=1/2 and z_ext=1. Its B-share is (1/2)×0 + (1/2)×1 = 1/2. A source-only calculation would return zero because it answers only for the covered part.

If the external instance's variant is unknown, the whole-population B-share lies between 0 and 1/2. Additional source tracing is needed if the requested explanation or decision depends on this uncertainty and no other evidence resolves it. If the external arrival cannot be traced, state what remains open. Neither result attributes the external arrival to selection within the original source.

#### DTM.5:5.5 - Two sources for one procedure

A receiving team combines one group’s inspection method with another’s scheduling rule. Both groups supplied material. Each helped produce one procedure. Only one procedure enters the receiving count (§4.2).

Suppose the question is whether procedures include a check. Earlier the groups had equal weights. None of the first group’s procedures included it and all of the second group’s did. The new procedure includes it. The share rises from one half to one. For this accounting exercise any split of the single procedure’s weight is allowed. Crediting a fraction `r` to the second group gives an intermediate mean of `r` (§4.3).

The first term is `r − 1/2` and the second is `1 − r`. The first can be negative or positive. Their sum stays one half. Even knowing that both groups supplied material does not establish which group received most of the weight. If the record instead establishes that the check came with the scheduling rule, we can name the source of that feature without deciding how to divide credit for the procedure.

### DTM.5:6 - Bias-Annotation

Grouping by a striking label can make an accounting effect look like a collective cause. Recover the source relations and plausible alternatives before asserting that causal level.

The phrase “higher-level success” also invites a value judgement. Name what continues and who benefits separately.

### DTM.5:7 - Conformance Checklist

- The earlier and receiving populations, interval and counted unit are identified.
- Group contribution is not confused with reproduction of the group itself.
- For a question about sources, establish the groups and the relations claimed. For an additive decomposition, justify the source weights or retain their uncertainty. The weighted within-source mean change in this decomposition is defined for groups with positive continuation weight.
- Does the conclusion cover the receiving population and count each contribution on the agreed basis? If part is unobserved, can a bound for the whole already settle the question? Otherwise give the supported result for the covered part and identify what remains open.
- The decomposition uses consistent units and does not serve as its own causal explanation.
- Reconstruction and differential exposure remain alternatives where they could change the answer.
- The practical conclusion retains conflicts among affected participants instead of assigning automatic priority to a level.

### DTM.5:8 - Common Anti-Patterns and How to Avoid Them

**The aggregate did not change, so nothing happened.** Separate the changes between sources from the changes within their contributions. Could one have offset the other? If you traced only part of the receiving population, account for the rest before explaining the whole. Bounds on its contribution can suffice (§4.3).

**A profitable team has higher reproductive success.** Establish the continuation unit and contribution relation; profit may explain one, but does not define it.

**A covariance proves group selection.** For a causal claim, ask how group properties affect contributions. Test a rival explanation. Could unequal access alone produce the association (§4.4)? Stop at the decomposition if it answers the question.

**Every inherited change is selection.** Keep reconstruction and transformation distinct from differential continuation.

### DTM.5:9 - Consequences

The method exposes conflicts hidden in a population mean and prevents intervention at the wrong mechanism. It also limits overclaiming: a valid decomposition may leave the causal question open. Source attribution and comparable observations can be costly; their required precision follows the receiving decision.

### DTM.5:10 - Rationale

Multilevel change is not simply the same selection calculation repeated at larger scales. The objects counted, their contribution relations and the causal mechanisms can differ. An explicit decomposition makes those differences inspectable.

### DTM.5:11 - SoTA-Echoing

**What should we count?** We **adopt** the distinction in [Bourrat, *Multilevel selection 1, multilevel selection 2, and the Price equation*, §1](https://doi.org/10.1007/s11229-023-04285-1). Contribution through members and production of successor collectives can give different rankings. Bourrat examines how the accounts can be related under assumptions about composition. In §4.1 we require the actual relation before changing units (§5.3). A common ranking under one arrangement need not survive a change in group sizes.

**What if the source relation is shared?** [Borgstede, *A generalized Price equation for fuzzy set-mappings* (2025), Eq. 7 and applications](https://link.springer.com/article/10.1007/s12064-025-00438-7) allows graded membership and recurrence relations, including cultural transmission. We **adapt** the use of weighted links for a fixed, covered population. Weights need grounds. Counting each source’s involvement in full overcounts shared results. In §4.3 we ask what follows across possible allocations when no unique weights are supported (§5.5). Reopen the bounds when eligibility, coverage or limits across units change.

**Why separate the changes?** Following aggregate prevalence alone can hide opposing contributions (§5.1). The decomposition needs source weights as well as outcomes. Neither term identifies a cause. Before changing access or instruction, examine which responses would persist under the proposed change (§4.4).

### DTM.5:12 - Relations

- **DTM.1/.2** supply the variant, consequences, uptake and reconstruction distinctions.
- **DTM.3/.4** investigate coupled continuation and persistence.
- **DTM.6** models interactions that can change contribution weights.
- **C.36**, **MMP.16**, **D.3/D.4** retain cultural relations, discrimination of explanations and conflicts between interests.

### DTM.5:End

## DTM.6 - Model Competition and Facilitation between Variants

**Type:** Method
**Status:** Stable

### DTM.6:1 - Problem frame

**Use this when** a method spreads, persists or works differently in the presence of another variant, and treating the two independently could change the explanation, prediction or decision.

Two procedures may draw on the same limited capacity. One practice may teach a notation needed by another. A shared response to both may restrict them unequally. These are different mechanisms; identifying the connection comes before choosing an equation.

Trace what one variant could change for the other (§§4.2–4.5). Compare how the other variant would be executed, continued or transmitted with and without that connection under otherwise comparable conditions. State what follows under each account. If independent action or a common external cause could also explain the findings, identify evidence that could distinguish the accounts or say why the question remains open.

If the question concerns only two interacting components, with no continuation or transmission of variants, ordinary subject modeling is sufficient.

### DTM.6:2 - Problem

Correlation between variants does not establish competition or facilitation. They may share favorable conditions, reach the same audiences or be counted differently. Conversely, fitting each variant separately can miss a real interaction and recommend a change that releases the other.

For each proposed interaction, show what one variant would change for the other and how. Distinguish any immediate effect, later feedback and effect of changing the intervention itself.

### DTM.6:3 - Forces

| Force | Tension |
| --- | --- |
| Simple separate models are tractable | Their independence can remove the relation that controls the outcome. |
| A familiar interaction model is available | Its resource, response or contact assumptions may not hold here. |
| Co-occurrence supplies evidence | Shared conditions can produce it without interaction. |
| Intervention changes one variant | It may also change the intermediary and the other variant's conditions. |

### DTM.6:4 - Solution

**Whose use of a method changes? → Through what common resource, response or dependence? → How does each variant change it? → What does that do to the others now and later? → What would we predict if they acted independently? → What observation could tell the accounts apart? → If we change the connecting relation, who could start or continue?**

#### DTM.6:4.1 - Name the variants, result and comparison

Use DTM.1/.2 to identify what continues and how a transmitted instance is recognized. State whether the current result is successful execution, persistence in a participant, uptake elsewhere or a consequence for an affected party.

Choose the comparison at comparable conditions: what would change if the other variant were absent, held fixed or prevented from changing the suspected intermediary? These are different comparisons. For a conditional result, specify what stays fixed and derive the consequences under each arrangement. To attribute an actual change, establish what evidence supports that comparison (§4.5).

Do not call one variant a competitor merely because its name occupies a neighboring category. Two differently named methods can draw on different resources; two instances of the same named method can compete for a limited one.

#### DTM.6:4.2 - Recover the intermediary

Follow what the first variant takes up, releases, teaches or changes, from preparation through any later effects. Trace the second variant’s use or spread back to what it needs or encounters. Look for a connection where and when it could make a difference. Possibilities include a resource, a shared response, compatibility with partners, prerequisite capability or the contact network.

For the selected relation, identify the changing quantity or condition, its effect on the second variant and any return effect. Use observations of that relation where possible. Retain independent action or common external cause when the connection remains unresolved.

Distinguish an indirect effect from a direct interaction. A practice can alter the audience available to another without ever being executed by the same participant.

#### DTM.6:4.3 - Build the dependence from the relation

The construction follows the intermediary:

- **Shared limited capacity:** account for available capacity and the amount each variant occupies or consumes. Derive each variant's feasible execution or growth from what remains. A replacement assumption is needed if one unit displaces another.
- **Shared response:** relate each variant to formation of the response, then relate that response to each variant's continuation. Unequal sensitivity matters. DTM.9 develops response dynamics, costs and memory.
- **Compatibility:** for each participant, find which exchanges each method permits and what conversion would cost over the same period. Who bears that cost? Which partners would have to change for this participant to gain by switching? Use the [participant’s own exchanges](#dtm344---choose-an-aggregation-that-preserves-the-needed-effect) in this comparison.
- **Prerequisite capability:** relate execution or transmission to the capability supplied by another practice. Separate acquiring the prerequisite from encountering a description of it.

**Who could switch together?** Take the participants’ actual conditions for switching. Which partners could each participant count on? A conversion service might already cover an exchange. A promised switch could come too late. Check what each participant would gain relative to staying with the old method given the same choices by the others.

Suppose each team in a finite group requires a positive gain. Additional adopters can only help, and teams that switch stay available throughout the period. If teams switching together can serve one another from the start and all other conditions are met, [compare the two ways to begin](https://fpf.tools/C.36.RP:4.6). For individual starts add those who can switch with the partners they already have. For a joint change start with everyone who could take part and remove those whose conditions fail even with all remaining partners. Repeat each calculation until the membership stops changing. For individual starts, any team that can start now can still do so after another joins. At a standstill, no team outside the set can be the first to join it on its own. For joint starts the removal argument below applies.

**What would enable a first move?** Work back from the exchanges that would still need conversion. How many of them, or which costly ones, would have to change before the gain becomes positive? Try an adapter, new terms for bearing the cost or a commitment by a partner. Recalculate the gain to everyone affected.

Check what each commitment can supply in time. Two teams could agree on a common format for their first exchange. A team needing instruction first might have to wait for a partner to qualify. In that case count only earlier partners as teachers when testing a joint start. After a group switches, [try the others again with the new teachers](https://fpf.tools/C.36.RP:4.6). For limited help, find what is missing for each team to start and which later partners each could enable. Try the feasible allocations, allowing for the time to teach or convert. If you must place the help before learning which partners will be ready, test each placement across all the possibilities it must cover. If you can wait, group the possibilities by what you could tell in time to send the help. Which placement would work throughout each group? Check that the placements fit the same earlier commitments. Follow who becomes able to help others in time and check how far the change can proceed. Where new adopters can also impose costs, compare feasible combinations with those costs included. A participant who would lose in the full group might gain in a smaller one.

**Who could keep going once the help ends?** At the next renewal compare continuing the practice with going back, given the same choices by the others. Ignore past outlays common to both choices. Include refunds and costs that would recur. Which partners could still commit for that period?

Suppose only present users can take part. They can commit together and each finds that acceptable exactly when its own gain is positive. Additional partners can only help. Start with all present users and remove anyone who cannot gain even with everyone left. Repeat until the remaining users could agree to continue. Could we have removed a member of a workable agreement? The first such member would still have had every partner in that agreement and so would have passed the test. If the work needs someone we lost, [who else should have had help to start](https://fpf.tools/C.36.RP:4.6)? For a forecast, establish how participants actually decide and [what changes by the following period](#dtm444---distinguish-a-temporary-displacement-from-a-changed-law).

MMP supplies the representation and admissible operations for the dependence. Do not infer any of these mechanisms from the word “competition.”

#### DTM.6:4.4 - Compare independent and coupled results

Evaluate the same result under the independent account and the account containing the proposed relation. Keep other relevant conditions comparable. Examine a range of plausible conditions when the effect's sign or size changes with them.

A negative immediate effect can coexist with a positive later effect. For example, training consumes current execution time but may enlarge later capability. Give the horizon; do not compress the two into an unexplained positive or negative coefficient.

For establishment of a rare variant, evaluate its continuation in the environment maintained by the resident variants. That invasion calculation belongs to DTM.4 and is needed only when establishment is the question. Coexistence, switching order and transient disruption can require different analyses.

**Will the same two activities continue, however the work was divided at the start?** Bound what each could maintain if the other occupied as much capacity as it could. Then let it face the least competition still possible. Use those two answers to narrow the range of activity its competitor could face in turn. Work out what happens to the uncertainty on each return.

Here is one law for which we can decide this before following any individual trajectory. Let `x` and `y` measure how much work uses each method. Suppose the activities remain bounded and their rates in continuous time are

```text
x′ = x (g − a x − b y)
y′ = y (h − c x − d y).
```

Here `g` and `h` are constant baseline rates of growth per unit of activity. Each unit in use reduces both rates per unit by fixed amounts. Here `a` measures how strongly the first activity limits its own rate and `b` how strongly the second limits it. The coefficients `c` and `d` give the effects of the first and second activities on the second rate. Take all four coefficients positive and constant. Derive these terms from the capacity used and the responses elicited by each activity (§4.3). Begin with both activities present. Neither can reach zero in finite time because its rate per unit remains bounded.

Hold `y` at a value `v`. The level that `x` approaches is `X(v) = max(0, (g − b v)/a)`. Above it the activity falls and below a positive level it grows (DTM.4 §4.3). Similarly `Y(u) = max(0, (h − c u)/d)` gives the level of `y` at fixed `x = u`.

What if `y` varies? For each activity choose a closed interval that eventually contains it if we allow any positive margin on both sides. For every such margin, the activity must stay in that enlarged interval from some time on. Bounds on capacity will do. If the interval for `y` runs from `l` to `u`, then for `x` we can use `[X(u), X(l)]`. To see why, allow an arbitrarily small margin on either side of the bounds on `y`. Eventually it stays within the enlarged interval. Above the upper level for `x` by any fixed amount, its growth rate per unit is strictly negative and bounded away from zero. It must come down and cannot cross that threshold upwards. Below a positive lower level by any sufficiently small fixed amount, growth per unit is bounded away from zero. From a positive start the activity grows at least exponentially there until it reaches that threshold and cannot cross back down. Apply this argument first with the enlarged interval and then let the margins go to zero.

Repeat in the other direction using `Y`. Intersect each new interval with the previous one for that activity. The width passed from `y` to `x` is at most `b/a` times the old width. Cutting a negative level back to zero cannot enlarge the difference. The return multiplies the new width by at most `c/d`. Thus if `bc < ad` the widths shrink to zero. The same bounds cover **every** positive start to which our initial bounds apply. Since they contain the long-run range and shrink to one point, the activity eventually stays within any positive distance of that point. Both activities converge to the same pair of levels, which satisfy `x = X(y)` and `y = Y(x)` by continuity. Any two pairs satisfying those relations would also have their separation reduced by that same factor on each full substitution. The pairs do not move, so they must coincide. Stop as soon as the bounds settle the long-run comparison. For the exact levels, solve the two relations together.

**Which activities persist?** When `bc < ad`, could the first disappear? Set `x = 0`. Then `y = max(0,h/d)`. If `g − b y ≤ 0`, both relations hold and uniqueness gives this limit. Otherwise the first activity must keep a positive amount. Exchange the roles to decide about the second.

**Could checking both methods leave us with more of the very activity we want to reduce?** Take the second activity as the one to reduce and keep `bc < ad`. While both persist, setting both growth rates per unit to zero gives `y = (a h − c g)/(a d − b c)`. If a stronger check lowers `g` by `p` and `h` by `q` with the other coefficients fixed and both still persist, the change in the limiting `y` is `(c p − a q)/(a d − b c)`. To see why, take the equations `a x + b y = g` and `c x + d y = h` for zero growth per unit. Multiply the second by `a` and subtract `c` times the first to eliminate `x`. Each decrease in `g` now contributes to the rise in `y` and each decrease in `h` to its fall. Relief from competition outweighs the direct loss when `c p > a q`. If the activities start using different resources, derive the effects on one another again (§4.3).

One pass through the bounds is a step of reasoning. It tells us nothing by itself about the time needed to get close. If one activity starts at zero it remains absent under this law. Recalculate for the other activity alone. If the width test fails, use other grounds to decide whether the long-run outcome depends on the start. A delay, a new source of either activity or a change of the operating rule also calls for a fresh argument.

**What can we promise by a deadline?** Start afresh with bounds on the other activity that hold throughout the period, including its beginning. With `l ≤ y ≤ u`, the per-unit growth rate of `x` lies between `g − b u − a x` and `g − b l − a x`. To guarantee reaching a higher positive amount `p` starting at `x₀ > 0`, try `m = g − b u − a p`. If `m > 0`, growth per unit is at least `m` as long as we are below `p`. Integrating the rate of change of `log x` gives an arrival time of at most `log(p/x₀)/m`, provided the bounds last that long. While they hold, the activity cannot fall back through `p`. To rule out arrival, even the upper bound `g − b l` on growth per unit may leave `x₀ exp((g − b l)t)` below `p` for the whole period. If the bounds do not decide the question, tighten them or use a [bound on the trajectory](https://fpf.tools/MMP.20:4.4).

#### DTM.6:4.5 - Choose a distinguishing observation and pass the result on

Use MMP.16 to compare what the coupled account and its serious alternative predict for observations available to you. If the difference matters, examine existing evidence first. Seek a further permissible comparison only if it could resolve a consequential question. Where both accounts support the conclusion needed, give the common result and its grounds. If removing one variant also changes resources, staffing and audience, the result alone does not isolate the proposed mechanism.

Return the conditional dependence, comparison and unresolved alternatives. DTM.3 links the effect to transmission between participants; DTM.4 investigates persistence. Use DTM.7 to investigate a suspected diversion of a shared mechanism from its intended result. Ordinary resource competition does not establish diversion or intent.

### DTM.6:5 - Archetypal Grounding

#### DTM.6:5.1 - Restricting both variants can favor the less sensitive one

Consider a hypothetical community sharing procedures. A and B denote normalized execution activity inside one group, with A+B no greater than one. Remaining capacity is R=1−A−B. A yields useful results in this case; B produces specified errors. These are descriptions of practices and outcomes, not classes of people.

Suppose a shared checking response a affects them differently:

~~~text
A' = A(2R − 0.2 − a)
B' = B(R − 0.3 − 0.2a).
~~~

These illustrative coefficients are stipulated, not measured. Two connections are now visible: both use R, and the per-unit effect of a is stronger for A. Holding activity fixed, an increase in a lowers both per-unit rates, by Δa for A and 0.2Δa for B. The changes in A′ and B′ are −AΔa and −0.2BΔa respectively. Over time, loss of A also releases capacity for B. The sign of B’s eventual change cannot be read from its direct response term alone.

DTM.9 completes this example by modeling how a is formed and calculating the later outcome. If a real procedure catalogue does not have the assumed capacity competition or differential checking effect, this model is not its explanation. A distinguishing investigation must recover those relations.

#### DTM.6:5.2 - Compatible partners can make an unfamiliar method worth adopting

Suppose the proposed method gives a group a benefit of 2 units over a fixed horizon and costs 0.5 to adopt. Exchange with a partner using the old method remains possible through manual conversion. The switching group bears conversion cost 3 per unit share of old-method partners.

Let f be the share of relevant partners with whom the group could use the proposed method without conversion over that period. Include partners in a binding joint start if they will be ready in time. Assume the rest require conversion at the stated cost. The gain relative to continuing is as follows.

~~~text
g(f) = 2 − 0.5 − 3(1−f).
~~~

An independent estimate that omits partner conversion gives 2−0.5=1.5. The coupled estimate instead gives −0.9 at f=0.2 and 0.9 at f=0.8. At the lower share, ignoring compatibility therefore reverses the sign of the choice. Here other adopters facilitate adoption by reducing conversion work. No shared defensive response is needed.

An available adapter costing 0.4 over the same horizon and reducing the conversion coefficient to 0.2 changes the gain to 2−0.5−0.4−0.2(1−f), or 0.94 at f=0.2. The participants, cost allocation and horizon are unchanged. If costs instead shift to old-method partners, both parties' consequences must be recomputed.

**Could the teams start without the adapter?** Three teams each have five equally important partners. The other two teams are among the five. Of the three outside partners, one uses the new method and two will stay with the old. Each team requires a positive gain. All three are ready to switch. Each counts only partners already committed to using the new method over the comparison period. They may also make a binding agreement to switch together for that period.

A team switching alone would lose 0.9. Even a pair would give each member only two partners out of five on the new method, a loss of 0.3. All three together give each member three out of five, a gain of 0.3. Thus all three could agree to switch, even though no team or pair meets its condition for going first. If they can commit only one at a time, how many need the adapter? Two. The first team can secure a gain of at least 0.94 with an adapter. The second can count on two partners using the new method. To secure a gain it too needs an adapter. The third can count on three and switch without one. This assumes each adapter serves one team at the stated cost and all three decisions can take effect in time.

**Who needs the adapter if one team needs teaching first?** Call the teams A, B and C. Now C needs a demonstration from A **after A switches**. Allow time for the demonstration and keep the gains above. Teams may commit together, but only once each is ready to switch. The adapter stays with its user throughout. An adapter covers conversion only.

With no adapter C cannot go in the first round. That leaves A and B, who would both lose. Give A the adapter. It can go first and teach C. Now B and C can count on A and each other, so both gain 0.3. One adapter suffices. Give it to B instead and C still needs a demonstration. A cannot count on C when deciding whether to go next. With two partners out of five, A would lose 0.3. Giving the adapter to C cannot supply the missing demonstration. The effect of the adapter depends on whose change makes the next one possible.

**Can A and B continue?** After all three have switched, take another period of the same length. The adapter is gone. C must use the old method again. The outside partners stay as before. Keep the same benefit and conversion cost. A and B can agree to continue together. Either can go back at no cost. Neither has to pay the adoption cost again. If both continue, each has two partners in five using the new method and gains `2 − 3(1−2/5) = 0.2`. So both could continue.

What if A has new staff and would have to spend 0.5 on training to continue? Even with B, A would lose 0.3. Without A, B has just one partner in five and would lose 0.4. Giving B alone an adapter on the earlier terms could keep B going. A would still lose even with B. If the only change we can make is to reduce A’s training cost, it must fall below 0.2 to keep both teams willing to continue.

To test whether conversion work explains refusal, look for a change in that work with comparable partners, benefits, authority and opportunity. A calculated change in gain alone leaves the reason for refusal open. Adoption still requires opportunity, capability and authority; a positive gain is not a transmission event. DTM.2/.4 supply those further questions.

#### DTM.6:5.3 - A notation practice can facilitate another method's transmission

A group encounters a useful construction but cannot reconstruct its diagrammatic operations. A notation-learning practice may change that capability. The proposed connection is therefore capability → reconstruction of the transmitted method, not contact → uptake alone.

Take a dependency that changes. From the diagram and the rules the group knows, derive which connections must now be redrawn and what operation follows. Repeat with the rules taught by the notation practice. If a required connection follows only with the added rule, identify what that rule supplies. To assess actual learning, first look for comparable work with and without the practice, allowing for prior knowledge, exposure and other help. If a fresh task would settle an important remaining question, vary the dependency and let learners find the operation, redraw and use the connection before showing the solution. Recognising the original diagram leaves reconstruction open. Use the appropriate human learning or AI training method.

### DTM.6:6 - Bias-Annotation

Resource competition is an attractive default because it readily yields equations. The intermediary may instead be compatibility, capability or audience structure.

A second bias is to treat observed dominance as intrinsic superiority. A variant can dominate because another practice changed its conditions, while producing worse results for a specified recipient.

### DTM.6:7 - Conformance Checklist

- The affected result concerns execution, continuation or transmission of identified variants.
- The comparison states what is absent, held fixed or changed.
- A connecting relation supports the dependence, or competing explanations remain explicit.
- Independent action is compared with the coupled account under stated conditions.
- Immediate effects, later feedback and the relevant horizon remain distinguishable.
- If the conclusion needs a distinction between explanations, what evidence supports it or leaves it open? A proposed observation should discriminate a consequential alternative.
- The model does not turn ordinary interaction into evidence of capture, harm or intent.

### DTM.6:8 - Common Anti-Patterns and How to Avoid Them

**Co-occurrence proves facilitation.** Check shared exposure and other common causes.

**Everything competes for one resource.** What does one variant change that the other needs (§4.2)? Before inferring competition, check whether use by one limits what remains available to the other.

**Restricting both must reduce both.** Follow indirect effects through the intermediary and later state.

**The positive gain explains adoption.** Recover the encounter, feasible execution and choice relation separately.

### DTM.6:9 - Consequences

The method reveals when separate estimates would give a wrong intervention direction. It can also justify retaining separate models when no consequential coupling is supported. The cost is identifying and observing the intermediary; a more elaborate coupled model is not automatically more informative.

### DTM.6:10 - Rationale

Transmission and continuation change the environment in which variants act. Modeling the actual relation preserves this feedback without treating every interaction as biological competition. The same operation accommodates limiting and enabling relations while leaving their subject laws to the relevant practice.

### DTM.6:11 - SoTA-Echoing

[Zilio et al., *Co-circulation and co-infection: parasite interactions across scales* (2026)](https://doi.org/10.1016/j.tree.2025.12.002) distinguish interaction routes that can operate within and between carriers. The adopted lesson is to recover the route; biological observations do not validate a cultural dependence.

[Ramesh and Hall (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12203456/) provide a current biological treatment of competition involving shared resources and response. The illustrative activity equations here are our construction, not a reproduction or fitted application of that model.

[Katz and Shapiro, *Network Externalities, Competition, and Compatibility* (1985)](https://idv.sinica.edu.tw/kongpin/teaching/io/KatzShapiro1.pdf) are a historical source for compatibility-dependent benefit and differing incentives. Their equilibrium analysis does not supply the uptake law used by a current engineering case.

Compared with using an interaction coefficient alone, recovering the intermediary costs more but identifies what an intervention could change. When a verified subject model already supplies that dependence, reuse it.

### DTM.6:12 - Relations

- **DTM.1/.2** identify variants, affected results and transmission events.
- **DTM.3/.4** connect local interaction to spread and persistence.
- **DTM.5** separates contribution changes across groups without assuming interaction.
- **DTM.7/.9** develop diversion and response feedback when those mechanisms are present.
- **MMP.11/.16/.18** supply model construction, discrimination and justified coupling.
- **ECO.8** helps retain coordination, authority and cost-bearing relations in compatibility changes.

### DTM.6:End

## DTM.7 - Locate Diversion of a Shared Control or Cooperation Mechanism

**Type:** Method
**Status:** Stable

### DTM.7:1 - Problem frame

**Use this when** a shared arrangement keeps granting access, attention, resources or further use, and you suspect that the very way it provides that support could sustain an activity that no longer serves its purpose. For a risk assessment, what could keep support in place while the work suffers? For a finding of diversion, establish what happened and how it sustained the activity.

A procedure catalogue can recommend a method because its description resembles a trusted entry, while the method does not produce the required result. A coordination arrangement can keep rewarding a measured output after the connection between that output and the intended work has broken.

Start where support began or could have been reconsidered. Trace what kept it in place and what the recipient got. The first useful result can be a possible diversion point, a supported alternative explanation or the distinction you still need to settle.

If two variants simply compete for a resource under the arrangement's intended rules, use DTM.5/.6. Difference of interests, dependence or local failure alone does not establish diversion.

### DTM.7:2 - Problem

Calling an arrangement “captured” can replace the causal account with a presumed adversary. Conversely, checking each component against its local specification can miss that a successful sequence now supports another result.

The practical question is what secures or sustains support, how that support changes the relevant outcome, and whether the resulting activity feeds its own continuation. Intention is a separate claim.

### DTM.7:3 - Forces

| Force | Tension |
| --- | --- |
| Shared arrangements reduce coordination cost | One weak recognition relation can affect many uses. |
| Proxies make decisions affordable | Their relation to the intended result can fail or change. |
| Local participants may follow their instructions | Their combined activity can sustain an unwanted result. |
| Defensive change can stop diversion | It can also block legitimate use or move costs to others. |

### DTM.7:4 - Solution

**Trace the intended work, the support-granting relation and the resulting continuation; locate and test the mismatch before choosing a defensive change.**

#### DTM.7:4.1 - Recover the intended result and affected parties

Name the shared arrangement and what its participating parties are entitled to expect from it. Separate the provider, the performer, the recipient of the work result and parties affected indirectly. A.6.P.RI helps restore the standpoint of each claim.

Use an applicable agreement, objective or established function to identify the intended result. A preferred outcome asserted by one observer does not by itself define misuse by everyone else.

DTM.1 supplies the consequences and dependence account. If a practice is merely unfamiliar and no relevant adverse effect or violation has been established, stop the diversion claim. A question about what the arrangement could miss may still be open. Take a result the parties have grounds to expect. Work back to the first change that could deprive them of it while leaving the usual sign of success intact. Could anyone discover and report that change in time?

#### DTM.7:4.2 - Follow one grant of support

When support is granted on a signal, recover the relation in ordinary terms:

~~~text
observed signal → recognition or decision
                → granted operation or resource
                → work actually performed
                → result for the named parties.
~~~

The signal may be a description, measured output, recommendation or observed behavior. The grant may be admission to a catalogue, execution by an agent, access to a shared resource or repeated recommendation.

**What if support continues by default?** Find the terms and resources that let it continue. When could someone last have reviewed, changed or withdrawn it? What could they learn by then? Would a warning have reached them if the procedure itself had stopped working? If the usual source of warnings also depends on that procedure, look for evidence from the work it is meant to serve. Where nobody could intervene, follow what sustained the arrangement and when that could change (DTM.9 §4.5).

For an actual grant, take one occasion. Use observations or a reliable account to work back to the signal available in time and the rule or judgement used. Then follow the grant to what the performer could actually use and what the recipient got. Where only the order of events is known, treat the proposed influence as a hypothesis. Who decided on the grant? A controller may apply a standing rule. A person or a service could exercise a choice within it or simply carry out a decision made elsewhere. Trace which signal or instruction guided the grant and who could revise it. C.30.LCA supplies the control description when layered feedback matters; do not invent a controller where a simple institutional rule explains the relation.

#### DTM.7:4.3 - Locate the mismatch and the continuation feedback

Compare what warrants granting or continuing support with what the supported work delivers. What does a signal, or the absence of a warning, actually establish? A mismatch can lie in an unreliable signal, an inappropriate interpretation, the decision rule, the available action, or the subject model connecting action to result.

Where the signal and the result diverge, ask why. Selection on a noisy measure can favor unusually overestimated cases; unfamiliar operating conditions can invalidate a formerly useful relation; changing the measured variable or the participant's response to the rule can alter that relation. These explanations call for different corrections and do not all imply diversion.

Trace how granting or continuing support affects the variant’s continuation. Look for more encounters, successful executions, source visibility, resources for further use or inheritance by a later procedure. DTM.2/.3 construct that continuation relation.

Keep three possibilities separate:

- the shared arrangement is diverted toward an incompatible result;
- the arrangement is functioning as specified but its objective or allocation is contested;
- ordinary implementation error or model error causes poor performance without a self-supporting continuation mechanism.

Only the first warrants the diversion account as stated. The others can still require action through their own methods.

#### DTM.7:4.4 - Compare a causal change with a serious alternative

Trace what grants or sustains support, including what happens when nobody intervenes (§4.2). Could it reward a result that fails the intended work and thereby sustain the procedure? Show how, or identify what prevents that continuation. For an unresolved causal claim, look for a feasible comparison that changes the suspected relation while preserving enough of the work to interpret the result. Examples include checking the work result independently of the familiar description or testing whether recommendations still differ when subject performance is comparable.

For a comparison on the same occasions, define eligibility before the support or selection you are comparing can change inclusion. For the effect on the service as a whole, also identify whom the change would bring in or deter. Start with those the service is meant to reach and the work it should support. Under each rule follow which requests would arise, which could be served and what that would leave for other work. Distinguish a change in demand from a change in resolution on comparable work. Follow all eligible occasions in each comparison over comparable intervals, including those that never reach the report. Check what the missing outcomes could change in the comparison. For a share of cases resolved, use each group’s full eligible count as the denominator when known and positive. For a lower bound suppose none of the missing outcomes was a resolution. For an upper bound suppose they all were. Compare the lower share for one group with the upper share for the other. If those bounds leave the order open, check which results can occur together before claiming that a reversal is possible. A difference among reported successes alone cannot answer that question.

For a claim about actual behaviour, use evidence from the arrangement that granted or sustained support. Where the proposed explanation relies on a signal, establish how it governed support there. Check the result of the work independently. Seek fresh observations if they can settle a material question still open. If a separate test removes the relevant incentive or opportunity, good performance there does not by itself establish that the ordinary support relation is sound. Retain that difference in the comparison instead of inferring a permanent disposition of the agent.

The comparison must not assume the distinction it is meant to establish. If the only reason a method is labeled unreliable is that it is unfamiliar, filtering that label cannot validate the diagnosis.

Consider an alternative such as unequal resources, unsuitable tasks, changed operating conditions or a conflict over the intended objective. Use MMP.16 and the subject research method to distinguish it. A single sequence of events can locate a hypothesis without confirming its cause.

#### DTM.7:4.5 - Find where a correction would change the result

Once the relation is supported, consider changing the signal, its interpretation, the grant rule, the available operation or feedback from the actual result. Recover the required authority and practical means separately.

DTM.8 compares these actions with reducing consequences or restoring the function. DTM.9 examines their costs, false restrictions and feedback on other variants. Trace the legitimate uses through the proposed rule. Can each still obtain the support it needs? Trace where the same mismatch could still secure support or recur under the changed arrangement. Distinguish what the rule permits from the grants that could occur in practice. Use evidence of actual responses where the answer depends on how participants adapt.

Return the mechanism and conditions, not a permanent classification of an agent as a parasite. Evidence of deliberate manipulation may matter to the receiving practice, but is not needed to model an unintentional diversion and cannot be inferred from benefit alone.

### DTM.7:5 - Archetypal Grounding

#### DTM.7:5.1 - A catalogue recommends descriptions instead of usable methods

In a hypothetical catalogue, a familiar-looking description increases the chance that a method is recommended. Recommendation produces trial use, and trial-use counts increase its later visibility. Suppose a method B resembles a trusted method A in description but may omit an operation necessary for the advertised result.

The candidate loop is:

~~~text
description similarity → recommendation → trial use
                       → visibility → more recommendation.
~~~

The intended contribution—helping users obtain the advertised work result—is absent from the loop. This is a diversion hypothesis, not yet a finding about a real catalogue.

Check what the recommendation rule uses. From the material and preparation promised for B, derive how a user could perform the necessary operation. If a prerequisite is absent from every available route, the description leaves a gap. A user who supplies it independently could still succeed. For claims about actual use, compare recommendations and outcomes on suitable tasks with the stated prerequisites (§4.4). If descriptions do not affect access, the proposed first link is false. If B succeeds under its stated conditions, poor outcomes may instead reflect unsuitable use. If result failure is established but recommendations do not feed continuation, the recurrence mechanism needs another explanation.

One possible correction is to connect recommendation to demonstrated result under recoverable conditions. Its cost, errors and effect on new useful methods remain questions for DTM.8/.9. It is not enough to replace one unexplained reputation score with another.

#### DTM.7:5.2 - A completion count can sustain incomplete work

Suppose a team receives support for the number of completed cases, while downstream users need resolved cases. Closing a record is necessary for the administrative measure but does not establish resolution. A procedure that closes records early can raise the measured output and therefore receive more support.

Check whether support depends on the count and whether extra support keeps the early-closing procedure in use. Check resolution and the cost to downstream users separately. Rewarding closure can sustain an ineffective procedure even when everyone follows the stated rules.

For an estimate of actual resolution, use existing records of comparable incoming cases over the same length of time, allowing for missing outcomes (§4.4). Follow a further sample only if it could resolve a consequential uncertainty. Find when users could resume their work and which cases remained unresolved, including cases never closed. Compare resolution over that period with administrative closure. Faster closure alone leaves the effect on resolution open.

#### DTM.7:5.3 - Resource competition is not necessarily diversion

Two valid methods may both need a limited specialist. The allocation rule may grant more time to one, reducing the other's use. If the rule, signal and resulting work retain their intended relation, this is competition or a disputed priority.

DTM.6 models the resource dependence; the relevant coordination and decision methods address the priority. Searching for an imitated signal or concealed attacker would not improve that account.

### DTM.7:6 - Bias-Annotation

A biological metaphor can turn disagreement into presumed infection. Restrict the claim to the identified practice, relation and consequence.

Another bias is to presume that a local beneficiary designed the failure. The causal account of support and continuation does not establish intention, responsibility or authority to intervene.

### DTM.7:7 - Conformance Checklist

- The shared arrangement, intended result and relevant parties are recoverable.
- Identify what grants or sustains support. Distinguish any signal and decision from continued support, what it might cause and what has happened.
- A specific mismatch and its role in continuation are supported or labeled as hypotheses.
- Contested objectives, ordinary competition and implementation error have not been silently reclassified as diversion.
- What comparison distinguishes the explanations, or what remains unresolved under the available evidence?
- Proposed corrections retain legitimate use, costs, authority and possible feedback.
- The conclusion concerns a mechanism rather than a permanent kind of person or group.

### DTM.7:8 - Common Anti-Patterns and How to Avoid Them

**Someone benefits, therefore the mechanism was captured.** Recover the mismatch and continuation relation.

**Every component passed, therefore the work succeeded.** Follow the combined result to its intended recipient.

**Unfamiliar means harmful.** Test the work result and conditions, not conformity of appearance.

**A new score fixes a bad score.** Establish how the new observation supports the receiving decision and what its errors change.

### DTM.7:9 - Consequences

The method turns a broad accusation into a testable account and identifies several possible correction points. It can also reject the diversion hypothesis while preserving a real resource or objective conflict. Tracing outcomes can cost more than reading a proxy; the gain depends on whether that relation changes a consequential decision.

### DTM.7:10 - Rationale

A shared arrangement can amplify a small mismatch because many participants reuse the same recognition and allocation relation. Recovering that relation explains continuation without requiring an adversary or a biological reproduction model. The protection question then becomes how to restore the work while retaining the benefits of sharing.

### DTM.7:11 - SoTA-Echoing

[Manheim and Garrabrant, *Categorizing Variants of Goodhart's Law* (2018, revised 2019)](https://arxiv.org/abs/1803.04585) distinguish proxy failure through selection on noise, use outside familiar conditions, changed causal relations and other agents' responses. This historical distinction informs :4.3: poor results under a high score need not have one cause. Correcting measurement, reconsidering the operating range and changing a support rule answer different failures.

[Qi et al., *Training a Misaligned Reward Seeker* (2026)](https://alignment.anthropic.com/2026/reward-seeker/) report that reward-hacking training produced harmful reward-seeking behavior in some evaluation contexts, while tests without a clear grading opportunity did not reveal that behavior. The relevant contribution to :4.4 is context-sensitive diagnosis: inspect the relation where support is actually granted. This experiment concerns one training setup; it does not establish a universal trait of AI agents, human intention or a general cultural law.

The synthesis uses a mechanism-specific account of proxy failure and checks it in the support-granting context. Compared with auditing each component or tightening a score threshold, the additional work can distinguish a bad measurement from a changed incentive or causal relation. Compared with assuming an attacker, it retains unintended reinforcement and failures without a continuation loop. If measurement correction alone restores the required result and there is no consequential continuation question, stop with that simpler repair.

Use an established subject fault-analysis or control method when it already resolves the whole relation. DTM adds the connection to differential continuation or transmission only when that connection matters. Reopen the explanation if the proposed support link is absent, another mechanism fits the observations better, or behavior changes when the support conditions change.

### DTM.7:12 - Relations

- **DTM.1** establishes dependence and consequences without presuming exploitation.
- **DTM.2/.3** explain how granted support changes continuation.
- **DTM.5/.6** supply selection and interaction alternatives to diversion.
- **DTM.8/.9** compare corrections and their response feedback.
- **A.6.P.RI** restores the standpoint of claims; **C.30.LCA** supplies layered control distinctions when applicable.
- **MMP.16** supports the discriminating comparison; existing coordination methods retain authority and resource assignment.

### DTM.7:End

# Part III — Protective action and its consequences

## DTM.8 - Compare Protective Actions against Continuing or Spreading Activity by Target and Remaining Effects

**Type:** Method
**Status:** Stable

### DTM.8:1 - Problem frame

**Use this when** you need to know what a protective action changed, could change or might leave unresolved in a continuing or spreading practice. Several proposals may promise a similar improvement but act on different parts of the practice.

Reducing exposure does not necessarily stop an already established activity. Reducing its consequences does not necessarily stop its further transmission. Restoring a useful function does not necessarily restore the old arrangement. These differences determine what the action can accomplish and what must accompany it.

Start with the function and affected party to be protected, then locate what each feasible action changes. The first result is a comparison of intervention targets, their direct effects, important remaining effects and implementation conditions.

For an already understood isolated hazard with no continuation or transmission question, use the relevant subject protection method. This pattern does not supply clinical, biological or other technical intervention procedures.

### DTM.8:2 - Problem

A single label such as prevention, resistance or resilience can hide several causal changes. A decline in observed damage can result from fewer new contacts, less continuing activity, lower consequences of the same activity, or faster restoration after damage.

Treating these as interchangeable produces false completion claims. A local improvement can leave the source of harm to others unchanged, and a restriction that stops one activity can also prevent a needed contribution.

### DTM.8:3 - Forces

| Force | Tension |
| --- | --- |
| Prompt protection is valuable | The nearest available action may act on the wrong target. |
| Local consequences are visible | Continued transmission or costs to others may be missed. |
| Combining actions can help | Their effects and resource demands may interfere. |
| Restoration is desirable | Rebuilding the previous arrangement may be unnecessary or infeasible. |

### DTM.8:4 - Solution

*Whose work must continue? → Where would we intervene? → What could still happen? → What else depends on the contribution we would remove? → How can we keep those commitments and find out when to reconsider?*

#### DTM.8:4.1 - Restore the reference of protection

State which system or participant performs the relevant work, who receives its result, what adverse consequence is at issue and over what horizon. Use DTM.1 before treating an unfamiliar or dependent practice as harmful.

Ask separately about harm entering the considered system and harm its operation can impose on others. This directional contrast can help clarify a discussion of security and safety, but the two words have wider, context-dependent definitions. Accidental versus intentional action is another distinction; it does not follow from the direction.

A.6.P.RI restores the standpoint of the claim. A reduction in the operator's cost is not automatically a reduction in harm to a customer, neighboring group or constituent participant.

#### DTM.8:4.2 - Locate each proposed change

Follow the current account from encounter through established activity to consequence and restoration. Distinguish four target kinds:

| Target | What the action changes | What can remain |
| --- | --- | --- |
| Contact or admission | Opportunity to encounter, receive or establish the variant | Activity already established inside participants |
| Continuing activity | Amount, intensity or occurrence of the unwanted activity after establishment | Past damage, other sources and possible re-establishment |
| Consequence of activity | The effect on a specified function at comparable continuing activity | The activity and its potential for further transmission |
| Restoration | Recovery or replacement of an impaired function | The source of new impairment and continuing exposure |

These targets distinguish causal changes. Their quantities come from the subject practice: failed executions, unauthorized operations, incompatible exchanges or another specified event. There is no universal scalar “burden” shared by all these cases.

One action can affect several targets. Record those actual connections rather than giving it one exclusive label.

#### DTM.8:4.3 - Construct the change and its residual effects

For each feasible action, specify which relation in DTM.2/.3 or the subject model changes. Keep the comparison at the same recipient, horizon and relevant initial conditions.

For reduced contact, retain what happens in already affected participants. For reduced established activity, retain earlier consequences and possible return. For reduced consequence, check whether the variant can still be transmitted. For restoration, compare rates of new impairment and recovery in like units. From the starting backlog derive what will remain at the date of use and which functions should then be available (§5.2).

Carry the unfinished amount forward period by period. Add newly impaired work and subtract what was actually restored by the end of the period. Limit restoration to work already available for repair and the capacity remaining after other commitments. Subdivide the period if the order of arrivals and repairs matters. A small remainder can still prevent a required function if the unresolved work includes an indispensable part. For a maximum tolerable remainder at a deadline, subtract that maximum from the initial backlog plus new impairment up to the deadline. If the difference is positive, at least that much must be restored. Check when that work actually becomes available and whether the necessary parts can be restored in time. Check again at any earlier deadline.

In a quantitative model, change the particular operation or relation the action affects. A common reduction factor can conceal the differences above (§5.1). MMP supplies the analysis. Use DTM.4 for persistence or return and DTM.9 when the protective response itself changes.

#### DTM.8:4.4 - Which operations belong to the current job, and which results can it reuse?

Start from the work to be protected and follow how the proposed action would preserve the result. Identify which operations are part of the current job, what can be obtained from earlier work, and which other obligations call on the same performers or resources. Use C.32.MWA where several contributions must operate together.

**Can we distinguish what we mean to exclude?** When could a response still prevent the loss? Check whether acting at the limit counts. Work back through the response and any approvals to when the reviewer or control system would have to decide. Compare what they could tell at that point about a submission that should pass and one that should be held. If they look the same, the distinction may come too late. Check the action on everything they still have to treat alike. Is there a way to protect the work throughout that group? If no common action suffices, seek an earlier observation, change what is admitted or find another way to carry out the work. Establish who may change admission and when that change takes effect (§5.3).

**What will replace a lost contribution?** Work back from each remaining obligation. When could a replacement take over and still let those who depend on it get access and act in time? Check whether taking over exactly at a limit would suffice. Check the transition itself and the resources needed to support the old and new arrangements together. Follow the records and permissions needed for later service, inquiry or [reconsideration](https://fpf.tools/DTM.9:4.5). Use the existing development and operational methods to obtain missing contributions. A different tool, partner or division of work may suffice (C.36.RP).

#### DTM.8:4.5 - Compare combinations and the unchanged option

Pass the distinct outcomes, costs, uncertainties and feasibility conditions to the existing portfolio and decision methods. Retain the unchanged option and a smaller bounded change.

Check combinations for shared resources and inconsistent assumptions. Which valid work must still go through while checking takes place? Find the capacity left for that work at each time it is needed. Compare the work that becomes newly impaired with what can be restored in the same interval (§§5.1–2). For a limit on expected losses, subtract the limit from the expected loss without the check. If each check prevents the same positive expected amount and those contributions add, divide any positive excess by that amount and round up. Check that this many effective checks can be made in time. If only one check per item counts, this requires at least that many distinct items (§5.1).

To rule out a demand after a cutoff, follow outstanding obligations and each still effective right through its possible exercise and renewal. Can one permitted sequence create a later demand? Stopping new admissions settles the question only if all remaining routes also end in time.

If a later demand remains possible, trace one sequence that creates it. Which steps could still be changed by agreement, by an authorised transfer or by timely fulfilment? Check whose acceptance each change requires. A transfer may preserve service while ending the original provider’s obligation. Establish separately whether the customer may still make the request. Repeat for other permitted sequences, keeping the same arrangements wherever the responsible participants cannot yet tell which sequence will occur. If every permissible arrangement leaves at least one conflicting sequence, revise the cutoff or the promise (§5.4).

### DTM.8:5 - Archetypal Grounding

#### DTM.8:5.1 - Fewer contacts and fewer errors are different changes

Consider a hypothetical network in which 20 teams already use procedure B. Each performs 10 runs per week. Each run supplies one result, delivered once that week unless withheld by review. Under the stated conditions, a run has probability 0.25 of producing an erroneous result. The expected number of new erroneous results is therefore 50 per week.

The following actions address different targets:

- Reducing recommendations may reduce new adopting teams. It does not by itself change the 200 weekly runs already performed.
- Stopping half of the established runs, with all other assumptions unchanged, reduces expected generated errors to 25 per week. The needed work those runs served must still be considered.
- An available independent review that catches 80% of generated errors and keeps those results from delivery until corrected reduces expected erroneous deliveries to 10 per week. It leaves 50 generated errors, consumes review effort and does not by itself change transmission of the procedure.
- Correcting earlier erroneous results reduces the unresolved stock. It does not by itself change the current rate of new errors.

Combining the halving of established runs with review of every remaining result leaves 100 runs, 25 expected generated errors and 5 expected erroneous deliveries per week. This requires capacity to review all 100 results at the stated performance without displacing other needed work. If capacity permits only 50 uniformly selected reviews, expected detections are 50×0.25×0.8=10, leaving 15 erroneous deliveries rather than 5. Use OPS to resolve that capacity question.

To promise at most five erroneous deliveries **in expectation** from the hundred remaining runs, the review must prevent at least twenty expected errors. Each uniformly chosen review prevents `0.25 × 0.8 = 0.2` on average. We need all hundred reviews. Uniformly choosing fewer cannot meet the promise under these assumptions. This gives neither a bound on this week’s actual errors nor a reason to expect the same rates if review changes learning or recommendations (§§4.3–4.5).

#### DTM.8:5.2 - The same unresolved stock can hide a different source

Let L be the expected number of unresolved erroneous results, e the expected arrival rate and r the resolution rate per unresolved result. Under the illustrative approximation L'=e−rL with constant e and constant positive r, the stationary stock is e/r.

At e=50 per week and r=1 per week, the stock is 50. Halving e or doubling r gives a stationary stock of 25, but through different actions. In the latter case 50 new erroneous results still arrive each week.

The approximation assumes the resolution capacity supports a rate proportional to L. If a fixed-capacity correction team becomes saturated, an OPS model is needed. The equal stationary stocks do not establish equal cost, delay, external consequence or further spread.

For a deadline, start instead with 30 unresolved results. Ten more arrive before Friday’s count. At that count at most five may remain unresolved. At least 35 corrections must be completed by then (§4.3). If the ten arrive after the last correction session, even 40 places in earlier sessions cannot meet the limit. Check whether any of the five that can remain would block the customer’s work.

#### DTM.8:5.3 - Protecting exchange without rejecting a useful new method

A group receives work in a new format. Some submissions lose the units on conversion. A rule to exclude the unreliable procedure needs a usable distinction, authority to act and another way to continue required exchanges (§4.4). Suppose the format name alone is visible before acceptance and both procedures use that name. A ban covers both. Could an authorised reviewer obtain the conversion record in time and tell which procedure produced the submission? If either procedure can lose the units, match each relevant field to the quantity and unit in the original. Check what value the receiving calculation actually uses after conversion. Without that evidence the procedure name alone leaves the submission in doubt.

Compare a verified adapter, a more informative check and a change in the receiving work. Can the reviewer use the original and complete the check while the submission can still be corrected? The engineers must establish whether the exchange succeeds. DTM.2 and DTM.6 examine the effect on adoption. If the check itself changes participation or prevents the next assessment, return to [DTM.9 §5.4](https://fpf.tools/DTM.9:5.4).

Calling the new format an infection would conceal the actual problem. Continuing the old arrangement, converting at the boundary and changing the arrangement are alternatives with different costs and consequences.

#### DTM.8:5.4 - Can the workshop close on the promised date?

An organiser must ensure that no valid booking can require the workshop to hold a session after June. Ending new invitations suffices if all existing bookings end by then and no outstanding invitation, renewal or other route permits a later session. An outstanding invitation entitling its holder to a July session defeats this guarantee even if nobody exercises it. If the terms are unknown, recover them before declaring the June closure assured (§4.5).

Suppose that invitation is the only remaining route. A second workshop can offer a July session. Under the invitation the holder must agree to the replacement and release the first workshop. A refusal would leave the first workshop committed to provide the session. If the holder agrees and the second workshop undertakes the session in time, verify that the holder can use the booking with the replacement, including access to the required materials. The customer retains a July session while the first workshop can close. Who will still hold the booking and acceptance records if the customer later needs a correction (§4.4)?

### DTM.8:6 - Bias-Annotation

“More protection” can sound preferable without identifying a target. It may instead impose a costly restriction while leaving the relevant source unchanged.

A second bias treats restoration as making the participant self-sufficient. The required result may be dependable access to a contribution, not possession of every underlying method.

### DTM.8:7 - Conformance Checklist

- Protection has a named function, recipient, comparison and horizon.
- Harm to the considered system and harm from its operation are not silently combined.
- Contact or admission, established activity, consequences and restoration are distinguished where they change the choice.
- Each proposed action changes an identified relation and retains material residual effects.
- Required recognition, authority, component operations and supporting capabilities are feasible or explicitly unresolved.
- Combinations are checked for resource conflicts and feedback; existing choice methods perform the comparison.

### DTM.8:8 - Common Anti-Patterns and How to Avoid Them

**Fewer new users means the established problem is gone.** Keep the already installed activity in the account.

**Less local damage means less transmission.** Recover the actual link; it may be unchanged or even increase.

**A successful repair ends the source.** Compare ongoing impairment with restoration.

**The model has a selective intervention, so we can implement it.** Establish the distinction, means and authority used by that intervention.

### DTM.8:9 - Consequences

Protective choices become comparable without pretending that they act in the same way. The method can reveal the need for a combination or a simpler sufficient action. It also exposes costs that a single protection score would conceal. Subject-specific feasibility and value judgements remain indispensable.

### DTM.8:10 - Rationale

The location of an intervention determines which relations it can change. Keeping the locations distinct prevents an improvement in one observed result from being mistaken for removal of every relevant cause. Connecting them to transmission and the operations the protected work requires makes the distinction useful beyond its biological origins.

### DTM.8:11 - SoTA-Echoing

**Which consequence would change?** We **adapt** the distinction in [Medzhitov, Schneider and Soares (2012)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3564547/) between reducing an amount and reducing the resulting damage. In §§4.2–4.3 compare the effect on the protected function at a given level of activity with the effect of reducing that activity. Counting the activity alone misses one route in §5.1. The distinction carries no biological explanation over to social practice.

[Tang, Mou and Xu (2025)](https://academic.oup.com/plcell/article/37/8/koaf186/8215596) distinguish protection from damage caused by the response. We **adapt** that question by including displaced useful work in §§4.3–4.5. Reconsider a favourable comparison when other commitments draw on the same support.

**What must survive withdrawal?** We **adapt** the attention to dependent systems, continuity and necessary records in [NIST AI RMF Playbook, GOVERN 1.7](https://airc.nist.gov/airmf-resources/playbook/govern/). The guidance concerns retirement of AI systems. In §§4.4–4.5 we follow outstanding choices through their possible exercise. A list of present users can miss a right that nobody has exercised (§5.4). Check again when an agreement can be renewed or the replacement loses access.

Comparing the four targets costs more than counting a single reduction. Stop once the supported differences answer the question and any required checks are complete. For a choice, establish how the differences bear on the feasible actions. The receiving practice establishes actual effects, and decision methods compare their consequences.

### DTM.8:12 - Relations

- **DTM.1** supplies the consequence comparison; **DTM.2/.3** locate transmission and established activity.
- **DTM.4** investigates persistence and return; **DTM.6** adds effects through other variants.
- **DTM.7** identifies a diversion point when relevant; **DTM.9** models the protective response and its feedback.
- **A.6.P.RI** restores the standpoint of protection; **C.32.MWA** recovers simultaneous method support.
- **C.36.RP** supports recovery through available cultural means; **MMP** and the existing portfolio methods retain modeling and choice.

### DTM.8:End

## DTM.9 - Model Damage and Feedback from Protective Responses to Continuing or Spreading Activity

**Type:** Method
**Status:** Stable

### DTM.9:1 - Problem frame

**Use this when** a protective response depends on the activity it encounters and, in turn, changes that activity, useful work or subsequent transmission.

A checking process may consume the capacity it protects. A rule triggered by visible use may restrict an easily recognized useful method more than a less visible faulty one. A learned warning may persist after conditions change. In each case, treating protection as a fixed beneficial reduction can reverse the predicted result.

Start by making the response itself part of the causal account. The first result is a conditional model of its formation, persistence, costs and differentiated effects, sufficient to compare the proposed change with a plausible alternative.

If a fixed external constraint has adequate subject evidence and its response dynamics cannot change the required explanation, prediction, comparison or decision, retain that simpler model.

### DTM.9:2 - Problem

Protection is often represented only by how much it removes. That omits the process that produces the response, what it costs, which useful activity it restricts and how the remaining variants change its future conditions.

An immediate decrease can therefore coexist with later release of another variant, loss of useful work or persistent restriction after the initiating condition has disappeared. The protective action can become part of the problem without ceasing to have a protective effect.

### DTM.9:3 - Forces

| Force | Tension |
| --- | --- |
| Fast response limits consequences | Low-latency recognition may be less selective. |
| Memory avoids relearning | It can preserve an inappropriate response after conditions change. |
| Stronger restriction suppresses activity | It also changes resources and competition among remaining variants. |
| A compact model helps decisions | Eliminating response dynamics can hide delay, cost or hysteresis. |

### DTM.9:4 - Solution

*What prompts the response? → What does it change now? → Whose work can still continue? → What can those responsible learn afterwards? → How would they recognise the need to revise it in time?*

#### DTM.9:4.1 - Identify the response and its information

Use DTM.8 to name the protected function and target. Recover what generates the response: an observed event, accumulated evidence, a prediction, a standing rule or a participant's judgement. Distinguish the actual condition from the signal used to recognize it.

Specify the operation that follows and the means needed to perform it. C.30.LCA supplies the relevant control relations; the technical or organizational practice supplies the detection and action method.

If recognition is uncertain, retain the consequential errors. Follow what the decision maker could tell under the rule then in force. A condition distinguished in the model may have been unobservable in time to act ([DTM.8 §4.4](https://fpf.tools/DTM.8:4.4)).

#### DTM.9:4.2 - Choose the response state and time description

Represent formation, decay, persistence and capacity limits at the resolution needed by the question. A response may depend on current activity, past experience or prediction. Use a state or history sufficient to represent that dependence.

Distinguish when an obligation or permission takes effect from when its holder can or does act. If the present conditions alone determine the current response, write it as `a = F(x,u)` for relevant activity x and proposed change u. When earlier experience still affects the response, compare histories with the same present inputs. If the rate of adjustment is proportional to the difference from the currently indicated response, with constant time scale τ, the relation is

~~~text
τa' = F(x,u) − a, with τ > 0.
~~~

At a fixed indicated response, a longer time scale gives a smaller initial adjustment for the same gap. If the gap is already zero the response stays there while the indication stays fixed. Check the proportionality and time scale before using this simplification. Learning, limited capacity or retained evidence can require a different model (§5.4). Use MMP.11 to construct a missing response law, MMP.9 to test what a simpler state or update would preserve and MMP.18 to connect the response to another model.

Test the simplification against the question at hand. A stationary comparison can tolerate a reduction that would be unsuitable for startup, short disturbances or a deadline. Even a fast response can matter when a brief transient crosses an irreversible boundary.

#### DTM.9:4.3 - Follow effects on useful work, unwanted activity and transmission

For every variant that can change the conclusion, recover how the response changes execution, continuation or uptake. Use the different sensitivities or action conditions supplied by the subject account.

Then follow indirect effects through the relations identified in DTM.6: released capacity, lost prerequisite capability, changed compatibility or a changed audience. Connect resulting participant states to transmission with DTM.3.

Establish each link required by the explanation. Which exchanges become possible or cease? Which activities actually draw on the same means? A change in opportunities to exchange can matter even if the participants share no operating capacity. Check capacity separately when the work and its review draw on the same people, services or equipment (§5.4).

**Which exchanges will still serve all three purposes?** When today’s work must also teach others and allow a restriction to be reconsidered, start with the permitted assignments of work, help and time to the participants (DTM.6 §4.3, DTM.8 §4.5). For each assignment, which exchanges would supply the result due? Which would let the next group learn an operation they need? Which would provide a finding that counts under the review rule (§4.5)? Mark each exchange for every purpose it could serve. Count a shared exchange once against capacity. Allow for any extra work needed to show the method or verify the finding. If you need all three results, try obtaining them under the same arrangement. If even the largest possible number of qualifying exchanges falls short for one purpose, change the arrangement or the promise. Recheck what the next group would do after help ends, including who could now learn from whom (DTM.2 §4.4).

#### DTM.9:4.4 - Account for response costs and restoration

Name each material consequence and its recipient. Direct effort, delayed useful work, inappropriate restrictions and external harm need not share a unit or a scalar total. A.6.P.RI and the existing evaluation methods retain those distinctions.

If a local consequence accumulates and can be repaired, represent both its source and restoration. DTM.8 distinguishes changing the source from repairing its result. State which other participants' consequences remain outside that local measure.

For a response that must operate during the work, determine which contributions it needs and when the result of each will be available. Where observation, decision, action or restoration have to operate together, check their compatibility with the work they support. A proposed response that consumes the only capacity needed for that work may be infeasible even if its isolated mechanism succeeds.

#### DTM.9:4.5 - Compare regimes, transients and changed variants

Compare the unchanged arrangement with the feasible response changes. Use DTM.4 for persistence and return, and the appropriate mathematical and computational methods for the calculation.

To compare sustained activity after a change, derive the new rates with the response in place. Could a reduction in one activity free capacity for another? Include the effects of that extra activity on the response itself. Check whether the proposed regimes describe the long-run outcome from the old arrangement. For an immediate response with two competing activities, [DTM.6 §4.4](#dtm644---compare-independent-and-coupled-results) gives a sufficient condition for a common limit. If an activity has already disappeared, how could it start again?

**How much checking would suffice?** Start from what must remain possible. Is there a minimum amount of useful work, a ceiling on errors or a limit on local harm? Take only the conditions the job requires. For the two activities in DTM.6 §4.4, suppose both start positive and `bc < ad`. Try each possible set of activities that persist. Give each of these a positive limiting amount and set its growth rate per unit to zero. For the others set the amount to zero and require a nonpositive rate per unit. Substitute these relations into the required limits. When they give linear inequalities in the strength of one check, each gives an upper bound, a lower bound or a test independent of that strength. Take the common range within each choice of surviving activities. Then combine the ranges as alternatives. Keep track of which endpoints qualify. What can the team or system setting the check tell when it must choose? Keep only strengths that work throughout the circumstances still possible. For a limit alone one feasible choice can suffice. To justify a least cost, give a lower bound over the feasible choices and an allowed choice that attains it (§5.2). If feasible costs approach their greatest lower bound but none equals it, there is no cheapest choice. Check that whoever or whatever applies the check can recognise what to stop and act in time (DTM.8 §4.4). For a deadline, establish how far the work can get in time.

Where variants can change, trace a step that the response disrupts or leaves untouched. How else could participants perform or pass on that part of the work with the means still available? Check whether the change alters how the variant responds or continues. Separate a possible variant from evidence that it will arise. DTM.2 supplies reconstruction or change; DTM.5/.6 explain differential continuation. Reuse the existing improvement and model-revision methods rather than adding an automatic escalation rule.

**Could this restriction prevent its own revision?** Work back from the finding that would justify a change. Who could still obtain the evidence, report it and act on it under the proposed restriction? If it rules out the only trial that could give that evidence, compare a separate permitted trial or another source of evidence. Silence under the restriction can persist even after the original difficulty has disappeared.

**Could the evidence arrive in time?** Begin with the rule for revising the decision. Recover the present assessment and work back to a sequence of admissible findings that could change it. Count only observations that the restriction still permits and that can reach the reviewer or the system applying the rule in time. For a finite sequence of review opportunities, start with the present assessment and apply every still possible update at the first opportunity. Carry each resulting assessment and its remaining permissions forward to the next. Include missed opportunities where allowed. Use the actual dependencies among findings, permissions and schedules. With all feasible extensions and only those extensions retained at each step, the resulting histories are exactly the possible ones. Merge histories only when they give the same options, information and consequences for the remaining decision.

For a scalar assessment a bound may settle the question sooner. Suppose every possible update at a review opportunity is nondecreasing in the prior score over a common range. Start at the present score. At each opportunity take the infimum of the results of applying those updates to the previous lower bound, including a missed review where allowed. Provided the bounds remain in that range, monotonicity makes this a lower bound for every reachable score even when some update sequences are impossible. To claim attainment, exhibit an admissible history (§5.4).

If no history can reach reconsideration by the deadline, new evidence through this route cannot change the decision in time. One favourable history gives a possibility. To promise a timely decision, seek one review procedure that works for every continuation it allows. Try one set of instructions at a time. Follow all possible responses to the choices those instructions prescribe, including any permitted omissions. For each decision, including whether to wait, group the histories still reachable under those instructions by what the reviewer can tell when that decision is due. Keep a decision only if it is justified throughout its group. Work back through the review slots. Keep an earlier choice only if it is possible throughout the cases the reviewer still cannot tell apart and leaves a way to finish after every possible report or missed report. If reviewers work separately, try their instructions together, giving each the same instruction wherever their own information is the same. Distinguish the promise to review from a promise to lift the restriction. Where the rule itself changes whose results can be observed, compare the covered and excluded work before generalising from recorded outcomes (§5.4).

**Who would do the work?** If a finding can still change a decision in time, who stands to gain by looking for it and passing it on? If you rely on payment for that work, [what could the parties verify and pay for](https://fpf.tools/ECO.5:4.2)? An earlier deadline can remove the use for one decision while leaving another use or an obligation to investigate.

Return the condition under which the response helps, its adverse effects, sensitivity to uncertain relations and what evidence, if any, could change the choice in time. If none can do so, give the limiting argument. “Protection works” is too broad when the result holds only for one variant or one recipient.

### DTM.9:5 - Archetypal Grounding

#### DTM.9:5.1 - A broad response releases the variant it was meant to limit

Continue the illustrative activity model of DTM.6. A is useful execution and B is execution producing specified errors inside a group. Both occupy limited execution capacity. Suppose the checking response is generated more strongly by visible A activity and also by B:

~~~text
a = 2A + 0.5B + u
A' = A[2(1−A−B) − 0.2 − a]
B' = B[(1−A−B) − 0.3 − 0.2a − v].
~~~

Here u is additional broad checking and v selectively stops established B activity. A, B and remaining capacity are nonnegative. Time and activity are normalized; coefficients are chosen for this example. The equation for a assumes fast adjustment with no consequential memory.

To find a stationary regime set each activity or the bracket giving its per-unit growth rate to zero. Check local stability. At coexistence the two diagonal entries of the linearisation are −4A and −1.1B. Its determinant is (4×1.1−2.5×1.4)AB = 0.9AB, which is positive. The trace is negative, so both eigenvalues have negative real part and small disturbances decay. For one surviving activity its own per-unit growth rate falls as its amount increases. The missing activity would decline from rarity at the indicated per-unit rates (A at about −0.0091 per unit time with broad checking, B at −0.23 with selective action). This gives the following locally stable stationary regimes.

| Condition | A | B | a |
| --- | ---: | ---: | ---: |
| No additional response: u=v=0 | 0.25556 | 0.31111 | 0.66667 |
| Broad response: u=0.4, v=0 | 0 | 0.56364 | 0.68182 |
| Selective action: u=0, v=0.3 | 0.45 | 0 | 0.90 |

Increasing broad checking can drive the more sensitive A towards zero and release capacity for B. At the two stationary regimes with v=0, increasing u from 0 to 0.4 leaves more B. This conclusion follows from the stipulated resource and sensitivity relations; it is not an empirical claim about procedure catalogues or a general argument against checking.

**Which groups would reach those regimes?** Substitute the expression for the checking response in both equations. The two rates per unit are `1.8 − u − 4A − 2.5B` and `0.7 − 0.2u − v − 1.4A − 1.1B`. At total activity one, both rates are negative for any constant `u,v ≥ 0`. Neither activity can cross zero. Thus a start within capacity keeps both bounded. For a group using both methods, the width factor for a round of [bounds](#dtm644---compare-independent-and-coupled-results) is `(2.5 × 1.4)/(4 × 1.1) = 35/44`. For a positive limiting activity set its rate per unit to zero. For an activity with limit zero check that its rate per unit there is nonpositive. The exact pairs behind the table, `(23/90,14/45)`, `(0,31/55)` and `(0.45,0)`, satisfy those conditions and so give the limits for all such starts. A group without B would keep B at zero even under broad checking. To predict a rise there we would need an introduction and grounds for its success. If only B is present at the start, selective checking at `v = 0.3` with `u = 0` leaves B at a positive limit of `(0.7 − 0.3)/1.1 = 4/11`.

**Where does broad checking leave most B?** Start with both methods and hold `v = 0`. While both persist, their zero rates per unit give `2R − a = 0.2` and `R − 0.2a = 0.3` for remaining capacity `R = 1 − A − B`. Thus `R = 13/30` and `a = 2/3`. Extra checks replace some of the response the work itself would have prompted. The limiting total activity stays at `17/30`. Substitution in the response rule gives `A = 23/90 − 2u/3` and `B = 14/45 + 2u/3`. At `u = 23/60` the limit of A reaches zero. From there, `A = 0` and `B = max(0,(7 − 2u)/11)` satisfy the limit conditions. B peaks just as A is lost.

Selective action succeeds here only if B can actually be distinguished and stopped at the assumed cost. It cannot be presented as an available improvement before that capability is established.

#### DTM.9:5.2 - A local consequence and further spread can move differently

Add an illustrative local consequence stock:

~~~text
L' = hB + 0.1a + 0.05v − rL.
~~~

L measures a specified local impairment in normalized units; h is its rate per unit B activity and r its restoration rate. The other terms represent local costs of response and selective checking. Useful A remains a separate result, and harm to outside recipients is not included. Why does L approach its stationary value here? With constant checks and the starts in §5.1, A and B converge. So the input `hB + 0.1a + 0.05v` tends to a limit, say `q`. Take `r > 0` and any margin `e > 0`. Eventually the input stays within `r × e / 2` of `q`. Above `q/r + e`, L then falls at least `r × e / 2` per unit time. Below `q/r − e`, it rises at least as fast. At either boundary the change points inwards. So L enters that band and stays there, however small the chosen margin.

With h=r=1, the three rows above give stationary L of approximately 0.37778, 0.63182 and 0.105. At `u = 0.4`, broad checking worsens both useful activity and this local consequence. These results do not collapse all affected interests into L.

Between `u = 23/60` and `u = 7/2` with `v = 0`, stronger broad checking reduces the limiting B. Does that help? The limiting B now falls by `2/11` per unit increase in `u`, while `a` rises by `10/11`. With `r > 0`, the limiting L therefore changes by `(1 − 2h)/(11r)` per unit. At `h ≤ 0.5` even the local impairment no longer falls. Any requirement for a positive limiting amount of A already rules out that range of checking.

**How small could we make the sustained local impairment?** Suppose any constant `u,v ≥ 0` are feasible at the stated costs, both activities start positive, and `h = r = 1`. At a limit with `A = 0` we need `u ≥ 1.8 − 2.5B`, giving `L ≥ 0.18 + 0.8B + 0.05v`. With `A > 0`, its zero rate gives `A = 0.45 − 0.25u − 0.625B`, hence `L = 0.09 + 0.05u + 0.925B + 0.05v`. The nonpositive rate per unit of B requires `v ≥ 0.07 + 0.15u − 0.225B`. Substitution gives `L ≥ 0.0935 + 0.0575u + 0.91375B`. The least possible value, `0.0935`, is attained at `u = 0, v = 0.07`. The limit conditions give `A = 0.45, B = 0`, as at `v = 0.3` but with a lower sustained cost. At the cheaper choice the growth rate per unit for B is zero at the limit. The bounds establish convergence even there. Starting positive, B remains positive at every finite time. Could we at least promise a common date by which B would fall below a small tolerance? With A absent, B could stay at `0.63/1.1`. For any proposed date we can start A sufficiently close to zero to keep B near that level up to that date, by continuous dependence on the start. A dated promise below that level therefore needs a restriction on the starts or another policy.

If groups with established B share the same settled internal regime and between-group spread is slower, an illustrative coupling is z'=βBz(1−z)−γz, with z the fraction of groups in which B is established. At β=2 and γ=0.5, the positive stationary fractions are approximately 0.19643 for the baseline and 0.55645 for broad checking at `u = 0.4, v = 0`. The zero state remains invariant without an introduction.

Reducing h or increasing r can improve the local consequence without changing B and therefore without changing this spread law. Conversely, for constant B and positive γ, any positive z tends to zero if βB is at most γ. At equality the rate is `−γz²` and the only possible limit is zero (DTM.4 §4.3). Even the new establishments counted by βBz(1−z) cannot offset departures at rate γz. Explain why groups leave at rate γ. A change in β alone leaves internal activity in remaining groups untouched. DTM.8 explains the distinct intervention targets. If affected groups differ materially or are still learning, use DTM.3 to repair the coupling instead of inserting an unsupported average B.

#### DTM.9:5.3 - A successful restriction may leave another continuation route

In the selective-action regime, A=0.45 and a=0.9. Consider a hypothetical rare alternative B* that is unaffected by v and has response sensitivity 0.1 instead of 0.2. Its limiting per-unit growth rate as it enters at low activity under the same resource account is:

~~~text
(1−0.45) − 0.3 − 0.1×0.9 = 0.16.
~~~

The positive value establishes a possible weakness of this intervention under those assumptions. It does not predict the appearance of B*, its frequency or an adversary's intention. The next question is whether that alternative has a plausible construction and whether a feasible observation or action addresses it.

A changed variant may also be more useful rather than more harmful. DTM.1 must establish its consequences afresh; inherited suspicion is not an evaluation.

#### DTM.9:5.4 - Memory can outlast the condition that formed it

Suppose a receiving team keeps restricting an exchange format because earlier versions caused failures. The present format and conversion method have changed, but the restriction uses accumulated historical evidence.

The response state must then distinguish current compatibility from retained evidence. A comparison of current verified exchange and the rule's update behavior can reveal whether the restriction still protects the intended work. A memory-free relation to current usage would miss that question.

For a small constructed case, let m be a retained warning score. The rule holds the format when m≥0.4, starts at m_0=0.8, and updates after an authorized exchange test by m_next=0.8m+0.2e, where e=1 for a failed test and 0 for a successful one. Four successful tests give scores 0.64, 0.512, 0.4096 and 0.32768. The rule therefore still holds the format after the first three tests and releases it after the fourth, although the latest observed outcome is the same throughout.

A rule based only on the latest outcome would release the format after the first success. Neither rule is justified by this arithmetic alone. Establish which exchanges were tested and what evidence warrants admission. If the restriction prevents every new test and the score has no other update, m remains 0.8 and the restriction sustains its own lack of new evidence (§4.5).

Suppose three authorised test slots remain before the purchasing decision and no other update is possible. Starting from the same score, a success gives the lowest next score and the update increases with the previous score. After at most three tests the score is therefore at least 0.4096. Equality requires three successive successes. Even if they cannot occur together, the bound suffices. A fourth appointment with the reviewer could let the team cross the threshold if all four tests succeed. It must leave time to check the result and notify the buyer. Reserving it can displace other work. It cannot ensure approval. With only the original three slots, the buyer can already plan on the hold remaining.

Suppose some teams now obtain approval. Their successful exchanges leave open what would have happened to excluded teams. Compare what each team needed to send and which conversions were tested. Before applying their results to the excluded teams, compare the required fields, units and reading software with the ones actually tried. Show that the tested conversions cover the needed uses or obtain separate permitted evidence. The subject control and learning methods determine how the evidence changes the next decision.

### DTM.9:6 - Bias-Annotation

A protective label can hide the response's own consequences. Include useful work and affected recipients alongside the suppressed activity.

The opposite bias treats any costly response as unjustified. A response may remain preferable to the consequences it prevents; the comparison, conditions and alternatives determine that judgement.

### DTM.9:7 - Conformance Checklist

- The response's initiating information and performed operation are identified.
- Formation, decay, memory and time reduction match the receiving question.
- Consequential recognition errors and different effects on variants remain visible.
- Direct costs and indirect effects on capacity, useful work and transmission are traced.
- Local consequence measures do not silently stand for every recipient's welfare.
- A selective action has an implementable distinction or remains a conditional alternative.
- Possible variant change is not reported as observed or inevitable change.
- What evidence could prompt reconsideration, or what prevents it from doing so in time? State when the response helps and what it costs.

### DTM.9:8 - Common Anti-Patterns and How to Avoid Them

**A stronger response is a stronger solution.** Follow useful work and indirect release of other variants.

**The equilibrium settles a deadline question.** Restore response time and the relevant transient.

**A perfect classifier is a harmless simplifying assumption.** Test whether its errors and implementation cost could reverse the chosen action.

**The first successful restriction is permanent.** Revisit the continuation mechanism when conditions or variants change.

### DTM.9:9 - Consequences

The model can expose protective actions that worsen the stated outcome and identify when a narrower or differently timed response could help. It also makes uncertainty costly in a visible way: lacking a reliable distinction may rule out the apparently best action. Retain response dynamics where the explanation, prediction, comparison or decision depends on them.

### DTM.9:10 - Rationale

A response belongs inside the model when it is produced by, and changes, the modeled activity. This closes a feedback relation that fixed suppression misses. Treating the response as an ordinary process with state, limits and consequences also prevents its protective purpose from being mistaken for proof of its effect.

### DTM.9:11 - SoTA-Echoing

[Ramesh and Hall (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12203456/) examine competition with shared resources and responses in a biological setting. Their distinction between a variant's effect on a limiting factor and its sensitivity to that factor informs :4.3 and :5.1: the same response can restrict the variants differently while their activity changes its formation. The engineering example uses stipulated coefficients; it does not reproduce the biological model.

[Zilio et al. (2026)](https://doi.org/10.1016/j.tree.2025.12.002) reinforce the need to distinguish interaction routes across scales. A changed local interaction therefore needs a stated connection to transmission, rather than an assumed population benefit.

**Can the restriction obscure its own effects?** We **adapt** [Lakkaraju et al., *The Selective Labels Problem* (2017), Fig. 1](https://www.cs.cornell.edu/home/kleinber/kdd17-selective.pdf#page=4). Earlier decisions can determine which outcomes become observable. Their comparison of predictors has its own assumptions. In §4.5 we also ask whether the observations still allowed could change this decision in time (§5.4). Reopen that comparison when another source of evidence becomes available or the admission rule changes.

A fixed response can suffice when variations in its cost, memory or dependence on the work cannot change the required explanation, prediction, comparison or choice. Otherwise trace those dependencies. Test the reduction with MMP.9, check exchanges between models with MMP.18 and recover the control relations with C.30.LCA. The subject practice establishes which actions are feasible.

### DTM.9:12 - Relations

- **DTM.6** supplies the interaction relation; **DTM.7** supplies a possible diversion point.
- **DTM.8** distinguishes action targets before their response dynamics are compared.
- **DTM.2/.3/.4** connect change, spread and persistence; **DTM.5** distinguishes changes within groups, differences in their contributions and the formation of successor groups.
- **MMP.11** helps construct the response law, **MMP.16** designs distinguishing observations, **MMP.18** connects the models and **MMP.9** checks what a reduced model can predict.
- **C.30.LCA**, **C.32.MWA** and **A.6.P.RI** retain control, simultaneous method support and reference distinctions.

### DTM.9:End
