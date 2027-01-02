# Maintenance Engineering and Management Principles Framework

**DocID:** `MNT` within **FPF Library**.

Anatoly Levenchuk · Release: 22 November 2026

Original framework content © 2026 Anatoly Levenchuk, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party sources retain their own terms.


# Table of Contents

Search for the maintenance difficulty or result you need. Dependencies identify useful result relations, not a mandatory sequence.

## Public units

| Unit | Reader use |
| :--- | :--- |
| [Maintenance Engineering and Management Principles Framework Readme](#maintenance-engineering-and-management-principles-framework-readme) | Follow condition-to-result work, fleet learning and shared-work reconciliation. |
| [Citation](#citation) | Cite the framework or one continuing pattern contribution. |
| [Maintenance Engineering and Management Principles Framework Architectural Reference](#maintenance-engineering-and-management-principles-framework-architectural-reference) | Understand the language, its result relations, alternatives and limits. |
| [MNT.Reference:1](#mntreference1---the-working-problem-and-practical-gain) | The working problem and practical gain |
| [MNT.Reference:2](#mntreference2---organizing-the-methods-around-different-results) | Organizing the Methods around different results |
| [MNT.Reference:3](#mntreference3---what-the-principal-objects-mean-in-practice) | What the principal objects mean in practice |
| [MNT.Reference:4](#mntreference4---competing-values-and-the-whole-use-constraints) | Competing values and the whole-use constraints |
| [MNT.Reference:5](#mntreference5---architectural-rationale) | Architectural Rationale |
| [MNT.Reference:6](#mntreference6---applying-and-checking-the-whole-language) | Applying and checking the whole language |
| [MNT.Reference:7](#mntreference7---assumptions-costs-and-limits) | Assumptions, costs and limits |
| [MNT.Reference:8](#mntreference8---shared-source-synthesis-and-useful-neighbours) | Shared source synthesis and useful neighbours |
| [MNT.Reference:9](#mntreference9---returns-to-engineering-and-operating-practice) | Returns to engineering and operating practice |
| [MNT.Sources:1](#mntsources1---source-roles-and-scope-of-reliance) | Source roles and scope of reliance |
| [MNT.Application - Cross-Pattern Applications](#cross-pattern-applications) | Follow PS17, the fleet comparison and shared-resource coordination. |
| [Maintenance Engineering and Management Principles Framework Sources and Edition Notes](#maintenance-engineering-and-management-principles-framework-sources-and-edition-notes) | Recover source contributions and their applicable limits. |
| [MNT.Reference:10 - Framework boundary and revision](#mntreference10---framework-boundary-and-revision) | Understand scope, pattern continuity and action-changing refresh. |

**Part A - Maintained Use, Policy, Failure, and Condition**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [MNT.1 - Identify the Maintained System, Use, and Permission Boundary](#mnt1---identify-the-maintained-system-use-and-permission-boundary) | Stable | *Keywords:* equipment identity, required function, standby, configuration, unit of replacement, control. *Query:* "Which System and use does this maintenance question concern?" Bound the question and its operating and permission conditions. | [FPF A.1.SCR](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a1scr---finding-the-acting-or-changed-system), [FPF A.2.8.PER](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition); [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) |
| 2 | [MNT.2 - Select and Reopen the Maintenance Policy](#mnt2---select-and-reopen-the-maintenance-policy) | Stable | *Keywords:* maintenance policy, corrective, preventive, condition-based, failure-finding. *Query:* "Which task should be retained or changed for this failure?" Which failures could each task prevent or reveal? Could the crew intervene in time or restore the service after failure? Compare the service and effort under each policy. | [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance), [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance), [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority); [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) |
| 3 | [MNT.3 - Establish Degradation and Failure Evidence for Maintenance](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) | Stable | *Keywords:* failure evidence, mechanism, cause, exposure, censoring. *Query:* "What does the failure history support?" What must we learn before the repair, and what can the investigator tell from the work itself (§4.1)? Distinguish observations, faults and consequences. | [MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary), [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance), [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity); [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph), [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) |
| 4 | [MNT.4 - Monitor and Interpret System Condition for Maintenance](#mnt4---monitor-and-interpret-system-condition-for-maintenance) | Stable | *Keywords:* condition monitoring, alarm, baseline, forecast, remaining life. *Query:* "What does this signal mean under the operating conditions of this case?" Trace the reading to its samples and operating conditions. Which comparison fits that duty? What does it tell you about the equipment and what remains uncertain? | [MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary), [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance); [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) |

**Part B - Readiness, Intervention Choice, Coordination, and Protection**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 5 | [MNT.5 - Prepare Maintenance Service Capability, Spares, Tools, and Authority](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) | Stable | *Keywords:* spare applicability, tools, competence, readiness, lead time. *Query:* "Can the selected maintenance task obtain usable support in time?" Establish whether support is ready for the task and what is still missing. | [MNT.2](#mnt2---select-and-reopen-the-maintenance-policy), [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response); [SYSE.12](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse12---develop-or-retain-an-engineering-platform-for-practitioner-work); [FPF A.2.2](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22---system-capability-conditions-measures-and-fit) |
| 6 | [MNT.6 - Diagnose Condition and Choose a Maintenance Response](#mnt6---diagnose-condition-and-choose-a-maintenance-response) | Stable | *Keywords:* diagnosis, repair, replace, defer, restriction, recommendation. *Query:* "What maintenance response is supported now?" Compare plausible maintenance responses and finish sufficient advice without compulsory physical work. | [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance), [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance), [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority), [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation); [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) |
| 7 | [MNT.7 - Coordinate Maintenance Intervention and Continuing Operation](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) | Stable | *Keywords:* outage, service capacity, preparation, testing, restoration, contingency. *Query:* "Does the whole intervention fit the operating commitment?" Compare the full elapsed time, including preparation and any restoration, with the time available. Check service through each change of configuration and the duration of any reduction. | [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority), [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response); [OPS.10](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) |
| 8 | [MNT.8 - Isolate, Make Safe, and Authorize the Maintenance Intervention](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) | Stable | *Keywords:* isolation, energy, protection, intervention permission, scope. *Query:* "What supports beginning this protected intervention?" Establish that the protections required for this intervention are in place and that the authority covers the work, or return the unmet condition. | [MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary), [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority), [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation); [FPF A.2.8.PER](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition) |

**Part C - Performed Intervention, Functioning, and Return to Use**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 9 | [MNT.9 - Perform and Record the Maintenance Intervention](#mnt9---perform-and-record-the-maintenance-intervention) | Stable | *Keywords:* performed maintenance, deviation, interruption, shift handover, assembly errors, actual parts, work record. *Query:* "What work did the team perform? In what state did it leave the equipment?" Use sufficient evidence for either question. When commissioned to do the work, perform and record it under the applicable conditions. | [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response), [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention); [FPF A.13](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a13---the-agential-role--agency-spectrum), [FPF A.15.1](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a151---uwork-dated-performed-work-occurrence) |
| 10 | [MNT.10 - Verify Restored Functioning after Maintenance](#mnt10---verify-restored-functioning-after-maintenance) | Stable | *Keywords:* restored function, representative load, verification, test limits. *Query:* "What required functioning does the evidence support?" What fault could the work leave or introduce? What does the evidence establish for the resulting configuration under the loads and combinations of functions required in use? | [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention); [FPF B.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b3---is-this-claim-supported-for-this-use--trust-and-assurance-calculus), [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph), [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) |
| 11 | [MNT.11 - Hand Back and Authorize Resumed Use after Maintenance, with Certification Where Required](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) | Stable | *Keywords:* hand-back, release, certification, control, resumed use. *Query:* "Who can resume which use of the returned System?" Check the returned state and functioning. Establish who has control and who may resume operation. | [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention), [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention), [MNT.10](#mnt10---verify-restored-functioning-after-maintenance); [FPF A.2.8.PER](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition) |

**Part D - Information, Programme, Methods, Simultaneous Work, and Culture**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 12 | [MNT.12 - Maintain Maintenance Information and Configuration Continuity](#mnt12---maintain-maintenance-information-and-configuration-continuity) | Stable | *Keywords:* maintenance history, serial unit, configuration, effectivity, event coding, operating hours, exposure. *Query:* "Which history and description apply to this installed state?" Trace the relevant events to the unit in place at the time. Correct the records where required. | [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity); [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance), [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention) |
| 13 | [MNT.13 - Coordinate the Maintenance Programme and Fleet Learning](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) | Stable | *Keywords:* fleet, programme, failure rate, exposure, support, improvement. *Query:* "What programme decision does comparable fleet evidence support?" Which machines, users and times does the evidence cover? Would counting failures, affected machines or service interruptions answer the question? Check duty, time in use and reporting before attributing a difference to the policy. | [MNT.2](#mnt2---select-and-reopen-the-maintenance-policy), [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority), [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity); [FPF E.23](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e23---quality-improvement-loop-method) |
| 14 | [MNT.14 - Compare Maintenance Methods for Retention or Change](#mnt14---compare-maintenance-methods-for-retention-or-change) | Stable | *Keywords:* Method comparison, predictive maintenance, practical worth, variant, refresh. *Query:* "Should this way of obtaining maintenance results be retained or replaced?" Follow the failure through detection, response and recovery. For the same service and period, compare keeping the practice with changing the task or its support. What work, cost and risk would each add or displace? What could a trial still settle? | [MNT.2](#mnt2---select-and-reopen-the-maintenance-policy), [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning); [FPF C.11.MV](../../FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option), [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) |
| 15 | [MNT.15 - Reconcile Simultaneous Maintenance, Operation, and Support Work](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) | Stable | *Keywords:* simultaneous work, shared specialist, overload, fallback, coordination. *Query:* "Can these jobs and their shared support be provided together?" When can one operation serve several jobs? Trace the competing demands on crews and equipment. What other work would have to move, and could it still be done in time? If someone calls for the reserve during the work, can they get the service in time? | [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority), [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response), [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation); [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use); [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) |
| 16 | [MNT.16 - Deliberately Continue and Change Maintenance Culture](#mnt16---deliberately-continue-and-change-maintenance-culture) | Stable | *Keywords:* maintenance culture, transmission, enactment, recognition, retention. *Query:* "Is the practice being continued or changed?" Separate availability, actual use and effects, and select a supported continuation when a decision is needed. | [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning), [MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change); [FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) |

## Links from earlier editions

### “MNT-SHARED-WORK — Reconcile individually feasible jobs that cannot be performed together”

[MNT-SHARED-WORK — Can individually feasible jobs be performed together?](#mnt-shared-work--can-individually-feasible-jobs-be-performed-together).

# Maintenance Engineering and Management Principles Framework Readme

## Practical entries

Maintenance methods connect a condition or failure account with the result someone needs, such as advice, a selected intervention, functioning evidence, return to use or a programme decision. Which result is needed depends on the work that will use it. A suitable spare supports readiness. Readiness and an operating allowance support a feasible intervention. Use evidence of the work and the state it left to identify the configuration for verification. Functioning evidence supports the receiving operating decision.

Start with the maintenance request or the change you noticed. Trace the service affected to its users and the duty they rely on. Use the request or standing instructions to establish what you must find out or provide, and which choices you may make. Where interpretations differ, work out what each would call for. Clarify any consequential difference with the responsible party. To design an investigation or policy, trace the affected duty to what could interrupt it. Before reading the cases below, try changing the suspected cause or the means of detecting it. Which finding or response would change (MNT.3 §§4–4.1)? If a procedure already supplies those choices, decide what its use can establish for this request. The [Architectural Reference](#mntreference6---applying-and-checking-the-whole-language) develops this choice from the receiver’s task. Compare your result with the original request when you return from a method or worked case.

These examples show the methods at work. Enter where the question starts, using adequate existing results. The [Table of Contents](#table-of-contents) provides direct pattern access, and the [Architectural Reference](#maintenance-engineering-and-management-principles-framework-architectural-reference) explains the shared conditions and boundaries. You can ask an assisting agent to explain a pattern or comment on your case in the language of your work, without framework jargon.

The cases are constructed. Their equipment, operating, protection and measurement premises illustrate the reasoning; they do not supply a procedure, time standard or limit for actual equipment. Actual work uses competent practitioners and the applicable professional and operating sources.

### MNT-CARD-01 — From a condition concern to the result actually needed

- **Situation:** The equipment’s condition may warrant an intervention. The crew still needs support, users may need continuing service and a return to operation can require separate clearance.
- **Question:** What can be answered now, and what further results does selected physical work need?
- **First useful result or blocker:** Sufficient advice, a feasible selected arrangement, or the unmet condition limiting the next act.
- **Start with:** [MNT.1 - Identify the Maintained System, Use, and Permission Boundary](#mnt1---identify-the-maintained-system-use-and-permission-boundary) if the unit, required use, authority or requested result is unclear. To choose a response, enter [MNT.6 - Diagnose Condition and Choose a Maintenance Response](#mnt6---diagnose-condition-and-choose-a-maintenance-response) with adequate evidence of condition and failure.
- **Stop or return:** Try the combinations of conditions still possible. Could one change the advice or leave its required grounds unsupported? If so, resolve what matters or state the conditions under which the recommendation holds. Otherwise the advice can be complete. Proceed with preparation only where its own prerequisites hold. Start the selected intervention only once you have established readiness, protection and permission for that work and checked that the plan still meets the operating limits and any commitments to maintain or restore service (MNT.5, MNT.7–8). Reopen any conclusion whose grounds change.

1. **Establish the condition and failure evidence for the choice.** In [PS17](#mntapplication1---app-mnt-01--ps17-advice-selected-intervention-and-return-to-use), the question concerns PumpTrain-PS17-B, configuration C41. Use [MNT.4 - Monitor and Interpret System Condition for Maintenance](#mnt4---monitor-and-interpret-system-condition-for-maintenance) to interpret the abnormal, increasing vibration at the bearing location under comparable duty. With [MNT.3 - Establish Degradation and Failure Evidence for Maintenance](#mnt3---establish-degradation-and-failure-evidence-for-maintenance), use the separate inspection and diagnostic findings for that machine: the rolling contact has a localized defect, while the mounting and lubrication findings support replacement under the unchanged design basis.
2. **Finish the recommendation.** The operating assessment permits lower duty for the two days before the planned outage while the condition and protection limits hold. This meets present demand. A separate allowance covers reduced capacity during the outage. Normal demand returns at the end of that window and exceeds what the temporary arrangement can supply. The two days tell the planner how long that arrangement can serve, not when the bearing will fail. Use [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) to compare the alternatives for the identified defect. Recommend replacement at the planned outage subject to the work conditions. The [MNT.5 - Prepare Maintenance Service Capability, Spares, Tools, and Authority](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) check finds R607 in stock. For PS17 the team still needs the specialist’s confirmation, in the required form, that R607 is suitable for C41. The advice is complete. The team may prepare instructions and tools and reserve the provider while it waits, but cannot begin the replacement.
3. **Check service and time together.** Suppose the team receives that confirmation in time for the outage and the replacement is selected. Apply [MNT.7 - Coordinate Maintenance Intervention and Continuing Operation](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) with the separate four-hour operating allowance for reduced capacity. Check that the fallback assumed in that allowance remains available through isolation, testing and return to service. In this case it does. The team completes 90 minutes of preparation before the outage. Allow 30 minutes for shutdown and isolation, 95 for intervention and 45 for controlled testing, including the 30-minute run. The last 25 minutes of work cover restoration, hand-back, authorization and return to the required capacity. With 30 minutes for contingency the plan uses 225 of the 240 minutes. If another 20 minutes of sequential work are needed beyond all included allowances, the total rises to 245. In that case revise the arrangement, keeping the time needed for testing and return to service.
4. **Perform the selected work.** In the 225-minute plan, use [MNT.8 - Isolate, Make Safe, and Authorize the Maintenance Intervention](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) to establish the protection and permission required for the intervention. An uncontrolled shared energy path prevents the affected work from starting. If protection changes, recheck the time and fallback on which the plan depends. With protection and permission in place and the plan still feasible, use [MNT.9 - Perform and Record the Maintenance Intervention](#mnt9---perform-and-record-the-maintenance-intervention) to perform and record the replacement of bearing R551 with compatible R607. If interrupted, check the actual state, protection and authority against the requirements of the next step before continuing. In the completed branch the resulting configuration is C42. Use [MNT.12 - Maintain Maintenance Information and Configuration Continuity](#mnt12---maintain-maintenance-information-and-configuration-continuity) to connect the C41 condition history to those events and the C42 test.
5. **Check functioning, control and permission to resume use.** Use [MNT.10 - Verify Restored Functioning after Maintenance](#mnt10---verify-restored-functioning-after-maintenance) to compare the representative run on C42 with the acceptance criteria for the immediate duty. If flow falls short, keep the work record and return to diagnosis or engineering. If the evidence supports the duty, use [MNT.11 - Hand Back and Authorize Resumed Use after Maintenance, with Certification Where Required](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) to check the returned state, obtain any required certification and follow the agreed order of hand-back and release. At PS17 the receiving operator takes control by acknowledging the hand-back. The designated controller then authorizes that operator to resume the immediate duty. If the controller is unavailable, the operator retains control and the test result stands, but the duty must wait. While capacity remains reduced, the wait counts against the four hours. Recheck the time left to restore service. Where a standing rule permits use directly, check that it covers the operator and the duty and that all its conditions hold. Identify who has control and state the duty and period covered by the evidence and by any permission in force.

A lost standby train reopens the earlier operating allowance; a finding that a shared mounting defect would defeat replacement reopens [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response)'s choice. Those changes affect different results. The unchanged evidence remains available, and an unresolved recurrence question need not turn a completed local answer into a new investigation.

### MNT-FLEET — Learn from maintenance history

- **Situation:** One pump group has fewer recorded failures, a proposed monitoring service promises improvement, and an upcoming task already lacks an applicable spare.
- **Question:** Which programme, task or support change does the available evidence warrant?
- **First useful result or blocker:** A comparable fleet account and supported retain or change decision, or the event, exposure or applicability discrepancy that prevents the relevant conclusion.
- **Start with:** [MNT.13 - Coordinate the Maintenance Programme and Fleet Learning](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning), using [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) and [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) only where the failure or history basis needs work.
- **Stop or return:** Retain an adequate current policy or fix a known support deficiency on its existing basis. Optional inquiry is selected only for a worthwhile attainable answer.

1. **Compare like measures.** In the [48-pump case](#mntapplication2---app-mnt-02--a-fleet-comparison-that-reverses-when-exposure-is-counted) counts and failure rates order the groups differently. [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) defines the event and denominator. [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) links each event and exposure interval to the right component.
2. **Propagate a corrected history.** For each possible classification, pair the failure counts with the corresponding exposures. Where exposures are positive, compare the rates under that same classification (MNT.3 §§4.2, 5). A rate ordering can stand while the exact rates and the effect of policy remain open.
3. **Separate policy and support decisions.** Use [MNT.2 - Select and Reopen the Maintenance Policy](#mnt2---select-and-reopen-the-maintenance-policy) to check whether the existing failure and response basis still warrants retention. Use [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) to act on a known shortage and [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) to establish readiness for the upcoming task. Redesign of recurring support need not wait for a causal fleet study.
4. **What could an earlier warning change?** Work back from when the response must take effect. When can the warning reach someone able to act? Allow time for interpretation, any approvals, support and the work itself. If a booking is needed, when does it take effect under the provider’s terms? Could the response prevent the loss or shorten recovery? Check whether earlier preparation or a permitted change of duty could help. Include the costs of false warnings and missed failures. Reassess the choice when support changes or before extending it to another equipment family ([MNT.14 - Compare Maintenance Methods for Retention or Change](#mnt14---compare-maintenance-methods-for-retention-or-change)).

Tie the policy to the function. An obvious low-consequence failure can warrant deliberate run-to-failure. For a hidden protective failure establish how to detect it and how long the equipment may lack protection before restoration or substitution.

### MNT-SHARED-WORK — Can individually feasible jobs be performed together?

- **Situation:** Two maintenance jobs fit their own windows but demand the same specialist or fallback.
- **Question:** Which combined commitment can be met, and what does changing it do to service and failure consequences?
- **First useful result or blocker:** A judgement on whether the jobs fit together as proposed. If a change is needed, give a workable arrangement, the constraint excluding the options examined or the fact still needed to decide.
- **Start with:** [MNT.15 - Reconcile Simultaneous Maintenance, Operation, and Support Work](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work), using the existing job, readiness and operating accounts.
- **Stop or return:** If unavoidable demand exceeds the available specialist time or standby capacity in the same interval, that rules out the combination. Otherwise check whether the jobs actually fit together (MNT.15 §4). Selecting a repair needs the relevant consequence, capability and authority results.

1. **Compare the whole shared demand.** Check which performances can serve both jobs under their terms and operating conditions. Count the shared specialist’s time once for a joint performance and separately for work that must be repeated. In the [packaging-plant case](#mntapplication3---app-mnt-03--individually-feasible-jobs-and-one-shared-specialist), the two jobs require separate four-hour performances by the same qualified specialist inside one six-hour access window. Those eight distinct hours exceed the six available. Preparation overlapping production leaves the shared eight-hour specialist demand unchanged.
2. **Use the separate methods to distinguish feasible alternatives.** [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) supplies the failure consequence of deferring a job; [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) determines whether an additional provider is capable, available and permitted to act; [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) checks another window or changed operating arrangement against continuing service. [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) consumes those results to return a supported combined arrangement or an unmet commitment.
3. **Reopen the combination when a shared premise changes.** If both jobs rely on the same standby equipment, each plan's separate fallback claim no longer settles their joint use. Extend the comparison to the operating dependencies of both jobs and relevant [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) protection conditions. If a longer shift would impair the specialist's later protected work, change allocation, relief or timing.

## How to read and apply the framework

Use a pattern's Problem frame and Solution for the first working move. Its worked case shows the result and a consequential branch. Its checklist, source comparison and relations provide the further assurance and context needed for a more consequential use.

## Citation

Cite: Anatoly Levenchuk, *Maintenance Engineering and Management Principles Framework*, version shown above. For a particular contribution, add its PatternID and title. The framework was developed with AI-assisted authoring and review. The original text is reusable under the license above; cited third-party works are not relicensed by this publication.

# Maintenance Engineering and Management Principles Framework Architectural Reference

## MNT.Reference:1 - The working problem and practical gain

A useful maintenance result connects knowledge of a System's condition to the functioning that someone needs. The practitioner may be an engineer choosing policy, a technician preparing an intervention, a planner coordinating access, an operator receiving control or a programme lead comparing fleet history. Their questions are related, but their results differ.

Engineering includes failure interpretation, intervention choice and functioning verification. Management includes policy, service capability, information, programme, coordination and continuing a practice in use, as well as scheduling and administering resources. Maintenance Engineering and Maintenance Management are both established expressions; the shorter engineering name also has broad uses. The compound name covers both contributions in one framework of sixteen Methods.

An abnormal signal alone does not decide the response. The relevant failure may be uncertain, a suitable part may be unavailable, or testing and restoration may not fit the loss-of-service window. At fleet scale, raw counts can favour the wrong group. At practice scale, a revised manual can be available while the older Method remains in use.

The language helps readers make those connections without imposing a complete intervention-and-return sequence on every request. Its gain is a supported maintenance decision, feasible selected work and an account of what the evidence supports using afterwards. A recommendation or a decision to retain an adequate policy can be that complete result. Keep a stronger claim open only where its own conditions are unmet.

The maintained subject is the functioning of Systems in use, especially physical and cyber-physical equipment under identifiable operating conditions. Maintenance includes preserving or restoring the required contribution and selecting its policies, support and programme. It interacts with engineering design, operation, organizational provision and asset management. A choice about an asset's continued use, renewal, replacement, repurposing or withdrawal retains its own value-oriented decision, as do a new service concept and a changed engineered design.

For one pump, selecting maintenance policy or an intervention to preserve or restore required functioning is a maintenance result. Comparing whether to continue its use or choose another asset option by value, costs, risks and service effects is an asset-management result, even for that single pump. Conversely, coordinating a fleet's maintenance programme remains MNT.13. A replacement may occur in either question; the verb, horizon, job title and number of assets do not decide the boundary. One case can need both contributions.

The adjacent Engineering Asset Management Principles Framework concerns engineered assets, asset Systems and portfolios. Related [Enterprise Asset Management](https://www.sap.com/resources/what-is-eam) terminology also includes substantial physical-asset, maintenance, information and cross-functional practice; it does not mean software alone. The two field expressions do not make every external source's scope identical. A particular receiving question identifies which asset-management contribution is needed. Asset existence and use over time are distinct from how engineering Work is organized; no universal sequence of engineering stages follows.

## MNT.Reference:2 - Organizing the Methods around different results

The sixteen patterns are grouped into four publication Parts:

- Part A identifies the maintained use, chooses policy and interprets failure and condition through [MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary)–MNT.4.
- Part B makes a present response feasible and properly bounded through [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority)–MNT.8.
- Part C distinguishes performed intervention, restored functioning and return to use through [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention)–MNT.11.
- Part D maintains information, programme learning, Method choice, simultaneous coordination and cultural continuation through [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity)–MNT.16.

These are navigation groups. They do not assert four stages of every job or one composite Method containing all sixteen contributions. Enter a Method where the question starts, using current adequate evidence or a qualified equivalent result.

A typical condition-to-intervention route starts with an interpreted condition from [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance) and a choice from MNT.6. Readiness from [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) and operating coordination from [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) qualify feasible performance. Use [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) to establish the protection and permission for the selected act. Apply [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention) to establish what work was performed and the resulting configuration, [MNT.10](#mnt10---verify-restored-functioning-after-maintenance) to verify functioning, and [MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) to hand back control and obtain permission to resume use. Stop earlier if you have enough to answer the request.

Other questions use different connections. [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity)'s maintenance history supports [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) only where events and exposure are comparable. [MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change) compares a Method's practical worth; [MNT.16](#mnt16---deliberately-continue-and-change-maintenance-culture) examines whether variants are transmitted and enacted in the practice population. [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) handles common conditions that separate successful job decisions cannot establish.

**Constituent actions in ongoing work.** During a repair, a diagnostic observation may constitute part of locating the fault, and fault location may be part of restoring the equipment's required functioning. The relevant skills lie at several grains: handling the instrument, interpreting the reading under the operating conditions and coordinating the intervention with the maintained service. If the service must remain available through standby equipment, a diagnostic action that would disable that standby changes the whole arrangement. [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) compares the affected commitments; B.1.5.EW helps expose the connection. Completed diagnosis leaves the repair, functioning and hand-back questions with their own Methods.

To design a maintenance method, work back from the required functioning, finding or act. For restoration, trace the shortfall to the part of the service that must change. For continued service, trace what must remain available and for how long, including during the work. For a finding, trace what could have produced the symptom and the report (MNT.3 §4). If two accounts still fit but give different answers, look for evidence that separates them. Check the remaining alternatives before settling the finding. For an assigned act, identify its prerequisites from the terms of the work. Use the applicable equipment procedure to identify the work needed to obtain missing observations or to put the equipment in the state the next operation calls for. For a gap in service coverage or authority, check the operating arrangements and the scope of the permission separately. Follow the proposed operations forward. Will each result still apply to the configuration the next performer will actually use? A specialist may supply a finding from earlier work, or the order may require a separate inspection now. Establish what the agreement requires before assigning the work. To explain a completed restoration, follow the performances, the configuration on which each acted and the result the next performer actually used. A method description supports a claim about the intended arrangement. A dated record can establish an act even when its recipient took no part in the inspection.

## MNT.Reference:3 - What the principal objects mean in practice

A maintained System is the equipment or other System whose contribution is at issue. A part is a constituent; a part number can describe many such individuals. A configuration is the relevant actual arrangement and values over an interval; a configuration description carries claims about it.

An observation says what was measured or inspected. A diagnosis explains the condition to the degree supported. A prognosis concerns future condition under stated assumptions. The maintenance choice uses these accounts but also considers feasible response and consequence.

A policy is the reusable selection of task and applicability conditions. An intervention decision selects a response now. A Method is a reusable way of obtaining a result; this framework's pattern prose explains those ways. A plan describes intended work, while the performed work and its effects require evidence of what occurred.

Use these distinctions when they affect what the evidence establishes or what someone needs to do. Ordinary equipment and maintenance language is enough elsewhere. FPF supplies the general recognition, evidence, comparison, permission and assurance Methods. MNT adds the failure, task, support, operating and restoration reasoning that those general contributions do not decide by themselves.

## MNT.Reference:4 - Competing values and the whole-use constraints

Maintenance balances failure consequences with intervention burden and disturbance. Earlier detection is useful only if its interpretation and response can improve the result. More stock, inspection or data can help, but also consume resources or displace more valuable work. A programme decision includes whose downtime, effort and exposure are counted.

Two applications illustrate constraints on the complete job. [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation)'s PS17 calculation accounts for the complete outage, including controlled testing, restoration and contingency. [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work)'s shared-specialist example compares the combined demand, not just each job's separate fit. For one intervention trace the loss of service through each change of configuration until service is restored. With shared resources also check which work can serve several jobs and whether the remaining demands can be met together. Either question can arise within the same intervention plan.

Where a protective or administrative requirement is disputed, assess its merits as well as preserving its present force. From the requirement, its rationale or a relevant failure report, identify whom or what it protects and how harm could occur. To assess what the disputed provision adds, compare, on paper, the current rule with the proposed change or with the other provisions alone under the same service demand. What harm would each arrangement prevent, and what evidence supports the difference? Include the full burden and any harm displaced to other work. Identify who can amend the requirement. Harmful retention or tightening deserves the same scrutiny as harmful relaxation. The existence of a rule does not prove its proportionality; disagreement with it does not cancel its authority.

## MNT.Reference:5 - Architectural Rationale

The language follows recurring differences in maintenance decisions. Policy is reusable across cases; diagnosis and intervention choice concern the present case. Support and operation can defeat a technically plausible repair. Protection governs a selected act. Intervention, functioning and permission produce different claims. History, fleet learning and practice continuation work across longer horizons and populations.

Collapsing these questions into “maintain the asset” would shorten the index but leave the practitioner to invent their connections. Turning them into one mandatory workflow would create a different failure: a sufficient recommendation would wait for part certification, an outage and release that the advice request never asked to perform. The conditional arrangement retains professional depth and useful early completion together.

A technology ladder from reactive through predictive to autonomous is also insufficient. Corrective maintenance can be appropriate for an obvious low-consequence failure; a hidden protective function can require failure-finding; a sensor can detect the fault yet give too little warning for the available response. For both maintenance policy and Method decisions, compare the responses the alternatives make possible and their cost for the intended use.

A maintenance taxonomy is useful for finding omitted topics, but it does not tell the reader how to obtain a supported result. GFMAM and IAM contribute breadth and neighbouring boundaries. The domain Methods transform those concerns into decisions about failure, response and continuity.

Systems Engineering contributes configuration and enabling-arrangement results. Operations contributes capacity and work-management results. Method Engineering contributes general practical-worth and variant comparisons. Their presence does not settle maintenance-specific policy, diagnosis or restoration. Conversely, MNT does not take over the investment, service-design or general administration decisions of its neighbours.

This arrangement has a cost: users sometimes need to reconcile several qualified results. It is worth that cost when the distinctions prevent an incorrect maintenance or operating decision. Prefer a direct equipment procedure or an existing specialist answer when it fully answers the current question. A specialist profile may be preferable when a jurisdiction or equipment family needs substantially different authoritative content.

## MNT.Reference:6 - Applying and checking the whole language

Start with what the recipient must decide, obtain or do. For a decision about taking equipment out of service, trace the service to the parts, connections and standby arrangements that could change the answer. At each scale, keep the distinctions the recipient needs. If two installations look alike in the model but only one can continue serving its users during an outage, establish which configuration will be used, retain the distinguishing connection, or find a bound that settles the decision for both. A qualified result for the whole service can already suffice.

Follow the relations the conclusion requires. For simultaneous service, establish which unit states and loads can occur together. For successive operations, establish what the first leaves available to the next. For a rule covering alternative operating conditions, establish that the conditions cover the required cases and that the rule gives a warranted answer in each. When service is guaranteed, can those responsible choose a response in time that works across the cases they still cannot tell apart? Follow each possible continuation from that choice (MNT.7 §4, MNT.15 §4). An aggregate measure can settle a service-wide threshold while concealing a shortage at a particular outlet.

For a proposed admission rule, specify who can authorize intervention, the information available before they decide, and how admitting a job will preserve the service owed while other permitted jobs are in progress. A qualified rule can admit work conditionally before particular jobs or resources have been assigned. If users already have a right to start under specified conditions, show how the rule honors that right as well as protecting service. A rule that defers every job cannot meet a promise of access to maintenance.

When the question concerns the organization of the maintenance work, identify the operations the Method requires and who can perform them. For an account of a particular job, establish which performances belonged to it. A supplier's earlier inspection can provide applicable evidence even when that inspection was outside the job. Use sufficient existing grounds for a recommendation. To return equipment to operation, establish the required protection, functioning and permission.

When using the framework, avoid reading the Parts as stages, treating a closed work order as restored service, taking a prediction score as maintenance value and mistaking a published Method for its adoption. The relevant corrections are embedded in [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response), [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention)–[MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required), [MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change) and [MNT.16](#mnt16---deliberately-continue-and-change-maintenance-culture).

## MNT.Reference:7 - Assumptions, costs and limits

The principal examples concern industrial equipment and draw on aviation for specific protection and human-performance questions. They do not establish a universal transfer to software services, nuclear facilities or every other maintenance setting. An application needs the equipment's failure and operating basis and the protection rules that apply to it now.

The language favours explicit supported claims. That can reveal an uncertainty that an informal plan concealed. It can also save investigation or paperwork when a smaller answer is sufficient. The intended gains are better maintenance reasoning and fewer unsupported conclusions about what can follow. Claims about effects on failures, costs or exposure need evidence from practice.

All application names, observations, quantities and outcomes in this edition are constructed. They illustrate how to reason from the stated conditions. A measured-effect claim requires its own population, comparator, observation and causal basis.

## MNT.Reference:8 - Shared source synthesis and useful neighbours

The selected line combines mechanism-sensitive task choice, evidence interpreted for its receiving decision, feasible support and action-specific protection. The serious alternatives are taxonomy-only guidance, technology ranking and task-completion-only control.

The professional sources contribute selected findings and principles. A citation here supplies neither a complete intervention procedure nor an optimum for every setting. A research model's gain remains bounded to its assumptions; a regulator's text remains bounded to its jurisdiction and scope. The source account below gives direct returns, inspected scope and the change that should prompt reconsideration.

The following general contributions are available in FPF: [FPF A.1.SCR](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a1scr---finding-the-acting-or-changed-system) for System recognition; [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) and [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) for evidence and measurement; [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) for comparison, advice and evidence demands; [FPF A.2.2](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22---system-capability-conditions-measures-and-fit) for capability; [FPF A.2.8.PER](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition) for permission; [FPF B.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b3---is-this-claim-supported-for-this-use--trust-and-assurance-calculus) for assurance; [FPF E.23](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e23---quality-improvement-loop-method) for improvement; [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) for a needed cross-structure synthesis; and [FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) for cultural relations. MNT uses their results where needed rather than requiring their complete records at every entry.

Use the relevant result from a neighbouring practice. Consult its publication if you need the method. [SYSE.12](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse12---develop-or-retain-an-engineering-platform-for-practitioner-work) helps develop the enabling arrangement consumed by MNT.5. [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) supplies the identity and effectivity basis used by MNT.12. [OPS.10](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) supplies qualified capacity used in MNT.7. [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) helps resolve a conflict between shared work arrangements in [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work), while [FPF C.11.MV](../../FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option) and [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) support practical-worth and Method-variant questions in MNT.14.

## MNT.Reference:9 - Returns to engineering and operating practice

**Could we maintain the system as designed?** While the layout is open, take a failure the installation must cope with. [Find which assemblies the crew could isolate, reach and repair or exchange](https://fpf.tools/MNT.1:4). From the service due during and after the work, work back through return to use, verification and repair to the access, tools, protection and time each operation needs (MNT.5–11). Who or what will supply the service while those means are occupied? If the arrangement falls short, try [changing which parts come out together](https://fpf.tools/SYSE.5:4), improving access or providing another standby. [Check the effects on other users](https://fpf.tools/SYSE.17:4) and trace the intervention through the revised design. The designers can use these conditions before choosing the layout.

Use [SYSE.12](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse12---develop-or-retain-an-engineering-platform-for-practitioner-work) for enabling-platform questions and [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) for configuration. The relevant OPS results support management of maintenance Work and provision.

For a maintenance decision that depends on a controller, distinguish the command recorded, the action the equipment took, the condition observed and the use of that observation in the next decision. A receipt can establish issuance of a command when it identifies that event. A logging channel can preserve a reading that never reached the controller in time. Match the sample and command identifiers to the controller’s actual input, update time and rule in force. If it would have issued the same command on the previous sample, the command alone cannot show which value it used. If selection of observations or retained state for control is the open design question, [CAD.5:4.1](CONTROL-ARCHITECTURE-DESIGN-PRINCIPLES-FRAMEWORK.md#cad541---fix-the-action-time-and-the-control-relevant-distinctions) works from the actions that must remain feasible at the decision time. Bring the resulting observation, timing and operating assumptions back to the maintenance claim.

For related explanations across the engineering languages, use the [Engineering DPF Suite Reference](ENGINEERING-DPF-SUITE-REFERENCE.md). Direct governing Methods remain with FPF and the named DPF patterns. A source catalogue can help you find the governing work. Its entry provides no independent confirmation of a claim from that work.

## MNT.Reference:10 - Framework boundary and revision

The framework's code remains MNT. Earlier references to Maintenance Engineering Principles Framework name this same product; the fuller name makes the engineering-and-management scope explicit. PatternIDs identify its continuing practical contributions; Parts and positions describe this edition's reading order. A changed title or publication position does not by itself create a new Method. A changed problem, action or result needs an explicit continuity decision and a return for affected users.

The first edition has no separate jurisdictional or equipment profile. The constructed examples teach the reasoning. Claims about adoption in organizations or effectiveness across settings need evidence from practice. For a live intervention, use the competent equipment sources and operative requirements of that setting.

Refresh the affected contribution when new failure behaviour changes a policy, a measurement or operating change invalidates interpretation, a support or authority change alters feasibility, an installed change defeats earlier verification, or comparable fleet evidence changes the programme. Reconsider a Method when a serious alternative changes its practical worth, and a cultural account when enactment or its conditions change.

A new source date alone need not reopen a completed maintenance answer. Conversely, an old but applicable source can remain useful with its stated limits. For a specialist legal use, recover the law and procedure in force for that use instead of relying on the dated illustrations in this edition.

Give the part of the answer that the evidence supports. If the request ends there, the work can be complete. If another finding or action is due, say what remains to be done and on what terms. For an optional inquiry, weigh what it could establish against its burden and check who can authorize it.

For source qualifications, citation and edition information, see the [Sources and Edition Notes](#maintenance-engineering-and-management-principles-framework-sources-and-edition-notes).

## MNT.Reference:End


# Part A - Maintained Use, Policy, Failure, and Condition

## MNT.1 - Identify the Maintained System, Use, and Permission Boundary

> **Type:** Method
> **Status:** Stable

### MNT.1:1 - Problem frame

Use this pattern when it is unclear which equipment a maintenance concern involves or what must keep working, in which configuration, for whom or under whose control. A planner asked to “fix PS17” needs a sufficiently bounded question before choosing a task or promising an outage.

Frame the maintenance question in terms the recipient can use. Identify the System, what it must do and any conditions on access or return to operation that affect the answer. If the request already settles those points, use it. To decide how to respond to the condition, use [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response). To check whether the proposed work will have the support it needs, including a suitable spare where required, use [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority). A change to the plant's service concept calls for the responsible engineering and operating decisions.

### MNT.1:2 - Problem

A stock number can identify a type of spare. An equipment tag may stay with a position through several replacements. Which unit occupied that position when the fault appeared, and what did the service require of it? Even a successful repair can leave the service unavailable if the team overlooked a shared controller, cooling supply or bypass.

The party requesting a recommendation may lack authority to stop the equipment, authorize intrusive work or accept restricted operation. Identify who can authorize the work before making a commitment to act.

### MNT.1:3 - Forces

A narrow boundary keeps the question answerable, but omitting a shared dependency can make the answer unusable. A broad inventory may reveal more equipment while delaying the urgent decision. Required functioning also varies with load, season and time horizon; a configuration adequate for reduced summer demand may be inadequate for peak demand. The useful boundary includes what changes this maintenance answer, not everything connected to the machine.

### MNT.1:4 - Solution

What must the recipient learn, decide or do? What are you to deliver, and by when? They may need an assessment of equipment condition, a policy, advice, an actual repair, evidence of functioning or a return to service.

**Can the advice be given before the work is ready?** Consider the combinations of conditions still possible. Could delays that the team can absorb separately prevent timely restoration if they occur together? Which response would you recommend in each case, given the time and risks involved? If the recommendation could change, obtain the missing evidence, qualify the recommendation or compare other responses ([MNT.6 §4](#mnt64---solution)). If the same advice holds in all remaining cases, give it with its conditions. That can complete a request for advice alone. The team may still have to establish that a particular crew or spare is suitable for the job ([MNT.5 §4](#mnt54---solution)).

If only a service shortfall is known, locate the affected point and time. Follow the supply and control connections back through the equipment in use then, including shared supplies. Keep more than one candidate if the evidence permits it. For an individual job, locate the actual unit and maintenance-relevant configuration. For a proposed policy, identify which installations, duties and times its terms would cover. A request about one recorded inspection can start with the item and time in that record. Where identity matters, find out what the tag identifies. For a position, use the installation and removal history to identify the unit in place at the time ([MNT.12 §4](#mnt124---solution)). Reconcile the installed constituents with the applicable descriptions where a difference could change the answer. If a configuration detail is unknown, ask which findings or actions depend on it. Establish what you can and identify what the missing fact still prevents.

**What must keep working?** Follow the service to the work that depends on it. On paper, vary the service level or duration. Trace its effects on the work and on others exposed to the change. Where possible, establish with those affected which losses matter to them even if work continues. Compare the service needed with any commitments the operator has made. Check the operating rules and the engineering limits for the installed configuration. Does a limit apply to the whole service, to particular users or to the equipment itself? For the service needed and for any service promised, specify the level of performance, delivery point, operating conditions and duration. Where there is a promise, identify any work that could still fail if the operator delivered exactly what was promised. What observable shortfall would count as a functional failure even while the equipment keeps running? Establish how much service loss is permissible. Check the evidence for available capacity, including any fallback, under those same conditions. If a limit or permission must be set or changed, obtain that decision from its authorized holder.

**Which functions could fail while normal output stays the same?** Check the protection and standby arrangements against the events the installation must handle. For each relevant event, identify what the equipment must do, how well and how soon. Could normal operation look the same if the response had failed? If so, look for evidence of how the equipment responds to that demand under the required conditions. [MNT.2 §4](#mnt24---solution) helps decide whether a failure-finding task is warranted.

Trace the required contribution through the installed connections. Which supplies, controls or other units would the work affect, and which duties depend on them? Could configurations or operating states that fit the same evidence differ in the service to a user or in what the crew must verify? Follow the connections that could account for such a difference. Stop when the remaining details, taken together, cannot affect any requested answer, its grounds or the work due ([MNT.Reference §6](#mntreference6---applying-and-checking-the-whole-language)). If several units share an electrical supply, can service continue with those units isolated together? Check what each fallback can deliver under the planned isolation. Include affected people and other Systems wherever exposure, access or loss of service matters to the answer or limits the available work.

**What could the team repair or replace?** If the scope of work is open, start with the locations still consistent with the evidence ([MNT.3 §4](#mnt34---solution)). Use the installed arrangement and applicable maintenance procedures to find what can be repaired in place and which assemblies containing the fault can be isolated, reached and exchanged. The defective part may be inside a larger line replaceable unit. For each option, identify what the crew must disconnect, what can keep running, which connections and functions they must verify afterwards and what work remains on the removed unit.

Would the proposed work restore the required function? If the fault could lie outside the assembly, or a common cause could defeat its replacement, seek the evidence that would change the choice or find a response that covers the remaining possibilities ([MNT.6 §4](#mnt64---solution)). When the work is already specified, check its scope against the duty and configuration at hand.

Who may request the advice, and what may you tell the recipient? If a restriction also covers what the recipient could infer, consider the answer together with what the recipient already knows. For advice alone, settle the questions of authority that affect giving, interpreting or using it.

For the proposed work, use the operating rules and any applicable permits or delegations to establish who may permit access, stop operation and authorize the intervention. Who will have control? If control changes hands, who may transfer it to whom? Identify both who may authorize a return to use and whom those terms allow to resume use, including any restart. Check the scope and duration of each authority the proposed work requires. A participant who holds one of these powers may need separate authority for another.

Return the question in the existing work discussion or record. Identify each requested result, the equipment and configuration concerned, the required duty and period, and any operating limit, restriction on authority or unresolved fact that could affect that result or the work required. If the existing request already does this, use it.

**What does the test order require?** Does the requester need a test design, the performance of a specified test, a finding or a combination of these? An applicable earlier finding can settle a question about functioning. If a new test is required, keep it in the plan.

To design a test, take the duties and operating conditions you identified. How could performance fall short at each point of use, or a required response fail? Could the available readings agree in two states that call for different actions or give different answers to a question you must settle? Use the equipment connections and failure mechanisms to find where, when and under what load a difference could be observed. Check whether the observations together with existing evidence suffice under the acceptance criteria ([MNT.10 §4](#mnt104---solution)). If not, revise the test or identify what it leaves open. A supplied test may leave interpretation to the engineer. Before treating the work as evidence of design skill, find out who chose the conditions and observations.

For a consequential reliance claim, inspect the identity evidence, operating-source applicability and actual permission basis. Recognition of the right equipment is a lighter claim than assurance that a proposed act is permitted. A disagreement about the merits of a requirement belongs in a separate appraisal under [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden); it does not silently alter present authority.

### MNT.1:5 - Archetypal Grounding

In the constructed PS17 case, the request on 18 September 2026 concerns PumpTrain-PS17-B in configuration C41. Its bearing vibration is rising. The planner is asked whether to recommend bearing replacement at the next suitable outage. Permission to begin removing the bearing is a separate question. DistrictHeatingOperation-East can tolerate the agreed reduced-capacity state for four hours under the demand and standby conditions in its capacity assessment.

The planner compares the flow and pressure needed at the district heating delivery point this season with the agreed service. The running pump could supply both together even if the standby pump would fail to start on demand. The planner checks whether the evidence covers startup within the allowed delay under the load and supply conditions in the capacity assessment, then traces the standby supply against the proposed isolation boundary. Successful startup with the normal supply intact would not settle this second question. The planner checks that the capacity assessment covers the proposed isolation.

Inspection locates a defect in the bearing. In this installation the procedure allows the team to replace the bearing on site. That requires taking the pump train out of service. In this case the standby remains available and can provide the agreed service during isolation. The mounting and lubrication findings support replacing the bearing without changing the design. Given the permitted temporary duty and the alternatives compared in [MNT.6 §5](#mnt65---archetypal-grounding), the planner can recommend replacement. To use this outage the team must receive timely confirmation from the specialist that the spare is suitable for C41 ([MNT.5 §5](#mnt55---archetypal-grounding)). The operating controller decides whether to authorize shutdown and whether to permit the receiving operator to resume the duty.

If the standby train later becomes unavailable, the planner must reassess the service the other equipment can provide and whether the work can still be scheduled. The earlier assessment no longer justifies the four-hour allowance.

For a small noncritical fan with an unambiguous tag, known function and a currently applicable work procedure, the existing identification can be enough.

### MNT.1:6 - Bias-Annotation

An equipment register can omit a shared supply or a contractor's access needs. Find out who could lose service and who controls the affected equipment. Include the people and organizations whose exposure or authority affects the answer or the work, even if they have no entry in the register.

### MNT.1:7 - Conformance Checklist

For the requested use, can the recipient identify the item or range the claim concerns and the configuration distinctions that affect the answer? If a finding about a constituent decides a question about service, what supports the connection under the required operating conditions? Is required functioning tied to the relevant operating envelope and horizon? Are material service dependencies and loss allowances supported? What must any test establish? Does the order require you to design it, carry it out or interpret its results? If the scope of repair is open, what can the team actually separate and restore in this installation? Where authority affects the next step, have you distinguished who may permit access, authorize the work, transfer or accept control, authorize a return to use and resume operation?

An adequate existing answer closes this identification task. These questions do not require a complete inventory, a new permission record for advice or examination of unaffected constituents.

### MNT.1:8 - Common Anti-Patterns and How to Avoid Them

“Fix asset 204” leaves the required service unstated. Ask what the unit must contribute, under which conditions, and how to check that contribution after repairing a component. Include any required response that normal operation would leave untested. Stop tracing dependencies when the remaining details together cannot change the answer, the evidence required or the work due. For a bearing repair, check a shared supply if isolation could disable a standby unit.

A requester's urgency can also be mistaken for operating authority. For advice alone, check what the recipient may receive and give the recommendation within those limits. Before intervening, establish that the applicable authority covers this work ([MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention)).

### MNT.1:9 - Consequences

The recipient can see which equipment, duty and decisions the answer covers. Checking what the installation can deliver against what users need and any service commitments takes effort and can reveal why the question cannot yet be answered as phrased. Even when an operating limit or a missing permission prevents the work, the recommendation can help the recipient decide which condition to address.

### MNT.1:10 - Architectural Rationale

Function, configuration and control are identified together because each can invalidate the same apparently sensible repair. Checking them together can reveal that the team is about to diagnose the wrong unit or rely on permission that covers a different intervention. For a condition, policy or fleet question, you can start with existing identification if it is adequate.

Maintenance retains the function-in-use question. Broader investment, disposal and service redesign remain decisions of their own practices.

### MNT.1:11 - SoTA-Echoing

Which service and performance requirements must the maintenance regime sustain? This question follows from the account of maintenance delivery in [IAM’s *An Anatomy of Asset Management*, version 4 (2024), §7.7.5](https://theiam.org/media/5615/iam-anatomy-version-4-final.pdf#page=84). Use [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) for configuration identity. The historical [NASA RCM Guide, §§4.1.1–4.1.3](https://www.nasa.gov/wp-content/uploads/2023/06/nasa-rcmguide.pdf#page=34) relates system boundaries and performance requirements to functional failure. In [Driessen and colleagues’ analysis of line replaceable units](https://doi.org/10.1002/nav.22146), connections and disassembly affect the choice of which parts to replace together. For a given installation, use those distinctions to find the options its design and procedures allow. Here the practitioner also establishes who controls the proposed change and which service obligations still apply during the work. Reopen the boundary when a changed use, installed configuration or shared dependency could change the maintenance answer or invalidate its grounds.

### MNT.1:12 - Relations

[MNT.2](#mnt2---select-and-reopen-the-maintenance-policy) uses the bounded functioning question to select a policy; [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) and [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance) use it to interpret failure and condition. [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) and [MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) develop the action-specific permission and return-to-use results. [FPF A.1.SCR](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a1scr---finding-the-acting-or-changed-system) supports System recognition, [FPF A.2.8.PER](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition) supports permission and [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) supplies configuration identity and effectivity. [OPS.10](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) supplies an operating capacity result when the maintenance question consumes it.

### MNT.1:End

## MNT.2 - Select and Reopen the Maintenance Policy

> **Type:** Method
> **Status:** Stable

### MNT.2:1 - Problem frame

Use this pattern when a recurring maintenance task, inspection interval or proposed technology needs a reason to be retained or changed. A calendar says “replace every year,” but the planner cannot explain which failure this prevents or why a different task would be worse.

Choose a reusable maintenance policy for the identified functioning and failure situation. Here a policy states which task applies and under what condition it is performed. The first result can be a justified decision to retain the current policy. A one-off response to today's condition belongs in [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response); a fleet-wide support and work decision belongs in MNT.13.

### MNT.2:2 - Problem

Task frequency and technical sophistication are poor substitutes for policy reasoning. An age-based replacement may remove a wear-related failure, do little for a largely age-independent fault or introduce a new installation fault. A sensor may observe degradation without leaving enough time to obtain a part and act.

A policy therefore needs a credible connection between failure behaviour, what the task can change, the consequence of waiting and the practical burden of intervention.

### MNT.2:3 - Forces

Prevention can avoid an expensive failure but consume useful component life and introduce disturbance. Frequent inspection can shorten detection delay while consuming access and interpretation effort. Keeping stock shortens response time but ties up resources and can leave obsolete parts. Hidden protective functions create a different trade-off from failures that operation immediately notices. Compare these consequences within the maintained use; do not reduce every value to downtime alone.

### MNT.2:4 - Solution

Start from the required function and a failure account sufficient to distinguish policy alternatives. Identify the loss of function, credible mechanisms and consequences. When one policy covers several mechanisms, check each mechanism that could justify a different task. Retain uncertainty where it matters rather than inventing a lifetime distribution from sparse events.

If the choice is open, construct plausible alternatives. For an assignment to assess one prescribed policy, check the point at issue. To assess whether it will preserve service, follow its actions through the possible failures (§4.1). Check a plan against the actions the policy prescribes. To establish compliance in operation, compare those prescriptions with what was actually done. Compare other policies when the decision calls for a recommendation, a better choice or a conclusion about which alternatives can work. Use the table to compare when each task family can work and what can defeat it.

| Task family | What can make it useful | What can defeat it |
| --- | --- | --- |
| Corrective or deliberate run-to-failure | Failure is detectable and its consequence, recovery demand and collateral effects are acceptable for the use. | A hidden protection loss, unacceptable exposure or unavailable recovery capability makes waiting untenable. |
| Age- or usage-based action | Failure behaviour and restoration effectiveness support acting before a relevant age or usage condition. | The chosen measure of age or use is a weak predictor, or replacement repeatedly introduces faults. |
| Condition-based action | An observable condition changes early enough to support a useful response. | The relevant failure is not detected, the alarm is unreliable, or response lead time exceeds the usable warning. |
| Failure-finding | A task reveals loss of a function that normal operation does not expose. | The test misses the relevant failure or creates unacceptable exposure without adequate controls. |
| Opportunity-based combination | Shared access or downtime makes coordinated tasks worthwhile. | Bundling consumes useful life, creates interference or overcommits the outage. |

For each credible alternative, explain what performing the task changes. Include imperfect repair, task-induced defects and residual failure modes when material. If no acceptable maintenance action addresses a serious failure, return the specific redesign, redundancy or changed-use question to engineering or operation. Adding inspections that cannot reveal or alter the failure is not a substitute.

For prevention on warning, allow for missed readings, time to an informative observation, interpretation, support, access and intervention. Establish bounds for this duty and detection threshold. A later signal may still help recovery.

Compare alternatives over similar operating horizons. Trace who would experience a loss of service, exposure, disturbance or environmental effects and who would supply labour and material. Establish with those affected, where possible, how they value the differences and the uncertainty. State which trade-offs have been accepted and by whom. Existing evidence may settle the choice. For optional inquiry, weigh the value of resolving a material uncertainty against acquisition, interpretation, delay and displaced work.

State the chosen policy in actionable terms. Name the applicable population or configuration, task, trigger or interval basis, relevant support assumptions, response to an out-of-scope condition and the evidence or changed use that would reopen it. Where an operative requirement fixes a task, preserve its current force. A separate merits appraisal may support a request to the authorized rule holder; it does not authorize unilateral relaxation.

For a guarantee across installations, ask whether the chosen rule can be followed with the observations, authority and support available by each decision time. Which alarms can coincide? For each possible combination, find the work that could serve several installations together and the work that would compete for the same time or provider ([MNT.15 §4](https://fpf.tools/MNT.15:4)). A common operating limit can settle the policy question across a family before any member has failed.

#### MNT.2:4.1 - Turn a task family into a usable policy

Use an adequate existing task and trigger directly. When they are unsettled, follow a possible loss of function back to the last occasion for an effective response. Look for something the team can observe before it must commit, such as a change in condition, accumulated use or an access opportunity. Try a rule on that basis, including histories in which the same indication occurs without the loss. If there is no timely indication, compare prevention without warning and recovery where permitted. Specify what observation, age, usage or opportunity starts the response, when that information becomes available, what action follows and what functioning is expected afterwards. A condition-based candidate includes its observation schedule and response; a scheduled replacement includes what happens if failure occurs first.

Apply each candidate to the same supported failure and operating account. Follow the relevant histories from functioning through degradation, discovery and response to the resulting state. Include a failure before the planned task and the condition after imperfect repair where those branches matter. Use [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance)'s failure account and [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance)'s condition account; obtain an applicable equipment-specific model when projection needs further transition or task-effect evidence. If a consequence needed for the comparison cannot be supported, return that missing contribution rather than assign the desired effect to the task.

Derive the consequences of those histories over a common horizon. Count functioning obtained, losses before detection or restoration, repeated task demand and support constraints. Weight possible histories only where the probability basis supports it; otherwise compare the supported bounds or scenarios. For each policy, check compliance with applicable rules and commitments. When comparing burdens, show which consequences exceed established limits and which those affected judge unacceptable, with the grounds for each. Use [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) with the resulting alternatives and comparison basis to select a policy, retain several alternatives or return the unsettled choice.

For a condition-based candidate, place detection and response on one time basis. Let `W` be a supported lower bound on the warning from the proposed detectable condition to unacceptable functioning under the intended duty. Let `I` bound the wait to the first informative observation under permitted losses and `L` bound the elapsed time for subsequent interpretation, support, access and intervention, including the selected uncertainty allowance. Timing is assured across those histories if `I + L < W`. Equality also suffices if completion at the boundary still prevents the loss. When the bounds fail this test, compare the wait and subsequent response with the warning on the [same admissible history](https://fpf.tools/MNT.2:5.2). One history that finishes late defeats the timing guarantee for this policy. To rule out a timely response even once, exclude it on every admissible history. To rule out a guarantee under the stated terms, show for each permitted policy that a late or missed response is possible or that the policy fails another binding condition. Different histories can defeat different policies. Derive elapsed `L` from the sequence of tasks and the work that can overlap through [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) and MNT.7. Establish the measurement and support conditions anew if you change the sampling interval, the detectable trigger or the preparation. For example, with periodic observations spaced by `h`, at most `m` consecutive misses and immediate recognition at any successful observation after onset, the wait is at most `(m+1)h`. For strict completion try `h < (W−L)/(m+1)` when `W > L`, and check that the proposed schedule still supports those bounds. A timing fit still needs adequate detection and an effective response.

For a hidden protective function, follow possible exposure through missed detection to restoration or effective substitute protection. Compare the consequences of a demand during that interval and the exposure the test itself creates. Use the test’s coverage and the relevant failure and demand model. Normal production alone can leave the protective function untested. See the [choice of task in §5](https://fpf.tools/MNT.2:5).

##### MNT.2:4.1.1 - Build and improve a predictive maintenance option

Use this branch to develop a maintenance policy whose response depends on a forecast or other conditional estimate. An adequate existing estimate and decision rule can be used directly. A competent practitioner's condition assessment can supply the estimate; fitting a statistical model is one possible means.

Start with the decisions the estimate should improve. Determine the available interventions and windows, what continued operation may lose, and what an earlier intervention consumes or disrupts. Connect observations available at the decision time to an estimate of the relevant failure or functioning, then to an intervention rule. This makes the forecast useful through the action it permits and the functioning that action can obtain.

Apply each candidate rule to the supported histories described above. Compare the resulting functioning and burden, including early interventions, missed failures and delays. Examine which differences between estimates change the chosen response. A smaller prediction error that leaves every consequential action unchanged may add little maintenance value; an error near an action boundary can reverse the choice. Check what service the users would still get against what they need. Check separately whether the response complies with the operating rules and commitments (§4.1).

**How accurate does this estimate have to be?** When the aim is to minimize expected cost, compare responses on the same horizon. Include support, failure before intervention and what happens afterwards. For a short calculation, divide the possible service histories into a finite list of cases. Count each history in just one case. If the chances of those cases change with the response, calculate each expected cost with its own probabilities and compare the totals. With the same chances under both responses, compare costs within each case. For each case of positive probability, subtract the mean cost of keeping the current response from the mean cost of changing it, both for that case. If you group failures by time interval, use the distribution of failure times within each interval under each response to find those means. The chances of failure in the interval can agree while one response delays the failures within it. Include any histories with no failure. Weight each difference by the probability of that case and add. This gives the difference in expected cost because each history counts once. A negative sum favours changing. Keep any duty to respond even to a possibility given zero weight. With more than two cases, bound the sum over all distributions consistent with the joint probability constraints. If a limiting value would be a tie, check whether any allowed distribution attains it. For fixed differences and linear constraints on the probabilities, this is a pair of linear optimization problems. Compare both bounds with zero, including the possibility of a tie.

For two mutually exclusive outcomes covering all possibilities, with fixed cost differences `d₁` and `d₀`, let `p` be the probability of the first. The difference is `d₀ + p(d₁ − d₀)`. If the differences are equal, the ranking is independent of the estimate. Otherwise the responses tie at `p = d₀/(d₀ − d₁)` if that value is possible. Compare the possible estimates with that point, even if the point itself is unattainable. Estimates on opposite sides favour different responses. For a nonempty closed set of estimates, compare the smallest and largest. The difference at any intermediate value lies between those two results. When the weighted cost difference is zero, both responses cost the same in expectation. With more options, check which are actually cheapest. An error matters for this criterion through the extra cost of the action chosen under it. Include the burden of obtaining the estimate itself when comparing policies ([§5.3](https://fpf.tools/MNT.2:5.3)).

**Will the decision alone tell the next engineer enough?** Keep the two outcomes and the probability assigned to each fixed for this comparison. A change in the cost of a stoppage, a repair or a replacement can move the point of indifference. Before releasing the evidence, consider an alternative response. Could a change in support make it worth reconsidering? Calculate the new cost differences, including any earlier commitment of labour or spares.

If the next engineer needs only the ranking, take each cost comparison that could arise. With those costs known, which estimates would the retained record and the other available facts still allow? Use the cost difference above to see whether the ranking agrees throughout that set. Include equality where a tie matters. If the answer agrees for every such comparison and the engineer can recover it in time, that much information suffices.

Try two estimates that the same record might represent. Could **the same change in costs** apply in both circumstances and give different rankings? The engineer would then need another way to distinguish them. If the record alone must settle these differences and every pair can be separated this way, it must determine the estimate itself. For instance, if every interior threshold could apply to either estimate, put one strictly between them. The two recommendations differ. If the terms available depend on the condition of the equipment, knowing the terms can itself narrow the range of estimates. A threshold available elsewhere in the fleet may never apply here. Where costs or times also change the chances of failure, return to the model for the new conditions (§4.1). To explain or revise the estimate itself, retain access to its grounds.

Construct a better response where an obtainable support change makes it possible. Use [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) to establish how the needed part, provider and preparation can be obtained, and [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) to construct a feasible window and service arrangement. Bring the required lead times, commitments and burdens back into the candidate. Advance preparation can shorten the delay between warning and intervention. A different window can make a previously unusable warning actionable. Compare this complete arrangement with the current one, including preparation and recurring support. Recalculate the response rule when those returned conditions change. Recheck when the provider must be committed, even if the intervention can wait ([§5.3](https://fpf.tools/MNT.2:5.3)).

When the forecasting or response rule itself needs development, use FPF C.40:4.7. Supply the permitted variations, the observations each variant may use, its feasible interventions and the maintenance consequences by which its use will be judged. Use the consequences to identify estimate errors that change a useful action, then vary the relevant assessment, trigger or response rule. Compare those revisions through the maintenance consequences of their selected actions. Return the forecasting or assessment rule together with its response rule and support conditions. A small comparison of expert assessments or rules can suffice.

If model fitting is useful, one implementation tunes the prognostic model using a loss derived from the interventions selected by a chosen policy. Keep that policy's windows and consequences with the fitted model. Such tuning can improve maintenance decisions while worsening a prediction score; any required probability calibration claim still needs its own support. Use [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) for a supported failure and task-effect account, including lifetimes censored by replacement. Keep consequences estimated through that account distinct from outcomes observed in maintenance.

Select a feasible change when the current observations, applicable model or reasoned expert estimate make its expected benefit worth its complete burden under the relevant uncertainty. Use ranges, scenarios or a qualitative comparison when they are sufficient. Return the assessment or proposed rule at the scope commissioned, with the assumptions whose change could reverse the choice. For an implementation decision, establish the authority, preparation and intervention the selected arrangement requires. A reasonable estimate can justify acting before the improvement is observed. Seek additional evidence for this decision when its attainable contribution warrants the burden. An agreed trial can also be a deliverable in its own right.

#### MNT.2:4.2 - Compare recurring age-replacement costs when that model fits

Suppose replacement restores the component to an as-new state, successive lifetimes `X` are independent with the same distribution, intervention duration is negligible, expected cycle duration is positive and finite, and costs cover the relevant consequences. For replacement at age `a` or earlier failure, derive the two possible endings from the lifetime model, counting a failure at age `a` as corrective:

- the cycle's operating duration is `min(X,a)`;
- corrective cost `Cc` applies when `X <= a`, and planned cost `Cp` otherwise.

Over many cycles divide total cost by total operating time. Dividing both by the number of cycles gives a ratio of cycle averages. Under the assumptions above those averages approach the expected cost and duration per cycle, so the long-run cost per operating-time unit is

`g(a) = [Cc * P(X <= a) + Cp * P(X > a)] / E[min(X,a)]`.

Compare feasible ages, including continued operation to failure where admissible. To find one age that minimizes the rate on a finite list, suppose expected cycle durations are positive and finite, costs are fixed and nonnegative and the model gives a finite list of possible failure ages. Sort the feasible replacement ages into groups according to which failure ages fall at or before them. Within a group the numerator stays fixed and waiting longer never shortens a cycle. Compare the rates at the latest age of each group. If you need all ties, check the other ages in the winning groups too. With continuously adjustable ages, a group may have no last age. A rate approached just before a possible failure need not be attainable, since failure at that very age counts as corrective. This calculation includes how often replacement recurs. Use another model when downtime, imperfect restoration, changing duty or coupled components invalidate these assumptions; a finite service horizon also needs its own end condition. See [Arts and colleagues, §2.2.1](https://orbilu.uni.lu/bitstream/10993/61558/1/1-s2.0-S0377221724005241-main.pdf) for the renewal-reward basis and its limits. [Section 5.1](https://fpf.tools/MNT.2:5.1) shows how the preferred age can change under the same lifetime model.

### MNT.2:5 - Archetypal Grounding

For PS17, the constructed condition history supports a bearing-related deterioration concern. For this configuration and duty, suppose the existing failure and response evidence also covers the task’s detection, warning and response requirements. The team can retain the condition-informed policy in that range. The reading on PS17 can trigger that policy here. Extending it to other installations requires grounds for the conditions on which it relies there. The present recommendation still depends on whether the needed support and access are available; an alarm alone does not establish that replacement can fit the next outage.

Consider instead a cheap, accessible indicator lamp whose failure is obvious and has no protection role. If its loss and replacement demand are acceptable, deliberate run-to-failure can be a sound policy. Scheduling repeated intrusive replacement needs an additional gain to justify its burden.

The same choice is unsuitable for an otherwise unobserved protective trip function. Normal production can continue while that function has failed. A suitable failure-finding task addresses that detection problem; an operator's observation that “the line still runs” does not. The applicable specialist basis determines the test and interval. Return to the [policy comparison](https://fpf.tools/MNT.2:4) when the function or its visibility changes.

In the 48-pump fleet example, the operating exposures differ, and policy selection is not randomized. Four failures versus six do not by themselves justify replacing the policy. Retain the current policy when its existing failure-and-response basis remains adequate; address the known spare-support deficiency on its own existing evidence. Failure to prove a better rival does not establish that the current policy is adequate.

#### MNT.2:5.1 - Construct an age rule from a failure model

In a separate constructed comparison, a replaceable component lasts 6 or 10 operating-time units, each with probability one half. Replacements meet the assumptions in MNT.2:4.2. The three available candidates are replacement at age 4, at age 8, or at failure. All are admissible for this use. Planned replacement costs 2 units and corrective replacement costs 10, including the case's failure consequences.

At age 4 every cycle ends with planned replacement: cost per operating-time unit is `2/4 = 0.5`. At age 8, half the cycles fail at 6 and half reach planned replacement at 8: expected cost is `0.5*10 + 0.5*2 = 6`, expected duration is `0.5*6 + 0.5*8 = 7`, and the rate is `6/7`, approximately 0.857. At failure the rate is `10/[0.5*6 + 0.5*10] = 1.25`. Age 4 is preferred among these three candidates on the declared cost criterion; this comparison has not searched all possible ages.

Now change only corrective cost to 3. The rates become `0.5`, `2.5/7`, approximately 0.357, and `3/8 = 0.375`. Age 8 becomes preferred. The failure model and task family remain unchanged; the consequence change reopens the interval choice. Use [§4.2](https://fpf.tools/MNT.2:4.2) only while the cycle assumptions hold.

#### MNT.2:5.2 - Construct a condition-response timing candidate

A maintenance planner must set an observation interval that leaves time to intervene. In this example at least 8 hours elapse between the first detectable condition and unacceptable functioning. Assume the first scheduled reading after onset reveals the condition and starts the response. Once started, the response takes at most 5 hours including its allowance. With observations every 4 hours, suppose one possible history combines a 4-hour wait, a 5-hour response and only 8 hours of warning. The response finishes an hour late. With observations every 2 hours, even the upper bound `2 + 5 = 7` hours falls within the warning throughout the stated range. The planner can compare more frequent observation with shortening the response.

Keeping the four-hour schedule can also be justified under different operating conditions. Suppose the only possible pairs of wait and response are (4, 4) and (3, 5) hours. If completing at eight hours prevents the loss, both pairs meet the requirement, although the separate maxima still sum to 9. Conversely, if the two-hour policy can incur a 6.5-hour response after a full 2-hour wait with only 8 hours of warning, that history defeats its earlier guarantee. A revised upper estimate of 6.5 hours alone leaves that question open. [Reconsider sampling, support or another permitted policy](https://fpf.tools/MNT.2:4.1) using the histories the equipment and service arrangement admit. The applicable operating permission still governs use.

#### MNT.2:5.3 - Obtain a useful response from a conditional estimate

Consider a constructed ten-day service horizon. The current arrangement replaces a component on day 5; obtaining a compatible spare and an agreed access window permits replacement on day 1. Suppose untreated failure is on day 2 with conditional probability `p`, and otherwise after day 10. For this comparison, replacement prevents that failure for the remaining horizon. Both options meet the other binding requirements. All distinguishing costs are included: day-5 replacement costs 20 if the component survives, while failure before it costs 100 in total. Day-1 replacement costs 20 plus 10 for advance support and early intervention.

The expected cost of the current arrangement is `100p + 20(1-p) = 20 + 80p`. The prepared early response costs 30. The difference for changing is `10 − 80p`, zero at `p = 0.125`. Below that point the extra 10 costs more than the expected saving. Suppose the estimate reaches the planner before the commitment to prepare the spare. A condition estimate `p = 0.20` therefore favours the new arrangement, with expected costs of 36 for the current arrangement and 30 for the early response. Even a supported range `0.15 <= p <= 0.25` leaves the current arrangement at 32–40. Use MNT.5 to establish the spare’s readiness and MNT.7 to obtain the access window. Together those conditions make the day-1 response available. The selected move is to arrange that support and replace on day 1, without requiring another experiment merely because the benefit is still an estimate. An adequate expert condition estimate can supply this input.

To examine improvement of the estimating rule, take two equally common condition groups with probabilities 0.10 and 0.20 in the comparison model. Both forecasting variants use information available before the choice; their development and use costs are equal here. Apply the same decision rule to each forecast. Given that variant’s probability estimate, choose the available response with the lower expected cost.

| Forecasting variant | Estimates for the two groups | Mean absolute probability error | Responses under the common rule | Mean cost under the comparison model |
| --- | --- | --- | --- | --- |
| A | 0.11; 0.12 | 0.045 | Day 5; day 5 | `(28 + 36) / 2 = 32` |
| B | 0.02; 0.18 | 0.050 | Day 5; day 1 | `(28 + 30) / 2 = 29` |

B has the larger prediction error. With B’s estimates, the common rule selects the more useful response in the second group. Comparing the consequences therefore favours B for this use; it does not establish B as the better probability model for other uses. The probabilities supplying this examination are stipulated model inputs, not information assumed available during a real intervention.

If the added cost of the early arrangement rises from 10 to 25, its total becomes 45. At `p = 0.20`, the day-5 arrangement's 36 now wins. [Reopen the response and forecast comparison](https://fpf.tools/MNT.2:4.1.1) with that changed support cost, or construct another obtainable arrangement. Under the changed costs, the common rule selects day 5 in both groups with either forecast. Both forecasting variants now lead to a mean cost of 32, while replacing on day 1 would cost 45 in either group. These costs are calculated for the stated service conditions.

### MNT.2:6 - Bias-Annotation

Breakdowns are conspicuous; unnecessary preventive work and failures introduced by maintenance can disappear into ordinary cost codes. Include those consequences in a comparison. A vendor's technology categories can also favour its own sensor or software offering over a simpler adequate task.

### MNT.2:7 - Conformance Checklist

Does the policy address a stated functioning loss and credible failure behaviour? Can the selected task detect, prevent, mitigate or restore the relevant failure in time? Are consequence, support and task-induced effects considered where they distinguish the alternatives? Is the chosen applicability and trigger usable by the intended practitioner?

Keeping the current arrangement can settle a choice. Weigh optional trials, modelling and optimization against what their answers could establish. Carry out any separately agreed test.

If the engineer was asked to design a rule, can the recipient see which triggers, actions and limits the engineer selected and why they cover the commissioned use? A correct response to a trigger supplied by someone else can finish an order to apply the rule.

### MNT.2:8 - Common Anti-Patterns and How to Avoid Them

“Predictive is better than preventive” ranks technology without the failure and response conditions. Compare what each arrangement can change. “We have always replaced annually” conceals the interval's basis; recover that basis and reopen only the unsupported choice.

A protective function that has never been demanded can appear failure-free. Examine how its failed state would be detected before choosing run-to-failure.

### MNT.2:9 - Consequences

The chosen task has an explicit maintenance contribution and a useful reopen condition. Some existing work can be retained; some unnecessary work can stop through the applicable decision. Where no task provides an acceptable answer, the Method makes the engineering or operating problem visible instead of disguising it as a maintenance backlog.

### MNT.2:10 - Architectural Rationale

A reusable policy differs from a current intervention choice: one establishes when a task generally applies, while the other resolves a present case. Keeping them related but separate permits a valid policy to coexist with an exceptional current response.

The task alternatives remain plural because failure visibility, mechanism, consequence and support differ. A single escalating technology sequence would discard legitimate corrective and failure-finding policies.

### MNT.2:11 - SoTA-Echoing

For the question “Which task is worth performing for this failure?”, this pattern adapts the applicable/effective task reasoning of NASA's historical 2008 RCM guide and the mechanism-plus-decision-model line discussed by Arts and colleagues in 2025. It rejects a technology ladder as the policy rule: the comparison table and complete-response reasoning preserve corrective, hidden-function and support-limited cases that the ladder obscures. More demanding models remain useful when their decision gain warrants their effort. Neither source supplies a universal interval or permission rule. Reopen when failure behaviour, warning time, restoration effectiveness or the operating consequence changes. See the [RCM task discussion](https://www.nasa.gov/wp-content/uploads/2023/06/nasa-rcmguide.pdf) and [maintenance optimization account](https://orbilu.uni.lu/bitstream/10993/61558/1/1-s2.0-S0377221724005241-main.pdf).

For improving forecasts through the decisions they induce, [Xie, Abdin and Fang (2025), §§2–5](https://arxiv.org/html/2506.19698v1) supply one ML realization: fine-tune a prognostic model against maintenance consequences under a selected policy and given windows. Their numerical results come from NASA C-MAPSS FD001 simulations. Superiority in field use needs evidence from that use. The extension to changing obtainable support in MNT.2:4.1.1 combines MNT.5 and MNT.7 with this pattern's policy construction; it is not a result established by that study. FPF C.40:4.7 supplies the general Method of developing a way by what its use produces.

### MNT.2:12 - Relations

[MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) supplies failure evidence and [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance) supplies condition interpretation. [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) and [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) qualify response feasibility; [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) selects the present intervention. [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) uses policy consequences across a fleet and [MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change) compares Method changes. [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) supports comparison, and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) governs a disputed evidence demand or requirement appraisal.

### MNT.2:End

## MNT.3 - Establish Degradation and Failure Evidence for Maintenance

> **Type:** Method
> **Status:** Stable

### MNT.3:1 - Problem frame

Use this pattern when a fault code, alarm or repair history leaves open what failed, why, with what consequences or how often. “Bearing failure” may describe an observed damaged part without explaining whether lubrication, alignment, contamination or another condition changes the next policy or intervention.

Establish a qualified failure account for the receiving question. The result connects observed departures from required function with the causes and consequences that current evidence supports. [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance) interprets a current measurement or trend; [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) uses a failure account to choose the present response. A complete root-cause inquiry is unnecessary when remaining explanations lead to the same adequate answer.

### MNT.3:2 - Problem

Observation, diagnosis and consequence are easily collapsed. A high vibration value is an observation under particular measurement conditions. A damaged bearing is a condition claim. A lubrication mechanism is a causal explanation. If the heating network depends on that unit and has no substitute, loss of service is a possible consequence for the system as a whole. Each claim needs evidence for the inference it makes.

Maintenance history adds another ambiguity: a removed component may have failed, been replaced preventively or been removed because another fault was suspected. Counting all removals as failures can change a policy for the wrong reason.

### MNT.3:3 - Forces

Detailed inquiry may discriminate mechanisms, but it consumes access, specialist time and potentially destructive examination. Early restoration may destroy useful evidence; preserving every part indefinitely may also be wasteful. Sparse failures favour physical reasoning, while confident causal stories can ignore contradictory observations. How far to investigate depends on the question. A repair choice may need less detail than an explanation of the same failure.

### MNT.3:4 - Solution

State the required function and what you need to establish about a possible failure. Separate a complete loss, degraded contribution and loss of a protective function. State what would count as that loss under the duty in question. Apply the definition to what the record establishes. If the same entry could describe preventive removal or an inspection finding without that loss, leave occurrence open pending other evidence.

Establish what the available evidence covers. For a physical component, this can include operating conditions, measurements, photographs, inspection returns, installation and removal facts, applicable configuration and the sequence of earlier work. Preserve when and how observations were obtained. An occurrence reconstructed from an operator's report has a different evidential limit from a directly inspected fracture surface.

If you need a first explanation, locate the reported symptom in the installation and trace what could have produced it. If a loss of service is established, work back from the affected delivery point through the equipment then in use. Trace the report separately, from what the observer could detect through to the entry made. Keep the reported symptom fixed and vary a link in either account. If a change would show in the report, could a second change in the equipment or the way of observing it conceal the first? Use the evidence below to test the alternatives. For an event classification the inspection and event definition can suffice. When the question concerns loss of service, follow the candidate mechanism from the affected item through its actual connection and operating state to the consequence. A standby may have kept the service available throughout the local failure. Establish a past interruption from evidence of what actually occurred. For example, consider what a change in vibration could tell us about a unit with a bearing.

| Candidate explanation | Observation it explains | Evidence that could change the maintenance choice |
| --- | --- | --- |
| Bearing damage | A supported bearing-related signal or physical finding | The specialist interpretation and applicable component inspection. |
| Alignment or installation problem | A change associated with installation or operating load | Existing alignment and installation records, or a justified discriminating check. |
| Measurement or operating-context change | A discontinuity matching sensor, speed or load change | Comparable measurement conditions and instrument information. |

Consider other mechanisms if they could change the finding or the response. A common repair can cover several causes that an investigator still needs to distinguish (§4.1).

If you need to construct a causal account for the maintenance question or work out what could distinguish explanations that imply different responses, use [FPF C.28.CM - Construct and Challenge a Causal Model](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28cm---construct-and-challenge-a-causal-model). Its [measurement-and-device case (FPF C.28.CM:5.2)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28cm52---construct-the-measurement-and-device-mechanisms-separately) shows how two mechanisms can explain one reading yet imply different responses. Carry this maintenance question, competing mechanisms and observation conditions into that construction. Return with the consequences each account predicts, the observation that could distinguish them or the premise that prevents that comparison. Use an adequate existing diagnosis directly.

Distinguish what is supported, what remains plausible and what is contradicted. Do not turn a possibility into a cause by placing it in a fault-tree box. Where several explanations support the same immediate recommendation, return that recommendation's evidential basis. Leave the stronger causal claim unresolved if the evidence stops there. If someone has also undertaken to investigate the failure, find out which evidence that work will need before it can be lost.

#### MNT.3:4.1 - How far should the diagnosis go?

**Start with the choice of work.** Which responses would restore the required function in time under each explanation? Include faults that could coexist and the possibility of a misleading indication. Try a common response even if you would choose different repairs with the fault known. A standby might restore service under every account while leaving the failed unit unavailable. Check which of those results is wanted.

If the choice depends on what failed, look for the least burdensome way to tell **enough** in time. Try a possible inspection result. Which responses would work for every case that could give that result? Would there be time and access to carry one out, or to check further and then act? Try the other results as well. A useful first check can tell you where to look next. An intervention can do the job of a check if its effect is understood and you can observe the response. Allow for what the check itself might disturb. Compare the whole job with the best course available without the check (MNT.6).

**What else have we undertaken to establish?** Take each finding due from the investigation and identify accounts that would give it different answers. Clarify any open part of the assignment with the investigator. The list of defective items, the reason a service stopped and the origin of the damage can all call for different observations. Work through the proposed maintenance with the investigator before committing to it.

* If only one account is available, try adding a concurrent fault or changing the origin of the same damage. Keep only accounts compatible with the evidence. Take two that would give different answers to the investigator’s question, if any. What would survive the work in each? Consider tests, removed items and independent records. Trace reports to their observations. Which of these could the investigator use in time?
* Could the repair itself tell them what failed? Follow the crew’s rule from the indications they can see. Which jobs could they actually do in each case? Which parts of the job history would reach the investigator? If that history together with the other evidence could still fit both accounts, [try a different order or choice of repairs](https://fpf.tools/C.28.IE:4.3) that still restores service. Include any discretion the crew retains. An item replaced as a precaution can look just like one replaced after a failed test. Find one plan that keeps all the required distinctions. Two inspections can require incompatible first actions. For a short job with finitely many choices and outcomes, try one permissible instruction wherever the crew would have the same information. Work through every possible result, keeping track of the original faults alongside the state after each change. Repeat at the next choice. At the investigator’s deadline bring together all histories giving them the same evidence, even those the crew could tell apart. If a required answer differs within a group, try changing an earlier instruction and work out anew what each party could learn. A plan succeeds for this purpose if every branch restores service as required and the investigator can derive every answer in time from what reaches them.
* If the work would erase a difference, when could you still observe it? Can you inspect an item earlier, keep the removed item with its identity and condition intact, or test between two changes? Work back to when you must arrange access. Allow time to preserve the evidence, get it to the investigator and interpret it. Make sure the proposed sequence is permissible. A test that brings a system back into operation may need separate authorization.
* If you can restore service in time but cannot also establish the requested facts, give those conclusions separately. Seek a change in the means, timing or scope from whoever can decide it. Keep any intervention already due under its applicable conditions.

#### MNT.3:4.2 - How much evidence does this use need?

For a population claim, identify what counts, the observation process and the coverage needed for that claim. One confirmed event establishes occurrence. A complete count needs coverage of the eligible events, and a rate also needs the exposure appropriate to its denominator. Count the opportunities for the specified event. For a missed start use eligible demands, including unsuccessful ones. For failures in operation use time at risk under the relevant duty. Other questions can call for cycles, calendar exposure or units under observation. A unit still operating at the end of observation has a known survival interval, not a known eventual lifetime. Check why units left observation. Removing components when failure appears imminent selects which lifetimes remain observable. Account for that selection and what an overhaul actually restored before fitting a failure model.

If the classification is disputed, keep the exposures and event counts that go together under each admissible interpretation. Compare rates within each interpretation, using positive exposures. A comparison that holds throughout can settle a choice even when neither rate is known exactly. If observation itself depends on the classification, include what may have gone unrecorded.

When considering optional investigation, compare its obtainable contribution with the whole burden. Include the effect of delay, disturbance, specimen preservation and specialist interpretation. A low-value inquiry can stop while an adequate maintenance answer remains available. If a claim has high consequence, use the applicable evidence and assurance rules for that claim; more records alone do not establish it.

Report what the evidence supports and what remains uncertain. Preserve the evidence needed for any later finding or decision in the maintenance history. State a reopen condition, such as recurrence under a supposedly corrected condition or a newly inspected part contradicting the diagnosis.

### MNT.3:5 - Archetypal Grounding

In the constructed PS17 case, the available specialist interpretation and comparable condition history support recommending bearing replacement at a suitable outage. They do not establish why the degradation arose or whether a recurring programme-level defect has been eliminated.

The planner can therefore give the recommendation now. If the selected intervention exposes material damage, the team preserves the observations needed for the relevant later cause question. It does not claim a lubrication cause merely because the bearing is replaced.

**Example of using a repair to learn about the original failure.** A data recorder has stopped recording. In this simplified case, the input module, the storage module or both have a fault. During the investigation only a reset of a module can change whether it is faulty. The recorder passes a functional test exactly when neither fault remains. A reset clears the selected fault if present, destroys its local indication and leaves the other module unchanged. The work permits resetting and testing the modules in either order. Each module has a local indication of its own fault. These indications and the functional test are the crew’s only observations of the faults.

If all we need is a working recorder, we can reset both modules and verify the result. Suppose we also need to say which modules had a fault. Suppose we reset the input module first without obtaining its indication or any other evidence of its original state. A pass would tell us that only the input module had a fault. A failure would tell us that the storage module has a fault. Was the input module also faulty? With its indication gone, both answers still fit. A successful second reset would leave that question open.

**Go back to the first reset.** Read the input indication first and remember the result. Assume it reliably reports the fault and reading it changes nothing. If the input module is clear, only the storage module can be faulty. Reset that module alone. If the input module has a fault, reset it and test the recorder. Now a failure identifies a second fault. Reset the storage module when needed and verify the recorder. One preliminary inspection suffices. If a reset can disturb the other module, derive the alternatives again.

**What if the investigator sees only the reset log?** Under this rule the crew reset each faulty module once and leave every sound module alone. If we know they followed the rule and the log names every module they reset, the investigator has the list of faults. A count of one loses the distinction between input and storage.

Now suppose the crew must reset both modules. The same two names would reach the investigator in all three cases. Can we use the order? Two possible orders cannot distinguish three cases on their own. If the log gives the order, when will the investigator need more evidence? Reset the input module first if its indication shows a fault. Otherwise reset storage first. Storage first now identifies a storage fault alone. Input first leaves two possibilities. The crew could save a reliable reading of the storage indication before resetting storage. Alternatively, run the functional test between resets just in this branch. A pass identifies an input fault alone. A failure identifies both. Whichever check you choose, allow time for it and keep its result with the order. In either case complete the second reset and verify the recorder. Even a complete list of original faults leaves their cause open.

**Example of comparing populations with different exposure.**

The 48-pump example exposes a different error. Group A has four relevant failure events in 20,000 operating hours; group B has six in 56,000. The comparable crude event rates are 0.20 and approximately 0.107 per 1,000 hours. The first group has fewer events but a higher exposure-adjusted rate. Neither comparison proves a causal policy difference: operating conditions, component histories, event coding and selection may differ.

If two of the six records are preventive removals and exposure stays at 56,000 hours, the corrected rate is 4/56,000, about 0.071 events per 1,000 hours. Even if the classification of those two records is unresolved, group B has at most six failures on that exposure. Its crude rate is lower than group A’s under either classification. Return that comparison now if requested. An exact rate for B still needs the classification or another sufficient result. The rates alone leave the lifetime distribution open.

### MNT.3:6 - Bias-Annotation

The part found damaged at dismantling can attract all causal attention even when an upstream condition produced its damage. Work-order codes can favour the easily named component over installation, operating or maintenance-induced causes. Complete any prescribed checks. For further investigation, compare the installation and operating history with the onset of the fault. Which accounts could still change the finding, its grounds or the repair (§4.1)?

### MNT.3:7 - Conformance Checklist

Can the reader distinguish the required functioning, observed departure, diagnosis and consequence? Does each decision-bearing causal claim have usable evidence? Are unknown or competing explanations retained with the support each has? For a population claim, do event definitions, exposures and observation limits support the comparison?

If the proposed work changes or destroys evidence, could the investigator still answer each question they undertook to answer? Can each observation and the work it informs be completed in time?

For an assessment of the available evidence, answer the question as far as that evidence allows and explain its limits. An additional undertaking to explain the failure stays open until answered or revised. A request for advice alone need not resolve every possible root cause.

### MNT.3:8 - Common Anti-Patterns and How to Avoid Them

A failure code becomes a mechanism when the record never established causation. Recover the observation and explain the inference. A list of removed parts becomes a failure count when preventive removals are silently included. Recover event meaning and exposure before comparing groups.

An open recurrence question can also be treated as a reason to withhold an already supported local recommendation. Separate the recommendation's claim from the stronger explanation that remains unresolved.

### MNT.3:9 - Consequences

Policy and intervention decisions can use evidence at a defensible resolution. Some inquiries become narrower; optional inquiries can stop when they would add nothing needed for the answer or its justification. The remaining cost is preserving enough provenance and uncertainty to prevent a later user from making a stronger claim than the account supports.

### MNT.3:10 - Architectural Rationale

Mechanism, observed condition and consequence are connected in one account because their separation is what makes diagnosis usable. Population evidence is included when it changes that account, rather than treated as an automatic statistics exercise. The Method supports maintenance reasoning; it does not replace specialist materials analysis or a research design.

### MNT.3:11 - SoTA-Echoing

The practice question is how much failure knowledge is sufficient for a maintenance choice. The selected line combines physical explanation with qualified observation and decision relevance. It adapts the failure-mechanism emphasis in the [2025 maintenance optimization account](https://orbilu.uni.lu/bitstream/10993/61558/1/1-s2.0-S0377221724005241-main.pdf) and uses [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) and [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) for evidential and measurement claims. Against fault-code counting or mandatory exhaustive root-cause analysis, this Method uses the separated claims, observation limits and conditional inquiry in the Solution. The trade-off is stating the limits of the causal answer so that useful action can proceed in time. Reopen when new failure or exposure evidence can distinguish a consequential alternative.

An observation, a repair followed by a test and a deliberate change of operating conditions open different ways to learn ([Breese and Heckerman](https://arxiv.org/abs/1302.3563)). Use the response to an action when its mechanism and the persistence of other conditions support that reading. Section 5 allows simultaneous faults. A successful repair can leave the earlier fault list unresolved. [Haddad, Lefaucheux and Schwoon](https://doi.org/10.4230/LIPIcs.CONCUR.2026.37) also count what happens while detection is pending. Their result concerns detecting a fault in a specified model. For maintenance, check separately what service continues and which evidence survives restoration.

### MNT.3:12 - Relations

[MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary) supplies the functioning question, [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance) supplies current condition observations, and [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) supports the relevant configuration and history. [MNT.2](#mnt2---select-and-reopen-the-maintenance-policy), [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) and [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) consume the resulting failure account for different decisions. [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) qualifies evidence, [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) governs measurement and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) governs the contribution and burden of further inquiry.

[C.28.CM:4.6.1](https://fpf.tools/C.28.CM:4.6.1) helps tell when a later investigation could still recover the difference. [C.28.IE §4.2](https://fpf.tools/C.28.IE:4.2) helps arrange access and observation while the repair is still possible. [Library.Reference:1.1.6](https://fpf.tools/Library.Reference:1.1.6) works out which preliminary checks are unavoidable under a stated fault model.

### MNT.3:End

## MNT.4 - Monitor and Interpret System Condition for Maintenance

> **Type:** Method
> **Status:** Stable

### MNT.4:1 - Problem frame

Use this pattern when a measurement, inspection or prediction needs interpretation for a maintenance question. A dashboard turns red, but the planner needs to know what changed, how much confidence to place in the signal and whether it changes a decision.

Return a qualified account of current condition, and of future condition only when a forecast is needed and supported. An existing adequate account can complete the request. Selecting the intervention belongs in [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response); procuring or redesigning the monitoring arrangement is a different question unless its deficiency prevents the present answer.

### MNT.4:2 - Problem

A value without its measurand and operating conditions can be misleading. Measurements at different loads or locations may not be comparable. Missing samples can disappear into an apparently smooth trend. A remaining-life estimate can conceal assumptions about future duty that operation will not satisfy.

Even a well-performing predictor can be a poor maintenance arrangement if nobody can interpret the alarm or obtain a feasible response before the relevant deterioration.

### MNT.4:3 - Forces

Sensitive alarms reveal earlier changes but can increase false positives and disruptive investigations. Averaging can reduce random variation and obscure short events. A shared drift can persist. More sampling can improve discrimination but burden storage, interpretation and access. The choice depends on the failure mechanism, time available for action and consequences of both missed and unnecessary responses.

### MNT.4:4 - Solution

Name the condition question first. Identify the functioning or failure concern and what a different answer would change. A request to interpret today's alarm can often be answered from existing observations; it does not automatically justify a new monitoring programme.

Trace the displayed quantity back through any aggregation or substitution to the samples and the instrument or inspection that supplied them. Check the instrument history and the operating record for that interval. State what is measured, the unit and relevant measurement location, method, sampling window and operating state. Establish instrument and inspection limitations that can change interpretation. A vibration trend under changing speed needs a comparison appropriate to that change; the same displayed number does not establish comparable condition.

Find the relevant reference: an applicable baseline, a specialist interpretation, a known operating relation or a justified threshold. Distinguish an action threshold from an instrument's display range or a convenient colour band. Preserve the basis for the threshold and the action it is intended to support. Numerical limits for a real machine come from the applicable equipment and use evidence, not this framework's examples.

Reconcile conflicting channels by their subject and conditions before averaging them. A local temperature rise and a vibration change can concern different mechanisms. A sensor replacement can explain a discontinuity. Missing data can mean a lost measurement, a stopped machine or an unobserved interval; choose only the interpretation that the available evidence supports.

Could the equipment in its earlier state still give this reading? Use the applicable relation to express both readings under comparable operating conditions, carrying its limits and uncertainty through the conversion. Allow the instrument, duty and ordinary variation to change together as far as the evidence permits. If the earlier condition could still give the observation and you need to establish whether the condition changed, compare the readings predicted for the earlier state and for plausible changed states across available measurement points and permitted operating conditions. Seek a comparison in which their possible readings separate after allowing for uncertainty. If they overlap, identify what each result could still exclude. Excluding the old condition alone leaves the cause open.

For a claim about the equipment or service, identify what connects the measured point to the required function. Consider configurations in which the instrument would give the same indication with different delivery to the receiver. Follow the branch, valve state or operating mode that distinguishes those configurations if it affects the answer or its grounds. A measurement at the point of delivery, or a supported bound valid in every relevant configuration, can already decide a threshold question. A mean over an interval can answer a mean limit while leaving a short excursion unresolved.

Return three claims separately where needed: what was observed, what condition is inferred and what is forecast. For a forecast, state horizon, future-duty assumptions and uncertainty relevant to the decision. If those assumptions do not cover the planned duty, limit the forecast's use instead of presenting its central estimate as a deadline.

Use the operating rules, agreements and monitoring assignment to identify what the observations must establish, on what equipment, in which states and over what periods. Provide the prescribed coverage, including any specified timing. Check what that monitoring can actually detect and identify any gaps in the evidence for the finding. For optional monitoring, take a comparison that could change the finding, its grounds or the response. Work back from when the result is needed, allowing for interpretation and any intervention (MNT.2 §4.1). Compare what can be established or done in time, including the work that a new reading would displace. A technically improved predictor needs a maintenance-use gain to justify deployment. Conversely, a simple repeat measurement can be valuable when it cheaply distinguishes a changed instrument from a real deterioration.

Complete the condition account with its supported interpretation, material limits and response or return point. If the interpretation is adequate for the receiving question, stop. A condition account can recommend returning to diagnosis without prescribing a particular repair. For consequential assurance, examine the measurement's applicability and the reasoning that connects it to the claim, using [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) and [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) at the required scope.

### MNT.4:5 - Archetypal Grounding

For PS17 in configuration C41, the constructed question is whether today's vibration increase is a comparable condition change or merely a changed observation. The existing setup measures radial vibration velocity at the same marked bearing-housing point, with the same mounted sensor, frequency band and 60-second RMS window. The three observations below share the specified 1,450 r/min operating point, flow and temperature range. The supplied measurement account finds no sensor or mounting change. Its comparison bounds include the relevant measurement limitations; the healthy reference also includes the observed variation under those operating conditions. These are teaching premises, not equipment limits or statistical confidence intervals.

| Observation at 1,450 r/min | RMS velocity, mm/s | Supplied comparison bounds, mm/s |
| --- | --- | --- |
| Applicable healthy reference | 1.0 | 0.8–1.2 |
| Earlier comparable observation | 2.4 | 2.3–2.5 |
| Today's observation | 3.0 | 2.9–3.1 |

Today's lower comparison bound, 2.9, exceeds both the healthy upper bound, 1.2, and the earlier upper bound, 2.5. Under this supplied basis, ordinary healthy variation or the stated measurement limitations do not explain the change. The qualified condition conclusion is an abnormal and increasing vibration at this bearing location under the compared duty. That is not, by itself, a unique diagnosis of bearing damage or a remaining-life estimate. [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) combines it with the existing diagnostic evidence and consequences to select a response.

Now change only the speed to 1,750 r/min within a second operating point already covered by the case's specialist comparison map. That map says to divide this point's indicated velocity and comparison bounds by 2 to compare them with the 1,450 r/min reference. The new reading is 6.0 mm/s, with supplied bounds 5.8–6.2. Conversion gives 3.0 and 2.9–3.1: the raw doubling does not establish further deterioration, while the abnormal condition relative to the healthy reference remains. The map is a supplied relation for these two points, not a general speed law or permission to operate at the second speed. Without an applicable relation, keep 6.0 as an observation at the new speed. If the required finding or response depends on that comparison, seek an applicable conversion or a directly comparable observation. Seek specialist interpretation when it is needed.

In a different branch, the dashboard predicts “30 days remaining” using an assumed steady duty. Operation proposes a materially heavier cycle next week. The forecast cannot settle that use without an applicable relation. The team can still report today's observed condition and the forecast limitation; it need not invent a new life model to give that smaller answer.

For the choice between online monitoring and periodic assessment, see MNT.14 §§4–5.

### MNT.4:6 - Bias-Annotation

Visible channels draw attention away from unmeasured mechanisms and missing intervals. A precise numerical forecast can appear more authoritative than an experienced but qualified interpretation. Preserve what each source can support, including relevant counter-observations.

### MNT.4:7 - Conformance Checklist

Is the condition question clear? Are measurand, operating context and comparison basis adequate for the inference? Are observations, inferred condition and forecasts distinguishable? Are missing data, uncertainty and future-duty assumptions retained where they change use? Does the observation or a supported relation cover the location, time and use the recipient is judging? If a new reading was commissioned, can its performance be established? When the order is only for an answer, a sufficient existing observation can finish it.

For discretionary monitoring, weigh what the observations can resolve against the full burden. Provide separately required coverage.

### MNT.4:8 - Common Anti-Patterns and How to Avoid Them

A dashboard colour is treated as a diagnosis. Recover the observed quantity, reference and supported inference. A remaining-life estimate becomes a guaranteed repair deadline. Recover its future-use assumptions and uncertainty before using it for scheduling.

An alarm programme is judged only by prediction accuracy. For a proposed expansion, compare the supported consequences under each arrangement, including response delay and unnecessary interventions. To report the effect an expansion actually had, use evidence from its introduction and a suitable comparison.

### MNT.4:9 - Consequences

The recipient can use the interpreted condition to answer the maintenance question. Existing evidence can close a question quickly. Some stronger forecasts remain unavailable, and the cost of that limit becomes visible without invalidating the observations that are already useful.

### MNT.4:10 - Architectural Rationale

Monitoring and interpretation are kept together because the maintenance value lies in the interpreted condition, not collection alone. Intervention selection remains separate so that the same condition account can support different policies, operating restrictions or maintenance choices.

Select a new monitoring arrangement by its contribution to the intended maintenance use. Apply that test to any increase in data volume or autonomy.

### MNT.4:11 - SoTA-Echoing

For the question “Does this monitoring arrangement improve the maintenance decision?”, this pattern adapts the consequence-oriented evaluation line in Dadfarnia, Sharp and Herrmann's 2025 review. Against prediction-score-only comparison, the Method uses the alarm-to-action and full-burden reasoning in §4 and MNT.14 §§4–5. This accepts the effort of connecting signals to actual maintenance outcomes while allowing an adequate existing interpretation to finish. The review reports results from heterogeneous settings. They establish neither a gain for every maintenance use nor a requirement to run a new study for each one. Reopen when the failure, operating duty, observation process or feasible response changes. See [NIST's publication and source return](https://www.nist.gov/publications/comprehensive-evaluations-condition-monitoring-based-technologies-industrial).

### MNT.4:12 - Relations

[MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary) supplies required functioning, [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) distinguishes failure and causal claims, and [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) consumes condition for the current intervention choice. [MNT.2](#mnt2---select-and-reopen-the-maintenance-policy) can use it to reopen policy. [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) and [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) establish whether an indicated response is feasible. [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) and [MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change) compare the worth of monitoring at programme and Method scale. [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr), [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) govern measurement, evidence and conditional evidence demands.

### MNT.4:End

# Part B - Readiness, Intervention Choice, Coordination, and Protection

## MNT.5 - Prepare Maintenance Service Capability, Spares, Tools, and Authority

> **Type:** Method
> **Status:** Stable

### MNT.5:1 - Problem frame

Use this pattern when a maintenance policy or intervention depends on support that may not be ready at the required time. The spare is in stock, but its applicability is unresolved; the tool is available, but no competent provider can use it in the outage.

Establish the support that makes the selected maintenance task feasible, or state which support is missing or unconfirmed. This is maintenance readiness for a stated task and use. Designing a changed workshop, service platform or supply arrangement uses [SYSE.12](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse12---develop-or-retain-an-engineering-platform-for-practitioner-work) where needed. A recommendation can be complete while readiness for its performance remains incomplete.

### MNT.5:2 - Problem

An available resource can be unsuitable for the task. Stock presence does not establish part compatibility, an organization chart does not establish available competence and a tool listing does not establish a usable measurement capability. A nominally quick repair can therefore have a long or uncertain response time.

Check the support the selected work needs. Request a missing record when the answer depends on what that record would establish.

### MNT.5:3 - Forces

More reserve support reduces some response delays but consumes storage, money and maintenance effort. Shared specialists and repairable pools can improve use of resources while creating contention. Long-term support must address obsolescence and shelf condition; an urgent task needs the smallest adequate answer now. Readiness decisions also affect the people expected to extend a shift or absorb unexpected work.

### MNT.5:4 - Solution

Derive support from the task content and its uncertainty. Use the applicable procedure to trace the work and the checks of its result. At each step, including the branches a new finding can open, identify what the performer needs before starting and what they release afterwards. Compare that with what the site already supplies, including access. A bearing replacement and a fault diagnosis may use different competence, tools and information even when they concern the same unit.

Check readiness at the point of use. For spares, establish applicability to the installed configuration and the condition needed for installation. Use the equipment and part specifications and the storage history to check material compatibility, preservation and shelf life where relevant. Check the procedure and the terms of the job for any confirmation a specialist must supply and when it must reach the crew. A certificate is useful when it supplies a required claim; collecting an unrelated certificate does not repair a compatibility gap.

Establish which tools and information each performer needs to carry out the task and what the verifier needs to judge it. The same party may do both where the terms permit. This may require the applicable instruction, fit-for-purpose measurement capability, access to configuration information and suitable workspace. A calibration label alone does not settle whether the instrument's range and uncertainty suit the measurement.

For providers, establish relevant competence, availability, access and action-specific authority. Include working conditions and likely task duration when these affect capability. If unexpected work would require relief, obtain a viable relief arrangement or preserve the resulting limit.

Compare the time needed to obtain support with the time the maintenance task allows. Even for one job, if a booking must precede diagnosis, try a booking that allows the work to continue under every finding still possible at booking time. Include any permitted changes of booking and the time needed to make them. Distinguish what can be prepared during continuing operation from what requires shutdown or protected access. Include supplier uncertainty, transit, acceptance and replenishment where they change response feasibility. For a repairable pool, consider units already removed for repair and common demands on the same stock; nominal pool size is not available reserve.

For a continuing service, work from the calls it undertakes to answer. Use the terms of service to try the allowed call patterns, including closely spaced calls. Include commitments still drawing on the same reserve. At each allocation, group the histories the allocator cannot yet distinguish. Try one reservation for the whole group and follow the calls, releases and remaining deadlines under each possible continuation (MNT.15 §4). If the second job must wait for the item to return to stores, a return after its deadline excludes that reuse even when the work periods never overlap. Where a direct transfer is authorized, use the time at which the next crew could actually receive and use the item. Conversely, one inspection result can serve two requests when both accept it for their distinct uses. Separate performances promised to two receivers must both be feasible. A bound on the total demand may suffice for a shortage decision before individual jobs are assigned.

Address the gap at the step that needs support. If several arrangements would suffice, compare their demands on the resources and time that matter here. The crew may need to use an existing spare, reserve a qualified specialist, resolve one applicability question or propose another window or response to the holder of that decision. A lost resource can defeat a plan while the original service remains due under its terms. If the support arrangement itself is inadequate across recurring tasks, return that enabling-arrangement development question to [SYSE.12](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse12---develop-or-retain-an-engineering-platform-for-practitioner-work) and the programme decision to MNT.13.

Return the task-specific readiness result with the condition that can invalidate it. A part reserved for this job can be reassigned; a provider can become unavailable; an installed configuration can change. Reopen only the affected readiness claim. A support deficiency limits the proposed work but need not prevent a useful diagnosis or recommendation.

### MNT.5:5 - Archetypal Grounding

In APP-MNT-01 the team has bearing R607 in stock. Before relying on it for the planned PS17 outage, the team must receive the specialist’s confirmation, in the form required for this job, that R607 is suitable to replace R551 in configuration C41. Until then, the team cannot begin that replacement. The planner can already give a recommendation conditional on this confirmation.

The team uses the available time to prepare the applicable instruction, reserve the qualified provider and check the required tools without entering the protected work area. The confirmation settles the part question. The team still needs to establish isolation and permission under [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention).

If confirmation arrives too late to finish preparation before shutdown, the team may lose this opportunity even though the part is suitable. Use [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) to assess another window or return to the choice of response. Entering the outage first and hoping confirmation will arrive would turn a support uncertainty into service exposure.

For a fleet of obsolete components, a different result may be necessary: a repairable pool with a credible turnaround arrangement or an engineering-approved replacement design. Purchasing more unusable legacy stock does not establish readiness.

### MNT.5:6 - Bias-Annotation

Inventory systems make material shortages visible while hiding interpretation work, contractor access and specialist fatigue. Include those support demands when they change the task. A procurement saving can move cost to downtime or the people expected to compensate for an unsuitable resource.

### MNT.5:7 - Conformance Checklist

Can the selected task be performed and judged with the part, provider, tool, information and access available for it? Are material compatibility and permission conditions supported? Do obtaining and relief arrangements fit the needed time? For one job, is support available when each step needs it? For a service promise, can the allocation cover the permitted combinations, timing and information available to the allocator? A design for provisioning and an actual reservation each require grounds for their respective claims.

Existing support can establish readiness for the selected task or reveal its deficiency, without building a new service platform or compiling the entire stock catalogue. An advice request can close while a deficiency still prevents the intervention.

### MNT.5:8 - Common Anti-Patterns and How to Avoid Them

“Two in stock” is taken as proof that two replacements can proceed. Check applicable condition, reservations and shared resources. A named service provider is treated as available capability when its competent person is committed elsewhere. Recover the actual obtaining arrangement and timing.

A complete support checklist is imposed on a simple recommendation. Limit readiness work to what the present result consumes, and identify separately the support, protections and permissions the crew will need for any later intervention and when they must be in place (MNT.7–9).

### MNT.5:9 - Consequences

The plan uses support that can contribute to maintenance. Some apparent quick fixes become infeasible; some preparation can proceed without consuming the outage. The added work is checking readiness and replenishment where planning previously relied on nominal resource counts.

### MNT.5:10 - Architectural Rationale

Readiness belongs between maintenance intent and feasible performance because selecting a technically sensible task does not obtain its means. Keeping the Method domain-specific preserves compatibility, repairable-stock and maintenance-access reasoning while reusing the general enabling-arrangement contribution from SYSE.12.

### MNT.5:11 - SoTA-Echoing

The question is how to turn nominal resources into a feasible maintenance response. This pattern adapts the human/material-support emphasis in GFMAM's 2021 framework, §6.5, into task-specific readiness reasoning. Against stock-count-only planning, the Method adds applicability, provider availability and obtaining lead time. It accepts some reservation and reconciliation effort to expose a real support limit before an outage begins. GFMAM identifies categories of maintenance support. Which records to obtain depends on what the task needs them to establish. Reopen when task content, support lead time or available capability changes. See [GFMAM's maintenance framework](https://www.gfmam.org/sites/default/files/2021-02/GFMAM%20Maintenance%20Framework%20-%202nd%20Edition%20Final.pdf).

### MNT.5:12 - Relations

[MNT.2](#mnt2---select-and-reopen-the-maintenance-policy) and [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) identify task needs; [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) and [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) consume readiness in coordination. [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) establishes permission for the actual protected work. [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) supplies configuration and history where applicability depends on them. [SYSE.12](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse12---develop-or-retain-an-engineering-platform-for-practitioner-work) supplies enabling-arrangement development, and [FPF A.2.2](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22---system-capability-conditions-measures-and-fit) supports capability-envelope claims.

### MNT.5:End

## MNT.6 - Diagnose Condition and Choose a Maintenance Response

> **Type:** Method
> **Status:** Stable

### MNT.6:1 - Problem frame

Use this pattern when current condition raises a maintenance choice: repair, replace, adjust, inspect, defer, restrict use or stop. The first suspected cause has attracted a repair proposal, but the practitioner needs to know whether it is the supported and feasible response.

Return the diagnosis needed for that choice and a recommendation or selected maintenance response with its limits. A recommendation is a finished result when it adequately answers the request. Selecting an intervention does not establish its permission, perform it or demonstrate restored functioning.

### MNT.6:2 - Problem

Diagnosis can become either premature certainty or an endless search. A plausible cause triggers the first familiar repair; alternatively, advice is withheld until every possible root cause is eliminated. Both lose the practical question: which remaining uncertainty changes what should be done now?

A technically effective repair can also be worse than another response when access, support, service loss or intervention-induced faults are considered.

### MNT.6:3 - Forces

Waiting may allow deterioration or loss of service; acting early may waste useful life and create new faults. More diagnosis can narrow the choice but delay a necessary response. A reversible restriction can preserve useful operation while reducing demand, but only within its supported and permitted envelope. Compare these consequences without treating urgency as evidence of either cause or authority.

### MNT.6:4 - Solution

Identify the choice at hand and the time horizon set for it or, if still open, how far ahead the consequences matter. If the duty is unclear, trace which service could fail, where, when and for whom (MNT.1 §4). Establish the function at issue, the equipment’s present state and what is known about the failure. Use adequate evidence already available before asking for more. Separate the diagnosis supported now from the stronger causal account that may remain unresolved.

Recover which decision the recipient has left open. To assess a specified response, judge it against the required use. If the practitioner must recommend or select among responses, form the alternatives that can answer this case. Include retaining the present arrangement, deferring with stated conditions, restricting operation, targeted inspection and stopping when they are plausible responses. If the scope of repair or replacement is open, [MNT.1 §4](#mnt14---solution) helps identify which parts or assemblies can be restored or exchanged. These options can differ in the support they require, downtime and risk of recurrence. A candidate without the means or authority to carry it out can remain a recommendation, but it is not a feasible immediate act.

Compare the alternatives at the same required use. Explain what failure or condition each addresses, the consequence of delay, the expected intervention effect and its material uncertainty. Include disturbance, introduced defects, access, support, service loss and later restoration. Show separately any breach of an operating limit or commitment and any loss that those affected cannot accept, even when average cost favours the alternative.

Could another explanation of the fault change the choice? If all plausible mechanisms justify the same bounded response, give that response with its supported explanation. If the response would fail under some mechanisms or the comparison would favour a different response, find out which observation or response to a change could settle that choice in time (MNT.3:4.1). Use a sufficient result already available, or identify the evidence or interpretation a qualified provider must obtain.

**What if waiting for the diagnosis would take too long?** Work back from the time service is needed. Compare the prerequisites of the remaining responses. Look for work they can share and for separate preparation that keeps a fallback available. Check whether the investigation and preparation can proceed together with the same people, access and equipment. Find when the choice will first commit a resource, change the equipment or close off another response. If the report has yet to arrive then, what could the person in charge still do? A plan that depends on a report can include a time to stop waiting and a response justified on the evidence then available. Include the burden of preparing that response and anything the preparation could prevent you from learning.

**How late can we decide to stop waiting?** At a proposed time with no useful report, start from the work already done. Who can end the investigation? When can the same people and equipment actually turn to the alternative? Follow that response through preparation, intervention, verification and permission to resume. Include outstanding effects of the interrupted work and the service due while it stops. Cover all circumstances that can still look alike to the person deciding. Also check the reports that could arrive **before** that time. Which course could the recipient then follow with the preparation already in place? At the decision time itself, establish whether the report or the instruction to stop takes precedence. A late result can guide a later decision without making it possible to wait for this one.

For a fixed sequence of non-overlapping steps with known durations and continuous availability, subtract the remaining durations from the service deadline. Include the time from the decision to actual release of any resource needed next. Starting by the resulting time suffices if the response is authorised and effective throughout and the boundary is allowed. Starting later misses the deadline for that sequence. If durations are only upper bounds, the subtraction gives a sufficient margin. Before ruling out a later decision, establish a possible course for that decision that would miss the deadline. Finishing exactly at an excluded boundary already misses it.

If preparation can overlap the investigation, charge only what still has to elapse. Where stopping changes the subsequent work, compare it with finishing the step. For each option, use the release time and remaining work of **that same option**. With restricted access, work back through the available windows ([MNT.7](https://fpf.tools/MNT.7:4)). A feasible time need not be the last one, and an open window may have no last instant. On a finite timetable try later decisions first. A limit for one plan leaves other preparations and fallback arrangements to compare ([§5](https://fpf.tools/MNT.6:5)).

Which options would waiting keep open? Reconsider the timing if a change would erase evidence needed for an investigation ([MNT.3 §4.1](https://fpf.tools/MNT.3:4.1)).

Use [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) and [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) where support and operation can change feasibility. If evidence of applicability is still due, distinguish [a recommendation for a future opportunity](https://fpf.tools/MNT.6:5) from permission to act now. If no feasible alternative preserves the required use, show what rules out the alternatives. For a service shortfall, identify when and whom it could affect under each response as far as the evidence permits. A shared limit can exclude serving everyone before you know who would go without (MNT.15 §4). Take the conflict to those who can change the relevant arrangements or design.

In terms the recipient uses, say what to do or recommend for the unit and configuration, under which conditions, what warrants the response under the requested criterion and what would reopen the choice. If no single response works in every remaining situation, group cases by what the person or service entrusted with choosing can tell before commitment. Seek one feasible response for each whole group, including cases with no report. Full diagnosis can still be unnecessary (MNT.3 §4.1). A standing authorization may let the executing service apply the agreed rule directly. Check that the chosen response reaches a performer with the necessary means and authority in time to carry it out. Report any uncertainty or condition the recipient needs to judge or carry out the response, along with any findings due separately. If the request is for advice and the answer is adequate, stop.

For performance of a selected intervention, carry the selected scope to [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) and MNT.9. When an operative requirement is disputed, appraise its merits separately: the protected party, relevant harm, baseline and marginal protection, whole burden and displaced harm matter. Preserve present force while the authorized holder considers an amendment. A maintenance recommendation does not amend that requirement.

### MNT.6:5 - Archetypal Grounding

For PS17 in configuration C41, the constructed decision is how to meet the required normal duty after the next planned outage, not how to guarantee an indefinite bearing life. [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance) supplies the abnormal, increasing condition account; vibration magnitude alone does not choose replacement. The case additionally supplies an existing machine-specific inspection and diagnostic account identifying a localized defect in the installed bearing's rolling contact. Its relevant mounting and lubrication findings support replacement under the unchanged design basis rather than correction of an ongoing mounting or lubrication defect. These are diagnostic premises for this teaching case, not conclusions obtainable from the three vibration values alone.

The operating assessment permits this unit to run at lower duty for the two days until the planned outage. It can meet the full present district heating demand under those conditions. During the outage the separate allowance in XRI-09 covers up to four hours of reduced capacity with the specified fallback. At the end of that window normal demand returns and exceeds what the temporary lower duty can supply. If the outage moves, check whether the operating assessment and the expected demand still allow the lower duty until shutdown. The time to bearing failure remains uncertain. The arrangement depends on staying within the stated condition and protection limits. Reconsider operation immediately if any of those limits can no longer be met.

| Live response | Effect and consequence under the supplied case conditions | Place in the answer |
| --- | --- | --- |
| Continue unrestricted use without intervention | Leaves the diagnosed defect in place, while the available condition assessment does not support unrestricted normal-duty use over the receiving period. | Does not provide a supported answer to the required use. |
| Use the permitted temporary restriction | Reduces the present demand on the affected unit and meets current service needs within its supported conditions; it neither removes the defect nor supplies the later normal duty. | A usable bridge to the outage, not a substitute for restoration. |
| Replace the applicable bearing at the planned outage | Removes the identified local defective component. With 90 minutes of preparation completed before shutdown, the plan in [MNT.7 §5](#mnt75---archetypal-grounding) needs 225 minutes against a 240-minute limit. This includes testing, hand-back, return to the required capacity and 30 minutes for contingency. Replacement introduces intervention risk and still needs applicable parts, protected work and functioning verification. | The supported restoration recommendation, conditional on those operative requirements. |
| Stop immediately | Avoids further running of the affected unit but causes service loss that the permitted bridge avoids under the present facts. | Not the preferred present response; return to the operating/protection decision if the bridge loses its supported conditions. |

The temporary restriction covers the two days before the outage. Replacement addresses the identified defect and can fit the window before normal demand returns. The vibration trend alone would not identify that remedy. The available window alone would not establish the need for it. The planner recommends using the temporary duty until the outage and replacing the bearing then. The replacement recommendation depends on receiving the required specialist confirmation for R607 in time and meeting the other conditions of the work. This completes the advice while confirmation is still outstanding. If the team cannot use the part or the window, reconsider how to provide the service. The operating assessment gives no basis for extending the temporary restriction.

The diagnosis supports removing the present defect. Its cause remains open. Even if a comparison were to show that this bearing deteriorated unusually early, that finding alone would establish neither the cause nor whether replacement would prevent recurrence. Narrow the recommendation to the restoration the evidence supports. Verify the resulting functioning under [MNT.10](#mnt10---verify-restored-functioning-after-maintenance) and establish who may resume use under [MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required).

Suppose an existing inspection instead shows that a shared mounting defect would make another bearing replacement ineffective. That evidence changes the alternatives and reopens the choice. The team returns the mounting or engineering question instead of repeating the same repair.

In the shared-specialist case, a less urgent job can be deferred only if its failure consequence and operating conditions support that choice. The arithmetic showing that both jobs cannot fit identifies the conflict; it does not decide which consequence to accept.

**When must the technician stop waiting?** A workshop can restore service by switching to a reserve unit. The switch takes ten minutes. A technician can instead correct the fault in three minutes if a remote inspection identifies it. Service must be back by 14:00 inclusive. Both responses are authorized and reliable in their stated uses, and their times include the checks and handover. The inspection can report the fault or remain silent. Suppose the technician can act on a finding at once.

With the reserve ready and the switch available immediately, the workshop can wait until 13:50. A finding then still leaves time for the correction. Without one, start the switch. The fact that a correction could start as late as 13:57 gives no reason to expect a finding by then.

Suppose the same technician now needs five uninterrupted minutes to prepare the reserve and cannot do that during the inspection. To count on the reserve the technician has to be free by 13:45. If stopping the inspection takes two more minutes before preparation can begin, issue the stop by 13:43 in the absence of a finding. If a separate crew can finish preparation during the inspection, the technician still needs those two minutes to leave it before switching. That moves the decision to 13:48, provided the crew can finish by 13:50. In each arrangement a finding available at the decision time can still be used then. Return to [§4](https://fpf.tools/MNT.6:4) when the response time, access or authority changes.

### MNT.6:6 - Bias-Annotation

The available spare, a recent training course or a vendor's diagnostic label can make one intervention disproportionately salient. Compare a plausible no-change or less intrusive alternative when it can satisfy the same use. Include the burden borne by operation and maintenance staff, not just the repair budget.

### MNT.6:7 - Conformance Checklist

Does the diagnosis support the decision at hand? Does the judgement address the proposed option, the choice among alternatives or the whole set the recipient asked about? When alternatives must be compared, do they answer the same use over the same horizon? Are response feasibility, service effects and material uncertainty visible? Distinguish what was recommended from what an authorized party actually selected and what still awaits a decision (§4).

An adequate recommendation closes the advice request. What could an optional inquiry add to the decision or its grounds, and at what cost? Keep any required investigation and the conditions for carrying out the intervention.

### MNT.6:8 - Common Anti-Patterns and How to Avoid Them

“Fault detected, replace component” skips the question of whether the replacement addresses the failure. Compare its expected effect with the supported mechanism. “Root cause not proven, no advice possible” withholds a smaller answer even when all remaining causes support it.

A conditional recommendation is then treated as permission. Carry the condition into the receiving work decision rather than dropping it when the work order is opened.

### MNT.6:9 - Consequences

The recipient obtains a timely, qualified choice and knows what is still needed for a different or stronger use. Some investigations stop; some interventions are deferred or redirected. Residual uncertainty remains explicit without becoming a blanket reason to delay every maintenance result.

### MNT.6:10 - Architectural Rationale

Diagnosis and present intervention choice belong together because the required diagnostic resolution depends on the alternatives. Policy remains separate because a reusable task rule can be sound while this case requires an exception. Permission and functioning evidence remain separate because they answer different questions about the selected act.

### MNT.6:11 - SoTA-Echoing

The practice question is how condition knowledge becomes an actionable maintenance answer. This pattern adapts the prediction-to-action gap identified in the 2025 prescriptive-maintenance synthesis into explicit diagnosis, alternative comparison and feasibility returns. Against automatic repair from a prediction, the Solution adds the action-changing uncertainty test and a sufficient-recommendation stop. The abstract identifies that gap. Claims about a deployed autonomous algorithm or a rule for choosing a particular repair need other evidence. [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) supplies the general conditional-inquiry reasoning. Reopen when a new mechanism, feasible alternative or consequence changes the answer. See [the author-deposited source](https://orbilu.uni.lu/handle/10993/65591).

### MNT.6:12 - Relations

[MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary), [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) and [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance) supply the bounded question, failure account and condition. [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) and [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) qualify feasible performance. [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) governs actual intervention permission; [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention)–[MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) supply performance, functioning and hand-back results when selected. [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) supports comparison and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) supports advice and evidence-demand appraisal.

### MNT.6:End

## MNT.7 - Coordinate Maintenance Intervention and Continuing Operation

> **Type:** Method
> **Status:** Stable

### MNT.7:1 - Problem frame

Use this pattern when maintenance and operation need one feasible arrangement for access, service continuity and return to use. A repair estimate fits the outage, but shutdown, testing and restoration have not been counted.

Compare the full demands of the selected intervention with the service each user or dependent system needs and what the operator must maintain or restore. Return a workable schedule and operating arrangement, or identify the conflict that prevents one or the evidence still needed to judge feasibility. A recommendation can finish before this coordination is complete. Several jobs that compete across shared resources additionally need [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work)'s whole-combination reasoning.

### MNT.7:2 - Problem

A task duration is not an outage duration. Preparation may occur during operation, while isolation, intrusive work, controlled tests and restoration can consume the service-loss window. Concurrent work can share an access opportunity but also interfere or remove a fallback.

Ignoring the ending conditions is especially costly: a mechanically completed repair can leave the operator without the evidence, configuration or control needed to resume use.

### MNT.7:3 - Forces

A longer permitted window leaves more room for delays. Whether users lose service depends on the time spent in each operating state, demand during that time and what the remaining equipment can deliver. A standby unit may cover the full demand. Preparation before shutdown can shorten the outage while consuming scarce support. Check the load and duration the fallback can sustain. The arrangement must account for uncertainty without counting the same allowance twice.

### MNT.7:4 - Solution

Trace the service to each point of use over the period in question (MNT.1 §4). Establish demand and the effect of any reduction. From operating rules and any commitments, establish what must be maintained or restored, what reduction is permitted and who may change those limits. Identify the fallback on which the plan relies, if any. Use a qualified capacity result such as [OPS.10](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) where relevant. Do not substitute a pump's nameplate rating for the operation's service claim.

Lay out the intervention's dependency and time demands. Separate preparation that can occur without the outage from work that requires shutdown, protected access or a changed operating state. Include the necessary testing and return to control. For activities that could overlap, place the intervals in which each actually needs the person, equipment or access on one timeline. Compare the simultaneous demands with the capacity available then. Check that all required protection conditions can hold together.

**Will service continue through each change of configuration?** Trace what supplies the required service before, during and after each change. Check which connections and controls the work takes out of use, even briefly. Could the same isolation disable the fallback? For each period, compare the demand with the capacity still available to the users concerned. Check any shortfall against the permitted extent and duration of reduced service. Include repeated interruptions if the limit applies to their total. A capacity assessment covering the whole sequence can settle this directly.

**When must the crew make an observation?** For each observation still needed ([MNT.9 §4](#mnt94---solution)), find when the equipment will be in the required state. What would make the evidence unavailable or end access to it? Allow time to make the observation while the evidence is accessible in that state. When does each recipient need the observation or the finding? Allow time for interpretation and delivery by the applicable deadline, even if the repair is already selected. If a choice depends on the finding, it must reach the decision maker, including any service applying the rule, in time to act. If the finding is needed only for a later inquiry, preserving the evidence now can let the analysis wait. Check that the equipment can remain in the required state long enough for the observation, with protection and service maintained.

**How long does the outage last?** Count from the first change covered by the operating limit until its end condition is met. Add the durations of successive activities and any gaps inside that interval. If the limit concerns reduced capacity, count any wait for permission that keeps capacity below the required level. For overlapping activities, place each step after its prerequisites, finding a start that gives it each resource and access for the part of the step that needs it. From the return to service trace back which completion, release or opening set each start time. If a step could have started earlier, account for the wait separately. Follow ties too. Which waits could be shortened, and would another path still set the same return time? A different order can change it. Identify whether task estimates already include contingency before adding another allowance. Labour-hours, access-hours and elapsed service-loss time are different quantities.

A mandatory chain longer than the available window can rule out that plan even before the other activities have been placed. For work that must fit entirely inside the window, first consider fixed durations and only finish-to-start dependencies with no mandatory delays or cycles. In this calculation, start tasks with no predecessors at the opening of the window and each other task as soon as all its predecessors finish. Work back from the return to service through the finishes that set each start. Each chain of greatest total duration leading to that return is a critical path for this calculation. Why? An unblocked task can start at once. Every other task must wait until all its predecessors have finished. Add its duration to the latest of their earliest finish times. The task extends a longest chain ending at the predecessor that finishes last. Repeating the calculation gives a chain that accounts for the full time to each finish. No schedule can be faster because the tasks on that chain must run in sequence. Even when it fits, two simultaneous jobs may need the same performer or piece of equipment. To show that the plan fits, schedule the work from preparation to completion against the actual calendars for performers, equipment, access, protection and permission. Check that the necessary conditions hold together through each step and any wait.

**Can the crew choose the right continuation in time?** For a guarantee, begin with the first commitment, including any preparation before shutdown. At each decision, group the possible courses of events by what the party or system making that choice can tell apart at that moment. Choose one authorized action for the group and check what remains possible in each case. Repeat at each later decision, including after a break. Regroup the cases if new information arrives or earlier information is no longer available. Can the crew follow these instructions and meet the commitment in every case? If no common action works, revisit earlier choices or obtain the distinguishing information in time. Where several parties may choose independently, check every combination they could actually produce together. A separate schedule for each eventuality cannot establish a guarantee if choosing among them would require information that arrives too late.

Compare the resulting demand with the whole available service envelope. If it does not fit, change a real variable: another window, another supported intervention, qualified fallback, additional capable provider, permitted rate adjustment or a justified deferral. A smaller written estimate does not change the work.

**Can the operator change the duty before the next maintenance opportunity?** Find when the operating rate can change and when maintenance can start. For each permitted rate under consideration, use condition evidence for that load to assess deterioration up to the next opportunity. Check what the other units would have to carry and whether the combined service would meet demand throughout. If the condition or service limit would be reached too soon, reconsider the operating arrangement or the timing of the work. A schedule alone cannot establish either limit.

Agree what happens when a condition changes during the window. The relevant response can be a safe hold, restoration to a supported condition, a separately permitted extension or a revised operating decision. Before a step that could rule out a return to service, identify what the crew would have to do to restore service from the state that step would leave. Allow time to stop the current job, prepare the response, establish the required protection, restore the equipment, verify its functioning and return control. Include any further steps needed to resume the required service. Keep required checks in the plan even when time runs short. If the next step would close the only way back in time, obtain a viable alternative before taking it. Count on an extension only once it is authorized and effective.

**How late can we start restoring service?** If access is intermittent, start with the final step. When can the crew perform it with the equipment, access, protection and permission it requires? An uninterrupted step must fit in one interval and finish by the service deadline. If the last interval is too short, try earlier ones. Work back through the steps to the decision to stop. Keep a proposed start only if the crew can finish that step, maintain the required service and protection through any wait, and carry out a feasible continuation from the resulting state. Allow for any delay in handing over or releasing equipment.

For a fixed sequence of uninterrupted steps with known durations and fixed availability, suppose any wait between steps can be extended without losing access, support, protection or the required service. Where a latest feasible start exists, place the step there. Any earlier work that fitted before the original start still fits before the later one. The extra wait is allowed by assumption. If waiting would change what can be done next, retain the alternative start times and the conditions each would leave. For shared resources, work that can pause or a changed order, use [OPS.10.2 §§4.2–4.4](https://fpf.tools/OPS.10.2:4.2) to fit the work to actual calendars. A time that leaves sufficient margin need not be the last possible choice. For uncertain durations, an excluded endpoint or a choice that depends on a report, see [MNT.6 §4](#mnt64---solution).

Return the coordinated arrangement to those responsible for controlling operation and maintenance. Give them the service assumptions, resource commitments, protection transitions and stopping conditions they need. Include any times by which evidence must be collected or findings delivered. Those conditions support the feasibility of the plan. An interruption can still occur.

### MNT.7:5 - Archetypal Grounding

The following is the whole-outage calculation for the constructed PS17 application. It is a reasoning example, not an equipment procedure or a time standard. The qualified operating result allows four hours, or 240 minutes, of the stated reduced-capacity operation.

| Selected activity | Elapsed minutes inside the outage | Basis in this constructed plan |
| --- | ---: | --- |
| Controlled shutdown and establishment of isolation | 30 | The applicable protected-access work is included. |
| Selected bearing intervention | 95 | Parts, tools and provider are ready before shutdown. |
| Controlled testing and functioning verification | 45 | Includes the 30-minute run in [MNT.10 §5](#mnt105---archetypal-grounding) and the necessary test-state transitions. |
| Final restoration, hand-back and return to service | 25 | In this plan the operator takes control, the controller authorizes that operator to resume the duty and the installation returns to the required capacity within these 25 minutes. |
| Explicit contingency | 30 | This is additional to the task estimates, which exclude it. |
| **Whole planned demand** | **225** | Sequential demands; no unsupported overlap is assumed. |

The team completes 90 minutes of preparation before shutdown, so those minutes use none of the four-hour allowance. The plan leaves 15 minutes beyond the explicit contingency within the 240-minute operating bound. The operating assessment covers each transition with the specified fallback. If isolation also deprived the standby of power, the same 225 minutes would still fit the clock. The team would need to establish what service remained during isolation before relying on this plan.

Suppose an additional inspection has to take place between removal and installation, with the same crew and access. If it adds 20 minutes to the sequence beyond all included allowances, the demand becomes 245 minutes and no longer fits. The team revisits the operating or intervention arrangement. It keeps the required testing and hand-back time.

If the team has yet to receive the required confirmation that the spare is suitable, postpone replacement. If isolation cannot be established, the affected work cannot start. Check whether a revised arrangement still allows the recommended repair in time with the required service and protection. If it does, the advice can stand. Otherwise reopen the choice of response.

**How can access move the decision earlier?** In the [workshop in MNT.6 §5](#mnt65---archetypal-grounding), suppose the reserve is ready and the technician can leave the inspection immediately. Service is due by 14:00. This time the ten-minute switch needs uninterrupted access, available from 13:30 to 13:48 and from 13:54 to 14:00. Finishing at either closing time is allowed. The last six minutes cannot accommodate the switch. Working back ten minutes from 13:48 gives 13:38. With no finding by then, the technician must start the switch by 13:38 to retain this way of meeting the deadline. Waiting until 13:50 would lose it.

### MNT.7:6 - Bias-Annotation

Repair estimates often reflect the technician's direct work and omit operator preparation, controlled testing or waiting for a release. Name whose time and service loss are counted. A successful previous outage can also hide favourable conditions that are absent now.

### MNT.7:7 - Conformance Checklist

Compare the service each user or dependent system needs through each transition with what the remaining equipment and any fallback can deliver. Check any shortfall against operating limits and any service commitments. Can the crew make each outstanding observation in the required state before losing access or evidence? Will each required observation or finding reach its recipient by the agreed time and before any decision that needs it? Which event ends the interruption or restriction? Does the plan account for preparation, protected work, testing, restoration, hand-back, any wait for release and contingency without double counting? Are overlaps compatible with actual resources and protection? Which proposal does the calculation support or exclude? Does the reason for exclusion apply to all permitted plans? To promise a response under changing conditions, how will each participant choose and complete an authorised action in time on their own information? Will those actions work together? Does that arrangement cover every case promised?

A single conflict can rule out a plan. To rely on a proposed plan, establish what service it can sustain, any gap against what users need, and whether the work fits the operating limits and commitments. Give any findings due in their own right. Identify missing evidence and what it leaves open. If a workable arrangement was commissioned, give those responsible a feasible course of action (§4) or report what still prevents completion. Include the timing of any finding due separately from restoration.

### MNT.7:8 - Common Anti-Patterns and How to Avoid Them

“The repair takes three hours, so it fits” excludes the rest of the outage. Compare complete elapsed demand with the service envelope. Preparation is assumed to overlap operation even though it needs the same isolated machine. Check the dependency before removing it from the outage.

Waiting for the window to expire can leave too little time to restore service. Reconsider the plan while the crew can still stop and complete an authorized return. If the plan has already expired, refer the actual state and remaining work to whoever can revise the operating decision. Follow the applicable arrangements for holding or restoring the equipment. Keep the required checks in the time allowed for the return. An extension counts only when authorized and in force.

### MNT.7:9 - Consequences

The operator and maintainer can see which work fits the service commitment and what would force a change. Some preparation may move earlier or the work may need another window. A limit that already rules out the proposal can save the effort of scheduling the rest.

### MNT.7:10 - Architectural Rationale

This Method coordinates one intervention with continuing operation. Repair and testing can each fit the window when approved separately, yet together leave too little time to restore service. Even work that fits the window can disable a shared supply on which the fallback depends. [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) extends that reasoning when several jobs and support arrangements impose simultaneous demands.

A simple bound may settle the question. Rate adjustment and more advanced scheduling remain options.

### MNT.7:11 - SoTA-Echoing

What can change to make the intervention fit the operating commitment? [Gan and colleagues](https://journals.sagepub.com/doi/abs/10.1177/09544054251350538) consider overlapping maintenance preparation with production. [Kasuya and Jin](https://www.sciencedirect.com/science/article/abs/pii/S095183202600342X) retain periodic maintenance planning while allowing changes of production speed as equipment deteriorates. Which choices in these models do the installation and operating rules allow? Use local evidence for times, service capacity and authority to change duty.

[IAEA guidance on outage planning](https://www-pub.iaea.org/MTCD/Publications/PDF/TE1806web.pdf#page=31) relates the critical path to the schedules of the work involved. Also check service through each change of configuration. The comparison can establish that a proposed arrangement fits under the stated conditions or identify what rules it out. To exclude all arrangements, the grounds must cover every permitted alternative. If the search is incomplete, report what remains open. Actual performance needs its own evidence. Use optimization or another scheduling model when the improvement it could yield in the plan or decision warrants the effort. Reassess the plan when demand, preparation requirements or operating capacity change.

### MNT.7:12 - Relations

[MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) supplies readiness and [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) the selected intervention. [OPS.10](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) supplies qualified capacity where used. [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention)–[MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) govern the actual protection, work, functioning and hand-back returns whose time this Method includes. [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) handles simultaneous shared demands. A changed service concept returns to operation or engineering rather than being inferred from this maintenance plan.

### MNT.7:End

## MNT.8 - Isolate, Make Safe, and Authorize the Maintenance Intervention

> **Type:** Method
> **Status:** Stable

### MNT.8:1 - Problem frame

Use this pattern when a selected maintenance intervention will expose people, equipment or the environment to a hazard that requires controlled access, isolation or other protection. A work order is ready, but the actual protection and permission for the proposed act have not been established.

Identify what the work will expose and how the required protections will hold together. Before the intervention, establish, verify and maintain protection under the applicable equipment procedure. Assign the required checks and decisions to competent, authorized personnel wherever the procedure requires their personal participation. Account for what automatic safeguards are qualified and permitted to provide. Report the governing authority’s decision for this work and identify any outstanding conditions. Issue or change a permission only when entrusted with that decision. This framework gives maintenance reasoning, not a substitute isolation procedure. A diagnosis or recommendation can be complete before anyone seeks permission to intervene.

### MNT.8:2 - Problem

Stopping normal operation does not by itself establish control of every relevant exposure. Stored energy, reaccumulation, shared supplies, remote commands or simultaneous work can leave an intervention unsafe. A permit can state a required condition while the machine remains in another state.

Permission and protection also change with the scope of work, crew, shift or test configuration. A correct initial condition can cease to apply.

### MNT.8:3 - Forces

Protection must address the actual hazard and intervention without becoming an unrelated paper exercise. An urgent service need may increase pressure to proceed, while an overbroad restriction may displace harm or prevent useful work. The merits of a requirement and its present operative force are separate questions; neither urgency nor paperwork answers both.

### MNT.8:4 - Solution

Recover the proposed work scope, actual configuration, relevant hazards and applicable procedure. Use the applicable equipment and jurisdictional requirements to identify the controls. Obtain any determination these requirements reserve to a qualified person or authority. If the procedure's applicability or the authority to act is unresolved, return that limit before the affected work begins.

Trace the exposure paths needed for the intervention. Depending on the equipment, these can include electrical, mechanical, hydraulic, pneumatic, thermal, chemical or other sources, including stored or reaccumulating energy. Use the applicable procedure and hazard analysis to identify the sources for this job. A control-system stop command is not assumed to be an energy-isolating measure.

Establish the selected isolation and protective conditions through the applicable procedure. Verify the conditions protecting people, equipment and the environment as applicable to this work, using the competent personnel and verification methods the procedure requires. A signed statement is evidence only to the extent that it supports the actual condition and applicable authority.

Coordinate the work and control actions that can alter that condition, including actions by other crews and automatic systems. Where contractors, groups, shift changes or simultaneous jobs are involved, maintain the required protection and control through those transitions. A person leaving the work area does not by itself resolve the transfer of protection or permission.

Define the bounded permission for the actual intervention: permitted scope, configuration, protection conditions and the material change that requires a hold or revised decision. During work, respond to a loss of protection or an unexpected condition using the applicable safe hold, restoration or reassessment procedure. Testing that needs an energized or otherwise changed state has its own controlled transition; initial isolation does not authorize any later test state.

If a requirement's merits are disputed, use a separate appraisal. Use the comparison in MNT.Reference §4. Trace how the harm could arise and whom or what it could affect. Compare the two arrangements on paper under the same operating conditions, keeping the other provisions in view. Account for what each provision adds, the whole burden and any harm shifted elsewhere. Compare harmful relaxation with harmful retention or tightening, and name who may amend the requirement. Until an authorized change applies, preserve current force. This separation permits substantive criticism without turning a framework discussion into permission to bypass a control.

When communicating an existing permission, identify the authorized work, applicable conditions and granting authority. When entrusted with the decision, grant permission only for the work and conditions that the evidence supports, or state what is missing. Keep evidence proportionate to the actual reliance and applicable requirements.

A request to assess a proposed protection arrangement can be completed before the intervention. Follow any shared exposure or change of state that would matter to the permitted work and identify the conditions the proposal would require. To report that permission was granted for a particular act, use the governing decision and its scope. To start the work, establish the required protection in the actual configuration under the applicable procedure.

### MNT.8:5 - Archetypal Grounding

In the PS17 case the team has received the required specialist confirmation for R607 in time. The plan fits the agreed outage on the assumption that the planned isolation will work. Before the bearing intervention, authorized personnel check the actual configuration to determine how to secure protection and access.

Suppose a shared path can reintroduce energy and the planned isolation does not control it. The team does not begin the affected work. It refers the discrepancy to those qualified and authorized to decide how to address it. Check the effect of any change in protection on standby service and the time left for the job. The earlier advice answered the original question. If its conditions no longer hold, reconsider whether to replace the bearing at this outage.

In the successful case, authorized personnel establish and verify protection under the applicable procedure. The permission covers the selected bearing work, not unrestricted work on neighbouring equipment. A later test that requires a changed operating state uses its applicable controlled transition. Successful testing and final hand-back remain separate results.

OSHA 29 CFR 1910.147 provides a US jurisdiction-bounded illustration of energy-control, verification and restoration requirements, with its own scope and exclusions. Its presence here does not establish that this standard governs PS17 or supply a complete procedure for another installation.

### MNT.8:6 - Bias-Annotation

A familiar machine can make practitioners underestimate changed stored energy, configuration or shared work. A completed permit can also distract the crew from checking whether the protections it specifies are actually in place. Recover the actual protection at the point where it matters.

### MNT.8:7 - Conformance Checklist

Is the procedure applicable to the actual intervention and configuration? What establishes that the required protections are in place and that the designated personnel performed their required verification? Do shared work and planned state transitions preserve it? Is the permission bounded to the supported scope, with a usable response to material change?

For a review of a proposed arrangement, identify which conditions its design covers and what must still be established at execution. The preceding questions about actual protection apply to starting or reporting the selected intervention. They neither require a permission package for advice nor authorize omission of operative protection because a recommendation is already complete.

### MNT.8:8 - Common Anti-Patterns and How to Avoid Them

“The machine is stopped” is used as an isolation claim. Establish the applicable exposure controls and their verification. “The permit is signed” is used as proof of the actual state. Check the correspondence between the permission and protection in place.

A disputed requirement is silently relaxed to meet the window. Keep its merits appraisal separate and obtain any amendment from the holder of the relevant authority.

### MNT.8:9 - Consequences

The intervention proceeds only within a supported protection and permission boundary. Some jobs stop or change scope before exposure occurs. The permission depends on the applicable procedure, competent performance and continued applicability of the protection.

### MNT.8:10 - Architectural Rationale

Selection, protection and performance are distinct because each can be adequate while another remains unresolved. Keeping action-specific protection here preserves the ability to finish useful advice without weakening any condition governing actual work.

A generic framework cannot enumerate every equipment hazard or jurisdictional exception. It therefore governs how the applicable protection is recovered and used, while the qualified procedure supplies the concrete acts.

### MNT.8:11 - SoTA-Echoing

For the question “What supports beginning this protected intervention?”, this pattern adapts the actual-control and verification logic illustrated by [OSHA 1910.147](https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.147). Against a stop-command or permit-only default, the Method adds verified protection, bounded permission and controlled changes of state. The source is an operative US example within its scope, not a universal maintenance law; apply the requirements in force for the local work. [FPF A.2.8.PER](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition) and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) distinguish permission from requirement merits. Reopen when work, configuration, exposure, personnel transition or the applicable rule changes.

### MNT.8:12 - Relations

[MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary) identifies the relevant unit, use and control. [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) and [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) establish support and timing; [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) selects the proposed work. Practitioners use [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention) to carry out the intervention within the resulting conditions, while [MNT.10](#mnt10---verify-restored-functioning-after-maintenance) and [MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) use controlled testing and restoration for their different results. [FPF A.2.8.PER](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition) governs permission, [FPF A.2.2](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22---system-capability-conditions-measures-and-fit) capability and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) a requirement-merits appraisal.

### MNT.8:End

# Part C - Performed Intervention, Functioning, and Return to Use

## MNT.9 - Perform and Record the Maintenance Intervention

> **Type:** Method
> **Status:** Stable

### MNT.9:1 - Problem frame

Use this method to establish what happened during a maintenance intervention or to perform and record the intervention itself. A later decision can depend on which action took place, on the resulting installed state, or on both. An interruption, substituted part or changed setting can make those questions come apart.

For a historical question, recover which act, item and time matter, and use the evidence sufficient for that claim. Before starting an intervention, identify what still needs to be observed. When will each observation become possible? Arrange to secure the evidence before it is lost or access ends. Perform the work under the applicable procedure and conditions and record the material actions, any change or interruption, and the resulting configuration. Use [MNT.10](#mnt10---verify-restored-functioning-after-maintenance) to check which functions, if any, have been restored. Use [MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) to establish who has control and which use, if any, is permitted. A recommendation can answer a request for advice before work begins.

### MNT.9:2 - Problem

A work order describes intended work. Closing its tasks can conceal what was skipped, repeated, changed or performed under different conditions. A subsequent tester may then check the wrong configuration, and a future maintainer may infer that a suspected cause was confirmed.

Unexpected conditions make this worse when the team improvises beyond the permitted scope without revisiting protection, competence or the maintenance choice.

### MNT.9:3 - Forces

The practitioner needs enough freedom to respond to the machine as found while preserving the limits that make the response acceptable. Detailed recording can support later diagnosis but distract from protected work if poorly timed. A work interruption can require relief or re-establishment of a condition; simply extending the shift may impair performance.

### MNT.9:4 - Solution

Recover the selected task and the operative work conditions before performing it. The applicable equipment procedure supplies the technique, tool use, tolerances and controls. Use this Method to organize the intervention and the account that later users need.

When the order is to establish whether a past replacement occurred, inspect the records or other evidence that can decide it for the item and date in question. A replacement carried out today can meet a new work order. Its completion alone cannot establish when an earlier intervention occurred.

**Before work changes evidence.** Establish which observations the procedure requires before the equipment is disturbed. For an investigation, use [MNT.3 §4.1](#mnt341---how-far-should-the-diagnosis-go) to establish which possible histories the investigator needs to distinguish. Could the job history and other surviving evidence already settle the question? Check that the investigator can use them for this item and occurrence. If a needed distinction would be lost, find the first operation that could erase it. When can the crew still observe and preserve the evidence before that operation or the loss of access? If the next engineer may need to reconsider the response, look ahead even before anyone commissions an investigation. If the duty or support changes, would the next engineer still have the means to reconsider it ([MNT.2 §4.1.1](https://fpf.tools/MNT.2:4.1.1))? Establish what evidence you may retain and who may use it. Compare the benefit of any extra preservation allowed with its cost. Protect any observation already due.

Who is qualified and allowed to make each outstanding observation in time? Arrange it with them, including any observation the procedure assigns to a particular inspector. Include it in the plan even if it falls between two actions that normally follow one another immediately. Make sure any reminder reaches the observer while they can still act. Make completion apparent to whoever is about to proceed. If collecting evidence would conflict with a required intervention, reconsider the timing with [MNT.7 §4](#mnt74---solution) and seek a decision while the plan can still change. Keep the work already due under its applicable conditions. If the opportunity has passed, report what the remaining evidence can and cannot establish. Return any decision that depended on the missing observation for reconsideration.

**Where could the work introduce a fault?** Identify the unit, its configuration and the parts and settings selected for this task. Trace the planned work and, for a job under way or completed, the actual disconnections, adjustments and reassembly. Include any disturbance to adjacent equipment. For each change, consider plausible errors such as omissions, substitutions and incorrect settings. For each error or combination of errors that could affect the result, compare what the available or planned checks would show with and without the fault. Could the unit still pass under the acceptance rule despite the fault, even if the reading differs? If so, check whether an authorized comparison of the readings would reveal it. Where no available check suffices, trace the change back to an earlier observation or a separate check that could expose the fault. Identify what still needs checking and arrange each check before you lose the access or evidence it needs. Use [MNT.10 §4](#mnt104---solution) to relate that evidence to the required functioning.

Carry out the checks the procedure requires at the specified stages, including any independent inspection. Give the assigned inspector or inspection service access to the work and the applicable criteria. Resolve an unmet condition under the procedure before the step that depends on it. A later signature cannot supply an observation that nobody made.

When the actual condition differs from the expected one, determine what changes. A harmless access detail may remain within the permitted task. Unexpected damage, a different part interface, a lost protection condition or a larger repair can change competence, permission, time and verification. Use the applicable hold or restoration procedure and return the changed maintenance decision rather than silently extending the scope.

**Where can the crew stop and how can work resume?** Use the procedure to locate permissible breaks and the condition needed for the next step. If work stops unexpectedly, apply the prescribed hold or recovery measures. Maintain protection throughout. When another participant takes over, transfer the work and protection under [MNT.8 §4](#mnt84---solution), including each required change of personnel. Identify who controls the equipment and protection, what is still disconnected or temporarily changed, what has been checked and what remains to be done.

Before continuing, find how far the work is known to have progressed. Compare the expected state, the actual state and any handover information with the requirements for the proposed next step. Before a recovery step could erase evidence of earlier work, check the outstanding observations and resolve any conflict with urgent work as above. Check the proposed next step against every state still possible. If no permitted continuation works across them all, obtain enough evidence to select one or re-establish a known admissible state under the applicable procedure. A fresh check can establish the condition needed now while leaving an earlier action in doubt. Check that protection and permission still cover the work. If fatigue or working conditions impair performance, change the allocation, relief or timing. Recheck the support and time still available ([MNT.5](#mnt54---solution), [MNT.7](#mnt74---solution)).

Preserve the facts that later users need. These commonly include material actions, installed or removed part identities, relevant settings and measurements, deviations from the selected work and unresolved conditions. Use the existing maintenance record when it serves that purpose. Applicable regulatory or organizational retention requirements remain in force.

When several performers contribute, reconstruct which actions belonged to this intervention. Match the installed item, the times and any handover the next action depended on. Compare what was done with the authorized scope and account for any departure. An earlier report can supply evidence of the installation a specialist observed. Identify the earlier act and the use of its record today. If the order includes a new independent examination, identify the examination performed and its result. A single entry can answer a question about one act when its meaning and coverage establish that act.

What does each entry establish? Evidence of task completion can settle whether the work was done. To establish restored functioning, check the evidence for the configuration and duty in question. To conclude that a recurring failure has been eliminated, establish the causal basis for that conclusion and the period over which it holds. Link each finding to its grounds. One record can contain all three findings, but a completion mark alone cannot support the other two.

Establish what the tester, operator or maintenance-history user needs to know about the work and resulting configuration. Provide the evidence they need within the limits on disclosure to that recipient. If a necessary fact remains unavailable, state which question you still cannot answer and which decisions, if any, this affects. If the work is incomplete, state the condition in which it stopped and the condition needed for continuation. Distinguish known unfinished work from work whose performance the surviving records leave unknown. A direct observation may settle the question. To infer from a missing entry that an act was omitted, establish that performing it would have left an entry you could still find. A blank field in a partial log can leave either history possible. Use [MNT.12 §4](#mnt124---solution) to identify what other evidence could settle the question and whether to seek it.

### MNT.9:5 - Archetypal Grounding

In this branch of the PS17 case the crew received the required specialist confirmation for R607 before shutdown. The crew has protected access and permission for the bearing work. Under the equipment procedure they remove bearing R551.

Suppose they find unexpected housing damage before installing R607. The new bearing alone may no longer suffice. The crew holds the work under the procedure and seeks a revised diagnosis and work decision. At a shift change they hand over the protection and the condition actually left. R551 is out, R607 has yet to be installed and the housing needs assessment. The incoming crew checks this state and the extent of its authority before proceeding.

In the planned branch the housing is sound. The crew installs the compatible bearing R607. Suppose the procedure requires an inspection of its seating before the housing is closed. A successful run afterwards could leave an incorrect fit undetected. The crew arranges the inspection while the seating is accessible. In this branch the inspector confirms that the fit meets the criterion for closing the housing. The crew then closes it.

R551 and R607 identify individual bearings. A work order naming R607 would show which bearing was requested. An order specifying only the type would leave the individual bearing unspecified. Neither order alone would establish what the crew fitted. The installation entry identifies R607 in the resulting configuration C42. The bearing has changed and the approved design basis remains the same.

In the completed branch, the tester uses the installation record and the inspection result to identify the work that produced C42. To report that the required flow was restored, the tester still needs the [functioning evidence](#mnt105---archetypal-grounding) for C42. Evidence that flow and pressure together meet the immediate duty can settle that question while prevention of future failures remains open.

### MNT.9:6 - Bias-Annotation

Completion targets reward closed tasks and can discourage reporting deviations or unfinished work. A detailed plan can also make the practitioner expect the machine to match it. Preserve required observations and those that affect the work or its later interpretation.

### MNT.9:7 - Conformance Checklist

What act, item, time or installed state does the recipient need to establish, and what evidence covers it? Before work, check that the procedure applies and that its conditions hold. What must be observed while the evidence is still available? Which errors could escape the final test? After an interruption, what establishes that the crew can resume at the proposed step? What evidence must they secure first?

For the work already done, how were deviations and changes of scope handled? For a claim about the completed job, identify what establishes each consequential handoff. An omitted act, an undocumented act and a remaining obligation can call for different next actions.

An inquiry into whether a past action occurred can end when the evidence settles that question. For a commissioned intervention, include every check required to complete the work. Claims about restored functioning and permission to resume use each need their own grounds.

### MNT.9:8 - Common Anti-Patterns and How to Avoid Them

A task is closed because the planned hours were consumed. Record what actually happened and the remaining state. A substituted part is described only as “equivalent” when applicability is material. Preserve the basis that makes it usable in this configuration.

An exhausted specialist is instructed to finish more carefully. Revise relief or timing in response to the capability limit.

### MNT.9:9 - Consequences

The tester and operator receive an account that corresponds to the intervention, including its limits. Some work returns for a revised decision rather than being completed under an obsolete plan. Recording costs remain focused on useful later claims and operative retention requirements.

### MNT.9:10 - Architectural Rationale

Performance and its account are joined because later maintenance decisions rely on that correspondence. Separating intervention evidence from functioning and release keeps task completion, evidence of functioning and authorization to resume use distinct.

### MNT.9:11 - SoTA-Echoing

Where can work resume after a break? [GFMAM §6.6](https://www.gfmam.org/sites/default/files/2021-02/GFMAM%20Maintenance%20Framework%20-%202nd%20Edition%20Final.pdf#page=27) connects maintenance execution and close-out. [HSE on shift handover](https://www.hse.gov.uk/humanfactors/topics/shift-handover.htm) includes checks by the incoming team. The [September 2025 edition of EASA Part-145](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-continuing-airworthiness?erules-id=ERULES-1963177438-272) addresses interruption points, handover and error detection in aircraft maintenance (AMC1 145.A.45(e), AMC 145.A.47(c), 145.A.48).

Check the conditions for the next action under the applicable equipment procedure and rules, even when the same person resumes work. Review the arrangements for interruption and handover when the work changes or a break exposes a gap in them. For instance, the crew may have restored a known state even though the procedure failed to tell them how far the work had progressed. [CASA's aviation account](https://www.casa.gov.au/operations-safety-and-travel/safety-management-systems/sector-safety-risk-profiles/maintenance-activities-sector-safety-risk-profile/fatigue) explains fatigue and obstacles to reporting it. Reconsider relief and timing when the crew can no longer perform the task reliably.

### MNT.9:12 - Relations

[MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) supplies the selected intervention, [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) its support and [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) its operative protection and permission. [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) and [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) handle changed timing or shared work. [MNT.10](#mnt10---verify-restored-functioning-after-maintenance) consumes performed-work and configuration evidence; [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) preserves its useful history. [FPF A.13](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a13---the-agential-role--agency-spectrum) and [FPF A.15.1](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a151---uwork-dated-performed-work-occurrence) govern precise performer and performed-Work claims when those stronger claims are made.

### MNT.9:End

## MNT.10 - Verify Restored Functioning after Maintenance

> **Type:** Method
> **Status:** Stable

### MNT.10:1 - Problem frame

Use this pattern when a performed maintenance task is being used to claim that the System can again support its required use. A bearing replacement is complete, but the receiving operator needs evidence about functioning under the relevant configuration and load.

Establish the functioning claim that the available evidence supports, or return its unsupported portion. “Restored” means adequate for the stated use and envelope; it need not mean as-new equipment or absence of every defect. [MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) handles the distinct permission and transfer of control for resumed use.

### MNT.10:2 - Problem

A completed procedure can leave the original problem unresolved or introduce another fault. An unloaded spin can appear successful while a loaded duty fails. Conversely, repeating every earlier test wastes time when the intervention did not affect those claims and their earlier evidence remains applicable.

The check must be able to reveal the defect that would invalidate the receiving functioning claim.

### MNT.10:3 - Forces

Representative testing improves evidence but can consume the outage and create its own controlled exposure. A short test can support an immediate operating claim while leaving long-horizon reliability unresolved. Check whether a specialist finding or an independent check is due. For additional assurance, weigh the consequences of a mistaken conclusion and what the proposed check could reveal against its burden. Additional signatures support assurance only through the checks they represent.

### MNT.10:4 - Solution

State the required functioning claim, actual configuration, operating envelope and relevant horizon. Recover the operating and engineering acceptance basis. For each function in question, identify what would count as inadequate performance, failure of protection or a harmful interaction with other equipment. Even if a separate restriction prevents a return to service, establish any findings about functioning still due or state what the evidence leaves open.

Relate the intervention to those claims. Identify the functioning it was intended to restore and credible faults it could have introduced. Identify the property each earlier inspection or test established. Check the identity of the item and the range of duty the evidence covers. Reuse the evidence when it establishes the required property for the item now being returned, directly or through a qualified relation from the tested item and conditions. Reopen a check when a changed component, load or acceptance criterion defeats its grounds. If a new witnessed run was ordered, arrange it even when the technical question already has an answer.

To select a check, try an inadequate service that could still give the available readings. Trace how that shortfall would show up under the required duty and compare the expected observations with those for adequate service. Compare the possible readings, allowing for measurement uncertainty, with the rule for accepting the result. If inadequate service could pass, establish what risk of a mistaken decision the acceptance basis allows and whether the check meets it. If timely restoration depends on passing the check, also ask whether adequate service could fail it or leave the result open. Could you resolve that outcome before the service is needed? Keep any stronger claim open. Include observations during the intervention when later tests could miss an introduced fault (MNT.9 §4). Use the applicable equipment procedure, measurement basis and competent providers. Where real operating conditions cannot be represented, state what the test does and does not establish. A measurement needs suitable range, uncertainty and operating context for its acceptance comparison.

Check which relationships the claim or the terms of acceptance specify in addition to individual limits. Where several limits must hold together, establish that they hold at the same duty and time. For readings on different runs, try varying the load or distribution between them while keeping the readings unchanged. To infer simultaneous performance, establish a relation that rules out a shortfall under those operating conditions, or obtain evidence covering the same interval. For a limit that applies throughout, bound what could happen between readings. If a minimum varies, check the margin over the minimum in force at each instant. Include the part of the interval before the first reading and after the last. When a claim concerns service at several outlets, work back from what each must receive to the connections and operating states that determine the distribution. A reading of total flow can settle a limit on that total directly. For a minimum at each outlet, compare a supported lower bound for each branch with its own minimum under the same operating conditions. Use upper bounds for maxima. Select the observations or calculations still needed after using those grounds.

For a complete flow balance at the same duty, subtract an upper bound on all simultaneous diversions, losses and accumulation from a lower bound on total inflow. The remainder is a lower bound on delivery to the outlet in question. If it falls short, can the low inflow and high diversions actually occur together? To disprove the guarantee, establish a feasible distribution that leaves this outlet short. See the [change from total delivery to delivery at each outlet](https://fpf.tools/MNT.10:5).

Plan the check's controlled state transitions with [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) and its time with MNT.7. Verification that requires energization or other exposure does not inherit unrestricted permission from the earlier protected repair. The applicable procedure governs how the test state is established and ended.

Compare observed outcomes with the stated basis. Retain the actual subject, load, duration and material limitations. Give the resulting claim for that duty. To extend it, establish how the observed property carries to the proposed conditions and which acceptance basis applies there. A failed result returns to the affected diagnosis, intervention or engineering question; unrelated passing tests do not cancel it.

Return qualified functioning evidence. A restricted-use claim may be supportable when unrestricted use is not, provided the relevant acceptance and authority conditions allow that distinction. Check the terms of the job, the applicable rules and the grounds needed to rely on this finding (MNT.11 §4). Obtain any certification or independent check they call for, even for routine work.

Stop when the receiving functioning question is adequately answered. A recurrence or life-extension claim may remain unresolved without defeating the narrower current-use result. Select further evidence only when its obtainable contribution or operative requirement justifies it.

### MNT.10:5 - Archetypal Grounding

For the extended constructed PS17 case, the tested installed configuration is C42, with the bearing replacement recorded in MNT.9. The following values are invented to demonstrate a comparison; they are not pump acceptance limits.

The case's agreed immediate-duty basis requires at least 20 litres per second at a differential pressure of at least 150 kilopascals during a 30-minute representative run. Its supplied acceptance rule is simple comparison of the reported values with those limits, using an already qualified measurement basis for this range and duty. The premise includes a prior assessment of calibration and measurement uncertainty, with the resulting decision risk accepted for this limited claim; it does not assume zero uncertainty or make simple comparison suitable for every use. Instrument drift or changed measurement conditions that invalidate that assessment reopen the comparison.

Under those supplied conditions, the constructed observation is 20.8 litres per second at 154 kilopascals throughout that run, with the applicable equipment-specific condition checks also satisfied: 20.8 exceeds 20 and 154 exceeds 150 under the stated rule. The 45-minute test allowance in [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) includes this run and its controlled transitions. A flow observation on one run and a pressure observation on another would still leave open whether both were high enough together.

Those observations establish the immediate-duty result. A winter-peak claim would need a relation covering that load or further evidence there. An as-new lifetime and elimination of the recurrence mechanism each need different engineering grounds. The operator receives that scope explicitly.

Suppose a different order requires each of two outlets to receive at least 9 litres per second throughout the run. For this decision, suppose separate evidence establishes a lower bound of 20.8 litres per second on actual total delivery throughout the run. All delivered flow goes to the two outlets, and a total of exactly 20.8 is possible. Without further restrictions, a split of 10.4 and 10.4 would meet the requirement, while 12.8 and 8.0 would fail it. If the installed arrangement also limits each outlet to 11.5 throughout the run, the other receives at least 20.8 − 11.5 = 9.3. Then both meet the requirement. Without that upper bound, use other applicable delivery evidence or identify the open question. The original pump-duty assessment used its own acceptance rule. Return to the [balance in §4](https://fpf.tools/MNT.10:4) if any flow can go elsewhere.

If the loaded test instead reaches only 18 litres per second, the performed bearing replacement can still be correctly recorded while the required functioning claim fails. The team returns to diagnosis or the relevant engineering question. The 18-litre-per-second result remains below the required 20 even if the test is marked complete.

### MNT.10:6 - Bias-Annotation

The effort already spent on repair creates pressure to interpret a marginal test as success. A familiar easy-to-measure property can also displace the required operating contribution. State the acceptance basis before reading the outcome where that prevents retrospective adjustment.

### MNT.10:7 - Conformance Checklist

Does the evidence concern the actual resulting configuration and required use? Can the selected checks expose the intervention's relevant failure or introduced fault? Are measurement and test conditions suitable for the claim? How do the observations support the required combination of duties? Establish joint delivery, a handover, or coverage of the operating cases according to the service requested. Can the answer be established by the existing evidence or a sufficient bound, and has a separately required test been performed? Are required specialist or independent returns present where applicable?

A supported current-use answer closes this question. It does not claim long-term reliability or authorize resumed use by itself.

### MNT.10:8 - Common Anti-Patterns and How to Avoid Them

“Part replaced” is used as evidence of service. Establish the functioning the recipient needs with applicable evidence. Perform a required test. If functioning remains uncertain, what loss of service could escape the checks already made? Look for a record, a bound or a permitted test that distinguishes adequate from inadequate performance under the conditions of use (§4). “It ran unloaded” becomes permission for full-duty operation. Limit the finding to the duty covered or show why it extends to full load. Check permission to resume use separately (MNT.11).

Every historical test is repeated after a small change. Reopen the affected claims, while preserving any concrete requirement for the current verification.

### MNT.10:9 - Consequences

The operator receives an applicable functioning result and can distinguish it from completed maintenance work. Some repairs return for further action; some systems support only a narrower use. Verification effort is concentrated on claims and consequences rather than repeated by checklist inertia.

### MNT.10:10 - Architectural Rationale

The Method is separate from both intervention and release because their outcomes can differ. A task can be performed correctly without restoring the required contribution, and functioning can be established while control or permission remains unresolved.

Claim-specific checking permits adequate prior evidence to remain useful. It also makes a configuration or load change visible as a reason to reopen the affected conclusion.

### MNT.10:11 - SoTA-Echoing

The practice question is what evidence warrants a restored-functioning claim after maintenance. This pattern adapts [FPF B.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b3---is-this-claim-supported-for-this-use--trust-and-assurance-calculus)'s use-specific assurance and [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr)'s measurement discipline to intervention-induced failure and operating-envelope checks. Against task-sign-off or indiscriminate retesting, the Method selects checks for the functioning claims and reuses adequate evidence for unaffected claims. The PS17 comparison under load illustrates this reasoning. State the immediate use the result supports and keep any lifetime claim open until it has evidence. The applicable equipment procedures supply the acceptance criteria. Reopen when configuration, required duty, consequence or the earlier evidence's applicability changes.

### MNT.10:12 - Relations

[MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary) supplies the required functioning and [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention) the performed intervention and resulting state. [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) governs test protection; [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) includes its time. [MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) consumes the supported functioning claim for hand-back. [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) retains the useful evidence and [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) addresses later recurrence learning. [FPF B.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b3---is-this-claim-supported-for-this-use--trust-and-assurance-calculus), [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) and [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) support assurance, evidence and measurement.

### MNT.10:End

## MNT.11 - Hand Back and Authorize Resumed Use after Maintenance, with Certification Where Required

> **Type:** Method
> **Status:** Stable

### MNT.11:1 - Problem frame

Use this method to plan the return to operation, establish whether control has passed, or conduct the hand-back. At the end of maintenance, restrictions, a changed configuration or the release authority can affect which use is permitted.

For a proposed return, identify the configuration, evidence, authority and events needed for the intended use. To conduct the hand-back, reconcile the evidence with the actual state, obtain any required certification and carry out any required transfer of control. Establish who can operate the equipment and which use, if any, is now permitted. The answer may be unrestricted use, use within stated limits or a condition that still prevents the intended use. For a past hand-back, ask whether you need to establish who held control, what use was permitted or both. A recommendation can be complete before hand-back.

### MNT.11:2 - Problem

Task completion, functioning evidence, a certificate and permission to operate can support different claims. Treating them as one “released” status can leave the operator unaware of an outstanding limitation or can imply authority that the signer does not hold.

Hand-back can also fail physically: the expected configuration, controls, access arrangements or temporary restrictions may not match what is actually returned.

### MNT.11:3 - Forces

Operation needs a clear timely return, while relevant assurance and protection cannot be inferred from urgency. A restricted use can preserve service but imposes conditions that the receiving operation must be able to maintain. Excessive generic sign-offs add delay; missing an applicable release condition can invalidate the intended use.

### MNT.11:4 - Solution

Identify the intended duty, who will control the equipment, who can authorize the duty and who may perform it. These responsibilities may be separate. From the operating rules, permits and hand-back agreement, find out what makes each change of control and each permission effective. For a proposed return, establish which conditions are already met and what would still have to happen. To establish who held control at a past time, use direct evidence or start with the last known holder and trace the transfers that took effect by then. Check whether every effective transfer would appear in the evidence available. If one could be missing, keep the possible holders open unless other evidence settles the question. For past permission, check what the terms then in force allowed that operator to do with that installation.

**What is being handed back?** Compare the installed state with the intervention and verification findings. Trace changes made for access and testing, including temporary connections, settings and protective measures. Use the applicable restoration procedure and check what has been restored, what remains in force for other work and what could still prevent the intended duty. If a necessary fact is missing, identify the observation or qualified assessment that could supply it. Obtain it before relying on that fact. If a change since testing could affect the result, establish what the evidence still covers ([MNT.10 §4](#mnt104---solution)).

Check the applicable equipment instructions, contracts and rules governing release. Obtain the certification or independent assessments they prescribe. Also consider the consequences of a mistaken release. Where those consequences call for independent evidence, establish which claim needs that support and obtain the corresponding assessment or certification. Identify the claim each document or finding supports and the authority of its issuer for that scope. If the governing agreement requires the certificate by a stated deadline, confirmed non-delivery can settle the decision to withhold release. Report separately what is known about functioning. If a finding on a particular duty is still due, establish it by the required time ([MNT.10 §4](#mnt104---solution)) or report what prevents completion. A certificate about a component or specified task does not automatically establish the whole System's readiness for every use.

**Is a restricted return possible?** For each unresolved defect or limitation, identify which duties it rules out, which it leaves supported and which remain uncertain. Use the engineering limits and verification results for the returned configuration. Find an operating range and period that meet all those conditions together and that the responsible authority permits. Check lower as well as upper operating limits. Evidence for one load need not cover a lower one. Check what service the operator can still provide and obtain a decision on any change to the commitment.

How will the operator keep the equipment within those limits? If protection is automatic, check that it will keep the equipment within limits under the conditions of use. Where people must act, identify who can detect an approaching limit, decide what to do and carry out each action. Check each participant’s authority. From the first warning they can use, allow time to recognize it, communicate, obtain any required approval and complete the response before the limit is breached. Can they do this throughout the proposed period, including at a change of shift? Agree when to reassess the equipment, what ends the restriction and how to respond if the arrangement fails or expires. If a necessary condition cannot be sustained, narrow the proposal, seek another arrangement or withhold that release.

**Who can make the next change?** Find out who has control now and whether control has to change hands. If it does, who may transfer it to whom? Agree what the receiving operator needs to know about the configuration, unfinished work and restrictions. Follow the prescribed order of release and transfer. Establish who will retain control if the transfer cannot be completed.

Check for outstanding permits or other parties still able to change the same equipment. Resolve conflicting instructions. Tell the party taking the equipment back what state it is in, which tests are still due and what limits apply to its use. Can that information reach each operator who needs it before they act? If the agreement calls for a transfer, carry it out and confirm that it took effect. Otherwise confirm who retains control. Trace the next permitted change through the instructions, controls and information actually available to the party in charge. From those instructions and the applicable grants, establish who may now make that change, even if control stays with the same party. Check each participant’s understanding against that authority. Use what they have already indicated for this hand-back and resolve any gaps with them. Obtain any confirmation the procedure requires. A notice sent to the team alone leaves their understanding open. Where one participant acts for both maintenance and operations, check their authority for each role. Which decision did they make in each capacity and what supported it?

**Which use is now permitted?** A standing rule can permit the duty directly when its conditions hold, including any requirement for a record. Other terms may require receipt of a certificate or a fresh decision by a named authority. Check that the permission covers the intended operator or team, the configuration, the duty and the period of use. For a service shared by several receivers, determine whether a single authorized representative can act for all or whether distinct decisions are required. Establish each event needed for the claim by the relevant deadline. To report that service actually resumed, obtain evidence of operation in the released state.

Record or communicate the permission as the applicable rules and agreements prescribe. Give recipients the detail they need for their part, such as who may resume which duty, on what equipment and for how long.

Reopen the hand-back result when its configuration, functioning, restrictions or authority basis changes. A completed maintenance recommendation remains usable within its earlier scope even if the proposed intervention's release is still unavailable.

### MNT.11:5 - Archetypal Grounding

In the extended PS17 case, the maintenance team’s [intervention record](#mnt9---perform-and-record-the-maintenance-intervention) identifies the bearing work and installed configuration C42. The [functioning evidence](#mnt10---verify-restored-functioning-after-maintenance) supports the immediate duty. A winter peak and long-term recurrence remain outside the observed conditions.

Under the PS17 hand-back arrangement the parties check that the operating settings have been restored after testing and no other work prevents the return. The receiving operator checks the returned C42 configuration against the test results and acknowledges taking control. For this installation that acknowledgement transfers control. The designated operating controller then authorizes the receiving operator to resume the immediate duty.

Suppose the transfer is complete but the person who must authorize the duty is unavailable. The operator holds control, the functioning evidence remains applicable and the team still lacks permission to resume that duty. While capacity remains reduced, the wait counts against the four-hour limit in [MNT.7 §5](#mnt75---archetypal-grounding). If instead an applicable rule permits the receiving operator to resume that duty on C42, check its conditions. Once they hold, no fresh grant is needed.

**Could the operator keep to the tested duty?** Suppose a higher demand could arrive without warning during the next shift. Permission for the present duty does not establish performance at that demand. If the operator has no authorized way to limit the load or transfer the demand in time, the present test alone gives no workable arrangement for that shift. If the equipment is qualified for the full shift at the present duty, a verified automatic limiter could keep the load in that range. The operator would still have to account for the service owed to users.

**What would a maintenance certificate establish?** For aircraft maintenance, the [Part-145 example in §11](#mnt1111---sota-echoing) shows why certifying the work leaves the separate question of the aircraft’s airworthiness open. For PS17 the hand-back agreement determines which confirmations are needed.

### MNT.11:6 - Bias-Annotation

“Released” is often a single software status even when several people and claims are involved. Recover its meaning for the receiving use. Operators can also accept an inconvenient restriction in the moment without having the means to maintain it through the next shift.

### MNT.11:7 - Conformance Checklist

Match the equipment and its current settings to the evidence of work and functioning available to the party in control. What duties does it support for that configuration (§4)? Are material unfinished work and restrictions resolved for the intended use? Do the required certificates or independent findings apply, and did their issuers have authority for that scope? Who controls the next state change? If a transfer was required, who had authority to transfer and accept control? What event, if any, made the transfer effective? If it failed, who retained control? Which permission, if any, covers those who will resume operation? For an assessment of a proposed return, what is already supported and which events would still have to occur?

For a restricted return, how will the operator keep the equipment within the supported and permitted limits until reassessment or withdrawal? Where people must act, do they have the authority and time to complete the response? State which duty is possible or what still prevents a return. This can settle an assessment of whether to resume use. Which obligations to provide findings or service remain?

### MNT.11:8 - Common Anti-Patterns and How to Avoid Them

A component certificate is read as whole-System permission. Find out what the certificate covers and whether the governing terms also permit the intended use. A successful test is treated as a physical hand-back while temporary controls remain in the test state. Check the operating settings against the restoration procedure and establish who now controls the equipment.

A recommendation is withheld until release paperwork exists. When the evidence and your authority suffice for advice, give it with its conditions. Establish permission for the intended use before resuming it.

### MNT.11:9 - Consequences

The hand-back identifies for the receiver what can be used, under which conditions and who controls the next action. A technically successful repair may still await permission; a supported restricted use may return earlier than an unrestricted one. The receiving team needs both the conditions for action and any findings it has been promised.

### MNT.11:10 - Architectural Rationale

During hand-back, establish what the evidence supports and who controls resumed operation. It remains separate from [MNT.10](#mnt10---verify-restored-functioning-after-maintenance) because “functioning supported” and “use permitted” can have different outcomes. Certification is a conditional contributor, not the universal definition of maintenance completion.

### MNT.11:11 - SoTA-Echoing

Under [EASA's September 2025 Part-145 guidance, GM1 145.A.50(a)](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-continuing-airworthiness?erules-id=ERULES-1963177438-272), the certificate of release to service covers the specified maintenance and its compliance with the applicable requirements and approved procedures. That certificate alone does not establish that the aircraft is airworthy. The [edition notice](https://www.easa.europa.eu/en/document-library/easy-access-rules/easy-access-rules-continuing-airworthiness) identifies requirements omitted from that revision. For aviation decisions consult the applicable current legal sources.

[HSE's guidance on permits to work, §24](https://www.hse.gov.uk/pubns/priced/hsg250.pdf#page=13) distinguishes confirmation of the work, verification of the returned state and acknowledgement by operations. Find out which actions the arrangement requires and what each establishes. Does acknowledgement itself transfer control, or does it confirm that control has already passed? One event may settle several questions if its scope and authority cover them. Where a restriction depends on operator response, apply [HSE’s alarm management principle](https://www.hse.gov.uk/humanfactors/topics/alarm-management.htm) of allowing enough time for the required action. Reassess the return when the intended use, state or basis for permission changes.

### MNT.11:12 - Relations

[MNT.9](#mnt9---perform-and-record-the-maintenance-intervention) supplies performed-work evidence and [MNT.10](#mnt10---verify-restored-functioning-after-maintenance) qualified functioning. [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) supplies the protection and restoration conditions that remain applicable; [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) preserves configuration continuity. [MNT.1](#mnt1---identify-the-maintained-system-use-and-permission-boundary) identifies the operating control boundary. [FPF A.2.8.PER](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a28per---granted-permission-exercise-and-non-prohibition) governs permission and [FPF B.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b3---is-this-claim-supported-for-this-use--trust-and-assurance-calculus) supports claim-specific assurance.

### MNT.11:End

# Part D - Information, Programme, Methods, Simultaneous Work, and Culture

## MNT.12 - Maintain Maintenance Information and Configuration Continuity

> **Type:** Method
> **Status:** Stable

### MNT.12:1 - Problem frame

Use this pattern when you need to connect service history to the correct unit, installed part, configuration or applicable description. The work log says a bearing was replaced, the stock system says it was returned and the condition trend still carries the previous unit's identifier.

Connect events and exposure to the equipment in place at the time. When an investigation starts after the work, ask which histories could still explain what was recorded. Use [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) to identify the configuration and which descriptions applied at the time. When a small reconciliation answers the question, you can use it without rebuilding the information system or surveying the plant.

For practice with entry dates, replacement events and component intervals, use [the first-use task](#mnt1241---first-use-with-a-replacement-history).

### MNT.12:2 - Problem

The same part number can identify a design used by many physical units. A new document edition can exist while the installed machine remains unchanged. A planned replacement can appear in a system before the work occurs. Treating those entries as one current configuration can attach evidence to the wrong subject.

History can also lose the difference between failure, inspection, preventive removal and restoration. A later policy comparison then counts unlike events or assigns exposure to a component after it was removed.

### MNT.12:3 - Forces

More detail supports future analysis but burdens those recording work under time pressure. A unified schema can aid retrieval while concealing meaningful local distinctions. Preserving provenance helps resolve disagreement, but retaining obsolete duplicated “current” records creates another disagreement. Keep one usable account for the question at hand and retain its supporting sources where needed.

### MNT.12:4 - Solution

What does the recipient need to establish from the history, and which records, if any, must you correct? A spare-applicability question needs different history from a recurrence study or a hand-back. Select the unit, constituent histories or population and the times relevant to each result. Where several installation histories remain possible, use what all of them establish. Try the alternative identities or event times still consistent with the evidence. If they change the answer, identify the distinction still needed. Check separately the precision specified for the finding or record by applicable rules, procedures or the terms of the job.

Recover the configuration basis under SYSE.13. Distinguish actual, intended and unknown installed state; part or variant descriptions; document editions; and the conditions under which a description applies. A date or shared label cannot establish those correspondences by itself.

**Which component was installed?** Use the installation and removal evidence for the position concerned, including the unit in place at the start of the period. Place each observation and intervention at the time it occurred. Distinguish the time of the event, the time someone detected it and the time of entry. Preserve the sources for material changes of condition, inspections, interventions and restoration. Establish what was in place before and after each change, including intervals with the position empty. When events have the same recorded time, check their actual order if it affects attribution. A stopped meter can show the same reading before removal and after installation. For a test run, establish the configuration over the required interval. Split the interval at any change that affects the claim.

**How much exposure belongs to it?** Choose the measure relevant to the failure mechanism or service question. For running hours, establish when the component in that position was actually running. Before using an equipment meter, check what makes it count. If it includes periods when the component stood idle or misses some of its operation, use other operating evidence to correct or bound the hours. Intersect the relevant operating intervals with that individual’s installed intervals and the period under study. Split them where a material load or operating condition changes. Sum the durations within the conditions being compared. For failures on demand, assign the relevant demands to the unit called on. For deterioration during disuse, include the relevant time and conditions in standby or storage. Follow an individual across positions and through earlier service when its accumulated exposure matters. A change of position alone does not reset its age. A different unit installed in its place does not inherit that age.

For uncertain times, use [SYSE.13 §§4.4–4.4.1](https://fpf.tools/SYSE.13:4.4). Keep the same possible event times for all components and observations in each history. An increase in time assigned to one unit may reduce the time available to another. Use a total or bound shared by the possible histories when it settles the question. If the answers differ, identify what evidence of the event or its timing could distinguish them. You may only need to establish which event came first.

**What can a later investigation still establish?** Could the surviving evidence fit histories that answer the question differently? If so, compare what the crew could have seen and done in each. If you rely on their choice of work or the order in which they did it, work out which rules, choices and departures could still account for that work. If all imply the same finding, you may already have it. Establish which rule they used when that is itself in question or the inference depends on it ([MNT.3 §4.1](#mnt341---how-far-should-the-diagnosis-go)). If the crew took an action only when a particular fault was detected, that action can reveal what they detected. The same action taken regardless of the finding tells you less. Which observations, retained items or records could separate the histories? Check which unit the evidence concerns, the order of events and what else could have changed between observations. Evidence can survive even when nobody planned the investigation.

Exclude only histories inconsistent with the evidence. If none remain, check the apparent conflict in the records and the assumptions used to interpret them. Report what cannot be reconciled. If at least one history fits and all that fit give the same answer, report it. If the histories give different answers, report what they do establish, what remains unknown and which decisions, if any, depend on it. A new inspection can settle a present condition without recovering a past one ([MNT.9 §4](#mnt94---solution)).

An instruction to check a condition can help you locate a record. It does not tell you what anyone observed. The [recorder investigation in §5.3](#mnt1253---what-the-reset-log-can-tell-us) shows when the order of work can supply the missing evidence.

Resolve contradictions according to their consequence. A stock return may refer to unused material while the intervention record identifies the installed part. Resolve each identifier under the assignment or local rule in force at the time of the event. Compare what the two records say about the identified items and events before treating the records as inconsistent. If they conflict, check whether an existing observation or a report from someone who can account for the event settles the question.

**Is it worth finding out more?** First establish what the order and applicable rules require. If a required finding is still missing, obtain the evidence needed or report what prevents completion. For an optional inquiry, compare the value of the distinction you could actually establish with the cost of recovering and interpreting the evidence. If the question remains open, say what is still uncertain. Use only what the evidence supports.

Start with the identifiers or dates available to the intended user. Follow the records they can access and the meanings the codes had when entered. Check whether every history those records permit supports the result you are passing on. Use the existing work log, engineering system or maintenance database when it can carry the necessary relations. Avoid copying one mutable current-state claim across several manually edited files. A source history can remain historical while one current account describes the relevant installed state.

Keep corrections distinguishable from new physical events. Correcting a mistaken serial number changes the account; replacing the component changes the machine. A Method or software change can also alter the meaning of a code without changing earlier events. Preserve the interpretation needed for comparison instead of silently recoding the past as if the categories were always identical.

**Can the histories be compared?** For a comparison across a fleet or across periods on one machine, choose the event definition and, where needed, the exposure measure that answer the question. Recover what each local code meant when it was used. Use the observations to determine which events meet that definition. If a unit was removed, check the reason when it affects classification. A failure repaired in place can also qualify. Match reports to occurrences by the affected unit, sequence of events and any intervening restoration. Several orders can concern one failure and one order can cover several. Count the qualifying occurrences. Check which events could have gone undetected and why observation ended. Separate unlike histories when pooling would change the answer.

For an observed failure rate, include the exposure of units under observation even when they had no failures. Under each plausible interpretation, keep each count with the corresponding duty and exposure ([MNT.3 §4.2](#mnt342---how-much-evidence-does-this-use-need)). Divide the count by the exposure in that case, which must be positive. Give an exact observed rate if the evidence admits at least one case and every case gives the same rate. A bound or a stable ordering may settle a narrower question.

Give the answer with its sources, limits and any uncertainty that matters to its use. If this meets the request and no other work is due, stop. For a required correction, use the evidence for the event to establish what the entry should say. Where the evidence suffices, make or arrange the correction under the applicable procedure and verify it in the records users rely on. Identify any correction that still lacks grounds. Consider further data repair where its use warrants the work. Follow the applicable retention and access requirements.

#### MNT.12:4.1 - First use with a replacement history

Use this practice when you can read maintenance records but still need to distinguish an entry date, an actual replacement and the interval belonging to each component. Start with the [event and exposure task in §5.1](#mnt1251---event-and-exposure-task). Keep your own answer and grounds before consulting the discussion. For each observation, which part was installed? How long did each part run? State which record or observation supports each answer.

Returning from SYSE.13? Use the same [task](#mnt1251---event-and-exposure-task) and compare your intervals, event times and any unresolved attribution with the [worked calculation in §5.2](#mnt1252---worked-calculation-and-variations). Change one premise at a time. Keep every part of your answer whose grounds still hold.

### MNT.12:5 - Archetypal Grounding

#### MNT.12:5.1 - Event and exposure task

For this exercise use exact readings of the PS17 pump train’s running-hours meter. The bearing in the operating position runs whenever the train runs. The meter stops during replacement. Elapsed calendar time would include the shutdown. The duty is the same throughout the recorded hours of operation.

**Make a first attempt.** In `[6,12)`, configuration C41 contains bearing R551 until its replacement at 8. C42 contains R607 from 8 onward. The replacement account was entered at 10. There is a condition observation at 7 and a single reading from a functioning test at 9. The test record identifies PS17 but gives no independent evidence of the bearing's serial number. Allocate the exposure in this window and use the installation history to identify the configuration for each observation. State the grounds for each attribution.

After your attempt, choose an available edition containing [Use a record for one configuration-dependent claim (SYSE.13:4.4)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse1344---use-a-record-for-one-configuration-dependent-claim), including its uncertain-time explanation, and keep that copy available for the exercise. Read §§4.4–4.4.1 with your attempted answer in view. Return to [§4.1](#mnt1241---first-use-with-a-replacement-history) with the intervals and event times you can establish and any attribution still in doubt. You need another part of [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) only if another configuration question requires it.

#### MNT.12:5.2 - Worked calculation and variations

**Compare your reasoning.** R551 accumulates `8−6=2` running hours and R607 accumulates `12−8=4`, totaling 6. The observation at 7 concerns C41 and the test reading at 9 concerns C42. Entry at 10 does not move the replacement from 8 to 10. Preserve R551's earlier history. R607 does not inherit its predecessor's exposure.

Revise the part of your answer whose grounds differ. Try each changed premise below before reading its discussion.

**Corrected event account.** Reconciliation of the original evidence establishes that replacement occurred at 10. The former boundary at 8 was an error in the account. Its supported correction was entered at 11. What changes?

**Discussion.** R551 now has 4 running hours and R607 has 2, still totaling 6. The test reading at 9 preceded replacement and concerns R551 in C41. The reconciled evidence supports moving the boundary. A later entry date alone would not. The correction records no second replacement. It neither verifies C42 ([MNT.10](#mnt10---verify-restored-functioning-after-maintenance)) nor authorizes its use ([MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required)).

**Uncertain event time.** For a separate variation, replace the exact replacement time with evidence of one transition `τ∈[8,10]` in the same `[6,12)` operating window. Suppose the test procedure and its execution record establish that if replacement and the test reading share a meter value, the reading follows installation. There are no other changes or gaps in the running hours. How much exposure can you attribute to each bearing? Which bearing does the test reading concern?

**Discussion.** R551 has `τ−6` running hours and R607 has `12−τ`. Each lies between 2 and 4. Each extra hour for R551 leaves one less for R607. The possible splits include `(2,4)` at `τ=8`, `(3,3)` at `τ=9` and `(4,2)` at `τ=10`. The total remains 6 for every admissible time. Adding the two minima or the two maxima would combine different histories. The observation at 7 still concerns C41. The test reading concerns R607 if `τ ≤ 9` and R551 if `τ > 9`. Both remain possible. At `τ=9` the evidence of event order assigns the reading to R607. Now suppose we know `τ=9` but lack that evidence. The meter could also show 9 just before removal. The split is still `(3,3)` even though we cannot tell which bearing the reading concerns. If the meter log rounded times, use the range each entry could represent before repeating the calculation.

Return the result at the scope the receiving question needs. For the total, report six running hours. A question about one component’s running time or restored functioning may require the actual boundary or separate evidence about the new component. Look first for a record identifying the bearing during that test or an account by someone who saw the installation and the reading in order. Even the order alone can settle attribution without an exact replacement time. Seek the evidence if required, or if the expected benefit warrants the effort. You may leave an optional inquiry there if its cost outweighs its value. If the attribution remains open, give the supported bounds and leave the reading unassigned. Preserve unaffected history.

For practice on another history, start with a question from your work and select a relevant event record. If none is available, have a colleague provide a permitted case without the worked answer. Identify a premise that could change your answer and try changing it. If you need help after that attempt, vary the replacement time or what the meter recorded. Use the explanations to correct your reading. The exercise supplies the time window, configuration history and attribution question. Match your intervals to the installation events and your readings to the order of events. The total hours alone cannot show which bearing was in place. To assess your own choice of boundaries or evidence, use work in which you made that choice before receiving the answer. An earlier comparable record can suffice when it shows what you decided and what help you had. If that evidence is missing, try a suitable record with the assistance allowed for the task, leaving the choice under assessment to you. To credit the practice with a gain, compare what you could do before and can do now under relevant conditions. Establish what the practice contributed and obtain competent feedback where its contribution remains uncertain.

**Which installation did the crew test?** Return to the completed intervention in [APP-MNT-01](#mntapplication1---app-mnt-01--ps17-advice-selected-intervention-and-return-to-use). The pre-intervention configuration C41 contains bearing R551. The crew removes R551 and installs compatible bearing R607. C42 identifies the resulting installed configuration under the same approved design basis.

The work record describes those events. The condition account before the intervention concerns C41; the functioning test after it concerns C42. The change of record alone would not have established that installation. Retain the failure history of R551. During the outage neither bearing accumulates running hours while the train is stopped. If the comparison includes the test run, count that run for R607.

Suppose the stock system also lists R607 as returned. Does the entry refer to this individual? Establish what physical movement took place and when. If R607 went back to stores before the test, check whether anyone installed it between that return and the test. A spare returned unused could have been issued again and fitted for the first time. A confirmed return followed by no installation before the test rules out attributing the test to R607. If the accounts conflict, what evidence would identify the bearing in place during the test? Use §4 to decide whether to pursue it. Leave the attribution open while it lacks support.

A return to stores after the test can leave the attribution intact. If the installation changed before hand-back, check which findings still apply to the equipment being returned to service ([MNT.10 §4](#mnt104---solution), [MNT.11 §4](#mnt114---solution)).

#### MNT.12:5.3 - What the reset log can tell us

In the [recorder case in MNT.3 §5](#mnt35---archetypal-grounding), both modules were reset and the recorder passed. Did both originally have a fault? If the crew reset only faulty modules and we know they followed that rule, both did.

If both resets were compulsory, find out how the crew chose their order. Suppose the crew used MNT.3’s rule only to choose the first module, resetting the input module first exactly when its indication showed a fault. With reliable indications, storage first identifies a storage fault alone. Input first establishes an input fault. In that input-first branch, a functional test between resets settles the storage question. A pass means input alone was faulty. A failure means both were faulty.

If the crew could start with either module regardless of the indications, a failed test between resets still identifies a fault in the module reset second. Without the order we cannot name it from that failure alone. For the first module, look for a retained reading or an account by someone who inspected its indication before reset. A reading taken after the reset concerns a state the crew may already have changed. Use §4 to decide whether to seek it.

#### MNT.12:5.4 - Classifying removals

In one branch of the [fleet comparison](#mntapplication2---app-mnt-02--a-fleet-comparison-that-reverses-when-exposure-is-counted), the inspection findings and reasons for removal establish that two units were removed preventively while still meeting the required duty. Correcting their classification reduces the count of failures from six to four. It creates no new event. Operating records independently establish the same 56,000 hours under observation in both accounts. If the corrected histories also changed which intervals were under observation, the team would have to recompute exposure with the count.

### MNT.12:6 - Bias-Annotation

A central database may seem more authoritative than an inconvenient local observation. Conversely, a practitioner's recollection can override a traceable record without adequate evidence. Use the claim's subject and evidential support, not the prestige of its storage location.

### MNT.12:7 - Conformance Checklist

Use the records available to the recipient. Could a different unit or configuration fit them at the time of the event and change the answer (§4)? Are intended, observed and unknown states distinguishable? Are part individuals, descriptions and editions kept separate where they affect applicability? When recorded times coincide, what establishes the order needed for attribution? Which configuration did each part of a test run cover? Which operating periods or demands belong to each unit? For each comparison, does the event definition answer the question? Are events counted on the same basis? If a rate or proportion is needed, does the denominator measure the relevant exposure or opportunities? Do the count and denominator cover the same units, conditions and observation periods?

When a question arises later, which surviving evidence distinguishes the histories that would change the answer? Judge completeness against the receiving use. State the uncertainty that matters to that use, even when a current-status field conceals it. Which checks are required, and what could an optional inquiry settle at what cost? A later question may need more information.

### MNT.12:8 - Common Anti-Patterns and How to Avoid Them

The equipment tag is treated as a lifetime identifier for every replaceable component. Identify the component involved in the event. When the claim depends on exposure, trace that component’s installed intervals and the exposure it actually accumulated. A planned configuration is marked current before installation. Establish the actual state separately.

Every record discrepancy triggers a new digital-twin project. Start with the discrepancy that matters to the question. Complete any corrections due and consider a wider change to the information system separately.

### MNT.12:9 - Consequences

Condition, policy and hand-back decisions can refer to the same actual maintenance history without confusing records with the machine. Some data remains qualified or incomplete. The cost of maintaining useful correspondence is concentrated on the distinctions that affect use.

### MNT.12:10 - Architectural Rationale

General configuration identity belongs in SYSE.13. Maintenance adds event meaning, exposure intervals and continuity across service replacements. Fleet learning needs those distinctions to interpret work-order counts.

### MNT.12:11 - SoTA-Echoing

Which maintenance history does the recipient need? [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) relates observations to installed configurations and applicable descriptions. [GFMAM §6.8](https://www.gfmam.org/sites/default/files/2021-02/GFMAM%20Maintenance%20Framework%20-%202nd%20Edition%20Final.pdf#page=32) identifies maintenance and operating data needed for decisions. [ISO 14224:2016](https://www.iso.org/standard/64076.html) distinguishes equipment, failure and maintenance data in the petroleum, petrochemical and natural gas industries. Use that distinction when several records describe one occurrence. The exposure measure here depends on the question about failure or use. Trace only the intervals and event definitions that could affect the answer or are expressly required. If the question or the installed configuration changes, check which attributions still hold. Recalculate affected comparisons when the event definition, exposure measure or intervals change.

### MNT.12:12 - Relations

[SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) supplies configuration identity and effectivity. [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) and [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance) consume failure and condition history; [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) uses applicability; [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention)–[MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) supply intervention, functioning and hand-back facts. [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) uses comparable population history. [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) supports evidential qualification.

### MNT.12:End

## MNT.13 - Coordinate the Maintenance Programme and Fleet Learning

> **Type:** Method
> **Status:** Stable

### MNT.13:1 - Problem frame

Use this pattern when maintenance decisions span a population of equipment and repeated work: which policies to retain, where support is inadequate and what can be learned from the accumulated history. A fleet report shows fewer failures in one group, but its operating exposure and maintenance conditions differ.

Return a qualified programme or fleet-learning decision. The result can be to retain an adequate programme, correct one misleading comparison or change a supported policy or resource arrangement. A fleet maintenance programme remains a maintenance question. An asset-management question can concern just one pump: compare continued use, renewal, replacement, repurposing or withdrawal by the desired value, costs, risks and service alternatives over the relevant horizon. Maintenance consequences inform that choice without settling it. Portfolio acquisition and disposal are further asset-management uses, not the scale boundary between the fields.

### MNT.13:2 - Problem

Local repairs can repeatedly succeed while the programme leaves the same failure, delay or support deficiency untouched. Conversely, crude fleet comparisons can trigger a large policy change on weak evidence.

A programme is the arrangement of maintenance policies, support and work for an identified population. Its document describes that arrangement. Writing a new programme document does not establish that it was enacted or improved equipment performance.

### MNT.13:3 - Forces

Common policies and resources can improve continuity, but equipment, duty and consequences vary. Pooling data increases apparent sample size while possibly mixing unlike events. Fleet-wide improvement can consume access and specialist capacity needed for current service. Compare gains and burdens for operation, maintenance staff and affected service users.

### MNT.13:4 - Solution

Bound the population, service question and horizon. Identify the programme decision at stake: retain a policy, change a task, improve spare readiness, resolve a backlog or compare performance. An equipment-family name alone does not establish that units have comparable duty or failure behaviour.

Work out what the programme would have to achieve for the recipient. Counting failures, counting different machines affected, meeting a rate for the fleet and keeping service available in every district can lead to different decisions from the same history. Several failures on one machine contribute several events but only one affected machine. If each event concerns one machine, the number of affected machines cannot exceed the event count. Apply this bound to actual failures only if that count covers them all. A delivery record covering the required service and interval can establish continuity directly. Where the conclusion depends on redundancy, identify which machines served the receiver, what could cover their losses and whether their outages overlapped. To establish overlap itself, use evidence of the machines’ states or an established relation that lets you infer them from delivery.

If a disputed classification affects both failures and hours in service, use the paired counts and exposures of MNT.3. Compare the resulting decisions before trying to resolve every event.

Recover the event and exposure basis under [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) and MNT.12. Distinguish failures, inspections, preventive removals and incomplete observation. Compare units at compatible configuration, operating conditions and consequence where those differences can change the answer. Retain a stratified account when aggregation would conceal the difference.

Relate the observations to possible programme causes and actions. Repeated waiting for an applicable spare can justify a support decision without proving that the preventive policy is ineffective. A changed reporting rule can increase counted failures without worsening the machine. Before attributing a difference to policy, check how units entered each group and why their observation ended. Compare operating conditions, failures and reporting on a common basis. Try explaining the difference by a change in which machines were assigned to each policy, or in how failures came to light. If equipment condition could have influenced selection, compare assignments with evidence of condition before the choice. To check for a reporting change, trace how the same event would be counted under each rule. If reports could omit or misclassify events, compare them with independent evidence where available. For equipment failures, use service interruptions as evidence only to the extent that the operating configuration connects the two (MNT.3 §4). If these accounts still fit, limit the causal claim accordingly.

To propose a change, start with the effect sought. For a delay or loss, look for the first contribution the job needed but did not get in time. Even with timely support, a task can add risk or cost. Compare the effects of keeping it, changing its scope or timing, or omitting it where permitted (MNT.2 §4). For a forthcoming job, compare what the programme can supply by each step with what that step needs. At a gap, try providing the missing contribution earlier, sharing it or changing the task that needs it. Check that the same arrangement can serve the other jobs it would affect. Compare credible programme alternatives. Retain a sound existing arrangement, change one policy family, improve support, alter coordination or return a design question as appropriate. Include the total obtaining and continuing burden of the change, its effect on service and any protected trade-offs. A local cost reduction that increases shared downtime is not an unqualified programme gain.

When a deliberate improvement is selected, use [FPF E.23](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e23---quality-improvement-loop-method)'s loop at this subject: name the programme arrangement and the maintenance contribution sought, choose the evaluation that will judge it, perform the selected change only when authorized, and compare the changed arrangement through the same relevant measures. Selection, implementation and observed effect remain different facts.

Establish what the programme requires you to check and report, and by when. For optional inquiry, ask which differences in failures, exposure or service the available records or observations could reveal. Would their effect on the fleet assessment, its grounds or the proposed change to the programme justify the design, access, measurement, interpretation and displaced work? If current evidence supports retaining the policy or fixing a known support deficiency, return that answer now. Sparse or incomparable data withholds the stronger causal claim, not every programme decision.

Return the decision with the population and evidence limits that affect its use. Identify the recurrence, changed duty, support failure or new professional result that would reopen it. A long-term learning question can remain open while today's programme answer is complete.

### MNT.13:5 - Archetypal Grounding

In APP-MNT-02 twenty pumps have four failures, fewer than the other group’s six. Once we allow for exposure the rate is higher. [MNT.3 §5](#mnt35---archetypal-grounding) derives that reversal and checks whether disputed events could change it.

If the decision instead concerns the number of machines affected, ask which events belong to the same unit. Suppose the records cover the operating exposure of all twenty units, capture every failure in that exposure and count one failure of one unit as one event. Since each failure involves one unit, four failures can affect at most four units. With complete reporting, at least sixteen units therefore had no failures during their observed exposure. The exact number can remain open. If reporting was incomplete, at least sixteen units had no recorded failure. To judge continuity of the service supplied by those pumps, use the demand, delivery or redundancy evidence appropriate to that service.

Neither result establishes a causal policy effect. The engineer recovers duty, component histories, event definitions and the reasons units entered each group. The answer to “Do these counts justify replacing the fleet policy?” is no on this basis. In the retention branch of this constructed case, the policy's existing failure-and-response basis remains adequate for the stated duties; the counts do not establish that adequacy. Retaining the policy on that existing basis can be the completed decision while the support deficiency below is corrected. If that basis no longer holds, return the unsupported policy choice without waiting for these data to prove a rival policy.

The same current records identify an applicable spare unavailable for a known upcoming task. Correcting that support deficiency can be selected on its own evidence; the engineer does not wait for a new causal fleet study to address it.

If a different question warrants a policy comparison, its achievable design must account for the small event count, available population and operating constraints. It may support only a narrower conclusion. The first return remains valid without commissioning that further inquiry.

### MNT.13:6 - Bias-Annotation

Fleet averages can hide the units with the greatest exposure or service consequences. Improved reporting can appear as worse reliability. Programmes also tend to count scheduled labour while omitting operator work, waiting and corrective disruption. Preserve those differences where the decision depends on them.

### MNT.13:7 - Conformance Checklist

Are the population and the programme decision clear? Do event meanings, exposure and observation conditions support the comparison? Are causal and descriptive claims distinguished? For a proposal, do the grounds support the expected contribution and account for work or exposure moved to another team? For a claim covering all districts or a guaranteed service level, do the evidence and combination rule cover the districts, demands and periods the commitment names? If implementation or improvement is claimed, is that claim supported separately from the proposal?

An adequate retained programme or qualified fleet account is a completed answer. Further optional inquiry needs its own attainable contribution and burden justification.

### MNT.13:8 - Common Anti-Patterns and How to Avoid Them

Fewer reported failures can answer a question about the number reported. To compare event rates, establish comparable events and exposure. To choose a policy, connect the difference to what that policy can change. A dashboard target is improved by recoding failures rather than changing functioning. Preserve event meaning and compare the actual programme contribution.

Every incomplete causal explanation becomes a research programme. Preserve evidence at risk of loss for checks and reports still due. Give the supported finding or maintenance decision without waiting for a complete explanation. Before requesting optional data, identify which uncertainty about failures or service they could resolve and who needs the answer.

### MNT.13:9 - Consequences

Repeated work can change the programme when the evidence warrants it. Keeping a policy that still serves the fleet avoids needless changes to work and support. Some comparisons remain descriptive or population-limited. Learning effort is directed toward maintenance decisions rather than data accumulation for its own sake.

### MNT.13:10 - Architectural Rationale

Programme coordination joins policies, support and population evidence because changes in one can explain apparent changes in another. It is broader than [MNT.2](#mnt2---select-and-reopen-the-maintenance-policy)'s task policy and [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response)'s present intervention, but does not subsume the asset-value choice for one asset, an asset System or a portfolio. The question and justified result distinguish the contributions; the number of assets does not.

[FPF E.23](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e23---quality-improvement-loop-method) supplies the reusable improvement organization. This pattern supplies the maintenance population, event meaning, response alternatives and operating consequences that make the loop useful here.

### MNT.13:11 - SoTA-Echoing

The question is how fleet evidence should change a maintenance programme. This pattern adapts GFMAM's programme-management breadth and the consequence-oriented evaluation concern in the 2025 NIST review, with [FPF E.23](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e23---quality-improvement-loop-method) supplying conditional improvement. Against raw-count ranking or automatic technology expansion, the Method uses the qualified population comparison and separate support-deficiency decision. It accepts narrower conclusions when comparison is weak, preserving a useful current answer. Neither source proves that a particular policy will win in this fleet. Reopen with changed exposure, failure meaning, operating consequences or applicable evaluation evidence. See [GFMAM](https://www.gfmam.org/sites/default/files/2021-02/GFMAM%20Maintenance%20Framework%20-%202nd%20Edition%20Final.pdf) and [NIST's evaluation review](https://www.nist.gov/publications/comprehensive-evaluations-condition-monitoring-based-technologies-industrial).

### MNT.13:12 - Relations

[MNT.2](#mnt2---select-and-reopen-the-maintenance-policy) supplies policies, [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) support and [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) usable history. [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) qualifies failure claims; [MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change) compares Method changes and [MNT.16](#mnt16---deliberately-continue-and-change-maintenance-culture) addresses actual continuation in the practice. [FPF E.23](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e23---quality-improvement-loop-method) supplies improvement, [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) measurement and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) conditional inquiry. Engineering Asset Management receives the specific investment or retirement question when maintenance cannot settle it.

### MNT.13:End

## MNT.14 - Compare Maintenance Methods for Retention or Change

> **Type:** Method
> **Status:** Stable

### MNT.14:1 - Problem frame

Use this pattern when an established way of doing maintenance may no longer be the best answer for the current failure, equipment or operating setting. A new predictive tool is proposed, or a once-useful inspection produces little actionable information.

Decide whether to keep, revise, replace or retire the current Method, or to use different Methods in different conditions. Explain what warrants that choice. A Method is the reusable way of obtaining a maintenance result. Software and manuals can support or describe it. For a discretionary trial, establish what it could settle and whether that is worth its cost. A separately commissioned trial carries its own obligation.

### MNT.14:2 - Problem

A Method can appear superior because it was evaluated on easier equipment, a different consequence or a narrower burden. Changing the tool can be advertised as changing the Method even when the practitioner does the same work. Conversely, a small change in interpretation or response can materially change the Method while leaving the software unchanged.

A useful comparison needs the same receiving maintenance question, supported alternatives and a truthful account of what changes in practice.

### MNT.14:3 - Forces

New Methods can improve detection or response while adding training, integration, false alarms and dependence on a supplier. Keeping a familiar Method reduces transition cost but can retain an ineffective task. A controlled trial can reduce uncertainty, but a small fleet or restricted access may make its promised answer unattainable.

### MNT.14:4 - Solution

State the maintenance result and conditions for the comparison. Recover the failure mechanism, consequence, condition information, support, access and operating needs that can change the answer. Where, if anywhere, does the current practice fall short? Follow the affected function through the failure, its discovery, the action taken and the resulting condition. Would the failure remain undetected, the response arrive too late or the repair leave the mechanism in place? A support shortage can defeat an otherwise effective task.

Use [MNT.2 §4](#mnt24---solution) to find alternatives that fit the failure behaviour. These can include looking for a hidden failure, acting at an age or condition threshold, or accepting failure with a supported recovery. Include keeping the current Method with different support when that could suffice. Compare the consequences of dropping a task where that is an option. If no permissible task controls the consequence, identify the change to the equipment or its use that calls for an engineering or operating decision.

Describe what would change in practice. Is the candidate a different task, a changed trigger, another diagnostic interpretation, a revised response rule or only a different description or software implementation? Keep those objects distinct when continuity, training or evaluation depends on them. Follow how observations are obtained and interpreted, by people or equipment, and how they lead to action. A new diagnostic rule can change the Method even if the technician still sees the same alarm and follows the same instructions. A change of support alone can still be worth making.

To design a variant, follow the maintenance decision back to the observation, interpretation or handoff it needs. Compare what each step supplies in time with what the next requires. Try closing a shortfall at its source or changing the response to use what can be supplied. Retain the other contributions the task needs. Validate the proposed substitution against the whole task under its actual support conditions. A specialist can supply a diagnosis for this design. To credit the engineer with devising the diagnostic method itself, establish which diagnostic choices the engineer made. When only a comparison of two supplied methods was commissioned, their assessment can be the finished work.

When a useful predictive alternative still has to be constructed, use [MNT.2:4.1.1](#mnt2411---build-and-improve-a-predictive-maintenance-option) to connect the estimate, intervention rule and obtainable support. Bring back an executable option and its consequence comparison. This can include changing preparation or access, or comparing forecast improvements by the consequences of the responses chosen under the associated decision rule. Use existing alternatives directly when they suffice.

**How soon can the warning change the response?** For each option, find when a reliable indication could reach each participant needed for the response. Could it arrive too late or fail to arrive at all? If an automatic response needs authorization, who can give it, on what information and by when? If personal approval is required, when could that person decide?

Work back from the threatened loss of function. When must the intervention take effect? Use the access and staffing calendars to find when the parts and specialists must be available. Find out what makes a booking effective under the provider’s terms. Must that event occur strictly before the deadline, or does the deadline itself count? Allow time for interpretation, communication, any required approval and confirmation, preparation and the work itself. Count each delay once and allow for overlap only where the work can actually proceed together ([MNT.7 §4](#mnt74---solution)). Find feasible times to place the orders and request the bookings. If the deadline is strict, there may be no last possible instant. To show that the plan can fit, it can suffice to find an available start that leaves enough time for the whole sequence to meet its deadlines. Even a timely booking can leave too little time to prevent the loss.

For each option, compare the response time and the time available on the same possible course of events ([MNT.2 §4](#mnt24---solution)). Start from comparable conditions of degradation, duty and support. An earlier booking, advance preparation or a permitted change of load can change the outcome even with the same people and parts. Follow the consequences of each action. If the load changes, reassess deterioration under that load, the time to loss of function and the service the other equipment must provide.

If the warning comes too late for prevention, could it still shorten recovery or reduce another loss? When the choice depends on the frequency of those gains, use evidence for how often the response changes and with what consequences ([MNT.2 §4.1.1](#mnt2411---build-and-improve-a-predictive-maintenance-option)). An earlier estimate can leave the response unchanged yet change the burden of obtaining it.

Compare the options over the same relevant horizon. For each one, establish which failures the work prevents, which it reveals and which losses it can only shorten. Include missed warnings, failures on demand and faults the work itself can introduce. Check binding service and protection requirements before trading cost against benefit. Count the burdens that differ, including preparation, acquisition, configuration, training, interpretation, false responses, maintenance of the tool, supplier dependence and exit. Check the competence and availability of those taking on new work and what it would displace. Use [FPF C.11.MV](../../FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option) for the practical-worth comparison and [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) when variant identity or maintenance of the repertoire needs that more general Method.

**Where does this choice hold?** Identify the installations, duties and failure modes covered. Before adopting one Method throughout, check where differences in detection, access or response would justify different choices. A comparison for one installation may suffice there. For a guarantee, justify the result for every combination of installation, duty and failure mode the promise covers. A common bound or argument can cover many combinations at once. To extend a trial result, explain how the task affected the failure or its consequences and why that effect carries over. Try a case where detection, access or the available response differs. A single covered case in which the required result fails rules out the guarantee. Read the service commitment to determine what has to hold on each occasion. For an average, a probability or a fraction of calls served, justify the population, observations and inference for that measure ([MNT.13 §4](#mnt134---solution)).

**How will the maintainer choose in time?** Start with the first commitment on which the result depends. Even preparation common to two Methods can require a choice before the fault is known. At each decision, group the cases by what each participant making it can distinguish in time. For a shared decision, how will their contributions combine before the work must start? Use the available indications, records and knowledge of the installation. Include missed signals where possible.

When designing a coordinated response, choose one action per group. It must be authorized and feasible in time in every case in that group. For an existing rule, use the choices it permits. To establish a guarantee, follow the actions from every permitted starting condition. At each later decision consider together all cases the decision maker cannot then distinguish, allowing for what earlier work reveals or obscures. Check that the decisions work together through to the required result in every case. If a rule leaves several actions open, the guarantee must hold whichever permitted action is taken.

Where several parties can make independent commitments, include every combination of permitted decisions that could arise together. Can the teams secure access, protection and shared support for all the resulting work when each job needs them ([MNT.15 §4](#mnt154---solution))? If a choice defeats the guarantee, can those responsible agree on an effective restriction in time? If no available action works for the whole group, reconsider earlier choices, try an earlier check or change the preparation.

When one installation can suffer both visible degradation and a hidden protection failure, it may need both condition monitoring and a separate failure-finding task.

**Would a trial settle the choice?** Use existing evidence first. It may already justify keeping the present Method or ruling out a candidate for this use. Where the choice or its grounds are still in doubt, vary a disputed premise and compare the resulting choices and their support. Look for an observation that could settle the difference. Check whether existing histories already supply it. For each option, reconstruct what the practitioner could have known at the time of the decision. Where an intervention changed the subsequent history, obtain grounds for what would have happened under the alternative ([MNT.2 §4.1](#mnt241---turn-a-task-family-into-a-usable-policy)).

For a proposed trial, establish which conditions and failures could be observed within its duration. A comparison of warnings can establish a difference in lead time while leaving the effect of acting on them open. Choose a discretionary trial only if the attainable answer warrants the effort, delay and exposure it creates. A separately required trial remains due on its agreed terms.

Choose a feasible change when current observations, an applicable model or a reasoned expert estimate make its expected improvement worth the transition and continuing burden. For a recommendation, return the proposed move and the support on which it depends. When implementation belongs to your assignment or standing remit, obtain that support and carry out the change within your authority. A sufficient comparison can justify beginning the change before its eventual benefit has been observed; retain the distinction between that expected benefit and the outcome subsequently obtained.

If a task has no remaining purpose that warrants its burden, check what still depends on it and who can retire it. Until an applicable requirement changes, keep meeting it. Where feasible options leave a trade-off outside your authority, take the remaining choices to the decision holder.

State the changed or retained Method and its applicability, the description or tool that will carry it, any support the transition needs and the condition for reopening the choice. Establish when an authorized decision makes a changed rule effective. Adoption can settle which rule governs the next job before anyone has performed that job. For actual use, establish what the performer did. To assess an improvement in service or failure outcomes, compare the observed results of that use with a supported account of the outcomes under the alternative. Check for changes in the equipment, duty, reporting and support that might explain the difference ([MNT.13 §4](#mnt134---solution)).

Reassess the affected choice when the required work or result changes, or when changes in failure behaviour, operating conditions, support or evidence could alter the decision. An annual reminder can prompt the comparison. Check the premises on which the choice still depends.

### MNT.14:5 - Archetypal Grounding

A fleet engineer is considering a more frequent online estimate of remaining life in place of periodic assessment. Will it help prevent loss of service? For this family the specialist and part must be reserved before a fixed booking deadline. The first reliable indication under either Method comes after that deadline. The provider cannot accept later requests for the needed outage. Bookings require that indication. No other permitted response can prevent the loss in time. Both arrangements have the same recovery and false-alarm consequences.

Even after crediting the periodic assessment work it would replace, the online service adds interpretation and integration work with no compensating gain in this case. The current assessment supplies the information needed to plan recovery. The engineer retains it for that purpose and refers the unmet prevention need to those who can change the support arrangement. Neither option warrants a promise of prevention. The booking conditions and net burden settle this comparison without a trial.

Now suppose the same provider moves the deadline. The online warning comes first. The engineer can interpret it, obtain approval and receive the provider’s required booking confirmation before the new deadline. The periodic assessment still comes too late. Only the online service makes that booking possible. Can the team then prepare, carry out the intervention and prevent the loss in time? Compare the losses it could avoid with the full cost of changing, including unnecessary reservations.

A different family deteriorates rapidly. A specialist can respond within the warning available online but periodic checks can miss the change. If the equipment register reliably identifies that family before monitoring has to start, the engineer can compare providing online monitoring there with changing the inspection interval. If the distinguishing feature emerges only after failure, it cannot guide that earlier choice.

In PS17, the repair and its immediate verification leave the longer-term risk of recurrence open. Keep the findings for the duty they cover. Reconsider the maintenance Method if new evidence calls its effectiveness or cost into question, even if the crew would still make the same repair.

### MNT.14:6 - Bias-Annotation

Technology labels and benchmark accuracy favour visible novelty. Familiarity favours the incumbent. Compare both for the same maintenance result, including burdens and effects outside the team purchasing the tool.

### MNT.14:7 - Conformance Checklist

Do the alternatives address the same maintenance need under comparable conditions? Which operation, information, result or cost changes, including in automated diagnosis? Could a change in support suffice? Who can use the information, when, and with what authority to respond? Which decision, deadline or consequence could change? Work back from when the response must take effect. Which preparations and commitments have to be in place by then or earlier? If a booking is required, when does it take effect under the provider’s terms, and does the deadline itself count? Can the team still complete the response in time? Compare the transition and continuing burdens. If a task ends, what covers the remaining need?

Would different uses justify keeping different Methods? Could one installation need several? What supports the result across the installations, duties and failure modes claimed? For a guarantee, start with the first commitment, including preparation. At each decision, can the participant take one authorized action in time that works for all cases still indistinguishable to them? Can the teams follow these choices through to the required result with the support available? If participants retain a choice, test every combination of permitted decisions that could arise together.

What could a trial establish about the choice or its grounds, and would that warrant the full burden of a discretionary trial? A supported comparison can close while a separately required trial or adoption decision remains due.

A research finding about a laboratory result can establish which assumption to withdraw. For example, if the mechanism is established on the bench but its transfer to service is open, that result alone cannot justify lengthening the service interval. Sufficient field evidence and the applicable maintenance criterion may still support a recommendation. Who has authority to set the interval? If that decision is yours, use those grounds to make it. Return to [RMP.Application:1.6](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmpapplication16---from-a-corpus-answer-to-the-exact-model-return) when the commissioning question concerns the reach of the research finding.

### MNT.14:8 - Common Anti-Patterns and How to Avoid Them

A higher model score is treated as a better maintenance Method. Follow the prediction through interpretation, support and actual response. To judge a software upgrade, compare the diagnostic and response rules before and after it. A more efficient implementation of the same rules can reduce running costs while preserving the Method.

A template asks for a trial after the available evidence has settled the choice. Return the comparison and explain what a discretionary trial could still contribute. If the commission separately requires a trial, carry it out on its agreed terms.

### MNT.14:9 - Consequences

The maintenance repertoire changes where practical evidence warrants it and remains stable where it already works. Some new approaches are retained as bounded variants rather than universal replacements. Transition and continuing support costs become part of the choice.

### MNT.14:10 - Architectural Rationale

Method refresh concerns the reusable way of obtaining results and its continued usefulness. Adjusting a policy parameter within that way's declared range, or executing one repair, need not change the Method. A changed trigger, response rule or applicability can require the comparison above even when it is expressed by changing one parameter.

### MNT.14:11 - SoTA-Echoing

How can the engineer judge a proposed change in maintenance? The [2025 NIST review](https://www.nist.gov/publications/comprehensive-evaluations-condition-monitoring-based-technologies-industrial) examines how studies evaluate monitoring, deployment, performance and cost. [Ma and colleagues](https://doi.org/10.1016/j.ress.2024.110420) model separate decisions on ordering a spare and replacing a component. [Kasuya and Jin](https://doi.org/10.1016/j.ress.2026.112528) allow speed adjustments between scheduled maintenance decisions. These options require different information at different times. Compare them where the corresponding choices are available, including the cost of changing over ([FPF C.11.MV](../../FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option)). Neither the review nor a model establishes an improvement at a particular installation. Reopen the choice when the required work or service, capabilities, failure conditions or relevant evidence change.

### MNT.14:12 - Relations

[MNT.2](#mnt2---select-and-reopen-the-maintenance-policy) supplies policy questions; [MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) supplies failure knowledge and MNT.4 supplies condition knowledge; [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) and MNT.7 supply response feasibility; [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) supplies programme consequences. [FPF C.11.MV](../../FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option) supplies practical-worth comparison and [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) Method-variant maintenance. [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) governs a demanded trial's contribution and burden, while [FPF G.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#g11---decide-whether-and-how-to-refresh-sota-packs-and-related-results-telemetry-and-decay) supports selective refresh.

### MNT.14:End

## MNT.15 - Reconcile Simultaneous Maintenance, Operation, and Support Work

> **Type:** Method
> **Status:** Stable

### MNT.15:1 - Problem frame

Use this pattern to establish whether maintenance, operating and support work can be performed together or to resolve a known conflict. Two jobs fit their own windows but need the same qualified specialist; an operating fallback depends on equipment that another job intends to isolate.

Recover the shared demands and determine whether the proposed arrangement can meet them together. A supported assessment can settle that question. For a proposed change, give a feasible arrangement, grounds excluding the permitted arrangements, or the condition that still determines feasibility. When commissioned to put a change into effect, establish the responsible parties’ commitments and update the assignments they will use. A simple resource or dependency bound can be enough. Use [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) or [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) only when the question requires a broader practice-architecture comparison across different structures.

### MNT.15:2 - Problem

Separate plans can each be valid while their combination is impossible. A Method's steps, actual Work overlaps, System dependencies, provider allocation and authority are different relations. Their descriptions may be drawn as aligned boxes even when the practice does not align that way.

Solving one local conflict can move the burden to operation, an unqualified provider, an exhausted specialist or an unavailable fallback.

### MNT.15:3 - Forces

Shared resources improve utilization while making simultaneous commitments fragile. Combining outages can reduce disruption but increase interference and recovery consequences. Extra capacity can resolve a timing conflict only if it is capable, available and permitted. The arrangement must preserve the relevant service and protection conditions as a whole.

### MNT.15:4 - Solution

Name the combined commitment and identify the dependencies that could determine whether it can be met. Use the actual or proposed work and operating horizon. A prospective schedule is not evidence that the work occurred.

Trace each job to the personnel, services and equipment it needs, when it needs them and who controls their use. From each shared resource follow the other jobs, services and protections that depend on it. Try the proposed allocation or isolation and see what each would still have available. Keep the connections needed to explain the conflict. The way descriptions are nested cannot establish work order or resource independence.

For each job, including one still under consideration, trace the result its recipient needs to the contributions, operating conditions and handovers needed to supply it alongside the others. Check separately what work and results have already been promised. Check calls on the same equipment even when the crews are separate.

**Which parts can the jobs share?** For an inspection, visit or test that might serve several jobs, identify the work each order requires. For a shared test, work back from each requested finding or decision to the observations needed to support it. Check that the proposed run can supply those observations together, on the right equipment, under the operating conditions and at the time each use calls for. For a return to service, use [MNT.10](#mnt10---verify-restored-functioning-after-maintenance) to check that coverage. Check the acceptance rules for both the individual jobs and their combination. Which operations can the teams share, and which must they perform separately? An independent assessment of existing readings can leave measurement time unchanged. A second run consumes time even if it confirms the first result. Can the [runs still share preparation](https://fpf.tools/MNT.15:5)? For the distinction between evidence and work performed, see FPF C.2.6:4.1.1.

When a specialist is shared, count that specialist's occupied time once for a shared performance and separately for distinct performances. If sharing is uncertain, compare schedules with and without the proposed sharing. Resolve the uncertainty before promising a date that depends on sharing. Include travel, handovers and waiting where they constrain the schedule. Distinguish elapsed time from person-hours, nominal capacity from available qualified capacity and sequential dependence from possible overlap. Include common-mode dependencies that could invalidate a fallback or protection assumption.

Compare the whole combination. For a criterion that applies to each job independently, check that every job in scope meets it. For a common specialist, standby unit or isolation boundary, establish that the permitted uses can occur together. One workable schedule establishes feasibility under its stated conditions. For a service promise covering a range of arrivals, test the response against what was promised (MNT.14 §4). Check any individual guarantees as well as any required proportion or risk limit. For a promised fraction by a deadline, use the agreed population and count the distinct calls served in time under the same allocation rule. Different calls may miss the deadline under different arrivals. Use frequency or probability evidence when the promise is about that measure. Use the information and authority available when the response is chosen. Locate the overload, interference or unsupported transition and determine which alternatives change it: defer a supported job, select another window, obtain another qualified provider, change permitted operating rate or revise the intervention arrangement.

Establish who holds each allocation or reservation decision and what information is available when it is made. For a conditional allocation, keep one assignment across all cases the coordinator cannot yet distinguish. Which preparations must be common even if the final assignments can differ? For independent reservations, cover every combination of permitted bookings that can arise together under the same circumstances (MNT.14 §4). What can each party know before committing? Can an agreed restriction prevent a clash in time ([SYSE.55 §5.1](https://fpf.tools/SYSE.55:5.1))? When one bound excludes the proposed combination, return that answer to a request about this plan. A finding that no plan can meet the order needs grounds covering the other arrangements the order permits.

Evaluate what each apparent repair moves elsewhere. Check access, familiarization and support for an added provider, the failure consequences of deferral and the fatigue and protection conditions of extended work. What recovery option would a shared outage remove?

**Must the transition itself change?** If the reserve can be called back during the work, trace each possible call through to the required service. Work back from when service must be restored in that case. Subtract the time the team would need once it can both act on the instruction and use the released reserve. Check that both conditions hold together by the resulting time, or strictly before it if required, and stay in force for as long as the response needs them. Use [SYSE.55 §4.5](https://fpf.tools/SYSE.55:4.5) to compare release procedures and [§4.3](https://fpf.tools/SYSE.55:4.3) to find a transition that both restores service when required and meets the outstanding obligations for the change.

If the conflict requires a different organization of the practice, use [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) or [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) to compare the relevant Method, Work, System, provider and description structures. Preserve their actual relations rather than making one universal layer stack. If the simple bound already answers the question, stop there.

Return a supported arrangement, show which proposed jobs or commitments cannot be met together within the choices examined, or identify what still needs to be established and how it could change that finding. To establish release from an existing obligation, check the terms governing it. If the order asks only whether a given plan fits, that judgement can finish it. Establish who can authorize a change when that authority affects an available choice or the recommendation to put it into effect. To report a completed change, establish which assignments or operating conditions have taken effect. Reopen when a shared resource, interruption or protection condition changes, or when the service needed, promised or permitted changes.

### MNT.15:5 - Archetypal Grounding

APP-MNT-03 uses a constructed packaging-plant arrangement. Two jobs each require four hours of one qualified specialist inside a six-hour access window. All four hours on each job are separate work on that job. Their eight-hour combined specialist demand exceeds the six available hours. Each job fits separately; the combination does not.

Preparation can overlap continuing production where access and resources permit. Reordering the eight distinct hours still leaves two outside the window. Consider a different order in which each job requires the same two-hour inspection and two hours of separate work. Both recipients accept the one inspection before their separate work and both need their results by the end of the window. The specialist can inspect for two hours and then spend two hours on each job. This six-hour schedule serves both under those conditions.

For an example of **partial sharing**, change the second order. The two hours of inspection consist of one hour of preparation and one hour of measurement. The recipients now call for two separate measurement runs, one for each job. Both accept the same preparation, which remains valid for both runs. The same specialist does all the work. One hour of preparation, two hours of measurement and four hours of other work take seven hours. A six-hour window is too short. If both deadlines and access extend to hour seven, the specialist can prepare once, make the two runs and then do the two hours of other work for each job.

**For other jobs**, [find the operations](https://fpf.tools/MNT.15:4) one performance can actually cover before adding the time for each provider. If a change affects only one use of an earlier test, check which conclusions still hold and which operations are due again. Recalculate the schedule with those operations.

The team compares deferring the lower-consequence job, obtaining another suitable window, using a qualified additional provider or changing the supported operating arrangement. [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) supplies the consequence of deferral; [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) establishes any added provider's readiness. The selected alternative changes a real constraint rather than the appearance of the schedule.

If an unplanned extension would leave the specialist unable to perform the later protected task adequately, the allocation or timing changes.

For a broader conflict, suppose both jobs rely on the same standby equipment while each plan treats it as independent fallback. The decision now needs the System and operating-dependency structures as well as time. That is a reason to expand the comparison, not to derive an architecture from the schedule's page layout.

The common standby can also affect an action inside a job while the job is under way. Suppose taking a diagnostic reading requires temporarily taking the standby out of service, while that reading is part of locating a fault during service restoration. The broader operating commitment requires the standby to remain available. The diagnostic action is therefore constrained through the restoration and service arrangement. Recover the connection with FPF B.1.5.EW, then compare an applicable alternative diagnostic Method, another supported window or a changed service arrangement. Instrument handling and diagnostic interpretation must both be available; the example supplies no equipment-specific procedure or permission. If the operator can accept a delay in recalling the standby, compare the [two release procedures in SYSE.55 §5](https://fpf.tools/SYSE.55:5) before relying on the earlier release.

### MNT.15:6 - Bias-Annotation

Local planners see their own job's benefits and can assume a shared resource is available because it appears in their plan. Cross-team costs are often assigned to “coordination” without anyone receiving the unresolved demand. Name the consuming work and affected operation.

### MNT.15:7 - Conformance Checklist

For a positive commitment, can all required contributions hold together under the allowed choices? For a negative answer, does the conflict exclude the one plan, a guarantee over its promised use, or every arrangement the order allows? Are quantities, resource availability and dependencies compatible? Does the selected arrangement resolve the relevant conflict under the constraints that still apply, or is the existing arrangement already sufficient? Are moved burden, failure consequences and protection conditions retained? If the answer relies on a change, can the relevant decision holders put it into effect?

A supported simple bound can complete the question. A comprehensive architecture model is needed only when its additional relations change the answer.

### MNT.15:8 - Common Anti-Patterns and How to Avoid Them

Both jobs are approved, so the programme is assumed feasible. Check the whole shared demand. A second team is added on paper while both depend on the same specialist or tool. Check whether the teams can draw on independently available resources.

A schedule conflict becomes a universal reorganization project. Trace when each job needs access, support or continued service and which demands interfere. One unavoidable clash can rule out a schedule. Before promising both jobs, check that the team can meet the terms of both together (§4). Count shared work once only where one performance can serve both recipients and the terms allow it.

### MNT.15:9 - Consequences

The combined arrangement can be judged on actual capacity, service and protection rather than local plan validity. Some commitments are deferred or renegotiated. Broader architectural work remains available when a narrow repair would merely move the conflict.

### MNT.15:10 - Architectural Rationale

[MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) coordinates an intervention with continuing operation; this Method tests the shared conditions that govern whether several commitments can be met together. It reuses general cross-structure synthesis when explaining the conflict requires more than the shared timing or resource bound.

For each shared resource, establish how much of its capacity the jobs must use in the same window. Count work once where one performance can meet several orders (§4). If the unavoidable demand exceeds the available capacity, no rearrangement within that window can fit the work. Use a more elaborate scheduling method when the bound leaves a choice open and resolving it warrants the effort.

### MNT.15:11 - SoTA-Echoing

The question is why individually feasible maintenance plans fail together. This pattern adapts [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use)'s conflict-and-moved-burden comparison to maintenance resources, fallback and protected work. Against copying a work-breakdown diagram as the practice architecture, the Method adds actual-relation recovery and the whole-demand test. It accepts a bounded cross-team comparison to expose a shared constraint while retaining the simple-arithmetic stop. Preparation-aware scheduling research supplies an optional overlap alternative, not proof of independent resources or live effectiveness. Reopen when a new shared dependency or changed operating commitment alters the combination.

### MNT.15:12 - Relations

[MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) supplies ready resources, [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) the consequences of alternative interventions and deferral, and [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) the individual operating arrangement. [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) preserves protection across shared work. [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) and [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) support a needed cross-structure architecture comparison. OPS contributes the qualified service and work-management results that the selected coordination consumes.

### MNT.15:End

## MNT.16 - Deliberately Continue and Change Maintenance Culture

> **Type:** Method
> **Status:** Stable

### MNT.16:1 - Problem frame

Use this pattern when the question concerns how practitioners continue or change a maintenance practice: a hand-back Method is taught, a new diagnostic approach spreads or an older practice persists despite a revised manual.

Return a qualified account of the relevant cultural relations or a supported decision to continue, change, branch or stop an arrangement. Maintenance culture here concerns the generation, transmission, enactment, recognition, selection, retention and loss of practice variants in a stated population. A training release alone does not establish those outcomes.

### MNT.16:2 - Problem

Documents, training attendance and organizational labels are visible, while actual use is harder to observe. A team can receive a new Method description yet continue its previous work. A practice can spread because it is convenient or rewarded without improving maintenance outcomes.

Deliberate intervention and cultural effect also differ. Choosing to alter training or recognition does not establish that practitioners changed their work, that the change persisted or that equipment functioning improved.

### MNT.16:3 - Forces

Shared practice supports continuity but can retain a stale or harmful habit. Local variation can fit a different operating setting while making handover difficult. Observing people consumes time and can change what they do. Reporting incentives, fatigue, access and status differences affect which variants become visible and survive.

### MNT.16:4 - Solution

State the maintenance population, period and receiving question. Identify the practice or proposed change and the work or result whose continuation matters. If the order concerns access to the new instruction, an applicable delivery or access record can answer it. To judge use, recover what the team actually did on the job in question. Establish what its members could consult then if the claim depends on the help available. Trace each method from the information available on the same job. Where would their instructions require or allow different checks or actions? Look in the job history for what one method permits and the other rules out. Where several methods fit, seek evidence of the instructions or reasoning used on that job, or leave the attribution open. Name a variant when the comparison supports a difference in the reusable way. Use ordinary terms before introducing a cultural label such as school, tradition or maturity.

Recover the cultural relations that the available basis supports. A manual can transmit a description; a mentor can demonstrate a technique; practitioners can enact it in actual work; peers or supervisors can recognize and reward it; the population can retain or abandon it. These are different claims. Use [FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) when their distinction changes the account.

Connect an enactment claim to actual practitioners, work and maintained Systems at the scope needed for that claim. A selected class of technicians or a training plan does not supply an observed occurrence. If a precise performed-Work claim is needed, [FPF A.13](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a13---the-agential-role--agency-spectrum) and [FPF A.15.1](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a151---uwork-dated-performed-work-occurrence) govern the performer and occurrence; assignment-bound attribution is added only when the claim depends on that assignment.

To explain how a shift works together, identify what its members had to accomplish together. Trace what each person or service contributed and how it affected the work of the shift. To establish who devised the practice, compare what was already specified or supplied with what the participants worked out, including any help they had. For instance, in a handover follow the technician’s account of the returned state through to the authorized operator’s decision. A correct entry might have come from a specialist or a template. Who chose which findings had to reach the operator, through whom and by when? Credit each contributor with the work the evidence supports.

Compare plausible explanations for the current pattern of use. A variant may persist because it works under local conditions, because suitable tools are available, because reporting rewards it or because another variant cannot be enacted with the available time. For instance, compare similar jobs on shifts with and without access to the revised instructions. Check for differences in staffing, demand and reporting that could explain the same pattern. State how much support each hypothesis has. A population-wide causal explanation may remain unresolved while a bounded current account is complete.

Select a deliberate change only when its attainable contribution warrants the whole burden. To propose a change, compare what the shift needed at a disputed choice with what it could actually obtain. To judge the proposed help, work out what a technician with the stated preparation could infer in time from the instructions and other available sources. Could the same indications still require incompatible responses? Would the proposed help supply a missing distinction, or make a choice the technician was meant to learn to make? If instructions were available but the occasion went unnoticed, try a cue at that point. If the crew noticed but lacked the means, consider access, mentoring or provider support. Examine how recognition and rewards affect reporting. Compare keeping, revising, branching and stopping the arrangement. Include effects on practitioners and operation, not just attendance or publication counts.

Keep proposal, performed intervention, changed practice and measured maintenance effect separate. A completed, authorized change to terminal access can satisfy an order for access. To establish a change in practice or functioning, compare the relevant earlier and later work or performance on a suitable basis. To assess the intervention’s contribution, trace how it could have altered what the team could do, what it did or what the equipment delivered. Check that account against the work observed. Use comparable work under the previous arrangement or other grounds for what would have happened without it. Account for changes in personnel, reporting and duty. To judge independent recognition, look for evidence in the work already done of what the practitioner noticed before any prompt about it. If the earlier choice remains unclear, say so. To assess present recognition when a new observation is warranted, use a comparable occasion before offering the cue. Training records can settle whether the team completed training. To judge adoption, trace what each shift or service actually did in the jobs at issue. Identify who made the choice and what the equipment or procedure supplied. For an improvement in reliability or safety, check the claimed effect on the equipment or work over the period and exposure concerned.

Return the supported continuation and its population, period and uncertainty. For a count, identify the units covered and count each once. In a known population the count lies between the number confirmed to qualify and the population size less the number confirmed to fail. Include unobserved units. One confirmed exception rules out “all”. Check that at least one count fits the evidence. A threshold is settled if all feasible counts give the same answer. Carry out any required check on the agreed terms. Before adding a survey or experiment, identify the claim about practice that needs evidence. What would practitioners do or report differently if the claim were false? Could you observe that difference at a cost the answer justifies? When the existing evidence supports retaining a practice or fixing a known access problem, return that answer without requiring a full cultural study.

### MNT.16:5 - Archetypal Grounding

In a constructed two-shift maintenance team, a revised hand-back description separates performed work, functioning evidence and permission. Six practitioners receive it. That establishes availability to those recipients, not use.

Three observed hand-backs are then described in the teaching case. Two include the relevant configuration and functioning limits; one still treats a closed work order as the complete release. One observed use of task closure as the entire release refutes a claim that every hand-back distinguished completion from permission. If the three records cover every hand-back in the period and identify which included the functioning limits, they also give the exact count with those limits for that period. For a claim about each practitioner, future shifts or an effect on equipment failure, establish the relevant participation, continuing conditions or comparative evidence.

The lead finds that the second shift's terminal opens the older hand-back instructions. Correcting that known access problem is a supported intervention option. A new survey is unnecessary to establish the mismatch. Later actual-use observations could support a broader conclusion, but commissioning them is a separate value-and-burden choice.

In another branch, fatigue reports disappear after a reward scheme penalizes unfinished work. The relevant response examines the reporting and allocation arrangement; exhorting practitioners to report honestly leaves the disincentive untouched.

### MNT.16:6 - Bias-Annotation

Visible experts and day-shift work can dominate the account while contractors and night-shift constraints are missed. An observer may see exemplary performance rather than ordinary use. State those limits when generalizing; do not turn a few convenient observations into a population-wide claim.

### MNT.16:7 - Conformance Checklist

What do you need to establish? What help or instructions were available, who devised a way of working, how individuals or teams carried it out, or what changed across the stated population and period? Can the available evidence settle it, including a threshold or a claim disproved by one observed omission? Are transmission, enactment, recognition, selection and retention distinguished where the conclusion depends on them? Are proposed changes, performed actions and observed effects separately supported? Does a selected intervention address an actual relation or condition rather than only a label?

A qualified current account or supported continuation can close the request if it also meets any requirements for checks and reporting. Justify any additional inquiry you elect to make by what it can establish at the cost involved. A stronger causal claim needs evidence of the intervention’s contribution.

### MNT.16:8 - Common Anti-Patterns and How to Avoid Them

“The manual was published, so the culture changed” replaces actual use with availability. Recover the practice observations. “Everyone completed training” becomes a reliability claim. Identify the training result and the still-unestablished maintenance effect.

A cultural problem is answered by adding awareness training when access or incentives prevent enactment. Change the relevant arrangement or preserve that limit in the recommendation.

### MNT.16:9 - Consequences

The maintenance lead can act on a specific continuation problem without overstating adoption or effect. Useful local variants can be retained and access or recognition problems can be addressed. Some broader cultural or causal claims remain unavailable, while the smaller supported account remains complete.

### MNT.16:10 - Architectural Rationale

[MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change) compares reusable maintenance Methods; this pattern asks how variants are generated and continued in an actual practice population. [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) evaluates programme consequences. Keeping those questions related but separate prevents a Method choice or programme document from being mistaken for cultural change.

[FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) supplies the general relation distinctions. The maintenance contribution lies in connecting them to enacted diagnosis, intervention, hand-back, provider conditions and fleet consequences.

### MNT.16:11 - SoTA-Echoing

The question is how to choose a useful maintenance-culture intervention from limited evidence. This pattern adapts [FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering)'s relation-specific account and conditional inquiry, with CASA's 2026 fatigue-reporting concern as a domain counterexample to awareness-only responses. Against training-count or maturity-label reasoning, the Method distinguishes transmission of a description, enactment in work and maintenance effects. Limited observations can justify an intervention, as when the second shift’s terminal points to the wrong instructions, while the wider causal explanation remains uncertain. CASA’s account concerns fatigue reporting in aviation. A claim about the effect of reporting incentives in another maintenance population needs evidence for that population. Reopen when actual-use evidence, provider conditions or consequences change the continuation decision. See [CASA's account](https://www.casa.gov.au/operations-safety-and-travel/safety-management-systems/sector-safety-risk-profiles/maintenance-activities-sector-safety-risk-profile/fatigue).

### MNT.16:12 - Relations

[FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) supplies cultural-relation and intervention distinctions. [MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change) supplies the Method-variant question and [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) programme effects. [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority), [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention) and [MNT.11](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) supply maintenance support, performance and hand-back situations in which variants are enacted. [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) governs conditional inquiry, [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) evidence and [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) measurement. Claims about a changed practice or its effects retain their own support.

### MNT.16:End

# Cross-Pattern Applications



## MNT.Application:1 - APP-MNT-01 — PS17: advice, selected intervention and return to use

The constructed case begins on 18 September 2026 with rising bearing-related vibration in PumpTrain-PS17-B, configuration C41. DistrictHeatingOperation-East supplies a qualified capacity result for the stated horizon: its agreed reduced-capacity operation can last four hours under the specified demand and fallback conditions. That operating contribution is the result exchange also identified as XRI-09.

The requested first result is a replacement recommendation. The planner [bounds the unit and duty](#mnt1---identify-the-maintained-system-use-and-permission-boundary), uses the [failure evidence](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) and [condition interpretation](#mnt4---monitor-and-interpret-system-condition-for-maintenance) to establish which claims they support, and [compares the responses](#mnt6---diagnose-condition-and-choose-a-maintenance-response). Inspection locates a defect in the bearing's rolling contact. The mounting and lubrication findings support replacement under the existing design. A permitted lower duty meets current demand until the outage two days away, but cannot meet the normal demand due afterwards. Given [these findings and the alternatives in MNT.6 §5](#mnt65---archetypal-grounding), the planner recommends replacement at the planned outage if the part and working conditions permit it. The four-hour limit applies during the outage. The cause of the defect remains open.

For this job the team must receive confirmation from the specialist, in the required form, that R607 is suitable to replace R551 in C41. [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) identifies this outstanding condition. The planner can finish the recommendation subject to that and the other conditions of the work. The team may prepare instructions and tools and reserve the provider before the outage. Replacement must wait.

In the extended branch, the team receives that confirmation in time and the replacement is selected. The team completes the 90 minutes of preparation before shutdown. The [whole-outage calculation in MNT.7 §5](#mnt75---archetypal-grounding) includes shutdown and isolation, the intervention, controlled testing, final restoration, return of control, authorization, return to the required capacity and 30 minutes for contingency. The operating assessment covers the reduced capacity through each change of configuration, including the test. With that fallback available, the 225-minute plan fits the four-hour bound under the constructed estimates. Another 20 minutes beyond all allowances would exceed the limit. Recheck the estimates and service conditions before applying this plan elsewhere.

Under [MNT.8](#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) authorized personnel must establish protection and permission for the intervention. If a shared energy path is uncontrolled, the team does not start the affected work and refers the problem for a qualified decision. The earlier recommendation remains an answer on its stated conditions. If the revised isolation could change standby capacity or the time required, check those conditions again before relying on the advice.

In the performed branch, [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention) guides the team in recording removal of bearing R551 and installation of compatible bearing R607. Configuration C42 identifies the resulting installed arrangement under the same approved design basis. [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) preserves the connection between those events and the earlier C41 history.

Using [MNT.10](#mnt10---verify-restored-functioning-after-maintenance), the verifier establishes that C42 meets the immediate duty within the stated operating and measurement conditions. Under the [hand-back arrangement](#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required), the receiving operator checks the returned state and acknowledges hand-back, taking control. The designated controller then authorizes that operator to resume the stated duty. Any wait for permission while capacity remains reduced counts against the four hours. A successful function test does not automatically establish that permission or an untested broader duty.

Long-horizon recurrence remains unresolved. The local repair and test have their stated use. For a programme decision, use [MNT.13](#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) to establish which installations share the failure, response and support conditions that made this intervention appropriate, or use independent grounds for the wider choice. For a claim that further shifts adopted this way of working, [MNT.16](#mnt16---deliberately-continue-and-change-maintenance-culture) connects the proposed change to what those shifts actually did. Neither further inquiry is required for the original recommendation.



## MNT.Application:2 - APP-MNT-02 — A fleet comparison that reverses when exposure is counted

The 48 pumps form two groups. One has fewer failures and less operating exposure. [MNT.3 §5](#mnt35---archetypal-grounding) gives the rates. [MNT.13 §5](#mnt135---archetypal-grounding) explains the decision. Crude rates establish neither a causal advantage nor the adequacy of the current policy. For retention check whether its failure and response assumptions still cover the duties.

[MNT.3](#mnt3---establish-degradation-and-failure-evidence-for-maintenance) determines what counts as the relevant failure; [MNT.12](#mnt12---maintain-maintenance-information-and-configuration-continuity) connects events and exposure to actual components and configurations. When correcting an event classification, check whether the same exposure still applies. Count failures against the corresponding observed operation, including time contributed by units with no recorded failure. A qualified current account is useful even when the data cannot support a strong causal comparison.

Suppose the second group’s six records cover six distinct events. Four are confirmed failures. The other two may each be a failure or a preventive removal. If exposure stays at 56,000 operating hours, the observed rate lies between 4/56 and 6/56 failures per 1,000 hours. Even the upper bound is below the first group’s 0.20. That settles the ordering.

Suppose further evidence establishes that exactly one disputed event was a failure. The rate is now 5/56 per 1,000 hours, even if we cannot tell which record to correct. To correct the individual records, identify the events.

Now return to the original uncertainty about both events. If operating hours are revised too, recompute the rate for each possible count with its corresponding exposure. With six failures, the second group matches 0.20 per 1,000 hours at 30,000 hours and exceeds it at any shorter positive exposure. For a decision about policy or district service, establish how these events affect functioning.

[MNT.2](#mnt2---select-and-reopen-the-maintenance-policy) and [MNT.14](#mnt14---compare-maintenance-methods-for-retention-or-change) then examine which task or Method fits the actual failure and response conditions. A known applicable-spare deficiency can be addressed without waiting for a new fleet study. A low-consequence obvious failure and a hidden protective-function failure remain materially different policy cases.

A proposed further comparison needs a question that the available population, time and access can answer. Its acquisition and interpretation burden belongs in the choice.



## MNT.Application:3 - APP-MNT-03 — Individually feasible jobs and one shared specialist

In the constructed packaging-plant case each job requires its own four hours of one qualified specialist within the same six-hour access window. The specialist needs eight hours for the two jobs. Suppose instead that one two-hour inspection supplies the observations both jobs need and both contracts allow the teams to share it. The specialist can inspect once and then spend two hours on each job, finishing both in six hours if that sequence allows the teams to maintain service as needed and meet the terms of both handovers. [MNT.15](#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) contains the whole-demand calculation and the alternatives that change it.

[MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) establishes whether another provider is available and capable. [MNT.6](#mnt6---diagnose-condition-and-choose-a-maintenance-response) supplies the consequences of deferring either job. [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) relates the chosen arrangement to continuing operation. If the commission includes devising a change, determine whether a different allocation, timing or operating arrangement can meet the combined demands. If the change itself was commissioned, preserve the existing obligations until the governing terms or their holders authorize a revision. To report impossibility of the whole order, account for its permitted alternatives. If only the proposed window has been ruled out, report the specific clash and say which alternatives, if any, still need to be assessed.

Overlapping preparation with production leaves the original conflict intact if all eight hours of separate specialist work must still fit inside the six-hour window. If preparation can be shared or moved outside it, recalculate the specialist time still needed there (MNT.15 §5). An unplanned extension also changes the capability and fatigue conditions. The team revises allocation or timing rather than treating greater attention as additional capacity.

When a shared fallback or isolation dependency joins the conflict, the comparison expands to those actual System and protection relations. A work-breakdown diagram's hierarchy does not establish them.

## MNT.Application:End


# Maintenance Engineering and Management Principles Framework Sources and Edition Notes

## MNT.Sources:1 - Source roles and scope of reliance

This framework combines selected source contributions into its own account of maintenance decisions. For complete procedures, derivations and jurisdictional provisions, consult the cited works.

| Source return | Contribution used here | Limit that changes reliance |
| --- | --- | --- |
| [NASA, Reliability-Centered Maintenance Guide, 2008](https://www.nasa.gov/wp-content/uploads/2023/06/nasa-rcmguide.pdf), §§4.1.1–4.1.3 and task selection | Functional boundaries and functional failures in MNT.1. Task applicability and effectiveness in MNT.2. | This is not a current universal standard or a universal interval source. |
| [Arts, Boute, Loeys and van Staden, Fifty years of maintenance optimization, 2025](https://orbilu.uni.lu/bitstream/10993/61558/1/1-s2.0-S0377221724005241-main.pdf), EJOR 322(3), 725–739, DOI 10.1016/j.ejor.2024.07.002 | Coupled physical-failure and decision reasoning in [MNT.2](#mnt2---select-and-reopen-the-maintenance-policy) and MNT.3; support remains part of feasible response. | Models and the source's data-oriented maturity account do not rank every maintenance practice. |
| [Breese and Heckerman, *Decision-Theoretic Troubleshooting: A Framework for Repair and Experiment*, UAI 1996](https://arxiv.org/abs/1302.3563) | Choosing between observation, repair and a change that enables an experiment in MNT.3 and MNT.6. | Reconsider what each test can show when faults can coexist or the intervention changes more than one condition. |
| [Haddad, Lefaucheux and Schwoon, *Active Diagnosis with Costs and Rewards*, CONCUR 2026, §1](https://doi.org/10.4230/LIPIcs.CONCUR.2026.37) | Counting the burden or retained service during active diagnosis in MNT.3. | Detecting a fault does not identify its physical origin or establish the means of restoring service. |
| [Dadfarnia, Sharp and Herrmann, Comprehensive evaluations of condition monitoring-based technologies in industrial maintenance, 2025](https://www.nist.gov/publications/comprehensive-evaluations-condition-monitoring-based-technologies-industrial), JMS 82, 449–477 | Receiving-use consequences in [MNT.4](#mnt4---monitor-and-interpret-system-condition-for-maintenance), MNT.13 and MNT.14. | Heterogeneous study evidence does not supply a universal effectiveness estimate. |
| [Orošnjak, Saretzky and Kedziora, Prescriptive Maintenance, 2025](https://orbilu.uni.lu/handle/10993/65591), Applied Sciences 15(15), 8507 | The condition-to-action question used in MNT.6. | The inspected abstract and synthesis do not warrant adopting a particular deployed algorithm. |
| [Gan and colleagues, preparation-aware scheduling](https://journals.sagepub.com/doi/abs/10.1177/09544054251350538), 2026 issue, first online July 2025 | Preparation overlap as a candidate choice in [MNT.5](#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority), MNT.7 and MNT.15. | Check the resources needed for simultaneous work and the preparation time at the plant. |
| [Kasuya and Jin, flexible decision timing, 2026](https://www.sciencedirect.com/science/article/abs/pii/S095183202600342X), DOI 10.1016/j.ress.2026.112528 | Adjusting production speed between maintenance decisions in [MNT.7](#mnt7---coordinate-maintenance-intervention-and-continuing-operation) and MNT.14. | For the proposed rates, establish how the equipment deteriorates and whether the available capacity meets demand. |
| [GFMAM, The Maintenance Framework, second edition, 2021](https://www.gfmam.org/sites/default/files/2021-02/GFMAM%20Maintenance%20Framework%20-%202nd%20Edition%20Final.pdf), §6 | Breadth of task, support, information and programme concerns. | Its subject inventory is not copied as a compulsory Method sequence. |
| [IAM, An Anatomy of Asset Management, version 4, 2024](https://theiam.org/media/5615/iam-anatomy-version-4-final.pdf), §§7.5.9 and 7.7.5 | Maintained function and the relation to value-oriented decisions about an individual asset, an asset System or a portfolio. | Comparing continued use, renewal, replacement, repurposing or withdrawal by value, costs, risks and service effects is broader than MNT's maintained-functioning result; portfolio scale is not compulsory. |
| [Driessen and colleagues, Optimal design of line replaceable units](https://doi.org/10.1002/nav.22146) | Connections and disassembly affect which parts can be exchanged together in MNT.1. | Use the options available in the actual design. The design model cannot decide which work is authorized. |
| [IAEA TECDOC 1806, outage planning](https://www-pub.iaea.org/MTCD/Publications/PDF/TE1806web.pdf#page=31) | Coordinating schedules for the outage and its constituent activities in MNT.7. | Nuclear plant practice supplies a scheduling example. Each installation needs its own operating and protection conditions. |
| HSE on [shift handover](https://www.hse.gov.uk/humanfactors/topics/shift-handover.htm), [hand-back, HSG250 §24](https://www.hse.gov.uk/pubns/priced/hsg250.pdf#page=13) and [alarm management](https://www.hse.gov.uk/humanfactors/topics/alarm-management.htm) | Checks by the incoming team in MNT.9, acknowledgement of control and time to act on a restriction in MNT.11. | Establish the applicable procedure, authority and available response time for the work at hand. |
| [ISO 14224:2016, scope](https://www.iso.org/standard/64076.html) | Distinct equipment, failure and maintenance data in MNT.12. | The sector classification alone cannot establish comparable histories. |
| [Ma and colleagues, spare ordering and replacement](https://doi.org/10.1016/j.ress.2024.110420) | Distinguishing when to order from when to replace in MNT.14. | The model described in the abstract supplies possible choices. The booking terms in the case are illustrative. |
| [OSHA, 29 CFR 1910.147](https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.147) | A bounded example of operative energy-control, verification and restoration requirements. | Actual use requires the applicable current rules, scope and equipment procedure. |
| [EASA, September 2025 Part-145 guidance](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-continuing-airworthiness?erules-id=ERULES-1963177438-272), 145.A.45, .47, .48 and .50 with the associated guidance | Interruption, handover and error detection in MNT.9. Limits of maintenance certification in MNT.11 (GM1 145.A.50(a)). | For aviation work check current requirements. The [edition notice](https://www.easa.europa.eu/en/document-library/easy-access-rules/easy-access-rules-continuing-airworthiness) identifies an omission from this revision. |
| [CASA, maintenance-activities risk profile: Fatigue, 24 April 2026](https://www.casa.gov.au/operations-safety-and-travel/safety-management-systems/sector-safety-risk-profiles/maintenance-activities-sector-safety-risk-profile/fatigue) | A human-performance counterexample to attention-only responses in [MNT.9](#mnt9---perform-and-record-the-maintenance-intervention) and MNT.16. | An aviation account does not supply a universal threshold or quantified causal effect. |

The [Architectural Reference](#maintenance-engineering-and-management-principles-framework-architectural-reference) explains the connected language and the consequences of these sources for its use.

## MNT.Sources:End
