# Organization Administration Principles Framework

**DocID:** `ADM` within **FPF Library**.

**Author:** Anatoly Levenchuk, with AI-assisted development and review\
**Edition date:** 20 September 2026\
**Status:** Eternal alpha — an evolving framework, revised as methods and evidence improve.

ADM helps administrators examine administrative requests, give justified refusals and provide usable results under the organization's rules. Its fifteen patterns also help improve the arrangements supporting this work by connecting organizational rules, participants, permissions, work and records. Use the permission that applies to the action. Obtain a missing specialist judgement or decision from its competent source or authorized holder.

[First edition and source basis](#admsources1---edition-external-source-states-and-refresh)

# Table of Contents

**Reader entry**

| § | Publication unit | Use |
| --- | --- | --- |
| R | [Organization Administration Readme](#organization-administration-readme) | Connect institutional conditions, usable provision, recovery and arrangement change. |
| P | [Organization Administration Principles Framework Architectural Reference](#organization-administration-principles-framework-architectural-reference) | Understand the administrative field, its connected methods and their limits. |
| ADM.Reference:1 | [The working problem](#admreference1---the-working-problem) |  |
| ADM.Reference:2 | [How the contributions connect](#admreference2---how-the-contributions-connect) |  |
| ADM.Reference:3 | [Different things, different accounts and different structures](#admreference3---different-things-different-accounts-and-different-structures) |  |
| ADM.Reference:4 | [Correct use and its cost](#admreference4---correct-use-and-its-cost) |  |
| ADM.Reference:5 | [Why use this language](#admreference5---why-use-this-language) |  |
| ADM.Reference:6 | [Sources, evidence and changed conditions](#admreference6---sources-evidence-and-changed-conditions) |  |
| ADM.Reference:7 | [Applied framework instructions](#admreference7---applied-framework-instructions) |  |
| ADM.Reference:8 | [Enabling provision and decision accounts](#admreference8---enabling-provision-and-decision-accounts) |  |
| ADM.Reference:9 | [Using operational accounts](#admreference9---using-operational-accounts) |  |
| ADM.Sources:1 | [Edition, external source states and refresh](#admsources1---edition-external-source-states-and-refresh) |  |
| ADM.Sources:1.1 | [External source states and refresh](#admsources11---external-source-states-and-refresh) |  |
| ADM.Sources:2 | [Administrative source contributions and access](#admsources2---administrative-source-contributions-and-access) |  |
| ADM.Sources:2.1 | [Administration laboratories and synthesis](#admsources21---administration-laboratories-and-synthesis) |  |
| ADM.Sources:3 | [Accounting representations and TameFlow](#admsources3---accounting-representations-and-tameflow) |  |
| ADM.Sources:4 | [Bounded current comparisons](#admsources4---bounded-current-comparisons) |  |

**Part A - Identify the Work and the Organizational Condition**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| A.1 | [ADM.1 - Frame the Administrative Condition Needed for the Work](#adm1---frame-the-administrative-condition-needed-for-the-work) | Stable | What is this request for?; trip complete; business result; service boundary | [OPS.3][OPS] and [FPF C.32.MWA][MWA] for a disputed work or structure boundary. |
| A.2 | [ADM.2 - Establish the Relevant Participants and Relations for an Administrative Action](#adm2---establish-the-relevant-participants-and-relations-for-an-administrative-action) | Stable | Who receives?; who decides?; assignment; counterparty; authority | [FPF A.6.REL][REL]; an adequate assignment may come from [OCE.6][OCE]. |
| A.3 | [ADM.3 - Determine What Changed in Administrative Relations and When It Takes Effect](#adm3---determine-what-changed-in-administrative-relations-and-when-it-takes-effect) | Stable | Effective date; future appointment; suspension; record correction | [FPF A.6.REL][REL]; ADM.2 when the relevant relation is unclear. |
| A.4 | [ADM.4 - Reconcile Participant-Relative Administrative Accounts](#adm4---reconcile-participant-relative-administrative-accounts) | Stable | Payer and recipient; same transfer; different records; conflicting claims | [SIE.4 through SIE.6][SIE] for unresolved cross-source meaning or identity; ADM.3 when effectivity matters. |

**Part B - Design the Repeated Case, Resolve Exceptions and Supply the Result**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| B.1 | [ADM.5 - Design Reusable Instructions for Administrative Requests](#adm5---design-reusable-instructions-for-administrative-requests) | Stable | Repeated request; service instruction; approval and provision; ordinary correction | ADM.1–ADM.3 for unsettled inputs; ADM.6–ADM.10 for the needed handling actions; [OPS.5 through OPS.6][OPS]. |
| B.2 | [ADM.6 - Resolve an Administrative Exception](#adm6---resolve-an-administrative-exception) | Stable | Opaque refusal; missing authority; conflicting rules or decisions; competent return | ADM.7–ADM.9 for the missing claim, permission or provision; [OPS.6][OPS] for situated continuation. |
| B.3 | [ADM.7 - Check the Claim Needed for This Administrative Decision](#adm7---check-the-claim-needed-for-this-administrative-decision) | Stable | Evidence reuse; wrong test; insufficient evidence; unavailable checker | [FPF A.10][A10] for source-to-use recovery; [SYSE.28][SYSE] when check placement needs design. |
| B.4 | [ADM.8 - Establish and Exercise the Required Permission for an Administrative Action](#adm8---establish-and-exercise-the-required-permission-for-an-administrative-action) | Stable | Standing grant; spending authority; read versus download; conflicting restriction | [FPF A.2.8.PER][PER]; ADM.2–ADM.3 for participant or effective-time questions. |
| B.5 | [ADM.9 - Provide a Usable Administrative Result](#adm9---provide-a-usable-administrative-result) | Stable | Approved but unusable; failed access; partial effect; safe recovery | ADM.8 for an unresolved permission; [SYSE.26][SYSE] when supported interaction or recovery needs design. |
| B.6 | [ADM.10 - Reconcile Administrative Obligations, Performance and Records](#adm10---reconcile-administrative-obligations-performance-and-records) | Stable | Unconfirmed payment; obligation; fulfillment; record correction; gross and net. Can we still finish in time without paying twice (§4.4)? | ADM.3–ADM.4 for time and correspondence; ADM.7–ADM.9 for a needed check, permission or provision; [OPS.15][OPS]. |

**Part C - Engineer the Administrative Arrangement**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| C.1 | [ADM.11 - Join Providers Around the Administrative Result](#adm11---join-providers-around-the-administrative-result) | Stable | Provider handoff; local completion; receiving prerequisites; failed join | [SYSE.8][SYSE] for an offering around an engineered result. [OPS.8][OPS] to check which work is ready for the next service. ADM.2–ADM.3 and ADM.8 for institutional inputs. [FPF C.38](https://fpf.tools/C.38) to compare ways to supply the administrative result, [SYSE.24][SYSE] to choose how to obtain an engineering result (ADM.11 §4.5). |
| C.2 | [ADM.13 - Keep Administrative Records Fit for Their Uses](#adm13---keep-administrative-records-fit-for-their-uses) | Stable | Earlier decision; correction history; retention; disposal; authorized retrieval | ADM.3–ADM.4; [FPF A.10][A10] and [SIE.4 through SIE.6][SIE] for source, meaning and identity questions. |
| C.3 | [ADM.14 - Connect an Administrative Control to Its Purpose and Competent Decision](#adm14---connect-an-administrative-control-to-its-purpose-and-competent-decision) | Stable | Control purpose; rule owner; wrong proxy; qualified check; remedy | [FPF A.15.9](https://fpf.tools/A.15.9) for specialist findings, [SYSE.9][SYSE] and [SYSE.28][SYSE] for engineering, ADM.6–ADM.8 for case use; ADM.15 for consequences. |

**Part D - Assess and Change the Arrangement**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| D.1 | [ADM.15 - Judge Administrative Consequences](#adm15---judge-administrative-consequences) | Stable | Usable result; mistaken refusal; pre-entry failure; T+N (§4.3, §5.3); shifted effort | ADM.1 and ADM.7–ADM.10; [OPS.12 through OPS.15][OPS] and [OCE.13][OCE] for the relevant consequence question. |
| D.2 | [ADM.16 - Decide Whether and How to Change an Administrative Arrangement Without Losing Open Cases](#adm16---decide-whether-and-how-to-change-an-administrative-arrangement-without-losing-open-cases) | Stable | Consequences for open claims, old and new terms, transition authority, retention, independent handling | ADM.13–ADM.15. [SYSE.29][SYSE] for technical transition. [FPF A.3.1.MV](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) for method variants. [FPF C.36.MC](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture) to trace how staff learn, change and pass on a way of handling cases. |

**Source return**

| § | Publication unit | Use |
| --- | --- | --- |
| S | [Organization Administration Principles Framework Sources and Edition Notes](#organization-administration-principles-framework-sources-and-edition-notes) | Recover the applied instructions, source arguments and their limits. |

# Organization Administration Readme

## Practical entries

Organization Administration connects the condition a participant needs for its work with the rule that governs it and the provider able to supply it. For archive access, an eligibility result can support a grant. The grant specifies what the provider can enable. Use evidence of the effect to establish what the recipient obtained and, under the applicable terms, what the provider still owes. If provision fails or its conditions change, return to the question affected.

The examples below show how to start from different questions and connect the needed contributions. An ordinary request with adequate inputs can use its existing instruction directly. For a small ambiguity, [ADM.1 - Frame the Administrative Condition Needed for the Work](#adm1---frame-the-administrative-condition-needed-for-the-work) may suffice: arranged transport and accommodation can be complete even when the traveller's negotiations fail. The mandate for the negotiations determines who can change the offer or end the talks.

Use the Table of Contents for other questions. If you involve an assisting agent, commission administrative work it can carry out under the applicable terms. A service with access to the records may recover an existing grant or arrange provision under it. Ask for an explanation in ordinary language when that is what the recipient needs. In `ADM.15:4.3`, `15` identifies the pattern and `4.3` its section; the Parts and `§` positions give publication order.

### ADM-E2 — A future appointment is being used for today's access request

- **Situation:** A researcher needs archive access by a particular date. The appointment, read grant, technical configuration and provider capacity concern the same request but establish different conditions.

- **Question:** Which condition is already established, and what must the next participant supply for access to become usable?

- **First useful result or blocker:** An answer about the supplied eligibility basis, followed by the applicable service response; when the institutional conditions hold, usable authorized access or the unresolved provision task.

- **Start with:** [ADM.3 - Determine What Changed in Administrative Relations and When It Takes Effect](#adm3---determine-what-changed-in-administrative-relations-and-when-it-takes-effect) for the date question. Use [ADM.2 - Establish the Relevant Participants and Relations for an Administrative Action](#adm2---establish-the-relevant-participants-and-relations-for-an-administrative-action) if the beneficiary, decision holder, grant or provider responsibility is unclear.

- **Stop or return:** Apply the service rule to an established positive or negative condition. Keep adequate results. If a condition remains unresolved, direct the question to the source, provider or authority able to settle it.

1. **Match the basis to the intended use.** In the constructed archive case, the supplied appointment begins on 1 October and the rule requires an effective appointment. It therefore does not satisfy that condition for 25 September. A directory entry made earlier does not advance the effective date. This settles whether the appointment satisfies the eligibility condition on 25 September. To decide whether reading was permitted that day, consider the applicable grants and standing rules. A prohibition covering every permitted route can settle that question. Whether the researcher could open D also depends on the access provided.
2. **Pass the established conditions to provision.** Change the requested use to 2 October. Suppose the appointment now covers the work, an accepted identity result exists, and the custodian has granted reading of document D that day. [ADM.8 - Establish and Exercise the Required Permission for an Administrative Action](#adm8---establish-and-exercise-the-required-permission-for-an-administrative-action) supplies the bounds for the actual performer and action. The appointment supports eligibility. The credential is one technical means the researcher uses to attempt the read. Whether D opens depends on the provision under the custodian’s grant.
3. **Find the failed provider contribution.** If the researcher cannot open D, [ADM.9 - Provide a Usable Administrative Result](#adm9---provide-a-usable-administrative-result) uses the grant and failed attempt to direct recovery. In its case, the provider corrects an account mapping and the researcher then opens D. That result supports the named use; an administrator's successful login would not establish the same fact. A permitted alternative reading channel may suffice, while a download falls outside a read-only grant.
4. **Reconsider changed conditions.** If recovery moves the intended use to 4 October, check permission for that date. A grant limited to 2 October cannot cover the later use. Now add another mapping request. If both mappings are assigned to one specialist and each requires two hours of exclusive attention in the same two-hour window, [ADM.11 - Join Providers Around the Administrative Result](#adm11---join-providers-around-the-administrative-result) exposes the four-hour demand. A priority rule can decide which request gets that time. Do the terms allow another qualified specialist to take one request, and is that person available in that window? If substitution falls short, look for a permitted way to fit both requests into the available time or seek agreement to change the terms. Apply the terms for performance and remedy. Recheck the appointments and grants where the change affects them.

### ADM-E3 — One party says “payment” and the other says “receipt”

- **Situation:** Participants' records describe a payment differently, and a closed case or lost provider response leaves fulfillment uncertain.

- **Question:** What was owed, what effect occurred, and which correction is now justified without paying twice?

- **First useful result or blocker:** A correspondence between the participant accounts and a supported fulfillment conclusion, or the particular unknown effect that the provider must recover.

- **Start with:** [ADM.4 - Reconcile Participant-Relative Administrative Accounts](#adm4---reconcile-participant-relative-administrative-accounts) when meanings or event identity differ. If those are already adequate, proceed directly to the outstanding effect or fulfillment question.

- **Stop or return:** Retain both correct accounts of one event. Correct a record through its authorized procedure, supply established missing performance under the applicable permission, or preserve an unknown effect before a potentially duplicate action.

1. **Determine what each account asserts.** An outgoing payment and an incoming receipt can describe one transfer from different positions. An issued instruction, a credited amount and discharge of an obligation are different facts. ADM.4 establishes the correspondence using the participants, event evidence, amount, time and relevant local meanings; the shared word “paid” cannot supply it.
2. **Establish what the recipient actually received when that affects the account, the grounds for action or what to do next. Use existing evidence where it suffices.** In the constructed case of 1,000 units owed, 600 are confirmed credited and a second instruction for 400 has an unknown effect. [ADM.7 - Check the Claim Needed for This Administrative Decision](#adm7---check-the-claim-needed-for-this-administrative-decision) isolates the missing claim: how much the second attempt credited to the intended account and what it can still deliver. Uploading the original payment instruction again or a changed status label would not answer it. Use a sufficiently reliable confirmation tied to this attempt and account if one is available. Otherwise use ADM.9 to take the unresolved question and original reference to a provider able to answer it.
3. **Use the recovered effect under the actual terms.** [ADM.10 - Reconcile Administrative Obligations, Performance and Records](#adm10---reconcile-administrative-obligations-performance-and-records) applies the supplied rule that credited amounts discharge the corresponding obligation. Confirmed credit of the full 400 establishes fulfilment. Subtract confirmed partial credit from 400 once. Include any other credit that may have occurred without a report and any that may still arrive. How much is assured by the deadline and how much could arrive in all ([ADM.10 §4.4](https://fpf.tools/ADM.10:4.4))? A final failure without credit leaves 400 outstanding and permits the applicable authorized continuation. Continued uncertainty establishes neither full fulfillment nor a definitely unpaid 400.
4. **Preserve the history needed for correction.** A provider report arriving on 12 September can establish that credit occurred on 10 September. [ADM.13 - Keep Administrative Records Fit for Their Uses](#adm13---keep-administrative-records-fit-for-their-uses) preserves the earlier grounds, later evidence and their correspondence. Correcting the account neither repeats the credit nor changes its event time. A new fee or allocation dispute returns to the terms and competent interpretation it affects.

### ADM-E7 — A new policy starts while earlier cases remain open

- **Situation:** A service owner is introducing an allowance while receipt-based journeys, unsettled payments and disputed claims remain.

- **Question:** How can the authorized change become usable without losing the conditions that still govern earlier cases?

- **First useful result or blocker:** A supported decision about retaining or changing the arrangement, or the specific missing policy, provider or evidence contribution. If a change is to take effect, establish usable handling for the affected cases.

- **Start with:** [ADM.16 - Decide Whether and How to Change an Administrative Arrangement Without Losing Open Cases](#adm16---decide-whether-and-how-to-change-an-administrative-arrangement-without-losing-open-cases), using the actual retention or change question and one case whose treatment could differ.

- **Stop or return:** Finish the selected change with the promised provision and continued support for the earlier cases that still need it; identify any unresolved cases and their next responsible action. A new form, successful data import or quiet old queue does not settle a grant, obligation or required historical use.

1. **Use service consequences to judge the proposed change.** [ADM.15 - Judge Administrative Consequences](#adm15---judge-administrative-consequences) separates usable provision, correct and mistaken refusal, unresolved effects and work shifted to applicants. Its access-service case has 70 closures among 80 registered requests, but only 60 confirmed provisions; twenty additional requests failed before registration. Such an account can justify correcting an established defect without waiting for a general effectiveness study. A proposed policy change still needs its own grounds and competent decision.
2. **Apply the adopted transition to the fact that selects the regime.** In ADM.16's constructed allowance case, the ordinary rule assigns receipt-based terms to journeys authorized before 1 November and the allowance to those authorized from that date. Authorization on 28 October places the journey in the earlier cohort, even if performed on 3 November and claimed on 6 November. A valid election before disbursement, with the required confirmation, can change the terms for that journey. Unknown authorization or election facts remain specific questions, not guesses from the form version. If both regimes authorize the same payment now, the authorized payer can make it on those common grounds once the checks required before payment are complete and the right to elect is protected. Identifying which regime governed, or completing a separately required check, can still require the missing date or election.
3. **Turn that decision into usable handling.** [ADM.5 - Design Reusable Instructions for Administrative Requests](#adm5---design-reusable-instructions-for-administrative-requests) uses the policy and its transition conditions to specify the minimum request, necessary checks, competent decision, provider action, completion evidence and exceptions. ADM.11 obtains the provider contributions and resolves their joins. If a control gives the wrong response, [ADM.14 - Connect an Administrative Control to Its Purpose and Competent Decision](#adm14---connect-an-administrative-control-to-its-purpose-and-competent-decision) distinguishes a defective test or implementation from a policy requiring authorized change.
4. **Establish usable handling and preserve unresolved effects.** Establish which uses change under the new terms. Could the proposed procedure distinguish two claims submitted on the same November day for journeys authorized on opposite sides of the change? Without an election they fall under different rules. Provide access to the authorization date and election evidence or a way to handle missing facts (ADM.16 §4.2). The selected rehearsal covers an old-regime case, a new-regime case and a consequential election or unknown-payment branch. For another change, use sufficient earlier evidence and the applicable rule, and perform a trial when it is required or can settle a consequential uncertainty at a justified cost. The recipient must obtain the promised result; a converted record is only one input. For an unchanged use, reuse adequate existing observations. For a required staff exercise, follow its terms. For an optional one, weigh what it could establish about independent handling or needed support against its cost. For an independent choice, keep the help that will remain on the job and observe before a hint settles that choice. To find out who recognises the need for special handling, start before anyone singles the case out as exceptional. ADM.9 guides recovery of an earlier payment effect before another payment or conversion that could duplicate it; ADM.10 guides reconciliation with the obligation and records when that question remains open. ADM.13 retains the grounds needed for active disputes and legitimate historical use. Ending new requests through an old form does not by itself authorize disposal of those records.

The [Architectural Reference](#organization-administration-principles-framework-architectural-reference) explains the common boundaries and the wider provider relationships. When ordinary handling cannot resolve a missing rule, authority or effect, [ADM.6 - Resolve an Administrative Exception](#adm6---resolve-an-administrative-exception) helps the handler put an answerable question to the competent participant. Work that does not depend on the answer can continue within its permission.

# Organization Administration Principles Framework Architectural Reference

## ADM.Reference:1 - The working problem

Organization Administration concerns the institutional conditions and services that enable participants to do organizational work. A researcher needs legitimate access to an archive. A traveller needs an approved journey and usable accommodation. A supplier needs the agreed payment to arrive. Establish which contribution the participant requested. They may need a ruling about eligibility, an account of a past transfer, usable provision by a deadline or a specified act such as issuing a certificate. If several are due, determine what completes each and how the recipient uses them together.

The work enabled can have a different outcome. A correctly administered journey can end in unsuccessful negotiations. Conversely, someone may complete the business task despite a failed administrative service by spending personal time or obtaining an improvised workaround. Judging only the business result conceals the service failure; judging only closed requests conceals the burden on the person trying to work.

The practical difficulty is often smaller than “redesign administration”. A handler may need to establish who is entitled to receive a result, whether an appointment is effective yet, or whether two records describe the same event. A service owner may instead need to design a repeatable handling instruction or coordinate several providers. Selecting the actual question keeps each inquiry proportionate.

## ADM.Reference:2 - How the contributions connect

The four patterns in Part A provide different first results. ADM.1 identifies the administrative condition needed for particular work. ADM.2 identifies the participants and organizational relations that determine who may receive, decide or perform an action. ADM.3 determines the relevant change and its effective time. ADM.4 establishes how participant accounts correspond and which disagreements remain.

Part B connects those results to design and actual handling. ADM.5 produces a reusable case instruction when one is missing. A handler uses ADM.6 for a genuine obstacle, ADM.7 for a needed claim check and ADM.8 for the particular permission. ADM.9 connects authorized performance to the beneficiary's usable condition. ADM.10 reconciles an obligation, its actual fulfillment and the participant records. These are different entry questions; an ordinary case with adequate inputs and an existing instruction can proceed directly.

Part C concerns the arrangement that supplies those cases. ADM.11 joins provider contributions around the recipient's result and the actual undertakings that support it. ADM.13 keeps records fit for their legitimate current and historical uses. ADM.14 connects a reusable control to its purpose, qualified check, competent decision and remedy. Use these questions when an existing arrangement is insufficient; a routine handler can apply adequate provider and control instructions directly.

Part D supports retention and change. ADM.15 examines provision, correctness, restrictions, recovery and burden for the population and period covered by the requested finding or decision. Use ADM.16 to assess the treatment an open case would require under a possible change, or to decide whether to retain or change the arrangement. If a change is chosen, identify the competent decision and provide the transition the affected cases need. Open cases, active permissions, obligations and record uses retain the conditions that actually govern them until those conditions are validly changed.

Use a result when the next question needs it. An existing, adequate appointment can be used directly; a handler does not repeat an organizational investigation for every request. An unexplained effective date calls for ADM.3. An amount mismatch between records may start at ADM.4.

For example, a researcher asks for archive access on 25 September to prepare an experiment. ADM.1 identifies the needed condition as usable access by that date. ADM.2 finds that the supplied access rule requires an effective appointment and a distinct read grant. ADM.3 establishes that the offered appointment begins on 1 October, so it does not satisfy the appointment condition on 25 September. That negative result settles the time question for the supplied basis. The handler applies the service rule to that result; a further eligibility inquiry is not needed merely because the result is negative.

If the researcher separately claims an earlier appointment whose decision and scope are unavailable, that is a different unresolved basis. The issuing appointment office receives the specific question of whether that appointment covers the researcher, relevant work and September date. For a request on 2 October, an effective appointment and valid read grant may already be supplied; if login fails, the next task is to repair provision under that grant.

These results also supply administrative inputs to wider work. ADM.5 helps a service owner design a repeatable instruction for receiving, checking, deciding, providing and recording requests. During handling, the authorized decision holder decides the particular request and the provider supplies the result. Use OPS.5–OPS.6 for unresolved admission or situated continuation questions. When a project needs alternatives, use [FPF C.38](https://fpf.tools/C.38) to compare complete ways of providing the same administrative result. Check permissions and responsibilities, what providers have undertaken and what they can deliver together (ADM.11 §4.5). Use SYSE.24 if the project must choose how to obtain a supporting engineering result. A routine request through an established provider can use its existing instruction directly.

The same distinction matters when a record says “paid” but an earlier payment's effect is unknown. ADM.7 identifies the missing effect claim, ADM.9 recovers the provider attempt, and ADM.10 applies the actual fulfillment rule to the evidenced credit. Use a confirmed result for the question it settles. A sent instruction or a corrected record cannot create a missing credit.

A service owner can then use the recurring evidence at a different scale. Repeated lost payment responses may reveal a provider join to repair through ADM.11, a claim check to reconsider through ADM.14 or a consequence account to examine through ADM.15. ADM.13 preserves the grounds needed to recover those events. If a changed arrangement is selected, ADM.16 keeps the old cases and unresolved effects connected to their applicable conditions. One adequately resolved case does not automatically establish a service-wide improvement.

## ADM.Reference:3 - Different things, different accounts and different structures

First establish what each statement concerns. “The trip” may mean a journey, negotiating work or the administrative handling that enabled both. Those are related subjects with different completion conditions. By contrast, the payer's disbursement and the recipient's receipt can be correct accounts of one transfer. A useful common account preserves the correspondence between them.

An organizational relation also differs from a claim about it. An appointment can already be effective although a directory has not been updated. A future appointment can already be recorded although it is not effective today. Some rules make registration part of constitution; in those cases the record-related act matters because the rule makes it matter. The practitioner determines which situation applies from the supplied rule and facts.

Several arrangements can concern the same participants and have different boundaries. One service may support several projects; one administrative case may require several specialist decisions and providers. A shared record can help the participants coordinate while their responsibilities remain distinct. Trace each requested result to the job it enables. Check who is assigned to supply it, what they need from others and what confirms that the recipient obtained it. When a decision depends on comparing several structures, C.32.MWA supplies that comparison; the common label or shared people do not establish parthood.

Consider two projects whose researchers need archive access during the same morning. In this constructed case, each request has an adequate appointment, identity result and valid grant, but each still needs an account mapping before the archive provider can configure usable access. That mapping is a prerequisite of configuration; it is not a prerequisite of the identity check that has already supplied its result.

Both requests are ready for mapping. The same qualified specialist has one two-hour window, and each mapping requires two hours of that specialist's exclusive attention under the supplied method. Each request fits alone; together they require four hours. The responsible parties can choose an order under their authority. Both mappings can be promised only with timely qualified capacity for both, a permitted way of doing the work with less demand, or an agreed change of terms. ADM.11 identifies the shared contribution and its receiving inputs. ADM.9 establishes the usable access after provision, and ADM.15 accounts for the recipients' waiting and any displaced work.

The projects, requests, providers and grants therefore have different boundaries. The appointment and grant results can remain adequate while the combined provider promise is unsupported. A larger window or qualified additional capacity changes that promise question; reuse earlier results only within their scope and effective time. If the revised use exceeds those conditions, return to ADM.3 or ADM.8 for the relevant time or permission question. Use C.32.MWA when the decision needs a fuller comparison of such structures.

There is also the question of what a handler is doing through an operation. Comparing the relevant dates can perform the temporal part of checking an appointment condition, which performs part of examining an access request. The applicable rule and the facts selected for it connect these descriptions of the work. ADM.3's worked case shows how this connection can fail despite correct date comparison. Use [FPF B.1.5.EW][EW] when you need to recover that connection or identify an operation to learn, obtain or correct; use an already understood connection directly.

## ADM.Reference:4 - Correct use and its cost

In an ordinary request or note, name the action or condition, the participants it concerns, the relevant time, applicable rule and available grounds. Identify the next action when one is needed. Add a timeline, comparison or explicit event identity when the receiving question depends on it. For a service-level inquiry, identify the population and the consequence to be assessed.

For a consequential use, examine whether the result distinguishes the requested condition from its evidence, identifies who may resolve a missing condition, and makes clear any limitation on the conclusion or the next action. A claim of completed provision needs the promised usable effect. A supported relation claim needs the applicable rule and facts. A common event account needs enough correspondence to distinguish it from another event. These are different questions. An adequate answer can be reused for the question it resolves.

Elapsed delay, labor and money also answer different questions. The laboratory's T+N shorthand requires a choice of starting event and administrative result ([ADM.15 §4.3](https://fpf.tools/ADM.15:4.3), [§5.3](https://fpf.tools/ADM.15:5.3)). Reducing that delay can still worsen correctness or shift effort to the applicant. Include relevant unfinished and pre-entry cases before treating a portal indicator as the service outcome. A bounded observed defect may support a correction while a general effectiveness or causal claim remains unresolved.

This approach can reduce repeated checking, opaque refusals and unnecessary reconciliation. Use the sources that bear on the question, including participants' evidence when the portal omits their failed attempts or the extra work they did. A participant's account can remain unresolved when a needed source or qualified decision is unavailable. State the missing result and who can supply it; useful administrative framing can finish with that actionable gap.

## ADM.Reference:5 - Why use this language

General operations methods already organize cases and current work; semantic-integration methods already align meanings and identities. The recurring administrative difficulty is connecting those results to institutional eligibility, authority, effectivity and the condition owed to a participant. Keeping those questions together helps a handler choose the next action without replacing the specialist's rules.

Use a legal, tax, financial, employment or security determination within its applicable scope. For a missing judgement or decision, use the qualified source or competent authority for the jurisdiction and action.

A single portal or ledger is a possible implementation. It can reduce duplicate entry but can also conceal distinct meanings, authorities or unresolved provider effects. A whole-problem service boundary is useful when it follows the participant's needed result; it becomes costly when it expands into every related organizational problem. If you need an alternative, [work back from what the participant must receive](https://fpf.tools/C.38:4.1). Could another provider supply a missing step or could the existing providers change what they pass on? Check that the arrangement supplies the required result and preserves its governing conditions. In choosing an arrangement, consider its consequences and the full burden for those affected. Use ADM.11 if the contributions still need to be fitted together, ADM.15 if the comparison remains open and ADM.16 for a decision to retain or change the service.

## ADM.Reference:6 - Sources, evidence and changed conditions

The administrative laboratory discussions contribute concrete failures and distinctions: an enabling service versus the enabled work, an organizational relation versus a record, and an opaque refusal versus an actionable condition. The framework connects the service to the participant's work and examines the burden of obtaining it. The constructed cases show how to answer these questions under their stated conditions. For a proposed service, follow the applicable rules and provider arrangements through to what participants could obtain together in time. For what participants actually obtained, use evidence of the service in use, including unsuccessful attempts.

The Readme selects a few first questions from this field; the Architectural Reference connects institutional conditions, case handling, provider contributions and participant accounts. Use the relevant Solution for the branch's procedure, and obtain the applicable case rule or specialist test when needed. The pattern bodies retain ordinary correction, established refusal, unresolved evidence and failure recovery as different outcomes.

The source discussions also contain broader accounting ontologies, technology proposals and particular reported incidents. The uses described here concern administrative work and its governing conditions. Use the direct sources below when an interpretation, assumption or proposed extension depends on material that the pattern's stated use leaves outside. A local legal, financial, employment or security decision still requires its competent rule and evidence.

The Partridge accounting and agentology arguments support preserving participant-relative meanings after event identity is established. Their full ontology and one-database proposals are not needed for that result. NIST's digital-identity guidance contributes a bounded distinction between identity processes and other eligibility or permission questions; its institutional authority does not determine a local entitlement.

The worked cases below are constructed. They state the policy and facts needed to reason through the next action. A successful construction shows how the instruction applies under those conditions. A walkthrough of a proposed transition, actual receiving use and later independent handling support different claims. Current evidence may justify retaining the arrangement. Obtain another observation when it can improve the basis of the required claim or decision enough to justify the work. Demonstrating organizational effectiveness requires observations of the actual service and affected participants, including failures, unfinished cases and displaced effort.

Revisit the affected result when the requested action, participant, rule, effective time, source meaning or evidence changes. Reuse unaffected results within their conditions. A corrected directory entry can justify a new account without creating another appointment; a valid policy change can alter later handling even if the old form remains unchanged.

## ADM.Reference:7 - Applied framework instructions

The cited methods retain their own scope. Use the named contribution when it answers a live question.

| Source | Contribution used here |
| --- | --- |
| [FPF A.6.REL — Relation Obtaining and Individuation: Distinguish Occurrences When Needed][REL], §§4.2–4.7 | Readable relation use; obtaining versus assertion; occurrence identity only for a receiving use that needs to distinguish episodes; relation change versus description change. ADM.2–ADM.4 apply these distinctions to the actual administrative rule and facts. |
| [FPF A.2.8.PER — Granted Permission, Exercise and Non-Prohibition][PER], §§4.1 and 4.3–4.6 | Keep a grant, its exercise and a non-prohibition finding distinct; apply a matching conflict rule or adequate resolving decision before returning a genuine gap. ADM.2 and ADM.8 apply these distinctions to the named administrative action. |
| [Operations Management (OPS)][OPS], OPS.3–OPS.6, OPS.8 and OPS.12–OPS.15 | OPS.3–OPS.4 distinguish operating subjects and usable claims; OPS.5–OPS.6 supply admission and continuation. OPS.8 supplies receiving-action readiness and operational joins. OPS.12–OPS.15 supply burden, promises, financial comparison and observations for the actual decision. Administrative eligibility, authority and fulfillment rules remain explicit inputs. |
| [FPF A.10 — Evidence Graph Referring][A10], §§4.1–4.2 and 4.5–4.6; [FPF B.3 — Trust and Assurance Calculus][B3], §§4.1–4.2 | A.10 recovers the exact claim, source and bounded reliance without supplying the domain result. Use B.3 when the task includes a particular assurance claim. Identify that claim and the evidence required for it. ADM.7 retains these limits. |
| [Organization Change Engineering (OCE)][OCE], OCE.6 and OCE.13 | OCE.6 supplies an effective assignment for its organizational-change question. OCE.13 supplies bounded consequence comparison, population and evidence distinctions, and the limits of a descriptive or causal claim. Adequate results are reused within their actual scope. |
| [Semantic Integration Engineering (SIE)][SIE], SIE.4–SIE.6 | Supplies alignment, cross-source identity and claim composition when the administrative accounts cannot be combined directly. |
| [FPF C.32.MWA — Practice-Architecture Synthesis from Several Structures][MWA] | Compares several structures when their differing boundaries or relations change the practice decision. |
| [FPF B.1.5.EW — Recover How Constituent Actions Enact Encompassing Work][EW] | Recovers how an operation performs encompassing work and which conditions connect them. ADM.3:5.4 applies it to temporal checking within request examination. |
| [FPF C.38](https://fpf.tools/C.38) and [Systems Engineering (SYSE)][SYSE], SYSE.24 §§4.1–4.9 | C.38 compares complete ways to supply an administrative result. SYSE.24 guides the choice of how to obtain an engineering result. Both use the applicable permissions, responsibilities and provider conditions. Choosing an arrangement leaves its implementation to the responsible parties. |
| [Systems Engineering (SYSE)][SYSE], SYSE.26 §§4.1–4.5 and SYSE.28 §§4.1–4.5 | SYSE.26 supplies supported interaction, usable result and recovery of uncertain effects. SYSE.28 supplies check placement, condition-bound reuse and distinct outcomes. ADM.7 and ADM.9 can reuse adequate results directly. |
| [Systems Engineering (SYSE)][SYSE], SYSE.8–SYSE.9 and SYSE.29 | SYSE.8 develops provider arrangements with distinct contributions and undertakings; SYSE.9 applies [FPF A.15.9](https://fpf.tools/A.15.9) to specialist contributions in engineering. For a specialist finding on an administrative question, use A.15.9 directly. SYSE.29 supplies actual-use transition, coexistence, recovery and retirement. ADM.11, ADM.14 and ADM.16 connect these results to institutional conditions. |
| [Core Method-development patterns (FPF.Reference:16.7)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference167---develop-and-use-methods-with-distinct-claims-and-results), A.3.1.MV and C.36.MC §§0, 4.1 and 4.4–4.6 | A.3.1.MV distinguishes actual method variants from changed descriptions, support or other governed objects. Use ADM.16 §4.5 to judge continued handling under the applicable rule. Use C.36.MC to trace what participants learnt from others and what they can retain and pass on with the help that will remain. This can concern handling cases or developing methods. |

## ADM.Reference:8 - Enabling provision and decision accounts

The administrative contribution is to make the organizational condition support the participant's intended work and to examine the burden of obtaining that support. The accounting contribution is to choose an account that answers the operating question while retaining accounts required for other purposes. ADM.1, ADM.9 and ADM.15 make the enabling result and participant burden explicit; [OPS.14 through OPS.15][OPS] supply the financial comparison and observation methods used here.

## ADM.Reference:9 - Using operational accounts

Use an account suited to the operating question. Relate workload and capacity to their financial consequences where relevant, and revisit assumptions if their grounds or the intended use change. Preserve other accounts for their respective purposes. [OPS.14 through OPS.15][OPS] describe the corresponding comparison and observation methods.

For ADM.15, choose the receipts, payments, time and participant burdens relevant to the question and period. In a cash comparison, use the receipts and payments that differ between alternatives. For cash sufficiency start from the available balance and include shared receipts and payments by date (OPS.14). For an investment return or a customer-value claim, use the corresponding finance or accounting method and its comparison basis. An allocated cost matters when its allocation or underlying payment bears on the question.

For source qualifications, citation and edition information, see the [Sources and Edition Notes](#organization-administration-principles-framework-sources-and-edition-notes).

The earlier [ADM.4:4.1](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm441---start-from-the-receiving-action) corresponds to [Start with the receiving question](#adm441---start-with-the-receiving-question) in this edition.

The earlier [ADM.11:4.5](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm1145---exercise-the-join-and-choose-the-next-arrangement-decision) corresponds to [Establish what the connection supports](#adm1145---establish-what-the-connection-supports) in this edition.

The earlier [ADM.13:4.6](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm1346---exercise-the-needed-retrieval-and-return-the-arrangement) corresponds to [Establish what the reader can recover](#adm1346---establish-what-the-reader-can-recover) in this edition.

The earlier [ADM.14:4.5](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm1445---compare-and-authorize-a-change-to-the-right-contribution) corresponds to [Compare retaining or changing the control](#adm1445---compare-retaining-or-changing-the-control) in this edition.

The earlier [ADM.15:4.1](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm1541---fix-the-decision-service-result-and-affected-population) corresponds to [Identify the question, service result and affected population](#adm1541---identify-the-question-service-result-and-affected-population) in this edition.

The earlier [ADM.15:4.2](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm1542---choose-the-observations-that-can-alter-the-decision) corresponds to [Choose observations for the requested finding or decision](#adm1542---choose-observations-for-the-requested-finding-or-decision) in this edition.

The earlier [ADM.15:4.5](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm1545---compare-the-consequences-and-return-an-actionable-conclusion) corresponds to [Return the supported consequences for their intended use](#adm1545---return-the-supported-consequences-for-their-intended-use) in this edition.

## ADM.Reference:End

# Part A - Identify the Work and the Organizational Condition

## ADM.1 - Frame the Administrative Condition Needed for the Work

**Type:** Architectural\
**Status:** Stable

### ADM.1:0 - Use this when

Use this pattern when an administrative request is hard to interpret, several providers call their part “done”, or one word such as “trip” hides different results. Begin with the participant’s intended work and what the service has been asked to decide, perform or provide.

The pattern governs the relation between the work intended and its needed administrative condition. Its first result is a bounded enabling question: what condition is needed, for whom, from whom and by when. This lets the handler select the relevant service instruction or return a business question to whoever is responsible for that work.

If those facts are already clear and an adequate instruction covers the request, apply that instruction.

### ADM.1:1 - Problem frame

A participant asks for travel, access, reimbursement, an appointment or another administrative result because it makes some work possible. “Create an account” can name a way of obtaining access, an account the service was specifically asked to create, or part of an order for both. Creating the account can fulfil one obligation while access for the intended work still needs provision.

The relevant participants may belong to different units or organizations. A research group requests access, an archive owner decides eligibility, and a technical provider provisions a credential. The administrative question connects their contributions to the needed condition across those unit or organizational boundaries.

### ADM.1:2 - Problem

How can a handler establish what administration is expected to supply, and recognize its completion, without confusing that result with the outcome of the work it enables?

A vague completion label has practical costs. It can send a failed negotiation to a travel desk, close an unusable access request, or make a service owner claim that administrative success guarantees a business outcome.

### ADM.1:3 - Forces

The handler needs enough context to identify the real result, but asking for the whole business plan can delay a simple service. Providers need precise boundaries for their commitments, while the participant needs a condition that works across those boundaries. An early answer should enable action, yet a superficially complete record can hide a missing permission or a failed provision.

These pressures favour a small explicit question. Expand it only where a missing distinction could change the provider, the applicable rule, the expected result or the next action.

### ADM.1:4 - Solution

#### ADM.1:4.1 - Recover the needed condition from the request

Use the request or an existing account of the work, together with any agreed terms. What does the participant intend to do, and what has the service been asked to provide? Check for a separate order for the means itself. If only a means is named, look in the service instructions and the participant’s plan for a step that could use it. From that step’s prerequisites, work out what would be lost without it and what a permitted substitute would supply. If different possible uses call for different provision, use the available evidence or ask the participant for the distinction still needed. Find out who may choose the means.

Identify what would complete each contribution and what the recipient could then use. Establish what each notice actually confirms. A decision can have been made without yet being in effect. Where provision is due, check whether the participant can use it on the agreed terms (§§5.1, 5.3).

#### ADM.1:4.2 - Separate the subjects hidden by the label

If you are arranging the service, imagine one participant has finished while another still has work to do. What did the first supply? Which part of the second participant’s job still remains? For reports of completion or failure, trace who did what to which subject and what would count as completion for that work. Try varying one outcome while keeping another fixed. That can separate tests of success. To establish what they are tests of, trace each back to the actual work, event or obligation, its participants and its boundaries. One performance can pass one test and fail another. If one job supplied a condition for another, which step used it? Who undertook to supply it? Did that service also perform part of the work entrusted to the recipient? If so, which part? See §5.1. State the relevant subject and its result before combining the statements.

Use a short comparison when several meanings are active. Different subjects may have an enabling relation, a contribution relation or some other connection. Determine that connection from the actual work. If the statements instead concern one event from different participants' positions, use ADM.4 to preserve their correct correspondence.

When an operations account is genuinely unclear about cases, work, resources or descriptions, OPS.3 supplies those distinctions. When the answer depends on how several structures relate, use C.32.MWA. A routine enabling question does not require either inquiry to be repeated.

#### ADM.1:4.3 - Bound the administrative promise

Name the participant, what they need to do and by when. Identify what would enable that use, which providers could supply it and what, if anything, each already owes under the applicable terms. Recover the applicable authority or eligibility through ADM.2 only when it is unresolved. Use ADM.3 when timing or change affects the answer.

Use an ordinary statement that identifies the next service or eligibility question (§5.3). It need not become a new form. If the provider is unknown, identify the missing responsibility and, when known, the service owner able to establish it.

#### ADM.1:4.4 - Choose the next action and stop

When the requested condition, recipient, provider and needed time are identified, and the applicable service instruction's prerequisites for the next handling action are established, the handler uses that instruction to obtain or verify provision. Reuse adequate supplied facts and decisions. If a required fact or decision is unresolved, identify the missing contribution. Use available evidence to settle a factual question or direct it to the appropriate source. Obtain decisions from the holder of the relevant authority.

For a missing administrative condition, state what is still due. What, if anything, is blocked? If a substitute let the participant proceed, check who provided it, what it cost them and whether the terms allow it to settle the original request. Explain what the local “done” evidence covers. For a failed business result after the administrative condition was supplied, identify which decision about that work, if any, is now needed and who has authority to make it. An administrative provider can still examine its own contribution if new evidence connects it to that failure.

Framing finishes when its recipient can use the statement of the needed condition or the identified gap. Completion of the enabled work is a separate question.

#### ADM.1:4.5 - What changes in practice

The request becomes about a usable condition and a responsible next action. The handler can distinguish an incomplete service from an unsuccessful business task, and providers can see which joins matter to the participant's use. An already adequate request proceeds directly.

### ADM.1:5 - Archetypal Grounding

#### ADM.1:5.1 - A completed journey and an unsuccessful negotiation

In this constructed case, an employee travels to negotiate a supply agreement. The supplied travel rule requires an eligible traveller, authorized expenditure, usable transport and accommodation, and settlement of the required expenses. Those conditions are satisfied. The parties nevertheless fail to reach the intended agreement.

| Subject | Stipulated result | Next action |
| --- | --- | --- |
| Journey and stay | The employee travelled and used the accommodation. | Retain the relevant provision evidence for its intended administrative use. |
| Negotiating work | The parties reached no agreement. | Use the negotiating mandate to determine who may revise the offer, continue talks or end them. The traveller may be authorized to pursue only some of those choices. |
| Administrative handling | The stated travel conditions and required expense settlement were satisfied. | The handler may report that administrative result complete under the supplied rule. |

Report the completed travel service and the failed negotiation separately. The service can close even while the parties entitled to revise the offer or continue talks have yet to decide. If the accommodation had been unusable and the employee had arranged a replacement personally, the administrative account would record the unmet accommodation requirement and the displaced effort even if the negotiations later succeeded.

#### ADM.1:5.2 - An ordinary request that needs no reframing

A requester identifies the eligible traveller, destination, permitted dates and existing booking instruction. The provider and completion condition are clear. The handler uses that instruction. Asking for another description of the organizational architecture would add effort without changing the next action.

#### ADM.1:5.3 - When a substitute serves the work

> To prepare experiment E, Mara needs to be able and permitted to read collection R by 25 September. She has asked the archive service for access. The archive owner decides eligibility. The access provider supplies the technical means. The experiment's outcome remains with the research team.

If Mara can use the authorized reading room, that may suffice for reading. A grant can still prescribe a named account. Establish who must supply it. If the provider has undertaken to create the account, that work remains due even when a substitute serves the research.

### ADM.1:6 - Bias-Annotation

An internal service view can privilege the provider's queue over the participant's actual work. Use evidence from the receiving work, including the participant’s account when needed. Include a supported failed or abandoned request when it changes the service account. The business owner can also misattribute every failed outcome to administration; keep the claimed causal contribution separate from the observed service failure.

A participant may be unable to disclose the full business purpose. Request only enough permitted context to determine the needed condition and applicable rule.

### ADM.1:7 - Conformance Checklist

For the actual enabling question, examine whether:

1. The participant's intended work, the result due and any separately required action or form are identifiable in ordinary language.
2. Each completion or failure claim refers to the relevant subject.
3. The recipient, provider, needed time and conditions on which the requested use depends are supplied or named as unresolved.
4. Evidence such as an approval or provider message is interpreted for what it establishes about the requested use and any promised provision.
5. An adequate ordinary request can proceed. Any remaining fact can be investigated locally or requested from a competent source. A missing decision goes to its holder, or the result identifies the missing responsibility.

These questions assess the framing. Whether the service was actually supplied requires evidence of that result under its applicable conditions.

### ADM.1:8 - Common Anti-Patterns and How to Avoid Them

**Closing the form while the condition is absent.** Check what the notice establishes against what the provider owes. Identify any use still blocked and who can remedy it. For example, an account-creation ticket says “done”, but the person cannot read the authorized material. If usable access is owed, the ticket alone cannot settle it. Return the access question to the provider with the actual failed use and applicable grant.

**Treating one label as one subject.** A report counts “completed trips” without distinguishing journeys, business results and administrative cases. State which result is counted and retain any correspondence needed for the decision.

**Expanding every request into service redesign.** A handler sends an eligible ordinary request into a discovery workshop. Use the adequate existing instruction; reserve redesign for a repeated or unresolved arrangement problem.

### ADM.1:9 - Consequences

The handler gains a clearer service boundary and a smaller next task. This can make hidden provider failures and participant burden visible. It shows which conclusion the administrative evidence supports when the business outcome is reported separately.

The result is limited by the available service conditions and context. If an organization has not assigned responsibility for the needed condition, identifying that gap is useful but does not supply the missing provider commitment.

### ADM.1:10 - Architectural Rationale

The enabled work is the starting point because it explains why the administrative condition matters. The administrative result remains separate because it has its own applicability, provider and completion evidence. This separation supports both a simple direct request and a service spanning several providers.

A department-first boundary can be adequate when one provider already supplies the entire needed condition. It becomes inadequate when a local completion leaves the participant unable to work. A whole-business boundary has the opposite cost: it can make administration responsible for results it neither decides nor supplies.

### ADM.1:11 - SoTA-Echoing

The practice question is how to define an administrative result at enough scope to help the participant without absorbing the whole business task. Keep the enabling administrative service distinct from the participant's business work, and use OPS.3 to distinguish cases, work and descriptions. Use C.32.MWA when the answer depends on the relations among several structures.

An alternative is to define success by completion of a department's task or delivery of a catalogue item. GOV.UK's whole-problem service guidance is a useful comparator because it expands attention to the user's needed outcome while cautioning against an oversized service. In §§4.1–4.3, use that contribution to start from the needed condition, follow the relevant provider joins, and keep the business outcome separate. At the same first-pass effort, one condition sentence can expose a missing result that a ticket label conceals; investigate the wider service when resolving the remaining issue could justify the extra work.

The July laboratory, especially 11:56–14:59 and 20:37–30:49, supplies reported situations and conceptual distinctions used in this synthesis. The GOV.UK guidance supplies a service-design comparison. The organization's rules determine local administrative authority; observations of the service are needed to judge an improvement claim.

Reconsider this selection if actual cases show that the stated condition fails to distinguish administrative completion from the enabled result, or if a smaller existing service instruction gives the same needed boundary more reliably.

### ADM.1:12 - Relations

ADM.2 supplies participants and organizational relations when those facts determine the request. ADM.3 resolves effectivity or change; ADM.4 compares accounts after their subjects are identified.

OPS.3 supplies the general case/work/description distinction. C.32.MWA supplies a comparison of several structures when their non-matching boundaries affect the decision. The administrative handler uses the applicable service instruction for the next administrative action on the bounded question. Return a business question to whoever is responsible for that work.

### ADM.1:End

## ADM.2 - Establish the Relevant Participants and Relations for an Administrative Action

**Type:** Architectural\
**Status:** Stable

### ADM.2:0 - Use this when

Use this pattern when an administrative action depends on the relations among the participants: who may receive a service, who is responsible for it, who may decide, or who may perform the resulting action. Typical signals are “the employee is in the directory”, “management approved”, or “the administrator can do it” without the relation needed for this request.

The subject is the organizational relation on which the administrative action depends. The first result names its participants, applicable conditions and grounds, or identifies the missing relation and the source or authority needed to establish it.

Reuse an adequate supplied assignment, entitlement or grant. If the only problem is a failed technical action under already established conditions, pass that problem to the provider using the existing instruction.

### ADM.2:1 - Problem frame

A requester can act for a beneficiary. The policy owner can define the terms of service while a different holder decides an individual request and an authorized operator or service implements the decision. Identify the relations among the participants, resources and actions that the rule requires.

A role title is a useful clue to the source of those relations. It is insufficient when the intended action depends on a particular appointment, delegation, permission or obligation. A participant can fill several functions, each under its own conditions. The inquiry concerns the relation required for the action, rather than a count of departments or job titles.

### ADM.2:2 - Problem

How can a handler identify the participants and organizational standing that actually determine an administrative action?

If the handler substitutes an authenticated identity or a familiar role label for the relevant relation, the service may be provided to an ineligible recipient or refused to someone whose valid relation is missing from the convenient record. If decision authority and technical capability are conflated, an implementation action can silently replace a required decision.

### ADM.2:3 - Forces

Ordinary handling should reuse reliable facts and familiar responsibilities. A consequential action may nevertheless depend on a narrower grant or a different effective interval. An organizational chart makes people findable, but it may not show the counterparty, covered action or authority that this case needs.

The handler also needs a usable return when a relation cannot be established. Seek the delegation or eligibility fact that the rule requires when identity is already established.

### ADM.2:4 - Solution

#### ADM.2:4.1 - Name the action and the participants it requires

Start with the proposed administrative action or needed condition. Identify the participant who would receive it and the provider expected to supply it. Distinguish the requester from the beneficiary when that difference affects the rule.

Then identify who may decide the unresolved question and who may perform the decided action. Include the parties whose standing or contribution determines whether the action can proceed. A direct request with one authorized provider may require only a short sentence; a delegated payment may require the principal, delegate, payee and responsible treasury performer.

If a name, identifier or account may identify a different participant, resolve that identity question before attaching organizational standing to it. SIE.5 supplies cross-source identity work when ordinary supplied evidence is inadequate.

#### ADM.2:4.2 - Recover the relation needed for this use

State the relation in ordinary language with its participants (§5.1).

Work back from the proposed action to the service terms. Locate the clause or decision that assigns it or sets the eligibility or permission conditions. Match its participants, covered action and resource to this request. Check when it takes effect, what restricts or ends it and whether those conditions apply at the time in question. A supplied current assignment can answer this inquiry directly. OCE.6 provides assignment results for an organizational-change question; reuse one only for the participants and responsibilities it actually establishes.

A.6.REL governs the underlying distinction between a relation obtaining and someone asserting or recording that it obtains. Its ordinary branch permits a readable relation statement. Add an occurrence identifier or a full relation model only when later work needs to distinguish another occurrence of that relation, including a later episode with the same participants.

#### ADM.2:4.3 - Keep eligibility, decision authority and performance distinct

For the intended action, identify what establishes eligibility, who may decide and what permits the provider to act. Compare §§5.1 and 5.3.

These facts can be supplied together in a well-designed service instruction. Keep them separately recoverable when a failure, restriction or later use depends on the difference. A.2.8.PER supplies the distinctions between granted permission, actual exercise and a finding of non-prohibition. A finding that no prohibition was located cannot fill a missing grant where the applicable rule requires one.

When a grant and another governing requirement imply incompatible conclusions for the same participant's action, identify the conflicting claims and their overlapping scope and time. First apply an existing precedence rule when its stated conditions select which claim governs that use. If the rule does not settle the conflict, reuse an adequate existing authorized decision or ask the holder of authority over this conflict to decide which claim governs the specified action, scope and interval. Until a rule or such a decision settles it, return that question as unresolved. Record recency, seniority and technical capability alone establish no priority. Apply the ruling to the participants, action and period it covers. To change the standing rule, follow [ADM.16:4.3](#adm1643---obtain-the-competent-transition-decision).

#### ADM.2:4.4 - Return the usable participant account or the specific gap

The first result can be a short statement attached to the request. Name the relevant participants, the relation needed for each action, its effective conditions and the grounds that the receiving decision needs. Keep an unsupported relation claim explicit as a claim requiring resolution.

For example, “the supplied appointment establishes eligibility from 1 October; a read grant is still needed from the archive custodian” is actionable. “More approvals required” conceals the missing result and its authorized source.

Use available evidence to establish a missing fact, obtaining it from a competent source if necessary. Apply the governing rule to a disputed case when the rule settles it. A missing grant or decision that the rule leaves open goes to its competent holder. If a valid condition is already met and provision failed, send the provider the authorized action and actual failure.

#### ADM.2:4.5 - What changes in practice

The handler uses established relations and resolves questions from the available evidence and rules. Where a missing contribution requires another source or authority, identify the question for that holder. Identity, eligibility, decision authority and technical performance support different parts of the request. The authorized action can proceed when its conditions are met.

### ADM.2:5 - Archetypal Grounding

#### ADM.2:5.1 - One access request, three different grounds

This constructed case concerns Mara reading collection R on 2 October for experiment E. The supplied archive rule makes an effective research appointment an eligibility condition. It authorizes the archive custodian to grant access and assigns technical configuration of an approved grant to Lee. The following case facts are supplied:

| Relevant relation | Supplied fact | Administrative consequence |
| --- | --- | --- |
| Research appointment | Mara's appointment is effective from 1 October and covers experiment E. | The appointment satisfies this case's stated appointment condition on 2 October. |
| Read grant | The custodian's valid grant permits Mara to read collection R during October. It excludes downloading. | The permitted action is reading within that scope and interval. |
| Configuration responsibility and permission | Lee is assigned and permitted to configure the granted access. | Lee is authorized to configure that access. A different access decision remains with the custodian. |

The handler can now ask Lee to check and correct the configuration covered by Mara’s grant. The result of this pattern is the participant and relation account that makes that request legitimate and precise. Whether Mara can actually read the collection still depends on successful provision.

A download request is a different action. The handler can state that it falls outside the supplied grant and return it through the archive's applicable decision route. The read grant is not widened by the technical availability of a download button.

#### ADM.2:5.2 - A familiar name identifies the wrong person

A directory contains two people named Mara. The appointment refers to one and the account request to the other. The handler first establishes the participant identity using the relevant sources. The appointment cannot be applied to the second person merely because the name matches.

If the identity and appointment were already unambiguous in an adequate request, the handler would reuse them.

#### ADM.2:5.3 - An applicable rule and an unresolved conflict

In both branches of this constructed case, Mara has the valid October read grant for collection R. A current security restriction prohibits reading that collection from 09:00 to 11:00 local time on 2 October. Her intended read is at 09:30. The grant and restriction therefore give incompatible conclusions about the same participant, action, collection and interval. The supplied authority account names the archive policy owner as the person authorized to resolve this kind of conflict.

In the first branch, an applicable policy explicitly gives that temporary security restriction precedence over read grants during the stated interval. The handler applies the rule and returns its result: the restriction governs Mara's 09:30 read, so that action cannot proceed under the grant. No further discretionary decision is needed to settle this inquiry. The result concerns the stated overlap; it does not rewrite the October grant.

In the second branch, the same grant, restriction, intended action and decision authority are supplied, but no applicable precedence rule or existing resolving decision is available. The handler returns the particular unresolved question to the archive policy owner: which claim governs Mara's read of R at 09:30 within the 09:00–11:00 restriction? Naming that person does not supply the answer. The handler does not authorize the disputed read from these inputs. If the owner under that mandate upholds the restriction for this request, the handler can issue Mara that decision. Another researcher’s request later that morning still depends on the restriction and any ruling that actually covers the new request. A proposed standing change follows ADM.16.

### ADM.2:6 - Bias-Annotation

Organizational charts and provider tools tend to foreground staff and ignore claimants, contractors, external counterparties or parties acting through a representative. Include a participant when the requested action depends on their relation, even if the convenient tool has no field for it.

Visible seniority can also bias a handler toward assuming authority. Recover the action-specific basis when it matters; expertise, employment, ownership and permission can have different implications under the supplied rule.

### ADM.2:7 - Conformance Checklist

For the named action, examine whether:

1. The requester, beneficiary, provider and decision maker are distinguished where their difference matters.
2. The needed relation is stated with its participants and applicable rule or adequate supplied result.
3. Its action, resource, interval and relevant restriction fit this use.
4. A role title, authenticated identity or technical capability has not replaced a missing institutional condition.
5. The result distinguishes an established relation, an unresolved claim and a missing decision.
6. If a contribution is missing, the request names what is needed and its competent source, or identifies the unresolved responsibility.

The participant account supports the receiving action only within those conditions. It does not establish that the action was performed.

### ADM.2:8 - Common Anti-Patterns and How to Avoid Them

**Using the organizational chart as a universal permission table.** A person's department is known, but the requested expenditure exceeds the supplied delegation. Recover the delegation for that action and return the uncovered decision to its competent holder.

**Asking the technical operator to decide entitlement.** A provisioning team receives “please make it work” although eligibility is unresolved. Apply the eligibility rule to the relevant facts. If a decision is still needed, obtain it from its authorized holder. Give the operator the resulting action and scope.

**Repeating the wrong check.** Another identity check is requested when the actual missing fact is whether an appointment is effective. Reuse adequate identity evidence and resolve the relation or time question.

### ADM.2:9 - Consequences

A precise participant account can reduce misdirected questions and make delegated actions intelligible. It also exposes places where an organization has no clear deciding or provision responsibility.

The account may require qualified interpretation of a policy or relation. That can limit the dependent action. A supported eligibility result can remain useful while a distinct permission question is unresolved.

### ADM.2:10 - Architectural Rationale

The pattern begins with the action because that determines which relations matter. Starting from every relation a participant has would make an ordinary service request unnecessarily large. Starting from a job title alone would lose the conditions that justify the action.

General relation and permission instructions remain with their FPF suppliers. For the administrative action, establish whose institutional standing supplies the requested condition, whose decision is needed, and which provider can act on it. A short statement may suffice when the relations and their grounds are clear.

### ADM.2:11 - SoTA-Echoing

The practice question is how to use organizational standing without confusing identity, eligibility, decision authority and provision. A.6.REL explains how to establish whether a reported relation holds. For a permission question, A.2.8.PER distinguishes a valid grant, its exercise and a finding that the action is not prohibited. The laboratory cases illustrate how to distinguish the rule owner, handler and provider in a request.

One alternative is to infer entitlement from a directory identity, organizational title or technical account. NIST SP 800-63-4 is a bounded comparator: its identity-proofing, authentication and federation model helps identify what a digital-identity result actually establishes. It does not decide this archive's eligibility or read grant. That comparison changes §§4.1–4.3 and the access case: retain the supplied identity result and obtain only the different relation that remains missing. The extra explicitness is justified when that difference changes the action; adequate combined inputs can still be reused directly.

The May and June laboratory discussions provide failure examples and the specialist/handler distinction. OCE.6 explains how to establish assignments for organizational change; reuse an applicable assignment under its terms. Neither a reported incident nor an identity standard proves that a local authority relation obtains; the supplied rule and case facts do that work.

Reconsider how the handler establishes participant standing and authority for the intended action if a different institutional regime changes who can decide, if a grant's beneficiary or scope cannot be resolved by these instructions, or if a simpler available method preserves the same action-changing relations more reliably.

### ADM.2:12 - Relations

ADM.1 supplies the needed administrative condition when the action is unclear. ADM.3 determines the relevant effective time or relation change. ADM.4 handles incompatible or differently organized accounts of the participant or relation.

A.6.REL supplies relation obtaining and conditional occurrence identity. A.2.8.PER supplies the permission distinctions. OCE.6 can supply an adequate effective assignment; SIE.5 supplies identity resolution when sources do not select the participant reliably. Return the established facts to their recipient. If a service decision or provision follows, apply its existing instruction within the conditions those facts support.

### ADM.2:End

## ADM.3 - Determine What Changed in Administrative Relations and When It Takes Effect

**Type:** Architectural\
**Status:** Stable

### ADM.3:0 - Use this when

Use this pattern when an administrative question depends on whether an appointment, grant, obligation or other organizational condition has begun, continues, is suspended or has ended. It also applies when a changed record is being treated as a changed relation.

Identify the organizational relation and the time at issue. Report whether the condition held then and what, if anything, changed. If the governing rule or a fact remains unknown, identify the missing result and the source or authority that can establish it.

If an adequate supplied result already establishes the condition for the intended time, use it. Reconstruct a history when the answer depends on another date, episode or disputed change.

### ADM.3:1 - Problem frame

An organization can approve an appointment before it takes effect. A directory can be updated before or after that date. A handler can learn about the appointment later still. These moments matter to different claims.

The same issue occurs with payment, delegation, cancellation and suspension. A payment instruction can exist before its effect is known. A corrected amount in a report can change what the organization claims without changing the earlier transfer. Some governing rules, however, make a particular registration or notice part of the act that changes the relation. The handler must recover that rule rather than assume that records are always constitutive or always merely descriptive.

### ADM.3:2 - Problem

How can a handler determine the organizational condition applicable to one action without turning a record date, a later discovery or an intended future change into a present fact?

The wrong time can cause premature access, an incorrect refusal or a claim that a later correction retrospectively supplied missing authority. A useful answer identifies the relevant state and, when needed, the next action warranted by the available evidence.

### ADM.3:3 - Forces

Current handling needs a quick usable answer. Historical disputes may require a more precise account of what was effective and what participants could then know. A convenient latest record reduces search but can conceal future applicability or a gap between two episodes.

Time detail also has a cost. Dates, time zones and interval boundaries matter only as finely as the receiving question requires. The governing rule determines the relevant precision; adding timestamps without identifying the changed relation creates false exactness.

### ADM.3:4 - Solution

#### ADM.3:4.1 - Fix the relation and the time of the intended use

State the condition the administrative action depends on. If the relation or participants are unclear, use ADM.2. Identify when the condition must hold. For a deadline test the result by that time. For continued access check the whole required interval (§§5.1–5.3).

Keep the time of the intended action separate from the time at which the case is examined. Later evidence may improve a historical account. It does not by itself change which rule or relation applied at the earlier moment.

#### ADM.3:4.2 - Recover what can make the condition change

Use the applicable rule to identify the relevant act or event and its conditions. The rule may make an authorized decision effective on a stated date, require another participant's acceptance, require a registration, or give a cancellation effect only after notice. Obtain the qualified interpretation when that requirement is unresolved.

Recover the actual case facts needed by that rule. An appointment document may be adequate evidence of its stated decision and effective date. A future plan supplies an intended change, not a completed change. An unconfirmed event remains unresolved for any conclusion that depends on it.

A.6.REL supplies the distinction between relation change and assertion or description change. Identify the event that puts the appointment or other condition into effect and check what can suspend, end or renew it. For continuous coverage, check the intervals between changes and who is covered at each boundary. Do the terms require one appointment or grant throughout? If several can serve in succession, put the covered intervals together and look for a gap. Where switching requires a handover, another decision or notice, check that this too can happen in time. To claim that service actually continued, establish what happened at those changes. The record’s location or revision date cannot settle this on its own.

#### ADM.3:4.3 - Separate the relevant times

Distinguish these times when their difference matters to the conclusion or the next action:

| Time question | What it identifies |
| --- | --- |
| When did the relevant act or event happen? | The decision, notice, transfer or other occurrence relied on. |
| When does the relation or condition begin, change or end? | The effective boundary under the applicable rule. |
| When was the event observed or learned about? | The evidence or participant knowledge available at that moment. |
| When was the record created or corrected? | The history of the assertion or description used to represent the condition. |

Use the same fact for several questions when it answers them for the required use. To judge an earlier response, trace the notice to the handler’s means of receiving it. Check when the information first became available and, if it matters, when the handler actually learned of it. Where a deadline crosses time zones or a suspension begins within a day, recover the rule's actual time basis before judging the boundary.

#### ADM.3:4.4 - Determine whether the condition holds at the requested time

Apply the rule to the facts for the requested time. State whether the relevant condition holds, does not hold, or remains unresolved on the available basis. A supported negative result settles that condition for the stated participants, basis and time. When the rule excludes this basis, report that result. When the available facts do not settle it, preserve the uncertainty even if the form offers only a binary status.

For a later history that must distinguish episodes, use the direct same-versus-new-occurrence rule under A.6.REL. The same person and role can participate again after an earlier appointment ended. A new record alone does not establish another episode; a reused identifier alone does not establish continuity.

When only the description was corrected, update the account and retain the correction history needed for its use. A claimed cancellation, suspension or new grant requires the corresponding governing act and conditions.

#### ADM.3:4.5 - Return the effect on the actual request

Give the handler the conclusion for the relevant action and time, its decisive basis and any remaining condition. A small timeline is useful when the ordering itself explains the answer.

Return the established positive or negative result to the handler, who applies the service rule for the response or case decision it actually requires. If another basis, a disputed interpretation or an exception is a live unresolved question, name that question and the source or authority able to resolve it. The negative result alone does not create such a question. Correcting the account and deciding whether any earlier handling needs a remedy are separate tasks; the appropriate authority selects or authorizes any remedy the rule calls for. Its provision belongs to the participant assigned to carry it out.

This inquiry can finish with an established positive or negative result, or a precisely bounded unresolved claim. A later eligibility or transition decision is a distinct result when the actual service or change question requires one.

#### ADM.3:4.6 - What changes in practice

When a familiar operation does not give a usable temporal answer, recover how it performs the required check. [FPF B.1.5.EW][EW] helps identify that connection, its conditions and a constituent operation to learn, obtain or correct. The worked case in §5.4 applies this question to choosing and comparing dates. An understood connection can be used directly.

The handler can use a future appointment for the interval it actually covers, preserve a valid relation despite delayed recording, and distinguish a corrected report from a changed institutional condition. If a question remains open, identify the missing rule, event or effective boundary.

### ADM.3:5 - Archetypal Grounding

#### ADM.3:5.1 - An appointment recorded before it is effective

In this constructed case, the supplied appointment rule makes an authorized appointment effective on the date stated in the decision; entry in the directory reports it. The archive's eligibility rule requires an effective appointment. The case supplies these facts:

| Local date | Fact | Consequence for the access question |
| --- | --- | --- |
| 20 September | The competent person makes Mara's appointment decision, stating an effective date of 1 October. | The decision exists; its stated appointment condition concerns the later interval. |
| 22 September | The directory is updated with that appointment and effective date. | The record is available; updating it has not advanced the stated effective date. |
| 25 September | Mara requests access for that day. | The supplied appointment does not satisfy the effective-appointment condition for this date. |
| 1 October | The appointment becomes effective under the supplied rule and facts. | It can supply the appointment condition for a later request within its scope. |

The handler returns: “This appointment begins on 1 October and does not meet the effective-appointment condition for 25 September.” With only the supplied appointment and rule, that negative result completes the temporal inquiry. The handler uses the applicable service instruction for the required response to the request. If the service rule requires a separate decision, use this established date as an input to it.

Now add a different fact: Mara claims a second appointment, said to begin on 20 September, but its issuing decision and scope are unavailable. The October appointment's negative result remains established. The handler asks the issuing appointment office to confirm whether the separately claimed appointment covers Mara, the relevant work and 25 September.

For a request on 2 October, the appointment condition can be adequate. A separate valid read grant and actual usable access still matter to that action. If both institutional inputs are already supplied and login fails, the provider receives the technical provision problem.

#### ADM.3:5.2 - A late record and a constitutive registration are different cases

Suppose the same appointment rule applies, but the directory is not updated until 3 October. The authorized decision and its 1 October effective date are adequately evidenced. The handler can establish the appointment condition for 2 October and refer the directory correction to its authorized maintainer. The delay in recording does not move the appointment's effective date under this rule.

Now consider a different, explicitly supplied rule for a resource reservation: the reservation becomes effective only when the authorized allocation is entered into the designated registry. The case supplies an approved allocation at 12:00 and the required registration at 13:00, with all other conditions met. Before 13:00 the rule's constitutive condition is incomplete; afterward it is complete. Here registration matters because the rule assigns it that role.

The handler therefore asks what the actual rule makes effective. “The record is missing” alone cannot distinguish absent evidence, incomplete constitution and a reporting defect.

#### ADM.3:5.3 - The same participants after a gap

A history query asks whether Mara was appointed continuously through November. The supplied rule and records establish an appointment ending on 31 October and a later appointment beginning on 1 December. The same person, organization and role do not fill the November gap. The handler retains the separate intervals needed for the historical account. If a different basis is claimed for November, establish whether it covers the gap.

#### ADM.3:5.4 - The date comparison within request examination

While examining Mara's 25 September request, the handler compares that date with the appointment's 1 October effective date. This comparison performs the temporal part of checking the required appointment condition. Through that check, the handler performs part of examining the access request. The supplied rule, Mara's appointment and the time of intended use connect those operations.

A handler might instead compare 25 September with the directory's 22 September entry. The calendar comparison can be correct while failing to answer whether the appointment condition holds. The repair is to recover which event and date the applicable rule makes decisive, then repeat the temporal check using that basis. Reuse the already adequate appointment decision. Someone who cannot make this rule-to-fact connection needs to learn that operation or obtain a qualified interpretation they can use in the check.

The reservation case in §5.2 changes the connection: its supplied rule makes registration at 13:00 decisive. Copying the appointment case's treatment of registration would now produce the wrong condition. Being able to compare times does not supply the ability to identify their institutional meaning.

The date comparison is part of the same handler’s examination of the request. Count that work once. A permission decision may use its temporal conclusion. If the service must provide access under an applicable grant, the authorized provider arranges any configuration still needed. If Mara opens the document, that establishes access. Whether she read it remains a separate question.

### ADM.3:6 - Bias-Annotation

The latest convenient record can dominate the account even when it describes a future state or was corrected late. Conversely, a participant's recollection can be treated as decisive without the applicable rule. Keep both the facts needed to determine the relation and the evidence limits needed to rely on the account.

A retrospective reader has knowledge that the original handler may not have had. Distinguish the relation that applied then from the information available then when judging the earlier action.

### ADM.3:7 - Conformance Checklist

For the requested time, examine whether:

1. The relation or condition and its participants are clear.
2. The applicable rule identifies what makes it begin, change, continue or end.
3. The relevant act or event and its effective boundary are supported or explicitly unresolved.
4. Observation and record times remain separate where they change interpretation.
5. A later correction, repeated name or reused identifier has not supplied an unsupported continuity or historical-authority claim.
6. The return states what the finding establishes for the request and, if a contribution is missing, who can supply it or which responsibility remains unknown.

The same result can be reused while the relation, time, governing conditions and relied-on facts remain adequate.

### ADM.3:8 - Common Anti-Patterns and How to Avoid Them

**Treating a future appointment as already effective.** A directory shows next month's appointment. Apply the effective date to the intended action.

**Assuming that every record merely reports.** Check what the applicable rule makes effective (§4.2). A record may report an earlier change. If registration is necessary for the change, establish whether and when it occurred (§5.2).

**Repairing history by overwriting the latest row.** A corrected report makes an earlier decision appear authorized without identifying any valid earlier basis. Preserve the difference between correcting the account and establishing what actually applied.

**Inferring continuity from the same participants.** A later appointment repeats the same person and role after a gap. Apply the relation's episode rule for the history being asked about.

### ADM.3:9 - Consequences

A time-specific answer can prevent premature action and avoid refusing a valid current relation merely because its usual record lags. It makes historical disagreement more precise: a dispute can concern the effective event, the evidence available then or a later description.

The cost is recovering the rule and enough history for the question being answered. When that basis is missing, return the precise unresolved condition. Changing the relation or validating an earlier action requires the authority and conditions specified by the governing rule.

### ADM.3:10 - Architectural Rationale

The relation and requested time come first because they select which events and records matter. A full chronology would otherwise collect detail irrelevant to the question about the relation. Separate time questions become useful only when their answers differ consequentially.

Using the latest status alone is adequate when it reliably states the condition for the relevant interval and no live contrary fact remains. Use a timeline when those differences are material and the available account leaves them unclear.

### ADM.3:11 - SoTA-Echoing

The practice question is how to distinguish an effective organizational change from a change in what participants know or record. Use A.6.REL to establish whether and when the relation held. The laboratory cases show why the record of that relation can have a different date.

One alternative is “use the latest row as the current state”. Its advantage is low handling effort. It fails when recording time is taken as effective time without the governing rule—for example, by treating a future appointment as already effective or delayed reporting as a delay in the relation itself. Under a different rule, registration can constitute the relation. Sections 4.2–4.4 and the paired registration cases retain the rule that determines which interpretation applies. The practitioner can still use an adequate latest account directly; add a timeline when it helps establish a consequential difference in what was effective or knowable.

The May laboratory's relation/record discussion and the later ADM source pack's effective-condition distinctions explain how selecting the wrong event can give an incorrect effective date. A.6.REL supplies the general method for relation change and optional occurrence identity. [FPF B.1.5.EW][EW] supplies the explanation of constituent and encompassing work applied in §5.4.

Reconsider the instruction when a governing relation uses an additional constitutive condition, when repeated episodes cannot be distinguished for the required history, or when a new record arrangement changes what evidence a handler can obtain.

### ADM.3:12 - Relations

ADM.2 supplies the relevant participants and relation when those are not already established. ADM.4 receives a source-account disagreement that remains after the time questions are explicit. ADM.1 supplies the intended administrative condition and deadline when they are unclear.

A.6.REL supplies the relation's obtaining, continuity and conditional occurrence-identity discipline. The qualified policy or relation source supplies the actual constitutive and effective conditions. Return the conclusion for the requested time. If it is needed for service handling, use it under the applicable instruction. For an unresolved eligibility or remedy decision, take the relevant facts and question to its competent holder.

### ADM.3:End

## ADM.4 - Reconcile Participant-Relative Administrative Accounts

**Type:** Architectural\
**Status:** Stable

### ADM.4:0 - Use this when

Use this pattern when participants describe an administrative event or condition differently and that difference affects a required finding or administrative action. “We paid”, “we received”, “the account is active” and “the case is closed” can each be correct within one purpose while leaving another participant's question unanswered.

The subject is the administrative event or relation being described, together with the participant accounts needed to answer the administrative question. The first result is a usable correspondence that preserves each correct meaning, or a precise unresolved claim and its next resolver.

If the records already concern an unambiguous subject and supply adequate compatible facts for the action, use them directly. Reconciling accounts does not require a common database or a redesign of every source schema.

### ADM.4:1 - Problem frame

Several participants can be involved in one transfer, appointment or provision. Each keeps records for its own decisions. A payer records an outgoing payment; a recipient records an incoming receipt. An appointment owner records an effective assignment; a service provider records technical access. The first pair may describe one event differently, while the second pair may describe different related conditions.

A shared label, identifier or screen can conceal that distinction. A useful account identifies the subject, the claim made about it, the participant's position, the relevant time and the question or action the claim must support.

### ADM.4:2 - Problem

How can participants use their accounts together without erasing a correct difference or inventing agreement about an unresolved fact?

Forcing every record into one meaning can remove the creditor's claim or the specialist's qualification. Preserving every wording difference without examining its subject can leave an ordinary administrative action blocked. Establish the correspondence the administrative question requires.

### ADM.4:3 - Forces

A common event account helps coordination and reduces contradictory copying. Local accounts retain purposes, authority and distinctions that the shared representation may omit. The practitioner needs to proceed with an adequate subset of facts while preserving uncertainty that affects the conclusion or decision.

The comparison must also separate representation from effect. To establish a transfer, grant or relation, identify the governing act and its evidence. Registration itself may be that act under the applicable rule. Conversely, different entry times need not mean that participants describe different events.

### ADM.4:4 - Solution

#### ADM.4:4.1 - Start with the receiving question

Establish what each participant needs to know, decide or do. A payer may need to establish whether an obligation is discharged; a recipient may need to allocate a receipt to an invoice. Return the correspondence that answers the question, with its implications for any action the participant must take.

Recover each source statement in its own terms. Establish what triggers the recorded status under the source convention and what actually triggered this entry (§§5.1–5.2). Retain the author, source, intended use and time when those facts affect interpretation. A source's authority matters to the claim for which it is used.

If a supplied statement is already clear and adequate, use it.

#### ADM.4:4.2 - Identify the subjects before comparing the claims

Determine whether the statements concern one subject, different subjects, or subjects whose identity remains unresolved. Use the information appropriate to the actual event or relation: participant identities, the relevant action, source reference and its issuer, amount and currency where applicable, effective time and supporting evidence.

A matching local identifier is evidence to interpret within its source scheme. It settles event identity where the scheme guarantees a unique event for that identifier. Repeated participants can also take part in another event. Use SIE.5 when the cross-source identity question cannot be resolved from adequate supplied facts; SIE.4 and SIE.6 supply the needed alignment and claim-composition methods for a substantive meaning problem.

For a relation history, use ADM.3 and the direct A.6.REL identity rule only as far as the receiving use needs. A different edition of a claim can still describe the same relation.

#### ADM.4:4.3 - Choose the correct comparison result

Distinguish three situations:

| Situation | Result and next move |
| --- | --- |
| Correct participant-relative accounts of one subject | Preserve each account's meaning and state the correspondence needed for the participant actions. An outgoing payment and an incoming receipt can both describe the same transfer. |
| Different or related subjects | Establish how they are related, if at all, and use the appropriate facts for each question. A payment instruction, the resulting transfer and an obligation are different subjects; a label such as “payment” can refer to any of them. |
| Incompatible claims or an unresolved fact about the relevant subject | Preserve the exact claim and uncertainty. Obtain the evidence, qualified interpretation or authorized correction that can resolve it before relying on that disputed conclusion. |

These situations are distinguished by the case facts and meanings, not by a preference for agreement. Several can occur in one case: the parties can identify the same transfer and still disagree about the fee or its effect on an obligation.

#### ADM.4:4.4 - Retain only the correspondence needed for use

State the subject of each account and, where they concern the same subject, how each account refers to it. Keep the local purpose, participant-relative meaning, effective time and authority or evidence qualification that bears on the required conclusion or action. A short joined explanation can be enough.

Apply each participant’s own rule to the facts the correspondence establishes (§5.1).

Correct a source record only through the source's appropriate authority and procedure. A useful cross-source explanation does not authorize overwriting a participant's account or silently replacing its rule.

#### ADM.4:4.5 - Return the remaining question and stop

If the correspondence and supplied facts answer the receiving question, return the conclusion for that use. Where action follows, use the correspondence under the applicable instruction. Keep the correspondence available for work that depends on it.

For each participant, keep the readings consistent with what they can establish in time. Do the proposed links between records work together? A credit that could answer either of two claims may be assignable to just one. If no account fits, revisit the disputed links, terms and evidence. Otherwise work out the answer or permitted actions under each remaining account. Report what all readings support. Where action is needed before clarification, look for a move that works under every remaining reading and protects later obligations (ADM.10 §4.4). If the task still requires an unknown amount, time or effect, state the exact missing fact and establish it from available evidence or seek it from a source or checker able to supply it. For a disputed institutional condition, apply a governing rule or existing decision that settles it. Return any remaining decision to its competent holder. A technical retry is appropriate only after the state and applicable recovery rule are adequate; a missing settlement confirmation is not a reason to issue a potentially duplicate payment.

The reconciliation can finish with a correspondence plus one bounded unresolved claim.

#### ADM.4:4.6 - What changes in practice

Participants can retain different correct descriptions and still coordinate. A handler can also distinguish a meaning problem from an unknown effect, a wrong identity or a rule question and request the right next result. Consistent wording becomes a means of understanding the event, rather than a substitute for establishing it.

### ADM.4:5 - Archetypal Grounding

#### ADM.4:5.1 - One transfer, two correct administrative accounts

In this constructed case, organization P makes one authorized transfer T of 300 currency units to hotel Q for invoice I. The case supplies bank evidence that the full amount was credited to Q at 13:00 on 10 September, with no fee deducted. The supplied invoice terms make the full 300 credit to this destination discharge P's 300 obligation. Q's supplied allocation rule applies a matching identified receipt to I. These conditions, including the authority for the payment and record actions, are inputs to the example.

P enters record A17 at 13:05 and calls T an outgoing payment or disbursement. Q enters B82 at 15:20 and calls T an incoming payment or receipt. The local record-entry events differ. Both records describe the same settled transfer at 13:00.

The handler establishes the correspondence using the bank reference with its issuer, the payer and recipient, destination, amount, currency, effective time and settlement evidence. The result is:

| Account retained | Correspondence | Action it supports |
| --- | --- | --- |
| P's A17: disbursement of 300 to Q for I | A17 describes transfer T from the payer's position. | P's responsible handler records the outgoing payment and, under the supplied invoice conditions, records the 300 obligation as discharged. |
| Q's B82: receipt of 300 from P for I | B82 describes T from the recipient's position. | Q's responsible handler allocates the receipt to I and updates the outstanding receivable under Q's supplied conditions. |

Both descriptions survive because their different directions are correct relative to different participants. The common event description supplies neither spending authority nor the rule for discharge or allocation; those are explicit inputs in this case. The participants can use this correspondence without replacing their ledgers or local record identifiers.

#### ADM.4:5.2 - The amount differs

Now suppose P's account concerns 300 and Q reports a credit of 290. The handler first asks what each amount measures. A fee, a gross-versus-net distinction, another transfer or a genuinely incorrect claim could change the answer.

If evidence establishes a 300 gross transfer and a 10 fee, those quantities can be compatible descriptions. Whether the payer's obligation is discharged still depends on the applicable payment conditions. If the evidence is unavailable, identify the unresolved credit or fee and what source result would settle it. Use that result when it becomes available. Neither a shared reference nor a familiar payment status settles it.

#### ADM.4:5.3 - The same label names different subjects

A traveller says “the trip was unsuccessful”; the travel desk says “the trip is complete”. The traveller means the negotiations produced no agreement. The desk means the travel conditions were supplied and the expense handling completed. ADM.1 separates those subjects and their connection. Treating them as two conflicting measurements of one result would send the next action to the wrong person.

In another case, two records both show “reference 17”, but the numbers belong to different issuing systems. Treat the identity as open when the shared numeral is the only link. For an exact total, distinguish a duplicate from a second transfer. For a threshold, check both possibilities. Suppose the obligation starts at 300, only these credits can reduce it, and each credited unit reduces it by one. If both records attest 100 credited to the same account, the outstanding amount is at least 100 under either reading.

### ADM.4:6 - Bias-Annotation

A common representation often adopts the vocabulary of the party that owns the tool. That party's purpose and authority can then appear universal. Ask whose decision each claim supports and which local qualification would be lost by the proposed common wording.

Access can also be asymmetric. One participant may have settlement evidence that another cannot inspect. Apply §4.5 to what each party can use. Seek a permitted confirmation if a required conclusion still depends on it. Apparent silence or lack of access is not itself proof that the event failed.

### ADM.4:7 - Conformance Checklist

For the receiving administrative use, examine whether:

1. The participant actions and the subjects of the source statements are identifiable.
2. A claimed common identity is supported beyond an ambiguous shared label or reference.
3. The comparison distinguishes compatible participant-relative meanings, different subjects and incompatible or unresolved claims.
4. Relevant quantities, times, source meanings and institutional qualifications survive the correspondence.
5. Applying each participant's rule to the correspondence and evidence available to that participant shows what follows and what remains open.
6. A needed correction, evidence request or qualified decision reaches the competent source or decision holder.

These questions assess the usable correspondence. A separate claim that an obligation was discharged or an action was permitted still uses its governing conditions.

### ADM.4:8 - Common Anti-Patterns and How to Avoid Them

**Forcing correct directions to agree.** A common ledger replaces both “disbursement” and “receipt” with one participant's term. Preserve the common transfer and each participant's relation to it.

**Making the identifier do every job.** A matching reference is used as proof of identity, amount, settlement and authority. Establish the correspondence, then retain the separate facts each conclusion requires.

**Resolving missing effect by copying a status.** A payer's “sent” field is copied as “received” in another account. Obtain evidence of the relevant effect and keep credit open if unconfirmed, even when the recovery rule settles the next action.

**Reconciling different subjects as contradictory views.** Negotiating work and travel administration are treated as one result. Identify their subjects and use the appropriate next action for each.

### ADM.4:9 - Consequences

A bounded correspondence can make participant accounts jointly usable while retaining their correct differences. It can reduce unnecessary schema redesign and identify who or what can supply the missing fact.

The result may remain partial because some meaning, evidence or institutional condition is unavailable. That limitation is useful when it isolates the exact conclusion that cannot yet be relied on. It does not require withholding every independently supported fact.

### ADM.4:10 - Architectural Rationale

The receiving question identifies which correspondence the participants need, whether for a historical account or for an administrative action. Check which subjects the accounts could concern before treating them as different views of one subject. If identity is still open, compare what follows under each supported reading (§4.5). Institutional consequence follows separately because a common event description cannot determine a rule it does not contain.

Alternatives include full normalization into one account and leaving every source separate. Normalization can be economical when meanings and authority already match. It loses useful content when participant-relative meanings or decision conditions differ. Separate sources can remain adequate when one action needs only one account; a bounded correspondence is worthwhile when a finding or action depends on facts from more than one account.

### ADM.4:11 - SoTA-Echoing

The practice question is how to preserve correct participant-relative accounts while producing an administrative result the parties can use. Use SIE.4–SIE.6 for unresolved alignment, identity or claim composition. Once the administrative subject has been established, the Partridge comparison helps retain its meaning for each participant.

One alternative is a single normalized representation whose terminology replaces all local accounts. The Partridge papers distinguish organizing an account around a participant from describing the common represented event, and separately examine how direction is represented. Use the distinction in §§4.2–4.4 and in the payer/recipient case to establish the common event, retain how each participant describes it, and keep the next institutional action under its supplied rule. The full BORO ontology and one-database infrastructure are not selected for this bounded result.

Thoroughly Modern Accounting, especially PDF pp. 9–10 and 13–14, and Ontology then Agentology, PDF pp. 5–8, supply conceptual arguments and worked representations. They do not establish the facts of a particular transfer or empirical superiority in every administrative setting. The July laboratory and later source pack supply the distinction between different subjects and different accounts of one subject. Both contributions are needed to avoid treating every disagreement as a viewpoint difference.

At comparable handling effort, a small explicit correspondence preserves the participant meanings that matter to the question without a full schema merger. Maintaining it has a cost when source meanings change. Reconsider the selected correspondence when a new participant, source scheme, quantity, effective-time rule or institutional decision makes the retained distinctions insufficient, or when an existing integrated account already supplies them adequately.

### ADM.4:12 - Relations

ADM.1 separates the enabled work and administrative result when a broad label hides different subjects. ADM.2 supplies participant standing and authority; ADM.3 supplies effective conditions and relation history. Use their results only when the receiving comparison needs them.

SIE.4–SIE.6 supply alignment, identity and claim composition for unresolved semantic integration. OPS.4 supplies usable current claims for ongoing handling. A.6.REL governs a relation occurrence and its distinction from revised descriptions when that history matters.

The responsible handler uses the correspondence with the applicable service or specialist instruction. In the transfer case, P's handler applies the supplied obligation-discharge condition and Q's handler applies the receipt-allocation rule. If a payment or other provision is still needed, the assigned and authorized provider follows the applicable instruction for that action. Establish the prerequisites for provision before the provider acts. The handler sends an unresolved substantive question to the specialist or decision maker competent to answer it.

### ADM.4:End

# Part B - Design the Repeated Case, Resolve Exceptions and Supply the Result

## ADM.5 - Design Reusable Instructions for Administrative Requests

**Type:** Architectural

**Status:** Stable

### ADM.5:0 - Use this when

Use this pattern when a service owner has an administrative result to supply repeatedly and the policy that governs it, and handlers need a usable instruction for receiving, checking, deciding, providing and closing individual requests. A new reimbursement service, for example, needs more than a form and a list of approvers.

Return a service instruction that identifies what the handler, decision holder and provider do for an ordinary request and for a failed condition. Include specialist contributions where the case requires them. A representative request can expose a missing handoff. To design for the class, recover from the service terms which differences between permitted requests change the decision, the party who may act, the work due or its deadline.

Use an adequate existing instruction directly. This pattern is unnecessary for each later request and does not itself approve a request, appoint a provider or authorize an exception. Obtain missing policy from the authority responsible for it. A form field can collect an input once the applicable rule is known.

### ADM.5:1 - Problem frame

The designer is working on how a class of administrative requests will be handled. The enabled work and requested condition are already sufficiently clear, or ADM.1 can establish them. The supplied policy determines such matters as eligibility, permitted amounts, deciding authority and any mandatory evidence. Actual service participants supply the remaining operational constraints.

The reusable instruction and an individual case have different results. The instruction describes what the handler, decision maker and provider do under stated conditions. In a particular case, the responsible participants apply it to the case facts, make any required decision and perform the provision. A completed design cannot establish that any claimant has received a result.

The relevant scope may be small: reimbursing one category of travel expense for one employee population. Add a variant only when it changes the needed input, authority, action or result. A single instruction need not absorb every service that happens to share a portal.

### ADM.5:2 - Problem

A service often begins with an application form. Each department adds fields and approvals, yet nobody establishes how the approved request produces a usable result. Handlers then improvise missing evidence rules; applicants repeat information; providers close requests after issuing instructions whose effects remain unknown.

The opposite response leaves all handling discretionary. Skilled staff may resolve familiar cases, but a new handler cannot tell which decisions are already settled by policy, which require a competent decision holder and which information is actually needed.

### ADM.5:3 - Forces

| Force | Tension |
| --- | --- |
| Repeatability | An instruction should support consistent handling while retaining legitimate variations and exception conditions. |
| Minimum burden | Reuse known facts and decisions while obtaining the evidence the actual decision needs. |
| Institutional authority | A designer can describe a decision and its recipient without possessing the authority to make or delegate it. |
| Usable completion | A provider's intermediate activity is easy to record; the promised effect may require a different observation. |
| Practical size | One short instruction can be sufficient, while a diagram that omits refusal, uncertainty or recovery is incomplete for those cases. |

### ADM.5:4 - Solution

#### ADM.5:4.1 - Fix the supported result and governing inputs

Name the condition to be supplied, its recipient, applicable time and supported request class. Recover the applicable policy and who is authorized to decide, perform and correct each action. Distinguish a supplied rule from an assumption that still needs its competent source.

Keep the work enabled separate. A travel reimbursement service supplies an authorized reimbursement; it does not determine whether the traveller's negotiations succeeded. If the policy makes a business condition relevant, identify evidence that would establish it. A decision reserved to a particular party requires its effective act, which a suitable existing record may establish.

An unavailable policy, unassigned payment provider or missing qualified test is a design gap. State the exact missing contribution and who can supply it before promising the affected result.

#### ADM.5:4.2 - Work backwards to the minimum request

For each condition on which the handling or its conclusion depends, identify the fact, evidence or existing result that the handler needs. Reuse a sufficiently current assignment, permission or prior check within its actual scope. For a short list, set aside the proposed extra fields together. If that fails, try restoring fields that separate requests needing different handling. For the fewest fields on one fixed form, try sets of the available optional fields in order of increasing size. Stop at the first set that supports the whole instruction (§4.6), or report why none works. A later question asked only on the branch that needs it can spare other applicants the work. Can the handler recognise that branch, ask and get the answer in time? Compare the burden of the requests, including what it takes to supply each answer. If the requests still indistinguishable to the handler have no common permitted response that meets the terms, find information that separates them in time (§4.6). Keep any evidence the terms require in its own right. Ask the applicant only for what the service still needs and cannot recover adequately elsewhere.

Specify how the handler relates the evidence to the claimant and request. A receipt must concern this expense; an assignment must cover the relevant participant and time. “Upload documents” leaves these questions unanswered. ADM.7 supplies the case check when the correspondence or support is disputed.

Specify where the request enters, how the applicant can correct an ordinary omission, and what the handler returns when the request is outside the supported class. Collect and expose personal information only for the stated handling need under the applicable information rules.

#### ADM.5:4.3 - Identify the actual decisions and actions

For each consequential branch, name who applies the rule or makes the decision, the conditions used, and what the next participant receives. A direct policy rule may already determine the required response. A case-specific approval remains a decision when the policy requires an authorized person to make it.

Keep the handler's preparation, a specialist's judgment, authorization by the competent holder and the provider's performance distinct. Completing a checklist neither transfers approval authority nor performs payment. ADM.8 resolves a permission question; OPS.5–OPS.6 can supply admission or situated continuation when actual handling needs one.

For each proposed early action, check its own prerequisites and whether it could use up time, funds or a choice still needed after the pending decision. State what may proceed. An instruction for obtaining a price quote need not inherit the spending authorization required for a later booking unless the applicable rule makes that authorization a condition of the inquiry.

#### ADM.5:4.4 - Connect authorization to provision and completion

Identify the provider who will perform the authorized action and the input that provider needs. Define completion from the recipient's promised use: access that works under the grant, accommodation that can be occupied, or funds credited under the applicable payment terms.

Choose evidence adequate for that effect. An issued instruction may establish that the provider was asked to act; it may leave performance unknown. ADM.9 supplies the needed provision and recovery inquiry. ADM.10 reconciles a discrepancy among the obligation, performance and records.

Specify what each participant must receive about the decision, effect, effective conditions or remaining work. Use an existing case record where it suffices. Participants need enough correspondence to recover the same case; they need not adopt one universal description of every event.

#### ADM.5:4.5 - Describe ordinary correction and genuine exceptions

Give the handler the existing response for a correctable omission or an established negative condition. A missing receipt may receive the policy's correction request. A clearly excluded expense may receive its reasoned refusal and applicable challenge route. Use a separate decision only when the applicable policy or challenge requires it.

Use ADM.6 when conflicting facts, an inapplicable rule or unresolved authority prevent ordinary handling. Also use it when ordinary handling cannot resolve incompatible responses prescribed for the same case or the usual recovery procedure cannot establish whether provision took effect. Name the competent destination and the bounded question. A transfer to “support” without anyone assigned to resolve it is still a gap.

For potentially duplicate actions, include recovery of the earlier attempt before repetition. The instruction should state what remains permitted while the uncertain effect is investigated, rather than calling the entire service complete or restarting it blindly.

#### ADM.5:4.6 - Exercise and publish the usable instruction

From the service terms find which differences change the response, decision holder or deadline. At each choice, use only what the participant authorized to make it can tell by then. If every request must receive a timely response, find one permitted next step for the cases that participant still cannot tell apart. Follow the remaining choices in the same way through to a timely response in each case. Preserve each choice the terms leave to a participant. If one continuation fails, try other permitted preparations. For a finite sequence you can work back from acceptable responses, keeping a step only if it leaves a workable continuation for every outcome still to be covered. Check what each participant could decide on what they will know then. When another participant takes over, bring together all cases that look alike to them, even ones the handler could tell apart. Try the decisions together, using one response rule for each participant across the cases they cannot distinguish at that choice. If one participant needs different decisions there, try changing what an earlier step supplies or choose another continuation (OPS.11.2 §4.3). For a promised proportion or an accepted risk, assess the timely responses against that criterion and check any individual obligations (ADM.11 §4.4). Where requests overlap, check whether the same performers and resources can cover them together on those terms. Before relying on a later ruling, check when it can reach whoever must act and whether the remaining time suffices. If the arrangement falls short, consider earlier information, different preparation or another authorized participant who could act in time. Refer any proposed change of promise to those entitled to make it.

For a human or automated handoff, derive the next action or the choice left open from the instruction, the assumed skills and the inputs available then. Check that the previous step supplies what this one needs. A walkthrough of one request can expose a gap. Repair missing handoffs and unnecessary requests. To establish actual performance or delivery, use evidence of the work. Consider a further trial when existing evidence leaves a consequential question open and the trial can answer it at justified cost. Retain any prescribed check.

Return the instruction with the class of requests covered, its governing policy and the conditions it relies on. A decision on an individual case can remain open by design if the instruction reaches the party entitled to decide, with the means to reach a decision in time. For a panel, that can depend on whether the required members can examine the case and act under the applicable voting rule. If a promised class has no supported response, identify who must resolve that gap and the cases that can already be handled. A commission for a draft may allow such a choice to be returned to the service owner. To put an instruction into use for the whole class, cover each response the terms require. Publish it where handlers look for service instructions. Reopen its design when conditions or evidence of actual handling change the answer.

### ADM.5:5 - Archetypal Grounding

#### ADM.5:5.1 - A reimbursement instruction

Suppose policy P permits reimbursement of documented business-travel expenses up to 500 units per claim for employees with an effective relevant assignment. P requires a named finance approver's case decision; treasury is authorized to pay approved claims. The payment terms define the promised effect as the approved amount credited to the claimant's designated account. These are supplied conditions for this example, not universal reimbursement rules.

The service owner and participants develop this instruction:

| Question | Instruction for the supported class |
| --- | --- |
| What enters? | Receive the claimant's identity, expense, amount, business purpose, receipt and relevant assignment reference. Recover adequate information already held. |
| What is checked? | The handler establishes claimant/assignment/expense correspondence, the applicable category and amount, and whether this expense has already been reimbursed. A disputed claim uses ADM.7. |
| What ordinary correction applies? | If the receipt is missing, ask the claimant for the correction P allows. Apply P's response to an established excluded category, including the available challenge route. |
| Who decides? | The finance approver applies P and makes the required decision for the exact claim and amount. The approver receives the handler's completed preparation as input. |
| Who performs? | Treasury receives the approved claim and the account information through the authorized channel, then issues the permitted payment. |
| When is provision complete? | Under P, the approved amount must reach the claimant's designated account. The credit date determines when provision occurred. A suitable bank statement or other reliable evidence can establish it later. An acknowledgement of the payment instruction leaves credit open. |
| What is returned? | The claimant receives the decision and actual provision result or precise remaining condition. Finance and treasury retain the corresponding evidence needed for their duties. |
| What requires resolution? | For a request outside P, explain the limit. If P settles how to respond to a request it excludes, follow that instruction. Explain any available route for a challenge. Seek another basis where needed and apply any instruction that covers the request. Refer a remaining policy question to the holder who can settle it. Conflicting assignment evidence, unclear approving authority or an unknown earlier payment effect goes to its competent resolver through ADM.6. Recover the earlier effect before a possible duplicate payment. |

Later an employee claims 200 units. The supplied assignment and receipt support eligibility, and adequate records establish no earlier reimbursement. The handler prepares the case, the finance approver approves it, and treasury performs payment. Evidence of the credit supports completion and the returned record.

#### ADM.5:5.2 - A variant outside the supplied policy

A contractor submits an otherwise identical receipt. P covers employees, and no contractor rule is supplied. The handler follows the instruction's outside-scope response and identifies the missing contractor-policy question to its competent source. The service owner cannot extend P by adding a contractor checkbox. If another applicable instruction already covers contractors, the request can use it.

### ADM.5:6 - Bias-Annotation

Designers tend to optimize the fields and handoffs they can see, while applicants bear repeated entry, waiting and inaccessible channels. Trace the recipient’s attempt to obtain the condition as well as the tasks performed by providers. Use evidence of repeated entry or inaccessible channels when examining the added burden.

The example assumes an explicit policy and identifiable decision makers. An informal service may use a short agreed instruction, but informality does not create missing authority. Where a question concerns the lawfulness or merits of the policy, obtain the applicable professional determination or policy decision.

### ADM.5:7 - Conformance Checklist

**Recognition.** The result is a reusable instruction for a bounded class. It connects entry and evidence to actual deciding and performing participants, a usable completion condition, the returned account and meaningful failure branches.

**Assurance for reliance.** For each promised variation, show how participants recover their next move from the instruction and support available at that point (§4.6). Account for differences in decisions, authority and support. One request can expose a missing handoff. A handler’s choices show what that handler recovered on that occasion. For independent performance across the class, establish how far the evidence extends to other assignments and conditions. A promise to deliver the service also depends on the applicable policy, authority and timely provider capacity.

### ADM.5:8 - Common Anti-Patterns and How to Avoid Them

A **form presented as a service** specifies inputs but leaves the decision and actual provision unassigned. Follow one request through to the recipient's usable condition to find a gap. Identify who is authorized and assigned to take each step or report the missing assignment. Check the other responses the terms require (§4.6).

**Design on every request** repeats the architecture inquiry despite an adequate instruction. Apply the existing instruction; reopen only the defective or changed condition.

**Every refusal becomes an escalation** sends settled cases to another decider. Retain the policy's ordinary response and challenge route; reserve exception resolution for the actual unresolved question.

### ADM.5:9 - Consequences

Handlers can begin ordinary cases with less improvisation, while specialists receive specific questions and providers receive actionable decisions. Applicants can distinguish a correction request, a reasoned refusal and unfinished provision.

Design can require obtaining missing policy, checking correspondence and establishing how completion will be observed. Add detail when it helps participants handle cases or establish what happened. The instruction's successful construction does not establish service effectiveness; that requires evidence from actual cases and participants.

### ADM.5:10 - Architectural Rationale

The reusable object is the handling instruction. Authority remains with the actual participants, and successful provision remains an effect of their work. Keeping these distinct lets the service reuse its design without treating a model, approval or record as the beneficiary's result.

Apply a settled rule directly. When a potentially duplicate payment has an uncertain effect, obtain the specific recovery result needed before repeating it.

### ADM.5:11 - SoTA-Echoing

The working question is how to make an administrative service repeatable while keeping institutional decisions and actual provision connected. The June laboratory and ADM source pack distinguish developing a service from using it. Part of this question is how the service supports the participant's intended work and what effort it requires from them. The laboratory material supplies reported situations; assess service effectiveness from its actual use.

[OPS.5 through OPS.6][OPS] explain how to determine admission and continuation when those questions are open during handling. The administrative instruction specifies its evidence, authority and promised result. [CMMN 1.1][CMMN], §§4.1–4.3, supplies a case-model alternative: work toward an outcome can use evolving information and discretionary planning. Its model does not supply the local eligibility policy, appoint the decider or establish real provision.

Use an adequate existing service instruction directly. A process diagram or case model is also sufficient when it lets participants identify and carry out the responses the terms require with the information and means available in time. Sections 4.2–4.6 become necessary where the representation omits those joins; no particular notation or CMMN conformance is required.

Reopen the affected design when policy, supported population, deciding authority, provider capability or a demonstrated handling failure changes it. A new form or software feature alone is not a new administrative result.

### ADM.5:12 - Relations

ADM.1 supplies the condition the service enables; ADM.2–ADM.3 supply participants and effective relations when those are unsettled. The handler uses ADM.7 for a needed claim check, ADM.8 for permission, ADM.9 for usable provision and ADM.10 for reconciliation. A genuine obstacle returns through ADM.6 to the source or authority able to resolve it.

[OPS.5 through OPS.6][OPS] help the handler determine which work may start or what a case needs next. [SYSE.26][SYSE] supplies the design of a supported interaction and its failure recovery when that engineering question is live. Neither return is a mandatory preliminary to using an adequate administrative instruction.

### ADM.5:End

## ADM.6 - Resolve an Administrative Exception

**Type:** Architectural

**Status:** Stable

### ADM.6:0 - Use this when

Use this pattern when a real obstacle prevents the applicable administrative instruction from producing its ordinary result: a needed fact is disputed, the rule does not cover the case, applicable rules or decisions conflict, authority is unresolved or provision has failed in a way the ordinary recovery cannot resolve.

The first useful move is to state the condition preventing the next action and identify its competent source or decision holder, or which responsibility is still missing. The result is a resolved condition and usable continuation, or a reasoned disposition with the applicable correction or challenge route. A request for resolution is an intermediate result when the answer is still unavailable.

Apply a sufficient existing rule or recovery instruction directly. An ordinary missing-field correction or a negative condition already settled by policy is not automatically an exception. A waiver or a change in permission requires the applicable authority. A factual finding requires evidence for the claim.

### ADM.6:1 - Problem frame

A handler is working on a particular request for an administrative condition. The relevant action, participant and intended time are known well enough to locate what is blocked. The handler may have a service instruction, prior decisions and evidence from the provider.

The obstacle belongs to a particular question. A missing identity result, an unresolved eligibility rule, an unavailable authorized decider and an unknown payment effect call for different work. They can occur in one case without becoming interchangeable reasons to “escalate”.

Resolution also has several possible stopping points. The handler may know whom to ask before the request is ready. A request is ready when the handler can put an answerable question to that source through a permitted channel and arrange for the answer to reach whoever needs it (§4.4). A person challenging a reply may need only its reference to request a review without learning whether a source record exists. Check that the authorized reviewer can trace the reply and recover its grounds in time even for a challenge at the end of the allowed period ([SIE.9 §4.1, step 8](https://fpf.tools/SIE.9:4.1)). The source’s answer may settle the condition. Actual provision, when required, remains with its authorized provider. The handler states which result is actually available.

### ADM.6:2 - Problem

An opaque refusal leaves the participant unable to correct the case. Repeated transfers between departments can move the request without moving the unresolved question. A handler may compensate by improvising a waiver, treating technical access as permission, or repeating a payment whose earlier effect remains unknown.

At the other extreme, every negative answer is sent to a discretionary decision maker. This delays cases whose governing rule already supplies the response and obscures the unresolved alternatives that do need judgment.

### ADM.6:3 - Forces

| Force | Tension |
| --- | --- |
| Continuity | The participant needs a next move, while some missing results require qualified work that the handler cannot perform. |
| Competence | Route the question to a source or authority able to supply the needed fact, interpretation, decision or provision. |
| Direct resolution | A matching rule or prior result may settle the question without a new choice. |
| Legitimate alternatives | A permitted alternative can restore use; convenience cannot create permission to bypass a restriction. |
| Accurate progress | A sent request, received decision and usable effect must remain distinguishable. |

### ADM.6:4 - Solution

#### ADM.6:4.1 - Recover the blocked action and the actual obstacle

State who needed to do what and when. If all you have is a refusal or failed attempt, match the handling steps and their prerequisites to the evidence for this request. Locate the step you cannot yet justify or complete and name the unmet or unresolved condition. Use the existing case facts; reopen ADM.1–ADM.3 only when the requested result, relevant relation or effective time is itself unclear.

Separate what is known from what is missing. See §5.2. A provider's failure message may establish that a login attempt failed while leaving institutional permission intact.

If the applicable rule already determines the response, apply it. A policy-defined refusal can finish that bounded inquiry and still expose the available correction or challenge route.

#### ADM.6:4.2 - Identify the needed resolution task

Locate the missing contribution before choosing a recipient.

| Actual obstacle | Needed contribution |
| --- | --- |
| A material claim is unsupported or disputed | Evidence or a competent check of that exact claim; ADM.7 helps specify it. |
| The rule's application or scope is unresolved | Interpretation from the source or authority competent to settle that question. |
| Rules, grants or decisions conflict for the same action, scope and time | A matching precedence rule or adequate resolving decision; ADM.8 keeps the permission question bounded. |
| A required authority is absent or unclear | A decision or assignment by the holder permitted to provide it, if the governing arrangement allows one. |
| Authorized provision failed or its effect is unknown | Investigation and recovery by the provider able to establish or change that effect; ADM.9 applies. |

Identify the receiving function, the contribution it can supply and the authority it needs. If nobody has been assigned that work, return the missing assignment to its competent holder or identify the unresolved responsibility.

#### ADM.6:4.3 - Reuse what already resolves the question

First apply a matching rule, adequate evidence or existing authorized decision within its conditions. Confirm the relevant subject, scope and time; a nearby case's answer may concern a different participant or action.

When more than one legitimate continuation remains, use the applicable decision method to select among them. [OPS.6][OPS] supplies the situated continuation: direct rule or recognition first, a real choice only when alternatives remain, and a bounded probe when the evidence it can provide about the action or its grounds justifies the work.

An authorized exception can permit a bounded action under its actual conditions. It does not make a failed factual claim true. Record or communicate the condition that was waived or varied separately from the evidence that remains absent or negative.

#### ADM.6:4.4 - Send an answerable question and preserve permitted work

Give the resolver the question, relevant facts, actual conflict or gap, intended use of the answer, and any time condition that changes its usefulness. Use existing evidence references and protect information according to the applicable rules. Avoid forwarding an entire personal file when a narrower account suffices.

State who needs the result and, if further work follows, who is responsible for it. Obtain a usable return arrangement through the existing service channel. Where delay matters, work back along each route from the result due. Allow time for each successive action and handover. For a reply needed on several routes, find when the reply can still serve them all. Where each route sets a deadline, respect the earliest, checking whether arrival at the limit counts. Check that the performers and resources can cover the work together. Check when the reply has to reach the participant, when a permitted fallback would have to start and what to reserve before either choice is due. Agree who will do what if the reply is late or never comes. Check what they will know in time to act. Secure the necessary reservations in time through those who can make them, or report which continuation remains uncertain. Sending alone establishes no commitment.

Independent work can continue when its own permissions and prerequisites hold. A spending-approval question can block booking while a permitted price inquiry proceeds. An unresolved earlier payment effect blocks a potentially duplicate payment, but may leave an evidence inquiry fully permitted.

#### ADM.6:4.5 - Apply the actual answer or issue the reasoned disposition

On return, check that the answer concerns this subject, action, scope and time. Apply a settled condition under the service instruction. Check that a new authorization is effective for the proposed use. If the service owes provision, the provider must perform it under those terms.

For a refusal, give the reasons due to this recipient within the applicable disclosure rules. Explain any available correction, alternative or challenge. Where reasons must be withheld, let the recipient identify the reply for any review and keep its grounds accessible in time to the authorized reviewer (§1). A competent refusal may be the correct case disposition while the requested condition remains unprovided. Do not report the beneficiary's service as supplied merely because the administrative inquiry ended.

If the answer or effect is still unavailable, preserve the specific uncertainty, the responsible next action and any applicable time or stop condition. The useful completed result may be an actionable resolution request, with the dependent provision still unfinished.

### ADM.6:5 - Archetypal Grounding

#### ADM.6:5.1 - A valid read grant and a failed identity route

A visiting researcher has an effective appointment and a valid archive read grant for 2 October. The supplied access policy additionally requires an accepted identity result for the person using the service. The portal's device credential succeeds, but its identity service cannot complete the required person check.

The handler establishes three facts: the grant is valid, the requested use is within it, and the person-check result is unavailable. The device result cannot answer the missing person question. The handler has no authority to remove that requirement.

The supplied support instruction permits the identity support officer to perform a qualified attended check through a protected channel. The handler sends that officer the specific failed attempt and needed identity question. This is a resolution request; the researcher does not yet have usable archive access.

The officer performs the prescribed check and returns an accepted result for this person and attempt. The archive provider then completes the authorized access setup. The researcher successfully opens the permitted archive material, supplying evidence of usable provision through ADM.9.

If the attended route is unavailable too, the handler reports the unavailable check and the existing support or challenge route. The valid grant is preserved; it does not supply missing identity evidence. A different service that does not depend on that check may proceed under its own conditions.

#### ADM.6:5.2 - A settled negative and a genuine alternative basis

Under the rule in ADM.3 §5.1 the October appointment does not cover the September request. Explain that result if the service requires it. A claim about a second appointment needs its own grounds. If the available evidence does not settle it, ask the issuing office to establish the decision, effective date and scope. If the decision cannot be recovered, keep that question open. A later record of an appointment effective in September would not itself make the appointment begin later.

### ADM.6:6 - Bias-Annotation

Handlers often classify a request from an unusual participant as invalid or assume that every exception deserves special permission. First establish which governing conditions hold, fail or remain unresolved.

A digital route can conceal barriers experienced by people who cannot use that channel. Use an available permitted support or redress route. If none is available for the failed channel, identify the missing route and the authority able to provide it, if known.

### ADM.6:7 - Conformance Checklist

**Recognition.** The handler can name the blocked action, obstacle, needed contribution and either the competent destination or the responsibility still unassigned or unclear. A settled result is applied; an unresolved question remains explicit.

**Assurance for reliance.** Trace the actual response back to its authority or evidence and, where further action follows, to its recipient and prerequisites. Verify that an alternative preserves the relevant conditions, that independent permitted work is not blocked by association, and that a request for resolution has not been reported as the received answer or completed provision.

### ADM.6:8 - Common Anti-Patterns and How to Avoid Them

**Escalation by forwarding** moves the case but supplies no question or capable recipient. Identify the missing contribution and who can return it.

**A negative answer treated as uncertainty** repeats a decision already supplied by the rule. Apply its ordinary response; investigate only a separately live alternative or challenge.

**An exception that rewrites the facts** describes absent evidence as a passed check. Keep the authorized variation and the unresolved or negative fact distinct.

### ADM.6:9 - Consequences

Participants receive an intelligible next action instead of an unexplained transfer. Handlers can use existing rules and answers more quickly while reserving specialist attention for unresolved questions.

Some cases remain blocked because the competent contribution is unavailable. Making that condition explicit is useful, but it does not provide the requested service. Evidence from actual handling is needed to establish whether resolution reduces delay or displaced effort.

### ADM.6:10 - Architectural Rationale

Identify the unresolved question on which the case depends. Use the evidence, rules and authority already available to settle it. If another contribution is needed, direct that question to its competent source or holder. Distinguishing the answer from its later execution preserves accountability when several participants contribute to the same service.

### ADM.6:11 - SoTA-Echoing

The working question is how to restore legitimate continuation when ordinary administrative handling cannot supply its result. The May and June laboratories expose opaque refusal, specialist judgment and execution gaps. [OPS.6][OPS] explains how to use a direct rule, recognize a settled case or choose a continuation when the instruction leaves that choice open.

[NIST SP 800-63-4][NIST]'s redress treatment supplies a bounded comparison for digital-identity failures: accessible issue handling, review, correction and human support. It does not determine a local appointment or entitlement. In §§4.2 and 5.1, use the qualified identity result within that scope. The service applies its own eligibility rule and permission.

[CMMN 1.1][CMMN] provides an alternative for adaptive case planning. Its information and discretionary-work constructs can carry the handling arrangement, but do not by themselves settle institutional authority. Use an adequate ordinary instruction directly when it already resolves the condition.

Reopen the affected instruction when repeated exceptions reveal a missing ordinary branch, an unavailable competent provider or a changed governing rule. Repetition alone does not justify waiving the condition.

### ADM.6:12 - Relations

ADM.1–ADM.3 establish the needed condition and relevant effective relations when those are unclear. ADM.7 specifies the needed factual check; ADM.8 resolves permission within the applicable rule. The handler uses the returned result in continuing the case, while the authorized provider performs provision under ADM.9. ADM.10 supplies reconciliation when an obligation or recorded effect remains disputed.

ADM.5 is used when the recurring instruction itself needs repair. [OPS.6][OPS] helps the authorized handler determine how this case can continue.

### ADM.6:End

## ADM.7 - Check the Claim Needed for This Administrative Decision

**Type:** Architectural

**Status:** Stable

### ADM.7:0 - Use this when

Use this pattern when an administrative action depends on a particular claim and the handler needs to establish whether available evidence adequately supports that claim for this use. Examples include an effective assignment, an expense's eligibility, the identity of the person requesting access or the effect of an earlier payment.

State the claim and how the recipient will use the answer. The first useful result is a supported positive or negative answer, or a specific gap in the evidence or competent check. Reuse a sufficient existing result within its conditions.

Do not run an additional check merely because a form has a field for it. A settled decision whose applicable rule requires no further check can use its established basis. This pattern applies an existing qualified check to a case; redesigning a control or inventing a specialist test is a separate task.

### ADM.7:1 - Problem frame

A handler, decision holder or provider is about to rely on a claim. The claim concerns an identified participant, event, relation, amount or condition at a relevant time. The governing service rule supplies the criterion where one is needed.

A check can establish different things: that a document came from its stated issuer, that a receipt concerns this expense, that a condition holds under a policy, or that a provider effect occurred. A successful check of one thing cannot silently answer another. An authentic assignment record can describe a future appointment; a successful credential operation can leave the person's eligibility unestablished.

The handler specifies and uses the needed result. Use an appropriate procedure or a source with grounds for the claim. A professional judgement comes from a suitably qualified contributor. Administrative responsibility for the case does not confer every specialist competence.

### ADM.7:2 - Problem

Administrative checks often follow available documents instead of the decision. Staff confirm that a file exists, a signature is valid or an automated service returned green, then treat that observation as proof of entitlement or completion.

Repeating all checks can also be harmful. It imposes burden without improving the answer, particularly when an adequate result already exists or when the checked fact adds nothing to the required conclusion or decision. Meanwhile, a consequential missing claim can remain hidden behind several successful but irrelevant checks.

### ADM.7:3 - Forces

| Force | Tension |
| --- | --- |
| Claim precision | A broad label such as “verified” is convenient but conceals what was actually established. |
| Proportionate effort | A wrong answer can matter greatly, while unnecessary checking delays legitimate work and collects avoidable information. |
| Reuse | A prior result may remain adequate, or may concern a different subject, rule, condition or time. |
| Competence | A general evidence account can expose a gap without supplying the qualified domain test. |
| Distinct outcomes | False, unsupported, inapplicable and unavailable can require different next actions. |

### ADM.7:4 - Solution

#### ADM.7:4.1 - State the claim and receiving action

Take the requested finding or proposed action back to the condition in the applicable rule or instruction. Specify what needs to be true, for whom or what, under which relevant rule and time, and what the recipient needs the answer for. Separate parts of a claim when their grounds, supported conclusions or resulting actions differ.

Consider the consequences of a mistaken positive or negative answer for this use. That consequence helps identify the applicable evidence requirement and any needed specialist contribution; it does not authorize the handler to invent a numerical confidence threshold.

For example, proving that a claimant has an effective assignment does not prove that a particular expense falls under it. Checking the expense's category does not establish that it has not already been reimbursed. Select the claims needed for the requested finding, action or prescribed check.

#### ADM.7:4.2 - Match available evidence to the claim

Use an applicable existing result when it suffices. Carry out any prescribed check. Before commissioning an additional one, establish what evidence is missing. Identify the actual subject, source, criterion, relevant time and stated limitations. Establish enough correspondence to know that the result concerns the participant, expense, grant or provider attempt at issue. To rule out an effect, establish which attempts or routes could have produced it and whether the evidence excludes it across them. If you will rely on its continued absence, check what could still take effect before, alongside or after the proposed action, for as long as a later effect could matter (§5.1, ADM.10 §4.4).

Distinguish the source's identity from the truth of its content. A signed record can support an origin claim while leaving scope, effective date or substantive correctness disputed. [FPF A.10][A10] supplies source recovery and bounded reliance when that account needs to remain inspectable; it does not perform the domain check.

Use ADM.3 for a live effective-time question and ADM.4 when participant accounts or cross-source identity prevent the match. Do not build a larger evidence record when the ordinary source and its conditions already answer the question.

#### ADM.7:4.3 - Reuse the result or perform the needed competent check

Reuse a result when its subject and criterion match the question and the conditions on which the conclusion depends still hold. Name the specific change that would defeat reuse: a different person, a revised policy, a revoked grant, an altered subject or a later time outside the result's scope.

When evidence is insufficient, select a qualified procedure or competent source that can answer the remaining question. A records custodian may recover a decision; the authorized specialist may interpret a rule; the payment provider may establish an attempt's effect. A new generic document request cannot replace any of these.

If a domain method is missing, return that method gap through ADM.6. When the task includes a separate assurance claim, [FPF B.3][B3] supplies the argument about that exact claim and use. Consequence alone does not require constructing such an assurance claim.

#### ADM.7:4.4 - Preserve each action-changing outcome

Return the substantive result in ordinary language and retain distinctions the receiving question or action needs.

| Outcome | Meaning and continuation |
| --- | --- |
| The claim is supported for the stated use | The handler or competent decision holder may use the result under the applicable rule; the check itself does not grant permission or perform provision. |
| Evidence supports the negative condition | Apply the service rule's response to that established negative result. |
| The evidence is insufficient or conflicting | Report what remains uncertain. Use any directly obtainable evidence or seek the specific competent contribution that would resolve it. |
| The chosen check is inapplicable | Choose the check that actually answers the claim, or return the missing method; an irrelevant test supplies no positive or negative answer. |
| The check cannot currently be performed | Use an adequate existing result or alternative if the governing procedure allows it; otherwise report the unavailable check and dependent action. |

An unavailable mechanism is a fact about checking, not a negative answer about the claimant. A policy may prescribe refusal or deferral when evidence is missing, but that disposition still differs from proof that the claim is false.

#### ADM.7:4.5 - Bind the result to the actual use

Return the claim, its answer, the material basis and any limitation on that answer or its use. Add enough identity and timing to prevent substitution between check and use. If a payment instruction can change after approval, verify that the provider receives the approved amount and destination under the applicable procedure.

An observation that a condition held at one time does not by itself establish that it still holds when the result is used. [SYSE.28][SYSE] supplies the engineering question of where a check or enforcement mechanism must act when later changes can defeat it. Use an adequate existing control directly in a case; do not redesign its placement merely because a request arrived.

Return the finding to its recipient. If a case decision follows, apply the governing rule under the authority it requires. Keep that decision and subsequent performance separate from the check. Reopen only a result affected by a material changed condition.

### ADM.7:5 - Archetypal Grounding

#### ADM.7:5.1 - An eligible expense, with one missing answer

Use the reimbursement policy P from ADM.5. Elena claims 200 units for travel on 10 September. P requires an effective relevant assignment, a receipt corresponding to an eligible business-travel expense, and no earlier reimbursement of the same expense. In this constructed case, P accepts the assigned manager's confirmation of business purpose.

The existing appointment decision covers Elena and the trip date. The handler reuses that temporal result. The receipt identifies Elena's actual journey and amount; the accepted manager confirmation supplies its business purpose. Those results support the corresponding eligibility claims without another appointment inquiry or purpose interview.

The payment log contains an earlier instruction for the same expense, but its effect is unknown. The missing claim is now precise: was that expense already reimbursed by this attempt? A bank or payment-provider effect inquiry can answer it. Another receipt upload cannot.

The provider confirms that the attempt failed before any credit. That answers the question about this attempt so far. The handler also checks for reimbursement by any other route the policy covers. Suppose the records establish none. Before authorizing a new payment, the finance approver establishes that no earlier instruction can still pay for this expense ([ADM.10 §4.4](https://fpf.tools/ADM.10:4.4)). The provider performs the authorized payment.

If the earlier effect remains unknown, the handler preserves that uncertainty. A potentially duplicate payment waits for recovery under ADM.9–ADM.10.

#### ADM.7:5.2 - The wrong test and an unavailable test

An archive requires an accepted person-identity result and a valid read grant. A device credential succeeds. That observation supports the device operation it actually checked; the handler cannot use it as the required person result or read grant.

If the person checker is unavailable, report the unavailable person check. The existing approved alternative may supply a qualified person check through ADM.6. If the person check instead establishes that the person is different from the grant beneficiary, that is a substantive negative correspondence result, and the applicable service rule supplies the response.

These cases require different next actions despite each sometimes being displayed as “verification failed”.

### ADM.7:6 - Bias-Annotation

Available data and automated scores can dominate the question even when they concern convenient proxies. Start with the actual claim and inspect what the selected check can establish.

The pattern assumes access to applicable criteria and qualified sources. It cannot infer those from institutional prestige, a familiar interface or an applicant's ability to produce more documents. Follow the applicable information rules. Obtain what a prescribed check requires (§4.2). Otherwise collect further information only to resolve a consequential gap in the claim or its use.

### ADM.7:7 - Conformance Checklist

**Recognition.** Trace the claim from its intended use and criterion to the subject the evidence actually covers and the outcome it supports. Identify the scope for reuse.

**Assurance for reliance.** Examine the actual source and check for this claim. For a change of subject or time, check whether the same evidence still supports the claim. If the check is unavailable, derive the response from the rule for missing evidence. Identify any fact or decision it leaves open. Carry out prescribed checks. Use the qualified domain procedure for consequential correctness; a well-filled evidence table alone cannot establish it.

### ADM.7:8 - Common Anti-Patterns and How to Avoid Them

**Green means eligible** substitutes a successful technical operation for the required institutional claim. State the property actually checked and recover the missing result.

**Unknown means false** turns unavailable evidence into an accusation or an incorrect case account. Preserve uncertainty while applying the policy's actual response to missing evidence.

**Check everything again** ignores adequate existing results. Perform any required repeat. Otherwise reuse an adequate result while its grounds still hold for this use.

### ADM.7:9 - Consequences

The handler can reduce irrelevant requests and direct missing-evidence work to the source that can answer it. Decisions receive more precise inputs, and a refusal can distinguish a failed condition from an unavailable check.

This may expose a previously hidden method or evidence gap. Identifying the gap does not establish the claim; it helps prevent unsupported permission, denial or duplicate action. Actual service observations are needed to establish the effect on errors and participant burden.

### ADM.7:10 - Architectural Rationale

The organizing relation is between one claim, its evidence and its receiving use. That relation allows a source result to be reused where it remains adequate and limited where it does not. Institutional decisions and provider actions retain their own conditions instead of being collapsed into a generic “verified” status.

### ADM.7:11 - SoTA-Echoing

The working question is how to check the administrative claim that matters to a particular decision without replacing it by an available proxy. The May laboratory's control-purpose problem supplies the domain failure. [FPF A.10][A10], especially §§4.1–4.2 and 4.5–4.6, supplies source and bounded-use recovery; [FPF B.3][B3] addresses a separate assurance question when one is required.

For a result reused before an administrative action, apply the reuse, outcome and change-before-use instructions in [SYSE.28][SYSE]. A generic checklist is an alternative: it suffices when its items already match the case claims and preserve consequential outcomes. It fails when one “pass/fail” field hides an inapplicable or unavailable check, which motivates §§4.1 and 4.4.

[NIST SP 800-63-4][NIST]'s separation of digital-identity functions supports the bounded identity example. It does not supply an expense rule or a universal permission test. The constructed cases illustrate the distinct grounds for those results. Estimating checking accuracy requires observations of checks with known outcomes.

Reopen a result when its relevant subject, rule, evidence or use changes. Reopen the reusable checking design when actual failures show that the test cannot answer the claimed question or cannot protect the interval before reliance.

### ADM.7:12 - Relations

ADM.2–ADM.4 supply participant, relation, time and account correspondence when needed. When a permission or case decision needs the finding, return it to the responsible decision holder; ADM.8 governs the permission question, and ADM.9 governs provision. An unavailable competent check returns through ADM.6.

ADM.10 uses effect evidence to reconcile an obligation and performance. [FPF A.10][A10] retains the source-to-use account; [FPF B.3][B3] addresses an actual assurance claim; [SYSE.28][SYSE] designs or repairs a check's placement when that separate question is live.

### ADM.7:End

## ADM.8 - Establish and Exercise the Required Permission for an Administrative Action

**Type:** Architectural

**Status:** Stable

### ADM.8:0 - Use this when

Use this pattern when an intended administrative action needs a permission and the performer must establish the applicable grant, its conditions or a material conflict before acting. Examples include approving expenditure, booking a journey, reading an archive or instructing a payment.

Start with the actual performer and intended action, including the resource, extent and time that matter. The first useful result is the applicable permission and its conditions, an established lack of the required permission, or the precise unresolved authority question. When the current work includes performance, the performer then acts within the established bounds.

Use an adequate standing grant directly. Technical ability, an appointment or an absence of known prohibition can be relevant inputs; each supplies only the condition it actually establishes.

### ADM.8:1 - Problem frame

A participant proposes an action for which the applicable institutional arrangement requires authority. The beneficiary of a grant may perform the action or may act through another participant whose own authority must be established. Approval of expenditure, delegation to an agent, access to a technical system and actual performance can therefore concern different actions.

The permission question is bounded. Permission to ask for a quote may already exist while permission to incur expenditure is still missing. Permission to read a collection does not necessarily cover downloading or disclosing it.

The local policy, agreement or competent decision supplies the substantive grant and conflict rules. Apply those rules and decisions to the participants, action and time in the case.

### ADM.8:2 - Problem

Administrative handling often treats all successful preparatory steps as “approval”. A directory entry, supervisor endorsement or enabled button is then used as if it granted the intended action. Conversely, staff repeatedly seek approval already supplied by a standing grant.

Conflicts create a further error. A handler may assume that a permit overrides a prohibition, or ask another decider despite an applicable precedence rule already settling the case. Both responses lose the actual authority and scope of the decision.

### ADM.8:3 - Forces

| Force | Tension |
| --- | --- |
| Usable authority | A performer needs an actionable answer, while broad labels conceal resource, purpose, amount and time limits. |
| Reuse | Standing grants reduce repeated decisions, but a changed action must still fit the grant and its conditions must still hold. |
| Conflict | An applicable rule can settle incompatible conclusions; unresolved cases require a competent result. |
| Technical enforcement | A mechanism can block or enable an action without constituting institutional permission. |
| Performance | Permission supports an action but does not establish that the action occurred or its promised result was supplied. |

### ADM.8:4 - Solution

#### ADM.8:4.1 - Name the action and actual participants

Specify who intends to do what, to which resource or recipient, for what relevant purpose, extent and time. Identify whose grant is being used and whether the performer acts for another participant. Add a delegation question only when the action depends on one.

Separate neighboring actions when their permission conditions differ. The manager may be authorized to approve the travel expense while the handler is authorized to prepare the claim and book after approval. Check the handler’s own authority if the handler is to approve the expense.

Use ADM.2 for an unclear participant or relation and ADM.3 for uncertain effectivity. Use already adequate results without rebuilding the organizational account.

#### ADM.8:4.2 - Recover the required positive basis and conditions

Identify the applicable grant or rule-derived permission and its source. Use an existing adequate basis, or seek any missing authorization from its holder. Match the performer, beneficiary, action, resource, extent and effective conditions to the proposed exercise. Check a relevant revocation, suspension or unmet prerequisite when it can alter this use.

Establish separately any eligibility condition required by the grant. A valid appointment can meet an appointment condition while leaving the required read grant absent. A technical credential can support authentication without supplying spending authority.

If the governing arrangement requires a positive grant, a non-prohibition finding alone is insufficient. If the rule itself permits the action under specified conditions, apply that rule; do not manufacture a separate approval requirement.

#### ADM.8:4.3 - Resolve only the conflict that actually applies

Determine whether the apparently competing conclusions concern the same exercise, considering the rules for the beneficiary, performer, action, scope and time. A download restriction may leave a permitted read untouched. A restriction from 09:00 to 11:00 does not by itself govern an action at noon.

For an actual conflict, follow [FPF A.2.8.PER][PER]'s distinction. First apply a matching current precedence rule when it selects the applicable conclusion. Otherwise reuse an adequate authorized resolving decision for this scope and time. For a remaining conflict, identify the question for the authority competent to resolve it.

The title of an office, the presence of two records or the handler's preferred outcome alone supplies no precedence. Preserve the unresolved condition if the authorized answer is unavailable. An authorized variation does not retroactively make a failed factual prerequisite true.

#### ADM.8:4.4 - Return the bounded permission result

State which action by which performer is permitted, under which conditions and limits, or why the required basis is absent or unresolved. Include the relevant source or decision reference where the recipient needs it to rely on the result.

Apply the ordinary service response to an established negative condition. When the recipient asks about one named basis, its terms may settle the inquiry. When deciding whether the intended action is permitted, consider other applicable grants or rules, including ones the requester did not name. Before ruling out every basis, check which rules and issuing authorities can cover this action. Establish that the evidence covers every route, or find a restriction that excludes all of them. A missing grant, conflicting evidence and a settled prohibition need not receive the same response.

Keep a request for permission separate from the received grant. Use ADM.6 to obtain a missing competent answer or resolve an unavailable authority arrangement. Report the unresolved authority when nobody can supply the needed decision.

#### ADM.8:4.5 - Exercise within the established bounds

If the present task is only to answer the permission question, stop with that answer and its conditions. When the task includes the action, the authorized performer carries it out under those conditions and obtains the evidence of actual performance needed by its consumer. To establish that a grant was exercised, match the work to the permitted action and scope. Check who performed it and in what capacity, whether they qualified under the grant and when the rule required it to be in force. Check those occasions, including the whole interval where continuing permission is required. For joint exercise, establish which contributions count together and how each performer qualifies for their part. A participant providing technical support may need permission to assist without being entitled to exercise the right. If the rule requires several grants, check them all for this exercise. To establish non-use, cover every way the grant could have been exercised during the relevant period, including through authorised representatives (A.2.8.PER §4.5).

For a one-use grant or shared limit, secure the amount needed against competing uses when committing. Check this reservation and the grant at execution. The unreserved balance can then be zero. For delay consider expiration, revocation, changed amount, resource, purpose or performer. A permission for one date does not extend because provision was late. A different permitted action may proceed while a separate grant remains pending.

Establish what the institutional rule permits. If technical enforcement matters, establish what the mechanism permits or prevents in practice. A successful operation supplies evidence about the operation and effect it actually achieved. Use ADM.9 when the beneficiary's promised condition still needs to be provided or established; use ADM.10 when performance and records disagree.

### ADM.8:5 - Archetypal Grounding

#### ADM.8:5.1 - A quote and a booking have different prerequisites

A travel handler is permitted by the supplied service policy to request nonbinding prices. The same policy permits booking only after a named budget holder authorizes the expenditure. A traveller supplies a destination and date, but the budget authorization is pending.

The intended first action is a nonbinding price inquiry. The standing permission covers the handler, inquiry and relevant provider; the stipulated other conditions hold. The handler can obtain a quote now. That action does not create the budget holder's approval or commit the organization to the booking.

After the budget holder authorizes a specified booking up to 300 units for the named trip, the handler receives a 280-unit offer within those conditions. The existing booking instruction and grant permit the handler to book it. An otherwise similar 340-unit offer is outside the supplied amount condition and needs its applicable response or a new competent decision.

The budget holder's decision, handler's booking action and traveller's usable travel arrangements remain separately recoverable.

#### ADM.8:5.2 - A grant, a temporary restriction and an unresolved variant

A researcher has a valid read grant for collection R on 2 October. A security instruction restricts that same read action from 09:00 to 11:00. The supplied policy explicitly gives this temporary security restriction precedence during that interval. At 09:30 the handler applies that rule: the read action is restricted, and no additional discretionary decision is needed.

At noon the temporary restriction no longer covers the requested action. Suppose the grant and all its other conditions still hold and no other applicable restriction is present. The researcher can exercise the read permission. The earlier conflict does not create an all-day ban.

Now change the case: both conclusions apply at 09:30, but no matching precedence rule or adequate resolving decision is available. The handler returns the conflict to the authorized security/access decision maker and preserves the unresolved permission question. The handler can establish whether the read took place while its authorization remains unresolved.

#### ADM.8:5.3 - Permission survives a provider failure within its conditions

For a permitted read at noon, the portal fails to open collection R. The grant is still valid. The provider investigates the failed use under ADM.9, using any permitted existing recovery route.

The provider may not silently give download access when the grant covers reading only. If recovery is delayed beyond the grant's effective day, the permission question reopens for the later use. Repairing software neither broadens the action nor extends its time.

### ADM.8:6 - Bias-Annotation

Organizational status, familiarity and a powerful interface can be mistaken for authority. Match the grant to the intended action, performer, scope and time.

A permission account can also become needlessly restrictive by carrying every neighboring action's prerequisites into the present one. Keep the bounded action visible, including ordinary permitted inquiry and correction.

### ADM.8:7 - Conformance Checklist

**Recognition.** The result identifies the action, performer, positive basis where required, material conditions and any applicable conflict. It distinguishes the grant, its exercise and a non-prohibition finding.

**Assurance for reliance.** Compare the actual grant and rule to a changed amount, action or time that could alter the answer. For a conflict, establish the overlap. Apply a rule or authorized result that settles it, or identify the unresolved question for its competent holder. For performance, obtain evidence of what the performer actually did; a permission record alone cannot supply that evidence.

### ADM.8:8 - Common Anti-Patterns and How to Avoid Them

**The button grants authority** treats technical capability as institutional permission. Recover the rule or grant required for the action.

**Approval everywhere** repeats a standing authorization or blocks inquiry behind an unrelated spending prerequisite. Match the condition to the particular action.

**Permit always wins** invents conflict precedence. Apply the actual matching rule or adequate resolving decision; return only the unresolved question.

**A repair enlarges the grant** supplies an excluded action or later use as a convenient workaround. Recover permission for the changed action before relying on it.

### ADM.8:9 - Consequences

The performer can use established authority without needless reapproval, while material limits remain explicit. Handlers can give a precise response to absent permission and keep technical repair separate from institutional decision.

This requires access to the operative grant and conflict rules. Some actions remain unresolved when those sources or decisions are unavailable. An intelligible permission account improves the basis for action; it does not prove that the later provision succeeded.

### ADM.8:10 - Architectural Rationale

A permission is a relation under particular conditions, its exercise is an action, and the provider's usable result may be a further effect. Preserving those distinctions lets the handler reuse a grant, identify a real conflict and repair a failed provision without accidentally changing institutional authority.

### ADM.8:11 - SoTA-Echoing

The working question is how to make an administrative action legitimate and executable without confusing grant, eligibility, enforcement and performance. Use the [FPF A.2.8.PER][PER] grant, exercise, non-prohibition and conflict distinctions, especially §4.6. The laboratories supply the administrative cases in which device permission, institutional conditions and usable access diverge.

[OASIS XACML 3.0][XACML], terminology and §7.2, supplies a comparison between policy information, decisions and enforcement. The base policy enforcement point (PEP) leaves its response to `NotApplicable` and `Indeterminate` undefined; deny-biased and permit-biased PEPs specify different responses. An administrative service obtains its response and authority from the applicable institutional rule. In §§4.2–4.5, establish what the applicable rule permits. Where technical enforcement matters, compare that permission with the response the mechanism actually implements. A term for a technical enforcement operation does not define the parties’ legal duties.

Use a standing rule directly when its conditions settle the action. A universal approval workflow adds cost and can misclassify independent actions; an allow/deny interface alone can conceal the missing institutional basis. The examples apply these distinctions under their supplied rules. A question about the lawfulness of a real arrangement requires the relevant legal basis.

Reopen the affected permission when its beneficiary, action, scope, rule or effective conditions change. Changes to a technical implementation require reconsidering permission only where they change those conditions or the action being performed.

### ADM.8:12 - Relations

ADM.2–ADM.3 establish the relevant participants and effective relations; ADM.7 checks a needed claim without granting permission. ADM.6 supplies a competent return for an unresolved question. When action is required, its authorized performer acts within the applicable permission, and ADM.9 establishes the promised usable condition when provision is the next task.

[FPF A.2.8.PER][PER] governs the grant/exercise/non-prohibition distinction. [OPS.6][OPS] supplies situated continuation when a legitimate next action still needs to be selected.

### ADM.8:End

## ADM.9 - Provide a Usable Administrative Result

**Type:** Architectural

**Status:** Stable

### ADM.9:0 - Use this when

Use this pattern when a participant needs an authorized administrative condition to become usable, or when an approval or completion message does not establish that the promised result is available. Typical cases are access that still fails, accommodation that cannot be occupied or a payment instruction whose effect is unknown.

Start with what the recipient must be able to do and the provider action expected to make that possible. The first useful result is the promised usable condition with adequate evidence, or the part supplied, any unresolved condition or effect, and the next action that is warranted.

Use an adequate existing provision and recovery instruction directly. A request only for a permission answer can finish under ADM.8; a service whose promised result is a booking can finish with a usable booking. Judge completion against what the service promised.

### ADM.9:1 - Problem frame

A beneficiary, relevant permission and intended administrative condition are known sufficiently to act, or the outstanding prerequisite is explicit. Identify the provider’s assignment and its ability to perform the needed action, or the gap that prevents provision. The handler connects that provider's work to the condition the participant will use.

Several results may occur on the way: a request is accepted, a decision is issued, work is scheduled, a provider acts and an effect becomes usable. Each may be valuable for its own purpose. The handler must determine which one satisfies the particular service promise.

Provision can be synchronous and simple. A participant may immediately receive the required document through an authorized channel. Delayed or externally effected provision may instead require enough attempt identity and observation to recover a failure without duplicating work.

### ADM.9:2 - Problem

A service reports completion when its internal task ends. The recipient then discovers that access still fails, the reservation is unusable or funds have not been confirmed. The unresolved work moves to the recipient, while the service's record appears successful.

A blind retry can make matters worse. An unobserved payment may already have occurred; an interrupted account change may be partly applied. Repeating the instruction without knowing its effect can produce duplication or contradictory conditions.

### ADM.9:3 - Forces

| Force | Tension |
| --- | --- |
| Recipient use | The beneficiary needs a practical condition, while provider systems expose intermediate activity more readily. |
| Permission | The authorized action may be clear even when provision fails; a workaround may change its scope. |
| Recovery | Fast retries can help reversible operations but can duplicate uncertain external effects. |
| Evidence | Adequate confirmation should support the promised use without unnecessary work for the recipient. |
| Continuity | A partial or unknown result needs enough information to decide whether the work can continue, must wait or should stop. |

### ADM.9:4 - Solution

*Who needs to be able to do what, when and under whose authority? → Who can provide it? → What would show that this recipient can use it? → What has the first attempt done, and what could it still do? → Which recovery is permitted? → What can the recipient use now?*

#### ADM.9:4.1 - Recover the promised usable condition

Name the recipient, condition, relevant time and intended use. From the service terms, authorizations and assignments, establish what each provider is allowed to do and what they have undertaken or are bound to supply. Identify anything still missing. If the intended use exceeds that provision, report the gap and seek any further arrangement needed (§4.2). Use ADM.1 or ADM.8 only for an actual unresolved framing or permission question.

What would the recipient be able to do once the provider had kept the promise? Work back to the condition that makes that possible. The promise may end with a right the recipient can exercise later. Establish when and how they can exercise it. Where the provider owes the use itself, follow the work through to that use (§5.1).

State any prerequisite whose absence still prevents provision. An approved service plan does not establish that a provider has been assigned or can deliver it.

#### ADM.9:4.2 - Give the capable provider an executable request

Use a supported channel and instruction if one is available. If the handoff is missing, identify the provider or arrangement needed to make the request executable. Supply the authorized action, actual recipient, relevant resource or destination, effective conditions and information needed to perform it. Preserve sensitive information through the applicable protected mechanism.

For a simple immediate action, the ordinary request and result may suffice. When delay, cancellation or uncertain external effects matter, preserve an identifier and evidence that allow the provider and handler to recover the same attempt.

Find who can establish or repair the effect. A support link is useful here when it reaches a capable provider. If the responsible provider cannot settle the question with the available evidence or authority, use ADM.6 to obtain the missing contribution or identify the gap.

#### ADM.9:4.3 - Establish the effect needed for this use

If provision remains due, the provider performs it under the applicable authorization. To establish the promised effect, the handler uses evidence such as a recipient's successful use, a qualified provider confirmation or another observation accepted by the applicable arrangement.

If provision went to the wrong destination, recover the intended recipient, subject and authority independently of the disputed address. Confirm the corrected effect for that recipient. Separately, trace the original delivery or assignment to the other destination. Check what became available there, for how long and, when relevant, whether there is evidence of actual use. Route any remaining consequence to the party able to contain or reverse it. Correcting the address can leave the earlier effect in force.

Match the evidence to this beneficiary, resource, amount, configuration and time. Could the observation be the same while the promised use failed? Trace what the recipient would still have to do after the observed step. Check where that could fail for this recipient. From the service rules and the evidence for this delivery, work out whether any of those failures is still possible. Where it matters, seek evidence that distinguishes the possibilities, varying the relevant circumstance in a permitted check if needed. To establish an actual use, look for evidence of that use. If you tested only part of the promise, establish what warrants extending the conclusion to the rest (§5.1).

Keep the result proportionate. An ordinary confirmed delivery need not provoke a new independent test unless the promise or actual uncertainty requires it. Could the provider have issued “instruction accepted” without producing the effect? If so, that response alone cannot establish the effect.

#### ADM.9:4.4 - Distinguish failure, partial effect and unknown effect

Locate what actually happened before choosing recovery.

| Observed situation | Next provision question |
| --- | --- |
| The attempt ended without effect and can no longer take effect | If the cause is known, can the provider correct it and retry under the existing authorization and recovery instruction? |
| The instruction is still being executed | Which part can it still supply? Keep that part clear of competing instructions. |
| Part of the effect occurred | What remains needed, what must be preserved, and would another action duplicate or contradict an effect already obtained or still possible? |
| The effect may have occurred or still occur but cannot yet be established | How can the provider recover the earlier attempt's actual state before a potentially duplicate action? |
| The promised condition is usable | Does the available evidence support the requested completion statement within its scope? |

A failed response channel does not prove that the provider action failed. Look up or investigate the same attempt when possible. If the provider cannot establish its present and possible later effects, preserve that uncertainty and restrict the dependent repeat action according to the applicable recovery rule. Compare what the first attempt could have supplied or could still supply with what was promised. For each proposed follow-up, check the combined effect under every remaining possibility. Keep only steps that respect the terms throughout, or report what prevents completion (§5.2).

For a payment, ADM.10 connects the recovered effect to the obligation and records. If data or software must be restored, use the appropriate engineering recovery procedure.

#### ADM.9:4.5 - Recover a permitted path and return the actual result

Apply an adequate existing recovery instruction or permitted alternative. Check separately whether it supplies the promised use and whether the grant covers what the alternative would enable (§5.1).

If the action, amount, recipient, resource or effective time changes materially, check whether the existing grant covers the proposed use. Use ADM.8 for any permission question that remains open. An expired grant cannot be extended by treating the later use as completion of an earlier support ticket.

Return the usable result and relevant limitations, or the remaining condition, competent next action and applicable time or stop condition. Distinguish successful provision, a partial usable result and an unresolved effect. Ending an investigation with a reasoned refusal is a possible case disposition, but it does not mean the requested condition was supplied.

Use [SYSE.26][SYSE] when the supported interaction or failure recovery itself needs design. For a single failed request, use an adequate existing recovery path if one is available. Otherwise identify the missing recovery capability.

### ADM.9:5 - Archetypal Grounding

#### ADM.9:5.1 - The read grant is valid and the service still fails

A researcher has an effective appointment, an accepted identity result and a valid grant to read document D from archive R on 2 October. The provider has been assigned to supply that access. These prerequisites are stipulated as adequate for the example.

By §4.1 the promise is that the researcher can retrieve D on 2 October. An administrator installs the expected access rule and marks the request complete. Even a successful test under the administrator’s own account would not establish that the researcher could retrieve D. The researcher attempts to open D under their actual account and receives an access error. The installation succeeded and the promised use failed. Compare a service that promises a usable reservation for later accommodation. There the handler can establish completion before the guest occupies the room.

The existing support instruction lets the archive provider inspect the account/resource mapping for that attempt. The provider finds that the rule was associated with a different account identifier. It corrects the mapping under its authority. By §4.3 the provider still has to check whether the first mapping exposed D to another account and refer any incident to the responsible party. The researcher then opens D through the permitted channel, and the evidence supports completion for the named document and time.

If the service promise instead covered a larger collection, this single opening would need the applicable additional evidence of that scope.

By §4.5, if the ordinary channel remains unavailable, a supplied authorized attended-reading route may provide the same permitted use. A downloadable copy is not a substitute when the grant excludes downloading. If the usable access cannot be supplied until 4 October, the grant for 2 October does not cover that later use. The permission question reopens.

#### ADM.9:5.2 - A payment response disappeared

Treasury is authorized to transfer 400 units to a specified recipient. The payment provider receives an instruction, but the response connection fails. The available observation is “the response was lost”; it does not establish whether funds were credited.

The handler preserves the original attempt reference and requests its effect through the provider's authorized inquiry channel. The provider confirms credit to the intended account. Under the supplied payment terms, that evidence establishes the promised effect; no second payment is needed.

If the provider instead confirms that the attempt ended without credit and can no longer take effect, treasury can use its applicable authorized retry instruction. If the effect remains unknown, the handler reports that uncertainty and who can investigate it. Suppose credit in full and no credit are both possible. By [ADM.10 §4.4](https://fpf.tools/ADM.10:4.4), even a partial repeat could overpay in the first case, while withholding all 400 could leave the whole obligation unpaid in the second. The failed connection alone cannot tell treasury which course to take.

### ADM.9:6 - Bias-Annotation

Provider dashboards favor events inside the provider's control. Recipients may experience a failure after every internal task has succeeded. Observe the condition relevant to the recipient's use without assuming that one person's feedback represents every user or future attempt.

### ADM.9:7 - Conformance Checklist

**Recognition.** The result names the beneficiary's promised usable condition, what is known about provider action, and the evidence of its effect. For a partial or unknown result, identify what remains and who can act, or the capability still missing.

**Assurance for reliance.** Compare the evidence with the actual recipient, resource and effective conditions. Where repetition could cause harm, use an applicable recovery result. If it leaves a gap, consider each possible course of the first attempt, including effects still pending. Work out the combined result with the proposed next action in each case (§4.4). Keep only authorised actions that respect the terms in every remaining case, including protection against duplicate provision. If the choice still needs a fact, use a qualified recovery procedure to establish it or report what remains uncertain and which action that blocks.

### ADM.9:8 - Common Anti-Patterns and How to Avoid Them

**Closed means supplied** equates an internal record with the beneficiary's condition. Recover the actual promised effect and its evidence.

**Retry to discover what happened** uses another consequential action as a diagnostic for the first. Recover the earlier effect through a suitable observation or qualified recovery.

**Any workaround is equivalent** ignores scope or permission changes. Compare the alternative's actual use with the promise and grant.

### ADM.9:9 - Consequences

Completion becomes meaningful to the participant who needs to work. Failed provision can retain its valid authorization and receive focused provider recovery, while unknown effects are less likely to trigger duplicate actions.

The cost is access to evidence beyond the provider's immediate task status and, sometimes, cooperation across providers. A bounded successful use establishes that result under its conditions; service-wide reliability requires broader observations.

### ADM.9:10 - Architectural Rationale

Authorization, provider action and beneficiary effect are connected but distinct. The first allows an action, the second occurs through performance, and the third determines whether the promised condition was supplied. This separation makes recovery local: repair the failed contribution without inventing another permission or erasing an already completed effect.

### ADM.9:11 - SoTA-Echoing

The working question is how administrative handling reaches the participant's usable condition, including recovery after ambiguous provider effects. The May and July laboratories supply the access and enabling-service failures. Include the participant's effort in obtaining the service when judging whether provision is usable.

For a supported interaction, [SYSE.26][SYSE], §§4.1–4.5, gives the following operations: begin with the user's undertaking, distinguish progress from result and uncertainty, account for what the original attempt may already have done or could still do before a consequential replay, and keep support connected to failed use. ADM adds the explicit institutional grant, promised condition and beneficiary correspondence.

One alternative is to rely on a provider completion response. It is sufficient when its actual semantics and evidence establish the promised effect; it is insufficient when it only acknowledges receipt of an instruction. In §§4.3–4.4, match the provider response to the effect it actually establishes for this promise.

Reopen the affected provision or recovery instruction when the promised use, authorization, provider capability or effect evidence changes, or an actual failure reveals an unsupported transition. For service reliability, examine actual provision under the conditions promised.

### ADM.9:12 - Relations

ADM.1 supplies the enabled condition and ADM.8 the relevant permission when either is unresolved. ADM.7 checks a needed effect claim; ADM.6 helps the handler seek a missing competent contribution or identify what remains unavailable. ADM.10 connects the actual effect to an obligation and participant records.

The handler applies an existing service instruction from ADM.5 where one is needed. [SYSE.26][SYSE] supplies supported-interaction and recovery design for an engineering question; engineering realization itself remains with its qualified provider and method.

### ADM.9:End

## ADM.10 - Reconcile Administrative Obligations, Performance and Records

**Type:** Architectural

**Status:** Stable

### ADM.10:0 - Use this when

Use this pattern when participants need to determine whether an administrative obligation was fulfilled, yet the obligation, actual performance and records do not line up clearly. A payment record may be closed while part of the credit remains unconfirmed; an access obligation may be recorded as fulfilled while the recipient could not use the permitted resource.

Start with the particular obligation and its applicable fulfillment rule, then compare the performance evidence and records for that same subject and time. The first useful result is a supported reconciliation, or the remaining discrepancy and competent next action.

Use a sufficient existing reconciliation directly. An isolated spelling correction with no effect on meaning does not require this inquiry. Use the rule governing the obligation. For a missing statutory accounting, tax, valuation, treasury or legal determination, obtain the relevant qualified result.

### ADM.10:1 - Problem frame

The handler is comparing what one participant owed another, what actually happened and what the participants recorded. Those may be three different claims about related subjects. A record may describe an instruction, debit, credit, allocation or case closure; each can have a different effective or recording time.

A conclusion about fulfillment needs the applicable fulfillment condition. If that condition is unknown, identify the part of the account that remains unresolved. Issuing an instruction, crediting a recipient, accepting a deliverable and making a resource usable can be different conditions. The handler cannot infer which condition discharges an obligation from the most convenient system status.

Participant-relative descriptions remain legitimate. A payer's outgoing payment and a recipient's incoming receipt can concern the same transfer. ADM.4 supplies their correspondence when needed; this pattern then determines what that event establishes about the particular obligation.

### ADM.10:2 - Problem

A handler compares two totals or status fields without establishing their meaning, scope or time. Apparent equality is then reported as settlement, or a harmless difference in recording time is treated as failed performance.

A handler may treat missing evidence as a reason to repeat a payment. The record says 400 remains, so someone instructs 400 again, although the earlier instruction may already have credited the recipient. Establish what happened to the earlier attempt before instructing a potentially duplicate payment. Until then, an authorized correction can record the uncertainty.

### ADM.10:3 - Forces

| Force | Tension |
| --- | --- |
| Comparable claims | Common amounts and labels can conceal different events, quantities, purposes or periods. |
| Institutional effect | Actual performance matters under a supplied fulfillment rule; the handler cannot invent that rule. |
| Uncertain effect | Unconfirmed effect differs from known nonperformance and may prevent a safe repeat action. |
| Participant accounts | Several correct records can coexist while their correspondence needs to remain recoverable. |
| Corrective authority | A record correction, additional provision and change to an obligation can require different authority. |

### ADM.10:4 - Solution

*What was owed, to whom and by when? → Which records concern the same act? → What does that act count for under the agreed terms? → What might already have happened without our knowing? → What could still happen, even after the deadline? → Which correction or further provision is warranted, and who can authorize it? → What would show what the recipient received?*

#### ADM.10:4.1 - Fix the obligation and the question being answered

Identify who owes what to whom, for which subject, quantity or usable condition, purpose and relevant time. Recover the operative agreement, decision or rule and its actual fulfillment condition. Include a change, suspension, allocation or permitted offset only when it matters to this obligation.

State the receiving question: whether the obligation was fulfilled by a particular date, what is still established as outstanding, why two accounts differ, or which corrective action is now needed. A historical statement and a present payment decision may require different evidence.

If the fulfillment rule is unavailable or disputed, use a sufficient existing determination or obtain the missing qualified interpretation. Preserve the gap if the governing terms remain undetermined. A ledger label cannot supply the missing rule. Use ADM.3 for a material effective-time question.

#### ADM.10:4.2 - Align the claims before comparing them

Recover what each record asserts and what evidence supports actual performance. Establish event identity and participant correspondence through ADM.4 when needed. Use [SIE.2](../Engineering%20DPF%20Suite/SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie2---recover-and-qualify-source-semantics-and-authority) for an unresolved meaning within a source and [SIE.4](../Engineering%20DPF%20Suite/SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie4---judge-cross-source-correspondences-and-their-permitted-uses) through [SIE.6](../Engineering%20DPF%20Suite/SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie6---fuse-source-qualified-claims-without-erasing-conflict) for correspondence, identity or the conclusion the records support together.

Match quantities, units, direction, gross or net basis, allocation, observation time and coverage where those distinctions can change the conclusion. Could several entries describe one act, or identical entries describe separate acts? Use the evidence that links the entries to those acts. For each matching consistent with the evidence, apply §4.3 to each distinct effect once. If no matching fits, resolve the conflict before relying on the records. Compare the answers to the question in §4.1. If they differ, retain what holds under every possible matching, such as a bound on a total, or seek evidence that rules out the alternatives that matter (§5.2).

[OPS.15][OPS] supplies comparison of observations for matching subjects and bases when that operational comparison is needed. It does not determine the obligation's fulfillment rule. Once the claims are adequately aligned, compare the observations on that basis.

#### ADM.10:4.3 - Apply the fulfillment rule to established performance

Determine which evidenced effects satisfy which part of the obligation under the supplied rule. Establish when performance took place and when it took effect under the rule. If the question concerns what a participant could have established at the time, apply the rule with the evidence then available to that participant. For what you can establish now, include any relevant later evidence for that same period (§5.1).

Use the following distinctions where they affect the reconciliation or the next action:

| Difference | What must be resolved |
| --- | --- |
| Meaning or identity | Whether the records concern comparable claims about the same subject or event. |
| Time or coverage | Whether one account is earlier, later or covers a different interval or subset. |
| Quantity or condition | Whether established performance meets the amount or usable condition actually owed. |
| Authority or allocation | Whether the governing decision permits the claimed change, correction, offset or application. |
| Unknown effect | Whether an earlier action actually supplied any of the condition; missing evidence is not proof of nonperformance. |

A known fulfilled part and an uncertain remainder can coexist. Report each with its basis. Do not infer that a whole obligation is settled merely because the case record is closed, or that an uncertain remainder is definitely unpaid.

#### ADM.10:4.4 - Select the correction that matches the discrepancy

When correction of a recording defect is required and performance is adequately evidenced, use the authorized correction procedure and retain the needed connection to the original event and prior account. Correcting a description does not undo or repeat the historical action. If the governing rule gives a recording act a constitutive effect, apply that rule explicitly.

What was still due at the cutoff? What could earlier instructions already have delivered without a report? What could they still deliver? Choose a way to complete performance without duplicating or disrupting their effect.

**How much can we add?** Suppose we owe an exact quantity by a deadline, with no excess allowed even later. Count deliveries as nonnegative amounts in the same units that add without reversals. We can deliver one additional amount in full by the deadline without affecting earlier instructions. Under the agreed terms, how much has already counted towards timely fulfillment? For a financial obligation, establish [how much the events discharge](https://fpf.tools/FDM.4:4.4). Deduct the confirmed part once. Call the remainder `R`. Trace each earlier instruction from its issue. Check what the provider could have done between reports and what it can still do under its terms. Combine those possibilities only where the instructions, balances and any shared limits permit them together. In each such history count the other deliveries under earlier instructions, including those that may already have occurred without a report and those still to come, even if assured. Include any excess. Establish that at least one history fits. Adding the most each instruction could deliver can combine incompatible histories.

* **How much is free for a further instruction?** From `R` subtract the greatest possible total of those other deliveries, including late ones. This gives the most we can add without risking an excess. If the result is negative, even adding nothing may leave an excess.
* **How much do we need in time?** From `R` subtract the least those deliveries can supply by the deadline. Any smaller addition risks a shortfall. Use [the time of the effect, even if the report comes later](https://fpf.tools/FDM.4:4.3).

Use [tight bounds](https://fpf.tools/FPF.Reference:16.10) if either extreme need not be attained. For **exact fulfillment**, try working back from a proposed addition `x ≥ 0`. The other deliveries must supply exactly `R − x` by the deadline and nothing later. So one addition settles the quantity in every possible history exactly when those deliveries have the same total in all of them, that total is at most `R` and all of it arrives on time. Subtract that common total from `R` to find the addition. We may still be unsure which instruction did the work.

Check that the amount is permitted and deliverable. Reserve it against concurrent approvals. For a service that cannot be divided, check the available whole alternatives. Establish who may act (ADM.8) and how to obtain the result (ADM.9). Permission to edit a case record alone gives no authority to issue payment or amend the obligation.

**Would confirmation help?** First test each history on its own. A positive amount arriving late makes the addition needed by the deadline too large for the final balance, even with perfect information (§5.1). Could we bring the delivery forward, stop it or replace the instruction? Establish the effect of any change before counting on it. Where deliveries can be reversed or the new action affects earlier ones, follow each proposed course through the deadline and any later effects.

If each history permits one exact addition, who must fix the amount? Use what that party can learn by the time it must choose. Include the possibility of no reply. Histories still possible together must require the same amount. Otherwise one decision would have to supply two amounts. Agreement suffices if the party can choose and deliver that amount in time. If the issuer can authorize a provider to decide, check the mandate on what the issuer knows and the amount on what the provider will know. Check earlier reservations, instructions and approvals together across the outcomes they must serve.

**What if the terms allow a range?** With the same assumptions on deliveries, deduct confirmed timely deliveries once from both the minimum due by the deadline and the ceiling that must hold even later. For each history, subtract what the other deliveries supply in time from the remaining minimum and all they will supply from the remaining ceiling. Keep zero as the lower limit if there is no shortfall. A single amount must cover every shortfall and fit under every upper limit for histories that the chooser must still allow for. Any such amount settles the quantity, even if the shortfalls differ. Check permission, reservations and delivery as above. See [C.43 §4.2](https://fpf.tools/C.43:4.2) for the distinctions a report must preserve.

If the task requires establishing an unknown earlier effect, use applicable evidence about the same attempt or seek it through the provider. Reconcile any effect already established. Hold only the action that could duplicate a pending or uncertain effect. Establish how to resolve any uncertainty that still matters. Once an earlier instruction can have no further effect, what might it already have supplied? Use the authorized continuation for the part established as still due, or a permitted action that works across the remaining possibilities.

Resolve a dispute about the obligation or its interpretation from an applicable rule or existing authorized decision when that settles it. Use ADM.6 for the question still requiring a competent decision. The reconciliation cannot settle that dispute by choosing one participant's preferred record.

#### ADM.10:4.5 - Return the reconciled account and remaining action

Give the participants the bounded conclusion, material basis and any unresolved difference. Retain each participant's correct account and explain its correspondence where a common event is used.

When the account is settled, a brief statement can identify the obligation, the effect that fulfilled it, the time and any authorized correction to the record. For an unresolved case state the precise missing claim, any source or authority able to resolve it, and the conclusion or action that depends on it.

Reopen only the affected conclusion when new evidence, a corrected meaning, a valid changed obligation or a relevant effective-time fact arrives.

### ADM.10:5 - Archetypal Grounding

#### ADM.10:5.1 - One thousand owed, six hundred confirmed, four hundred unknown

Organization P owes supplier Q 1,000 units for invoice I. The supplied terms say that amounts credited to Q's designated account discharge the corresponding portion of this obligation. For this example there are no fees, offsets, other credits or changes to I.

Evidence confirms a 600-unit credit to that account. A second instruction for 400 units was issued, but its effect is unknown. The case record says “paid 1,000” because both instructions were sent.

The confirmed 600 discharges that portion under the supplied terms. Issuing the second instruction establishes the attempt. Let the amount actually credited from it be x, from 0 to 400 units. The outstanding amount is 400 − x. A ceiling of 400 is already established. An exact balance at that time calls for grounds about x. To issue the remainder, also establish what the instruction can still deliver. Closing the case record supplies no such grounds.

For the exact balance, establish how much of the second instruction reached the designated account. A qualified statement of credit tied to this attempt can suffice. If that contribution is missing, the handler uses the original reference to ask the provider. The possible returns have different consequences.

| Provider result | Reconciliation and next action |
| --- | --- |
| The 400 was credited to Q's designated account | The supplied terms establish full fulfillment. The authorized handler corrects the account or evidence linkage as needed; there is no remaining payment to issue. |
| The attempt failed without a credit and can no longer take effect | The available evidence establishes 400 still outstanding under the stated assumptions. The competent participants arrange the properly authorized remaining provision. |
| Exactly 150 of the second instruction had been credited by the cutoff | At the cutoff 250 remained. Before issuing any of it, check for credits since then and for any still to come. Prevent concurrent approvals from committing the same remainder. |
| The effect still cannot be established | Retain the confirmed 600 and the 400-unit uncertainty. Keep any potentially duplicate payment on hold. Pursue the effect inquiry while an authorized, attainable route remains. |

Apply §4.3. Suppose the confirmed second credit occurred on 10 September but the provider's report arrived on 12 September. The event time remains 10 September. A report made on 11 September with only the earlier evidence should have stated uncertainty. The handler can now correct the record to show the credit on the 10th.

Return to the partial credit of 150. P must pay exactly by the due date, with no overpayment even later. Credits are final. Treasury can still arrange one authorized payment by the deadline without affecting the earlier instruction. At the cutoff, `R = 1,000 − 600 − 150 = 250`. The provider now promises just one future credit of 100, on time. Has Q received anything between the cutoff and that promise? If another 100 arrived without a report, exactly 50 would settle the invoice. If nothing arrived, it would take 150. While both histories remain possible for treasury, no fixed amount chosen by treasury guarantees settlement (§4.4).

What if the provider accounts for **the entire period after the cutoff**? In each alternative below, treasury knows what the provider guarantees. The guarantee covers every credit under the earlier instruction since the cutoff, including any made before the reply reaches treasury, and any yet to come.

* **One credit of 100 and no other credit.** Adding more than 150 risks an excess. If the 100 is credited by the deadline, adding 150 in time settles the invoice exactly. If it comes later, P needs 250 by the deadline. That would leave 100 extra after the late credit. Finding out the date can settle which problem we have. In the late case we need a different way to complete the payment.
* **Either 100 by the deadline or nothing at all, with no late credit in either case.** Treasury needs to add 150 or 250 respectively. When could treasury still complete either payment? Could it tell the outcomes apart in time? Use any report together with treasury’s own evidence. Choose a time that leaves both payments possible. If notice of every failure to credit would have reached treasury by then, silence then tells it to add 150. If both outcomes remain possible whenever treasury could still cover the shortfall, adding 150 avoids overpayment but can leave 100 unpaid. No fixed amount chosen by treasury guarantees exact settlement. Could it authorize the provider to settle the shortfall up to 250? If the provider can establish the final outcome in time, that one instruction works with funds and authority in place for either amount (§4.4).

#### ADM.10:5.2 - Compare debit, credit and fee before deciding fulfillment

In a different case, P's account shows a 1,000-unit debit, while Q's account shows a 990-unit credit and a separate fee claim. Before inferring an unpaid balance, the handler establishes the event correspondence, quantity bases and actual fee allocation.

If the supplied terms require a net 1,000 credit to Q, the 990 credit alone does not establish full performance of that condition. If a different applicable term assigns the fee differently, its competent interpretation determines the institutional consequence. The two record totals cannot choose the term.

A receipt of 1,000 allocated to another invoice cannot by itself close I. Establish the allocation rule and authority. In a separate case two instructions for 100 each concern I and one for 100 concerns J. Each successful transfer credits 100 to the invoice named in the instruction. Two succeeded and one for I failed definitively. Whichever instruction for I succeeded, we can credit 100 to each invoice (§4.2).

### ADM.10:6 - Bias-Annotation

The most accessible ledger can appear to be the truth for every question. Inspect whether it records instructions, effects, obligations or a participant's classification before relying on it.

Financial examples make quantities visible, but administrative fulfillment can concern usable access or another condition. Do not force every such condition into a monetary balance.

### ADM.10:7 - Conformance Checklist

**Recognition.** The result distinguishes the obligation, its fulfillment rule, evidenced performance and records. It states what is established, what remains uncertain and which correction or provision is actually needed.

**Assurance for reliance.** Trace the conclusion through the event correspondences the evidence permits, the governing rule and the quantities, conditions and times that matter to the question. Examine a missing-effect, changed-allocation or delayed-evidence case that matters to the proposed conclusion or next action. Verify that a record correction and any new provision use their own authority, and that uncertainty has not become an invented settlement or duplicate action.

### ADM.10:8 - Common Anti-Patterns and How to Avoid Them

**The ledger is closed, therefore the obligation is discharged** substitutes record status for the applicable fulfillment condition. Apply the rule to evidenced performance.

**The totals match, therefore the accounts agree** ignores gross/net basis, identity, allocation or time. Align the claims before comparing amounts.

**Unconfirmed means unpaid** turns missing evidence into an instruction to repeat. Recover the earlier effect and retain uncertainty until the result supports a continuation.

**Correcting history by changing the event** treats a revised account as another payment or a retroactive obligation change. Distinguish authorized description correction from actual provision and constitutive acts.

### ADM.10:9 - Consequences

Participants can see which portion of a claim is established, why apparently different accounts may both be correct and what work remains. Reconciliation can avoid duplicate provision and direct corrections to the holder of the authority needed to make them.

The process depends on adequate event evidence and an applicable fulfillment rule. A precise unresolved account may be the only supportable result. Broader accounting correctness and operational effectiveness require their own qualified evidence.

### ADM.10:10 - Architectural Rationale

The obligation, performance and record have different change conditions. Their connection is established through event correspondence and the operative institutional rule. Keeping those conditions separate permits a later correction of knowledge without changing the event, and a legitimate additional action without treating every discrepancy as missing performance.

### ADM.10:11 - SoTA-Echoing

The working question is how to determine fulfillment across participant accounts without confusing instructions, effects and records. The July laboratory supplies the administrative problem. Use an account suited to the question while preserving accounts needed for other purposes. Partridge and colleagues' [accounting][PARTRIDGE-A] and [agentology][PARTRIDGE-B] arguments support preserving participant-relative meanings around an established common subject.

For the administrative comparison, connect that account to the comparable-observation question in [OPS.15][OPS], the meaning and identity work in [SIE.4 through SIE.6][SIE], and the recovery of uncertain provider effects in [SYSE.26][SYSE]. The substantive fulfillment rule remains an explicit local input.

Direct matching of two records suffices when their semantics, coverage and evidence already support the requested conclusion. In §§4.1–4.4, apply the institutional rule and identify any effect that remains unresolved while retaining adequate existing records.

The 2018 papers explain how participants represent the same subject. A claim that one administrative system performs better than another needs comparative evidence applicable to the services and conditions being judged. Reopen the affected reconciliation when the obligation, source meaning, allocation, evidence or effective-time basis changes. A broader financial or accounting claim needs its qualified method and evidence.

### ADM.10:12 - Relations

ADM.3 supplies material effectivity distinctions; ADM.4 establishes participant-relative correspondence before this pattern determines what performance fulfills. ADM.7 supplies a missing claim check. ADM.8 establishes any needed permission, and the provider performs remaining provision through ADM.9. ADM.6 returns an unresolved substantive question to its competent source.

[SIE.4 through SIE.6][SIE] and [OPS.15][OPS] supply meaning, identity and observation comparison within their scopes. The handler uses those results under the actual fulfillment rule; the obligation and any authority needed for payment come from the applicable rule, agreement or authorized decision.

### ADM.10:End

# Part C - Engineer the Administrative Arrangement

## ADM.11 - Join Providers Around the Administrative Result

**Type:** Architectural

**Status:** Stable

### ADM.11:0 - Use this when

Use this pattern when you need to establish, assess or repair how several providers together supply an administrative condition to its recipient. A new colleague may have an appointment, identity confirmation and an access approval while still being unable to use the required archive.

If you still need to find the providers, work back from what the recipient must be able to do (§4.1). Where one provider depends on another, follow the handoff. What does the receiver need for its next action, and which contribution is available? Identify the working connection and any responsibility for recovery. If the service cannot yet deliver, identify the missing contribution or undertaking and, where known, who can provide it.

Use an adequate existing connection directly. If you need to compare complete ways to supply the administrative result, take the provider conditions and gaps to [FPF C.38](https://fpf.tools/C.38) as described in §4.5. Use [SYSE.24][SYSE] if the project must choose how to obtain a supporting engineering result.

### ADM.11:1 - Problem frame

The practitioner is arranging contributions to a particular administrative result or a bounded class of such results. Relevant participants include the recipient, specialist decision makers, providers who perform provision, and whoever has undertaken to arrange the combined result.

The contributions can have different subjects and authorities. An appointment decision, identity result, permission grant, technical configuration and successful use remain distinct even when they concern one researcher. For the connections described in a service catalogue, establish the authority, commitments and arrangements on which this service relies.

The service owner needs enough of the arrangement to explain how the recipient's condition will be supplied, who handles a failed join and which uncertainty prevents a promise. The account can be a short instruction or a few entries in an existing service description.

### ADM.11:2 - Problem

Each provider reports completion against its local criterion. The next provider receives the wrong identifier, an expired result or a decision that does not authorize the required action. The recipient then becomes the investigator and coordinator of a service that was presented as one result.

A common form can hide the distinct decisions or move unresolved work into another queue. Conversely, duplicating every specialist function inside one service can be costly and may exceed the service owner's authority.

### ADM.11:3 - Forces

| Force | Tension |
| --- | --- |
| Recipient result | One usable condition may require several separately governed contributions. |
| Local competence | The receiving provider needs a usable contribution. A judgement requiring specialist competence remains with a qualified contributor. |
| Readiness | Prerequisites belong to the next action; a later result must not be demanded before the action that produces it. |
| Responsibility | Coordination, performance, ownership, permission and commitment can belong to different participants. |
| Proportion | One failed join may need one correction; an unresolved choice of a complete obtaining arrangement needs its own comparison. |

### ADM.11:4 - Solution

#### ADM.11:4.1 - Recover the promised condition and actual undertakings

Name the recipient's condition, scope, time and completion evidence. Recover who has undertaken to supply or arrange it and under which terms. Distinguish the desired target and expected result from what a provider has undertaken. Use OPS.13 if the promise itself needs to be established.

Start with the action that would put the proposed or promised result within the recipient’s reach. Trace each input or decision it needs back to whoever could supply it. Continue until you reach available contributions or identify a gap. For a feasibility inquiry, establish which of these contributions could be obtained together in time. Use existing assignments, permissions and adequate decisions from ADM.2–ADM.3 and ADM.8. An unassigned future provider is a proposal, not available capacity or a current undertaking.

If nobody has undertaken to resolve a combined-service failure, identify the missing assignment or commitment. Take that question to the holder of the assignment authority when known. A proposed coordinator needs an effective assignment before the service can rely on that responsibility.

#### ADM.11:4.2 - Inspect what each receiving action needs

At a consequential join, state the receiving action and the input it can use. Match the input to the intended participant, case, resource, configuration and effective conditions where those distinctions matter.

Use the next-action readiness rule in [OPS.8][OPS]. Ask what must already be available to start the action and which result the action itself will supply (§5.1). Do not make a later decision that needs this result a prerequisite for obtaining it.

Read the local completion notice to see what it confirms. Check whether the receiver has the evidence, decision, resource or actual condition needed next. Retain legitimate participant descriptions and use ADM.4 or SIE when their correspondence is unresolved.

#### ADM.11:4.3 - Make the consequential joins executable

Where a connection is missing, identify the result the receiver needs, who can supply it, the conditions for using it and how a mismatch can be resolved. Use an adequate existing contribution, repair the connection within your authority or obtain a missing agreement or specialist result. If a necessary contribution remains unavailable, state the resulting limit on the service.

Use the existing channel when it carries the needed result. Providers may retain separate records if the receiving correspondence is adequate and the required information remains accessible under its applicable restrictions.

Distinguish transferred work from transferred responsibility. A provider may finish an assigned check while another participant retains the obligation to arrange usable access. A change to that obligation requires its actual authorized basis; forwarding the request does not supply one.

#### ADM.11:4.4 - Arrange continuity and recovery where failure matters

Identify the failure that can defeat the combined result: a missing specialist answer, invalid scope, delayed provider, lost correspondence or uncertain earlier effect. Establish what the next action needs and who can supply it with the required competence, authority and timing. If several providers depend on one another, start with the contributions already available. Which authorised repair can now proceed? Add the results it will actually supply in time, charge the resources it takes and reconsider what comes next. Where every route waits for a result that only a later step could supply, arrange another starting contribution or report the gap. Use existing assignments and obtain any missing one from its holder.

Keep completed contributions available within the conditions they still meet. Independent work can proceed under its own permission, as when a price inquiry is ready while booking authority is pending.

For a proposed service, establish the combinations recipients may request and who controls each timely response. At each choice, find one permitted step across cases still indistinguishable to whoever must commit the work (ADM.5 §4.6). Check what the providers can still do as they learn more. If each eligible request is guaranteed, show how to meet all the requirements that apply together in time. For a period-level proportion or accepted risk, assess the timely responses against that criterion and retain any individual obligations that also apply. For overlapping cases, account for resource windows, priorities, repeated work and existing commitments. OPS.8 supplies operational joins and protection; OPS.12–OPS.13 supply material burden and promise questions. A shared specialist already committed elsewhere is not additional simultaneous capacity.

If an earlier effect is uncertain, use ADM.9–ADM.10 to identify what the available evidence settles. Seek evidence for any effects you still need to verify. If another action could duplicate an unresolved effect, hold that action and report the unresolved condition, even if individual providers have closed their tasks.

#### ADM.11:4.5 - Establish what the connection supports

Terms and capacity can settle feasibility. Trace the handoff where the connection is uncertain. To check what the receiving provider can work out, derive the next action or available options from the terms, information, skills and help available then (§4.4). Follow any failure that matters through recovery. For a judgement about what providers actually recognise or do, use evidence of their choices with that help. Reuse an earlier check within its scope. For provision by a deadline, it can suffice to show that the recipient will have an opportunity to use the service by then. If the bound on the opening time coincides with the deadline, check whether access will already be usable and whether the terms count that instant. For continuous provision, find when all the contributions needed together for each permitted way of providing the service are usable. Check whether a feasible continuation covers the promised interval, including any interruption while switching between them. One successful use leaves other times open (§5.1). A claim that timely service can be promised in future cases uses the terms and feasible responses established above. Timely configuration and continuing availability can establish readiness even if first use came later. If use itself was promised, establish the required use at the relevant time. The recipient’s account may supply either result under the appropriate conditions.

A bounded operational trial can establish actual transfer, performance and use under its observed conditions. A reliability claim needs evidence covering the providers and conditions to which it applies.

Report which join works, under what undertakings and with what limitations, or identify the result a provider still needs to supply. If a missing contribution calls for alternatives or a comparison is due, use [FPF C.38](https://fpf.tools/C.38:4) to compare complete ways to supply the same administrative condition. Work back from the recipient’s need. For each option, establish who may do what, include any work that cannot be delegated and check that the providers can meet the terms together in time. If the project must choose how to obtain an engineering result such as the supporting platform, use [SYSE.24][SYSE] for that choice and carry its result back into the comparison of administrative options along with the remaining service work. If only an appraisal was requested, return it with any unresolved conditions. If a choice among available options is due, use [C.11](https://fpf.tools/C.11) where it applies. Distinguish advice to the decision maker, the authorized act or procedure that makes a choice effective, and actual provision. The parties may retain, adapt or replace the arrangement. A failed join alone does not settle whether to centralize or outsource provision.

### ADM.11:5 - Archetypal Grounding

#### ADM.11:5.1 - Three completed contributions and a missing account correspondence

An organization undertakes to arrange Mira's access to document D by 10:00 on 2 October. The service coordinator has the supplied assignment to resolve cross-provider gaps until that condition is established. The appointment office, identity service, authorized grant maker and archive provider retain their distinct responsibilities.

The appointment office supplies a decision effective on 1 October. The identity service returns the accepted person result for institutional identifier M. The grant maker issues a valid read grant for M and D on 2 October. The archive provider requires the corresponding account identifier to configure access.

The first three contributions are adequate within their stated conditions. The missing input is the correspondence between M and the account that will actually read D. The coordinator sends the bounded mapping question to the assigned access provider, which can recover the account binding through its authorized directory procedure.

After establishing that binding, the archive provider configures the permitted account. At 09:55 on 2 October Mira opens D with that account, establishing access by 10:00. An opening observed only at 10:20 would establish access by 10:20. It could also support the earlier deadline if records established that the usable configuration and other necessary conditions already held at 10:00. The original appointment, identity result and grant remain applicable to Mira and D. For continuous access, check when the grant, account, resource and means of access were usable together, allowing for outages and any permitted alternative channels.

| Join | What the receiver actually uses |
| --- | --- |
| Appointment to grant decision | The relevant person, effective assignment and scope required by the supplied access rule. |
| Identity result to grant decision | The accepted person result for that beneficiary under the rule's conditions. |
| Grant to archive provision | The permitted action and resource, effective time, beneficiary and supported account correspondence. |
| Archive provision to service completion | Evidence that Mira could use D under the grant by 10:00 on 2 October. |

If the provider cannot recover the mapping, the service retains that precise gap and the accountable recovery action. The coordinator's assignment does not authorize inventing a mapping or broadening the grant.

#### ADM.11:5.2 - Shared provision does not establish shared capacity

The provider has promised two separate two-hour performances requiring one specialist’s exclusive attention in the same two-hour window. They require four specialist-hours. If the agreement instead permits both recipients to use one common result and a single performance meets both needs, two hours can suffice. For a promise to serve either one, establish who may choose, whether both requests can become due and what the party committing the first allocation can know when the booking becomes binding. If the room must be booked before the requester is known, the booking must work for either eligible requester or allow a timely adjustment.

The responsible parties use the actual service priorities and commitments to resolve the resource question. They may change timing or obtain qualified additional provision where authorized. The administrative join account supplies the affected cases, needed specialist results and obligations. A claim that a new shared-service arrangement will solve the problem remains conditional until its actual capability and timing are established.

### ADM.11:6 - Bias-Annotation

The service owner can overvalue the part visible inside their own department. Follow the recipient’s use and what the receiving provider needs, including the missing input when use has failed.

An adequate direct provider arrangement may operate without another intermediary. Arrange coordination where an unresolved join requires it.

### ADM.11:7 - Conformance Checklist

**Recognition.** The account connects what the recipient needs and any promises in force to the provider contributions each depends on, the receiving actions’ prerequisites and any provision for resolving a failure. Where delivery is in doubt, the account identifies what the provider lacks or what still needs checking. It distinguishes coordination from the authority and commitments of the participants.

**Assurance for reliance.** Use adequate grounds for the join. For an actual handoff establish what reached the receiver. For an operating connection, establish that the receiver gets a usable result for the right subject and conditions. Where a mismatch can defeat the promise, check how valid earlier work survives it and who has undertaken recovery, or identify the missing undertaking. A claim about wider reliability or capacity needs evidence for that claim.

### ADM.11:8 - Common Anti-Patterns and How to Avoid Them

**Every department is done** reports local completions while the recipient still lacks the result. Inspect the missing receiving input or usable effect.

**The future output is an entry condition** prevents a check from starting because its result is demanded first. Recover the prerequisites of the actual next action.

**A common catalogue creates one provider** substitutes publication grouping for capability and responsibility. Trace what each provider has undertaken, what reaches the next provider and who must resolve a failure (§§4.1–4.4).

### ADM.11:9 - Consequences

The recipient can obtain coordinated provision with fewer unexplained returns, and providers receive narrower, usable requests. Existing specialist results can remain useful through a local failure.

The arrangement requires access to real commitments, resource conditions and recovery capabilities. It may reveal that a promised result is unsupported. The responsible parties can use that finding to reconsider the promise or how to obtain the missing contribution.

### ADM.11:10 - Architectural Rationale

For each consequential connection, establish what one provider supplies, what the receiver can rely on and who has the authority and responsibility for the work. This identifies the undertakings behind the beneficiary’s result across organizational boundaries. Where a specialist judgement is needed, the receiving provider knows whose judgement it can rely on and for what.

### ADM.11:11 - SoTA-Echoing

The working question is how separate providers supply one administrative condition without losing the institutional decisions and failure responsibilities between them. The June laboratory distinguishes developing this service arrangement from using it. Judge the arrangement also by the effort it requires from the participant.

[SYSE.8][SYSE] distinguishes ways to arrange provision. [OPS.8][OPS] relates readiness to the receiving action, and [OPS.13][OPS] distinguishes forecasts, objectives and commitments. [GOV.UK Service Standard point 2][GOVUK] offers a comparison with solving a whole user problem. The authority and commitments for a particular service come from its participants and governing rules.

Use an adequate direct provider arrangement. A central portal can improve entry but does not necessarily repair result correspondence or failure responsibility. Sections 4.2–4.4 retain those joins. Where a comparison is needed, §4.5 uses [FPF C.38](https://fpf.tools/C.38) for complete ways of providing the service and [SYSE.24][SYSE] for the project’s choice of how to obtain an engineering result.

Reopen an affected join when a provider, required input, permission, commitment, capability or recipient use changes. The examples illustrate the supplied arrangements. Establish any cost saving from the resources and work compared in the service concerned.

### ADM.11:12 - Relations

ADM.1 supplies the administrative condition; ADM.2–ADM.4 supply participants, effectivity and correspondence when unsettled. ADM.5 carries reusable handling, and ADM.6 returns a provider gap to its competent resolver. The authorized providers use ADM.7–ADM.10 for needed checks, permission, provision and reconciliation.

[SYSE.8][SYSE] develops provider concepts for engineered results and [OPS.8][OPS] supplies operational joins. Use [FPF C.38](https://fpf.tools/C.38) to compare complete ways to supply the administrative result (ADM.11 §4.5). Use [C.11](https://fpf.tools/C.11) when comparing available options can change the choice. Use [SYSE.24][SYSE] if the project must choose how to obtain an engineering result. ADM.15 examines the resulting consequences. ADM.16 governs an actual institutional transition.

### ADM.11:End

## ADM.13 - Keep Administrative Records Fit for Their Uses

**Type:** Architectural

**Status:** Stable

### ADM.13:0 - Use this when

Use this pattern when a reader needs to establish an administrative relation, decision or provision, and the retained records may not support that use. A handler may need to explain an earlier refusal, recover the terms that governed an open claim, correct a mistaken account or decide what can be disclosed or disposed of.

Start with the later question and its legitimate reader. The first useful result is an adequate record arrangement for that use, including its interpretation, access, correction and retention conditions, or a precise account of the source, capability or authorized decision still missing.

Use an adequate record directly. Apply the retention, disclosure and priority rules governing the case. If their application is unclear and matters to the question, obtain a qualified interpretation or state the limit on use.

### ADM.13:1 - Problem frame

The practitioner is maintaining records used in administration. A record may contain a request, rule edition, decision, grant, provider instruction, observed effect or participant account. It may be stored in one system or recovered from several adequate sources.

What is recorded and what occurred have different conditions. An appointment may already be effective before a directory is updated. A rule may instead make a particular registration act part of constitution. For the relation or event at issue, establish what legal or institutional effect the applicable rule gives to the record.

A recipient needs an intelligible response; a dispute resolver needs the relevant grounds; a provider may need only the current authorized instruction. Fit for one use does not imply unrestricted access or fitness for every other use.

### ADM.13:2 - Problem

A current status overwrites the earlier decision and its grounds. Later staff cannot explain why an action was taken, which terms applied or whether a payment was actually made. Alternatively, an organization keeps every document indefinitely while losing the interpretation or access route needed to use it.

Correction, restricted use and disposal are often treated as one operation. Someone deletes an old account to fix a current display, or keeps exposing information because another legitimate purpose requires retaining it. Correction and disclosure each need their own grounds and authority.

### ADM.13:3 - Forces

| Force | Tension |
| --- | --- |
| Future use | Enough grounds must remain recoverable without collecting every available fact. |
| Historical accuracy | A corrected account should improve the answer while retaining material earlier decisions and their basis. |
| Access | A record needed for one authorized use may contain information unnecessary for another reader. |
| Retention | Continuing obligations or disputes can require records while other information has reached its disposal condition. |
| Representation | Several correct participant accounts can coexist; a common storage location does not make their meanings identical. |

### ADM.13:4 - Solution

#### ADM.13:4.1 - Name the uses the record must support

Identify who must establish what, for which subject, purpose and time. Include only uses that the applicable service, authority, obligation, recovery or record rule requires.

For an earlier refusal, the needed answer may be the request assessed, the applicable rule, the grounds then used and the response given. For a current provider action, the necessary record may be much smaller: an adequate current authorization and its relevant conditions.

Distinguish a required future use from speculative convenience. If an existing source can reliably supply the needed grounds within its authorized access and retention conditions, a second full copy may add no useful result.

#### ADM.13:4.2 - Retain the content and correspondence needed by those uses

Keep the identity and meaning of the source, decision or event, and its effective and recording times where those distinctions change the answer. Trace the decision to its grounds, for example the rule cited and the instructions the handler consulted. Identify the edition actually used where that matters, separately from the one then in force.

Separate what the source asserts, what the handler established and what action occurred. For a claim about the effect of an instruction, use evidence of that effect, such as the credit to the beneficiary’s account. A copy of a decision carries the scope supported by the original authority and conditions.

Use [FPF A.10][A10] when the source-to-use account must remain recoverable and contestable. Use ADM.3–ADM.4 or SIE for a material temporal or cross-source correspondence question. An ordinary case reference and relevant source can suffice.

#### ADM.13:4.3 - Make authorized retrieval and interpretation workable

For each required reader, work back from the answer to the fields, links and interpretation rules they need. Provide an authorised route and show how to locate and combine these in time. For actual operation of the route, use available evidence and try the retrieval if a material uncertainty remains that it can settle.

Apply the access and disclosure rules for the record. Give a participant the information needed for the legitimate use through an appropriate protected channel. Separate the ability to retain a record from permission to disclose all of its contents.

Before retiring a format or system, try answering each required kind of question with only what the authorised reader will retain. Check the links between entries and the rules for interpreting them. Could two histories leave the reader with the same records and other information obtainable in time, yet require different answers? If so, preserve a permitted way to distinguish them or identify the question you can no longer answer. Where only a suitable response is due, one answer justified in every history still possible for that reader can suffice. To reduce retention, keep what the rules require in its own right and try removing other material while repeating this test for all required uses. For the fewest entries from a fixed short list, try groups in order of increasing size (ADM.5 §4.2). A conversion that preserves visible words but loses the relation between decision, beneficiary and effective date may defeat the needed use. Where conversion or restoration is needed, use a method appropriate to that technical work.

#### ADM.13:4.4 - Correct the right thing

Determine whether the defect concerns a description, an absent evidential link, an institutional act or missing provision. Select the corresponding authorized correction.

For a mistaken description, preserve enough of the original and correction to support the required historical use. State what was corrected and the effective facts the new account describes. A spelling correction does not constitute another appointment or move its effective date.

If the governing rule makes a registration act constitutive, establish whether and when that act took place. If its occurrence remains unknown, retain that limit on the institutional conclusion. For provision still owed, use ADM.9 and reconcile disputed performance under ADM.10.

A later source may change what can now be established about an earlier event. Preserve both the earlier decision's actual grounds and the later qualified account. The responsible participant applies the case procedure to determine whether revision or a remedy is due.

#### ADM.13:4.5 - Separate new use, disclosure, retention and disposal

For a proposed change, identify which action is being considered. Stopping new requests through an old form, restricting access, correcting a record, ending reliance on an obsolete rule and disposing of retained data are different actions.

Recover the applicable retention and disposal conditions, including a live dispute or hold when one exists. Match them to the record class and intended use. Apply an established precedence rule or obtain a qualified interpretation if a material conflict remains.

Apply authorized disposal only to the eligible scope. Retention for one continuing purpose does not authorize unrelated new use or unrestricted disclosure. After ordinary use stops, retain records still required for a continuing obligation, an authorized later use or a historical enquiry.

#### ADM.13:4.6 - Establish what the reader can recover

Derive the answer to the required question from what the authorised reader can still obtain and interpret (§4.3). Recover the earlier grounds, establish the effect of a correction or supply a permitted extract, as needed. Check affected links after an identifier changes, a reading tool disappears or a source is disputed. If someone else must take over, check their access and means too.

Return the record arrangement and its applicable limits, or the missing capability, source or decision. A representative retrieval establishes the tested use under its conditions.

Reopen the affected arrangement when a required use, rule, reader, record meaning, dispute or provider capability changes.

### ADM.13:5 - Archetypal Grounding

#### ADM.13:5.1 - Explaining the earlier access response

On 25 September a researcher requests archive access using an appointment effective on 1 October. Policy P requires an effective appointment at the requested time. The handler establishes that the supplied appointment does not meet that condition and gives P's prescribed response.

For a later explanation, the relevant record retains the assessed request and date, appointment decision and effective date, policy P, the negative temporal result and the actual response. The finding concerns the appointment presented. Other appointments and a separate read grant were outside this assessment.

A later directory correction fixes the spelling of the researcher's name while preserving identity and the appointment's effective date. The authorized record maintainer corrects the current display. The historical account still explains the September response, using the original appointment and effective date.

Now suppose the researcher presents a different, earlier appointment decision. That new source may change the current eligibility account. The handler retains the earlier assessment's actual basis and sends the new source through the applicable case procedure. ADM.3 establishes the temporal claim; ADM.8 supplies any still-required read-permission question. The record distinguishes what informed the September response from what the handler can now establish.

#### ADM.13:5.2 - A dispute hold and an obsolete service form

Suppose the organization's supplied record rule requires the decision and material grounds for a disputed claim to remain available to the authorized resolver until the hold is released. A separate instruction ends new requests through an old form on 1 November. The old system also contains routine diagnostic records with their own disposal conditions.

The service owner can stop new use of the form under that instruction. The active dispute's decision and grounds still need their permitted retrieval route. The resolver receives the relevant protected account; other readers do not receive unrestricted access merely because retention continues.

Before withdrawing the old reader, the provider demonstrates that the retained decision, source meaning and correction history can be recovered through the authorized replacement. The service owner applies the separate disposal conditions to eligible diagnostic material. If the scope of a restriction or hold is unclear, seek an interpretation from its competent source and keep the disputed scope open until resolved.



### ADM.13:6 - Bias-Annotation

Current-system designers tend to privilege present fields over historical explanation. Future-use advocates can make the opposite error and retain everything without a defined legitimate purpose. Begin with the concrete uses and rules.

Records also reflect the perspective of their producer. Preserve participant correspondence and material disagreement instead of assuming the most centralized account is correct for every question.

### ADM.13:7 - Conformance Checklist

**Recognition.** The record arrangement names the required use and reader, necessary content and meaning, applicable access, and the distinct correction and retention conditions. Where the sought answer cannot be recovered, it identifies the missing source, access, interpretation or decision. It separates a description from any constituting act or actual provision.

**Assurance for reliance.** For retrievability, trace each required answer through the retained links and rules to what the intended reader can obtain through the authorised channel (§§4.3, 4.6). Use an earlier retrieval as evidence for the operation it covers. Cover any correction, identity change, hold or reader withdrawal material to that use. If the answer is unavailable, establish the source, access or interpretation limit that prevents retrieval. For disclosure or disposal, establish the authority for that action.

### ADM.13:8 - Common Anti-Patterns and How to Avoid Them

**Current status replaces the past** destroys the grounds for an earlier decision. Preserve the material earlier account and the correction needed by later uses.

**The record creates the event** treats an edited field as appointment, authorization or payment. Identify whether the actual rule makes a recording act constitutive and whether that act occurred.

**Retain means disclose** extends a legitimate retention purpose into unrestricted access. Apply the disclosure rule to the reader's particular use.

### ADM.13:9 - Consequences

Participants can explain decisions, recover obligations and correct descriptions without inventing events. Service changes can preserve necessary history while allowing eligible obsolete material to be removed.

Maintaining the record requires usable access and interpretation as well as storage. If a restriction is unresolved or a needed historical source is unavailable, identify which conclusion or action this prevents.

### ADM.13:10 - Architectural Rationale

Records connect participants to claims about relations, decisions and performance. Their usefulness depends on recoverable meaning, legitimate access and the time at which the claim matters. This is why correcting a description, ending new use and disposing of the record can require different acts and permissions.

### ADM.13:11 - SoTA-Echoing

The May and June laboratories and the qualified ADM source pack supply the relation/record, correction and execution distinctions. [FPF A.10][A10] and [SIE.4 through SIE.6][SIE] supply bounded source recovery and meaning correspondence.

[ISO 15489-1:2016][ISO]'s public abstract connects records, metadata, responsibilities, business context and controls. That conceptual scope informs §§4.1–4.5. The full paid standard and its clauses are not used here; no retention period or compliance conclusion is derived from the abstract.

Use an existing case database directly when its history and retrieval are adequate for the required uses. Choose the access, correction and disposal arrangements by the intended institutional use and its governing rule.

Reopen the affected arrangement when its legitimate use, governing restriction, source interpretation or recovery capability changes. The examples use the specified rules. Apply the rules governing the case for a claim about an actual record.

### ADM.13:12 - Relations

ADM.2–ADM.4 establish the relevant relation, time and participant account; ADM.7 supplies a needed evidence check. ADM.9–ADM.10 help establish what was provided and reconcile it with the recorded account. ADM.6 returns an unresolved restriction or authority question to its competent source.

ADM.5 specifies what an ordinary case returns, and ADM.16 preserves required records during transition. [FPF A.10][A10] supplies source-to-use recovery; [SIE.4 through SIE.6][SIE] supplies unresolved meaning or identity work; [SYSE.29][SYSE] supplies the technical provision-retirement question.

### ADM.13:End

## ADM.14 - Connect an Administrative Control to Its Purpose and Competent Decision

**Type:** Architectural

**Status:** Stable

### ADM.14:0 - Use this when

Use this pattern when an administrative check or restriction is disputed, ineffective or burdensome, and its purpose, governing requirement, competent owner or remedy is unclear. Use it also when handing over a check could leave nobody to reassess the risk. Who will learn that it has changed, even if the service reports no problems? A mandatory field may reject legitimate requests while failing to prevent the problem it was meant to address.

Start with the action the control checks or prevents. If its purpose is unclear, follow a case it covers and consider what could go wrong without the check. Trace that possible loss to whoever would bear it. To find out what the check was meant to protect, consult the rule and its grounds or ask the responsible authority (§§4.1–4.2). The first useful result is an explanation of what the institution prescribes, what the check must establish, which qualified procedure can do so, who may decide and how the participant can act on the reply, or an account of the missing contribution.

Apply an adequate existing control directly in a case through ADM.7–ADM.8. A costly or inconvenient control is not thereby invalid, and discovering a questionable requirement does not authorize the handler to suspend it.

### ADM.14:1 - Problem frame

The practitioner is examining a reusable control arrangement. Its purpose may be to prevent unauthorized expenditure, establish eligibility, avoid duplicate provision or protect a required access condition. The governing rule and the circumstances of those affected determine which interest or obligation is at stake.

The requirement, test, observation, administrative decision and enforcing mechanism can be different objects. A policy owner can require an eligible expense to be paid once; a competent checker establishes the expense and prior effect; treasury uses the result in a payment decision; software may enforce a corresponding restriction.

Establish how the requirement, test result, decision and any technical enforcement connect in this service.

### ADM.14:2 - Problem

A control survives because the form or system requires it. Its original purpose is lost, the responsible owner cannot be found and the only available response is “the system will not allow it”. Staff add workarounds or more approvals while the underlying risk remains.

Another failure removes the control to reduce delay without establishing what it protected. The service becomes faster by losing a valid restriction, shifting the check to the applicant or making later recovery impossible.

### ADM.14:3 - Forces

| Force | Tension |
| --- | --- |
| Purpose | A control needs an institutional purpose, while its technical form may outlive that reason. |
| Competence | The rule owner, qualified tester, case decider and software provider can be different participants. |
| Burden | Checking can prevent loss while also excluding valid cases or creating unnecessary effort. |
| Evidence | A test must answer the relevant claim for the actual subject at the point of reliance. |
| Revision | A better design can be proposed before it has been authorized or implemented. |

### ADM.14:4 - Solution

#### ADM.14:4.1 - Recover the requirement and its competent owner

Name the controlled action, affected participant and condition to be checked or preserved. Recover the applicable policy, commitment or other governing source, its scope and effective time, and who is responsible for maintaining or authorizing a change to it.

Take a case covered by the check. Vary a fact the check uses to see when it would intervene. Imagine letting that case proceed without the check. Follow what could now go wrong to the party who would bear the loss or fail to meet an obligation. Treat that as a possible purpose. To establish the actual reason, check the rule, its grounds or the responsible authority. Retain an unavailable purpose or disputed applicability as an explicit question. When the check moves to an administrator or a system, trace the risk back to the work where it arises. Who identified the risk, who approved the rule and who now has the expertise and remit to reassess the risk? If the same agent does several of these jobs, check the authority and any independence needed for each. If the specialist becomes unavailable, establish who can take over that judgement and how the service’s findings will reach them (§4.4). A required field may implement an obligation whose purpose is still unclear. Check its governing source before changing it.

Apply a matching rule or adequate existing interpretation directly. If the rule itself is disputed or incomplete, ADM.6 supplies the bounded return to the competent owner. Independent work can continue under its own established conditions.

#### ADM.14:4.2 - State the claim and decision the control must serve

Translate the requirement into the question in the case, for example whether this beneficiary is eligible at use, whether this action has the necessary authority, or whether this expense has already been reimbursed.

Distinguish the factual result from the decision made with it. An unavailable identity check is not proof of ineligibility. An authorized exception can permit a bounded action while the failed or absent factual result remains as it was.

Identify who will use the result and which finding or action it must support. If the test measures a different property, what connects it to the required claim? If that link is uncertain, compare the rule with what the test checks. Does the rule use a condition the test ignores or combines differently? Try varying it within the cases the service covers. Could the test give the same result when the rule calls for a different answer? Establish what makes the result sufficient for this use or state what remains unverified.

#### ADM.14:4.3 - Obtain the needed qualified method and placement

What does the rule or the request call for? If it requires a fresh examination or a separate opinion, arrange it on those terms even when the answer is known. For a blind assessment, check what has already reached the assessor and keep the earlier conclusion and other excluded material out of view until the assessor has judged. If the task is to review the earlier argument, supply that argument. Reuse a qualified procedure or specialist finding within its conditions. For an optional inquiry, what could the handler do on a favourable answer? Could an objection change the check or rule out the action? Specify the case, when the rule must apply and what the decision maker still needs to know. Use [FPF A.15.9 §4.1](https://fpf.tools/A.15.9:4.1) to decide whether to seek further work and how to obtain and assess it in time. For specialist work on the engineering of the control, use [SYSE.9][SYSE].

Use [SYSE.28][SYSE] when the test's placement or enforcement needs design. Determine where the checked property can change, where another subject can be substituted, and where the result can still prevent the prohibited reliance. If concurrent decisions could commit the same limited provision, secure the share needed when committing and check the reservation under the terms effective at use. An earlier successful check may remain sufficient through controlled steps that cannot defeat it.

Keep test qualification, implementation and authority distinct. A software provider can implement a supplied rule without being competent to define its legal or security criterion. A specialist result can qualify a test without appointing the participant authorized to waive the requirement.

#### ADM.14:4.4 - Provide an intelligible response for each consequential outcome

Specify what the handler or mechanism returns when the evidence confirms or refutes what is being checked, when support is missing, when the check does not apply or when it cannot currently be made. Check which distinctions each recipient needs and may see. If several cases require the same reply, try following it with only what the recipient may know. Where they need to act, check that they can tell in time how to proceed. For cases they cannot tell apart, make sure the same permitted course serves their purpose in each. Keep the cases distinguishable to an authorized reviewer when necessary (ADM.6 §4.5).

For each failure or uncertainty, name the permitted correction, competent review, existing alternative or reasoned refusal. If the applicable rule blocks an action, limit the block to that action. An unrelated permitted inquiry or evidence-recovery request can proceed.

Give each participant the explanation they need and may receive. Connect it to any condition they can correct. If they may challenge a reply without learning its source, make sure an authorized reviewer can recover the grounds in time from a reference to the reply (ADM.6 §4.5). “Rejected by validation” is insufficient when the participant needs to correct a specific mismatch or challenge the relevant rule. ADM.6–ADM.8 supply the case-level resolution, check and permission uses.

**Could every check pass while the risk changed?** What change in the underlying work would defeat the protection or make the check unnecessary? Hold the service replies fixed and look for where that change would show up. Arrange for that evidence, along with any relevant failures or refusals the service records, to reach whoever assesses the risk in time and under the rules on disclosure. What would they advise changing? Follow that advice to those who can revise the rule or test, then back to each place that applies it. Which open requests would the change cover and from when (§4.5, ADM.16 §4.2)?

#### ADM.14:4.5 - Compare retaining or changing the control

Compare retaining the current arrangement with relevant feasible alternatives, such as clarifying a response, reusing an adequate result, changing the qualified test or its placement, repairing implementation, or asking the authorized rule owner to revise the requirement.

Keep protected conditions visible before weighing optional speed or cost. Include false rejection, missed violations, unavailable checking, displaced work and recovery where they can alter the choice. ADM.15 supplies the consequence comparison.

Retain the present arrangement when the comparison supports it. For a justified change, identify what must be repaired and who can authorize it. A correct policy with a defective implementation may need technical repair. An obsolete policy needs revision by its authorized owner. Until a change takes effect, the case handler uses the applicable rule or an authorized exception.

#### ADM.14:4.6 - Exercise the changed control in its receiving use

Reuse adequate results where the control claim, relevant conditions and receiving use still match. For the affected claims, derive what the changed control will return under its stated rules and compare it with the response due in each relevant case, including violations, uncertainty and unavailable checks. One mismatch defeats a guarantee. To establish it, cover every case in scope. For an earlier decision, use evidence of the work on that occasion. For what handlers can do now, reuse relevant results and, if needed, exercise cases that can settle the outstanding question. Perform any prescribed checks. Include a changed subject or post-check change when it can defeat reliance. Use the qualified domain procedure for the assurance claim at issue.

For a claim of readiness, establish that the decision maker can obtain and use the result in time. To establish delivery in operation, check what reached the decision maker and whether they could use it when deciding. To establish actual use, trace how it entered this decision. The same outcome may have been reached on other grounds. For each failure or uncertainty (§4.4), check that the required response reaches someone authorized and able to [act in time for the intended effect](https://fpf.tools/C.27.RTA:4.4). A desk comparison supports the design account. A trial of the real implementation supports only the behavior actually observed.

Return the supported judgement about the control, the grounds and any remaining gaps. Distinguish a proposed repair from one authorized or put into use. Use ADM.5 for an affected reusable handling instruction and ADM.16 when the authorized change alters open cases, grants or records.

### ADM.14:5 - Archetypal Grounding

#### ADM.14:5.1 - Duplicate expense control checks the wrong identity

Policy P requires eligible expenses to be reimbursed once. The qualified case procedure establishes the actual expense and checks its earlier reimbursement effects. A portal has implemented a shortcut that compares only uploaded image hashes.

A claimant uploads a new photograph of an expense whose reimbursement is already confirmed. The image hash differs, so the shortcut does not identify the earlier payment. The controlling claim is “this expense has already been reimbursed”, not “this file has previously been uploaded”.

The service owner recovers P and the adequate existing expense-correspondence procedure. For this expense, the handler uses the qualified source and effect evidence to establish the earlier reimbursement and applies P's response. That bounded result can be used immediately; it does not depend on completing a new platform design.

For the reusable repair, the assigned provider implements the supplied correspondence and effect check where the payment decision uses it. The design retains the actual expense identity and evidence needed by the qualified procedure. Before a new payment, account for outstanding instructions and keep simultaneous approvals from paying twice.

The exercise includes the same expense with a different photograph, two distinct expenses with equal amounts, and an unavailable prior-payment source. The first must retain the earlier reimbursement result; the second must preserve the distinct expenses; for the third, use an independent adequate reconciliation if one exists. If the earlier payment remains unknown and the decision depends on it, return the outstanding question. Use these expected outcomes to judge what the trial actually demonstrates.

#### ADM.14:5.2 - A paper requirement and an existing policy answer

A service form requests an original paper receipt. The operative policy explicitly permits a qualified electronic receipt for the same expense class, and an adequate existing interpretation covers the submitted receipt. The handler can apply that interpretation to the submitted receipt. The service owner sends the inconsistent form or implementation to its authorized maintainer for repair.

Change the situation: the operative policy actually requires the original for this class and its purpose is disputed. The handler cannot remove the condition by editing the form. The competent owner receives the requirement question and the evidence about burden and alternatives. An existing permitted exception may be used within its scope; otherwise the current rule supplies the case response until it is validly changed.

### ADM.14:6 - Bias-Annotation

Control advocates can interpret every delay as the price of protection, while service-improvement advocates can interpret every restriction as waste. Recover the governing requirement and examine what the control achieves for the affected cases.

Digital implementations favor conditions that are easy to count. Inspect whether the convenient property is the one the institutional decision needs, and include the participant who bears a mistaken rejection or extra collection task.

### ADM.14:7 - Conformance Checklist

**Recognition.** The control account identifies its purpose and governing source, the competent rule owner, needed claim, qualified checking contribution, consuming decision and failure response, or specifies which of these remains unknown or unavailable and what that prevents. If another party runs the check, who still assesses the risk? How could they find out about a change the check itself would miss and get the control reconsidered in time?

**Assurance for reliance.** Perform any separately required examination under its stated conditions (§4.3). Reuse matching qualified results where permitted. For questions they leave open, examine the valid, violating, uncertain, unavailable or changed-subject cases that bear on the claim at the point of use. For a proposed repair, show how the changed check, rule or response addresses the defect, preserves the protected conditions and gives participants a usable response. Claims of authorization, implementation and observed behavior each need their own grounds.

### ADM.14:8 - Common Anti-Patterns and How to Avoid Them

**The form is the policy** treats a mandatory field as sufficient authority. Recover the operative requirement and its scope.

**The proxy is the protected condition** treats what the test detects as sufficient for the claim the decision needs. Hold the test result fixed. Could the applicable rule give a different answer (§4.2)? Establish the connection or report the gap.

**Faster means better** removes checking without examining its consequence. Compare the permitted alternatives and retained protection.

### ADM.14:9 - Consequences

Handlers can apply settled rules directly, participants receive more intelligible responses and recurring control defects reach the contribution that can be repaired. A valid restriction can remain effective while unnecessary implementation burden is removed.

The inquiry may expose a missing qualified test or unavailable rule owner. Those gaps can prevent a particular change without invalidating every current control or requiring a general redesign.

### ADM.14:10 - Architectural Rationale

The institutional requirement, factual check, administrative decision and enforcing mechanism each have their own conditions and responsible participants. Connecting them explicitly lets a repair stay local and prevents a successful result in one place from acquiring the authority or meaning of another.

### ADM.14:11 - SoTA-Echoing

The May and June laboratories supply the purpose, competent-owner and opaque-refusal failures. In §§4.3–4.6, [FPF A.15.9](https://fpf.tools/A.15.9:4.1) separates what the available answer settles from the specialist work still due. For engineering the control, [SYSE.9][SYSE] applies that distinction and [SYSE.28][SYSE] guides placement, reuse and handling the outcomes.

[OASIS XACML 3.0][XACML]'s decision/enforcement distinction is a bounded technical comparison. It helps keep an unresolved or inapplicable outcome separate from the policy that governs the response; it does not determine a local requirement or turn an enforcement operation into an institutional duty.

Use an adequate existing rule and qualified check directly. Adding another approval or a more elaborate technical block fails when the actual defect is wrong claim correspondence or missing remedy. Locate the defect in the requirement, check, decision, implementation or remedy before choosing a repair.

Reopen the affected arrangement when the protected condition, rule, capable source, test applicability, implementation or observed consequences change. In §5.1 a second image of the same expense exposes a failure of the file comparison. The supplied procedure checks the expense and any reimbursement. Estimating a false-acceptance rate requires observations for the applicable control and population.

### ADM.14:12 - Relations

ADM.7 applies the established check to a case, ADM.8 helps determine whether the action is permitted and ADM.6 returns an unresolved condition. ADM.13 retains the grounds needed for explanation and correction.

[FPF A.15.9](https://fpf.tools/A.15.9) guides the use or request of a specialist result. [SYSE.9][SYSE] applies this to engineering decisions. [SYSE.28][SYSE] helps place a supplied control. ADM.15 supplies the administrative consequence question, ADM.5 updates the affected handling instruction, and ADM.16 governs an authorized transition.

### ADM.14:End

# Part D - Assess and Change the Arrangement

## ADM.15 - Judge Administrative Consequences

**Type:** Architectural

**Status:** Stable

### ADM.15:0 - Use this when

Use this pattern to establish the consequences of an administrative service or compare ways of providing it. A recipient may need elapsed time from the onset of need, a report on access or grounds for retaining or changing a promise, control or provider arrangement. A high closure rate or shorter provider handling time may conceal unusable results, mistaken refusals or work shifted to applicants.

Start with the question and whose service, work or obligation it concerns. Give the supported account of provision, correctness, protection, recovery or participant effort, with its limits. For a requested choice, identify the consequences that distinguish the alternatives. If evidence is missing, identify the conclusion it prevents.

Use adequate current evidence directly. A known protection breach or supported case defect can justify its applicable response without waiting for a new dashboard. Use the measure and population appropriate to the question.

### ADM.15:1 - Problem frame

The practitioner is assessing a service or proposed change for an identified population, arrangement and period. Relevant participants include recipients, handlers, specialist providers, those responsible for recovery and others whose work is displaced.

The service's result is institutionally defined. A legitimate refusal can be a correct disposition while the requested condition remains unprovided. A technically successful action can still be unauthorized or unusable. The enabled business work has its own outcome, as ADM.1 establishes.

The question determines the evidence needed. Describing this week's observed cases, forecasting a future service level and claiming that a redesign caused improvement are different questions.

### ADM.15:2 - Problem

Service reports often count completed tickets and average their duration. Requests abandoned before registration, unresolved cases and participants who supplied unrecorded effort disappear from the account. A local gain is then presented as a whole-service improvement.

Financial and time claims can drift too. Freed staff minutes are reported as cash savings even when no payment changes, or a faster administrative service is credited with the success of the business activity it enabled. These claims can lead the decision maker to retain the wrong arrangement.

### ADM.15:3 - Forces

| Force | Tension |
| --- | --- |
| Relevance | Gather evidence whose attainable contribution to the requested finding or choice justifies the burden. |
| Population | Completed cases are easy to observe, while excluded, abandoned and unfinished needs may reveal the decisive loss. |
| Several consequences | Speed, correctness, protection, effort and money can move in different directions. |
| Claim strength | A descriptive contrast can be useful while causal and population-wide claims need stronger support. |
| Authority | An observer can reveal a trade-off without having authority to relax a protected condition or change the service. |

### ADM.15:4 - Solution

*Who needs to establish or decide what? → Whose attempts could the records miss? → What did each participant receive or have to do? → Which events start and end the wait? → What would change the comparison? → What can we conclude or remedy now?*

#### ADM.15:4.1 - Identify the question, service result and affected population

State who needs the answer, the claim or choice it concerns, the period it covers and when it is needed. Recover the applicable service promise, eligibility and permission conditions, protected interests and actual condition the recipient needs.

Define the cases or attempts relevant to that use. Include unfinished and abandoned cases, repeated attempts and pre-entry failures where omitting them changes the conclusion. For a count, state its unit and link repeated attempts when the unit is the request.

Trace how a request gets into the register. At each step where an attempt could disappear, look for evidence independent of registration, such as a report to the help desk. Match repeated attempts before counting requests. For evidence of a participant’s experience, use their account or ask them when the enquiry is needed and permitted (§4.4). If that evidence is unavailable, state what it leaves open. Evidence of one omitted attempt can disprove completeness before we can estimate how many are missing. Preserve that limited finding while deciding what further evidence matters (§5.1). For a required share of requests receiving provision, first use the terms to decide which requests count. Can an independent source bound how many further distinct requests in that population escaped the count? Add the limit to the count of distinct requests. For a nonempty population, divide the number known to have received provision by the cutoff by this upper bound on the total. The actual share is at least that high. Do the same with counted requests known to lack provision then, including a correct refusal only when the request belongs in that population and the result counted is provision. Subtract that fraction from one for an upper bound on the share served. Neither count can fall as we add omitted cases. When the entire range settles a threshold question, further counting may still matter for individual remedies.

#### ADM.15:4.2 - Choose observations for the requested finding or decision

Use existing [OPS.12 through OPS.15][OPS] and [OCE.13][OCE] results when they match the administrative question. Use the following questions to identify the consequences relevant to this use.

| Question | Necessary distinction |
| --- | --- |
| Was the condition supplied? | Promised usable effect versus approval, instruction or local closure. |
| Was the handling correct? | Legitimate refusal, mistaken refusal, unsupported approval and unresolved condition. |
| Was a restriction preserved? | Authorized use versus a successful action outside its permission or required protection. |
| What happened after failure? | Recovery, repeated work, unknown effect, abandonment and work shifted to another participant. |
| What time and effort changed? | Elapsed delay, each participant's work, interruptions and displaced work. |
| What financial consequence matters? | Actual or conditional payment, released capacity and the receiving use of that capacity. |

Use the qualified domain result for a substantive correctness or protection claim. A satisfaction response reports the participant’s experience. To establish compliance with a rule, compare its conditions with the facts and decision in the case.

#### ADM.15:4.3 - Make timing, counts and comparisons interpretable

For each chosen quantity, recover the subject, unit or category, observation period, inclusion rule and source. Ratios need a numerator and denominator; durations need a start, end and treatment of unfinished cases. OPS.15 supplies this observation discipline.

For the laboratory shorthand `T+N`, choose the start T for the receiving question. For need-to-result delay, use evidence of when the recipient needed the result. For registered handling, use the time the identified request entered the service’s register. Name the selected event, its source and its supported time or interval. Keep the time of a report separate from the onset it reports. If the question instead concerns delay after a request became eligible or an action became permitted, identify the applicable rule, relevant facts and event that met its condition. A reported need alone does not establish that condition.

On a common clock, when both durations end at the same event, subtract registered handling time from need-to-result time. The common end cancels, leaving registration time minus the onset of need. If times are uncertain, take the range of this difference over jointly possible pairs of starts. Treating the same uncertain end as two independent observations can widen the range unnecessarily. If the end events differ, calculate both durations in each possible history and compare them there. In that same history subtract the difference between the starts (registration minus onset of need) from the difference between the durations (need-to-result minus registered handling). What remains is the first end time minus the second.

Define the usable ending condition and the evidence for its time. State the time unit and calendar. Retain missing times as unknowns or give supported bounds. For an unprovided result, report elapsed time to a stated observation cutoff with its unfinished status (§5.3). N measures elapsed time. Account separately for provider and recipient labor (§5.2).

Could a new recording rule shorten the measured interval with no change in the service? Keep the history of the recipient’s need and the provider’s work fixed. Apply both rules to that history and compare which cases and which parts of their delay each includes (§5.3).

To judge an improvement, interpret a shorter duration alongside correctness, protection, recovery and effort. If immediate provision is proposed, judge its feasibility and value under the service’s conditions.

Align definitions and conditions before comparing arrangements or periods. Preserve material differences in case mix, eligibility, staffing, concurrent changes and missing observations. Recalculate on a common basis when the source permits; otherwise state the narrower comparison.

#### ADM.15:4.4 - Obtain or reuse proportionate evidence

Begin with existing case records, provider effects, qualified checks and participant observations. Match their scope and time to the current question. A recent report can contain old data; two records can repeat the same omission.

Make any required observation. Seek an additional one only when its attainable answer can change the choice or improve the grounds for a required finding enough to warrant collection and participant burden. Use permitted sources and avoid exposing identities unnecessarily.

Keep a walkthrough estimate, observed count, participant report, forecast and causal explanation distinct. [OCE.13][OCE] supplies the corresponding consequence comparison. To attribute a change to the service arrangement, use a comparison or investigation capable of distinguishing that effect from other explanations.

#### ADM.15:4.5 - Return the supported consequences for their intended use

Report what the available evidence establishes about the service and affected participants. When comparing arrangements or periods, state what improved, worsened, stayed the same or remains unknown. Preserve valid restrictions and obligations before comparing optional gains. If an alternative would breach a restriction or obligation, establish whether it can be changed and by whom. Count on the alternative only for uses the terms in force at the time permit (§§5.1–5.2).

For a financial choice, use [OPS.14][OPS] with the alternatives and horizon of that choice. Freed capacity has a financial consequence only through the relevant avoided payment, supported additional use or other qualified receiving account. A revised forecast does not grant spending authority.

Return the finding or comparison, its scope and remaining uncertainty to its intended recipient. For a requested decision, identify the supported choice or proposal and its required authority, or state which missing evidence or decision prevents a choice. An established defect may warrant a bounded repair while a broader effect remains uncertain. Use ADM.14 for a control, ADM.11 for a provider connection or ADM.16 for a transition when that work is needed.

Stop optional collection when further detail would not improve the answer or its grounds for this or another identified use. Reopen only the affected claim when the population, rule, promise, evidence or arrangement changes.

### ADM.15:5 - Archetypal Grounding

#### ADM.15:5.1 - The portal reports closure and misses twenty requests

A requester reports repeated failure to submit the access form. That alerts the service owner to requests missing from the portal (§4.1). How many distinct requests are there? For a constructed weekly account, a service owner identifies 100 distinct access requests from the portal, help channel and a bounded requester follow-up. Repeated attempts are linked to their original request. The account's cutoff is the requested-use date for this cohort.

Eighty requests reached the portal. Sixty received the promised usable access. Ten received refusals; a qualified case review under policy P establishes that six followed P and four were mistaken. Ten other registered requests remained open without provision at the cutoff. Twenty additional requests encountered entry failure and never reached the portal; their eligibility and possible eventual outcomes are not established by that failure.

| Observed group | What the account supports |
| --- | --- |
| 60 with usable access | Confirmed provision for those requests under the examined conditions. |
| 6 refusals consistent with P | Correct negative dispositions; the requested access was not supplied. |
| 4 refusals contrary to P | Specific handling defects with their applicable correction or remedy. |
| 10 entered but still unprovided | Open outcomes requiring their own timing, reason and next-action account. |
| 20 entry failures | A material omitted population; failed entry does not itself prove ineligibility. |

A report of 70 closed portal requests out of 80 is arithmetically consistent with the local closure convention. The broader evidence supports 60 confirmed provisions and six correct refusals as different result kinds.

The service owner can act on the four established mistaken refusals through the applicable case procedure and investigate the entry failure affecting the omitted group. The evidence still does not establish that the portal caused every failure or that the next cohort will have the same proportions. Shortening the queue would still leave the obligation to address those refusals (§4.5).

#### ADM.15:5.2 - Freed provider time and additional applicant work

A walkthrough compares two feasible handling arrangements for the same stated expense class. Its scoped estimates are 10 provider minutes and 3 applicant minutes per case in the current arrangement, versus 6 provider minutes and 9 applicant minutes in the proposed self-service arrangement.

Under that estimation basis, provider effort falls by 4 minutes while applicant effort rises by 6. The estimated combined labor rises from 13 to 15 person-minutes. This sum is meaningful only for the declared labor boundary and compatible units; it is not elapsed service time or a financial net benefit.

Suppose no staffing payment changes within the decision horizon. The freed provider time may still be useful for another supported service, but it is not automatically a cash saving. OPS.14 asks what actual payment or displaced use changes. The authorized decision maker checks that each option respects the service rules and promises, then weighs the value of any other use of the time against the extra work for applicants.

Return to §§4.3 and 4.5. The walkthrough estimates the effects under the stated assumptions. Use adequate evidence to select or retain an arrangement. If important uncertainty remains, weigh what a feasible observation could establish against the burden of obtaining it.

#### ADM.15:5.3 - How much waiting does the register omit?

For a constructed access example, the owner wants to see how much delay a registered-handling report leaves outside its scope. Use elapsed hours on a 24-hour calendar. All dates are in October 2026 and all times are UTC+03:00. In an interview at 16:00 on 5 October, Noor reports that the need for document D began between 09:00 and 10:00 that day. The portal log records registration at 09:00 on 6 October. The selected usable end is the first confirmed successful read under Noor's valid grant: a test with Noor and the archive log establish it at 12:00 on 7 October. If the commission instead concerns readiness to read, the successful read establishes availability by that time. Earlier configuration evidence could establish an earlier start of availability.

| Duration question | Selected start and source | Elapsed time to that usable end |
| --- | --- | --- |
| Need-to-result | Noor's reported onset, 5 October 09:00–10:00, retained separately from the interview's 16:00 timestamp. | 50–51 hours, conditional on that reported onset interval. |
| Registered handling | Portal registration, 6 October 09:00, from the request log. | 27 hours. The 23–24 hours from reported need to registration are outside this clock. |

To answer how much elapsed time registration left out, compare the two starts. The difference is 23–24 hours for any common ending event. If the need is known only to have arisen no later than registration, its time to the confirmed read is at least 27 hours, even though the exact duration remains open. If the access test instead established that provision was still unfinished at the 7 October 12:00 cutoff, the account would show 50–51 hours since the reported need and 27 hours since registration, both to that cutoff. Neither would be reported as a completed-result duration.

Suppose the portal starts registering requests only when a handler first takes them up, in this case at noon on 6 October. The registered duration drops from 27 to 24 hours. Noor waited just as long. Return to §4.3 before crediting the service with a gain of three hours.

### ADM.15:6 - Bias-Annotation

The provider's boundary and successful cases tend to dominate reporting. Include relevant non-entry, refusal, unfinished work and recovery before treating a local indicator as the service's result.

The observer can also collect excessive detail or convert every uncertainty into a study. Bound collection by the requested finding or decision and retain any supported local action even when a wider claim remains unknown.

### ADM.15:7 - Conformance Checklist

**Recognition.** The account names the question, institutionally defined result, observed population and material consequences for affected participants. It distinguishes usable provision, correct refusal, uncertainty, elapsed time, labor and financial effect.

**Assurance for reliance.** Trace a count or duration used in the answer to its population and source. Account for omitted or unfinished cases where they affect the conclusion. Check comparability and the qualified basis of correctness claims. Obtain stronger domain, forecasting or causal evidence only for the stronger claim actually being made.

### ADM.15:8 - Common Anti-Patterns and How to Avoid Them

**Closed requests define success** erases unusable provision and legitimate versus mistaken refusal. Distinguish the results the question concerns.

**The clock starts when the queue sees it** hides earlier service waiting. Use the receiving boundary and state excluded time explicitly.

**Minutes saved are money saved** skips the actual payment or use consequence. Apply the financial comparison for the real horizon and alternative.

### ADM.15:9 - Consequences

The recipient can obtain a dated account of service outcomes, participant effort and unresolved cases within the stated population. When a decision is needed, a supported benefit can justify retaining the arrangement or a specific loss can justify a correction, even while a wider effect remains uncertain.

The cost is reconstructing a sufficient observation boundary and, sometimes, obtaining qualified correctness evidence. The result can remain partial. A bounded comparison is more useful than a precise aggregate that answers another question.

### ADM.15:10 - Architectural Rationale

Administrative consequences attach to different subjects: the recipient's condition, a decision's correctness, a restriction, a person's work and a financial account. Their correspondence supports comparison, but it does not make their measures interchangeable. Keep each measure attached to its subject and the question it answers.

### ADM.15:11 - SoTA-Echoing

The May laboratory's T+N discussion and the dependent ADM source pack contribute the delay question and its reliability and burden conditions. [OPS.15:4.2 through OPS.15:4.3][OPS] supplies the operational start, end, source and uncertainty discipline used in §4.3. The laboratory’s aspiration of immediate provision concerns speed. For a claim about better provision, consider how any change in delay affects the required service, reliability and participant burden.

Sections 4.2–4.4 draw on [OPS.12 through OPS.15][OPS] for burden, commitments, financial comparison and observation, together with [OCE.13][OCE] for bounded consequence claims and actual causal-use limits. The TameFlow sources contribute through those qualified operational instructions rather than a universal profit or single-metric rule.

A dashboard of completed requests can suffice for a completed-request question. It fails for the broader service when entry failures, mistaken refusals or shifted effort affect the finding or decision. Sections 4.1–4.5 therefore preserve the actual population and unlike consequences. The [2025 shared-service cost review's author-institution abstract][SSC] also cautions against a general cost-reduction conclusion from weak or unclear company-wide baselines; its full article is not used here.

Reopen only the affected comparison when the rule, population, service boundary, evidence or question the account serves changes. The constructed counts and estimates demonstrate interpretation; they do not establish organizational effectiveness.

### ADM.15:12 - Relations

ADM.1 distinguishes the enabled work and administrative condition. ADM.7–ADM.10 supply relevant correctness, permission, effect and reconciliation results, while ADM.13 keeps needed grounds recoverable.

[OPS.12 through OPS.15][OPS] and [OCE.13][OCE] supply the actual consequence and measurement instructions. When a change is warranted, the authorized owner can use the findings to repair a control through ADM.14, a provider join through ADM.11 or a selected arrangement through ADM.16.

### ADM.15:End

## ADM.16 - Decide Whether and How to Change an Administrative Arrangement Without Losing Open Cases

**Type:** Architectural

**Status:** Stable

### ADM.16:0 - Use this when

Use this pattern when you need to assess or decide whether to retain or change an administrative arrangement, or carry out an authorized change, and existing cases, grants, obligations or records could be affected. A new allowance policy, provider or portal can leave earlier requests governed by different conditions.

Start with the change under consideration and any case whose treatment it could affect. If you have only a reason to reconsider the service, follow the case that raised it or trace a use that could be affected. A duty still owed or a right someone could exercise can show where to start even when no request has arrived (§§4.1–4.2). An assessment can finish with the treatment an open case would require, the time a change would take or a consequential uncertainty. If a choice is requested, give the supported retention decision, proposed change or authorized transition. State when it applies, what it depends on and who may carry it out. For implementation, distinguish what has been carried out from what remains.

Use the current arrangement directly when adequate evidence supports continuation under its applicable authority. For an ordinary request under settled terms, apply the existing handling instruction.

### ADM.16:1 - Problem frame

The practitioner is considering or implementing a change to a policy, control, provider arrangement, handling instruction or supporting system. These objects can change separately. A revised form does not necessarily change the institutional rule; a rule change may require changes in several providers and records.

Open work can depend on several effective regimes. The relevant grouping may follow the date of an authorization, the date an obligation arose, a participant's valid election or another condition supplied by the transition decision. Use the date or condition specified by the applicable rule to assign a case to its group.

The policy owner or other competent participant decides the institutional change. The service owner and providers arrange its application and recovery. Preparing the proposal, authorizing it, performing the change and establishing later usable provision remain different results.

### ADM.16:2 - Problem

A service switches to a new form or rule and treats every visible request as new. Earlier promises, valid grants, pending effects and disputes lose their governing conditions. Alternatively, the old arrangement is retained indefinitely because nobody identifies which remaining uses actually need it.

Staff may have received the new instruction even though later handling does not distinguish an ordinary case, a legitimate old-regime variant and an erroneous workaround. A successful rehearsal is then reported as established independent retention.

### ADM.16:3 - Forces

| Force | Tension |
| --- | --- |
| Improvement | A proposed gain can justify change, while adequate current practice may be the better continuation. |
| Institutional continuity | Existing cases can retain different conditions until an authorized decision changes them. |
| Operational feasibility | A valid policy needs capable providers, usable instructions and supported coexistence or recovery. |
| Historical use | Stopping new requests differs from ending obligations or disposing of records. |
| Learning | Publication and coached success can support change without establishing later independent use or its cause. |

### ADM.16:4 - Solution

#### ADM.16:4.1 - State what could change the continuation decision

Recover the current arrangement, observed consequences, relevant commitments and protected conditions. Use ADM.14–ADM.15 results when they answer the live control or consequence question.

If no change has been proposed, follow an affected case under the current arrangement. Compare what each participant receives and does with what they need or would like to achieve. To explore a difference, trace it back to the rule, handoff or means that could change it and try that change on the case (ADM.11 and ADM.14). Compare retention with the changes worth considering. Trace what could prevent the change to a missing input, permission, action or means of providing the service. If the current arrangement already serves the intended use and meets the applicable rules and commitments and the proposed gain does not warrant its burden, the authorized decision maker can retain it on adequate existing evidence. Do not commission a new trial merely to justify continuing what is already supported.

For a change proposal, identify the object and intended difference: rule, control, provider, instruction, record or software. Use [FPF A.3.1.MV](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) only when maintaining an actual method variant or repertoire is the question. Changed wording, technical support or institutional authority does not by itself establish a new method.

#### ADM.16:4.2 - Recover affected uses and institutional conditions

Identify the materially different open and foreseeable case groups, active grants, obligations, unresolved effects, disputes and required historical uses. Try withdrawing the old service. For each remaining commitment and review right, establish when someone might still call on it. If it has no known end, what continued support or authorised settlement would allow the old service to close? Look for uses that would then lack a provider, decision or record, including cases outside the active queue. For example, a quiet week may precede an outstanding annual payment.

For each group whose treatment or protected conditions may differ, recover the old conditions, intended new result, relevant authority and the fact that will determine its treatment. Preserve an unknown cohort classification when that determining fact is unavailable. Before acting, check what that step would settle and which choices it would close (§5.1). If at least one classification is possible and all justify the same present action, check that it preserves the participant’s remaining choices and that the required checks are complete. It can then proceed on the common grounds. Retain any separately required classification or record.

Use ADM.2–ADM.3 to establish the relation or its effective conditions when needed and ADM.13 for required record use. An inventory label is not evidence that a grant expired, an obligation ended or a disputed claim was resolved.

#### ADM.16:4.3 - Obtain the competent transition decision

Use an applicable transition decision already in force. Where one is needed, obtain it from the participant authorized to adopt the change and decide which conditions apply to each group, or identify what remains undecided. Obtain the qualified legal, tax, contractual, security or other contribution only where that substantive question matters and is not already adequately answered.

State when the decision takes effect, which cases it covers and any permitted election, exception, coexistence or termination. Apply those conditions to the known case facts and identify any missing fact that affects the action or a separately required determination.

Keep a proposal, authorized decision and implementation distinct. Until a valid decision changes an existing condition, the handler continues to apply the condition that governs that case. An internal forecast or deployment date does not revise a participant's right or obligation.

#### ADM.16:4.4 - Make one authorized next increment executable

The service owner arranges the providers, supported instructions and records needed for the selected transition. Identify what each provider will hand over, what the next provider or participant needs to continue and which terms apply to that case. Name the affected participants, action, required permission, completion evidence and recovery boundary.

Use [SYSE.29][SYSE] when technical provision changes or is retired. Retaining an old path, restoring an executable, restoring data and repairing forward have different conditions. A rollback option is usable only if it preserves the relevant state and obligations.

Explain the change where participants act. Give the applicable instructions and show how to establish the facts that select among them. Where those facts may be unavailable, show what can proceed under all remaining regimes (§4.2) and how to reach support in time for any choice still open. Establish that the provider has the capability needed for the new work before relying on it.

Preserve independent unaffected work. For an uncertain payment or other consequential effect, use ADM.9–ADM.10 to establish what occurred. If the effect remains unknown, hold any repetition, conversion or disposal that could duplicate the effect, disrupt the recipient’s condition or destroy evidence needed for recovery.

#### ADM.16:4.5 - Establish the receiving use and its important failure branch

Before extending a change to further cases, use applicable evidence from the receiving work. Perform any trial or clearly labelled rehearsal required by its governing method, covering the ordinary, earlier, permitted-variant or unresolved cases relevant to that use.

For a claim of provision, establish that the receiving participant obtained the promised condition. A completed conversion job establishes only the conversion it performed. Identify the observation that would stop expansion or require repair, and who can authorize the corresponding continuation.

When the remaining question concerns staff handling the administrative cases independently or retaining that ability later, name the handling practice, staff, applicable rule and interval. State the behavior the evidence must establish: correct ordinary disposition, recognition of the relevant legitimate exception, and a usable return for an unresolved condition, including the competent source where known. If staff must identify the exception, would the referral itself give it away? Use evidence of what alerted them in the ordinary flow of work. Where their job begins on referral, establish how they decide what to do with it.

Reuse adequate existing observations within their scope. When you have a choice, weigh what further evidence could change in your finding about staff performance or your decision to extend the change against the cost of obtaining it. Publication, attendance and coached performance leave independent later handling and the cause of improvement open.

For the decision about continuing the service, use the evidence above. To establish how staff acquired, changed or passed on a way of handling cases, use [FPF C.36.MC](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture) §§4.4–4.6. Two handlers can reach the same decision by learning from one another, following a common instruction or working it out independently. What could each learn from each source before deciding? Compare the attempts you can recover before and after any contact. Trace the step in question into later work, including what reached the next shift. If support changes, identify what it used to supply. For each decision, show how to obtain the relevant facts and apply the rule with the skills and help that will remain. Trace what the next shift could recover in turn. Use evidence of staff decisions and handovers for a claim about actual use or transmission.

#### ADM.16:4.6 - Complete the selected scope and state what remains

When implementing a transition, apply the authorized disposition to each materially different remaining use: continued bounded support, qualified transfer, an adequate outside result or an authorized end with its consequences understood.

Separate cessation of new requests, withdrawal of a served interface, ending an undertaking, restricting access and disposing of records. ADM.13 supplies the record-use question. A disabled button or quiet queue does not establish that every obligation and historical use has ended.

Return the result for the task. For an assessment, give the consequences or conditions established, their scope and any remaining question. For a proposal, also identify the decision it needs. For a chosen transition, report the change actually completed, uses still supported and cases or responsibilities still open. Reopen the affected conditions when new evidence changes their grounds.

### ADM.16:5 - Archetypal Grounding

#### ADM.16:5.1 - An allowance begins while earlier journeys remain open

A service owner proposes replacing receipt-by-receipt handling with a travel allowance. The authorized expense-policy owner, using the needed qualified inputs, adopts the following transition for this constructed case:

- Journeys authorized before 1 November retain the earlier receipt-based terms unless the traveller makes a valid election under the rule below.
- Journeys authorized from 1 November use the specified allowance.
- For a journey authorized before 1 November, the allowance applies if and only if both conditions are met before disbursement. The traveller’s election must be recorded and the required confirmation obtained.
- Existing unresolved payment effects and disputed claims retain their applicable recovery and record conditions.

The expense-policy owner’s decision establishes the applicable terms. The service owner now arranges how providers will handle the cases under them.

| Case | Applicable continuation under the supplied decision |
| --- | --- |
| Journey authorized on 28 October, performed on 3 November, claim submitted on 6 November | Use the earlier terms when there was no effective election. Apply the allowance for a valid election. If the election records are unavailable, keep the regimes still possible for this case. The submission date does not select the new regime. |
| Journey authorized on 2 November | Use the allowance instruction with its applicable eligibility and payment conditions. |
| Journey authorized before 1 November, with both the election recorded and the required confirmation obtained before disbursement | Apply the allowance. When reviewing the handling, distinguish this permitted exception from an error in applying the receipt rule. |
| Authorization date or election basis cannot be established | Check the authorized action, amount, timing and required records under the regimes still possible. Disbursement ends the opportunity to elect. Check whether the traveller is still entitled to make that choice before paying, even if the amounts agree. Proceed only if all still possible regimes allow the same payment and doing so respects the traveller’s remaining rights. Seek further evidence when the disposition differs or when identifying the governing regime is itself due. |
| Payment instruction already issued, effect unknown | Recover evidence of that attempt’s effect. Hold a further payment or conversion that could duplicate it while the effect remains unknown. |

The provider's initial proposal disables the receipt route on 1 November. The case comparison shows that the route still serves an authorized population. The responsible parties arrange bounded old-regime support or a qualified replacement that preserves its required inputs, decisions and recovery. Keep the earlier terms usable for that population, through the existing route or its qualified replacement.

A receiving-use trial exercises one old-regime claim, one new-regime claim and the relevant election or unknown-effect branch. Its observations qualify receiving use in the cases exercised. A successful data import establishes the technical result of that operation. Historical grounds and active disputes remain retrievable under ADM.13.

#### ADM.16:5.2 - When can we continue with the same handlers, and what do we know about a substitute?

Suppose adequate current observations show that two handlers apply the adopted authorization-date rule, recognize its permitted election and return an unknown decision to the issuing office without the instruction's author choosing the answer. For continuation with those handlers under the same conditions, the responsible owner can use that evidence and retain the arrangement.

Now a different receiving use requires a new relief handler to work independently. Existing attendance at a presentation does not answer that question. A bounded practice exercise is feasible before the assignment, and its result can change the supported work the handler receives. The maintainer chooses a case where authorization and submission fall on opposite sides of the change date, with the evidence needed to apply the terms or identify the missing decision. Let the handler decide and explain the result with the ordinary instruction before offering any hint. This can establish how the handler deals with a case once selected. To establish independent detection in a mixed workload, include the choice of which cases need a closer look.

A correct result supports that observed application with the available instruction and prior preparation. It does not isolate the cause of success or establish long-term retention. Correct the decision if the handler used the submission date in error. Before changing the instruction, support or training, establish which contribution failed. A one-off error can occur even with an adequate rule and a capable handler. A legitimate election under the transition rule must remain distinguishable from that error.



### ADM.16:6 - Bias-Annotation

Change advocates can privilege the new arrangement's visible users and overlook old cases, disputes or infrequent recovery. Defenders of the old arrangement can treat every reference to it as a live dependency. Recover the actual use and its governing condition.

Do not infer independent understanding from staff compliance or repeated use alone. Name the behavior, population and interval the evidence covers.

### ADM.16:7 - Conformance Checklist

**Recognition.** An assessment identifies what retaining or changing the arrangement would mean for the cases in scope, including the applicable terms or material uncertainty. A retention decision gives its grounds. A change proposal or transition identifies the object, the applicable authority or decision still needed, affected case conditions and any continuing uses. Distinguish proposed provider actions from those authorized and performed.

**Assurance for reliance.** For a proposed transition, check the treatment of relevant old, new, permitted-variant and unresolved-effect cases. For a claim about implementation, establish which action was carried out and its result. For a claim about receiving use or recovery, check the corresponding outcome and scope. For an independent-handling or retention claim, use observations that test that claim in the named population and interval; reuse adequate current evidence.

### ADM.16:8 - Common Anti-Patterns and How to Avoid Them

**New form, new terms for everyone** changes institutional conditions through a software date. Apply the authorized rule for assigning cases.

**The old queue is empty, so everything can be deleted** confuses present traffic with remaining obligations and record uses. Give those uses their own supported disposition.

**Training happened, so the practice is retained** substitutes an event for later independent behavior. Establish the particular claim about use or retention that the recipient needs.

### ADM.16:9 - Consequences

An organization can improve an arrangement while keeping open cases, effective permissions and historical grounds intelligible. Adequate current practice can also continue without unnecessary trial work.

The cost is temporary coexistence, qualified recovery or additional support where the transition actually needs it. Some uses can remain unresolved. Report the dispositions and limits that apply to them.

### ADM.16:10 - Architectural Rationale

Changes to rules, instructions, providers, records and technical systems have different effects on current work. An authorized transition connects those changes through the conditions governing actual cases. Evidence supporting continuation can justify retention. To establish a particular implementation result, use evidence of the change at issue, such as a completed conversion, an effective grant or a handler’s observed use.

### ADM.16:11 - SoTA-Echoing

The laboratories and ADM source pack distinguish changes to rules, service instructions and performed work. Evaluate the changed service by the work it enables and the burden it places on participants.

This administrative transition draws on the instructions for use, coexistence, receiving results and retirement in [SYSE.29][SYSE], with ADM's explicit grants, obligations, case cohorts and competent transition decision. [FPF A.3.1.MV](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) preserves the distinction between a method variant and changes to description, support or other governed objects.

[FPF C.36.MC](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture) §§4.1 and 4.4 help establish who can do which work over what interval and with what assistance. ADM.16 §4.5 applies these distinctions to case handling under the governing rule. An account of how the practice spread can need revision even when the service can continue unchanged. When further inquiry is optional, weigh what it could establish for the explanation or decision against its cost (C.36.MC §4.3). Present success can leave later retention and the effect of a change open. Use C.36.MC §§4.5–4.6 to study transmission among administrative staff. The same inquiry applies in Method Engineering when practitioners share ways of constructing, checking and revising methods.

Retaining the arrangement can suffice on adequate current evidence. A technical cutover on one date can support several regimes. Apply the authorized terms separately where authorization dates, valid elections, unresolved effects or record duties distinguish cases, as in §§4.2–4.6.

The historical TameFlow contributions are reused through qualified operations instructions, including revisable readiness and commitments. Reopen the affected decision when the rule, population, evidence, capability or actual transition consequence changes.

### ADM.16:12 - Relations

ADM.14–ADM.15 supply control and consequence questions; ADM.2–ADM.3 establish relevant participants and effectivity. ADM.5 carries the changed reusable instruction, ADM.11 connects providers, and ADM.13 preserves required record uses. Use ADM.6–ADM.10 to continue individual cases under the terms that govern them.

[SYSE.29][SYSE] governs technical transition and retirement. If alternative providers or arrangements need comparison, use [FPF C.38](https://fpf.tools/C.38) to compare complete ways to obtain the administrative result (ADM.11 §4.5). Use [SYSE.24][SYSE] for the project’s choice of how to obtain an engineering result. [FPF A.3.1.MV](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) helps maintain a method variant when the change concerns the method itself. Use ADM.16 §4.5 to assess independent handling and [FPF C.36.MC](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture) to investigate how a way of working spread or persisted in the practice. These contributions leave the institutional transition decision with its competent owner.

### ADM.16:End

# Organization Administration Principles Framework Sources and Edition Notes

## ADM.Sources:1 - Edition, external source states and refresh

This is the first edition of the **Organization Administration Principles Framework**, with reference code **ADM** and fifteen patterns: ADM.1–ADM.11 and ADM.13–ADM.16. It offers prospective practitioner guidance for administrative conditions, cases and arrangements under the actual rules of the organization. Its constructed cases illustrate the instructions. A claim about a particular service’s effectiveness needs evidence applicable to that service.

Cite the framework name, edition date and PatternID. When the wording or source basis matters, include a permanent link to the file at the commit you used or to an accessible archived copy. A pattern address continues across editions only while its practical answer continues. The ToC's Part and position locate the current presentation.

Copyright © Anatoly Levenchuk. The original framework text and worked examples are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The [licensing notice (Licensing FPF and its DPF publications)](https://github.com/ailev/FPF/blob/main/LICENSING.md) states the scope and attribution terms. Referenced third-party works retain their own terms.



### ADM.Sources:1.1 - External source states and refresh

Use the following source states when checking a source change or reconstructing this edition's basis. The [applied-instruction table in ADM.Reference:7](#admreference7---applied-framework-instructions) and the [source arguments below](#admsources2---administrative-source-contributions-and-access) identify the relevant sections, their contributions and limits. The hashes identify the source texts.

ADM relies on the cited FPF relation, permission, evidence and structure distinctions and on the named OPS, OCE, SIE, SYSE and Core's Method-development family instructions for their stated receiving uses. If a relied-on contribution changes or is withdrawn, recheck the ADM instruction or use that depends on it.

| External source text | SHA-256 of the relied-on source state |
| --- | --- |
| [FPF A.6.REL][REL] | `7cc6e809db555cfda2f2d9373614810fff7f4cd411218f94b5a1e3a1315bf89f` |
| [FPF A.2.8.PER][PER] | `c940642c546f44de1e4ec1a139a78fe6757f377ba2a7762d688074f2deaf6bc7` |
| [FPF C.32.MWA][MWA] | `4cc2acb560b37dff68a9f6607b1957d373f4ee3968940d77309d59c032aab4be` |
| [FPF A.10][A10] | `376994b9f2837d55724e83cc9c1b6d798c6f139abbd6adbe01a614c1f3bcfea4` |
| [FPF B.3][B3] | `d9b76ef38ce2f46339fe7bd10bf88a3d77ba499a1497f54ea19009496786748b` |
| [Operations Management (OPS)][OPS] | `3db33a91206c05eb21b83b51a613e1cbfb73a5925338b95fd968a4e64d548bbe` |
| [Organization Change Engineering (OCE)][OCE] | `768881ebd8655e9736f49c5d01c53816d22cfb897b8f728c2a6928203b8c9bf4` |
| [Semantic Integration Engineering (SIE)][SIE] | `24caed612eaec96e21b59062bf6c8e6df081b75485b4a3eea00c8756c4845a31` |
| [Systems Engineering (SYSE)][SYSE] | `d82c411414e50a001fa9f018b1b8c1039e701435e8cf1b6d8242b229ffed7b87` |
| Method Engineering (historical source state) | `c7f791f9f6f7ef9899f287335204a2727e35a4bf4a54b611e174c9f79dd5076c` |

A changed source file calls for comparison of the relied-on sections. Unchanged contributions remain usable within their conditions. If a needed external instruction or its source cannot be recovered, identify what cannot be established and which questions can proceed. For a local decision or action, use the organization’s governing rule and the applicable authority.

Revisit an affected pattern when use exposes an unclear action, a missed case, unsupported evidence or an excessive burden. Revisit the connected explanation when an individual result no longer supports the next question it promises to answer. A changed source meaning, organizational rule, population or operating condition reopens only the claims that depend on it. The relevant pattern's source return and stopping conditions identify the first place to work.

## ADM.Sources:2 - Administrative source contributions and access

The administrative cases in this publication apply the source distinctions below to the facts supplied in each example.



### ADM.Sources:2.1 - Administration laboratories and synthesis

The dated laboratory transcripts and ADM-Lab synthesis are working source materials whose full text is not available through this edition. The entries identify the passages used and the administrative instructions they inform.

- **Administration laboratory, 1 July 2023.** The transcript, especially 11:56–14:59 and 20:37–30:49, distinguishes the journey, work at the destination and administrative case; 30:52–42:21 develops participant and payment descriptions. ADM.1 and ADM.4 retain the subject and participant distinctions; ADM.9–ADM.10 connect them to usable provision and reconciliation. Apply those distinctions under the rule governing the case.
- **Administration laboratory, 27 May 2023.** The transcript, especially 14:53–19:40, 49:40–64:24 and 69:14–77:50, connects controls to their purpose, distinguishes relation state from records, and examines usable provision. ADM.2–ADM.3 distinguish the effective rule and the facts a record can support; ADM.6–ADM.9 apply the competent-check, permission and usable-provision questions. The T+N discussion at 69:14–77:50 supplies ADM.15's qualified elapsed-delay question.
- **Administration laboratory, 17 June 2023.** The transcript, especially 44:18–56:43 and 62:15–78:22, separates developing a service from using it and connects substantive judgments, execution and exception resolution. This supports the Architectural Reference's design/handling distinction, ADM.2's competent return and ADM.5–ADM.6's reusable instruction and exception resolution. ADM.11 and ADM.13–ADM.16 extend the corresponding provider, record, control and transition questions.
- **ADM-Lab source pack v0.1, 15 July 2026.** The synthesis, especially §§13–21 and 23–27, qualifies the earlier discussions. Section 15 supports the same-subject/participant-account comparison; §§20.1–20.2 propose the T+N delay question and qualify speed by reliability and participant burden. ADM.15 uses OPS.15:4.2–4.3 to make the selected start, usable end, source and time uncertainty recoverable. The pack develops and clarifies the laboratory discussions. Both draw on the same source material.

## ADM.Sources:3 - Accounting representations and TameFlow

- **Partridge and colleagues, Thoroughly Modern Accounting: Shifting to a de re Conceptual Pattern for Debits and Credits, 2018.** Published in *Advances in Conceptual Modeling, ER 2018*, LNCS 11158, pp. 134–148; [public bibliographic record and abstract][PARTRIDGE-A], DOI 10.1007/978-3-030-01391-2_20. The consulted preprint, PDF pp. 9–10 and 13–14, figures 7–8, supports the comparison of participant-relative and common representations and transaction direction. ADM.4 and ADM.10 adapt the representational contribution after event identity is established, while fulfillment remains governed by the actual obligation. The record identifies the work; its full-text download is restricted.
- **Partridge and colleagues, Ontology then Agentology, 2018.** The [paper][PARTRIDGE-B], especially PDF pp. 5–8, table 2 and figures 2–4, distinguishes the common represented subject from an actor's position and meaning. ADM.2 and ADM.4 retain the useful correspondence. The conceptual examples supply distinctions between accounts. Comparing the performance of particular databases requires applicable comparative evidence.
- **Tendon and Doiron, Tame your Work Flow, 2020; Tendon, The Book of TameFlow, version 17 January 2022.** The consulted 2020 book, chapters 6–8 and 21, and the consulted 2022 book, chapters 15–16 and chapter 17 pp. 267–276, supply historical operating arguments about readiness, commitment, financial contribution and recurring problems. ADM.11 and ADM.15–ADM.16 use the OPS instructions for the applicable readiness, commitment and consequence questions. [OPS.14 through OPS.15][OPS] supply the financial comparison and observation methods used here. Public returns are the publisher's [Tame your Work Flow catalogue page](https://leanpub.com/workflow) and [The Book of TameFlow page](https://leanpub.com/tameflow). The first is retired from sale; the second presents the continuing edition. These pages identify the works; the chapter and page locators above refer to the consulted editions.

## ADM.Sources:4 - Bounded current comparisons

[GOV.UK's Service Standard, point 2][GOVUK] supplies the whole-problem service comparison used in ADM.1 and ADM.11. It helps identify the user’s whole problem. For a local service, establish the applicable authority and evidence of the outcome separately.

[NIST SP 800-63-4, Digital Identity Guidelines, July 2025][NIST], particularly its digital-identity model and Redress section, distinguishes identity proofing, authentication and federation and supplies bounded issue-handling and correction guidance. ADM.2 and ADM.6–ADM.7 retain the distinction between the needed identity result and a separate eligibility or permission condition. If entitlement is at issue, its basis is the rule governing the local action.

[OMG CMMN 1.1, 2016][CMMN], §§4.1–4.3, supplies the case-outcome, information and model/execution comparison used in ADM.5–ADM.6. Use the applicable institutional authority for a case decision. A conformance claim requires examination against the CMMN requirements.

[OASIS XACML 3.0, 2013][XACML], terminology and §7.2, supplies the policy-decision/enforcement comparison in ADM.8 and ADM.14. Its enforcement obligations specify technical operations within that architecture. The duties of parties to a local service come from the applicable institutional sources.

[ISO 15489-1:2016][ISO]'s public abstract supplies the records, metadata, responsibilities, business-context and controls comparison in ADM.13. Only the public abstract was consulted. A retention-period question needs the governing rule. A conformance claim needs the applicable requirements.

[Goth, Catala-Perez and Hedderich's 2025 shared-service cost review][SSC] is used through its author-institution abstract. Its qualified concern about weak or unclear company-wide financial baselines limits a general administrative-cost-reduction claim in ADM.15. A claim about savings in a particular service needs a suitable cost baseline.

[REL]: ../../FPF-Spec.md#a6rel---relation-obtaining-and-individuation-distinguish-occurrences-when-needed
[PER]: ../../FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition
[MWA]: ../../FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use
[EW]: ../../FPF-Spec.md#b15ew---recover-how-constituent-actions-enact-encompassing-work
[OPS]: OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md
[OCE]: ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md
[SIE]: ../Engineering%20DPF%20Suite/SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md
[SYSE]: ../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md
[PARTRIDGE-A]: https://biblio.ugent.be/publication/8577441
[PARTRIDGE-B]: https://www.scitepress.org/papers/2018/66063/66063.pdf
[GOVUK]: https://www.gov.uk/service-manual/service-standard/point-2-solve-a-whole-problem
[NIST]: https://pages.nist.gov/800-63-4/sp800-63.html
[A10]: ../../FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph
[B3]: ../../FPF-Spec.md#b3---is-this-claim-supported-for-this-use--trust-and-assurance-calculus
[CMMN]: https://www.omg.org/spec/CMMN/1.1/PDF
[XACML]: https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
[ME]: https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference167---develop-and-use-methods-with-distinct-claims-and-results
[ISO]: https://www.iso.org/standard/62542.html
[SSC]: https://forschung.hs-ansbach.de/de/publikationen/1447-shared-service-centers-sscs-and-administrative-cost-reduction-a-systematic-review-and-research-agenda

The [Architectural Reference](#organization-administration-principles-framework-architectural-reference) explains the connected language and the consequences of these sources for its use.

## ADM.Sources:End
