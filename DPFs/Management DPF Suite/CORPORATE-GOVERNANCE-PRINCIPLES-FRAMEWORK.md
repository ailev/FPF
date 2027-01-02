# Corporate Governance Principles Framework

**DocID:** `CGOV` within **FPF Library**.

> A pattern language for making corporate decisions, arranging governing contributions, protecting rights and improving how this work is performed.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Version:** 21 September 2026
- **License:** © 2026 Anatoly Levenchuk. Original framework text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party material retains its own terms.

Begin with the corporate matter and the result you need. A director, company secretary, shareholder, executive or adviser can use the methods to determine who may act, prepare a matter for decision, exercise a right, establish an arrangement or improve an existing practice.

Use the Table of Contents for a direct question. The Readme shows selected combinations of methods; the Architectural Reference explains their architecture, prerequisites and limits. **CGOV** is this framework's reference code. Its pattern numbers are stable addresses; the Parts group the methods by subject.

The framework belongs to the [Management DPF Suite](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/README.md). To cite it, give the author, framework title, version shown here and, where relevant, the PatternID or Architectural Reference section.

# Table of Contents

## Public units

| Unit | Title | Use |
| --- | --- | --- |
| Readme | [Corporate Governance Principles Framework Readme](#corporate-governance-principles-framework-readme) | Use selected direct and connected examples to choose contributions and return when conditions change. |
| Architectural Reference | [Corporate Governance Principles Framework Architectural Reference](#corporate-governance-principles-framework-architectural-reference) | Understand the connected methods, their rationale, sources and limits. |
| CGOV.Reference:1 | [Problem frame - Governing a corporation through particular acts](#cgovreference1---problem-frame---governing-a-corporation-through-particular-acts) |  |
| CGOV.Reference:2 | [Problem and forces - Joining competent contributions into an effective act](#cgovreference2---problem-and-forces---joining-competent-contributions-into-an-effective-act) |  |
| CGOV.Reference:3 | [Solution - Choose the receiving result and connect the necessary methods](#cgovreference3---solution---choose-the-receiving-result-and-connect-the-necessary-methods) |  |
| CGOV.Reference:3.1 | [How actions combine in a corporate decision](#cgovreference31---how-actions-combine-in-a-corporate-decision) | Who identified a reason to question the proposal, and how was it used? |
| CGOV.Reference:4 | [Archetypal grounding - A bounded pilot commitment](#cgovreference4---archetypal-grounding---a-bounded-pilot-commitment) |  |
| CGOV.Reference:5 | [Bias, limitations and consequences](#cgovreference5---bias-limitations-and-consequences) |  |
| CGOV.Reference:6 | [Questions for use and recurrent failures](#cgovreference6---questions-for-use-and-recurrent-failures) |  |
| CGOV.Reference:7 | [Architectural Rationale](#cgovreference7---architectural-rationale) |  |
| CGOV.Reference:8 | [SoTA-Echoing - Source contributions and their limits](#cgovreference8---sota-echoing---source-contributions-and-their-limits) | How can independent oversight draw on the people whose work it examines? |
| CGOV.Reference:9 | [Relations, dependency and refresh](#cgovreference9---relations-dependency-and-refresh) |  |

## Part I - Corporation, rights and powers

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [CGOV.1 - Frame the Corporate Matter and Its Governing Rules](#cgov1---frame-the-corporate-matter-and-its-governing-rules) | Stable | corporation; group; proposed act; governing rules. Which corporation must act, and which rules change the answer? | Applicable corporate rules; CGOV.2 and CGOV.3 when relevant rights or authority remain unresolved. |
| 2 | [CGOV.2 - Distinguish Shareholding, Voting Power, and Control](#cgov2---distinguish-shareholding-voting-power-and-control) | Stable | shareholding; votes; economic interest; control; denominator. Which rights do these holdings carry for this matter? | CGOV.1 for the matter; FPF A.6.REL for the distinct relations. |
| 3 | [CGOV.3 - Establish Authority for Corporate Appointments, Removals, and Decisions](#cgov3---establish-authority-for-corporate-appointments-removals-and-decisions) | Stable | appointment; removal; delegation; reserved matter; signing. Who may perform this act, and under which conditions? | CGOV.1 and CGOV.2 where the matter or rights are unresolved; applicable corporate powers. |

## Part II - Governing contributions and conflicts

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [CGOV.4 - Design Board and Executive Contributions](#cgov4---design-board-and-executive-contributions) | Stable | board; executive; contribution design; information; monitoring. Who should prepare, challenge, decide and follow the matter? | CGOV.3 for powers; OCE.4 for contribution design and OCE.5 where positions need design. |
| 2 | [CGOV.5 - Choose an Arrangement for Independent Corporate Oversight, with or without a Committee](#cgov5---choose-an-arrangement-for-independent-corporate-oversight-with-or-without-a-committee) | Stable | committee; remit; oversight; independence; resources. When can the board conduct the review itself? When does it need a committee? When several demands can arise together, can the members and the services they rely on meet each deadline (§4.3)? | CGOV.3 and CGOV.4 for powers and contributions; OCE.4 for arrangement design. |
| 3 | [CGOV.6 - Expose Conflicts and Related-Party Interests](#cgov6---expose-conflicts-and-related-party-interests) | Stable | conflict of interest; related party; duty; participation. Which interest affects this matter and what changes in its handling? | CGOV.1 and CGOV.3 for the matter and duties; FPF A.6.REL for participants and conditions. |
| 4 | [CGOV.7 - Arrange Independent Review and a Disinterested Corporate Decision](#cgov7---arrange-independent-review-and-a-disinterested-corporate-decision) | Stable | independent review; valuation; eligibility; quorum. What review is needed, and who can make the decision? Whose participation or judgement must we revisit if an interest changes (§4.2)? | CGOV.6 for the conflict; CGOV.8 for information; CGOV.11 for the subsequent corporate act. |

## Part III - Information, control, assurance and decision

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [CGOV.8 - Provide Corporate Information under Applicable Rights and Duties](#cgov8---provide-corporate-information-under-applicable-rights-and-duties) | Stable | disclosure; information rights; confidentiality; timely access. What must this recipient receive, and has provision occurred? | CGOV.1 and CGOV.3 for the corporate basis. Where needed, ADM.2 identifies the parties and their relations, and ADM.8 tests permission to read or disclose the material. |
| 2 | [CGOV.9 - Establish and Operate Internal Control](#cgov9---establish-and-operate-internal-control) | Stable | internal control; exposure; operation; response; effectiveness. How does this control change the exposure, and can it operate? Which checks could expose an error in a shared record (§4.4)? | CGOV.3 for authority; OPS.18 where an operating-control contribution is needed. |
| 3 | [CGOV.10 - Obtain and Use a Scoped Audit or Assurance Conclusion for Corporate Governance](#cgov10---obtain-and-use-a-scoped-audit-or-assurance-conclusion-for-corporate-governance) | Stable | audit; assurance; professional conclusion; independence; scope. Does this report support the conclusion needed here? What does a second report add (§4.3)? What still holds when the period or activity changes (§4.4)? | CGOV.8 for provision; specialist engagement methods and applicable standards. |
| 4 | [CGOV.11 - Make and Record a Corporate Decision](#cgov11---make-and-record-a-corporate-decision) | Stable | corporate decision; deliberation; eligible participation; vote; resolution; record. How can authorized participants consider an objection and reach a decision in time? | CGOV.1 and CGOV.3 and any needed CGOV.6–CGOV.10 results; PSDA.14 may supply advice. |

## Part IV - Rights, consequences and renewal

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [CGOV.12 - Protect Corporate Minority Holders' Rights and Enable Contest or Exit](#cgov12---protect-corporate-minority-holders-rights-and-enable-contest-or-exit) | Stable | minority; protection; contest; exit; deadline. What right can the holder exercise, and what must be done before it expires? | CGOV.2, CGOV.3 and CGOV.8 for relevant rights, powers and information; the applicable remedy or transaction method. |
| 2 | [CGOV.13 - Monitor Corporate Performance and Require an Account](#cgov13---monitor-corporate-performance-and-require-an-account) | Stable | performance; undertaking; accountability; denominator; response. What happened, who must account, and what response is permitted? | CGOV.3 and CGOV.11 for powers and undertakings; OCE.13 when organization-change comparison is needed. |
| 3 | [CGOV.14 - Decide Whether and How to Change Corporate Governing Instruments and Arrangements](#cgov14---decide-whether-and-how-to-change-corporate-governing-instruments-and-arrangements) | Stable | constitution; amendment; adoption; registration; effectivity. Which acts make the proposed arrangement effective and usable? Who handles a pending objection through the change? | CGOV.3 and CGOV.11 for powers and corporate acts; OCE.14 for a substantive arrangement revision. |
| 4 | [CGOV.15 - Decide Whether and How to Change Corporate-Governance Methods](#cgov15---decide-whether-and-how-to-change-corporate-governance-methods) | Stable | method change; preparation; alternatives; variant; reuse. Which way of governing can meet the conditions of this class of matters, and what should be retained or changed? | C.32.MWA.PP when architectural alternatives need comparison; A.3.1.MV for variants; FPF C.11.DUA for optional inquiry. |
| 5 | [CGOV.16 - Reconcile Constituent and Encompassing Corporate Governance Work](#cgov16---reconcile-constituent-and-encompassing-corporate-governance-work) | Stable | constituent work; encompassing work; capability; simultaneous enactment. Why can a correct action fail to serve the decision? Who actually exercised judgement (§4.3)? | FPF B.1.5.EW for constituent/encompassing enactment; relevant corporate decision or operating method. |
| 6 | [CGOV.17 - Deliberately Continue and Change Corporate-Governance Culture](#cgov17---deliberately-continue-and-change-corporate-governance-culture) | Stable | culture; succession; transmission; access; assistance; receiving work; retention. How can participants obtain and use the governing method? | FPF C.36 and C.36.RP for cultural relations and continuation; CGOV.16 for a missing constituent contribution. |

## Links from earlier editions

### “CGOV.16:4.4 - Change one condition in each direction?”

[CGOV.16:4.4 - How does the governing rule affect the contribution, and what does the contribution let the participants do?](#cgov1644---how-does-the-governing-rule-affect-the-contribution-and-what-does-the-contribution-let-the-participants-do).

# Corporate Governance Principles Framework Readme

## Practical entries

These are selected examples of using the language. Bring the question from your work. If no example fits, search the Table of Contents by the difficulty, action or result and open the corresponding pattern.

When involving a collaborator, commission the contribution your governance question requires. An assistant able to obtain and interpret the applicable rule and resolution can recover the recorded decision, work out whether the voting threshold was met or explain what remains unresolved. Acting on behalf of the corporation requires the authority for that act.

### CGOV-DELEGATION - Can this director sign the proposed commitment?

- **Situation:** A director is asked to sign a commitment, and an existing delegation may be sufficient.
- **Question:** Who can authorize this act, and who can sign it?
- **First useful result or blocker:** The authority answer for the proposed act, including any distinct approval or signing condition.
- **Start with:** [CGOV.3](#cgov3---establish-authority-for-corporate-appointments-removals-and-decisions). Use the existing delegation and its conditions; [CGOV.1](#cgov1---frame-the-corporate-matter-and-its-governing-rules) helps if the corporation or proposed act remains unclear.
- **Stop or return:** Stop when the authority question is answered. If the assignment includes making the decision, continue through [CGOV.11](#cgov11---make-and-record-a-corporate-decision) or the established delegated procedure. An unmet condition limits that act; it does not automatically suspend unrelated preparation.

### CGOV-CONFLICTED-MATTER - Bring an interested-party transaction to a corporate decision

- **Situation:** A supplier transaction has favourable expert advice, but a director has an interest in the supplier and shareholders need information.
- **Question:** Which contributions must come together so that eligible participants can decide the actual proposal?
- **First useful result or blocker:** A usable answer to the unresolved authority, conflict or information question; an actual corporate decision when that is the assignment and its conditions can be met.
- **Start with:** [CGOV.1](#cgov1---frame-the-corporate-matter-and-its-governing-rules) to identify the act; use [CGOV.6](#cgov6---expose-conflicts-and-related-party-interests) for the interest and its consequences, [CGOV.7](#cgov7---arrange-independent-review-and-a-disinterested-corporate-decision) for warranted independent review and eligible participation, [CGOV.8](#cgov8---provide-corporate-information-under-applicable-rights-and-duties) for information provision, and [CGOV.11](#cgov11---make-and-record-a-corporate-decision) for deliberation and decision. Existing sufficient contributions can be reused.
- **Stop or return:** Stop the affected decision when its participation or other required condition fails. Recover the missing contribution and recheck the work that depends on it. Permitted preparation can continue.

Suppose the supplied rules reserve the transaction to the board, exclude the interested director from deliberation and voting, and require both remaining directors to approve. They also require a shareholder summary before the decision. Those are this case's inputs, not universal corporate rules.

The conflict account identifies the participation conditions. The information account specifies what the summary must convey and what confidential detail can be withheld. A specialist's valuation helps the directors judge terms under its assumptions. Under [CGOV.7](#cgov7---arrange-independent-review-and-a-disinterested-corporate-decision), the existing valuation can suffice when the directors have what they need to judge the terms and no rule requires another report.

Now separate a preparatory commitment from a proposed live deployment. The board may authorize preparation after the corporate conditions are met. Deployment needs its own authority and technical release. If one of the two eligible directors cannot participate, the board needs a permitted way for the required participants to decide. Retain the valuation if its grounds still hold. If a newly disclosed interest also calls the selection of evidence into question, [reconsider who can make that selection](https://fpf.tools/CGOV.7:4.2). If the only defect is an omission from the shareholder summary, correct the disclosure. The existing valuation can still suffice.

After a decision, use [CGOV.13](#cgov13---monitor-corporate-performance-and-require-an-account) to follow the undertaking and any required conditions. [CGOV.14](#cgov14---decide-whether-and-how-to-change-corporate-governing-instruments-and-arrangements) is useful when the governing arrangement itself needs amendment.

**Several reports agree. What could they have missed?** Take one reason for committing the company. Find out [who could question it](https://fpf.tools/CGOV.7:4.1), [what might reveal a common error](https://fpf.tools/CGOV.9:4.4) and [what each provider examined](https://fpf.tools/CGOV.10:4.3). If the evidence is adequate but the objection cannot reach the board in time, [compare a direct hearing with committee review](https://fpf.tools/CGOV.5:4.1). Check [how the board dealt with the objection](https://fpf.tools/CGOV.5:4.4) even when the vote went as expected.

### CGOV-RECEIVING-WORK - Restore useful participation after a change of directors

- **Situation:** New directors have attended induction, but an important assumption still fails to enter the board's decision.
- **Question:** What prevents the contribution from being obtained and used in deliberation?
- **First useful result or blocker:** Identify where the contribution failed. If restoration is due, establish what has been restored, from timely access to actual participation as required.
- **Start with:** [CGOV.16](#cgov16---reconcile-constituent-and-encompassing-corporate-governance-work) when the connection between the failed contribution and the larger work is unclear. Use [CGOV.17](#cgov17---deliberately-continue-and-change-corporate-governance-culture) to establish how participants can obtain and use the contribution, distinguishing reasoning, access and transmission difficulties. [CGOV.8](#cgov8---provide-corporate-information-under-applicable-rights-and-duties) supplies information provision; [CGOV.15](#cgov15---decide-whether-and-how-to-change-corporate-governance-methods) helps when the way of preparing or discussing matters must change.
- **Stop or return:** Close a request for diagnosis with the supported diagnosis. For an assignment to restore access, establish that each participant covered by the assignment can use the access they are entitled to in time for that work. For actual participation or delivery, follow the contribution into the relevant work. Return to the failed connection when timely access, assistance or changed preparation still leaves the work unusable.

A new director can interpret a forecast when given the papers, but a portal change delivers them after the vote. Restore timely access under the existing powers. More instruction does not repair that access failure.

Now the papers arrive on time, yet the director treats revenue conditional on an unconfirmed renewal as secured. Check access to that premise and the opportunity to use it. To check the explanation, follow it from the evidence for renewal to what could be forecast if renewal fell through. If the director can repeat an explanation but cannot use the dependency in a new proposal, try targeted practice with permitted help. Look for its use in deliberation. For evidence of this director’s unaided recognition, look for [their own question or analysis](https://fpf.tools/CGOV.16:4.3) before anyone gave them that lead. Another director may have raised the same doubt independently.

Ask which actions contribute to the decision while it is being made and which supply results from earlier work. For example, identifying an assumption can be part of explaining a forecast while that explanation is part of deliberation on a corporate decision. The board's question determines which assumption matters; the director's ability to interpret it limits the contribution to the whole. Specialist analysis can help, while the director retains the participation and judgement required by the governing rules. [CGOV.16](#cgov16---reconcile-constituent-and-encompassing-corporate-governance-work) explains how to recover this connection.

If the existing preparation method repeatedly hides assumptions until commitment, [CGOV.15](#cgov15---decide-whether-and-how-to-change-corporate-governance-methods) helps change the operations within the available powers. [CGOV.14](#cgov14---decide-whether-and-how-to-change-corporate-governing-instruments-and-arrangements) enters only when the change also requires an instrument or arrangement to be made effective. Use [CGOV.17](#cgov17---deliberately-continue-and-change-corporate-governance-culture) to follow how participants obtain, use and retain the method across succession. A better description, a training event, performed participation and long-term retention are different possible results.

# Corporate Governance Principles Framework Architectural Reference

## CGOV.Reference:1 - Problem frame - Governing a corporation through particular acts

Corporate governance concerns the ways corporate powers, rights and responsibilities are arranged and exercised. This language helps directors, company secretaries, shareholders, executives and advisers work on a proposed transaction, appointment, disclosure, control, account or change to the governing arrangement.

The starting difficulty is often expressed as “the owners must approve”, “the board should oversee this”, or “improve governance”. The useful answer depends on the corporation, proposed act, applicable rules and participants. A group may contain several corporations; a person may be shareholder, director and executive in different capacities. Recover only the distinctions that change the work.

The language covers methods for corporate matters and the arrangements that make their performance possible. Public administration, the governance of a voluntary community and the professional techniques of an audit have different questions and bases. They need their own methods when those contributions are required.

Readers need enough knowledge of their matter to recognize the relevant participants and obtain the applicable rules or qualified interpretation. Specialist financial, technical and legal results can be supplied by others. The framework helps identify their needed contribution and use its limits; it supplies no corporation's missing powers, rights or local legal rule.

## CGOV.Reference:2 - Problem and forces - Joining competent contributions into an effective act

A valuation can be sound while the decision participants are ineligible. A majority economic holding can carry a minority of votes. A correctly counted vote can use the wrong denominator. An information right can exist while its holder cannot obtain the information in time. A new charter can describe an arrangement that has not been put into effect.

These failures occur between contributions. A collection of isolated checklists leaves those connections to the practitioner; imposing a complete sequence can make a small matter repeat work that is already sufficient.

Decisions need timely information, while disclosure can affect confidentiality and other rights. Independent scrutiny needs capability and resources, while another report can add cost without changing the choice. Delegation makes ordinary work possible, while some powers or duties remain with another participant. A changed arrangement can improve one contribution and overload another. Rules may themselves warrant criticism or amendment, while their present effect remains a separate question.

Use an existing sufficient account directly. Obtain any further findings the commission requires. For an optional inquiry, ask what attainable result could change a finding, its grounds or the next action and whether that benefit warrants the whole cost. FPF's C.11.DUA supplies this method. Even when further inquiry adds nothing, the responsible parties must meet any applicable requirements for action, information or consent.

## CGOV.Reference:3 - Solution - Choose the receiving result and connect the necessary methods

Start from the corporate result the recipient needs. Find the body and power involved, who qualifies for this particular act, which contributions have to reach whom, and what the governing rule requires of them separately or together. A group of people may supply separate advice, cast votes in one decision or act for several corporations under different mandates. Preserve the distinctions that change this act. A threshold can be settled before every vote is known if the evidence and rules admit at least one completion and every permitted completion gives the same outcome. When the commission also asks how each person voted, the individual acts remain part of the answer.

**Why might the board need a judgement of its own?** Whoever proposes or carries out a transaction may know most about it and stand to gain even if the company loses. Start with the company whose assets or obligations would change. What must its directors protect under the duties that apply here? Who can shape the proposal, select the evidence or keep an alternative off the agenda? These answers help the board decide what to question, whose account to seek and where it needs an independent way to find out (§8).

Where the matter needs independent scrutiny, [test the reasons for acting](https://fpf.tools/CGOV.7:4.1). For oversight of performance, [examine what could escape the controls and the report to the board](https://fpf.tools/CGOV.9:4.1). If a concern is about the board itself, [establish who can examine its work and act on the finding](https://fpf.tools/CGOV.5:4.4).

| Part | Working contribution | How its result is used |
| --- | --- | --- |
| I — Corporation, rights and powers | CGOV.1–CGOV.3 recover the matter, relevant rights and conditions on acting. | The answer determines which participants, acts and conditions the chosen route must retain. |
| II — Governing contributions and conflicts | CGOV.4–CGOV.5 design needed contributions; CGOV.6–CGOV.7 recover conflict conditions and arrange warranted independent contributions and eligible participation. | A design can require adoption; trace a conflict or finding to the preparation and decision it could affect, retaining work that still stands. |
| III — Information, control, assurance and decision | Use CGOV.8–CGOV.10 to provide or qualify needed information, controls and professional conclusions; use CGOV.11 to make the corporate decision. | Advice and operating findings enter judgement under their limits; the corporate act has its own participation and exercise conditions. |
| IV — Rights, consequences and renewal | Use CGOV.12 to protect or exercise rights, CGOV.13 to follow undertakings and CGOV.14–CGOV.17 to change arrangements or methods, reconcile constituent work and continue governance practice. | An actual defect determines the correction; an ordinary completed matter need not activate every renewal method. |

Begin where the required inputs are already available. Use an adequate existing procedure within its delegation. For oversight with or without a committee, including its remit and support, start with [CGOV.5](#cgov5---choose-an-arrangement-for-independent-corporate-oversight-with-or-without-a-committee). For the use of an audit opinion beyond its original question, start with [CGOV.10](#cgov10---obtain-and-use-a-scoped-audit-or-assurance-conclusion-for-corporate-governance).

Keep the result's kind visible through the connection. An account of authority identifies a power and its conditions. A proposal recommends an arrangement. An effective appointment, consent or amendment changes what can be done. A performed decision exercises a power. Subsequent execution implements what was decided.

Results also have different recipients. Shareholders may have information and contest rights while a board retains a decision power. An executive may provide analysis and carry out an authorized undertaking. Professional conclusions retain their scope when supplied to the board. [CGOV.4](#cgov4---design-board-and-executive-contributions), [CGOV.8](#cgov8---provide-corporate-information-under-applicable-rights-and-duties), [CGOV.11](#cgov11---make-and-record-a-corporate-decision) and [CGOV.12](#cgov12---protect-corporate-minority-holders-rights-and-enable-contest-or-exit) explain the corresponding work.

### CGOV.Reference:3.1 - How actions combine in a corporate decision

To determine how a corporate body made a decision, identify the procedure it used and the actions by which its members carried it out. Check how the rule for the whole decision governs those actions.

Follow each decisive action into the operation it helps perform. Which corporate rule governs it there? Find where the participants applied that rule, what they took from the action and what other work they had to do before they could act for the corporation.

Even a correct count can give the wrong answer if the rule requires a different denominator. Follow the change from the rule to the inputs and back to the outcome in [CGOV.16 §5.1](#cgov1651---correct-addition-wrong-decision-denominator).

When participants rely on a judgement, distinguish the work of supplying the analysis from the work of interpreting and questioning it. Who had to understand its assumptions? What did they have to be able to explain or challenge while the decision was still open? For a claim that a participant spotted a doubtful assumption unaided, look for their question before anyone drew attention to it.

[CGOV.16](#cgov16---reconcile-constituent-and-encompassing-corporate-governance-work) uses FPF B.1.5.EW to recover these connections in both directions. Receiving a result from earlier work can be necessary. To count an action as part of this decision, establish which part of deciding it performed. Neither the order of the two actions nor their overlap establishes that relation (§4).

Reading, calculation, analysis, explanation and communication can be shared among the participants able to do the work. Give them the information access and support they need, and retain any participation or judgement the applicable rules assign to a particular person or organ. [CGOV.17](#cgov17---deliberately-continue-and-change-corporate-governance-culture) addresses how those contributions become obtainable in practice. The framework describes part of this work. To carry it out, the participants need the corresponding capabilities and resources.

## CGOV.Reference:4 - Archetypal grounding - A bounded pilot commitment

Consider a proposal to commit resources to preparation. [STR.11 §4.3](https://fpf.tools/STR.11:4.3) helps distinguish a retained possibility from authorized work. This constructed case supplies the corporate rules for making that distinction in a board decision.

SensorCo proposes a service pilot with a supplier in which one director has a material interest. The supplied rules reserve to the board both the commitment to prepare and any subsequent commitment to run the pilot. The interested director is excluded from deliberation and voting. Both remaining directors must approve. Shareholders must receive a summary before the decision. The summary must include scope and the material interest, with personal identifiers and supplier trade secrets redacted. No separate shareholder consent is required for the preparatory scope.

An operational rule additionally requires a technical release before live plant control. It allows preparation and offline simulation before that release, subject to corporate authorization. Finance has supplied a funding and consequence account for preparation, and an adviser recommends proceeding.

1. [CGOV.1](#cgov1---frame-the-corporate-matter-and-its-governing-rules) separates the preparatory commitment from live deployment. Existing rights and delegation information answers the relevant [CGOV.2](#cgov2---distinguish-shareholding-voting-power-and-control)–[CGOV.3](#cgov3---establish-authority-for-corporate-appointments-removals-and-decisions) questions.
2. [CGOV.6](#cgov6---expose-conflicts-and-related-party-interests) helps determine the director's disclosure and participation conditions. [CGOV.7](#cgov7---arrange-independent-review-and-a-disinterested-corporate-decision) connects any warranted independent contribution with eligible decision participants. The relationship alone creates no requirement for a further supplier report in this case.
3. Use [CGOV.8](#cgov8---provide-corporate-information-under-applicable-rights-and-duties) to provide the required summary to its recipients, preserving its material content and confidentiality conditions. The financial account retains its preparation-only scope. An audit question, if one arises, returns to [CGOV.10](#cgov10---obtain-and-use-a-scoped-audit-or-assurance-conclusion-for-corporate-governance).
4. With these conditions met, the two eligible directors deliberate and approve the preparatory commitment through [CGOV.11](#cgov11---make-and-record-a-corporate-decision). They record the authorization for preparation on the terms the board approved.
5. Use [CGOV.13](#cgov13---monitor-corporate-performance-and-require-an-account) to follow the authorized undertaking and the condition that can change its continuation. The responsible participant can require an account and perform a permitted response when performance diverges.

The board can proceed with preparation. Before live deployment, establish both the technical release and corporate authority for deployment. An earlier corporate decision may already authorize deployment when the release arrives. The preparation-only approval in step 4 leaves that corporate decision open. If a required director cannot participate, the decision must await a permitted arrangement. Retain the financial analysis where its grounds still hold. The team may still prepare papers under existing authority. If the assignment was only to identify the conflict conditions, its result can stop after step 2.

A shareholder's protected challenge can proceed through [CGOV.12](#cgov12---protect-corporate-minority-holders-rights-and-enable-contest-or-exit) without treating every challenge as a veto. A genuine arrangement defect can require [CGOV.14](#cgov14---decide-whether-and-how-to-change-corporate-governing-instruments-and-arrangements).

**What did the directors contribute in step 4?** Suppose the financial analyst’s case for the service depends on customer renewal. Two summaries describe renewal as agreed. Both rely on the same sales entry. The presenting director can repeat the figures. Asked what the company has to lose without renewal, the director cannot yet say.

The other director asks the account manager for the customer’s actual response. In the reply the customer agrees only to discuss terms. The account manager checks directly with the customer’s authorized representative, who confirms that the parties have made no further agreement. Both summaries overstate the evidence. The directors can reach the account manager directly and have time to question the analyst together. The rules permit direct scrutiny here. If the interested director could withhold the reply, [the board would have to address access](https://fpf.tools/CGOV.5:4.3) before relying on this check.

After consulting the analyst, the presenting director shows what happens if the customer leaves. The forecast loses that customer’s revenue and SensorCo may never recover the cost of preparation. The directors have the summaries and the sales entry corrected. They ask who else relied on that entry. Both directors judge the limited cost worth risking to find out whether a trial is feasible. They authorize preparation alone. If renewal had been a required condition for preparation, their willingness to take the risk would not have sufficed.

The analyst supplied a calculation. Explaining its dependence on renewal was part of presenting the proposal in this deliberation (§3.1). Counting the votes was part of applying the decision rule. If an audit report had informed that explanation, using its findings would have been part of the deliberation. Conducting the separate audit, even at the same time, would still have been the auditor’s work.

## CGOV.Reference:5 - Bias, limitations and consequences

The sources emphasize incorporated companies, boards, shareholders and institutionally recognized powers. Concentrated ownership, dispersed ownership, different board structures and minority protections change which problems dominate. The framework keeps those conditions explicit instead of proposing one ideal board or ownership form.

The cases show how the assumed rules affect a decision. International principles and national guidance supply questions, comparisons and proposed practices. Check a source’s standing and applicability before using it in a company. A claim about changes in returns or retention of a governance practice needs evidence from use.

The expected gain is a better-directed next action: use a sufficient delegation, repair the missing disclosure, obtain a relevant professional result, make the required decision or correct the failing contribution. The cost is reconstructing distinctions that familiar labels can conceal. Stop that reconstruction when more detail cannot change the selected use.

Specialist legal interpretation, financial analysis, accounting, internal-audit procedures, operational control and organization design remain external contributions where needed. Confidentiality or access limits can leave a question unresolved. State what remains usable and which act still depends on the missing answer.

## CGOV.Reference:6 - Questions for use and recurrent failures

Before relying on a connected result, ask:

- Is the proposed act attached to the correct corporation and applicable rules?
- Do the participants have the required powers and eligibility, with cumulative conditions retained?
- For a proposed act, can each recipient obtain and use the needed contribution in time? For a completed act, what establishes that it reached them as required?
- Does the conclusion stay within the advice, observation or comparison that supports it?
- If the assignment includes implementation, has the relevant act or provision occurred?
- Does a failed result require another inquiry, a targeted correction, a different arrangement or a stop?

Use existing answers when their relied-on conditions remain adequate. The questions guide judgement; they do not require a separate record for every answer.

| Failure invited by ordinary practice | Consequence | Correction |
| --- | --- | --- |
| Treat the parent's instruction as the subsidiary's decision. | The wrong corporation's power appears to authorize the act. | Recover the entity and effective delegation with CGOV.1–CGOV.3. |
| Treat an expert's favourable conclusion as approval. | The corporate act or an unmet condition disappears. | Retain the professional scope and perform the required decision through CGOV.11. |
| Count agreeing reports as independent observations. | A wrong entry can survive every review. | Trace what could contradict it with CGOV.9 §4.4 and what each provider established with CGOV.10 §4.3. |
| Read a charter, control description or training record as performed work. | Needed access, operation or capability can remain absent. | Follow the affected provision, control or receiving use through CGOV.8, CGOV.9 or CGOV.17. |
| Fix a decision problem solely by correcting its minute. | A missing constitutive act or participation condition remains. | Recover what the applicable procedure makes constitutive with CGOV.11; correct the record within that account. |

## CGOV.Reference:7 - Architectural Rationale

The architecture separates contributions whose results can succeed or fail independently. Rights, voting power and authority need separate treatment because holdings, control and capacity to act can diverge. Design is separated from effectivity because a useful board or committee arrangement may still require appointment, consent, amendment, access or resources. Professional review is separated from corporate decision because competence to assess terms and power to decide are different relations.

A company-wide assessment or governance code can be a suitable starting point when that is the assignment. For a particular matter, the language instead selects the missing contribution and preserves the receiving act's conditions.

Generic Organization Change Engineering methods help design contributions and revise arrangements. Corporate methods add the action-changing rights, powers, participant eligibility, conflict and effectivity conditions. Generic inquiry, measurement, Method Engineering and cultural-evolution contributions remain with FPF or their supplying DPF; they are used where they answer the question.

Method renewal and cultural continuation remain distinct. Use [CGOV.15](#cgov15---decide-whether-and-how-to-change-corporate-governance-methods) to change or maintain a way of working under corporate conditions. Use [CGOV.17](#cgov17---deliberately-continue-and-change-corporate-governance-culture) to follow how participants obtain and use it, including assistance, access and succession. A changed method can provide something new to transmit; a transmission failure can reveal a method's limit. Check whether the proposed way of working fits the powers and procedures already in force. If it does, use them. If it conflicts with a governing provision, use CGOV.14 to compare an amendment with ways of working under the existing provision.

A profile can describe how a recurring combination of conditions changes the operations or their results, for example in a controlled subsidiary or under a particular board structure.

## CGOV.Reference:8 - SoTA-Echoing - Source contributions and their limits

The framework synthesizes comparative corporate-governance guidance, actual rule-sensitive corporate methods and FPF's treatment of relations, work, inquiry and culture. The source contributions below are shared; each pattern gives its narrower adoption, alternative and return condition.

| Source | Contribution used | Limit or alternative retained |
| --- | --- | --- |
| [G20/OECD Principles of Corporate Governance](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en.html) | Shareholder rights, disclosure, board responsibilities, conflicts and accountability as connected corporate questions. | Comparative principles do not supply a corporation's applicable rule. A whole assessment can use a wider question set than one matter needs. |
| [OECD Corporate Governance Factbook](https://www.oecd.org/en/publications/oecd-corporate-governance-factbook-2025_f4f43735-en/full-report/global-public-markets-and-corporate-ownership_c5012184.html) and [IFC methodology](https://www.ifc.org/en/what-we-do/sector-expertise/corporate-governance/cg-methodology-tools) | Differences in ownership and company setting change the relevant problems and comparison. | A company classification or ownership statistic does not determine the best method for a particular matter. |
| [FRC Corporate Governance Code Guidance](https://www.frc.org.uk/library/standards-codes-policy/corporate-governance/corporate-governance-code-guidance/) | Board and executive contributions, committees, information, challenge, development and contextual review. | Guidance serving the UK Code is used for its stated contributions; local applicability and intervals are not universalized. |
| [Research on boards and committees](https://fpf.tools/CGOV.5:11) | How oversight can affect willingness to share information, and how specialization can separate the people who need it. | The trade-offs guide a comparison of arrangements. They leave actual access and conduct to be established. |
| [COSO Internal Control framework](https://www.coso.org/internal-control) | Design, functioning, interaction and limits of controls; findings that warrant correction. | CGOV.9 uses a matter-specific control question. A policy catalogue alone does not establish operation or effectiveness. |
| [PCAOB evidence requirements and inspection findings](https://fpf.tools/CGOV.9:11) | Test the basis for relying on information, including how the cases to examine were selected. | Audit evidence can reveal a coverage gap. The corporate decision determines which exposure needs a response. |
| [IIA Three Lines Model](https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf) and [Global Internal Audit Standards](https://www.theiia.org/globalassets/site/standards/globalinternalauditstandards_2024january9_printable.pdf) | Coordinate management, specialist and internal audit work. Examine who can act objectively and on what grounds one provider can use another’s work. | The receiving question and engagement scope determine what the professional conclusion supports. |
| [UK model articles](https://www.gov.uk/government/publications/model-articles-for-private-companies-limited-by-shares) and [Companies House change guidance](https://www.gov.uk/make-changes-to-your-limited-company/constitution-and-articles-of-association) | Bounded examples of powers, participation, decisions and acts needed to change instruments. | Their legal setting is retained. An example of registration being constitutive does not make every filing constitutive. |

**When can the board rely on agreement between reviewers?** Keep the decision rule fixed. Read each reviewer’s reasons or ask what led them to that conclusion. [Trace each argument](https://fpf.tools/CGOV.7:4.1) to the facts and assumptions it needs. Look for facts or assumptions they share. Even if they share none, test what each argument depends on. For an assumption, vary it within the possibilities the evidence leaves open. Trace the effect on each conclusion and look for evidence that could settle the difference. For a reported event, suppose an entry is wrong. Follow the event it reports to another witness or record that does not depend on the entry (CGOV.9 §4.4). Check who could examine that evidence and challenge the account in time. Now keep the evidence fixed and suppose the reviewer has acquired an interest in the transaction. Could the reviewer still choose the comparisons and report an unwelcome answer? Check that the findings concern the same proposal, rest on compatible assumptions and together cover what the decision requires. Establish separately who is eligible and empowered to act. A new reviewer can restore independence while leaving an error undetectable. A direct check with the customer can expose the error while leaving the board short of a quorum.

This way of combining the contributions is proposed here for decisions such as §4. To judge whether an actual arrangement worked, follow the challenge and response through the participants’ work ([CGOV.5 §4.4](https://fpf.tools/CGOV.5:4.4)). Attributing an improvement to the arrangement needs a further comparison ([CGOV.14 §4.6](https://fpf.tools/CGOV.14:4.6)).

## CGOV.Reference:9 - Relations, dependency and refresh

[FPF Core](https://github.com/ailev/FPF/blob/main/FPF-Spec.md) supplies the general treatment of Methods and their descriptions, rights and assignments, relations, evidence, inquiry, work, cultural evolution and currentness. B.1.5.EW supplies the constituent/encompassing-work method used by CGOV.16; C.11.DUA supplies the optional-inquiry decision; C.36 and C.36.RP supply cultural distinctions and recovery of shared ways of working. The individual bodies identify further relevant contributions.

The following methods are supplied by other [FPF Library](https://github.com/ailev/FPF/blob/main/FPF-LIBRARY-REFERENCE.md) publications and used when the corporate matter needs them.

| Supplier | Receiving use |
| --- | --- |
| [Organization Change Engineering (OCE)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md) | OCE.4 and OCE.5 support contribution and position design in CGOV.4 and CGOV.5. OCE.13 and OCE.14 support CGOV.13 and CGOV.14 when organization-change comparison or revision is needed. OCE.18 helps distinguish what the participant did with and without assistance in CGOV.16. OCE.6 uses a corporate authority result. |
| [FPF C.32.MWA.PP](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) and [FPF A.3.1.MV](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) | C.32.MWA.PP supports CGOV.5 on appointments and shared support and CGOV.15–CGOV.16 on alternative arrangements. A.3.1.MV supports the variants maintained through CGOV.15. |
| [Operations Management (OPS)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md) | OPS.18 supplies operating-quality or reliability interventions needed by CGOV.9. Allocation under existing powers remains operating work. |
| [Organization Administration (ADM)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md) | ADM.2 identifies participants and organizational relations for administrative action connected to CGOV.3, CGOV.8 and CGOV.12. The corporate rules determine the right or authority. ADM.10 reconciles performance with the obligation in CGOV.9. |
| [Decision Design (PSDA)](https://github.com/ailev/FPF/blob/main/DPFs/DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md) | PSDA.13 and PSDA.6 support claim or value comparison where relevant to CGOV.6 and CGOV.7; PSDA.14 supplies advice usable in CGOV.11 under its limits. |
| [Strategy (STR)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md) | STR.11 distinguishes retained alternatives and proposed commitments. CGOV.11 establishes what the authorized participants decided. |
| [Corporate Finance (FIN)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md) | FIN.1, FIN.11 and FIN.16 supply financial framing, comparison or advice when needed. Use CGOV.2 and CGOV.3 to identify the relevant rights and powers. |
| [Systems Engineering (SYSE)](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md) | SYSE.4 supplies a scoped engineering conclusion when CGOV.10's matter needs it; the corporate audit engagement has its own method. |

To check whether a description suffices, start with the information, skills and help available in time. Follow the instructions to the judgement or act required of the participant. Find where they still need support ([CGOV.17 §4.3](https://fpf.tools/CGOV.17:4.3)). Obtain any required specialist result for this matter and retain its assumptions and limits.

A change to a relied-on operation, result or condition reopens the receiving CGOV guidance. Compare that content before reusing the guidance with a revised source. Refresh the smallest affected set when a rule, source contribution, assumed capability, information arrangement or observed consequence changes its use. If the extent of the change is unclear, find where the old condition helped justify an act or conclusion. [Apply the changed conditions together](https://fpf.tools/A.10.1:4.4). Follow each affected use in turn. Stop following a branch once the result, its required grounds and the conditions for further use are shown to hold. Leave unresolved dependencies open.

Return a proposed transdisciplinary correction to FPF for consideration.

## CGOV.Reference:End

# Part I - Corporation, rights and powers

## CGOV.1 - Frame the Corporate Matter and Its Governing Rules

> **Type:** Method pattern
> **Status:** Stable

### CGOV.1:1 - Problem frame

Use this pattern when a request such as “get the owners' approval”, “the group will guarantee it”, or “improve governance” leaves unclear whose act is needed and which rules make it effective. It helps a director, company secretary, owner, executive or adviser turn that request into a corporate matter that the relevant participants can decide or investigate.

When the action is already specified, start with it and the corporation whose rights, obligations or arrangements it affects. For a request such as “improve governance”, look in the request and the available record of the work for a difficulty or a desired result. If the choice of matter still depends on what the participants encountered or want, ask them to describe it. Work back from it to the action someone needs to take. Compare what the holder needs to perform that act with what the current arrangement permits and supports. If a body must act, how could its members produce a valid decision together? A missing corporate decision, a missing operational arrangement and a decision already taken can call for different work. Use the information that distinguishes those situations to select the matter. A purchase covered by an effective delegation may need only ordinary execution.

### CGOV.1:2 - Problem

A group name, business unit or project can conceal several corporations. Financial benefit to the group can be used to justify an act by a subsidiary without considering the subsidiary's obligations. A board recommendation can be confused with a shareholder decision. Even careful analysis then prepares the wrong act for the wrong participants.

“Corporate governance” also names different questions: allocating powers, exercising an existing power, protecting a holder's rights, overseeing conduct, or changing the arrangement. Their answers use different rules and produce different effects.

### CGOV.1:3 - Forces

The practitioner needs a usable question quickly, while differences between entities, acts and legal regimes can change its answer. A general governance framework helps identify those differences; the corporation's applicable rules settle its powers and duties. Information gathering has a cost, so an existing sufficient interpretation should remain usable.

### CGOV.1:4 - Solution

#### CGOV.1:4.1 - Recover the act and the corporation

Starting with the needed outcome, ask whose act could give it effect. If a board ruling, a shareholder’s consent and an operational correction could give different answers, trace who holds the relevant power and what must happen for this matter. This selects the corporation, organ or operation to examine. Name the resulting act, for instance appointing a director or authorising a guarantee. Separate acts where their participants, authority, conditions or effects differ.

Identify the corporation for each act. Use its legal identity and form rather than a trading name alone. In a group, ask which entity owns the asset, incurs the obligation or has the organ being asked to decide. Include other entities only where a relation between them matters to the proposed act.

Establish when the act occurs or occurred and which terms, appointments or transfers were effective then. The due date for the answer can be later. For a reported act, keep every date consistent with the evidence of when it happened, including a date on which it might have been unauthorised. Apply the provisions then in force to each possibility. For a proposed act, check the dates under consideration. If no account fits the evidence, resolve the discrepancy or state the limit it leaves. If at least one fits and the authority for this act is the same throughout, answer that question without choosing a date.

#### CGOV.1:4.2 - Find the rules that can change the answer

Start from the rules and qualified interpretations available for this corporation and matter. Identify the governing jurisdiction and terms to the extent needed for the requested answer. Cross-border activity, a market, insolvency, employment or a particular transaction may bring additional provisions into play. Trace them when they bear on this act, right or duty. If every reading still possible under the applicable instruments gives the same answer to a bounded question, give that answer and preserve distinctions that matter to a later act. Agreement among the drafts at hand cannot settle authority while another operative provision could change it.

Locate the provisions that address the question in the applicable law, constitution and relevant agreements or delegations. Determine how those provisions interact. A shareholders' agreement can create a contractual obligation between its parties without itself changing an organ's legal power. A recommended governance code can guide a choice without imposing the same obligation as law. Where the distinction is decisive and unresolved, obtain a bounded interpretation of that interaction.

Ask, for example, “Does this provision reserve this guarantee for a board decision?” Obtain what the applicable rules or the assignment require. Beyond that, look for material that could change the answer, its grounds or the proposed action. A disputed interpretation with serious consequences may justify a specialist opinion.

#### CGOV.1:4.3 - Identify the affected rights and the receiving decision

Name the participants whose rights or duties the act engages and why. An economic interest, a right to vote, a contractual consent, an information right and a duty owed by a director can belong to different parties. CGOV.2 helps distinguish shareholding, votes and control; CGOV.3 establishes the authority needed for the act.

Specify what the receiving practitioner needs next. For example, a finance team may need to know which corporation can commit to a guarantee and whose decision is necessary. That differs from estimating whether the guarantee is financially attractive or preparing the organ's actual decision.

Return the bounded matter, the applicable basis and any unresolved condition that affects the answer, its grounds or the next action. This can be a short answer in the existing working material. Record or retain sources to the extent needed to use, challenge or refresh that answer.

### CGOV.1:5 - Archetypal Grounding

#### CGOV.1:5.1 - A guarantee requested from “the group”

In a constructed case, North Parent wants to obtain a loan. North Operations would guarantee it. The finance proposal explains the expected benefit to the group. The supplied legal and constitutional interpretation says that the proposed guarantee requires a decision of North Operations' board; the parent has no existing power to authorize that act for the subsidiary. Both corporations and the contemplated guarantee are already identified.

The practitioner changes “approve the group's borrowing” into two connected questions: the parent's borrowing decision and the subsidiary's guarantee decision. The finance analysis can support both, but the subsidiary's question also concerns its own obligations and the basis on which its directors may act. CGOV.3 can now establish the responsible organ and any other applicable consent.

If the borrower instead asks only for a financial comparison of two offers already within its established authority, use FIN.1 and the relevant finance methods.

#### CGOV.1:5.2 - A shared chair, two corporations

Two corporations share a chair and several directors. A proposed appointment concerns only one of them. Recovering that corporation and its appointment rule prevents the practitioner from using the other corporation's board record as the appointment basis. The same people can participate in both arrangements; their presence does not merge the corporations' powers.

### CGOV.1:6 - Bias-Annotation

The most powerful participant's framing can make a group benefit appear to settle every entity's interest. A familiar legal system can also become an unstated default. Keep the corporation, affected rights and applicable rules visible where their difference changes the answer. Avoid turning a small corporate matter into an exhaustive compliance assessment.

### CGOV.1:7 - Conformance Checklist

From the information available to the recipient, trace the answer to the act, corporation and applicable rule at the relevant time. If the date or interpretation is open, show which part of the answer holds across all the remaining possibilities (§§4.1–4.2). For an assignment to frame a disputed matter, state whose power or which condition still needs to be established. For a decision about the act, determine whether any remaining uncertainty could change its effect. Reuse sufficient existing work.

### CGOV.1:8 - Common Anti-Patterns and How to Avoid Them

- **“The group approved it.”** Recover the corporation and the act attributed to it; use the relevant decision or delegation.
- **One legal regime silently governs every question.** Identify the additional regime only for the issue it controls, and resolve a material interaction.
- **A code recommendation is treated as law.** Determine whether it is guidance, an adopted commitment, a listing condition or a legal duty for this case.
- **A complete document pack becomes the goal.** Stop gathering when you have the grounds the question needs and have met any specific collection requirements.

### CGOV.1:9 - Consequences

The practitioner can direct work to those able to answer the corporate question and distinguish it from financial, organizational or operating work. Some apparently single decisions separate into connected acts. This costs a small amount of framing now and avoids preparing a decision that cannot have the intended effect.

### CGOV.1:10 - Architectural Rationale

The proposed act determines which entities, rules and rights matter. Starting from a generic board checklist reverses that dependency and can produce unnecessary work. Keeping the frame separate from authority recovery also permits a partial but useful result: the right question can be established before a difficult interpretation is resolved.

### CGOV.1:11 - SoTA-Echoing

The practice question is how to enter a corporate matter without importing a universal governance model. The [G20/OECD Principles, About the Principles](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-3.html) supplies the comparative, nonbinding frame; the [IFC methodology](https://www.ifc.org/en/what-we-do/sector-expertise/corporate-governance/cg-methodology-tools) distinguishes company and ownership settings. This pattern adapts those contributions into act-specific framing.

A standard corporate document list remains useful for an appraisal whose scope demands it. For a bounded matter, establish which provisions could change the answer, its grounds or a dependent act. Honour any independent duties to obtain or retain evidence. If the local legal rule is missing, obtain the applicable provision or its interpretation. Reopen the frame when the corporation, act, relevant rule or effective date changes.

### CGOV.1:12 - Relations

CGOV.2 supplies the relevant ownership, voting and control relations; CGOV.3 uses the bounded matter to establish authority. Their results can feed later decision, disclosure, conflict or constitutional-change work.

FIN.1 frames a financial choice and FIN.16 prepares financial advice; they leave the corporate-law basis to the applicable rules and their interpretation. OCE.6 coordinates assignments and enabling relations when an organization arrangement changes. C.11.DUA helps decide whether a proposed further inquiry is worth its attainable contribution.

### CGOV.1:End

## CGOV.2 - Distinguish Shareholding, Voting Power, and Control

> **Type:** Method pattern
> **Status:** Stable

### CGOV.2:1 - Problem frame

Use this pattern when a proposed vote, financing, appointment or change of ownership depends on who can receive returns, cast votes, give consent or influence the outcome. It helps a governance practitioner explain those relations for a particular corporation and matter.

Begin with the relevant holders and the rights attached to their interests. A current, sufficient ownership account can be used directly. For the intended act, show what the relevant rights establish for the outcome in question and what still depends on another vote, consent or action (§§4.1–4.3). Section 5.1 shows how one holder can have a voting majority yet need another holder’s consent.

### CGOV.2:2 - Problem

A capitalization table shows holdings but may hide different voting rights, nominee arrangements, class consent, voting agreements or indirect influence. Multiplying ownership percentages through a group can describe one economic interest while misdescribing the ability to determine a decision.

“Control” is easy to overstate. The ability to block a reserved transaction, elect some directors, determine a shareholder resolution and direct another person's conduct are different claims. A finding under an accounting, takeover or beneficial-ownership rule may answer only that rule's question.

### CGOV.2:3 - Forces

Keep the account small enough to use while retaining differences that change the matter. Separate exercisable rights from observed influence, and current rights from conditional or future ones. A simple percentage is convenient; the relevant outcome can also depend on coalitions, eligibility, separate consent and the allocation of powers between organs.

### CGOV.2:4 - Solution

#### CGOV.2:4.1 - Ask which outcome depends on the holdings

Name the corporation, matter and time. State whether the receiving work needs an economic allocation, the votes available for a resolution, an appointment power, a required consent, or a specified control assessment. More than one can matter, but each needs its own answer.

For a legally defined control question, use that rule's criteria. For a practical influence question, state the decision and the mechanism by which a participant could affect it. Avoid an unqualified label such as “ultimate controller” when the grounds establish only one narrower ability.

#### CGOV.2:4.2 - Recover rights before calculating percentages

Identify the relevant interests, their holders and the terms that affect this matter. Who, if anyone, is registered as the holder? Who is entitled to the economic benefits, and who can instruct the holder? Where those answers differ, which rights and instructions govern the act in question?

For each material interest, recover from its terms the rights that bear on this question. Examples include participation in a specified distribution, votes for this resolution, class approval, appointment or removal, transfer, or conversion. Record dates, expiry, default or conversion can change the answer. An unexercised option can matter to a future scenario without supplying present votes.

Keep the source and uncertainty with a contested right. Reuse sufficient established terms. Investigate any holding, agreement or intermediary the assignment or applicable rules require you to examine. For further inquiry, identify what it could change in the answer or its grounds and whether that warrants the work.

#### CGOV.2:4.3 - Calculate the relevant entitlement and possible outcome

For the chosen matter, apply its voting or allocation rule to eligible rights. Use the rule's denominator: all eligible votes, votes cast, a class, persons, or another defined basis. Include thresholds, quorum and exclusions when they affect the question. Do not infer an actual passing vote from a count of possible votes; attendance, casting and any additional conditions may remain to be established. To report an adopted outcome, use the competent organ’s act or evidence sufficient under its rules. A certified result for the relevant class can settle passage without a roll call. A vote cast under instruction may establish how the represented interest was voted. A claim about the representative’s own preference requires grounds for that different question.

Follow indirect relations one link at a time. Identify what each link transmits. Proportional economic participation, voting instruction, nomination and a veto are not interchangeable operations. When a coalition matters, distinguish an enforceable or otherwise established agreement from an assumed willingness to cooperate.

Distinguish what holders can do alone or together. To establish that an outcome is attainable, trace a permitted route through the votes, appointments or consents it needs and show one way to secure them together. To test whether this holder’s support is necessary for an attainable outcome, specify what would count as support and try to reach the outcome without it. One such route disproves necessity. To establish necessity, rule out all such routes. To test whether the holder can block an otherwise attainable outcome, fix a course open to that holder and try to achieve the outcome through the others’ remaining choices. One course that defeats every permitted route suffices. To rule out that blocking power, show how the others could still succeed for each course open to the holder. That leaves a further question if the others need to secure the outcome without knowing the holder’s choice. They need one way to act on what they can tell in time that succeeds whatever the holder does. For a decision in stages, a course can include a different response to each notice that reaches the holder in time. For a small number of choices, set out those responses, keeping the same response wherever the holder would have the same information. Apply the others’ rights to that plan. Repeat for the other permitted plans before ruling out a veto. If a coalition must secure the outcome, check its members’ instructions together on what each can tell by their own deadline. Under a majority of votes cast, voting against can stop a motion that would pass if the holder abstained. Defeating this motion may leave another route open. Influence over board membership alone does not establish power to decide a transaction.

**Do several motions have to pass together?** Check that each holder could give all the consents you count on from them under their instructions and the rules on conflicts of interest. A possible majority for each motion separately can leave the package out of reach. If the body needs a consistent position, could [different winning coalitions carry incompatible motions](https://fpf.tools/C.11.GD:4.4)? Check who can return a revised proposal to the holders and when the mandate or vote has to be renewed. Use CGOV.11 for the validity of the act.

#### CGOV.2:4.4 - Return the decision-relevant account

Give the receiver the holdings or relations needed to understand the result, the applicable conditions and the consequence for the matter. A table or graph is useful when several relations must be held together; a short calculation can suffice for a simple class vote.

Use CGOV.3 to establish the relevant appointment or decision authority. Return an unresolved rule, agreement or holder identity only with the particular conclusion it prevents. A supported economic calculation remains usable even if a separate voting claim is unresolved.

### CGOV.2:5 - Archetypal Grounding

#### CGOV.2:5.1 - Economic majority, voting majority and a separate consent

Consider a constructed corporation whose supplied, legally applicable terms are:

| Holder | Shares | Votes on the proposed resolution | Economic right used in this example |
| --- | --- | --- | --- |
| Founder | 40 class A | 10 per share | One equal unit per share in an ordinary distribution |
| Investor | 60 class B | 1 per share | One equal unit per share in the same distribution |

The founder has 40% of the units in that distribution but 400/(400 + 60), approximately 86.96%, of the eligible votes on this resolution. The investor has 60% of those economic units and approximately 13.04% of those votes. The respective shares of economic units determine the entitlements for the stipulated distribution. To say how much a holder received, establish what distribution was made and what reached the holder.

Now include the supplied term that new borrowing above 50 requires class B consent. A proposed borrowing of 80 falls within it. Even if the general resolution receives enough votes, its passage alone leaves that consent unresolved. Use CGOV.3 also to establish which corporate organ may authorize the borrowing. The founder's voting weight answers neither question by itself. If the sole class B holder votes in favour and that vote also counts as class consent, it supplies the class consent and contributes 60 votes to the general tally. Whether the general resolution passed depends on the whole tally and its rule. One certified record may establish both outcomes.

These are assumed terms. For a live matter, establish the rights that apply to the holdings and corporate act under the governing rules.

#### CGOV.2:5.2 - An indirect economic interest

A person holds 60% of Parent, which holds 60% of Subsidiary. Assume the chosen distributions pass proportionally through both companies without deductions, preference rights or other changes. The person's indirect participation in that distribution is 0.6 × 0.6 = 36%.

The calculation establishes economic participation under those assumptions. To decide whether the person can cause Subsidiary to act, follow the power the governing rules assign for this act. The answer can turn on a direct appointment right, a vote or a power reserved to the board. When the decision goes through several bodies, carry the required authority, votes and any separate consent through those bodies. A percentage of distributions alone does not establish that path.

### CGOV.2:6 - Bias-Annotation

A visible founder, large investor or state owner can attract a control label before the relevant rights are examined. A nominee's name can hide a material instruction relation. Conversely, investigating every remote investor can consume effort without affecting the matter. Follow the relation that can change the answer and retain uncertainty about informal influence.

### CGOV.2:7 - Conformance Checklist

Does each percentage name what is allocated and its denominator? Are class rights, eligibility and material separate consents included? Does each control statement identify the outcome and mechanism it concerns? Are assumed cooperation and future rights distinguished from presently supported ones? Derive the requested conclusion from those rights and rules (§4.3). If it depends on a further vote or consent, state what is already established and what could still change the answer.

### CGOV.2:8 - Common Anti-Patterns and How to Avoid Them

- **Share count stands for every right.** Recover the terms and calculate the right relevant to the matter.
- **An indirect cash-flow percentage becomes a control percentage.** Follow the voting, appointment or influence relation at each link.
- **A veto becomes a general power to direct.** State what can be prevented and under which conditions.
- **Possible votes become a completed decision.** Carry the count into the applicable decision procedure; do not claim that votes have been cast.
- **One regulatory control finding serves every use.** Keep its rule and purpose with the conclusion.

### CGOV.2:9 - Consequences

Financing, conflict, disclosure and minority-rights work can use a common account without erasing their different questions. A new instrument or agreement can require recalculation of only the affected rights. The method can reveal that an apparently dominant holder needs another participant's consent, or that an economic majority has little voting influence.

### CGOV.2:10 - Architectural Rationale

Rights attach to interests and arrangements under conditions; a percentage summarizes a selected calculation. Recovering the relations first prevents the summary from inventing powers. Keeping several control claims distinct also permits useful partial conclusions instead of demanding one complete ownership model before any work proceeds.

### CGOV.2:11 - SoTA-Echoing

The [OECD Corporate Governance Factbook 2025, chapter 3](https://www.oecd.org/en/publications/oecd-corporate-governance-factbook-2025_f4f43735-en/full-report/the-rights-of-shareholders-and-key-ownership-functions_b8fa461b.html) compares record dates, share classes, voting caps and other arrangements across jurisdictions. Sections 3.2 and 3.4 support choosing the applicable rights and denominator rather than assuming one share means one vote. The [G20/OECD Principles, II.E](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-5.html) provides the related distinction between economic and voting rights.

This pattern adopts their rights-sensitive approach and specifies the relation each calculation follows. An ordinary capitalization table remains sufficient when its holdings and terms answer the matter. Follow up where required or where further evidence could change the conclusion or its grounds. The comparative sources show where arrangements vary. For a claim about this corporation’s rights or informal control, use evidence about the corporation itself. Changed terms, holders, eligibility or the receiving control question reopen the affected calculation.

### CGOV.2:12 - Relations

CGOV.1 bounds the corporation and matter; CGOV.3 uses the resulting rights to establish authority. Conflict analysis, disclosure and minority protection can consume the same account.

FIN.11 compares financing mixes and can use the consequences of a proposed rights change. Its financial comparison does not establish the rights this pattern recovers. FPF A.6.REL supports distinguishing the participants and conditions of a relation; the corporate rules determine, for example, who is entitled to a distribution and which votes or consents count for this act.

### CGOV.2:End

## CGOV.3 - Establish Authority for Corporate Appointments, Removals, and Decisions

> **Type:** Method pattern
> **Status:** Stable

### CGOV.3:1 - Problem frame

Use this pattern when a practitioner must determine who may appoint or remove a holder, authorize a corporate matter, delegate a power, or act under an existing delegation. It helps directors, company secretaries, executives and advisers resolve authority that a title or organization chart leaves ambiguous.

Begin with the corporation, proposed act and date. Identify the power relevant to the recipient’s question. Existing authority can settle who may act. A limit or an effective-date bound can also settle whether a named person may act today, even if the name of a replacement remains unknown. A request to find someone who can act requires that additional result.

### CGOV.3:2 - Problem

A shareholder can nominate a director without making the appointment. An appointed director can participate in a board decision without individually holding the board's powers. An executive can have authority to buy equipment up to a limit while lacking authority for a larger purchase. An authority account that collapses these relations can send the matter to someone unable to make it effective.

A further failure is temporal: a valid future appointment is treated as effective today, or a revoked delegation persists in a directory.

### CGOV.3:3 - Forces

A clear allocation of authority allows action and accountability. Its use depends on the act, the holder, applicable limits and time. Reusing an adequate arrangement saves delay; resolving a genuine uncertainty prevents an ineffective or unauthorized act. Corporate powers, contractual consents and the acts that exercise them must remain distinguishable.

### CGOV.3:4 - Solution

#### CGOV.3:4.1 - Recover the source and holder of the power

Name the act and corporation. Identify the provision or qualified interpretation that allocates the power: to shareholders, a board, another organ or a person, as applicable. Use the corporation's actual model. A two-tier board, a one-tier board and a closely held company can allocate contributions differently.

For an appointment or removal, determine who can initiate, nominate, decide and make it effective. Recover eligibility, consent, term and any other condition that changes the proposed act. A nomination identifies a candidate when the rule still requires another act of appointment. Removal from an office and the consequences for an employment or other contract may require separate answers.

For an existing holder, use the appointment and its effective conditions to determine whether it covers the act at the time in question. If the terms and evidence rule out the appointment taking effect by today’s act, it cannot authorize that act. Merely finding a later date in a record may leave an earlier effective act open. Investigate a disputed date or missing term when it could change the answer needed.

#### CGOV.3:4.2 - Trace a delegation and its limits

Where the act relies on delegation, identify the delegating power, recipient, permitted acts, conditions and effective period. Check whether the source permits the delegation and, where relied on, further delegation. A person's title can help find that basis but does not supply its terms.

Read the unit and period of the limit in the delegation. A limit can cover each purchase, connected transactions together, or total expenditure in a period. With two purchases of 60 and a limit of 100, independent per-purchase authority can cover both. A single limit on their combined cost precludes committing to both and may still permit either one. Establish which purchases count together for the act in question. Check any reserved decision or additional consent that applies.

Separate the authority to decide from the authority to communicate, sign or implement the result where different rules govern them. Also retain any other party's required consent. An organ's decision power does not establish that the consent has been given.

#### CGOV.3:4.3 - Determine what can happen now

Apply the governing conditions to the act and its participants. For a route to authorization, work back from the proposed act through the powers, appointments, delegations and consents it requires. Identify who can act at each point and on what authority. Show how the acts can take effect in the permitted order and periods, including any that must take effect together. State which acts are still needed. A question about one power can end with a decisive condition. Distinguish an outstanding act from uncertainty over the rule.

Return the supported answer to the person or body for whom the authority question was commissioned. A question about an earlier act can end with the authority effective at the time. For a proposed appointment or delegation, the answer identifies who can make it and what governs its effect. It does not make the appointment or delegation; the authorized participants must perform that act under the applicable procedure.

For a routine matter a short answer can name the act and participant and show why the relevant power covers the act on that date or which limit or condition rules it out (§5.1). A disputed major transaction may need the provisions and reasoning retained so another practitioner can examine them. A new matrix or legal opinion is useful only when the receiving question needs it.

### CGOV.3:5 - Archetypal Grounding

#### CGOV.3:5.1 - A purchase, a future appointment and a signing power

In a constructed corporation, the supplied rules and effective instruments establish the following arrangement:

- The board decides equipment purchases above 100.
- The operations director may decide ordinary equipment purchases up to and including 100. The delegation's other conditions are met.
- A purchasing officer may sign an approved order, but has no separate power to approve it.
- Dana's appointment as a director takes effect on 1 October.
- The board can validly decide the present matter with its existing eligible members; no other consent is required in this case.

On 25 September, an ordinary equipment purchase of 120 is proposed. Applying the amount condition sends the decision to the board. Dana's future appointment supplies no present participation right. After a valid board decision, the purchasing officer can sign under the signing authority. The officer's ability to sign did not authorize the purchase.

Change the purchase to 80 with the other conditions unchanged. The existing delegation lets the operations director approve it without a separate board decision.

#### CGOV.3:5.2 - A real constitutional example

The United Kingdom's model articles for private companies limited by shares distinguish directors' management powers, a shareholder reserve power, delegation and appointment in articles 3–5 and 17. They illustrate why appointment, a shareholder direction and a delegated executive act require different questions. A company can use amended articles, and other law can affect their operation. Determine which provisions govern the company before relying on the model articles.

### CGOV.3:6 - Bias-Annotation

Prestige, shareholding or a senior title can be mistaken for power to act. The reverse bias is to require a higher organ's approval for every matter. Use the scope and conditions of the actual power: respect a real limit while allowing ordinary delegated work to proceed.

### CGOV.3:7 - Conformance Checklist

Trace the named participant’s authority to the rule and any appointment or delegation effective for this corporation, act and date. When an affirmative route is requested, can the required decision, any further delegation, signing and other consents take effect in the proposed order (§4.3)? Are nomination, appointment and removal distinguished where their effects change? A limit that excludes the proposed act can settle an authority question. Establish exercise separately when the conclusion concerns an act that occurred.

### CGOV.3:8 - Common Anti-Patterns and How to Avoid Them

- **An investor's nominee is counted as appointed.** Apply the appointment rule and its effective conditions.
- **A director's office gives them all board powers.** Recover the collective decision rule and any individual delegation.
- **Signature authority substitutes for approval.** Identify the decision basis that the signer is permitted to implement.
- **Every uncertainty causes escalation.** Use a sufficient existing answer; seek further interpretation where the answer or its grounds depend on it.
- **A future or revoked power is treated as present.** Apply its effectivity conditions at the proposed time.

### CGOV.3:9 - Consequences

Practitioners can send a matter to the right decision maker, use a valid delegation without repeated approval and identify the act needed when authority is absent. This also makes financial recommendations and organizational changes easier to use. An authority conclusion still leaves the merits of the decision and its proper exercise to the methods that answer those questions.

### CGOV.3:10 - Architectural Rationale

Corporate authority combines a source of power with a holder or organ, act and conditions. Keeping those relations visible explains both why an arrangement permits action and where it stops. It avoids replacing corporate rules with a generic responsibility chart, while allowing that chart to remain a useful summary.

### CGOV.3:11 - SoTA-Echoing

The selected source line is authority under the applicable corporate arrangement. The [UK model articles](https://www.gov.uk/government/publications/model-articles-for-private-companies-limited-by-shares/model-articles-for-private-companies-limited-by-shares), articles 3–5 and 17–18, provide a concrete example of differentiated powers and appointment conditions. [Companies House guidance on model articles](https://www.gov.uk/guidance/model-articles-of-association-for-limited-companies) explains their status and variation. This pattern adopts provision-based recovery while leaving the legal content jurisdiction-specific.

A responsibility matrix is a useful alternative summary when its assignments are already established. It becomes inadequate when it is asked to prove a power that its authors never recovered. The additional work here is limited to that unresolved power and its conditions. The sources illustrate the powers and appointment conditions of one legal arrangement. Changes in law, constitution, appointment or delegation reopen the affected authority conclusion.

### CGOV.3:12 - Relations

CGOV.1 supplies the matter and governing basis; CGOV.2 supplies the relevant shareholder and control rights. The authority account can be used in board design, conflict handling and corporate decision work. For advice under FIN.16, it can identify who has power to decide or authorize a proposed act. Use the commission and any duty of notice to determine who is to receive the advice.

OCE.6 uses a corporate appointment or authority result when establishing an organizational arrangement; it does not supply the corporate-law predicates itself. For an administrative action that depends on this authority, ADM.2 can use the established appointment or delegation to identify the relevant participants and relations. FPF A.2.1 helps distinguish an effective assignment from a proposal or record. When practitioners cannot connect a rule-relevant operation to the encompassing corporate act, B.1.5.EW helps recover that constituent/encompassing relation; an authority chart alone is not a description of how the work is performed.

### CGOV.3:End

# Part II - Governing contributions and conflicts

## CGOV.4 - Design Board and Executive Contributions

> **Type:** Method pattern
> **Status:** Stable

### CGOV.4:1 - Problem frame

Use this pattern when a corporation's board and executive management cannot explain what they need from one another, when directors take over delegated work, or when the board receives a completed proposal too late to influence it.

Begin with the matters the arrangement must handle. Identify the holder of the right to bring each matter and the power or duty of each participant. When another party submits on the holder’s behalf, establish its mandate to the extent the validity of the submission depends on it. A commission for one investment decision may finish with an allocation of its contributions. A standing arrangement must support the range of matters and combinations of requests those participants may bring. Determine which preparation, scrutiny, decision, action and review each requires and how their results reach the responsible parties. Reuse a sufficient existing arrangement.

### CGOV.4:2 - Problem

A chart can place the board above the chief executive while saying little about their work. Directors then choose suppliers instead of examining the investment case, or approve a strategy without receiving its material alternatives. Executives may wait for guidance that the board expects them to propose.

A person can also contribute in different capacities. An executive director prepares a management recommendation and participates in the board's deliberation under the duties of that office. Treating the person's several contributions as one undifferentiated permission obscures both responsibility and challenge.

### CGOV.4:3 - Forces

The board needs enough involvement to govern the corporation and enough distance to challenge management. Executives need room to act under their authority and a usable way to obtain decisions outside it. More information can reveal a problem, while excessive reporting consumes the time needed to understand it. The appropriate arrangement depends on the corporation's powers, ownership, business and capabilities.

### CGOV.4:4 - Solution

Design the contributions around corporate matters and the decisions they require. Use the applicable powers to constrain the design. For preparation, deliberation, decision, execution and review, identify who uses each result and what they use it for.

#### CGOV.4:4.1 - Recover the corporate contribution that is failing

Establish what the arrangement is commissioned to cover. For one matter, identify the required decision, interests, duties and rights. For a recurring class, derive the relevant variations from the governing rules and the work the board and executives must perform. A case can help reveal a consequential difference. Check which other permitted matters or combinations it leaves open. Use CGOV.1–CGOV.3 where authority or rights remain unresolved.

Ask what the responsible organ must accomplish. It may need to set a direction, decide a reserved matter, challenge assumptions, oversee performance or correct a failed arrangement. Select the contribution relevant to this corporation and determine who can provide it under its governing rules.

Retain the limits on that allocation. Where a power cannot be delegated, design supporting preparation or review without transferring the decision. In a two-tier system, identify the actual supervisory and management organs instead of copying a unitary-board design.

#### CGOV.4:4.2 - Connect the contributions

For each necessary contribution, identify its performer, result, receiver and use. Specify when the result is needed and how an unusable or disputed return is handled. If the recipient must still be free to choose, check what could foreclose an alternative, including an earlier commitment or the expiry of an offer. Allow time to examine and use the contribution while the choice remains open. If a commitment has already been made, establish its effect and what the recipient can still decide (§5.1).

Keep the different operations visible. Preparing a proposal, challenging its assumptions, making a decision, carrying out that decision and assessing what happened need not belong to the same participant. They are related through their results; writing them in one column headed “responsibility” can hide the required exchange.

Design enough access for the recipient to do the work. If participants must examine a technical assumption, trace it back to the work that supplied it and arrange for someone able to explain and defend or correct it to hear the challenge in time. For an exception that cannot wait for the next meeting, check the delegations (CGOV.3) and how soon the authorised holder can act, including how to convene a body or obtain the required assents in time. Use existing information and specialist contributions where they suffice.

#### CGOV.4:4.3 - Compare feasible arrangements

Compare ways to obtain the missing contribution under the governing rules. A revised agenda and earlier proposal may suffice. Other cases need a different allocation, specialist assistance, a committee or an amendment to delegated authority.

Consider the effect on judgement, response time, information access, capability and burden. Check the whole arrangement: assigning the same scarce practitioner to prepare, review and decide can make an attractive diagram unworkable or defeat the intended challenge.

Show how the participants will obtain the necessary contributions by the time they must act. One finding can serve several recipients if its terms, access and timing meet each need. Separate confidential deliberations can compete for one specialist even though either would be feasible alone. For a continuing arrangement, account for the combinations the participants may require and the permitted means of handling them. If a booking or disclosure must precede the requests, show how to prepare on what is known then and still serve every permitted combination as it becomes known. Use known commitments and resources directly where they settle feasibility. Ask participants about their work, agreement or interpretation when the answer depends on it.

#### CGOV.4:4.4 - Return the design and the changes needed to use it

Return the selected allocation with its reasons, unresolved conditions and required corporate acts. An existing arrangement may be retained with one repaired information path. A changed power may require an amendment or delegation by the authorized organ.

Distinguish design, adoption and use. Check appointment, access, resources and competence where the work is performed. Reopen the affected design when its basis changes or a failure shows that a participant lacked a contribution they needed or that the arrangement left a duty unfulfilled. One failure in scope refutes a claim of success on every occasion. To disprove that the design allows the work, show where the required contribution cannot be obtained under the permitted arrangements, including any available fallback.

### CGOV.4:5 - Archetypal Grounding

#### CGOV.4:5.1 - Management prefers a supplier before the board sees alternatives

In a constructed manufacturer, investment above 500 is reserved to the board. Management may investigate alternatives. It prefers a supplier for a proposed investment of 700. The supplier has offered a delivery date and the corporation has made no binding purchase commitment. The board has yet to see a smaller option or the consequences of postponement.

While the board can still choose, management brings the alternatives, their financial consequences and the unresolved technical assumptions. A specialist answers the technical question. If the board approves the investment of 700, management chooses how to implement it within that decision and its existing authority.

If management has already bound the company, first establish the effect of that commitment and what the board can still decide. Changing the procedure for future investments cannot by itself reverse the earlier act.

#### CGOV.4:5.2 - One person contributes as executive and director

A chief executive also sits on a unitary board. Under the supplied arrangement, management prepares operating forecasts and the board reviews performance and decisions reserved to it. A forecast is missed.

The chief executive explains the forecast and proposes a response in the executive capacity. In board deliberation, the same person participates subject to the duties and conflict rules of the directorship. Other directors need access to the reasons for the miss and a way to question the response. Treating the executive report as the board's own review would leave that contribution unperformed.

### CGOV.4:6 - Bias-Annotation

A familiar national or listed-company model can be mistaken for the corporation's own arrangement. Another bias treats a board's intervention as inherently better than delegated action. Start from the applicable powers and the contribution at risk; assess the burden introduced by the proposed change.

### CGOV.4:7 - Conformance Checklist

Does the design allocate the contributions needed for the commissioned matter or range of matters, under the governing powers? Can the responsible participants obtain and use their information and support in time, including when independently permitted calls occur together? What establishes the design, its introduction and its subsequent use respectively? Existing authority and sufficient support can sustain ordinary delegated action.

### CGOV.4:8 - Common Anti-Patterns and How to Avoid Them

- **The board receives only a completed choice.** Bring consequential alternatives and assumptions while the responsible organ can still affect the decision.
- **Oversight becomes a second management team.** Identify the governing contribution and leave delegated execution with its authorized performers.
- **An executive report is counted as independent challenge.** Arrange the questioning and assessment required by the matter.
- **A revised chart is treated as a working arrangement.** Establish the needed powers, participants, access and resources before relying on it.

### CGOV.4:9 - Consequences

The board can obtain the contributions it needs without taking over routine executive work. Management can recognize when to proceed and when to return a matter. The design also exposes missing expertise, overloaded participants and ineffective information paths.

### CGOV.4:10 - Architectural Rationale

Contribution design begins with what must be accomplished, then uses authority to constrain how work may be allocated. A position title alone provides neither part. Keeping results and their receivers visible makes the arrangement adaptable: a failed information return can be repaired without restructuring the corporation.

### CGOV.4:11 - SoTA-Echoing

The [G20/OECD Principles, V.D](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-8.html) distinguishes board functions and recognizes variation in their allocation. The [FRC guidance, Division of responsibilities](https://www.frc.org.uk/library/standards-codes-policy/corporate-governance/corporate-governance-code-guidance/) distinguishes executive preparation and delivery from board contributions, including the different capacities of executive directors. Its guidance supports the UK Code.

This method combines that differentiation with contribution design: work from a needed result to its performer, receiver and conditions. A board-function checklist can orient a new design; an organization chart can summarize an established one. Neither alone explains the result exchange. Changes to the relevant legal or institutional basis require reconsidering affected allocations.

### CGOV.4:12 - Relations

CGOV.3 identifies the applicable powers; CGOV.5 develops a committee arrangement when the chosen contribution needs one. CGOV.8 supplies information-rights and disclosure conditions, and CGOV.13 examines the later accountability and performance consequences.

OCE.4 provides contribution-design operations; OCE.5 helps when a stable position must be defined. OPS can coordinate work and resources under an adequate existing allocation. A change to powers or organizational responsibility is a different action from scheduling work already assigned.

### CGOV.4:End

## CGOV.5 - Choose an Arrangement for Independent Corporate Oversight, with or without a Committee

> **Type:** Method pattern
> **Status:** Stable

### CGOV.5:1 - Problem frame

Use this pattern when a board cannot obtain a needed oversight contribution, when a committee lacks the remit or support to provide it, or when new committees are being proposed without a clear receiving use.

Begin with the question the board or another responsible organ needs answered. Determine whether an existing arrangement can answer it and whether a committee is required by the applicable rules. If the commission calls for a design, supply its remit, participants, powers, information access, resources and return to the responsible organ, together with any conditions for putting it into effect. A feasibility question can also end with a reasoned finding that no permitted arrangement can operate by the required date.

### CGOV.5:2 - Problem

A committee can have a recognized name but no usable contribution. It reviews reports after the relevant decision, lacks access to those who can explain the problem, or passes a recommendation that nobody is assigned to consider. Adding another committee can divide information further.

An opposite error makes the committee a substitute for the board merely because it examined the matter closely. Expertise can inform a committee’s recommendation. To decide the matter itself, the committee needs the power to do so under the corporation’s rules or a valid delegation.

### CGOV.5:3 - Forces

Concentrated attention can improve oversight but also isolate it from the rest of the corporation. Independence can strengthen challenge, while expertise and information may be concentrated among interested participants. A standing arrangement supports recurring work; its meetings and support demands impose a continuing burden. Binding committee requirements constrain the available alternatives.

### CGOV.5:4 - Solution

*What must oversight establish, for whom and by when? → What arrangement do the rules require? → Who can independently question the proposal, the conduct or the evidence? → What information and help can they all call for? → Can we supply it in time? → Who can act on the answer?*

#### CGOV.5:4.1 - Identify the needed contribution and permitted alternatives

State the matter or recurring class of matters, the expected oversight result and its receiver. Recover any requirement concerning the committee's existence, composition or powers. Use the corporation's actual rules, including relevant listing or sector requirements. Establish which of them apply before borrowing an arrangement from another corporation.

Start with the judgement owed. If a decision or correction depends on it, work back from that act. For a proposal, try its grounds with a key assumption missing or changed (CGOV.7 §4.1). For oversight of conduct, use the transactions and the accounts of those entitled to raise concerns to identify what the body should have heard. Compare that with the agenda (§4.4). Find who could spot a discrepancy and allow time to challenge it, obtain an answer and make any revision still possible. Identify where the present arrangement would lose the question, the evidence or the time to act.

Where the rules allow a choice, could earlier access or specialist advice remove the obstacle on the existing board agenda? What could a committee already empowered to hear the matter investigate and bring back? If the examination needs protected access, sustained attention or powers that the participants lack, compare changing an existing remit with establishing a temporary or standing committee. Match the term and capacity to the frequency and duration of the work and any continuing requirement (§§5.1–5.2).

Compare on the same matter, authority and deadline. A smaller group may be able to investigate earlier. Allow for the work of getting the evidence to it and bringing reasons and dissent back to those who must judge. A direct hearing may let them pursue a question the smaller group missed. One workable design shows that the board can arrange the review. To choose between designs, weigh the additional benefit of each change against its full cost.

#### CGOV.5:4.2 - Define remit and relation to the responsible organ

Specify the matters covered, the questions to examine, the expected return and its timing. Establish what the board, committee or individual acting under the arrangement may request, investigate, recommend or decide. Distinguish an effective power from a proposed delegation.

Identify the response the recipient owes. They may need to consider a recommendation, make a reserved decision, remedy an information gap or act on a material exception. State how an urgent or unresolved matter reaches that recipient.

Coordinate overlapping remits. Identify which result each body needs from the others and who reconciles their implications for the corporate decision. Trace their findings back to the evidence. Would an error in a shared source survive all their checks ([CGOV.9 §4.4](https://fpf.tools/CGOV.9:4.4))?

Recover which facts each conclusion assumes about the same activity, terms and date. If two conclusions rely on the same premise, change it once and follow the change into both. Vary assumptions together where they can change together. Can a recommendation survive on independent grounds? If different assumptions remain tenable, return the conclusions that go together under each. Combining the favourable part of each may promise an outcome neither supports (§5.1).

#### CGOV.5:4.3 - Make membership and support workable

Choose members for the competence, time and eligibility the contribution requires. Independent of whom and for what matter? Examine the relationships that could affect judgement under the governing criteria. For a particular conflict, use [CGOV.7 §4.2](https://fpf.tools/CGOV.7:4.2).

Provide access to needed information, specialists and protected ways to raise a concern. If a concern implicates whoever sets the agenda, identify an eligible recipient. Can the party raising it reach that recipient without going through the implicated party or relying on a route that party controls? Where independent advice is warranted, arrange a usable way to commission and receive it. Would the same matters still come up if asking for advice also exposed the executive to scrutiny? Trace what the board could learn even if the executive no longer brought the question. Compare giving the reviewer a separate source with changing how the board obtains advice, keeping the scrutiny and disclosure the rules require (§11). A member who is formally eligible but cannot obtain the necessary facts may be unable to perform the task.

**Could they serve together?** For each permitted combination of demands, include the members’ other assignments and the specialist work they can call for. Count a shared contribution once only if one performance may serve all the recipients and reaches each in time. Allow for separate delivery, protected hearings and any judgement a member has to make personally. Who can resolve competing calls and when (§5.2)?

For simultaneous appointments to a fixed set of posts needing distinct members, list the candidates who could qualify, take office and serve in time for each post. When appointments bind, keep only pairings that work in every situation still possible on the appointing body’s information. For finite lists, if these individual conditions and distinctness are the only restrictions, [try a full assignment](https://fpf.tools/C.32.MWA.PP:4.7.1). To use a shortage as proof, account for everyone who could serve. If the candidates available across a group of posts are fewer than the posts, that group cannot be filled. The assignment procedure either fills all posts or finds such a group.

If joint interests, calls on shared help or the timing of appointments constrain the whole, test the proposed membership with its support. A different assignment can work where the first fails. To make a commitment before the demands are known, find one preparation that permits a timely response to every combination, with each participant acting on what they can know then ([C.32.MWA.PP §4.7.3](https://fpf.tools/C.32.MWA.PP:4.7.3)). If the timetable depends on a committee surrendering its right to call for help, first secure a permitted agreement or change of rule.

#### CGOV.5:4.4 - Return the arrangement and its use conditions

Return a design that the authorized participants can adopt. Identify any needed appointment, delegation, access provision or resource commitment. The responsible participants carry out those acts under the applicable procedures. Confirm the resulting conditions before relying on the arrangement.

To rule out the deadline, establish why every permitted arrangement fails. An upper bound on the number who can qualify and serve together by then suffices if it falls below the required minimum (§5.2). A short list of confirmed names alone leaves open who else could qualify. Report any missing condition and the choices it affects.

**Did the arrangement work?** Establish who may review the board or committee and who can act on a finding about its members. Check the independence and access required for that review. Reconstruct what should have come before the body from the transactions and from all those entitled to raise concerns, including any whose submissions could be missing from the agenda. Compare this with the agenda and recorded responses. If those under review select every case, seek a permitted way to check for omissions or limit the conclusion to the cases examined.

For a material objection, who could have found the grounds, raised it and obtained an answer? Compare what those participants could do with what they actually did. Follow the answer or the unresolved objection to the responsible organ while it could still act. A board may consider and reject an objection. Look for the board’s reasons and the action taken, including any follow-up still due.

For a proposed arrangement, follow a material objection through the permitted channels and allow time to hear it, investigate and revise the advice. If records of ordinary work leave a consequential doubt about how people would respond, consider a permitted exercise that could resolve it. Check which steps it actually tests and what remains unknown in ordinary work. Compare the contribution with the burden, repair the remit or support as needed and retire a temporary arrangement when its work is finished and the rules permit.

### CGOV.5:5 - Archetypal Grounding

#### CGOV.5:5.1 - An acquisition review without a new permanent committee

In a constructed corporation the board may appoint a temporary advisory committee. The board retains the acquisition decision. The proposal needs financial and technical assessment and scrutiny of a director’s relationship with the seller. The board needs an independent challenge to the assumptions behind the funding request, with time for the specialists to revise their advice before the vote.

The decision meeting is the board’s only remaining session before the offer expires. Under the supplied rules, only the board in session or a committee it appoints may question the specialists on the protected records. Circulating their summaries would leave no way to pursue a discrepancy in time. Two eligible directors can be appointed now, hear the specialists together tomorrow and obtain a revised assessment before the meeting. No existing committee is available. A standing committee would add continuing duties with no further acquisitions in prospect. The board chooses a temporary committee. With an earlier board hearing and the same access it could save the appointment and reporting work by hearing the specialists itself.

The design uses two eligible directors with access to financial and technical specialists. Its remit is to examine the proposal, alternatives and identified conflict conditions and return the findings before the board deliberates. It may request information and recommend changes. A material unresolved finding goes straight to the board.

This design requires the authorized appointment and access arrangements.

After the appointments and access arrangements take effect, the finance team assumes production starts three months after purchase. The technical assessment requires six months for commissioning. The two committee members ask the specialists to reconcile these assumptions. On the six-month basis, the financial specialist's revised assessment raises the pre-production funding requirement from 12 to 18 million currency units. The technical specialist finds no supported way to bring commissioning forward. The committee returns that common timing basis and revised funding requirement to the board, retaining the unresolved conflict conditions. The existing advisory remit suffices. The board still has to resolve the participation question and decide whether to proceed. Splitting the work between a finance committee and a technical committee would still leave the board needing compatible assumptions (§4.2).

Suppose the board still approves. Did the review reach the eligible directors in time (§4.4)? A record of their discussion before the vote could show them examining how to finance the extra six million and explaining why they relied on the revised estimate of the cash needed before production. If the report arrived after the vote, ask whether the committee conveyed the findings earlier by a permitted route. The vote alone tells us little about how the directors used the findings. Close the temporary arrangement when the rules permit and its work and any required handover are complete.

#### CGOV.5:5.2 - A required committee with missing capability

A company's applicable rules require an audit committee and specify its composition. Its members meet those requirements but cannot interpret a new reporting issue. Eliminating the committee is not an available response under the current rule.

The design question concerns the missing contribution: obtain appropriately qualified support, give members enough time and access to understand the issue, and preserve the committee's own oversight responsibilities. Hiring an adviser supplies an input. It does not transfer the committee's duties to that adviser.

Two of the audit committee directors also sit on a second committee. Can they do both jobs? By §4.3 check their time and expertise across both assignments. Even if the directors can attend at different times, suppose separate subgroups of the two committees can insist on an hour with the same specialist at the same time. One hearing can serve both if the rules permit sharing the evidence, the specialist can cover both questions in that hour and both subgroups can attend and accept it. If each can require a separate confidential hearing, neither an available director nor an extra meeting room frees the specialist. Before promising both hearings, secure different times on permitted terms or arrange a second qualified adviser if substitution is acceptable. If each can insist on a separate hearing with that very specialist during the same hour, the two promises are incompatible.

Now suppose the next term requires four independent members and the appointing body establishes that under each permitted arrangement no more than three can qualify and serve together by then. Different arrangements can admit different people. That rules out the date (§4.4). Consider instead a list of four available candidates. If one director is the only eligible person for each of two distinct seats, those seats alone defeat the proposed assignment. Seek another eligible person for at least one of them, then check the whole membership again.

In a separate appointment there are two candidates. Tomorrow’s disclosure will disqualify exactly one. The appointing body does not yet know which. Neither appointment can guarantee coverage if made irrevocably today. If appointment can wait until after disclosure and the remaining candidate can take office in time, the body can then appoint that candidate.

### CGOV.5:6 - Bias-Annotation

An impressive committee catalogue can hide duplicated work and overloaded members. Conversely, dislike of bureaucracy can obscure a required or valuable independent contribution. Compare the work obtained and its full burden within the actual legal and institutional constraints.

### CGOV.5:7 - Conformance Checklist

Which oversight result was commissioned? Does the design meet the applicable conditions for remit, powers, information and capacity, including demands the members must meet together? If no arrangement can meet the deadline, does the ground cover the permitted alternatives? For a claim that the arrangement took effect or performed its work, which appointments or oversight acts establish that particular result? What was missed, and could the responsible organ still act when it heard an objection?

### CGOV.5:8 - Common Anti-Patterns and How to Avoid Them

- **Copying another corporation's committee list.** Recover the needed contribution and the rules that apply here.
- **Treating the charter as operational capability.** Establish the participants and support needed to use it.
- **Every committee reports in isolation.** Connect their results where the same decision depends on them.
- **The committee's recommendation is called approval.** Apply the actual decision authority.

### CGOV.5:9 - Consequences

A board can obtain focused oversight while retaining the matters for which it remains responsible. Unnecessary permanent structures become easier to avoid, and a required committee's capability gap becomes actionable. Independence, expertise and access may impose costs that the corporation must accommodate or confront as an unresolved condition.

### CGOV.5:10 - Architectural Rationale

A remit, effective appointments and resources can equip a committee for oversight. To establish that it supplied the oversight a corporate act needs, examine the review it performed.

### CGOV.5:11 - SoTA-Echoing

The [G20/OECD Principles, V.E.2](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-8.html) discuss committee remits, support and proportionality while preserving the board's responsibility unless the legal arrangement provides otherwise. The [FRC guidance, paragraphs 87–95](https://www.frc.org.uk/library/standards-codes-policy/corporate-governance/corporate-governance-code-guidance/) adds practical treatment of committee composition, terms, capacity and coordination. For reviewing the body itself, paragraphs 172 and 179–180 discuss feedback and access to the work of the board. The guidance concerns the UK Code setting.

Which matters justify a separate hearing? [Chen and Wu, *The Structure of Board Committees*, §§2 and 4.2.1](https://www.hbs.edu/ris/download.aspx?name=17-032.pdf) examine specialization and the risk of separating information. They find that directors serving on several committees tend to sit on related ones. That association does not tell this board whether joint membership would help. In §§4.2–4.3, consider appointing one director to both committees where they can share information. Compare what that person can convey and the competing calls on their attention with direct board scrutiny or an agreed exchange between committees. Reconsider the choice when access, disclosure limits or workloads change.

[Adams and Ferreira, *A Theory of Friendly Boards*](https://personal.lse.ac.uk/FERREIRD/1970.pdf) model why an executive seeking advice may withhold information that would also enable closer monitoring. [Duchin, Matsusaka and Ozbas, *When Are Outside Directors Effective?*](https://www.sciencedirect.com/science/article/abs/pii/S0304405X09002529) find different performance effects of adding outside directors at different costs of obtaining information. Neither result establishes anyone’s conduct here. When closeness supplies access but impairs independent challenge, retain the knowledgeable participant as a source where permitted and give the reviewer a separate way to investigate (§4.3).

### CGOV.5:12 - Relations

CGOV.4 identifies the needed contribution and CGOV.3 supplies authority conditions. CGOV.6 exposes conflicts relevant to membership or a matter; CGOV.7 guides review and decision preparation under an adequate arrangement. You can use an existing arrangement without repeating the design.

OCE.4 supports the design of contributions and their receiving uses. CGOV.9 and CGOV.10 provide the domain work for internal control and audit.

### CGOV.5:End

## CGOV.6 - Expose Conflicts and Related-Party Interests

> **Type:** Method pattern
> **Status:** Stable

### CGOV.6:1 - Problem frame

Use this pattern when a corporate matter may be influenced by a participant's other interests or duties, when a transaction involves a connected party, or when a proposed exclusion needs a reason beyond disagreement with that participant.

Begin with the matter, the participant's contribution and the duty or rule that governs it. Identify the potentially competing interest and how it could affect the contribution. Return a supported conflict account, the applicable participation or disclosure conditions and any unresolved question that changes handling of the matter.

### CGOV.6:2 - Problem

A director may influence a purchase from a business in which they have an interest. A controlling shareholder may benefit from terms that disadvantage other holders. A specialist's payment may depend on the transaction they are asked to assess. Without recovering these relations, an apparently ordinary recommendation can conceal a conflicted contribution.

Yet differences in preferences are common in legitimate corporate work. One director may prefer growth and another distributions; an engineer and a salesperson may favor different product characteristics. Declaring a conflict merely because their preferences differ can suppress useful deliberation and obscure the actual duty at risk.

### CGOV.6:3 - Forces

The corporation needs relevant knowledge, including knowledge held by interested participants. It also needs judgement and participation under the applicable duties and safeguards. Early disclosure can permit appropriate handling without an accusation of misconduct. Excessive investigation can delay a usable decision; inadequate inquiry can leave an important interest hidden.

### CGOV.6:4 - Solution

Recover the conflict as a relation in a particular matter. Identify its consequences under the applicable corporate rules before selecting how to handle it.

#### CGOV.6:4.1 - Connect the matter, participant, duty and interest

Name the proposed act or decision and the contribution the participant would make or already made: preparing information, negotiating, advising, deliberating, voting or implementing. Recover the duty or participation condition relevant to that contribution. A shareholder, a director and an external adviser need not have the same duties even when they support the same outcome.

Compare what each outcome would mean for the participant and for the company. Check the participant’s declarations and any relevant holdings, appointments or payment terms you may examine for another interest or duty. It may involve an economic benefit, a family or business relationship, another appointment, dependence on a participant, or an incentive tied to the outcome. Explain how the interest or other duty could influence this contribution.

A conflict can concern the risk of affected judgement before any improper act is shown. An allegation of misconduct needs evidence of the alleged conduct.

#### CGOV.6:4.2 - Apply the relevant related-party and participation rules

Establish which definition governs the present use. A reporting definition of a related party and a rule requiring transaction approval may cover different relations or thresholds. Apply each to its own question.

Use existing qualified ownership, appointment and relationship information where sufficient. Determine the consequences of the established relation: disclosure, restricted participation, another decision body, a required review or an applicable exception. Several conditions may apply together.

Keep an exemption within its stated scope. An exception from one approval procedure does not by itself remove a different disclosure or substantive duty. Equally, a related-party label does not by itself establish a prohibition: the applicable rule and transaction conditions decide what is required.

#### CGOV.6:4.3 - Resolve the uncertainty that changes handling

Separate an established relation, a plausible concern and an unresolved factual or legal question. Ask what answer would change participation, the permitted act or reliance on the contribution.

Use a sufficient current declaration or other qualified result. Seek additional information where its attainable contribution justifies the acquisition, interpretation, delay and displaced work, or where a binding condition requires it. A required condition that cannot be established can prevent the dependent act even when further investigation is not worthwhile.

Where a legal rule itself is uncertain, obtain the relevant qualified interpretation or limit the conclusion.

#### CGOV.6:4.4 - Return the conflict and its consequences

Give the practitioner handling the matter the relevant duty, interest, affected contribution, applicable rule and resulting conditions. Identify any required declaration and its recipient, exclusions or other safeguards, while distinguishing a required action from one already performed.

State which participation condition is met and on what grounds. A disclosed connection can trigger a restriction before the participant acts. An applicable exception or a complete declaration acceptable under the rule may settle eligibility. If voting requires a filed declaration and it was not filed by the vote, the person cannot vote under that rule. If filing is unknown, establish whether the available evidence suffices for admission and say what can still be decided. An incomplete search may still reveal a connection sufficient to apply a restriction.

Use CGOV.7 when the matter needs an independent review or an arrangement for eligible participants to decide. Reopen only the affected conclusion if the interests, terms, participants or applicable rule change.

### CGOV.6:5 - Archetypal Grounding

#### CGOV.6:5.1 - A warehouse owned by a director's business

In a constructed company, director Arun owns the business offering a warehouse to the company. The supplied corporate rule requires disclosure of that interest and excludes an interested director from deliberation and voting on the purchase, apart from answering factual questions at the eligible directors' request. The rule's other applicable conditions are known.

Arun’s interest in the seller’s proceeds matters because his role would otherwise allow him to influence and vote on the proposed purchase. The supplied participation rule applies before he casts a vote. Its application requires neither a finding that he influenced the board nor proof of an unfair price.

The result identifies Arun’s interest, the required disclosure and his participation limits. Assessing the price and deciding whether the purchase can go ahead remain for the relevant specialists and eligible decision makers.

#### CGOV.6:5.2 - Competing horizons and a separate incentive

Two directors disagree about retaining cash for investment or distributing it. Both rely on forecasts and claim to be pursuing the corporation's interests. The disagreement alone supports a comparison of alternatives, not a finding that one must leave the decision.

Now add a supplied fact: the director advocating a distribution receives a substantial personal bonus from a different company if this corporation makes a distribution this quarter. That director now has a financial interest in the decision beyond the stated judgement about the corporation's use of cash. Examine the duty and the bonus arrangement under the rules governing the director’s interest and duties in this matter. The conflict analysis still leaves the financial merits of retaining or distributing the cash to be assessed.

### CGOV.6:6 - Bias-Annotation

A disliked recommendation can invite a search for a disqualifying motive. A familiar or trusted participant can produce the reverse bias. Apply the same matter-specific duty and relationship questions to both, and keep confidence in character separate from the rule governing participation.

### CGOV.6:7 - Conformance Checklist

For this matter, show from the available evidence how the participant’s other interest or duty could affect the contribution in question, or where that connection remains unproved. Does the rule used answer this participation or reporting question? Are established facts, uncertain concerns and allegations distinguished? Are the necessary safeguards and their actual performance kept separate? Does additional inquiry have a defined contribution and an attainable scope?

### CGOV.6:8 - Common Anti-Patterns and How to Avoid Them

- Disagreement is treated as disqualification. Identify the relevant duty and any other interest or duty that could affect the contribution. Apply the participation rule. A difference in preferences alone leaves the merits to compare.
- **A conflict is ignored until misconduct is proven.** Apply the preventive rule to the relation it governs.
- **Disclosure is treated as curing every conflict.** Check which other conditions the applicable rule retains.
- **One related-party definition is used for every purpose.** Recover the definition and threshold for the present use.

### CGOV.6:9 - Consequences

The corporation can handle a concern before it becomes concealed influence or an unsupported accusation. Valuable knowledge can remain available under appropriate participation conditions. A supported finding on conflict settles that condition for the named role. The other conditions for participation and the act still apply. Some cases retain unresolved facts or legal interpretations that limit only the conclusions depending on them.

### CGOV.6:10 - Architectural Rationale

A conflict account connects a contribution governed by a duty with another interest or duty that can affect it. This structure explains why preference difference alone is insufficient and why proof of misconduct is unnecessary for many preventive safeguards. Handling the conflict and choosing the transaction remain different operations.

### CGOV.6:11 - SoTA-Echoing

The [G20/OECD Principles, II.F](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-5.html) discusses related-party transactions, interest disclosure and varied approval safeguards. It recognizes that these transactions are not intrinsically improper and that legal frameworks can contain specific exceptions.

Identify the interest and the contribution it could influence, then apply the rules that govern this matter. An interests register can supply relevant facts. If a definition, transaction, interest or participation condition changes, revisit the conclusion that depended on it. The examples assume their rules.

### CGOV.6:12 - Relations

CGOV.2 supplies relevant ownership and control relations; CGOV.3 identifies the participant's authority. CGOV.7 uses the conflict account to arrange review and eligible decision participation. CGOV.8 handles the required information and disclosure questions. Use CGOV.11 to make the corporate decision.

PSDA.6 can represent legitimate value disagreements without resolving corporate eligibility. FPF A.6.REL helps recover the participants and conditions of the relation. C.11.DUA helps evaluate discretionary further inquiry; questioning a requirement's justification does not itself change its present legal force.

### CGOV.6:End

## CGOV.7 - Arrange Independent Review and a Disinterested Corporate Decision

> **Type:** Method pattern
> **Status:** Stable

### CGOV.7:1 - Problem frame

Use this pattern when a corporate matter needs review or decision participation protected from an identified interest, when a required independent contribution is missing, or when an expert opinion is being treated as corporate approval.

Start with the matter, the applicable authority and the conflict conditions. Identify the question that needs independent judgement, who may answer it and who may decide for the corporation. If commissioned to design the review, specify a workable arrangement. If an opinion is due, obtain its findings and limits. For a corporate decision, apply CGOV.11 or the existing corporate procedure.

### CGOV.7:2 - Problem

A report can be called independent because its author is outside the company, although payment depends on closing the transaction. A committee can consist of unconflicted members who lack the authority or information needed to decide. Conversely, competent advice can be unnecessarily repeated because nobody distinguishes a required review from an optional additional opinion.

Independence and competence answer different questions. Corporate authority answers another. Conflating them can produce an expensive review that leaves the real decision unprepared.

### CGOV.7:3 - Forces

The decision needs useful judgement within its time and resource constraints. Interested participants may hold essential information, while controlling the review through that information defeats its purpose. A mandatory safeguard must be satisfied or the dependent act limited; weigh what a discretionary inquiry could add to the finding, the decision or the grounds for either against its full burden (§4.1).

### CGOV.7:4 - Solution

*Which question requires independent judgement? → From whose influence, on what grounds? → Who has the competence, time and access? → How can the reviewer report an adverse answer? → What can the eligible participants decide now?*

Establish what judgement the matter requires and who is authorized to decide. One disinterested committee may have power to evaluate the evidence and decide in one reasoned act. Where these responsibilities belong to different participants, arrange for the evidence to reach those who can act on it.

#### CGOV.7:4.1 - Establish the required contribution

Recover the matter, the decision maker's powers and the conflict conditions. Under the rule governing this matter, identify any required specialist opinion, independent review, abstention, separate consent or eligible composition.

**Whose interests must the decision makers consider?** Establish this from their duties and the rights at stake. When testing the case for a transaction, compare its consequences with those of the available alternatives, including refusal where that choice remains open. What terms could the company obtain from an unrelated party, if any? Trace who gains, who gives up an opportunity and who bears the risk. Which differences might the proposer have an interest in leaving out (§5.3)?

Take a reason offered for acting or reconstruct one from the claimed benefit and the alternatives. Trace it back to the facts and assumptions it needs. Vary a doubtful one or restore an omitted alternative and see whether the reason still holds. Look for someone who could witness or verify the difference, including someone with different interests from the proposer’s. Check how they could reach an eligible participant while the choice is open. Set the question for the reviewer accordingly. State what they must assess independently, what they may take as given and which decision the corporation reserves (§5.1).

Reuse an existing result when its qualifications meet the need and the applicable rules allow it. For optional additional review, compare what it could add to the finding, the decision or the grounds for either with its full burden, including access, interpretation, delay and displaced work. Further inquiry can be declined without treating an unresolved material condition as satisfied.

#### CGOV.7:4.2 - Choose reviewers and eligible decision participants

Identify whose influence could impair this judgement. Consider the counterparty, proposer, interested director, controlling holder and anyone else specified by the applicable rules. Examine appointments, fees, prior involvement, material relationships and dependence where they affect the judgement. Who could determine the terms of an outside engagement, restrict a search, suppress an objection or penalize whoever raised it? Meet the applicable independence criteria and establish how the reviewer can exercise judgement under those conditions.

Select the needed competence and capacity as well. A disinterested reviewer who cannot examine the technical or financial claim does not supply that examination. A specialist can supply analysis to eligible directors without acquiring their decision power.

Establish who may commission the work, receive findings and decide. Apply the participation rules to each act. A person who may supply facts may have to withdraw before deliberation. After each exclusion determine who counts towards the quorum, who can vote and what consents remain necessary. Could the eligible directors examine the matter directly? Could an existing committee undertake the review? Where both are permitted, [compare what each could establish in time and at what cost](https://fpf.tools/CGOV.5:4.1). Set up a new arrangement only where the matter or rule requires it. If the remedy needs a replacement, establish when the appointment takes effect.

**If an interest changes or comes to light**, establish when it arose and what work it could have affected. Recheck the inquiry as well as the vote. Who set the question, selected the evidence and heard the objections? Replace an ineligible participant where permitted. Give the eligible reviewer access to the underlying material so they can make the affected choices independently. Preserve unaffected work where allowed and observe any requirement to repeat the review (§5.2). Repeat this inquiry if the matter or the appointment changes.

#### CGOV.7:4.3 - Provide access and obtain a usable review

Give the reviewer the question, relevant material, proposed alternatives and known limitations. Which assumptions and terms of comparison are fixed for this review? Which must the reviewer choose or test? If the reviewer must decide which parts of a transaction to value, which transactions to include or which alternatives to compare, arrange permitted access to the records needed to find and assess candidates, including those omitted from the proposal. Leave the selection to the reviewer. An accurate account of someone else’s selection can hide what they left out. Where an interested party controls the information, enable the reviewer to seek clarification and to report limitations directly to the eligible recipient. Use [CGOV.8 §4.3](https://fpf.tools/CGOV.8:4.3) for protected information.

Specify what the review will return, including the answer, reasons, scope, material assumptions and unresolved issues. The substantive analysis follows the relevant domain method. For several contributions, check which of their assumptions can hold together ([CGOV.5 §4.2](https://fpf.tools/CGOV.5:4.2)).

Ensure the reviewer can report adverse evidence and dissent to an authorized recipient even over the proposer’s objection. Who can seek an answer and return it to the participants in time? Check what actually reached them, including any qualifications dropped in a summary. If needed access is refused or the work cannot answer the question in time, return that limitation and its effect. A signature cannot supply the missing analysis.

#### CGOV.7:4.4 - Connect findings to the corporate decision

Give eligible decision participants the findings with their conditions and material dissent. Determine whether the required review has been obtained and whether remaining gaps permit the proposed deliberation or act. Return an affected gap to the relevant practitioner, adjust the proposed act or limit reliance as the governing rules allow.

Establish separately what each finding supports, whether eligible participants may decide and what they actually decide. Preserve a condition on the opinion wherever participants rely on it (§5.1).

A design for the review can be delivered before the review takes place. An independent opinion can finish the reviewer’s assignment before the board votes. If the assignment includes a decision, establish the act of the authorized participants. Where the board must exercise its own judgement, identify the choice left to it and trace how the directors assessed the grounds and reached their decision. The same decision could follow simply from copying a recommendation. A required opinion may have been obtained even when the board rejects the transaction on another sufficient ground. Trace its use where the procedure requires it or the question asks what informed the decision.

### CGOV.7:5 - Archetypal Grounding

#### CGOV.7:5.1 - A favourable valuation does not approve a purchase

In a constructed company, Arun's business offers a warehouse for 120. The supplied rules exclude Arun from deliberation and voting after factual questions. The remaining two directors form the eligible quorum, the board retains the purchase decision, and an independent valuation is required. No other consent is required in this case.

The valuer meets the company’s competence and independence requirements. The fee is independent of approval. With adequate property information, the valuer returns a range of 115–125 conditional on the stated occupancy assumption. The price of 120 lies within that range. The board stipulated occupancy. The valuer can use that figure directly to answer the conditional question. Suppose the valuer must choose comparable sales. If Arun sends accurate figures only for the highest sales, the valuer needs a way to find the others and decide which to use (§4.3). Assume the valuer had that access and made the selection independently.

The required review is available under its stated condition. The two eligible directors can now consider the purchase and alternatives under their decision rule. The report neither makes the decision nor establishes that the occupancy assumption is true. Material evidence against that assumption must reach the directors before they decide.

Suppose a tenant has given notice. The lease administrator can bring the notice to the eligible directors through the company secretary even if Arun omits it. Check the date and effect of the notice. If it defeats the occupancy assumption, the board needs a revised valuation to judge the price on the new terms. If the board also needs an assessment of the structure, ask the engineer about that. Check whether the valuation assumes a different usable floor area. Return to §4.4 before using those contributions in the vote.

#### CGOV.7:5.2 - Independence or a further report that adds nothing

Suppose the proposed valuer would receive the entire fee only if the purchase were approved. That dependence is relevant to the required independent opinion. Assess whether that interest is permitted under the applicable independence criteria and whether any permitted safeguard suffices. If it is disqualifying, change the engagement or select a qualified independent reviewer. Revisit §4.2 even if the property and proposed price are unchanged.

Return to the original fee and an independently selected set of sales. After the valuation one of the two eligible directors discloses a newly acquired interest in the seller. Suppose the same exclusion applies and the quorum remains two. The other director cannot decide alone. An unaffected valuation can still inform a properly constituted board. Suppose instead the interest existed earlier and that director restricted the sales the valuer could see. Restoring the quorum would still leave the comparison open. Restore access and have a qualified independent valuer make the selection afresh.

Alternatively, retain the adequate first opinion and suppose a participant asks for a second one “for assurance.” No rule or accepted assignment requires it, and the existing result already answers the valuation question under sufficient conditions. The eligible directors can use the first valuation and proceed to the decision.

#### CGOV.7:5.3 - The parent saves interest. Who bears the risk?

In the [guarantee case](https://fpf.tools/CGOV.1:5.1), suppose the parent would borrow more cheaply with its subsidiary’s guarantee and the subsidiary is free to decline. The subsidiary would have to pay if the parent defaulted. Under the rules in this example the subsidiary’s directors must justify the guarantee by its expected benefit to that company. Even an accurate estimate of the group’s savings leaves their question open.

What would the subsidiary gain for taking the risk? Suppose the parent offers a fee and promises reimbursement. The parent’s proposal counts the promise at face value. Ask a reviewer independent of the parent to examine what the subsidiary could actually recover in the circumstances in which the parent might default. If reimbursement depends on the very receipts whose loss would cause default, the directors need grounds for counting on another source of repayment. They can seek separate security, reconsider the fee in light of the exposure or decline the guarantee (§4.4).

### CGOV.7:6 - Bias-Annotation

More reviewers can appear safer even when they examine the same assumption and delay the decision. Familiar experts can appear independent despite a material relationship. Judge the needed contribution, competence and influence separately, and retain the cost of delay alongside the possible gain.

### CGOV.7:7 - Conformance Checklist

Trace who may give the independent judgement and who may decide for the corporation, even if one body can do both. What does the judgement establish on its stated assumptions? Are the competence, information, independence and participation conditions established to the extent needed for the commissioned design, opinion or act? After a withdrawal, who can still challenge the proposal, and who can still decide?

### CGOV.7:8 - Common Anti-Patterns and How to Avoid Them

- **External means independent.** Examine the relationships and incentives relevant to this matter.
- **An opinion is recorded as approval.** Establish what power the reviewer held and what the reviewer actually did. Where the reviewer only advises, the competent organ still has to decide.
- **Eligibility is treated as competence.** Obtain the missing specialist contribution or change the arrangement.
- Every unresolved question generates another report. Obtain the review the rules or the commission require. For any further report, compare what it could change in the finding, its grounds or the decision with its full burden.
- **Conditional advice becomes an unconditional board-paper conclusion.** Preserve the condition through its receiving use.

### CGOV.7:9 - Consequences

Eligible participants can use qualified findings without delegating their decision to the reviewer. Optional duplication becomes easier to avoid, while a required missing contribution remains visible. Some matters cannot proceed under the available time, access or eligible composition.

### CGOV.7:10 - Architectural Rationale

Review, participation and corporate decision are connected operations with different results. Keeping them separate explains why an opinion may be useful before any approval and why a legally capable organ can still lack the basis for a responsible decision. Keep the conditions of the finding with it when it reaches the decision makers.

### CGOV.7:11 - SoTA-Echoing

The [G20/OECD Principles, II.F](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-5.html) describe varied related-party approval arrangements, including independent review and restrictions on interested participation. [Sections V.A and V.E](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-8.html) connect independent judgement to corporate responsibilities, including duties within a group. Section II.F distinguishes the case for the transaction from the fairness of its terms. These principles compare arrangements across jurisdictions.

Who should choose the comparisons? In the [TaskUs merger proxy, 8 August 2025, “Opinion of Evercore” and the attached opinion](https://www.sec.gov/Archives/edgar/data/1829864/000119312525176997/d111106ddefm14a.htm), the special committee specified the Case A forecasts for the fairness analysis. The adviser selected transactions for comparison and expressed no view on the forecasts or their assumptions. Part of its fee depended on completion. The proxy identifies a division of judgement and an incentive. Whether a particular independence requirement is satisfied needs a separate assessment (§4.2).

Specifying a common assumption makes conditional valuations easier to compare. If the board needs the assumption itself examined, commissioning another calculation on those terms leaves that question open. For an independent examination give the reviewer the necessary discretion and access (§4.3). Eligible directors may be able to examine the assumption themselves where permitted. A committee with independent access to the underlying records might uncover an omission the directors would miss. Compare the two routes under CGOV.5 §4.1. Reconsider the arrangement when the question, relationships or access change.

### CGOV.7:12 - Relations

CGOV.3 identifies the applicable powers; CGOV.6 establishes the relevant conflict conditions. CGOV.5 supplies an oversight design and the conditions for using it. The necessary appointments, powers and support must take effect before practitioners can rely on that arrangement. Use the resulting findings and participation conditions in CGOV.11 to perform the corporate act.

PSDA.13 helps participants examine claims and preserve material disagreement. FIN and the relevant technical discipline supply their specialist analyses. C.11.DUA supports the choice of optional further inquiry while retaining a binding condition's present force.

### CGOV.7:End

# Part III - Information, control, assurance and decision

## CGOV.8 - Provide Corporate Information under Applicable Rights and Duties

> **Type:** Method pattern
> **Status:** Stable

### CGOV.8:1 - Problem frame

Use this pattern when a director, shareholder or other entitled recipient lacks corporate information needed for a decision; when a disclosure duty has arisen; or when confidentiality, selective access or an unreliable report prevents proper provision.

Start with the information, its recipient and the action or right it serves. For advice about entitlement, identify the right, restrictions, content and terms of provision. When provision is commissioned, supply the permitted material through the required channel by the applicable time, or identify what prevents doing so. An adequate disclosure already made can fulfil that duty.

Use the relevant practice for the underlying financial, technical or other specialist analysis. The applicable corporate rules determine which underlying documents a recipient is entitled to inspect.

### CGOV.8:2 - Problem

A company can publish many documents while withholding the fact that changes a shareholder's vote. A director can receive a favourable summary that loses the condition on which the analysis depends. Conversely, sending every requested file can expose information the recipient is not entitled to receive.

An information right, the available content and actual access are different conditions. A permission in the policy cannot compensate for an inaccessible portal; a working download link cannot supply the missing right.

### CGOV.8:3 - Forces

Recipients need enough information in time to use it. The company also has duties concerning confidential information, personal data and equal treatment. Preparing, checking and distributing information consumes resources; an indiscriminate demand for more detail can delay the very decision it was intended to improve.

Materiality depends on the disclosure regime and receiving use. A financial reporting threshold, an individual inspection right and the information a director needs for a particular decision may select different content.

### CGOV.8:4 - Solution

Connect the right or duty to the content, delivery and receiving use that fulfil it.

#### CGOV.8:4.1 - Establish the information question and recipient

Identify what the recipient needs to know and why: consider a proposed act, exercise a vote, inspect a record, receive a periodic report or understand a material change. Distinguish a shareholder acting for itself from a director acting for the corporation when that changes access.

Use CGOV.1–CGOV.3 for unresolved corporate identity, rights or authority questions. Use an adequate existing answer. If the parties or their administrative relations are unclear, use ADM.2 to establish them. If permission to read or disclose the material remains in question, use ADM.8 to check the action against the applicable grants, conditions and restrictions.

Recover the applicable source of the duty or right, its subject, timing, recipient and any conditions. Check a claimed restriction against the same use. If every applicable reading prohibits release of these data to this recipient, the answer to that request is already settled. Refer a disputed interpretation when its resolution can change what the recipient is entitled to or what the provider must do. A confidentiality label alone supplies no answer.

#### CGOV.8:4.2 - Select sufficient content

Determine the required content using the applicable disclosure or inspection rule. Where materiality governs, apply the criterion set by that rule. Include the assumption, uncertainty, relationship or changed fact whose omission would make the answer misleading for that use.

Obtain the content from the responsible practice. A corporate secretary can arrange for a financial explanation without inventing its valuation. Carry the relevant scope and qualification from the specialist answer into the disclosure.

Compare what the recipient could conclude or do from the summary with what the underlying result warrants for this use. Could a conditional forecast appear unconditional, or a proposal imply approval or an effective appointment? Restore missing qualifications. Check that the recipient can still obtain the required answer and grounds from the permitted material and the background they have (§4.3). Where they must judge the effect of a change, vary the assumption and trace how the conclusion depends on it. Obtain the explanation from the specialist if needed.

#### CGOV.8:4.3 - Resolve access and confidentiality together

Apply the permitted treatment to the particular information and audience. A protected annex, redaction, supervised inspection or a summary may be available under the governing rules. Select a form that preserves the recipient's entitlement and the information needed for its exercise. If the protection covers what can be inferred, check the releases together with other material available to that recipient. What could they now establish about the protected matter that was still open before? Check any proposed remedy against both the protection and the disclosure still owed.

Do not remove the substance of a right through a nominal access offer. An inspection available only after the vote may fail the relevant timing condition. Equally, a right to a summary may leave raw customer records outside the permitted disclosure.

Where disclosure must reach several recipients equally or simultaneously, coordinate the releases. If an error or selective disclosure has occurred, recover the applicable corrective duty and make the authorized correction. Work out who qualifies on the relevant date and what counts as provision for each. A representative’s receipt may serve several holders when the rule gives it that effect.

#### CGOV.8:4.4 - Provide the information and establish the relevant completion

Assign preparation and release to participants with the necessary capability and authority. Use an existing provision channel when it works. Repair delivery or access under the established right without restarting the entitlement inquiry.

What counts as completion for the duty and for the intended use? Publication, availability, receipt and understanding may be different claims. A public filing duty can require a successful filing; a director trying to interpret a conditional forecast may need an explanation as well. For a duty, identify the event that fulfils it under the rule. For the intended use, follow what the recipient needs to do with the information. For the forecast, trace how a change in the assumption affects the conclusion using the explanation and the director’s stated preparation. If the question concerns what the director actually understood, first examine their reasoning in the available work. If a remaining question matters, what would settle it? Asking the director to explain the effect can show how they reason now. For their understanding at the vote, seek evidence from that time. A prompt can itself supply the missing connection. Find where and when the relevant performance could be observed. If relying on a record, check what triggers it and which version and recipients it covers (§4.5, CGOV.10 §5.1). For a claim about all entitled recipients, a certified count can suffice if it counts distinct eligible recipients for whom the required provision occurred by the deadline, and the count covers the entire eligible set. Counting messages can count one recipient twice. If the duty also requires simultaneous disclosure, preserve the timing relation between the deliveries. Two receipts before noon can be an hour apart. A certified single release that counts as disclosure to all entitled recipients under the applicable rule can establish simultaneous disclosure without reconstructing every receipt. Name-by-name evidence is needed when the claim or terms require it.

Return what was supplied, the material limits and any remaining gap through the normal corporate communication. Keep a record when the applicable duty or later reliance needs one.

#### CGOV.8:4.5 - Maintain the answer through the decision

If a consequential fact changes before the receiving act, determine whether the answer needs correction or supplementation. Follow the applicable deadline for the change. If a material change starts a fresh notice period, move the vote when needed. When a timely supplement suffices, the scheduled vote can go ahead if the remaining conditions are met. A later correction cannot change what earlier recipients knew at the time.

A missing financial assumption may limit a forecast while the ownership information remains usable. Identify that reach. Meet any existing duty to obtain or supply the information. For optional analysis, ask how resolving the uncertainty could change what the recipient can conclude, justify or do by the relevant deadline. Seek the analysis when that gain warrants its full cost, delay, risks and any work it would displace.

### CGOV.8:5 - Archetypal Grounding

#### CGOV.8:5.1 - A summary that retains the material conditions

In a constructed company, a proposed one-year supplier maintenance contract costs 60 and requires a shareholder vote. The supplied rules entitle all shareholders to a summary of its scope, price, material related-party interest and principal financial assumptions at least five days before the vote. Customer personal data must not be released to them. No right to the raw customer list is supplied.

The draft says only that the price is attractive. The underlying analysis assumes renewal of two major customer contracts, and a director owns part of the supplier. The handler puts the one-year maintenance scope, price of 60, director's interest and renewal assumption in the summary. The author of the analysis supplies an explanation of how failed renewal would affect the financial assessment. The handler includes that consequence, checks that no customer personal data remain and delivers the permitted summary to every shareholder at least five days before the vote.

The delivered summary provides the required terms within the supplied timing and privacy conditions. Shareholders can use that information when deciding how to vote. If the renewal assumption changes before the vote, the handler returns to the applicable update duty instead of leaving the attractive-price statement unqualified. For a change one day before the vote, a fresh five-day entitlement would postpone it. A rule permitting a supplement that day could preserve the date.

#### CGOV.8:5.2 - A valid right and failed access

A director has an established right to read a protected board paper. The portal refuses access because the account was configured incorrectly. The handler asks the authorized provider to repair that access using the existing right.

No new legal opinion or board consent is required by these case facts. After correcting the account, verify that the director can access the paper; changing the permission record alone leaves the practical failure unresolved.

### CGOV.8:6 - Bias-Annotation

Volume can be mistaken for transparency, while confidentiality can become a habitual reason to withhold inconvenient information. Judge both against the particular right, duty and receiving use. Equal treatment concerns the applicable entitlement; different lawful capacities can carry different access conditions.

### CGOV.8:7 - Conformance Checklist

Can the practitioner establish who is entitled to which information, under what conditions and by when? An answer about entitlement can finish an advisory assignment. If provision was due, did the required act occur for the entitled recipients in time? What answer and qualifications follow from what they received, given their stated preparation (§4.2)? Where the duty concerns the releases together, does the evidence preserve the required relation between them, including simultaneity where specified?

### CGOV.8:8 - Common Anti-Patterns and How to Avoid Them

- **A document dump replaces the answer.** Bring forward the facts and conditions that matter to the right or decision.
- **Confidentiality is asserted without selecting protected content.** Apply the relevant restriction to the particular information and retain the permitted answer.
- **A summary strengthens its source.** Preserve the assumption, limitation or proposal status through the return.
- **An access failure starts another entitlement inquiry.** Repair provision under an adequate existing right.

### CGOV.8:9 - Consequences

Recipients can act on usable corporate information, and handlers can distinguish content, entitlement and delivery problems. Disclosure may reveal a substantive disagreement or a question for a specialist. Resolving it requires work beyond providing the information.

### CGOV.8:10 - Architectural Rationale

The right relates a recipient to information under particular conditions. Fulfilment requires suitable content and a provision action under those conditions. Following this connection prevents a policy, a file and an actual disclosure from being treated as interchangeable results.

### CGOV.8:11 - SoTA-Echoing

Chapter IV of the [G20/OECD Principles](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-7.html) connects material content with timely, equitable access and recognizes disclosure burden and confidentiality concerns.

The method combines those concerns with recipient-specific provision and preservation of a specialist answer's limits. A general transparency policy can guide that work; it cannot determine every inspection or disclosure question. Corporate and market rules supply the applicable obligations, and changed rights, content or timing reopen only the affected provision.

### CGOV.8:12 - Relations

CGOV.2 identifies relevant rights; CGOV.6 supplies the conflict information that may need disclosure. CGOV.11 uses the supplied information and its limits during a corporate decision; CGOV.12 uses it when arranging minority participation or redress.

ADM.2 helps establish the participants and organizational relations for administrative provision. ADM.8 helps determine whether a particular read or disclosure is permitted and which rule or authorized ruling governs a conflict. A.2.8.PER distinguishes permission from its exercise. C.2.8 and EXD help when the remaining difficulty is interpreting an explanation.

### CGOV.8:End

## CGOV.9 - Establish and Operate Internal Control

> **Type:** Method pattern
> **Status:** Stable

### CGOV.9:1 - Problem frame

Use this pattern when a corporation's objectives depend on controls that do not operate, leave a consequential exposure untreated, impose needless burden or give governing participants an unreliable picture of what happens.

Start from the objective and the work in which failure could arise. Select controls that address the exposure, provide the means to perform them, and examine their operation and interaction. Return the controls actually established, what is known about their functioning, and the remaining limitations or correction.

Internal control spans operations, reporting and compliance. This pattern governs their connection to corporate objectives and oversight. Statistical, accounting, technical or administrative operations retain their own methods. An adequate existing control can continue without redesign.

### CGOV.9:2 - Problem

A policy can require two approvals while one person controls both accounts. A reconciliation can detect a discrepancy after the recipient can no longer recover the money. A board can receive only the count of completed checks, although nobody has established that they address the exposure.

The opposite failure adds approvals to every ordinary action. Delay and diverted attention grow while the important bypass remains. The practitioner needs a control that changes what can happen or what can be detected and corrected, with a burden the corporation can sustain.

### CGOV.9:3 - Forces

Controls should improve the prospect of achieving an objective while preserving useful work. Earlier prevention may reduce exposure but impede operations; later detection can be cheaper while allowing an irreversible loss. Separation of duties can help but may exceed a small team's available capacity.

Some controls are required by applicable rules. Others are design choices. Their present force, practical effectiveness and justification are separate questions; criticizing a requirement does not amend it.

### CGOV.9:4 - Solution

*What must go right? → How could it go wrong? → Who could still prevent or contain the loss? → Which signal would reach them in time? → Could one error defeat several checks? → How will we know the control worked and who can correct it?*

Connect the objective, failure mechanism, control action and response. When establishing the control, put that action and response into operation in the corporation.

#### CGOV.9:4.1 - Identify the objective and exposure

Recover the objective from what the company has undertaken, the work entrusted to management and what the governing body must oversee. State it in terms that let practitioners recognize success and failure. Who must receive what, which consequences must be prevented and by when? Include any commitment to report the result accurately (§5.1).

Follow a representative operation through its participants, information, decisions and resulting change. Identify where an error, misuse, collusion or override could defeat the objective. Use existing knowledge and incidents where they answer the question. A complete risk inventory is unnecessary before correcting a known, consequential weakness.

**What could disappear from the board’s view?** Trace who can make an exception, who must account for it and who can decide whether the remaining exposure is acceptable. Could a manager authorize a departure and keep it out of the report by which the board monitors that power? Check how the board could learn of the departure even if the company suffered no loss (§§4.4, 5.3).

Retain the conditions that govern the exposure, including which transactions are covered, who may act, the means used, the timing, the size of the loss and whether it can be reversed (§5.2).

#### CGOV.9:4.2 - Choose a useful control and response

For each important exposure, identify who could prevent it, detect it or contain its consequences, with what information and response. For guaranteed containment, find when intervention could still limit the loss as required. Would acting exactly at the limit suffice? Work back from a time that would still work. For each permitted course, find when the responder could detect the problem, obtain authority and act. A permitted course in which no effective response could arrive in time defeats the guarantee. At each point when someone must act, compare what they could know by then (§4.4). Try each permitted response across all the cases that still fit, including any case with no warning. Keep a response only if it leaves time and means to finish containment in each case. At the next choice, group the cases anew by what that responder could tell in time, even when the earlier checker knew more. Check the instructions together through to containment. If they fail, try other preparations before ruling out protection. Where the cases need different responses, trace their differences to a signal someone can obtain and use earlier. If no such protection is available, restrict the exposed work where authorized and bring the remaining exposure to whoever can decide (§5.2).

Compare credible alternatives, including a sufficient existing control and a narrower correction. Consider the likely reduction in exposure alongside staffing, access, delay, false alarms, displaced work and maintenance. Before dropping discretionary controls, check the protection and information left after all proposed removals together.

Where duties should be separated, trace who can exercise or direct each permission, including through agents acting for someone else. Could a single participant still control the contributions that must be independent? When separation is impractical, identify a permitted alternative and the exposure it leaves. Obtain any required change of rule before replacing a mandatory safeguard.

#### CGOV.9:4.3 - Establish the ability to perform it

Fit the chosen control into the work that produces the exposure. Provide the needed authority, competent participants, access, time and supporting information. Recover dependencies on software configuration or outside providers where a failure there would disable the control.

Use the method for each contribution. For an administrative obligation, reconcile entitlement and authorization with [what the recipient actually received and what is still due](https://fpf.tools/ADM.10:4.4). Use OPS.18 for an operating-quality or reliability problem. Establish whether the contributions address this objective together, under an accountable arrangement.

Make exception handling usable. A performer needs to know what can continue, what must be held and who may decide an unresolved case. A monitoring message without a capable recipient and response leaves the exposure untreated.

A design may be the first useful result when implementation has not been assigned. Keep it as a design. A claim that the control is established requires the necessary changes to have taken effect.

#### CGOV.9:4.4 - Examine operation and interaction

Establish what warrants reliance in the intended circumstances. A walkthrough can reveal a missing step or access conflict. An observed action establishes performance on that occasion. Sustained effectiveness needs grounds covering continued use.

Examine combinations as well as individual steps. Follow the information from the first check to whoever can still intervene. Allow time to obtain any decision needed to act. Trace who can override each check. Could one participant, a shared service or several parties acting together bypass both? Compare what happens to someone who reports an exception with what happens if it goes unreported.

**What could overturn the finding?** State what the recipient intends to rely on. Follow a possible failure forward from where it could first occur. Work back from each check to the events it covers, who selected them, who made or could alter the records and how corrections reached the checker. Compare what the responder would learn in time with and without the failure. A second reviewer can recalculate from the same entries and expose an arithmetic error while accepting the same wrong input. To look for an omitted event, start where it would leave a trace even if it never entered the list being checked.

For each failure the control must detect, show how the check would reveal it to someone able to act in time. Two plausible findings may contradict each other when compared for the same event. Establish who can make that comparison, get a discrepancy heard and secure a response. Try failures that can occur together, including a change that can conceal its own trace. If all timely observations could be the same when different responses are required, obtain evidence outside that dependence, prevent the failure or withhold the commitment that depends on distinguishing the cases (§5.1).

To test for missed warnings, select cases independently of the alerts. Look for occasions on which a response was due but none was reported. Follow the evidence through any challenge to the action taken and the resulting exposure. If you can only rehearse a failure, identify which links the exercise actually tested and which you still have to observe.

Reuse adequate observations and current results. Check whether a rule or an accepted assignment calls for a particular test. Existing observations can support a finding while that test remains due. For an optional test, compare what it could change in the control, the finding or its grounds with the work and delay it would take. Preserve unresolved exposure instead of treating absent failures as proof that the arrangement is effective.

#### CGOV.9:4.5 - Correct and return the governing result

Report a material deficiency and its consequences to the commissioned recipient and to anyone entitled to notice under the applicable duties. Distinguish an implementation error, inadequate design, missing capability and an objective that is no longer attainable under the assumed conditions.

Carry out a correction when it is entrusted to you or required by duty, within your authority and means. For an assessment, explain what could be corrected and who can authorize or carry out the change. Use CGOV.11 for a corporate decision required for the correction, and CGOV.14 if the governance arrangement itself must change. Routine reassignment under adequate existing powers need not become a constitutional change.

Return which controls are operating, the conditions under which they are relied on and the deficiencies that remain. Keep proposed corrections separate from completed changes. Choose follow-up by the failure and receiving decision.

### CGOV.9:5 - Archetypal Grounding

#### CGOV.9:5.1 - Two approvals that use one unverified instruction

In a constructed payment operation, a clerk can approve and enter a change to a supplier’s bank details. A second employee approves the payment but checks only the invoice amount. Both rely on the same incoming message for the new account. The identified exposure is payment to an account that the supplier did not designate. The wider objectives include paying the entitled supplier once, preventing an unauthorized release and reporting outstanding commitments correctly. The narrower question here is which control can catch a wrong destination (§4.1).

First check whether one employee can issue both approvals. Separate approvals still leave the source of the new details in question. Recalculating the invoice from its lines could catch a wrong total. Even a correct total tells neither approver who designated the account. The team assigns confirmation of a bank-detail change to someone other than the releaser. The confirmer must use a previously established supplier contact. The confirmer needs the established contact information and authority to hold the change. The releaser needs the confirmed result.

A walkthrough reveals that confirmation uses the new contact number entered from the same change request. The confirmer could therefore reach a destination supplied by the unverified instruction. The team restores use of the previously established supplier contact and protects its update route before relying on the control. After implementation, observations of confirmations can show whether the established contact is used. Trace the two paths again under §4.4. An error confined to the current message can now be challenged using evidence that did not come from it. Whether the supplier actually confirms the instruction in time still has to be established.

Suppose the supplier names a different account. Each account number looks valid in isolation. The confirmer compares the designations for this payment, holds the change and alerts the releaser. Resolving the discrepancy requires establishing which instruction the supplier authorized. If instead confirmation is missing, keep the change on hold. Allow time to alert whoever is responsible for timely payment and for them to act. If waiting longer could cost a remedy, alert them to the uncertainty now, even if the supplier might still reply by the deadline. Tell them if that deadline passes without confirmation.

To check the control, start with actual payments as well as reported holds. Include payments that could have bypassed the change procedure. For each payment examined that went to a changed account, compare the account actually credited with what the supplier confirmed before release. Limit the finding to what the selection and the evidence support.

#### CGOV.9:5.2 - Detection after the useful response window

A small organization reviews payment discrepancies monthly. Its new service accepts payments on any working day, including immediately after that review. A payment becomes irreversible within hours, and the monthly review is the only current means of detecting a discrepancy. It can explain an earlier discrepancy. It cannot guarantee containment before every permitted payment becomes irreversible.

Retain the monthly review where required or where its retrospective use justifies the burden. For early containment, compare when authorized payments may be released, when a discrepancy can be detected and when someone can stop it. A review tied to the release of every batch might suffice. Where permitted payments can escape that window, consider a pre-release control or a timely alert with an available responder. Report the exposure if no permitted arrangement provides the protection required. A small reversible purchase might allow correction at the next monthly review. The present payment needs the earlier response in §4.2.

#### CGOV.9:5.3 - The supplier was paid. Was the exception reported?

Vary the rule in §5.1. A manager may release a payment instruction to a changed account without prior supplier confirmation only in an emergency. In this company the manager must report each such release to the board for the month in which the instruction was sent for execution.

Suppose the manager sent an emergency instruction under this rule on 31 March. The bank credited the supplier’s new account on 2 April and the supplier confirmed receipt in full. The manager omitted the exception from the March report. The same March credits and report would be possible if the manager had never sent the instruction. Even if the bank had rejected it, the manager would still owe the board an account of that March release.

**Could the board find all the exceptions?** Follow each way of releasing instructions. Where would a release leave evidence even if execution failed (§4.4)? Obtain records the manager cannot filter. Bank records can supply the list if they reliably identify every instruction released through every route and when it was sent. Could an instruction have left the company without reaching the bank? Check dispatch evidence where needed. One verified omission, such as the March release, disproves completeness. If all the exceptions found were reported but other releases could have escaped examination, limit the finding to those examined. The board still needs to establish whether it heard about every exception.

Compare each instruction’s destination with the supplier’s previously established details. For a changed account, check whether the supplier confirmed it before release. If money moved, also check the account actually credited. For each release to a changed account without prior confirmation, examine the grounds for urgency and who authorized it. Match each exception to what reached the board by the reporting deadline.

A permitted exception omitted from the monthly report calls for correction of the report. A reported payment outside the delegation calls for examination of the act itself. If a record is missing, establish what other evidence can settle the question before attributing a breach ([CGOV.13 §4.3](https://fpf.tools/CGOV.13:4.3)).

### CGOV.9:6 - Bias-Annotation

Visible paperwork can make a weak control look reliable. Recent absence of loss can make it seem unnecessary. Examine how the control changes the exposure and what the observation supports. Include the cost imposed on ordinary work and the possibility that several controls share the same failure.

### CGOV.9:7 - Conformance Checklist

Is the objective clear? Does the control address a specified failure mechanism? Can the assigned participants perform it and respond within the useful interval? Do the controls work together? Can the same error escape every check? Who would learn of it if the expected alert never came? Are design, implementation, observed operation and stronger effectiveness claims supported separately? Is the remaining burden justified?

### CGOV.9:8 - Common Anti-Patterns and How to Avoid Them

- **Completed checks stand in for controlled exposure.** Follow the control's action and consequence.
- **Several approvals repeat one unverified input.** Repair the shared source or dependence.
- **Detection is called prevention.** Compare the response time with the consequence being prevented.
- **The auditor becomes the operator of the control.** Keep management's operation and independent assessment appropriately separated.

### CGOV.9:9 - Consequences

The corporation can retain controls that help, correct specific weaknesses and remove unnecessary discretionary work. Some exposure remains because judgement, outside events, override or collusion can defeat an arrangement. State which exposure remains.

### CGOV.9:10 - Architectural Rationale

A control is valuable through its effect in the work and its connection to a corporate objective. Its description and the observation of its operation play different roles. The arrangement must therefore connect control design, enabling conditions, actual execution and the governing response without using any one of them as proof of the others.

### CGOV.9:11 - SoTA-Echoing

How much reliance can several checks support? [COSO’s Internal Control—Integrated Framework, Executive Summary, 2013, pp. 8–9](https://www.coso.org/_files/ugd/3059fc_1df7d5dd38074006bce8fdf621a942cf.pdf) requires attention to how components function together and to limits such as override. A control catalogue helps locate intended safeguards. A walkthrough can expose a common dependence quickly. To judge operation, examine work that could have escaped every report. [PCAOB inspectors, April 2024, p. 5](https://assets.pcaobus.org/pcaob-dev/docs/default-source/documents/data-and-reports-spotlight.pdf#page=5) found insufficient testing of completeness in information used to select items for audit.

[PCAOB AS 1105, .10–.10A and .29](https://pcaobus.org/oversight/standards/auditing-standards/details/as1105) distinguishes testing information from testing the controls over it and addresses conflicting evidence. For the corporate control in §4.4, use reliable existing controls where they cover the failure. Seek a separate source when required or when a material question remains open and the answer warrants the cost. The audit standard governs its own engagements. The response deadline and the authority to hold a payment come from the operation. Revisit the choice when the source, access, failure or time to respond changes.

The [G20/OECD Principles, V.D.7–8](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-8.html) connect oversight of conflicts and controls with the integrity of reporting. Sections 4.1 and 5.3 apply that connection to a delegated power.

### CGOV.9:12 - Relations

CGOV.3 identifies relevant powers. CGOV.4 helps design the needed governing contributions, and CGOV.8 identifies the corporate information duties that a control may need to support. CGOV.10 obtains a separately scoped audit or assurance conclusion; CGOV.13 uses material control findings in continuing oversight.

OPS.18 supplies operating-quality and reliability interventions. ADM supplies the relevant administrative operations. B.1.5.EW and CGOV.16 help recover constituent and encompassing work when a control succeeds locally but fails in its combination.

### CGOV.9:End

## CGOV.10 - Obtain and Use a Scoped Audit or Assurance Conclusion for Corporate Governance

> **Type:** Method pattern
> **Status:** Stable

### CGOV.10:1 - Problem frame

Use this pattern when a corporate decision or reporting duty depends on an audit or assurance conclusion, when its scope is unclear, or when an existing report is being used for a different question.

Identify what the conclusion must address and how the corporation will use it. Obtain a suitable existing result or arrange the necessary engagement, preserve its scope and limitations, and give the result to the governing recipient for action.

The corporation can commission the needed engagement or use a suitable existing conclusion. The auditor performs the engagement under the applicable professional method and standards.

### CGOV.10:2 - Problem

A financial-statement audit can be presented as assurance that a new investment will succeed. An internal review of a control's design can be presented as evidence that it operated throughout the year. A board can receive several reports without knowing which question any of them answers.

Alternatively, a missing conclusion becomes a demand for unlimited evidence. Reports multiply while access, criteria or the relevant observation period remain unavailable. The corporation needs to know which reliance is supported now and what an obtainable further contribution could change.

### CGOV.10:3 - Forces

Governing participants need credible conclusions in time to act. Independence and expertise matter, but distance from the work can also limit access and understanding. An auditor's professional obligations constrain the conclusion that can be issued; the corporation's preferred outcome cannot supply its basis.

An obligatory engagement and discretionary additional assurance have different grounds. Cost and delay matter to both, but avoiding cost does not fulfil an applicable reporting duty.

### CGOV.10:4 - Solution

*What will we rely on, for which decision or duty? → What did the auditor examine? → Which work would fill any gap? → Can the provider reach us independently? → What does the conclusion warrant, and what would we still need to decide?*

#### CGOV.10:4.1 - Define the subject, question and required conclusion

What claim would the recipient put to use? Name the subject, period and any exceptions that matter to the claim or the decision. Recover the criteria against which the provider must assess it, the conclusion sought and the decision or reporting obligation that needs it. Establish whether the corporation needs an act by a particular provider, evidence for a judgement, or both (§4.4).

Distinguish what the current question needs. Financial-statement audit, internal audit, a limited assurance engagement and an advisory examination can have different subjects, procedures and conclusions. Select from the applicable professional and institutional basis rather than treating their labels as interchangeable levels of confidence.

Does the board need an account of how management exercised a power, advice on improving a control or an independent conclusion about how the control operated? To frame that last question, [trace what could escape the control and the evidence of its operation](https://fpf.tools/CGOV.9:4.4). [CGOV.9 §5.3](https://fpf.tools/CGOV.9:5.3) shows how an unreported exception can escape a review of completed payments. Ask management for the account it owes. If the board needs assurance independent of management, establish who can examine that account and report directly under an appropriate mandate. The auditor may challenge what management reports. Management remains answerable for its conduct.

Recover any mandatory engagement, appointment, qualification, independence or reporting conditions. For discretionary work, identify the attainable contribution before commissioning it. The request “more assurance” is incomplete until the question it could answer is clear.

#### CGOV.10:4.2 - Reuse or arrange the qualified contribution

Read the existing result before ordering new work. Check its subject, criteria, period, conclusion and relevant limitations against the proposed use. Could the exception that concerns the board lie outside the work or be too small to affect the reported conclusion? A sufficient report can close this need even though other corporate questions remain unanswered.

For needed new work, establish the appropriate provider, mandate, access, capability, time and receiving route. CGOV.3 and CGOV.5 help where appointment or committee arrangements need resolution; CGOV.7 helps arrange independence and participation for a conflicted matter.

Examine threats arising from prior design, management responsibility, fees or other material relationships. Consider separately who controls the function’s mandate, access and reporting and who can exercise objective judgement on this work. Apply the relevant prohibitions and safeguards. If a required condition fails, seek a permissible change of assignment or provider. Until it is met, leave the dependent conclusion open. Organizational separation can support independence without eliminating the need for communication. A provider's title does not establish the conditions of this engagement.

Before assigning advisory work, consider the later opinion the board may need. Would advice on the proposal, choosing its controls and taking responsibility for running them have the same consequences for eligibility? [Check the terms of the engagement](https://fpf.tools/C.32.CT:4.4) while the board can still reserve an eligible provider. Then ask what would expose an error shared by the adviser and the independent assessor. A second engagement can still rely on the same incomplete selection of transactions.

Make material limitations visible when accepting the engagement. When the question concerns actual operation, establish which period could have been observed and whether the arrangement was even in force then. If the period lies ahead, the provider may be able to examine the design now. What narrower question can be answered in time (§5.2)?

#### CGOV.10:4.3 - Enable the engagement without taking over its conclusion

Provide the materials, responsible participants and access needed for the agreed work. The auditor determines and performs the professional procedures required for the conclusion. Management remains responsible for the underlying statements, controls or activities assigned to it.

Allow concerns and limitations to reach the appropriate governing recipient, including a route protected from the participants whose work is being examined. Obtain clarification where the report's question or basis is misunderstood. Do not pressure the provider to remove a material qualification merely to make the report easier to present.

**What does each provider add?** Recover the scope, criteria and findings of the work each performed or relied on. Establish the grounds for relying on another provider’s work and who remains responsible for each conclusion. Trace the claims to the observations each provider made or reused. Count a shared observation once when assessing independent evidence. Another examination of it can still reveal a calculation error or an unsupported interpretation.

For a material challenge, establish what could expose the error within each provider’s scope ([CGOV.9 §4.4](https://fpf.tools/CGOV.9:4.4)). Follow a correction or contradiction to every conclusion that relied on the disputed input. Find out which conclusions have other sufficient grounds and which require the provider to reconsider the work. Arrange any required correction and alert the affected recipients under the applicable disclosure rules. Where the grounds remain unresolved, limit reliance accordingly.

#### CGOV.10:4.4 - Read what was concluded

Recover the opinion’s subject, criteria, period and strength. Distinguish an adverse finding, a qualified conclusion, inability to conclude and a matter outside the engagement. When a decision depends on a required act, establish which event meets that condition, who had to perform or receive it and by when. If one record is offered for several required events, check what it establishes for each (§5.1).

Carry assumptions and limitations into the board paper or other receiving communication. Settle a material ambiguity from the engagement terms, report or competent explanation where those grounds suffice. Seek the provider’s clarification or amended opinion when the question or an applicable duty calls for that provider’s own act. Carry any unresolved limit into the receiving decision. Neither a short summary nor a confidence label should enlarge the report's scope.

**Can we rely on this conclusion for a different question?** Identify the facts and relationships on which the answer depended. State what must still hold or be established separately for the finding to support the new claim. Keeping the opinion and its grounds fixed, ask what could still differ about the new subject, process or period. Use what is known about the new work and dates as well. A change can itself settle the new question, even against the proposed use (§5.2). If materially different answers still fit, identify the further evidence needed or narrow the use. Preserve the finding for its original scope. Reopen it too if the new evidence calls its original grounds into question (§§5.1–5.2).

#### CGOV.10:4.5 - Use the result and choose the continuation

Give the conclusion and any limits on its use to the participants responsible for the corporate response. They can use supported information, require a control correction, narrow the proposed act, defer a dependent decision or seek a further contribution.

Distinguish a decision already required by an established finding from an unresolved inquiry. Arrange any further engagement the applicable rules require. For discretionary work, compare the gap in the existing report with what a qualified provider can still establish in time. Would the result change what the recipient can conclude, rely on or do? Commission the work when that gain warrants the full burden of the engagement.

Preserve the provider's conclusion even when the corporation makes a different permissible business choice. A corporate decision does not retrospectively change the audit result. Return the resulting action through CGOV.11 or the existing authorized procedure; use CGOV.13 for the follow-up that matters.

### CGOV.10:5 - Archetypal Grounding

#### CGOV.10:5.1 - An audit of statements and a new investment

A constructed corporation has an auditor's unmodified opinion on its annual financial statements under the specified reporting framework. The board is considering a new service investment. The proposal attaches the audit report and says the investment is assured.

The report's subject is the historical financial statements. It can contribute relevant information about the stated financial position. It does not examine the service's forecast demand or decide the investment. The board retains that usable input and returns the forecast question to its responsible practice. If the company changes the process next year, the opinion can still serve the original reporting use. Apply §4.4 to any proposed reliance on next year’s figures.

The supplied case has no duty to obtain a second audit for this investment. If an adequate demand analysis already exists, use it. If it does not, select a feasible further inquiry or a narrower decision according to what the uncertainty changes.

A separate renewal in the same corporation requires the auditor to have issued the opinion by Friday. If signing constitutes issue under the supplied terms, a verified signature dated Thursday can settle that condition. A requirement that the chair receive it by Friday calls for evidence of receipt. A signed copy with the chair’s verified acknowledgement of receipt on Friday can establish both. Two reports relying on that one acknowledgement still depend on the same observation (§4.3).

Suppose instead that a clerk linked the chair’s acknowledgement of a draft to the final opinion. A second check of the date on the same entry will miss the error. Comparing the version the chair identified with the signed version reveals it. The signature can still establish issue. The corporation needs evidence of timely receipt of the final opinion if renewal depends on that event. The mistake alone leaves open whether the chair received it separately.

#### CGOV.10:5.2 - Design reviewed, operation not yet observed

A new payment control was designed last week. An independent reviewer examined its design against stated criteria and identified no design deficiency within that scope. The board asks whether the control operated effectively for the previous quarter.

This control first came into existence last week, after the quarter ended. Its date rules out operation in that quarter. Whether the payments then had equivalent protection is a different inquiry. Trace the arrangement actually in force and the evidence of its operation if the board asks about that protection. Use the new review for the design it examined.

For future operation, the responsible participants must put the control into effect and generate whatever observations the selected assurance question requires. If the reviewer observes only successful confirmations, ask how unconfirmed releases would have been found ([CGOV.9 §5.1](https://fpf.tools/CGOV.9:5.1)). Waiting another month need not reveal one. If the immediate decision concerns a bounded introduction under known conditions, evaluate that decision. Use §§4.2 and 4.4 to separate the support for introduction from what a later review could establish about use.

### CGOV.10:6 - Bias-Annotation

An impressive provider or favourable headline can discourage examination of scope. Conversely, a qualification can cause readers to discard everything in the report. Use the conclusion for the subjects and period it covers and judge additional work by the question it can answer.

### CGOV.10:7 - Conformance Checklist

Does the engagement answer the corporation's stated question? Are provider competence, independence and access adequate for it? Compare what the recipient can conclude from the material supplied with what the opinion establishes for its subject, criteria, period and limitations (§4.4). Are supported conclusions distinguished from unexamined matters? Would a correction to a shared input affect every finding? Does any further inquiry have an attainable contribution or an applicable requirement?

### CGOV.10:8 - Common Anti-Patterns and How to Avoid Them

- **One favourable audit is used for every corporate claim.** Match each reliance to the report's subject and scope.
- **A design review is called evidence of sustained operation.** Obtain the relevant operating basis or retain the narrower conclusion.
- **Several reports are counted as independent evidence.** Trace the sources of each report and check for shared evidence or reliance on another report.
- **The board edits out the qualification.** Preserve it through the receiving decision and seek clarification from its author where needed.

### CGOV.10:9 - Consequences

The corporation can rely on an audit or assurance conclusion for the matters it covers. Gaps become questions with a defined receiving use. Some conclusions remain unavailable because access, criteria, independence or the relevant operation is missing; those limits should constrain only the reliance that depends on them.

### CGOV.10:10 - Architectural Rationale

The engagement, its professional conclusion and the corporate response are connected but independently meaningful work and results. Preserving their subjects and conditions explains both useful reuse and proper refusal to extend a report. It also lets control operation continue under its own responsibility while an independent assessment is made.

### CGOV.10:11 - SoTA-Echoing

Sections IV.C–D of the [G20/OECD Principles](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-7.html) distinguish the financial-statement audit opinion, management responsibility and the external auditor’s independence and accountability.

When can the board use overlapping work? The [IIA’s Three Lines Model, 2026, pp. 3 and 15–16](https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf#page=3) distinguishes management’s control responsibilities, specialist challenge and independent internal audit. It explains how coordination can reduce duplication. The IIA’s [Global Internal Audit Standards, 2.2, 7.1 and 9.5](https://www.theiia.org/globalassets/site/standards/globalinternalauditstandards_2024january9_printable.pdf) distinguish individual objectivity from organizational independence. The chief audit executive must document the basis for reliance on other assurance providers and retains responsibility for internal audit’s conclusions.

For the corporate recipient, §4.3 traces what each provider could have discovered. Reuse saves time where the examination covers the question. If a disputed event could escape both examinations, a separate observation of that event may be worth more than another interpretation of the record. Advice may help the board act on a finding. A required professional conclusion still calls for the specified engagement. Reconsider reliance when the standards, relationships, evidence or activity change.

### CGOV.10:12 - Relations

CGOV.7 supports the needed independent contribution; CGOV.9 supplies the control arrangement and its operating information for a relevant examination. CGOV.11 uses the conclusion in a corporate decision, and CGOV.13 retains the required response and follow-up.

B.3 supports claim-specific assurance reasoning and C.11.DUA the choice of further inquiry. SYSE.4 addresses engineering claims and their challenges; use its result when the corporate matter depends on that engineering conclusion. It does not supply the corporate audit engagement.

### CGOV.10:End

## CGOV.11 - Make and Record a Corporate Decision

> **Type:** Method pattern
> **Status:** Stable

### CGOV.11:1 - Problem frame

Use this pattern when a corporation needs an act by a board, shareholders or another authorized holder, and preparation must become a decision made under the applicable rules. It also applies when a discussion or written approval leaves unclear what was decided, by whom and with which conditions.

For a question about an earlier decision, start with the act that could have made it effective and the rules then in force. A signed resolution or certified outcome may establish the authorized choice and its limits. Where a consent or condition still matters, reconstruct the missing part of the decision from its records. For a new act, start from the proposal and use a sufficient current authority answer. Prepare the matter and eligible participation, make the decision through the permitted procedure, and preserve its conditions in the required record and communication. The decision may approve, refuse, limit or defer the proposal. If a necessary condition is unresolved, identify the affected act and the useful work that can continue.

This method concerns the corporate institutional act. Financial appraisal, technical judgement and implementation retain their own methods. An ordinary act within effective delegation need not be returned to the board merely because this pattern is available.

### CGOV.11:2 - Problem

An executive recommendation can be circulated as if the board had approved it. A meeting can contain enough people but too few eligible participants for its particular matter. Minutes can omit a condition that made the proposal acceptable. A later signature can then commit the company to something the decision did not permit.

Participants can also delay work by returning a delegated decision to the board. Use the delegated procedure when the act meets its conditions.

### CGOV.11:3 - Forces

A corporate act must satisfy the conditions imposed by its legal and institutional basis. Participants also need sufficient grounds for their judgement, an opportunity to contribute and a usable account of the outcome. These needs are related but distinct: an eligible quorum does not make a forecast reliable, and sound analysis does not confer decision power.

Time, uncertainty and the cost of further inquiry constrain deliberation. Meet the obligations that apply to this act, including any agreed inquiry. For further discretionary work, weigh what it could add to the decision or its justification against the cost and delay. A bounded commitment or refusal may be more appropriate than waiting for certainty.

### CGOV.11:4 - Solution

First establish whether the recipient needs to recover an existing act or bring about a new one. The applicable procedure determines how to establish or make the decision.

#### CGOV.11:4.1 - Establish the act and its decision route

For an earlier decision, identify what the authorized holder actually did under the procedure then in force, the date, the scope and any conditions on the outcome. If the record leaves the terms open, compare the proposal put to the participants with the recorded votes or written assents, including amendments. Seek an account from those involved where permitted. State which terms the evidence still leaves open. A current vote can settle a new proposal or make an authorized correction. Its result alone cannot establish the earlier decision. An authenticated decision can settle what was authorized on that date. Recover how it was reached or communicated when the question or the conditions of validity require those facts. For a proposed act, name what the corporation is being asked to do, including the amount, subject, timing and limits that affect authority. Distinguish approval of a proposal, entry into a contract, signing, filing and subsequent performance when they are different acts.

Use CGOV.3 when the power or its holder is unclear. Otherwise use the adequate existing answer. Establish the applicable procedure and cumulative conditions: for example, a board decision plus a class consent, rather than treating either as sufficient. A delegation may settle the route for a routine act.

When several procedures are permitted, hold the matter and the time available fixed. For each procedure identify who can be reached, what they must learn from one another and whose agreement is needed. Allow time to answer an objection and put any resulting change to the required participants. A written procedure may save the work of convening a meeting but require every eligible director’s agreement. A meeting may permit a majority decision but require notice and actual participation. Work back from the deadline. For a meeting look for a time when an eligible quorum can take part together. For written approval trace how the same proposal can reach everyone whose assent is needed and how each assent can take effect in time. Choose a procedure that can meet its conditions. Putting the matter to a vote leaves the votes open (§5.3). Where several can, weigh what each lets the participants examine and resolve against the work and delay it entails.

Identify how this procedure produces an effective decision. In one setting, votes at a meeting make the decision and minutes record it. In another, completion of a written resolution constitutes the decision.

#### CGOV.11:4.2 - Prepare the matter and eligible participation

Recover the participants entitled or required to receive notice, the information they need, the participation and quorum rules, and any required consent. Apply the relevant conflict conditions through CGOV.6–CGOV.7. Determine eligibility for this matter; presence at another agenda item does not settle it.

Give participants the proposal, material alternatives, reasons, uncertainties and conditions in a form they can use. Preserve the limits of a specialist recommendation or assurance conclusion. CGOV.8 supplies the needed information-provision work; CGOV.10 helps interpret a scoped assurance result when one is relevant.

If an amendment is foreseeable, try it against each participant's authority. Who could accept new terms and who would have to return for instructions? Where a different body, new notice or renewed consultation could be needed, allow time for it before relying on a decision date.

Resolve a missing condition only as far as the act needs. Preparation may continue while a required consent is pending. Where further analysis is discretionary, ask what it could add to the decision or its justification and whether that gain warrants its burden.

#### CGOV.11:4.3 - Deliberate on the actual choice

Put the proposed act and its alternatives before the eligible participants. Give them the material objections as well as the reasons for proceeding. Where interests diverge, ask how the terms serve the company and whether the decision makers can accept them consistently with [their duties](https://fpf.tools/CGOV.7:4.1). Ask which premise or term each objection challenges. Let participants examine the grounds, hear the answer and explain any remaining disagreement. Distinguish uncertainty about the consequences from disagreement over acceptable consequences or corporate purpose.

Use adequate specialist work directly. For a gap in a required contribution, establish what can still go ahead. For an optional inquiry, apply §4.2. Decision Design methods can help structure a difficult choice while the corporate participants retain their own judgement.

If the proposal changes during deliberation, check the changed scope against authority, notice, consent and information conditions. Approval of a lower amount, a trial or a different counterparty may be a different act from the one prepared. Carry forward the grounds that still hold. Even if the proposal stands, a change of interest may affect [who can take part](https://fpf.tools/CGOV.6:4.2). Recheck [the reviewer’s independence](https://fpf.tools/CGOV.7:4.2) and [what the opinion still supports](https://fpf.tools/CGOV.10:4.4) wherever their grounds have changed.

When the board can use an earlier expression of views, [check what survives the amendment](https://fpf.tools/C.11.GD:4.6). Could members who answered alike on the original motion have grounds to answer differently now? Keep any instructions that still apply. Obtain fresh authority where needed and put the actual matter through the applicable procedure.

#### CGOV.11:4.4 - Perform the permitted decision procedure

Make the decision through the procedure that applies to this act: the eligible holder's act, a vote, an agreed written resolution or another permitted form. Apply the relevant denominator, threshold, abstention and participation rules. Establish what outcome the procedure produced; do not substitute the chair's announcement for an unmet condition.

State the chosen act, limits and conditions clearly enough for the receiver to distinguish approval from refusal or deferral. Where a condition must be satisfied before commitment, preserve that order. Where the decision is effective now but requires later monitoring, preserve that different relation.

If a material procedural defect is discovered, identify the affected act and the competent correction route. A drafting correction may repair an inaccurate minute; an invalid or unmade decision can require a new act or another remedy under the applicable rules. Editing the record alone cannot settle that question.

#### CGOV.11:4.5 - Preserve the outcome and enable its proper use

Make the record the procedure requires or retain a suitable existing one. Preserve the decision, relevant participation, conditions, material reasons and dissent to the extent required for its use.

Tell those who must act what the decision allows and requires. Apply the message and the decision to the same proposed act. Compare permissions in both directions. Does either authorise an act the other leaves undecided or rules out? Compare duties separately. Does either require an act the other does not require? Include changes that could occur together. For a conditional approval, could each participant needed to commit the company tell in time when their part is authorised or due? Would their acts together bind the company only when all the conditions hold? Correct any difference in what the recipient could take as authorized or obligatory within the scope of the message. Identify who may sign or implement it where that remains a separate question, what must happen first and which change must return for reconsideration.

If an objection arrives after the decision, check what was known or required at the time and what can still be changed. Who can suspend implementation, address a defect or reconsider the decision? Establish which duties and permissions remain in force before continuing the affected work. Provide the follow-up conditions needed by CGOV.13.

Distinguish what is now established: the decision made, its effective conditions, the record, communication and any later execution. Return the bounded unresolved question if one of these remains open.

### CGOV.11:5 - Archetypal Grounding

#### CGOV.11:5.1 - A conditional purchase becomes an unconditional minute

OrnaCo's supplied rules reserve purchases above 100 to its board. For this matter, one interested director is excluded; both other directors must participate and approve. Signing power does not by itself authorize a purchase. The two eligible directors have the notice and information required by the supplied rules.

They consider a purchase of 120. The valuation depends on renewal of a customer contract. One director asks whether the customer has committed. The sales manager can show only a forecast. Both approve the purchase only if that renewal is obtained in writing before commitment, with a price ceiling of 120. Under the supplied meeting procedure, that vote makes the conditional decision. Renewal has not yet been obtained.

The draft minute says only “purchase approved”. Recovering the actual act exposes the missing condition. Correct the minute and the instruction to the authorized signatory to preserve renewal before commitment and the ceiling. Proceed only with preparation covered by existing authority. Commitment must wait. No new valuation is needed merely to restore the condition already used in deliberation.

If the directors instead wish to commit without renewal, they must consider that changed proposal through its applicable decision route. The minute cannot be edited to manufacture their changed judgement.

#### CGOV.11:5.2 - A routine purchase already has its route

Lena has effective authority to decide and sign ordinary purchases through 20 within an approved operating budget. A purchase of 12 meets those conditions; the current information is sufficient and no additional consent is required.

Lena compares the available offer as needed, decides and signs under the existing procedure, and makes the ordinary required purchase record. If the purchase becomes 24, its route must be reconsidered; the earlier limit cannot be replaced by a favourable business case.

#### CGOV.11:5.3 - The same deadline under two procedures

Suppose three directors are eligible to decide a proposal. Under the supplied rules, written approval requires all three. Two form a quorum at a meeting and a majority of votes cast carries the proposal. All have had the required notice and papers. One director has yet to give the required assent and cannot do so until after the deadline. The other two can meet in time and question the analyst together. Written approval cannot come in time. The meeting gives them a way to decide. Whether they will approve remains open.

Now suppose all three can exchange views in writing, but no two can attend a meeting together before the deadline. If they can resolve their questions and agree to the same terms, they can approve in writing. If one proposes a change, check the new terms under §4.3 before relying on any earlier assent.

### CGOV.11:6 - Bias-Annotation

Board meetings are conspicuous corporate occasions, but not every corporate act requires one. Written procedures, sole holders and delegated decisions have different conditions. The examples supply their own rules and do not establish those rules for another corporation.

A well-supported proposal can make procedural defects less noticeable. Conversely, formal compliance can distract from a weak or misrepresented premise. Keep both the institutional act and the quality of its grounds in view.

### CGOV.11:7 - Conformance Checklist

- For a new act, the proposed decision, holder, authority and applicable conditions are recoverable.
- For a new decision, the participants and required consents are determined for this matter.
- The participants in a new deliberation can use the material premises, alternatives and limits. They can consider material objections while they can still amend or reject the proposal.
- For an existing decision, the evidence establishes the outcome and conditions of the act at the relevant date, or identifies what remains unresolved. For a new decision, the authorized procedure produces and preserves its outcome.
- Where the assignment includes recording or communicating the outcome, the record or communication preserves the decision and distinguishes it from later execution.
- An unresolved condition limits the dependent act without forcing unrelated preparation to stop.

### CGOV.11:8 - Common Anti-Patterns and How to Avoid Them

| Question | What can go wrong | Useful correction |
| --- | --- | --- |
| Can we announce the recommendation as approval? | Participants may act on a proposal the competent body never adopted. | Check what the authorized holder decided and on which terms. If a decision is still needed, put the recommendation through the applicable procedure. |
| Does everyone present count for every matter? | Conflict or participation conditions can alter eligibility and quorum. | Establish the eligible participants for this act. |
| Can the minutes omit a condition on the decision? | An implementer could miss the condition and treat the decision as unconditional. | Restore the condition the decision imposed and correct affected communication. |
| Do we need another meeting if the existing delegation already suffices for this act? | Repeating the delegation adds no authority. | Use the effective delegated route within its limits. |

### CGOV.11:9 - Consequences

The receiver can tell what the company has decided and what remains to be done. Conditional approvals remain conditional; ordinary delegated work can proceed. A defective act receives its appropriate correction instead of being hidden by a polished record.

This requires attention to both judgement and institutional procedure. A valid act can still have poor consequences; monitoring and later reconsideration remain necessary where the decision calls for them.

### CGOV.11:10 - Architectural Rationale

Preparation, deliberation, the corporate act and its record have different roles. Combining them without distinction lets evidence masquerade as power or a record masquerade as an act. Separating them without reconnecting them leaves decision makers with reports they cannot use.

The method connects these contributions through the act being attempted. It accommodates different permitted procedures and uses current authority directly. For a new act, return the decision and its conditions or the obstacle to making it. For an inquiry into a past act, return what the evidence establishes and what remains open (§§4.1 and 4.5).

### CGOV.11:11 - SoTA-Echoing

The practice question is how prepared judgement becomes an effective corporate decision without unnecessary coordination. The selected line joins informed judgement to the procedure that can produce the required act. The [G20/OECD Principles, board responsibilities](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-8.html) supply the informed-judgement and differentiated-duty contribution. They do not supply a particular company's decision rule.

Under the [UK model articles for private companies limited by shares, arts. 5 and 7–16](https://www.gov.uk/government/publications/model-articles-for-private-companies-limited-by-shares/model-articles-for-private-companies-limited-by-shares), the unanimous route can use writing. The eligible directors must be numerous enough to have formed a quorum had a meeting been held (art. 8(4)). The articles also address delegated powers, communication, conflicts and records. The examples here supply their own rules.

For a routine act within an effective delegation, using that power can spare the board a new decision (§5.2). Where the board must act, compare who could complete each permitted procedure in time (§4.1). Written exchanges can preserve reasons at little scheduling cost. A meeting can make questions and revisions easier, or allow a quorum to act when unanimity is out of reach (§5.3).

Reopen the affected participation and advice when interests, authority, information or the proposal change (§§4.2–4.3). Follow the resulting conditions through the record to those who can act (§4.5). Will they know in time what they may or must do and on what conditions?

### CGOV.11:12 - Relations

CGOV.1–CGOV.3 establish the matter and needed rights or authority. CGOV.6–CGOV.8 supply relevant conflict, participation and information contributions. CGOV.10 contributes the propositions its engagement supports.

PSDA.14 supplies a recommendation whose limits the decision makers must consider. For a portfolio proposal, recover [which alternatives remain open and which commitments were authorized](https://fpf.tools/STR.11:4.3). A.2.8.PER distinguishes permission from exercise; B.1.5.EW and CGOV.16 help recover how constituent actions enact the decision work when that connection fails.

CGOV.12 preserves affected minority protections. CGOV.13 follows implementation and consequences; CGOV.14 addresses a change to the governance arrangements themselves.

### CGOV.11:End

# Part IV - Rights, consequences and renewal

## CGOV.12 - Protect Corporate Minority Holders' Rights and Enable Contest or Exit

> **Type:** Method pattern
> **Status:** Stable

### CGOV.12:1 - Problem frame

Use this pattern when a corporate transaction or governance action may bypass a minority holder's information, participation, consent or other protected right; when a holder must decide how to contest an act; or when an available exit route needs to be exercised.

Identify the affected right, its holder and the act that can preserve or exercise it in time. For advice, establish which choices remain open to the holder and compare them where requested (§4.3). Provide any protection you owe. If authorized and asked to act, pursue the selected contest or exit procedure through the competent participant. State the result obtained and any conditions that remain relevant. A timely usable choice can be the first result even while a dispute remains unresolved.

This is corporate minority protection under applicable law and instruments. Commercial disappointment alone does not establish a veto, compensation or a right to sell. Valuation, financing and litigation have their own specialist methods when needed.

### CGOV.12:2 - Problem

A controlling shareholder can obtain approval for a transaction while omitting a notice or consent owed to another class. A minority holder can discover the omission only after an exercise deadline or irreversible commitment. A right that existed on paper then fails to protect the choice it was intended to preserve.

The holder can also misread the position: losing a vote is treated as proof of abuse, dilution as necessarily unlawful, or a wish to leave as an obligation on the company to buy. These inferences can direct effort toward an unavailable remedy while the exercise period for an available right expires.

### CGOV.12:3 - Forces

Companies need to raise capital, reorganize and make decisions despite disagreement. Holders need protection against misuse of control and interference with their applicable rights.

Protection must be usable given the notice, standing, deadline, cost and resources the holder faces. A theoretically available remedy may require specialist work the holder cannot obtain in time. Preserving a live choice may therefore precede a complete analysis of the dispute.

### CGOV.12:4 - Solution

Connect the affected holder, the protected interest, the operative right and the action that can make that right effective.

#### CGOV.12:4.1 - Identify the affected right and proposed act

Name the corporation, transaction or governance change, affected holder or class, and relevant time. Use CGOV.1–CGOV.2 to recover unresolved identity and rights questions, or reuse their sufficient current answers.

Distinguish the holder's economic concern from the right that may address it. An information right, pre-emption right, class consent, voting right, contractual sale right and remedy for abuse can have different holders, triggers and procedures. Identify the applicable source and the participant who owes the corresponding performance.

Where the basis is uncertain, state which question about the right or its exercise remains open. Obtain qualified corporate-law help when that interpretation is necessary; do not treat a general governance principle as an enforceable remedy.

#### CGOV.12:4.2 - Preserve the choice before it expires

Recover notice, information, participation and exercise deadlines for this right. Work back from the event the rule requires. Allow time for delivery and any necessary consent to determine which actions remain available. The company may need to provide corrected information or reopen a choice under the applicable rule; the holder may need to submit an exercise notice or seek a competent interim response.

Do not assume that a complaint pauses the transaction or extends a deadline. Before relying on a protective step, check what it would settle or foreclose under the applicable procedure. Which decisions must stay with the holder until later? Work back from each to see whether, after that same step and its cost, the holder could still exercise it on time. Where preserving one choice would surrender another, take the conflict to the holder while both are still open. Preserve the relevant existing communications and facts where they will be needed.

Use CGOV.8 when missing information prevents an informed choice. Provide what the right requires while retaining applicable confidentiality conditions.

#### CGOV.12:4.3 - Compare the available protection, contest and exit routes

To identify available routes, start from the rights found in §§4.1–4.2, their effects and deadlines. For a comparison or recommendation, match them to what the holder still wants to obtain or prevent. Trace each possible route to someone entitled and able to act in time. The possibilities may include steps to correct the process, obtain a required consent, exercise a purchase or participation right, negotiate a permitted resolution, use a dispute procedure, or exercise a sale or exit right.

Where the holder asks to exercise a selected right, establish the act its terms require and whether it can be performed in time. For a comparison of routes, judge them by the holder's purpose, attainability, time, total burden and consequences for the company and affected parties. Include preserving the current holding or accepting a legitimate outcome when those are live choices. Distinguish a substantive rights defect, uncertainty about its legal treatment and disagreement about commercial merits.

A right can require resources to exercise. Determine whether the holder can make the required payment, give notice, obtain advice or provide another contribution needed for the chosen action. If the conditions for exercise cannot be supplied, report the limitation. Compare alternatives where the holder also asks what to do instead.

#### CGOV.12:4.4 - Perform the selected action through the competent participant

Provide the required corporate protection or exercise the chosen holder action using the applicable form and channel. Keep who asks, who owes performance and who decides a dispute distinct.

If the company corrects a notice or the holder submits an exercise, identify what that act achieves. An accepted purchase election may still need payment and issuance. A filed challenge may initiate a proceeding without suspending the corporate act or winning the remedy. An exit notice may establish a claim on a named buyer rather than a claim on the company.

Where the proposed resolution changes corporate powers, share rights or the transaction itself, use the required decision route through CGOV.11 or governance-change work through CGOV.14. A participant's willingness to settle does not supply another holder's required consent.

#### CGOV.12:4.5 - Establish the result and remaining use conditions

Determine what has occurred: the information was provided, the choice reopened, a consent obtained, a right exercised, a transaction corrected, a contest initiated, a remedy granted or a sale completed. Keep unperformed later contributions visible.

Return any operative restrictions to the corporate decision or implementation they affect. Follow a remaining deadline or condition when it is needed to complete the chosen action. Reconsider the route if a new fact changes its availability, burden or usefulness.

Recognizing a plausible rights concern warrants looking for protection. Check that the proposed response remains available to this holder. Claiming an enforceable entitlement, valid waiver, effective suspension or completed exit requires the basis appropriate to that stronger conclusion.

### CGOV.12:5 - Archetypal Grounding

#### CGOV.12:5.1 - A capital issue omits the choice owed to a holder

In this constructed company, all 100 existing shares have the same relevant rights. Nira owns 10. The company proposes 30 new shares at 4 each. The supplied instrument gives every existing holder a proportional offer, ten working days of usable notice to elect, and payment before issuance. The company has no power to waive another holder's right. No general buyout right is supplied.

The proposed allocation gives all 30 new shares to the controller. Nira received no offer. Her affected right concerns the opportunity to buy 3 of the new shares for 12; her existing 10 shares do not by themselves entitle her to block all financing.

Provide the required offer and exercise period under the supplied rule before allocating her portion elsewhere. If she elects, pays and receives the 3 shares while all 30 are issued, she holds 13 of 130, retaining 10%. If she does not take up the offer and the 30 shares are validly issued to others, her 10 of 130 represent about 7.69%. The latter arithmetic alone does not establish a rights violation.

Suppose Nira submits a valid election but has not yet paid. The result is the election, with payment and issuance still outstanding. Reporting her as already owning 13 shares would erase the unperformed conditions. If she cannot raise 12 in time, the company can still have made the offer it owes her. She cannot then count on completing the purchase. Compare the courses still open to her if she needs to choose among them.

#### CGOV.12:5.2 - An exit right names a different obligated buyer

A supplied shareholder agreement gives Ivo a right, after a specified change of control, to require the controller to buy his shares. It requires the controller to receive notice within thirty days, uses a stated pricing formula and makes payment precede registration of the transfer. The trigger has occurred; no company repurchase right is supplied.

Ivo identifies the controller as the obligated buyer. A receipt establishes that the controller obtained the required notice on day 29, so Ivo has exercised the demand under this agreement. Payment and registration still lie ahead. A notice delivered only to the company would address a different participant.

If the controller disputes the trigger or price, establish which procedure is available under the agreement and applicable rules, what it can settle and what must still be done in time to preserve the claim. Obtain specialist help as needed. Distinguish timely receipt of the demand from the disputed obligation and the steps still due before payment and transfer.

### CGOV.12:6 - Bias-Annotation

Minority status can draw attention to genuine vulnerability, but it does not settle which rights exist or which commercial outcome is justified. Equally, majority approval does not erase a separate class or individual entitlement.

Public-company protections, private shareholder agreements and family-company arrangements differ. Apply the rules that govern the holder’s case. The examples use the rules stated in each case.

### CGOV.12:7 - Conformance Checklist

- The affected holder, act, right, obligated participant and applicable basis are identified.
- The relevant deadline and the effect of the protective action are recoverable.
- When a choice or recommendation was commissioned, has the holder received the necessary comparison of routes, resources and attainable results?
- When advice was requested, use the advice and what the holder already knows to work back from the required event to what the holder could still do under the terms and by the deadline. Identify any obstacle or missing fact (§§4.2–4.3). When exercise of the right was commissioned, the result establishes the event the rule requires or what prevents it.
- Exercise, dispute, remedy and completed transfer are not conflated.
- The resulting conditions reach the corporate decision or implementation they affect.

### CGOV.12:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | What fails | Useful correction |
| --- | --- | --- |
| A lost vote is treated as proof of abuse. | The protected right and alleged interference remain unspecified. | Recover the right, act and relevant conduct before choosing the route. |
| The complete dispute analysis outlasts the exercise period. | An available choice expires while preparation continues. | Identify the timely protective action and what it preserves before the deadline. |
| Dilution is treated as necessarily forbidden. | A valid capital issue and an omitted protection are confused. | Examine the applicable offer, consent and transaction rules. |
| A submitted notice is called a completed exit. | Payment, transfer or dispute conditions remain unperformed. | Return the achieved act and follow its remaining conditions. |

### CGOV.12:9 - Consequences

A holder can act on a usable right instead of relying on an abstract promise of fairness. The company can distinguish a needed protection from an unsupported demand and continue legitimate work within the resulting conditions.

A proper procedure may leave disagreement or financial loss. The holder can preserve a choice or use an available remedy. Valuation, the outcome of a contest and any obligation to buy depend on the case.

### CGOV.12:10 - Architectural Rationale

A corporate right connects a holder, obligated participant, subject and conditions. Its exercise is another act with its own requirements. Combining these distinctions with the holder's practical alternatives prevents both paper-only protection and invented remedies.

The method keeps the substantive right and timely performance together. It also keeps commercial appraisal, corporate decision and dispute determination with the participants and methods responsible for them.

### CGOV.12:11 - SoTA-Echoing

The practice question is how a holder can obtain useful protection before the available choice or remedy is lost. The [G20/OECD Principles, shareholder rights and equitable treatment](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-5.html) compare preventive rights with redress after infringement and retain litigation and alternative adjudication as possible routes. They also address abuse of minority holders, enforcement cost and delay, and misuse of litigation. These comparative principles guide the questions; the applicable law and corporate instruments establish the available right and procedure.

The selected line combines timely preservation of an available choice with comparison of attainable remedies. Seeking a later adjudicated remedy is an alternative, especially after an act or where voluntary correction cannot secure the right. For the same holder, remaining time and available legal assistance, a feasible correction or timely exercise can preserve a choice that preparation of a complete merits case would allow to expire. Preserving that choice may itself require immediate payment or other work (§§4.2–3). It can leave compensation or the underlying dispute unresolved. Conversely, an available urgent adjudicative response can be the useful preservation move when correspondence or negotiation cannot prevent the loss.

The method adapts the distinction between prevention and redress by comparing actions that preserve a choice in time with attainable remedies, and by separating exercise, remedy and completed transfer. Preserve an available protective move when waiting for a full dispute analysis would needlessly sacrifice it. Reopen when a right, deadline, available remedy, resource requirement or expected consequence changes.

### CGOV.12:12 - Relations

CGOV.1–CGOV.2 recover the corporate matter and relevant rights. CGOV.8 provides the information needed or owed. ADM.2 helps identify participants and permissions for an administrative action; it does not create the underlying minority remedy.

Use CGOV.11 when a corporate decision is required, and CGOV.14 when a governing arrangement must change through its applicable procedure. CGOV.16 can recover a failure inside the exercise or protection work when a constituent contribution is missing.

A.2.8.PER distinguishes a permission result from exercise. Financial methods compare valuation or funding where those questions affect the holder's choice. C.11.DUA governs discretionary further inquiry while the applicable exercise deadlines and requirements remain in force.

### CGOV.12:End

## CGOV.13 - Monitor Corporate Performance and Require an Account

> **Type:** Method
> **Status:** Stable

### CGOV.13:1 - Problem frame

Use this pattern when a board or another authorized corporate organ needs an account of implementation, performance or exposure, an explanation of a result, or a decision about how to respond. A project may be reported as complete while promised services remain unavailable. An approved course may still be followed even though a condition for continuing it has failed. A loss may prompt blame before anyone asks what was reasonably knowable or controllable.

Start from the corporate decision, duty or policy whose consequences matter now. Compare what was required with what happened, using existing evidence where it answers the question. Obtain an account from the responsible participants when it is due or their contribution is needed to explain the discrepancy. Act through the applicable authority.

If the duty is to report, delivery of the required account to the governing recipient on the agreed terms can discharge it. If the board asks why the result arose, return the explanation the evidence supports and any material uncertainty. When a governing decision is due, it can allow the work to continue, require a correction, limit an activity or initiate a change. Identify who can carry out any action still owed and when it is due for review. Where the response requires another corporate act, obtain that act through its proper procedure.

Routine allocation and correction within an executive's existing powers can proceed directly. Use this method when corporate oversight or accountability is the unresolved work. A disputed breach of law or duty needs the applicable legal contribution; an operating dashboard alone cannot settle it.

### CGOV.13:2 - Problem

Approval and implementation have different conditions. A valid decision can be poorly implemented; competent implementation can encounter an accepted business risk; and a favourable aggregate can conceal failure for a protected group. Reporting can make these differences harder to see by changing the population, excluding unfinished work or presenting a forecast as an observation.

Oversight then fails in two directions. It can accept the report without recovering its meaning, or take over ordinary management and require a new governing decision for every correction. Accountability becomes either ceremonial reporting or retrospective blame.

### CGOV.13:3 - Forces

Governing participants need enough information to exercise their duties, while management needs room to operate under the delegation in force. Important exceptions must arrive in time for a response, but reporting every operational event can hide them.

Results depend on choices, implementation and circumstances beyond the participants' control. Responsibility for a decision, for performing work and for reporting it may belong to different parties. The cost and delay of investigation also matter: a known correction can be useful before a complete causal explanation is available.

### CGOV.13:4 - Solution

Start with the duty in question. Which comparison is due? Recover the applicable authorization, instruction to management or undertaking towards others. Where several apply, judge performance against each on its own terms. A ceiling can leave room to act without creating an obligation to use it. A complete report may discharge a reporting duty on delivery under the agreed terms. Check separately what its evidence establishes about performance, including any work omitted from the report (§§4.1–4.3, 5.1).

#### CGOV.13:4.1 - Recover what is being followed and who must answer for it

Identify the decision, obligation or policy; the result or condition to be monitored; its time horizon; and the responsible participants. Preserve limitations attached to approval, such as a commitment ceiling or a condition for further deployment.

Establish who receives the account and what that recipient can do. A committee may examine information and recommend a response while a board retains the decision. The manager who performed the work may owe an account without having power to change the governing condition.

Use existing decision records, operating reports and assigned reporting duties when they answer these questions. Recover a missing duty to account from the applicable rule, assignment or decision. Use CGOV.3 for an unresolved power to require or perform the proposed act.

#### CGOV.13:4.2 - Recover what the reported result means

Compare the relevant intended and observed results. Retain the population, period, measure and exclusions needed for that comparison. Distinguish completed work, forecasts, commitments, resource use and consequences where their meanings affect the account, explanation or decision.

For example, completing every site that remains on a revised list may conceal sites removed from the original undertaking. A spending total can remain within budget while a cash condition fails. Ask for the missing comparison rather than collecting every available measure.

Consider consequences borne by others when they affect duties, the intended result or the choice. An apparent improvement can transfer delay, cost or exposure to customers, workers or another company in the group.

Use sufficient evidence for the period in question. Suppose the next installation date is settled and the board still asks why the earlier one was missed. Crew assignments, site access and the dispatch record for that date can distinguish a scheduling conflict from an inaccessible site, or establish that both played a part. If only the quarterly figures were requested, a complete account can answer that request directly.

#### CGOV.13:4.3 - Require the account needed for the response

Use the information already available about the discrepancy. A confirmed threshold crossing and a standing instruction may be enough to take the required action now. To explain a discrepancy, follow both the work and the preparation of the report. Compare the work with the undertaking or forecast in question and the report with the underlying events and the rules for reporting them. Where either first differs, reconstruct how that could have produced the discrepancy and check against records or accounts that would distinguish other explanations (§4.2). Operating records may suffice. A resolution that records the effective act may settle what the organ decided and when. If the question concerns its reasons, judgement or responsibility, establish which information and choices were available to the organ and which consequences it could influence. To attribute a choice or failure to an individual, examine that participant's circumstances and conduct. Obtain a response from the organ or officeholder when it owes the account or its contribution is needed to settle the question.

Keep the findings distinct. A missed result can arise because necessary work was never assigned or was left undone, means were insufficient, execution was poor, an assumption was wrong, or an accepted uncertainty materialized. More than one can apply. An adverse outcome by itself does not establish misconduct, while a favourable outcome does not erase a violated condition.

Challenge an explanation where its unsupported premise matters. If the explanation points to another participant or a resource constraint, follow that relation far enough to support the requested finding or response. Before attributing fault, establish the relevant choices and circumstances.

Where legal liability, dismissal, a contested duty or a remedy is at issue, obtain the competent contribution for that question. Preserve any immediate protective or corrective action that is already warranted and authorized.

#### CGOV.13:4.4 - Select and perform the governing response

For a decision within the organ’s powers, trace which obligations still bind and which new acts the finding precludes. Compare what continued performance, correction, limits on new commitments or a revised decision can still achieve in time. Take any necessary change beyond the organ’s powers to the competent body.

If the executive already has the duty and authority to correct the problem, leave that work with the executive. The board may need only the observation prescribed by its oversight duty. Changing a queue, allocating available capacity or fixing a report need not change positions, delegation or corporate instruments. Conversely, asking a manager to act beyond their power does not repair the arrangement.

Make any required corporate decision using CGOV.11. Where the needed change concerns the governing instruments or powers themselves, use CGOV.14. If the response needs a further act, identify who can perform it and whether it has occurred.

For a discretionary inquiry, ask what its result could change and whether obtaining it is worthwhile. An existing finding can justify an immediate correction while a separately requested explanation is still owed. State the uncertainty that remains if the evidence cannot settle the cause.

#### CGOV.13:4.5 - Follow the response to its consequence

For an action that still needs assigning, communicate the responsibility, deadline or return condition, and limits through the normal arrangements. Use a standing assignment and review date when they already cover the finding.

Match follow-up to the duty. If it calls for implementation, establish whether the correction happened. If it also asks what the recipients obtained, examine the result for them. To establish what difference the correction made, compare it with the course that would otherwise have been followed. Start where the courses could first differ and check what else could account for the result (C.28 §4.3). A promised correction, a revised procedure and the result of operating under it support different findings. Return an unresolved condition to its responsible holder when escalation is due.

Identify which obligation the correction discharges. A late delivery may settle what the recipient is still owed while the original deadline and any consequences of missing it remain in the account. Continue the oversight required by the decision or duty. State what result would resolve any exception that remains open.

### CGOV.13:5 - Archetypal Grounding

#### CGOV.13:5.1 - A completed list conceals four unfinished deliveries

This constructed case supplies its corporate and operating conditions. VestraCo's board directed management to deliver a service to forty named sites by quarter end. The company also accepted an order from each site promising service by that date. The chief executive may reallocate up to ten units of cost within the approved budget. A standing rule permits new customer commitments only while forecast free cash remains at least forty. The board receives the rollout account and may require corrections.

At quarter end, thirty-six sites have the service. Four were deferred because the installation team had conflicting assignments. The dashboard removed those four from its denominator and reports 36/36, or 100% completion. Forecast free cash is forty-five.

The governing comparison retains the original undertaking: 36/40, or 90%, with four deliveries still outstanding. The chief executive's account identifies the conflicting assignments and a feasible rescheduling costing three within the existing budget and delegation. The board requires the four deliveries and an account at the next weekly review; the executive performs the allocation. No change to the corporation's powers is needed.

At the weekly review, installation and customer-acceptance records establish service at all forty sites. The board closes the four outstanding deliveries. The quarter-end report records 36 of 40 served on time. The weekly report can record 40 of 40 now served and address any further obligation arising from the delay.

Now vary one condition: before that completion, forecast free cash falls to thirty-eight. The standing rule bars new customer commitments. The four deliveries already owed still require a response. The executive can use existing powers for an affordable rescheduling, report the changed forecast and prepare permitted alternatives. The cash condition still applies to any new promise. Now suppose the board had only authorized offers to as many as forty sites and the company had made delivery commitments to thirty-six. Under those terms the unused authorization gives the other four sites no claim to delivery. At thirty-eight, the rule bars taking on those additional commitments. If management instead had an instruction to serve all forty while only thirty-six promises had taken effect, it would owe the board an account of the four outstanding sites and the constraint on new commitments. A proposal to change the cash condition must reach whoever has power to decide it.

#### CGOV.13:5.2 - An accepted uncertainty materializes

A board authorized a bounded market trial, explicitly accepted that it might attract too few customers, set a loss ceiling of twenty, and required stopping at that ceiling. The trial loses eighteen and demand remains below the stated criterion for expansion. The account shows that the trial stayed within its scope and that the stopping procedure is available.

The board declines expansion and uses the result to reconsider the commercial proposal. The loss alone gives no finding of negligent performance. If a later inquiry shows that material demand observations were withheld, that is a different matter requiring an account of the reporting choice and the applicable duty.

### CGOV.13:6 - Bias-Annotation

This method assumes an identifiable corporation and a source of oversight and response powers. Board, shareholder, executive and supervisory arrangements vary. A concentrated-owner company can have different reporting and contest conditions from a listed company.

Measures can privilege short-term financial results and suppress consequences borne by other parties. Include those consequences when they bear on the undertaking, duties or decision. Access to information and opportunity to explain also affect whether an account is fair.

### CGOV.13:7 - Conformance Checklist

- The undertaking, duty or policy and the governing recipient are identifiable.
- The comparison preserves the relevant population, horizon and conditions.
- The account distinguishes observations, explanations, uncertainty and responsibility.
- The account or explanation answers the governing question. A required response addresses the finding within the acting participants' powers.
- Ordinary operating corrections use existing authority where sufficient.
- Follow-up satisfies the applicable duty. Claims about carrying out a correction and about its effect have grounds for each result claimed.
- Any conclusion about breach or liability has its own applicable basis.

### CGOV.13:8 - Common Anti-Patterns and How to Avoid Them

| Failure in the situation | Repair |
| --- | --- |
| The dashboard removes unfinished work and reports completion. | Recover the population in the undertaking and explain every relevant exclusion. |
| A loss is treated as proof that the decision-maker breached a duty. | Examine the decision, available knowledge, accepted uncertainty, conduct and applicable duty. |
| A board requires an operating manager to seek new approval for an already delegated correction. | Use the existing power and reserve governing attention for the unresolved condition. |
| A reviewer closes an exception as soon as someone promises to correct it. | Identify what would resolve the exception. Establish implementation where owed and examine the effect where the duty or claim calls for it (§4.5). |

### CGOV.13:9 - Consequences

The governing participants can direct attention to exceptions that require their response while preserving ordinary management. A corrected comparison can change action without commissioning a new audit or redesigning the organization.

The method makes uncertainty and responsibility more visible. A response can still be wrong because observations are poor, alternatives are misunderstood or the relevant power is unavailable. Keep those limits with the decision that relies on the account.

### CGOV.13:10 - Architectural Rationale

Oversight connects knowledge of consequences with powers to respond. Observation alone supplies neither an obligation to answer nor authority to correct; authority alone supplies no account of what happened.

Use the comparison and the responsible participants’ account to inform the corporate response. Identify who supplies each contribution. Closing a single exception leaves any continuing oversight duty in force. A local repair can therefore resolve the exception within the existing arrangement.

### CGOV.13:11 - SoTA-Echoing

The [G20/OECD Principles, chapter V](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-8.html) connect strategic guidance, monitoring, risk oversight and accountability while recognizing different board structures and legal duties. This pattern adopts those linked responsibilities as a comparative starting point. The corporation's applicable basis supplies the acting organ and powers; the Principles do not establish fault from a bad result.

[COSO's Internal Control framework](https://www.coso.org/internal-control) contributes the distinction between monitoring findings and deficiencies that require a response. This pattern extends the working question to the corporate undertaking and its responsible participants; a control report is one possible input.

OCE.13, Observe and Compare Organization-Change Consequences, supplies a qualified comparison when an organization change is the subject. Reuse it for that contribution. For corporate oversight, identify who owes an account, what it must establish and which response, if any, falls to the governing organ. A qualified comparison can supply the requested information or support a permitted correction. An explanation commissioned in its own right requires grounds for the cause in question.

### CGOV.13:12 - Relations

A corporate decision made using CGOV.11 supplies the undertaking and follow-up conditions. Use that pattern again when the response requires a new corporate act. CGOV.3 identifies an unresolved power; the applicable rule, assignment or decision supplies the duty to account. CGOV.8 supplies the needed corporate information; CGOV.9 and CGOV.10 contribute operating-control findings and scoped professional conclusions.

Use OCE.13 for consequences of an organization change. Operating-management methods supply allocation and correction within existing arrangements. Use CGOV.14 when a finding warrants a change to governing instruments or arrangements. CGOV.16 helps when constituent actions fail to enact the required account or governing response.

C.11.DUA guides discretionary inquiry by what it can add to the finding, its grounds or the action. It does not remove an applicable duty to obtain or provide information.

### CGOV.13:End

## CGOV.14 - Decide Whether and How to Change Corporate Governing Instruments and Arrangements

> **Type:** Method
> **Status:** Stable

### CGOV.14:1 - Problem frame

Use this pattern when a corporation is considering a change to its governing instruments, powers or arrangements. A delegation may no longer fit the scale of commitments; a committee's remit may omit a needed contribution; or a change in law, ownership or corporate purpose may require a different rule.

Start by identifying the rule or arrangement in question and what currently gives it effect. Compare retaining it, repairing its operation and changing it. For a selected arrangement change, determine who can change it, whose rights must be preserved, and what makes the new arrangement effective. For advice or a draft, explain the change and the acts it would require. When an effective change is commissioned, obtain those acts under the arrangements currently in force. Include operating support when use of the changed arrangement is part of the assignment.

A proposal that explains who may decide, whose rights are affected and when the new terms would apply can complete a commission to design the change. To report the change as effective, establish the consent, registration, appointment or other event that gives it force. Identify what may still be done under the current terms until then.

If a sufficient rule already exists and only its execution has failed, repair that execution. A workload allocation within unchanged powers belongs to ordinary operations. Use this method for the corporate conditions of an arrangement change; obtain a competent legal answer where the applicable basis is unresolved.

### CGOV.14:2 - Problem

A plausible new charter or delegation can be treated as operative before the participants entitled to adopt it have acted. Conversely, an effective change can remain unusable because people, records or services still apply the old arrangement.

Several instruments can govern the same matter. Changing articles may leave a contractual consent obligation untouched; changing a committee remit may leave appointment and decision powers unchanged. The desired new rule can even be used to justify its own adoption, avoiding the stricter rule that currently governs amendment.

### CGOV.14:3 - Forces

A corporation needs to adapt without losing the rights, duties and continuity that constrain change. Broader reform can resolve connected defects but require more consents, transition work and capacity than a local repair.

Decision, effectivity and functioning can occur at different times. Some notices or filings constitute a condition of effectivity; others report an already effective act. Applying either interpretation indiscriminately can cause premature action or unnecessary delay.

### CGOV.14:4 - Solution

*What must participants be able to do differently? → What can they already change under today’s rules? → Whose acts will make a new arrangement effective, and when? → How will pending work continue? → What will participants need together? → Did the change solve the problem?*

#### CGOV.14:4.1 - Identify the arrangement and the reason to change it

Describe the current difficulty and the desired difference in action. Specify the relevant relation: who may decide, appoint, remove, consent, delegate, oversee or obtain information, and for what matter.

Locate the instrument or act that establishes it. Depending on the corporation, relevant sources can include law, articles, a shareholders' agreement, a board decision, a delegation or a committee charter. Determine how the applicable sources interact.

Can participants solve the problem by exercising existing powers with the right support? Consider how far a permitted change of access or scheduling would go under the present rule. Identify what would still require a change of powers, duties or protected conditions (§5.2).

#### CGOV.14:4.2 - Recover the current route for changing it

Establish the participants and acts required by the present basis: proposal, decision, consent, notice, filing, registration, appointment or another applicable condition. Keep cumulative requirements together. Use CGOV.3 for the unresolved authority question and CGOV.12 for an affected holder's protection or contest conditions.

Determine which conditions make the change effective and which duties arise after it becomes effective. Include any delayed start, transition condition, restricted amendment power or continuing contractual obligation that changes the route.

Use the amendment rules in force at each required act. Work forward from those rules to the first event that changes them. A proposed amendment cannot by itself supply the authority to adopt it (§5.1).

Use a sufficient current answer directly. Where a material rule is ambiguous or disputed, obtain the competent interpretation for that question and retain the resulting limits on action.

#### CGOV.14:4.3 - Choose the response and make any transition workable

If a proposal is still missing, start with the power or support that falls short (§4.1). Try changing who can act on that matter, within what limits and with what support (OCE.14 §4.3). If the change would combine votes in a new way, could the rule [let incompatible answers to linked questions pass](https://fpf.tools/C.11.GD:4.4) even when each voter’s position is consistent? When choosing one alternative, [how could the order of voting affect the winner](https://fpf.tools/C.11.GD:4.5)? Compare the resulting alternatives. Retaining the current arrangement, repairing its operation and adopting a different arrangement can have different costs and consequences. If a binding condition excludes the current arrangement, keep it as the basis for comparison. Use [OCE.14 §4.4](https://fpf.tools/OCE.14:4.4) to compare complete alternatives.

Weigh the expected improvement against the burden of transition and continued use. A permitted existing arrangement may already meet the need. If a comparison is due, include what participants could gain or give up by changing it. For a proposed change, test the transition before recommending it.

For the selected change, explain the new powers or contributions, protected conditions, required means and affected pending matters. Determine how current delegations, unfinished decisions and relevant records will be treated. Preserve obligations whose discharge or alteration needs a separate act.

For each pending matter, follow the next required act through each timing of the change that could affect it, including a failure to obtain approval. Use the terms in force at that step to identify who can perform it and what earlier work they can use. Include who can receive and pursue any outstanding objection (§5.2). If a participant must act before learning whether the change took effect, check for a permitted course that preserves the rights at stake and lets them complete the necessary work in time either way. If no common course works, work back from the deadline through the steps each procedure still needs. What could each participant learn by then? For every possible message or absence of one, look for a next act that works under every procedure still possible for that participant. Check their acts together through the remaining steps. Identifying the procedure can help and may itself be required. A timely instruction valid under several procedures can otherwise suffice. Allow time to obtain confirmation and work out what to do if it fails to arrive. Report any unresolved risk to the deadline. Check for a gap in authority when the old assignment ends and for conflicting instructions if both continue. Establish how the successor will learn what has already been done, which findings can still be used and what the new assignment and procedure call for them to repeat. Recheck time, access and independence for that work.

Identify who must understand the new contribution, perform it and obtain its inputs. Establish both the power to act and the ability to exercise it. Which calls on the same people or services can coincide? What can be supplied once for several recipients, and which contributions must be separate ([CGOV.5 §4.3](https://fpf.tools/CGOV.5:4.3))? If the arrangement cannot yet operate, choose a permitted interim arrangement, delay the change where allowed or limit its initial use.

#### CGOV.14:4.4 - Obtain the corporate acts and establish effectivity

For a commission to put the change into force, perform the required decision and consent procedures under the conditions now in force. CGOV.11 describes the corporate decision; the applicable instruments determine the additional amendment conditions.

Carry out the further acts that the selected route requires. Establish what changed, for whom, and from when. Preserve the difference between an approved text, a filed text, an effective rule and an appointment that has taken effect.

If a condition remains unsatisfied, return the achieved result and the next needed act. Continue to use the applicable current powers for matters that remain within them.

#### CGOV.14:4.5 - Make the effective arrangement usable

Provide the operative wording and its practical consequences to those who rely on it. Update the affected instructions, assignments, permissions, services and records. Explain how a pending matter should proceed and who answers a remaining authority question.

Before use, check whether the participants can exercise the required capabilities together on the terms promised. A trial can settle whether a particular combination of requests was handled. To extend that conclusion, show why the conditions it tested cover the combinations relied on, including simultaneous calls on the same people and means ([CGOV.9 §4.4](https://fpf.tools/CGOV.9:4.4)). An authoritative record can establish that a corporate act took effect. Trace its constituent operations when they are in question or the conclusion depends on them ([CGOV.16 §4.3](https://fpf.tools/CGOV.16:4.3)).

Compare what participants have the right to do with what the operating arrangements allow them to do. Trace each restriction or permission to its source, then correct the discrepancy under the relevant authority. Changing a service setting cannot supply a corporate act that the rule requires separately (§5.1).

#### CGOV.14:4.6 - Follow the consequence that justified the change

Return to the difficulty in §4.1. Identify the expected difference in action and the evidence needed to attribute it to the change. To assess a change in oversight, compare similar matters before and after it, including any that should have reached the responsible body but did not. Who was entitled to question the evidence on each occasion? Could they raise the question, obtain an answer and use it in time or get it to those who could still act? What happened in the work the change displaced? Use [OCE.13 §4.4](https://fpf.tools/OCE.13:4.4) to examine other explanations, such as lighter demand or temporary help. Where the evidence establishes only that a rule took effect or that one case was handled, limit the conclusion accordingly.

CGOV.13 supports the governing response to the observed result. Retain, repair or reconsider the arrangement as warranted; a later amendment again uses its then-current authority and protection conditions.

### CGOV.14:5 - Archetypal Grounding

#### CGOV.14:5.1 - The proposed majority cannot adopt itself

This constructed example uses the following rules. OrisCo has one hundred voting units. Its current amendment rule requires at least seventy-five favourable units and, for a delegation change, consent of at least two-thirds of a thirty-unit class. An adopted amendment takes effect on registration. The current executive commitment limit is fifty. The approved budget covers the proposed seventy-unit commitment; no other spending or consent condition is outstanding.

A proposed amendment raises that limit to eighty and lowers the future amendment majority to sixty. Seventy units support it, including twenty of the protected class. The class condition is met, but the current seventy-five-unit condition is not. The proposed sixty-unit rule cannot authorize its own adoption. The executive limit remains fifty. The same issue would arise if this delegation amendment also sought to abolish the protected class’s consent. Under §4.2 apply the current conditions to that change too.

A later properly performed decision receives eighty favourable units, including the same twenty class units. All other stipulated adoption conditions are met. The amendment is approved on Monday and registered on Friday. A commitment of seventy on Thursday remains outside the executive's delegation. It must wait or proceed under another applicable authority, if one exists.

On Friday the amended delegation becomes effective. The purchasing service still rejects commitments above fifty. That is now an operating mismatch with the effective delegation. The authorized administrator changes the service permission under the normal access procedure. The executive then enters the seventy-unit commitment within the amended power and the unchanged budget conditions. Updating the service did not itself confer that power. This time the missing contribution was an operating correction under §4.5. Before Friday that correction alone could have allowed an unauthorized commitment.

#### CGOV.14:5.2 - A committee remit changes without amending the articles

In another constructed case, the current rules let the board establish an advisory committee and amend its remit by board decision, effective immediately. The committee advises on financial reporting. The board wants it also to examine the design of specified nonfinancial controls. No shareholder consent or external filing is required by the supplied rules; appointment and final board decision powers remain unchanged.

The board adopts the expanded remit through its required procedure and communicates the new wording. The amendment is effective. Are the same members eligible to examine the new controls? Return to [CGOV.7 §4.2](https://fpf.tools/CGOV.7:4.2) to check their independence on the new matter. Suppose they meet the independence requirement but lack the relevant control-design competence. The board also arranges qualified specialist support under its existing powers.

Once support and information are available, the specialist assesses the control design. Under this advisory remit, the committee must consider that assessment and form the advice it gives the board. If its remit only required forwarding the specialist’s opinion, verified delivery could finish that narrower assignment. The board retains its decision power. If another organ can call for the same specialist, §4.3 sends us back to the promised terms. One joint opinion may answer both questions. A right to a separate confidential hearing can require a second appointment with the specialist. If both can insist on the same hour, obtain a second eligible specialist where substitution is allowed. Otherwise secure an effective change of terms or report which promises cannot be kept.

Suppose the previous reviewer forwards a pending objection to the committee and closes the file as soon as the amendment takes effect. Under the transition terms the committee must advise on this case before the control goes into use. Check whether the committee received the supporting evidence and could still obtain a response before the control went into use. If essential evidence first became available to the committee after that date, it missed the chance to give informed advice in time. Recover any remaining opportunity to correct the control and check other cases that crossed the same date (§§4.3, 4.6).

### CGOV.14:6 - Bias-Annotation

Corporate forms, amendment powers, contractual protections and legal effects differ. The examples state the rules under which their decisions take effect.

A dominant participant can describe a rights-reducing change as an efficiency improvement. Compare the consequences for affected holders and preserve their applicable protections. Administrative convenience does not determine the legal effect of an instrument.

### CGOV.14:7 - Conformance Checklist

- The current difficulty, governing relation and source of its effect are identified.
- The present rules supply the amendment powers and cumulative conditions.
- The proposed text is not used as authority for its own adoption.
- Approval, effectivity and functioning are distinguished where they occur separately.
- Continuing obligations and affected pending matters have usable treatment, including a way to resolve outstanding objections.
- Where operating capability is required, the necessary people, information and services are available for the work the bodies are entitled to call for, including any separate contributions required together.
- Any claimed improvement is supported by consequences beyond the amendment itself.

### CGOV.14:8 - Common Anti-Patterns and How to Avoid Them

| Failure in the situation | Repair |
| --- | --- |
| A proposed lower majority is used to count the vote that would introduce it. | Apply the current amendment rule to adoption. |
| Every filing is assumed to create legal effect. | Recover the role of that filing for this act. |
| The articles are changed while a relevant contractual consent obligation is ignored. | Establish how the applicable instruments interact and perform the additional required act. |
| A new charter is taken as evidence that its contribution can already be performed. | Provide the required participants, capability, information and services; distinguish what is effective from what is usable. |
| A service permission is treated as the source of corporate authority. | Recover the operative power independently and align the service with it. |

### CGOV.14:9 - Consequences

A practitioner can carry a proposed change through the acts that make it effective and the work that makes it usable. Unfinished conditions remain visible without blocking matters that the current arrangement still permits.

The method can reveal that a narrower execution repair is sufficient. Where an amendment is needed, costs include consent, specialist work, transition and continued coordination. A locally attractive change can remain impermissible or unaffordable.

### CGOV.14:10 - Architectural Rationale

An arrangement is maintained through interacting rules, the participants who act under them and the services they use. The applicable governing rules determine which acts change rights and powers, and actual performance determines whether the intended contribution occurs.

OCE.14 supplies the broader method for revising organizational relations from qualified results. This corporate specialization contributes the governing-instrument interaction, amendment power, protected conditions and legal effect needed to realize such a revision here. It retains ordinary organizational comparison and transition work without deriving corporate law from them.

### CGOV.14:11 - SoTA-Echoing

The [G20/OECD Principles, V.D.3](https://www.oecd.org/en/publications/g20-oecd-principles-of-corporate-governance-2023_ed750b30-en/full-report/component-8.html) call for attention to whether governance remains appropriate as a company and its circumstances change. This pattern adopts that revisability and uses the applicable rules and instruments to establish who can amend the arrangement.

[Companies House guidance on constitution changes](https://www.gov.uk/make-changes-to-your-limited-company/constitution-and-articles-of-association) distinguishes adoption and the relevant document-submission duties. Its [event-driven filings guidance, section 6.1](https://www.gov.uk/government/publications/life-of-a-company-event-driven-filings/life-of-a-company-part-2-event-driven-filings#change-of-constitution) identifies registration of the form as a condition for a change of company objects to take effect. Section 4.2 asks which event has that role under the instruments at hand.

If the existing remit permits the work, restoring access can save amendment and transition costs. If a protected power must change, giving access first could enable an unauthorized act (§5.1). [OCE.14 §4.4](https://fpf.tools/OCE.14:4.4) helps compare the alternatives and the work displaced. Here §§4.3–4.6 also trace each pending act to its governing rule and to someone able to perform it. Reconsider the choice if the effective date moves or a duty goes unattended.

### CGOV.14:12 - Relations

CGOV.1 frames the corporation and applicable basis; CGOV.2 and CGOV.3 recover affected rights and powers; CGOV.12 preserves protection, participation and remedy conditions. CGOV.4 and CGOV.5 can supply a proposed contribution or oversight design when that design is needed.

Use CGOV.11 to perform the required corporate decision. Perform any further required acts using their applicable procedures. OCE.14 supports the organizational revision comparison and transition; administration and operations methods supply the resulting service and allocation work.

CGOV.13 follows the consequence and required response. CGOV.16 helps recover constituent and encompassing work when a legally effective arrangement still fails in performance. CGOV.15 can use a relevant result to revise the method repertoire; CGOV.17 addresses its transmission and continued enactment when that is the question.

### CGOV.14:End

## CGOV.15 - Decide Whether and How to Change Corporate-Governance Methods

> **Type:** Method
> **Status:** Stable

### CGOV.15:1 - Problem frame

Use this pattern when the conditions of a class of matters call for a different way of preparing, deciding, overseeing or accounting for a corporate matter. A board may receive every required paper yet repeatedly discover decisive assumptions only after commitment. A procedure borrowed from a widely held company may overlook a controlling shareholder's interest in the transaction. Changed law or ownership may defeat a previously useful way of working.

Start from what the organ needs and where the present method fails or could improve. Recover the existing operations, compare alternatives and decide what to retain or change.

The result is a usable choice of method, with its operations, applicable corporate conditions, supporting observations and unresolved limitations. When later reuse is needed, maintain those distinctions in the available repertoire. A proposal can finish before implementation; an assignment to introduce the method continues through the authorized change and its use.

An adequate existing method can settle a question of sufficiency. Repairing an inaccessible board paper or a misleading description may leave the method unchanged. Changing a governing instrument requires CGOV.14; choosing how to work under it is the question here.

### CGOV.15:2 - Problem

A governance label can conceal the operations on which a result depends. “Independent oversight” may mean an unconnected specialist's opinion, participation by eligible directors, or a committee with particular powers. These contributions are useful in different ways.

Borrowing the label can therefore preserve the appearance of a practice while losing its working conditions. An arrangement that addresses the relationship between managers and dispersed shareholders may leave a transaction between a controlling owner and the company insufficiently examined. A new portal may preserve the procedure while changing access and reliability. A revised preparation method may improve the questions discussed without yet demonstrating better commercial outcomes.

Unless these changes are distinguished, the repertoire can list the same method twice under different presentations, and findings about one method are used to endorse another.

### CGOV.15:3 - Forces

A reusable way of working saves reconstruction, while corporate form, rights and powers limit its transfer. Stable routines make coordination easier; new situations can expose a routine's missing contribution.

A more demanding method can reveal an important assumption but consume scarce director and specialist time. Fast handling, informed judgement, applicable protections and affordability can favour different alternatives. The comparison must preserve conditions that the current corporate arrangement requires.

### CGOV.15:4 - Solution

Recover the needed contribution, distinguish the proposed change, compare ways of obtaining it, and keep the resulting method usable under its stated conditions.

#### CGOV.15:4.1 - Recover the governing task and the existing way of doing it

Name the class of matters and the difficulty the method must address. For example, material assumptions arrive too late for deliberation, an interested participant controls the review, or oversight reports conceal an unfulfilled undertaking. A newly effective rule or an unavoidable conflict in the next matter can expose the difficulty before a repeated failure is observed.

A wider board performance review can be useful when the difficulty cannot yet be located among ways of working, composition, powers or support. Choose a scope that can resolve that uncertainty. Use its finding here when a method change is the question; a known information-access fault can instead return directly to the service that must be repaired.

Recover enough of the existing method to identify its inputs, participants, operations, result and continuation conditions. Trace the operations on a completed or pending matter when this helps recover them. A governing rule that already settles the next decision can supply the relevant ground directly. A school name or a procedure's title leaves that reconstruction unfinished.

Use the applicable rights, powers and participation conditions already known through CGOV.1–CGOV.3, CGOV.6 and CGOV.12. Determine which of them constrain the proposed change. Also retain the information, capability and support needed to perform it. When a right, power or participation condition remains unclear, use its corporate method to establish what applies.

#### CGOV.15:4.2 - Identify what would change

Compare the proposed way with the existing operations.

- A clearer explanation or another display may leave the method unchanged.
- A new service or provider may change availability and performance while preserving the operations.
- Changing when material information is obtained, who examines it, how alternatives are challenged or which condition permits continuation can change the method itself.
- Changing a participant's power or a protected right requires the corresponding corporate act.

These possibilities can occur together. For instance, introducing an independent valuation can require a provider, a new preparation step and compliance with an existing conflict rule, while leaving decision power with the board.

Use A.3.1.MV, Construct and Maintain a Method Variant, for distinguishing reusable semantic changes from changes to descriptions and support. If the conditions or grounds for using the proposed method remain open, identify what is missing. Rewording the description alone cannot supply those conditions or grounds.

#### CGOV.15:4.3 - Construct and compare the relevant alternatives

Work back from when the organ needs the contribution. For a proposal, when could a challenge still reach the body and leave time to revise the proposal? Work back through those steps. If the body can close discussion without notice, what earlier opening can the challenger count on? Where a proposal may rest on an unstated assumption, trace a claimed benefit or an assurance back to the facts offered for it. Look for a situation consistent with those facts in which the claim would fail. What would the board need to establish to rule it out or qualify the claim? Try changing when a material premise arrives, who can question it or how the answer returns. Keep adequate operations. For a missing one, examine current practice, another company’s method or a new combination. Establish why it could supply the needed contribution here.

Compare the alternatives in the receiving situation. Follow the same matter under each procedure. For a claim across a class, identify which differences in rights, control, access or timing could alter the result. Follow the procedures through those variations, including any that can occur together. Limit the recommendation to the range the comparison supports. Reconstruct which information each participant could obtain and use, including during deliberation. Check what they could establish or challenge in time, which rights and duties remain covered and what time and work the result would take. Use CGOV.4–CGOV.10 for the particular contribution, oversight, conflict, information, control or assurance work that an alternative needs.

A method used in another company can supply a construction without supplying authority to perform it here. Recover differences in ownership and control, protected interests, applicable rules and available contributors when they change the operation. Use C.32.MWA.PP, Construct and Compare Method Performance and Provision Arrangements, when alternatives connect these contributions differently or move material burden between participants.

Where several alternatives make different worthwhile trade-offs, retain more than one with distinct uses. A short method for an ordinary delegated matter and a more demanding method for an interested transaction can both remain useful.

#### CGOV.15:4.4 - Use grounds proportionate to the choice

Use existing cases, observations and source explanations that bear on the proposed operations. Distinguish a recommendation, an observed use, a comparison and a causal claim about consequences.

Before attributing a result to the revised method, check what participants knew when they decided and what they could do with that information. A premise missing from the papers may have reached them another way. If the method is to uncover a missing premise, start without naming it. Follow the proposed procedure from the material then available through a question participants could raise (§4.3) to a source that could settle it in time. If the claim concerns actual discovery, look for how they found it before anyone supplied it and while the choice was still open. In a rehearsal allow for what they knew from earlier work (§5.1). An earlier discussion and improved investment returns need different evidence.

Arrange any inquiry or trial the applicable rules require. For optional work, identify what remains uncertain about the proposed operation. Could a timely result change the choice of method, its justification or what the evidence shows about how participants used it? Proceed when that gain warrants the whole burden. C.11.DUA governs that decision. A method can be selected with acknowledged uncertainty; mandatory rights, participation or approval conditions still have to be satisfied for the acts performed.

Return a practical disposition: retain the existing method, use an available alternative, introduce a bounded change, or obtain the contribution that is missing. State a stop or reconsideration condition where it changes use.

#### CGOV.15:4.5 - Introduce the selected method when that is the assignment

Establish who can alter the preparation, review or other operations. Use sufficient existing authority directly. If the change also alters a governing instrument or protected arrangement, perform that change through CGOV.14 and any required decision through CGOV.11.

Provide the explanation, capable performers and services needed to use the method. Carry it into the receiving matter when implementation is assigned. Observe whether the intended contribution was obtained and what relevant cost or difficulty arose.

A favourable result can support continued use within those conditions. If the change fails, locate whether the operation, its explanation, access, capability or corporate conditions failed. Repair that part or return to the alternative comparison. CGOV.17 is useful when transmission and continued performance across participants are the unresolved work.

#### CGOV.15:4.6 - Preserve reusable differences and refresh them selectively

When others need to select or adapt the method later, make its operations, conditions, derivation and relevant observations recoverable. A.3.1.MV supplies the general repertoire-maintenance method. Keep evidence attached to the method and situation it concerns.

Retain an earlier method when it still serves another matter or provides a useful fallback. Reconsider the affected choice when changed law, ownership, authority, available capability or observed consequences defeat its basis. G.11 supports currentness across such dependencies.

End when the receiving choice or assigned introduction is supplied. Maintaining a repertoire does not require repeatedly examining every unchanged method.

### CGOV.15:5 - Archetypal Grounding

#### CGOV.15:5.1 - Change preparation while retaining decision powers

This is a constructed case. AsterCo's chair can change preparation arrangements; the board retains investment decision power. All directors may receive the relevant information and are eligible for the matters below. Existing notice and participation conditions remain satisfied.

The current method sends the investment paper, hears the sponsor's presentation and then takes questions. In two completed matters, a decisive demand assumption was discussed only after commitment. The chair proposes sending the assumption and alternatives early, asking directors for their initial questions before the sponsor's presentation, and using unresolved questions to organize deliberation.

This changes the preparation operations and their order. A proposal merely to display the same paper in another portal would instead change support unless it also changed the operations.

In a permitted rehearsal using an earlier matter, directors discuss the uncertain renewal of a major customer contract before a proposed commitment. Preparation takes an additional hour of the secretary’s time. The rehearsal shows that the directors could discuss a supplied assumption in time on that occasion. They may already have known where to look. It leaves open whether they could uncover an omitted assumption on a new matter or whether the investment would do better.

The chair introduces the revised preparation for the next applicable matter under existing powers. The board still makes the investment decision through its required procedure. The repertoire preserves what changed, the corporate conditions, the observed contribution and its cost. A later matter that already has adequate preparation can use the existing method without another rehearsal.

#### CGOV.15:5.2 - Adapt a method to a controlling-owner transaction

In this constructed case, a corporation has borrowed a method focused on challenging managers' performance assumptions. It now considers buying an asset from its controlling shareholder.

The supplied governing rules require an unconnected valuation, disclosure to affected shareholders and a decision by eligible directors. The borrowed performance-review method supplies none of those contributions. Its familiar scorecard therefore leaves the transaction's preparation incomplete.

The practitioner uses CGOV.6–CGOV.8 and CGOV.12 to obtain the applicable conflict, review, information and protection contributions and connects them to the corporate decision method. The adapted way of preparing this class of transaction adds operations and continuation conditions; it is more than a renamed performance review.

The adapted method applies to the class described here. Follow the particular conflict, information or consent condition before carrying it to a further class of related-party transactions. The simpler performance-review method can remain useful for its original work.

### CGOV.15:6 - Bias-Annotation

Published guidance can privilege listed companies, particular ownership structures or one jurisdiction. Recover those limits before borrowing a method. A recommendation by a prominent institution supports attention and comparison; it does not establish local legal force or a causal benefit.

Internal reports may also favour the sponsor of the change. Compare what the change contributes and what it costs, including consequences for participants whose rights or information can be weakened by a convenient procedure.

### CGOV.15:7 - Conformance Checklist

- The method addresses a stated difficulty for the class of matters, including one that can be established before its first occurrence.
- The comparison concerns operations and conditions, with description and support changes distinguished where they matter.
- Applicable corporate rights, powers and participation conditions remain satisfied or have an identified change route.
- The selected alternative has stated grounds, limits and a usable continuation.
- Observations support the kind and scope of consequence claimed.
- Later users can recover the method and the conditions that would reopen its selection.

### CGOV.15:8 - Common Anti-Patterns and How to Avoid Them

| Failure in the situation | Repair |
| --- | --- |
| A governance school is treated as a complete method. | Identify the operations, participants, conditions and result for the matter. |
| A method for supervising managers is assumed to answer a controlling-owner conflict. | Recover the affected relationships and add the required conflict and protection contributions. |
| New software is recorded as a new method although the operations are unchanged. | Maintain the changed support and its performance conditions. |
| A successful rehearsal is reported as improved corporate performance. | State what the rehearsal showed and retain the untested consequence. |
| Each source revision triggers wholesale replacement. | Reopen the method choices whose basis the changed source affects. |

### CGOV.15:9 - Consequences

The practitioner can change how corporate work is performed while retaining applicable rights and powers. Later users can select the operations that fit their matter and see the limits of their use.

Comparison and maintenance cost time. An elaborate repertoire can become harder to use than a few well-explained alternatives. Keep the differences that can change later selection, adaptation or renewal.

### CGOV.15:10 - Architectural Rationale

A governing instrument establishes relations and powers; a method is a way for participants to obtain a contribution under those conditions. Changing either can affect the other without making them the same object.

A.3.1.MV supplies the general distinction between method variants, descriptions and support, together with maintained reuse. Corporate adaptation also needs the relationships that make a particular operation adequate: who controls the company, whose interest is affected, who may participate, what information is required and which act has authority. Check that the proposed technique preserves the conditions for the corporate decision.

Transmission is a further question. A selected, well-described method may still be unavailable in the next board's work; CGOV.17 addresses that difficulty.

### CGOV.15:11 - SoTA-Echoing

The practice question is how to improve a recurring corporate contribution while preserving the rights, powers and useful operations on which it depends. The selected line is a conditional adaptation of the method, supported by a wider board review when the source of the difficulty is still unclear.

The [OECD Corporate Governance Factbook 2025, section 1.2](https://www.oecd.org/en/publications/oecd-corporate-governance-factbook-2025_f4f43735-en/full-report/global-public-markets-and-corporate-ownership_c5012184.html) documents varied ownership structures and explains why concentrated ownership brings controlling/non-controlling-owner relationships into view alongside owner/manager relationships. Adopt this applicability distinction.

The [FRC Corporate Governance Code Guidance, paragraphs 170–180](https://www.frc.org.uk/library/standards-codes-policy/corporate-governance/corporate-governance-code-guidance/) recommends context-sensitive board reviews that examine information, discussion and individual and collective contributions. Its guidance informs diagnosis here; national code scope and evaluation intervals remain local conditions.

A whole-board performance review and direct reuse of another company's established method are alternatives. At a fixed budget of board and secretariat time, a wider review buys breadth: it can examine interacting composition, relationship and information problems, but leaves less attention for developing one already located operation. When the failed contribution and corporate constraints are known, the bounded comparison in 4.3 concentrates that effort on alternative operations and preserves the adequate remainder. Its trade-off is narrower diagnosis. Direct reuse avoids redesign when the borrowed method's conditions already fit; adaptation earns its cost when a difference in control, participation or information changes what the method must obtain.

The synthesis combines these applicability and diagnostic distinctions with C.32.MWA.PP's comparison of arrangements, A.3.1.MV's variant and reuse reasoning, and C.11.DUA's choice of further inquiry. Refresh the comparison when the relied-on rules, ownership relationship, source contribution or observed method performance changes.

### CGOV.15:12 - Relations

CGOV.1–CGOV.3 supply the applicable basis, rights and powers when unresolved. CGOV.4–CGOV.10 and CGOV.12 supply the particular corporate contributions an alternative needs; CGOV.11 describes the corporate decision itself.

Use CGOV.14 for a required arrangement change. CGOV.13 can supply an observed difficulty or follow the consequences of an introduced method. CGOV.16 helps locate a failure between constituent and encompassing work.

C.32.MWA.PP compares materially different arrangements of contributions. Use A.3.1.MV for maintaining reusable differences and G.11 for currentness. CGOV.17 uses a selected or proposed method when its transmission or continued use needs work; observations from that use can return here to revise applicability or choice.

### CGOV.15:End

## CGOV.16 - Reconcile Constituent and Encompassing Corporate Governance Work

> **Type:** Method pattern
> **Status:** Stable

### CGOV.16:1 - Problem frame

Use this pattern when a corporate-governance action appears correctly performed in isolation but does not accomplish the work it belongs to: a correct sum does not establish the vote, an accurate summary fails to inform deliberation, or nominal attendance does not provide the required participation. Use it also when preparing the participants and support needed to perform such work together.

Choose an action and recover both what encompassing work it performs and which constituent actions make it performable. Carry the governing conditions through those connections. Use the explanation to correct execution, recover a needed capability, improve coordination or reconsider the demand with the participant who can change it.

The first result is the connection that explains the difficulty and a supported continuation. An adequate routine performance can continue without this diagnosis.

### CGOV.16:2 - Problem

A secretary accurately adds the marks received but counts a director who is ineligible for this matter. A director repeats every reported number but cannot explain the assumption on which the proposed commitment depends. A remote participant is connected to the meeting yet cannot hear or challenge the revised proposal.

Each action can meet a narrow description while failing its encompassing use. Listing legal, financial, administrative and technical functions side by side does not explain how counting, qualification, deliberation and corporate decision are being performed through one another.

The resulting repair can miss the cause. More arithmetic practice will not teach the secretary which votes count. A new committee will not restore an inaudible discussion. Conversely, a governing-rule explanation will not supply a participant's missing ability to interpret the financial consequence.

### CGOV.16:3 - Forces

The action must retain the conditions imposed by the corporate work it helps perform. Its performer also has limited capability, attention, time and access. A constituent operation that is easy alone can become difficult while several conditions must be held together.

Some needed contributions occur earlier or elsewhere. An audit can inform a board decision without being a constituent of that board meeting. Useful diagnosis preserves these temporal and supplier relations alongside genuine constituent/encompassing relations.

Choose a correction that addresses the limiting condition. Changing governance is sometimes necessary, but it can be much more costly than correcting a count, restoring communication or obtaining an explanation.

### CGOV.16:4 - Solution

*Which action is in question? → What larger act are we performing through it? → Which conditions govern it there? → What must the participants do or obtain together? → What changes if we vary the rule or lose one contribution? → Which correction would restore the work?*

Use B.1.5.EW to recover the work connection in ordinary verbs, then apply the corporate conditions that make this occurrence count as the intended performance.

#### CGOV.16:4.1 - Choose the action and the failed or proposed performance

Name the action, its performer and the interval in question. Identify the corporate result sought and what currently prevents it. Does the governing procedure reserve any part of the action to a particular participant?

Distinguish an observed occurrence from a proposal. Establish what participants did from evidence of their work. For proposed work establish what would enable them to act together under its conditions.

Start where the difficulty could arise. Follow the choice of inputs, the operation performed on them and the rule for using its result. Which of these would have to change to restore the contribution (§5.1)?

#### CGOV.16:4.2 - Recover the positive encompassing connection

Ask which larger action is being performed through the chosen action now, how the action contributes to it and which conditions make that contribution usable.

Find where a participant selected, applied or questioned a contribution under the terms of the larger act. Who could accept or revise it there? What did the participant do with it, what did they supply and how was it used? Repeat at the receiving action until the connection to the corporate act is clear. Preserve an intermediate step whenever changing it could alter how the same contribution counts (§§5.1–5.2).

Follow another encompassing connection only when it changes this action, its learning or its use. One action may serve more than one whole. Preserve their different conditions and do not impose a fixed number of levels.

The same occurrence can enact several methods. Identify a distinct constituent action where its performance can be distinguished within the larger work. Show what part of the work it performed under the governing procedure. Separate earlier work that enabled the action, other work that supplied a result and later consequences. Being necessary or happening at the same time does not establish that an action is part of the work. An action can form part of a failed attempt. Establishing that the larger act succeeded needs evidence of its other conditions as well.

#### CGOV.16:4.3 - Recover the constituent contributions and their availability

Work downward from the selected action. What must the performer be able to do or obtain from another participant?

For a determination governed by a rule, establish the applicable rule and who applies each part of it. Which facts and participants qualify? Which inputs should be combined, on what basis and by whom? For a vote, trace the exact proposal, eligibility, voting weights, denominator and threshold into the calculation. Check the selection, combination and interpretation separately (§5.1).

For a judgement based on someone else’s analysis, follow it from access through interpretation to its use. Try changing a premise on which the advice rests. Trace any change in the advice or its grounds to those who must judge it. Establish which differences each participant must understand for their part. Where a joint response is due, how can they consider the challenge together? Apply the procedure to identify whose challenge they must hear and who owes an answer. Check whether participants could examine and answer the challenge while they could still revise the decision (§5.2).

**Who supplied the judgement?** Locate the moment when the participant could have taken a different view. What evidence, choice and help did they have then? Find out who first noticed a reason to object, who worked out its consequence and who put it to the decision makers. If the same record fits several accounts, retain what they establish in common. Look for evidence from before the answer was supplied if the distinction affects reliance on the participant (§5.3).

Stop a branch at an understood operation or an available contribution sufficient for this use. If the operation is unknown, recover it or obtain an explanation. If it is understood but cannot be performed in the combination, practise under those encompassing conditions, obtain support or use another competent contributor. When assigning the work, preserve any participation the corporate procedure requires from its designated holder.

#### CGOV.16:4.4 - How does the governing rule affect the contribution, and what does the contribution let the participants do?

For an account of what happened, use the operative rule and evidence of the actual work. To find what the larger act requires of a constituent, keep the proposed contribution fixed and vary the governing condition. Does the same contribution still qualify, and does it give the same result? Work back to the first input, operation or permission that would have to change (§5.1).

In the other direction, hold the rule fixed. Vary what a participant can do or obtain. Follow the change through each intervening action. Is the contribution still possible? Can another permitted contribution serve the same use? Which decisions remain open (§5.2)?

When circumstances change during a review, repeat both comparisons where they matter. Has the subject, a member’s interest or the permitted use of a finding changed? Reconsider whose participation and which part of the earlier work still count ([CGOV.7 §4.2](https://fpf.tools/CGOV.7:4.2), [CGOV.10 §4.4](https://fpf.tools/CGOV.10:4.4)). Use the governing rule and the available evidence directly where they settle the question. For an optional trial, weigh what it could establish or improve against its full cost. Try to distinguish explanations that call for different responses. Carry out any required trial. Keep the required support in place. To test independent recognition, leave the participant the choice of what, if anything, to question. Check what the selection of material itself gives away. Where deciding whether to object matters, include occasions that call for no objection, or limit the claim to the cases observed (§5.3, C.32.MWA.PP §4.7.3).

Distinguish failure to meet an achievable requirement from inability to meet it with the available means. If required participation cannot be achieved through the available channel, determine whether another permitted procedure or a different time is available. An unauthorized reduction of the requirement does not repair the performance.

#### CGOV.16:4.5 - Make the supported correction and return it to the work

Choose the continuation supported by the explanation:

| Diagnosed difficulty | Corporate-governance continuation |
| --- | --- |
| A needed operation or interpretation is unknown. | Obtain the applicable rule, subject explanation or competent contribution. |
| A known operation was performed incorrectly. | Correct the execution and examine its effect on the attempted decision or other encompassing result. |
| Constituents work separately but fail in combination. | Change their timing, communication, allocation or shared input while preserving participation and authority conditions. |
| The requested performance cannot be achieved with current means. | Obtain means, use a permitted alternative or return the demand to the participant authorized to change it. |
| The description assigns a false constituent connection. | Correct the explanation instead of redesigning the company to match it. |

For an explanation or comparison, report what would correct the failure and any duty still outstanding. Carry out the correction within your powers if the assignment or an applicable duty calls for it. If the correction changes the proposal, decision procedure or governing arrangement, use its applicable route. Use CGOV.11 when a corporate decision is required, and CGOV.14 when the governing arrangement must change through its applicable procedure. Use C.32.MWA.PP when alternative arrangements for performing and supporting the connected methods need comparison.

Return the explanation, any correction proposed, selected or made, and the conditions that remain to be met. Recognizing a plausible connection does not establish that a corrected meeting, decision or learning programme has succeeded. Observe the affected performance to the extent its use requires.

### CGOV.16:5 - Archetypal Grounding

#### CGOV.16:5.1 - Correct addition, wrong decision denominator

A constructed board has five members. For this matter, one is excluded. All four eligible members participate: two vote for, one against and one abstains. The supplied rule requires at least three eligible participants and a simple majority of votes cast, excluding abstentions; no casting vote applies.

By §§4.2–4.3 identify the resolution first. Each eligible director has one vote. The count of marks is correct. Classify the participants, apply the quorum rule and use the three votes cast as the denominator. Two of three is a majority, so the proposal passes. Counting the eligible votes performs part of determining the outcome, which contributes to making the corporate decision. Neither the five-name board list nor the four-person attendance figure alone supplies the denominator.

Now change only the approval rule to more than half of all eligible participants. The same two favourable votes among four eligible participants no longer pass. The encompassing rule changes the input to the threshold comparison without changing the ballot marks.

If the secretary uses the same denominator twice, trace which rule was applied, how the count reached the calculation and what the calculator did with it. Repair the interpretation, the input or its use accordingly. The corporate procedure still governs who determines the outcome. The prior appointments established the directors’ standing. The secretary used evidence of that standing in this determination. Obtaining the appointments was separate work, as would be carrying out the approved project later (§4.2).

#### CGOV.16:5.2 - A participant can hear the original proposal but not the amendment

The supplied procedure requires each participating director to be able to communicate information and opinions about the item. A remote director hears the opening presentation. The connection then fails while the proposal is materially amended.

Being logged in no longer establishes the required participation. Recover the action: hearing and questioning the current proposal contributes to deliberation under the supplied rule. Restore communication and explain the amendment before counting that director as participating in its decision, or use another permitted procedure. Whether the remaining directors may decide depends on their own eligibility, quorum and information conditions. Ask whether the change also requires renewed notice. By §4.4 keep the procedure fixed while varying the director’s connection, then check whether the revised proposal still falls under that procedure.

If the director hears the amendment but cannot interpret a material assumption, establish the consequence for this vote. The director may need an explanation, more time or an opportunity to abstain. Whether the director counts towards quorum depends on the participation rule. Being unable to explain the assumption alone establishes no automatic change in quorum.

Suppose the director must present an alternative. Explaining a valuation assumption and answering a challenge about it are part of presenting that alternative here. Comparing the alternatives is part of the board’s deliberation. If the director can repeat the figures but cannot say what changes with the assumption, the director has yet to supply that part of the presentation (§4.3). A valuation report might explain the dependence fully. The figures could have come from another source. If the director was due to receive a report, check which version reached them and when. If approval follows, ask separately who recorded its conditions and whether that act helped constitute approval or reported it afterwards.

#### CGOV.16:5.3 - The same objection reaches the board

Vary the acquisition review in [CGOV.5 §5.1](https://fpf.tools/CGOV.5:5.1). Two committee members must form their own view of a funding request. They may consult specialists. Their report questions a three-month start because commissioning will take six months. The board asks for revised figures before deciding.

What did the members do? Suppose the meeting record shows them comparing the estimates, questioning the specialists and explaining why the later date governs. Those actions form part of making the recommendation even if a specialist first flagged the conflict. Simply forwarding the specialist’s warning would have left their assigned judgement open. The board’s use of it in deliberation is a further question.

Suppose the next assignment requires the members to spot such a conflict without a prompt. The final report leaves that ability open. If the papers left the discrepancy unmarked, a member’s question about the conflicting dates before anyone else drew attention to them could support that claim for that member on this occasion. Where that history is unavailable, a later exercise with unmarked papers, including a case with compatible assumptions, can test what they can do now. It cannot establish who raised the earlier objection.

### CGOV.16:6 - Bias-Annotation

An organizational hierarchy can suggest that a reporting line establishes which Method includes another. They are different relations. This pattern follows actions and the circumstances in which they were performed. To establish that one method is part of another, identify the operation it contributes (B.1.5).

The worked examples emphasize decisions because their participation and counting conditions reveal the connection clearly. Disclosure, control and the exercise of shareholder rights can raise the same kind of question, but identify which operations perform parts of the disclosure, control or exercise of the right in question.

### CGOV.16:7 - Conformance Checklist

- The action and the encompassing performance it contributes to are identified. For a report about execution, there is evidence of what happened. A proposed arrangement can be assessed on the conditions it would need.
- Each traversed connection explains how the action participates in the whole.
- Prior, enabling and later contributions remain distinct from constituent enactment.
- The needed capabilities or obtainable contributions are recovered far enough for this use.
- The grounds for the decision connect each material condition of the encompassing act to what participants can actually do. Where judgement matters, identify the choice left to each participant. Where the question asks how a change propagates, its direction and reach can be explained.
- The correction addresses the diagnosed difficulty and preserves applicable rights and authority.
- The result states what is explained or corrected and what performance remains unestablished.

### CGOV.16:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | What fails | Useful correction |
| --- | --- | --- |
| Treating the reporting structure as the composition of the work. | Reporting or supplier relations do not explain constituent performance. | Trace how a participant selected, applied or questioned a contribution in the larger act, or would do so under the proposed procedure. Identify the part of that act performed or planned. Distinguish using a report there from preparing it elsewhere (§4.2). |
| A correct constituent is assumed to establish the whole. | Eligibility, interpretation or coordination conditions can still fail. | Carry the whole's conditions into the constituent operation. |
| Training covers each operation only in isolation. | Coordination under actual conditions remains untested. | Practise or obtain the contribution within the needed combination. |
| Every diagnosed failure triggers governance redesign. | A local execution or capability repair is displaced by a larger project. | Identify what would restore the failed contribution. Check what that would allow, including who could deliberate on an amended proposal (§4.5). |

### CGOV.16:9 - Consequences

A governance problem can be assigned to the contribution that needs repair. Teams can distinguish missing knowledge, inadequate execution, incompatible combinations and infeasible demands. They can assign support work to capable contributors while keeping each participant’s required part of the corporate procedure with that participant.

The method adds explanation where isolated task descriptions fail. Its scope can remain small; following every possible dependency would obscure the condition that changes the next action.

### CGOV.16:10 - Architectural Rationale

The same work can enact Methods at several composition scales. Its constituent actions receive conditions from their encompassing use and make that use performable. Treating this only as a sequence of outputs misses what is being done through what at the chosen moment.

Corporate rights, participation rules and conditions for an institutional act to take effect constrain the constituent/encompassing relation. Recovering that relation helps authorized participants perform or correct the corporate act.

### CGOV.16:11 - SoTA-Echoing

The [UK private-company model articles, arts. 8, 10, 11 and 14](https://www.gov.uk/government/publications/model-articles-for-private-companies-limited-by-shares/model-articles-for-private-companies-limited-by-shares) make participation, quorum and conflict conditions distinguishable from counting. The examples use their own supplied rules.

The [IIA Three Lines statement](https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf) distinguishes interacting governance, management and assurance contributions. Use that account to locate responsibility. The [FRC guidance on board performance reviews, paragraphs 172 and 179–180](https://www.frc.org.uk/library/standards-codes-policy/corporate-governance/corporate-governance-code-guidance/) considers feedback, access to papers, individual discussions and observing meetings in the UK Code setting.

What does the recipient need to establish? An authoritative decision record may settle what was decided. To locate a failure of judgement, §§4.2–4.4 use [B.1.5.EW §4.2](https://fpf.tools/B.1.5.EW:4.2) to follow the act that supplied a reason into its use. Seek evidence of participation where required or where it could resolve a material question about who exercised judgement, on what grounds or how to restore the contribution. Reconsider the explanation if the assigned discretion or the help available changes.

### CGOV.16:12 - Relations

B.1.5.EW supplies the general recovery method. B.5.RC helps reconstruct an unfamiliar constituent operation; B.1.5.RS helps when a constituent is to be replaced. C.32.MWA is useful when different Method, Work, subject and organizational structures must be related.

CGOV.1–CGOV.3 supply relevant matter, rights and authority conditions. CGOV.6–CGOV.12 describe the conflict, information, control, assurance, decision and protection work. Use the contribution needed for the matter.

C.32.MWA.PP compares materially different arrangements for performing and supporting the connected methods when needed. Use CGOV.14 when a governing arrangement must change through its applicable procedure. For capability after a change of support, see [OCE.18 §4.5](https://fpf.tools/OCE.18:4.5). A recurrent difficulty can inform human capability development through HCD or work on transmitting and sustaining the practice through CGOV.17.

### CGOV.16:End

## CGOV.17 - Deliberately Continue and Change Corporate-Governance Culture

> **Type:** Method
> **Status:** Stable

### CGOV.17:1 - Problem frame

Use this pattern when corporate participants need to preserve, transmit or change a shared way of governing. A board may retain its papers and procedure while newcomers cannot challenge a proposal's assumptions. A committee may know how to raise an exception but stop doing so when challenge is discouraged. A professional association may distribute guidance without knowing which practices recipients can use.

Start with the corporate contribution that must remain obtainable and the participants who need it. Establish what the present arrangement supplies. When continuation or repair is due, identify which contributions must remain obtainable and what, if anything, needs to change.

The first result can be a qualified account of the practice, a supported decision to continue it, or a proposed change. When implementation is assigned, establish which change must take effect. Restoring access can be complete when the recipient can use it in time. Restoring actual participation requires evidence of the participant’s contribution. Claims that a practice persists or improves governance need observations of those further consequences.

Here, governance culture concerns shared ways of working and the processes through which participants transmit, recognize, select, retain or lose them. Use an adequate available practice directly. A single person's difficulty within a stable arrangement can use the relevant development method without a wider cultural-change project.

### CGOV.17:2 - Problem

A code, training session or stored board pack can help transmit a practice, but each leaves open what recipients can do with it. They may reproduce the form while losing the reasoning that made it useful. They may understand the method but lack access to information, time for the work or conditions for expressing an independent judgement.

Corporate authority introduces another difficulty. A specialist can supply an analysis while a director retains a duty to deliberate; an association can recommend a procedure while the company retains its own adoption powers. Substituting one contribution for the other can preserve visible activity while losing the required corporate work.

Calling every such failure “culture” conceals the repair. Repeating training cannot restore inaccessible information. Publishing a new code cannot establish performance. Replacing the whole arrangement can discard useful practice that remained available.

### CGOV.17:3 - Forces

Continuity supports reliable corporate work, while changing participants, circumstances and methods can require renewal. Informal ways of working can preserve useful judgement or protect habits that suppress challenge.

Several participants can supply the capabilities a practice needs. Allocate their contributions within the applicable corporate responsibilities and powers. Confidentiality can limit observation and teaching material. Existing evidence can justify a useful correction even when a broad cultural or causal claim remains unanswered.

### CGOV.17:4 - Solution

Follow the contribution far enough to answer the question about its use or availability. If a change is warranted, identify the obstruction and what would supply the missing contribution. Arrange it when implementation is entrusted to you or required by an applicable duty.

#### CGOV.17:4.1 - Bound the practice and the question

Name the corporation or practitioner population, the work concerned and the period relevant to the question. Identify what participants need to obtain: for example, an informed investment judgement, a usable control exception or an account of an unfulfilled undertaking.

Distinguish the requested result. An explanation of what is currently practiced can finish without an intervention. A continuity assignment needs a way to keep the contribution available. An assignment to introduce another method needs the corresponding change and receiving use.

Recover the applicable responsibilities, powers and information conditions. Use established answers from CGOV.1–CGOV.3 and CGOV.8. If the observation or proposed action requires permission, obtain it through the applicable arrangement. Bound a claim when information is unavailable.

#### CGOV.17:4.2 - Recover the practice that participants actually use

Start with what the commission asks about the practice. An acknowledgement identifying the case, receiving committee and time can establish timely receipt. It can also establish the team’s escalation if it identifies the team as the sender or other grounds connect the transfer to that team. To find where escalation broke down, trace the preparation and transfer of the notice for that same case. A record of preparation in one case and receipt in another can leave both histories incomplete. For a claim about an individual’s capability, establish the work that person carried out under the help conditions in question, including their own choices where the assignment requires them.

Distribution shows that material was sent. For transfer, trace the recipient’s use of an operation to what was supplied. Establish continued use over the period claimed. For selection or rejection, recover who made the choice and on what grounds (C.36). For a claim about several groups, identify which occasions count in each. One missed duty defeats a claim of performance on every required occasion. It need not defeat a claim that each group used the method at least once. For that claim establish a use in each group (§5.2).

The observations need only answer the current question. A known departure can justify arranging a replacement contributor without a study of the entire board's culture. A broader claim about persistence or consequences may remain open.

#### CGOV.17:4.3 - Locate the missing contribution and its cause far enough to act

Follow the corporate task to the first consequential gap. C.36.RP, Sustain and Renew Shared Ways of Working, supplies the general method.

Ask whether participants can obtain the input, recognize when the method applies, perform or obtain the operation, interpret its result and use it in the corporate work. Distinguish a capability gap from a condition that prevents an available capability from being expressed.

For example, a director may understand a cash forecast but receive it after the decision. A new committee member may have the information yet be unable to interpret a control exception. A capable member may stop questioning proposals when the chair repeatedly excludes those questions. These situations call respectively for information provision, learning or capable support, and repair of the working arrangement.

Recover constituent work where it matters. A correct calculation can still be unusable in deliberation if its assumption is lost in the summary. CGOV.16 helps locate that connection and retain the contributions that remain sound.

#### CGOV.17:4.4 - Arrange the suitable means of continuation or renewal

Choose a repair that answers the found gap. An explanation, demonstration, practice with feedback, obtainable specialist or improved information service can each be appropriate.

Determine which understanding the corporate participant must retain and which operation can be supplied by others. A director may receive specialist analysis while needing to recognize its assumptions and exercise the judgement assigned to the director. The governing rules determine which contributions may be supplied by others and which participation or decision duties the holder must perform.

When participants need instruction or practice, show how to reconstruct the reasoning in their work. To review advice, start with a reason for the proposed decision. Trace what must hold, for whom and by when. Compare this with what the records or other evidence cover. Where support ends, look for another basis and check how losing that contribution would affect the advice or its grounds (CGOV.7 §4.1 and §5.1 below).

To teach adaptation, trace a step to the fact, power or contribution it relies on (CGOV.16 §4.4). In a practice case, vary that premise so the step needs fresh grounds or another course of action. Let participants find what to reconsider before showing them your answer (C.36.RP §4.2).

When the method itself must change, CGOV.15 helps compare and maintain the alternatives. When the governing arrangement must change, use CGOV.14. A known repair within existing powers can proceed without another corporate act. If an act is required, use its applicable procedure.

C.11.DUA governs additional inquiry. Include the effort of access, confidentiality arrangements, performance, interpretation and displaced corporate work when deciding whether a proposed study is worth doing. Meet applicable duties. For optional inquiry, ask what the answer could change in the account of the practice, the decision or the grounds for either.

#### CGOV.17:4.5 - Carry the contribution into receiving work

For an undertaking to make support available, establish that participants can obtain capable help when needed. For a requested contribution to a particular matter, establish that the agreed analysis, answer or other work reached the recipient as promised. For an assignment to put the practice into use, trace its use in the receiving matter. Work back from the act to the information, access and eligibility each participant needs by then. Use the permitted routes to supply what is missing or report whose participation remains blocked (CGOV.7–CGOV.8).

As soon as a gap becomes apparent, identify the matters that depend on the missing contribution. Include matters already decided without it. Which contributions can we [secure together by their respective deadlines](https://fpf.tools/CGOV.5:4.3)? If information is missing, who could provide it by [another permitted means](https://fpf.tools/CGOV.8:4.3)? [Check what reached each recipient](https://fpf.tools/CGOV.8:4.4). Establish what remains due in each matter and what the governing rules require if a deadline has passed (§5.2).

To check the guidance for newcomers, use only the knowledge and help they can count on. Which assumptions must they learn to question? Follow the advice as in §4.4 from the papers available in time. If they must find the issue, start before anyone points to it. What in the papers could lead them to it? For guidance meant to cover all material assumptions, try varying one or several together while keeping what the directors have in hand. Could a reason offered for the decision fail even though everything the directors could verify still held? Show how the guidance would lead them to each such gap in time to raise it. If it covers only some of the questions, state which. To establish what newcomers actually did, look first at their work. Where the matter turns on a missing observation, follow that contribution in the work (§4.2). Did the exception reach someone able to respond (CGOV.9 §4.4)? Did the eligible director take part in the deliberation? Check the conditions the procedure set for participation, including communication after an amendment (CGOV.16 §5.2). For a claim about the whole course of a matter, link the contributions to that matter. If an authenticated outcome already settles the commission, stop at that outcome.

Distinguish performance with assistance from unaided performance when that difference matters. Assistance can remain part of the intended arrangement. A useful distributed practice does not require every participant to perform every specialist operation.

Return a remaining failure to its cause or required contribution. A plan or completed teaching event is an earlier result than receiving use. Receiving use is in turn narrower than demonstrated persistence or improved corporate outcomes.

#### CGOV.17:4.6 - Retain the means of use and reconsider them when needed

Keep the explanation, examples, access and capable help that later participants need. Use permitted material and protect information whose disclosure is restricted. A sanitized case may teach a reasoning operation while real work still requires authorized access to the company-specific information.

Provide a practical route for the next succession, changed question or failed use to expose a new gap. Retain useful alternatives where conditions differ. A candidate method can deserve preservation for later exploration without being introduced into a live corporate decision.

End the current work when its account, continuation decision or assigned implementation is supplied. Use C.36 for any later claim about transmission, retention, loss or cultural consequences beyond the observed scope.

### CGOV.17:5 - Archetypal Grounding

#### CGOV.17:5.1 - Retain judgement across board succession

This is a constructed case. CairnCo appoints three new directors. Its rules require directors to take part in deliberation and the board's investment decisions. They may obtain specialist analysis, and the chair may arrange induction and preparation support under existing powers. All directors have access to the relevant papers.

The board's guide instructs readers to identify assumptions that could change an investment judgement. An outgoing director usually did this aloud. New directors can repeat the instruction but, in an induction case, do not connect a proposed facility's first deliveries with the expiry of the customer's current contract.

The chair starts with the sales used to justify the investment. Matching the planned deliveries to the dates the contract covers, the chair marks the first delivery after expiry. The chair checks which sales depend on renewal and which have other support. Could losing the sales that depend on renewal change the decision? Could other orders replace them in time? The directors see how the chair finds the assumption and asks the analyst to estimate its effect. They try that reasoning on a different proposal with the analyst available for calculations.

In the next board matter, the directors identify that the forecast relies on renewal of an unconfirmed customer contract. They ask for the consequence of non-renewal and use the analyst's answer in deliberation. The board makes its decision under the existing procedure.

Within this constructed case, the receiving use shows the operation being performed with specialist assistance. The board retains the explanation, an authorized route to the analyst and a way to revisit the operation during later induction. Longer persistence and commercial benefit remain separate questions. The directors could have divided the work of spotting the assumption, choosing what to ask and using the answer. To attribute the complete operation to a particular director, recover that director’s contribution.

If the directors instead understood the operation but received the contract information too late, the suitable repair would concern information provision. Repeating the demonstration would leave that failure unresolved.

#### CGOV.17:5.2 - Distinguish distributed guidance from shared practice

In this constructed case, a professional association distributes a revised procedure for reporting control exceptions. Eight companies download it. The association has permission to examine two companies' uses; confidentiality prevents observation in the others.

In the first company, an exception reaches the audit committee through an existing authorized channel and changes the requested follow-up. In the second, the supplied rules require this type of exception to reach the audit committee. Staff complete the form but send it only to the executive whose activity is questioned. An independent reporting channel is already authorized but staff cannot access it.

In the second company the deadline for the committee to receive this exception has passed. Restore access, send the overdue exception and handle the missed deadline under the company’s rules. Restoring the channel lets staff use it for future reports. Sending this one now cannot establish timely receipt in the past.

The downloads establish distribution to eight companies. The first case establishes use of an existing reporting route. Tracing the choice to the revised procedure would establish that a company had taken up an operation from it. The second company completed the form and failed to forward the exception as required. That missed deadline refutes the claim that every required exception in all eight companies reached its committee on time. Each company might still have forwarded at least one other exception successfully. The two observations leave the other six companies’ conduct open. A company seeking local adoption applies its own governing conditions.

### CGOV.17:6 - Bias-Annotation

Visible documents and training attendance are easier to observe than everyday judgement. Observations may also favour participants willing or permitted to report. Preserve the scope of what is known.

Continuity can protect valuable practice or exclusionary habits. Compare whose contribution is retained or suppressed and how that affects the corporation and applicable rights. Do not equate popularity inside a dominant group with adequacy for the corporate work.

### CGOV.17:7 - Conformance Checklist

- The practice, participants, receiving work and relevant period are identified.
- Does the account establish the team result, the connection between its component operations, or a participant’s own choice, according to the commission?
- When a repair is required, does it address the gap in the operation or its conditions?
- Responsibility, decision power, information access and confidentiality remain respected under their applicable basis.
- For an undertaking to provide learning, support or change, establish which result it requires and whether that result was obtained.
- Any claim of persistence or improved consequences stays within its observations.

### CGOV.17:8 - Common Anti-Patterns and How to Avoid Them

| Failure in the situation | Repair |
| --- | --- |
| Training attendance is used as evidence that directors can use the method. | Examine the operation in the receiving work when that claim matters. |
| A capability problem is assumed while the necessary information is inaccessible. | Check which matters are at risk, went unheard or were decided without that information. Who can provide timely access or supply the information another permitted way (§4.5)? |
| A specialist's competent analysis is treated as the director's required judgement. | Preserve the supplied analysis and the director's separate participation. |
| A code revision is reported as adoption across the profession. | Distinguish publication, distribution and the uses observed. |
| Every continuity problem starts a whole-company culture programme. | Find where the practice broke down. Identify the matters already affected. Where you are responsible for restoring the practice, use a sufficient local remedy within your powers if one is available (§§4.3–5). |

### CGOV.17:9 - Consequences

A corporation can retain ways of governing through changes of participants without relying on unexplained habit. The method also makes room for replacing a practice whose conditions or consequences no longer fit.

Learning, support and observation consume resources, and confidential work can limit the available evidence. The method permits a useful bounded continuation while keeping stronger claims open. It can also reveal that the needed change concerns access or authority rather than capability.

### CGOV.17:10 - Architectural Rationale

Governance culture involves both the availability of methods and their use under corporate relations. A stored procedure can preserve an operation's description while losing the capability or permission needed to perform it. Conversely, a change in access can restore performance without changing the method.

C.36 supplies the cultural-relation distinctions; C.36.RP supplies the general recovery of shared ways of working. Corporate application must also preserve the difference between specialist support, the participant's own judgement and the collective act, together with the governing rights and information conditions. Those relations determine where a repair belongs.

CGOV.15 maintains method choices and their applicability. This method concerns how those choices become and remain usable among participants. Observed use can return to that comparison when it exposes a limitation or useful variation.

### CGOV.17:11 - SoTA-Echoing

The [FRC Corporate Governance Code Guidance](https://www.frc.org.uk/library/standards-codes-policy/corporate-governance/corporate-governance-code-guidance/), especially paragraphs 19–24, 170–180 and 232–236, connects governance practice with behaviour, development, actual discussion and conditions for challenge. Use those questions within the scope of the guidance. Attributing a cultural or commercial effect to a recommendation requires evidence of that effect and of the role the recommendation played in producing it.

C.36 distinguishes transmission, receiving use, selection, retention and loss; C.36.RP sustains obtainable methods through suitable learning, access and distributed contributions. C.11.DUA keeps further inquiry proportional to the receiving decision.

Reconsider the arrangement when succession, changed information conditions, new methods or observed failures change what participants can obtain and use. A dated code or source revision can prompt that question when its content matters.

### CGOV.17:12 - Relations

CGOV.1–CGOV.3 and CGOV.8 supply unresolved corporate basis, powers and information conditions. CGOV.6 and CGOV.7 address a relevant conflict or eligibility problem. CGOV.16 helps recover the constituent contributions needed for the corporate work.

CGOV.15 supplies a method or comparison when alternatives are needed; observations from receiving use can revise its applicability. Use CGOV.14 for a required change to the arrangement and CGOV.11 for a required corporate decision.

Use C.36 and C.36.RP for the cultural and continuity work, and the relevant capability-development and explanation methods for acquisition. CGOV.13 can follow a corporate undertaking to provide the selected continuation.

### CGOV.17:End
