# Organization Change Engineering Principles Framework

**DocID:** `OCE` within **FPF Library**.

> A domain pattern language for changing an organization's contributions, working relations, and capability while its work continues.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Version:** 12 October 2026
- **Status:** Eternal alpha: a published working framework, already used in analyses and worked applications, while continuing to evolve.
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for original framework content; third-party material retains its own terms.
- **Publication:** [FPF Library repository](https://github.com/ailev/FPF)

Begin with the organization-change question about the organization’s work, such as the contribution to make, a relation to establish or revise, a work arrangement to compare, or a capability to realize.

Search the Table of Contents by a familiar term or working question to find the relevant PatternID. Use that pattern's Problem frame, Solution, worked cases, and checklist for the question about your organization. Use a sufficient result directly and follow another pattern when its contribution is needed.

The Readme offers selected practical entries. The Architectural Reference explains recurring distinctions, and the cross-pattern applications show how several contributions can be used together. The complete Table of Contents also serves questions outside those examples. For references to this version, use the [Citation](#citation).


# Table of Contents

Search the Keywords & Search Queries column for a difficulty, subject, or result you recognize. Each row links to the full pattern. Use the index for questions beyond the examples in the Readme.

`OCE.*` is this framework's PatternID namespace. Numbers are stable addresses. The Parts group the patterns for reading. Choose their order in practice from the results your work needs.

## Public units

| Unit | Reader use |
| :--- | :--- |
| [Organization Change Engineering Principles Framework Readme](#organization-change-engineering-principles-framework-readme) | Follow connected methods through arrangement design, consequences, coordinated changes and continuing practice. |
| [Citation](#citation) | Cite the framework or one pattern with its author, title, release date, and publication address. |
| [Organization Change Engineering Principles Framework Architectural Reference](#organization-change-engineering-principles-framework-architectural-reference) | Distinguish actual arrangements from proposed ones and choose the structures relevant to the decision. |
| [OCE.Reference:1](#ocereference1---from-a-bounded-change-to-continuing-organization-development) | From a bounded change to continuing organization development |
| [OCE.Reference:2](#ocereference2---actual-formal-and-possible-claims-remain-distinct) | Actual, formal, and possible claims remain distinct |
| [OCE.Reference:3](#ocereference3---several-structures-and-several-views-can-coexist) | Several structures and several views can coexist |
| [OCE.Reference:4](#ocereference4---pattern-relations-do-not-prescribe-a-lifecycle) | Pattern relations do not prescribe a lifecycle |
| [OCE.Reference:5](#ocereference5---how-the-contributions-connect) | How the contributions connect |
| [OCE.Reference:6](#ocereference6---conditions-for-using-the-contributions-together) | Conditions for using the contributions together |
| [OCE.Reference:7](#ocereference7---architectural-rationale) | Architectural Rationale |
| [OCE.Reference:8](#ocereference8---applying-the-language-in-different-settings) | Applying the language in different settings |
| [OCE.Reference:9](#ocereference9---practical-gains-costs-and-limits) | Practical gains, costs and limits |
| [OCE.Reference:10](#ocereference10---questions-before-relying-on-a-combined-result) | Questions before relying on a combined result |
| [OCE.Reference:11](#ocereference11---intended-use-and-ordinary-non-use) | Intended use and ordinary non-use |
| [OCE.Reference:12](#ocereference12---patternid-and-reader-order) | PatternID and reader order |
| [OCE.Reference:13](#ocereference13---using-the-available-methods) | Using the available Methods |
| [OCE.Reference:14](#ocereference14---pattern-selection-and-result-relations) | Pattern selection and result relations |
| [OCE.Reference:15](#ocereference15---source-use-and-conceptual-synthesis) | Source use and conceptual synthesis |
| [OCE.Reference:15.1](#ocereference151---source-use-and-conceptual-synthesis) | Source use and conceptual synthesis |
| [OCE.Reference:16](#ocereference16---fpf-dependency-and-compatibility) | FPF dependency and compatibility |
| [OCE.Reference:17](#ocereference17---method-development-and-implementation-facilitation-contributions) | Method development and Implementation Facilitation contributions |
| [OCE.Reference:18](#ocereference18---sibling-domain-returns) | Sibling-domain returns |
| [OCE.Reference:19](#ocereference19---representative-case-coverage) | Representative case coverage |
| [OCE.Reference:20](#ocereference20---publication-boundary) | Publication boundary |
| [OCE.Sources:1](#ocesources1---product-series-constitution-and-edition-continuity) | Product-series constitution and edition continuity |
| [OCE.Application - Cross-Pattern Application](#cross-pattern-application) | Trace what an organization needs to provide through design, assignment, use and revision. See how to tell whether practitioners still use the method when the setting changes. |
| [Organization Change Engineering Principles Framework Sources and Edition Notes](#organization-change-engineering-principles-framework-sources-and-edition-notes) | Find scope limits, edition and series identity, dependencies, source use, related practices, and refresh conditions. |

**Part I - Frame the Change and Compare Organization Concepts**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [OCE.1 - Identify the Changed Organization and Intended Contribution](#oce1---identify-the-changed-organization-and-intended-contribution) | Stable | *Keywords:* change focus, organization boundary, enterprise, internal enterprise, extended enterprise, shared service, product use. *Question:* Which organization are we creating or changing, and which contributions and obligations should guide its design? | FPF A.1.SCR, A.1.CSD, A.15.6 |
| 2 | [OCE.2 - Recover Current Organization Work and Arrangement](#oce2---recover-current-organization-work-and-arrangement) | Stable | *Keywords:* current organization, actual Work, formal and informal arrangements. *Question:* How does the organization get work done, and which relations support or obstruct it? | OCE.1; FPF A.22, A.2.1, A.13, A.15.1 |
| 3 | [OCE.3 - Generate and Compare Organization Concepts](#oce3---generate-and-compare-organization-concepts) | Stable | *Keywords:* organization concepts, new service, professional roles, alternatives, coordination, independent decisions, economic mandate, initiative. *Questions:* Which roles does a new service need? Which ways of organizing them are worth comparing? What authority, preparation and support let participants make independent decisions whose contributions remain usable together? | OCE.1, OCE.2; FPF A.22, C.17, conditional C.18, C.11 |

**Part II - Design Organization Relations and Work Arrangements**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 4 | [OCE.4 - Design an Organization's Contribution Architecture](#oce4---design-an-organizations-contribution-architecture) | Stable | *Keywords:* contribution architecture, specialization, organizational units, boundary crossings. *Questions:* Which units, if any, should we form? How should contributions be distributed and connected across specialization boundaries? | OCE.1-OCE.3; FPF A.22, C.30, C.32.PAD |
| 5 | [OCE.5 - Define Organization Positions](#oce5---define-organization-positions) | Stable | *Keywords:* institutional position, vacancy, continuity. *Question:* Is a stable organization position needed, and what establishes its identity? | OCE.1; conditional OCE.4; FPF A.2.1, A.6.REL |
| 6 | [OCE.6 - Establish Holder Assignments and Enabling Relations for Organization Change](#oce6---establish-holder-assignments-and-enabling-relations-for-organization-change) | Stable | *Keywords:* assignment, holder, authority, access, responsibility. *Question:* Who is assigned to contribute, with what authority and access, and which enabling relations are missing? | OCE.4; conditional OCE.5; FPF A.2.1, A.2.2, A.6.REL |
| 7 | [OCE.7 - Coordinate Product-or-Service and Organization Architecture Decisions](#oce7---coordinate-product-or-service-and-organization-architecture-decisions) | Stable | *Keywords:* product and organization architecture, Conway, alignment, mismatch. *Question:* Which designs might the division of work exclude? What should the owners change together or deliberately keep different? | OCE.3, OCE.4; FPF C.30, C.32.CONWAY, C.32.PAD |
| 8 | [OCE.8 - Compare Human, AI, Robotic, and Provider Arrangements for the Same Organizational Work Result](#oce8---compare-human-ai-robotic-and-provider-arrangements-for-the-same-organizational-work-result) | Stable | *Keywords:* train, hire, provider, AI, robot, hybrid, whole work arrangement. *Question:* Which complete arrangement enables participants to obtain the same bounded result? | OCE.1-OCE.3; FPF A.15.8, A.2.2, E.23.CDI, C.38, C.11 |

**Part III - Realize Change While Work Continues**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 9 | [OCE.9 - Realize a Bounded Organization-Capability Increment](#oce9---realize-a-bounded-organization-capability-increment) | Stable | *Keywords:* capability increment, representative work, integration, exception return. *Question:* How can the organization obtain the selected contribution beyond an isolated demonstration? | decision from OCE.4 or OCE.8; OCE.6; qualified integration, learning and service results |
| 10 | [OCE.10 - Choose a Response to Participation or Working Culture Difficulties in the Target Organization](#oce10---choose-a-response-to-participation-or-working-culture-difficulties-in-the-target-organization) | Stable | *Keywords:* participation, resistance, working culture, intervention. *Question:* Why is a needed contribution not occurring, and what response is warranted by the available evidence? | OCE.6; applicable results from HCD.1, HCD.3 and HCD.4, or direct professional results; C.36; conditional C.28 |
| 11 | [OCE.11 - Coordinate Organization-Change Work with Continuing Service](#oce11---coordinate-organization-change-work-with-continuing-service) | Stable | *Keywords:* continuing service, capacity, dual operation, recovery, hand-back. *Question:* How can change work overlap with service without breaching its protected conditions? | C.32.MWA.PP; applicable OPS admission, resource and service results; OPS.11.1, OPS.19, OCE.8 and OCE.16 as needed; direct protection results |
| 12 | [OCE.18 - Arrange Capability Development and Receiving Work in an Organizational Transition](#oce18---arrange-capability-development-and-receiving-work-in-an-organizational-transition) | Stable | *Keywords:* receiving work, career transition, qualified preparation, shared obligations, later use, appointment. *Questions:* How can someone prepare for a new role and get a chance to do the work while we keep existing commitments? Can a colleague get ready to take over without giving away the answer (§4.2)? | HCD capability-development and support Methods; OCE.6, OCE.9 and OCE.11; Leadership for a missing leadership contribution |

**Part IV - Observe Consequences and Revise the Organization**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 13 | [OCE.13 - Observe and Compare Organization-Change Consequences](#oce13---observe-and-compare-organization-change-consequences) | Stable | *Keywords:* consequences, observation, comparison, gains, losses, causal limits. *Question:* What changed, for whom and on what evidence? If an organization decision is needed, which comparison can inform it? | Qualified observation and measurement results; FPF C.16, A.10; C.28 when causal reliance is needed |
| 14 | [OCE.14 - Decide Whether and How to Revise the Organization from Qualified Results](#oce14---decide-whether-and-how-to-revise-the-organization-from-qualified-results) | Stable | *Keywords:* organization revision, retention, repair, reversal, authority. *Question:* Should the challenged organization relation be retained or changed, and under whose authority? | OCE.13 or a current direct result; actual authority; FPF C.11; OCE.3–OCE.11, OCE.16 and OCE.18 as needed; LDR.1 |

**Part V - Sustain Methods, Cross-Change Coordination, and OCE Practice**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 15 | [OCE.15 - Choose, Develop, or Refresh Organization-Change Methods](#oce15---choose-develop-or-refresh-organization-change-methods) | Stable | *Keywords:* Method repertoire, candidate Method, local adaptation, refresh. *Question:* Which existing Method or source contribution serves this use, and what repertoire repair or candidate construction is needed? | Method Engineering C.39.MF, C.39.RP, C.39.RQ, A.3.1.DR, A.3.1.QM, C.32.MWA.PP, B.1.5.CM, A.3.2.DE, C.37.MP, A.15.8.MS, A.3.1.WT, A.3.1.CC, A.3.1.FT, C.11.MV and A.3.1.MV; Implementation Facilitation A.3.1.MI, as applicable; FPF A.3.1, A.10 |
| 16 | [OCE.16 - Reconcile Simultaneous Organization-Change Work](#oce16---reconcile-simultaneous-organization-change-work) | Stable | *Keywords:* simultaneous changes, dependency, support retirement, direct return. *Questions:* Does another separately managed change still need the condition we propose to alter? Which changes must go together, and what could each owner still decide separately? | C.32.MWA.PP; applicable OCE, OPS.1-OPS.7, A.15, C.32.MWA, and direct domain results |
| 17 | [OCE.17 - Continue and Renew Organization-Change Engineering Practice](#oce17---continue-and-renew-organization-change-engineering-practice) | Stable | *Keywords:* OCE practice, practitioner population, continuation, renewal. *Question:* Which practices continue across practitioners, and what makes them easier or harder to use? | FPF C.36; actual OCE cases; OCE.15/Method Engineering for Method repair; applicable HCD and direct conditions |

# Organization Change Engineering Principles Framework Readme

## Practical entries

Organization Change Engineering connects a proposed contribution with the relations that let an organization obtain it. A design states who should supply what to whom. Follow the proposed work through the assignments, access and authority available at each step. A missing permission can rule out a route before anyone tries it. Use evidence from representative work to establish what the organization has achieved and on whose support it depended (OCE.9). Participants can use the observed consequences to assess the arrangement and, where warranted and authorized, change a particular relation.

These are selected examples of the language at work. Enter where you have adequate inputs, and stop when the result answers your question. The [Table of Contents](#table-of-contents) gives direct access to the methods; the [Architectural Reference](#organization-change-engineering-principles-framework-architectural-reference) explains their boundaries and shared conditions. If a collaborator can contribute, commission work it can perform with its actual access and mandate. Checking an allocation against the service commitments can yield the comparison a decision requires. Giving a selected allocation effect requires the party entitled to assign the work. An explanation in the participants’ terms may itself be the commissioned result.

The cases are constructed illustrations. Their authority, service, learning and protection results are supplied premises, not evidence about actual organizations. For an actual organization, use applicable professional evidence and effective decisions. If a missing result or decision matters to the proposed work, seek it from the qualified source or decision holder, or state the condition on which the work would depend.

### OCE-CREATOR - Develop an organization for the products it must support

- **Situation:** A new unit, shared service or outsourced reorganization is proposed, but its structure and budget are clearer than the products and uses it must support.
- **Question:** What must this organization be able to provide, who can make the necessary decisions, and what finite result can its change project accept?
- **First useful result or blocker:** A bounded organization-change focus with the relevant product uses, obligations, capability and local acceptance; or the specific product, authority or evidence question still open.
- **Start with:** [OCE.1:4.1.1](#oce1411---derive-the-organization-change-focus-from-product-use) for that focus. If the service does not yet exist, [find the roles each way of providing it would require](https://fpf.tools/OCE.3:4.1.1). Use [OCE.3:4.1.1.2](#oce34112---make-an-economic-mandate-work-through-actual-authority) when economic authority changes the arrangement. The [shared-laboratory case](#oce354---keep-two-product-lines-in-a-shared-laboratory-decision) shows a resource conflict resolved without erasing either product. If the unit could deliver the current design but nobody can propose a different one, try [OCE.7 §4.0](https://fpf.tools/OCE.7:4.0) before fixing the division of work.
- **Stop or return:** Reuse an adequate existing focus. A routine capacity decision can finish in Operations; enter organization design only when a changed arrangement is needed. When a new contractor or contract supplies the same organizational work, trace what users must still be able to do with each product and keep the commitments that depend on that use.

### OCE-PUMPWORKS - Compare weekly AI-inspection work arrangements while service continues

- **Situation:** PumpWorks produces an inspection package with supporting evidence quarterly and needs the same bounded package weekly. Staffing, platform and provider proposals do not yet describe complete ways of obtaining it.
- **Question:** Which whole arrangement can produce the weekly contribution, and what is still needed before a trial or continuing use can rely on it?
- **First useful result or blocker:** A comparison of complete alternatives for the same result, with a decision or probe recommendation at its supported scope and the authority, access, support or protection still needed.
- **Start with:** [OCE.8 - Compare Human, AI, Robotic, and Provider Arrangements for the Same Organizational Work Result](#oce8---compare-human-ai-robotic-and-provider-arrangements-for-the-same-organizational-work-result), using the current organization, contribution and relation accounts. Reopen those inputs only where the comparison exposes a gap.
- **Stop or return:** Keep the initial recommendation, a later trial authorization and an observed capability result distinct. A changed support or service condition returns to the action and decision that rely on it.

1. **Define the contribution the organization needs.** In the [PumpWorks application](#oceapplication1---app-oce-01---pumpworks-weekly-ai-inspection-releases), [OCE.1 - Identify the Changed Organization and Intended Contribution](#oce1---identify-the-changed-organization-and-intended-contribution) bounds the engineering organization and its intended contribution. [OCE.2 - Recover Current Organization Work and Arrangement](#oce2---recover-current-organization-work-and-arrangement) recovers actual evidence supply, receiving decisions, provider support and service commitments. [OCE.3 - Generate and Compare Organization Concepts](#oce3---generate-and-compare-organization-concepts) uses participant knowledge to generate functional repair, changed stream/enabling relations and a provider hybrid.
2. **Make the contributions and their conditions explicit.** [OCE.4 - Design an Organization's Contribution Architecture](#oce4---design-an-organizations-contribution-architecture) specifies Electrical's evidence supply, Integration's source check and the return of unsupported claims. Safety acceptance and release remain separate decisions. [OCE.6 - Establish Holder Assignments and Enabling Relations for Organization Change](#oce6---establish-holder-assignments-and-enabling-relations-for-organization-change) establishes which appointment and access conditions are effective: E27's appointment and rig access obtain in the stated interval, while provider-repository access is decided but not effective. The separate claim of coordination responsibility lacks the rule and participant information needed to establish it. The appointment and rig access support work within that scope. Work needing the provider repository must wait for effective access.
3. **Compare whole ways for the same weekly result.** OCE.8 completes internal-platform, dual-holder and hybrid-trace alternatives around their performers, support, acceptance, burden and recovery. The quarterly baseline is useful comparison evidence but does not meet the weekly target. The comparison leaves a hybrid probe open. Compare what the team could already decide with what each possible finding would let it do in time. Allow for preparation, the trial and the work it would displace. Resolve authority, effective provider access and protection including recovery before a trial. Adoption needs a later decision.
4. **Use later supplied conditions without rewriting the earlier result.** The application's separate hypothetical continuation supplies trial authorization, effective permitted access, qualified learning support and service/recovery conditions. [OCE.9 - Realize a Bounded Organization-Capability Increment](#oce9---realize-a-bounded-organization-capability-increment) can then exercise the contribution through source/version checking, challenge, acceptance and an exception return. At rehearsal E27 returns an unsupported link. The two revision labels are hard to tell apart. Check first whether the available references identify the revision and then whether it supports the claim for this configuration (OCE.9 §§5.1–5.1.1). The display owner clarifies the labels. A qualified learning provider supplies practice, feedback and an uncoached assessment. The probe informs a separate bounded choice of limited hybrid use. Three later episodes, including provider-failure recovery and one without the initiating facilitator, show package preparation for this release family with the stated participants and support during that period. Acceptance still depends on Safety’s response.
5. **Include the whole change burden in continuing service.** [OCE.11 - Coordinate Organization-Change Work with Continuing Service](#oce11---coordinate-organization-change-work-with-continuing-service) uses the supplied forty-hour week: twenty-four hours of service, six of other commitments and four of interruption reserve leave at most six for all change work. While two change hours can still be withdrawn, a six-hour incident uses the reserve and two of those hours, leaving four. Learning, setup, extra review and debrief must fit together; the owners reduce starts, and the displaced probe remains unperformed. A larger incident or lost support reopens the remaining allowance.
6. **Repair the actual participation difficulty.** [OCE.10 - Choose a Response to Participation or Working Culture Difficulties in the Target Organization](#oce10---choose-a-response-to-participation-or-working-culture-difficulties-in-the-target-organization) distinguishes ineffective access from discouragement of early challenge through blame or date-only recognition. Access repair and an authorized challenge-and-response change are different actions. [Obtain and Continue the Leadership Contribution Needed for Joint Work (LDR.1)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/LEADERSHIP-PRINCIPLES-FRAMEWORK.md#ldr1---obtain-and-continue-the-leadership-contribution-needed-for-joint-work) obtains the needed brief, role support, feedback and debrief from capable participants; the manager's allocation of time does not replace a learning provider's assessment. Later peer use can establish local participation. Claims about the wider working culture, continued practice or the cause of a change each need evidence at their stated scope.

If another change proposes retiring an evidence-return channel still needed for challenged packages, use OCE.16 as shown below. Migration completion alone does not end that receiving need. Apply an adequate retention or replacement result in the service arrangement without repeating its comparison.

### OCE-CONSEQUENCES - Keep a useful contribution while repairing the service it disrupts

- **Situation:** The intended contribution improves, but another service deteriorates and the same support holder may be committed in incompatible windows.
- **Question:** What do the observations establish, and if a repair is needed, which relation can the responsible owner change?
- **First useful result or blocker:** A comparison preserving both gain and loss, and its limits. For a requested change, a justified revision under the applicable authority or the relation, protection or authority still missing.
- **Start with:** [OCE.13 - Observe and Compare Organization-Change Consequences](#oce13---observe-and-compare-organization-change-consequences) for the unresolved consequence question. If a revision is being considered and an adequate result already identifies the challenged relation, enter [OCE.14 - Decide Whether and How to Revise the Organization from Qualified Results](#oce14---decide-whether-and-how-to-revise-the-organization-from-qualified-results) directly.
- **Stop or return:** Preserve a descriptive contrast at its supported scope. An authorized allocation change still needs effective assignments, usable support and the relevant receiving observations.

1. **Compare like observations and retain unlike consequences.** In the later, separately constructed PumpWorks episode, matching eligibility and counting rules apply to two eight-week windows. Late evidence returns fall from 8/40 (20%) to 3/40 (7.5%). Late service follow-ups rise from 2/20 (10%) to 6/20 (30%). Reports of extra checking after hours have no comparable earlier report set. OCE.13 retains all three results within the evidence available for each; staffing, incident and product mix still prevent attribution to the hybrid arrangement.
2. **Obtain the fact that changes the revision choice.** Suppose the assignment and work account separately confirms that one support holder is committed in incompatible windows. Qualified service and employment contributions establish protected coverage and feasible substitution. That result supports a bounded repair question without first proving the overall causal effect of the organization design.
3. **Compare the real revision alternatives.** OCE.14 compares the current assignment, a repaired support interval with qualified substitution, and suspension of the affected hybrid contribution with an available manual recovery. Under the supplied service constraint, unchanged double allocation cannot continue. The authorized owner selects support repair and accepts less time for other change work. Independent Safety acceptance and release authority remain unchanged.
4. **Make the decision usable and return its consequences.** After the required allocation and holder-acceptance acts occur, OCE.6 supplies the changed effective relation. OCE.9 establishes the still-missing support integration; OCE.11 protects the overlap and return to service; OCE.13 supplies a further comparison when it can improve the grounds for the requested finding or continuation. If protected coverage is unavailable, the dependent repair stops. The observed contrasts and unaffected contributions remain usable.

The [hospital application](#oceapplication2---app-oce-02---public-hospital-emergency-flow-change) changes the receiving question: shorter waiting among admitted cases can coexist with more severe-case diversion and missing follow-up. Use applicable clinical and measurement results or obtain the missing contribution for the intended patient claim. Use the responsible practitioners’ findings and the applicable rules to tell whether a pause is justified or required before the cause of the overall change is known. Check what the rules or an authorised decision cover and who may act. OCE supplies neither clinical judgement nor that authority.

### OCE-ASSOCIATION - Preserve contribution and authority across membership and service changes

- **Situation:** A distributed association depends on volunteers, employers, publication services and bylaw-governed decisions. A chair's term or another change can remove a condition needed by continuing work.
- **Question:** Which relations remain effective, which contribution can continue, and which direct decision must return to each affected change?
- **First useful result or blocker:** The position and assignment facts needed for the next action, coordinated architecture decisions or a supported cross-change dependency with its direct result still needed.
- **Start with:** OCE.6 for an enabling condition, [OCE.5 - Define Organization Positions](#oce5---define-organization-positions) when position continuity or vacancy matters, or [OCE.16 - Reconcile Simultaneous Organization-Change Work](#oce16---reconcile-simultaneous-organization-change-work) for a condition changed by a separate initiative.
- **Stop or return:** Stop the action whose authority or support has expired; keep unaffected permitted work. For a governance decision, apply an existing ruling that covers the case. If a new ruling is needed, refer the question to the relevant governing body and keep the affected proposal conditional. Each participating organization retains its own decision rights.

1. **Separate a continuing position from its present holder.** In the [association application](#oceapplication3---app-oce-03---distributed-member-governed-standards-association), OCE.5 describes the editorial-chair position already established by the effective bylaw, with its expected contribution and eligibility. If that basis is missing, the description remains a proposal or the position claim remains unresolved. Vacancy or a replacement holder need not create a different position. OCE.6 helps establish which election or appointment, volunteer acceptance, publication access and any required employer permission are effective. Obtain those still needed from the relevant participants. When no continuing position is needed, a direct assignment can suffice.
2. **Coordinate structures without forcing them to match.** [OCE.7 - Coordinate Product-or-Service and Organization Architecture Decisions](#oce7---coordinate-product-or-service-and-organization-architecture-decisions) compares retaining the current arrangements, changing either side and changing both. Each choice can preserve or alter how well the structures fit the work. Ballot rules, repositories, language communities and employer arrangements can justify different structures and timetables. Each responsible owner makes its own decision and states the contribution, accepted burden and condition that reopens it.
3. **Use the arrangement for a bounded receiving result.** With qualified participants, lawful source use, translation and repository support supplied, OCE.9 exercises an amendment packet through submission, challenge and correction. LDR.1 can supply peer facilitation and feedback. The governing body decides whether to adopt the prepared packet under the association’s rules. If the chair's term expires, OCE.11 stops the action needing that officeholder's authority; an OCE.14 reassignment remains a proposal until the body authorized by the current rules decides it.
4. **Follow one consequential dependency between changes.** Suppose a credential change expects authorization from an incoming chair, while the election change expects new credentials before the ballot establishing that chair. Check the bylaws, authority, credential evidence and timing (OCE.16 §4). If each change needs the other completed first and no other source can meet either prerequisite, neither can start. Look for an authorized interim issuer. If the conditions need only hold at the switch, check whether one joint act can meet them. Method Engineering C.32.MWA.PP can compare the relevant order and support arrangements; OCE.4 and OCE.6 supply contribution and enabling-relation results; the association's governance body supplies the bylaw-authority judgement. Return each resulting condition, or the missing result, to both changes. Use a sufficient direct answer to settle the coordination question.

### OCE-PRACTICE-CONTINUATION - Keep useful practice when names, examples and opportunities differ

- **Situation:** Practitioners use different labels for organization mapping; some recover useful relations, some fill charts, and others have no permitted case on which to act.
- **Question:** What is continuing, what needs repair, and what would another practitioner need to produce a usable result?
- **First useful result or blocker:** An account of observed use, a supported repair to its example or conditions for further use, or a specific method, capability, opportunity or access question.
- **Start with:** [OCE.17 - Continue and Renew Organization-Change Engineering Practice](#oce17---continue-and-renew-organization-change-engineering-practice). Establish what opportunities the participants actually had. For a claim about their use of the practice, examine the work in which that use could be observed.
- **Stop or return:** Use adequate current practice and qualified support directly. Arrange an additional clinic or handover when its expected benefit for the receiving work justifies its full burden. Changed terminology, attendance and lack of opportunity do not by themselves establish either learning or loss of the method's useful action.

1. **Recover the action behind the label.** In the [practitioner application](#oceapplication4---app-oce-04---oce-practice-across-a-practitioner-population), eight practitioners work across three organizations. Four observed cases recover actual work, evidence supply and receiving decisions under different titles; two show charts without the needed relation; two lack a suitable permitted case. These establish use on the occasions examined, a gap to examine and a lack of opportunity respectively. For continued use, follow the practice to a later suitable occasion (OCE.17 §4).
2. **Use the sufficient current response.** The group asks whether every department box is present. Consider two cases with the same boxes but different authority to release the evidence for a decision. The same chart passes the check either way. Use the case that traces supply, authority and receiving use to show what the chart leaves open (OCE.17 §5.1). Existing qualified case help can perform the needed critique and example/feedback repair within the group's permission. Use that provision and retain useful variants. Account for preparation, participation and follow-up; do not add a duplicate clinic. Later feedback asks which supplied contribution and receiving decision the practitioner recovered.
3. **Use another method only for its distinct question.** If the OCE method already contains the needed move, repairing its example need not create a variant. [OCE.15 - Choose, Develop, or Refresh Organization-Change Methods](#oce15---choose-develop-or-refresh-organization-change-methods) enters when the reusable method or available repertoire lacks an answer; it returns an account of available methods and remaining gaps, or an OCE candidate requiring the applicable Method Engineering qualification. Use qualified HCD or learning help when distinguishing a human difficulty from conditions of use matters to the finding or the action and that help is needed. Use OCE.10 for participation in the target organization, which is a different question from continuation of OCE practice.
4. **Keep the later observation within its reach.** In the fictional follow-up, one practitioner recovers the contribution and authority in another case; another cannot obtain permitted evidence access. Retain the observed use and return the access gap to its owner. Attributing the result to the intervention or extending a retention claim to the profession requires further evidence for those claims. A later changed case or lost support reopens the particular conclusion it affects.

## Citation

If you use this framework, cite it as below and add the version date shown above:

```text
Levenchuk, Anatoly. Organization Change Engineering Principles Framework.
GitHub repository: https://github.com/ailev/FPF
```

For a particular pattern, add its PatternID and title, for example: Organization Change Engineering Principles Framework, OCE.1 - Identify the Changed Organization and Intended Contribution. Retain the release date, and include a permanent link or stored copy when the exact wording matters.

# Organization Change Engineering Principles Framework Architectural Reference


Use Organization Change Engineering to understand or change how an organization makes an intended contribution, or to assess the consequences of a change. For a question about another management practice, use the practice responsible for it.

Start with the work that relies on the organization. Trace what must reach whom by when or what must remain possible throughout that work. If a duty to respond starts before a call arrives, include the cover that duty requires. Recover how the organization gets work done and the relations that make that possible, including effects on continuing service and other Systems. A chart can help locate a question; inspect the organization and Work it depicts.

The recurring difficulty is that a change proposal can name a desirable organization model while leaving the work of making it useful unspecified. An approved chart can coexist with inaccessible evidence; a capable employee can lack an effective assignment; faster internal work can shift delay to service users. OCE helps practitioners identify the particular relation or capability at issue, establish what is happening and, where a change is needed, compare ways to make the contribution possible. A smaller repair or an explicit missing condition may answer the immediate question.

The language offers related Methods that can be used in different combinations. Its seventeen patterns retain separate entries because an organization concept, an effective assignment, an operating contribution, a consequence comparison and a revised arrangement answer different questions. The [pattern selection and result relations](#ocereference14---pattern-selection-and-result-relations) identify those first results. To recognize a useful entry, start with a concrete difficulty in work; obtain the stronger evidence and authority only for the claim or action that will rely on them.

## OCE.Reference:1 - From a bounded change to continuing organization development

Continuing organization development concerns how an organization can keep making worthwhile contributions as its situation changes. OCE supplies the deliberate change of organization relations and capability within that broader work. Strategy can change the intended direction; Operations can reveal an unworkable commitment; human learning can supply a needed capability; product or platform engineering can change what support is possible. Each contribution retains its own result and professional basis.

A project is a temporary body of work with a beginning and a completion or termination condition. The organization performs projects and continuing operational work; it can outlast both a change project and a particular product. Actual performances are Work, while intended future work remains in plans. A bounded increment can therefore lead to further development without turning into one indefinitely continuing project. In the [PumpWorks application](#oceapplication1---app-oce-01---pumpworks-weekly-ai-inspection-releases), weekly evidence work becomes possible under additional conditions. Later observations show fewer late evidence returns alongside more late service follow-ups. The next change concerns a support assignment and its work interval. The organization can retain the useful contribution while repairing that relation, then observe what follows. A revisable programme can connect such efforts through commitments and dependencies.

Keep the subject of development explicit:

| Subject and practical question | Needed result and connection |
| --- | --- |
| A person must perform a contribution under stated conditions. | Human Capability Development supplies the human demand, diagnosis, intervention, assessment or later-use evidence actually needed. OCE can change assignment, access, support and work opportunity around that person. Their development and the organization's ability to obtain a joint contribution remain separate claims. |
| An organization must obtain a contribution through several participants and supports. | OCE.9 first uses a sufficient current realization result; where the organizational claim remains unsupported, it establishes and exercises the missing relations in representative work, including exception and recovery paths. Individual demonstrations are inputs; the receiving claim concerns what the organization can obtain under its actual conditions. |
| Participants in the changed organization repeatedly avoid or distort a needed contribution. | OCE.10 examines the cause in concrete episodes and changes a supported participation or working-culture condition. Access, workload, authority, learning and recognition can require different interventions. |
| OCE practitioners must continue a useful way of doing organization-change work across cases. | OCE.17 examines how the operative Method is encountered, criticized, selected, enacted, retained or lost. OCE.15 and Method Engineering receive a Method defect; HCD receives a human-development question. A source collection or workshop can support continuation, but later practice supplies its evidence. |

Use these distinctions to connect development contributions: later work can expose a learning need, improved support can make existing capability usable, and criticism of an OCE case can improve the Method. Pass a result to another practice when it helps answer that practice’s question or supports its work.

Creating or changing an organization concerns a creator with its own functions, architecture, means, constraints and acceptance. Start from the product and the use the creator must support. The product has the system-of-interest (SoI) role in a particular extended enterprise when participating organizations have agreed to create, change, sustain in use or retire it. Recover the objectives and commitments accepted by the agents acting for those organizations. If the joint organization is proposed or remains unknown, the established product use and the creator's own obligations can still guide the local work. OCE.1:4.1.1 develops that focus, including several products and a supplier's bounded contribution; OCE.3 compares arrangements; OCE.9 helps establish what the organization can deliver. The party responsible for acceptance applies the agreed criteria. An organization-change project can finish before the future product is used. Its completion establishes the agreed contribution and limits, while product acceptance and later use retain their own grounds.

Which work calls for a new unit? Start with [the practices that would make the service possible](https://fpf.tools/OCE.3:4.1.1). One service may depend on several units. One unit may support several practices. [Compare ways of dividing the work](https://fpf.tools/OCE.4:4.1) before deciding what to establish. OCE.1:0.2 distinguishes organization, organizational unit, enterprise, internal enterprise and extended enterprise. Use the distinction when it changes a decision about an offering, commitment, resource or consequence. OCE.3:4.1.1.2 develops the corresponding mandate through the actual holders of authority. A unit can have discretion over the way it provides a service without the economic mandate of an internal enterprise.

## OCE.Reference:2 - Actual, formal, and possible claims remain distinct

Sources differ in what they can establish. Use a chart, policy, position description, process map, interview, Work trace or service record for the bounded claim it supports. Check whether the asserted organization relation actually holds in the relevant situation and time window.

An organization concept describes possible relations; choosing it does not establish them. A WorkPlan describes intended change Work. Support claims about performed Work, changed relations, organization capability, participation, adoption, implementation outcomes, organization results, retention and culture with the evidence each claim needs.

## OCE.Reference:3 - Several structures and several views can coexist

For a named relation, check what it connects and on what terms. To choose a structure, ask who needs what from whom. In current work, [trace what each participant supplies and uses](https://fpf.tools/OCE.2:4.1). For a new service, [derive the contributions from the intended effect](https://fpf.tools/OCE.3:4.1.1). In a proposed arrangement, [work back from what the recipient must be able to do](https://fpf.tools/OCE.4:4.0). Try following one proposed change through the work. For example, move a review to a different shift. Check whether the reviewer can still obtain the evidence and has authority to act when needed. This reveals dependencies that have to work together. Relevant structures include contributions, Work, assignments, authority, resource access, information use, material transfer, service provision, coordination, capability, providers and culture. They can organize the same work differently. If you use a graph, let the question determine its nodes and what each edge means. To trace a supply path, for instance, draw an arrow from each supplier to its recipient for the contribution at issue. Follow the arrows back from the use. Before relying on the path, check that each successive supplier could use what the preceding one supplied in the same case and still deliver in time (§6).

Project, process, and case views can expose different claims about the same Work. A project viewpoint foregrounds commitments, allocations, and decision slots; a process viewpoint recurring contributions and controls; a case viewpoint changing evidence, exceptions, and next decisions.

**Constituent actions in ongoing work.** During a rehearsal of a proposed work arrangement, eliciting a handoff from one participant can be part of testing the new coordination Method, within the team's ongoing adoption work. If colleagues must notice an exception themselves, check what the rehearsal instructions and visible preparations already reveal (OCE.18 §4.2). Naming the exception in advance leaves the response to assess. To credit independent detection, look for evidence that they noticed it before any such help (OCE.9 §5.1). Participants can know their individual tasks yet lack the intermediate coordination that makes the arrangement work. Make the needed practice and available support explicit before extending the change. FPF B.1.5.EW recovers the constituent connection; successful performance in this rehearsal remains distinct from sustained organizational capability.

[Connect contributions, concerns and consequences across a whole project (Engineering.Reference:6)](../Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference6---connect-contributions-concerns-and-consequences-across-a-whole-project) develops the connection from engineering an offering to changing the organization that supplies its professional work. The module-and-laboratory case joins contribution design, positions, assignments, authority, capability and provision, then exercises the arrangement and returns changed conditions to the responsible practice.

## OCE.Reference:4 - Pattern relations do not prescribe a lifecycle

`OCE.1 → OCE.2 → OCE.3` shows the result dependencies when the change focus, current-organization account and concept alternatives must all be developed. It is not a calendar sequence. A current account can be repaired while a repertoire is refreshed; a known concept can enter downstream design without repeating every earlier result; changed evidence reopens only defeated claims.

Use a pattern or combination that can answer the question or supply the missing basis for a decision. Follow a prescribed sequence when the selected Method requires it. The PumpWorks application is a worked example, the Table of Contents gives reading order, and a return to another practice asks for a needed specialist result.

## OCE.Reference:5 - How the contributions connect

The patterns connect organization design and realization with consequence comparison, revision, Method development and continuation of OCE practice. The [Table of Contents](#table-of-contents) identifies the specific question addressed by each pattern.

Use OCE.13 to compare the consequences relevant to the question. A claim about what caused a change needs evidence for that attribution. If a revision is under consideration, use OCE.14 to decide which relations to retain or change within the decision-maker’s authority and identify any work that remains. OCE.9–OCE.11 retain the local observation, correction and continuation tests used in realization, participation and service work. OCE.18 connects capability preparation with actual receiving work in an organizational transition. LDR.1 supplies the leadership contribution when that is the missing result.

Use `OCE.10` for a participation or adoption gap in the target organization's working culture, with `LDR.1` for leadership contributions and `C.36` for culture mechanics. Use OCE.17 to follow how OCE Methods are encountered, criticized, selected, enacted, retained or lost among practitioners. Distinguish that practice from its description and carrier, and identify the actual uses within the practitioner population. Treating that population as one System or capability holder requires a separate basis.

Continuing organization development can combine these contributions with Strategy, Operations, Administration, human learning, research and product engineering. A comparison can remain useful when a proposed revision cannot proceed. An authorized revision still needs realization and later observation.

## OCE.Reference:6 - Conditions for using the contributions together

A combination must fit the actual organization and interval in which its results are needed. Preparing participants, practising, installing support, running old and new arrangements together, reviewing exceptions, observing consequences and recovering service can all consume the same person's time or depend on the same provider. Individually plausible contributions can therefore be unavailable together. Establish whether the selected contributions fit together, including capability, access, authority and protection conditions that hours alone cannot express. Use the applicable schedules, commitments and service evidence. If availability or support is uncertain, could the parties still meet the terms? What can they commit now, and who could recognise and cover a shortfall in time? Check the proposed response across the combinations the participants must still allow for. Seek missing evidence or commitments where the answer turns on them, or keep the arrangement conditional. Use OCE.11 for the overlap with continuing service and the service owner’s decision where required.

If continuing service calls for more time, establish how much change work can still be deferred. Allow for work already done, irrevocable commitments and recovery. Check who can free each resource in time and whether the needed support will still be available. If this leaves a shortfall, obtain other coverage or take the conflict to those responsible for the work. OCE.11 §§4.3–4.5 explain the response. In the PumpWorks calculation (OCE.11 §5.1), a six-hour incident uses up the four hours in reserve and cuts the time available for change from six hours to four. The revised plan fits because two hours of change work can still be deferred. The displaced trial remains unperformed.

The same joint question applies to relations as well as resources. A repository change may retire an evidence return while another change still needs it. OCE.16 establishes the dependency between the changes and what the result means for each. In a coordinated transition, the participants who must act on it need the result before their respective decision times. C.32.MWA.PP supplies a needed Method co-use comparison; OCE.8 supplies a whole work-arrangement comparison; Operations and other responsible practices supply the operating and professional decisions. Where the interaction affects continuing service, OCE.11 applies the relevant results to that bounded overlap and hand-back. Once a sufficient result exists, use it within its conditions.

When an interval, support, protection or authority condition changes, reconsider the combinations that depend on it. The change need not invalidate an independent organization account, comparison or retained Method. This permits continued useful work while a defeated branch waits for the result it needs.

## OCE.Reference:7 - Architectural Rationale

OCE is organized around recurring organization-change difficulties and the results that answer them. FPF supplies the shared distinctions for Systems, relations, capability, Work, evidence, Methods, comparison and choice. The OCE contribution is to use them in organization-change work: generate organization concepts, design contribution and position arrangements, establish assignments and enabling relations, realize a contribution while service continues, examine consequences, revise the organization, and continue the practice of doing that work. Using FPF and direct sources alone is sufficient for a question they already answer; the connected OCE language makes the recurring domain work available without reconstructing it each time.

The separation among patterns follows consequential choices in practice:

| Architectural choice | Serious alternative and when it can help | Why the distinction changes OCE use |
| --- | --- | --- |
| Separate contribution design, position identity, effective assignment and realization. | A chart or position description can give a compact view. A direct arrangement can suffice where vacancy and position continuity do not matter. | OCE.4 describes proposed contribution relations. OCE.5 helps identify a continuing position or establish it under the applicable institutional rules. Use OCE.6 to check the assignment and enabling relations or obtain those still needed from their holders. With OCE.9, use adequate existing evidence or test the organization contribution that remains unsupported. A proposed design, appointment and installed tool can be useful before the capability exists. |
| Coordinate organization and product/service architectures through separate decisions. | Similar boundaries can reduce a demonstrated coordination burden. | OCE.7 compares retaining both arrangements, changing the organization, changing the product or service, and changing both. It asks which alternatives the designers could bring to discussion, which changes either side could make first and which choices require an agreement. Shared platforms, scarce capability, independent assurance, regulation and provider relations can justify unlike structures. Each decision still needs its own authority and evidence. |
| Compare complete work arrangements for the same result. | A learning, staffing, provider, platform, automation or robotic proposal can be a useful candidate contribution. | OCE.8 completes each serious option around one result, use, horizon and acceptance basis before comparison. Supporting work, recovery, participant consequences and professional conditions can reverse a component's apparent advantage. A human–AI synergy claim needs comparison with the applicable solo alternatives and representative evidence. |
| Connect realization, participation, service coexistence and work transitions with their direct Leadership supplier. | Competent implementation can already supply a qualified whole result, including participation, support and evaluation. | Use that result where it is sufficient. For a remaining difficulty, OCE.9–OCE.11 and LDR.1 answer different causes and return different first results. A participation gap may need access repair; a service conflict may need a smaller change interval; a leadership contribution may need practice and support. The same word “implementation” does not determine those actions. |
| Keep consequence comparison separate from organization revision. | A local observe-and-correct Method can already close a bounded problem. | OCE.13 can produce a useful comparison when nobody present can authorize a revision. OCE.14 can use a direct service, safety or authority result without a broader observation exercise. Descriptive evidence can answer what changed. Use causal evaluation when the requested conclusion or decision depends on what caused the change. |
| Distinguish Method maintenance, working culture in the target organization and OCE practice across practitioners. | One combined learning or culture account can show their connections. | OCE.15 can repair a Method even when it is popular; OCE.17 can investigate why a sound Method no longer gets used. OCE.10 acts on a target organization's participation and recurrent work. A change in any one can supply evidence to the others without settling their claims. |

A fixed change-stage model is useful when a selected Method actually requires that sequence. The language as a whole instead preserves direct entries, conditional returns and simultaneous work. Its Parts group reading, and its pattern relations explain how one result can support another. Neither relation imposes a complete route on every use.

## OCE.Reference:8 - Applying the language in different settings

The shared questions about contribution, actual work, relations, realization and consequences stay available as the setting narrows. The existing applications show which assumptions must change:

| Setting | What changes in the use | First result that remains useful at the boundary |
| --- | --- | --- |
| Engineering organization with AI and provider support | Same-result comparison must include the actual support, evidence, provider-access and recovery configuration. Safety acceptance and release authority can remain separately held. | PumpWorks first compares arrangements and identifies what a trial would require. Only the later episode's additional authority, access and professional conditions permit its bounded probe. |
| Public hospital with uninterrupted clinical service | Clinical competence, licensure, patient protection, privacy, staffing and case mix qualify the organization-change work. Product-team assumptions need their own justification. | A contribution or arrangement comparison can expose the professional result still missing. Observations about admitted cases do not answer for diverted or unobserved patients. |
| Member-governed standards association | Bylaws, independent employers, voluntary work windows and expiring officeholder authority replace assumptions of one executive and freely allocable staff. | A qualified editorial arrangement or revision proposal remains useful while a binding decision waits for its actual authority. |

These applications use shared Methods with changed conditions; they do not establish transfer of a clinical, engineering or governance result between the settings. The [practitioner-population application](#oceapplication4---app-oce-04---oce-practice-across-a-practitioner-population) changes the subject again: it concerns OCE continuation across practitioners, including observations outside one organization's control. It needs evidence about their actual cases and opportunities, rather than treating the population as one organization or capability holder.

## OCE.Reference:9 - Practical gains, costs and limits

The practical gain is a more precise next change: retain what works, identify the relation that prevents the intended contribution, obtain its missing professional result, or stop an unsupported action. The consequence comparison keeps an observed local improvement visible beside transferred burden. Revision can change the failing relation without discarding the whole arrangement. The cost is work to recover current conditions, involve knowledgeable participants, compare serious alternatives and observe use. Even a small intervention can consume scarce learning, support and recovery time.

The sources and cases bring perspectives with different limits. A sponsor can see formal milestones while workers experience hidden coordination or displaced work. Available records can omit dissenting, departed or peripheral participants and people without permitted evidence access. Consider which experiences or outcomes the available evidence misses. Seek a participant’s account when it could clarify a material gap, and state the uncertainty if it remains. Healthcare implementation research, software service practice and technical-product examples require qualification when used in another setting. The constructed applications illustrate the Methods; they supply no estimate of OCE's comparative effectiveness or enduring organizational improvement.

## OCE.Reference:10 - Questions before relying on a combined result

For the current use, ask:

- Which organization, contribution and relationship does the result concern, and what can its receiver establish or do with it?
- Which claims describe possibilities, effective relations, performed work or demonstrated capability, and what supports the distinction?
- Do the necessary contributions fit together under the actual time, support, authority and protection conditions?
- Which observations include benefits, displaced burden, affected participants and material uncertainty? Does the proposed reliance need stronger evidence?
- Does a finding or action still depend on a result from another practice? If so, which result is needed?
- What changed condition would reopen this conclusion while leaving the other results usable?

Use the selected bodies' checklists for their specific questions. Recognition of an OCE difficulty needs less than assurance of an organization capability, authorized revision or causal effect; the claimed result determines the further evidence.

## OCE.Reference:11 - Intended use and ordinary non-use

Use this framework when an intended contribution requires deliberate change to an organization's relations or capability, or when such a change creates material consequences. Enter OCE.17 when the continuation or renewal of OCE practice among practitioners is the working question. Use one pattern or a small cooperating set.

Do not use it merely because Work occurs inside an organization, a manager makes a routine decision, an operating flow needs coordination, one person needs capability development, or a product requires engineering. Use the practice that owns that question; return a result to OCE when it helps answer the organizational question.

## OCE.Reference:12 - PatternID and reader order

`OCE.*` is the Organization Change Engineering PatternID namespace. Numbers are stable addresses, not steps. The Parts provide reader order. A dependency identifies a result needed for a particular use.

## OCE.Reference:13 - Using the available Methods

This publication contains all seventeen pattern bodies. Start with the evidence, professional results, effective relations and decisions already available for the selected use. If an uncertainty matters, identify what a source could establish. Obtain any evidence owed. Seek more when it can improve the finding or action enough to warrant the burden. If an appointment, access or support is missing in practice, identify who could put it in place. State which finding or action still depends on the missing contribution. For a claim that a planned result was realized, check what happened in practice.

## OCE.Reference:14 - Pattern selection and result relations

| Working question | Start or continue with | First returned result | Main return or continuation |
| --- | --- | --- | --- |
| Which organization are we creating or changing, and which product uses and contributions govern that decision? | `OCE.1` | Bounded organization-change focus, including the relevant obligations and local completion | `OCE.2`, `OCE.3`, or the direct owner of a non-OCE question |
| What Work and relations obtain now? | `OCE.2` | Grounded account of the relevant work and relations, or a specific gap | Use a sufficient account directly. For a new concept use `OCE.3`. Seek missing evidence or an enabling relation from its source or holder. |
| Which roles would the work require? Which materially different organization concepts deserve comparison? | `OCE.3` | Concepts compared for the stated use, with the decision if the recipient commissioned one | `OCE.4`, conditional `OCE.5`, `OCE.7`, or `OCE.8` |
| Which contribution paths and specialization boundaries should guide design? | `OCE.4` | Proposed boundaries and exchanges, the means to detect and correct failures after a transfer, and the authority and conditions to put the design into effect | `OCE.5`, `OCE.7`, `OCE.9` for realization, or the owner of the needed relation |
| Does a stable institutional position need to exist? | `OCE.5` | Position identity and establishment/continuation result, or direct-arrangement return | `OCE.6` or the applicable institutional owner |
| Who is assigned to do what and which permissions, access and support are in place? | `OCE.6` | What is in effect for each participant and action, on what grounds and what is missing | `OCE.9` for realization, `ADM.2`, or the relation owner |
| How should product/service and organization architectures constrain each other? | `OCE.7` | A way to test what the designers can propose, which arrangements to retain or change and how the decisions fit together | product/service owner, `OCE.9` for realization, or continuing Operations |
| Which complete work arrangement can produce the same bounded result? | `OCE.8` | Comparison of arrangements for the required result. A reasoned recommendation can complete an advisory commission. Where a decision or trial is due, identify the actions and authority it requires | Seek the needed capability, assignment, provider, safety, domain or Operations result from those able and entitled to supply it. Use OCE.9 to put missing contributions together and verify them in use. Obtain the necessary authority before dependent trial Work. |
| How can the selected organization contribution become usable? | OCE.9 | Bounded capability increment or exact failed/unrealized condition | OCE.6, OCE.10, OCE.11 or LDR.1; the receiving operation or the owner of the needed result |
| Which response can repair this participation or working-culture gap? | OCE.10 | Supported response and bounded consequences when performed, or an unresolved competing explanation or gap; a response supported across rivals may suffice unless a separate finding or check is due | direct relation/learning owner; OCE.9, OCE.11 or LDR.1 where its result is needed |
| How can change and continuing service coexist? | OCE.11 | Proposed arrangements for continuing service during change, with their limits. For an implementation commission, establish the authorized overlap, actual consequences and any hand-back, deferral or stop | current C.32.MWA.PP, OPS.5–OPS.7, OCE.8 or OCE.16, or the owner of the needed service or protection result |
| How can capability preparation lead to actual receiving work in an organizational transition? | [OCE.18](#oce18---arrange-capability-development-and-receiving-work-in-an-organizational-transition) | A jointly feasible preparation, receiving-work and continuation arrangement, or its precise missing condition | qualified HCD provider, OCE.6, OCE.9 and OCE.11, owner of the work or appointment |
| Which leadership contribution is missing or dependent on one initiator? | [LDR.1](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/LEADERSHIP-PRINCIPLES-FRAMEWORK.md#ldr1---obtain-and-continue-the-leadership-contribution-needed-for-joint-work) | A feasible way for capable participants to supply the missing help, or a specific gap. Establish performance or continuation when that is the question | qualified learning provider, OCE.10 and OCE.11, assignment or authority owner or the direct Method owner |
| What changed, for whom and under which conditions? | OCE.13 | Qualified comparison, including any conflicting results, material uncertainty or competing explanations, or an observation plan where evidence is missing | Return the finding. Use OCE.14, OCE.10 or OCE.11 for a required revision, participation or service decision. Use applicable professional evidence or state the specific gap that limits the comparison. |
| Which organization relation should now be retained, repaired, replaced, reversed, stopped or investigated? | OCE.14 | A comparison, proposal, authority request or authorized decision with its scope, losses and remaining work | OCE.6, OCE.9–OCE.11 and LDR.1, later OCE.13, and OCE.16 when another change depends or is expected to depend on this condition |
| Which organization-change Methods are usable and worth developing? | OCE.15 | Which methods can serve the intended use, what remains missing or a proposed way to supply it, with its grounds and limits | Method Engineering and the exact missing OCE result owner |
| Which other changes depend on this organizational condition, and can they obtain the required result together? | OCE.16 | A qualified question or finding showing what each affected change can rely on and what remains open, returned to the recipient entitled to use it | C.32.MWA.PP, C.32.MWA, the applicable OCE/OPS/A.15 Method, or the specialist responsible for the needed decision or result |
| Which OCE practice continues across practitioners and work settings? | OCE.17 | Scoped continuation account, a retained practice variant, permitted intervention, or specific return, with later observation or a named gap | OCE.15/Method Engineering for a reusable-Method problem; applicable HCD or direct opportunity, authority and evidence owners |

Choose the next pattern from the result needed, not from a presumed lifecycle. OCE.13 and OCE.14 can use a direct result without repeating a wider evaluation; OCE.17 can support retaining useful practice without a new intervention.

## OCE.Reference:15 - Source use and conceptual synthesis


### OCE.Reference:15.1 - Source use and conceptual synthesis

Recover a Method across descriptions, instruments, practitioners and variants while distinguishing it from performed Work and capability. Recover each project, process or case account's direct subject first: a plan, reusable procedure and unresolved authority claim can contribute to the same change without describing the same Work. Several viewpoints can help explain one Work performance when they refer to that same performance. Use only the correspondences needed for assignments, participation or capability development. When choosing or revising a change, distinguish what changed in the work, the organization and the platform, what the participants learned and what the inquiry established.

Each pattern's SoTA-Echoing section relates its working answer to sources, alternatives and limits. OCE.1–OCE.3 compare their focus, reconstruction and concept-generation methods at a bounded common effort and identify the affected body sections. The summaries below highlight contributions that span several decisions or impose a significant reliance boundary.

The organizational distinctions also draw on Anatoly Levenchuk's *Systems Modeling* (2026 guide), in its discussions of system-in-hand and organizational units, and *Systems Management* (2023 guide), in its discussions of management as engineering organizations, entrepreneurship and the firm as a product. They supply the connection between product use and the organization as creator, organization through effective obligations and authority, and separation of product, firm and assets. These source accounts contain differing uses of system-of-interest in engineering and investment discussion. OCE selects the product-side reference for organization engineering while keeping a firm available for economic appraisal. Its enterprise definition retains commercial purpose but permits an internal unit with an actual economic mandate; that extension is the Library's synthesis, not the older source's legal-entity definition. The organization-design sources below inform the comparison of arrangements.

For the early design questions, the [Star Model](https://jaygalbraith.com/wp-content/uploads/2024/03/StarModel.pdf) offers a way to compare the fit among organization policies. OCE.3 adapts its constructive lesson: grouping, information, decisions, participation and support must work together, and compensation for an adverse interaction belongs in the compared candidate. The [current Team Topologies concepts](https://teamtopologies.com/key-concepts) supply a serious conditional team/interaction alternative; their scope is tested against the actual contribution, independent authority and continuing-service conditions. These comparisons do not establish empirical superiority of OCE.

The shared architecture also draws on sources whose contributions span the early design and Method questions. [Albert's organization-structure account](https://doi.org/10.1007/s41469-023-00152-y) distinguishes activity, decision and legal-entity perspectives. OCE.1–OCE.7 retain several selected structures because those perspectives can expose different work and authority claims. The [work-design review by Fraccaroli, Zaniboni and Truxillo](https://doi.org/10.1146/annurev-orgpsych-081722-053704) keeps actual work characteristics and affected-person outcomes in design. The [participatory-prototype study](https://doi.org/10.1016/j.apergo.2023.104012) supports making a proposed arrangement understandable to participants; it does not establish that the arrangement is enacted or effective.

For coordinated architectures, OCE.7 adapts the contingent line developed in [Joseph and Sengul's organization-design review](https://doi.org/10.1177/01492063241271242), the [modularity synthesis by Brusoni and colleagues](https://doi.org/10.1093/icc/dtac054) and the [value-and-mirroring case by Burton and Galvin](https://doi.org/10.1016/j.jbusres.2022.07.023). Organization and product structures can affect one another while their desirable correspondence changes with regulation, value, search and evolution. Conway's historical argument directs attention to designs that a division of work can exclude before the first proposal. Use [OCE.7 §4.0](https://fpf.tools/OCE.7:4.0) to try a change in what the designers can develop together. The practitioner consequence is to compare organization-side change, product/service-side change, joint-change and bounded-mismatch candidates for the same pair and horizon, then use evidence about that pair to choose the next move. Apply the comparison at the scope supported by the case or guideline.

OCE.15 uses the [change-intervention review by Hagl and colleagues](https://doi.org/10.1016/j.hrmr.2023.101000) and the [implementation-framework review by Wang and colleagues](https://doi.org/10.1186/s13012-023-01296-x) to retain different intervention contributions and implementation functions. [Nilsen's 2015 taxonomy](https://doi.org/10.1186/s13012-015-0242-0) supplies a historical distinction among framework functions; [ERIC's 2015 catalogue](https://doi.org/10.1186/s13012-015-0209-1) supplies candidate implementation strategies. The [2025 CFIR User Guide](https://doi.org/10.1186/s13012-025-01450-7) strengthens situation-specific determinant inquiry; a determinant account still leaves the intervention Method to be selected or constructed. [The ten-year review of implementation outcomes](https://doi.org/10.1186/s13012-023-01286-z) also limits inference from adoption or implementation success to later service and organization results. [Implementation Mapping](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2019.00158/full) supplies a serious constructive comparator; its [2025 review](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1603178/full) preserves context, effort and evidence limits. OCE.15:4.1.1–OCE.15:4.1.2 and OCE.15:5 derive the organizational procedure only for the remaining question, using C.39 and current Core Method-development results rather than treating a taxonomy, organization description or successful work result as the way of acting. Source-local concepts and operations retain their different subjects and conditions.

For engagement and continuation, the [ADKAR](https://www.prosci.com/methodology/adkar) and [Kotter](https://www.kotterinc.com/methodology/8-steps/) provider accounts used in this edition offer alternative approaches to engagement and continuation. They contribute targeted support, enabling action and reinforcement; Kotter's account also describes evolution from steps into accelerators. In the OCE case, practitioners still need to establish which organization relations obtain, whose authority applies and what service recovery or capability evidence supports the intended action. Provider descriptions are not independent evidence that one school is more effective.

For OCE.8, Naikar et al. and Waterson et al. contribute distributed sociotechnical and responsibility/recovery questions. Vaccaro et al.'s findings support comparison with the best applicable solo arrangement when synergy matters. NASA and Lagomarsino et al. contribute human/automation/robotic allocation and dynamic-reallocation questions. ISO 6385:2016 contributes ergonomic requirements and ISO 10218-1/-2:2025 industrial-robot safety requirements; check the editions and requirements applicable to the proposed work. The voluntary NIST AI RMF 1.0 contributes third-party, monitoring, incident, recovery, override, and change-management questions; check later revisions before relying on those contributions. Aksin and Masini plus Goth et al. bound shared-service configuration and cost claims. For a local choice, compare whole arrangements and establish who can decide. Claims about provision and actual use need evidence for each. Identify the contribution that must come from a person when the commissioned result, a personal undertaking, or a condition of authority, safety or performance requires it. A participant who owes a firsthand account may use help to prepare it and still has to supply the account.

For OCE.16, Kanitz et al. support inquiry into cross-initiative cognitive, normative, and procedural interference. Skov and Lê help distinguish a claimed inconsistency from established conditions. Rishani et al. distinguish membership, allocation, variety, informational benefit, and burden; Zhang et al. add participant-specific timing pressure. Martinsuo and Ahola challenge one-firm governance assumptions. Fischer et al. compare arrangements that connect selection under dependencies, implementation and feedback from owners. Use an adequate current answer directly. OCE.16:4.1, OCE.16:5 and OCE.16:9–OCE.16:11 explain the priced residual qualification and per-change return, including the sufficient-answer and missed-window exits. Keep source-local subjects and authorities; the comparison is conditional and does not establish empirical OCE effectiveness.

For OCE.9–OCE.11 and LDR.1, Implementation Mapping and its 2025 review support cause-sensitive intervention with explicit limits; the 2025 CFIR guide supports inquiry into determinants, not an implementation procedure. The transfer, LOCI, and TeamSTEPPS sources connect qualified practice, feedback, workplace support, and concrete leadership contributions. The sociotechnical-prototype experiment can help plan an inspection with participants. First trace the proposed exchange. Could each recipient obtain and use the contribution in time (OCE.4 §4.0)? Use participants’ accounts for missing facts about their work or concerns. To establish actual cooperation, look at the work they did. SRE examples help plan bounded exposure and recovery, but their software thresholds and trade-offs do not override the target domain's hard protection conditions. The bodies explain the alternatives, practical moves, and source limits. The constructed OCE cases illustrate those moves rather than establish their empirical effectiveness.

For OCE.17, the [NPT coding manual (2022)](https://doi.org/10.1186/s13012-022-01191-x) and [NPT-derived strategy synthesis (2025)](https://doi.org/10.1186/s13012-025-01444-5) contribute mechanism-sensitive inquiry and intervention candidates. The latter interprets 63 NPT-using health/social-care studies published through 2021, not comparative OCE effectiveness. The [2026 consolidation, version 1](https://doi.org/10.3310/nihropenres.14315.1), with two reviews approved with reservations, strengthens changing-context and burden questions; its findings concern the contexts and burdens it studied. OCE.17 retains competent current inquiry, adaptation and support as a sufficient alternative. Its domain comparison at OCE.17:4.4, OCE.17:5, OCE.17:9 and OCE.17:11 adds only a missing contribution, prices the complete continuations and tests ready-answer and lost-window conditions; it claims no general advantage over that practice.

For OCE.13 and OCE.14, the [MRC update (2021)](https://doi.org/10.1136/bmj.n2061) contributes questions about the decision, context, stakeholders, and uncertainty. The [Magenta Book (May 2026)](https://www.gov.uk/government/publications/the-magenta-book/magenta-book-central-government-guidance-on-evaluation-html), especially §§2.2.1–2.2.2 and §3.4, supports proportionate evidence use and explanatory limits. OCE adapts these contributions from health-intervention research and government evaluation to the design of local comparisons. Use evidence that covers the local conditions. A causal claim needs grounds for attribution, and any design or professional decision belongs with its authorized holder.

Refresh affected patterns or repertoire claims when a governing FPF distinction changes, a relied-on source changes the grounds, scope or action of a practitioner’s use, a case in scope defeats a branch, or use exposes a missing OCE move. A new publication alone does not reopen the framework.

## OCE.Reference:16 - FPF dependency and compatibility

**FPF sources.** This framework uses the **First Principles Framework (FPF) — Core Conceptual Specification** and the patterns named in the OCE bodies. The ordinary links lead to evolving public text; a link alone does not identify the edition underlying a particular claim.

**Recovering a comparison baseline.** Identify the earlier FPF passage and any other host text used by the OCE claim, including the PatternID and edition. Use a preserved copy or recover that edition from the publication history. If the relevant text is still missing, ask the author or source holder for it. Compare those passages with the changed source. If the earlier basis cannot be recovered, the compatibility of that dependency remains unresolved. Other OCE uses can continue on independently established premises.

**Direct uses.** FPF supplies concepts and rules for System recognition, affected-System discovery, direct relations and selected structures, Work and WorkPlans, assignments and performers, capability, evidence, comparison, choice, Method identity and description, several-structure reconciliation, currentness, and culture mechanics. OCE applies these to organization-change situations, domain relations and Methods, participants, authority, consequences, and receiving results.

**Conditions of outside results.** C.32.MWA, A.15.8 and A.15.9 answer different architecture, work-performance and outside-result questions. Use the relevant source's stated applicability, status and claim limits. When OCE.16 identifies a need for one of these contributions, use its result within the established conditions or name what is still missing.

**Compatibility.** A compatible FPF change leaves unaffected OCE results reusable. A changed relied-on kind, relation, Solution, or result form reopens only the consuming pattern and dependency claim.

**Dependency and contribution direction.** This release uses FPF's transdisciplinary concepts and rules. Return a transdisciplinary discovery to FPF and an organization-change-specific move to OCE. Propose a change of placement through the owning framework's decision; keep one authoritative definition of the moved content.

## OCE.Reference:17 - Method development and Implementation Facilitation contributions

The general Method-development contributions are supplied by [Core Method-development patterns (FPF.Reference:16.7)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference167---develop-and-use-methods-with-distinct-claims-and-results). OCE.15 uses C.39.MF for Method focus, C.39.RP for named-use repertoire structure, C.39.RQ for situation criteria, A.3.1.QM for individual qualification, A.3.2.DE for executable explanation from supplied knowledge, C.37.MP for relating different uses of the same Method description or candidate account, A.3.1.WT for trial, A.3.1.FT for fit/transfer, C.11.MV for worth, A.3.1.MV for variants/provenance, while [FPF A.3.1.MI](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mi---introduce-a-method-into-practice-and-decide-what-to-keep-or-change) supplies introduction/observation/revision from FPF Core. FPF C.39 supplies general construction and connection of operations; C.39.RO develops reuse beyond one case. OCE.15 fills the organizational contribution and interaction that the receiving use still needs.

OCE.16 uses C.32.MWA.PP when Methods or candidate accounts can be co-used in materially different ways because of composition, Work order or overlap, allocation, subject/support arrangement, provider access, authority, evidence, burden, description, culture, or another selected structure. C.32.MWA.PP can return a relation-only arrangement while the Methods remain unchanged. OCE.16 establishes the relevant dependencies and, for a shared transition, whether its conditions can hold together. Identify what the comparison implies for each change that depends on it, and make any handoff the commission or standing duties require.

OCE.9 and OCE.10 use A.3.1.MI to obtain a needed Method-introduction result. OCE.9 first checks whether that result already supports the bounded organizational contribution and adds only worthwhile remaining realization; OCE.10 retains its participation question. OCE.11 obtains C.32.MWA.PP's qualified co-use result when its overlap question requires one and applies it without a second comparison. LDR.1 and OCE.15 return a leadership Method-account or repertoire question to the current Method Engineering result that answers it.

OCE.17 returns the actual practice problem, variant, case conditions and continuation evidence through OCE.15 when the reusable Method needs work. Use evidence for the particular variant, intervention or transfer when making a claim about it.

OCE.15 supplies the Method Engineering work with the organizational difficulty and evidence, the constructed intervention, reasons for its operations and returns, participants and affected Systems, decision-sensitive conditions, authority/capability/support/protection, bounded mechanism claims, distinct implementation and organization results, full burden and change triggers. Use a qualified current result directly when it answers the question. OCE.16 supplies an account of the separately managed changes, altered organizational condition, consequential consumer action, interaction window, participant and evidence basis, and the consequence for each affected change, including required handoffs. Use [Core Method-development patterns (FPF.Reference:16.7)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference167---develop-and-use-methods-with-distinct-claims-and-results) to find the named Method and obtain its result.

Apply the supplying Method to qualify an OCE candidate or obtain the needed fit, trial, transfer, or variant result. Use local evidence for introduction, adoption, and effect claims, and establish authority for a cross-change arrangement separately. Reopen only the consuming OCE claim when a result from the named Core Method changes, becomes unavailable or no longer answers the receiving question.

## OCE.Reference:18 - Sibling-domain returns

| Working question | Method to use |
| --- | --- |
| Which leadership contribution, capable help or continuation is missing? | [LDR.1](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/LEADERSHIP-PRINCIPLES-FRAMEWORK.md#ldr1---obtain-and-continue-the-leadership-contribution-needed-for-joint-work) |
| What could we undertake together when the purpose is still open? | [LDR.5](https://fpf.tools/LDR.5:4) |
| How can participants obtain feasible agreement on their contributions? | [LDR.2](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/LEADERSHIP-PRINCIPLES-FRAMEWORK.md#ldr2---agree-feasible-joint-contributions) |
| How can substantive discussion produce a usable answer? | [FPF B.5.SD](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b5sd---construct-an-answer-through-substantive-discussion) |
| How can a proposal reach decision, commitment and first useful work? | [LDR.4](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/LEADERSHIP-PRINCIPLES-FRAMEWORK.md#ldr4---prepare-a-proposal-for-decision-and-first-use) |
| How can capability preparation and current obligations connect to real receiving work? | [OCE.18](#oce18---arrange-capability-development-and-receiving-work-in-an-organizational-transition) |

Use Strategy for direction and commitments, Corporate Governance and the applicable legal practice for authority, Organization Administration for continuing provision, Operations Management for continuing Work, Human Capability Development for one person's capability development, and Systems Engineering for product/service engineering decisions. Use a current professional result when it covers the legal, safety, medical, ecological, labor, financial or other question at hand. When further judgment is needed, seek it from a qualified practitioner or service.

The [Operations Management Principles Framework (OPS — Table of Contents)](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#table-of-contents) points to OPS.1–OPS.7 for bounded operating-scope, work-management, state, shared-attention, admission, case continuation and responses to commitments at risk. To establish what the service can promise, use [OPS.13](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops13---align-commitments-resources-and-service-outcomes). Use an applicable result already in hand or establish it from the actual work, commitments and capacity. Use other OPS patterns when their working conditions apply. OCE.11 coordinates a bounded change/service overlap using the actual service or applicable OPS result; OCE.16 returns cross-change questions to the same direct owners.

The [Human Capability Development Principles Framework (HCD)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md) supplies Methods for human development. OCE.9, OCE.10, OCE.17 and OCE.18 use HCD.1, HCD.3 and HCD.4 where applicable: representative later-work demand, a human target or non-training diagnosis, and a condition-qualified capability profile. OCE.9 also identifies the practice-design, support, feedback and assessment Methods needed to develop a missing human contribution. Use HCD's current Table of Contents for further programme, transfer, retention and revision questions. Use applicable human-development results when the question concerns a person’s practice, capability or transfer. Reassess the claim that a changed task or support condition affects.

The HCD source qualifies E.23.CAE's observation-first reference contrasts for HCD.3. The applicable HCD bodies and OCE.8:4.2 also qualify uses of E.23.CDI concerning the independently identified holder System, baseline and target capability, limiting contribution, protected conditions, and representative transfer evidence. Use each within those receiving boundaries and its own stated applicability. In OCE.17, use HCD for a question about an individual’s capability. A claim that a practitioner population forms one capability holder also needs evidence that it constitutes a System.

The [Systems Engineering Principles Framework (SYSE)](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md) provides SYSE.11 for a bounded System/configuration-use question. When an assessment from SYSE.11 supports the bounded organizational contribution, use it in OCE.9 with its limits and any applicable fallback. If a contribution or participation relation remains unrealized, establish only that missing condition and the evidence needed for its receiving claim; do not repeat adequate integration. Open the supplying SYSE.11 body for its configuration/use conditions.

Use [Decision Design (PSDA)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md) when the missing result is inquiry or advice: for example, a bounded advising engagement, plural problem formulations, an alternative set, a value-sensitive comparison or a qualified recommendation. PSDA.11 establishes the engagement and authority boundary; PSDA.1 supports competing formulations; PSDA.5, PSDA.6, PSDA.7, PSDA.8, PSDA.9 and PSDA.14 supply the needed alternative, comparison and recommendation contributions under their own conditions. OCE supplies its organization-specific result to that work. The adviser can return a useful comparison or exact missing premise while the recipient's choice and organization-change authority remain separate.

Use [Core opportunity construction (FPF C.40.OCN)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c40ocn---construct-a-bounded-opportunity) when useful future work or a development direction still has to be constructed. C.40.OI, C.40.NU, C.40.PC and C.40.DC can recover the inquiry, worthwhile problem, prospective contribution and support configuration; C.40.JF examines whether necessary conditions can hold together. These uses can stop at a conditional opportunity without an adviser or a selected programme. For an organization, OCE.8 becomes the direct entry when one result, use and acceptance premise are sufficiently stable and the decision concerns whole ways to obtain it. A result for human learning, organization capability or AI support still comes from its own practice; a reachable direction or recommendation does not supply that result or authorize its realization.

When the needed sibling result is available and current for the use, apply it within its scope. Otherwise obtain the qualified contribution, or state the missing result and the finding or action it limits.

## OCE.Reference:19 - Representative case coverage

The applications and related pattern-local cases are constructed examples of combined use. Follow each episode using its supplied facts and any unresolved conditions. For a claim about a real organization or practitioner, use evidence applicable to its conditions. A claim about work performed or permission granted in that organization needs evidence of that occurrence or grant.

| Case | Useful comparison or move | Boundary for reuse |
| --- | --- | --- |
| [PumpWorks AI-inspection releases](#oceapplication1---app-oce-01---pumpworks-weekly-ai-inspection-releases) | Connect design, assignment, and whole-arrangement comparison with Method questions in OCE.15 and cross-change questions in OCE.16. Follow the separately conditioned OCE.9–OCE.11 and LDR.1 continuation through a failed rehearsal, qualified practice, later use, participation intervention, service interruption, and peer leadership; then use OCE.13 and OCE.14 for consequence comparison and support-allocation revision. | The initial quarterly baseline is outside the weekly OptionSet; a hybrid probe remains under consideration and access remains ineffective in that episode. Later episodes supply their additional conditions. Release requires its own authorization, and the bounded observations establish neither general reliability nor enduring culture. Conflicting descriptive results supply no net-success or causal conclusion; missing protected coverage blocks the dependent repair, not the comparison. |
| [Public hospital emergency flow](#oceapplication2---app-oce-02---public-hospital-emergency-flow-change) | Choose between a stable position and direct assignment, verify licensed holders, and compare whole clinician/provider/human–AI arrangements while care continues. Follow patient/worker protection, privacy/data, provider-continuity/exit, and structural-mismatch questions through realization, participation, and leadership. Examine case mix when comparing waiting times; a separate qualified safety result can support an authorized protective pause. | Use the applicable professional findings for the medical, legal, labor, privacy, provider-service or clinical-safety questions on which the task depends. Seek a missing judgment from a qualified source or state the limit it leaves. Competence, coverage, fatigue, protection, and recovery conditions precede patient-facing trial work. Admitted-case waiting observations do not establish benefit for diverted or unobserved patients; a protective pause needs its own authority. |
| [Distributed standards association](#oceapplication3---app-oce-03---distributed-member-governed-standards-association) | Connect bylaw-governed assignment and the OCE.16 issuer/election dependency with amendment-packet preparation, asynchronous challenge, qualified translation and evidence use, accepted volunteer windows, and peer-facilitator learning. Consider a revision after the chair's authority expires. | Packet preparation is not adoption of a standard. Use the applicable governance, C.32.MWA.PP, OCE.4, OCE.6 and professional results for the dependency. Seek any missing contribution from the source able to establish it. Authority remains with bodies and office-holders established under association and employer rules; an expired term cannot support a new binding decision. A revision proposal remains a proposal until an authorized body or office-holder decides. |
| [OCE practitioner population](#oceapplication4---app-oce-04---oce-practice-across-a-practitioner-population) | Recognize operative use despite changed labels; distinguish chart-only cases from missing opportunities; repair a source example and peer recognition, then examine mixed later observations. | No single holder System is claimed for the population. An observed later use, an access gap, a learning effect, and profession-wide retention require different evidence. |

## OCE.Reference:20 - Publication boundary

The full pattern bodies are the working references for each Method's moves, conditions, evidence boundaries, stops, and specialist returns. Use the Readme, Architectural Reference, Table of Contents, and applications to find and combine the relevant patterns.

This framework presents organization-change Methods and their relations. Use an instructional Guide for sequenced learning and memory formation. The Engineering DPF Suite Reference supports cross-framework lookup.

For source qualifications, citation and edition information, see the [Sources and Edition Notes](#organization-change-engineering-principles-framework-sources-and-edition-notes). The earlier [OCE.13:4.1](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce1341---start-with-the-decision-and-what-could-change-it) corresponds to [Start with the receiving question](#oce1341---start-with-the-receiving-question) in this edition.

## OCE.Reference:End


# Part I - Frame the Change and Compare Organization Concepts

## OCE.1 - Identify the Changed Organization and Intended Contribution

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a **bounded organization-change focus** naming the organization to create or change, its actual or proposed status, the outside contributions and obligations relevant to the decision, changed Work and capability questions, consequence-bearing Systems, authority, local completion, any material evidence gaps, the next result if needed, and an observation that reopens the focus.

### OCE.1:0 - Use This When

Use this pattern when a request says “set up a shared service”, “transform the organization”, “change the operating model”, “reorganize the team”, or “become AI-first”, but nobody can yet state which organization is needed or what outside contribution should improve. Enter when a chart, programme name, leader’s remit, or population label is standing in for the organization and the affected Work.

Begin with what the inquiry must establish or help someone decide and any known use outside the organization. If only a unit or tool has been proposed, find out what it could supply. Look in plans or accounts of work for someone waiting for that contribution or getting by without it. Compare what they could do with and without that contribution (§4.1, step 2). For work on a creator, recover the relevant products in their intended use before choosing the creator's arrangement. Identify an existing organization or describe the organization to be created; keep its actual or proposed status explicit. For a proposed coalition or provider network, identify the organizing relations that would have to hold. For a claim about an existing organization, establish the System and its effective relations.

The first useful result is as small as the decision permits: the organization, the intended contribution or related contributions it must provide, the questions about Work and capability that a change may affect, the applicable authority, and affected Systems or an explicit discovery gap. One contribution can suffice. A shared capability decision must retain the different product uses and obligations that can change it.

Use Strategy, Corporate Governance, Operations, product engineering or Human Capability Development when their work answers the question. For a missing professional result, identify the change claim it limits. Use an applicable result directly or obtain the contribution still needed. OCE.1 establishes the focus for later organization design.

#### OCE.1:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| changed organization | The organization selected for creation or change, with its actual or proposed status stated. A business-unit name or chart box helps locate it; its boundary and organizing relations require their own basis. |
| intended outside contribution | What the organization is to deliver or keep possible for a larger system it belongs to, a user, another recipient or a neighboring system. State what has to change or remain true of which service, equipment or other subject, for whom and when (§4.1.1). Several such contributions can govern one shared-capability decision. Assess their value and achievement separately. |
| changed Work question | A question about performed or planned work whose result, performer, coordination or conditions may need to change. Distinguish it from work on the change programme itself. |
| organization capability question | A question about the named organization’s ability to perform a named Work family under stated conditions. Capability is not a position, tool, training event, resource, assignment, or isolated result. |
| decision-relevant organization facts | Separately governed claims about Work occurrences or planned work, supplied results and contributions, holder assignments, decision authority, resource access, information use, material transfer, service provision, coordination, and participation. These fact questions help choose what to investigate next. |
| affected-System account | The ordinary `A.1.CSD` result for Systems whose decision-relevant characteristics may change through supported relations or modal paths. Assess harm, benefit, interest and causal effect separately. |
| authority boundary | The independently supported relation under which a named System may issue or use the current organization-change decision. Ground the authority in the applicable rule, grant or decision. Sponsorship, budget or responsibility alone may leave it unresolved. |
| organization-change focus | The bounded result returned by this pattern. It selects attention and downstream questions; it does not select an organization concept or authorize change Work. |

#### OCE.1:0.2 - Organizations, enterprises and joint work

An **organization** is a System of agents and the means of their work, organized through effective, recognized obligations and authority. These relations establish who may decide, use means, assign and accept work, and enter commitments. Those arrangements give the organization the ability to coordinate work. A name or chart can help identify it. A proposed organization remains a design until the needed relations and means are established.

An **organizational unit** is an organized constituent of another organization. A department, council, temporary project group, or one agent with assigned means can be a unit. Its functional roles, institutional positions, holders and assignments remain different matters. A unit can perform several roles, and a position can continue while its holder changes.

An **enterprise**, in this Library, is an organization pursuing a defined product direction with a commercial purpose: an expected positive economic result from its offering. It has a mandate to form or change the offering, undertake economic obligations for providing it, choose means within permitted limits, and bear the assigned consequences for continuing that direction. Identify to whom receipts, material costs and risks accrue when judging the result. An actual loss does not by itself end enterprise status; purpose, arrangement and achieved return are different claims. Noncommercial organizations remain organizations without needing this classification.

An **internal enterprise** is such an enterprise that is an organizational unit of another organization. Its mandate specifies the offering and commitments it may change, means it may use, how receipts and costs are attributed, who accepts its result and who can continue, revise or stop the direction. It can operate through the containing organization's legal arrangements. A separate legal entity and unrestricted independence are unnecessary; the containing organization's reserved rights and other participants' obligations still apply.

A service department performing assigned work within an externally set budget remains an ordinary unit when others retain the offering and economic decisions. A manager, internal tariff or profit-centre label supplies no missing mandate. If that unit receives the relevant rights and consequences, its arrangement changes and internal-enterprise classification can become warranted. Discretion over a technical method or savings within a budget can coexist with another unit’s authority over offerings and commitments.

An **extended enterprise** is an organization of joint work by several organizations that retain their own boundaries. Their mutual obligations, decision rights, result transfers and resource arrangements enable coordinated work for named products and uses. A product System they agree to create, change, sustain in use or retire is the system-of-interest of that extended enterprise. Agents acting for the organizations establish or accept the objectives and commitments; the product's intended use and effects give reasons for those decisions. Recover that organization from the actual agreements and work. A supplier graph, common owner or sequence of purchases alone does not establish it. Participants can belong to several such arrangements without committing all their work and means to one project.

These distinctions use different grounds. Enterprise concerns economic purpose and mandate; extended enterprise concerns the organization of joint work across organizations; internal concerns a constituent relation. An extended enterprise also qualifies as an enterprise only when its economic arrangement meets that definition. Legal-entity status is a separate institutional matter. A common boss, legal entity or budget is not required for coordinated joint work, and a participant's commercial purpose need not be shared by every other participant.

Use ordinary names and questions first: which product, which unit, whose promise, whose decision, whose means? Classify only where the difference affects the work. OCE.2 recovers evidence of existing relations. For a proposed organization, recover the contributors and relations the concept would reuse, keeping unestablished contributions as assumptions. Use OCE.3:4.1.1.2 to develop a proposed mandate. OCE.6 helps establish which assignments and enabling relations are in effect and which still require their holders’ action.

### OCE.1:1 - Problem Frame

Organization change is often named from the inside: a reporting line, function, headcount, technology introduction, merger programme, or leadership concern. Yet the reason for changing usually lies in a contribution outside that description: safer service, shorter evidenced delivery, restored reliability, a different customer outcome, or a new regulatory result.

Starting from the inside hides cross-boundary Work and can smuggle the preferred intervention into the problem. A bounded focus keeps the contribution, organization, affected Work, authority, and consequences visible before concepts are generated.

### OCE.1:2 - Problem

A carefully developed change can concern the wrong organization or contribution. A team can optimize one handoff while the intended contribution depends on another organization; call a provider part of the organization without a supported relation; treat employees as the only affected Systems; or widen an executive request into authority for every downstream decision.

Until the contribution and organization are bounded, the team lacks a basis for deciding when its work on that change is complete.

### OCE.1:3 - Forces

| Force | Tension |
| --- | --- |
| Urgency | Leaders want a target quickly, while a false organization boundary makes later speed expensive. |
| Familiar labels | Charts and programme names aid orientation, while they can hide the actual System and relations. |
| Outside contribution | The focus must be bounded, while a shared organization decision can depend on several products and receivers with different obligations. |
| Consequence breadth | Employees and customers are visible, while providers, service Systems, products, natural Systems and future users may also bear consequences. |
| Authority | A bounded decision needs a legitimate issuer, while responsibility, influence, sponsorship, and access can be mistaken for authority. |
| Reopening | The focus must be useful now, while evidence about Work, contribution, authority, or affected Systems can defeat it. |

### OCE.1:4 - Solution

Select an organization and contribution sufficient to orient the current change decision without dropping an obligation that could change it. Establish the product uses and contributions needed, then locate the organization and capability to create or change. Use `A.1.SCR` when an actual System claim needs recovery and `A.1.CSD` for affected-System discovery. Return the Work and capability questions, authority, participation questions and local result needed by downstream patterns.

Use an adequate existing strategy or organization-change brief as input. If it already establishes the contribution, organization, authority and consequence boundary needed here, reuse that content. If the direction remains disputed, seek the strategy decision or keep the focus conditional. Use its result wherever it settles or changes the organization question.

An ambiguous transformation request is enough to enter when the receiving decision lacks a clear organization or contribution. Before relying on the focus, obtain evidence for its claims about System identity, Work, contribution, assignment, authority, access, participation, capability and consequences.

#### OCE.1:4.1 - Pattern-Use Unfolding

1. **Name the receiving decision and first user.** State who needs the answer, what they have to decide, how far ahead and what would let them proceed. If that use is still unclear, start with step 2 and return here with a proposal.
2. **Recover the intended outside contributions.** If all you have is a unit or tool name, look in its remit, description or a demonstration for something it could supply or change. Look for work that uses, waits for or has to do without that result in plans, instructions or accounts of actual attempts (C.40.OCN). If the proposal is still too vague, ask its proponent what they expect it to do. Where no use can yet be identified, report what remains unknown. Trace a task or proposed use to the work it would enable. From a difficulty in that work, trace what reaches the participants and when. Consider what would happen if that supply stopped, resumed or improved. Compare what those affected could then do, how long they could wait and what else would change for them. Use their stated aims, commitments and accounts of their work. Identify a difference that would change what they can do. If their own assessment still matters and is missing, seek it where possible. Respect any right to participate. Mark inferred preferences as tentative and compare the result with any service terms in force. Name the proposed or actual contributions, their recipients and uses. State what each contribution depends on and which commitments affect the decision. For creator work, follow §4.1.1 from product use to needed capability and local completion. Reuse a sufficient account. Seek a missing strategy or domain result when the focus depends on it.
3. **List materially different organization candidates.** Consider a formal entity or unit, an organization spanning joint work, or one including providers when each is plausible. Use §0.2 to distinguish the arrangement where that matters and `A.1.SCR` when System identity changes the decision. Keep actual organizations, proposed organizations and a return to a non-organization question distinct.
4. **Recover changed Work and capability questions.** Name the Work families, result or contribution relations, performer or coordination facts, and capability claims that could change. Do not infer them from a chart, proposed position, plan, or tool.
5. **Name other decision-relevant organization facts.** Follow a required contribution back to who supplies it and how. Check who is assigned, who can decide, who needs access and what information, material or service changes hands. Include how the participants coordinate and whose participation matters. If a source calls these an “interface”, select the boundary and direct relations before relying on it.
6. **Discover consequence-bearing Systems.** Use `A.1.CSD` from the organization, contribution, affected Work, horizon, and decision. Include employees, providers, customers, products, service Systems, neighboring organizations and other material Systems when supported.
7. **Recover authority and specialist returns.** Name the authority subject, decision scope, window, and basis. For any missing professional judgment or decision, state the question and identify the authority, practice or service that can answer it.
8. **Select, return, and reopen.** For each candidate, which relations could its participants establish or change to supply the contribution? For changes outside it, check who else would have to agree and what they could supply. Allow for changes beyond either party’s control. If the needed change is out of reach, identify the agreement still needed or consider a wider or different organization. Keep affected outsiders visible even when their participation in the organization is unnecessary. State the selected organization and its status, contributions and obligations, included questions, affected-System scope, any exclusions or rejected candidates, the local completion condition and any further result needed. Name an observation that reopens the focus, such as a changed product use, commitment or authority.

##### OCE.1:4.1.1 - Derive the organization-change focus from product use

Start with what should become possible or remain possible when the product is used. Identify the result and what the recipient will do with it. For an explanation, establish what it must enable the recipient to understand or decide. Identify the systems involved on their own grounds ([A.1.STM §4.1.1](https://fpf.tools/A.1.STM:4.1.1)). If the product is a system, name the system being created, changed, sustained in use or retired. When that system is the SoI of an established extended enterprise, identify the participating organizations and the agreements that make it their product. A proposal can name an intended extended enterprise and product role. When only the product and one organization’s work are established, use them to frame the change and leave the wider designation open. Identify the agents entitled to establish or accept the objectives and commitments, the users and relevant surrounding conditions. For a service, identify what it changes or preserves and for whom. Check the agreements and applicable rules for any obligations tied to that use. Establish who owes what to whom, including any agreed dates, criteria for an acceptable result, response times or period of availability. For retirement, state the use that ends and the condition the assigned work must achieve. Each participant can have a bounded obligation; the present extended enterprise need not consist of the product's original creators. The user, beneficiary, buyer, payer and investor can be different parties. Funding makes work possible; usefulness and fitness for use need their own grounds.

Then work back to what the creator must be able to supply and which organizational change could obtain that ability. Identify who supplies the result and what uses it must support. Where participants undertake joint work, establish which agreements govern their contributions. Find out which contributions must be available together for repeatable performance. A purchase may satisfy one supply commitment. Check what else the work requires and what still limits it. If the planned product or means proves infeasible, reconsider the affected choice. Another means may provide the same required capability.

**Keep the product and the organization in view together.** Use the product and its intended use as the common reference when engineering its creator. Where the product is the SoI of an extended enterprise, carry the obligations that depend on its agreements into this design. Name the organization as the creator being engineered, or system-in-hand. For its design, consider its use, functions, arrangement, characteristics, limits, means of realization and its own creators. These engineering questions do not require renaming it SoI. Its project can have a separate budget, contract and acceptance. Outsourcing the same reorganization, opening a new contract or calling the contractor a producer of enterprises leaves this product basis unchanged.

**Retain several uses when the decision is shared.** For each use, identify the result needed, the circumstances it must represent or withstand, and when it must be usable. Work back from each recipient’s commitments as well as the provider’s. A recipient may already face a deadline before the provider has promised anything. Keep differences that alter capacity, equipment, competence or priority. Group common demands, then examine their joint use of scarce means. Retain each use that could change the design. The focus need not cover unrelated product work. OCE.3:5.4 shows how two uses alter a shared laboratory decision.

**Distinguish a supplier's product from the same creator work under a new contract.** Recover the supplier's substantive obligation for a usable supply, the receiving use, actual decision boundaries and acceptance. A customer may specify the design and use concept; owning the whole product strategy is not a prerequisite. Use the supplier’s actual obligation and the receiving use to judge the SoI within the agreed scope. Contracting out the same work on the creator leaves its subject unchanged (§5).

A firm can itself be bought, sold or valued, and its assets can have value separately from continued production. Keep that economic object and decision available. In engineering the operating organization, justify its capability through the products or classes of future use it is to support. A price or transaction does not replace this basis. A real change of product direction requires its own decision and revised grounds.

**Make local completion finite.** Identify the capability or other contribution this project must deliver, who may accept it, the conditions to demonstrate and the obligations that continue afterwards. For a claim that the capability has been realized, use applicable evidence or qualify it through OCE.9. Acceptance can occur before future product operation when the agreed evidence supports the local claim. Preserve assumptions about future use, accepted risks and who will decide when new evidence arrives; the contractor's responsibility stays within its agreed scope.

When intended use is uncertain, keep the possibilities that could affect the work. What could we prepare now that would still allow each use we must support? What would be worth finding out before committing the organization to one course? A bounded research project can finish with a warranted answer or a reason to stop expenditure. Independent research retains its own knowledge question and subject standards; research for a capability decision additionally establishes what that answer warrants for the decision. A research result is not realized organization capability. Noncommercial contributions, preservation of an existing service and preparation for future use can justify work without an immediate sale or an invented finished product.

#### OCE.1:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| use boundary | First user, receiving decision, horizon, and useful stop. |
| organization candidates | Candidate Systems or intended referents, supporting relations, any missing grounds, the selected organization and any material alternatives rejected. |
| intended contribution | For each use or result that affects the decision, identify the recipients, the circumstances of use, what matters to those affected, any obligations in force and open questions of value or performance. |
| changed Work and capability | Work families, current or intended status, supplied-result or contribution relations, and capability questions. |
| organization facts to recover | The particular questions still needed about assignment, authority, access, information use, transfer, service, coordination or participation. |
| affected Systems | `A.1.CSD` reference or bounded Systems, supported relations or modal paths, possible changed characteristics, gaps, and specialist returns. |
| authority | Subject, decision scope, window, basis, and evidence boundary; otherwise an authority blocker. |
| continuation | Local result, acceptance boundary and any remaining obligations, any further result needed and one observable reopen condition. |

#### OCE.1:4.3 - What Changes in Practice

The practitioner can explain which organization is being engineered, which product uses or other contributions justify its capability, and what its change project can finish. Downstream concepts answer to those contributions, Work and capability questions, affected Systems and actual authority. The focus remains bounded while retaining the products, providers and continuing obligations that can change the decision.

### OCE.1:5 - Archetypal Grounding -- PumpWorks AI-Inspection Releases

PumpWorks wants weekly evidenced AI-inspection releases while field service and support continue. The initial request says “make Engineering product-oriented and AI-first.” The chart does not decide whether the changed organization is all of PumpWorks, the Engineering organization, a release coalition, or a provider-inclusive whole.

| Candidate | Current disposition |
| --- | --- |
| `PumpWorks` legal and operating company | Too broad for this organization-design decision; corporate and legal questions remain specialist returns. |
| `PumpWorks-EngineeringOrg` | Selected actual organization System given its responsibility for the engineering contribution and authority to assign the cross-functional work. |
| “AI release team” | Not an actual organization System; retain as a possible future concept label. |
| AI provider plus PumpWorks Engineering | A possible cross-boundary configuration, not an obtaining organization whole. Provider relations must be recovered directly. |

The intended outside contribution is that `PumpWorks-EngineeringOrg` enables weekly evidenced AI-inspection releases usable by the product and service organization while current field service and support continue. Its value, feasibility, safety and achievement remain separate questions.

Changed Work questions concern product definition, electrical and software integration, safety evidence, model-artifact supply, release decisions, and field-service information returns. The capability question asks whether Engineering can repeatedly produce the evidenced release under those conditions. A plan, AI tool, or isolated build does not establish that capability.

Affected-System discovery includes the contributing practitioners, provider, customers and service personnel, released products, service Systems, and other Systems reached through supported safety, information, Work, or use relations. The focus records unknown customer-use and provider-authority paths.

The engineering director’s sponsorship is not universal authority. The product-side SoIs remain the inspection-equipped pump installations: PumpWorks, contributing suppliers and receiving operators have agreed the supply and service responsibilities organizing their extended enterprises. Engineering is the creator being changed; a consultant hired to perform the same reorganization would keep that basis. The next `OCE.2` account must recover actual Work, supplied-result and information-use relations, holder assignments, safety and release authority, rig access, provider service and support relations, participation, and evidence windows. Reopen the focus if field-service or provider Work makes another organization System the decision-bearing subject.

**When would a supplier have its own product to consider?** A machine-tool maker can have the tool as its SoI while the receiving factory uses it as a creator. An engine maker can supply an engine for a stated aircraft application or class of applications while an aircraft maker treats it as a subsystem. Establish the supplier’s undertaking and the receiving use before assigning that role (§4).

### OCE.1:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| chart-boundary bias | A box becomes the changed organization. | Test System identity and the relations needed by the decision. |
| intervention-first bias | “Agile”, “AI-first”, or a target operating model becomes the contribution. | State the outside contribution and changed Work first. |
| employee-only bias | Only people inside the formal unit are treated as affected. | Trace supported relations to consequence-bearing Systems without inferring value or harm. |
| sponsor-authority bias | A visible sponsor is assumed to hold every decision right. | Recover subject, scope, window, basis, and evidence for authority. |
| capability-by-resource bias | A tool, hire, training event, or budget is reported as capability. | Name the Work family and conditions and obtain capability evidence. |
| whole-by-cooperation bias | Repeated cooperation with a provider creates one organization. | Check what each participant has undertaken and which decisions and resources they have agreed to share (§0.2). Keep their own boundaries visible. |

### OCE.1:7 - Conformance Checklist

- [ ] The opening names a receiving decision, first user, horizon, and useful stop.
- [ ] The selected organization and its actual or proposed status are clear. Any material alternatives were distinguished on their own grounds.
- [ ] The contributions name their receivers, relevant product uses, conditions and obligations without claiming value or achievement by declaration.
- [ ] Work on a creator retains the product use and the established or proposed obligations it must serve. An actual product-side SoI claim identifies the extended enterprise and the agreements establishing that role. A claimed supplier distinction is grounded in the substantive supply, use, decision and acceptance boundaries.
- [ ] Several products remain distinguishable when their differences or shared demands change the decision, and local completion has a bounded acceptance basis.
- [ ] Work, capability, assignment, authority, access, participation, and supplied-result claims remain separately governed.
- [ ] Affected-System discovery uses supported relations or modal paths and states uncertainty and specialist returns.
- [ ] Claims about assignment, responsibility, sponsorship, permission, capability and authority have their respective support; none is inferred from another category alone.
- [ ] Where the account relies on an “interface,” it identifies the boundary and the direct relations involved.
- [ ] Any exclusions, any further result needed, and an observable reopening condition are explicit.

### OCE.1:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “The whole company is transforming.” | Name the decision and compare organization candidates where their responsibilities or capabilities change the choice. |
| “Our goal is to implement Team Topologies.” | Treat the topology as a possible concept; recover the contribution first. |
| “Employees are the stakeholders.” | Discover consequence-bearing Systems and keep interest, representation, protection, benefit, and harm separate. |
| “The executive asked for it, so authority is covered.” | Recover the authority relation for each relied-on decision scope. |
| “Training the team creates the capability.” | Treat training as a possible intervention and evaluate capability for the Work family separately. |

### OCE.1:9 - Consequences

The focus makes later recovery and concept generation answerable and reveals when the useful next result belongs outside OCE. Some requests narrow sharply or stop because the contribution, organization, authority, or consequence path is unsupported.

Resolving disagreement about boundaries and evidence takes effort. Doing it early can prevent commitments and expenditure on the wrong target.

### OCE.1:10 - Rationale

An organization-change decision concerns which relations may need to change or be established among the Systems and work under consideration. Beginning with outside contribution protects the reason for change while System and consequence recovery prevent an inside-only view. The pattern stops before concept generation because a bounded focus is already useful.

### OCE.1:11 - SoTA-Echoing

**Practice question.** How can practitioners bound the inquiry for an organization-change decision before a target configuration is chosen? The selected answer combines an intended outside contribution with a supported organization boundary, decision authority and consequential outside relations. Its gain is a usable focus even when an executive label, provider boundary or affected population is misleading; it does not supply the strategy itself.

A serious alternative is the strategy-led framing in Galbraith's [Star Model](https://jaygalbraith.com/wp-content/uploads/2024/03/StarModel.pdf), especially its Strategy and Implications sections. It starts from direction and criteria for design trade-offs, then coordinates structure, processes, rewards and people. This remains a substantive practitioner alternative although the text is historical; its current hosting date does not make it new research. **Adopt** deriving organization-design criteria from the contribution and direction. **Adapt** that framing in OCE.1:4.1, steps 1–4 and 7, by separately establishing the organization and authority to which the change applies. **Reject** treating a sponsor's remit as sufficient evidence for every needed decision.

Compare the two on the same bounded task, with the same existing strategy, permitted records, participants and decision deadline. Either can identify the weekly evidenced release in the PumpWorks case. OCE.1:5 additionally makes the competing organization referents and separate safety/release authority inspectable before the concept is built. This is useful where those claims are unsettled; it costs explicit boundary and evidence work. A strategy-led inquiry is shorter when those premises are already clear, and an adequate result from it is reused under OCE.1:4. The added work is worthwhile when it can settle a consequential uncertainty about the focus. This comparison uses the stipulated PumpWorks conditions.

[Albert's 2023 online/2024 issue account](https://doi.org/10.1007/s41469-023-00152-y) supplies another serious starting point: choose among activity, decision-representation and legal-entity perspectives. **Adopt** their possible divergence and **adapt** them to the candidate-boundary questions in OCE.1:4.1, steps 3 and 5. A perspective-led focus can suffice for a known entity. For a provider-spanning proposal, the selected OCE answer adds the System question from `A.1.SCR` and consequence discovery from `A.1.CSD`, rather than inferring a whole from one representation. Albert's point-of-view argument is not an exhaustive organization ontology or empirical validation of this method; requiring all three perspectives for every small use is rejected.

The [work-design review by Fraccaroli, Zaniboni and Truxillo](https://doi.org/10.1146/annurev-orgpsych-081722-053704) provides a consequential limit on a focus confined to output and structure: the work people perform and their outcomes also matter. **Adapt** that concern in OCE.1:4.1, steps 4 and 6, through separate Work and affected-System questions. The accessible abstract of [Aust et al. (2023)](https://doi.org/10.5271/sjweh.4097) supports outcome-specific caution, not a ranking of interventions. Neither source turns consequence discovery into proof of benefit or effectiveness; OCE.1:0 and OCE.1:5 keep those questions separate. No fuller Aust result is relied on here.

Reopen when a recurring case cannot be bounded this way, a credible alternative obtains an equally usable focus with less total work, or new evidence about organization identity, authority or consequences changes the focus or what the decision-maker can rely on.

### OCE.1:12 - Relations

- `A.1.SCR` governs System recognition when systemhood is load-bearing; `A.1.CSD` governs affected-System discovery. Use their results to define the organization and consequence boundary for OCE.1.
- `A.1.STM` supplies the product-use-to-creator reasoning used in §4.1.1. `A.15.6` distinguishes the systems involved, temporary project work, plans, Methods, support and continuing development; `A.10` governs evidence reliance.
- Strategy supplies direction and strategic commitments. Corporate Governance and specialist legal practices supply their authority results. Obtain the applicable authority result before relying on the focus for that decision.
- `OCE.2` consumes the selected organization, contribution, Work questions, named organization-fact questions, affected-System gaps, and authority boundary. `OCE.3` receives the focus only with a grounded current account or explicit tolerated gap.
- Use `OCE.10` for target-organization working-culture questions arising from participation or adoption gaps; use `OCE.17` for the culture of OCE practice among practitioners.

### OCE.1:End

## OCE.2 - Recover Current Organization Work and Arrangement

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a **grounded current-organization account** that identifies the actual Work, supplied results, holder assignments, authority, responsibilities, resource access, information use, material transfer, service provision, coordination, participation, and results relevant to the organizational question or decision, while keeping formal, observed, contradicted, and unknown claims distinct.

### OCE.2:0 - Use This When

Use this pattern when a chart, process map, job catalogue, policy, target operating model, or leader interview is being used as a complete account of the current organization. Enter when the question concerns how Work actually proceeds, who contributes, which assignments and authority relations obtain, what resources are accessible, or where formal and observed claims diverge.

Begin with a compatible `OCE.1` focus or equivalent content. Identify the effective relations, particular performances or range of work the question asks about.

The first useful result is a bounded account with each claim's source, status, window and uncertainty. Stop when it answers the question, supports the decision or identifies the gap that limits the result.

Use OCE.3 for concepts and the responsible design or assignment method when new arrangements are required. Compare any informal relation with the applicable obligations and its observed consequences before judging it defective.

#### OCE.2:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| actual Work | A dated performed occurrence admitted under `A.15.1`, with the performers' `A.13` basis, an enacted Method, time interval and containing System. If that basis is incomplete, keep the supported observations and the unresolved Work claim. A schedule, workflow description or recurring label is not Work. |
| supplied result and contribution | What reached another system or task, or what someone kept available or working for it. Name the provider, recipient, subject and time, and how the contribution reached or supported the work. Establish actual use separately if it matters. An assigned duty alone does not establish provision. |
| organization position | An organization-dependent institutional position governed by OCE.5. Its identity depends on the owning organization, an effective establishment basis, and identity-bearing expected-contribution and assignment-eligibility criteria. It continues only while that basis remains in force and those criteria remain the same. It is neither a System, system-role kind, assignment, holder, nor description. |
| position description | An episteme describing a position, its expected contributions, eligibility, and applicability. A description does not establish the position or an assignment. |
| system-role kind | A local classification usable by a declared assignment species. Support any assignment, capability, responsibility, authority or performed-Work claim separately. |
| assignment | An obtaining occurrence of a declared species under `U.SystemRoleAssignment`. Its holder, assigned system-role kind, scope, window, and any real position participant remain recoverable. Identify the actual performer separately. |
| authority | A direct relation under which a System may issue a specified decision result within a scope, window and basis. Establish the rule, delegation or decision that grants the relevant authority. To attribute it to a particular participant, identify who held it under those terms. |
| resource-access relation | The relation by which Work or a System can use a named resource under stated conditions. Resource presence, budget, and licence are different claims. |
| boundary relations | Named contribution, information-use, material-transfer, decision, service-provision, access, or coordination relations across a selected organization boundary. “Interface” may be retained as ordinary shorthand only after the boundary, selected structure, members, and direct relations are stated. |
| formal/observed claim pair | Two separately sourced claims about what should obtain and what evidence says obtains. Their difference is a finding, not automatic failure. |
| current-organization account | The bounded episteme that answers a bounded organizational question or supports a decision, describing the supported Work and organization-relation claims and their gaps. |

If an existing organization-position claim lacks an effective establishment basis or the OCE.5 identity criteria, do not infer a position from a title or description. Record the expected-contribution claim, eligibility claim, holder, and assignment separately, plus the missing position-establishment or identity basis.

### OCE.2:1 - Problem Frame

Formal descriptions support authorization, communication, administration, or staffing. Observed Work exposes who resolves exceptions, which evidence reaches a decision, where providers enter, what resource is scarce, and which informal coordination preserves service. Both can matter; neither replaces the other.

Select separate contribution, Work, assignment, authority, resource-access, information-use, material-transfer, service-provision, and coordination structures needed for this question. The same people can share work without sharing decision rights. If you draw a graph, state the question it should answer and identify what each node and link stands for. To trace actual use, check what passed between the participants and what the receiver did with it (§4.1.1).

### OCE.2:2 - Problem

When the chart stands for the organization, a designer can move boxes while leaving the actual bottleneck untouched. When observation stands alone, a temporary workaround can be mistaken for a reusable arrangement and formal authority or safety obligations can disappear.

The resulting concept has no defensible baseline. Later claims cannot say which relation changed, whether it obtained before, or who bore the burden.

### OCE.2:3 - Forces

| Force | Tension |
| --- | --- |
| Economy | A fast baseline is needed, while collecting everything produces an unusable inventory. |
| Formal and observed truth | Formal claims matter, while actual Work can differ and either branch can be stale. |
| Sensitive evidence | Interviews and traces reveal hidden Work, while they expose people, power, and provider relations. |
| Several structures | Contributions, Work, authority, and access answer different questions, while one diagram is easier. |
| Attribution | Practitioners need to know who performed Work and issued decisions, while assignment, authority, and performance are easy to collapse. |
| Currentness | Relations change during recovery, while false precision can outlive its evidence window. |

### OCE.2:4 - Solution

Recover the Work and direct organization relations needed to answer the question. Support each claim with evidence appropriate to its scope. Use `A.22` to select each structure and the direct FPF or domain governor for each relation. Preserve formal, observed, contradicted, and unknown statuses, evidence provenance, and currentness.

A difference between a formal description and observed Work can be enough to warrant inquiry. Support each Work, supply, assignment, authority, access, information-use, transfer, service-provision or coordination claim with evidence appropriate to its meaning and time window.

#### OCE.2:4.1 - Pattern-Use Unfolding

1. **Bound the recovery use.** State the organization, intended contribution, receiving question or decision and horizon. Start with a delivery or duty that bears on the question. For continuing service, identify whose work depended on which condition, when a lapse could matter and what would reveal it. Even without a call, check the cover available during the interval if that was the duty. To establish use, follow the response or delivery into the recipient’s own actions (§4.1.1). For an authority or access question, an effective appointment or grant may establish the relation before anyone exercises it. For a question about one performance, select an episode that bears on it, including an unsuccessful attempt. For a claim across performances, establish which range the conclusion covers and what grounds it throughout that range.
2. **For a claim about an episode, reconstruct it from permitted sources.** Follow the result from the receiving use back to its contributors, then forward through the actual use and any exception return. Use the source-to-claim moves below. Use the evidence that establishes what happened, including applicable dated records or direct observations. When a participant can explain a material point that these sources leave open, ask what they used, supplied or decided on that occasion. Distinguish their account from any trace that supports or challenges it.
3. **Identify Work at its supported precision.** For a relied-on Work claim, recover the performers' `A.13` basis and the `A.15.1` occurrence basis. Keep plans, routine descriptions, schedules and reports distinct from the occurrences they describe. When the basis is incomplete, preserve the observations and name the unresolved occurrence claim. Use `B.1.5.EW:4.1–B.1.5.EW:4.5` when the connection between a constituent action and the receiving whole is unclear; it helps explain what that action performs, supplies or supports.
4. **Recover the decision-bearing relations.** Use `A.22:4–A.22:4.1` to select the structures needed by this question and `A.6.REL` or the direct relation governor to keep each predicate and its participants explicit. Recover supplied results, information use, material transfer, decisions, service provision, access and coordination as the original question requires. A ticket can supply evidence for several relations. Try keeping the entry and varying what the recipient actually gets. Who undertook to supply that result? Now hold the result fixed. Who must work out whether it will do, from which facts? Who will keep the records, find them and put them in a usable form? Follow the request, any undertaking and any required acceptance for each contribution. A complete file can reach someone who lacks the rule or authority to decide. Check the terms too. An entry in the register can itself put a decision into effect.
5. **Check the institutional basis where it matters.** For a position, obtain the establishment and continuation basis under OCE.5; otherwise retain only the supported description, contribution, eligibility and holder claims. Use `A.2.1` for obtaining assignments. Establish authority, responsibility and resource access separately, with their scope, window and basis. Use the applicable bylaw, appointment, grant or record when it settles the relevant claim. Seek missing factual evidence from the source that can establish it. Obtain a new decision from its authorized holder when the relation requires one.
6. **Match formal and observed claims.** Compare the same action or relation, participants, conditions and time window. Resolve an apparent difference by inspecting its basis, or retain the contradiction and competing explanations. The account distinguishes `agree`, `contradict`, `unknown` and `changed-window`; the worked procedure below explains their use.
7. **Return a bounded account or a specific gap.** Include participants or burdens whose omission could change the finding or the decision, the supported result path and its uncertainty. Use OCE.10:4.1–OCE.10:4.3 for a consequential participation gap, including its participant explanation and discriminating contrast. Stop when the account supports the receiving use or exposes the precise missing contribution. Reopen the affected claim when a new occurrence, source edition, participant account, provider condition, authority decision or service result defeats it.

##### OCE.2:4.1.1 - Turn an episode into a result path

Choose the episode from the receiving question. For a delayed acceptance decision, begin with the evidence that acceptance needed; for an unreliable service return, begin with the result the service user could or could not use. A conveniently documented meeting is a useful starting point only if it connects to that result. An ordinary completed episode can expose the usual path. A relevant exception, failed attempt or other contrast can expose a condition concealed by success. Neither is a statistical sample of the whole organization merely because it is concrete.

Follow the result using the permitted evidence that bears on it. A rule can establish what was required, revisions can show which version was supplied, and a dated trace or direct observation can establish use or a decision. If a material fact about the work remains uncertain, seek evidence from the service, observation or knowledgeable participant that can establish it. For a person’s experience or hidden burden, ask about their episode. What did they need, receive or use? What happened when it was missing or unusable? Corroborate a consequential link where warranted, or state what remains unknown.

For each link, identify the action and the evidence for it. Who supplied what, who received or used it, and which return, if any, changed the result? See §5 for a path that can be recovered only in part. Follow the route the evidence supports, including any exception that matters to the question. If a contribution serves two receiving uses, keep their different conditions visible. Use `B.1.5.EW` to settle whether an observed action is part of the encompassing performance or supplies separate support; temporal order alone does not settle that connection.

For each consequential link, inspect what the evidence establishes. A repository entry can establish that a version was present; it does not by itself show who interpreted it or whether a receiver used it. A decision record can show an issued result; the effective rule or delegation supplies its authority basis. A participant can explain an undocumented action; another trace or participant may corroborate, qualify or dispute that account. Write the supported claim at this stage, including a reported but uncorroborated action when that is all that is available. Keep a missing link visible instead of completing the expected route from the procedure manual.

##### OCE.2:4.1.2 - Match claims and resolve only consequential differences

Translate the relevant formal statement into the same concrete question as the observation. A claim about assembling a result can agree with one about supplying an input to it (§5). Ask which action, result, participants and conditions each sentence names before marking contradiction. A policy that applied before a temporary delegation and an observation after it form a `changed-window` pair until the effective window is recovered.

For the same case, what does each account say was required, permitted, available or actually done? Where they disagree about a fact, inspect the sources that could settle it. A rule, a dated transaction or an affected participant’s account can each answer a different part of the question. A newer chart is not automatically stronger than a dated transaction; an event log is not automatically stronger than the rule defining authority. Record which claim changes and why. If the evidence supports supply while leaving open whether the recipient used it, that use remains `unknown`. If the rule requires acceptance before release and the record establishes the reverse order, mark the departure as `contradict` at that scope. The rule can be in force and the record of its breach accurate. If two records instead assert opposite orders for the same acts, return to the evidence for each before deciding which order occurred. Check the dates of the acts themselves, which can differ from the dates of entry. Investigate the explanation and consequences separately.

Keep alternative explanations when they affect the requested finding or the choice of repair. Trace the expected result back to the contributions and access it needed. Where the evidence leaves a step open, consider both a difference in the work and a gap in the account of it. What would each explanation lead you to expect at that step? Look for evidence there or in a comparable episode (§5). For a participation question, use OCE.10. For resource access, check what was reserved or otherwise made available and whether the intended user could use it at the relevant time. Seek evidence of any commitment or decision in force then. Leave the past claim open if the evidence is insufficient. Approach the appropriate parties separately if further work needs a new commitment or decision. A majority of interviewees agreeing does not remove contrary evidence, and a disagreement need not prevent an account that honestly preserves it.

##### OCE.2:4.1.3 - Stop in proportion to the decision

Ask which unresolved claim could change the answer, its limits or the next decision. Carry out any required checks. For a further optional permitted observation, weigh what you could establish against retrieval, participant effort and delay (see `C.11.DUA` if that appraisal is difficult). A sufficient existing result can end the inquiry. If you need only the boundary for comparing concepts and the remaining explanations support the same boundary, carry them into OCE.3 and stop. If a missing authority basis prevents an intervention, stop that intervention while preserving the account and permitted design work.

The result can be a few linked claims with a stated missing path. It need not be a census, a complete model, agreement among all participants or an admitted Work occurrence for every observation. Protect personal and commercially sensitive material according to the actual permission and professional conditions. If a source cannot be used, retain the resulting evidence limit; do not fill it with an inference from an unrelated case.

#### OCE.2:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| use boundary | Organization, contribution, receiving question or decision, horizon, selected structures, and exclusions. |
| source evidence | Permitted source or observation, the relation or performance it supports, the work or range covered, relevant time, sensitivity and evidential limit. |
| actual Work | Supported occurrences, performers and their A.13 basis, enacted Methods, time intervals, conditions, containing Systems, associated results and limits; otherwise the observations and unresolved occurrence claim. |
| supplied results and boundary relations | Who provided, received or used what, under which conditions and when. Distinguish what carried the result from the support that made it usable. Give the evidence and status of each claim. |
| position-related claims and assignments | Position establishment/continuation basis when available; otherwise separate description, expected-contribution, eligibility, holder, and assignment facts plus the missing establishment or identity basis. |
| authority, responsibility, resources | The relations the receiving decision requires, with their scope, applicable times, grounds and any unresolved distinctions. Identify particular participants when the finding concerns them. |
| formal/observed comparison | Matched claims with `agree`, `contradict`, `unknown`, or `changed-window`; the reasoning resolving an apparent difference; surviving explanations and any consequence for the requested finding or decision. |
| participation/consequences | Any consequential omissions, hidden burdens, affected-System questions, protection needs or specialist contributions still required. |
| return | Grounded account, any unresolved gaps, conditions for a dependent use of `OCE.3` or `OCE.11`, stopping point and grounds for reopening. |

#### OCE.2:4.3 - What Changes in Practice

Practitioners can identify the Work and relations that answer the question, where formal and observed claims agree or differ, and the limits of the available evidence. If a concept or service decision depends on a missing relation, the account identifies that gap.

### OCE.2:5 - Archetypal Grounding -- PumpWorks Current Relations

The `OCE.1` focus selects `PumpWorks-EngineeringOrg` and weekly evidenced AI-inspection releases while service continues. Recovery is limited to release Work, result supply and use, decision authority, provider service, rig access, and field-service information return.

This example uses the following stipulated inputs. The recovery question is whether weekly package preparation should change its contribution boundaries. The practitioner obtains the current quarterly release procedure, the packages and permitted review records for a routine release R41 and a challenged release R42, the effective safety delegation, a rig-booking extract, and short accounts from the integrator, Electrical contributor and service liaison.

**Start at the receiving use.** The integrator identifies the compatibility claim needed for accepting R42's package. The procedure assigns integrated-package preparation to Software. The R42 review identifies Electrical's report E7, the challenge to it and the corrected report E8. This establishes whose report the review used and that the reviewers received the correction. Direct delivery by Electrical and forwarding through Integration both fit these records. Reproducing the delivery route would require evidence of that handoff. The package could have been assembled under the standing assignment or by a substitute. The two accounts support the same decision to retain Electrical's evidence and a means for corrections to reach the review in the new arrangement. If actual assembly experience determines whom to entrust with the next package, identify the R42 assembler from the package history or a participant who observed the assembly. A separate provider upload uses a shared account. Its artifact is available, while the available record leaves the performer and Work basis unresolved.

**Separate decisions and match windows.** The record contains a safety-evidence acceptance and a later release decision issued by different people. The effective delegation confirms their distinct scopes. The everyday phrase “Safety signs the release” is therefore replaced with two claims. For a meeting held before that delegation became effective, the same authority basis cannot be assumed; that earlier claim remains a separate window question.

**Work through a real mismatch.** The release plan claims rig access on Thursday; the booking extract and the integrator's account show that service diagnostics had exclusive use throughout that interval. Those claims concern the same rig and interval, so access is contradicted although Engineering's general permission remains supported. Suppose the receiving log timestamps arrival on the same clock as the review. Its entry places the field-service fault summary after R42’s review. A later entry time alone could also reflect delayed logging. The liaison reports that a service incident delayed it; the integrator recalls requesting it late. The available records leave both explanations open. Both delays may have occurred. Both justify keeping the information-return relation and its timing visible; neither establishes a general causal bottleneck or poor motivation.

**Choose the next observation or stop.** The request timestamp and the liaison's permitted allocation record could establish when the request was made and what service displaced. For the present concept comparison, either explanation requires an explicit information-return and exception arrangement, so the practitioner carries both forward without expanding the inquiry. A decision to reallocate liaison time would need that missing distinction and the service owner's conditions. The unsampled release families remain outside the account. The table includes further case assumptions about Product’s receipt of information, provider services and the standing of the release team alongside the findings above.

| Selected claim | Formal claim | Observed or current evidence | Current disposition |
| --- | --- | --- | --- |
| integrated-release evidence | Software prepares the integrated package at the quarterly checkpoint | The R42 review with Software used Electrical’s evidence and received the correction | Retain the evidence and correction paths. Who assembled R42 remains open |
| safety and release decisions | “Safety signs the release” | A named safety reviewer issues an evidence-acceptance result; the release director issues the release decision | Preserve two decision and authority relations |
| field-service information return | Field Service supplies quarterly feedback | Product received fault information through the liaison. The R42 summary reached the review too late | Retain the delivery path. Completeness, timeliness across reviews and use by Product remain open |
| provider contribution | Provider supplies inspection models | Provider supplies model artifacts and remote support; access, exception handling, assurance, and decision authority differ by case | Recover each supply, service, access and authority relation separately; a claim that both parties form one organization needs its own basis |
| inspection-rig access | Engineering has the rig | The rig is shared with service diagnostics and unavailable in some release windows | Resource presence is supported; decision-window access is not |
| “release team” | A cross-functional release team performs releases | No maintained team assignment or position-establishment basis is supported; named people contribute through several assignments and coordination occurrences | Keep the phrase as a view label; recover holders, assignments, Work, and authority separately |

The account records sampled occurrences and source windows. Organization capability and causal-bottleneck claims need additional evidence appropriate to those claims. The rig-access gap, separate safety and release decisions, informal service return, and provider exception path constrain `OCE.3` and a future `OCE.11` decision.

### OCE.2:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| chart realism | Formal reporting relations become all organization relations. | Select each structure needed to answer the question and recover its relations. |
| observation realism | One workaround becomes a stable arrangement. | State occurrence, scope, recurrence evidence, and currentness. |
| title-to-position bias | A title identifies a position, system-role kind, assignment, capability, and authority. | Require the position basis or keep every supported claim separate. |
| carrier-as-relation bias | A meeting, ticket, API, or document becomes the contribution relation. | Name participants, direct predicate, result or content, conditions, and carrier use. |
| deviation-as-defect bias | Any formal/observed mismatch is called resistance. | Ask what result and consequence the difference produces. |
| complete-model bias | Recovery expands until every relation is mapped. | Stop when the account answers the question or identifies the consequential gap. |

### OCE.2:7 - Conformance Checklist

- [ ] The account names the receiving question or decision, horizon, selected structures, and exclusions.
- [ ] The evidence supports the effective relations, particular performances or range covered by the receiving question. An account of an episode traces its consequential links and gives the time window and evidential limits.
- [ ] Actual Work is separate from plans, routines, process descriptions, and reports.
- [ ] Contribution supply, information use, material transfer, decision, service provision, access, and coordination remain distinct.
- [ ] A position claim has an establishment/continuation basis, or only its separately supported neighboring facts are recorded.
- [ ] Job title, position, system-role kind, holder, assignment, capability, responsibility, participation, and authority remain distinct.
- [ ] The grounds establish the authority or access that the decision relies on at the relevant place and time. Evidence that a qualified duty officer was available can settle an availability question while leaving the officer's identity open. Identify the participant when assigning a particular action or determining the scope of that participant's authority.
- [ ] Formal/observed differences have explicit status and are not judged by mismatch alone.
- [ ] An unresolved difference is retained with its competing explanations or missing basis; further inquiry is justified by what it could add to the finding or decision.
- [ ] The account answers its question or states the consequential gap. Where a design depends on the account, it identifies the applicable constraints.

### OCE.2:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “The org chart is the as-is architecture.” | Recover the Work and direct relations needed for the question or decision. |
| “The process map proves this is how work happens.” | Take a step or handoff the claim depends on. Look for evidence of what actually happened, who was involved and when. For a handoff, check what reached the next participant and what they did with it (§4.1.1). |
| “The product owner owns the decision.” | Recover the authority or ownership relation; the word “owner” supplies neither. |
| “Everyone works around the process, so adoption is low.” | Identify the observed difference, its result and any burden. Keep its cause open where the evidence permits several explanations. |
| “We need a complete digital twin.” | Recover only the structures and currentness that the receiving question requires. |

### OCE.2:9 - Consequences

The baseline can support concept generation because claims are tied to subjects, relations, evidence, and windows. It can also preserve valuable informal contributions that a target design might destroy.

The cost is plural representation. Contribution, authority, Work, access, and information-use structures may need different views. Where they differ, the account can show which work, right or resource relation each view captures.

### OCE.2:10 - Rationale

Ground each claim in evidence of the relation or performance it concerns. Effective authority or cover can be established before anyone acts (§4.1). Separating formal and observed claims makes discrepancies inspectable. Requiring a position-establishment basis prevents a title or description from becoming an organization object by wording alone.

### OCE.2:11 - SoTA-Echoing

**Practice question.** How can a practitioner obtain a bounded current-organization account from heterogeneous permitted records and participant explanations, including disagreement and missing evidence? Use the effective terms and evidence of availability for a question about standing authority or cover. For a claim about a performance, use the episode reconstruction in OCE.2:4.1.1–OCE.2:4.1.3. Follow a needed result through supply, use, decision and exception; match formal and observed claims at compatible scope and time; resolve only consequential differences and preserve the rest. `A.22`, `A.6.REL`, `A.2.1`, `A.13`, `A.15.1` and `B.1.5.EW` supply the distinct structure, relation, assignment and performance operations. The source-to-account connection is the OCE synthesis.

The serious alternative considered here is an experienced practitioner organizing a trace/interview walkthrough with [Albert's activity, decision and legal-entity perspectives](https://doi.org/10.1007/s41469-023-00152-y) (2023 online/2024 issue). Albert supplies those perspectives and explains their different implications; the trace/interview combination is specified here as a practical comparator, not attributed to that paper as a complete protocol. Both answers use the same available episodes, permitted documents and bounded participant access. The alternative can expose a structure absent from the chart and may already supply an adequate account. Such a result can be used directly.

The selected OCE answer makes the intermediate inferences explicit for a reader who must construct the account. In OCE.2:5, package assembly and evidence supply cease to look contradictory, the rig claim is matched to its actual interval, and a late request remains a rival to service displacement. Those distinctions affect different possible repairs even though the same high-level organization views could describe all of them. The added cost is matching claims and returning to a source where a consequential uncertainty remains. In this case the matched rig interval and the two open explanations can already support the next comparison.

**Adopt** Albert's plural perspectives; **adapt** their use in OCE.2:4.1, steps 1 and 4, to structures relevant to the requested account or decision; **reject** a requirement to recover every perspective before retaining a useful observation. The paper acknowledges other structures and permits a sufficient single perspective. OCE.2:4.1.2 adds its own formal/observed comparison, while OCE.2:4.1.3 prevents that precision from becoming an organization census. When the missing link concerns participation, OCE.10:4.1–OCE.10:4.3 supplies the episode/participant/contrast inquiry; its result is reused at that narrower scope.

The [work-design review by Fraccaroli, Zaniboni and Truxillo (2024)](https://doi.org/10.1146/annurev-orgpsych-081722-053704) supports **adapting** the account to actual work characteristics and affected-person outcomes, reflected in OCE.2:4.1, step 7. It supplies no authority or capability conclusion for the organization being examined. [Grote et al., ISSE 2025](https://doi.org/10.1109/ISSE65546.2025.11370103), is an abstract-only contribution-bundle cue here: it can prompt investigation beyond job titles in step 5. The full method and results have not been established in this comparison, so that cue neither proves local assignments nor ranks a workshop method against this reconstruction. A fuller applicable treatment could change the comparison.

Reopen when the method loses a consequential informal contribution, cannot keep incompatible source windows apart, demands more inquiry than the receiving question can justify, or a developed rival supports the same distinctions with less total reconstruction work.

### OCE.2:12 - Relations

- `OCE.1` supplies organization, contribution, Work/capability questions, affected-System gaps, authority boundary, and horizon.
- `A.22` governs selected structure identity; direct relation patterns govern supplied-result, assignment, authority, access, information-use, transfer, service, and coordination claims.
- Use `A.13` for the performer basis, then `A.15.1` for actual Work; use `A.2.1` for assignments. Support each claim required for the finding or decision.
- `OCE.5` governs organization-position identity and descriptions; `OCE.6` governs holder assignments and enabling relations. Until their needed result is available, record the missing position-establishment or identity basis rather than inferring a position.
- `B.1.5.EW` explains constituent/encompassing performance when needed; `OCE.10:4.1–OCE.10:4.3` supplies the participation-gap inquiry; `C.11.DUA` appraises additional inquiry when its worth is unresolved.
- `OCE.3` consumes the grounded Work and direct-relation account. `OCE.11` consumes it for change/continuing-Work coexistence.

### OCE.2:End

## OCE.3 - Generate and Compare Organization Concepts

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a **bounded organization-concept comparison** stating how alternatives differ in contribution, Work, assignment eligibility, authority, resource access, information use, service, coordination, capability, provider involvement, coexistence and burden; which participant contributions or missing voices matter; the supported comparison, any decision made or reason to stop; and evidence that reopens the comparison.

### OCE.3:0 - Use This When

Use this pattern when you are considering a new service or designing a new organization. Use it too when a present arrangement, target operating model, team structure, reporting change or provider proposal seems inevitable. What else could serve the same use? What would centralizing a decision make possible, and what could it prevent?

Begin with the contribution you need and the organization you propose to create or change (OCE.1). Use OCE.2 or equivalent evidence for the work and relations that already exist. For a new service find out what recipients could accomplish without it, including any ways they already help themselves. If the use itself is new, state what you are assuming about it. Reuse a sufficient comparison. Identify which missing grounds limit a particular option or prevent a choice.

A bounded question can be how to let contributors act independently while their results still fit, how to give a unit an economic mandate, or how to organize inquiry when the tasks and best methods are not yet known. Recover the intended contribution or worthwhile problem, the permitted scope of inquiry and the conditions that any candidate must respect. Enough knowledge to compare a next arrangement need not mean a complete future task plan. Use the coordination derivation in OCE.3:4.1.1.1 when the current arrangement leaves this choice unexplained; an already adequate division and coordination of work needs no redesign.

A first result can be a small set of materially different organization concepts, a supported comparison or a specific gap that prevents one. Describe each concept with its assumptions, supporting evidence, relevant participant knowledge or gaps, trade-offs and authority conditions. A rejected concept remains useful when it exposes a hidden contribution or burden.

Use `OCE.4`–`OCE.8` for further design, positions, assignments or choosing an arrangement. Use `OCE.9` where the task is to realize a selected configuration. Authorization, capability, adoption and observed effectiveness each need their own basis.

#### OCE.3:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| organization concept | A possible organization configuration described far enough to answer one decision. Its Work and relations remain possible until realized and observed. |
| concept alternative | A materially different way to satisfy or revise the intended contribution, including repairing the incumbent configuration. |
| selected structure | Constituents and relations selected for a comparison use, such as contribution, Work, assignment, authority, resource-access, information-use, service, coordination, or capability structure. |
| view | A description produced under a viewpoint. Project, process and case viewpoints ask different questions; charts, maps or models can present the resulting descriptions. |
| bounded generation move | The OCE.3 move that varies decision-bearing relations through incumbent repair, changed specialization/contribution/authority, and boundary/provider or human–AI alternatives, then stops at a small serious set. |
| participant contribution | Evidence or a proposed alternative supplied by people or other Agents whose knowledge of actual Work, burden, authority, safety, service or providers can change the set or comparison. Participation is not consensus or veto. |
| concept assumption | A claim that must hold for feasibility or worth but is not established. |
| coexistence and change burden | The demands and risks of changing while continuing Work shares the same conditions. These include learning and migration effort, provider and governance demands, service interruption, opportunity costs, and the effort or risk of reversal. |
| organization-concept comparison | Alternatives, criteria, evidence, uncertainty, consequences, decision or stop, and reopen conditions. It can inform a target-organization decision. |

A concept describes an organization and its possible relations. Name the people or other systems expected to enact the relevant roles, the capabilities they need, the methods they can use, and the agreements or decisions that would make their contributions available. A role name does not supply a capable holder; knowledge of a rule does not establish commitment to act under it; an agreement does not perform the work. A shared aim or belief can guide the selection of different methods without itself becoming one method.

### OCE.3:1 - Problem Frame

Organization concepts arrive with persuasive forms. Charts foreground reporting; team topologies interaction; provider proposals service boundaries; process views recurring contributions. Each can expose a question, but none contains every authority, capability, resource, contribution, or consequence relation.

Concept generation must vary decision-bearing relations rather than redraw one configuration. Compare retaining or repairing the incumbent where either is credible. Seek knowledge of work or burden that the available evidence omits from the participants who can supply it.

### OCE.3:2 - Problem

A favored concept turns evidence collection into confirmation. Practitioners compare names instead of relations, infer capability from a proposed position, infer authority from hierarchy, and hide the burden of continuing service.

Several diagrams may still be views of one concept. A serious alternative can expose the assumption behind a preference. A participant’s knowledge matters when the preferred design relies on conditions the available evidence leaves open.

Coordination can also remain unexplained inside an apparently complete concept. A common goal, trained team, interface specification or manager is named, yet no one has established which decisions it makes compatible and which still require clarification. More meetings may then repeat known information while a resource conflict or incompatible result goes unresolved. Conversely, a blanket demand for agreement can suppress useful independent initiative.

### OCE.3:3 - Forces

| Force | Tension |
| --- | --- |
| Diversity | Serious alternatives reveal assumptions, while decorative variants waste attention. |
| Comparability | Shared concerns aid comparison, while concepts allocate contributions and burden through unlike structures. |
| Participation | Actual Work knowledge can change alternatives, while participation can be burdensome, unsafe, or outside authority. |
| Novelty and continuity | New relations may unlock capability, while incumbent relations carry memory, authority, and service continuity. |
| Product/organization alignment | Mirroring can reduce some coordination, while one-to-one correspondence is contingent. |
| Decision speed | A bounded selection is useful, while scalar scores create false precision. |
| Independence and fit | Local choice uses situated knowledge, while its effects must remain compatible with other contributions and shared constraints. |
| Preparation and adaptation | Prior rules, knowledge and commitments can reduce later coordination, while their applicability can change during the work. |
| Joint discovery | Combining different knowledge can make a new contribution possible; removing every dependency can remove that possibility with its coordination cost. |

### OCE.3:4 - Solution

*What must become possible? → How could we do it? → Which roles would the work require? → What can we do with the present division of work? → What could another division make possible? → What can each contributor decide? → Whose commitments and what preparation would let their choices work together? → What would reopen the comparison?*

Generate a small decision set by changing the relations that matter to the contribution. Compare with what is possible now. Keep a suitable current arrangement among the options. Vary specialization, authority, allocation, access, coordination or the use of providers and automation where that could change the result. Use available knowledge from affected participants and seek further input where it matters. Stop when the alternatives answer the commission or further search no longer warrants its cost. Identify unmet needs.

Use `C.17` only after candidates exist, and only for novelty, diversity, value, or comparison characteristics actually judged. Use `C.18` only when retained or open-ended exploration -- including its Archive, Front, descriptors, telemetry or lineage -- is part of the working question. Use `C.11` or another applicable decision Method after alternatives, non-negotiables, uncertainty, and authority are explicit.

#### OCE.3:4.1 - Pattern-Use Unfolding

1. **Bound the comparison.** Identify the proposed or existing organization, intended contribution, authority to decide, horizon, present possibilities and conditions that must hold. Which gaps in what you know can you tolerate?
2. **Explain the need before choosing a form.** Use §4.1.1 for a new service. For existing work use OCE.2 to find which contribution is delayed, unusable, missing or unnecessarily burdensome, or which new possibility the participants may be overlooking, under which conditions, and which explanations remain possible. Name the relations that a change could affect. Preserve the product/service, authority, protection and continuing-work conditions against which a candidate must be compared.
3. **Choose bounded participants.** Use available accounts of work, burden, local adaptation, authority, safety, service and providers. Ask a participant for further input when it could materially improve a candidate or its comparison. Record consequential missing voices and protection limits. Participation and decision authority have separate grounds.
4. **Construct combinations from the contribution needed or the difficulty you found.** Use §4.1.1 to connect contribution, specialization and allocation with the information, decisions, participation and support that would make each candidate work. If an arrangement already exists, consider keeping it and any credible ways of repairing it. Generate plausible alternatives by changing specialization, contribution, authority or external provision, including human–AI arrangements where relevant. Explain how each combination could supply the contribution or remove the difficulty and what could defeat it. Set aside variants that change no live assumption, result or criterion.
5. **Decide whether retained exploration is current.** For a one-time small decision set, proceed without Archive/Front apparatus. Use `C.18` only for retained or open-ended exploration; use `C.17` only to characterize candidates already present.
6. **Describe the whole candidate at the needed grain.** Use C.32:4 for the candidate palette, with the organization-specific reasons developed below. Name the selected structures, changed relations, expected gain and loss. Use a chart, map, scenario, prototype or mathematical model where it helps answer the question. Try changing a condition the account leaves out, such as when an expert is available. If that could defeat the arrangement, restore the distinction or qualify the conclusion.
7. **Expose feasibility assumptions.** State required capabilities, effective authority, resource access, provider commitments, product/service claims, participation conditions and continuing-service constraints. Use the direct suppliers in §4.1.2 for a still-missing combination, replacement or coexistence result.
8. **Compare contributions, interactions and burdens.** Follow §4.1.2 through a condition that can defeat the proposed mechanism. Retain useful parts, revise the combination or reject it. Compare intended contribution, coordination, resilience, affected-System consequences, participant burden, service interruption, reversibility and uncertainty without hiding unlike outcomes in a score.
9. **Choose, narrow, probe, or stop.** Return a supported comparison or recommendation to its recipient. Make a choice within the applicable authority, retain a tie or identify the missing contribution that limits selection. A selected concept remains proposed until its relations are established.
10. **Return constraints and reopen evidence.** Supply the selected questions and assumptions to downstream patterns and name observations that reopen them.

##### OCE.3:4.1.1 - Derive an organizational combination

**What if there is no service yet?** Start from a change or continuing condition that matters in use ([A.1.STM §4.1.1](https://fpf.tools/A.1.STM:4.1.1)). Trace the intended work to the first step that could depend on that contribution. Compare what the recipient could achieve there and afterwards with and without it, using the plans, commitments and evidence available. Use the difference to set a test for success. Look for work that already produces the needed effect, even in a different service. Involve recipients and practitioners where participation is due or where their knowledge could change the account, for instance by revealing another way to achieve the result. Follow the subject through that work and trace each input back to its source. Within the intended uses, try changing an input, timing or other circumstance the action relies on. If the usual response could now fail, trace the failure to the contribution that would be missing. Try changing how or when it is supplied. Identify who could tell in time, act and check the result. Keep an untested route a proposal.

**Derive the roles from each practice.** Name each role by the work it contributes. At each step identify what its performer must know how to do. Separate choices left to that role from decisions or inputs it must obtain from others. Check the authority and competence needed for each. Follow a disputed result back to whoever could examine and correct it. If two contributions must be independent, keep that condition. Try another way of producing the effect. Which roles disappear, arise or change? If the means are still unknown, design the inquiry below.

**For an existing service** establish what the receiver needs, under what conditions and how contributors try to obtain it. What prevents or burdens that contribution? Keep an explanation that remains uncertain as a hypothesis. If the difficulty is merely a missing permission or an isolated execution error, repairing that condition may be the serious incumbent option. Larger regrouping needs a reason that the local repair leaves unanswered.

A design can meet today's promises and leave no way to propose a better service. Start then from an effect the customer needs. What other way of producing it would require contributors to reconsider decisions they now take as given? Try the assignment and communication changes in [OCE.7 §4.0](https://fpf.tools/OCE.7:4.0). Bring back which alternative each arrangement lets the designers consider and what it would take to investigate it. If the question is how to find a possibility in the first place, use the initiative branch in §4.1.1.1.

For open inquiry, the current arrangement may concern how participants notice difficulties, choose investigations or obtain help, while the method for the future contribution remains unknown. Explain that current work and the unanswered question. Compare candidate arrangements for making the inquiry and subsequent method construction attainable, without inventing a complete task sequence in advance.

**Find the contribution that would make a difference.** Follow the receiving result back through the necessary work, using `B.1.5.EW` if its constituent connections are unclear. Where a name hides what the supplier does or what the receiver needs, obtain the professional account of both. At what step could the receiver first be left without a usable result? Which missing decision, capability, information or means could explain that difficulty? Check the timing of corrections as well as delivery. What could participants achieve without forming a new unit? Identify the smallest change worth comparing with a different division of work (§5).

**Give a reason for grouping and allocation together.** Use the specialization reasons and contribution-crossing specification in `OCE.4:4.0–OCE.4:4.1` to develop the candidate. Close, frequent mutual adjustment can favor bringing contributors together around a result. Scarce expertise, shared equipment, professional development or independent judgement can favor retaining a specialization and improving its contribution to several receivers. Compare those reasons in this case. Name who would supply each needed result, who would receive it, and how an unusable result returns. A proposed group with an unfilled contribution remains incomplete. C.32:4 supplies functional allocation, retargeting and bearer-feasibility repairs when needed. The draft concept can be refined through OCE.4; a full contribution-architecture decision need not precede generating it.

**Make information and decisions fit that allocation.** Ask what each deciding participant would need to know, when it would arrive and who could respond to an exception. If knowledge stays distributed, alternatives include supplying it to an integrator, enabling local decisions under compatible conditions, or changing the work so that fewer decisions need joint information. Choose a candidate reason, not a universal preference for centralization. Keep safety acceptance, release, resource allocation and other independently governed decisions separate where their bases require it. Grouping people together does not change those bases. Use `OCE.7` and `C.32.CONWAY` when product/service and organization choices constrain one another; retain a justified mismatch.

**Make participation and support fit the expected contribution.** Ask which accepted work a contributor would have to interrupt, which local success criterion the contribution might conflict with, and what access, capability, response or protection it requires. Obtain OCE.10's account when a participation difficulty needs explanation. Find who could alter the competing assignment, how the joint work would count and which obligations must be preserved. Establish the authority and commitments needed for each change. Compare using an existing capability with developing it or securing the contribution elsewhere. OCE.11 provides the shared service and change conditions when the same people or support would be occupied.

**Explain why the combination could work.** Follow the proposed change to the first decision or action it would enable. What could the next participant then do in time? Continue to the receiving result, keeping any separately required judgement with its holder. Which changes would lose their effect without one another? Name the difference we could observe and a condition under which it would disappear. This gives us a proposed explanation to challenge in §4.1.2. Evidence of the actual effect still has to come from use.

Generate another serious combination by changing a consequential premise of that mechanism. Retaining specialists with a reliable crossing, grouping recurring contributors around a receiving result, and obtaining a contribution from a provider can respond differently to scarcity or delay. A provider/AI branch is useful only when a plausible supplied contribution exists; OCE.8 develops the complete work arrangement. A cosmetic reporting change that leaves the causal difficulty and relevant relations untouched adds no alternative.

###### OCE.3:4.1.1.1 - Derive coordination and the scope of independent decisions

Coordination makes separately undertaken contributions fit in the receiving work. Start from the decisions and dependencies that need this fit, then construct the combination of advance preparation and interaction during performance. The same organization can use different combinations for different contributions. A familiar name for a coordination mechanism helps recall a possibility; it does not determine the combination.

**Find what another contribution can change.** Follow one consequential receiving use through the current or proposed work. Ask which result, timing, resource use or decision by one participant can change what another must do, whether their result can be used, or whether a shared condition remains satisfied. Use evidence of the dependency, including applicable specifications, observations and earlier accounts. Consult the relevant participants or subject practice when needed to establish it. Check for a common state that either contribution can alter and for competing claims on the same capacity, even where the specified outputs fit. Preserve the direction and occasion of each material dependency instead of assuming that everyone depends on everyone in the same way.

Distinguish a dependency of results from a participant's need to anticipate another participant. If a receiver can wait for an accepted input and choose its own action afterwards, the input relation need not require continuous negotiation of both parties' work. If choices must be made simultaneously, information arrives too late, or a participant must commit before another's action is observable, the arrangement needs a usable expectation, a shared decision, or a change that removes the need to decide blindly. Changing the sequence, separating a shared resource or making a result independently usable are candidate changes, with their own delay, cost and consequences. A claim that the dependency has disappeared needs the relevant technical and resource grounds.

**Recover the knowledge and agreement needed before each decision.** Try the decision with only what that participant could know, count on or change at the time. Vary another participant’s choice within the agreed limits. If the original decision could now fail, test whether a common response, a commitment or timely notice could remove that risk (§4.1.1.2). The answer might be an input's meaning and tolerances, another role's expected contribution, a confirmed capacity interval, an applicable response rule, or a limitation that requires a joint decision. Knowledge of all other participants' internal methods is usually unnecessary. Complementary expertise can remain different while the participants understand enough of one another's contributions to combine them.

Separate knowing what another might do from having their commitment, and separate both from knowing who can authorize a change. An accurate prediction of refusal does not make a contribution available. Likewise, communicating an incompatible demand more clearly does not reconcile it. Use OCE.4's result crossing to obtain the required supplied result, receiving conditions and exception return; check evidence for the authority and resource conditions on which reliance depends. Obtain a missing grant or commitment from its holder. Keep proposed conditions distinguishable from conditions already effective.

**Whose agreement would suffice?** First let each party exercise every choice still open to it, including refusal where permitted. For one way of organizing the work, trace each possible failure to the choices that would allow it. If commitments only rule out courses of action, every course that would defeat the plan must be ruled out by the agreements taken together. Check that each promised demand and outside contingency is still covered. An agreement can exclude a participant's refusal only if it binds that participant to act and the ability to act is secured. It cannot dispose of an equipment failure by forbidding it. If the plan remains executable for every required case on the information available at each decision (§4.1.1.2), and every course left open succeeds, the agreements suffice for that plan under these conditions. Compare the agreements that would suffice for different plans ([C.40.JF §4.3](https://fpf.tools/C.40.JF:4.3)). If obtaining a commitment would itself take time, disclose information or change what a participant can do, include those effects and test the revised plan.

When the decision-specific knowledge is missing or inconsistent, use OPS.4:4.1 in the Operations Management Principles Framework to obtain current claims, grounds, uncertainty, permissions and participant views for those decisions. Bring that account back to the candidate. Different views may suffice; copying one dashboard to everyone neither creates the necessary interpretation nor gives everyone the same decision rights.

**Test the scope left for independent choice.** Identify the proposed range of decisions left to each participant. Use the relevant subject and resource grounds to establish where the resulting contributions remain usable together and the shared conditions remain satisfied for every combination that can result from exercising those freedoms under the same conditions. Challenge the account with a consequential different choice that another participant is actually permitted and able to make. If it defeats the result, identify what needs to be constrained, known or jointly decided. If the grounds support only a narrower range, retain independence there. Justify the range by the constraints that hold across it. A single successful example generally establishes only the tested case. A consequential unknown remains an assumption to investigate or a limit on the permitted use.

State what can be chosen locally. A producer may choose a technique if the recipient can rely on the result and timing alone. An organizer may choose a subject within an agreed purpose but still need the host's permission to offer a venue. Give an integrator just the decisions needed to resolve a conflict. Contributors can keep a routine handover and settle an exceptional question together. Stop here if the grounds already settle which choices can remain independent.

If the range is still open, fix the preparation and the decisions already made. Consider a single occasion with finitely many choices on which each participant can take any option offered to them, independently of the others. Fix the response to each combination for now. Start with the full offer to each participant. For each possible combination that would fail, withdraw at least one of the choices in that combination from its holder's offer. Otherwise they could still choose it together. If restrictions only remove combinations and each participant retains a permitted choice, excluding every failure suffices. Try the different ways to exclude them. Retain the offers that preserve the required freedoms and compare the burdens. If all the choices in a failing combination must remain available, try a different response or preparation, or find a decision the participants could make together. Repeat the comparison for each alternative. See §5.1.

Must particular **combinations** remain possible? Each holder must retain every choice they need in any of them. Try mixing those retained choices first. If a mixture fails, no further restriction on individual offers can both remove the failure and keep the promises. Try entrusting some decisions to a group. If a local choice is promised without saying what the others would do, try the different ways to complete it. Let each group offer the bundles it needs in the promised combinations and test mixtures across groups in the same way ([C.31.IA §4.4](https://fpf.tools/C.31.IA:4.4)). Obtain the decision procedure, time and commitments for choosing a bundle together. A common condition settled in advance may suffice for the rest of the decisions.

Establish separately what each participant can decide on the information available at the time. A right to respond after learning another's choice can allow a different range. Use the tests for one holder and for several holders in §4.1.1.2, starting at ‘Test a feasible decision under divided rights’. Physical compatibility, protection, resource availability and authority can limit independence for different reasons.

**Construct advance conditions together with a way to handle what remains uncertain.** For recurrent situations that participants can recognize, a shared procedure can specify actions and handovers. It reduces repeated choice when its conditions hold. Use OPS.2:4–OPS.2:5 to obtain a usable operating method and a bounded exception rather than extending the procedure to a situation it cannot handle. An agreed result specification instead leaves more choice of internal method when compatibility can be established from the supplied result and its conditions. Obtain the needed result and return conditions through OCE.4 and the product/organization compatibility through OCE.7; a specification does not erase a shared state, resource conflict or regulated process condition.

Where experienced participants need to anticipate complementary contributions rapidly, preparation can make their interaction intelligible without detailed instructions on every occasion. Use applicable preparation already available for the interaction. Technical services may rely on an agreed specification and a qualified exception handler. When people need preparation, HCD.22:4.2.1 in the Human Capability Development Principles Framework helps prepare for the whole episode, complementary roles and an important exception. Include the supported capability and its conditions in the concept. Similar certificates or identical vocabulary do not establish that these particular holders can interact under the proposed conditions. Training need not make their professional knowledge interchangeable.

For work whose next significant choices cannot be specified in advance, provide interaction where the relevant knowledge can meet. Participants may adjust directly, or an integrator with suitable information, time and decision power may coordinate particular decisions. Identify the purpose of the exchange. Participants may need to resolve a compatibility question, reconcile two uses of a constrained resource, interpret a new observation or revise a shared expectation. Determine which information must reach whom and in time for which decision. A shared meeting is one possible means; an established exchange can be sufficient. Keep independent acceptance and other separately governed decisions with their legitimate owners.

Combine the measures by decision. Walk through the same case with and without the proposed preparation. Mark where someone still has to consult a colleague, where they can now act alone and where even preparing to act needs a new exchange. Compare changing the dependency itself with supporting more interaction around it. Count preparation and maintenance as well as communication during performance.

**Use shared purposes and norms to support initiative where tasks remain open.** A common direction can let participants notice opportunities, choose a contribution and devise a method without waiting for a central task list. Which need or possibility matters to the recipient? Why could a proposed contribution help? Which consequences are unacceptable and which uncertainties call for inquiry? STR.5:4.3–STR.5:4.4 in the Strategy Principles Framework supplies this direction and its use in discriminating proposals. If participants are still deciding what to do together, [bring their aims and offers into that choice](https://fpf.tools/LDR.5:4.1). [Whose lead do they accept on each question?](https://fpf.tools/LDR.5:4.4) Bring back the grounds for a particular initiative, its open questions and the conditions under which it would no longer fit. Shared slogans alone cannot perform this selection.

Allow a participant to propose an unanticipated task or a different way of obtaining the contribution. Use [C.40.DC §4.3](https://fpf.tools/C.40.DC:4.3) to find a different source or use of an effect the work depends on, and C.39 to construct or obtain a missing method. For continuing development use C.40.OD to notice difficulties and opportunities, question the problem, develop worthwhile challenges and continue from results. Who could initiate such a change? What knowledge, time, means and authority would they need before anyone assigned it? See §5.2.

Initiative can proceed with the participant's available capability and resources under the effective conditions on their use. When it would change a shared interface, consume another party's resource, create a joint obligation or affect protected work, obtain the corresponding contribution or decision before relying on it. Shared purpose does not require one employer or a common budget, but neither does it establish another participant's consent. In wider exchange, ECO.8:4–ECO.8:5 in the Economic Reasoning and Coordination Principles Framework supplies the boundary between direct cooperation and contractual or rule-based contributions; use its adjustment to avoid promising voluntary help where a paid commitment is needed, or removing discretionary help on which the work depends.

For a norm to support such initiative repeatedly, participants need a way to learn its meaning from actual choices, challenge a poor application and maintain it when conditions change. If the arrangement lacks the necessary participation or cultural support, use OCE.10 to identify the condition and a supported response. The result may preserve a norm, alter its supporting conditions or expose an incompatible incentive. Agreement on a desirable direction, willingness to contribute, competence and available means remain distinct questions.

**Make the combination actionable and revisable.** For each serious candidate, explain which prior conditions allow which independent decisions, which remaining decisions require interaction, and what observation or exception returns a decision for reconsideration. Reuse ordinary agreements, established practices and available preparation that already provide these conditions.

Compare alternatives for the same use and period. Include what recipients could do without the proposed service. Where an arrangement already exists, compare keeping it and any credible repair. Include displaced work, specialist scarcity, preparation, latency, lost local information, upkeep and the cost of a wrong assumption. Shared goals can coexist with conflicting rewards; correctly anticipated actions can still fail to produce the required whole. Bring those failures back to participation, contribution and resource design rather than prescribing more communication by default. Use OCE.3:4.1.2 to challenge the whole combination and retain ties or a justified stop.

After selection, LDR.4:4.5–LDR.4:4.7 in the Leadership Principles Framework can obtain the effective decisions, actual commitments, mutually visible start and first useful handover when those contributions are missing. Refer a missing commitment or decision to the party able to provide it. OCE.9 governs realization of the selected organizational concept. Neither the comparison nor its shared explanation makes the proposed arrangement actual. During later use, a changed dependency, failed expectation, new capability or changed receiving need reopens the affected choice. Successful delivery can also reveal a new development possibility; it does not require freezing the arrangement or automatically launching another change.

###### OCE.3:4.1.1.2 - Make an economic mandate work through actual authority

Use this branch when a proposed arrangement changes who may shape an offering, commit resources or bear its economic consequences. Begin with the product uses and obligations from OCE.1 and the actual rights recovered through OCE.2. A familiar label is optional; the needed result is a workable allocation of decisions and means.

**Recover the mandate by decision.** Establish who can form or change the offering, accept a request, promise its result and timing, choose means, incur costs, and decide continuation or termination. Identify who can accept the supplied result and who can amend an existing obligation. Rights can be divided among a unit, product leaders, procurement, finance and the containing organization's governing body. State the limits and the way their decisions combine. A missing decision right remains a missing condition; it is not repaired by calling someone the owner or entrepreneur.

**Connect means and incentives to that mandate.** Compare what the unit is expected to provide with the available performers, equipment, information, funding and provider commitments. Trace a conflict to the affected uses and consequences. Try raising the unit’s score by changing what it accepts, postpones or passes on. Trace each move to the work others would have to do and what their recipients could then obtain (§5.4). When a decision moves, who would still have a reason to find and report the facts it needs? Compare what the former holder could gain by using the finding before and after the transfer. Would the new terms reward timely investigation, or could someone earn as much by forwarding an unchecked answer (ECO.5 §4.2)? Allow for the cost of finding out and reporting, the value of any remaining local use and any duty to do the work. Include the useful receiving result and displaced burden when designing measures and recognition. Use OCE.10 if a participation difficulty needs explanation; changing a reward formula alone does not establish its effect.

For economic comparison, distinguish shared costs from costs caused by a particular product, attribute material receipts and risks, and identify who bears them. An internal payment finances a contribution; changing its allocation does not create additional customer receipts. Obtain the needed Finance or economic analysis rather than infer profit from a saved departmental budget. A permitted subsidy or exploratory loss retains its purpose, limit and decision-maker.

**Test a feasible decision under divided rights.** The next two tests apply whenever decision rights or information are divided, including when no economic mandate changes. Start with the choice the organization must enable and the conditions the commission covers. Establish whether the holder has authority and means for that choice while other commitments are met. For a promise across requests, account for the permitted combinations. For requests the holder cannot distinguish, try a common response or a first move that leaves time to act on later signals. Repeat at the next choice. A participant who never learns the difference must use the same rule for the cases still possible on that information. For an individual guarantee check every covered request. For a promised share or risk limit test the performance of those rules against the agreed criterion and any individual guarantees. Another participant may be able to tell the cases apart. Use §4.1.1.1 to establish the scope of independent action. In the concept comparison, show which choice that holder could make and which decision would need another holder's authority (§§5.3–4). General agreement by every department is unnecessary when the required rights are already effective. For a service promise in actual operations, use OPS.13 to obtain the supported commitment or the decision still needed, and return any changed organizational condition to this comparison.

When several holders must act, try their responses **together**. For a finite comparison, work out which cases each holder can distinguish when acting, including earlier messages still accessible then. For decisions the organization may settle in advance, try one response for each such group of cases. Where participants remain free to choose, follow every combination their rights allow. Can the same prior arrangements support them all (§4.1.1.1)? Follow the decisions to the receiving result. When you try another rule, work out afresh what each participant could learn under it and which requests could then arise. To rule out the arrangement on these grounds, exclude every combination of response rules available for the job. Finding a successful completion for each holder separately can rely on incompatible actions by the others. If the conflict needs earlier information, identify who could supply it and test the revised timing and cost.

**Choose the arrangement and its local acceptance.** Compare an ordinary service unit, an internal enterprise and an outside provision where they are serious alternatives. Apply OCE.1:0.2's definitions to the resulting relations. A unit with assigned work and a budget can remain the sufficient design. An internal enterprise needs the actual offering, economic obligations, permitted means and attributed consequences together; it can have bounded rights and share decisions. Where several organizations must act together, recover the mutual commitments that would make their joint work an extended enterprise while preserving each participant's boundary and other obligations.

Specify the capability to realize, its acceptance and the continuing obligations. Use OCE.6 to identify effective assignments and enabling relations or obtain what remains necessary from their holders. Use OCE.9 to perform and assess any realization work still needed. A proposal or selected concept remains such until those conditions obtain. Retain a precise unresolved right, resource or product-use assumption when it prevents the preferred arrangement.

**Separate the contributions called entrepreneurship.** Identify the work actually needed: product vision and strategy, appraisal of the firm's economic future, organization design, customer development, financing or fulfilment of commitments. Use a sufficient result from the responsible practice or seek the missing contribution. Check the authority behind any binding decision. Management.Reference:3.2.2 explains these connections. One agent may supply several contributions. For each, establish what the holder of the entrepreneurial mandate can supply or commission. An initiative can lead to an inquiry, a temporary project, an internal enterprise or a separate firm; a sponsor or founder title does not decide which arrangement exists.

##### OCE.3:4.1.2 - Challenge the combination and change it

Bring each candidate's prospective result path and assumptions to the general method that answers the unresolved question. `C.30.ASV:4.5a` distinguishes Method composition, work, information, support and other structures when that distinction changes the design; `C.32.MWA:4.1–C.32.MWA:4.4` combines those accounts and exposes conflict or burden moved between them. Enter C.32.MWA with a prospective case for a proposed organization of Method use. Existing observed relations keep their own evidence; missing Work identity does not become an invented obtaining occurrence.

For a change from the incumbent to a candidate, identify what the organization proposes to replace. It may keep the procedure and change the performer, supplier, authorized decision maker or time at which the result is available. Follow the resulting access, capability, commitments and dependencies through the services affected. When a constituent Method or its implementation would change, use `B.1.5.RS:4` to establish what its encompassing Methods rely on and what the candidate would still supply, including any adapter or fallback. A proposal may change both the way of working and the allocation. Use `C.11.CRC:4` for their effects together under the relevant horizon, scenarios and protected conditions. Reuse a sufficient comparison. OCE.11:4.1–OCE.11:4.3 supplies the time and resource overlap with continuing service.

Can the proposed specialization, allocation, decisions, information and participation jointly deliver the contribution? For each improvement, trace the new demands on each participant needed to bring it about. Which other work could be delayed or prevented? Could a participant meet a local target by withholding the needed contribution? Compare changing a relation or its support, retaining a bounded exception, reducing demand and rejecting the candidate (§5). Include the cost and the authority needed for any compensating policy.

If work moves, what must the receiver still be able to do? In the comparison, assume that help no longer secured could be unavailable. Trace an ordinary case, a missed exception and, where required, the return of work already started. Which grounds, opportunities to practise and means of intervention would move with the work? Use [OCE.4 §4.0](https://fpf.tools/OCE.4:4.0) to change the division if a necessary response would be lost. For a later trial, use OCE.9 to test the capability with the promised support. If a person will need to develop or maintain it, use OCE.18 to arrange the opportunity.

Challenge the claimed independence as part of that comparison. Which conditions still hold for all the decisions participants may now make? Recheck the ones that depend on shared state, the actual holder's knowledge and availability, or resources promised elsewhere. Retain the prior preparation and agreements where their grounds still hold.

Keep a repair of the current arrangement among the options when it meets the need at acceptable burden. Keep a tie established by the rule. Missing evidence can leave the ranking open. Seek further evidence where it could improve the comparison or its use enough to justify the work. If no candidate meets the current conditions, return the specific feasibility or authority gap. Concept comparison can finish with that honest stop; it does not require a workshop, organization-wide agreement or an experiment for every alternative.

#### OCE.3:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| comparison boundary | Organization, contribution, decision, authority, horizon, non-negotiables, and tolerated/blocked gaps. |
| generation account | Intended use, practices and the roles they require, any difficulty and surviving explanations, reasons for each combination and its proposed mechanism; changed relations, any material interaction and any resulting revision or rejection; generation stop and any conditional `C.18` use. For a coordination choice, prior conditions, independent decisions and remaining interaction are explained together. |
| participant contribution | Relevant participant knowledge used, any material missing voice, applicable protection or burden limit, and its bearing on the alternatives. |
| concept structures | Possible supplied-result, Work, eligibility/assignment, authority, access, information-use, service, coordination, capability, and provider relations. |
| assumptions | Capability, authority, access, commitment, product/service, participation, and service-continuity claims with status. |
| comparison | Contribution, coordination, resilience, affected Systems, participation, coexistence, burden, reversibility, and uncertainty. |
| specialist returns | Any missing specialist result, its appropriate source, scope and effect on the comparison. |
| decision or stop | Supported comparison or recommendation and, where required, the selection, narrower question, probe or reason to stop. Give the basis, alternatives, any tie and the authority for a decision. |
| continuation | Downstream constraints and evidence that reopens the comparison. |

#### OCE.3:4.3 - What Changes in Practice

A comparison can show whether retaining or repairing the incumbent, separating product and organization structures, or using a provider or automation would serve the intended contribution. Participants can change the alternatives through their knowledge. Authority, capability and actual provision each require supporting conditions.

The practitioner can also explain why particular decisions may be made independently, what the participants must know or agree before acting, and what still needs coordination during performance. This makes a proposed reduction in meetings, an investment in shared preparation or support for independent initiative examinable through its contribution and conditions.

### OCE.3:5 - Archetypal Grounding -- PumpWorks and Other Coordination Concepts

The comparison uses `PumpWorks-EngineeringOrg`, weekly evidenced AI-inspection releases, the `OCE.2` account, and non-negotiable safety authority, evidence traceability, and continuing service.

Product, Electrical, Software, Safety, Field Service, platform, provider, and service-liaison participants contribute knowledge of actual Work, scarcity, burden, authority, exceptions and provider conditions. Missing customer-use evidence remains visible; participation does not transfer the release decision.

**Derive the repair from the current difficulty.** OCE.2's R42 reconstruction shows that Electrical's evidence is used during package challenge, that a planned rig interval can be displaced by service, and that field-service information can arrive too late. The cause of the last delay remains unresolved. The design therefore starts with timely usable evidence and a working exception return. It cannot yet justify a blanket claim that departments cause the delay.

For `OC-PW-FUNCTIONAL-REPAIR`, keep specialist work in Electrical. Propose that Integration assemble the package, revising Software’s formal assignment. Use OCE.4's crossing to specify which configuration the evidence concerns, when Integration needs it and how a challenged claim returns. Pair that contribution with a prospective rig-access arrangement and a known escalation path for missed information. Safety still accepts evidence; the director still decides release. Try the explanation from §4.1.1. Earlier electrical input could let Integration detect an incompatible claim before assembly closes. Would Electrical still have time and rig access to correct it? Reserve a response interval and check what else would lose that interval. This candidate is serious even if no reporting line changes. Its limit is that a crossing agreement cannot create an unavailable expert or rig interval.

**Construct and challenge a different combination.** If frequent mutual correction is the unresolved pressure, propose a stable release integration group with recurring Electrical and Software contributions and platform support. This is the reason for the stream/enabling candidate: participants can resolve a changing compatibility question in the same working interval. It does not require moving independent Safety into the group's release authority or abandoning functional capability homes.

Suppose the bounded participant discussion now adds that Electrical is judged on its own completed design tasks and that its specialist also covers service diagnostics. The service owner confirms that the proposed response interval is already committed to protected diagnostics and no substitute is available. A common queue could save repeated interpretation. It leaves the specialist unavailable for correction, and returning evidence early could still cost Electrical credit for completed designs. The group could improve package assembly while leaving Electrical's answers later or displacing protected service. Apply C.32.MWA to expose this conflict and OCE.11 to obtain the service/participation conditions; the unrepaired stream candidate is rejected for this use.

A revised candidate would pair the recurring group with a different specialist response interval under qualified service coverage, recognition of the cross-group contribution by the relevant manager, and a fallback to the existing exception route when service interrupts. These changes still need the relevant owners' decisions and effective conditions. Its extra coordination, setup and displaced work belong in the C.11.CRC comparison. If the service owner cannot supply the required coverage, compare a narrower release demand with the functional repair. That repair also needs an interval in which Electrical can correct a claim. If it needs the same unavailable specialist at the same time, neither proposal secures the correction. Moving the specialist's response to another interval leaves the evidence-return procedure in place if its operations and conditions of use still hold. Establish who can respond, when the evidence reaches Integration and which service keeps coverage. If the proposal also changes a constituent of the evidence-return Method or how that constituent is performed, apply B.1.5.RS to what each affected use relies on. For instance, a new check might return the same verdict while omitting the evidence that another service must inspect. OCE.10 is used only if the participation explanation still changes the intervention.

The provider-hybrid candidate changes another premise: an outside contributor might supply model-operation and evidence-preparation work. Use OCE.8 where the provider comparison still lacks its receiving use, exception, access or recovery conditions. The missing provider commitment and acceptance basis keep its capacity gain hypothetical. The resulting comparison can now use the following compact descriptions.

| Concept | Possible relation changes | Main promise | Main burden and uncertainty |
| --- | --- | --- | --- |
| `OC-PW-FUNCTIONAL-REPAIR` | Retain functional grouping and transfer the assembly assignment from Software to Integration. Establish named electrical-evidence supply and use, safety acceptance, release decision, rig-access priority, and field-service information-return relations | Preserves specialist depth, current authority, and low migration burden | Coordination load may remain high; weekly recurrence is unproved |
| `OC-PW-STREAM-ENABLING` | Combine recurring release integration with specialist response intervals, compatible contribution recognition, independent Safety and platform support; retain functional capability homes and an exception fallback | Could shorten mutual correction by making the required contributors available together | Depends on accepted allocation and service coverage; unrepaired double commitment rejects the candidate, and the compensation adds burden |
| `OC-PW-PROVIDER-HYBRID` | Expand provider model-operation and evidence-preparation contributions while PumpWorks retains safety, release, exception, recovery, and service decisions | May increase specialist capacity | Commitment, access, assurance, recovery, knowledge retention, and authority remain unresolved |

A chart view can show possible position descriptions; a process view recurring release contributions; a case view one release’s evidence and next decision; and a project view transition commitments and conflicts. These are views of possible or actual Work and relations, not four concepts.

The small set needs no Archive or Front. `C.17` may characterize diversity or novelty after the three concepts exist. If later exploration retains many variants and lineage across decisions, that new use can invoke `C.18`.

If the authorized decision-maker must decide before provider and capacity evidence arrives, return the comparison with each candidate's supported and unresolved conditions. Make only the bounded choice those grounds permit, or return the specific missing result; propose a probe only when its attainable answer warrants the full burden and its required conditions can be met. Selection supplies design constraints; realization and observation must establish the proposed configuration.

**Change the setting and the available evidence.** In a member-governed standards association, the comparable difficulty may be late cross-language evidence in an amendment packet. Missing volunteer activity logs leave the source of delay uncertain, but permitted packet revisions and two contributor accounts show repeated requests for clarification. Retaining language specialists with an explicit clarification return is an incumbent repair. A shared editorial group is another candidate only if volunteers can contribute in compatible windows and the relevant body can establish the proposed arrangement. Suppose the bylaws reserve acceptance to voting members. Giving that decision to a paid coordinator would violate the authority condition; concentrating clarification in one language could also suppress other language groups' concerns. Retain those decisions, compare a bounded editorial contribution with the distributed repair, and carry the unresolved delay explanation forward. The same constructive reasoning yields different arrangements because authority, participation and receiving use differ.

#### OCE.3:5.1 - Preserve independent methods while revising a shared condition

Suppose two language teams prepare versions of the same technical explanation. For this constructed case, an accepted source text, a shared glossary for the consequential terms, the release date and separate review commitments are already available. Each team has the relevant translation capability and its own working time. The receiving publisher needs both versions to convey the same accepted claims, but does not need the teams to use identical drafting tools or sentence construction.

The incumbent requires a joint meeting for every drafting decision. The manager traces what the other language team's choice could change. Routine local phrasing within the accepted meaning does not alter the other team's usable contribution. The candidate retains local drafting, the agreed source and glossary, the review obligations and a return for disputed meaning. Shared preparation supports recognition of that return; it does not require translators to possess the technical reviewer's authority. OPS.4 can make the applicable source revision and unresolved claims available to each team. LDR.4 is needed only if the changed commitments or beginning are not yet established. Under these stipulated conditions, repeated joint approval of routine phrasing adds no required coordination contribution.

Now a source ambiguity is discovered: the same expression could assert either a measured property or a condition assumed only for the calculation. The teams cannot independently choose different readings and still deliver the same accepted claims. They return that subject question to the technical author and authorized reviewer. A temporary joint clarification establishes the intended assertion and its limits; the source owner issues the resulting revision and the affected parties receive it before relying on it. Local drafting then continues on that basis. If the subject question cannot be answered in time, a scoped release or delay must be decided under the actual publication authority.

Apply §4.1.1.1 to the choice between the two readings. Suppose either reading would be acceptable if authorized for both versions. Letting each team choose independently would admit two conflicting pairs. Withdrawing just one reading from one team would still leave one conflict. To leave both teams a choice of wording, settle the common meaning and let each choose how to express it.

If the publisher must keep both matched pairs available until the author decides, fixing one reading now loses a promised option. Both teams need both readings. Independent choice would then admit both conflicts. Give the author and reviewer the common decision and make sure both teams can receive it in time. The teams can still choose their own wording.

The new dependency changes the coordination of meaning, not every sentence decision. A shortage of review time would require a different repair: an attainable review commitment, reduced scope or another date. Neither another glossary discussion nor common enthusiasm supplies that time. The comparison concerns the stipulated choices and available commitments.

#### OCE.3:5.2 - Support initiative before the tasks and method are known

Consider a volunteer archive group whose accepted direction is to help visitors understand how uncertain historical claims are supported, while preserving the source records and avoiding unsupported certainty. Contributors have different expertise, their own means and no power to allocate one another's work. The group currently waits for a coordinator to list and assign every improvement. The comparison concerns whether bounded independent initiatives could expose useful problems and produce contributions sooner without creating unsupported promises.

A volunteer notices that visitors repeatedly treat a record's entry date as the date of the event described. The problem is not yet a specified correction task: the group does not know how often the distinction matters, which cases have both dates, or what explanation would help. Using the direction's grounds, the volunteer proposes an inquiry into this difficulty rather than simply adding another transcription target. Another contributor can distinguish the archival fields; a third can examine how visitors use a proposed explanation. Combining their knowledge might reveal a problem and a method that none could have specified alone.

The candidate permits the volunteer to examine the permitted public records with their own available time and tools. It keeps participation by the other contributors conditional on their actual offers. The volunteers use C.39 to develop a way to distinguish the claims and try an explanation; C.40.OD supplies the continuing development question rather than presuming that this first idea is the final problem or method. A short exchange is warranted where their interpretations affect one another. There is no reason to require a central decision for every observation or to standardize a procedure before the relevant distinctions are understood.

Suppose the inquiry produces a useful distinction between two dates and a proposed explanatory note, but publishing it would require the archive editor's time and permission to change the public description. The volunteers can develop their proposal independently. As in §4.1.1.1, try letting the editor refuse. Inquiry remains possible, but the volunteers cannot then promise publication or even review. The editor can offer one review interval for a limited set of notes. The candidate therefore combines independent inquiry, optional collaboration, a bounded editorial commitment and an agreed return for unsupported claims. If another initiative requests the same interval, the participants use the actual allocation rule or obtain a decision from its holder. A shared aim cannot make the two commitments fit by itself. Paid specialist work, if needed, enters through its own agreed terms using ECO.8.

The group compares this arrangement with keeping central assignment. A coordinator may still be useful for a shared queue or consequential conflict. What changes is that proposing and investigating a suitable contribution no longer waits for a complete task list. The comparison includes the editor's burden and the cost of discovering that an initiative does not fit. OCE.10 supplies support for the norm of proposing grounded inquiries, returning limitations and recognizing useful challenges; recounting a successful initiative can help later contributors learn that norm.

On these stipulated facts, the participants select a bounded trial of independent inquiry with the editor's offered review interval. They retain the actual allocation rule and decline to require a complete central task list before inquiry can begin. If the editor withdraws the interval, the inquiry and its learning can remain useful, but the planned publication loses its support and must be reconsidered.

After the first note is accepted, further records may expose a different uncertainty, or participants may discover a more valuable way to help visitors. C.40.OD then supplies the next development judgement. The completed note remains a useful finite result; it neither completes development nor obliges the group to pursue every new possibility. This candidate preserves initiative and the growth of knowledge while keeping shared commitments bounded.

#### OCE.3:5.3 - From a pump-service initiative to an internal enterprise

An engineer at PumpWorks proposes condition-based servicing of customers' installed pumps. The proposal is an initiative. Inquiry first establishes the relevant outages, operating conditions, user result and buyer's willingness to pay. Product strategy, engineering and economic appraisal supply different grounds for deciding whether to proceed. A launch project can finish with a tested possibility and a continuation decision, or with the agreed ability to service a first class of installations.

Compare keeping a service department with creating an internal enterprise. Under the first arrangement, another product authority defines the offer and commitments; the department performs assigned work within its budget. Under the second, the unit receives a bounded mandate to form or change its service offer, enter economic commitments through the firm's authorized arrangements, choose permitted means and bear attributed consequences for the direction. Its manager can commission approved diagnostics within a reserve; a new customer guarantee still needs the holder of that right. The split preserves a real mandate without pretending that the unit is independent of the firm.

For this proposed service, identify the sensor supplier, the organization acting through the service unit and the customer operator, and the obligations and resource arrangements that would organize their joint work as an extended enterprise. The maintained or changed pump installations are its proposed SoIs. Establish that organization and designation from the effective agreements before relying on them as actual. The service unit is a creator in the relevant work; its launch project can close while continuing service operations and further projects remain. The participants' other products and commitments stay outside the agreed undertaking.

The internal payment makes the unit's work fundable. Usefulness to the operator, customer receipts and the distribution of costs and risks need their own grounds. If the evidence supports only a subsidized trial, return that option and its conditions to the holder of trial authority. An authorized decision can cover the trial without establishing the profitability of continuing service. If a consultant performs the same organizational setup, the product basis and local capability acceptance remain. A substantive change in the offered service reopens those grounds.

#### OCE.3:5.4 - Keep two product lines in a shared laboratory decision

Suppose one laboratory serves water-supply pump stations and seasonal-irrigation installations. In the selected applications, the first line needs tests under frequent starts and the second under sustained load. Each line has its own deliveries and dates. Work back from each team’s use of the result to what the test must show and by when. Check the dates and evidence the parties have agreed on. The laboratory’s design must support both uses. These stipulated regimes illustrate the distinction; real regimes come from the intended uses.

Tomorrow the internal bench has eight available hours, already allocated to one four-hour test for each line. An unexpected failure leads the first line to request another four hours of diagnosis. The laboratory manager asks the teams which dates depend on tomorrow’s results. The first team needs the diagnosis for the agreed commissioning decision. Postponing the other test would cause the second team to miss a delivery it has promised. The resulting twelve-hour demand cannot fit the same eight-hour interval. Bench utilization alone does not select the useful response. Suppose only internal hours earn the laboratory credit. Keeping the bench full could then count as success even if a delivery failed. If outside testing also costs the manager time securing an appointment, postponement could be easier for the manager even though it would cost the second line its delivery. Compare that incentive with credit for timely usable results (§4.1.1.2).

The manager compares postponement, outside testing and an extra shift. No qualified person is available for an extra shift tomorrow. A previously qualified outside laboratory confirms an appropriate method, a free interval and a result by the required date including sample transport. The second line’s agreement allows that site. The outside laboratory can reproduce the sustained load and supply the evidence the second line needs on the agreed terms. The manager has authority to commission these tests from a reserve, and the confirmed price fits it.

The manager orders the second line's outside test and obtains confirmation that the sample and result can be handled as agreed. The revised internal schedule allocates four hours to the first line’s planned test and four to its diagnosis. Both teams receive the revised schedule. It provides for the evidence each needs by its date under the existing agreements. The manager can place this order under existing rights. Before changing a promised date or the evidence owed, check who can amend the agreement and obtain any necessary approvals from the parties concerned.

What could the manager promise before knowing which line will need diagnosis? Suppose either line could be affected. Its planned test and diagnosis must use the same internal bench. The other line's test can go outside under either line's terms. The outside laboratory has room for one test and must prepare for a particular regime. If the manager learns which line needs diagnosis before booking, send the other test outside. If the manager must book first and cannot change the booking, either reservation fails in one case. Seek a flexible reservation or an earlier diagnosis signal. Allow for its cost and the time needed to send the right sample. If neither works, return the gap to the holders of the commitments.

The order resolves this shortage. A recurring pattern of shortages can justify a different capacity arrangement, but first compare the expected requests, conflicts, delays, costs and alternatives. If an organizational change is warranted, frame a finite project to obtain the ability to provide both test families under an agreed demand range. Acceptance examines the regimes, equipment, qualified performers, result delivery, exception handling and capacity limits. It can finish before the future pumps operate; a test report, laboratory capability and a pump's fitness in use retain different acceptance grounds.

Attribute shared and product-specific laboratory costs to the parties that bear them. Charging everything to the first line would hide what supporting the second costs; changing an internal allocation would not create more customer revenue. An investment decision needs both product uses, expected obligations, attainable capacity and economic assumptions. The manager can do this work with ordinary names for the tests, promises, people and means. Whether the laboratory is an ordinary unit or an internal enterprise matters only when its economic mandate changes the decision.

### OCE.3:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| topology prestige | A fashionable form becomes the only serious concept. | Generate alternatives by changing named relations, including incumbent repair. |
| diagram diversity | Several views count as several concepts. | Compare underlying possible relations. |
| expert-only design | Designer knowledge excludes actual Work and burden. | Use relevant participant knowledge. Seek further input where it could uncover omitted work or burden, and state consequential gaps. |
| mirroring determinism | Product architecture dictates organization structure one-for-one. | Test named correspondences and deliberate non-mirroring. |
| resource invisibility | A concept moves scarce capability or burden without showing it. | Compare participants, resource windows, and transferred burden. |
| selection-as-reality | The chosen concept is reported as the new organization. | Preserve possible status until realization and observation. |
| communication as the only remedy | More interaction is prescribed for an unavailable resource, incompatible commitment or missing capability. | Identify what decision needs knowledge and obtain the separately missing contribution. |
| common-purpose overreach | A shared direction is treated as permission to bind another contributor. | Preserve independent initiative within effective conditions and obtain the commitments it actually needs. |

### OCE.3:7 - Conformance Checklist

- [ ] The comparison starts from the intended use and what is possible without the change. It identifies the grounds for both, any blocking gaps and the roles the proposed practices would require.
- [ ] Comparison dimensions distinguish proposed relations, arrangements, capability, coexistence conditions and burden before forms are chosen.
- [ ] The comparison uses relevant knowledge of participant work and burden within the applicable protection and authority. Consequential missing input is identified.
- [ ] The comparison distinguishes materially different combinations, including retaining or repairing the incumbent where credible, and links each to the required contribution or difficulty.
- [ ] Each serious combination has a mechanism hypothesis; any consequential interactions examined have their effects, necessary compensation or unresolved limits stated.
- [ ] Where coordination is a design question, the combination explains what is prepared or agreed in advance, which decisions remain independent, which promised combinations remain possible, how the participants can act together on what each knows, and which exceptions or changes require interaction.
- [ ] A shared direction used for initiative has usable grounds for selecting a contribution, while missing methods, capability, resources and authority retain their own needed work.
- [ ] `C.17` characterizes existing candidates; `C.18` appears only when retained or open-ended exploration is current.
- [ ] Each concept names possible direct relations; views remain descriptions.
- [ ] Capability, authority, access, provider commitment, and continuity assumptions remain explicit.
- [ ] Where an economic mandate changes, offering rights, commitments, permitted means, receipts, costs, risks and continuation decisions are assigned to their actual holders; a shared-resource conflict preserves the affected product obligations.
- [ ] The selected organizational form follows those relations, and local capability acceptance remains distinct from later product use.
- [ ] Any claim about an operating organization has grounds for the required relations in use.
- [ ] Downstream constraints and reopen evidence are explicit.

### OCE.3:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “Choose between functional, matrix, and product.” | Name the contribution, authority, access, service, coordination, capability, and burden relations that differ. |
| “Team Topologies is the target architecture.” | Use its concepts for one candidate and compare unlike alternatives. |
| “Organization should mirror product architecture.” | State the proposed correspondence and test exceptions and burden. |
| “The provider owns the AI part.” | Recover contribution, commitment, access, assurance, recovery, responsibility, and authority separately. |
| “The workshop generated options, so participation is covered.” | Identify whose knowledge supports or changes the alternatives and what a missing perspective leaves uncertain. |
| “The highest weighted score wins.” | Preserve non-negotiables, uncertainty, incompatible measures, and authority. |
| “Everyone has the same goal, so anyone can promise the joint result.” | Identify the actual contributions, resource conditions and effective commitments on which that promise would rely. |
| “More uncertainty means discard every existing procedure.” | Retain the applicable preparation and routine; obtain the interaction or changed dependency the new situation requires. |

### OCE.3:9 - Consequences

A target organization is no longer a picture selected by familiarity. Practitioners obtain alternatives with visible participant knowledge, feasibility, consequences, and transition burden.

Allow for the practitioner’s comparison time and any additional work required from participants. If an important condition remains unresolved, weigh the attainable value of more evidence or a smaller probe before choosing.

### OCE.3:10 - Rationale

Organization concepts are possible relation structures for a named contribution. Several views can help, but the decision turns on relations and consequences. A bounded domain generation move avoids importing open-ended search apparatus into every design while keeping that option available when retained exploration is real.

Preparation and interaction are alternative or complementary ways of obtaining particular coordination conditions. Their adequacy depends on what the participants must decide, know and contribute, not on how many messages they exchange. The design can change those dependencies as well as accommodate them. Yet useful joint discovery can depend on combining different knowledge, so reduced coordination effort is not the sole objective. The concept comparison preserves the receiving contribution together with its feasibility, authority and burden.

### OCE.3:11 - SoTA-Echoing

**Practice question.** How can a practitioner construct a small set of coherent organization alternatives from a needed contribution, even before anyone provides it? The selected answer is the domain synthesis in OCE.3:4.1.1: derive roles from the professional work, give reasons for specialization and allocation, connect it to information and decisions, make participation and support compatible with the expected work, and state how the combination could make the contribution possible or remove a difficulty. OCE.3:4.1.2 uses C.32 and C.32.MWA for synthesis and interactions, C.11.CRC to compare arrangements, and the OCE methods for continuing service. B.1.5.RS examines a change to a constituent Method or to its implementation in the encompassing work. These methods supply the architecture and comparison operations needed for the organizational question.

| Serious alternative at comparable effort | Selection, source use and accepted trade-off | Exact consequence in this pattern |
| --- | --- | --- |
| Galbraith's [Star Model](https://jaygalbraith.com/wp-content/uploads/2024/03/StarModel.pdf), especially its policy-fit and Overcoming Negatives Through Design explanation, develops a configuration by relating strategy, structure, processes, rewards and people. Compare two or three bounded candidates with the same participant access and available evidence, not a whole-company exercise against an OCE note. | **Adopt** constructing policies together and compensating a structure's adverse effects. **Adapt** the management-policy framing to separately held authority, outside providers and supported current/prospective relations. A sufficient Star-Model design remains usable. OCE's selected connection adds explicit reconstruction of which contribution each choice serves and which conditions are still missing. Its cost is more explanation and returns to the supplying methods; no measured general superiority is claimed. The historical text's current hosting date supplies no newer validation. | OCE.3:4.1.1 connects allocation, decisions, participation and support; OCE.3:4.1.2 makes compensation part of the compared candidate. In OCE.3:5, the initial integration group fails on the protected service interval, while the revised combination needs a different qualified interval and recognition of its contribution. |
| The current [Team Topologies public concepts](https://teamtopologies.com/key-concepts) offer stream alignment, enabling and platform contributions, specialist subsystems, explicit interaction modes and cognitive-load limits. This is a developed conditional rival for a team-of-teams flow problem, not merely a chart label. | **Adopt** team interaction and cognitive-load questions; **adapt** them as candidates when the organization's result is obtained through those team relations. Compare on the same result and burden. The broader OCE synthesis is selected when independent acceptance, service obligations, provider boundaries or another receiving whole changes the design. **Reject** making the public catalogue exhaustive for that wider question. The comparison uses the available official explanation, not a claimed full reading or validation of either book edition. | OCE.3:4.1, steps 3–4, and OCE.3:4.1.1 preserve a serious stream/enabling branch, incumbent repair and a conditional provider branch. OCE.3:5 retains functional capability homes and independent Safety, and its association variation changes the grouping and decision combination. |

[Joseph and Sengul's 2024 online/2025 issue review](https://doi.org/10.1177/01492063241271242) strengthens the comparison beyond a single favored form: configuration, control, attention/information and coordination expose different dependencies. **Adapt** its internal/external-fit and decision-context questions in OCE.3:4.1.1's mechanism explanation and OCE.3:4.1.2's interaction question. The review is a current synthesis informing the candidate, not a recipe or evidence that the PumpWorks design works. OCE.3:5 therefore separates the proposed gain, the known conflicting commitment and the still-unqualified compensation.

[Heusinkveld and Smits (2025)](https://doi.org/10.1007/s41469-024-00176-y) distinguish perspectives on the development and translation of organization-design knowledge. **Adopt** that challenge to choosing by popularity in OCE.3:2 and OCE.3:6; source uptake does not decide local worth. The accessible abstract of [Schulze-Meeßen and Hamborg (2023)](https://doi.org/10.1016/j.apergo.2023.104012) supports using participant-facing representations as an aid to recognition and acceptance. **Adapt** that limited contribution in OCE.3:4.1, steps 3 and 6. The full experimental method and results are not relied on here; improved representation does not establish the organization relations, capability or effectiveness excluded by OCE.3:0.

Reopen when a recurring contribution cannot be constructed through these branches, a serious alternative supplies the same usable combination at lower total effort, a participant reveals an omitted interaction, or realization defeats the stated mechanism or protected condition. A new source changes this selection only through such a substantive difference.

#### OCE.3:11.1 - Coordination under partial knowledge

**Practice question.** Which advance conditions and interactions allow these contributors to act independently where useful and still obtain the intended contribution? OCE.3:4.1.1.1 selects a dependency- and decision-based construction. Its advantage over choosing a familiar mechanism name is that the manager must explain the knowledge, commitments and remaining choices that make the proposed combination work. Its cost is the needed subject inquiry and participant contribution. A sufficient existing procedure, output arrangement or professional collaboration remains an adequate incumbent without reconstructing the whole theory on every occasion.

**Historical foundations.** [Galbraith (1974), *Organization Design: An Information Processing View*, pp. 28–36](https://paperzz.com/doc/8715024/organization-design--an-information-processing-view) explains reducing information-processing demand and increasing capacity under task uncertainty, including the costs of slack, self-contained tasks and lateral relations. **Adapt** the choice between changing a dependency and supporting its coordination; do not adopt an exhaustive strategy list or fixed progression. [Mintzberg and Glouberman (2001), pp. 72–74](https://mintzberg.org/sites/default/files/article/download/4c2.pdf) describe six familiar mechanisms and the limits of relying on standardized professional knowledge. **Adopt** their combination question; **adapt** the healthcare argument as a reason to examine the present preparation and exception, not as a universal prescription.

**The explanatory refinement.** [Puranam, Raveendran and Knudsen (2012), *Organization Design: The Epistemic Interdependence Perspective*](https://doi.org/10.5465/amr.2010.0535), with an [accessible author manuscript](https://www.researchgate.net/publication/228295013_Organization_Design_The_Epistemic_Interdependence_Perspective), distinguish task dependence from a participant's need for predictive knowledge. **Adapt** that distinction in the decision-timing and independence questions. The model's aligned-incentive and stable-environment assumptions limit its sufficiency here: OCE retains commitment, capability, changing knowledge and resource conditions separately. [Okhuysen and Bechky (2009), pp. 482–491](https://www.researchgate.net/publication/232913984_10Coordination_in_Organizations_An_Integrative_Perspective) explain how different mechanisms support accountability, predictability and common understanding. **Adopt** examining what a mechanism actually supplies; **reject** treating those conditions as a universal sufficient checklist or requiring identical knowledge among specialists.

**Contemporary extension and bounded alternative.** [Raveendran, Silvestri and Gulati (2020)](https://escholarship.org/content/qt4qd2j3xz/qt4qd2j3xz_noSplash_416b2b66ccb3da74c5c7356718aeebed.pdf) distinguish task, goal and knowledge interdependence and examine how agents can shape work when a complete division is unavailable in advance. **Adapt** that account in the initiative and joint-discovery branches; do not identify common rewards, common goals and technical dependencies. The paper’s open research questions limit general predictions about emerging arrangements. [Worren and Cammelli (2025)](https://link.springer.com/article/10.1007/s41469-025-00189-1) supply a bounded alternative for grouping decisions with given roles and explicit dependencies. **Retain** that experimental comparison where those inputs and the coordination-cost objective fit. **Reject** using its optimized grouping as an answer to the broader question of creating dependencies, establishing commitments and choosing the whole coordination combination.

**When freedom of choice is part of the promise**, even a low-cost grouping can leave the groups free to select incompatible results. The finite tests in §§4.1.1.1–2 compare what their offers and response rules permit. They use [C.40.JF §4.3](https://fpf.tools/C.40.JF:4.3) for joint commitments and [C.31.IA §4.4](https://fpf.tools/C.31.IA:4.4) for preserving required combinations. Trying all rules can be expensive. Use a feasible set of rules directly when it answers the question. A demonstrated conflict can settle a particular proposal while leaving the choice of grouping open.

These sources justify distinctions and conditional design moves, not the effectiveness of the constructed examples. Reopen the selection when new knowledge changes a dependency, a different arrangement supplies the same contribution at lower total burden, or a recurring use requires a coordination construction these branches do not provide.

### OCE.3:12 - Relations

- `OCE.1` supplies organization, contribution, authority boundary, and affected-System scope. `OCE.2` supplies actual Work, direct relation evidence, and gaps.
- OCE.3 supplies bounded organization-concept generation. `C.17` characterizes candidates already present; `C.18` governs retained/open-ended exploration only when current; `C.11` governs bounded choice.
- `A.22` governs selected structures; `C.32:4` supplies architecture synthesis. `C.30.ASV:4.5a` selects Method/use structures and `C.32.MWA:4.1–C.32.MWA:4.4` synthesizes them when conflict or moved burden matters. `C.32.CONWAY` and `OCE.7` govern the paired-architecture question.
- `C.11.CRC:4` supplies the finite configuration comparison; `B.1.5.RS:4` tests a change to a constituent Method or its implementation against its encompassing uses. `OCE.4:4.0–OCE.4:4.1`, `OCE.10:4.1–OCE.10:4.3` and `OCE.11:4.1–OCE.11:4.3` supply contribution-boundary, participation and coexistence results at the points of need.
- `OCE.4`, `OCE.5`, `OCE.7`, and `OCE.8` consume selected constraints for specialization, positions, product/service alignment, and human–AI/provider configurations. `OCE.11` consumes current and possible relations for coexistence.
- Use `OCE.9` to realize the selected concept; identify performed Work and changed organization relations from their evidence.
- For the coordination construction, OPS.2 supplies an operating method with bounded exceptions; OPS.4 supplies the knowledge and views needed for particular decisions. For complementary work that people need to learn, HCD.22:4.2.1 supplies the human preparation method. Use adequate existing human or technical preparation within its conditions. STR.5:4.3–STR.5:4.4 supplies grounds for choosing initiatives; OCE.10 supplies the needed participation and cultural support. ECO.8:4–ECO.8:5 supplies adjustments between direct cooperation and wider exchange. LDR.4:4.5–LDR.4:4.7 supplies effective commitments and the supported first handover after selection when those results are missing.
- FPF C.39 supplies a way to construct or obtain a missing method; C.40.OD supplies the continuing development practice whose organizational support can be compared here. Their results inform the concept; choosing a concept neither performs that development nor establishes its effectiveness.

### OCE.3:End

# Part II - Design Organization Relations and Work Arrangements

## OCE.4 - Design an Organization's Contribution Architecture

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** an **inspectable contribution-architecture design**: a supported description or proposal and, when a choice is authorized, the design decision. The result states the relevant specialization boundaries, contribution-relation specifications, acceptance and exception conditions, affected burdens, receiving decisions, and the evidence needed to establish which direct relations later obtain.

### OCE.4:0 - Use This When

Use this pattern when an organization concept has been selected or narrowed, but its chart, topology, or operating-model label still does not say how contributions reach their receivers. For a new service, [find the roles needed](https://fpf.tools/OCE.3:4.1.1) and compare ways of organizing them in §4.1, step 4. Enter when specialization boundaries, supplied results, information use, decisions, services, resource access, or coordination must be designed before positions or assignments can be settled. A provider can deliver every reported case on time while the receiver loses the ability to detect an omission. Use [§4.0](https://fpf.tools/OCE.4:4.0) to decide what to transfer and what to keep.

Begin with the intended contribution (OCE.1), evidence for the work and relations you rely on today (OCE.2) and the proposed way of organizing the work (OCE.3). Equivalent accounts can serve. Use an adequate existing design directly. State any gap that limits the design and what you can decide on the available grounds.

An organization concept specifies which results each participant must obtain, from whom and under which conditions the contributions will fit together. Its necessary reach follows from the service, capability or explanation commissioned. A question about one handover can be settled by its supplier, receiver and enabling conditions. A design spanning several units also has to show how those contributions can be available to the recipients that depend on them.

Use `C.30` directly when the question is only whether one actual or candidate structure is architecture-relevant. Use `OCE.5` for position identity, `OCE.6` for holder assignments and enabling relations, `OCE.7` for paired product-or-service and organization architecture decisions, and `OCE.9` for realization and organization-capability evidence.

#### OCE.4:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| specialization boundary | A selected boundary between domains of organization contribution or Work for the current design use. Decide separately which organization units, positions, assignments, and authority relations are needed at that boundary. |
| contribution-relation specification | A proposal stating who is to supply what to whom or keep which condition in force for them. Name the particular action or relationship, the work or other subject it concerns, when and where it applies, how the recipient can use or accept the contribution, how to return an exception and what evidence will be needed. Check the actual arrangements separately. |
| contribution relation occurrence | An instance of a specific relationship whose meaning and criteria are established for this use. Apply those criteria to determine what actually held between which participants, under what conditions and for how long, on evidence beyond the design itself. |
| contribution structure | An actual `A.22` structure selecting obtaining contribution relation occurrences and their participants for one declared use. Describe a candidate contribution structure as possible-future content until the selected occurrences obtain. Information-use, decision, access, service, coordination, legal-entity, and Work structures can remain separate. |
| contribution architecture | The way selected structures organize the named organization for its intended contribution, qualified under `C.30`. Actual architecture requires the applicable subject relations and architecture relation to obtain; candidate or desired architecture remains claim or description content. |
| position-design need | A need to decide whether one or more expected contributions warrant a stable organization position. Use `OCE.5` to assess that need and define a proposed or established position. The applicable rule determines who may establish it. |
| acceptance condition | What must hold for a receiver to accept a contribution for a named purpose. Check what the applicable rule or agreement calls for and who may accept the contribution. Where a criterion is still to be proposed, trace what could prevent the recipient’s next step and say how to detect it in time (§4.0). Apply the criterion to the evidence for the contribution to determine whether it is met. For a claim of usability, trace what the receiver needs to do with the result and check whether that is possible. The two tests can differ. |
| exception and escalation relation | An obtaining direct relation for returning an unusable result, resolving a conflict, or issuing a decision when ordinary contribution cannot continue. Specify that relation explicitly when designing a possible future. |
| contribution-architecture decision | A decision selecting possible-future organization structures, relation specifications, constraints, and open refinements for later change Work. Use evidence of realization to establish which selected relations obtain. |

### OCE.4:1 - Problem Frame

Organization design often begins with grouping: functions, products, customers, regions, programmes, professions, or platforms. Grouping helps attention, yet the organization contributes through relations that cross those groups. Evidence is supplied and used, decisions are issued and accepted, materials move, services are provided, resources are accessed, and exceptions return.

A contribution-architecture description makes intended relation specifications, any obtaining occurrences, and their receiving decisions visible while distinguishing proposed from actual relations. It may use several structures because activity grouping, decision representation, legal entities, information use, and service provision answer different questions. The design can then state which boundaries should change and which cross-boundary contributions must remain.

### OCE.4:2 - Problem

A target chart can move boxes while preserving the failed contribution path. A topology can give every group a familiar label while leaving the result, receiver, acceptance condition, or exception owner unknown. A generic “interface” can hide that one boundary carries evidence supply, a separate release decision, resource access, provider service, and field information.

The design then cannot guide position definition or realization. Teams infer authority from placement, capability from staffing, and acceptance from handoff. When problems appear, nobody can tell whether the missing element is Work, an assignment, access, an authority relation, a contribution predicate, or evidence that the relation obtains.

### OCE.4:3 - Forces

| Force | Tension |
| --- | --- |
| Specialization | Concentrated knowledge and equipment can improve contribution, while coordination and exception handling can add cost where a contribution crosses the boundary. |
| Stable ownership | Receivers need reliable contribution, while fixed boxes can preserve obsolete Work and authority assumptions. |
| Several structures | One picture is easy to communicate, while contribution, decision, access, service, legal, and Work structures need not coincide. |
| Participant knowledge | Those who perform Work or use its results can expose hidden relations, while participation does not transfer design authority. |
| Provider boundaries | External provision can add capability and scale, while contracts, access, recovery, evidence, and decision authority remain separate. |
| Realization | Designers need a usable possible-future account now; later Work may realize the relations, and observations can support claims that they obtain. |

### OCE.4:4 - Solution

Design from the intended contribution and the relations needed to produce, use, accept, and return results. Select the structures needed to explain or decide the design. Specify proposed crossings and identify the boundaries and conditions that implementation would require. Return the supported description or proposal to its intended recipient. When a choice is requested, make it within your authority or refer it to the decision holder.

A selected concept with an unsettled path from supplier to receiver is enough to start. For a claim that the arrangement operates, each actual contribution, information-use, decision, service, access, material-transfer, or coordination claim needs its own predicate, participants, scope, window, and evidence.

First inspect an existing coordination model, if one is available. A transaction account may already explain who requests a result, who commits to supply it, what is produced and declared ready, and how the receiver accepts or returns it. Reuse what it establishes. For a new exchange, what might keep the recipient from using the result? For an existing one, where does it first fail? Ask which change would secure it with the same specialization boundaries. Could the participants make that change with their present assignments, information, incentives, authority and means? Compare changing the conditions of participation with moving the boundary. Trace each alternative to the decisions it affects for this receiver and for everyone else who relies on the same contribution. Use available evidence and consult the participants where their knowledge could settle a consequential assumption. Carry forward the compatible policy and participant results from `OCE.3`. Section 11 relates this choice to transaction modeling and organization design.

#### OCE.4:4.0 - One bounded first design

*Who needs what, and by when? → What can each participant already count on? → What might keep the contribution from reaching the recipient in usable form or prevent any acceptance that is due? → Can we repair the exchange while keeping the division of work? → What would show that the new arrangement works, including when someone objects?*

Keep the selected concept and established constraints fixed. Take one step in the receiving work. Try it without a delivery or with a break in support. Where it would fail, establish what must reach whom by when, or what must keep working and for how long. Allow for preparation before any request. Work back from the recipient’s use to the checks required, who can perform them and when a defect could still be corrected. Does completion exactly at the limit count? Determine what an objection requires. The parties might need to stop, seek new terms or repair the result under the existing commitment. Where timely repair is promised, allow time for the return, correction and renewed decision. If the required opportunity is missing, reconsider the time or form of supply or find who can authorize a change in the promise.

State who will provide the result on those terms, what each party can decide and which conditions need someone else's agreement. Which other work could lose the same means? If that loss would defeat the proposal, bring the affected work into the comparison. A short agreement or design note can carry the result (§5). Reuse the existing grounds for it. State which decision or work a missing authority or protection condition limits. If the exchange works on those terms, go straight to the evidence needed for use. Develop another division only where the choice still matters.

**Find the change that would restore the exchange.** Trace the first missing act back to its conditions. Could the proposed supplier decline the request? Did someone promise work for which the performer lacks authority, information or time? Could the receiver judge it but lose credit for returning it? Hold specialization fixed. Try securing the missing commitment, shifting an interval, supplying grounds earlier, recognizing the work or preparing a performer. Follow the same case through a refusal or objection. A better reason to act has little effect if the participant still lacks the means.

**Where else could the boundary go?** Take two decisions that need repeated adjustment. Put the work that informs both with one contributor and ask what adjustment this saves. Then try moving only the preparation, leaving a scarce skill shared or a judgement independent. For each division follow the same job to its end. Who now has the grounds to notice an omitted case, including when the supplier reports no exception? Who can contest the result, arrange a correction and obtain a fresh decision before time runs out? Who still owes what on work already accepted? Check what the next job will require if the old contributors cease to practise. Work back through delivery, review and correction. When would the challenge have to start? If the same evidence could reach the reviewer by then with or without a required contribution, look for an independent basis for detecting the omission or a way to proceed safely in both cases.

For a consequential transfer, use [C.32.MWA.TR §§4.2–5](https://fpf.tools/C.32.MWA.TR:4.2) to find which parts can move together. Test the proposed moves together against each required intervention. Where a return of work is promised, include access to current material and the time, rights and capacity to resume a job in progress. Bring back the means to keep, replace or obtain. Specify who will supply them and how to test them in use. If they are unavailable, change the division or return the affected promise to its holder.

Specify what would show that supply, use and any required correction actually occurred. Successful use without a challenge can leave the return untested. Reopen the part of the design that relied on an unsupported condition. Add a structure, alternative or specialist result where it could change that decision.

#### OCE.4:4.1 - Pattern-Use Unfolding

1. **Bind the design question.** Name the organization, intended outside contribution, selected concept, decision subject, authority, horizon, affected Systems, and first receiving use of the result.
2. **Recover the present conditions.** Use OCE.2 for evidence of current Work and relations. Bring the constraints, participants, assumptions and burdens from OCE.3. Which services would have to be created? Which existing arrangements could support them? Identify unavailable or incompatible inputs.
3. **Select structures by question.** Choose contribution, Work, decision, information-use, material-transfer, service, access, coordination, legal-entity, or other structures when they help establish or change the design. Select process, project or case viewpoints for the Method, coordination, state and authority questions they can answer. State each view's subject and whether the views concern the same Work. Keep what is established about the existing arrangement unless new evidence warrants revision. In the proposed arrangement, what would each unit have to supply, decide or keep available for the others, and on what terms? Preserve differences among the selected structures when those differences matter to the decision.
4. **Which units should supply the work?** Take the roles for a way of providing the service (OCE.3 §4.1.1). First try grouping by what practitioners need to share to do their work well. Then group by the decisions they need to adjust together for a product, customer or locality. Where do the groupings differ? Compare direct cooperation across existing units, creating a unit with the necessary means and obtaining a service from outside. Try the divisions in §4.0 on the same use. What burden would move with each boundary?

   Which services could each proposed unit provide together? Who can organize the joint work, commit the unit and direct the use of its people, equipment and funds? Trace each service back through all the units it would need. Who would combine their results, and which decisions must remain independent? If one grouping obstructs the work, try keeping a specialist group intact and sharing only the preparation or the decision that needs adjustment. When membership itself matters, [establish what would make the unit part of this organization](https://fpf.tools/B.2.2:4.1). Buying a service can leave control of its provision with the supplier.
5. **Write contribution-relation specifications.** For each dependency across a boundary that affects the decision, state what one system must supply to the other or keep working for it, on what terms and when. For continuing cover, trace the recipient’s work through a delay or handover. Use the first threatened step and the service terms to determine who has to be ready, how early and for how long. Include any action due without a request. Specify what would allow use, acceptance or both as the work calls for. Give the route for exceptions and the evidence required for each claim. Use “interface” only as an orientation label after this content is visible. To say that the arrangement is already in force, check which acts and conditions would make it so under the parties’ terms and what establishes them. To report a delivery, trace what actually reached the recipient. Where participants must negotiate a contribution, distinguish a request, the accepted commitment, production of the result, its declaration and receiving acceptance. Identify who may bind each party now. If the terms allow a later grant of authority to the performer, what secures that grant by the time of action? Check that it has taken effect and still covers the work when used. Use `LDR.2` for the cooperation that obtains agreed terms and `OPS.13` when a promise must be established or changed. If someone seeks to withdraw a request, promise, declaration or acceptance, establish whether the terms permit it, whose assent is needed and what each party may rely on afterwards. When could each party learn that a withdrawal had taken effect? Trace work already due or under way and any further work that could start in reliance on the earlier act. For work already done, check when each party actually learnt of the withdrawal. For each undertaking, check what the withdrawal releases, what must still be supplied or returned and who may dispose of any freed capacity. Check later requests against those answers before promising the same means again. A changed request or lost support alone leaves the question of existing obligations to be settled under the agreed terms.
6. **Use participant knowledge.** Check assumptions about work, burden, accessibility, safety, provider support and service continuity against available evidence. Where further input matters, use a view the relevant participants can examine. State what their contribution supports or changes and any material gap that remains.
7. **Compare whole structures.** Compare how each candidate handles intended contribution, coordination load, decision latency, evidence, scarce capability, resilience, provider dependence, affected Systems, reversibility, and change burden. Keep unlike characteristics separate unless a justified aggregation Method exists. Include retaining the present specialization, with any coordination repair it needs, where that is a credible option. Compare total effort: recovering the existing model, participant inquiry, making the decision, establishing changed relations, maintaining descriptions and handling exceptions. A more detailed model earns its cost only through a decision or receiving use that needs it.
8. **Return the design or make the requested choice.** Return a description or proposal with its scope and conditions to the intended recipient. For a requested selection, use `C.32.PAD`, `C.11` or the applicable domain method. Identify the competent decision holder, the choice and its constraints, any accepted losses or open refinements, and grounds for rejecting alternatives or reopening the decision. Distinguish proposed relations from those in effect.
9. **Return position and paired-architecture questions.** Use `OCE.5` when continuity or eligibility warrants a position question and `OCE.7` when a product or service decision interacts with the organizational boundary. Keep holder, authority, capability, and realization questions with their owners.
10. **Specify realization evidence.** Name which later Work and observations can show that each specified relation obtains, fails, or remains unresolved. Supply design constraints to `OCE.9` without reporting organization capability.
11. **Test the contribution path against the commission.** For an organization concept, follow the promised result through the participating units and establish that the contributions fit together in time, authority and usable form. Check the alternatives the participants can still choose and the conditions that would reopen the design. An explanation of current operation needs grounds for which of those connections actually sustained it. An order to introduce the arrangement continues through the changes and their use in Work.

The steps are a reasoning aid. Existing structures may be repaired, new boundaries may be tried, and participant evidence may reopen an earlier decision at any time.

#### OCE.4:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| design boundary | Organization, contribution, concept, authority, horizon, first receiver, and affected Systems. |
| selected structures | Structure kind, constituents, occurrence refs when actual, modal structure or relation claims when proposed, declared use, and known losses. |
| specialization decisions | Roles, units and services affected, boundary, reason, expected gain, any transferred burden, retained cross-boundary contribution and any open refinement. |
| contribution-relation specifications | Who would supply what to whom or keep which condition in force for which work, on what terms and over what interval. Include the applicable tests of use and acceptance, how to handle failures and the evidence needed. Refer to an actual instance only on independent grounds. |
| participant knowledge | Relevant evidence or participant contribution, what it supports or changes, and any material missing voice, burden or protection condition. |
| architecture decision | Design proposal or authorized selection, fixed constraints, any accepted losses or rejected alternatives, and the grounds for its stated status. |
| downstream returns | Any position, paired product/service, realization or specialist questions that remain, and the source or holder needed for each. |
| continuation | Realization observations, evidence windows, and what would reopen the decision. |

#### OCE.4:4.3 - What Changes in Practice

Practitioners design the contribution path before finalizing boxes. For each boundary they can explain why it is there and what each side could count on under the design. They can say which commitments have taken effect, which deliveries they have evidence for and which connections they are still proposing. Position, assignment, capability, authority, and provider questions remain available for their own decisions instead of being hidden in the chart.

### OCE.4:5 - Archetypal Grounding -- PumpWorks Contribution Architecture

PumpWorks takes the revised `OC-PW-STREAM-ENABLING` option from OCE.3 into detailed design. It needs weekly evidenced AI-inspection releases alongside protected field service. `PumpWorks-EngineeringOrg` is the organization. Its first proposed Electrical interval is already occupied by service diagnostics. A different qualified interval, recognition of the specialist's cross-group contribution and an available exception route are conditions of this design. The owners can work out its interfaces now.

For that option, specify how each result reaches its intended user, who may accept safety evidence, who may authorize release, who has access to the test rig and model artifacts, and how field observations and provider support reach the group.

| Proposed crossing | Contribution-relation specification | Acceptance, exception, and evidence need |
| --- | --- | --- |
| Electrical → Release Integration | supply compatibility-evidence package for the named configuration | Integration can trace every claimed interface and test; unresolved mismatch returns to Electrical before evidence closure |
| Platform → Release Integration | provide qualified test environment and deployment service | Configuration and availability window match the release candidate; outage opens the fallback environment decision |
| AI provider → PumpWorks Integration | supply versioned model artifact and remote support under named access conditions | Provenance, compatibility, recovery, and access are present; provider supplies neither safety acceptance nor release authority |
| Release Integration → Safety | supply assembled evidence package and unresolved assumptions | Safety can evaluate the named release claim; rejection returns the exact missing or contradicted evidence |
| Safety → Release director | issue an evidence-acceptance result | Acceptance concerns the evidence question; the release director separately issues the release decision |
| Field Service → product and integration teams | provide incident and use-condition information | The report identifies product configuration and service episode; privacy and customer-use gaps return to their owners |

**Try the small design first (§4.0).** PumpWorks first considers a transaction-based repair of the Electrical–Integration exchange. Integration requests evidence for C7; Electrical can accept that request, produce the package and declare it ready; Integration checks the specified receiving conditions and accepts or returns it. This can fix an unclear handoff while keeping the two specializations. A team with an adequate existing model can reuse it without creating another account.

Suppose the parties can agree on a review time. They keep the following terms in a short design note.

> Electrical supplies a configuration-C7 compatibility-evidence package to Integration for Friday's review. Each claimed interface must have a traceable source and test. Integration returns an unsupported claim early enough for Electrical to correct it and Integration to check the correction before evidence closes. The parties must still secure the specialist and rig time for that work. The design decision keeps electrical expertise with Electrical and package assembly with Integration, with the agreed review time. Safety acceptance and release remain separate decisions. A missing source or an unworkable review burden reopens this design. Check supply on the first package. A package without an exception can leave the return path untested.

Would the parties use the return in time? Suppose they report that a prompt mismatch return counts against the reviewer's completion target. Compare revising the recognition policy with moving assembly. The policy owner would have to authorize the revision. Observe the next challenged package to see whether the return, correction and fresh review actually happen in time (§4.1).

For the wider weekly-release decision, however, moving package assembly into Electrical would also change who challenges its claims and who needs the rig and provider support. PumpWorks therefore retains that transaction account and adds the separate decision, access and service questions represented above. It accepts the inquiry and maintenance cost of those additional views because the assembly-location choice cannot be settled from the evidence exchange alone. A competent transaction model extended with the same policy and resource answers would also be sufficient; redrawing its information in an OCE-specific format would add no gain. The design preserves independent Safety acceptance and compares the coordination burden of keeping Integration separate with the burden and conflicts a merger would introduce.

Try moving assembly while leaving the challenge with Integration. Every claim in a package can be traceable even when a newly required interface is missing. Give Integration access to the current configuration and expected interfaces independently of Electrical's list. Suppose review must finish by 16:00, with completion at 16:00 allowed. Returning a discrepancy takes 15 minutes, correction 45 and renewed review 30. With these intervals secured in sequence and no other delay, Integration must identify the omission by 14:30. If the only independent list arrives at 15:00, extra credit for objections cannot save the review. Secure earlier access or move the review. Compare keeping assembly with Integration if that gives it the needed information sooner. If neither design works, refer the deadline or scope to its owner. Check whether Integration can compare the package with the complete list for C7 and flag every missing interface by 14:30. If the same information could reach Integration by then with or without a required interface omitted, repair the information supply first. If timely detection in practice still matters and existing work leaves it uncertain, include an unreported omission in the protected trial without signalling which package to challenge.

Now suppose the product team asks for C8 after Electrical has committed to C7. Under the agreed terms, switching configurations requires fresh approval from both Electrical and Integration. Electrical’s declaration that C7 is ready does not satisfy the C8 request. Integration checks what evidence it would need for C8 beyond what it can reuse from C7, and the affected participants can negotiate a different package and review time through `LDR.2`. Use `OPS.13` to check who can bind each party, whether both have approved the change and when it takes effect. Until then the C7 terms still apply. Check what remains due, allowing for fulfilment or expiry. Keep the evidence that still applies to C7. A proposed new interval still needs rig access and the appropriate safety acceptance. Reconsider other boundaries where the revised burden would affect them.

The proposed arrangement groups recurring release integration while retaining Electrical, Safety, platform, provider and field-service specialization. Send the design of the integration position to `OCE.5`, its holder and access conditions to `OCE.6`, and the product-module and organization boundary question to `OCE.7`. Before promising weekly releases, obtain the replacement specialist interval, protected service coverage, recognized cross-group work and fallback from their owners. If these cannot be supplied, the smaller repair to the Electrical–Integration handoff remains available for comparison. A narrower service promise requires its owner's decision.

The table describes proposed relations. In later realization, use `OCE.9` to compare actual Work and independently evidenced relation occurrences with the design and determine whether a bounded organization-capability increment is supported.

#### OCE.4:5.1 - Transfer Probes

**Which revision can the members adopt?** In a distributed standards association, design how the exact revision reaches each member entitled to vote. If a member acts through a delegate, what is that delegate authorised to decide? Suppose the bylaws reserve adoption to the members’ ballot. The volunteer editor sends the text and its revision to the ballot secretary, who puts that revision to the members. Even if an employer frees the editor’s time, confirm the volunteer’s availability and acceptance. For each decision, check who may make it and which professional rulings the receiving work requires. Where a specialist must decide, establish whether that decision can reach the recipient in time (§4). This proposed exchange would identify the text put to the members. To report actual adoption, establish which revision the ballot approved under the bylaws. Check what reached each member where the rule or the question requires it. A certified result may establish adoption without disclosing individual votes. The benefit of the revision needs further evidence.

### OCE.4:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| chart completion | Every required contribution receives a box, so the design appears complete. | Trace direct results to receiving decisions and exception returns. |
| interface bundling | Several unlike relations become one line. | Separate who supplies evidence, who uses it and who may decide. Name each other relevant relationship before using one short label for the whole exchange. |
| symmetry preference | Similar product or customer groups receive identical organization units. | Preserve differences in Work, authority, evidence, capability, provider, and service conditions. |
| informal-relation erasure | Useful observed coordination disappears because policy does not name it. | Preserve the observed relation and decide whether to formalize, support, replace, or stop relying on it. |
| participation-as-approval | A workshop is treated as design authority or adoption. | Record the knowledge contribution and keep authority and realization separate. |
| future-as-current | The selected picture is called the new organization. | Keep possible relations in claim and decision content until direct evidence shows they obtain. |

### OCE.4:7 - Conformance Checklist

- [ ] The organization, contribution, concept, authority, horizon, and first receiving use are explicit.
- [ ] Each selected structure answers a declared question and states its losses.
- [ ] For each proposed boundary, the design explains who would provide each service, which roles and services each unit could support together, what the boundary gains and where the burden moves.
- [ ] The design covers the required response to refusal, an unnoticed omission and a challenge. Transfers preserve the means of each required intervention, including taking work back where promised.
- [ ] Every decision-bearing crossing has a contribution-relation specification stating who must do what for whom, what has to be delivered or maintained on which subject, for how long and on what terms, how to accept or use it, where to return exceptions and what evidence to obtain.
- [ ] A relied-on interface identifies its participants, contribution and receiving use.
- [ ] The design identifies relevant participant knowledge and what it supports, changes or leaves uncertain.
- [ ] Contribution-relation specifications, modal architecture claims, and obtaining relation occurrences remain distinguishable.
- [ ] Position, holder, assignment, capability, authority, product/service, and realization questions are referred to the appropriate source or decision holder where their answers are needed.
- [ ] The description or proposal identifies the relevant boundaries and conditions. Where a decision has been made, its authority, fixed constraints, any accepted losses or open refinements, and grounds for reopening are clear.

### OCE.4:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “Create product teams and define interfaces.” | Name the contribution and Work basis for each boundary, then specify each proposed relationship the design relies on, including how to accept or use a contribution and return an exception (§4.1, steps 3–5). |
| “One owner per deliverable.” | Recover the result, receiver, acceptance decision, contributing Systems, authority, and exception path; choose an ownership predicate only when it is actually governed. |
| “Put everyone involved in one team.” | Compare the cost of coordinating across boundaries with that of transferring work and preserve scarce capability homes, independent acceptance, providers, and continuing service where they change the decision. |
| “The matrix has two reporting lines.” | State which contribution, decision, authority, access, or coordination relation each line is intended to represent. |
| “The architecture is now implemented.” | Compare actual Work and obtaining relations after change; retain the current item as decision and possible-future description until then. |

### OCE.4:9 - Consequences

The contribution-architecture design becomes inspectable before a chart is finalized. Position design can start from expected contributions, and realization can test independently obtaining relation occurrences against explicit specifications instead of visual conformity.

Examining and maintaining several structures can take time, and an attractive topology can remain undecided when a provider, authority, access, safety, or service condition is missing.

### OCE.4:10 - Rationale

An organization contributes through actual Systems, Work, and direct relation occurrences. Design-time specifications preserve why a proposed boundary exists without asserting that the relation already obtains, so later evidence can show whether the intended architecture was realized.

Several structures are expected. The activity arrangement, decision representation, legal entities, information use, access, and service provision can overlap without becoming one structure. For example, whoever gets the evidence may have no right to decide and no way to reach those who do. Comparing who receives evidence with who holds authority can reveal this risk even when both accounts are accurate.

### OCE.4:11 - SoTA-Echoing

#### OCE.4:11.1 - Current-Line Selection for Contribution Design

Can the parties repair the exchange under the present division of work, or must they change who does what? Compare the methods for the same receiving use and period. In §5 the question is how to get usable evidence to Integration in time for release. Compare the full costs, including investigation, participant time, implementation, exceptions and upkeep of the account.

| Competent answer | What it supplies and when it is sufficient | Choice made here |
| --- | --- | --- |
| A bounded DEMO transaction model, including its BPMN expression | The initiator/executor exchange distinguishes coordination from production and includes rejection and allowable revocation. It can repair the evidence exchange while leaving existing boundaries intact. | **Adopt** the request-to-receiving-result distinctions in step 5, including what each party still owes when a request changes (§5). Reuse an adequate model. **Adapt** its questions into ordinary contribution specifications; a DEMO model and its full transaction semantics are not prerequisites for every OCE design. |
| An organization design using Galbraith's interacting policies | Strategy, structure, information/decision processes, rewards and people policies allow a designer to examine why a boundary and its coordination are or are not supported. A competent use includes lateral relations, rather than stopping at the chart. | **Adopt** the need to examine policy fit in steps 4, 6 and 7. If the problem is an unrewarded or unsupported exchange, changing the relevant policy may be sufficient; another specialization boundary is not automatically the answer. |
| The scoped combination used by OCE.4 | Start with the roles the work requires. Keep a sufficient exchange account where available, then connect only the decision, access, service or other structures that can change the specialization choice. Preserve each result's acceptance and realization conditions. | **Construct** the boundary decision from these answers in steps 4–10, the PumpWorks case and OCE.Application §3. Accept additional inquiry when it prevents a boundary choice from hiding a consequential burden or independent decision. |

The combination is selected for the multi-relation PumpWorks choice, not ranked above the other methods for every use. It costs more than fixing one adequately modeled exchange and does not supply DEMO's formal protocol analysis. That is an accepted trade-off when a small, inspectable decision across unlike relations is needed and a complete formal model would have no receiving use. If an established transaction or policy-design practice already supplies those answers, use its result and stop.

A transaction may complete on time under either division, even when one leaves only the supplier able to detect an omission. In that case add the comparison of retained means in §4.0. [C.32.MWA.TR §4](https://fpf.tools/C.32.MWA.TR:4) supplies the test for moving work together. Independent access, spare capacity and practice can cost more than leaving some work with the receiver. Charge them to the alternatives that need them. A mandatory independent judgement still needs its own grounds.

To design a service from the outset, **adapt** the distinction in Anatoly Levenchuk's *Systems Management*, chapter 7, on the concept and design of an organization. OCE.3 §4.1.1 develops the practices and roles. Step 4 here works out their possible realization in units and services. [Worren and Cammelli's grouping experiment](https://link.springer.com/article/10.1007/s41469-025-00189-1) compares grouping by specialization with grouping by interdependence for supplied roles. **Adopt** the comparison. Its coordination cost criterion alone cannot settle which roles we need, who may commit resources or which judgements have to remain independent.

Reopen the choice when the extra structures add no useful grounds, another grouping exposes a missed role or a loss of independence, maintaining separate views produces conflicting commitments, or a simpler account settles the same questions about the boundary and its effects.


#### OCE.4:11.2 - Source Contributions and Boundaries

| Source line | Retained contribution | Use boundary |
| --- | --- | --- |
| Guerreiro and Dietz, [DEMO enhanced BPMN](https://arxiv.org/abs/2410.08215) (2024), §§2 and 4–6 | Serious constructive alternative for coordination: transaction roles, production and receiving acceptance, exceptions and conditional revocation. | The paper develops a modeling construction and illustration. It does not establish comparative effectiveness for PumpWorks; OCE does not import the whole DEMO ontology or claim its protocol guarantees for plain specifications. |
| Galbraith, [Star Model](https://jaygalbraith.com/services/star-model/) and [organization-design practice](https://jaygalbraith.com/services/organization-design/) | Serious policy-design alternative: compare organization options through interacting structure, processes, rewards and people policies for the strategy. | These practitioner explanations support the policy questions, not an empirical ranking or a rule that every design needs all five policies changed. |
| Current FPF `A.22`, `C.30`, `C.30.AD`, `C.32`, and `C.32.PAD` | Selected structures, actual versus modal architecture, candidate synthesis, descriptions, and decisions remain separate. | Use these distinctions to qualify the local design; derive specialization boundaries and contribution content from the organization’s working problem. |
| Joseph and Sengul, [current organization-design review](https://doi.org/10.1177/01492063241271242) | Contemporary organization design uses complementary configuration, control, channelization, and coordination approaches; one representation or feature does not cover the field. | The review organizes research rather than selecting a local organization, relation predicate, or architecture decision. |
| Albert, [organization-structure perspectives](https://doi.org/10.1007/s41469-023-00152-y) | Activity arrangement, decision representation, and legal-entity perspectives can expose different design consequences. | Select the local organization and any additional perspective needed for its design question. |
| Grote et al., [contribution-based engineering role modeling](https://doi.org/10.1109/ISSE65546.2025.11370103) | **Adapt** the comparison of generic role profiles with local processes and participant knowledge. Check the resulting bundles for a missing contribution in the intended use. | The authors report three industrial cases with one clustering method. Test transfer beyond those cases; decide local positions and assignments separately. |
| Fraccaroli, Zaniboni, and Truxillo, [work-design review](https://doi.org/10.1146/annurev-orgpsych-081722-053704) | Work characteristics, technology, diversity, and affected-person outcomes belong in design. | Supply the target organization and authority basis locally, and select a Method suited to its design problem. |
| Schulze-Meeßen and Hamborg, [participatory work-design representations](https://doi.org/10.1016/j.apergo.2023.104012) | Participant-facing representations can improve recognition and design knowledge. | Use representations to elicit design knowledge; test actual relations, authority, capability, and effects with the evidence appropriate to each claim. |

Reopen when representative use exposes a recurring contribution crossing the result cannot express, a serious alternative produces the same decision with less modeling burden, or a direct source changes the specialization or participant action.

### OCE.4:12 - Relations

- `OCE.1` supplies the organization, contribution, authority boundary, and affected-System scope. `OCE.2` supplies current Work and direct-relation evidence. `OCE.3` supplies candidate relation structures, assumptions, participants, and burdens.
- `A.22` governs actual selected structures; `C.30` governs possible-future structure and relation content; `A.6.REL` and the applicable domain predicates govern obtaining direct relation occurrences; `C.32.PAD` governs an architecture decision when that use is current.
- `OCE.5` consumes stable position-design needs. Use `OCE.6` to establish which assignments and enabling relations hold and which require action from their responsible parties. `OCE.7` consumes organization-side structure for paired product-or-service decisions.
- `OCE.9` consumes design constraints and later returns realization evidence. `LDR.1` may consume contribution architecture for leadership-contribution distribution. Use `LDR.2` to negotiate contributions where agreement is needed, and `OPS.13` to establish the status, terms and authority of an operating promise or its proposed change. Their results can refine a crossing while other architecture decisions remain in force.
- Strategy, Corporate Governance, Operations, Administration, Systems Engineering, finance, legal, labor, safety, privacy, and other specialists supply only their available compatible results or qualified direct sources.

### OCE.4:End

## OCE.5 - Define Organization Positions

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** **a position description or a supported conclusion about establishment, continuation or use of a direct arrangement**. For a position, state the owning organization, effective establishment basis, identity-bearing expected contributions and assignment-eligibility criteria, continuation conditions, and evidence needs without asserting a holder or performed Work.

### OCE.5:0 - Use This When

Use this pattern when an organization needs a stable institutional position for expected contributions, but a title, job description, team label, or current holder is being used as the position itself. Enter when vacancy, holder replacement, eligibility, establishment, abolition, or continuation changes the decision.

Use it also when that stable-position need is undecided. Compare a position with a supported task, project or hybrid arrangement before undertaking establishment. Repeated work alone does not settle the choice.

Begin with a bounded organization and contribution need. A compatible `OCE.4` result is useful when the position follows from a new contribution architecture; an existing law, charter, bylaw, appointment scheme, or organization decision may instead supply the basis for a current position.

A first result can identify the position and its owning organization, establishment or continuation basis, expected contributions and eligibility. A vacant position can be fully described before a holder is selected. The result may instead establish that the existing task arrangement suffices, or identify the missing basis for a proposed or uncertain position.

Use `A.2.1` directly when only a holder assignment is needed and no organization-position identity changes the use. Use `OCE.6` to establish what assignments, authority, responsibility, resources or access are in effect. Obtain any required grant or commitment from its holder. Use Human Capability Development for developing a person's capability and applicable labor, legal, governance, compensation, privacy, or safety practice for their own decisions.

#### OCE.5:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| organization position | An organization-dependent institutional subject whose identity depends on one owning organization, an effective establishment basis, and identity-bearing expected-contribution and assignment-eligibility criteria. |
| establishment basis | The applicable constitutive rule and the authorized act or other facts satisfying it for the owning organization. A statute, charter, bylaw, or organization decision may supply the rule or its application basis. A document is evidence or a carrier unless the applicable rule gives its issuance constitutive effect. |
| continuation basis | The current facts and governed relation under which the position remains in force with the same identity-bearing criteria. |
| expected contribution | A possible-future contribution expected from a holder assigned through an eligible system-role kind. It is position content, not performed Work or evidence of result. |
| assignment-eligibility criteria | Criteria selecting which local system-role kinds may be assigned in relation to the position. Classify a particular System, assess its capability, and establish its assignment separately. |
| position description | An episteme describing the position, basis, expected contributions, eligibility, conditions, and related powers and duties. Editing the description changes the episteme first. |
| holder | One actual `U.System` that may participate in an assignment concerning the position. A position can be vacant, and one System can hold several assignments. |
| title | A designation useful for recognition and retrieval. Title continuity does not prove position continuity; title change does not by itself reidentify the position. |

### OCE.5:1 - Problem Frame

Organizations need persistent contribution loci that survive ordinary holder changes. A safety-acceptance position, treasurer position, editorial-chair position, or release-integration position can remain while vacant, while different eligible Systems are assigned, or while its description is republished.

The persistent subject is institution-dependent. Its establishment, identity, and continuation depend on the owning organization and its applicable authority. Expected contributions and eligibility make the position usable for organization design, while the actual holder, assignment, capability, authority, responsibility, and Work remain separately governed.

### OCE.5:2 - Problem

When title, position, role kind, holder, and assignment are merged, ordinary changes become ambiguous. Replacing a person can appear to abolish a position. Renaming a title can appear to create one. Readers can mistake a job description for a grant of authority or proof of capability. A vacant position can disappear from the model even though the organization still relies on its expected contribution.

The reverse error models every recurring contribution or temporary assignment as a position. The organization records supposed positions without an establishment basis, and downstream users cannot tell which vacancies, appointments, or descriptions have institutional force.

### OCE.5:3 - Forces

| Force | Tension |
| --- | --- |
| Continuity | The organization needs stable contribution expectations, while holders, descriptions, and Work change. |
| Local law | Position identity depends on the organization and applicable basis, while reusable modeling needs a common working move. |
| Contribution breadth | One position can expect several contributions, while a broad bundle can hide incompatible eligibility or authority. |
| Eligibility | The position needs qualified kinds of assignee, while kind membership, capability, and assignment require separate evidence. |
| Vacancy | Planning and governance may need the position while no holder exists. |
| Description usability | Practitioners need a readable description that distinguishes the institutional position from its description and holder assignments. |

### OCE.5:4 - Solution

Use an adequate existing description and institutional basis when they answer the question. To define a position, identify its owning organization, intended contribution, establishment and continuation conditions. Select the expected contributions and eligibility criteria that distinguish it. Return the description at its supported status. Publish it where publication is part of the task or has institutional effect under the applicable rule.

Confusion between vacancy, holder change and description revision is enough to start. For a conclusion that a position exists, a current position claim needs its owning organization, direct establishment basis, identity-bearing criteria, continuation condition, scope, interval, and evidence.

When the organization is free to choose, compare ways to sustain the same contribution over the same horizon. A task or project arrangement can include explicit receivers, paid coordination and handover time, replacement, workload limits and access to support; do not compare a position with an unsupported labor market. Imagine the current holder leaving with cases still open. Trace what their successors would need to take up and what the organization would still have to provide during the vacancy, including any cover before a replacement arrives. Separate these duties from any need for the position itself to persist. If current assignments and an existing institutional basis already provide the needed continuity, return that arrangement to `OCE.6`. If the organization needs a separately identifiable position through vacancy and successive appointments, recover or propose the rule that establishes it. To draft one, look in the charter or the organization’s decisions for who can establish positions and by what act. Propose when that act would take effect and which contributions the organization would still expect after a change of holder. Follow the work a successor would have to do. Which decisions or access would that successor need, and who could supply them? If an applicable bylaw already requires an office, a position-free alternative would first require an authorized change to that rule.

#### OCE.5:4.0 - One first position description

If the governing rule itself establishes the position, use it to recover the expected contribution, eligible kinds and terms of continuation. Report the vacancy separately if the evidence establishes it. Return the description and its basis to whoever will arrange the appointment. Identify the powers, access and capability still to be established (OCE.6). Compare the two possible effects of a bylaw in §5.1. If the establishment or continuation basis is missing, return a proposed description or unresolved position claim instead.

The fuller questions below become useful when the position's identity, eligibility, contribution or institutional basis is unresolved or must change. Reuse current answers and check other powers, duties or conditions only where they affect this position or a possible next assignment.

#### OCE.5:4.1 - Pattern-Use Unfolding

1. **Bind the position question.** Name the owning organization, intended contribution, current design or operating need, decision subject, authority, horizon, and first receiver of the position description. When establishment is still a choice, compare a supported direct arrangement with the proposed position. Include coordination, replacement, capability support, worker burden and institutional maintenance, not just the time to write either description. If an existing arrangement meets the need, return that result. A direct assignment can suffice without a separate position.
2. **Recover candidate claims.** Use the sources relevant to the question, such as the current charter or bylaws, organization decisions, position descriptions and evidence of assignments or work. State what each source can establish.
3. **Find what establishes the position.** Check whether the applicable rule itself creates it or empowers someone else to do so. Establish which act or other condition the rule requires, whether and when it took effect and in which organization. If the rule and facts establish that the position does not exist, return that conclusion. If the necessary evidence is unavailable, state the unresolved claim or proposed status.
4. **Set the identity-bearing criteria.** Recover the expected contributions and assignment-eligibility criteria set by the applicable rule or act. To propose a contribution, trace the recipient’s work to what a holder could supply or maintain (OCE.4). To propose eligibility, compare the scope of the local role kinds with that work and any restrictions on appointment. Explain the proposed inclusions and exclusions. Where the same criteria recur, use the establishment basis to check how many positions there are and what distinguishes them. Could the authorized body change who is eligible or what the holder must contribute while keeping the same office? Which changes, if any, would end one position and establish another? Apply the continuation rule to that change. If the rule is yours to propose, trace which appointments, powers and pending cases could carry over and which should require a new decision. Specify what would end the position and what could change within it. Check each resulting assignment separately.
5. **Specify eligible role kinds.** Name the exact local system-role-kind domain and criteria relevant to assignment. Establish System classification, candidate-holder capability and assignment separately when the use requires them.
6. **Separate neighboring relations.** Keep only what affects the position or a later assignment. For each contribution, trace what a holder would have to decide, obtain or answer for. Check the basis for each duty, decision power, permission, allocation and means of access separately. Check the rules for pay, reporting and membership. Distinguish what is in force, what is proposed and what still needs arranging.
7. **State continuation and termination.** Name the basis remaining in force, identity-bearing criteria that must remain, effectivity window, abolition or suspension condition, and evidence that triggers re-evaluation. Holder or description change alone preserves identity unless the applicable basis says otherwise.
8. **Write the position description.** Give the title or designations, owner, basis, expected contributions, eligibility, scope, conditions, related powers and duties, known holder or vacancy status where relevant, and the source of the description. Mark a proposal as possible-future content.
9. **Test identity changes.** Examine the changes material to the identity question, such as vacancy, holder replacement, a change to title, description, expected contribution or eligibility, or abolition and re-establishment. State which preserve identity and which require a new or unresolved position claim.
10. **Return assignment input.** Where an assignment is needed, supply `OCE.6` with the position identity, eligibility, expected contributions, applicable facts and enabling needs. Use adequate existing capability, legal, labor, governance, compensation, privacy or safety results. Where a consequential question remains open, seek the specific professional contribution or state the resulting limit.
11. **Stop at position sufficiency.** Return the supported answer, including an adequate position-free arrangement, a current or proposed position with its identity and eligibility, an established absence, or the precise ground still missing. Name any known change that would reopen the answer.

#### OCE.5:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| use boundary | Owning organization, contribution need, decision, authority, horizon, and first receiver. |
| position identity | For a position claim, the actual or proposed reference, owning organization, establishment rule and basis, identity-bearing criteria, scope and interval. Otherwise, the supported direct arrangement, established absence or unresolved premise. |
| expected contributions | What the holder would deliver or maintain, for whom, on which work or resource, in what circumstances and over which intervals. Use the relevant `OCE.4` design to show how the recipient could use the contribution. Where acceptance matters, say who can accept it and on what grounds. Include any terms already agreed. Identify any cover needed during a vacancy separately. |
| eligibility | Exact local system-role kinds, criteria, exclusions justified by the contribution, and unresolved classification or capability questions. |
| related powers, duties and conditions | Who would answer for the work, who could make each decision and who would have permission to act. What access and resources the work would take and who could provide them. Which pay, reporting, membership, legal or safety provisions affect the assignment. What is in force and what still needs arranging. |
| continuation | Current basis, continuation evidence, suspension or abolition condition, and identity-changing observations. |
| description | Title/designations, content, source return, publication boundary, current or proposed status, and known losses. |
| assignment return | Inputs or gaps for any required `OCE.6` assignment. Any claim about a holder or performed Work has its own support. |

#### OCE.5:4.3 - What Changes in Practice

Practitioners can keep a position visible while vacant and can replace a holder without rewriting the position. They can also change a title or description without claiming an institutional change. When expected contribution or eligibility changes materially, the organization makes that identity question explicit instead of hiding it in a revised document.

### OCE.5:5 - Archetypal Grounding -- PumpWorks Release-Evidence Integration Position

The `OCE.4` design requires coordination of electrical compatibility evidence, platform test results, provider model artifacts, unresolved assumptions, and the evidence package used by Safety. PumpWorks compares two supported ways to obtain that contribution for the next twelve weekly releases.

In the project arrangement, a named integrator receives an assignment for the release sequence, with protected time, a replacement arrangement, retained evidence and a handover to the next integrator. Participants have a way to challenge overload and obtain learning support; project opportunities are allocated under the organization's applicable fair-access conditions. This is a credible way to supply the twelve releases. Repetition and the risk of absence do not by themselves defeat it.

The remaining need is continuity of the expected evidence-integration contribution between programmes: Safety and the provider must know which contribution the organization still expects while the integrator is absent or after the project ends. In this hypothetical case, no existing position has that continuing remit. The organization wants vacancy and succession to remain explicit until it changes or abolishes that remit. It selects a hybrid: one institutional position for that continuing contribution, with bounded holder assignments and project-specific work. It accepts the cost of establishing and maintaining the position, filling vacancies and revising a remit that could become obsolete. Coordination time, support and protection of participants are required under either arrangement. If an existing position already carried this remit, extending its supported assignments could be sufficient; a duplicate position would buy no continuity.

`PumpWorks-EngineeringOrg` is the owning organization. Authorized organization decision `PW-OD-2026-04` establishes `PW-ReleaseEvidenceIntegrationPosition` from 2026-10-01 while the decision remains effective. The identity-bearing expected contribution is to maintain the traceable release-evidence assembly and return unresolved mismatches to the participants supplying the underlying evidence. The eligible local system-role kinds are `SystemsIntegrationEngineerSystemRole` and `ReleaseEvidenceCoordinatorSystemRole` under the current PumpWorks role-kind scheme.

The establishment decision also permits the authorized role-scheme maintainer to update accepted evidence of qualification within either eligible local kind without changing the position. Changing the eligible kinds themselves or the position's expected contribution requires a separate continuation decision. These are supplied rules of this example, not a universal rule about eligibility.

The position description names coordination and evidence-return expectations; safety-evidence acceptance and release authority remain with their separate decision-makers. The description records test-environment and provider-artifact access as enabling needs for `OCE.6`. The position is initially vacant.

| Change | Position disposition |
| --- | --- |
| a holder is assigned on 2026-10-01 | Same position; `OCE.6` governs the assignment occurrence |
| holder leaves and the position becomes vacant | Same position while `PW-OD-2026-04` and identity-bearing criteria remain in force |
| title changes to “Release Evidence Coordinator” | Same position if the designation changes and the identity-bearing criteria do not |
| description clarifies a reporting view | Same position; the description episteme changes |
| an authorized eligibility-description update accepts an equivalent training route within the same eligible local kind | Same position under the stated continuation rule; the description changes, while a candidate still needs classification, capability and assignment evidence |
| expected contribution changes from evidence integration to issuing the release decision | Reopen identity and authority; do not silently continue the same position |
| `PW-OD-2026-04` is abolished with no continuation rule | The current position ceases; later re-establishment needs a new or explicitly continued identity basis |

The result supplied to `OCE.6` contains the position, eligible kinds, expected contribution, access needs, effectivity, and vacancy. It contains no candidate-holder selection or capability conclusion.

#### OCE.5:5.1 - Transfer Probes

| Setting | Reusable move | Required return or changed content |
| --- | --- | --- |
| public-hospital emergency flow | Define a clinical coordination or acceptance position from the hospital's applicable statutory and governance basis and its contribution | Clinical authority, licensure, labor agreement, shift assignment, privacy, and patient-safety conditions remain separate and can block assignment |
| distributed standards association | Establish which organizational position the design needs for payments. Suppose the bylaws already establish a continuing office of treasurer filled by election each year. The design can refer to that continuing position through a change of incumbent. If the bylaws instead empower the members to create such a position, look for their establishing decision. If it has yet to be made, the proposed position is still to be established. | Filling an established position, granting payment authority and providing account access are further acts. To authorize this payment, consult the treasurer's actual mandate and amount limit. |

### OCE.5:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| title realism | A familiar title is treated as the position identity. | Recover owner, establishment basis, expected contribution, eligibility, and continuation. |
| incumbent anchoring | The current holder's skills and habits define the position. | Start from the organization contribution and keep holder-specific capability or preference outside the identity. |
| document constitution | Publishing or editing a job description is treated as establishment. | Apply the governing rule. Establish whether issuing that description constitutes establishment in this organization or merely records the position. |
| hierarchy default | Every position is placed in a reporting tree. | Add reporting, authority, or membership only through their direct relations and when they change use. |
| vacancy erasure | An unfilled position disappears from organization design. | Retain the position while its establishment and continuation conditions obtain. |
| durable-object inflation | Every temporary contribution or assignment becomes a position. | Require an institutional establishment basis and stable identity-bearing criteria. |

### OCE.5:7 - Conformance Checklist

- [ ] The result identifies the owning organization and any current or proposed position, or gives grounds for an adequate direct arrangement or for concluding that no position exists. If the evidence does not settle establishment or continuation, the result identifies the missing basis.
- [ ] For a position claim, the establishment rule, authority, effective period and evidence are stated, including any missing basis.
- [ ] Identity-bearing expected contributions and eligibility criteria are distinguishable from descriptive detail.
- [ ] Eligible system-role kinds come from an exact local domain; eligibility does not classify or assign a holder.
- [ ] The result explains what any relevant vacancy, holder or title change, revised criteria, abolition or re-establishment means for position identity.
- [ ] Authority, responsibility, permission, access, resources, compensation, reporting, membership, capability, and Work use their own relations when current.
- [ ] Where a position is described, its status and the sources for that status are explicit.
- [ ] The `OCE.6` return contains no inferred assignment or capability.

### OCE.5:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “The product manager role owns the roadmap.” | Recover whether the phrase denotes a position, role kind, assignment, authority, responsibility, contribution expectation, or current Work; establish each needed claim directly. |
| “Create a position by adding a box to the chart.” | Identify the constitutive basis under the applicable rule. If a decision is still needed, refer it to the authorized holder. A chart can show the resulting position or the proposed one. |
| “The position requires strategic thinking and leadership.” | State the expected contribution and eligible role kinds first; send measurable holder capability and person-development needs to their owners. |
| “The incumbent defines the job.” | Use observations of Work and participants’ knowledge as evidence, then decide the position from the organization’s intended contribution and institutional basis. |
| “No holder means no position.” | Check continuation conditions. Record vacancy and the assignment need separately. |

### OCE.5:9 - Consequences

Position continuity, vacancy, assignment, and description revision become manageable. Organization design can name persistent expected contributions while separately recording the actual holders and position descriptions.

The cost is local grounding. Different organizations can establish positions through different legal, governance, membership, or organization predicates. A reusable title list cannot replace that work.

### OCE.5:10 - Rationale

A position is useful because it persists across ordinary holder and Work changes. That persistence requires an organization-dependent identity rather than a label or person. Expected contribution and eligibility provide the stable organization-design content; establishment and continuation provide institutional force.

Keeping the position separate from `U.SystemRoleAssignment` also preserves cases where an assignment has no position and cases where a position is vacant. It lets `A.2.1` retain exact assignment species while OCE supplies the domain subject needed by organization design.

### OCE.5:11 - SoTA-Echoing

#### OCE.5:11.1 - Current-Line Selection for Position Design

The question is whether the same expected contribution should be sustained through supported task/project assignments or an institutional position with bounded assignments. Rogiers and Collings discuss a protected form of job deconstruction that offers an alternative to a continuing position. Their accessible author explanation supports attention to worker discretion, inclusion and continuing support when work is allocated across tasks and projects.

| Decision-bearing need | Protected task/project or hybrid arrangement | Position-based arrangement and the local choice |
| --- | --- | --- |
| Adaptable contribution | Reassign work as demand and capability change, while preserving goals, resources, partners and support across the person's portfolio. | A continuing remit can make the receiving expectation easier to retain, but a rigid bundle can impede reassignment. Use direct assignments where the bundle need not persist. |
| Continuity and replacement | Name a substitute, handover and the party responsible for reallocating unfinished work. A project ending need not erase its obligations. | Preserve the same institutional subject through vacancy and successive holders when the organization needs that subject beyond current projects. Reuse an existing position when it already supplies this continuity. |
| Institutional constraints | Use the assignments allowed by the actual charter, labor or other applicable rules. | Establish a new position only through its applicable rule. A required office cannot be removed merely by choosing a task allocation scheme. |
| Coordination and worker burden | Pay for selection, switching, coordination and handover; protect access to opportunities and capability support. | Pay for establishment, vacancy handling and remit maintenance as well as the holder's coordination and support. A stable title by itself removes none of those burdens. |

**Adapt** the protected task/project line into the comparison in the Solution opening and step 1; **adopt** its worker-support questions for both arrangements. **Construct** the position/assignment separation and local continuity test in steps 3–9. The hybrid in §5 serves a need to identify the same position across programmes, vacancies and successive appointments. No existing position meets that need there. The organization accepts the cost of maintaining one. For a bounded release project with adequate succession and no additional institutional need, the protected project arrangement is sufficient and the position branch stops.

This is a conditional construction, not evidence that positions generally outperform deconstructed jobs. Reopen when task switching or position rigidity changes the burden, when a cheaper arrangement supplies the same continuity, or when the governing institution changes its establishment or continuation rule.

#### OCE.5:11.2 - Source Contributions and Boundaries

An organization position can persist across holders, carry several expected contributions and remain vacant. Determine which position is in force from the organization's rules for establishing and continuing it.

| Source line | Retained contribution | Use boundary |
| --- | --- | --- |
| Current FPF `A.2.1`, `A.2.2`, `A.6.REL`, `A.10`, `A.13`, and `A.15.1` | Role-kind classification, assignment, capability, relation obtaining, evidence, performer, and Work remain separately governed. | FPF does not currently define the organization-dependent institutional position. |
| Rogiers and Collings, [job-deconstruction paradoxes](https://doi.org/10.5465/amp.2022.0236) (2024), and [Rogiers’s explanation of the proposed protections](https://dobetter.esade.edu/en/end-jobs-unveiling-paradoxes-job-deconstruction) | Serious task/project alternative: retain flexibility with attention to control, inclusion and stability, including portfolio and career support. | The comparison uses the article’s abstract and this author explanation. They do not supply an institutional position-identity rule or measured comparative results for PumpWorks. Apply the protections to the actual work and local conditions. |
| Grote et al., [contribution-based engineering role modeling](https://doi.org/10.1109/ISSE65546.2025.11370103) | Deriving contribution bundles from required process contributions and stakeholder evidence can expose gaps hidden by titles. | Test transfer beyond the bounded engineering cases; establish local positions and assignments under the owning organization’s rules. |
| Albert, [organization-structure perspectives](https://doi.org/10.1007/s41469-023-00152-y) | Activity grouping, decision representation, and legal-entity perspectives can give different evidence about a position's place. | Use the perspective as evidence, then recover the position’s establishment basis and any separate authority relation. |
| Fraccaroli, Zaniboni, and Truxillo, [work-design review](https://doi.org/10.1146/annurev-orgpsych-081722-053704) | Work characteristics and affected-person outcomes must inform position design and later holder use. | Combine work-design evidence with the organization’s establishment basis; assess a proposed holder’s current capability separately when a holder decision is current. |

Reopen when a representative institutional setting cannot distinguish position identity from assignment, a stronger source changes the position-versus-direct-arrangement choice or identity-bearing criteria, or the required institutional locus must persist outside any one owning organization.

### OCE.5:12 - Relations

- `OCE.1` supplies the organization and contribution boundary. `OCE.2` supplies current descriptions, assignments, holders, Work, and gaps in the position-establishment or identity basis. `OCE.3` and `OCE.4` supply possible position needs and expected contributions.
- `A.2.1` defines direct assignment species and occurrences. `A.2.2` defines holder capability. `A.6.REL` governs direct relation obtaining and occurrence identity.
- `OCE.6` consumes position identity, eligibility, expected contributions, effectivity, and enabling needs; a position must have its own establishment basis when one is needed.
- Legal, labor, governance, compensation, privacy, safety, licensing, membership, and other domain practices govern their own predicates and decisions. An OCE position description can cite their available results without absorbing them.
- Use `OCE.9` when a claim about organizational capability or operating relations needs testing. The claim requires evidence for that organization beyond the holder assignment or vacancy.

### OCE.5:End

## OCE.6 - Establish Holder Assignments and Enabling Relations for Organization Change

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a **supported account of the assignments and enabling relations** for a bounded contribution. It identifies what is effective, proposed, missing or uncertain, the relevant participants and conditions, and any change still needed.

### OCE.6:0 - Use This When

Use this pattern when a contribution architecture or position design names who must contribute, yet the actual holder assignment, authority, responsibility, resource, access, permission, or other enabling relation is unclear or not effective. Enter when a staffing decision, appointment letter, budget, licence, roster, or tool account is being treated as proof that the complete arrangement now obtains.

Begin with the contribution and the time it is needed. Use an `OCE.5` position where the assignment depends on one. To select a holder, use the work and the local role and eligibility rules to find or check candidates (§4.1, step 3). To establish only that an eligible holder was assigned, use the available evidence, such as appointment or duty records. Check that at least one account fits the evidence and the rules, and that every such account entails a suitable assignment at the time (§4.1, step 8). For a proposed change, establish the authority under which it could be made.

A first result can establish whether one assignment or enabling condition is effective for the contribution and interval at issue. State what the evidence supports and any pending, contradicted, expired or missing condition. Where that condition blocks work, identify the affected use.

Use `A.2.1` directly when the assignment species and occurrence are already known and no OCE coordination changes the result. Use Administration for participant records, provisioning, or service cases; Human Capability Development when a human holder needs to develop a capability; Corporate Governance, legal, labor, safety, security, finance, or another specialist practice for their decisions and predicates; and `OCE.9` for organization-capability realization.

#### OCE.6:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| candidate holder | An actual `U.System` being considered for an assignment. Assess classification, eligibility, capability, consent, and assignment under the criteria applicable to the proposed contribution. |
| assignment specification | Possible-future content naming a proposed direct assignment species, participants, applicability, intended interval, and conditions. |
| assignment decision | A separately governed decision to establish, change, suspend, or end an assignment. It creates an occurrence only when the admitted species predicate gives that decision constitutive effect and every condition is satisfied. |
| assignment occurrence | One obtaining occurrence of a directly declared species under `U.SystemRoleAssignment`, with holder, exact local system-role kind, every real additional participant, predicate, applicability, and uninterrupted interval recoverable. |
| position-sensitive assignment | An assignment species whose direct predicate requires an actual `OCE.5` organization position as a participant. The position is included only because it changes predicate or identity. |
| enabling relation | Readable OCE wording for one separately admitted authority, responsibility, permission, resource-allocation, access, membership, commitment, or other relation needed for the contribution. Identify the direct predicate and parties for each needed condition. |
| capability evidence | Evidence bearing on a qualified ability claim about the holder under `A.2.2`. Assignment, title, position, training, resource, or tool presence does not replace it. |
| assignment-and-enabling result | The account of direct relation claims returned by this pattern, including effective relations, proposed changes, and unresolved conditions. |

### OCE.6:1 - Problem Frame

Organization change becomes operational when actual Systems hold effective assignments and the other relations needed for their contribution obtain. An appointment can identify a holder and system-role kind, while resource access, decision authority, responsibility, equipment availability, provider commitment, and capability remain separate. Each has its own participants or bearer, governing conditions, basis, and effective interval.

For an existing arrangement, compare the evidence for each needed relation with the contribution and its work interval. If a change is required, the responsible parties make or authorize it under the applicable rule. Check which resulting conditions have taken effect.

### OCE.6:2 - Problem

A chart or roster can show a name next to a position before an appointment is effective. A signed appointment can coexist with missing system access. A budget can exist without a resource-allocation relation for the Work. Responsibility can be stated without an admitted predicate. A capable person can lack authority, while an authorized holder can lack capability for the current envelope.

When these claims are bundled, later Work fails in ways that look personal or motivational. The organization cannot identify the exact missing relation, its owner, or its effective window. Conversely, a completed provisioning ticket can be mistaken for the whole organization change.

### OCE.6:3 - Forces

| Force | Tension |
| --- | --- |
| Speed | Contributions need holders quickly, while premature effectiveness claims hide blockers. |
| Exact species | Reusable assignment logic is valuable, while appointments, shifts, elected offices, provider assignments, and equipment roles have different participants and predicates. |
| Capability and authority | Both can be necessary for Work, while neither implies the other. |
| Resource readiness | Access and equipment can enable contribution, while their presence does not assign a holder or establish capability. |
| Several owners | Organization change needs a coherent result, while legal, governance, labor, security, finance, administration, and safety retain their authority. |
| Currentness | Assignment and access can expire or be suspended, while stale records remain visible. |

### OCE.6:4 - Solution

Start with the contribution and the assignment species or other enabling relation that it needs. Establish the status of each relevant relation from its applicable rule and evidence. Where a change is required, identify its competent provider or decision holder and obtain its result or state the remaining condition. Distinguish a proposal, a decision and an effective, contradicted, expired or unknown relation. Return the supported account and its consequences for entry or realization.

A contribution with an uncertain holder or enabling condition is enough to start. To establish that a suitable assignment existed, check what the evidence supports about the holder, role kind and conditions at the relevant time. First find an account consistent with the evidence. Try accounting for the same observations with no eligible holder assigned at that time, for example if the listed appointee had not yet accepted. If the evidence and governing rule exclude every such account, you may leave open which particular assignment it was (A.2.1 §4.4). For a particular assignment or other relation relied on, identify its participants, governing predicate, scope, conditions, effective interval and evidence, including any required authority.

#### OCE.6:4.0 - One bounded first return

Start with an adequate service instruction and existing assignment evidence. `ADM.2:4.1–ADM.2:4.4` helps establish the participants and relations for the administrative action. Use ADM.8 where permission for the particular action remains uncertain and ADM.9 where its usable provision is at issue. Use the current results directly when they cover the contribution.

For a small first use, take one contribution with a current, reusable assignment result and resolve the enabling gap that changes its next Work. Obtain the provider’s result for that holder and interval. Report which step can proceed and which still depends on provision. See §5 for the short access inquiry after the appointment takes effect.

Use the fuller coordination below when the contribution requires several changes whose results must fit together, such as an appointment interval, rig booking and provider-access window. Compare the effective conditions against the same intended work. Use current grants, bookings and service evidence, and take any unresolved fact, commitment or decision to the source able to establish it. Identify any incompatibility that remains. Keep an existing service case as the carrier when it already supports that exchange.

Keep the existing assignment, authority and capability evidence with this account rather than reproducing it. When provision takes effect, reassess the work that depended on it. Identify which steps must still wait for access, authority or capability. The fuller questions below are for new, unresolved or changed claims.

#### OCE.6:4.1 - Pattern-Use Unfolding

1. **Bind the contribution and use.** Name the organization, contribution, position when current, question, decision or Work for which the relation matters, scope, horizon, effectivity need, affected Systems, and first consumer of the result. Inspect the current service instruction and adequate relation results before choosing additional coordination. A routine action can use the participant and relation evidence from `ADM.2`. Coordinate several results when their fit for the contribution remains open.
2. **Recover authority and participation conditions.** Identify who may establish or end each assignment and enabling relation, under which predicate, basis, scope, and interval. Use applicable existing consents and labor, election, membership or protection results. For an intended change, identify the further authorizations or contributions it requires. In a status inquiry, establish the acts and conditions already in effect.
3. **Identify candidate holder Systems.** To establish only that an assignment existed, check what must hold about the holder (step 8). If you still need a candidate, start from the required work and any position criteria. Look among those eligible for people or other systems that could supply that contribution, including a permitted substitute. For a particular assignment, recover the actual System, exact local system-role-kind classification when needed, relevant capability evidence, availability, conflicts, and current assignments. Keep preference and development needs separate. If several appointments are needed, could naming the first eligible holder leave another contribution without anyone to supply it? For a small set, try starting with an assignment that has the fewest candidates. Try each eligible candidate in turn, allowing for the time, support and other appointments that choice would take. Continue with what remains and return to an earlier choice if a required contribution would be left without a holder. Include any sharing, substitutes or changes of shift the terms allow. Compare complete feasible proposals on the matters still open to the appointing parties.
4. **Select or declare the direct assignment species.** Start with who would hold which role and what the organization takes to establish that assignment (§5). Reuse an applicable species under `A.2.1`; declare one only when the needed species is missing. Recover the holder slot, exact local assigned-kind domain, each additional participant slot the relation requires, predicate, applicability, and occurrence-identity law. Add an `OCE.5` position participant only when the species truly depends on it. For a new species, use `A.2.1:4.1–A.2.1:4.4` and `A.6.REL` together with the organization's applicable assignment rules. These sources explain participants, obtaining conditions and episode identity; the organization must supply its own appointment or election rule. If that rule or a required participant kind is absent, return the missing governor for this assignment. Expose an episode identifier only when the receiving use must distinguish or cite that episode.
5. **Specify the proposed assignment.** For a proposed assignment, state the candidate holder, assigned kind, position or locus when required, intended interval, conditions, conflicts, and basis. Preserve possible-future status.
6. **Resolve the assignment question.** Use any applicable existing decision. For a status inquiry, use the rule for this kind of appointment or assignment. What selects the holder, when does that take effect, and what could interrupt or end it? Check those facts for the period in question. To bring about a new assignment, obtain the decision and any other required acts from those authorized to make them. A document has constitutive effect where the applicable rule gives it that effect.
7. **Establish neighboring enabling relations.** For each required authority, responsibility, permission, resource, access, membership, commitment, compensation, provider, or equipment relation, establish what the direct rule and current evidence support. Report a missing act, service or commitment to the recipient of a status inquiry. When provision is commissioned or already due, obtain it from the competent party. If no governing predicate is available, return `missing-governor`.
8. **Verify effectivity and contradiction.** For a particular relation, establish its occurrence, participants, interval, basis and currentness. To establish only that a suitable assignment existed at the relevant time, check that at least one case fits the evidence and every case that fits entails such an assignment. Classify each claim as proposed, decided-not-effective, effective, contradicted, expired, suspended, missing or still unknown. For each step, match the holder, resources and configuration across the conditions it needs together. Mark the intervals in which all apply and fit the work into those intervals. Must the assignment have the same holder throughout? If a change of holder is allowed, include handover, any overlap and the decisions needed to release and replace them. For a fixed plan, show how one feasible sequence of assignments covers the work. For a plan that responds to changes, check who can make each appointment in time on what they can know then (OCE.3 §4.1.1.2). Check shared demands too (OCE.11). If a decision or remedy is needed, tell the responsible party which conditions conflict and what must be settled. Retain unrelated effective results. Include inquiry, waiting, rechecking and continuing coordination in the choice of how much work to organize.
9. **Check the holder and the arrangement.** Use `A.2.2` to determine which part the holder can perform with the help the work permits. Determine what an apparent shortfall calls for. Missing evidence may already exist elsewhere. Unavailable support may call for provision, a different division of work, timing, or another holder. Pursue development when changed capability is the result sought or a justified way to make the work attainable. An effective assignment keeps its own grounds if the proposed work cannot yet proceed.
10. **Coordinate records and provision.** Use Administration for participant state, access cases, provisioning, reconciliation, and records when available. A record supports retrieval and evidence; the direct relation remains the result consumed here.
11. **Return the required relation or its limit.** State the participants, scope, interval and grounds for a particular assignment or enabling relation. For a finding of existence alone, state what establishes it and what remains unknown. Where realization is due, supply the effective relations to `OCE.9`. Where a particular administrative action depends on a holder or resource assignment, `ADM.2` can use this result. Permission, decision authority and access retain their own grounds. For a material gap, identify the missing fact or decision and, where known, its source.
12. **Stop when the result answers its use.** State which relations obtain, the conditions that remain open and any resulting limit on the receiving work. Where further action is required, identify the responsible party or the unresolved responsibility and the grounds for reopening the account.

#### OCE.6:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| use boundary | Identify the organization, contribution, position or direct need, receiving question, Work or decision, scope, horizon and first consumer. From the rows below, include only what you need to establish and report the requested result. |
| holder basis | Candidate Systems, local kinds and classifications when current, capability references, availability, conflicts, and evidence limits. |
| assignment species | Species, holder slot, other required participant slots, assigned-kind domain, predicate, applicability, identity law and authority. For a particular assignment, identify each required participant. |
| assignment branches | For existence alone, show that at least one case fits the evidence and each such case entails a suitable assignment. State what remains unidentified (§4.1, steps 8 and 11). For a particular assignment, give the applicable details of the proposed specification, decision, effective occurrence, interval, basis, evidence, and proposed/decided-not-effective/effective/contradicted/expired/suspended/missing/unknown disposition. |
| enabling relations | For each direct authority, responsibility, permission, resource, access, membership, commitment, provider, equipment or other relation needed, give its predicate, participants, basis, interval, evidence and any gap. |
| capability boundary | Work to be entrusted to this holder, capability and available help, grounds for the fit, and any change in provision, division of work, holder or capability needed for the decision. |
| records and provision | Available Administration or specialist result, record/source reference, and the direct relation it supports without replacing. |
| continuation | Work-entry effect, downstream receivers, expiring conditions, contradictions, and observations that could reopen the choice. |

#### OCE.6:4.3 - What Changes in Practice

Practitioners stop asking whether a position is “filled” as if that settled readiness. They can point to the exact effective assignment, authority, access, resource, and capability claims needed by the receiving Work. An open condition can be traced to its evidence, provider or decision authority.

### OCE.6:5 - Archetypal Grounding -- PumpWorks Assignment and Access

Can the engineer prepare the release evidence during the booked rig window, and who can accept it? The organization designer starts with the work the release team needs, then checks the arrangements that could make it possible. Filling a position settles who holds it from an effective date. The engineer also needs usable access during the work, the capability to integrate the evidence and a route to the people authorized to accept it and release the result. At PumpWorks the position `PW-ReleaseEvidenceIntegrationPosition` is vacant, and the proposed holder is `Engineer-E27`, classified under `SystemsIntegrationEngineerSystemRole`.

The organization declares `PumpWorksReleaseIntegrationAppointment <: U.SystemRoleAssignment`. Its required participants are the holder System, one assigned role-kind value from the PumpWorks integration-role domain, and the actual `PW-ReleaseEvidenceIntegrationPosition`. Its predicate requires an effective appointment decision issued under the named PumpWorks staffing authority, an in-force position, fixed participants, the required holder acceptance, and no current suspension. One occurrence is the maximal uninterrupted interval during which that predicate remains true for those participants.

Appointment decision `PW-APPT-2026-17` becomes effective on 2026-10-01. E27 has accepted under the staffing rule, the named position remains in force and no suspension applies. With these conditions met, the assignment occurrence has `Engineer-E27` as holder and `SystemsIntegrationEngineerSystemRole` as assigned kind. The decision record describes and supports the occurrence because this species gives the effective decision constitutive force; the file alone is not the assignment.

| Needed relation | Current result | Consequence |
| --- | --- | --- |
| release-integration assignment | effective from 2026-10-01 under the species above | Holder and assigned kind are usable for the bounded contribution |
| test-rig access | effective rig-access occurrence under the admitted PumpWorks rig-access predicate for the named rig and release window after provisioning evidence | Integration Work may use the rig within that scope; licence or account evidence outside the interval does not establish access during it |
| provider-artifact repository access | decided but not effective because provider identity federation has not completed | Work entry remains blocked for provider-artifact integration; Administration/security owns the provisioning return |
| release-evidence coordination responsibility | the source says “responsible” without establishing who owes what to whom or what rule makes that duty effective | Return `missing-governor`; do not convert the assignment or position expectation into a responsibility occurrence |
| safety-evidence acceptance authority | PumpWorks reserves acceptance to another named Safety holder under an effective grant | `Engineer-E27` coordinates evidence and cannot issue the acceptance result |
| release authority | the direct release-authority relation obtains for the release director under its own predicate and basis | The integration assignment supplies no release decision power |
| holder capability | current evidence supports the required integration Work envelope except provider-tool use | If the work needs provider-tool use, compare what E27 must do with what existing evidence establishes under the help and access the job allows. If a remaining uncertainty about performance affects the assignment of work, seek a suitable trial of that operation under those conditions. Development may address a confirmed shortfall. The appointment retains its own grounds. |

For the repository-access action alone, the existing appointment and an adequate service instruction are sufficient inputs to `ADM.2`. Administration identifies the eligible requester and decision holder through ADM.2. The applicable grant or ADM.8 establishes whether the intended provisioning action is permitted. The provider supplies the federation result or reports the obstacle to access. Repeating all appointment work would add delay without helping that action. Successful provision would settle access within its returned scope; provider-tool capability remains a separate condition for integration.

Now suppose federation can be completed only after the booked rig window ends. The access owner and rig owner can each return a correct result, yet those results do not jointly enable provider-artifact integration in the planned interval. OCE.6's coordination compares the conditions against that one contribution and returns a new-window question to the rig owner and a corresponding access-window question to Administration/security. The result may be a compatible later window, a supported alternative arrangement, or no available window. Until then the appointment remains effective, the independently supported electrical-evidence preparation may continue under its own conditions, and provider-artifact integration remains blocked. The coordination does not extend a booking or grant access. If the current service case already obtains and reconciles these answers, reuse it rather than opening a parallel OCE case.

The result supplied to `OCE.9` contains one effective assignment, one effective rig-access relation, one pending provider-access relation, two separately held authority relations, a missing responsibility governor, and the unresolved claim about provider-tool capability. Return the authorized holder/resource-assignment result to `ADM.2` for the Administration work that depends on it.

#### OCE.6:5.1 - Transfer Probes

| Setting | Reusable move | Required return or changed content |
| --- | --- | --- |
| public-hospital emergency flow | Use the applicable appointment or shift-assignment species, or define it if it is missing, recover licensed holder, clinical authority, access, equipment, and current interval | Statutory authority, licensure, labor, fatigue, privacy, safety, and bed/equipment availability can each block entry; verify the required conditions from their current evidence rather than the HR roster alone |
| distributed standards association | Can the new editorial chair open this ballot? Assume the bylaws give that task to the elected chair. The members elected this volunteer for the current term, the volunteer accepted, and the appointment is effective. Those facts establish who holds the assignment. | The publication service still grants ballot-opening rights only to the predecessor. The new chair can arrange transfer of the permission or another authorized way to open the ballot. |

### OCE.6:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| roster truth | A name in a staffing table is treated as an effective assignment. | Find what makes this appointment, election or shift assignment effective. Check that it covers the work at the time in question. |
| title authority | Seniority or position title supplies authority. | Recover the independently obtaining authority relation. |
| budget readiness | Budget or headcount is treated as usable resource access. | Identify the resource, allocation/access predicate, scope, and effectivity. |
| capability by appointment | Selection is treated as ability. | Use holder-dependent capability evidence and fit for the Work envelope. |
| record completion | Provisioning or HR record closure is treated as organization realization. | Verify the direct relations needed by the receiving contribution. |
| universal assignment | Every appointment receives the same binary holder/kind form. | Declare exact species and every real participant that changes predicate or identity. |

### OCE.6:7 - Conformance Checklist

- [ ] The contribution, question, Work or decision served, position when current, scope, horizon, and first consumer are explicit.
- [ ] For a claim about a particular assignment, establish its directly declared `A.2.1` species, participants, predicate, applicability, identity and relevant interval. For a claim that a suitable assignment existed at a given time, establish that existence and retain any uncertainty about which assignment it was.
- [ ] The position participates only when it changes the direct assignment species.
- [ ] Proposed, decided-not-effective, effective, contradicted, expired, suspended, missing and unknown branches remain distinguishable.
- [ ] Authority, responsibility, permission, resource, access, membership, commitment, provider, equipment, and compensation relations use direct predicates.
- [ ] Capability is holder-dependent and separately evidenced for the required Work envelope.
- [ ] The account identifies what a record or act establishes, including any constitutive effect under the applicable rule.
- [ ] The result distinguishes established relations from proposals, known absences or uncertainties and identifies any use they limit.

### OCE.6:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “The position is staffed, so the team is ready.” | Recover the assignment occurrence, capability fit, authority, permissions, resources, access, provider conditions, and receiving Work separately. |
| “RACI assigns responsibility.” | Check whether the applicable rule gives the matrix itself that effect. Otherwise find the duty and its parties in the relevant agreement or decision. Report a missing rule if none is established. |
| “The manager delegated it in chat.” | Recover the communicative Work, authority, delegation predicate, participants, scope, effectivity, acceptance, and evidence required by the applicable domain. |
| “The tool licence grants access.” | Check what the licence permits, which permissions are in force for this holder and whether the holder can actually use the tool for this work during the relevant interval. |
| “The employee completed training, therefore can perform.” | Use HCD evidence and `A.2.2` to establish the holder's bounded ability and its fit to the receiving demand; training completion remains a separate result. |
| “The assignment ended because the record is stale.” | Distinguish missing current evidence from demonstrated predicate failure; record the occurrence as ended only when its direct identity law supports that conclusion. |

### OCE.6:9 - Consequences

Assignments and enabling relations become usable by later Work, Administration, and capability realization without being bundled. Expiration, suspension, partial provision, and missing authority can be handled locally.

The cost is coordination across owners. Where the contribution depends on legal authority, security permission, labor consent, finance allocation or specialist capability, establish which conditions already hold and which need further action or evidence.

### OCE.6:10 - Rationale

An assignment answers who holds which local system-role kind under one direct species. Organization contribution often needs more: authority to decide, responsibility to respond, access to resources, provider commitments, and capability under current conditions. These requirements matter together, but each calls for its own claim and evidence.

Separating specification, decision, and effectivity also gives the practitioner an honest path from design to actuality. A partial result can guide the next action without claiming that the complete arrangement exists.

### OCE.6:11 - SoTA-Echoing

#### OCE.6:11.1 - Current-Line Selection for Assignment and Enabling Relations

Can the assigned holder make the contribution when needed? First see what the effective assignment and the existing service instruction already settle. `ADM.2` identifies the participants and relevant relations. Where a question remains, use ADM.8 for permission and ADM.9 for effective provision. A routine access gap can be resolved without revisiting the appointment.

**Adopt** that reuse in section 4.0 and step 1. The OCE coordination adds value when establishing a changed contribution requires several owner-specific results to fit together and the existing service instruction does not obtain that combination. **Adapt** the same action-specific reasoning into step 8: compare the results' holders, resources and windows for the common contribution, obtain a changed result only from the owner entitled to supply it, and preserve supported partial work. Section 5's delayed federation/rig-window case demonstrates that return.

Compare total effort for the same contribution over the same interval. A maintained service instruction costs preparation, owner inquiry, provision, exception handling and upkeep; reusing it while the assignment and dependencies remain stable avoids reconstructing those settled answers. Explicit coordination adds recovery of cross-owner dependencies, joint timing inquiry, waiting and rechecking after changes. When no current instruction supplies the combination, what would happen if the gap came to light only when the work depended on it? For optional coordination, compare what an earlier answer would still let the parties change with the cost of obtaining and using it. It can avoid a wasted attempt while returning a precise remaining dependency. Use an existing service arrangement that already coordinates the results and returns any changed condition to the affected parties.

An effective appointment can still leave the holder without access, authority or capability when needed (§§2 and 8). Waterson's human–AI function-allocation work helps reveal relevant dependencies during design; it is not the method that establishes this appointment, access or authority. Reopen the selection when coordination overhead exceeds the consequence it prevents, a service instruction covers the changed contribution adequately, or a needed relation lacks a usable governing rule.

#### OCE.6:11.2 - Source Contributions and Boundaries

| Source line | Retained contribution | Use boundary |
| --- | --- | --- |
| Current FPF `A.2.1`, `A.2.2`, `A.6.REL`, `A.13`, `A.15.1`, `F.6`, and `A.10` | Direct assignment species, holder capability, relation obtaining, performer, Work, assignment-bound attribution, and evidence remain separate. | Obtain responsibility, authority, resource, and access predicates from their owning domains; select a coordination Method for the organization’s contribution. |
| Current Organization Administration `ADM.2:4.1–ADM.2:4.4` | Serious direct alternative and receiving Method: recover the participants and effective relations needed by one administrative action, reuse adequate supplied results, and send an exact gap to its owner. | It can supply the whole needed inquiry for a routine action. Coordinate across providers where the contribution still depends on several results whose fit is uncertain. Successful provision and capability retain their own evidence. |
| Joseph and Sengul, [current organization-design review](https://doi.org/10.1177/01492063241271242) | Configuration, control, channelization, and coordination expose different organization-design features and consequences. | Use these design features to find the local assignments and enabling relations that need current evidence. |
| Grote et al., [contribution-based engineering role modeling](https://doi.org/10.1109/ISSE65546.2025.11370103) | Required contributions and stakeholder evidence can expose candidate holder/role bundles and gaps. | Use the bundles as candidate input; establish assignments and positions, recover authority, and assess capability separately. |
| Fraccaroli, Zaniboni, and Truxillo, [work-design review](https://doi.org/10.1146/annurev-orgpsych-081722-053704) | Technology, algorithmic management, diverse work arrangements, and affected-person outcomes change holder and enabling conditions. | Recover assignment identity and authority and access predicates from the applicable local rules. |
| Waterson et al., [function allocation for responsible AI](https://publications.ergonomics.org.uk/uploads/Function-Allocation-for-Responsible-Artificial-Intelligence-How-do-we-allocate-trust-and-responsibility.pdf) | Allocation should expose interdependence, joint operation, decision points, responsibility points, outcomes, authority, and dynamic trust. | The evidence comes from an early framework and small experiments. Test its fit for the local human–AI arrangement; qualify responsibility allocation and authority transfer under their own rules. |

Reopen when a recurring assignment species or enabling relation lacks an applicable definition, when a stronger direct source changes the holder/enabling action, or when actual use shows that the partial-result states cannot guide Work entry.

### OCE.6:12 - Relations

- `OCE.4` supplies contribution and enabling needs. `OCE.5` supplies position identity, eligibility, expected contributions, and effectivity when a position-sensitive assignment is current.
- `A.2.1` governs assignment species and occurrences. `A.2.2` governs capability. `A.13` and `A.15.1` govern performer and Work; `F.6` applies only when precise assignment-bound attribution is needed.
- `OCE.9` consumes effective assignments and enabling relations for realization and organization-capability evidence. `ADM.2` consumes an adequate effective holder or resource-assignment result when the administrative action needs that relation for the named participants, scope and interval. Use an applicable grant or ADM.8 for a permission question, and applicable provision evidence or ADM.9 for a remaining delivery question.
- Administration can supply records, access cases, provision, and reconciliation. Corporate Governance, legal, labor, security, safety, finance, privacy, HCD, and other practices keep their predicates, decisions, and evidence.
- When a sibling result is unavailable, use a qualified direct source if it answers the needed question; otherwise retain an explicit missing result.

### OCE.6:End

## OCE.7 - Coordinate Product-or-Service and Organization Architecture Decisions

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** **coordinated but separately governed product-or-service and organization architecture decisions** that name both holons and selected structures, correspondence pressure, the relevant candidate forms, expected gains and losses, authority, evolution window and conditions for realizing or reopening each decision. A comparison can also return a proposal or a specific unresolved dependency before either side chooses.

### OCE.7:0 - Use This When

Use this pattern when a product or service architecture and an organization design constrain each other strongly enough that deciding one side alone would create avoidable coordination, evidence, provider, safety, or evolution burden. Enter when “the organization should mirror the product”, “teams own services end to end”, or “change the platform to fit the organization” is being used as the decision. Even when delivery is reliable, ask whether a useful change across the present division of work could enter discussion while the design is still open.

Begin with a bounded contribution question and at least one organization-side structure or candidate from `OCE.3` or `OCE.4`. When the organization serves several products, retain the product-specific constraints and shared demands that can change this question. Recover the product-or-service focus, concept, architecture claims, and qualified specialist contributions from Systems Engineering or another owning practice when available. State missing inputs and what they block.

A first result can be a comparison or proposal for the responsible parties, or a precise limit on the remaining choice. An authorized choice of a bounded mismatch can yield two separately governed decisions that say which structures will align, which will remain deliberately non-isomorphic, what burden is accepted, and what observation will reopen that choice.

To explain why a design may have escaped consideration, [reconstruct the search](https://fpf.tools/C.32.CONWAY:4.1.1). Use `C.32.CONWAY` directly when only correspondence candidate synthesis is needed. Use `C.32.PAD` or the owning domain pattern for each architecture decision. Use `OCE.4` when the decision concerns organization contribution structure alone, Systems Engineering when only the engineered product architecture is current, and Operations when the question concerns managing continuing Work rather than changing the organization.

#### OCE.7:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| organization-side architecture content | Actual or modal `C.30` content about the named organization holon and selected contribution, Work, decision, information, access, service, coordination, legal, or other structures. |
| product-or-service-side architecture content | Actual or modal architecture content about the named product, service System, offering System, platform, or other exact product-or-service-side holon. For each stated directional pressure, identify whether this content describes the influence-source side or the side whose options it constrains. |
| correspondence pressure | A bounded claim that one side's selected structures influence the feasibility or burden of candidates on the other side through a named relation. State the conditions under which the influence is supported. |
| correspondence frame | The `C.32.CONWAY` synthesis frame for a proposed or reported change. It can retain modal claims or an unresolved influence relation. |
| exact correspondence row | A reusable `C.32.CONWAY` row about one obtaining direct influence relation whose two participants are obtaining `C.30` architecture-relation occurrences, with each holon and selected structure recoverable. |
| evolution window | The period and expected change range over which the correspondence decision is intended to guide Work. |
| coordinated decision set | Two or more separately governed decisions linked by shared assumptions, constraints, and reopen conditions. |
| bounded mismatch | A decision to let the organization and the product or service remain structured differently for a stated period. Identify where their parts or connections do not match, who agrees to bear the resulting burden and how they will handle it. |

### OCE.7:1 - Problem Frame

Products and services are produced, operated, supported, assured, and changed through organizations. Communication, deployment, test, approval, provider, evidence, and capability-home structures can make some product or service architectures easier to sustain. Technical dependencies can in turn create coordination and specialization pressure in the organization.

Correspondence can help without becoming one-to-one mirroring. Independent safety acceptance, scarce specialist homes, legal entities, platform services, regional operations, provider contracts, and continuing service can justify deliberate non-isomorphism. Compare both sides with their gains, losses, authorities and evolution windows visible. Where a choice is required, present its grounds to the holder of the relevant authority or decide within your mandate.

### OCE.7:2 - Problem

One-sided decisions externalize burden. A modular product can be assigned to nominally independent teams that still share one test rig, safety decision, data source, or specialist. A reorganized stream can inherit a tightly coupled product that requires constant cross-stream integration. A service boundary can be redrawn without the provider authority, observability, or recovery conditions needed to operate it.

Mirroring language hides these facts when it treats similarity as adequacy or inevitability. Practitioners can also mistake an influence on the design, expressed in a chart, architecture description, or decision record, for the Work that realizes it. They then cannot tell what relation created the pressure, which System performed the Work, or which side should change.

### OCE.7:3 - Forces

| Force | Tension |
| --- | --- |
| Local autonomy | Aligned boundaries can reduce coordination, while shared safety, evidence, platform, and capability conditions can require cross-boundary relations. |
| Technical integrity | Product or service cohesion matters, while organization migration and provider arrangements constrain feasible change. |
| Specialist depth | Stable capability homes improve difficult Work, while contributors may face queues and extra handoffs across those boundaries. |
| Independent authority | Separate acceptance or governance can protect a characteristic, while it prevents full end-to-end ownership. |
| Evolution | Current alignment can be useful, while products, services, people, providers, and regulation change at different rates. |
| Evidence | Correspondence studies reveal contingent patterns, while a local decision still needs direct structures, relations, and consequences. |

### OCE.7:4 - Solution

*Which designs could we overlook because of the way we divided the work? → Which product or service decision constrains the work, and which way of organizing the work limits the design? → What would changing either side alone achieve? → Which changes would have to work together? → Who could go first? → Which burdens can the owners accept, and when should they reconsider?*

Frame the organization/product-or-service architecture pair needed for the decision and identify which choices the commission leaves open. The two sides may remain as they are, change separately or change together. For each relevant choice, determine where alignment helps and where different structures are justified. For a shared creator, connect the relevant pairs through their actual common resources and obligations; a choice for one product must preserve or explicitly revise the other affected commitments. Keep the product or service distinct from the organization that creates it. Determine what each proposed or existing architecture would require of the other. Compare complete candidates across the declared evolution window. Use existing organization and product or service decisions where their grounds still apply. Return proposals to the appropriate decision holders or make the choices within your authority. Connect the decisions through their constraints, accepted burdens, implementation needs and shared conditions for reopening.

Start when a choice on one side depends on a structure on the other. To establish an existing correspondence, identify the exact holons, selected structures, direct influence predicate and occurrence, conditions, evidence, and window. To investigate the search alone, describe which decisions were open, who could work on them together and what remains uncertain. Use the synthesis frame for a proposed or reported change.

Begin with the strongest applicable arrangement. For software delivery, independent tests and deployment, service contracts and effective operating support may already answer the question ([§11.1](https://fpf.tools/OCE.7:11.1)). Reuse the settled answers and qualified constraints. Ask what independence the arrangement actually establishes. What other contributions would the same performers or means have to supply, and what would still require a separate decision? Compare the two sides when one of these conditions could change the choice (§5). Establish which side each decision holder can change. A binding constraint can exclude a whole family of changes. Count the effort of the comparison alongside the migration and continuing coordination it could change.

#### OCE.7:4.0 - One first paired decision

**Can the teams change the division of design work itself?** Start while the architecture is still open. Trace one proposed change through the product. What else would have to change with it? For a modular design, vary one module within the promised range. Trace which decisions in other modules must agree for the product to keep working and which choices the design is meant to leave independent. Ask the product architect about any consequential dependency or intended freedom the available design and commitments leave open. For an explanation, follow a conclusion back to its premises and the meanings they share. Which revisions have to agree for the inference to hold? Find who can propose and coordinate those revisions ([C.32.CONWAY §5.2](https://fpf.tools/C.32.CONWAY:5.2)). The authors can agree while the inference remains unjustified. Use briefs, revisions or the designers’ accounts to trace each design decision to the groups that shaped it. For each unit of design, whether a module or a part of an argument, check whether one group does most of the work. Which parts do others design, and where else do the same groups contribute? Ask who can question the division itself and what they would have to settle together. Trace the actual exchanges that shaped a decision. A repeated consultation can point to a dependency missing from the product description. Where a dependency has no visible exchange, find out whether an existing agreement settles it, somebody else connects the contributors or nobody can yet resolve it ([C.32.CONWAY §4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1)).

For the intended architecture, let each team choose within its proposed remit. If a combination defeats the intended use, identify which decisions need an agreement or a way to revise one (see ‘What must the parties agree on?’ below). Consult the organization architect on any unresolved division of work. Work out the assignments, access to specialists and means of communication that would make that possible. Compare moving a decision into one team with giving the teams a way to settle it together. Can each team still acquire and maintain the knowledge it needs? What other work would suffer? Try a revision that the present division makes hard to propose ([§5](https://fpf.tools/OCE.7:5)).

**Who could challenge the brief?** If no change has been proposed, try the next step a user expects to take. What would the user still have to supply or discover? After a successful delivery, what, if anything, did the user or another group contribute on their own initiative? Had the team counted on it? What did it cost the contributors? Could the team build it into the product? Would the user lose an opportunity they value? Take the alternatives back to those who can question the aim. If one group would have to give up a commitment, [find who can negotiate and who can change it](https://fpf.tools/GOALS.1:4.1).

If you are considering replacing a designer because a contribution was missing, find out what work would have revealed the missing contribution. Did the assignment, access to earlier decisions and time to question them give anyone that opportunity? Where teams have to [discover a change together](https://fpf.tools/C.32.CT:4.2), compare making an earlier exchange possible with adding another specialist to the existing arrangement. Would either change reach a decision maker before the proposal is ruled out?

**Which decision could stay with one group?** Use the design and its revision history or plans to find a choice likely to recur. Involve the product designer where the change needs their expertise or authority. Vary the choice within the design remit, keeping the intended contribution and existing promises fixed ([C.31 §4.1.1](https://fpf.tools/C.31:4.1.1)). Even with the same design groups working together, [what would the rest of the product still have to distinguish](https://fpf.tools/C.32:4) after each permitted change? If others must discover the choice, redo work or repeat a check, identify the dependency and who bears it. Compare moving that work, giving the parties a joint decision and revising what the design would supply. If a revision affects a promise, establish who can agree to the change. Try the converse as well. A frequent consultation may be a way to explore alternatives even when either group could keep its present design. Ask what would actually fail without the exchange.

**How could a design disappear from consideration?** Hold the required use fixed. Follow a required contribution back to what the designers have to settle about it. If they have yet to divide the product, [sketch one way to supply it](https://fpf.tools/C.32:4). Which choices would each design group take as settled by the others? Look for a combination that defeats the use. The requests may fit a shared capacity two at a time and exceed it together. If you find a conflict, try releasing one choice. If the others still preclude every acceptable design, leave that choice open. Otherwise put it back. Repeat for each remaining choice, leaving all released choices free together. If a check is inconclusive, keep that choice for now and leave its necessity open. Trace the conflict that remains to the groups that could revise those decisions together ([C.31.IA §4.4](https://fpf.tools/C.31.IA:4.4)). Even if the design works, ask what else could supply the contribution if the groups could revisit the linked decisions together. Try moving a function across the boundary, splitting it or letting another party supply it. Work out what the other contributors would then have to change. A coherent alternative gives you something specific to look for in the organization of design.

Start from the briefs, drafts and knowledge actually available while the choice is open. Who can put forward the first change? Who can see it, object and revise the other part in time? Check which revision each designer could use. If one still relies on an earlier brief, design or agreement, check what has actually changed and try bringing the change to that designer’s attention before moving the decision. Include incomplete sketches, intermediaries, informal exchanges and earlier agreements. Follow each available way of developing the idea until the participants can compare the joint proposal or you reach a condition that prevents the next move. One working route establishes a possibility. To exclude the proposal, show why **no** route in scope can reach it. For a small finite search, extend the initial drafts by all available moves until the proposal appears or no new situation is reachable. Keep track of who knows what, remaining time and any earlier choice that changes the moves still available. With incomplete coverage, identify the routes checked and what remains unknown.

Try changing just the division of design decisions or just the way the designers can work together. Keep the means of production and the approval rules fixed. Can the participants now develop and challenge the proposal in time? To investigate discovery, look for proposals and the information designers had before anyone suggested the alternative. If present ability to discover an alternative without that help still matters, first check what the brief and earlier assignments already reveal. Use suitable evidence of the designers’ work or, if needed, observe comparable work before suggesting the answer. Giving the designers a candidate can test their ability to explore it. To say what happened in an earlier search, look for the drafts, exchanges and reasons for abandoning alternatives. Silence in the release history leaves even a rejected proposal possible. To attribute a difference to the organization of design, check what else changed, including what the designers had learned from the first attempt ([C.28](https://fpf.tools/C.28)). Identify separately who can commission a trial, change a standing agreement, approve a design and put it into production.

To find which links matter, trace a current or proposed use of the product or service back to the work that makes it possible. If the organization delayed or omitted a contribution, where would use fail or a promise be broken? Consider the uses the organization must support together. Look both at work that overlaps and at what earlier work leaves available. Could the present contributors supply what those uses need in time while keeping their other commitments? If they could, identify the cost of retaining the arrangement. Keep the evidence for the constraints and the participants’ corrections.

Hold the design of the product or service fixed. Which changes to the organization could supply that contribution in time or reduce that cost? Now hold the organization fixed. What could we change in the product or service to ease the demand? For each promising change that runs into a limit, ask what change on the other side would remove that limit. Trace the intended use with both changes in place. Check whether the organization could supply and support the revised product or service. Could users still achieve their purpose and could both sides honour their commitments? Use sufficient evidence already available. If a trial is needed, establish who can authorise it. Where we have considered only selected alternatives, report what the comparison settles among them (§5.1).

**What must the parties agree on?** Trace differences in the delivered result to the recipient’s next operation and the terms of acceptance. Ask the recipient where their intended use or judgement could change which differences matter. Hold the result fixed and vary how it was obtained. Where independent judgement, a qualified method or evidence for the same configuration matters, identify why and what would establish it. Check which of these provisions already apply and propose any agreement still needed ([C.32.MWA §4.3.1](https://fpf.tools/C.32.MWA:4.3.1)). Identify who could verify that the contributions together meet the criterion. Plan for evidence and access throughout reliance on that judgement. Secure both when putting the arrangement into effect. If each local check can pass while the condition fails, compare adding a common check with moving the dependent work or changing what the supplier provides.

**Which assignments would reproduce the same failure?** Take one faulty combination the teams might deliver. Consider the deliveries the customer has an independent right to submit and have accepted. Include the approvals needed to meet the commitment by the proposed means. For each reviewing group, could all its timely evidence be the same as for a delivery it must approve? The deliveries forcing approval can differ by group. If all those observations can occur together on the faulty delivery, separate checks that must approve those good deliveries will let the fault through. Where a further joint check is required, ask what it can detect. Which group could recognise the mismatch with a different division of work? Could a different design prevent it? [Find which combinations of decisions force the failure](https://fpf.tools/C.32.MWA.PP:4.6.1) and try changing the assignments before committing to the design.

List the combinations the owners must preserve. Let proposed decision holders mix their choices from those combinations. For each unacceptable mixture, find which choices would have to stay together or what common condition could make the mixture work. If the teams can agree on settings first, [find which settings to settle](https://fpf.tools/C.31:4.1.1). Can each holder of a choice still exercise it at the promised time? Test the resulting division again ([C.31.IA §4.4](https://fpf.tools/C.31.IA:4.4)). An agreement to choose jointly needs a way to settle a disagreement before either party relies on the choice.

**Could either side change first?** Suppose each side is to switch once and the present and proposed pairs both work. For each side that could go first, test its new arrangement with the other side still unchanged. If both orders must remain open, both intermediate pairs must work. If just one order works, can the owners agree to it and enforce it? If neither works, can both sides switch together? Wherever the available order falls short of the promised freedom, look for an interim contribution or a different pair, or renegotiate the promise.

**What if each side has its own sequence of changes?** Take two finite sequences, each in a fixed order. Suppose one step at a time can be requested from either side that has work left. At any point, each side has completed an initial part of its sequence, possibly empty. Every pair of initial parts can be requested. Simply take the steps on one side up to that point and then those on the other. Conversely, every interleaving visits only such pairs.

If the two positions determine what works and which steps can be taken, check each pair once. For freedom to interleave, the combined arrangement must work at each pair and every requested next step must be feasible there. These conditions also suffice. Starting at the beginning, any next step then leads to another working pair until both sequences end. If the owners can agree on one order, start at the final pair and work backwards. The final pair must work. Keep it. At each earlier position keep a working pair if a feasible next step leads to a pair already kept. If the starting pair survives, follow those steps to recover an order. Otherwise no order could work. Each step of a successful order would have led to a retained pair.

A promise that either owner may **start** can still leave later steps under joint control. Use the same backward test for the continuation. At the start require a feasible move to a retained pair for **each** promised first choice. Agree who will direct the remaining steps, with what information and powers. If the parties may also choose freely later, repeat the stronger requirement wherever they have that freedom.

When earlier choices affect what is still available, distinguish those histories even at the same pair of positions. When different preparations would allow different next steps, establish one preparation that covers the promised choice. Work back to what each participant must arrange before learning the choice. A different advance booking for each possible answer leaves the promise unsupported if only one booking can be made. If the route calls for different moves in two situations, who can direct the next step and what could they learn in time? For a joint decision, follow what each party can learn and how their choices combine. For each party, group the situations by what it can tell in time. Try one response by that party throughout each group. Would the responses together leave the required continuations open in every situation? If none works, consider earlier notice or a change of decision maker. Check the resulting rules together (OCE.3 §4.1.1.2). For grouping and order use [C.31.IA §4.2](https://fpf.tools/C.31.IA:4.2). Check actual service through the switches with [C.31.IA §4.5](https://fpf.tools/C.31.IA:4.5). See §5.

Each holder can now give the decision for their own subject with the conditions on which the other may rely. Identify who will establish the assignments, access, resources and service protection. Use the fuller questions below for an unresolved claim or consequence that could change the pair.

#### OCE.7:4.1 - Pattern-Use Unfolding

1. **Bind the paired question.** Name the intended contribution, organization holon, product-or-service holon, the question to be answered, its users, current Work, horizon, evolution window and protected characteristics. Identify the decision subjects and authorities for any choices required.
2. **Recover both architecture sides.** Separate actual `ArchitectureRelation` occurrences from candidate, required, desired, or expected `ArchitectureClaim` content. Name each selected structure, description source, currentness, and known loss.
3. **Recover each directional pressure relation.** Which structure on one side might limit the choices on the other? Name both even if both are to stay as they are. For a proposed or actual change, identify what would change or did change. An [exact pair](https://fpf.tools/C.32.CONWAY:4.2) also requires that identification. Trace the constraint to the decision it could affect. Does it come from who can communicate, where the work or expertise resides, or what the provider can supply? Check the terms of service, conditions of test and deployment, evidence, approvals and applicable law where these could limit the choice. Could the same contacts serve another purpose? Use the applicable direct predicate. If the evidence leaves several explanations open, say what would distinguish them. Keep modal claims and unresolved facts explicit in that account or in the `C.32.CONWAY` frame for a change. Return `missing-governor` only when the required influence kind or predicate is absent. A false predicate excludes the claimed occurrence. For a reciprocal claim, establish the reverse direction separately, with its own relation occurrence or, for a proposed change, its own provisional account.
4. **Select decision characteristics.** Name the few characteristics and burdens that could affect the comparison, its limits or the choice. Ask about the intended contribution, coordination, latency, changeability, safety, evidence, resilience, provider dependence, capability and service continuity, migration, effects on affected Systems, or another exact concern.
5. **Consider what each side may retain or change.** Compare retaining both architectures with the relevant changes to either or both. Existing corresponding structures may already support the required result. Where differences are valuable or costly, explain their effect and what would warrant reconsideration. Rule out a proposal that violates a binding condition. To reject a whole form, ask whether a different division, exchange or schedule within it could remove that conflict. Exclude the form on these grounds only if every proposal it allows would still violate a binding condition. Reuse a domain method’s existing comparison when it answers these choices at the required scope. Develop the unresolved consequences of choices that remain feasible.
6. **Obtain qualified domain inputs.** Use available `SYSE.1`, `SYSE.2`, and `SYSE.9` results for engineering focus, linked use/System concepts, and professional contributions when compatible. Use qualified direct sources or return the missing result when a sibling body is unavailable.
7. **Compare whole consequences.** Include current and transition Work, provider and platform arrangements, independent authority, evidence paths, scarce capability, legal and service boundaries, affected Systems, reversibility, and the burden of preserving deliberate non-isomorphism. Include the effort to recover both sides, consult their decision makers, investigate rejected options and maintain coupled decisions. Pursue further comparison when it can improve the grounds for choosing or relying on the arrangement enough to justify the work. Use a sufficient narrower answer directly.
8. **Challenge the preferred pair.** Ask which omitted dependency, exception, configuration, operating episode, or later evolution could defeat the choice or narrow the conditions under which it is justified. Use prototypes, simulations, participant criticism, sampled Work, or specialist results only within their evidence limits.
9. **Establish what decision covers each subject.** Use `C.32.PAD`, `C.11`, or the owning pattern for each decision. Use a sufficient existing decision within its conditions. One act may decide connected changes to both subjects when its holder has the requisite mandate. Where authority is divided, obtain the decisions on which the joint result depends. For a new selection, state its structures, constraints, authority and effectivity, any open refinements, losses or retained alternatives, and how it relates to the other side. If the work is advisory, return the supported proposal or remaining question to the appropriate recipient.
10. **Specify realization and coexistence returns.** Where implementation is in scope, identify the required organization or product changes, continuing-service conditions and evidence of completion. State the assignment, access or observation each party still needs. Keep the realization Work and its evidence separate from the decisions selecting it.
11. **Reopen locally or jointly.** Reconsider only the affected decision when one side changes without altering the correspondence choice. Reopen both when the pressure relation, accepted mismatch, protected characteristic, or evolution window changes materially.
12. **Stop at coordinated sufficiency.** Return the supported comparison or decisions and any unsettled question. Explain which structures align or differ, what burden the arrangement carries, what remains conditional and what evidence would reopen the choice.

#### OCE.7:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| paired boundary | Contribution, two holons, decision subjects, authorities, current Work, horizon, evolution window, protected characteristics, and first users. |
| architecture sides | Actual relation or modal claim status, selected structures, descriptions, sources, currentness, and known losses for each side. |
| correspondence | Which structure affects which choices on the other side? Give the direction, affected characteristic, evidence and any unresolved dependency. For an asserted influence identify its direct predicate and the occurrence that satisfies it. A search inquiry can end with the competing explanations and the evidence needed to distinguish them. For each proposed or actual change identify what changes. For an [exact pair](https://fpf.tools/C.32.CONWAY:4.2) identify both actual architecture relations and the subject of the change. Distinguish an unspecified governing predicate from a relation that is absent or whose occurrence is unknown. |
| candidate forms | Retention, change to either or both sides, consequential alignment or mismatch, expected gain, known loss, migration burden and any binding condition that rules out a choice. |
| comparison | Contribution, coordination, safety, evidence, resilience, provider, capability, service, affected-System, reversibility, and uncertainties relevant to the comparison or its use. |
| decisions covering the subjects | For each side, current decision or proposal, structural effects, scope and applicable authority, any open choice, accepted losses or retained alternatives, and the connection to the other side. |
| realization returns | Work, assignments, access, provider, coexistence, specialist, observation, and evidence conditions or results needed for any implementation in scope. |
| continuation | Local and joint reopen observations, source-return conditions, and end of the evolution window. |

#### OCE.7:4.3 - What Changes in Practice

Practitioners stop treating product and organization architecture as either independent or forced copies. They can retain a satisfactory pair or change either or both sides. Account for the costs and benefits of the resulting correspondence. Independent safety acceptance, shared platforms and scarce specialists can constrain the arrangement even when matching boundaries would reduce some coordination.

### OCE.7:5 - Archetypal Grounding -- PumpWorks Product and Organization Decisions

PumpWorks is deciding how weekly AI-inspection releases should relate to the product's module/evidence structure. The organization-side input is the `OCE.4` contribution-architecture design. The product-side input identifies field-module boundaries, model artifacts, electrical compatibility evidence, shared platform services, safety evidence, and release configuration. Both sides remain possible-future where their direct relations do not yet obtain.

Who can propose a different interface between the field module and the inspection model? Suppose the model group repeatedly asks the field group to update a conversion inside the model. The design assigns the model to one group and the field module to the other. The code and its revision history show that the field group also designs the conversion. The module list alone concealed this dependency.

Suppose the field module sends 20 counts and the model divides by ten to obtain 2 units. Could the field module send 2 units and the model use them directly? Dividing twice would give 0.2 and omitting the conversion would give 20. Suppose the only designs that can enter discussion are revisions of one side that still work with the other side as it stands. Each side must use one of these two conventions for the whole series. There is no way to submit a joint sketch or an intermediate convention. Starting with the present design, neither first change can enter. Repeating the exercise each week leaves the same two decisions fixed, even with perfect deliveries. This establishes a limit on proposals for discussion. Someone may well have thought of the idea.

Keep the designers, their time, tools and approval rules. Have a designer from each group work up **one** preliminary design together, with both decisions open. Allow them to submit that joint sketch for discussion without changing the rules for approval. They can now propose the change and challenge its precision across the series. Suppose both agree on units but the model group still has to adjust rounding for each field design. Would an error tolerance suffice? Suppose the module sends the nearest whole unit. Both 201 and 204 counts give 20 units. That can serve a display tolerating half a unit of error. A decision on whether the original count reached 203 would need a difference the display loses. The groups could pass the count, or supply the decision with the reading if the threshold is fixed and known to the module. What if users may choose any threshold later? Suppose 201 and 202 are both possible. Both give 20 units and fall short of 203. Even with both reports a user cannot tell whether the count reached 202. Agree what the model must be able to do and test a replacement against that agreement. If this removes the need to revise the model, the field group can settle rounding within those limits. The required joint test may remain. If the field designer could already submit a revision covering both the module and the conversion, the original exclusion would fail. Check that possibility against the actual division of work.

The project charter lets the organization architect commission joint trials. The architect asks the two designers to try the interface together. The organization designer arranges access to both sets of measurements and time with the specialist who can assess the conversion error. Even if the trial succeeds, can anyone approve the new interface? Suppose only the review board can approve the change, its rules admit only proposals that retain the old interface and only the sponsor can change those rules. The groups can present the new interface to the board only after the sponsor allows proposals that change the interface. The board can then consider the proposal and settle what the field module must provide and when to revisit the agreement. Who can qualify and release each change remains a separate question ([§4.0](https://fpf.tools/OCE.7:4.0)).

For release planning, take the product architecture as the source of a constraint on the organization. The module and evidence dependencies influence how independently release contributions can be prepared, tested, accepted, and deployed. That production constraint alone leaves open how the designers came to choose the module boundaries. To explain the choice, recover which alternatives the participants could propose, revise and compare at the time. The synthesis stays in a `C.32.CONWAY` frame until direct influence and both actual architecture relations are available. If an organization-side structure is later claimed to constrain a product-architecture candidate, PumpWorks records a second frame or occurrence with the direction reversed. Reciprocity is not inferred from the first pressure.

| Candidate form | Proposed change | Main gain | Known loss or burden |
| --- | --- | --- | --- |
| organization-side change | Create one stream-aligned release configuration around the current product/evidence couplings | Shorter recurring coordination path | Cross-stream shared rig, Safety, platform, and scarce specialists remain bottlenecks |
| product/service-side change | Refactor module and evidence-package boundaries while retaining functional contribution homes | More independent test and evidence preparation | Product migration and assurance cost; organization coordination still spans releases |
| joint change | Align selected release-evidence packages and stream contributions while keeping shared platform and independent Safety relations explicit | Reduces some repeated crossings without hiding protected independence | Requires coordinated product refactoring, new assignments/access, and transition Work |
| retain both architectures with a bounded mismatch | Preserve the current module boundaries, functional groups and existing integration and evidence-return relations for this window | Lowest migration burden | The owners accept the continuing coordination work and slower learning for this period |

For the software portion, PumpWorks also considers a qualified DORA-style arrangement with independent evidence-package tests and deployments, explicit service contracts and supported operation. It could settle a software change whose remaining acceptance and resource conditions are already compatible. For the weekly service release, PumpWorks must also arrange access to the shared rig, check the combined service and obtain the assigned Safety decision. PumpWorks reuses the proposed software tests and contracts, then compares the four arrangements above for the remaining coupled choice. Adding a new integration responsibility would change the organization architecture even if every functional group kept its name. It accepts the additional inquiry and decision coordination because the choice can move substantial migration and continuing-service burden.

For this release family, suppose the product and service owners need each stream to prepare routine release evidence independently while a shared service checks cross-module compatibility. The product owner has a funded window for the package changes. The service owner can staff the integration work through the transition and keep service available. Changing the organization alone retains the coupled packages. Changing only the packages leaves routine preparation distributed across the functional homes. The owners choose the joint change under these conditions. If the migration window closes, they can reconsider the bounded mismatch with explicit provision for the extra handoffs and existing commitments.

The product architecture decision selects the module and evidence-package boundaries. The organization decision selects the stream contribution boundaries and identifies who supplies integration. Safety acceptance remains independent, the platform and scarce specialist capability stay shared, and provider support spans several modules.

Two signed reports can still concern different model versions. Require a common configuration or a justified compatibility decision before combining them. Even for the same version, if the producer also supplied the acceptance judgement, a second signature alone cannot establish the required independent assessment. Whose judgement has to be independent, and of whom? Give the assigned Safety assessor access to the source tests and the authority to return the package. Check how the assessor reached the decision, including which evidence they examined and which judgements they made themselves. In a different use that requires only a compatible result, the producer may choose the method within the other applicable constraints.

The two decisions cite the same assumptions and evolution window but retain separate authorities and realization Work. Use `OCE.6` to establish the assignments and access required for implementation. Product realization remains with Systems Engineering. Use `OCE.9` to assess the organizational relations and capability, and Operations for continuing-release and service observations. A changed safety regime, provider boundary, platform coupling, product family, or observed coordination burden reopens the affected decision pair.

Could a stream switch before the corresponding package changes (§4.0)? Suppose the old functional homes cannot test a new package, while the new stream can run the old tests for one release with specialist help. Prepare the stream first, reserve that help and change the package within the supported interval. Letting either owner go first would require a way for the old organization to test the new package too. If the specialist is still on service duty, even the planned order needs another check. Now extend the comparison to two streams with a package change for each. The second package must change after the first package and the second stream after the first stream. Each stream can test both the old and new versions of its own package once in place. Each old team can test only the old version. Even if all test intervals are available, could the product owner complete both package changes after just the first stream moved? The second package would have no qualified tester. Moving each stream before its own package avoids that gap. Obtain the specialist support for those intervals before relying on the order (§4.0).

Now qualify the first old team for the first new package as well. Suppose the owners secure the same support for either start, including all needed test intervals, and authorize the service owner to direct the remaining steps. Either owner can start. After a package-first start, the product owner still cannot switch the second package until both streams have moved. Moving both streams next and then changing the second package works. After a stream-first start, the earlier order still works. To offer unrestricted interleaving, the owners would also have to cover the second old team's gap and check every permitted step.

The correspondence is partial. Routine package production follows the selected module boundaries, while the knowledge needed to challenge cross-module assumptions remains with a wider integration and specialist network. Safety acceptance also spans the release. The pair deliberately retains these wider relations rather than treating them as defective copies of the production structure.

In a continuation of this hypothetical case, a review discovers an omitted cross-module electrical assumption. Qualified engineering assessment finds that the product boundaries and tests remain adequate once that assumption is checked. The organization decision maker adds a specialist review relation within the available supported review interval; the product decision remains unchanged. This is a local revision because the observation changes how evidence is challenged without changing the selected product decomposition or its accepted conditions.

A later provider version introduces shared calibration state across the modules. The supplied engineering assessment now finds that the independently prepared packages no longer establish compatibility for that version. Both decisions reopen. The owners compare isolating the state, retaining it with joint test and integration work, and deferring the version. In this case isolating it exceeds the change capacity for the release window, while the qualified engineering and service results support one joint-test interval. Both owners prefer timely adoption with this additional work to deferral. The product decision requires a jointly tested configuration for this version; the organization decision selects the corresponding integration and evidence-return contributions while keeping independent Safety acceptance. Each owner obtains the necessary realization and resource results through their own authority. If the joint-test interval becomes unavailable, the supported response is to defer or obtain another feasible arrangement, not to preserve the release merely because the earlier pair was accepted.

#### OCE.7:5.1 - Transfer Probes

**When is keeping a mismatch justified (§4.0)?** An instrument maker's engineering organization and inspection product form one bounded pair. Two contribution groups serve two product modules that share a test setup. For the next two releases, reuse their current architecture accounts, participant corrections and qualified test, safety and service constraints. The proposed coordination pressure stays in a synthesis frame unless its direct influence relation is established. Suppose the two owners have compared one change on each side and their combination. They can keep the shared test and integration intervals without interrupting the specialist service. They decide as follows.

> The organization-only candidate would merge the groups and disrupt an existing specialist-service commitment. The product-only and joint candidates require redesign that cannot fit the two-release window under the current engineering assessment. We therefore choose a bounded mismatch. The product decision retains the module and test boundaries. The organization decision retains the two groups and their existing integration contribution and exception return for each release. This keeps migration costs low. We accept the cost of coordinating the shared tests and make no promise that each group can release independently. Reopen both decisions if the shared-test burden defeats the protected service commitment, or when the two-release window ends.

The owners can use one short note with the evidence for both decisions. Each records the decision within their authority. Before the first release, verify the assignments, test access, time and service protection. Seek any missing provision or evidence from the party who can supply it. If another way to separate the tests becomes available in time, reopen the comparison.

When authority is distributed, establish who can agree to each change and how the parties can maintain their joint decision when one contribution changes. Compare the timing of changes to the service, the means of providing it and the rules that govern it. Different decision rights, rates of change or duties to maintain service can justify deliberately different structures. For a change in the division of a theory, compare [C.32.CONWAY §5.2](https://fpf.tools/C.32.CONWAY:5.2).

### OCE.7:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| mirroring determinism | Structural similarity is treated as a law or quality. | Recover the exact pressure, candidate forms, gains, losses, and local decision. |
| assuming the organization alone must change | Teams move without considering which product or service dependencies they must accommodate. | Compare staying as is and relevant changes to either side or both. |
| product-only repair | Technical modularity is expected to remove authority, evidence, or provider coordination. | Preserve organization-side structures and enabling relations. |
| autonomy prestige | End-to-end ownership hides shared safety, platform, capability, and service relations. | State protected independent/shared contributions and their burdens. |
| diagram causality | Architecture descriptions are said to create the result. | Name Systems, Work, direct influence relations, decisions, and realization separately. |
| window blindness | Current alignment is treated as permanent. | State the evolution window and asymmetric change rates. |

### OCE.7:7 - Conformance Checklist

- [ ] The contribution, two exact holons, receiving question, current Work, evolution window and any relevant decisions and authorities are explicit.
- [ ] Actual architecture relations and modal claims remain distinguishable on both sides.
- [ ] Each asserted correspondence meets its direct predicate. For an open question, the account of the search or the provisional frame for a change identifies what is still unknown.
- [ ] The comparison includes the adequate existing arrangements and the relevant changes to either or both sides. It explains any consequential correspondence or mismatch.
- [ ] A claim about the search identifies what the designers could propose and revise and how the claim was tested. Claims about trials, approval, production or actual past proposals have their own grounds.
- [ ] The arrangements cover the promised combinations, freedom to choose the order, preparation before choices are known and service during the changes.
- [ ] Comparison includes the characteristics, independent/shared contributions, migration, affected Systems, and uncertainty that bear on the requested comparison or choice.
- [ ] Systems Engineering or other domain results are consumed only when available and compatible.
- [ ] The result distinguishes proposals from decisions. Each decision has its own subject, authority, conditions and any required realization work.
- [ ] Local and joint reopen observations are stated.

### OCE.7:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “The organization must mirror the product architecture.” | State the exact structures and pressure relation, then compare the available choices, including retaining a sufficient pair, and account for consequential differences. |
| “Every service has one autonomous team.” | Recover shared platform, data, safety, evidence, provider, capability, Operations, and governance relations before deciding autonomy. |
| “Refactor the monolith and coordination will disappear.” | Name the organization Work and relations that the technical change is expected to alter, and observe them after realization. |
| “Reorganize around customer journeys.” | Follow one customer through the service. Trace each step to its providers, decision holders and any capability shared with other customers. Compare the map with the work, including the other customers who may need the same resources at the same time. Check which interactions, delays, choices or exceptions it leaves out and whether the proposed division still works for the cases the service must cover. |
| “The Conway workshop approved the target.” | Check who could decide each question and what the workshop actually settled (§4.1, step 9). Keep proposals and participant evidence separate from any authorized decision. |

### OCE.7:9 - Consequences

Product-or-service and organization changes become one coordinated design question without losing their distinct subjects and authorities. Deliberate non-isomorphism becomes a controllable decision with visible cost.

The cost is broader evidence and coordination. Two decision owners may need different sources, and the attractive joint candidate can remain blocked by migration, safety, provider, capability, or continuing-service conditions.

### OCE.7:10 - Rationale

Mirroring is useful as a contingent hypothesis about coordination and cognitive burden. Current reviews and cases also show co-evolution, changing causal direction, value- and regulation-sensitive exceptions, and situations where deliberate non-correspondence supports search or contribution. A four-form comparison turns that evidence into constructive alternatives instead of a slogan.

Attributing each choice to its decision holder preserves accountability. Evidence of execution establishes which selected changes took effect. An organization change can be selected while product realization is still future, or a product architecture can change while the organization remains stable. Their correspondence matters only through named relations and consequences.

### OCE.7:11 - SoTA-Echoing

#### OCE.7:11.1 - Current-Line Selection for Coordinated Architectures

Would the arrangement for delivering the product or service already settle the question, or do the designers need to reconsider the choices on both sides? Compare methods for the same contribution and period under the same constraints. For the software work in §5, hold the weekly releases, product family, safety, resources and service conditions fixed. DORA's *Loosely coupled teams* is a serious conditional answer: it links testing and deployment independence with architecture and team design, compares architectural trade-offs, and recommends incremental change. It also exposes operating and dependency-management costs.

**Adopt** its tests of practical software independence and **adapt** its evolutionary approach in the Solution opening and PumpWorks software slice. Where an existing software arrangement can meet the contribution and its governing conditions, that narrower answer is sufficient. Keeping a suitable small monolith or existing team arrangement can be legitimate. The practitioner need not manufacture a new paired decision just to restate it.

Two teams can pass every deployment test with the same interface and still have no way to reconsider it together. **Adapt** Conway's historical argument when a different division could open a consequential design choice. Compare the proposals the groups could bring to discussion before and after the change (§4.0). Reconstructing abandoned drafts and trying a different allocation cost design time. Stop at an available route if the question is one of possibility. To justify changing the allocation, compare the value of opening that choice with the cost to the design work it displaces.

The OCE construction is selected when the unresolved question crosses product and organization authority or includes a consequential shared or independent relation. **Construct** the explicit comparison of keeping both architectures and changing either or both, retaining useful mismatches in steps 5–9 using `C.32.CONWAY` and the methods applicable to each side. It asks, for example, whether preserving independent acceptance and a shared rig is better than paying for a product redesign or organization migration. The partial-correspondence continuation in section 5 retains a wider knowledge boundary and shows why one observation revises only the organization, while changed calibration dependencies require both owners to decide again.

The extra work is recovery of two architecture accounts, consultation, investigation of alternatives and maintenance of shared assumptions. Accept it when it can avoid transferring an unresolved burden to the other side or distinguish a feasible mismatch from an infeasible alignment. Compare preparation, migration, recurring operation and later revision together; reuse DORA or another established practice when it already supplies the same qualified alternatives and decisions.

The wider comparison retains the contingent research line in section 11.2; DORA's software guidance supplies no universal institution or product-domain rule. **Reject** universal mirroring as the decision rule, where regulation, shared resources or timing justify different boundaries. Reopen when added coordination no longer supplies a consequential basis for either decision, a sufficient narrower method becomes available, or a new product, provider or operating condition changes the accepted burden or correspondence.

#### OCE.7:11.2 - Source Contributions and Boundaries

| Source line | Retained contribution | Use boundary |
| --- | --- | --- |
| Current FPF `C.30`, `C.32`, `C.32.CONWAY`, `C.32.PAD`, `A.22`, and `A.6.REL` | Exact holons, actual and modal architecture, candidate synthesis, four correspondence forms, decisions, structures, and relation obtaining remain distinct. | Apply these distinctions while the authorized owners decide for both subjects in one or more acts (§4.1). |
| Joseph and Sengul, [current organization-design review](https://doi.org/10.1177/01492063241271242) | Contemporary organization design is multi-approach and contingent; coordination and structure cannot be reduced to one representation or feature. | Select the local product/organization pair and test the relevant consequences before deciding. |
| Zani, Denicol, and Broyd, [megaproject organization-design review](https://doi.org/10.1016/j.ijproman.2024.102634) | Temporary and interorganizational boundaries evolve, and integration of product and organization architectures is a distinct design question. | Qualify transfer from megaprojects before using the evidence to choose a lifecycle, correspondence strategy, or product change in another setting. |
| Brusoni et al., [twenty-year modularity synthesis](https://doi.org/10.1093/icc/dtac054) | Product, organization, and industry architectures co-evolve; causal direction and the value of fit depend on context, evolution, and the question being asked. | Recover local authority and any claimed direct influence, then compare candidates for the declared window. |
| Burton and Galvin, [value and mirroring exceptions](https://doi.org/10.1016/j.jbusres.2022.07.023) | Regulation and value capture can make deliberate non-correspondence and stronger supplier ties preferable despite product modularity. | Treat the result as evidence from one industry case; test whether its value and regulatory conditions apply to the arrangement under consideration (§5). |
| Melvin E. Conway, [How Do Committees Invent?](https://melconway.com/research/committees.html), 1968 | Dividing design work can close off an alternative before anyone proposes it. | **Adapt** in §4.0. Recover who can reconsider a decision across teams. Compare changing their assignments with changing the means of reaching agreement. Test production and release constraints separately. |
| Sosa, Eppinger and Rowles, [The Misalignment of Product Architecture and Organizational Structure in Complex Product Development](https://stuff.mit.edu/people/eppinger/pdf/Sosa_MS2004.pdf#page=13), 2004, §§7–8.1 | In an aircraft engine project, some team interactions without a corresponding identified interface revealed overlooked design dependencies. | **Adapt** the comparison in both directions in §4.0. An unexplained exchange is a reason to ask the designers. Its presence or absence alone cannot tell us which alternatives they could consider. |
| Denis, Pereira Pessoa and Bonnema, [Effects of Organizational Complexity on High-Tech Systems Design Decisions](https://doi.org/10.1109/SOSE66311.2025.11083814), 2025, pp. 4–6 | In the Cooled Mirror case, the authors report difficulties sharing knowledge across well-defined roles as design baselines and priorities changed. | **Adapt** the inquiry into who knew which revision in §4.0. This one case suggests a competing explanation for a missed proposal. It cannot establish which alternatives another team could reach. |
| MacCormack, Rusnak, and Baldwin, [historical product/organization architecture study](https://doi.org/10.1016/j.respol.2012.04.011) | Comparable products developed under different organization forms provide evidence of architecture correspondence. | Test correspondence in the local pair and compare redesign consequences before selecting a change. |
| Colfer and Baldwin, [mirroring evidence and exceptions](https://doi.org/10.1093/icc/dtw027) | Mirroring is prevalent but not universal; exceptions and organizational forms matter. | Assess local adequacy separately; recover decision authority and, when realization is claimed, the actual performers and Work. |
| DORA, [loosely coupled teams](https://dora.dev/capabilities/loosely-coupled-teams/), “How to implement” and “Ways to improve” | Serious software-design alternative: test actual independence, compare architectural trade-offs and change incrementally with operating dependencies visible. | Apply it within software-delivery use and the actual authority and assurance conditions. The page’s particular API policies and wider causal performance claims are not adopted as universal OCE rules; the paired construction adds no empirical superiority claim. |

Reopen when a recurring organization/product-or-service case needs another decision-changing candidate form, a current source changes the correspondence answer, or observed realization shows that the selected pressure and burden variables miss the actual constraint.

### OCE.7:12 - Relations

- `OCE.3` supplies organization concepts and correspondence assumptions. `OCE.4` supplies the organization-side contribution-architecture design. `OCE.6` can supply effective assignments and enabling relations needed by realization.
- `C.32.CONWAY` supplies correspondence framing and exact rows; `C.32.PAD` supplies project architecture decisions; `C.30` and `A.22` govern architecture content and selected structures.
- Available compatible `SYSE.1`, `SYSE.2`, and `SYSE.9` results may supply engineering focus, linked use/System concepts, and qualified contributions. Systems Engineering retains product architecture and realization.
- `OCE.9` consumes organization design constraints and later returns actual relation/capability evidence. `OCE.11` can coordinate organization-change and continuing-service Work. Operations returns operating observations.
- Governance, Administration, legal, labor, safety, privacy, finance, providers, HCD, and other practices keep their decisions, predicates, evidence, and authority.

### OCE.7:End


## OCE.8 - Compare Human, AI, Robotic, and Provider Arrangements for the Same Organizational Work Result

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a comparison of complete arrangements for obtaining the same result, including the present arrangement, relevant participant knowledge and protected conditions. The comparison can support a recommendation or a decision on allocation, development, a trial or rejection. It can also identify a premise or authority still needed.

### OCE.8:0 - Use This When

Can this organization obtain the same bounded result another way -- by repairing the current arrangement, developing a current holder, assigning another internal holder, obtaining a provider contribution, changing a Method or support arrangement, or configuring human, AI, robotic, and provider Systems together? Use OCE.8 when that is the live organization-change question, whether the present way works poorly, its suitability is uncertain, or another arrangement merits comparison.

First check that the governed result, receiving use, situation, horizon, and acceptance basis are current enough to hold fixed. If the real question is whether the result is still needed, affordable, correctly defined, or accepted for that use, return before comparing arrangements. Contribution deletion, demand reduction, and result redefinition are different decisions.

Begin with a bounded organization and contribution plus current-enough Work and relation evidence. Use available alternatives, assumptions, participant knowledge and protection limits from OCE.3 or another suitable account. Identify any missing perspective that limits this comparison.

The comparison may identify a missing authority, protection, access relation, provider condition or premise that prevents a choice. Use OCE.9 to realize a selected design or carry out a duly authorized bounded attempt. Until the necessary relations take effect, limit preparation to work that can proceed without them. Before dependent Work, establish the required choice or trial authorization, access, capability, and other necessary relations on their own grounds, or return the exact gaps.

Do not use OCE.8 for routine dispatch inside an already accepted arrangement, execution-time robot control, capability development alone, procurement alone, or product/service design alone. Return those questions to Operations, the applicable human-capability, AI, robotics, provider, Systems Engineering, or other owning practice.

#### OCE.8:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| result premise | The governed contribution or result, receiving use, situation, horizon, and acceptance basis held stable enough for same-result comparison. |
| Work-arrangement description | An episteme describing one possible-future way to obtain a result through named Work, performers or providers, capabilities, assignments and enabling relations, Methods and supports, authority and decision points, interfaces, recovery or exit, protected conditions, and evidence. Identify the actual Systems and relations separately when realization is claimed. |
| obtaining baseline | The separately grounded actual Work, performers, assignments, capabilities, supports, provider/service relations, authority, access, and direct relations currently relevant to the decision. |
| representative Work family | A class of work or results used when comparing arrangements for repeated work. For a one-time commission, use the particular work and result. For recovery design, trace the work that would use the service. Consider the disruptions it should withstand, including ones that can occur together. Find how far that work could continue, what would have to resume by when and which promises already apply (A.15.8 §4.2). For an assessment of one plan or performance, identify the WorkPlan or actual Work occurrence and the corresponding performer and authority basis. |
| arrangement fragment | Training, staffing, provider, interface, platform, automation, or another partial intervention that is not yet one complete way to obtain the governed result. |
| whole candidate arrangement | A complete-enough possible way to obtain the result under the same use, situation, horizon, acceptance basis, evidence window, and protected conditions. |
| participant contribution | Bounded evidence or a proposed alternative from people or other Agents whose knowledge of Work, burden, adaptation, authority, safety, service, providers or affected use can support the comparison or affect the decision. Agreement, a veto, authority, choice, adoption, or a changed relation each needs its own basis. |
| recommendation | An episteme proposing an option or probe and its grounds. A recommendation can inform a choice; authorization, assignment, provider commitment, and Work require their own decisions or realization evidence. |
| lawful disposition | An authorized decision to select an arrangement, authorize a probe, reject the set or redirect the work to resolve a specific missing premise, authority or supplier result. A report of a gap or a request for evidence can precede such a decision. |
| provision and enactment | Actual provider or internal Work, supplied results, effective assignments and relations, performed change Work, and later capability evidence. These require their own direct predicates and observations. |

### OCE.8:1 - Problem Frame

A bounded organization unit needs to determine how to obtain a contribution, or whether a different arrangement would improve its present way. Familiar responses are to recruit a specialist, train an incumbent, buy an AI service, automate a task, acquire a robot, outsource the result, add a platform, or ask current members to absorb more Work.

These proposals can hide unlike changes. The limitation may be one holder’s capability, an ineffective assignment, missing authority, an unusable interface, weak input evidence, a provider commitment, a Method defect, a shared platform bottleneck, or a recovery condition. A useful decision compares whole ways of obtaining one result rather than ranking people, tools, and suppliers as isolated substitutes.

### OCE.8:2 - Problem

Partial proposals are easy to present but may be incomparable as complete ways to obtain the result. A training course is compared with a provider service although the course does not repair the interface. A complete hybrid configuration is compared with a failing incumbent baseline. A robot demonstration is treated as a Work arrangement without assignments, safeguards, fallback, or service continuity. A provider promise is read as provision, and a recommendation is reported as a decision.

Static “human versus machine” allocation also hides distributed Work. Identify how people, AI Systems, robots, provider Systems, platforms, artifacts, authorized decision-makers, and affected participants are involved -- as performers, supports, providers, or participants in other relations, as applicable. A hybrid chosen on presumed superiority can add coordination and review burden while performing worse than the best applicable solo configuration.

### OCE.8:3 - Forces

| Force | Tension |
| --- | --- |
| same-result comparability | Candidates need one parity basis, while some attractive proposals quietly change the result, use, acceptance basis, or horizon. |
| completeness and speed | Whole arrangements expose real burdens, while an early decision may have missing inputs and limited time. |
| capability and acquisition | Developing current holders preserves knowledge, while another holder or provider may close the gap sooner. |
| automation and judgement | AI or robotic support can expand capacity, while interaction, review, control, recovery, and exception Work can erase the gain. |
| provider leverage and dependence | Providers can supply scarce capability or service, while custody, continuity, substitution, recovery, and exit can become new constraints. |
| participation and authority | Work and affected-use knowledge can change the options, while decision authority and specialist predicates remain separately held. |
| assurance and learning | A representative probe can discriminate among candidates, while a demonstration outside the receiving situation supplies false confidence. |
| continuity and change | A new arrangement may improve the target result, while migration and continuing service protect current contributions and affected Systems. |

### OCE.8:4 - Solution

Hold one result premise stable and first inspect the comparison already available. A competent joint-work or adaptive-allocation study may already compare complete ways, including dependencies, changing conditions, several costs, participant burden and recovery. If its candidate scope, receiving use, horizon, evidence and protected conditions answer this organization decision, use that result under C.38:4.4. Return the comparison to its recipient and, when a choice is due, to the holder of the decision authority. A domain study can also cover development, assignment or provider alternatives; its substantive coverage decides whether it is sufficient.

When an organizational question still affects the comparison, its basis or the choice, name it before extending the comparison. A study may, for example, assume one provider and a fixed support team while the organization must decide who will supply continuing support. Reuse its qualified task-allocation results. For an open design, use the families in §4.2 to find serious ways to obtain the missing contribution, including a repair of the current arrangement when it can meet the required result and conditions. C.38:4.1–C.38:4.4 develops comparable whole ways; its C.39 return constructs a missing obtaining connection. OCE.3:4.1.1–OCE.3:4.1.2 develops the grouping, allocation, information, decision, participation and support mechanism, and C.32.MWA checks conflicts and displaced burden. Keep technical allocation and control operations with their domain Methods.

Bound additional work by what it can establish for the comparison or choice. Use available participant and specialist results. For an unresolved assumption or protection, estimate what the inquiry could establish and the preparation, consultation and delay it would require. Where the gain does not justify that work, use the sufficient existing result, narrow the question or report the remaining limit. Establish a binding condition before relying on an option that needs it. Show which candidates or conclusions depend on the participant knowledge that is present or missing.

Compare complete arrangements. When a claim of human–AI or human–robotic synergy matters, consider what each could deliver without the other under the same terms, including the help and review allowed in each case. Compare with the best feasible solo performance, or bound it tightly enough to settle the comparison. For a claim of lower effort, total the unavoidable work in each feasible solo arrangement without counting any work twice. A combined arrangement that takes less than a lower bound valid for all of them wins on effort. One feasible solo way using no more effort than the combination refutes that claim. If the comparison remains open, identify which uncertain contributions could reverse it before seeking more evidence. If superior performance is claimed, check that the combination beats that comparator on the agreed measure. If only the combination is feasible, report what that enables. For a decision, put the complete-enough alternatives in the C.11 OptionSet, identify the authorized DecisionSubject and apply the ChoiceRule. The decision may select a way, authorize a discriminating probe, reject the set or direct the work to resolve a missing condition. A practitioner preparing advice can recommend a course or identify the basis still missing.

Recognition is cheap: a proposed staffing, provider, platform, automation, or hybrid answer that cannot yet be compared as one whole way is enough to enter. Assurance is stronger: a choice needs current authority, a frozen OptionSet and basis, protected-condition results, and enough evidence for the stated rule. Under A.15.8, a recovery design may precede a particular plan. An assessment of one plan or performance needs that WorkPlan or actual Work.

#### OCE.8:4.1 - Pattern-Use Unfolding

1. **Test the result premise.** State the governed result, receiving use, situation, horizon, and acceptance basis. If the result itself is in question, use OCE.1 or OCE.3 to recover the contribution from the work it serves. Take unresolved questions about demand, affordability, the product or service and acceptance to those who can establish the facts or make the decisions concerned.
2. **Bind the organization question.** Name the organization, required contribution, particular work or class under consideration, affected Systems, decision boundary, protected conditions, evidence window and intended user of the comparison.
3. **Carry decision-bearing participant knowledge.** Identify the available evidence or proposal and the arrangement, assumption, protection or comparison it supports or changes. If a needed perspective is absent, identify the affected conclusion. Preserve protection and burden limits. Keep the basis for agreement, a veto, authority, choice, adoption, and participation repair separate from these knowledge contributions.
4. **Recover the baseline needed for the comparison.** Establish the actual work or conditions on which the requested measure or decision depends. A verified total can establish the labour used on a completed job. For a proposed allocation, identify the performers, assignments, supports, authority, provider access, interfaces or recovery conditions on which that allocation relies. Establish a limiting contribution when one affects the comparison.
5. **Reuse a sufficient comparison or generate the missing alternatives.** Check the available domain comparison against this result and decision boundary. If it suffices, use it to answer the comparison or support the authorized choice. If the commission fixes the candidates, complete the comparison within that set. If finding alternatives is part of the work, use the missing contribution to decide where to look. Options can include developing a current holder, assigning another internal holder, obtaining a provider contribution, changing a Method/interface/platform/support arrangement, and allocating bounded Work across human, AI, robotic, provider or hybrid Systems for the unresolved question. Use the current arrangement as the baseline. Include it unchanged if it meets the required result and conditions, and consider a repair where one is needed. Explain what warrants excluding a way to supply the contribution when that exclusion affects the answer.
6. **Make each proposal comparable.** Follow a representative job from what prompts it to what the recipient can do with the result. Include any request, standing duty and acceptance decision that applies. Supply the steps each proposal leaves out, including who checks, handles failures and covers other work. Compare how the proposals handle the same disruption. Give each retained way the same required result, representative Work, use, situation, acceptance basis, scope, horizon, protected conditions, and honest account of any non-equivalence. Mark a baseline or fragment as baseline-only, incomplete, dominated, rejected, or retained for combination until it is whole.
7. **Preserve governed objects and truth status.** Keep performers, supports, capabilities, assignments, provider commitments and provision, participant contributions, authority, decisions, information and asset custody, interfaces, recovery, plans, actual Work, and possible configurations distinct.
8. **Compare whole consequences and full effort.** Compare characteristics that can affect the required conclusion, choice or its conditions, such as contribution quality, latency, cost and resource use, coordination, cognitive and physical burden, autonomy, safety, security, privacy, resilience, continuing service, affected-System consequences, reversibility, uncertainty, provider dependence and capability erosion. Include the preparation and modelling of the comparison itself, learning and transition, integration and review, and continuing support, recovery and change over the same horizon. Reuse common costs visibly; do not count them twice or omit them from only one way. For synergy, justify the solo comparison above. For repeated work, could today’s allocation change who can do the next job? Compare the courses of work in §4.2, allowing each arrangement to change the help it needs. Keep role-specific capacity and non-negotiable conditions separate from a total cost; state a chosen trade-off when no way is no worse on all relevant values.
9. **Freeze and decide lawfully.** For a choice, put only complete-enough ways in one frozen OptionSet. Name the DecisionSubject, current authority, comparison basis, ChoiceRule, probe value, retained alternatives, conditions precedent, and one lawful disposition. A recommendation remains separate.
10. **Return selected constraints and evidence needs.** For an authorized choice or trial, give the receiving contributors and OCE.9 the selected constraints, required relations and evidence needs. Report authorization, provision, performed Work, changed relations, capability, adoption, and organization results only with the support required for each claim.
11. **Trace changed premises.** Reopen the result premise when its use, demand, identity, horizon, acceptance basis, or affordability changes. Reopen all candidates that depend on a changed supplier result. Reopen the OptionSet when parity, authority, a protected condition, or another decision-bearing candidate changes.
12. **Stop at decision-usable sufficiency.** Stop when the recipient has the requested comparison, recommendation or supported limit. For a choice, provide the basis to select a way, authorize a discriminating probe, reject the set or identify the missing condition.

#### OCE.8:4.2 - Generate Serious Arrangement Families

| Arrangement family | Complete the candidate with | Return without overclaim |
| --- | --- | --- |
| develop a current holder or admitted collective | Exact holder System, target Work family, current capability envelope and evidence, limiting contribution, intervention and provider if any, protected conditions, and representative transfer check. | E.23.CDI and the direct human, AI, robotic, organizational, or domain development Method own development and transfer. Check transfer to the target Work separately from completion of training, tuning, calibration, tooling, or provider delivery. |
| recruit or assign another internal holder | Required contribution, candidate holder kind and actual System when known, capability fit, exact assignment species, authority, resource and access needs, integration Work, continuity, substitution, and evidence. | OCE.5 and OCE.6 own positions, obtaining assignments, and enabling relations. Assess capability and verify assignment effectivity separately from recruitment and titles. |
| obtain a provider contribution | Provider System, bounded Work/result/service/support, capability evidence, receiving acceptance, retained or supplied authority, information and asset custody, access, dependency, monitoring, failure return, continuity, recovery, substitution, and exit. | Procurement, contract, finance, legal, privacy, security, safety, Administration, and provider practices retain their direct results. A promise is not provision; provider success is not receiving-organization capability. |
| change a Method, contribution interface, or platform/support arrangement | Exact limiting result, Method or MethodDescription, direct contribution/interface relation, supporting System, changed burden, migration, trial, recovery, and evidence that the change addresses the bottleneck. | OCE.4, OCE.7, OCE.15, Method Engineering, Systems Engineering, Administration, Operations, or the direct platform owner retains the changed object and result. Test whether the realized change improves the named bottleneck. |
| allocate bounded Work across human, AI, robotic, provider, or hybrid Systems | Identify the result sought and any commitments already made, the intended or actual performers, their authority, the support they can draw on, and the dependencies between their contributions. Determine which allowed interruptions or combinations the arrangement must handle and what establishes that it can do so. | Use A.15.8 to assess continuation and recovery for this configuration. An applicable rule, a capacity bound, records or a trial can settle the question. Perform a trial if the order includes that work. A.13 and A.15.1 own actual performers and Work. Direct AI, robotics, human-factors, safety, and domain Methods own mechanisms and thresholds. |

When the parties have specified the alternatives, compare those under the agreed criterion. For an open design, use these families of alternatives to generate a credible arrangement and look for alternatives that could change the choice. To support a claim about all admissible ways, establish what covers the permitted range. If the current arrangement supplies the ordered result, use it on its existing terms where appropriate. Complete any comparison still due. One whole arrangement may combine several families. A failing baseline remains comparison evidence outside the target-result OptionSet; a partial intervention remains a component until the other required relations and conditions are supplied.

**Who could change the division of work next time?** Take an operation that may move to a colleague, a provider or an AI service. What must the team still be able to do for itself? Compare keeping that operation with transferring it, from the same starting conditions. If the comparison extends to a later job, include the first one where that choice could matter.

| What must still be possible? | The team keeps the operation | The supplier takes it on |
| --- | --- | --- |
| Recognise the occasion | What would the team see in ordinary work that could prompt a check or a new proposal? | What could the team see even if the supplier flagged nothing? Could it still inspect what the supplier left out? |
| Develop a better way | Who could question the rule while using it, try a change and explain why it works? | Who can put a challenge to the supplier, change the instruction or try a replacement in time? |
| Keep or acquire a skill | Which steps must someone attempt before getting help? Who can give feedback? | Where could they practise those steps if the service already chose the material or supplied the judgement? |
| Pass the work on | What would a successor need to reconstruct the choice and revise it? | Add any sources, access, reasons for selection and rights to intervene that would otherwise leave with the work. |

How could the team improve the service? Hold a reported result fixed. Could a change in the work call for a different response? If so, what evidence could the team use to tell the cases apart in time? Could the supplier obtain and use that evidence too? If so, try changing the service. Using its proposed rule, work out what it could now detect with those inputs. To assess what it actually detects, compare its reports with independent evidence, including work it may have missed. Suppose the service now uses that distinction to select what it sends back. Could a new omission go undetected? Compare retaining access to the original work, arranging an independent check and keeping the selection with the team. Charge any separate practice, checking, correction and upkeep to the arrangement that needs them. If practice is required and no separate occasion fits, try preserving it in the work itself.

Follow each alternative forward with the skills, means and obligations **that alternative** would leave. Compare keeping help fixed with changing it in response to the work ([C.32.MWA.PP §4.10](https://fpf.tools/C.32.MWA.PP:4.10)). Where skill or service improvement is uncertain, see which choices depend on it. To judge independent recognition, examine what the participant noticed before any hint. Compare performance on similar demands with comparable access and help to judge a change in skill. Check what the revised service now does separately ([C.40.JD §§4.3–4.4](https://fpf.tools/C.40.JD:4.3)).

For work that generates and then develops proposals, compare the current arrangement with one that separates initial proposals, technical revision and acceptance. Include a single performer when that performer can supply the required contributions. Specify who can produce each contribution, what each receives and who may decide whether an idea proceeds. A human, software agent, unit or provider can fill a role if its capability, access and authority fit. Preserve the original proposal and the reason for any substantive change during revision. Assess the usefulness of the final result, the ideas that survive to examination and the total demands on scarce reviewers. A new meeting or provider can increase the number of proposals while delaying the one test that would make them actionable.

In product ideation, [Girotra, Terwiesch and Ulrich](https://doi.org/10.1287/mnsc.1090.1144) compared groups working together throughout with groups whose members first worked individually and then together. The latter produced more ideas and ideas with higher external quality ratings. For the five ideas each group selected, the advantage depended on the measure. Purchase-intent ratings favoured the hybrid arrangement, while the business-value ratings showed no statistically detectable advantage. Test the choice and acceptance of proposals against the receiving work’s criterion. [Jeppesen and Lakhani](https://doi.org/10.1287/orsc.1090.0491) studied self-selected solvers responding to broadcast problems. Solvers could bring knowledge from outside the problem’s field. These findings support comparing who contributes which expertise and when. A decision to withhold expertise needs evidence for that particular arrangement. Select a separation when the relevant working comparison supports it. Keep direct expert work available when it already supplies the needed result.

#### OCE.8:4.3 - Keep Configuration, Choice, Provision, and Enactment Separate

Use the commissioned work or class to generate possible arrangements. To design for recovery under A.15.8, work back from the service, allowed disruptions and recovery time to the contributions and support needed. To assess the intended performance in a particular plan, identify that present WorkPlan and the performers it names. Use the plan to say who is expected to do the work and how. To say who actually did it, follow the evidence of performance. For an A.15.8 probe of an actual configuration, identify the Work occurrence and recover its performers and supports. For a baseline characteristic, use evidence sufficient for the characteristic and its population. An aggregate may establish total effort without distinguishing every performer. A claim about who performed a particular action requires grounds for that attribution.

A recommendation can propose a preferred option or probe. Choose now additionally requires a named authorized DecisionSubject and sufficient current basis. Probe again requires an authorized reversible probe whose observations can discriminate among pending options at proportionate burden. Reject current set means no complete option survives the rule. An authorized decision may redirect the work to settle a specific missing premise, authority or supplier result. A practitioner who identifies the gap or requests evidence can report that work before any decision is made. For a later claim about provision, performed Work, a changed relation, capability, adoption or effectiveness, establish that result on its own evidence.

#### OCE.8:4.4 - Record the Result

| Result position | Required content |
| --- | --- |
| result premise | Governed contribution/result, representative Work, receiving use, situation, acceptance conditions, scope, evidence window, horizon, and premise-return conditions. |
| organization boundary | Organization, affected Systems, decision boundary, protected conditions, and intended user of the comparison. |
| current arrangement | The work, conditions and evidence needed for the comparison. An aggregate may settle a measure. Identify performers, assignments and dependencies when the conclusion relies on their particular contribution. |
| participant knowledge | Contributor or missing perspective, bounded evidence/proposal or protection limit, and the candidate, assumption, condition or conclusion it supports, changes or leaves open. |
| generation account | Sufficient existing comparison and its applicability, or the unresolved question, families considered, combinations and value-based rejection reasons. Keep each fragment’s baseline-only, incomplete, dominated, rejected or retained-for-combination status. |
| whole candidates | Same-result parity, Work/configuration, capability/development, assignment/authority, Method/interface/platform, provider, protected-condition, consequence, recovery/exit, and evidence positions. |
| comparison | Gains and losses material to the comparison or choice, full preparation and continuing-use burden, uncertainties, applicable best-solo comparator, non-negotiable conditions and any accepted trade-off. |
| choice boundary | For a decision, the DecisionSubject, authority, frozen OptionSet, comparison basis, ChoiceRule, outcome and applicable conditions. For a recommendation or unresolved question, its grounds and any missing authority or evidence. |
| continuation | Direct supplier requests, selected possible-future constraints, evidence obligations, realization boundary, and local or premise-level reopen conditions. |

Reuse current accounts of Work, Systems, capability, assignments, Methods, decisions, evidence, and relations. Record only the positions needed to understand or act on this comparison.

#### OCE.8:4.5 - What Changes in Practice

A practitioner can compare complete ways to obtain the required result, use participant knowledge and protect the conditions each way needs. The recipient can distinguish the recommended option, an authorized choice or trial, rejection and a specific unresolved question. OCE.9 receives the implementation conditions when a choice or trial is authorized.

### OCE.8:5 - Archetypal Grounding -- PumpWorks Weekly Evidence Arrangement

PumpWorks intends weekly evidenced AI-inspection releases usable by the product and service organization while field service continues. The obtaining functional handoff produces the package quarterly, so it is useful baseline evidence but does not satisfy target-result parity.

The comparison inherits OCE.3 contributions by decision effect. Product, Electrical, and Software describe their integration Work, version dependencies, incompatibility returns, trace needs, and review burden. Safety supplies independent evidence-acceptance conditions and exceptions. Field Service and the service liaison supply continuing-service, incident-return, and fallback knowledge; customer-use evidence remains missing. Leave open whether the fallback lets customers continue their work. The missing trial authority below already prevents a trial. The platform participant contributes knowledge of shared rig capacity, access, and recovery. The provider explains artifact, support, access, assurance, failure-return, and knowledge-retention conditions. Each contribution changes named assumptions or options. Agreement, a veto, trial or release authority, a choice, and adoption each require their own basis.

Family fragments are classified before choice:

| Generation input | Disposition | Why it is not yet a target-result option |
| --- | --- | --- |
| obtaining functional handoff | baseline-only | It misses weekly cadence and repeats integration burden. |
| develop Engineer-E27 | incomplete | It does not repair inputs, interface failure, capacity, recovery, or assembly. |
| second internal holder | retained for combination | It still needs capability, assignment, access, integration, continuity, and authority. |
| provider end-to-end package | rejected | It conflicts with access/confidentiality, receiving knowledge, recovery, Safety acceptance, and release authority. |
| interface/platform repair | retained for combination | It repairs evidence flow but not review judgement or capacity. |

Three complete possible-future ways share the weekly result, bounded release family, evidence interval, OCE.4 crossings, independent Safety evidence acceptance, separate release decision, continuing service, and manual/revert need:

| Option | Whole arrangement | Decision-reversing unknowns |
| --- | --- | --- |
| PW-WA-INTERNAL-PLATFORM | Engineer-E27 manually reviews traces and assembles the package over versioned inputs, permitted automated rig collection, a provider-artifact handoff with established custody, and a manual/revert path; Safety accepts evidence and the release director decides release. | Weekly capacity, review error and time, handoff latency and provenance, service burden, and recovery. |
| PW-WA-DUAL-HOLDER | Assign a second qualified integration holder; both holders partition and cross-review Work over the same interface, rig, Safety/release, continuity, fallback, and provider-artifact conditions. | Capability and assignment, acquisition time and cost, coordination, shared access, continuity, and substitution. |
| PW-WA-HYBRID-TRACE | The provider’s AI System proposes trace links from permitted versioned content; rig support collects named results; Engineer-E27 accepts or rejects each suggestion and assembles the package after checking E27’s provider-tool use and addressing any confirmed gap; Safety and release decisions stay separate and a manual/revert path remains. | Effective access, confidentiality and custody, provenance, false links, mismatches, review burden, provider/model failure return, and specialist-safety conditions. |

The constructed ChoiceRule excludes a way that cannot preserve Safety and release authority, confidentiality, provenance, service continuity, or practicable failure return. Consider a hybrid trace probe before committing to a provider or acquiring another holder. Recommend it only if attainable findings on false links, burden or recovery could improve that choice enough to warrant preparation, protection and delay. Selection would require the separate decision described below.

No exact PumpWorks trial DecisionSubject or effective arrangement-trial authority is supplied. Engineering sponsorship, Safety acceptance authority, and release authority do not substitute. Provider repository access is decided but ineffective, and protection, recovery, burden, and specialist-safety results remain unresolved. Report the missing trial authority, access and protections. Before a trial, identify who can authorize it, its scope and duration, and establish the required custody, provenance, recovery and specialist-safety conditions.

The requested PW-TraceReview-RepresentativeProbePlan has yet to be developed or authorized, and no trial has been performed. If a probe is authorized, its owner first specifies the work in a WorkPlan, naming the proposed performers as such. If Work later occurs, admit that exact occurrence and independently recover actual performers. For a comparison of proposed links, give each arrangement the same inputs and compare completeness and false links against the same independent assessment. To compare delivery of a reviewed package, include the work needed to check mismatches, recover provenance and handle provider failures, and count the review burden. Keep the required acceptance and release decisions in each arrangement. An unaided suggestion alone cannot establish delivery of that package.

#### OCE.8:5.1 - Unlike Transfer Probe -- Emergency-Department Medication Reconciliation

A public hospital emergency department considers third-party AI support from medication-history assembly through acceptance of the reconciled list and any medication-order action. Continuous service, patient and worker protection, privacy, licensed practice, and statutory authority remain in force. PumpWorks thresholds, roles, and options do not transfer.

Use applicable accounts from the affected parties. Clinicians and pharmacists can explain reconciliation work, exceptions, handoffs, suggestion review and fallback. Emergency-department workers, Operations and service staff can establish queue, coordination, downtime and continuity conditions. Patients and caregivers can speak to medication use, communication, privacy or protection they experienced. Provider staff can explain service boundaries, data handling, support, failure, substitution and exit. Where a missing perspective matters, seek it from a participant who can supply it or identify the affected conclusion. Use the evidence to support, qualify or revise the comparison. Clinical and legal conclusions, agreement, veto, authority, choice and adoption have their own grounds.

| Direct owner | What absence blocks | Result needed to reopen the affected option |
| --- | --- | --- |
| clinical governance and licensure | Any discrepancy acceptance, reconciled-list acceptance, or medication-order action assigned to provider AI/staff or an unqualified holder. | For each action and holder: allowed, conditional, or forbidden, with authority/licensure basis, scope, supervision, escalation, interval, and evidence. |
| safety evidence specific to displaying AI suggestions | AI-suggestion options and their probe, not a complete clinician-only way. | Conditions for displaying, using, checking, overriding, escalating, and stopping suggestions, plus comparison, failure, and clinician-only fallback evidence. |
| privacy, information governance, and cybersecurity | Any unapproved data flow or provider service. | Permitted fields, purpose, accessors, locations, interval, provider access, custody, retention/deletion, provenance, incident return, and patient-information condition. |
| provider, procurement, contract, and service | Reliance on an unproved promise, continuity, recovery, substitution, or exit. | Bounded promise and capability evidence, continuity window, failure return, substitution, exit, and data/model/artifact/knowledge return. |
| Operations, workforce/labor, human factors, and patient/worker protection | Any arrangement or probe whose service burden or fallback cannot be compared safely. | Service window, queue/workload and coordination burden, downtime/manual fallback, staffing constraints, protection conditions, and stop/revert observations. |

For each provider contribution, use only the action and holder combination permitted by the direct authority, licensure, safety, and data-governance results. Bounded processing or suggestions can be considered within those conditions; clinical acceptance or medication-order action needs its own affirmative basis. Verify provision separately from a commitment and qualify capability for the required Work envelope separately from one successful case. Keep applicable clinician-only and AI-only comparisons visible; reject AI-only enactment when a direct authority or safety result forbids it. When a required result is absent, keep the dependent action blocked and name the request and affected option. Apply the jurisdiction-specific conditions to the actions assigned to the provider and the supervising practitioner.

#### OCE.8:5.2 - A Sufficient Comparison and a Changed Support Condition

In this variation, Operations Director D12 is authorized to choose the arrangement and receives a qualified joint-work study for eight weekly releases. Safety acceptance and release authority remain separate. The study covers representative normal and failure cases, versioned inputs, effective access, capability, role-specific capacity and continuing field service. It compares human trace review with AI-assisted review over the same interface repair and manual fallback. The supplied Safety condition requires a qualified human to accept each trace link; an AI-only trace-review way therefore fails that condition. The human trace-review way is the best applicable solo comparator here. Another-holder and provider alternatives have already been examined and offer no decision-changing advantage within this horizon.

The following person-hours are supplied planning assumptions, including all preparation, learning, coordination, review and support within the stated boundary. Suppose both remaining ways meet the protected conditions and minimum result quality. Provider fees and other resource costs are stipulated equal. The rule first requires the protected conditions and minimum result quality, then minimizes total effort; the qualified role capacities cannot be exchanged merely because the totals fit.

| Complete effort over eight releases | Human review with interface repair | AI suggestions with human review |
| --- | ---: | ---: |
| Completed comparison study, common to both ways | 6 | 6 |
| Common interface preparation, independent acceptance and field-service continuity | 20 | 20 |
| Additional setup and learning | 8 | 16 |
| Produce, review and integrate eight packages | 64 | 40 |
| Trace-tool support, expected recovery and fallback readiness | 8 | 12 |
| **Total person-hours** | **106** | **94** |

The decider chooses the AI-assisted way on these supplied grounds and sends its conditions to OCE.9. The study already answers the organization question. Establish the assignments, provision or performed Work separately if the selected way is realized.

Before commitment, the provider changes the support offer: PumpWorks must now retain recoverable local trace artifacts and monitor their export. The study had held that contribution fixed. Manual export and monitoring would add three hours per release to the AI-assisted way, raising its total to **118**. The unchanged human-review way remains **106**. If the domain study can qualify this amendment, its updated comparison is sufficient too.

**Choose with the present basis.** The qualified human-review way remains available at **106** hours. An unresolved AI-support question does not prevent that choice. The case supplies no credible prospect of a sufficiently cheaper support repair, or a further warranted claim needed for the current decision, to justify commissioning a four-hour extension. D12 chooses the human-review repair now and sends its conditions to OCE.9.

**Reconsider an attainable inquiry.** Compare a feasible inquiry with the available 106-hour continuation under C.11.DUA:4.1–C.11.DUA:4.4. With four inquiry hours and the original 94-hour AI-assisted way, a repair’s additional setup and continuing support would have to total **less than eight hours** merely to leave a possible effort saving. That threshold is necessary for this saving claim, not sufficient reason to inquire: the prospective result must be attainable within the decision window and worth its uncertainty, displaced work and downside. Another needed claim or protected condition could justify a different trade-off, but it would need to concern the chosen receiving use; missing custody for an unchosen AI way does not disqualify the human way.

**Conditional support construction.** If a later question warrants completing another support candidate, work backward from the recoverable package to the missing retained artifacts, then forward from the available versioned store under C.39:4.3. A platform participant proposes automatic export to that store, with Engineer-E27 checking failures and returning to manual export. This combines a platform change and support assignment while retaining the provider’s trace suggestions. The local technical result supplies the export mechanism and its failure conditions; capability, access, capacity and custody evidence require their own basis.

Suppose those contributions are qualified and completing the candidate exposes **12** additional setup/learning hours and **8** additional support hours over the original AI-assisted way: **114** in total. If four common inquiry hours had been spent, the totals would be **110** for human review, **122** for AI assistance with manual export, and **118** for AI assistance with automatic export and internal support. Human review would still be selected, at **four hours more** than choosing it on the present sufficient basis. The twelve-hour gap between the first two post-inquiry alternatives is an arrangement difference, not a saving produced by the inquiry. These conditional calculations retain the support construction without recommending its investigation now. Keep an unsupported candidate conditional; a later material change in support cost, evidence or horizon can reopen the affected comparison. OCE.9 establishes the selected arrangement’s remaining realization conditions.

### OCE.8:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| technology-first framing | The tool or supplier becomes the decision subject. | Hold the result premise and representative Work stable, then generate whole arrangements. |
| novelty preference | The obtaining arrangement is excluded because it is familiar. | If the choice is open, include the present arrangement when it can supply the result for that use within the applicable limits. Consider a repair when a change could make it adequate. |
| fragment comparison | Training, hiring, outsourcing, platform, and automation labels are compared as if complete. | For each proposal, identify who would supply the missing work to the same acceptance standard. Keep incomplete proposals out of the choice until those gaps are covered (§4.2). |
| hybrid optimism | Human–AI or human–robotic coupling is presumed synergistic. | Compare against the best feasible solo result or a sufficient bound, including interaction burden in the combined arrangement. If neither can do the work alone, establish what the combination makes possible (§4). |
| provider halo | Contract, catalogue, or demonstration is read as provision and capability. | Recover capability evidence, acceptance, custody, continuity, recovery, substitution, and exit. |
| participation theater | A workshop is said to provide consent, authority, or adoption. | Identify the contribution that supports or changes the comparison and establish any claimed agreement or decision authority separately. |
| generic oversight | “Human in the loop” replaces exact decision, control, override, escalation, and evidence. | For each action, check who may decide under the rules for this work and jurisdiction, who can intervene or override in time, what evidence they receive and where they can refer exceptions. Obtain any material missing determination from the competent source. |
| recommendation inflation | A preferred probe becomes a ChoiceResult. | Report the recommendation as given. For a claimed choice, establish the decision, the rule and the holder who was authorized to make it. |

### OCE.8:7 - Conformance Checklist

- [ ] The governed result, receiving use, situation, horizon, and acceptance basis are stable enough for same-result comparison, or the exact premise return is named.
- [ ] The comparison identifies the organization, contribution, work or class covered, affected Systems, authority, protected conditions and evidence window.
- [ ] The obtaining baseline is grounded, including any contribution or relation shown to limit it.
- [ ] Current and missing participant perspectives are connected to the exact candidate, assumption, protected condition, comparison position, or conclusion they support, change or leave open.
- [ ] The comparison covers what was commissioned. A sufficient existing comparison is reused on its stated basis. In an open design, the work develops a serious way to obtain the missing contribution and examines alternatives that could change the decision. The grounds for excluding a way apply to the range claimed.
- [ ] Only complete-enough whole ways under one parity basis enter the OptionSet.
- [ ] A claim of superior combined performance has grounds for the best feasible solo result or a sufficient bound, with preparation, transition, review and continuing support compared over the same horizon. If only the combination is feasible, the account establishes that difference. Where the assignment changes what participants could do next, the comparison follows those changes through the later work in scope.
- [ ] Work family, WorkPlan, actual Work, intended performers, actual performers, supports, and configuration claims remain distinct.
- [ ] Capability, assignment, authority, recommendation, choice, provider promise, provision, Work, adoption, and enactment remain distinct.
- [ ] For a choice, the DecisionSubject, authority, OptionSet, comparison basis, rule and outcome are clear. A recommendation or blocked choice identifies its grounds and any unresolved conditions.
- [ ] An A.15.8 recovery design shows what can continue or resume in time for the intended use under the interruptions in scope, including those that can coincide. It accounts for any commitments in force. An assessment of a particular plan uses that present WorkPlan. For an A.15.8 probe of an actual configuration, identify the admitted Work and independently establish who performed it. For a measure of past work, use the evidence the measure needs (§4.3).
- [ ] Direct specialist, provider, realization, participation-repair, and OCE.9 returns name the result needed and what it changes.

### OCE.8:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “Automate 60 percent of the process.” | Name the result and Work, then specify performer/support roles, interfaces, authority, recovery, and evidence for complete candidates. |
| “Train the current team or outsource.” | Complete both ways around capability, access, integration, provider, continuity, and transfer conditions before comparison. |
| “AI plus a reviewer is safest.” | Use applicable safety and authority results, obtain a missing result where it matters, and compare human-only, AI-only when admissible, and combined performance at parity. |
| “The vendor owns the outcome.” | Separate supplied Work/result/service, receiving acceptance, retained authority, provider capability, provision, and exit. |
| “The robot passed the demo.” | Check what the demonstration establishes for the required use, safety conditions and recovery. What did the robot do and what support did it need? Test the proposed arrangement against the disruptions the service must cover. |
| “Participants chose the hybrid.” | Establish whether the participants proposed the hybrid or chose it under applicable authority. Report the proposal or the decision with its grounds. |
| “Start the pilot and decide later.” | First name the trial DecisionSubject, authority, reversible probe, protected conditions, evidence window, and stop/revert rule. |
| “OCE.8 selected it, so the new arrangement exists.” | Return selected constraints to direct owners and OCE.9; observe actual Work, relations, capability, and results separately. |

### OCE.8:9 - Consequences

The organization can compare development, assignment, provider, Method/interface/platform, and hybrid possibilities without collapsing them into one automation scale. Baselines and fragments stay visible, participant knowledge supports, qualifies or changes the comparison, and a missing authority or safety result becomes a precise return.

Some proposals may remain outside the OptionSet, and the current result may be reroute rather than a choice. Whole-candidate evidence can require specialist, provider, participant, and Operations work before a lawful probe or allocation is possible.

### OCE.8:10 - Rationale

The organization needs to decide how to obtain a bounded contribution through representative Work under current conditions. That frame keeps development, assignment, provider, Method/interface/platform, and hybrid branches comparable while their changed objects and direct owners remain distinct.

Current joint-work design can already handle the interactions that defeat static allocation. Dynamic human–robot planning and allocation treats changing human and robot conditions, feasibility, several objectives and reassignment; AI risk management includes costs, alternatives, third-party conditions and recovery. OCE.8 therefore accepts a sufficient domain comparison. Its additional contribution is to complete an unresolved organizational choice using the same qualified domain results, such as who supplies support and how that changes the whole obtaining way. The extra comparison consumes time too. Compare an optional extension with the best course already supported. What could the inquiry add to the answer or its grounds, at what cost and in time for which use? Count the cost of finding out even if the same arrangement would still be chosen. Section 5.2 shows why a change of provider terms can reverse the choice without warranting another study.

Choice remains a separate governed act. Recommendation, provider commitment, configuration testing, provision, performed Work, capability change, participation repair, adoption, and operating-organization capability each need evidence of the relevant decision, relation, work or result.

### OCE.8:11 - SoTA-Echoing

#### OCE.8:11.1 - Current-Line Selection for Work Arrangements

| Comparison position | Selected result for practice |
| --- | --- |
| Current question | Which complete arrangement should obtain one bounded organizational result, given qualified task-allocation results and the full effort of deciding, preparing and sustaining the alternatives? |
| Selected current line | Reuse a sufficient same-result domain comparison. Extend only an unresolved organizational choice through C.38, C.39 and OCE.3, keeping feasible incumbent repairs, the applicable best solo way, participant knowledge and protected conditions visible. |
| Serious current alternative | Use a competent joint/adaptive-work design directly. Lagomarsino et al., §§3–4, explains planning and allocation with feasibility, changing conditions, multiple objectives and switching costs. For AI use, NIST AI RMF Map 3 and Manage 2.1 include benefits, costs and viable non-AI alternatives, with continuing third-party and recovery work. |
| Sufficient exit and remaining issue | When that method or its supplied result already covers the decision-bearing organizational alternatives and burdens, it is sufficient, including when it covers development or provider choice. Additional OCE work is useful when, for example, a qualified allocation study fixes a support contribution that the organization must now obtain differently. Missing scope in that particular result is the reason to extend it; a domain Method can itself supply the extension. |
| Adopt, adapt and construct | **Adopt** joint/adaptive interaction and whole-use cost questions. **Adapt** their results at the organization’s scope through §4 and steps 5–8; retain domain algorithms with their direct Methods. **Construct** only the missing whole-way connection with the stated suppliers. §5.2 works both sufficient reuse and a support change through an explicit choice rule on conditional inputs. |
| Full-effort comparison and chosen trade-off | Compare the same receiving result and horizon, using the same qualified domain evidence on both sides. Charge preparation, modelling, learning, coordination, review and continuing support to the ways that require them. Sufficient reuse adds no second account. Appraise an additional inquiry against the best currently qualified continuation, including any separately needed warranted claim. In §5.2 the 106-hour human way is already sufficient; the conditional inquiry would leave it selected at 110 hours. The case therefore stops without that extension and retains its support construction for a justified reopening. |
| Reopen | Reconsider the affected choice when a domain result covers the residual question more cheaply, a candidate or protected condition changes, or new workload, support, evidence or horizon reverses the comparison. An unchanged complete comparison needs no new family exercise. |

#### OCE.8:11.2 - Source Contributions, Limits, and Currentness

| Source line | Retained contribution | Use boundary and currentness |
| --- | --- | --- |
| Current FPF A.15.8, A.2.2, E.23.CDI, C.38→C.39, C.32.MWA and C.11; OCE.3 | **Adopt:** exact configuration inputs, holder-specific capability, sufficient-result reuse, construction of missing obtaining connections, whole-arrangement conflict checks and separate choice. | C.38:4.1–C.38:4.4 and C.39:4.3 supply comparison and construction; OCE.3:4.1.1–OCE.3:4.1.2 develops the organizational mechanism. Use the applicable authorization and evidence of realization. Where a new authorization is required, obtain it from the holder of that authority. |
| Naikar et al., [distributed and joint human–AI design](https://doi.org/10.1080/00140139.2023.2281898) | Distributed teams, artifacts, networked technologies, communication, adaptation, and self-organization replace a dyadic human-versus-machine frame. | Treat the conceptual synthesis and illustrative application as design input; qualify the local allocation Method and institutional authority separately. |
| Waterson et al., [function allocation for responsible AI](https://publications.ergonomics.org.uk/publications/function-allocation-for-responsible-artificial-intelligence-how-do-we-allocate-trust-and-responsibility) | Interdependence, joint operation, decision and responsibility points, outcomes, authority, dynamic trust, failure, and recovery extend static allocation. | The evidence comes from an early framework and small experiments. Select local responsibility predicates, legal rules, and organization-design Methods for the actual setting. |
| Vaccaro, Almaatouq, and Malone, [human–AI meta-analysis](https://doi.org/10.1038/s41562-024-02024-1) | Human-only, AI-only, and combined comparison remains visible when synergy matters; task type and the best solo alternative can reverse the answer. | The evidence covers heterogeneous experiments through June 2023. Test local comparative performance and obtain authority, safety, and provider conditions separately. |
| NASA, [Objective Function Allocation Method](https://techport.nasa.gov/projects/95457) | **Adapt:** compare joint crew, automation and robotic arrangements through work models and several performance measures, including off-nominal conditions. | The project description proposes the approach; the closeout summary reports simulations and experimental confirmation. Completed-project metadata and that summary do not qualify transfer to a local organization: obtain the relevant validation and receiving-use evidence before relying on effectiveness. |
| Lagomarsino et al., [adaptive task planning and dynamic role allocation](https://doi.org/10.1146/annurev-control-022624-013624), 2026, §§3–4 | **Adopt** as a serious current rival: planning, feasibility and adaptive allocation account for changing conditions, workload, quality and switching costs. | The review explains several methods and their limits, not one universal algorithm. Robotics control, safety thresholds and local algorithm qualification remain with engineering and Operations; §4 reuses their sufficient results. |
| ISO [6385:2016](https://www.iso.org/standard/63785.html) and ISO [10218-1/-2:2025](https://www.iso.org/committee/5915511/x/catalogue/) | Human, social, technical, equipment, workspace, environment, skill, well-being, lifecycle, and current industrial-robot safety conditions belong in applicable comparisons. | Check which edition and requirements apply to the arrangement. Use the relevant requirements in the comparison, then qualify performers, capability, authority, and safe use for the actual arrangement. |
| NIST [AI RMF 1.0 Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) and [human–AI interaction appendix](https://airc.nist.gov/airmf-resources/airmf/appendices/app-c-ai-risk-management-and-human-ai-interaction/) | **Adopt:** Map 3’s benefit/cost and scope questions, Manage 2.1’s viable non-AI alternatives, and third-party, monitoring, recovery and retirement conditions. These can support a sufficient domain comparison. | The voluntary 2023 framework is under revision. It supplies risk-management outcomes; the local comparison must still provide its allocation mechanism, authority, capability and provider evidence. |
| Aksin and Masini, [shared-service organization configurations](https://doi.org/10.1016/j.jom.2007.02.003) | Shared-service configurations and their effectiveness are contingent rather than one universal best practice. | Qualify transfer from administrative and business services before choosing an internal, external, engineering, clinical, robotic, AI, or mixed arrangement. |
| Goth et al., [shared-service administrative cost evidence](https://doi.org/10.1108/JSTP-10-2024-0345) | Objective cost-reduction evidence for administrative shared services is often weak or methodologically under-specified. | Support any claimed cost gain or capability with evidence applicable to the proposed service. A claim of provision concerns the service actually supplied. |

When a changed source or specialist result alters an assumption, obligation or comparison for this arrangement, reopen the affected result premise, candidate or OptionSet. Return a missing reusable arrangement move exposed by use to OCE.15.

### OCE.8:12 - Relations

- OCE.1 supplies the bounded organization and contribution. OCE.2 supplies actual Work, direct relations, and evidence. OCE.3 supplies alternatives, assumptions, participant contributions, missing voices, and protection or burden limits that can support, qualify or change the comparison or choice.
- OCE.4, OCE.6, and OCE.7 may supply contribution specifications, obtaining assignments and enabling relations, and paired-architecture constraints.
- Use A.15.8 §§4.1–4.2 to design for recovery before any particular plan exists. Trace the work that would rely on the service. Consider delays and interruptions, including those that can coincide, to find what must continue or resume and by when. Include any promises already made. For assessment of a particular plan or performance, use the present WorkPlan or the admitted Work occurrence respectively. A.13 and A.15.1 govern actual performers and Work.
- A.2.2, E.23.CAE, and E.23.CDI govern capability identity/evidence, ambiguity-resolving probes, development, and transfer. C.38 and C.11 govern same-result comparison and choice mechanics.
- OCE.5 and OCE.6 retain positions, assignments, and enabling relations. OCE.4, OCE.7, OCE.15, Method Engineering, Systems Engineering, Administration, Operations, and platform owners retain the objects and results they change.
- Provider, procurement, contract, finance, legal, labor, privacy, security, safety, human-factors, AI, robotics, target-domain, and governance practices retain their predicates, evidence, thresholds, commitments, and authority.
- OCE.9 later receives selected possible-future constraints and returns actual bounded organization-capability evidence and gaps. OCE.10 retains participation and target-working-culture repair. Use those patterns when realization or participation repair becomes the current question.

### OCE.8:End

# Part III - Realize Change While Work Continues

## OCE.9 - Realize a Bounded Organization-Capability Increment

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a tested, condition-qualified ability of an organization to obtain a bounded contribution or related contributions through representative work, or a specific condition that remains unrealized, its consequence and a feasible repair where one is known.

### OCE.9:0 - Use This When

A design has been selected or a bounded attempt authorized. Determine whether the organization can supply its intended contribution under the receiving conditions. Use a sufficient existing implementation result. When a gap remains, establish the needed relations, exercise the relevant work and use the results to qualify the capability or locate a repair.

Start with what the receiving work requires and what will trigger or sustain it. This may be a request, a scheduled action, a continuing duty or a change someone needs to notice. Identify the contributions, decisions and support it needs, including a response to exceptions that could defeat the intended use or that the organization has promised to handle. A first finding may identify a gap in access, authority, learning, support or service.

A selected design or an authorized bounded attempt can still contain unrealized relations. Use established relations where they apply. Before dependent action, secure any missing authorization or enabling contribution from the party able to supply it. An arrangement recommendation alone supplies neither a choice nor trial permission.

Do not use this pattern for an isolated tool installation, one person's training, introduction of one Method, or a product-integration question that has no organization-change difficulty. Use the direct professional Method for that question. OCE.9 consumes its result when the organization contribution needs it.

### OCE.9:1 - Problem Frame

A change practitioner and the participants responsible for the work need to make a designed contribution possible while the organization continues working. The difficulty often lies between otherwise competent participants: the request uses one version, a provider returns another, a holder cannot inspect the source, or nobody can accept an exception without improvising.

The organization needs the ability to obtain a stated contribution under stated conditions. The result identifies the usable contribution and its limits, or the condition that still prevents the organization from supplying it.

### OCE.9:2 - Problem

Separate completion reports hide broken crossings. Staffing can be complete while access is ineffective. Training can be complete while the receiving task offers no opportunity to use it. A successful demonstration can depend on a facilitator who will not be present in ordinary work.

The organization needs grounds for the contribution in its intended use and on any terms already agreed, including how an interruption will be handled when continued service requires it. It must retain which conditions were supplied, which actions occurred, and what the observed result can support.

### OCE.9:3 - Forces

| Force | Tension |
| --- | --- |
| Small increment | A small change is easier to recover from, but a fragment that never reaches a receiving use cannot demonstrate organization capability. |
| Integration | Participants must work together, while assignment, authority, access, provision, learning and acceptance remain different results. |
| Representative practice | Realistic work exposes failures, but exposure must stay within the authorized and protected envelope. |
| Continuing service | Learning, supervision and recovery require time that existing service may already consume. |
| Repetition | Repeating a task with the same help can reveal variation in supported work. What would the organization still be able to supply if that help ended? |

### OCE.9:4 - Solution

*What must the organization be able to supply? → Which part of the claim does the existing work support? → Where could the contribution still fail? → What must we secure before trying it? → Who can keep it working in the situations we expect and on any terms we have promised?*

#### OCE.9:4.1 - Select a complete, small contribution

Name the changed organization, receiving user, contribution, current arrangement and either the selected design or the duly authorized bounded attempt. Hold the acceptance basis and representative work family clear enough to recognize success and failure. If the desired result itself is disputed, return to OCE.1 or the result owner. When the OCE.8 comparison has yielded a recommendation and no decision yet authorizes action, report the missing arrangement or trial decision.

Start with the receiving decision, useful output or condition that must hold throughout a period. For a continuing duty, trace what has to remain available during other work and at handovers, even if no request comes in. Follow it back to the work the organization must do, including any challenge and correction needed to make the result usable. Can this work reach the recipient with the support we intend to retain? If a test stops at one enabling condition, follow what the result establishes for the recipient. Which connections do the established arrangements ensure once that condition holds? What still depends on a participant’s judgement, the provider’s performance or another condition (§5.1)?

State the permitted variation, observation window, protection and recovery conditions. When the increment serves several product uses, retain the differences and joint demands that qualify its capability. To extend a result to another use, check that the needed action, its conditions and the demands on shared means are covered together. Use an existing work note if it carries these facts.

First compare available implementation, integration or introduction results with this receiving use. A competent effort may already have established the contribution and its ordinary and exception paths, with current participants, support, protection and observation limits. If that result is sufficient and the receiving owner accepts its service consequences, use it and return the bounded result in step 4.6.

Otherwise name the organizational claim still unsupported and the first additional action or relation that could settle it. Compare a competent continuation of the existing implementation with the proposed remaining work here, on the same contribution, configuration, window, protection and available results. Include participant effort, preparation, retained support, learning only if selected, service displacement, exception recovery and follow-up. Where both call for the same work, use one plan and its results. Compare the attainable contribution and its full burden with the available continuation, an accepted delay or a narrower result. Use steps 4.2–4.5 for the remaining realization work. Section 5.1.2 applies this comparison to a change in support.

#### OCE.9:4.2 - Trace the contribution and exception paths with participants

Trace the contribution back from its use to what starts or sustains the work, such as a request, a schedule, a standing duty or an event the participants must notice for themselves. Where the work requires recovery or a reply to an exception, follow that connection through to its recipient. Use the available evidence to identify each input, contribution, recipient and acceptance or return condition. When an action or difficulty is unclear, consult the participant who performed or experienced it, or use a relevant observation or record of its execution.

Inspect the crossings that can defeat the slice: source/version interpretation, effective assignment, decision authority, access, equipment, provider response, information custody, available time and support. A chart or specification may establish the prescribed relation. Check the effective relation and any claimed performance on evidence about those facts.

Use relevant accounts already available from participants. With each unresolved difficulty, ask who could have observed the failure, who knew the receiving conditions and who could establish what the supplier was able to provide at that time. Compare their evidence.

Where the arrangement transfers work, start also with the cases it should have caught. Compare the supplier's returns with an independent basis for what was due. What could the receiver notice if the supplier sent nothing or omitted part of the work? When could a correction still take effect? Work back from those opportunities ([OCE.4 §4.0](https://fpf.tools/OCE.4:4.0)). Identify what has to reach whom, with what time, access and authority to act. A record of answered objections can miss every occasion on which nobody objected.

When participants can perform separate tasks but the contribution still fails, start where the difficulty is visible. Trace it back to the first action whose result is missing or unusable, as far as the evidence allows. Which larger operation needs that action? What does the use of its result require of the action itself? Work down to the constituent actions the performer must combine to meet that requirement. Could a missing intermediate judgement explain the failure (§5.1.1)?

Use `B.1.5.EW` to follow those connections in both directions, while they help perform, explain or assess the contribution, learn the operation or allocate it. Recover an unclear operation, obtain a capable contributor, or practise an understood operation under the encompassing conditions. Stop at an understood operation or an available contribution sufficient for this use. For each constituent action, also check which results it needs from earlier work. An enabling tool or external service has its own relation to the work; needing it does not by itself make its production a constituent action.

Vary a circumstance the larger operation may face or the use it makes of the result. Establish what would then have to change in the selected action. Next, follow a limitation of that action through to the result of the larger operation. Distinguish the absent intermediate operation from inadequate access, a misleading cue or an infeasible demand. Further observation is useful when its attainable result can change the repair, what can be concluded about the capability or how the result may be used, and that gain warrants its full burden.

#### OCE.9:4.3 - Obtain and exercise the missing conditions

Identify what the work still lacks after using adequate existing results. Check the terms in force to establish whether anyone owes the contribution and to whom. Use `A.15.9` to obtain what is due or work out whether to seek an additional contribution. For an optional addition, use `C.11.DUA` to compare the likely gain and full burden with a narrower return, another arrangement or continuation under the remaining uncertainty. For any request, identify the participant or subject, configuration and time window. Specify what must be supplied or established, what evidence will support the claim, what to protect and when another attempt would be possible. Distinguish a promise from effective provision. If an input, permission or safeguard is still missing, hold the action that depends on it. Return any result the recipient can use independently.

Use OCE.6 for assignment and enabling-relation questions. Use effective access or support where it is already available. For an unresolved fact, seek evidence. If access or support still needs to be arranged, identify who can authorize it and who can provide it. Obtain the needed contributions from Administration, the provider or other responsible participants and verify availability for the work in question. Use OCE.11 when learning, dual operation or recovery conflicts with continuing service. Use LDR.1 when the missing contribution is explanation, constructive challenge, mutual help or another leadership activity.

When a person needs development, supply the representative later-work demand and the task conditions. HCD.1, HCD.3 and HCD.4 help establish the demand, distinguish a human capability target from non-training causes, and qualify a capability profile where those questions are open. HCD.6 helps design a sufficiently whole practice task that exposes the missing action; HCD.7 arranges its support; HCD.9 conducts attempts with feedback; HCD.11 assesses what the person performed. Use qualified instruction and criteria appropriate to the subject, obtaining them where needed. Establish the performance or contribution on which the capability claim depends.

When human capability development is selected, arrange the activities the target requires. Showing a specified operation can prepare a person to practise it. When choosing the operation is the target, give the person the material needed for their choice and provide feedback on what they do. Use a qualified learning contribution where the design or assessment needs one. The organization supplies the time, tools, access, protection and support needed to use it. When unaided use is required, assess the person performing the receiving work under that condition. For supported use, identify the assistance provided. If the person must notice the need for action, establish what they could see, who first recognized the occasion and what the person then chose and did before help arrived. Use [OCE.18 §4.2](https://fpf.tools/OCE.18:4.2) to arrange timely help without giving away the choice being assessed. See [§5.1](https://fpf.tools/OCE.18:5.1) for what the same delivery can establish with different help.

#### OCE.9:4.4 - Run a bounded integrated attempt

Before starting dependent trial work, confirm its decision and authority, protected conditions, effective access, participants able to perform their parts under the planned safeguards and support, service coverage and recovery. Where the attempt is meant to find out what someone can do, establish who can detect and contain a failure in time. Credit the attempted work with the help actually used (§5.1). Stop the defeated branch if one of these is missing. Independent preparation may continue under its own conditions.

Start with the claim under test. Include the ordinary work and any challenges, acceptance decisions or return of exceptions on which the claim depends. Include whatever starts or sustains the service. Where someone must notice when to act, leave the normal cues in place. For continuing cover, check what remains available through other work and handovers, including intervals without a request. Use matching observations of the configuration and participants in question. Perform the tests due. Before adding one, work out what follows from the commitments, means and applicable rules for the situations still open. If these already exclude the required response, identify the gap. Otherwise choose a further test when it can settle a consequential question about performance at justified cost. For each test, which required action could still fail despite the results already obtained? Choose a permitted variation that would call for that action and let you observe whether the recipient could use its result. If the trial itself supplies what the participants would need to find, decide what narrower claim it can support. Keep the test small enough for the agreed recovery to remain credible (§§5.1–2).

Where intervention or taking work back is promised, trace each required response from what the participant can notice after transfer to a correction that could still work in time (§4.2). Group all cases still possible on the information the participant could use in time. For a guaranteed return, find a permitted response that works across each whole group, including how to choose any later action as information arrives. If no such response is possible, change the arrangement before relying on it. Where performance with the retained means still needs testing, include a case in which the work has already changed hands. Let the responsible participant detect the need under the intended conditions. Can the replacement recover what is current, keep earlier commitments and complete the job in time? Test the promised combinations of losses, including loss of the means to ask for help. Use [C.32.MWA.TR §§4.3–5](https://fpf.tools/C.32.MWA.TR:4.3) to locate a missing means of intervention. If the transfer fails, show the designers when action could still help and what, if anything, would signal the need in time.

Compare the observed contribution with its acceptance basis. Record a failed attempt as failed, including special assistance and workarounds. Establish acceptance under the authority applicable to that result. Release or service authorization requires its own decision.

#### OCE.9:4.5 - Repair the first defeated crossing and observe later use

Repair the supported difficulty rather than relabel the whole change. An unsuitable design returns to OCE.4, OCE.7 or OCE.8. An ineffective relation returns to its owner. A participation or recurrent-practice difficulty enters OCE.10. Revise the trial or learning arrangement if the new observation defeats its premise.

Use the repair result and its evidence where they already settle the affected claim. If an exercise is due or the remaining performance question warrants one (§4.4), exercise the repaired connection inside the complete contribution. Include the variation, support loss or substitution relevant to that claim. To decide before an initiating facilitator leaves whether others can take over, establish how the remaining participants and resources can supply the contribution. Previous comparable work and committed support may suffice. To report that they carried it on after departure, establish what happened in that period and who did the work. Include deliberately retained qualified support among the conditions of the organizational ability.

Choose the strength of repetition and observation from the consequences and variability of the receiving use. Look at what remains unchanged between attempts. Repetition under one set of conditions leaves open a failure that depends on changing them. Which differences would another holder, another use or the promised period of service introduce? Check the grounds for transfer or limit the conclusion (§5.1.2).

#### OCE.9:4.6 - Return a bounded capability result and usable hand-back

State the contribution now supported, configuration, participants or qualified substitutions, work family, observed window, retained support, failures, limits and next reconsideration. For a change that depends on service or support commitments, identify the applicable acceptance or seek it from the authorized operating owner.

Close the organization-change project against its agreed local result and acceptance conditions. The contractor can finish the supported capability contribution before the products it will help create enter future use. Carry the relevant use assumptions, accepted risks, continuing obligations and the participant who will act on later evidence into the receiving work. Identify evidence for the capability the contractor has undertaken to supply. The product's acceptance and later performance require their own grounds. OCE.3:5.4 illustrates laboratory acceptance for two product lines under a stated demand range.

Where the contribution remains unsupported, report the missing condition and the action that depends on it. Identify its supplier if known. For another attempt, state the change or observation that would allow it to proceed. If no feasible way to supply the condition is known, return that limit.

Keep improvement at the right scale. For each difficulty identify who can change the means, the performer’s preparation, the design or the shared practice. Take a platform defect to its owner, a learning need to a qualified provider, an unsuitable division to the organization designer and a recurrent norm to OCE.10. Which repairs depend on others? Check the resulting contribution again where those dependencies matter.

#### OCE.9:4.7 - When stronger assurance is needed

For a consequential capability reliance, use A.2.2 to qualify the capability and evidence rather than extrapolating from the demonstration. Use A.10 when the source-to-use account remains implicit or must remain replayable. If the account asserts precise dated Work or a change attributed to the intervention, independently establish the performer through A.13 and the Work/change claim through A.15.1 and A.3.4; add assignment-bound attribution only when it is used. When Method enactment is claimed, identify the Method enacted in the actual Work.

A claim that this intervention caused the improvement requires the relevant causal-use qualification through C.28. Ordinary observation can support a narrower continuation or repair without making that causal claim.

### OCE.9:5 - Archetypal Grounding

#### OCE.9:5.1 - PumpWorks: a failed source-version rehearsal

This six-week example begins after the appointment date in OCE.6. It adds the permissions and support that OCE.8 left unresolved.

The team still needs authority for the trial, usable access to the provider’s repository and arrangements for protection and recovery. Ask each party for the contribution it can supply (§4.3). Wait to start each dependent step until its conditions hold. Suppose the authorised decision maker approves this rehearsal for a specified scope and period. The trial owner specifies the work and proposed participants. Those responsible confirm the safeguards for handling and tracing the evidence, including the specialist safety conditions required in OCE.8 §5. The provider and security owner complete the access arrangements and confirm that E27 can reach the required material during the rig booking. The service owner provides cover and a way to recover manually. The team can detect and contain a failure in time (§4.4). E27’s appointment and access to the rig are in force. This lets the team rehearse with safeguards while E27’s ability to work unaided remains open.

What can the team require of E27? Check the terms of the appointment for the integration work. To establish a duty to coordinate the release evidence, the team would also need the rule or agreement specifying who owes what to whom. That question remains open (OCE.6 §5).

**How far must the attempt go (§4.1)?** Installing the repository would establish only part of the support. The contribution is one weekly, version-bound inspection-evidence package. Electrical supplies source evidence; the provider’s AI System proposes trace links; E27 checks, challenges and assembles them; Safety separately accepts or returns the evidence. The provider stays outside PumpWorks-EngineeringOrg. Release remains another decision. To test the return, include a claim whose proposed link fails to establish support. If the current source is missing altogether, check separately whether E27 can obtain it or return the claim in time.

| Attempt or observation | What changes in practice |
| --- | --- |
| The first rehearsal includes an obsolete source revision beside the current one. The display makes their labels hard to distinguish, and the draft contains an unsupported link. | E27 returns the link instead of calling the package complete. The person responsible for the tool's version display makes the old and current revision labels distinguishable. The learning provider also receives the observation about the misleading display. |
| A qualified provider demonstrates correct and incorrect binding, provides varied practice and gives feedback. With the corrected display, E27 binds the claim to the current source correctly on a fresh case without coaching. | The performance supports the tool-specific judgement under these conditions. Qualifying the organization also requires the integrated contribution. |
| The authorized probe supplies comparison evidence. A separate, qualified OCE.8 arrangement decision then selects limited hybrid use under current protection, burden and recovery conditions. | The trial authority permits the probe. Limited hybrid use begins only under the separate arrangement decision and its effective conditions. |
| Three later weekly package-preparation episodes exercise the revised contribution and return paths. One provider-unavailable case uses the qualified manual fallback; the last episode omits the initiating facilitator. | These episodes establish preparation with the stated help and fallback. To establish acceptance, check Safety’s response to each package. |

Three later successes in preparation would still leave open a failure with a replacement holder, or after withdrawal of the manual fallback (§4.5). The resulting conclusion is bounded to that release family, configuration, participants/support and observed window. Claims about another holder, reliability, customer benefit, release permission or enduring culture need grounds specific to those uses. OCE.11 carries the interruption and service account; OCE.10 follows whether early challenge becomes a recurrent local practice; LDR.1 supplies the brief, feedback and peer-support work.

Suppose the packages arrive on time in each of two further trials. An expected interface is missing from both initial drafts. Suppose a qualified interpreter is available in both. In one trial the interpreter names the omission and E27 obtains the missing evidence. In the other, E27 compares the draft with the current configuration and discovers the omission before the interpreter speaks. Both trials can support timely preparation with the help actually used. To credit E27 with independent detection in the second trial, check what was already known. Did choosing the case, a previous warning or the interpreter's visible preparation reveal the problem? Neither trial exercises taking the job back if the interpreter becomes unavailable during a disputed correction.

If a separate repository change would retire Electrical's evidence-return support too soon, use OCE.16 for the cross-change question. Use C.32.MWA.PP or the responsible contributor’s result to establish whether the evidence-return support remains available or has a qualified replacement.

##### OCE.9:5.1.1 - Clear source labels with a missing interpretation skill

Consider a different failure in the same kind of contribution. The source labels and access are adequate. E27 can retrieve the current source and enter its identifier, yet cannot determine whether the source supports the claim under the package's stated configuration. At the act of comparing claim and source, that interpretation is part of assessing evidence, which is part of preparing the package for its receiving decision. Correct retrieval and transcription leave this intermediate operation unresolved. Return to §4.2 before deciding what to teach.

Recover or obtain the required domain interpretation. A qualified interpreter can supply the missing contribution without waiting for E27 to master it. If developing E27's capability is also chosen, provide practice that keeps the claim, configuration and acceptance conditions together. If the package changes configuration, examine whether the same source still supplies support. If neither E27 nor that contributor can make the judgement, return the unsupported claim. The original case's misleading version cue instead calls for the person responsible for the display to make the revision labels distinguishable; these explanations lead to different actions.

##### OCE.9:5.1.2 - Use an adequate implementation; reopen changed support

Continue the interpretation variant, not the failed-label rehearsal. Suppose a competent participatory implementation has already established E27's request, a retained qualified interpreter's source judgement, Safety's separate acceptance or return, and the manual recovery path. Its evaluated ordinary and exception uses cover the present release family, configuration, four-week window and intended support. Its work account includes participant diagnosis, preparation, any selected learning, actual provision, protected exercises, service cover, recovery and later observation.

The receiving owner accepts that bounded supported contribution. A competent implementation practitioner and an OCE.9 practitioner can both use this result now. The retained interpreter supplies the judgement this arrangement needs. These supported episodes do not establish E27’s unaided interpretation ability.

Now suppose the retained interpreter becomes unavailable for the next two weekly packages. The old result remains evidence for its observed configuration; it no longer warrants those packages without that contribution. E27's retrieval and preparation remain usable. Both approaches face the same changed-support question under unchanged receiving dates, source configuration, acceptance and protection: obtain the interpretation through a qualified substitute, or defer the dependent packages. The existing implementation practitioner proposes a qualified substitute for the two packages.

The first added move is for E27, the receiving owner and the proposed substitute to locate the needed source judgement and establish who can supply it in that window. Suppose the substitute has the required domain capability, while access, the contribution interface and evidence of this joint use still need to be established. The following is the complete **additional** work budget for either continuation; normal package production and separate Safety review remain the same in both and remain charged in the continuing-service plan. The hours are summed person-hours, not an elapsed-time promise or interchangeable role capacity.

| Additional work in the two-week window | Person-hours in either continuation |
| --- | ---: |
| Participants and the deciding, service and receiving owners locate the affected judgement, compare available contributions and agree and authorize the bounded repair. | 1 |
| Substitute and E27 prepare the source/configuration interface; the responsible owner establishes and checks permitted access. | 2 |
| Participants perform a protected ordinary and exception attempt, including the agreed recovery and any assistance. | 2 |
| Other workers supply the service cover needed by those activities; their effort is not counted in the rows above. | 2 |
| The substitute supplies interpretation for the two later packages and participants observe the affected crossing, including use without the initiating facilitator. | 2 |
| The receiving owner and change practitioner review the resulting evidence and hand back its conditions and unresolved limits. | 1 |

Both the competent implementation continuation and this OCE.9 use require **ten additional person-hours** on these assumptions. No learning is commissioned: the substitute is already qualified, and E27's development is a separate possible choice. The authorized change decision-maker approves the bounded substitution and attempt. The service owner confirms each role's actual window and accepts deferring two hours of nonurgent service work as well as funding the cover. The receiving owner judges the two timely packages worth that burden; deferral would preserve protection but miss their receiving dates. Both plans seek timely delivery at the same effort and service burden. If that trade-off or required protection cannot be accepted, return the affected packages for deferral rather than conceal the missing resource.

Use the implementation plan and return its organizational capability result. If the repair and later uses succeed, the result supports the organization with this retained substitute under these conditions, not E27's unaided mastery. If an adequate current substitute-use result were already available, reuse it and omit the work it settles. Loss of the substitute, a changed source/acceptance premise or a defeated service window reopens only the dependent claim; it does not erase independent preparation or require a new course by default. Use §4.6 to state whose contribution the owner can now rely on and for how long.

#### OCE.9:5.2 - An association's amendment packet

A member-governed association can realize a bounded evidence-preparation contribution without acquiring an employer's authority over volunteers. Suppose an editorial Method, volunteer acceptances, permitted evidence use, translation and repository support are supplied. Members submit, challenge and revise one amendment packet in two rounds.

The episode shows how the participants prepared that packet under those conditions. A missing bylaw or ballot-authority result stops adoption of the standard, not independently permitted editorial preparation. Volunteer windows and publication support replace PumpWorks employment and release assumptions.

Suppose the supplied editorial rules distinguish a correction of wording from a proposed requirement change. A volunteer can copy a submission accurately but cannot yet apply that distinction. Classifying the submission is part of preparing the packet for the appropriate receiving decision, and the rules governing that decision constrain the classification. Obtain an explanation or another qualified editorial contribution; practise a contrasting pair of submissions when that can repair the limitation. Until the distinction is resolved, retain the submission without presenting it as a completed classification.

### OCE.9:6 - Bias-Annotation

A sponsor can choose an easy demonstration or hide exceptional assistance. Include the failure and support conditions that matter to the receiving use, make refusals and failed attempts reportable, and separate participant accounts from the sponsor's success claim. A claim about willingness needs evidence of the participant’s choice under the available conditions.

### OCE.9:7 - Conformance Checklist

- The evidence shows which contribution the organization can supply for the receiving use, under what circumstances and with what support, or where the claim remains open. Check coverage of any promises, including responses to exceptions. An adequate current whole result is reused; additional realization answers a named remaining claim and warrants its full burden.
- The participants can distinguish selected design, effective conditions, performed attempt and capability conclusion.
- Missing assignment, access, authority, learning, service or protection results stop their dependent action.
- When adequate separate actions fail to form the intended contribution, the needed constituent/encompassing connection and the supported repair are explained.
- The account states the failures, repairs or assistance observed and the conditions on later use.
- When detection or taking work back is required, the evidence covers the work at risk, the information and help actually available and when a response could still help, or identifies what remains to be checked.
- The conclusion states its configuration, work family, window, support and limits; stronger reliance has its own evidence.
- Local acceptance closes the agreed capability contribution at its supported scope, with future-use assumptions and continuing obligations handed to their responsible participants. Earlier evidence can support an expectation of future use. A claim that the product was used requires evidence of the later use.
- The receiving operation has an explicit hand-back or a named remaining gap.

### OCE.9:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Better action |
| --- | --- |
| Count installations, appointments or attendance as realized capability. | Establish the contribution and its receiving use under the commissioned operating conditions. When service must also continue through an exception, establish its recovery path with suitable evidence or an exercise. |
| Repair the person when the source, access or task cue is defective. | Compare rival causes and repair the supported condition through its owner. |
| Treat a facilitator-assisted demonstration as normal operation. | Identify what the facilitator supplied and establish how the continuing arrangement would supply each needed contribution. Use adequate evidence of that work or observe it where performance remains in doubt. |
| Repeat the successful trial until it looks convincing. | Trace the promised contribution with the performers, access and help that will remain. If performance is still in doubt, what could a further trial reveal that the earlier ones could not (§§4.4–4.5)? |

### OCE.9:9 - Consequences

The organization obtains or reuses a small contribution with inspectable limitations, and any next repair becomes specific. New realization can require participant time, suitable practice, support, displaced service and observation. In section 5.1.2, adequate implementation ends the work, while lost support warrants the same ten-hour repair under either approach only on the accepted service trade-off. Where a required condition remains unavailable, return the narrower qualified result or defer the dependent work.

### OCE.9:10 - Rationale

Follow one contribution all the way to its use. Which dependencies went unnoticed when the parts were considered separately? Trace who can challenge, decide and recover when the usual route fails. Work through the proposed arrangement without the help that will end. Set aside information or access the participants would lose with it. Keep what they could retain. Who else can supply each needed contribution in time? If a substitute relies on the same help, follow that dependency too. Use records of later work to establish what the participants actually managed with the help they had. Use these findings to decide whether to change the organization, platform, Method or support for learning. An existing implementation can supply that evidence. When the retained interpreter in section 5.1.2 becomes unavailable, the supported claim changes for the two affected packages. The implementation plan supplies the focused repair at the same ten-hour burden.

The same action can help perform an encompassing contribution at that moment; it need not merely produce an input for a later task. This explains why knowing the separate steps can leave an intermediate interpretation or coordination unperformable. B.1.5.EW supplies the general recovery, while OCE.9 uses it to obtain a complete organizational contribution. Follow only the connections relevant to this difficulty, retaining external support and sequence relations in their own meanings.

### OCE.9:11 - SoTA-Echoing

The practice question is how to obtain a usable, condition-qualified organizational contribution, given current implementation results and any remaining difficulty. **Adopt** competent participatory, determinant-sensitive implementation where it already answers that question; **adapt** its remaining work to the contribution and return in steps 4.1–4.6. Work-linked learning is conditional on a missing human contribution, not a required implementation stage.

| Comparison and selected move | Effect here, evidence limit and reopen condition |
| --- | --- |
| **Adopt** a sufficient SYSE.11 or A.3.1.MI result. Their actual operations include consequential relations, support, failure, later use and bounded return; either may already answer the organizational question at its declared scope. | Step 4.1 compares the supplied result with the present receiving claim before adding work. Section 5.1.2 returns the supported contribution without another exercise or course. A result covering only part of the use leaves that precise gap, not a presumed gap attached to its source framework. Reopen only when a relied-on condition or receiving claim changes. |
| **Adapt** [Implementation Mapping](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2019.00158/full): participatory assessment, action and change objectives, mechanism-sensitive strategies, prepared and pretested support, and evaluation with iteration. | Steps 4.1–4.5 keep sufficient results and bound further work to the changed contribution. In section 5.1.2 both competent Mapping-based continuation and OCE use the same ten-hour support repair; the accepted trade-off is timely packages against that effort and displaced service, not OCE superiority. The [2025 review](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1603178/full) reports substantial effort and no formal evaluation of Mapping's effects in the included studies. Its healthcare evidence neither validates this case nor prescribes a universal minimum sequence. Reopen the local choice on a changed support, receiving or burden premise. |
| Current [transfer research](https://www.tandfonline.com/doi/full/10.1080/1359432X.2024.2376909) and [reverse training transfer](https://doi.org/10.1016/j.ssci.2025.106920) challenge a course-completion account by connecting workplace opportunity, feedback and reciprocal learning. | Adapt steps 4.3–4.5: secure qualified practice and later use, and return work failures to learning design. Scoping and maritime evidence are not engineering effect estimates. The accepted cost is practice/support time; a receiving-task or support change reopens the learning reliance. |
| **Use** the intervention and recovery questions in [C.32.MWA.TR §§4.2–5](https://fpf.tools/C.32.MWA.TR:4.2) when a change transfers work. | A trial announced as a search for omissions may answer whether a person can correct one. To assess detection in ordinary work, preserve the usual clues (§§4.2–4). An additional protected attempt costs preparation and cover. Use adequate observations of the unprompted action where they already exist. |

### OCE.9:12 - Relations

OCE.1 supplies the organization/contribution focus. Use OCE.4 and OCE.8 to support design and arrangement decisions. Check what was authorized (§4.1). Use OCE.6 to establish which assignments and enabling relations are effective. OCE.10 addresses supported participation and working-culture difficulties, OCE.11 service coexistence, LDR.1 leadership contributions, OCE.15 a Method-account question, and OCE.16 a consequential cross-change dependency.

Use the current SYSE.11 bounded System-use result and A.3.1.MI introduction result for the configuration and use they support. B.1.5.EW recovers the constituent/encompassing performance when a connection inside the contribution is unclear. A.15.9 and C.11.DUA govern obtaining a needed outside result. Use the named HCD demand, diagnosis, profile, practice, support and assessment Methods for the human questions in step 4.3; HCD.12 or HCD.13 addresses unfamiliar use, delay or changed support when that separate question matters. Their actual results retain their conditions. Use OCE.13 or OCE.14 when the question extends to organization-wide observation or revision.

### OCE.9:End

## OCE.10 - Choose a Response to Participation or Working Culture Difficulties in the Target Organization

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a warranted participation or working-culture response, its bounded consequences when performed, or the exact unresolved explanation, professional result or stop. A response can be supported across surviving explanations without claiming a unique cause or creating a new study.

### OCE.10:0 - Use This When

People nominally support an organization change, but the needed contribution is avoided, distorted, late or unnecessarily burdensome. Start with the contribution in question. For an individual action or experience, ask what was expected and what happened on that occasion. For the reach or persistence of a practice, identify the population and period. A bound in §4.5 may already settle the question. If a participant attempted it or chose another action, what conditions shaped that choice?

Use OCE.10 to investigate the organization-side conditions and choose a supported response. When the task includes performing an intervention, retain its protection and authority limits and observe the receiving work. A sufficiently supported recommendation or current continuation may finish before an intervention or new inquiry is selected. The target-working-culture branch concerns how local ways of contributing, challenging and helping are learned, recognized and repeated.

The first useful result may be “repair the missing access”, “change the contradictory consequence”, “obtain qualified practice”, or “the current evidence does not distinguish these causes”.

Do not use this pattern to settle an employment, clinical, legal or personal-welfare case, or to replace a direct task or service decision whose cause is already known. Use an applicable professional result or put the unresolved question to its qualified source. OCE.17 concerns the culture of Organization Change Engineering practice; OCE.10 concerns the organization being changed.

### OCE.10:1 - Problem Frame

A practitioner and the affected participants need to make a selected contribution workable in the target organization. A new request may conflict with an old reward, an effective duty, workload, belonging, legitimate concern or an established local practice. Formal design and nominal consent can coexist with those conflicts.

The governed move is to choose and return a warranted response to the participation or working-culture difficulty: retain a sufficient current practice, recommend a change, or perform a bounded intervention when that work is assigned. A specific unresolved cause or protection can also be the useful return.

### OCE.10:2 - Problem

The same visible non-use can have different causes. A participant may not know how, may lack permission or access, may be overloaded, may expect punishment for raising a problem, or may see a genuine defect in the change. Acting on the wrong explanation can increase burden and concealment.

An initial helpful conversation also differs from cultural continuation. A practice can be used once because its initiator is present and disappear in the next episode.

### OCE.10:3 - Forces

| Force | Tension |
| --- | --- |
| Timely action | A bounded repair is useful now, but a convenient cause can be unsupported. |
| Participation | Affected people know their work and consequences; consultation does not automatically confer choice or authority. |
| Local culture | Recognition and repeated practice matter, while a population-wide label can hide unlike situations. |
| Protection | Candid accounts need appropriate privacy and protection; inquiry must not become covert assessment or retaliation. |
| Evidence | Small observations can guide a local repair without supporting a universal or causal claim. |

### OCE.10:4 - Solution

*Whose contribution is missing or too costly? → Could the participant supply it on the terms actually available? → What else would explain the difficulty? → Which response would help across the remaining explanations? → Where did the practice continue, and who could pass it on?*

#### OCE.10:4.1 - Recover one consequential participation gap

Identify a contribution that was missed, distorted or supplied at a burden that matters to the receiving work or its participants. For one episode, recover from observations or accounts who was expected to act, what might have prompted action, including any request or standing duty, what was happening and what each participant could see in time. Check what they did, including any action before a request. For a question about a group or period, use records that cover it and establish the difference or threshold needed for the finding or decision. Where a participant’s experience matters, ask about that particular occasion if a suitable account is missing.

Use the affected participant’s account to understand what they believed, attempted, expected, hoped to accomplish or protect, or stood to lose. Seek it when that perspective is consequential and still missing. Compare it with permitted evidence of the work, including a successful occasion where one is known. Weigh a manager’s explanation on the same grounds as another relevant account.

Keep work-relevant evidence and personal information separate. Obtain the appropriate permission and protection for interviews, observation or shared examples. Stop that inquiry branch when its lawful or professional basis is absent.

#### OCE.10:4.2 - “Distinguish explanations that imply different actions”?

Keep explanations that could change the next action, the requested finding or the grounds for either. Restoring access, for instance, can help before you know why participation stopped. Work back from the missing contribution. When could an attempt still have helped? Within that period, when did the participant have access, permission and enough time to act? Compare the signs available with what the participant noticed before anyone prompted them. Trace any attempt to the response it received, allowing for a lost message. Several obstacles can operate together. Restoring one condition can reveal a further limit (§5.1).

| Possible obstacle | Discriminating question | Response to consider |
| --- | --- | --- |
| A required means is inaccessible. | Whose action requires access, and who controls it? Could the participant obtain a permitted substitute in time? To assess the effect of restoring access, compare that participant’s work when the other conditions hold. | Obtain the needed access or arrange a permitted alternative. Check what the change enables. |
| No one notices a case that calls for challenge. | Which obligations could go unmet even if nobody reported an exception? Who could tell when to object without a prompt from the supplier? Which participants actually noticed the need before any prompt? On what evidence? Could they still intervene? | Supply a way to see what is due, change the timing or obtain the missing judgement. Use OCE.9 §4.2 to test the explanation and [LDR.1 §4.4](https://fpf.tools/LDR.1:4.4) to arrange how participants can alert one another. |
| The participant lacks the required capability under the intended conditions. | Which part of the later work still defeats the participant with the intended means and help? | Obtain a qualified assessment and decide whether to develop that capability or secure the contribution another way. |
| Contribution competes with commitments or recovery. | What work and interruption burden occupy the necessary interval? | Obtain an allocation or service/change decision, using OCE.11 where applicable. |
| The consequences of acting discourage the contribution. | What actually follows an attempt, and how does that compare with what the participant expects and the policy provides? | Obtain an authorized change to the relevant consequence and observe what follows. |
| The role or change conflicts with participants' understanding and concerns. | Can people explain the contribution and its limit, and which concern survives that explanation? | Use inquiry, role dialogue or participant co-design; revise the design when the concern is valid. |
| A recurrent norm blocks help or challenge. | How do people learn, recognize and repeat that norm in the relevant group? | Change the demonstrated practice, recognition and support, then observe recurrence. |

Current HCD.3 can help distinguish a same-person capability target from task, access and support causes. Use the appropriately qualified professional when the task needs a clinical judgement or learning intervention. Preserve a surviving rival when evidence does not distinguish it, and withhold an unsupported unique-cause conclusion. Carry out any required check within the limits in §4.1. If it cannot be made, report what that leaves open. Request an additional contrast only when its attainable result could change the response or warranted claim enough to justify its whole burden, delay and displaced work. Include the effort of designing the inquiry; C.11.DUA supplies that appraisal when needed. If the same response is supported across the surviving explanations, it can proceed within its authority. For a separate causal finding, consider whether an attainable contrast can distinguish the explanations in time and at justified cost. Otherwise report the unresolved cause.

#### OCE.10:4.3 - Choose a sufficient response and develop only what remains

First compare the available response with the work that remains. A competent participatory implementation team may already have joined the participants' actions, relevant conditions, practical support and receiving-use observations. If that result supports the requested contribution under the current window, authority, protection and burden, use it. Report any remaining uncertainty that matters to the requested conclusion.

When a real gap remains or a serious alternative is offered, put the current response and the proposed continuation on the same receiving task and acceptance conditions. Recover the whole work each needs: participants' preparation and use, the construction and conduct of inquiry, facilitation or translation, condition repair, support, correction and later observation. Count shared work once in each alternative; compare who carries it and what other work it displaces, as well as total effort and elapsed time. Stop dependent action when required authority or protection is unavailable. Choose a supported improvement at comparable whole effort, or name the gain and the disadvantage that the affected participants and responsible owners accept. If neither is warranted, retain the sufficient response, narrow the result or return the missing contribution. Section 5.2 shows why equal hours can still imply a consequential choice.

For the intervention still needed, state the intended contribution, supported condition or surviving explanations, mechanism hypothesis, participants, effort, protection and authority, expected first difference, adverse consequence and stop. Choose the actual Method or professional intervention that fits those facts. When several explanations support the same bounded response, retain that uncertainty without inventing a unique cause. Identify how the selected intervention will address the supported condition.

If a role-understanding difficulty requires clarification with the participant, reconstruct the expected result and its limit together. Then compare them with the person's goals, concerns and observed task; resolve the actionable misunderstanding or return the unresolved design conflict; agree one next contribution and how feedback will be obtained. LDR.1 can help obtain and sustain this leadership contribution.

For a challenge norm, jointly construct a usable challenge-and-response practice. Name what evidence may be challenged, how a concern reaches the receiving decision, who can respond, what protects a legitimate question, and how useful challenge will be recognized. Try the proposed route on a difficult case. Could the concern reach someone who can still act, under the agreed protection? Trace what each participant could know and do in time. Arrange protected practice when the intervention calls for it. To establish what happened, examine the actual challenge, response and protection.

For a conflict over workload, incentives, access or authority, compare what participants could do in time and what followed their attempts with the applicable assignments, rules and resource allocations. Identify which change could remove the obstacle. For advice, identify who could authorize or supply that change. When action is due, obtain the decision or provision from the party able and authorised to supply it. For a missing contribution, consider an available qualified provider or a repair to a tool or working condition. Where development of a person is selected, obtain the demonstration, practice, feedback and later-use evidence needed for the target. A genuinely new Method account returns through OCE.15 and Method Engineering qualification.

#### OCE.10:4.4 - Perform the intervention and observe both use and cost

When authorized to perform the intervention, limit the attempt to work that can supply the intended contribution under the agreed conditions. Make the new action and receiving response available at the point where the contribution occurs. Observe use, refusal, non-use, workarounds, burden and the receiving result.

Keep changes to the work separate from changes in how people learn or begin to do it. If we change several conditions at once, their joint outcome alone leaves the causal effect of each open (§5.1).

If the intervention produces harm, overload or a new protection problem, stop or reduce it under its governing rule. If participants reveal a valid flaw in the change, return that flaw to the design or decision owner rather than inferring a capability or motivation problem in the participant.

#### OCE.10:4.5 - Follow cultural continuation only where it is claimed

Decide which change in working practice the organization needs to establish. If the question concerns another unit learning from a named source, follow the operation through the demonstration, instruction or other contribution it received. Find where the new unit used it and whether it used the operation as received or adapted it. A shared form or similar result can also come from a common earlier instruction. For a decision about current use, identify the eligible units, their opportunities to perform the work and the uses observed. The source of their practice can remain open.

For continued use by the same unit, establish how the unit is identified after changes in its members or responsibilities. A later episode can establish a recurrence. If the claim covers each shift, each reporting period or every eligible job, find grounds that cover the promised occasions. A record at the start and another at the end can fit an interruption followed by a return.

Find the occasions on which using the practice would have been appropriate. Silence can mean there was no occasion, the person missed it, or a justified objection never reached the recipient. Compare work due with work reported, using a source that can reveal missed occasions. If a period with no opportunity is to be excluded, settle how that changes the population and the question before using the counts below. A missing record can leave use unknown.

**How many of the same units used the practice in every period?** Use the same set of units and the same criterion in each period. Get a complete count of the units that used the practice in each period. No more than the smallest count can have used it throughout. For a lower bound, count the units missing from each period’s users. Each absence can rule out at most one more unit. Subtract the sum of those counts from the population size and use zero if the result is negative. With no other restrictions, both bounds are attainable. To reach the upper bound, include the smallest group in every period. To reach the lower bound, list the units in a circle. Assign each period’s absences to consecutive units, starting just after the last absence assigned. No period needs more places than there are units. Each absence excludes a different unit until every unit has missed at least one period or all absences are used up (§5.1).

If the counts and other evidence are consistent, a lower bound that meets the required minimum settles the question. An upper bound below the minimum rules it out. Otherwise check which units could have been absent together. Known links between periods can narrow the range (§5.1).

For a small set with partial records, list the possible groups of users in each period. Respect the known uses, absences and any available totals. Keep the sequences of groups that satisfy the links between periods. An empty set of sequences calls for checking the evidence. In each remaining sequence find the units common to its groups. Compare the smallest and largest such counts with the requirement. To rely on a **named** unit from this evidence alone, it must be among the continuing users in every remaining sequence. Even that result leaves the present assignment and teaching capability to be checked.

To test use on every eligible job, recover the occasions for each unit in question. The unit can persist while its entire staff changes. Who can still do the work? To [arrange for others to learn it](#oce1843---obtain-qualified-preparation-and-its-workplace-conditions), [check who can explain and demonstrate it, observe a learner’s attempt and give feedback](https://fpf.tools/HCD.7:4.3). Who could give a newcomer the next opportunity while a real choice is still open ([C.36.RP §4.6.1](https://fpf.tools/C.36.RP:4.6.1))?

Where independence from the sponsor is claimed, establish who made the relevant choices and who supplied the other necessary work and resources. For any support the sponsor supplied, what would still be available without it? Check the means of finding out when to act as well as the authority to decide. For a future assignment, check whether the agreed support or a suitable replacement will be available when needed. To explain persistence or loss, trace what happened after use, what the next worker could retrieve and whether the consequences encouraged or discouraged continued use.

When considering whether to continue the provision, follow the result to each use that could change the decision. Identify who received it, when they could still act and whose work paid the cost. A later shift may have a different deadline or need the same result for another purpose. Use the available work records and accounts. Ask a participant about their experience when it matters and those sources leave it open. OCE.13 compares the consequences on a common basis where possible. A responsible manager can act within their authority on a sufficient local finding while the effect across the organization remains open.

Use C.36 for the cultural relations. The decision to promote a practice and the evidence that a population has learned or repeated it are different claims. A debrief, favourable survey or new document can support inquiry but cannot alone establish changed working culture.

#### OCE.10:4.6 - Return the consequence, revise or stop

Return what the available grounds warrant now. For a performed intervention, state what changed in participation and receiving work, what remained costly or missing, and [which rival explanations still fit the evidence](https://fpf.tools/OCE.10:4.2). Continue only within the support of the current observations; revise a defeated mechanism or return a professional question to its owner. A useful response can remain warranted while its isolated causal explanation is unresolved.

Distinguish a bounded participation improvement, evidence of recurrent local practice, an unchanged gap and a wider causal or cultural claim.

For ordinary local action, a short account of the episode, supported response and its use limit can suffice. Include any required observation. Add an optional one only when the inquiry has a worthwhile attainable contribution. Stronger causal reliance uses C.28 and suitable evidence. Privacy, worker protection, safety, employment authority and professional competence remain direct conditions even for a small intervention. For a wider consequence comparison, use OCE.13; for an authorized organization-relation revision, use OCE.14. This Method includes the observations and local corrections needed for a claimed performed intervention.

### OCE.10:5 - Archetypal Grounding

#### OCE.10:5.1 - PumpWorks: make early evidence challenge usable

In a constructed continuation of the weekly inspection-package change, missing source inputs are disclosed late. The OCE.8 case identified separate gaps in trial authority and provider access. This continuation uses evidence about a disputed trace.

The participants reconstruct a disputed trace. Permitted task evidence and their accounts show two difficulties: a source-access defect and a local pattern of blaming the person who delays a release. Praise is attached to meeting the date, even when the evidence later needs repair. Another participant also needs practice in explaining a version-binding objection. The access owner confirms that even a reviewer who wanted to object could not inspect the missing source. Repairing access would leave the penalty for objecting in place (§4.2).

The access owner repairs the first condition. For the second, the authorized change owner establishes a protected early-challenge route and changes what is recognized in the package discussion: a timely, substantiated challenge that enables correction is a contribution, not failure to cooperate. Participants co-design the request and response using the disputed trace. A qualified provider supplies practice and feedback for the difficult explanation; the receiving task gives a real opportunity to use it.

In the next constructed episodes, a peer raises a missing-source question before package assembly, the receiver investigates it, and the discussion recognizes the useful correction. A later participant can recover the example and uses the same practice without the initiating sponsor prompting the exchange.

These episodes support a change in the local participation practice. Access, consequences and practice changed together, so the observations leave each component’s causal contribution open. Assess the relevance of the questions, the burden and what the receiver did with them when interpreting the earlier reports. A conclusion about wider culture, release quality or endurance requires evidence at that scope.

For a current continuation of the combined repair, suppose the existing observations support its useful contribution and acceptable burden, while a component-by-component comparison would take the qualified provider away from needed practice and could not change the decision to retain it. Continue within that scope and keep the causal alternatives unresolved. If changed access, burden or protection makes the response differ across the surviving explanations, select an obtainable worthwhile contrast or take the warranted narrower action or stop; do not claim the missing distinction.

If available interviews instead showed that people already challenge freely but cannot obtain the needed source, the appropriate intervention would be access repair, not a culture campaign.

**What if all we have are office counts (§4.5)?** Suppose the same four offices had reason to challenge evidence each month. In each of three months exactly three offices did so. Each month one office made no challenge. If a different office missed each month, just one office challenged evidence in every month. If the same office missed each time, three did. We can count on at least one, but cannot name it from the totals. Any of the four could have missed the first month. Suppose permitted records also show that the office missing in month two was the same one as in month one. At most two different offices could then have missed a month. At least two challenged in every month, but we still cannot name either from this information.

Who could teach the practice? The reviewer who spotted the problem is one possible teacher. Another colleague might be able to teach the judgement even if someone else noticed the problem first. For each candidate, look for evidence of helping a learner tackle a new problem. Check how they left room for the learner to notice it, observed the attempt and gave feedback the learner could use (OCE.18 §4.3). The sponsor may have stopped prompting while still being the only person able to obtain the records.

#### OCE.10:5.2 - Participation without common employment authority

In a constructed distributed standards association, silence may reflect language, time-zone burden, employer-owned evidence or a seniority norm. A competent team using Implementation Mapping has already obtained participant input, qualified translation, a lawful evidence-use boundary and an asynchronous challenge-and-response practice. Its prepared materials and observed use in two amendment packets support a sufficient current response: a junior member submits a permitted question, an editor answers it and the correction reaches the packet. Retain that response for the same conditions.

A proposed live editorial clinic, with qualified facilitation and materials already available, would let contributors clarify difficult objections together and finish in one day. A volunteer objects to making common attendance a condition of having evidence considered. This is a concern about contribution and decision relations, not evidence of deficient motivation. Under the supplied bylaws, packet preparation requires specified qualified inputs and an editor's acceptance, not attendance by every contributor; the formal ballot remains separate. Both a facilitated clinic and separate submissions are lawful and available. The current question is one corrected packet within five working days, with the same technical review and evidence protections.

The following illustrative estimates are total person-hours for that packet. They include selection, participant work, support and follow-up.

| Work through receiving use | Competent live clinic | Retain the prepared asynchronous practice |
| --- | --- | --- |
| Clarify this packet and compare responses; confirm authority, protection and availability; prepare its permitted evidence | 6 | 6 |
| Contributors prepare questions and participate, including the clinic's waiting time or separate exchanges | 10 | 4 |
| Editorial facilitation, qualified translation and response routing | 5 | 11 |
| Correct the packet and inspect receiving use and burden | 3 | 3 |
| **Whole work** | **24** | **24** |

Both alternatives have the same nine hours of shared work; it is included once per alternative. The clinic finishes in one day; separate exchanges take three. The editor and support providers confirm that the extra six hours are available by postponing optional index maintenance; participants accept their individual windows. They and the publication owner choose the asynchronous practice: it moves six hours of burden away from contributors while accepting six more support hours, the postponed maintenance and slower response. It saves no total work. The objection changes the proposed organization design: separate qualified contributions can reach the accepting editor without a universal-attendance condition. A competent implementation team can supply this revised arrangement directly.

If the packet becomes due in one day, that choice no longer meets the receiving window. Reconsider the clinic with the actual participants, translation and protection conditions, or return the deadline problem. Do not demand commitment to an unavailable arrangement. Later peer use can support a narrow observation about this participation practice; these packet results do not establish a culture change across the association. Missing bylaw or publication decisions still stop their dependent action, and the association gains no authority over employer time or protected evidence.

### OCE.10:6 - Bias-Annotation

Sponsor-centred inquiry can turn valid objections into resistance. Fear of consequences can make reported agreement unreliable. Protect dissent and compare relevant accounts with evidence of the work. A claim about capability, personal motive or group culture needs grounds specific to that claim.

### OCE.10:7 - Conformance Checklist

- The gap concerns a concrete contribution and receiving work, not only an attitude label.
- Rival explanations relevant to the action or the requested finding have been considered and uncertainty remains visible. Required checks are accounted for. An optional contrast warrants the design effort, delay and displaced work. A response supported across rivals may suffice even if a separate investigation remains open.
- A sufficient current response is used directly. Any remaining intervention has a supported mechanism, suitable Method, owner, protection and stop; its comparison includes whole participant and support work, later use and any accepted disadvantage.
- A claimed performed intervention uses observations of use, non-use, burden and receiving consequences. A recommendation, current continuation or selected probe is not reported as a newly performed intervention.
- A cultural claim identifies its relation, population and window, with supporting evidence for that claim. A claim that working practice has changed or continued includes the later-use observations in step 4.5.
- For counts of continuing users, eligibility, missing records and links across periods support the stated bounds. A claim about a particular user has evidence identifying that user.
- A stronger causal or professional claim is not inferred from a local participation result.

### OCE.10:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Better action |
| --- | --- |
| “People resist change; communicate more.” | What was missing, distorted or too costly in the work? For a claim about a group, use evidence covering the group and period (§4.1). For one occasion, compare what the person could see and do before the deadline with what they noticed and tried. Follow the attempt through to what reached the intended recipient. Compare explanations that could change what you do, what you conclude or why. If one response works across them, keep it. Say what remains open (§4.2). |
| Commission training for an access, authority or workload defect. | Repair that condition and reassess the remaining human target. |
| Declare culture changed after a workshop. | Identify the group and claim (§4.5). Check who used the practice on which occasions. Trace how they learned it if you claim transmission, and who still supplied essential help if you claim independence. |
| Suppress objections to protect momentum. | Test whether the objection exposes a design, protection or contribution problem. |

### OCE.10:9 - Consequences

The practitioner can retain a sufficient response, develop the intervention still needed and stop an unsupported one. When the selected response works, participants can make the contribution or raise a valid concern through the agreed route. A better fit for participants can require more support or slower completion; make that choice explicit. Inquiry, protection, practice and follow-up consume effort, and valid concerns may require changing the organization design itself.

### OCE.10:10 - Rationale

Participation arises in a working situation with capabilities, relations, interests and consequences. Changing only an explanation or a person's knowledge can leave the operative constraint intact. For continuation, look for the practice on the later occasions in question. Other people may have taken over, and the initiator may still supply essential help. Establish transmission or independence separately when claimed (§4.5).

### OCE.10:11 - SoTA-Echoing

The practice question is which participation response can support the needed contribution now. Use an adequate participatory implementation directly. Develop or obtain the contribution still missing for the receiving work. Compare feasible responses under the same receiving conditions and whole work, retaining the determinant sensitivity and follow-up already supplied by competent implementation.

| Comparison and disposition | Pattern consequence, source limit and reopen condition |
| --- | --- |
| **Adopt and adapt** [Implementation Mapping](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2019.00158/full), Tasks 1–5, as a strong constructive line: participant involvement, action and change objectives, suitable strategies, prepared support and evaluation. Its sufficient result is the serious alternative to another OCE-led intervention. | Step 4.3 accepts that result without repeating its work. In 5.2, the prepared asynchronous practice and a competent live clinic each need 24 person-hours; the chosen response reduces contributor burden at the explicit cost of support, displaced maintenance and time. Reopen for a changed receiving window, burden, support or protection. The [2025 scoping review](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1603178/full) reports uneven application and evaluation; it supplies no ranking of these constructed alternatives. |
| **Use, with a boundary**, the [2025 CFIR guide](https://pmc.ncbi.nlm.nih.gov/articles/PMC12357348/) to select determinants and sources for a question material to the response or its grounds. It explicitly connects strategy development to participatory methods such as Implementation Mapping; use it for that determinant question. | Step 4.2 keeps the inquiry question and burden bounded; 4.3 uses an adequate existing response or obtains the actual intervention Method. More coded factors do not justify another intervention. Reopen only when an omitted or changed determinant can change the action or its warranted claim. |
| **Use a sufficient contribution from** current [ADKAR](https://www.prosci.com/methodology/adkar) or [Kotter's evolving accelerators](https://www.kotterinc.com/methodology/8-steps/). Ability and reinforcement, barrier removal and institutional continuation can already support the local participation task. Compare retaining that supported work with the proposed replacement or extra diagnosis, not with training-only or announcement-only caricatures. | Steps 4.2–4.6 retain useful support and add work only for a consequential unresolved question. When the current support answers the participation question, it can continue as in 5.1. A separate causal question can still justify a discriminating observation. If a gap survives, count both alternatives' complete burden through use as in 5.2. The public descriptions bound this comparison: detailed professional techniques and comparative effectiveness remain unestablished. Reopen on a changed contribution, condition or observed consequence. |
| **Adapt bounded participant inspection** from the [sociotechnical-prototype experiment](https://doi.org/10.1016/j.apergo.2023.104012). Understandable representations can help participants inspect proposed work; whether cooperation improves must be observed in subsequent use. | Step 4.3 uses a concrete working case and participant co-design, then step 4.4 observes use. The experiment does not establish implementation effectiveness. Reopen when participants cannot understand or use the proposed arrangement. |
| **Use** the [Bonferroni lower bound for an intersection](https://www2.stat.duke.edu/courses/Fall16/sta611.01/Lecture/Lecture02.pdf#page=7) for a fixed population. Section 4.5 derives both count limits and shows when the extremes are possible. | Counts alone can settle a minimum while saving the time and disclosure involved in matching individual records. Where identified observations or links change the answer, respect those constraints. The count argument supplies no explanation of how a practice spread. |

### OCE.10:12 - Relations

OCE.6 and the direct relation owners establish assignments, authority and enabling conditions. OCE.8 can reconsider a flawed Work arrangement. OCE.9 integrates the repaired contribution; OCE.11 addresses service/change burden; LDR.1 supplies and develops leadership contributions. OCE.15 and current Method Engineering qualify a new Method account rather than treating an intervention label as an admitted Method.

HCD.1, HCD.3 and HCD.4 can supply demand, target-diagnosis and capability-profile results; missing learning, clinical or other professional results remain external. C.36 governs cultural relations, C.28 stronger causal use, and C.11.DUA appraisal of a questionable inquiry demand. Use OCE.17 for the culture of the organization-change engineering practice itself.

### OCE.10:End

## OCE.11 - Coordinate Organization-Change Work with Continuing Service

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a qualified account of how change work can coexist with continuing service, a proposal or authorized arrangement at the requested scope, or the specific condition preventing it. For work that took place, the result includes observed service consequences and remaining obligations.

### OCE.11:0 - Use This When

The organization must change while continuing to serve users, but learning, setup, dual operation or recovery compete with existing commitments. Use OCE.11 to establish whether the work can coexist and under which service and recovery conditions. If an operating change is commissioned, obtain the needed decisions, run the bounded change and hand it back under the agreed conditions.

Establish what must continue during the change and when. For a given plan, check its time, support and coverage, including provision for interruption and recovery. For a promise that leaves others free to choose, establish which demands can coincide and which response will be available at the time of choice (OPS.13:4.3). A common bound may settle either question. The first useful result can be a smaller change interval, retained support, deferred work or a stop at an unavailable service result.

This pattern concerns coexistence around an organization change. Its operating resource account can include assignments made under an unchanged authority structure: new work does not by itself establish organizational redesign. Conversely, a changed practice can need learning, support and new contribution relations even when job titles stay unchanged. Routine dispatch and case priority belong to Operations; a whole Work-arrangement comparison belongs to OCE.8; comparison of Method or candidate-account co-use belongs to C.32.MWA.PP. OCE.16 supplies the cross-change entry and per-change return when another separately managed change alters a needed condition.

### OCE.11:1 - Problem Frame

A change practitioner needs to establish what can change under the receiving service’s commitments while current users still depend on the organization. A pilot may require the same scarce expert as live service. Training may consume recovery time. A temporary bridge may be removed before the receiving service owner can manage the new arrangement.

Establish the coverage, change exposure, support, interruption response and hand-back conditions for the overlap. For a proposal, state which conditions are supplied or still needed. When operating the arrangement, report which conditions held and what happened. Qualify a whole-service capacity claim separately.

### OCE.11:2 - Problem

Change plans often count installation but omit learning, supervision, double entry, observation, exception repair, recovery and catch-up. The resulting plan allocates the same participant’s time or support resource twice.

An incident can then consume the assumed margin while the change continues unchanged. A nominal migration finish can retire support that another change or service still uses. Neither a milestone nor an approved document establishes that the overlap remains workable.

### OCE.11:3 - Forces

| Force | Tension |
| --- | --- |
| Continuing commitments | Users need service while the organization needs time to improve its ability to serve them. |
| Real burden | Learning and recovery are necessary work, not free overhead. |
| Limited exposure | A small trial reduces possible harm, but only if fallback and support are actually usable. |
| Several decisions | Allocation, admission, priority, service protection and change authority may belong to different owners. |
| Hand-back | Temporary support must eventually end, but ending it by date alone can remove a still-needed condition. |

### OCE.11:4 - Solution

#### OCE.11:4.1 - Recover the service that the change can disturb

Trace the proposed change to the performers, tools or channels it could occupy or remove. Follow each one to the services that still rely on it, including calls or objections nobody has made yet. Name the continuing contribution, recipients, commitments, configuration and interval. Use the applicable coverage, response, protection and recovery conditions and their grounds. Seek a missing service decision or commitment from its authorized owner.

Identify the particular change contribution and the resources it can consume or interrupt. Use staffing, utilization and calendar data in the coverage assessment. Establish whether qualified participants, access, support and recovery are available through the required interval and variation in demand. When coverage under variability, a buffer policy or a service-credibility judgement is needed and not supplied, obtain that professional result before relying on it.

#### OCE.11:4.2 - Account for the overlap at the needed times

Begin with the current service/change arrangement. Competent release and operating practice can already cover limited exposure, participant load, interruption response, recovery and support hand-back. If its current result covers this contribution, receiving obligations, interval and protection, use it without constructing another coordination account.

Where a consequential gap remains, name the exact relation or interval whose answer can change the overlap: for example, who must answer a late challenge after a temporary support contribution is due to end. Extend a suitable account or construct the one needed. Use the participants’ knowledge of the work and its burden, and involve the service owner where a service commitment or decision is needed. Place the continuing commitments and complete change burden in the same relevant time and resource view. Include preparation, practice, coaching, dual operation, observation, extra review, exception handling, recovery, catch-up and hand-back. Count obtaining and keeping the needed account and any needed specialist returns current; that work also consumes the overlap.

Keep unlike constraints visible. A holder can have hours but lack the needed capability, authority or access. Another participant's free time may not substitute. A provider's availability can constrain the whole attempt.

Try fitting both sets of duties into the same calendar for each shared resource. Where a weekly total could conceal a conflict, mark when each job becomes possible and when it must finish. Check that the required performers and equipment can meet those times together. When a promise covers requests that others can choose independently, test the arrangements against the allowed combinations and the information available before the choices (OPS.13:4.3). A weekly allocation can suffice for one expert; a time-sensitive service may need shift-level or event-level conditions. Do not add unlike resources into one unexplained capacity number.

Use OPS.11.1 when the overlap requires reconstructing a network of transformations, resources and enabling conditions. Keep changes to the product route distinct from changes to who can request, promise or accept the result. Count the change work and its support beside continuing work wherever they occupy the same resource. Reuse an adequate operating model.

#### OCE.11:4.3 - Construct a bounded coexistence arrangement

Compare the competent current continuation with the proposed change on the same receiving result, authority, protected conditions and horizon through hand-back. Continued support or a qualified deferral can be a sufficient alternative. Use a current C.32.MWA.PP co-use or OPS.19 operating comparison when it already answers this choice.

For a remaining choice, compare the complete work in each continuation, not just the proposed trial. Include the account and specialist-return work in 4.2, enactment, learning, retained support, recovery and later receiving use. Count shared work once in each alternative; distinguish total effort from burden on a scarce participant, elapsed time and work displaced elsewhere. Choose an improvement without hidden loss at comparable whole effort, or the gain and disadvantage that the affected participants and responsible owners explicitly accept. An unavailable protection, assignment or authority is a stop, not a disadvantage to buy away. Compare the attainable contribution of further work with its full burden. Retain the sufficient continuation or state the remaining limit when the gain does not justify further work.

Work back from each service deadline through detection, handover and recovery. What change work can become irrevocable before anyone can respond? For each shared resource and threatened interval, deduct the time required there for continuing duties, incident response, handover, recovery and change work already tied up. Count a shared performance once if it can serve both jobs. A negative balance means the existing work already needs attention. Repeat for the situations the service must cover. Before you can tell which will occur, keep any further irrevocable allocation within every remaining allowance. Count work you can interrupt as releasable only to the extent that someone can actually free the resource in time. Check the resulting schedule. Even enough hours in total can come too late. If the response depends on an incident report, who can order an interruption and who can carry it out? When can the report reach the decision maker? If the same agent does both, when can it act on the report? Otherwise allow time to decide, pass on the order and carry it out. What can each still do if the message they need fails to arrive? Combine the decisions on that basis. Specify the service coverage to retain, the size and timing of change exposure, available practice/support, the bridge or fallback, the condition for reducing or stopping starts, and what the receiving service owner must obtain at hand-back.

Identify who can reserve or release each shared resource and who can stop further starts. Where these decisions are divided, find when a response can still take effect. Check whether the participants can decide and act together within that time. Use a boundary instant only if the rules and the timing of the work permit it (§5.1).

A suitable earlier comparison can answer the relevant question.

- Use C.32.MWA.PP for a material co-use choice involving Methods or candidate accounts, including changed order, support, allocation or burden when the Methods themselves stay unchanged.
- Use OCE.8 when the question is which whole arrangement should obtain the same result.
- Use OCE.16 when a separately managed change would remove a contribution, access path, authority or support interval needed here. Apply the returned direct result if it already answers the dependency.

If no arrangement satisfies the service and protection conditions, reduce the change, reschedule it, obtain different support, or return the decision to its authorized decision-maker. Keep required protection in force and include overtime only under its actual authority and availability conditions.

#### OCE.11:4.4 - Obtain the decisions that make the arrangement usable

Before dependent work starts, establish which service and change decisions, allocations, access, admission or amended commitments, protections and recovery acceptance it requires. Use effective conditions and obtain those still missing.

OPS.5–OPS.7 supply admission, case continuation and bounded priority or commitment decisions. OPS.8–OPS.13 and OPS.19 supply the applicable release, resource, capacity, human-condition, service and combined operating results. Use the result that answers the actual overlap question; request a missing professional result with its contribution, interval, operating conditions, basis for reliance and condition for reconsidering an unavailable input. A resource calculation does not confer authority or make a pending assignment effective.

Verify the operating conditions separately from approval of the change plan. When the work requires another employer’s allocation or an officeholder’s renewed authority, establish it under the applicable rules.

#### OCE.11:4.5 - Operate the overlap and respond to interruption

Observe service and change separately where the observations can establish service or change results, or guide an action. Compare actual work and support with the agreed conditions. Update the change allowance for each affected resource and interval. Reconcile work already done, irrevocable commitments and unavoidable recovery with what the allowance already covers. Count each occupied interval once. From the revised allowance, subtract only the change work already used or tied up that has not yet been deducted. Where too little change time can be released, secure new coverage or return the conflict to the owners. At the agreed signal, reduce the change slice, stop new starts, use the qualified fallback or begin recovery under the applicable rule.

Establish which limits on safety, rights, security and lawful operation bind this work. Use the applicable rules and qualified findings to determine which proposed changes would cross them. If the proposed exposure would cross one, reduce or stop the affected change even if the service still has unused failure allowance. A service-specific trade-off requires that service's own rule and observations. Borrowing software percentages does not establish it.

Record which work occurred and which planned learning or trials were deferred or cancelled. Failed attempts, missing observations, and unused reserve must remain visible rather than being counted as successful change outcomes. After an interruption, check that permissions still apply, access works and participants and support are available when needed. Restore what has lapsed or arrange a suitable alternative before resuming the work that depends on it.

#### OCE.11:4.6 - Recover and hand back with explicit remaining obligations

Recover the affected service and re-establish the conditions required for restart before resuming the blocked change. Avoid charging the same recovery interval to both service restoration and planned change output. If the original arrangement no longer fits, return to the exact allocation, commitment or co-use decision.

At hand-back, establish what the receiving service owner accepts about the configuration, support, capability conditions, open obligations and next reconsideration. Identify any acceptance, support or permission still outstanding and the work that depends on it. Retire temporary support only when its agreed consuming obligations and replacement conditions are satisfied. An open obligation may pass to a qualified replacement under its effective assignment and support; transferring that obligation and closing it are different results. The owner can accept a bounded configuration while refusing removal of support that it still needs.

For work already carried out, return the observed overlap and service consequences. The service may have recovered while the trial was deferred and its observation remains open. For a proposal, return the supported arrangement and its conditions or the specific obstacle that prevents it.

#### OCE.11:4.7 - Stronger assurance follows the receiving claim

Use the direct operating and professional governors for service capability, safety, fatigue, security, legal authority or reliability. Use A.10 when the source-to-use account remains implicit or must remain replayable; C.11 governs a precise choice claim. If the account asserts dated Work, performer or transformation claims, qualify them through A.13, A.15.1 and the relevant change governor rather than inferring them from an allocation table.

For an ordinary bounded coordination decision, use the facts that support the allowed overlap, stop, recovery or hand-back. A short existing account can suffice.

### OCE.11:5 - Archetypal Grounding

#### OCE.11:5.1 - PumpWorks: an incident consumes the change interval

For this continuation of the OCE.8 case, suppose trial authority, effective provider access, protection, a qualified manual fallback and the service owner's coverage/recovery result have separately been supplied for the bounded weekly-package experiment.

The service owner supplies the following forty-hour envelope for E27. The calculation uses that service-specific limit. Other participants and provider support have their own qualified availability; E27's hours do not establish theirs.

| E27's weekly envelope | Normal planned week | Week with the constructed incident |
| --- | ---: | ---: |
| Continuing service | 24 hours | 30 hours, including 6 incident hours |
| Other accepted commitments | 6 hours | 6 hours |
| Interruption reserve still unconsumed | 4 hours | 0 hours |
| At most change-related work | 6 hours | 4 hours |
| Total envelope | 40 hours | 40 hours |

Learning, setup, extra review and debrief all consume the change allowance. The incident arrives while at least two change hours can still be withdrawn. It takes four reserve hours and two hours returned from change. The responsible owners reduce the planned change start and make the necessary admission or commitment dispositions under OPS.5 or OPS.7. No overtime is assumed.

The service is recovered under the service owner's rule. The displaced probe remains unperformed and its observation missing, regardless of the milestone status. Before restarting, check current access, support and service conditions. If the incident exceeds the supplied recovery envelope, the four-hour change remainder is not automatically available.

During later bounded use, one provider-unavailable package uses the qualified manual return within its supplied service conditions. OCE.9 uses that observation only for its narrow organization-capability conclusion. OCE.11 returns the actual service consequence and the support/hand-back conditions; it does not declare general reliability from this episode.

#### OCE.11:5.2 - A retained support result is ready to use

Suppose repository consolidation would retire Electrical's evidence-return contribution before a challenged package is closed. OCE.16 identifies the consuming action and interval; C.32.MWA.PP and the direct owners return a qualified retention arrangement through the last consuming package and a tested replacement.

Use that result in the coexistence arrangement: preserve the support interval, adjust the proposed retirement and carry the receiving obligation to hand-back. The available result settles the dependency for this package.

In a distinct pre-decision variant, no current return yet covers transferring that last obligation. The competent existing arrangement can keep Electrical's evidence-return contribution through Friday, close the challenged package and then retire the bridge. It already includes monitoring, interruption response and qualified recovery. A proposed alternative would transfer the remaining obligation to an available participant with the relevant preparation and retire the old bridge on Wednesday. The organizational remainder is who can obtain the old package's exact evidence and answer its challenge after that transfer, under which assignment, access and support interval. A successful trial on new packages does not answer it.

Both alternatives must close the same package by Friday, preserve the same continuing service and protection, and cover hand-back and an already committed five-hour diagnostic-library task by the following Wednesday. The responsible owners supply compatible participant calendars for either arrangement. The library task may use its preferred Thursday slot or an authorized following-Monday slot.

Unchanged continuing-service work and the same qualified interruption cover are held constant. The estimates below include all additional work through that common horizon, including obtaining and updating the needed account, professional returns and later use. The figures are planning estimates for the stated calendars and support conditions.

| Additional work through the receiving horizon | Retain the competent current arrangement | Transfer the remaining obligation earlier |
| --- | ---: | ---: |
| Common selection, service checks, package disposition, observation and recovery preparation, plus the five-hour library task | 10 | 10 |
| Obtain and maintain arrangement-specific facts and the responsible owners' returns | 1 | 5 |
| Additional preparation, coached practice and setup for the receiving participant | 0 | 5 |
| Bridge and receiving-participant support through Friday | 8 | 3 |
| Final hand-back inspection and support retirement | 1 | 1 |
| **Whole additional work** | **20** | **24** |

Under retention, Electrical supplies the eight bridge hours. Under early transfer, Electrical supplies two of the five preparation hours and one of the three support hours; the receiving participant supplies the remaining work in those rows. The five Electrical hours released from bridge work let the already-counted library task use Thursday rather than Monday. The service and support owners choose early transfer and the participants accept its allocations: they accept four more total hours to avoid that deferral. A competent service/change team can produce the same relation within its existing method; use that result. The addition is useful here because it permits a different support retirement and work allocation.

The trial is nominally complete on Tuesday, but the receiving owner refuses the proposed unconditional hand-back: the receiving participant has so far handled only new packages, and the old challenged package remains open. The old route stays available. During the selected Wednesday preparation, the participant retrieves the exact old evidence under current access, works through its challenge and returns a usable response to the accepting owner. The owner checks that the effective assignment and supplied support cover further clarification through Friday. Only then does the owner accept that bounded transfer and permit retirement of Electrical's old bridge. The challenged package is still an open receiving obligation, now carried by the replacement. On Friday the package's authorized receiver accepts its disposition; the service owner can then end the temporary clarification support under the agreed condition.

If the Wednesday qualification, access or support return is unavailable, early retirement stays blocked. Retention may still work, but reconsider the remaining work and commitments after any preparation already consumed; the original 20-hour estimate cannot erase that cost. If early release of Electrical no longer changes useful work and retention remains adequate, keep retention instead. An incident reopens the affected service and recovery conditions as in 5.1; its actual work must be counted, not hidden inside the no-incident estimate. A returned adequate retention or transfer result ends this choice without a fresh model or trial.

Provider access, service recovery and trial authority each need their own grounds. If one of those is absent, stop its dependent action rather than reopening the answered retention question.

#### OCE.11:5.3 - Volunteer windows and an expiring chair

A standards association coordinates amendment preparation with current ballot and publication obligations. Members accept bounded volunteer windows under independent employers. The chair's term ends before a proposed binding decision.

The members and service participants negotiate the editorial overlap and protect publication support within their accepted volunteer commitments. Their agreement by itself changes neither an employer's allocation nor the chair's term. Return the authority question to Governance. Separately permitted editorial work can continue. Establish who may decide under the rules on the proposed date. A deputy or governing body with effective authority can act. If the rule reserves the decision to a serving chair, wait for an authorized renewal or successor.

In a hospital, the equivalent service conditions include licensed competence, staffing/fatigue, medical safety and privacy. Use the applicable professional requirements and evidence for the proposed patient-facing trial. Obtain any missing required determination before the trial begins.

### OCE.11:6 - Bias-Annotation

A change sponsor may count only visible project tasks, while a service owner may treat all existing demand as immutable. Use applicable evidence of commitments and displacement. Seek the affected participants’ accounts when learning or recovery burdens are otherwise missing. Make deferred work visible without treating honest interruption reporting as poor performance.

### OCE.11:7 - Conformance Checklist

- Continuing users, commitments, configuration and protection/recovery conditions are explicit.
- An adequate current coexistence result is used directly. Any addition answers a consequential relation, interval or obligation, and its comparison counts account upkeep, specialist returns and whole learning, support, execution and recovery work through the receiving horizon.
- Any co-use, arrangement, admission or commitment decision required for action is effective. An unresolved decision is identified for its authorized holder.
- A plan accounts for its scheduled work. A guarantee covers the allowed variations in demand and the responses that can actually be chosen in time. The arrangement identifies when to stop, reduce exposure or use fallback. Claims about the response in operation have evidence of the action taken.
- Interrupted or deferred work and missing observations remain visible.
- The proposed hand-back identifies the responsible service owner and the conditions for ending support. A claim of completed hand-back establishes what that owner accepted.

### OCE.11:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Better action |
| --- | --- |
| Schedule change in “spare” time without service evidence. | Obtain the coverage and recovery result for the actual interval and participants. |
| Treat learning and dual operation as free. | Include their burden in the same overlap view as service commitments. |
| Spend a hard protection condition as an error budget. | Use the governing professional limit; reduce or stop the change when it does not hold. |
| Recompare a dependency already answered by a current direct result. | Apply the result and retain only genuinely open inputs. |
| End a bridge because migration is nominally complete. | End it when its consuming obligations and qualified replacement conditions are satisfied. |

### OCE.11:9 - Consequences

The organization can reduce change exposure before it defeats continuing service, and can distinguish a recovered service from a completed change. A sufficient current arrangement can finish the coordination question. A justified revision may free a scarce participant earlier while requiring more total work elsewhere; the accepted allocation and timing trade-off remain part of the result. A stop can preserve the possibility of a later useful attempt.

### OCE.11:10 - Rationale

Which contribution must remain available while the change proceeds, from whom and during which interval? Counting all burden and applying the direct owners' results makes that overlap inspectable. Observation and hand-back keep a once-credible plan from silently becoming an unsupported operating commitment.

### OCE.11:11 - SoTA-Echoing

The practice question is which work remains necessary to sustain service through this organization change and its hand-back. The selected line adopts sufficient competent service/change coordination and adds only a consequential missing organizational relation or interval. Reuse any adequate comparison. If a choice remains, compare the complete continuations at their full burden. Retain an adequate arrangement unless a change brings a gain worth its costs to those affected (§4.3).

| Comparison and disposition | Pattern consequence, evidence limit and reopen condition |
| --- | --- |
| **Adopt** bounded exposure, suitable observation and failure return from [Canarying Releases](https://sre.google/workbook/canarying-releases/), together with actual-load reconstruction, support hand-back and training investment in [Identifying and Recovering from Overload](https://sre.google/workbook/overload/). These primary SRE treatments already supply serious service/change coordination. | Step 4.2 uses an adequate current result without another account. In 5.2, retaining the bridge needs 20 additional hours; the 24-hour transfer is selected only for its explicit earlier release of Electrical and accepted extra burden. Reopen when the receiving obligation, participant window, support or useful timing difference changes. |
| **Reuse** C.32.MWA.PP for the actual co-use choice and applicable OPS results for operating admission, allocation, capacity and service. OPS.11.1 constructs a needed operating network; OPS.19 already requires sufficient-account reuse and exact additions with their upkeep cost. | Steps 4.2–4.4 consume the result that answers the overlap, not the whole repertoire. In 5.2, the addition binds the final package's obligation to its qualified receiver and support interval; it does not duplicate the supplied comparison. Hand-back in 4.6 can accept that transfer without pretending the obligation is closed. If the same relation is already covered, reuse it; reopen only the changed premise. |
| **Adapt within its scope** the service-sensitive stop, exception and escalation choices in the [Example Error Budget Policy](https://sre.google/workbook/error-budget-policy/). Reject treating its software percentages or rollback assumptions as protection permission for people or physical systems. | Steps 4.3–4.6 retain direct service and professional conditions. The forty-hour case uses its supplied envelope and leaves the cancelled probe unperformed. The three SRE references are 2018 operational treatments, not a claim about a universal current policy, guaranteed effects or a generally adequate reserve. Changed burden, recovery or protection defeats the dependent continuation, including the apparently cheaper one. |

### OCE.11:12 - Relations

OCE.9 uses the allowed realization interval and returns its observed support needs. OCE.10 can expose a participation consequence of overload or conflicting incentives; LDR.1 needs genuine time for leadership and learning contributions. OCE.8 owns whole-arrangement comparison. OCE.16 qualifies cross-change dependencies and returns direct results; C.32.MWA.PP owns any required co-use comparison.

OPS supplies the operating focus, admission and commitment decisions, resource and service results, and the combined operating decision needed for the overlap. Use OPS.11.1 if constructing or reconciling its operating model changes that decision; otherwise reuse the available account. Direct professional owners retain service capacity, protection and recovery judgements outside the supplied OPS result. Use OCE.13 for a wider organization-consequence question and OCE.14 for a subsequent revision decision.

### OCE.11:End

## OCE.18 - Arrange Capability Development and Receiving Work in an Organizational Transition

> **Type:** Method pattern
> **Status:** Stable

### OCE.18:0 - Use this when

An organizational change calls for a person to take on different work, and the receiving work, required preparation or support needs to be established. The future work, capable help, protected practice, current obligations and decision authority must fit together.

Use this Method to construct an attainable arrangement for the person to prepare for and enter the receiving work, or to identify which contribution still prevents that transition. It applies to an employee changing work, a participant entering a continuing role, or a transition across units or employers where no single manager controls all the conditions.

Begin with the person’s intended direction. Find a representative task in the work they might take on. If that work is still being designed, start from what a recipient would use the service for. Follow a step in that work back to what the person might have to supply or keep available. Check whether the proposed task would call for that contribution with the intended help. Use existing accounts and involve the participants to settle open questions about the work, their aims or commitments (§4.1). Use the task and available evidence to identify any human capability that still needs development. If a qualified person already has access, time and an effective assignment sufficient for the work, use those conditions directly. When the missing result is general joint action rather than this work transition, use the Leadership Methods. Personal development without an organizational receiving arrangement returns to Core's C.40.OD and the Human Capability Development DPF. Clinical care, employment decisions and domain assessment remain with the appropriately qualified and authorized practitioners.

### OCE.18:1 - Problem frame

The person, current work owner, receiving work owner, learning provider and provider of shared personnel services can be different participants. A mentor may understand the task without power to change assignments. HR may arrange access without knowing what the work requires. The future work may itself still be designed. Use the contributions that already suffice and identify any gaps or incompatibilities that still matter.

The useful result is a feasible connection between preparation, current work, a real receiving opportunity and the decisions that permit each. A later observation can support a bounded capability claim. Appointment, learning, work performed and organizational development are separately established results.

### OCE.18:2 - Problem

A person is sent on a course because an organization needs different work. The course finishes, but the manager still allocates all available time to old delivery. A mentor recommends investigation while the performance regime rewards only rapid closure. Another unit has a suitable task but has made no commitment to supply it. An attractive training description masks a mismatch between its exercises and the later contribution.

Sending the whole question to HR, the current manager or a coach leaves it unresolved when that participant cannot provide the missing knowledge, opportunity, time or authority. Conversely, a new programme adds cost when an adequate assignment or a known access repair already permits the work.

### OCE.18:3 - Forces

| Force | Tension |
| --- | --- |
| Real receiving work | A meaningful capability target needs an actual or defensible prospective use; a job being designed cannot provide settled demand. |
| Person and organization | A useful organizational contribution must be related to the person's aims and accepted participation, without treating one as proof of the other. |
| Present and future work | Preparation needs time and support while current recipients still depend on delivery. |
| Capability and powers | A competent mentor may lack assignment authority; a manager with authority may lack instructional competence. |
| Learning and personnel decisions | Practice needs useful observation and feedback; those observations support only agreed and justified inferences. |
| Whole burden | Learning can be worthwhile despite adding work; an available competent provider can be enough when the person's own capability is not the intended result. |

### OCE.18:4 - Solution

**Who will do the new work?** What does the person want to take on? → Who needs the result, and what must the person do with the help they will have? → Can they do it already? → Which choices must we leave to the person? → Who can arrange the opportunity and any preparation they need? → How can they try while we keep our other promises? → Who can act on what the attempt shows? → What did the person do on the job? → What should change in the work, the help or the preparation?

#### OCE.18:4.1 - Establish the transition and the result that must belong to the person

Establish what would change in the person’s work, who will use the result and why the transition is being considered. Examine a representative task, the judgements it calls for, its conditions and the help that would remain. Use suitable task evidence and existing accounts. When the person’s aims or experience are still unclear, seek their account; where a receiving opportunity or commitment is in question, establish it with the party able to provide it. HCD.1 and HCD.4 can supply the capability demand and an evidence-based profile.

Keep an emerging work design provisional. OCE.3–OCE.6 can supply the organizational concept, contribution relations, position and enabling relations when these are still unresolved. When the receiving job is still being designed, a bounded exploration can establish what work is likely to be needed and whether there is a current basis for a learning target.

Distinguish two receiving purposes. An organization needing a competent result may obtain it from an already qualified person, external provider or qualified AI. A person becoming able to perform and organize the work needs evidence of that person's contribution under the intended support conditions. Compare alternatives against the selected purpose.

If reassignment keeps someone away from the work on which their skill could become apparent, what other grounds support the judgement about their ability? When it matters, look for an opportunity to perform that work with timely help available on the terms of §4.2. The experience can change the skill in question. Evidence from afterwards cannot by itself settle what the person could do before.

#### OCE.18:4.2 - Make current work, practice and receiving opportunities jointly possible

Recover the current assignments, available time, relevant performance expectations and the receiving opportunity. Identify who understands each work contribution and who can change its conditions. In a matrix, federation or move between employers, these relations may cross several organizations. Use the decision rights that apply to the transition.

Start with a competent arrangement already available. Retain adequate help, work access and evidence. If another contribution is needed, compare the complete alternatives over the period in which the receiving work matters. Include preparation, learner and provider time, participation, access, supervision, assessment, retained fallback, delays and displaced work. Developing another participant can add work while competent delivery continues. State the additional capability sought and the burden the arrangement requires.

**When could the team change course?** Work back from each receiving opportunity to the practice, supervision and feedback it needs. If two people have to learn together, find a time they and any needed mentor could all use. If work can proceed separately, include the point when the results must be used together. Two individually attainable dates may require the same coach at different sites. [Distinguish the first supported delivery from sustained service and from work after the help ends](https://fpf.tools/C.32.CT:4.7). Which date matters to those relying on the change? Where the service calls for handovers, coping with peak demand or recovery after disruption, work through those changes. Could the members manage them together? The date by which each had learnt a part can leave that question open. If the decision depends on evidence of readiness, allow time to obtain it. When comparing teams, distinguish when each could do the work from when anyone confirmed it.

Where practice displaces current work, identify the actual contribution and recipient affected, preserve required checks, and obtain an accepted change from those able to decide it. Use LDR.2 when contributions must be negotiated; use an adequate ordinary allocation directly when it already answers the question. OCE.11 supplies coexistence of change and continuing work. For a transition that depends on a receiving trial, supervised task or other opportunity, establish its availability and conditions. If it is still a proposal, keep the transition prospective.

**Can the person try while a colleague can still take over?** Use this question when both the opportunity to try and timely delivery matter. When would delivery still count? Check whether meeting the deadline exactly would do. Work back through what the colleague would have to do if the attempt supplied nothing usable. Include the time to notice the need, check the work, obtain authority and access, restore any initial state the attempt disturbed, take over and deliver.

**What must the colleague prepare while the person tries?** Try a time to check the work. For each possible outcome, including no submission, choose a way to finish. How many hours of the colleague’s work does it require in all? How many could they put in from the start of the check through delivery? Include the check in the work required. If the work requires more hours than will fit from the check onwards, at least the difference must come earlier. Count only preparation that will still serve that outcome.

Find one way to prepare that covers those shortfalls together. Which early work remains useful across the possible outcomes? Count shared preparation once. Where the same preparation cannot serve several outcomes, include all the separate work that must start before the colleague can tell them apart (§5.1). Place the work in the actual schedule. Allow for other duties, access restrictions and shared equipment. Would preparing in view of the person [give away the very choice](https://fpf.tools/C.45:4.6) they are to make ([HCD.9 §4.2](https://fpf.tools/HCD.9:4.2))?

A shortfall in hours gives a necessary amount of early work. Check which actions **can** be done early. Work that requires the person's submission may have to wait even when hours are free. Try each continuation using the same actual preparation up to the point at which a different response becomes possible. Return an impossible handover to those who can change access, timing or the division of work ([C.32.MWA.TR §4.5](https://fpf.tools/C.32.MWA.TR:4.5)).

**Could the colleague do different work without prompting the learner?** Name the judgement the learner must make and the clues normally available on the job. What, if anything, must look the same about the colleague’s preparation until the learner has decided? Keep the evidence the learner is supposed to use.

For a finite comparison, suppose the learner must see the same signs of preparation across the cases in question, including earlier preparations. The colleague makes one choice of preparation using what they know at that point. For each case and each possible preparation, take the signs it would give the learner as known. Group the cases by what the colleague can tell in time. In each group, which preparations would let the learner try and the colleague still finish the job in every case? What could the learner see, including which equipment becomes unavailable and when? Keep only preparations that give the same signs throughout their group. Look for [one sequence of signs possible in every group](https://fpf.tools/D.7:4.4). With independent choices across groups this test is decisive. Choose a preparation giving those signs in each group. If the groups depend on a common earlier commitment, try each feasible commitment in turn. Check that the matching preparations can be supplied under that same commitment. If there is no workable match, change the provision, find another occasion or ask what other judgement the learner could still make. Matching these signs leaves open whether a hint reached the learner another way.

What if only certain cases have to look alike to the learner? For each comparison keep the ordinary clues the job provides. Decide which signs of preparation must remain alike, and until when. In a small finite task try complete plans for the colleague. Use the same preparation wherever the colleague would have the same information, even across different comparisons. Check the signs the learner would see for each required comparison and the timely completion of the work in every case. If help can change during the attempt, repeat the choice on what the colleague can then tell ([C.45 §4.6](https://fpf.tools/C.45:4.6)). Picking a different plan for each comparison could require information the colleague never gets. A visible clue can limit what the attempt establishes even if you cannot tell whether the learner used it.

Now follow the attempt forward. When could the person make that choice? At the proposed check, what can the colleague tell about it? Decide who will check, how they will find out what remains and what they will do if no answer has arrived. Make sure both parties know who will finish.

For every decision, include what the colleague has learned by then and what they have done so far. Include the absence of a reply. Until the colleague can tell the situations apart, try the same next action in all of them. Would it still allow timely delivery in every situation that fits what the colleague knows? Repeat that test whenever the plan calls for a further choice. Check each continuation through delivery, including any delay in handing over. Use [C.27.RTA §4.4.1](https://fpf.tools/C.27.RTA:4.4.1) for the timing and C.44:4.2 for the observations. If the plan fails, try another time to check, another way to finish or a change in provision. Was practice on this occasion also promised? [Take any conflict to those who can change the commitments](https://fpf.tools/GOALS.12:4.4). If the colleague must act first, secure delivery. What can the person still notice, decide or do under the intended conditions? If the intervention settles a question, gives away the answer or closes the opportunity to act, check what earlier evidence establishes about that part (§4.5). Arrange another occasion for any practice or assessment still needed.

When the colleague must also serve another team, include that team's calls in the cases the arrangement must cover. Could both jobs need the colleague in the same last interval? Use OCE.11 for continuing service and [OCE.16 §4](https://fpf.tools/OCE.16:4) for several changes. Ask the work owners to secure the cover or limit what they promise before the learner starts.

If those assigning the current work cannot remove an obstacle, trace the missing time, access or help to the decisions that control it. Seek a change from those entitled to make it. If the obstacle persists, reconsider the arrangement. A mentor can demonstrate, diagnose and critique without being made the person's manager. Use OCE.4 and OCE.6 to connect and establish the required organizational relations; use OCE.5 only when a continuing position is needed.

#### OCE.18:4.3 - Obtain qualified preparation and its workplace conditions

When developing the person’s capability is the selected response, make the target clear to the learner. Identify the contribution they will make, the conditions of later work and what will show useful performance. Give each helper what they need to support that work. Obtain a qualified provider when the learning or assessment calls for one.

Use a suitable learning design for that target or obtain one if needed. It may combine a demonstration, observation of a competent colleague, practice in performing the contribution in a difficult situation, feedback against stated criteria and later use without coaching. Use the design’s grounds to establish how the activities address the target. Resolve a material gap from an adequate explanation or a qualified contribution. Seek the provider’s judgement when that judgement is required.

Use [HCD.7](https://github.com/ailev/FPF/blob/main/DPFs/Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd7---arrange-providers-access-tools-and-ai-support-for-human-capability-development) to establish whether the proposed provider can supply the particular help with the needed preparation, time, access and assessment. Qualify each provider for the contribution they will supply. If one mentor will demonstrate the operation, recognize errors and give feedback, use a representative learner difficulty to examine those abilities together. Establish the agreed uses of practice observations and who may receive them. Obtain any new agreement needed for a proposed use. Obtain capable help, prepare the provider through suitable learning or revise the arrangement when that contribution is unavailable. A mentoring title or an available meeting slot does not establish it.

HCD.1 helps establish what the person's later work requires. HCD.3 helps identify a changeable human limitation supported by evidence, or return the question for a different remedy or missing evidence. HCD.4 helps build a capability profile across the person's simultaneous work. Use applicable learning, assessment and transfer Methods. Seek a qualified contribution for a question that remains open. An assessment of one episode supports only the capability claim its conditions and evidence justify.

Establish the practice conditions the transition needs, including protected time, usable tools and information, receiving work, feedback and support. Obtain a missing resource, service or assignment from the party able to supply it. If people are penalized for making the contribution, use OCE.10 to investigate the cause or take a known adverse condition to whoever can authorise a change.

**What if the person will have to devise a comparison?** Identify the finding or decision the comparison is meant to support. For a proposed change, follow it through the work. What would the recipient of the result have to tell apart? Look for two cases the proposal would treat alike. Could they call for different answers? To compare explanations or ways of working, trace what each predicts and what it relies on, even if both fit past successes. Try changing an input or withdrawing a source of support on which one depends. Work out both predictions again, including any changes that must go together. Follow any difference in their predictions to its consequence for the work. [Work back from that difference](https://fpf.tools/C.40.CD:4.2) to a feasible change and an observation that would reveal it in time. If the same observations could still occur either way, ask what each would settle and what would remain open. Can the person obtain the materials, use the necessary discretion and examine the outcome without compromising current work?

Use that reasoning to decide what to leave open in practice. If the person must recognise the occasion, start while they can still decide whether a comparison is called for. If they must invent it, leave them the choice of what to vary, what to keep fixed and what to look for. Arrange access to the alternatives without revealing the answer through the selection or preparation of the work (§4.2). Where showing the reasoning is the point of instruction, show it and arrange a fresh opportunity for any independent judgement still needed ([IS.8 §4.4](https://fpf.tools/IS.8:4.4)). To establish who devised the comparison, use [§4.5](https://fpf.tools/OCE.18:4.5) to recover what each participant knew and proposed before the next suggestion. See §5.1 for the effect of the way the assignment is chosen.

Competent AI assistance can be one supplied contribution when it has the needed capability, task context, access and permitted use. Identify who supplies any remaining feedback, assessment or decision. Where the proposed help must diagnose a learner’s difficulty, qualify its performance on that task. HCD.7 governs the provider and support question; the applicable professional Method governs its actual performance.

#### OCE.18:4.4 - Connect the career or role transition to its receiving work

Bring the development and work decisions together. HR can supply shared personnel policies, access to learning and work with the employee community. Line managers or other work owners contribute knowledge of their actual jobs and processes, opportunities for practice and the assignment decisions within their authority. Establish who controls the receiving work when the present manager does not. In a matrix or across employers, recover these relations from the actual arrangement.

For a proposed course, identify the receiving task and criteria for useful performance from a suitable work specification or the receiving work owner. Use a qualified learning assessment of how the teaching, practice, feedback and assessment address performance of that task. If the assessment is missing, obtain it. HR can arrange access or procurement under the applicable rules.

Connect development, where needed, to a realizable work opportunity. Use the existing practice conditions, receiving assignment and allocation of current work where they suffice. Obtain protected practice or feedback, a receiving trial or appointment, or a change to current duties only where the transition depends on it. If an appointment is required, the capability profile informs the authorized decision. Preserve the person’s aims and the agreed limits on using learning observations in employment decisions.

If no receiving work is available, retain worthwhile learning while keeping the career transition prospective. If a place exists but the evidence for capability is insufficient, seek available performance evidence or report the limit. Where a real capability gap is established, consider development, qualified assistance or a changed assignment.

#### OCE.18:4.5 - Obtain the later use and distinguish its conclusions

When practice and later use are part of the transition, use adequate observations already available or conduct the agreed work with its qualified support. For a new capability conclusion, establish what the person performed under the intended conditions. If recognizing a need for action or choosing what to do is part of the capability, establish who recognized the occasion and who chose the action. Help can supply one and leave the other to the person. If the person must also devise another way to do the work, which dependency did they identify, and who suggested changing it? Compare their attempt with the alternatives they had already seen ([C.40.DC §4.3](https://fpf.tools/C.40.DC:4.3)).

For a comparison, who first saw a reason to question the earlier successes? Who worked out a change that could separate the predictions? Recover the proposals and help already available at each choice, including earlier messages. If a helper supplied the comparison, ask which conclusions the person still had to draw. An explanation given afterwards can show how the comparison works. To establish who devised it, look for evidence from the attempt before the suggestion (§5.1).

Use a qualified assessor when an assessment is required. The applicable mandates determine who may accept the work result and who may make the appointment, including an organ acting collectively. Establish the appointee’s own acceptance where it is required. A course completion record, a good trial and an appointment have different grounds.

To conclude that the person gained a capability, compare the present performance with evidence of what the same person could do earlier, allowing for changes in the task, access and help. If their earlier capability is unknown, report the supported present result. If the person succeeds with prompts or another performer supplying a critical judgement, retain that assistance in the account. It can be an adequate arrangement for current work without showing independent performance. Decide whether further learning is worth its cost for the desired continuation or whether competent supplied help is sufficient.

When an attempt fails, use the observations to locate the difficulty as far as they allow. Consider the task, capability, tools, information, time, help, assessment and work conditions. Use or obtain the relevant HCD, domain or organizational contribution. Where the cause remains unresolved, report the observed failure and the limit on its interpretation.

#### OCE.18:4.6 - Continue or revise the arrangement at its actual scope

Reconsider a dependency when the receiving work, assignment, time, provider capability, support or permitted observation use changes. Preserve earlier valid observations and completed contributions; they do not make the next occasion feasible by themselves. Revise the affected arrangement or defer what lacks a supplied condition.

**Could the participants arrange the next opportunity themselves?** If the commissioned transition includes that ability, trace who found the work, negotiated time, arranged support and judged the result. Could the new participant obtain the necessary contributions if someone declined ([C.40.JF §4.3](https://fpf.tools/C.40.JF:4.3))? When a service may disappear, ask which alternatives they must keep available and how they could choose one in time ([C.40.OP §4.4.1](https://fpf.tools/C.40.OP:4.4.1)). For a future mentor, who chose which work could help the next participant learn? To prepare the successor, return to §4.3 with responsibility for teaching and arranging work. If that includes recognising an opportunity, leave the choice open on the next occasion where the work allows it. See §5.1.

This Method can end with a feasible transition, a bounded capability result, a sufficient supported arrangement, or an identified obstacle. For a further question about the person’s or organization’s continuing development, use C.40.NP from the changed position to identify the next worthwhile, attainable contribution.

### OCE.18:5 - Archetypal Grounding

#### OCE.18:5.1 - Make mentoring usable in an employee's working week

In this constructed case, an engineer wants to move into evidence integration. A mentor asks the engineer to investigate unsupported source links, but the line manager assigns forty hours of delivery and rewards package closure without distinguishing a warranted return of an unsupported claim. HR has enrolled the engineer in a generic leadership course.

The engineer and receiving work owner examine a representative integration package. The required contribution includes recognizing a configuration mismatch, returning an unsupported claim to its supplier and assembling a traceable package. They use HCD.1 and HCD.4 to compare the demand with the engineer’s earlier work under the support allowed in the new role. If it already shows the required capability, the receiving owner can consider the assignment. In this case the engineer can assemble a package but has yet to distinguish which configuration changes defeat a cited test. The generic course offers no practice in that judgement. The mentor and engineer arrange a case that calls for it, and HR secures access.

The manager and engineer propose thirty-six hours of delivery and four hours of protected practice within the same forty-hour week. They identify a four-hour report-presentation task that can be deferred while retaining every required evidence check. Its receiving team accepts the later date. The manager changes the allocation and establishes how a justified return of an unsupported claim will be treated in performance evaluation. If the receiving team needs the original date, obtain another feasible allocation, negotiate a different scope or postpone the practice.

The mentor prepares a configuration-mismatch case, demonstrates the operation and observes the engineer's attempt. Before counting that help as available, HCD.7 establishes that the mentor can distinguish a real mismatch from an irrelevant objection, give usable feedback and supply the preparation and observation time. The participants agree which practice observations may be used for learning and any separate employment assessment. The receiving work owner provides a supervised assignment and states what would justify a later appointment. Safety retains its separate acceptance decision.

At the joint session, the proposed acceptance claim concerns configuration C7, but its cited test used C6. The engineer exposes the changed interface and asks the responsible specialist whether the evidence remains applicable. Where applicability is unsupported, they develop a joint-test proposal: identify the relevant interaction, load, configuration, observation needed and the decision that would use it. The connected result now explains the evidence gap and a way to answer it.

**For example, can the engineer try an unprompted recommendation on the next package?** The receiving team needs a qualified response in ten working hours. The engineer has the evidence and needs the first seven hours to produce a recommendation. The team agrees to let the engineer try until then. An authorized reviewer reserves the last five hours to check the evidence, examine any work received, decide and send the response. These five hours suffice even if the engineer submits nothing.

Waiting until the end of hour seven to begin would leave only three hours. Apply §4.2. Look for at least two hours of work the reviewer can finish earlier. Here both have access to separate copies of the same records from the start. In hours six and seven the reviewer can check where the records came from, keeping the findings separate. This check holds for either outcome of the attempt. The reviewer agrees to check the submission folder at the end of hour seven and proceed whether or not a recommendation has arrived. The three hours left cover that step and the rest of the review through delivery in either case. The team can offer a real attempt and keep its delivery promise. If the reviewer first gets the records at the end of hour seven, the same five hours of effort no longer fit.

Suppose instead that one of two tests needs checking. The engineer must identify which one from the records. The reviewer already knows which test matters. Each test requires two hours of work specific to it before the folder check. The reviewer has just two hours before the folder check and needs the three hours after it to finish. A shared display shows the engineer which test the reviewer opens. If opening a test tells the engineer which one to choose, a good recommendation may still show how the engineer assesses that test. It leaves the selection in doubt.

Can the team keep the required access and audit records while showing the engineer only the review booking? Suppose the engineer sees the same two hours booked for review either way and no indication of which test is open. The reviewer can now check the right test in time without supplying the choice. What if the reviewer can find out which test matters only at the end of hour seven? They would have to prepare for both possibilities. Changing the display alone cannot supply the missing two hours.

Change the booking rule. A private review station can open either test, but its custodian must load one before anyone can tell which will matter. The reviewer learns which to check in time to start the two hours of preparation. There is no time to reload. The engineer sees the same booking either way. Neither advance choice covers both cases. The team would need, for instance, a station with both tests available privately from the outset.

Now suppose a single terminal is needed for both the engineer’s full seven hours and the reviewer’s five hours. Their work cannot overlap. Twelve terminal hours cannot fit into ten. An earlier alert cannot free the terminal. Obtain another authorized way to inspect the records, change the timing with the receiving team or arrange separate practice. Before assigning similar work, look for evidence you may use to establish what the engineer decided before feedback. If the engineer submitted nothing, the reviewer’s timely response can still fulfil the promise to the receiving team. It tells you little about the engineer’s choice.

**Can the engineer devise a comparison (§§4.3, 4.5)?** The work owner gives the engineer the next batch of proposed changes to the records, with no indication of which proposals merit a check. The engineer picks out a proposal to keep only the time a supplier signed a report. In all the earlier files, signature and receipt fell on the same side of the cutoff. The engineer reads the terms. A report must reach the receiving office before the cutoff. Could it be signed in time and still arrive late?

The engineer finds that dispatch can wait for the next collection. If the two permitted collections could deliver on opposite sides of the cutoff for the same signature time, that time alone cannot settle timeliness. Where the timetable and transit limits establish both possibilities, the comparison already rules out relying on the signature. The engineer also wants to establish when reports actually arrive. The engineer proposes two separate rehearsals, each with one report signed at the same time before the cutoff. Only the choice of collection changes. In the authorised trials the earlier collection delivers before the cutoff and the later one after it. The office records actual arrival on the clock used for the cutoff. The signature alone gives the same answer in both trials. The office needs different answers. The engineer recommends keeping evidence of whether the office received the report before the cutoff. That decision alone needs no exact arrival time. Had the office filled the receipt field by copying the signature time, retaining that field would have preserved the mistake.

The earlier session on C6 and C7 had already suggested comparing evidence with the terms of acceptance. To credit the engineer with adapting that idea, look at the work before anyone explained the delay. Did the engineer pick out the proposal, identify the two events, discover how to separate them and propose the comparison? If the mentor had singled out this proposal for a timing check, the exercise would already have told the engineer where to look. If the mentor’s earlier message already proposed delaying dispatch, the engineer may still have discovered how to observe actual receipt. If the mentor also supplied that observation, look at what the engineer inferred from it. A decision about changing the records still rests with the authorised party.

Return to the joint test proposed for C7. Suppose the laboratory later withdraws the required window. The account shows which tests and acceptance claims depend on it, so the engineering and allocation owners can reconsider the test, schedule or proposed release.

Now remove the manager's four-hour practice allocation. The earlier observations and mentor preparation remain useful within their scope, but the next workplace learning episode lacks its conditions. Reallocate work, obtain a feasible later opportunity or retain only independent practice that remains worthwhile. If time remains available but the mentor cannot diagnose the task, obtain a capable provider or develop the mentor’s capability.

**Who can arrange another attempt (§4.6)?** Suppose the engineer can now assess a mismatch. The mentor still chose the first package, and the manager secured the practice time. To look for a teaching opportunity, trace incoming packages to checks still to be made. Look for a possible mismatch the colleague could detect from the available sources without being told where to look. If the manager declines to release that colleague, could the engineer obtain a different interval with service coverage? A package chosen by the mentor may still help the engineer learn to give feedback. It leaves the engineer's own search for a teaching opportunity untested. Now suppose the engineer finds an unfinished package and arranges cover with both teams. The backup reviewer can still choose the relevant test, but the shared display would give the choice away. Can the engineer arrange the private preparation from §4.2 before assigning the package? Trace which arrangements the engineer can secure in time and what the display would reveal. To credit the engineer with arranging the work in practice, use the available evidence of who did so and what the colleague could see. If the question concerns what the engineer can arrange now and existing evidence falls short, a further observation may help. For the earlier occasion, use evidence from that work or leave the attribution open.

The constructed result is an arrangement that permits the needed help to reach work, followed by observations at their stated scope. A general capability, an appointment and an effect attributable to mentoring each need evidence specific to that claim.

#### OCE.18:5.2 - A receiving role across organizational boundaries

In this constructed variation, the same engineer wants to move to a partner's evidence-integration role. The current manager can release four weekly hours but cannot promise the partner's work, source access or appointment. The partner's work owner supplies a representative non-sensitive task and defines the contribution sought. A qualified learning practitioner can use that task to refine preparation, but protected production sources require a separate permitted arrangement.

The person, both work owners and the learning provider compare a permitted simulation with a supervised partner assignment. The simulation can develop the missing operation but does not by itself establish performance under the partner's actual constraints. The partner can provide a supervised assignment only next month. They retain useful preparation now and keep the work transition prospective. If the timing defeats the person's purpose, they reconsider the direction or another receiving opportunity rather than inventing an appointment.

A qualified AI can now help construct varied practice and diagnose the bounded error. They replace those formerly human contributions only after establishing the capability and permitted task access. The remaining supervised assignment and appointment conditions do not disappear. If the person's own integration judgement is the target, an agent completing the package alone supplies a different result. The changed arrangement is compared for its actual preparation, supervision and access burden.

### OCE.18:6 - Bias-Annotation

The account can overvalue formal courses, the current manager's knowledge or an organization's immediate demand. Establish the person’s aims, the receiving opportunity, qualified help, resources and powers from the sources that can supply them. A useful no-transition outcome can preserve learning while leaving the appointment prospective.

### OCE.18:7 - Conformance Checklist

- The person, intended receiving work, current obligations and sought capability or supplied result are distinguished.
- A prospective job remains a demand hypothesis where its relevant conditions are undecided.
- Where the transition needs help, identify the contribution and establish its availability and the provider’s capability, or report the remaining gap.
- For a feasible practice or receiving opportunity, establish the required time, means and conditions alongside current work, including accepted displacement where needed. An unavailable condition keeps the dependent opportunity prospective.
- Where delivery and an independent attempt are both promised, the plan covers late or missing work with preparation possible on the information then available. Check what the learner could infer before the choice.
- Learning observations, work judgement and appointment decisions have their actual purposes and powers.
- A sufficient existing arrangement can end the construction without an added course or mentor.
- A changed condition reopens its affected reliance while preserving valid earlier results.
- A claim that development continued is supported by what occurred in the stated interval. If the task is to continue development, identify the next undertaking and the conditions that make it possible.

### OCE.18:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Why it leaves the work unresolved | Correction |
| --- | --- | --- |
| Send the problem to HR | Shared personnel services may control neither actual work nor domain instruction. | Obtain the work owner's, learning provider's and personnel-service contributions that are needed. |
| Add practice to a full week | The plan counts time already committed to other recipients. | Establish an accepted displacement or another feasible opportunity. |
| Appoint through a capability profile | Evidence of capability does not supply an effective assignment decision. | Obtain the decision under the actual powers and receiving conditions. |
| Treat absent use as low motivation | Access, capacity, provider help or the receiving task can be missing. | Locate the consequential unmet condition before selecting its remedy. |
| Replace the learner with AI and claim learning | The immediate output can improve without the person's capability changing. | Establish which judgements the person made and what the assistant supplied. To claim a gain, compare what that person could do before and after, allowing for differences in the task and help (§4.5). |
| Turn a local transition into the whole of development | One changed assignment or mastered Method does not supply continuation. | Return the larger development question to C.40.OD when it is the actual purpose. |

### OCE.18:9 - Consequences

The learning and work plans constrain each other early enough to expose a missing receiving opportunity or incompatible allocation. Adequate existing provision can be retained. The arrangement can also cost more than current competent delivery because it intentionally develops another performer. Its value depends on that further result and its actual use, not on having arranged training.



### OCE.18:10 - Rationale

The same career or role transition crosses learning, work design and organizational powers. The intended receiving task connects the preparation, opportunity and decision, each under its own responsibility. Qualified instruction can be sufficient for learning while organizational provision still blocks its use. A usable workplace opportunity can exist while the needed capability remains unsupported. Those different failures need different repairs.

This Method constructs the organizational arrangement for the transition. Leadership supplies general joint-action Methods; HCD supplies the learning Methods.

### OCE.18:11 - SoTA-Echoing

The practice question is how to connect capability preparation with a real organizational work transition. **Adapt** task-specific development with qualified help, workplace opportunity and support. An appropriate course can be sufficient when the other needed conditions already exist; when they are missing, obtain them as part of the arrangement. For delivery alone, check whether a competent provider has the access, time and authority to supply it.

R10, *Systems Management*, 3:6 and 11:2, contributes the problems of mentoring without control over assignments, conflicting HR and line-management contributions, and administrative course selection. The receiving task determines which contributions the personnel service, work owner and learning provider need to supply.

The [2024 LOCI trial](https://doi.org/10.1016/j.josat.2024.209437) studies a combined clinical-services intervention with leadership feedback, training, continued coaching and support from higher organizational levels. It supports examining the whole support arrangement as an intervention choice; it does not establish a causal effect for the engineer's career transition. A qualified programme combining the needed contributions remains an alternative to assembling them separately.

**Which part must the learner supply?** A qualified colleague can deliver and demonstrate the entire operation. Choose that arrangement for timely delivery and instruction if it suffices. To assess independent choice as well, adapt [C.27.RTA §4.4.1](https://fpf.tools/C.27.RTA:4.4.1) for the remaining time and [D.7 §4.4](https://fpf.tools/D.7:4.4) for what the learner can distinguish. Section 4.2 derives the common preparation and visible signs needed under the stated conditions. Reserving private access and cover can displace other work. If assessment can wait and the extra cost is unwarranted, keep the supported delivery and arrange another opportunity. If both are due now, take any conflict to those who can change the commitments (§4.2). Workplace transfer studies alone cannot settle that scheduling choice.

[Making soft skills stick](https://www.tandfonline.com/doi/full/10.1080/1359432X.2024.2376909), 2024, examines conditions for later work use; the [reverse training transfer study](https://doi.org/10.1016/j.ssci.2025.106920), 2025, examines feedback from workplace experience to training. Their scoping-review and exploratory maritime-case grounds guide this conditional construction, not a universal effect estimate. Adapt their workplace-support and return contributions through HCD and §§4.3–4.6. Reopen the arrangement when the receiving task, support or evidence for transfer changes.



### OCE.18:12 - Relations

HCD.1 supplies capability demand; HCD.3 tests the proposed human limitation; HCD.4 supplies the supported capability profile; HCD.7 supplies provider, access, tools and AI support, with HCD.8 when that provider needs development. HCD's actual learning, assessment and transfer Methods remain the source of those contributions.

OCE.3–OCE.6 supply organizational design and enabling relations; OCE.9 realizes the bounded organizational contribution; OCE.10 investigates obstacles in work; OCE.11 reconciles the transition with continuing service. OCE.17 governs development of organization-change engineering practice itself. Leadership's LDR.1, LDR.2 and LDR.4 supply leadership contributions, negotiation and proposal preparation through first useful work. FPF B.5.SD supplies substantive discussion. An adequate direct contribution may finish the local question.

Core's C.40.DC supplies direction, Decision Design's PSDA.19 supplies the boundaries of an engagement advising on development direction, and C.40.OD supplies the connected undertaking when the subject must continue beyond this transition. C.36 governs cultural-continuation claims; C.28 governs causal claims. Establish each required authorization and professional judgement from the source competent to supply it.

### OCE.18:End

# Part IV - Observe Consequences and Revise the Organization

## OCE.13 - Observe and Compare Organization-Change Consequences

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a qualified comparison of organization-change consequences. It states what the evidence supports about each affected group and preserves conflicting results, uncertainty and missing evidence. Where further observation or a decision is needed, it identifies the question that remains.

### OCE.13:1 - Problem frame

**Use this when** you need to establish what changed in the organization, for whom and under which conditions. A release handoff can become faster while field-service replies take longer and participants report unplanned checking. A report can return those results at their supported scope. For a decision about the change, identify which findings bear on retaining, repairing or stopping the arrangement.

Begin with the question the recipient needs answered and when the answer will be used. Identify the organization arrangement, contribution or protection, affected people or other Systems, and the period in question. Inspect existing observations before commissioning more measurement.

This Method compares operating, contribution, coordination, human-condition, customer and surrounding-System consequences relevant to the requested finding or decision. A causal explanation needs grounds for attribution. A revision or intervention requires its own decision and authority.

A descriptive comparison can be useful: fewer late evidence returns alongside more late service follow-ups. Its conditions and limits travel with it. Where evidence is missing, a feasible observation plan can be the useful next result.

**Use the direct owner instead** when an already understood local defect has a sufficient correction under OCE.9–OCE.11 and LDR.1 or the receiving operation. A binding authority or protection condition can also require a direct response without a general evaluation. Use suitable measurement or evaluation results and obtain a missing specialist contribution when its competence is needed.

### OCE.13:2 - Problem

Local improvement is easily mistaken for an overall result. A shorter handoff can transfer work to another role, defer an exception, exclude difficult cases or depend on extra support. Favorable implementation outcomes, such as attendance or adoption, can coexist with poor customer or worker consequences.

Observations can also cease to be comparable. Demand, staffing, eligibility, the work configuration or the measurement procedure changes, but a before/after chart hides the difference. Missing observations are treated as zero problems; plausible explanations become asserted causes.

The practitioner needs to assemble the consequences relevant to the requested finding or decision, qualify what each observation supports and return a comparison that preserves both gains and losses.

### OCE.13:3 - Forces

| Force | Tension |
| --- | --- |
| Decision timing | An answer is needed while change is still possible, but some consequences emerge only later. |
| Comparability | A shared basis permits useful contrast, while the work, population and measurement can change. |
| Breadth and effort | Relevant transferred burdens must be found, while observing every possible consequence would stop useful work. |
| Attribution | A decision may need a causal claim, while descriptive evidence is often the available and sufficient first result. |
| Affected participants | People can expose hidden consequences, while evidence use must respect privacy, protection and the cost of contributing it. |

### OCE.13:4 - Solution

*What must the recipient be able to conclude or decide? → Who gained, who bore the work and whom did the observations miss? → What can we still compare if the rules changed? → Which additional observation could matter in time? → What remains open?*

Select the consequences from the receiving question. Use applicable observations or obtain those still needed, compare them on a common basis and return the supported findings, including any conflicts or limits. If a decision is due, identify which findings bear on it.

Recognition needs only a consequential unanswered question. Assurance depends on how the comparison will be used. An ordinary count under an agreed procedure can support a bounded descriptive claim. A patient-effect estimate, a causal claim, a general reliability claim or an assertion about a whole population requires the corresponding professional method and evidence.

#### OCE.13:4.1 - Start with the receiving question

Identify the arrangement or change, the organization it concerns, the contribution, current commitments and protected conditions. Use any request to establish the question and period to cover. A participant’s account can also reveal a consequence worth examining. Trace when the change could first affect that work and how long the effect might take to appear. Check which comparisons the agreed purpose, period and counting rules support (§4.2). If plausible readings of the request would change what must be established and the commission leaves the choice open, clarify it with the intended user. For a decision, establish which findings could justify retention, repair, stopping or further inquiry and when that choice is still possible.

For a historical comparison, establish what the observations support in the period concerned. For a decision to continue, identify what would have to remain true now. Which commitments could draw on the same people or means at the same time? Check their current allocation when the answer could change that decision (§5.1).

Use the available accounts of affected participants to identify omitted consequences. Use relevant work records to establish otherwise omitted effort where they cover it. Seek a participant’s account for their experience or for a consequential detail about the burden that available evidence cannot supply. Follow the contribution outward and the work backward: who receives the result, who supplies it, who handles failures, whose work is displaced and which surrounding System could bear a material consequence? Participant accounts can reveal a question without yet settling its answer.

Bound the inquiry by the requested use. If an existing evaluation already answers the consequence question, check its scope, period, affected parties and explanatory limits, then return it. If the commission also calls for fresh observations, establish which are still due. A binding service or authority condition can also settle a question about permitted action. Choose an optional extension only when its attainable result matters to the requested conclusion or decision and warrants its burden.

For a consequential gap, compare using the current supported answer with extending it or obtaining another qualified result. Keep the subject, period, required protection and time available for use fixed. State what each course would let the recipient conclude or decide, what would remain uncertain and whether a deferral is permitted. A further inquiry can be worth its work even if it strengthens the grounds for the same choice.

Compare the complete work required to reach and use each return. Include common work still required for collection, interpretation and any decision in both alternatives. Reuse completed collection and analysis as their shared basis, without charging that work again as a future cost. For the difference, include access and provider preparation, participants' contributions, collection and checking, reconciliation of disagreements, coordination, communication, and the support or rework needed to use the result. Count displaced commitments and continued support while waiting. Distinguish total effort, who bears it and elapsed time: a short analyst task can still require scarce participant time or miss the decision. Use available estimates or a bounded qualitative comparison; leave unknown costs visible. Agree any additional burden and delay with those who allocate and perform the work. Choose the extension only for its stated gain at that accepted cost; otherwise return the sufficient result or the narrower supported answer and its unresolved question.

#### OCE.13:4.2 - Make the consequence questions observable

Look across operating results, contribution crossings, coordination, human conditions, customers and relevant surrounding Systems. Use these areas to find a missed consequence. Select the measures and questions that can establish or qualify the answer the recipient needs.

For a transfer, compare what each party can still do, as well as the products delivered. Start from the requests, drafts or jobs available **before** selection. For a suspected loss, show how the participant could have exercised the choice in time under the earlier arrangement. With the changed terms and means, where would that route fail? Could another route still serve the same purpose and leave the choice to that participant? To establish loss, show what every such route would lack or what prevents each of them. For an actual exception, identify who noticed it, who supplied the grounds and whether it was corrected in time. Where the division of work matters, establish who made the correction and with whose help. A count of accepted packages can miss both an omitted check and an alternative nobody could bring to discussion. Use [OCE.7 §4.0](https://fpf.tools/OCE.7:4.0) for the choices available to designers and [OCE.9 §4.4](https://fpf.tools/OCE.9:4.4) for exercised interventions. An available option, an attempt and its effect each need their own evidence.

For each selected comparison, make the following recoverable in ordinary language or an existing measurement account:

- the exact subject and eligible episodes, including which people, recipients, failures or diverted cases are excluded;
- the arrangement, exposure and other conditions under which each observation applies;
- the observation period, relevant delay and baseline or other comparator;
- the characteristic, unit or category and the measurement or collection Method;
- missing observations, uncertainty and the basis on which the readings can be compared;
- the interpretation the recipient needs and any claim the evidence leaves open.

Apply one rule to both sets of observations, including the treatment of unfinished work. If a change of rule prevents direct comparison, can the underlying observations supply the answer under a common rule? Otherwise use any known relation between the rules. A bound may settle a threshold or the direction of change even when the exact difference remains unknown (§5.3).

For the same eligible occasions, would every case counted under the old rule also count under the new one? If so, the old count is a lower bound on the revised count. Reverse the implication for an upper bound. To compare proportions, establish the eligible total in each period and divide the bounds by the corresponding positive total. If eligibility itself changes, recover the possible counts and totals together.

To recover these possibilities, start with the work that could qualify in either account. For each episode ask whether it belongs in the comparison and, if it does, which outcomes fit the evidence. Look for traces left before selection or elsewhere, such as requests sent by customers. Match them to the recorded work and check what each source covers. If some cases can escape both, use any known limit on how many could have arisen. Use the same uncertain fact consistently wherever it matters, including across periods. For each possible account tally eligible episodes and outcomes together. A zero eligible count leaves the proportion undefined. If even the size of the population is unbounded by the evidence, say which narrower population or one-sided conclusion the records support.

First check that the evidence admits at least one consistent account and the measure is defined in every account in scope. Otherwise report the conflict or limit the comparison to the conditions under which it is defined. On the common basis, an increase follows if the later lower bound exceeds the earlier upper bound. Equality of these two bounds rules out a decrease. Reverse the comparison for a decrease. If the bounds leave the answer open, which pairs of values can actually occur together? For a finite set of possibilities, keep the pairs consistent with all the observations and constraints. A direction is established exactly when at least one pair remains and every remaining pair gives that direction. If no pair fits, check the conflicting grounds. If the remaining pairs give different answers, group them by the answers they support. Could any timely observation distinguish the groups? Apply §4.1 before extending the inquiry.

Use C.16 for the exact measurement question, including the applicable model, calibration, scale and uncertainty. Reuse a qualified measurement procedure instead of inventing a new one to suit the desired conclusion. A survey response about burden, an observed missed deadline and an inferred workload mechanism remain unlike results.

Preserve subgroup and reach differences that could qualify the reported contrast or change a decision based on it. An average among completed cases may say nothing about those diverted, abandoned or never admitted. Do not enlarge the observed population merely because the decision concerns the whole organization.

#### OCE.13:4.3 - Obtain and qualify the observations

Inspect current records and existing results first. Reuse one only if its subject, arrangement, period, measurement and intended use fit this question. A current file can contain an old observation, and a recent observation can concern another configuration.

Where permitted and within competence, collect ordinary work observations through the applicable procedure. Bind a reading to its actual episode and source. For a reported experience, preserve who or what population the report represents, how it was obtained and the limits of its use without unnecessarily exposing identities.

Use an applicable professional result where one is available. For a material gap requiring outside competence, request the specific missing contribution. It may be a valid denominator, a clinical interpretation, a customer observation, a worker-protection constraint, an estimate under a tested measurement model or causal support. Name the receiving question and the required scope; a request for “more evidence” alone gives the provider little to act on.

Triangulate a consequential self-report with appropriate other evidence when this can distinguish live explanations. Two sources can share the same omission or incentive. For independent corroboration, trace how each source obtained its information and chose the cases. A second report copied from the first cannot detect the first reporter’s error. Look for an observation that could reveal that error and check for common sources of error in both accounts.

Keep observation, report and interpretation separate. Follow a report back to its source and the event that could produce the entry. If someone reported on behalf of a unit, what did they observe themselves and what did others supply? Check whether the recorded event could occur without the event you need to establish. Look for evidence produced by that second event (OCE.18 §5.1). Identify whose experience the report covers and what assumptions the explanation still needs. Identify the particular conclusion for which the missing or conflicting evidence matters. Retain the other findings (§5.1).

#### OCE.13:4.4 - Compare consequences under their supported basis

Put the qualified values beside their common basis and important differences. State what improved, worsened, remained unchanged or cannot be compared, and who receives each consequence. Keep losses visible even when the intended contribution improves.

Test the explanations that could alter interpretation: demand and case mix, staffing, seasonal conditions, other concurrent changes, selection into the observed set, delayed effects and changes to the measurement procedure. Seek a distinguishing result where it can improve the warranted interpretation or decision enough to justify the inquiry.

A before/after contrast usually leaves these alternatives open. Report that contrast as such. Do not subtract unrelated scales into a net-success score or silently let a local efficiency gain compensate for a protected condition. A lawful trade-off, if needed, is a decision for the appropriate owner, not an operation performed by the observer's spreadsheet.

If the receiving claim needs “caused by”, identify the exact causal-use question and obtain the applicable C.28 support and domain evaluation result. Different questions may call for different designs. Neither an appealing mechanism story nor the existence of a comparison group automatically supplies identification, validity or transfer to another organization.

A stronger causal study is not a universal prerequisite for a bounded response. A current assignment conflict or qualified protection result may support a specific authorized repair while the overall effect remains uncertain. Conversely, a favorable descriptive trend cannot authorize an action whose required conditions do not hold.

#### OCE.13:4.5 - Return the comparison and the next question

Give the recipient the supported contrasts, their subjects and periods, conflicting benefits and burdens, and the uncertainty or explanations that still matter. Preserve the source and applicability of each observation. Where a decision is required, identify which findings support or limit it and any remaining question that could affect it.

When a comparison shows a gain for one recipient and a loss for another, return both findings together. Which task, allocation or decision could still be changed in time? If the earlier observations no longer describe it, establish what remains true before recommending a change (§5.1).

Use OCE.14 when that result challenges an organization relation and a revision is the next question. Use OCE.10 for a supported participation or target-culture question, OCE.11 for a service/change conflict, or the direct measurement, safety, customer or other owner for its missing result. Give OCE.15 or OCE.17 feedback only when a reusable Method or practice-continuation question actually arises.

If the next useful output is an observation plan, name the question, procedure, permitted source, responsible provider, timing and conditions. Do not describe its proposed readings as obtained. If access fails or the result will arrive too late for its intended use, reconsider the addition with the recipient. Depending on the use, a timely narrower return, a permitted delay or a separately authorized protective response may now be preferable. Keep already supported contrasts, and commission a later observation only for a later use that still warrants its work.

The recipient can report an observed gain and a displaced loss together, identify the limits of a causal claim and, where a response is needed, distinguish what to retain from what still needs investigation.

### OCE.13:5 - Archetypal Grounding

#### OCE.13:5.1 - PumpWorks gains and transferred burden

In this constructed extension of the PumpWorks example, the following observations are stipulated. A separately authorized limited hybrid arrangement is in use for the weekly evidenced release family.

The receiving decision is whether the current release-support assignment should continue. The example supplies permitted records and a locally qualified counting procedure. It defines an eligible evidence crossing and service follow-up, the agreed information deadline and how open cases are handled. The same definitions apply in two declared eight-week windows. Here a return is late if the deadline passes without the requested evidence. Include requests due within the window even if the evidence has still not arrived at the close. Use the corresponding rule for service replies (§4.2).

| Observation under the supplied procedure | Before | After | Supported descriptive contrast |
| --- | --- | --- | --- |
| Eligible evidence returns that missed their agreed window | 8 of 40: 20% | 3 of 40: 7.5% | The observed late proportion is lower by 12.5 percentage points. |
| Eligible field-service follow-ups that missed their agreed information window | 2 of 20: 10% | 6 of 20: 30% | The observed late proportion is higher by 20 percentage points. |
| Protected reports of unplanned cross-checking after formal hours | The supplied material does not give a comparable earlier report set. | Some interviewed participants describe additional checking. | This is a bounded report, not a measured population change or causal result. |

Staffing, incident mix and product mix may differ. The equal denominators do not make the before and after cases a controlled experiment or identical population. Six service replies missed their deadlines in the second window. The interviews describe work after hours. To attribute an overload to the new assignment we would still need to establish what happened to that workload and why (§§4.3–4).

The observed late-return proportion falls by 12.5 percentage points, and the late service-follow-up proportion rises by 20 points. Retain both contrasts and the scope of the interview reports. If the request asks only what changed during those windows, this is the answer. Attribution to the hybrid arrangement or a claim about customer benefit would need other evidence.

**What should the owner hear before deciding (§4.5)?**

> In the declared release family and observation windows, late evidence returns decreased while late service follow-ups increased. The counting rules are aligned. Staffing and case mix may differ between the two periods, so the comparison leaves the hybrid arrangement’s causal contribution open. If the release-support assignment is now under review, check whether it occupies the interval needed for service returns.

A competent evaluation team can already supply these contrasts, participant accounts and limits. Producing them includes permitted record extraction, checking the counting procedure, participant consultation, interpretation with qualified providers, reconciliation and a usable return. Check the arrangement, intervals and intended use against the question. Consult the relevant participants where their knowledge or commitment is still needed. If the result also contains a qualified current assignment account that answers the overlap question, return it directly. Obtain the service owner's coverage and substitution conditions only where the receiving revision needs them. This is a sufficient evaluation result, not a reason for another observation cycle.

Now suppose the assignments changed after the observed windows. The historical contrasts remain supported, but the evaluator cannot yet say whether the current release-support and service commitments occupy incompatible intervals for the same holder. The organization owner needs a warranted basis by Friday for choosing the support arrangement for the next two weekly releases. For this choice, the direct owners separately supply a permitted temporary manual arrangement through the next scheduled review, with its staffing, service protection and recovery conditions. These are case inputs, not consequences inferred from the table.

Both continuations use the completed evaluation, its currentness check, the owner's Friday decision and the work of implementing, communicating and checking whichever disposition is authorized. Temporary support through Friday is common work. Compare what differs:

| Continuation for the Friday decision | Additional work and timing | Useful return and accepted limitation |
| --- | --- | --- |
| Use the competent current evaluation and defer the unresolved assignment decision to the scheduled review. | No new collection now. The holders and service owner arrange and perform temporary manual support for the two releases; the evaluator carries the exact gap into the existing review. Its later inquiry and participants' preparation still cost work. | The owner can choose the supplied temporary arrangement without attributing either contrast to the hybrid. The current assignment question stays open, and the hybrid-dependent contribution is deferred. |
| Extend that evaluation with a current assignment-and-work check before Friday. | The record custodian checks permitted access and extracts the relevant assignment and episode records; the affected holder and release/service leads explain actual intervals and exceptions; the evaluator reconciles them and returns a bounded conclusion by Thursday. The service owner checks what that conclusion means for coverage. Their added preparation, coordination, correction and return occupy time otherwise allocated to a non-urgent cross-team documentation review. Any resulting reassignment, substitute and follow-up remain work to be provided, not a saving credited in advance. | A confirmed conflict opens the specific OCE.14 revision question; a supported absence of that conflict removes this particular ground for repair. An inconclusive return leaves the temporary option available under its supplied conditions. No outcome identifies the hybrid's overall causal effect. |

In this case these participants and providers can complete the check and return by Thursday; they and those responsible for their allocation accept postponing the documentation review. The organization owner chooses the extension because a timely answer can settle this ground for repairing the assignment before Friday, when a supported revision can still be considered for the next releases. The funded check makes an earlier choice possible. A permitted revision and its effect on the hybrid contribution still depend on the conditions and decisions that follow. The temporary arrangement's work remains in the comparison; the burden of any eventual repair must be accepted separately. If the current evaluation already answered the assignment question, or the earlier choice did not matter enough to those bearing the additional work, the extension would not be selected.

Suppose the qualified check then confirms incompatible commitments. OCE.14 receives that result alongside the two descriptive contrasts, the report's limited reach and the live staffing/mix explanations. Its owner still needs current coverage, substitution and authority before changing the relation. The inquiry has supplied no such permission.

Change one condition: the custodian can release the needed records only after Friday, and no timely qualified substitute result is available. The proposed extension cannot support this Friday choice. The owner uses the already permitted temporary arrangement, with its actual burden and deferred hybrid contribution, and reconsiders the observation for the later review. If that temporary arrangement is also unavailable, return the unsupported continuation to the direct owner rather than inventing cover. Neither delay erases the two historical contrasts or turns them into an answer about the changed assignments.

#### OCE.13:5.2 - Hospital waiting time and missing severe cases

A public hospital reports shorter emergency-department waiting times after a flow change. The supplied observation covers admitted cases, while more severe cases are diverted and some have no comparable follow-up in the available material.

Report the waiting time for the admitted cases covered by the observations. The changed population and missing follow-up for diverted cases limit any claim about all arrivals. If the request concerns patient benefit or diversion, identify the missing eligibility, observation or clinical interpretation and seek a qualified contribution where it could resolve the question. Use §4.2 to recover who could be missing from each period before comparing results for all arrivals.

An authorized clinical decision-maker may separately require a protective pause. OCE.13 preserves that result and its basis; OCE.14 can carry only the actual authorized organization scope. Neither pattern supplies treatment advice or creates clinical, statutory or worker-protection authority.

#### OCE.13:5.3 - A changed counting rule

A service team compares two late-reply proportions after changing the rule from elapsed hours to working hours between periods. Use one justified rule for both periods. Recalculate from the retained records where needed and possible. What can the definitions settle without reconstructing every case? With the same start, endpoint and hour threshold, working time is at most elapsed time. For a fixed set of eligible replies within each period, a breach in working time is therefore also a breach in elapsed time. The former elapsed-time count then bounds the former working-time count from above. A new working-time proportion above the old elapsed-time proportion establishes an increase on the working-time criterion. A lower reported proportion can still leave the direction open. State the warranted result and the uncertainty that matters to the decision.

Suppose both periods had 20 eligible replies. Four were late by elapsed time in the first period and three by working time in the second. If all four first-period breaches were also late in working time, the late count fell. If only two were, it rose. Assume either pattern is compatible with the records. Must we recover all four durations? Evidence that two of the four met the working-time deadline would already establish an increase. The other sixteen cannot have missed it (§4.2).

Now change the assumption about coverage. The later record lists twenty completed replies. An independent check establishes that the requests due that month were exactly those twenty and two more. Use the same eligibility rule in both periods. Did the apparent fall survive? If both additional requests had missed their working-time deadlines, the later proportion is 5 out of 22. Even the earlier upper limit of 4 out of 20 is lower. If the two additional requests were eligible but their timing is unknown, the later count could range from 3 to 5, absent further constraints. Use the tightest earlier bound available. If at most two of the original twenty were late in working time, even 3 out of 22 establishes an increase. Check the missing outcomes if they could still settle the direction, or narrow the conclusion. Do not count a single unrecorded reply twice because it is missing from two reports.

Resolving the difference between the counting rules can finish the comparison without an organization-revision decision.

### OCE.13:6 - Bias-Annotation

Available metrics favor visible, easily counted work; ask which recipient or burden is missing. Survivor and selection bias can make the observed population easier after the change; preserve exclusions and changed eligibility. Sponsor preference can reward a favorable story; show the relevant competing explanation and who bears the loss.

Participant evidence can expose what records omit, but contributors may face unequal risks or incentives. Keep lawful evidence use, protection and the limits of each report part of the result.

### OCE.13:7 - Conformance Checklist

- [ ] The receiving question, affected organization, arrangement, period and intended use are clear. For a decision, identify the findings that can affect it or its grounds.
- [ ] The chosen consequences follow the contribution and affected parties rather than a compulsory metric panel.
- [ ] Use a sufficient evaluation and account for any fresh observation still due. An optional extension has a useful attainable conclusion, a known time for its use and an accepted burden, including the additional and common work.
- [ ] Subjects, eligible episodes, windows, conditions, measurement procedures and comparison basis are recoverable.
- [ ] A comparison using incomplete records or changed rules retains feasible counts and denominators together. The conclusion holds across the remaining accounts, with any undefined comparison identified.
- [ ] Reports, observations, interpretations, uncertainty and missing evidence retain their different meanings.
- [ ] Relevant gains, losses, transferred burdens and subgroup differences remain visible.
- [ ] Live rival explanations are addressed to the degree needed by the receiving use; causal claims have separately qualified support.
- [ ] The account identifies the professional judgements used, the rules governing use of the observations and protection of participants, and who can make any further decisions needed.
- [ ] The return supplies a usable comparison or a clearly identified plan/gap, its limits and any further decision or observation question required by the receiving work.

### OCE.13:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Better move |
| --- | --- |
| “The dashboard is green, so the change succeeded.” | Recover the question, omitted consequences and who bears the costs. |
| “Before is worse than after, so the intervention caused improvement.” | Report the qualified contrast and obtain causal support only for the causal use actually needed. |
| “The averages improved for everyone.” | Inspect population reach, exclusions and subgroup differences relevant to the claim or decision. |
| “No record means no adverse consequence.” | Keep missing observation separate from a measured zero. |
| “One missing measure invalidates everything.” | Preserve independent results. For an affected comparison, see what the remaining evidence or a bound can still settle (§4.2). Return the precise uncertainty that remains. |
| “More data will solve the authority gap.” | Return the authority question to its owner; an observation result does not authorize the action. |

### OCE.13:9 - Consequences

A supported comparison can answer a reporting question or inform a specific decision while keeping displaced work and explanatory limits visible. Return a valid local contrast even when a wider conclusion still needs evidence. Identify the missing observation where it would matter to the requested use.

The cost includes participants and providers as well as analysis: comparability, access, interpretation, reconciliation, return, displaced work and continued support while waiting. An existing competent result can avoid a new inquiry. An extension may justify its greater effort by supporting an earlier or better-founded decision, as in PumpWorks, or a conclusion the present evidence cannot support. A late or inaccessible result can make a narrower return, permitted deferral or separately authorized precaution the better continuation.

### OCE.13:10 - Rationale

Organization change alters relations through which contributions are obtained and burdens distributed. Observing only the intended local result can miss the reason a revision is needed. The receiving question identifies the observation that would matter. Its attainable use and complete burden determine whether further work is worthwhile. Use a competent evaluation that already supplies the answer.

A qualified comparison preserves the meaning of each value and the conditions under which it was obtained. The recipient can distinguish a real conflict, a measurement problem and an unresolved causal question, instead of treating every disappointing observation as proof that the whole arrangement failed.

### OCE.13:11 - SoTA-Echoing

Determine whether the existing evidence answers the organization’s consequence question and which further evaluation, if any, is worth its work. Use proportionate evaluation that connects its question, evidence and return to the intended claim or decision. Sections 4.1 and 5.1 show how a sufficiently applicable earlier evaluation can close the inquiry.

**Adapt** the [updated MRC framework (Skivington et al., 2021)](https://doi.org/10.1136/bmj.n2061): questions about intervention/context relations, stakeholders and consequential uncertainty become questions about organization contributions and displaced burden in 4.1–4.2. It is a health-intervention research contribution, not evidence that this OCE Method produces a particular effect.

The [Magenta Book (HM Treasury, May 2026)](https://www.gov.uk/government/publications/the-magenta-book/magenta-book-central-government-guidance-on-evaluation-html), especially §§2.2.2, 3.1–3.2 and 4.2, supplies the strong evaluation line: purpose and use, feasible timing, participant burden and explicit methodological trade-offs. Sections 4.1/4.3/4.5 adapt it to the receiving organization question. Use applicable measurements and professional interpretations. Where an action requires an organizational decision, establish the responsible authority.

**When eligibility or definitions change**, a fresh classification of the original episodes under one agreed rule can give the exact comparison. Choose it when the records permit and the decision needs it. Sections 4.2 and 5.3 derive what less information can settle by implication and by testing the accounts consistent with both periods. This can avoid recovering every timestamp. Reconstructing all possible accounts can itself cost more than resolving a disputed record. Use the simpler sufficient argument and retain the limits on attribution.

The constructed PumpWorks comparison specializes this evaluation line for an organization decision. The owners separately supply a permitted temporary arrangement. A timely current-assignment check costs additional participant/provider work and displaces a documentation review, but can change which specific relation the owner considers repairing before the next releases. That accepted trade-off, including continuing support and the uncredited cost of any later repair, justifies the addition in the stated case. A sufficient current assignment result removes the need for it; late access removes its Friday payoff. Sections 4.1/4.5 and 5.1 make the choice depend on the available evidence, burden and time left to use the result.

Check whether the existing indicators omit a material burden. Obtain stronger causal evidence where the receiving claim requires it. Reopen the comparison when the decision window, available answer, population, procedure, arrangement, provider access, burden or a serious evaluation alternative changes.

### OCE.13:12 - Relations

[FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) supplies measurement and comparability distinctions. [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) governs claim-bound provenance and gaps. [FPF C.28](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28---causaluse-cal-causal-use-questions-identification-and-realizability) governs the support needed for a particular causal use. The applicable domain professional still supplies the measurement, interpretation or causal result.

Use OCE.1 and OCE.2 to recover the organization and actual work from the current arrangement when those facts are not already known. OCE.9–OCE.11 and LDR.1 keep the observations and corrections needed for their own bounded Methods; they need not wait for a wider OCE.13 comparison.

OCE.14 receives qualified results when an organization relation may need revision. OCE.10 receives a participation or target-culture question; OCE.11 a service/change conflict. OCE.15 and OCE.17 receive feedback only when it changes a reusable Method or the continuation of OCE practice.

Strategy, Operations, human development and clinical, safety, labor, legal, privacy, financial, ecological or customer-domain owners retain their decisions and professional results. Identify the specific professional result or decision still needed for the receiving use.

### OCE.13:End

## OCE.14 - Decide Whether and How to Revise the Organization from Qualified Results

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a decision to retain, repair, replace, reverse or stop an identified organization relation, or to investigate it. State the authorized scope, accepted losses and remaining work. A practitioner preparing advice can return a proposal, and an unresolved question can identify the authority or condition still needed.

### OCE.14:1 - Problem frame

**Use this when** a qualified result challenges an organization relation or condition that was previously selected or put into use. Evidence returns improve while release support occupies a service interval already promised to customers. The next question is whether to retain or change the relation, who may decide and what useful contribution must be preserved.

Start from the challenged relation and the result that challenges it. Recover what obtains now, what was only proposed, and the current authority for a change. Use a sufficient current revision decision or comparison; form materially different bounded alternatives only for the question still open.

Continuing organization development is the wider concern. This Method covers **revision of the organization's contribution, assignment, authority, access, support, provider, participation or other relevant relations and conditions**. Strategic direction, investment, continuing Operations, human development and specialist protection decisions retain their own owners.

OCE.13 can supply the consequence observations needed for revision. A direct service, authority, safety, provider or arrangement result may already answer the evidence question. The first useful result can be a scoped proposal or missing-authority return; a practitioner does not acquire decision authority by applying the Method.

**Use a narrower direct response** when the current design remains suitable and only its realization or an ordinary operating correction is missing. OCE.9–OCE.11 and LDR.1 or the receiving operation may already close that question. Use OCE.15 and Method Engineering for a defective reusable Method, and the appropriate owner when the intended direction itself is disputed.

### OCE.14:2 - Problem

Organizations can preserve an arrangement long after its premises fail, or replace too much after one adverse observation. The former transfers losses to less visible participants; the latter destroys useful contributions and creates unnecessary transition work.

A revised chart, a chosen option and a signed decision are also easily mistaken for the new organization. Assignments, permissions, access, support and actual capability may still be absent. An old arrangement may no longer be recoverable even when its diagram remains available.

The practitioner needs to identify a useful revision subject, compare complete alternatives under current evidence and authority, return a recommendation or exercise the relevant decision authority. When implementation is part of the task, establish the acts and conditions needed to make the decision effective and identify the remaining work.

### OCE.14:3 - Forces

| Force | Tension |
| --- | --- |
| Timely response | A loss may need action before its full causal mechanism is known, while unsupported intervention can make it worse. |
| Preservation and change | A bounded repair can retain a useful contribution, while too narrow a repair can leave the defeated premise untouched. |
| Authority | A legitimate owner can change one relation, but cannot silently change another owner's commitments or protections. |
| Continuing service | Transition and learning consume resources already committed to operating work. |
| Recovery | Reversal can limit loss, but people, access, providers and obligations may have changed since the earlier arrangement. |

### OCE.14:4 - Solution

Establish the current relation and the premise under review. Determine whether the existing design needs revision or whether a direct correction would suffice. Use a sufficient existing comparison or compare feasible changes with retaining the current arrangement. Return the result requested: a comparison, a proposal or a decision by the authorized party. If a decision has been made, identify its effective conditions and any outstanding acts. Establish implementation from the work carried out when that is the question.

One consequential result can justify examining a relation. Establish stronger grounds according to the use of the conclusion. A proposal needs a recoverable problem and alternatives. An authorized decision needs its actual mandate and applicable decision rule. An obtaining assignment or enabling relation needs the acts and conditions that make it effective. Realized capability and causal effect require their own evidence.

#### OCE.14:4.1 - Recover what can be revised now

Name the relation or condition, its participants, the contribution it supports and the evidence of its current state. Separate an obtaining arrangement from a selected but unrealized design. A revised proposal can be selected by those with the relevant decision rights. Identify any further acts needed for their decisions to take effect and check separately what has been put into use.

Recover the present problem, relevant observations and limits, accepted commitments, affected parties and hard constraints. Work back from the intended use and any affected commitment to find out who would need what and when. Compare those needs with the current assignments, permissions and available means (OCE.2). A mismatch can expose a failed assumption. A missing record may leave it open. “Performance is down” is too broad if the actual issue is one support interval that now overlaps a service obligation.

Identify the owner and scope of the contemplated decision, including its effective period. A manager's assignment authority, a provider's commitment, a safety acceptance and a member body's ballot decision can be separate. An old approval may not cover a new holder, a different configuration or a later term.

Keep the governing evidence close to the claim. If current evidence does not establish whether the relation obtains, use OCE.2, OCE.6 or the relevant source to establish its status. If the status remains unknown, identify that uncertainty and its effect on the proposal.

#### OCE.14:4.2 - Identify what the revision must cover

First inspect any current revision already prepared or decided through competent operating review, adaptive management or a specialist contribution. Does it answer this organization question for the same contribution, period and protected conditions, with an applicable basis? A sufficient comparison can go directly to the actual decider. A sufficient decision within current authority needs only its remaining effective acts under §4.5; an already effective disposition goes to the receiving work in §4.6. Use the existing decision to identify any remaining integration or performance evidence required for reliance on the changed arrangement.

For what remains unresolved, decide what kind of result is missing.

| Current difficulty | First useful return |
| --- | --- |
| A selected arrangement has not yet been made usable. | OCE.9 and the direct assignment, access, support or professional owner supply realization conditions; revision is needed only if the selection itself must change. |
| A known local participation, leadership or service defect has a sufficient correction. | Use OCE.10, OCE.11, LDR.1 or the actual operating owner. |
| An organization premise or relation no longer fits the contribution or conditions. | Continue here with bounded organization-revision alternatives. |
| The reusable OCE Method lacks a needed move or no longer fits. | Return the specific problem and evidence to OCE.15 and Method Engineering. |
| Direction, investment or another external commitment is now the real question. | Return that question to its owner; preserve the organization facts it needs. |

Change enough of the arrangement to answer the defeated premise, while keeping useful unaffected contributions visible. If no local revision can meet the intended contribution and constraints, return the larger question explicitly.

A missing observation may justify a bounded inquiry instead of a redesign. A qualified risk may justify an authorized protective action before all explanations are settled. Preserve which of these is the current reason.

#### OCE.14:4.3 - Form materially different bounded alternatives

For the unresolved revision question, keep the current arrangement visible with its observed benefits, costs and limits. If a binding condition excludes its continued use, retain it as a reference, not as an admissible continuation option.

Try different ways of answering the problem:

- repair a failing contribution or enabling condition while keeping the successful arrangement;
- change holder assignment, authority distribution, support, work interval or provider boundary;
- isolate or stop the affected contribution while preserving other work;
- reverse to a specifically recoverable earlier arrangement;
- conduct a bounded observation or probe when its attainable result could improve the grounds for a decision, its conditions or the choice itself enough to justify the work.

Complete each serious alternative around the result, affected relations, people, support, authority, protection and transition it actually needs. “Add training” or “use a provider” is still a fragment until those dependencies and contributions are supplied.

Use OCE.3–OCE.8 when a concept, contribution architecture, continuing position, assignment, paired architecture or whole work arrangement must be designed or compared. Use its result in the revision comparison. A product-side change still needs its product or service owner.

Test reversal against the present work. Which commitments took effect under the new arrangement? What have participants already done in reliance on them? Trace what the previous arrangement would need to honour, revise or settle, including pending work and rights still open to others. Who may change those terms? Are the former holder, access, evidence, provider support and recovery conditions still available and permitted? An earlier chart does not restore them. Keep a qualified alternative with its real cost, or return the precise recovery gap.

#### OCE.14:4.4 - Compare complete options under one current basis

Compare the alternatives against the same intended contribution, decision window and current constraints. For each, expose what is retained or surrendered, who bears the loss, effects on continuing service and other commitments, transition work, recovery conditions and uncertainty.

Also distinguish choosing an organization arrangement from choosing how much work to do to obtain that choice. A sufficient competent continuation may be a bounded repair or an authorized temporary recovery while a more ambitious revision waits. Use OCE.8:4.1, especially sufficient-result reuse and the full-effort comparison, to compare that actual continuation with the proposed addition. Keep the receiving result, decision window and protected conditions the same. Identify the unresolved relation and the difference establishing it would make to a claim, option or decision under consideration.

Reuse the common preparation and qualified participant or provider results in both ways. Include added consultation and design, the actual decision and relation-establishment work, integration, continuing service, later observation and recovery through the same period. Use the applicable allocations and participants’ knowledge to establish which work would wait and when the answer can arrive. Seek a missing commitment from the participant able to make it. Keep their capacity and protected obligations visible even when no credible total of hours is available. Accept the addition for a stated useful difference and an explicit trade-off, or use the competent continuation. If a sufficient decision arrives or the useful window closes, close any optional inquiry that has lost its purpose. Keep required work visible. A changed mandatory condition still needs its own response.

Carry non-negotiable conditions separately from trade-offs. An organization owner cannot waive clinical, safety, legal, labor, privacy or financial conditions merely because the organization alternative looks attractive. Use the applicable professional result or obtain a missing required determination from its qualified source.

When a commitment must hold even if a reply comes late, work back from the deadline through each alternative, including handover and recovery. Check whether finishing at the limit counts. Allow for any earlier booking or notice. Check what the chooser can tell before waiting would rule out a needed alternative. Look for one action or preparation that leaves a feasible continuation in every case still indistinguishable then. Include the possibility of no reply where the work allows it. Repeat at the next choice. Use C.11 after the options, chooser and comparison basis are defined. The result may be a choice, rejection of the set, further probe or reroute. A probe also needs its own permission, exposure and recovery conditions; choosing to investigate does not authorize arbitrary live work.

Request stronger evidence where its attainable result could improve the grounds for the choice or change its permitted scope or outcome enough to justify the work. For example, an actual double allocation can justify a scheduling repair without proving the overall causal effect of the organization design. If the choice depends on that effect, obtain the appropriate causal and domain evaluation result.

Make accepted losses explicit. A repair that protects service by reducing new change work can be preferable, but the surrendered change contribution remains a real consequence.

If no currently admissible alternative answers the question, return that result and which missing decision or condition could change it.

#### OCE.14:4.5 - Make the authorized disposition effective

The proper owner performs or obtains the acts required by the actual organization rule and records their result. These may establish, change, retain, revoke or time-limit a decision, assignment, permission or commitment. State the subject, scope, effective time or condition, accepted losses and remaining approvals.

A member association may need a ballot and a current office holder; an employer may require assignment acceptance and a published allocation; a provider relation may require its own agreement and provision. Apply the rule that governs the actual relation.

A decision can take effect before the authorized work is performed, or its effect can depend on a further act. Use OCE.6 when the revision changes an assignment or enabling relation. Establish the assignment from the acts and conditions that put it into effect. For access, check whether the intended recipient can use what was provided. Use evidence of subsequent work for a claim that the recipient performed it.

When authority is missing, return the bounded proposal and the decision required. Direct it to the authorized holder where known, or identify the unresolved responsibility. Stop the action that depends on that authority. Other unaffected work may continue only under its own existing conditions.

Use the organization's normal record when it preserves the result. Make the disposition and its limits recoverable for the intended user.

#### OCE.14:4.6 - Return the work and the observation that can reopen it

Give the recipient the requested comparison, proposal or decision, including any conditions still to be met, with its grounds and limits. Direct any remaining work to the relevant contributor.

- OCE.9 receives the contribution still to be realized and its acceptance or failure conditions.
- OCE.10 and LDR.1 receive the actual participation, explanation, challenge, leadership or learning-support need.
- OCE.11 receives the permitted overlap, continuing-service protection, recovery and hand-back conditions.
- Use OCE.16 for a consequential dependency when another separately managed change relies or is expected to rely on the condition.
- OCE.13 receives a further observation needed to qualify or reconsider the disposition, including transferred burden or an anticipated effect that fails to appear.

Use a direct contributor’s result wherever it already answers the remaining question.

Retain the reason for the revision, the rejected alternatives and the losses needed for a later decision. Reopen the affected relation when its authority expires, a relied-on condition changes, a protection or service result fails, or observation defeats the intended contribution. Keep unrelated results usable.

The organization can preserve a demonstrated contribution, repair the relation that failed, and identify the cost and work still required to realize the change.

### OCE.14:5 - Archetypal Grounding

#### OCE.14:5.1 - Repairing PumpWorks support while preserving the release contribution

Suppose the conditions for limited hybrid use have now been met. Safety still decides whether to accept the evidence. The release director decides whether to release. Here the question is who can change the support assignment and when. Establishing a duty to coordinate the evidence would still require the rule or agreement specifying who owes that work to whom (OCE.6 §5).

OCE.13 supplies a bounded comparison: late evidence returns fell from 8/40 to 3/40, while late service follow-ups rose from 2/20 to 6/20 under the same counting rules. Staffing, incident and product mix remain possible explanations. The comparison does not prove that the hybrid arrangement caused either difference.

The revision decision uses the following additional inputs.

- a current assignment and work account confirms that one release-support specialist is committed in incompatible release-checking and service-return intervals;
- the qualified service and employment owners specify protected coverage and a feasible substitute for the delimited support contribution;
- the proper organization owner can change that allocation, but cannot change Safety acceptance or release authority;
- the direct owners confirm that a bounded manual recovery arrangement remains available under its stated conditions.

The confirmed conflict concerns the support assignment and interval.

| Complete alternative | Retained contribution and loss | Disposition under the supplied conditions |
| --- | --- | --- |
| Keep the present assignment and observe further. | Keeps the familiar release arrangement, but leaves the confirmed interval conflict. | Rejected for the next interval where protected service coverage would fail. It remains the comparison reference. |
| Move the cross-check/support interval and obtain the qualified substitute. | Preserves the weekly release contribution and protected service coverage; reduces the allowance for additional change work. | Selected by the proper owner within its allocation authority. |
| Suspend the affected hybrid contribution and use the qualified manual recovery arrangement. | Avoids the hybrid-dependent support conflict but surrenders its expected contribution and consumes the manual recovery effort. | Retained as a recoverable alternative under the separately supplied conditions. |

Given that conflict and qualified coverage, the owner prefers maintaining the weekly hybrid contribution to reserving more time for other changes or using manual recovery. The hybrid arrangement’s overall causal effect remains open.

Suppose the required holder acceptance and allocation acts are then performed under the organization's rules. The support interval and assignment become effective at their stated time. That is the obtained relation result. The revised support integration has not yet demonstrated capability or produced a later release result.

OCE.9 receives the remaining integration and representative-use question. OCE.11 receives protected service coverage, reduced change allowance and the hand-back conditions. OCE.13 receives the next comparable evidence-return and service-follow-up observations. If another separately managed change relies on the old support interval, OCE.16 qualifies that particular consumer and returns the direct result to it.

Now remove one supplied condition: protected service coverage is not available. The selected repair cannot take effect as proposed; no substitute is invented. The consequence comparison remains valid at its original scope. The owner must obtain the missing coverage, select another currently permitted alternative or stop the dependent work.

**Compare the work of obtaining this revision.** If the ordinary operating review has already delivered the middle-row decision with current coverage, substitute, authority and accepted loss, use it. Complete any outstanding allocation acts, integration, service protection and observation that the decision requires.

For a different starting condition, suppose the conflict and manual recovery are qualified, but the substitute's compatibility with current obligations has not yet been established. The receiving question is a permissible support disposition for the next two weekly releases, retaining the release contribution where feasible while protecting service. Competent current management can already answer it by using manual recovery for those two cycles and reconsidering the hybrid repair at the next ordinary allocation review. That decision settles how to provide support for the two releases. The participants still have to secure any outstanding allocations and perform the checks and handovers.

| Way of obtaining and using the disposition over those two cycles | Work and consequence to compare |
| --- | --- |
| Use the competent current recovery decision. | Reuse the conflict, authority and protection results; obtain any remaining recovery-allocation acts. The existing support participants perform the qualified manual checks and hand-offs, service participants maintain protected coverage, and the ordinary review uses the next evidence-return and service observations. No special substitute-design session is required. The opportunity to resume the affected hybrid contribution is deferred for two cycles; manual work and its stated limits remain real costs. |
| Complete the open support relation before the first release, with recovery if completion fails. | Reuse the same facts and use the qualified manual recovery until the new conditions actually obtain. The service planner, support specialist and proposed substitute jointly resolve compatible intervals and displaced commitments; the proper owners supply the needed coverage and allocation results. The receiving participants then prepare the revised hand-offs and obtain the required integration result before relying on the repair. This adds joint preparation, consultation and transition work, followed by support, service and observation during the same two cycles. Keep time and means for manual recovery if coverage fails or completion misses the cutoff. Use it then. The extra work is still spent. |

Suppose those participants can resolve the bounded question before the first release only by deferring a noncritical process-improvement workshop, and the owners of that work accept the deferral. The organization owner chooses this addition for the opportunity to resume the hybrid contribution within these two cycles, accepting the joint work, possible unsuccessful completion and the reduced allowance for other change that the repaired arrangement requires. Only if the qualified owners supply the coverage and substitute results assumed in the original branch can the owner select its middle row and proceed to the separate effective acts and realization.

If a current sufficient middle-row decision arrives before the extra session starts, cancel the duplicate session and use the result. If completion can return only after both releases, it cannot earn the stated two-cycle benefit: retain the current recovery disposition and reconsider any later proposal against its later use. In either change of condition, keep the original consequence observations and the independently held Safety and release authority unchanged.

#### OCE.14:5.2 - A good proposal after an association chair's term

In OCE.11 §5.3, suppose the proposal is now to reassign editorial work to avoid delaying member review. The volunteers agree and the repository can support the change. Apply the same check to the power to reassign the work during the vacancy. Until the authorized party decides, return the proposal and identify what can continue under existing authority. Obtain any required employer commitments from those entitled to make them.

After an authorized decision-maker supplies a current decision, use OCE.6 to establish the specific assignment and access relations where needed. Carry out the later editorial work under those effective conditions. Adopting the standard still requires its own decision.

#### OCE.14:5.3 - Protective action before causal attribution

Suppose the hospital’s qualified safety lead, acting within the assigned authority, has ordered a pause in one trial of a change to patient flow. The order identifies the patient protection at stake and when it applies. The available waiting-time comparison has changed case mix and cannot attribute an overall effect.

Use OCE.14 to apply that order to the organizational work it covers. Leave the causal question open. The team’s preferred arrangement confers no authority to alter clinical treatment, statutory responsibilities or mandatory protections. A favorable median waiting time supplies no missing authority to continue.

### OCE.14:6 - Bias-Annotation

Action bias favors a visible redesign over a sufficient correction; ask which relation is actually defeated. Sunk-cost bias favors continuing an arrangement despite a lost premise; keep stopping and reversal visible. Restoration nostalgia treats an old arrangement as still available; verify present recovery conditions.

Sponsor power can hide burdens accepted by someone else. Identify the affected parties and the actual authority for each trade-off, keeping professional and protected conditions outside ordinary compensation.

### OCE.14:7 - Conformance Checklist

- [ ] The challenged organization relation or condition and its current evidence are identified separately from a proposed design.
- [ ] The scope, effective interval and hard constraints are known for a claimed decision. A proposal identifies the needed authority or any unresolved responsibility.
- [ ] Direct correction, realization, Method repair and strategic questions are distinguished from organization revision.
- [ ] A sufficient current revision is reused; otherwise materially different complete alternatives answer the unresolved question and include an honest current reference and any feasible repair, stopping, recovery or probe branch.
- [ ] Comparison preserves contribution, losses, burden-bearers, continuing service, transition, uncertainty and recovery; any added revision work has a useful difference and accepted trade-off covering the whole effort against the competent current continuation.
- [ ] The authorized acts and any remaining ineffective conditions are stated without implying realized capability.
- [ ] Missing authority, protection or external results stop only the dependent action; no replacement or approval is invented.
- [ ] Receiving work, conditional cross-change consumers and any observation that could reopen the disposition are explicit where they matter to the result.

### OCE.14:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Better move |
| --- | --- |
| “One metric worsened; redesign the whole organization.” | Trace the change in the figure to the work counted and how it was measured (OCE.13). Which commitment, assignment or other condition does the evidence call into question, if any? Check whether a local correction would suffice. |
| “The sponsor approved it, so every condition is satisfied.” | Separate the sponsor's scope from other authority, protection, assignment and provision results. |
| “The revised chart is now the organization.” | Identify which decisions and relations actually took effect and which contribution remains unrealized. |
| “We can always roll back.” | Qualify the former holder, access, obligations, support and present recovery conditions. |
| “Wait for full causal proof before any response.” | Match evidence to the actual decision; a qualified risk or direct relation conflict may support a bounded authorized response. |
| “The new assignment solved service and capability.” | Observe the receiving work under the changed conditions; an effective relation is not its later performance. |

### OCE.14:9 - Consequences

A useful contribution can survive a revision while its failing support or assignment changes. The decision owner sees the real losses, authority boundaries and unfinished work, and later observers know what result could defeat the disposition.

A sufficient existing revision can end the comparison without another study. Where an organization question remains, completing alternatives, obtaining relations and carrying the chosen change into use consume real participant and support work. An addition may be worth that price without being cheaper; it may also be declined in favor of a sufficient current disposition. A revision may remain a proposal, a choice with pending conditions or a stopped dependent action. Those are usable results when they make the next work clear.

### OCE.14:10 - Rationale

To revise an organization, identify the relation or contribution that would change. Consequence evidence can support a proposal. The authorized decision and the acts that put a selected arrangement into use then require their respective grounds.

Separating comparison, authority, effectivity and realization lets a practitioner act at the justified scope. It also preserves the value of a good observation when a repair is blocked, and the need for further observation after an authorized repair. A capable existing review can supply the comparison or decision already. Compare the attainable answer to the remaining organization question with the time and full effort needed to obtain and use it.

### OCE.14:11 - SoTA-Echoing

The practice question is how to obtain a justified, timely organization revision after consequences or changed conditions defeat a current premise. Competent adaptive management is the serious current alternative: it can use existing evidence, compare feasible repairs and recovery, involve affected participants, obtain the proper decision and return remaining work. When that practice supplies a sufficient current disposition, it is the selected answer; §4.2 and §5.1 use it without a second construction or OCE approval.

**Adapt the connection from evidence to action.** The [Magenta Book (HM Treasury, 15 May 2026), §§6.1–6.2](https://www.gov.uk/government/publications/the-magenta-book/magenta-book-central-government-guidance-on-evaluation-html) relates evidence use to the recipients, decision timing, proportionate information and their capacity to act. The [MRC update (Skivington et al., 2021)](https://doi.org/10.1136/bmj.n2061) contribution is context-sensitive, iterative reconsideration of consequential uncertainty. These sources strengthen the competent comparator; they do not supply a local organization mandate or demonstrate OCE's effectiveness. Section 4.4 allows further causal inquiry when its result could justify a different decision or materially improve the grounds for the same one. An established fact about the relation may already suffice for the requested revision.

**Add only the unresolved organization construction.** Separate the result sought from the way of obtaining it, including authority, support, first use and sacrificed work. Where an existing disposition leaves a consequential relation question open, §§4.3–4.5 connect the actual OCE.3, OCE.6, OCE.8 and C.11 contributions to its completion. PumpWorks compares a competent two-cycle recovery with completing a compatible support assignment in time. The latter offers an earlier opportunity to resume the hybrid contribution, but adds joint work and transition, defers another workshop and accepts reduced change allowance and the risk of unsuccessful completion. The owner accepts that trade-off; comparable total effort or general superiority is not claimed. If ordinary review already supplies the repair, or the answer would arrive after its useful window, no such extra work earns that payoff.

The organization-specific contribution is to complete a missing relation and carry its actual effectivity and unfinished work to their owners. Reopen only the affected choice when a stronger available disposition, changed burden or timing, expired authority, unavailable recovery or later consequence changes its basis. Obtain local service, clinical, employment and other protected results from their qualified owners; a source-guided comparison cannot waive them.

### OCE.14:12 - Relations

[FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) supplies choice after the options, chooser and basis are formed. A.3.4 distinguishes the actual bounded change; A.10 and G.11 support evidence and currentness for the relied-on claims.

OCE.13 supplies a qualified consequence comparison when needed. A current direct owner result can also enter OCE.14 without a general observation exercise. OCE.1 and OCE.2 recover the organization and actual relations when those are uncertain.

OCE.3–OCE.8 supply the applicable concept, contribution, position, assignment, paired-architecture or whole-arrangement result. OCE.8:4.1 supplies sufficient-comparison reuse and the comparison of common and added work for a needed extension. OCE.6 establishes obtaining assignments and enabling relations; OCE.9 realizes the contribution; OCE.10 and LDR.1 support participation and leadership; OCE.11 coordinates change with continuing service.

OCE.16 handles an actual or anticipated consequential dependency between separately managed changes. OCE.15 and Method Engineering receive a reusable-Method defect; OCE.17 can receive evidence about continuation of OCE practice. Use established authority, professional evidence and observed work where they support the question. Obtain any new decision or specialist contribution from the party able to supply it.

### OCE.14:End

# Part V - Sustain Methods, Cross-Change Coordination, and OCE Practice

## OCE.15 - Choose, Develop, or Refresh Organization-Change Methods

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a usable selection of organization-change Methods for the named task, an explained candidate Method for qualification, or both. An adequate existing Method may suffice. Where a contribution is still missing, the result identifies it and the conditions for resolving it.

### OCE.15:0 - Use This When

Use this pattern when practitioners need to choose, combine, construct, adapt, explain, or replace ways of changing an organization and the available material mixes stage models, intervention lists, implementation strategies, process models, determinant accounts, evaluation frames, local routines, consultancy packages, research findings, tools, training, and remembered practice.

Begin with the organization-change situation and the next OCE result. Choose one or both branches:

1. **Repertoire branch:** recover, qualify, compare, select, and refresh a sufficient set of Methods, candidate accounts, and source contributions for the named use.
2. **Domain candidate branch:** obtain a proposed reusable way of changing an organizational contribution. Trace an actual attempt or a proposed use to the first contribution that is missing or unusable. Work back from what the recipient needs to the action that could supply it, and connect that action to the participants, conditions and returns it needs. Explain why the proposed intervention should address this difficulty, what would defeat it, and what can vary on another occasion. Use Method Engineering for whichever qualification, trial, fit, worth, variant or introduction decisions the intended use requires.

A sufficient current Method or result can finish the use directly. Otherwise the first useful result can be a small inspectable repertoire, an explained candidate procedure, or an honest blocker at a named missing operation or condition. Identify the function of a named framework or intervention. Claims of admission, effectiveness, adoption and actual use each require their own grounds.

#### OCE.15:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| organization-change Method | An independently admitted reusable way of obtaining or preserving an OCE result under stated applicability and limits. |
| candidate Method account | An episteme describing a possible reusable way of doing while identity or applicability remains open. Track admission separately from inclusion in the repertoire. |
| intervention contribution | A bounded action, support, participation, communication, reinforcement, structural, or other contribution proposed for an OCE result. A label may be too coarse to identify a Method. |
| implementation strategy | A bounded contribution intended to improve implementation of an innovation or way of working. Identify the strategy’s operations and evaluate any claimed implementation outcome separately. |
| process model | A description organizing implementation activities or temporal dependencies. Recover the reusable Method and actual Work separately. |
| determinant account | Claims about conditions that may enable, hinder, or explain implementation. Obtain an action sequence and any needed causal support separately. |
| evaluation frame | Questions, characteristics, measures, and comparison rules used to evaluate implementation. Use it to assess an intervention and its results. |
| implementation outcome | A result such as acceptability, adoption, appropriateness, feasibility, fidelity, cost, penetration, or sustainment for a named referent and window. Report it separately from the intended outside organization contribution. |
| organization result | The operating, contribution, coordination, capability, human-condition, customer, or other affected-System result whose change matters. It remains distinct from implementation activity and outcome. |
| intended mechanism | An explanation of how a contribution could change a named condition. State whether it is a hypothesis or has qualified causal support. |
| decision-sensitive situation claims | Claims about named Systems, relations, conditions, histories, resources, authority, technologies, institutions, populations, and continuing Work that bear on selecting a Method, establishing its fit or limiting its use. |
| situation-change account | Observed or anticipated changes in those facts and the observation that reopens a fit, mechanism, support, status, or selection claim. |
| Method repertoire | An inspectable set of admitted Methods, candidate accounts, source contributions, statuses, relations, evidence limits, gaps, and selection positions for one use. |
| MethodDescription and its carrier | A description states Method content; a file, book, card, software tool, or other medium carries that description. Training can use descriptions and carriers as support. Recover the Method described separately. |
| participation and adoption | Record actual participant contributions and relations. Qualify adoption for a separate bounded referent and window; assess capability, retention, effectiveness, and culture with the evidence required for each claim. |

### OCE.15:1 - Problem Frame

Recognizable schools and recipes make communication cheap but hide unlike functions: diagnosis, participation, strategy, process guidance, determinant analysis, evaluation, training, reinforcement, structural change, resource provision, and cultural work. A complete sequence is often applied when one bounded repair would do.

A useful OCE Method result therefore preserves what each item is for, its candidate or admitted status, situation claims, mechanism hypotheses, implementation outcomes, organization results, and adaptation triggers. The harder situation is a competent current practice that obtains today's result with help, while a changed receiving contribution exposes a missing reusable move. The practitioner must decide whether to keep that adequate supported continuation, repair its conditions, or develop a different procedure.

### OCE.15:2 - Problem

A method base can become a shelf of brands. Popularity is treated as admission; a local success as effectiveness; a changed slide deck as a Method variant; attendance as adoption; a determinant framework as an intervention; and a favorable implementation outcome as the organization result.

When results disappoint, practitioners cannot tell whether the problem lies in Method semantics, description, performer capability, authority, support, implementation, changing conditions, measurement, or the organization concept.

### OCE.15:3 - Forces

| Force | Tension |
| --- | --- |
| Practical speed | Teams need a contribution now, while Method identity and evidence cannot be granted by a familiar label. |
| Repertoire breadth | Several mechanisms may address the difficulty, while a larger catalogue takes more work to qualify and use. |
| Domain development | OCE must supply domain semantics, while general Method identity and qualification remain in Method Engineering. |
| Changing conditions | Stable criteria support reuse, while situation facts change during organization-change Work. |
| Bundles | Contributions can complement one another, while interactions, burden, and causal contribution are hard to isolate. |
| Participation | Involvement can improve information, while it can be symbolic, burdensome, unsafe, or outside authority. |
| Evidence | Reviews improve grounding, while heterogeneous measures and settings limit transfer and causal claims. |

### OCE.15:4 - Solution

Start from the receiving OCE result and inspect the adequate current answer before choosing the repertoire branch, domain candidate branch, or both. Preserve every item’s function and status. C.39 supplies the general way to recover, connect and change operations; the current Core Method-development family supplies general focus, repertoire, criteria, description development, qualification, trial, fit/transfer, worth, variant/provenance and introduction/revision. Use those contributions directly where they answer the question. Sections 4.1.1–4.1.2 below fill the organizational connection: how evidence about a failed contribution changes an intervention, and when developing that intervention is worth adding to competent current work.

An unclear function, status, situation, evidence boundary or receiving result can justify examining a proposed recipe. For reliance on the result, Method admission, source reliance, situation fit, actual Work, contribution, implementation outcome, and organization result remain separate.

#### OCE.15:4.1 - Pattern-Use Unfolding

1. **Name the receiving OCE result.** Start with the problem or proposal. Trace the affected work to a commitment someone must meet, or a contribution the participants want to make possible (OCE.1). Name the organization, contribution, OCE question, recipient and time horizon. Use the intended use and any request or standing duty to determine what the recipient must be able to establish or do with the answer. If the finding itself is due, say what evidence would settle it. Identify the decision authority if a choice is needed.
2. **Try the sufficient answer, then choose the branch.** Inspect what the current procedure or supplied result lets the receiver do, including necessary assistance. Use it when it answers the named need. If a consequential question remains, state whether it requires repertoire repair, domain candidate construction/adaptation, or both. Name the missing result. If the missing result concerns a whole arrangement whose identity is still uncertain, that proposed whole can itself be the subject to investigate or construct. A decision to rely on it in current work requires grounds for its actual constitution and use.
3. **Recover current items and functions.** Where the contribution of a source is unclear, follow its advice or reasoning through a task the team faces, using any relevant evidence of earlier work. Mark what it helps someone do, what it helps them explain or assess and which steps they still have to devise. Distinguish admitted Methods from candidates, observed routines from prescribed interventions or implementation strategies, and process models, determinant accounts and evaluation frames from support and actual Work. Preserve status and function.
4. **Qualify source contributions.** Record source and edition, population and setting, claim used, measures, evidence design, reported limits, and the conclusion or decision the source can support or change.
5. **Record decision-sensitive situation facts and changes.** Name the Systems, relations, conditions, histories, resources, authority, technology, institutions, populations, and continuing Work that matter. Record observed or anticipated changes and the reassessment trigger.
6. **Obtain the missing reusable move.** Follow section 4.1.1 from the difficulty and competing explanations to a changed action, its receiving result and the reason for that connection. Explain a mechanism when its distinction changes the intervention or its use, retaining whether it is a hypothesis or an evidence-supported claim. Inability to perform a contribution and lack of access can require different repairs. Investigate other human or organizational conditions when they can support or change the required conclusion and the additional work is justified.
7. **Recover capability, support, authority, and protection.** State who must be capable, assigned, permitted, and authorized; needed tools, data, forums, providers, time, resources; and affected Systems needing representation or specialist protection.
8. **Recover what each account is about.** A project account may concern future commitments and resources, a process account a reusable procedure, and a case account an unresolved authority claim. Establish the fact the organizational decision turns on. To find out whether a supplier can authorize a change, check which role or agreement grants that authority for this change. A plan can tell you when a decision is due and a procedure can name the usual approver. Use either for what it establishes. When accounts concern the same performed Work, project, process and case viewpoints can expose different aspects of that Work under A.15.6 and C.39.MF:4.1. Use C.37 to choose or combine representations for one action when that choice remains open. Use C.37.MP when different actions depend on representations of the same Method description or candidate account and their users need to know how the claims correspond.
9. **Find which contributions need one another.** What could each supply on its own? If none suffices, take a step that fails. Could another intervention make its result available, intelligible or worth acting on in time? Check those interventions together. If both depend on a third contribution, find who can supply that too. Follow what each action enables or obstructs for the others, including simultaneous demands on participants. Restrict, replace or remove a contribution that defeats the whole. Apply section 4.1.2 before paying for further development.
10. **Complete the repertoire branch.** When the use needs a repertoire, recover what the recipient needs from the set. For one viable intervention, one supported construction may suffice. For all interventions eligible under a stated rule, justify coverage of that range and the exclusions, or return the known subset with its limits. For the fewest items from a short list, try groups in order of increasing size, including any usable existing help. Test that the group can cover every use required of it, that practitioners can select the right method in time and that the methods can be used together where necessary. The first adequate size settles the count if the tests decide it for all smaller groups. A smaller count can cost more to use. State whether the selected items remain separate or have been qualified as one composed Method.
11. **Return the explained candidate for the decision it needs.** For a newly developed candidate, use A.3.2.DE to explain how to perform it from the available description. Supply its operations, reasons, conditions and unresolved claims. A.3.1.QM can qualify the candidate; A.3.1.WT obtains selected trial evidence; A.3.1.FT judges fit/transfer; C.11.MV compares worth; A.3.1.MV distinguishes a semantic variant from a description or support change; A.3.1.MI introduces and revises the selected way. Obtain only the results required by this use. A written procedure remains a candidate until the relevant qualification supports a stronger claim.
12. **Observe and refresh affected claims.** Bind Work, participation, implementation outcomes, organization results, and unintended consequences to the item, semantics, population, conditions, and window. Trace the changed premise to each claim it can affect. Preserve independent conclusions.

##### OCE.15:4.1.1 - Construct a procedure from the failed or needed contribution

**Recover the break in ordinary work.** Start with a difficulty in actual work or a proposed contribution whose required operation or condition is still missing. For existing work, use OCE.2 to recover what was done, requested, supplied and understood, retaining disagreements and evidence limits. For a proposal, walk through the intended use. At the receiving step, identify what the performer needs to know, receive, do or have permission to decide. Compare each need with what would be available then, including what others supply and what the performer can already do. Distinguish observed contributions from proposed ones. A late report, a refusal and an unavailable decision can have different causes. Retain competing explanations until the available evidence distinguishes them; useful observations need not wait for a complete account of the organization.

**Locate what needs changing.** Inspect the current way, using available accounts of its performance and receiving use. Seek the participants’ knowledge where their observations or decisions are needed. If its rule already answers the difficulty, correct its description, access, assignment, support or execution as appropriate. If the technical answer is unknown, obtain that professional contribution; an organizational workshop cannot manufacture it. A Method-development question remains when a reusable choice, joining action or return is missing or no longer fits. For example, both parties may know how to produce and interpret evidence, yet have no rule for settling which scope the receiver needs before production begins. That is a different defect from an unreadable version label on an otherwise adequate instruction.

**Work backward from the receiving result and then forward through the intervention.** Apply C.39:4.3 to identify the result the receiver needs, the operation that could supply it and the mismatch between them. For an organizational handoff, recover the producer’s contribution, the receiving action, the scope and timing each assumes, and the authority and continuing work that constrain their interaction. Before either party commits, compare what the receiving action depends on with what the producer can supply. Use an adequate agreement. For a mismatch, try changing the supply, its timing or the way the recipient would use it. Check what the agreed terms permit. Take any remaining gap to whoever can provide the missing contribution or is entitled to revise the terms. Check that the result now enables the receiving action (§5.1). OCE.3 can supply an organizational option. OCE.4 specifies the proposed relations. OCE.6 can establish which assignments and conditions are already effective and identify any still to be provided.

**Select the intervention by the difference it can make.** Compare actions that address the live explanations. Earlier notice helps if the missing condition is preparation time; a scoped producer–consumer comparison helps if the two parties assume different required results; practice with feedback helps a learnable performance gap. Training cannot settle an absent decision right. For the selected action, explain why the observed difference makes its expected contribution plausible and which observation would contradict it. A.3.1.MI:4.5 supplies the distinction between failed delivery, an unsupported mechanism, changed conditions and hidden extra support. Use those distinctions to select observations warranted by the proposed intervention and its consequences.

**Construct the interaction as well as each action.** Select participants who supply, use or can change a consequential contribution. Trace each participant’s contribution to what the others will need if that participant cannot join them. As in the handover in A.3.2.DE §5.4, which choices would lose their grounds without that contribution? Could the participant provide in advance the answer, a rule that covers each question the others might raise, or a way to contact someone with the needed judgement in time? If the others must still be free to revise the proposal, try the substitute with each revision left open. Retain any right to participate or decide. Where views differ, establish who can settle each question and what can continue while it remains open. Compare the proposed joint activity with continuing service and protected work. When joint participation would interrupt protected work, find what an earlier contribution could settle and which remaining choices still require the participants to respond to each other in time (§5.1). If safe participation or needed evidence is unavailable, retain that gap and a feasible continuation; refusal can reveal an invalid arrangement rather than a defect in the person.

**Make the proposed way repeatable and revisable.** Distinguish the organization-change procedure from the operating routine it may introduce. The first might recover and repair an evidence handoff; the second governs the later releases. Explain the variable inputs, retained conditions, action, result and return for each claimed reuse. Set aside names, dates and answers specific to the first case. Keep any conditions that also bind the next use. For each input that can vary, show how the next practitioner could obtain or choose its value in time (C.39.RO §4). Where a later decision depends on it, redo that decision too. Can the successor still recognise when to question the result and reach whoever could revise it? Identify the contribution and decision condition the next use requires, and who or what can supply them. Keep the technical acceptance rule with its qualified supplier. Follow a materially changed condition through the affected action and its consumers; preserve independent contributions. Return the resulting account to the selected Core's Method-development family decision with what is known, proposed and still untested. Do not infer repeatable capability or effectiveness from this construction.

##### OCE.15:4.1.2 - Decide whether to add development work

Use C.11.MV's comparison for the same receiving result, horizon and protected conditions. A competent current implementation effort may already identify the relevant determinants, design and adapt the intervention, pretest its materials and obtain adequate use with support. Implementation Mapping is one such approach. A sufficient result from it or another qualified Method is a real finish here. Use the resulting procedure or supported continuation directly.

When a residual question matters, compare the complete continuation with and without the proposed addition. Retain common work on both sides: source and situation recovery, relevant participants, technical and organizational design, authorization, assistance, qualification and testing, integration, continuing service, observation, upkeep and failure recovery. Add development, learning and recurring burdens where they actually arise, including work displaced for participants and providers. Do not count a facilitator's presence as free, or remove that help from the proposed line before evidence supports doing so.

Identify what the proposed work could establish for the requested conclusion, decision or its conditions. An addition may warrant more effort because it can settle, before a handover, which parts of a contribution a successor can perform with specified support. That is an accepted cost for a bounded allocation decision, not an established saving or general capability. Keep an adequate current arrangement available where feasible. If an existing qualified procedure already answers the handover question, or the observation will arrive after the allocation must be made, cancel the optional addition for that use. Retain any separately required development or observation. A later development opportunity needs its own worthwhile receiving question.

#### OCE.15:4.2 - Record the Result

| Result position | What to establish where the requested result needs it |
| --- | --- |
| named use and branch | Organization, contribution, receiving OCE result, receiver, horizon, conditions for a sufficient result, any choice authority and any branch needed beyond an adequate existing answer. |
| item identity/status/function | Method or candidate; separate intervention strategy, process model, determinant account, evaluation frame, description, carrier, tool, training, support, WorkPlan, actual Work, and local routine. |
| domain candidate semantics | Explained transition from difficulty and evidence to changed operations and their relations; why the candidate addresses the live explanation; retained and variable conditions, stops and failure returns; participants, authority, capability, support and protection; bounded mechanism and evidence claims. |
| situation facts and changes | Decision-sensitive facts, observed or anticipated changes, and reassessment triggers. |
| implementation and organization results | Implementation outcomes with referent/window and distinct intended organization results. |
| sources/evidence | The edition and findings used, their period, conditions and limits of applicability, and any relevant measures, population, study design or evidence about unintended consequences, including what remains unknown. |
| accounts and their subjects | What each project, process or case account concerns, including any selected organizational or Method-related structure; the needed correspondence or use; common-Work viewpoints only when that Work is their shared subject; material omissions and losses. |
| alternatives/bundles | Sufficient current answer, remaining question, individual qualification, interaction, full common and additional burden, displaced work, attainable difference, accepted trade-off, uncertainty and status. |
| disposition | The adequate existing answer, selected repertoire or candidate for qualification, or the specific limit. For a further decision or trial, identify the relevant authority, alternatives and conditions. |
| refresh | For a changed condition, identify the affected claim, observation, implications for current use or retirement and any result to return. Preserve the evidence for earlier uses. |

#### OCE.15:4.3 - What Changes in Practice

Practitioners can finish with an adequate current way, repair a condition of its use, or obtain a proposed procedure from a specific missing organizational contribution. They can explain why a scoped comparison, changed participation arrangement or other intervention follows from the evidence, what it costs beyond competent current work, and which changed condition removes its purpose. They retain distinct strategy, process, determinant, evaluation and outcome claims, then use Method Engineering for the required general Method decisions.

### OCE.15:5 - Archetypal Grounding -- PumpWorks Method Result

PumpWorks needs ways to support current-relation recovery, concept comparison, participation, and a bounded capability increment while service continues.

| Item | Function and status | Situation/mechanism hypothesis | Evidence boundary and next use |
| --- | --- | --- | --- |
| `C-PW-PARTICIPATORY-WORK-RECOVERY` | Candidate Method account: reconstruct one release case with protected contributions from Product, Electrical, Software, Safety, Field Service, platform, and provider participants | Opportunity to contribute, meaning, and belonging may improve information quality; participation adds burden and may be unsafe | Use as an `OCE.2` evidence probe only with authority, confidentiality, and burden limits |
| `C-PW-EVIDENCE-RETURN-REPAIR-TRIAL` | Candidate organization-change procedure: recover a failed evidence handoff, compare the receiver's required scope with the supplier's available contribution, construct and rehearse a scoped request/return, and obtain the separate conditions for its bounded introduction | Making the scope mismatch discussable before integration may prevent unusable evidence returns; expert mediation remains a rival explanation of success | Constructed below; no trial result is supplied. The proposed operating routine keeps Electrical production, integration use, Safety acceptance and release authorization distinct. A successful occurrence would not establish whole-organization capability |
| `C-PW-STREAM-ENABLING-INCREMENT` | Candidate account for one stream-aligned increment with enabling Safety and platform contributions | Shorter handoffs may improve coordination; scarce-specialist overload and identity loss compete | Team Topologies is a concept source, not effectiveness proof; assignments, authority, access, coexistence, and service evidence are required |
| `C-PW-PROVIDER-HYBRID-INCREMENT` | Candidate account expanding provider contribution under named access, assurance, exception, recovery, and release-authority relations | External capacity may improve ability; dependence, knowledge loss, and authority ambiguity may worsen results | Provider commitment and authority are unresolved; selection stops until those results exist |
| `PW-QUARTERLY-HANDOFF-PRACTICE` | Observed local practice with reusable Method status still open | Current coordination may preserve specialist assurance but contribute to delay | Keep as evidence; use A.3.1.MR candidate recovery only if reusable semantics are needed |

For this use, participatory Work recovery is an implementation-strategy contribution inside a candidate Method. The release-case sequence describes the process; claims about missing rig access and authority form a determinant account; the evaluation frame supplies the questions for the measurement plan. Record actual participation separately. Assess feasibility, fidelity, and sustained use as distinct implementation outcomes, and weekly evidenced releases with continuing safe service as organization results. Use the evidence appropriate to each question.

#### OCE.15:5.1 - Derive the evidence-handoff repair

Consider a stipulated continuation with qualified Electrical, integration, Safety and release holders, permitted evidence access and protected service coverage. Three sampled release records show compatibility evidence supplied on time. In two, integration asked for a further configuration after Electrical had completed its check. The producer and receiver confirm that the current routine says when to upload evidence but leaves who settles its requested scope unspecified. Both can perform the technical checks. A competent facilitator currently settles the scope through separate conversations and can continue doing so for the next four weekly releases.

These observations weaken “send the report earlier” and “teach the technical check” as the first repairs. They do not prove that scope negotiation causes every delay: access, workload or an unusual technical condition may still matter. The missing reusable move is how producer and receiver settle foreseeable needs before production and reopen the scope when a later change matters. The practitioner constructs the candidate as follows.

| Evidence or dependency | Operation obtained from it | Result used next, and limit |
| --- | --- | --- |
| The receiver's later request changes what evidence is needed. | Ask the integration holder to use one concrete upcoming integration decision to state the configurations and compatibility claims it must receive, using the qualified technical criteria. | Electrical receives a scoped request to compare with its planned check, not a generic request for “more communication”. |
| Electrical can perform a check but cannot promise every requested configuration in the available window. | Have Electrical return what it can supply, what the request leaves ambiguous and what would require a changed plan. Have Integration clarify the request and check which configurations the decision actually depends on. Adjust the request where the terms allow. Take any remaining gap to those able to change provision or authorised to revise a commitment. | An agreed scope or an explicit unresolved dependency. A meeting's agreement does not grant resources or release authority. |
| A supplied file previously concealed that difference until integration. | Trace a normal request and one with a changed configuration from the decision to the claims and tests needed. Check which version and coverage the receiver could establish from each return in time to object. Repair any missing means of comparison before rehearsing the two exchanges. The receiver compares the returned evidence scope with the intended use and returns a mismatch instead of treating upload as completion. | A concrete continuation or stop can be inspected before introduction. Safety still issues its own acceptance result; the release director still decides release. |
| The facilitator's separate conversations may be doing essential work. | Explain the comparison and return rule. Set aside the help the facilitator would cease to provide after the handover. Can the incoming holder derive the required scope and return a mismatch with the agreed standby help? Restore any missing step or provision. If assignment still depends on how the holder performs, use existing evidence or select an A.3.1.WT observation of which judgements the holder makes before the facilitator intervenes and what help follows. | Evidence can distinguish following the supplied rule from succeeding through hidden mediation. An unresolved professional judgement is returned for development, not counted as independent use. |

This constructs two related accounts. The organization-change procedure recovers the failed dependency, elicits the paired accounts, resolves or returns their difference, rehearses the proposed routine and obtains its introduction conditions. The target operating routine asks for, produces, checks and returns evidence on the settled scope. OCE.6 supplies actual assignments, access and decisions; OCE.9 uses those conditions for bounded realization. A.3.2.DE can now develop the explanation from known actions; A.3.1.QM and A.3.1.WT can judge and examine a candidate with inspectable operations. The trial stops on a safety or protected-service breach and returns the dependent realization to its responsible holder.

The initial intervention proposal brought every affected participant into a standing workshop. Field Service reports that this would interrupt protected diagnostics. More participation would help recover exceptions while defeating continuing service. The practitioner therefore obtains a permitted account of the service constraint asynchronously and reserves joint discussion for the remaining producer–receiver disagreement, with a service representative only when that question requires one and coverage permits. If the decisive condition cannot be represented safely, the candidate retains the gap and supported current continuation. The service constraint changes who participates and how the remaining disagreement is resolved.

The reusable action is to compare a receiver's concrete needed contribution with what its producer can supply, then resolve or return the difference before relying on the contribution. The case-specific configurations, named holders and meeting format may vary. Qualified technical criteria, legitimate decisions and protected continuing work remain conditions. If inspection instead finds that the current routine already supplies this rule and the only defect is a misleading instruction, repair the instruction and cancel this Method-development proposal. If the scope comparison reveals an unsolved technical test, return that test to its professional owner and retain the useful request and uncertainty; the test requires an independently qualified engineering operation.

#### OCE.15:5.2 - Price the addition against a sufficient continuation

For the same four weekly evidenced releases with safe service, competent facilitator-assisted practice is sufficient. Assume a new integration holder is to take over during this window and one protected overlap period is available before the third release. The release director may retain expert attendance for all four releases. The optional remaining question is whether a specified scope-comparison contribution can be allocated to the incoming holder, with stated standby support, for the last two releases. This must be decided while the current holder and facilitator can still examine the attempt. Any released expert attention has a named use: two nonroutine interface reviews currently wait behind routine scope-setting. Their earlier slots must be reserved before the third release; otherwise the later schedule remains. Keeping those reviews later is acceptable, so the incumbent remains sufficient; bringing them forward is the additional benefit under consideration.

| Work and condition | Continue the competent current way | Develop and examine the proposed procedure |
| --- | --- | --- |
| Common preparation and delivery | Use the existing situation account, technical criteria, authorized holders, provider/access conditions, service coverage, ordinary handover, evidence production, Safety acceptance and release decisions. | Retain all of that work and its costs. The new description does not replace technical assurance or organizational realization. |
| Coordination and assistance | Fund the facilitator's scope-setting conversations and attendance throughout the window, including exceptions and recovery. This is a feasible complete answer. | Reserve the same assistance and fallback until the bounded observation supports a different allocation. Count every intervention by the facilitator as support used. |
| Additional development and examination | No new construction or special trial; ordinary monitoring and instruction upkeep continue. | Recover the three cases with producer and receiver; design and explain the comparison/return rule; obtain the service account; qualify the candidate; rehearse normal and changed requests; observe its use; compare results and burdens; maintain or withdraw the account. Count participants, author, facilitator, technical reviewers and any provider effort. |
| Time and displaced work | Current holders spend time on repeated mediation; the incoming holder receives the ordinary supported handover. | The protected overlap is spent on construction, practice and observation. An agreed noncritical improvement is deferred; protected service is not borrowed. Later exception handling, updating and possible return to facilitated work remain costs. |
| Attainable choice | Retain facilitated operation for the remaining releases, with the nonroutine reviews later in the window. | If the selected evidence supports the bounded contribution, allocate it to the incoming holder with specified standby support and bring the expert reviews forward if the expert can still provide standby support or qualified cover is arranged; otherwise retain the facilitated operation and its schedule. General capability, sustained independence and total savings remain unestablished. |

The director accepts the additional work and the deferral of a noncritical improvement to try transferring routine scope decisions and bringing the two expert reviews forward. The observation during the unique overlap can still change that allocation; a later observation cannot recover that scheduling opportunity. The potential benefit is the earlier review slot, at the specified additional cost. If the evidence does not support the transfer, the development has incurred its cost without obtaining that benefit. The plan keeps the incumbent feasible even if the candidate fails. A complete current Method result that already supports this handover removes the development work. If the incoming holder or the decisive observation becomes available only after the third-release allocation, the time-specific payoff disappears: retain expert attendance and stop this inquiry for the current window. Preserve the observations for a later use without treating them as an achieved saving.

#### OCE.15:5.3 - Keep account subjects and unlike participation conditions visible

The four-release plan concerns future commitments; the new procedure account concerns a reusable way; the unresolved provider-authorization case concerns one permission claim. They are connected because the plan needs authorized provision and a usable way of coordinating it, not because they are three views of one performed Work. After a particular release actually occurs, accounts of its commitments as performed, recurring contributions and exception decisions may all concern that release Work. Recover that common subject before using the viewpoint relation.

In a professional association, the difficulty may instead be an unresolved editorial contribution: members in several time zones can review a draft but cannot attend a compulsory joint session. Recover which disputed claims the editor needs resolved and which members can supply the relevant experience. Compare written, scoped questions with a live discussion; obtain permitted extracts when the full case is confidential. Return conflicting answers to the editor with their reasons rather than treating majority attendance as agreement. An expired chair's authority cannot be replaced by member participation, so the dependent decision waits for its legitimate holder while permitted review continues. Here written contributions preserve feasible participation across time zones, while the ballot still needs an authorized holder.

Attendance records in either situation support an attendance claim. Decision-bearing contributions, adoption, capability and organization results require their own evidence.

### OCE.15:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| brand-recipe bias | A framework is treated as one admitted universal Method. | Recover reusable contributions, function, status, sources, and situation limits. |
| framework-function collapse | Determinants, process, strategy, evaluation, and outcomes become interchangeable. | Record each item’s function and receiving use. |
| stage-sequence bias | A teaching or project order becomes a lifecycle. | Preserve dependencies, overlap, early stops, and several views. |
| participation-romance | More involvement is assumed beneficial and harmless. | State purpose, authority, protection, burden, missing voices, mechanism, and consequences. |
| resistance label | Capability, authority, resources, incentives, access, mastery, meaning, belonging, participation, or protection collapse into a person defect. | Recover what the participant could see, do or decline at the time. Compare their account with the work, means and consequences of acting (§4.1.1 and OCE.10). |
| static-situation bias | Conditions are assessed once. | Record changed facts and reassessment triggers during change and continuing Work. |
| evidence inheritance | Findings transfer automatically to an adaptation or bundle. | Bind evidence to semantics, population, conditions, alternatives, and window. |
| carrier-as-Method | A playbook, course, tool, canvas, or workshop becomes the Method. | Keep Method, description, carrier, support, Work, and result distinct. |

### OCE.15:7 - Conformance Checklist

- [ ] The result names the receiving OCE use, its sufficiency conditions and any authority or repertoire/candidate branch required for it.
- [ ] Every item retains its identity, status, function, and limits of supported use.
- [ ] Candidate construction explains how the difficulty and evidence select the changed operation, why its results connect, and what defeats or alters that choice; general Method decisions return to the named Core's Method-development family results.
- [ ] A sufficient competent current answer can finish; any addition has a remaining question, full effort comparison and an attainable benefit or explicit accepted trade-off.
- [ ] Situation claims state the relevant facts, their observed or anticipated changes, and what those changes mean for use.
- [ ] Strategy, process model, determinant account, evaluation frame, implementation outcome, and organization result remain distinct.
- [ ] Mechanisms remain hypotheses or evidence-bearing claims.
- [ ] Capability, assignment, permission, authority, access, support, provider commitment, and protection remain distinct.
- [ ] Each project, process or case account retains its direct subject; a common-Work viewpoint claim is used only when that subject is actually shared.
- [ ] Bundles expose overlap, interactions, contradictions, burden, and status.
- [ ] A refresh identifies which basis or use changed and preserves unaffected uses and their history.

### OCE.15:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “Kotter versus ADKAR: choose one.” | Follow each source through the work in question (§4.1, steps 3–6). Which difficulty can its advice explain or remedy, by what means and on what evidence? Compare just the contributions needed, including a combination where they depend on one another (steps 9–10). |
| “Use CFIR as the change Method.” | Use a determinant account only for the bounded questions it answers; choose or construct action separately. |
| “Communication and training handle resistance.” | Identify the condition that defeats the contribution or makes participation unacceptable. Choose a repair for that condition; training requires a learnable contribution to repair. |
| “We tailored the slides, so this is our Method variant.” | Compare what practitioners are to do under the same circumstances before and after the edit. If the reusable procedure or its scope may have changed, use A.3.1.MV (§4.1, step 11). A clearer explanation of the same rule can call for a change to the description or support alone (§4.1.1). |
| “Everyone attended, so adoption and success are proven.” | Use the attendance record for attendance. Establish participation, adoption, capability, retention, cultural or organizational results on evidence specific to each claim made. |
| “The process view is our change Method.” | Recover what the account concerns and the actual way of acting. A diagram of performed work, a future plan and a reusable procedure need not have the same subject. |

### OCE.15:9 - Consequences

The organization can maintain several change Methods for different uses and develop a candidate procedure where the current ways leave a gap. Practitioners see why an item is present, what it can do, which conditions and mechanisms are assumed, and what outcome it can and cannot establish.

The cost includes obtaining the missing organizational knowledge, constructing and explaining the intervention, participant and specialist time, support, qualification, observation, upkeep and displaced work. A competent current way may be cheaper and sufficient. Popular interventions can remain source contributions or candidate accounts; bundles need explicit interaction reasoning; selected candidates can still fail in actual Work. Retaining a supported continuation after a failed candidate is a useful decision, not evidence that the proposed new Method worked.

### OCE.15:10 - Rationale

Organization-change Methods address changing organization relations, affected people and Systems, distributed authority, continuing service, and heterogeneous intervention evidence. These conditions change what practitioners must do. Use Method Engineering and FPF for general questions of Method identity, architecture, qualification, trial, fit, worth, variants, introduction, and culture.

Recover the relations among the Method, performed Work, descriptions, capability, instruments, roles, variants and culture. Describing an organization or a successful work result does not supply a reusable way to change it. The construction follows the receiving dependency backward and tests the proposed actions forward; it keeps a mechanism explanation separate from evidence that the mechanism operated. Project, process and case accounts retain their direct subjects, with common-Work viewpoints as one conditional use. Reconsider the affected operation when its conditions change. Qualify any subsequent claim of capability on evidence of performance.

### OCE.15:11 - SoTA-Echoing

The current choice is to use a sufficient available way directly, and to construct only a worthwhile organizational remainder. [Implementation Mapping (Fernández et al., 2019)](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2019.00158/full), especially Tasks 1–5, already links needs and implementation actors to performance/change objectives, selects methods and practical strategies, develops and pretests materials, and plans evaluation. Its theoretical methods have conditions of use; an action label alone is insufficient. [Warhurst et al.'s 2025 review](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1603178/full), Discussion 4–4.3, adds reported context-sensitive prioritization and reassessment, but also substantial resource demands and insufficient evidence for general effects. Its healthcare-heavy evidence does not establish an OCE procedure's effectiveness.

That is a strong alternative for PumpWorks: a competent implementation practitioner with current Core Method-development results can already obtain the supported handoff or develop an adequate procedure. OCE.15 does not require adding its own construction when that result exists. Where the producer–receiver rule is still missing, sections 4.1.1 and 5.1 make the organizational join explicit: distinguish a scope mismatch from unavailable skill or authority, derive the paired request/return, and alter participation when it defeats service. C.39 and A.3.2.DE supply the general construction and explanation, while C.11.MV supplies the worth decision. The full-work comparison in 5.2 accepts extra development for a timely allocation choice and withdraws it when that choice can no longer benefit.

Keep source meanings local. Implementation Mapping's performance objectives and change methods, a CFIR determinant, an OCE organizational relation and an FPF-admitted Method are not identical because their terms sound alike. Use the source operation for the result it supplies. Check its conditions before connecting that result to another operation. The following sources retain their narrower roles; the 2015 taxonomy and strategy catalogue are historical anchors, not current superiority claims.

| Source | Retained contribution | Boundary and practitioner implication |
| --- | --- | --- |
| Hagl et al., [change-management intervention review](https://doi.org/10.1016/j.hrmr.2023.101000) | Intervention families and ability, motivation, and opportunity-to-contribute mechanisms support repertoire fields. | The synthesis is not a universal sequence; interactions, boundaries, measurement, and consequences remain open. |
| Ekendahl et al., [context-based adaptation](https://doi.org/10.1080/14697017.2026.2638768) | Decision conditions must be assessed and reassessed while change unfolds. | Use the study’s entity/process perspectives to inspect changing conditions; qualify the local adaptation Method separately. |
| Kamarova et al., [behavior and organizational-change synthesis](https://doi.org/10.1002/job.2832) | Mastery, meaning, belonging, and participation counter recipe and “resistance” reduction. | The synthesis is selective and primarily individual-level. |
| Wang et al., [implementation-framework scoping review](https://doi.org/10.1186/s13012-023-01296-x) and Nilsen, [taxonomy](https://doi.org/10.1186/s13012-015-0242-0) | Determinant, process, strategy, evaluation, and measurement purposes must remain distinct. | Use the taxonomies to distinguish functions, then select or construct the Method needed for the local result. |
| Powell et al., [ERIC strategies](https://doi.org/10.1186/s13012-015-0209-1) | Discrete implementation strategies can be candidate contributions. | Determine the required sequence, local fit, and effects for the selected contributions. |
| Damschroder et al., [updated CFIR](https://doi.org/10.1186/s13012-022-01245-0) and Reardon et al., [CFIR User Guide](https://doi.org/10.1186/s13012-025-01450-7) | A determinant framework requires project-specific boundary and construct operationalization. | CFIR is not designed to develop an innovation or specify the implementation process and is not a universal OCE Method. |
| Proctor et al., [implementation outcomes](https://doi.org/10.1007/s10488-010-0319-7) and [ten-year review](https://doi.org/10.1186/s13012-023-01286-z) | Implementation outcomes need named referents and remain distinct from service, client, and organization results. | Causal relations among strategies, mechanisms, implementation outcomes, and downstream outcomes remain weakly established. |
| Current Core Method-development family | General Method results, executable explanation of supplied rules, account-subject distinctions, observation-driven revision and full-effort comparison. | OCE.15 supplies only the missing organizational construction and receiving use; account correspondence and common-Work viewpoints remain conditional. |

Reopen when a source or representative use exposes a materially different domain contribution, framework function, mechanism, situation change, outcome boundary, bundle interaction, or candidate-development need, or when Method Engineering makes an OCE move redundant.

### OCE.15:12 - Relations

- `C.39.MF` supplies Method focus, `C.39.RP` named-use repertoire structure, `C.39.RQ` situational criteria, `A.3.1.QM` individual qualification, `A.3.2.DE` development of an executable explanation from supplied knowledge, `C.37.MP` correspondences across uses of one Method description or candidate account, `A.3.1.WT` trial, `A.3.1.FT` fit/transfer, `C.11.MV` worth, `A.3.1.MV` variants/provenance, while `A.3.1.MI` in FPF Core supplies introduction/observation/revision.
- `C.39:4.2–C.39:4.6` supplies the general recovery, construction, explanation and selective change of operations; `C.39.RO:4` supplies their development beyond one case. `A.15.6:4.0 and A.15.6:4.2–A.15.6:4.4` governs direct account subjects and the conditional viewpoint branch.
- OCE.15 supplies the organizational difficulty and its evidence, the constructed intervention and reasons for its operations and returns, participants and affected Systems, decision-sensitive conditions, authority/capability/support/protection, mechanism hypotheses, separate outcomes, whole burden and change triggers. A domain candidate remains a candidate until the relevant Core Method-development procedure supports qualification for the intended use.
- `OCE.1` supplies organization and contribution; `OCE.2` and `OCE.3` can supply current relations and concepts. Any OCE pattern can request a named-use repertoire or domain candidate.
- `OCE.10` can consume a qualified contribution for participation or target-organization working-culture repair and return observations. `OCE.13` supplies later organization and affected-System observations. Qualify any Method-effectiveness claim against the evidence and intended use.
- `OCE.16` consumes a compatible Method/repertoire result for simultaneous Work. `OCE.17` concerns enacted OCE discipline culture and can supply bounded feedback; use OCE.10 for a participation or working-culture difficulty inside the target organization.

### OCE.15:End

## OCE.16 - Reconcile Simultaneous Organization-Change Work

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** an account of a dependency between changes or of whether the changes can take effect together. State what each affected change can rely on, when, and on which grounds. A single finding can rule out a joint transition if it shows that no allowed arrangement can meet a necessary condition at the point or throughout the period when the work depends on it. To establish feasibility, show how the changes can take effect in time while preserving the choices the parties are to keep (§4). Reuse a finding that already answers the question.

### OCE.16:0 - Use This When

Use this pattern when one organization change may affect another separately managed change by altering a contribution, holder assignment, authority, access path, provider relation, information return, acceptance route, capability-development condition, support interval, or continuing-Work condition, and the relevance of that overlap to the work or a required conclusion needs to be established.

Start when one change alters or proposes to alter an organizational condition that another change may rely on for work, a decision or a conclusion. Identify the relevant interval, including the period a historical claim covers. For a joint transition, identify what must hold across the participating changes in that interval. An initial result may be a question about a dependency, a finding that settles the joint decision, or a request for a contribution still missing.

Do not use OCE.16 merely because initiatives run at the same time, share a dashboard, use different descriptions, or draw from one aggregate resource pool. If the exact question and its consequences for each change are already recoverable, use the direct Method and stop. Use the appropriate professional method and responsible authority for any architecture, schedule, compatibility or allocation decision the dependency requires.

#### OCE.16:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| separately managed change | A proposed or actual organization change with its own subject, intended result, status, scope, owner, evidence and any pending decision. Its effects can still reach another change. |
| organizational condition | A contribution, assignment, authority, permission, access path, provider or support relation, information return, acceptance route, participation condition, capability condition, or other organization relation or condition that a change may alter. |
| consequential dependency | A relationship in which changing a condition can alter another change’s work, a permitted decision or the grounds for a conclusion in the relevant interval. Compare what the receiving work or inquiry needs with what the first change provides or could alter. Identify whether the alteration is proposed or has occurred. |
| participant account | A bounded report from a participant or affected System about an action, demand, consequence, or condition. Use it to locate a possible dependency, then assess any claimed contradiction on evidence about both changes. Establish authority separately if a decision is at issue. |
| qualified cross-change question | A question that identifies the changes, condition and period, the work, decision or conclusion that may depend on it, the relevant participants and evidence, and what is established or still needed. Identify a suitable method and supplier when a contribution is missing. |
| direct Method | A Method whose result answers the qualified question within its stated applicability. For example, C.32.MWA.PP compares ways of using Methods together; an appointment requires the applicable assignment Method and actual authority. |
| per-change return | What an independently established result means for each affected change. Return that account to its commissioned recipient. Actual coordination can also require timely delivery to the parties who must act on it. |
| direct exit | A stop in OCE.16 because no consequential consumer exists, the dependency remains unverified and is reported as open, or the direct answer and its per-change consequences are already available. |

Different project, process, case, architecture, Method, organization, and operating descriptions remain different. OCE.16 asks what work, decision or conclusion in one change depends on a condition another change could alter, and when.

### OCE.16:1 - Problem Frame

Each change can look locally plausible while the conjunction is not. One effort can promise autonomy while another introduces a new approval; a provider or repository transition can retire an evidence-return contribution that another change still needs; two changes can rely on the same holder in action windows that aggregate availability hides; or an authority change can depend on a credential contribution whose own authorization depends on the incoming authority.

The reverse error also matters. Practitioners can infer a contradiction from different language, a programme map, or one actor's prediction even though the direct relations are compatible. Examine the claimed dependency at the action or conclusion where its presence would matter.

### OCE.16:2 - Problem

Separately maintained change accounts often stop at their own boundary. The owner of the alteration sees a completed migration, assignment, or design; the owner of the consuming change discovers the missing condition only during enactment. A central coordination layer can make the problem worse by replacing exact subjects, truth statuses, and authorities with traffic-light summaries.

Where existing coordination leaves this connection unexamined, practitioners can miss an interaction and lose an enabling condition. An added coordination pass can instead duplicate the direct comparison and let a coordination note appear to choose architecture, authority, support, or operating commitments that remain owned elsewhere.

### OCE.16:3 - Forces

| Force | Tension |
| --- | --- |
| Cheap discovery | A possible interaction should be noticed early, while exhaustive pairwise initiative comparison creates disproportionate maintenance. |
| Participant knowledge | Participants often see the consequential action first, while their account can be incomplete, interpreted, or strategically framed. |
| Local autonomy | Each change needs bounded ownership, while local closure cannot silently defeat another change's still-current premise. |
| Several structures | Project, process, case, Method, organization, and operating views can each matter, while no fixed trio or master view applies to every question. |
| Direct authority | Coordination needs a usable return, while comparison, choice, authorization, acceptance, and specialist predicates stay with their direct owners. |
| Timing | Total allocation can look feasible, while consequential actions, access, authority, or support windows still collide. |
| Evidence economy | The probe should be proportionate, while a consequential claim needs more than temporal overlap or a shared label. |

### OCE.16:4 - Solution

*What would one change remove or alter? → Who still needs it, and when? → Could the changes go ahead together or in another order? → Whose evidence, decision or contribution could close the gap? → What may each party now rely on?*

**Which changes can affect one another?** For each proposal list what its adoption, transition and withdrawal would make available, change or remove, and when. From the work that must continue, recover what it relies on before, during and after the change. Include exceptions, restart and reuse of earlier results. Match those needs to the changes by the actual resource, permission, service or fact and its period of use. Collect all claims on a shared condition. Follow the effect of a shortfall into the work that relies on each affected result. An absence of overlap means only as much as the work and dependencies examined.

Establish what the recipient needs to find out or decide about the changes and for which period. For one proposed interface, identify the work that will use the changed condition and establish the dependency. For a joint transition, identify the changes that must work together, their allowed configurations and the conditions their owners must jointly meet. Pairwise compatibility can leave no configuration common to them all. For a condition that must hold throughout, follow the work through each switch. Check, for instance, how staff can retrieve the evidence for a pending case even during migration. If asked for one feasible transition, show how to carry it out. If the owners keep a choice, test all the choices promised to them. Use an already qualified result where it answers the question. If a contribution is missing, use the Method appropriate to that result. Establish what its conclusion or limit means for each affected change. Who needs to receive it depends on the commission and existing duties.

**Try the promises together.** For each relevant combination of demands, place the required actions in the intervals when the performers, equipment and permissions are available. Include handover of unfinished cases. Who must prepare or book before they know which demand will arrive? Use the same preparation or booking across cases that participant cannot yet distinguish. Can the later decisions work together on what each participant will know then? Test both consumption of a shared resource and changes to which alternatives remain possible. Two changes can each leave a way to correct a failure and together remove the last one ([C.32.MWA.TR §4.4](https://fpf.tools/C.32.MWA.TR:4.4)). If a preparation fails, try another booking, source or allocation before ruling out the joint change.

**Who could start?** For each change separate what has to be in force before it starts from what can take effect with it. Follow each unmet prerequisite to the change or outside contribution that could supply it. In a closed cycle where every change needs another to finish first and there is no other source, no member can go first. Even if all start together, none will have finished before the others start. Look for a permitted interim contribution, a change of terms or another sequence with the necessary support. If a condition need only hold at the switch, check whether one joint act could satisfy it. Before requiring a joint switch, try putting the needed support in place first and keeping both ways available while the parties change over. If either can then go first, switching together may still save effort. To recommend a joint switch as the only workable course, show how it could meet the terms and why every allowed way of switching separately would break a condition or lose a promised choice ([Library.Reference §10.1](https://fpf.tools/Library.Reference:10.1)). Use [C.31.IA §4.2](https://fpf.tools/C.31.IA:4.2) for grouping and order, and check the [means to carry out the transition](https://fpf.tools/C.31.IA:4.5). See §5.1.

A working order can answer an assignment to schedule the changes. If the owners retain a choice of who starts, find a feasible continuation for every promised start. For every later choice the owners are to keep, check in advance that each option will still be available then. Follow every such choice to a feasible continuation using only what the next participant will know and can do in time. Recheck at the time of choice if the grounds have changed ([OCE.7 §4.0](https://fpf.tools/OCE.7:4.0)). Where earlier delivery matters, identify the first result someone could use and what it would commit them to ([C.32.MWA.RL §§4.1–3](https://fpf.tools/C.32.MWA.RL:4.1)). Tell the parties relying on the plan which steps must precede others, what each has undertaken and when they can still act. Apply the stated deadline, checking whether action at the limit itself counts.

A named alteration and a plausible consumer action can justify an inquiry. For reliance on its answer, establish the changes, the altered condition, receiving action or conclusion, interval and relevant evidence. Use participant accounts where they can establish otherwise missing work or consequences. Identify a governing Method, an owner or an outstanding condition when the answer depends on one.

#### OCE.16:4.1 - Five-Move Pattern-Use Unfolding

1. **Bind the separately managed changes.** Name each actual or proposed change, its subject, intended result, current status, scope, owner, interval and any next decision. Establish which actual or proposed work each description concerns.
2. **Follow the dependencies the recipient asks about or needs for a decision.** Where does another change rely on this condition, for which work or conclusion and during which interval? For a joint outcome, establish how the necessary settings, capacities or transitions can hold together. Use an existing result that already covers the whole. If the evidence excludes one dependency, report that finding. If one finding settles the decision, check whether any other dependencies still have to be reported.
3. **Qualify the claim with participants and available results.** Use any relevant participant account and distinguish observed fact, current relation, expected consequence, proposal, interpretation, and decision. Use what is already known to examine the named condition, consumer action, timing, effectivity and alternatives. Check what each owner has undertaken to verify or supply (`A.15.9`). For an optional check, weigh what its result could change in the action, the grounds or the permitted use against its full cost (`C.11.DUA`). Return a supported or absent dependency, a compatible difference, an unresolved claim, or a missing fact or owner result with its effect on the proposed continuation.
4. **Use the Method for the required result.** From the question in §4.2, identify the result and who is responsible for it. Before giving that party the assignment, decide what they must discover. If they must find which changes interact, state the question the recipient needs answered and provide access to the permitted records without singling out a pair. If the dependency is already named, say what remains to be established about it. Specify any required procedure and leave the other method choices with the assigned party. Apply the resulting comparison or technical judgement. A choice, acceptance or authorization requires the corresponding decision or rule.
5. **Establish the consequence for each affected change and return the commissioned result.** For each change, state the direct result or limit, what condition would need to be preserved, revised or obtained, who can act and when the finding applies. Return the account to the agreed recipient. When the changes must be coordinated or a standing duty requires notification, provide each entitled party with the information it needs within the relevant decision window and disclosure conditions. Leave unaffected Work on its current basis. If the direct result is missing, return that exact absence and its consequence rather than filling it by coordination language.

Before adding qualification work in move 3, compare it with the **competent current continuation for the same receiving action and window**. Existing coordination may already have found the dependency, consulted the relevant participants, obtained the owner result and made its conditions usable by both changes. Apply that answer. Before closing the work, check whether an owner still owes a separate judgement or notice. For an unresolved issue, name the particular condition or consequence and what its possible answers would establish for the work, claim or decision. Which obligations would remain if the chance for earlier use disappeared? Include that work in both alternatives. If the same check is due either way, compare what is gained and what extra work is needed to obtain it earlier. Allow time for the owner to act on the result (§5).

Price the complete continuations using C.11.DUA and A.15.9. Retain their common operating work, evidence, decisions, support and communication; work already performed to obtain a still-adequate result is neither repeated nor credited as a new saving. For the proposed addition, include participant time, access and evidence recovery, question formulation, the direct supplier's work, interpretation, each change's usable return, upkeep or recovery, delay and displaced work. Compare that addition with what the current continuation can already achieve, including a supported retention or deferral. Which opportunities for use remain? For each benefit at stake, check whether the required contributions, evidence and decisions could reach the recipient in time to secure it. Before counting benefits together, check that the same arrangement can secure them together. The responsible owner may accept extra work or a displaced lower-priority activity for a named timely benefit; that is a trade-off, not proof of lower total cost or better coordination in general. An adequate answer can save a repeated inquiry. A late answer loses the expired benefit. Keep useful evidence, account for outstanding duties and preserve the authority and protection conditions.

#### OCE.16:4.2 - Choose the Method for the Required Result

| Qualified question | Direct route and OCE.16 boundary |
| --- | --- |
| Can admitted Methods or candidate Method accounts be co-used under materially different Work order, allocation, subject/support, provider-access, authority, evidence, burden, description, or cultural relations? | Use C.32.MWA.PP. It can return a relation-only arrangement while every Method remains unchanged and no composite Method is proposed. OCE.16 supplies the missed cross-change input and later per-change return only. |
| How would the proposed organization of work support the use and upkeep of one or more methods? Trace the operations needed for each job and the contributions they depend on. Compare who would perform the work, supply support and keep each method available under each proposed arrangement. Where one change affects another, check which commitments might conflict, who would take on extra work or delay, what they could still deliver and who could agree to the trade-off. | Use C.32.MWA for the prospective organization synthesis and identify what its result means for the changes that depend on it. |
| Would simultaneous transfers preserve each required intervention? | Use [C.32.MWA.TR §4.4](https://fpf.tools/C.32.MWA.TR:4.4) for the combined transfer and §4.5 for taking work back. Return any needed access, retained skill or support to each assignment and check its availability through the switches. |
| What contribution, crossing, position, assignment, permission, authority, access, provision, or enabling relation should be specified or established? | Use OCE.4, OCE.5, OCE.6, or the direct provider, governance, administration, or specialist result. OCE.16 preserves each truth status and authority. |
| How should product or service architecture and organization architecture be coordinated? | Use OCE.7. OCE.16 only reveals a relied-on condition altered by another change. |
| Which whole human, AI, robotic, provider, platform, or hybrid arrangement should obtain a bounded result? | Use OCE.8 to complete and compare arrangements, preserving the distinction between a probe recommendation and an authorized choice. |
| Which organization-change Method or candidate account is available for a named use? | Use OCE.15 and the applicable Method Engineering results for the repertoire, admission, or refresh question. |
| What does current operating Work require, admit, continue, interrupt, prioritize, or return? | Use the applicable current OPS.1-OPS.7 and A.15 results; obtain any missing operating or capacity decision from its direct owner. |
| What authority, safety, legal, financial, security, labor, clinical, service, or capability predicate is required? | Use the applicable rule or competent domain result. Obtain a missing decision or contribution when needed, or identify the specific condition that cannot be established. |

A direct route can need several suppliers. Identify each missing contribution, its source where known and the grounds its use requires. Relate each supplied result or remaining limit to the affected work and return the account to the relevant recipient under step 5.

#### OCE.16:4.3 - Record the Result

| Result position | Required content |
| --- | --- |
| changes and subjects | Independently identified changes, affected subjects, statuses, scopes, owners, intended results, any next decisions, and windows. |
| alteration and consumer | The condition one change has altered or proposes to alter, and the work, decisions or conclusions of the affected changes. For a joint transition, retain the conditions they share. |
| claim qualification | Relevant participant accounts and observed facts; current relation/effectivity evidence; expected consequences; proposals; interpretations; decisions; uncertainty and missing facts. |
| direct route | Applicable Method, bounded question, required inputs, result owner and authority, and any unavailable result. |
| direct result | The governed comparison, relation, authority, operating, specialist, stop, or missing-result return. Do not relabel it as an OCE.16 decision. |
| per-change return | For every affected change, the usable result, preserved or revised condition, any resulting action or stop, validity window and grounds for reconsideration. Identify recipients and delivery conditions where coordination or another duty requires a handoff. |
| continuation and exit | Any further work selected for this question, and the unaffected work that can continue on its present basis. |

A short note in an existing change account can carry the result. Retain what the recipient needs for the finding and any action, including the grounds each party needs to rely on it.

#### OCE.16:4.4 - What Changes in Practice

A practitioner can test a proposed alteration against the action or conclusion that relies on it. Evidence can resolve the dependency, identify it as absent or leave a particular question open. Return that finding, its consequences for the affected changes and any further contribution needed to the recipient entitled to use it. Where coordinated action was commissioned, connect the result to the decisions its authorized recipients must make.

### OCE.16:5 - Archetypal Grounding -- PumpWorks Support Retirement

PumpWorks is considering the OCE.8 hybrid trace probe. Its trial DecisionSubject and trial authority are missing; provider repository access is decided but not effective; protection, recovery, burden, and specialist-safety results remain unresolved. Safety evidence acceptance and the release decision have separate authorities. Engineer-E27's integration assignment and rig access are also distinct from provider access.

Now suppose a separately managed repository-consolidation change proposes to retire the existing Electrical evidence-return contribution when migration is declared complete. The hybrid-trace change may still need that contribution when Engineer-E27 handles a challenged package after the nominal migration date.

Apply OCE.16:

1. **Bind.** Keep the hybrid-trace arrangement change and repository-consolidation change separate. Record their candidate/proposal statuses, owners, scopes, next decisions, and migration, probe, integration, Safety-acceptance, and release windows.
2. **Find one dependency.** Ask whether retiring the existing evidence-return contribution at migration completion can remove evidence needed for E27's challenged-package integration action before Safety acceptance and release decision.
3. **Qualify.** Compare the migration date with the time allowed for a challenge and its resolution under the package terms. Trace what evidence the receiving team could still need and what the migration would leave available. An allowed challenge or an outstanding use after migration can establish a dependency in the plan even if none has yet occurred. Use release history, provenance, repository records and participant accounts to resolve open questions about the work, including which challenges actually occurred. Keep decided-but-ineffective provider access, E27 assignment/rig access, Safety acceptance, release authority, protection, and recovery as separate claims. Check also for later reliance on earlier evidence. If neither a package nor a consequential use of its evidence can cross that boundary, return an absent dependency and exit.
4. **Route.** If the candidate accounts' co-use result depends on first-then order, evidence return, access, authority, or support, C.32.MWA.PP compares retirement at migration completion, bounded retention, qualified replacement, and the incumbent. The authorized decision owner chooses, applying C.11 when a precise choice result is needed. OCE.4 specifies any changed evidence-return contribution; OCE.6 establishes assignment, access, permission, authority, or provision relations; OCE.8 retains the arrangement/probe reroute and protected-condition duties. OCE.16 makes none of those selections.
5. **Return.** Tell repository consolidation whether migration completion can also retire the contribution, what governed retention/replacement condition applies, and what observation reopens it. Tell the hybrid-trace change which evidence-return and access conditions it may rely on, which are still missing, and what stops its probe. Preserve the separate Safety and release decisions.

If C.32.MWA.PP returns bounded retention until challenged packages and acceptance obligations end, use that relation arrangement under the actual decision owner’s authority. If direct owners instead establish a qualified replacement, return that result. Where an option lacks required provider access, protection, recovery or authority, identify that specific limit for each change that depends on it.

A continuing-service question takes the direct service and OPS route. Use OCE.11 for change/service coexistence and obtain the actual coexistence and service results before relying on them. Nominal completion of either change does not prove that the other's premise has survived.

**What could the two changes lose together?** Suppose E27 can find a missing interface either from the old repository or by timely independent reconstruction with Electrical. Assume these are the only ways left. Retiring the repository alone leaves the second route. Reassigning the specialist alone leaves the first. Together they leave neither, even if all the reported links are correct. Retain one route until a qualified replacement works, including on packages already started.

Would a general promise of specialist cover suffice? Suppose reconstruction, support for migration and an urgent service call can all fall in the same two hours. All three demands are known at the start and each can take either hour. Each occupies the specialist alone for the full hour. Every pair fits. The three together require three hours. The service owner can protect the call and the evidence owner can reserve reconstruction if the migration owner can move support to a later qualified interval. Confirm that the old repository or the reconstruction route stays usable throughout. If support cannot move, seek cover or defer the dependent change. An earlier notice alone cannot create a third hour.

**A sufficient current answer.** Consider a conditional continuation of PumpWorks, not a claim that the initial hybrid probe has become admissible. Suppose ordinary coordination has already obtained an effective owner decision to retain the existing Electrical evidence-return contribution for the two named challenged packages and their acceptance obligations. Its scope, covering assignments, access, service protection and recovery are current. E27's ordinary integration and the separate Safety and release decisions have their own qualified basis; the hybrid trial's missing conditions remain missing. The result already says: repository consolidation may complete migration but must not retire this contribution while either package still consumes it; the consuming change may rely only on the named existing return and must reopen the question if package scope or support conditions change. Apply that result in the two existing change accounts and finish.

**A remaining question with a useful window.** Now suppose that, before the second package's integration, a newly supplied package record suggests that its Electrical evidence was fully transferred and no further Electrical return is needed. The old retention decision remains a safe sufficient continuation, but this new record does not itself establish the narrower absence of dependency. A technical owner must qualify evidence scope and configuration, and the support decision owner must apply any resulting change to the actual reservation. A separate, already authorized fault-isolation appointment could use the Electrical specialist assigned to the second package's Thursday coverage and an available instrument slot that day, if the second reservation is released by Tuesday noon. Its qualified result could inform Friday's design review; the accepted current plan instead performs the appointment in the next agreed slot and revisits the provisional design conclusion afterwards. Neither plan violates the supplied safety or continuing-service conditions. The owner must judge the value of receiving that information before Friday’s review.

| Continuation for the same two-package window | Complete work and consequence |
| --- | --- |
| Apply the adequate current retention result | Preserve both reservations and the qualified Electrical response whenever the packages require it. Use the existing owner updates and per-change communication; perform the fault-isolation appointment in its later agreed slot. This achieves the supported joint continuation without new qualification work and is an acceptable finish. |
| Add a bounded qualification of the second package now | Inherit the same current result and keep both reservations until a governed change is effective. The package originator and E27 reconcile the new record with the requested configuration; Electrical and the technical evidence owner examine the exact remaining return obligation. Include recovering accessible records, formulating the question, obtaining the owner's answer, interpreting its limits, updating both change accounts, communicating the effective reservation and maintaining the stop/recovery condition. If a new co-use choice remains, C.32.MWA.PP supplies that comparison and its effort is part of this line; if the existing conditional result already decides it, do not repeat C.32.MWA.PP. The support owner then obtains any necessary changed assignment or provision result. |

Both lines retain the underlying package evidence and integration, separate Safety and release work, actual needed Electrical support, access, protection and recovery. For this constructed choice, the relevant records and owners are available before Tuesday noon, and the extra work can be accommodated only by deferring a noncritical documentation improvement. The responsible owner accepts that deferral and the extra participant/supplier work for the possibility of obtaining the fault-isolation result before Friday's review. The evidence question can be settled within that window; its answer remains open. A negative or unresolved answer keeps the second reservation, loses the early appointment and still incurs the work already performed. This choice establishes no net time saving, effectiveness advantage or new capability.

If a current qualified answer already establishes the second package's condition, apply it and its authorized consequences without the added inquiry. If the records or owner can return only after Tuesday noon, the Thursday slot cannot be recovered by that inquiry: retain the adequate continuation, remove the expired Friday payoff from the justification and do not commission this addition for that purpose. Preserve the late record for a later question if useful. Use a competent coordinator’s answer directly if it can supply the same timely qualification and return. Any reduced reservation still requires the actual owner's result, and none of these returns makes the hybrid trial's missing access or authority effective.

**What if the same check is due anyway?** Suppose the migration agreement requires the technical owner to confirm the second package’s status by Wednesday even if both reservations stay in place. A Wednesday answer will meet the agreement and still leave Thursday’s specialist committed to coverage. Could the technical owner establish that the second package no longer needs coverage and the support owner make the release of that reservation effective, both by Tuesday noon? Compare the extra work and disruption of bringing the check forward with the value of a possible earlier appointment.

For this appointment, use §4.1 to compare the two dates. Wednesday remains the deadline for the owner's duty. Tuesday noon limits the benefit of doing the check earlier. Losing Thursday’s appointment does not cancel the duty. A confirmation that already met the agreement on Tuesday discharges that duty.

#### OCE.16:5.1 - Unlike Transfer -- Distributed Standards Association

A distributed standards association changes its credential issuer while also changing elected committee-holder assignments. The issuer proposal expects authorization from the incoming elected chair; the election proposal assumes voters receive new credentials before the ballot that establishes that chair. Independent member organizations, bylaw authority, current term expiries, and credential and ballot obligations remain distinct.

OCE.16 binds the two proposal accounts and asks one consequential question: does the ballot action lawfully depend on credentials from the new issuer during a window in which that issuer itself lacks authorization? Participant accounts can expose the cycle, but the supplied bylaws, current authority relations, credential evidence, ballot rule, and term windows qualify it.

Use C.32.MWA.PP if the proposal Methods or candidate accounts require a different order, support or authority arrangement. Use OCE.4 and OCE.6 for the credential contribution and its enabling relations. Apply the governing bylaws and any required governance decision. If a lawful sequence is available, identify it and the authority for any interim action. If the bylaws permit no interim participant and each step requires completion of the other, neither step can be first. Issuing the credentials at the instant of the ballot would still leave the prerequisites unmet (§4). Return that conflict to both changes.

Return the governed credential condition to the election change and the governed authorization/order condition to the issuer change. When an already authorized independent secretariat can continue narrowly, its decision owner may retain that contribution through the named credential and ballot obligations and move cutover afterwards. When no such permission exists, return the exact missing authority and affected continuations to both changes.

### OCE.16:6 - Bias-Annotation

| Recurring bias | Likely drift | Repair |
| --- | --- | --- |
| local-completion bias | One change's milestone is treated as closure of another change's premise. | Test the altered condition against the receiving work that relies on it. Establish what each change can rely on and make the handoffs required under step 5. |
| simultaneity bias | Overlapping dates are treated as a dependency. | Name the exact altered condition, consumer action, consequence, and interaction window. |
| inconsistency literalism | A participant's inconsistency claim becomes an objective contradiction. | Preserve the account, then test current relations, evidence, interpretation, and authority separately. |
| resistance attribution | A challenged conjunction is dismissed as opposition to change. | Ask what organizational prescription, action, burden, authority, or support condition the participant identifies. |
| aggregate-capacity bias | Total FTE or team count is treated as proof of feasible participation. | Inspect exact role demands, consequential actions, access, timing, informational benefit, and burden. |
| programme-superiority bias | A central view silently chooses for direct owners. | Route each substantive question to its governing Method and return its result without new authority. |
| artifact inflation | A cross-change table or dashboard becomes a control structure or compatibility certificate. | Keep the note as ordinary decision-support content and recover actual subjects and relations. |
| duplicate-decision bias | OCE.16 repeats C.32.MWA.PP or an OCE comparison after routing. | Use the comparison where it settles the question. Return what it means for each change. If action requires a choice, establish who can decide and apply only a decision in force. |

### OCE.16:7 - Conformance Checklist

- [ ] Each change, subject, status, owner, scope, result, relevant window and any pending decision is independently identified.
- [ ] The result identifies the alteration or proposed alteration and the work, decision or conclusion it could affect, or gives the grounds for excluding the claimed dependency.
- [ ] Participant accounts, facts, relations, expected consequences, proposals, interpretations, and decisions remain distinct.
- [ ] The evidence supports the claimed dependency, its absence or the specific limit on determining it.
- [ ] The selected Method answers the required question under the stated conditions; its result owner is identified before substantive alternatives are compared.
- [ ] C.32.MWA.PP owns Method/candidate-account co-use, including unchanged-Method relation-only arrangements.
- [ ] Any architecture, compatibility, approval, acceptance, priority or capacity result identifies the rule, evidence or responsible decision that establishes it.
- [ ] The account establishes what the result or outstanding uncertainty means for each affected change. The result is usable by its commissioned recipient. Any delivery required for coordination or under a standing duty is established on its own grounds. Unaffected Work keeps its current basis.
- [ ] The answer covers the commissioned dependency or joint transition. One interface can settle the joint decision if its result entails the answer. An incompatibility at one required interface can rule out a proposed transition while other interfaces remain open. A request to identify all dependencies requires coverage of that set.
- [ ] Joint reliance covers simultaneous calls, choices left to separate owners, preparation before a decision is known and the interventions left available after all the changes.
- [ ] When considering additional work, include what is already due in both alternatives. Compare their full costs. Can the owner still obtain the benefit in time to justify the added work?


### OCE.16:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “Put every initiative in the reconciliation matrix.” | For a question about one dependency, follow the altered condition to the change that uses it. For a joint transition, check what must remain available together through each switch and whether the participants can still exercise every choice promised to them (§4). Stop when the grounds settle the requested findings and any decision, or state what further evidence would be needed if inquiry stops earlier. |
| “These two plans use different language, so they conflict.” | Recover the actual subjects, relations, action, condition, and window before asserting dependency. |
| “OCE.16 selects the combined arrangement.” | Route Method/candidate-account synthesis to C.32.MWA.PP and organization relations to their direct OCE or domain owners. |
| “The programme owner can waive the missing access.” | Establish who may use the resource and when. Seek any missing permission from those entitled to grant it. Check separately whether the participants can gain access in time and what the provider or security team still needs to do. |
| “The person has capacity across the quarter.” | Inspect the consequential action windows, assignment, access, authority, burden, and support. |
| “Migration is complete, so old support can end.” | Establish which remaining work still relies on the condition and who must receive the direct result for the authorized transition. |
| “The dashboard is green, therefore the changes are compatible.” | Trace the green mark to the checks that set it. Check what changed, who decided what and which permissions, support and resources were actually available when needed. Test the affected work together, including any promises and choices that must remain open (§4). |
| “Create a new coordination body for every interaction.” | Use the existing owners and Methods; establish a new organization relation only through its direct design and authority results. |

### OCE.16:9 - Consequences

A practitioner can discover an interaction before one change removes another's premise, challenge an alleged inconsistency without dismissing the participant, reach the correct direct Method, and preserve the result across local change boundaries. Several authorities and unlike structures remain visible.

The qualification has a real cost: participant and supplier attention, evidence recovery, interpretation, usable returns and later upkeep can exceed the work of applying an adequate current answer. Keep shared operating and support work in both continuations. The PumpWorks addition accepts this extra work and a deferred improvement for a possible earlier diagnostic result; the result concerns that appointment window. When that receiving opportunity expires, its justification expires too. The Method can also end with an unsupported dependency, a missing fact or an unavailable owner result, preserving the competent current continuation where its conditions still hold.

### OCE.16:10 - Rationale

The difficulty addressed here is finding a consequential dependency and returning its resolution across separately managed changes. C.32.MWA.PP already compares Method and candidate-account co-use through order, allocation, support, access, authority, evidence, burden, and other decision-changing structures, including relation-only arrangements with unchanged Methods. OCE.4-OCE.8 and direct domain Methods already own contribution, assignment, enabling, architecture, and arrangement results.

Competent coordination may already have identified the dependency and returned a usable answer to both changes. A new fact can open a narrower question. Compare what a timely answer would let each party do with what is possible already. Once the opportunity passes, that gain can no longer justify extra work. Keep any inquiry or notice still due. In §5 this distinguishes the value of releasing support early from the duty to check whether the package still needs it. The comparison, the decision and the work to carry it out each need their own grounds.

### OCE.16:11 - SoTA-Echoing

For the question **what further work is worth doing before one change alters a condition another uses**, the selected line is direct use of adequate current coordination and owner results, with OCE.16's bounded entry and return only for the unresolved connection. The serious alternative is competent existing coordination, including dependency-aware portfolio practice in its applicable setting. Its sufficient answer wins in the first PumpWorks continuation. In the changed continuation, the still-unqualified second-package obligation could affect a usable Thursday appointment; the additional work is selected only under the stated availability and deliberately accepted deferral, while retention remains feasible. Use this comparison in move 3 before commissioning the extra work.

| Source | Retained contribution | Boundary and practitioner implication |
| --- | --- | --- |
| Kanitz, Huy, Backmann and Hoegl, [No change is an island](https://doi.org/10.5465/amj.2019.0413) | Interacting changes can generate cognitive, normative, and procedural inconsistency judgments beyond a simple resource collision. | Inspect joint demands and organizational prescriptions. The primary abstract supports recognition of possible inconsistency; qualify local causal and effectiveness claims with further evidence. |
| Skov and Lê, [Resisting by not resisting](https://doi.org/10.1177/00187267241248529) | Actors can construct relationships and inconsistency claims between mandated changes. | Test the claimed dependency and underlying condition; neither dismiss it as resistance nor accept it automatically. Use the abstract for this recognition question; a motive diagnosis requires its own qualified evidence. |
| Rishani, Schouten and Hoever, [Navigating multiple team membership](https://doi.org/10.1111/spc3.12899) | Membership, time allocation, and variety are different, with heterogeneous relations to effectiveness. | Inspect actual role demands, action windows, informational benefit, and burden. No universal team-count or utilization threshold transfers. |
| Zhang, Li, Zhang, Deng and Yang, [Time the Surge](https://journals.aom.org/doi/abs/10.5465/amj.2024.0522?af=R) | Non-coinciding project portfolios and shared external overlap make timing of team activity consequential. | Probe whose actions coincide rather than using total allocation alone. Use the primary abstract to recognize a timing question, then obtain a schedule qualified for the actual work. |
| Martinsuo and Ahola, [Multi-project management in inter-organizational contexts](https://doi.org/10.1016/j.ijproman.2022.09.003) | Inter-organizational multi-project settings alter strategy, resource, governance, and learning questions. | Challenge one-firm authority assumptions. Use the conceptual primary abstract to recognize interorganizational questions; obtain the applicable authority and Method from their owners. |
| Fischer, Marcus and Röglinger, [A portfolio management Method for process-mining-enabled improvement projects](https://doi.org/10.1007/s12599-024-00906-2), §§4.1–4.2.5 | Adopt as a serious current comparator: dependency-aware selection is connected to implementation, resource consequences and feedback to responsible owners. | Use its sufficient applicable result directly, not only for a selection label. Its process-mining project setting bounds transfer; the added OCE question must still earn its full price. The source does not establish OCE superiority or association authority. |
| [C.31.IA §§4.2–5](https://fpf.tools/C.31.IA:4.2) and [C.32.MWA.TR §4.4](https://fpf.tools/C.32.MWA.TR:4.4) | Use the order and transfer tests when a portfolio choice still leaves the individual owners' freedom to switch or intervene unresolved. | In §5, checking just the pairs would miss a joint shortfall. Limit further comparison to changes that can affect the same commitment or means of intervention, including through other work. Reuse a qualified joint result. |
| Current Core Method-development, OCE, OPS, A.15, C.32.MWA, and C.11 results | Supply the substantive Method-co-use, organization, operating, Work, synthesis, and decision results. | Use OCE.16 for discovery, qualification, access to the direct Method, and per-change return; use the relevant source for a missing fact or seek a needed decision from its authorized holder. |

Reopen the addition when an adequate answer becomes available, its full burden changes, or its useful window is missed. Reopen the retained pattern when a direct supplier or existing entry supplies the same recognition, qualification, and per-change return at comparable effort; representative use finds no missed interaction that affects the work, a decision or the grounds for a required conclusion; a new source defeats the consequential-action probe or participant/evidence boundary; or changed Core Method-development, OCE, OPS, or domain results make the route or promised use false.

### OCE.16:12 - Relations

- [FPF C.32.MWA.PP](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) owns Method and candidate-account co-use comparison, including relation-only arrangements with unchanged Methods. OCE.16 supplies a qualified cross-change input and per-change return.
- [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) owns prospective practice-architecture synthesis after relevant structures and subjects are selected.
- [OCE.4](#oce4---design-an-organizations-contribution-architecture), OCE.5, and [OCE.6](#oce6---establish-holder-assignments-and-enabling-relations-for-organization-change) own contribution-design, position, assignment, and enabling-relation results. [OCE.7](#oce7---coordinate-product-or-service-and-organization-architecture-decisions) owns paired product/service and organization architecture decisions.
- [OCE.8](#oce8---compare-human-ai-robotic-and-provider-arrangements-for-the-same-organizational-work-result) owns whole same-result arrangement comparison and its comparison, recommendation or authorized decision on selection, probe, rejection or redirection.
- OCE.15 supplies a compatible named-use Method/repertoire result. OCE.16 does not repair or admit it.
- [The current Operations Management Principles Framework (OPS)](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md) supplies currently available operating results. A.15 supplies general Work distinctions and decisions. C.11 and direct domain governors own choices.
- Use OCE.11 for its change/service-coexistence Method; OCE.16 does not supply that Method's actual result. Use OCE.13 to compare wider organization-change consequences, OCE.14 to revise an organization relation within its authority and effectivity limits, and OCE.17 to examine continuation of OCE practice. For a missing service, professional or provider condition, use applicable evidence or identify the contribution still needed. Seek an authoritative decision from the party able to give it.

### OCE.16:End

## OCE.17 - Continue and Renew Organization-Change Engineering Practice

> **Type:** Method pattern
> **Status:** Stable
>
> **Primary working result:** a bounded account of which organization-change practice continues, under what conditions and on what evidence, or a specific limit on establishing its use. When a response is needed, identify the grounds for retention, an intervention or a request to the responsible contributor.

### OCE.17:1 - Problem frame

**Use this when** an organization-change practice seems to be spreading, fading or changing among practitioners, and that difference matters to their next work. A case group still teaches “organization mapping”, yet its members now submit charts without recovering who supplies an input, who uses it and who can decide. Elsewhere the old name disappears, but practitioners still make those distinctions in real cases. The useful question is what continues in the work, not which label survives.

Start with the claim about the work and the period it covers. For a claim about use, compare the proposed OCE move with the action and result recoverable from the work. For a claim that practitioners had no opportunity to use it, establish the eligible work and access in the period. A complete account of assignments may settle that question directly where only assigned cases qualify. Where practitioners can start on their own, also look for occasions in their permitted work, including cases they never submitted for review. Where the question concerns continuation beyond this episode, examine how another practitioner could encounter, attempt, criticize and continue the practice.

Continuing organization development is the wider concern. This Method covers the cultural continuation of **Organization Change Engineering practice across practitioners and work settings**. Its subject is the practice and the relations through which it is transmitted, recognized, selected, enacted, retained or lost. Establish any claim that a practitioner population forms an organization, System or capability holder on the relevant relations. A Method is a reusable way of obtaining a result or maintaining a required condition. To recognize a practice that keeps a service available, identify the work that relies on it and the periods it must cover, even when nobody calls. Distinguish the Method, the account of how to apply it, the file or handout carrying that account and a particular occasion of use. The account and its carrier can help someone teach the Method.

The first useful result may be “the operative practice continues under another name”, “the recognition rule rewards the wrong result”, or “there was no suitable opportunity to observe use”. An intervention can follow where the result identifies a continuing need and an authorized response.

**Use another pattern when** the question is the working culture of the organization being changed: OCE.10 supplies that branch. Use OCE.15 when the reusable OCE Method or repertoire itself needs repair. A person's learning target without a cultural-continuation question belongs with HCD or the qualified learning provider. An adequate current continuation account and the qualified help already supplying the needed practice can simply be used.

### OCE.17:2 - Problem

Practice can disappear while its carrier thrives. People attend events, repeat a vocabulary and fill the expected forms, but no longer obtain the result that made the practice useful. Conversely, a changed tool, title or teacher can hide a practice that remains effective for its bounded use.

A generic response -- more communication, more training or tighter compliance -- misses different causes. A newcomer may misunderstand the move, lack permitted case access, be rewarded for another result, have insufficient support, or correctly reject a Method whose conditions no longer fit. Treating all these cases as loss of skill burdens people and can spread the wrong practice.

The practitioner needs to identify the operative variant and the relations on which its use depends. Preserve competing explanations and use observations of later work when the claim concerns continuation.

### OCE.17:3 - Forces

| Force | Tension |
| --- | --- |
| Recognizable practice | Shared names help people find one another, while changed names and tools can conceal continuity or difference. |
| Evidence at working scale | One real case can reveal a useful gap, while one case cannot represent a whole profession. |
| Transmission and opportunity | Good explanation matters, while access, permission, time and suitable work determine whether it can be attempted. |
| Recognition and participation | Peer judgement can sustain useful distinctions, while prestige, compulsory participation and rewards for appearances can suppress them. |
| Continuity and renewal | Retaining a useful variant saves effort, while preserving a harmful or obsolete one defeats the purpose. |

### OCE.17:4 - Solution

Identify the OCE operation in the work and trace the conditions relevant to the question about its use, retention or loss. Use a sufficient account directly. If a change is required, select a response that addresses the condition supported by the evidence. To establish continued use, examine a later suitable occasion.

An apparent difference between the claimed practice and one observed OCE episode is enough to begin. Establish evidence appropriate to the claim. A claim about one later use needs its case evidence; a claim about a population, lasting retention, learning or intervention effectiveness needs additional evidence suited to that claim. These are not interchangeable levels of confidence in one fact.

#### OCE.17:4.1 - Recover the operative variant from real work

To find a suitable episode, take a distinction the practice is meant to supply and look for work where overlooking it could matter. To check whether there was any opportunity, start with the cases each practitioner could encounter, independently of the method name or the products they submitted. Check what evidence covers those cases and which they had the time and permission to tackle. Examples include bounding the changed organization, recovering an actual contribution crossing, comparing organization concepts, distinguishing appointment from authority, protecting continuing service or revising a relation after adverse consequences. Name the receiving result: what use did the contribution need to support, and for which recipient?

Inspect the permitted work products and, where needed, a work observation or the practitioner's explanation. Establish the difficulty, the distinction used, what was done and what result the recipient could use. Consult the practitioner where their account would supply a missing ground. For an OCE.2 case, “we drew the process” is not yet the answer. Recover a particular input, its supplier and user, the occasion of its use, and the evidence or decision relation that mattered.

Compare that occurrence with the relevant OCE Method and any declared local adaptation. Keep three possibilities open: the same operative move in different words; a genuinely different variant; and a familiar name with no evidence of the required move. A missing account can also be an observation gap rather than an absent practice. Use available evidence that distinguishes them or report the remaining limit. Arrange any required observation within the permitted scope. Seek an additional one when the gain warrants the work.

Assess whether the work supplies the OCE result its recipient needs. If a short conversation and work trace make the relation recoverable, a missing chart does not defeat the result. If a polished chart cannot support the receiving decision, its presence does not supply it.

#### OCE.17:4.2 - Trace how another practitioner could continue it

Find out how the practitioner could encounter the move, for example in a colleague’s work, an explanation or a worked case. Trace how far they could get towards using it. Check which sources, counterexamples and help were available and which they actually used. Compare that with what their own attempt required, including time, permission and evidence access. Check who could challenge the result and which contribution the feedback rewarded. For the next case, try the same steps with the support that would still be available, for instance after the mentor leaves.

Distinguish exposure, understanding, an authorized opportunity, an attempted use, repeated use and later retention. These can have different evidence and different owners. A case bank can remain accessible while no one has time to use it; an excellent teacher can leave behind no recoverable explanation; a practitioner can understand a move but lack permission to inspect the receiving organization's work.

Inspect a supported instance alongside the doubtful one when that contrast could change the explanation. Use a relevant peripheral, dissenting or departed participant’s account when the missing experience could change the explanation. Where it is unavailable, state which conclusion is limited.

Keep observed cultural selection separate from the group's decision about an intervention. Practitioners may copy a prestigious example despite the facilitator's choice, or retain a useful variant without a central decision. A claim that the practice is better requires a comparison on the result that matters to the receiving work.

#### OCE.17:4.3 - Distinguish the difficulty before choosing a remedy

Identify which explanation matters to the requested finding or to the next work. Use the available evidence and check which comparisons are required. For another comparison, ask whether its possible results would improve the intervention or the grounds for the finding enough to justify the work.

| What the case suggests | Discriminating next move |
| --- | --- |
| An account or example hides a distinction the work needs. | Recover the distinction from the work (§4.4). Can the practitioner make it from the explanation before seeing the case? If the Method supplies the answer, repair where the account loses it. If the Method lacks that step, use OCE.15. |
| A practitioner encounters the right account but interprets it differently. | Would the readings lead to different work, choices or grounds? Trace each to the next decision using the Method and the intended use (§4.1). To learn which reading the practitioner used then, look for evidence of that work. For a remaining question about present understanding, an explanation or a fresh attempt on permitted material may help. Establish whether anything needs correcting before choosing support. |
| No suitable case, access, permission or work interval exists. | Report the missing opportunity or enabling condition. Where provision is needed, take the specific question to the party able to supply it. |
| Recognition rewards a completed chart or fluent vocabulary. | Compare the rewarded product with the contribution, alternatives, authority or consequence result its recipient actually needs. Inspect what participants reasonably optimize. |
| Workload, support or protection makes the practice impracticable. | Use available workload, service or protection evidence. Obtain a missing result where it matters to the action or conclusion. |
| A previously qualified practitioner appears unable to perform the move. | For a question about a person, use HCD.3 when distinguishing a capability gap from access, current work conditions, adaptation or what was actually done could improve the answer or change the next action. |
| The Method no longer fits the problem or causes unacceptable consequences. | Return the problem, failed move, conditions and evidence to OCE.15 and the applicable Method Engineering work. Do not propagate a replacement before its qualification. |
| Later use cannot be observed. | What can still be established from the available evidence? A complete account of eligible work may rule out any opportunity (§1). State what remains unknown and identify any permitted way to find out. Failure to observe a later use alone leaves continuation and loss open. |

Several explanations may apply to the same episode. A report of difficulty is evidence of that report; its proposed explanation may still need support. Stronger causal reliance uses the appropriate C.28 and professional result.

HCD.3's observation-first use of E.23.CAE can help separate an apparent loss from changed conditions or access when its stated conditions hold. Its result is a qualified human target, non-training return or unresolved differential, not a cultural verdict. E.23.CDI contributes to separately qualified development and transfer uses. Obtain any missing intervention, assessment or learning result from the appropriately qualified provider.

#### OCE.17:4.4 - Change the practice relation that matters

Begin with the receiving OCE result, the practitioners and cases that need it, its usable window, and the actual authority and access. Recover the strongest available continuation. Qualified current help may already compare cases, explain the consequential move, correct an example or peer-recognition question, adapt support and inspect later work. Include the support the current arrangement actually provides when comparing it with a proposal. If an adequate answer and the needed continued provision already exist, use them and finish this question.

Name only the contribution still unavailable under those conditions. For example, a competent provider may supply the needed case result while no qualified help is obtainable during a short observation window. That case raises a question about availability during the observation window. Keeping the current arrangement, obtaining another contribution and developing a participant can remain different responses. C.36.RP:4.2–C.36.RP:4.5 explains how to locate and obtain the missing contribution; use the relevant OCE or qualified human-development Method for its actual performance.

Compare the full work needed to supply the same receiving result in each continuation. Keep the ordinary OCE case work, service protection and qualified support in both lines. Follow what each additionally asks of the case owner, practitioner, helper and later recipient: obtaining and protecting material; preparing and explaining the relevant case; designing and performing critique or a recognition change; arranging the later opportunity; interpreting its result; and keeping the necessary help and explanation available. Credit an existing usable result without charging its reconstruction again. Include displaced work, the timing of the burdens and who can accept them. Two inspected cases do not price the response that follows.

Choose an addition only for a useful difference it can attain in that window. Check that those bearing the extra burden accept the trade-off. A possible earlier clarification can justify more preparation without making the whole response cheaper or establishing that it will work. If current provision already gives that clarification, cancel duplicate work. If permission, support or the opportunity disappears or arrives too late, remove the dependent payoff and retain the adequate continuation, supported observations and useful partial material. Reopen only a later use that gives the remaining work a reason.

Use an existing response when it addresses the established difficulty. If it falls short, consider materially different ways to supply the missing contribution. The following moves apply under different conditions.

When an account or example may obscure the method, start from what the recipient needs to work out. Which operation do they need to recognise, perform or devise? Set the example aside. From the explanation, the practitioner’s expected skills, available evidence and authority, derive what the practitioner could do. For an account of a handover, how could they identify the contribution, find its source and judge what the recipient can rely on? Leave open any choice they must make. If a worked case supplies a missing step, recover why it works, how to choose it in another case and when to reconsider it. Put those grounds where the practitioner first needs them ([E.8 §4.2.1.1](https://fpf.tools/E.8:4.2.1.1), and [C.47 §4](https://fpf.tools/C.47:4) for a mathematical method). Then check what the example helps them see. Where possible, let practitioners compare the example with actual work as part of learning or critique. If they need to learn to make the comparison, let them try before you explain the difference. If their job includes finding where to apply it, how could they recognise a promising occasion before someone chooses the work for them? Give any help that cannot wait. To establish what practitioners noticed independently, use evidence from before the help revealed it. Leave the judgement open where that evidence falls short.

To look for a counterexample, ask what information, authority or help the recipient would need. Keep what the account makes available and vary a condition it leaves open. Could that prevent the recipient from acting in time or from justifying a conclusion? A supplier could keep the same title and lose permission to release the evidence. Could the practitioner discover the loss before committing the next team? Include other sources they could use in time. Check that the variation fits the work. A constructed case can challenge the explanation or example. To say what practitioners did, use actual evidence.

If a needed distinction was missing, restore it and its grounds. From the original question follow the revised reasoning through the work it serves, including unchanged instructions. Would later readers still be able to act if a premise changed? Preserve the exact source and any counterexample. Arrange a later opportunity when practice or assessment calls for one. See §5.1 for a case in which the same chart could satisfy the group’s recognition rule and still leave the practitioner unable to trace a contribution.

For misdirected recognition, change what the group asks contributors to show. A case can be recognized for tracing an actual contribution, exposing an authority limit, comparing serious alternatives or preserving conflicting consequences. Let practitioners challenge the judgement and show why a different form still supplies the result. A facilitator's permission to change peer feedback is not authority to change an employer's appraisal, credential or pay rule.

For a single-mentor dependency, compare continuing qualified provision with making another contribution obtainable. If another practitioner will supply the contribution, establish their availability and make the case, including grounds for accepting or rejecting the plausible alternatives, usable by them. Check who has actually undertaken the support work and whether that agent is capable and available when needed. A handover can connect an already qualified person to unfamiliar case material; it is not by itself evidence that a new capability was learned.

For an obsolete or defective Method, retain the problem evidence and return it to OCE.15. If the direct Method already contains the needed branch, repair its transmission rather than inventing a new variant. If it does not, a cultural intervention cannot supply the missing reusable answer.

Select a response only within the actual authority and participation conditions. Qualified learning, facilitation, human assessment, employment, service and protection results remain with their direct providers. For a case discussion, identify which explanation, critique or contribution it supplied.

#### OCE.17:4.5 - Perform the intervention and look beyond the event

If an intervention is selected and authorized, use the commitments, lawful evidence access, work opportunity and support already available, and obtain any missing qualified contribution. Separate what was agreed from what was done. Record the actual case discussion, changed example, recognition decision or support contribution at the detail needed for later interpretation.

For a continuation claim, inspect applicable evidence from a later suitable opportunity or obtain the observation that is still needed. Compare the practitioner’s work with the required move and the result the recipient needed (§4.1). For independent recognition, check what the selection and preparation of the case already revealed. Look for the practitioner’s choice and grounds before any further hint. In a new observation, let the practitioner try first where the work permits. If help has to come earlier, limit the finding to what was observable. Choose a case without the original initiator, or with a changed condition, when that contrast matters to the intended continuation claim. Do not require every case to be unassisted: assistance may be a legitimate part of the practice, but its contribution must remain visible.

An event attendance record supports attendance. A later case can support a bounded enactment claim. Learning, transfer, lasting retention and the causal contribution of the intervention each need their own qualified evidence. If there was no permitted opportunity, the next result is an opportunity gap, not evidence that teaching failed.

For an intervention that was carried out, check its burden alongside the observed results. Did additional case work displace service, expose protected information, discourage dissent or shift the burden to an unsupported practitioner? Check the effects against the service obligations, protections and participation terms in force. Stop or narrow the affected intervention if it cannot respect them.

#### OCE.17:4.6 - Return the supported continuation and its limits

State which operative variant, practitioners, cases and period the account covers; what was observed; what remains inferred or missing; what, if anything, changed in transmission, recognition or support, and any decision or further observation the receiving use requires. Ordinary work can use a short note with the relevant case references.

Return a specific reusable-Method problem to OCE.15: the failed or adapted move, receiving OCE result, conditions, evidence and surviving alternatives. Return an organization's participation or authority question to that organization's actual owner and the applicable OCE pattern. Keep a human capability question with the qualified HCD or professional result.

A supported finding of continued use can finish the inquiry. Where a disposition is sought, retain a useful variant under its relevant conditions. Revise the account when a later case defeats its scope, a source changes the relied-on move, support disappears, a new burden is found or the practice is no longer needed. Keep the conclusion within its supported practitioner, case, and time scope; any wider standard requires a separate basis.



### OCE.17:5 - Archetypal Grounding

#### OCE.17:5.1 - Eight practitioners and a disappearing label

In this example, eight OCE practitioners from three organizations share a case collection. The collection's “organization mapping” label is disappearing. The set of practitioners is not asserted to be one System.

The supplied material includes permitted case extracts, the group's current example and recognition questions, and explanations from the practitioners. The current OCE.2 Method supplies the reusable move being examined. The case group's permission covers peer discussion of the permitted material, not employment decisions.

| Supplied case evidence | First result of the comparison |
| --- | --- |
| Four practitioners' cases, under a different title, recover actual input supply, its receiving use and the relevant decision authority. | The operative OCE.2 move is observed in those cases despite the label change. |
| Two newer cases contain filled charts but do not recover the consequential evidence crossing. Their explanations do not yet supply the missing relation. | There is a bounded practice gap to investigate; neither population-wide loss nor an individual incapability is established. |
| Two practitioners had no suitable permitted case during the period. | Use is unobserved for them. Their absence from the case set is not a failed attempt. |

The facilitator compares the chart-only cases with a usable one. In the usable case, an engineering decision-maker uses a particular maintenance observation from a field-service report; the account shows who supplies the information, who may release it, and who uses it. The chart-only example shows departments but cannot answer those questions. The group's existing recognition rule asks whether every department box is present. That is evidence of a competing recognition demand, not yet proof of its exclusive causal role.

**The competent current continuation is sufficient here.** The receiving result is a disposition for these eight practitioners' cases and support for the permitted later opportunities, not restoration of an old label. The group's existing qualified case help can compare the extracts, lead the critique, replace the deficient example and peer-feedback question, and discuss a later case. Its current participation arrangement permits those actions.

The group uses the existing case help. It retains the four usable cases, replaces the deficient example with a source-linked case and counterexample, and asks in later feedback for the usable contribution and decision relation. The practitioners agree a permitted later opportunity where one exists. No employer is assumed to supply time or access merely because the group chose the response.

Case owners prepare and authorize extracts; practitioners explain their work and perform the later OCE work; the helper prepares and leads the critique; the group changes its example and feedback practice; and participants interpret the follow-up and keep the changed material usable. Ordinary service and evidence protection remain in place. Those contributions already fit the agreed case-help provision and participants' available time in this constructed case. A second diagnostic or clinic would repeat them without changing the receiving result, so it is not selected. If later support were actually missing, that new question would require the comparison in section 4.4.

In this constructed follow-up, one of the two practitioners chooses a different organization case from the ordinary workload. Before anyone singles out the dependency, the practitioner’s working notes already identify the supplier, the receiving use and who may decide. The preparation and help available on this occasion left those choices to the practitioner. The other cannot access the required evidence in the later window. The result is therefore mixed: a later operative use is observed for one practitioner, and an access gap remains for the other. A claim about learning caused by the intervention would require separate evidence.

The continuation account names those cases and limits. The access question returns to its organization owner. If the critique had instead found that OCE.2 itself lacked a needed move, the facilitator would return that specific problem to OCE.15; changing peer recognition would not repair the Method.

#### OCE.17:5.2 - A useful absence and a voluntary boundary

An association sees fewer position-design diagrams. Have members abandoned organization design? Suppose the record of one case shows that practitioners used OCE.5 and chose direct assignments for a temporary editorial contribution. That explains one missing diagram. The group checks whether it has been overlooking valid designs by requiring a diagram and investigates the remaining decline.

Members work for independent employers. The association can offer a case clinic under its participation rules, but cannot promise employer evidence, assign protected work or extend an expired chair's authority. If access is denied, only the access-dependent use remains unobserved. The available authority determines which observations and activities the group can undertake.

#### OCE.17:5.3 - The mentor leaves, but qualified provision remains

This separate constructed case changes the support conditions. Two practitioners need usable OCE.2 accounts for two design reviews in the next month. Their usual case mentor leaves before those cases. A competent replacement provider has already agreed to brief the practitioners and review both accounts before their decisions. The provider can explain the move, challenge an account, adapt the example and help with feedback; mentor departure does not make that service inadequate. Both alternatives below must supply the same two bounded case results within the month and report how the practice was supported.

In the first case, the person who can explain a disputed maintenance record is available only during a permitted site visit. The provider can prepare questions beforehand and interpret permitted extracts afterwards, but cannot join that visit. The design review can still use a qualified account with the disputed crossing left unresolved and retain its conservative organization option. A later access window would be needed before relying on the less restrictive option. The supplied earlier case work shows that the two practitioners can follow the briefing and record answers but still need help interpreting conflicting trace histories. A local peer is already qualified in that OCE.2 work, willing and available during the visit, and has permission for these two cases; the peer has not yet recovered their particular evidence history.

**Continue the available service.** The provider's preparation, questions, explanations, two reviews, follow-up and correction remain real work. Case owners authorize and prepare the material; practitioners obtain it lawfully, construct the accounts and use the qualified results. Service protection, decision authority and the return of an unresolved crossing remain with their existing owners. This line supplies an adequate result and is the choice if earlier resolution of the disputed crossing is not worth an addition.

**Add a bounded local handover while retaining that service.** Reuse the provider's existing briefing. Before leaving, the mentor supplies the missing case history, including why the old chart failed and how the source-linked case and counterexample recover the supplier, permitted release and receiving decision. The peer reconstructs those relations on the permitted material; the mentor critiques that reconstruction and leaves the unresolved evidence question explicit. During the site visit the peer can then recognize an unexpected answer and ask the record's owner for the needed distinction. The provider's agreed reviews and fallback stay available; this proposal claims no saving from cancelling them. If the handover exposes an unavailable skill or permission, return that question to its qualified owner rather than call the peer ready.

The addition requires the mentor's explanation and critique, the peer's preparation, participation in the visit and later case support, the owners' preparation and protection of the handover material, and the participants' comparison of the later results. The peer agrees to keep the explanation current through these two cases, using corrections from the retained provider reviews; that upkeep also takes time. Those burdens are additional to the common case work and retained service. The willing contributors and their actual work owners accept postponing a non-urgent case-bank revision to make this possible; the group cannot allocate their employer's time. The reason is the possibility of resolving the crossing while its knowledgeable source is available, allowing the first design review to consider the less restrictive option. The participants accept the additional burden for that earlier option. Its use, effect and any acquired capability require their own evidence.

In a conditional follow-up, the provider's prepared question already asks which release the maintenance record describes. At the visit, its owner says the record was carried forward after an equipment change. The peer uses the recovered history to ask which assertions were checked again for the new equipment. The owner supplies a permitted trace for that distinction, and the provider's review confirms which claims the receiving comparison can use. Retain that local result. It does not prove that the handover caused it, that unassisted performance was learned, or that the second case will succeed; inspect the second case under its own conditions and retain the promised support meanwhile.

**Change the condition.** If the practitioners' existing briefing already settles the crossing, use that answer. If the provider can supply the needed critique during the visit, use that provision. Either sufficient result cancels the duplicate handover. If permission or the handover arrives only after the visit, it cannot earn the earlier clarification payoff. Continue the adequate service and the conservative option, retaining the unresolved crossing and any useful preparation without calling the sunk effort a benefit. A later handover needs a still-live receiving use; the mentor's departure alone is not one.

### OCE.17:6 - Bias-Annotation

Prestige can make a copied example appear valid. Check what the recipient actually obtained where records or observations allow it. Try to find a case in which copying the example would fail (§4.4). Survivor bias can hide departed or excluded practitioners; include their experience when it could change the account. A facilitator can prefer visible events over slow, less visible work opportunities; distinguish the event from later use and its costs.

Judge continuation by the work the practice enables. Preserve dissent that reveals a poor Method, unsuitable conditions or a less burdensome valid variant.

### OCE.17:7 - Conformance Checklist

- [ ] For an account of practice in use, the claimed move is traced to actual work. A constructed episode can illustrate a proposed move. A finding of no opportunity is grounded in the eligible work, access and period it covers.
- [ ] The practitioner and case scope is explicit; a population is not silently made one capability holder.
- [ ] Transmission, recognition, opportunity, enactment and retention are distinguished where they can change the explanation.
- [ ] Competing source, interpretation, access, support, recognition, capability and Method-fit explanations receive the evidence their use needs.
- [ ] Sufficient competent continuation is used directly; an addition has a distinct receiving benefit and a comparison of both complete continuations, including the accepted burden and the condition that cancels it.
- [ ] Where retention or an intervention was chosen, identify the authority, participation, professional and protection conditions for that choice.
- [ ] Performed work and later observations are distinguished from proposals, attendance and missing opportunities.
- [ ] Learning, transfer, causal effect and population-wide continuation are claimed only with their separately qualified evidence.
- [ ] The result names its usable scope, any material gap or result to return, and the conditions under which the conclusion should be revisited.

### OCE.17:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Better move |
| --- | --- |
| “Nobody uses the old term, so the practice is lost.” | Recover the action and receiving result across changed words and tools. |
| “Run the same course for every non-user.” | Distinguish misunderstanding, opportunity, support, recognition and Method fit before selecting learning work. |
| “The workshop restored our culture.” | Inspect later suitable cases and state exactly what their evidence supports. |
| “Everyone must use our form.” | Judge the operative OCE result; preserve a different form that makes the necessary relation recoverable. |
| “The group selected it, so it will be retained.” | Observe copying and continued use separately from the intervention decision. |
| “The practice should survive indefinitely.” | Reconsider its usefulness and conditions; return a defective or obsolete move to Method Engineering through OCE.15. |

### OCE.17:9 - Consequences

Practitioners can retain useful OCE work across changes in vocabulary, tools, teachers and settings, and can repair a specific transmission or recognition difficulty without imposing a generic programme. The account also makes legitimate non-use and missing observation visible.

Competent current help can supply this result without an extra intervention. Where an addition is warranted, its cost includes preparation, protected access, qualified explanation or critique, later work and interpretation, continued support and what contributors must defer. The added work can buy a timely opportunity while being more burdensome overall. Some conclusions remain narrow because later work, permission or evidence is absent. Losing the useful window removes the dependent reason for the addition; it does not erase an adequate case result or make the remaining uncertainty a failed learning outcome.

### OCE.17:10 - Rationale

An OCE practice matters because its distinctions change organization-change action and the result a recipient can use. Its cultural continuation depends on how practitioners encounter, select and use the move. Establish the conditions relevant to the case, such as work opportunities, access, peer criticism, recognition and support for later use.

This makes diagnosis by case comparison practical. A preserved result under a new name, a chart rewarded for the wrong feature and an absent work opportunity lead to different actions. Keeping those differences visible permits both continuity and renewal without treating every change as loss.

### OCE.17:11 - SoTA-Echoing

The practice question is how to keep a needed OCE result obtainable when its apparent continuation changes. A practitioner can use competent, case-sensitive implementation support that can inquire, adapt explanation and participation, obtain qualified help and reassess later use. The selected line retains that strength: use sufficient current provision directly, then compare only a missing OCE contribution under the actual case, access and timing conditions.

**Recover the practice being continued.** Identify operative Methods across descriptions, instruments and practitioners, and examine repeated Work in unlike settings. Sections 4.1–4.2 and the cases show how exposure, support, use and continuation can differ.

**Adapt current implementation inquiry without weakening it in the comparison.** The [NPT coding manual (May et al., 2022)](https://doi.org/10.1186/s13012-022-01191-x) supports interpreting the implementation difficulty. The [NPT-derived strategy synthesis (May et al., 2025)](https://doi.org/10.1186/s13012-025-01444-5), particularly Results and “Using NPT-derived implementation strategies”, supports adaptation, participant feedback, resources and planned responsibilities. Its interpretive synthesis of 63 health/social-care studies does not establish OCE effectiveness. Sections 4.3–4.5 use these contributions for both alternatives, not just the preferred one.

**Retain the contextual challenge.** The [NPT consolidation, version 1 (May, Finch and Rapley, 2026)](https://doi.org/10.3310/nihropenres.14315.1) strengthens attention to changing conditions and distributed burdens in sections 4.2 and 4.5. It does not establish cultural-evolution or individual-learning mechanisms.

The OCE-specific construction connects the actual domain move and its receiving result to that inquiry and to C.36.RP's obtainability choice. Section 5.1 selects the sufficient existing help, with no additional clinic. Section 5.3 preserves an adequate provider continuation and prices the extra local handover, retained provider support and displaced revision against a possible earlier clarification. That limited timing benefit, not a general superiority over competent implementation practice, can justify the accepted extra work. Sections 4.4 and 9 carry the same whole-effort and lost-window conditions. Assess effectiveness and capability on evidence of the corresponding result. A sufficient ready contribution, changed opportunity, better applicable rival or changed source premise reopens only the choice that relies on it.

### OCE.17:12 - Relations

[FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) supplies cultural-case, transmission, recognition, selection and memory distinctions, including the difference between an intervention and observed cultural change. [FPF C.36.RP:4.2–C.36.RP:4.5](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36rp---sustain-and-renew-shared-ways-of-working) supplies locating the missing contribution, choosing provision or acquisition and making it obtainable; OCE.17 retains the domain case and cultural-continuation question. A.10 supports evidence provenance; C.28 governs stronger causal reliance.

OCE.2, OCE.3, OCE.5 and other OCE Methods supply the actual domain moves recognized in cases. [OCE.15](#oce15---choose-develop-or-refresh-organization-change-methods) receives a reusable-Method or repertoire problem and uses current Method Engineering for qualification, fit, trial and variants.

OCE.10 governs participation and working culture in the organization being changed. LDR.1 can supply a concrete qualified explanation, critique or support contribution. OCE.13 can provide a consequence comparison relevant to a practice question; OCE.14 can supply a proposal or authorized revision for the specified organization relation. Establish any claim of authority over a practitioner population separately.

HCD.1, HCD.3 and HCD.4 supply their bounded human-demand, diagnostic and profile results. Use applicable learning design, assessment, transfer or retention results for the individual questions that need them. Where additional human development work is required, obtain it from a qualified provider. Identify which holder any development claim concerns.

### OCE.17:End

# Cross-Pattern Application


## OCE.Application:1 - APP-OCE-01 - PumpWorks weekly AI-inspection releases

In this constructed case, the existing PumpWorks engineering organization wants to release AI-inspection packages weekly with the required evidence while field service and support continue.

Using `OCE.1`, the team focuses on `PumpWorks-EngineeringOrg`, which must produce the weekly releases. It identifies the affected Systems, the required work and capability, the scope of its authority and the evidence that would reopen the scope decision.

`OCE.2:5` reconstructs two permitted release episodes from the procedure, package revisions, review and booking records, effective delegation and participant accounts. It distinguishes Software's formal assignment to assemble the package from Electrical's evidence supply and receiving use, separates safety acceptance from release, and finds that planned rig access conflicts with service diagnostics. Who assembled R42 remains open. Late request and service displacement could each or together explain late field information. The account preserves useful observations when a provider upload lacks a precise Work basis, and leaves a position claim unresolved until there is evidence establishing which position, if any, was created. The present concept comparison can continue while their contributions remain uncertain; reallocating liaison time would require the missing distinction and service conditions.

`OCE.3:4.1.1` uses that difficulty to construct functional repair, a recurring stream/enabling combination and a conditional provider hybrid. The functional repair connects earlier evidence requests and exception return while retaining specialist contribution and independent acceptance. A first stream candidate fails when the required specialist interval is already committed to protected service. Its revision needs a different qualified interval, compatible recognition and a fallback; those conditions remain prospective. The team compares the arrangements under C.32, C.32.MWA, C.11.CRC and the relevant OCE methods, including the allocation of work and service coverage. If a later revision changes a constituent Method or its implementation, B.1.5.RS follows the consequences through its receiving uses. The small set needs no Archive/Front, and `C.17` can characterize candidates after generation.

`OCE.4` traces the proposed work, decisions and support across the teams. It describes who would contribute, who would use the result and when, covering electrical and platform evidence, provider artifacts, Safety acceptance, the release decision, and field-service information return. A later check of implementation can establish which of the proposed relations took effect. If assembly moves, compare what Integration can still discover before evidence closes. A list of claims supplied by Electrical alone can hide a missing interface ([OCE.4 §5](https://fpf.tools/OCE.4:5)).

PumpWorks uses `OCE.5` to identify the decision that establishes a continuing position for integrating release evidence, the eligible role kinds and the contribution expected across releases. The position can persist through vacancies and changes of holder. Establish separately who can cover the work during a vacancy. Safety acceptance and release authority stay outside that position.

`OCE.6` returns one effective holder assignment and rig-access relation, one provider-access relation that is decided but not effective, separately held acceptance and release authority, no established rule identifying who owes the coordination work to whom, and an unresolved claim about E27’s capability to use the provider tool. Use the appointment and rig access within their effective windows. For work with the provider tool, obtain effective access and check what E27 can do with the permitted help. To establish a coordination duty, look for the rule or agreement that assigns it.

`OCE.7` compares retention with changes to either architecture or both. The field and model designers can reconsider where to convert measurements once they can submit a joint design ([OCE.7 §5](https://fpf.tools/OCE.7:5)). The change still needs a trial and the required approval. PumpWorks keeps the shared platform, independent Safety and support for several products. Where both owners value timely adoption above the added work, they select the joint test and integration arrangement in §5 for the new provider version.

For `OCE.8`, PumpWorks keeps the weekly package and its acceptance criteria fixed. The quarterly functional handoff serves as a baseline. Three candidates address the required result: `PW-WA-INTERNAL-PLATFORM`, `PW-WA-DUAL-HOLDER`, and `PW-WA-HYBRID-TRACE`. Participant knowledge changes the options and their protections. Recommend the hybrid probe only if what it could establish about errors, workload or recovery would improve the choice or its grounds enough to justify the burden and delay. The team recommends resolving three gaps before a trial: authority to decide, effective provider access, and evidence of protection and recovery. A `ChoiceResult` to redirect the work or approve a probe would require a decision by the authorized party.

OCE.15 starts from the named use and the available methods. When no existing move suffices, OCE.15:5.1 derives a way to compare the evidence requested by the receiver with what the producer can supply. That inquiry differs from the release routine being designed. The participants contribute separately when a workshop would interrupt service. OCE.15:5.2 compares the additional work with a sufficient facilitated continuation. If the allocation choice can no longer benefit, the extra inquiry stops. These examples show how to decide whether to design and try a method and what that further work would cost. The Core Method-development family supplies the corresponding general methods.

Suppose a repository-consolidation project proposes retiring Electrical’s evidence-return contribution after migration. E27 may still need that evidence to integrate a challenged package. OCE.16 checks which packages or later uses of their evidence could still require Electrical’s contribution. Keep separate the proposed hybrid probe, trial authority, provider access, E27’s assignment and rig access, Safety acceptance, release authority, protection and recovery. If a dependency remains, the authorized parties use C.32.MWA.PP to compare retirement, temporary retention, a qualified replacement and the incumbent arrangement. C.11 can specify the resulting choice. OCE.4 describes any changed contributions and OCE.6 establishes which operational relations are effective. Both changes receive the decision and its conditions or the outstanding question. An adequate existing answer settles the retirement question. Check which further confirmations are due anyway. For the Thursday appointment in OCE.16 §5, compare the extra effort of checking early with the value of the chance to use that slot. To secure that slot, the technical owner must establish that coverage is no longer needed and the support owner must release the reservation, both by Tuesday noon. If the slot is lost, supply any confirmation still due under the agreement by Wednesday. The hybrid trial retains its own authorization and protection conditions.

For a question about E27’s effective assignment, the OCE.6 result can finish the work. For the broader hybrid arrangement, the current result is a comparison. The team recommends resolving the three gaps before any probe.


### OCE.Application:1.1 - Conditioned continuation -- realization, participation, service and leadership

Suppose six weeks pass after the OCE.6 appointment takes effect. For this continuation, the authorized decision-maker approves a bounded representative probe. The provider and security owner put the required access into effect, and the learning and service providers provide a protected rehearsal while E27’s tool use is being assessed, together with coverage, protection and recovery. Responsibility for coordination is still unresolved.

OCE.9 follows the weekly contribution from Electrical evidence through provider suggestions and E27's source/version check to separate Safety acceptance. The first rehearsal draft fails the source check. E27 correctly returns an unsupported link. The display makes two versions hard to distinguish. After display repair, practice and feedback, E27 correctly matches a new claim to its current source without coaching. Evidence from a completed probe informs the separate OCE.8 decision to allow limited hybrid use. Three later weekly package-preparation episodes, including a provider-failure manual return and one without the initiating facilitator, support a finding about subsequent work in that release family and configuration, with those participants and support, during the observed weeks. For acceptance use the receiving owner’s assessment of each package. Establish separately who noticed an omission and whether the receiver can recover an unfinished job where the arrangement promises that ability.

OCE.10 distinguishes an access defect from the possible effects of blame and date-only recognition on early disclosure. The authorized intervention changes how participants raise, answer and recognize challenges, with practice where needed. Later peer use shows what happened locally. Establishing the intervention’s causal effect or a change in the whole organization’s culture would require further evidence. Several participants use LDR.1 to supply the brief, role support, feedback and debrief. The manager obtains time and the learning provider is responsible for assessment.

OCE.11 accounts for learning, setup, extra review and debrief inside the supplied change allowance. During the incident week the reserve runs out and the scheduled probe yields no observation. The OCE.8 decision relied on the probe completed in another authorized window. A current retention/replacement result returned through OCE.16 and C.32.MWA.PP is applied to the support interval and hand-back without another comparison. Claims about service reliability, customer benefit or enduring culture would require observations appropriate to those outcomes.

**Could the next holder detect an omission while service continues?** Suppose a successor at Integration compares a package with the current interface list from 14:00 to 14:20. In each of two versions of the trial, a specialist points out the same missing interface at 14:10. What had the successor already shown by then ([OCE.18 §4.5](https://fpf.tools/OCE.18:4.5))?

In the first trial the successor identifies the omission without help at 14:07 and points to the entry that puts this interface in scope for the package. The list covers the current configuration and comes from a source independent of Electrical’s submission (OCE.4 §5). The later hint leaves this evidence intact. In the second, the successor first learns of the omission from the specialist. Finishing the comparison at 14:20 leaves open whether the successor would have found it unaided by then. If all we know is that no message arrived before 14:10, either earlier detection or a miss is possible. Check separately who judged that the package should go back and on what grounds. The specialist might have supplied the finding and left that decision to the successor.

**Could the specialist wait until 14:20?** Suppose the specialist needs ten minutes in all to check the package and show Integration why it should go back to Electrical, even if the successor submits nothing. With the [arrangements in OCE.4 §5](https://fpf.tools/OCE.4:5), Integration can start the return at 14:30. The return takes 15 minutes, Electrical needs 45 for correction and Integration needs 30 for renewed review. With those intervals secured and no further delay, they finish at 16:00, exactly on time.

A service call from 14:20 to 14:40 takes away this specialist's check interval. Even a successful attempt by the successor would leave that gap in the fallback. Could the specialist prepare earlier without revealing the omission ([OCE.18 §4.2](https://fpf.tools/OCE.18:4.2))? Establish who could deliver the findings by 14:30 and who could start the return during the call. Check the correction and review assignments too ([OCE.16 §4](https://fpf.tools/OCE.16:4)). If this alternative fails, seek qualified cover, move the attempt earlier or secure supported delivery and assess detection separately. Include the help actually received and any displaced service when comparing the arrangements.


### OCE.Application:1.2 - Consequence comparison and authorized support revision

After the limited use was separately authorized, suppose the team obtained the following observations. A locally qualified procedure supplies two eight-week before/after windows for the same release family, with the same eligibility and counting rules.

| Supplied observation | Before | After | OCE.13 result |
| --- | --- | --- | --- |
| Late integration-evidence returns among eligible crossings | 8 of 40, or 20% | 3 of 40, or 7.5% | A lower observed late proportion under the stated rule. |
| Field-service follow-ups missing their agreed information window | 2 of 20, or 10% | 6 of 20, or 30% | A higher observed late proportion under the stated rule. |
| Protected reports of unplanned cross-checking after formal hours | No comparable earlier report set is supplied. | Some participants report additional work. | A bounded report whose population reach and causal interpretation remain limited. |

Staffing, incident and product mix remain possible explanations. The OCE.13 comparison shows fewer late evidence returns and more late field follow-ups. Neither difference establishes the hybrid arrangement’s effect; combining them into a score would require a rule for valuing those outcomes. The next question concerns the actual release-support and service assignments and their work intervals.

For the OCE.14 continuation, suppose a separately supplied assignment/Work account confirms that the same support holder is committed in incompatible windows. Qualified service and employment owners supply protected coverage and feasible substitution; the party authorized to change the allocation can decide, and those responsible for manual recovery confirm that it is feasible.

OCE.14 compares retaining the current assignment with observation, repairing the support interval and qualified substitution, and suspending the affected hybrid contribution with manual recovery. Under the supplied service constraint, unchanged double allocation is not an admissible continuation. The holder of allocation authority prefers maintaining the weekly hybrid contribution despite the reduced allowance for other change work and selects the support repair. Safety acceptance and release authority remain separately held; the allocation decision still leaves open who owes what coordination work to whom and under which rule.

Suppose the required allocation and holder-acceptance acts then occur. Use OCE.6 to establish when the revised assignment takes effect, OCE.9 to integrate the support still needed, OCE.11 to arrange the protected overlap and hand-back, and OCE.13 to compare subsequent observations. OCE.16 is used when another separately managed change uses or is expected to use the altered condition. If protected coverage is unavailable, the dependent repair stops; the descriptive comparison and unaffected earlier results remain usable.


## OCE.Application:2 - APP-OCE-02 - Public hospital emergency-flow change

| Change question | Application |
| --- | --- |
| Situation | A public hospital emergency department must reduce unsafe waiting and handover loss while continuous clinical service, statutory authority, labor constraints, and patient protection remain in force. |
| focus and current account | `OCE.1` sets the department as the scope and identifies its contribution to safe, timely care; `OCE.2` separates actual clinical Work, assignments, treatment decisions, information use, bed access, and service provision. |
| Concepts and contribution design | `OCE.3` compares incumbent repair, a cross-specialty flow configuration, and a hospital/community-provider boundary change. `OCE.4` specifies who supplies and receives diagnostic information, who transfers patients and accepts handover, and who supplies bed access, escalation decisions, treatment decisions, and continuing service. Distinguish proposed relations shown in a pathway view from relations already in effect. |
| Position and assignment branch | Use `OCE.5` for a continuing coordination or acceptance position when its establishment, vacancy and continuity matter. Use `OCE.6` for the assignment and other conditions relevant to the clinical work. Check the holder’s license, appointment or shift and effective interval, decision authority, access, equipment, and labor and fatigue conditions as the work requires. |
| Paired architectures | Use `OCE.7` to compare the selected hospital organization and emergency-service architectures. Statutory clinical authority, shared diagnostics, facility constraints, and uninterrupted Operations may justify retaining a bounded structural mismatch instead of mirroring a product-team structure. |
| Work arrangements | Use `OCE.8` to compare complete ways of producing the required result. Options include a different qualified holder, a better interface, a provider contribution or a combination of clinician and AI work. Draw on relevant knowledge from clinical and service workers, patients or caregivers, and providers. Check the licensure, decision authority, clinical safety, privacy, provider continuity and exit, workforce and protection conditions on which each option relies. Use available qualified results. Identify any missing condition and hold the action that depends on it. |
| Realization and participation | OCE.9 can prepare and exercise a bounded contribution only under the necessary clinical and service conditions. OCE.10 can investigate access, workload, participants’ understanding of their roles and local norms for raising concerns. |
| Continuing service and leadership | Use OCE.11 to establish the required coverage, staffing, fatigue protections, privacy and recovery conditions for the planned exercise before exposing patients to it. LDR.1 organizes a qualified brief, debrief, or learning-support contribution. Qualify clinical competence separately and establish medical decision authority under the applicable rules. |
| Consequence comparison | OCE.13 examines a shorter admitted-case waiting time alongside changed case mix, more severe-case diversion and missing follow-up. Report the finding for admitted cases. Identify the missing information about diverted patients and follow-up before drawing a conclusion about all arrivals. |
| Authorized revision | Use the relevant clinical safety findings and rules to establish whether a pause is warranted or mandatory. If an authorized decision-maker orders a pause, use OCE.14 for the work covered by that order even while overall causal attribution remains open. The pause remains within that decision-maker's clinical and statutory remit and the applicable worker-protection conditions. |
| Method return | OCE.15 first uses an adequate current procedure or supported continuation. If a reusable move is missing, work back from the result the receiving service needs to a proposed action and its conditions. Obtain the clinical criteria from qualified practitioners. Check which protections apply to the proposed work and who may make each decision under the relevant rules and grants. Implementation and organization outcomes remain distinct from patient, worker and service results. |
| What fails or stops | PumpWorks cadence, product-team topology, release authority, and provider assumptions do not transfer. A pathway description can show the intended transfer. Use clinical and authorization evidence for claims about work performed, rights in effect, access and patient outcomes. |
| Specialist results | Use applicable clinical, legal, labor, privacy, public-governance and operations findings for the question being answered. Obtain a missing determination from a qualified source when needed, or report the limit it leaves. |
| Non-transfer boundary | Use OCE to organize the change. Clinical, legal, labor and service authorities retain the decisions assigned to them. |


## OCE.Application:3 - APP-OCE-03 - Distributed member-governed standards association

| Change question | Application |
| --- | --- |
| situation | A distributed professional association wants faster evidence-backed standards revisions, while members work across independent employers. Authority over assignments and changes is distributed. |
| focus and current account | `OCE.1` tests whether the association, one committee, or a cross-organization coalition is the changed System. `OCE.2` recovers volunteer Work, member assignments, bylaw authority, evidence use, publication decisions, and provider services. |
| Concepts and contribution design | Suppose the association has no service for checking whether its two language versions give the same decision. Both texts can pass editorial review on time. Trace a decision in both texts to what the rule compares. Here both versions set the same upper limit on the same quantity in the same units, with the same rounding rule. Only one allows equality. If all other acceptance conditions hold, the decisions differ exactly at the limit. Can the agreed test report that value? In this case the recorded result is exactly at the limit. For actual disputes, use the records and ask members or the secretariat about decisions or procedures still unclear. A tester can expose the difference, a technical specialist can check whether the agreed test decides the case, and the editors can revise the wording. The same editorial unit may also publish the corrections. A single comparison can use direct cooperation with an outside laboratory. Who would still have to judge the result? |
| Does the association need a new unit? | If the agreed rule settles the question, the editors may need only a correction and a fresh comparison. If the rule itself leaves equality open, another measurement cannot settle it. Use what the members and secretariat know to find ways to get an interpretation in time. For recurring disputes, an existing body has authority to interpret the standard. Could it hear each case in time? Compare that route with forming a joint panel. Check the bylaws to find out whether the panel could issue a binding interpretation or only prepare a proposal. Retain the required member vote on any amendment. Trace the evidence, editorial return, ballot and publication back to the units and volunteers whose work they require (OCE.3–4). Identify the separate obligations of employers, volunteers and the secretariat. |
| Position and assignment branch | Use `OCE.5` to define an editorial-chair or treasurer position, including its establishment rule, any required member decision, term, expected contribution, and eligibility. A member may hold the position under the bylaws as a volunteer. Under `OCE.6`, establish the elected or other bylaw-governed assignment through the required acts. Verify volunteer acceptance, repository/publication access, financial authority, employer permission, and the relevant effective intervals separately. |
| Paired architectures | `OCE.7` compares the selected member/editorial organization architecture with the standard-development and publication-service architectures. A bounded mismatch may be worth retaining: changes to ballot rules, repositories, publication services, and employer arrangements can follow different timetables, while language-community needs and volunteer availability constrain who can participate and when. |
| Bounded realization and participation | In a separately conditioned continuation, qualified editorial participants have volunteer acceptances, lawful evidence use, translation, and repository support. Under OCE.9 they prepare one amendment packet through submission, challenge, and correction. Under OCE.10 they try an asynchronous challenge-and-response practice; later peer use can support a narrow observation of participation. A change in norms calls for its own evidence. Adoption of the standard requires the separate ballot or decision specified in the bylaws. |
| Continuing service and leadership | Use OCE.11 to protect accepted volunteer and publication windows and stop a decision that requires the chair's authority when that term expires. LDR.1 organizes peer facilitation, qualified practice and feedback, and a later editorial episode in which participants can demonstrate the capability. A qualified peer can mentor the participants. |
| Revision after changed authority | OCE.14 can return an editorial/evidence-return reassignment as a proposal when the chair's term has ended. Only the body or office-holder authorized under the current bylaws may make the required decision; any interim continuation stays within existing rules. |
| Practice continuation | Use OCE.17 to examine how members encounter and continue OCE moves under their participation and evidence conditions. Obtain any needed association-governance decisions and employer permissions separately. |
| Method return | OCE.15:5.3 derives scoped asynchronous review from the needed editorial contribution and members' participation conditions, while retaining a separate decision gap when the chair's authority has expired. Use a sufficient existing procedure. Consultation can inform the proposal, while adoption requires the applicable governance decision. |
| Simultaneous-change return | Suppose a credential-issuer change expects authorization from an incoming elected chair, while the election change expects new credentials before the ballot that establishes that chair. Under OCE.16, examine the supplied bylaws, current authority, credential evidence, ballot rules, and term windows to assess the claimed circular dependency. Use C.32.MWA.PP to compare feasible sequences and support. Use OCE.4 and OCE.6 for the contributions and effective permissions. If each step requires completion of the other, neither valid credentials nor a valid ballot can be obtained in that order. Apply an established bylaw rule, or refer a disputed or missing governance decision to the authorized body. Return the resulting conditions or the unresolved dependency to both changes. An expired chair’s term supplies no current authority. |
| What fails or stops | Employer hierarchy, employee-only participation, and a single-company position or assignment model do not transfer. Missing required member, bylaw, employer, or provider authority blocks establishment or use of the dependent relation. |
| specialist return | Association governance, applicable law, publication, finance, and employer commitments each have their own competent sources and, where a decision is needed, the relevant authorized body. |
| Non-transfer boundary | Establish each organization's authority and commitments under its own rules. Use those conditions when designing and comparing organization relations and candidate change Methods across organizations. |


## OCE.Application:4 - APP-OCE-04 - OCE practice across a practitioner population

[Eight practitioners and a disappearing label](#oce1751---eight-practitioners-and-a-disappearing-label) follows an OCE.2 method across three organizations. Recover who supplied the evidence, who used it and who could decide. Four cases still show that work under new names. Two show only organization charts. The other two practitioners had no suitable case. The same boxes can describe different uses of the evidence. OCE.2 §4 already shows how to trace the evidence from its use to its supplier and the decision it informed. Keep that reasoning available under the new names. Revise the example and the question that rewarded filling the chart. For later use, check what opportunity and access the practitioner had and what their work established before any hint.

Use an applicable access decision or refer the outstanding permission to the party empowered to grant it. If the answer depends on distinguishing a human capability, misconception or behaviour limit from an access or work-condition gap, HCD.3 can help. Return a specific reusable-Method defect to OCE.15 or Method Engineering when one is found. A correction to the example may suffice. OCE.10 addresses the working culture of the target organization. OCE.17 includes the association case and the mentor’s departure. In the latter, the group compares adequate continuing provision with an additional local handover. It retains common qualified work and accepts the additional preparation only while its full cost can bring the required benefit in time.

## OCE.Application:End


# Organization Change Engineering Principles Framework Sources and Edition Notes

## OCE.Sources:1 - Product-series constitution and edition continuity

**Product series.** The 12 October 2026 edition is the first admitted member of the Organization Change Engineering product series. Use the series to design, realize or reconsider a change to organizational relations or capability while work continues, or to develop Organization Change Engineering practice itself. Start with the change question and identify which contributions the work requires. An authorized unit can carry a change through itself or obtain contributions it lacks. For routine operations, joint-work leadership or individual capability development, use a suitable existing result or obtain the specialist contribution the change needs. Replacing this purpose with general leadership or organization operation identifies another series.

Admit a later edition through an explicit decision when its relation to the actual source edition is established and the complete language is qualified for this purpose. Preserve independently useful operations, needed results and qualified supplier boundaries when refining, splitting or redistributing contributions. Correct false claims and mistaken boundaries.

Review the affected admission or use when a relied-on foundation or source changes, a required contribution becomes unavailable, or use exposes a consequential failure. Loss of qualification calls for a warning and a decision about repair, withdrawal of recommendation or retirement. Superseded, unavailable or retired editions retain their historical membership while the series continues; a false admission claim requires correction. When an explicit decision to retire the series takes effect, the series ends and every edition ceases to be a current member. Keep the history of which editions belonged to it. A later active collection needs a new constitution, including a decision on which editions it admits.

A change of title, publication home, Suite membership or maintenance does not by itself change the identity of the series. The constitution establishes no maintenance service, future edition or uninterrupted availability.

The [Architectural Reference](#organization-change-engineering-principles-framework-architectural-reference) explains the connected language.

## OCE.Sources:End
