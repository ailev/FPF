# Engineering Asset Management Principles Framework

**DocID:** `EAM` within **FPF Library**.

> A domain pattern language for making and revising value-oriented decisions about engineered assets over their lives, for one asset, an interacting asset System or a portfolio.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Release:** 27 September 2026
- **Status:** Eternal alpha: the current Methods can be used for their stated asset questions and conditions; the framework continues to develop as practice, sources and evidence change.
- **License:** Original framework content © 2026 Anatoly Levenchuk, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party sources retain their own terms.
- **Publication:** [FPF Library repository](https://github.com/ailev/FPF)

Start with the [Readme](#engineering-asset-management-principles-framework-readme) for a working difficulty or the [Table of Contents](#table-of-contents) for a familiar question or PatternID. Open the pattern that can supply the needed answer and stop when that answer is sufficient. Use the [Citation](#citation) to identify this release.


# Table of Contents

Search for the asset decision or result you need. The Dependencies column shows where one method uses another’s result.

## Public units

| Unit | Reader use |
| :--- | :--- |
| [Engineering Asset Management Principles Framework Readme](#engineering-asset-management-principles-framework-readme) | Follow connected asset decisions and their changed-condition returns. |
| [Citation](#citation) | Cite the framework or a particular pattern contribution. |
| [Engineering Asset Management Principles Framework Architectural Reference](#engineering-asset-management-principles-framework-architectural-reference) | Understand the asset-value problem, the related Methods and their limits. |
| [EAM.Reference:1](#eamreference1---the-working-problem-and-practical-gain) | The working problem and practical gain |
| [EAM.Reference:2](#eamreference2---forces-and-working-distinctions) | Forces and working distinctions |
| [EAM.Reference:3](#eamreference3---architectural-rationale) | Architectural Rationale |
| [EAM.Reference:4](#eamreference4---recognition-assurance-and-ordinary-stops) | Recognition, assurance and ordinary stops |
| [EAM.Reference:5](#eamreference5---predictable-mistakes-consequences-and-bias) | Predictable mistakes, consequences and bias |
| [EAM.Reference:6](#eamreference6---current-sources-and-what-they-support) | Current sources and what they support |
| [EAM.Reference:7](#eamreference7---qualified-returns-from-related-practice) | Qualified returns from related practice |
| [EAM.Sources:1](#eamsources1---professional-and-technical-sources) | Professional and technical sources |
| [EAM.Application - Cross-Pattern Applications](#cross-pattern-applications) | Follow one asset and its different choice in a constrained programme. |
| [Engineering Asset Management Principles Framework Sources and Edition Notes](#engineering-asset-management-principles-framework-sources-and-edition-notes) | Recover the source contributions and qualified specialist returns. |
| [EAM.Reference:8 - Framework boundary and revision](#eamreference8---framework-boundary-and-revision) | Find the scope, ordinary stops and reasons to reopen a result. |

**Part A - Outcomes and the Asset Information Basis**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [EAM.1 - Frame the Engineered Assets and Required Outcomes](#eam1---frame-the-engineered-assets-and-required-outcomes) | Stable | *Keywords:* single asset, asset System, portfolio, service, horizon. *Query:* "Which options should we compare for this asset or portfolio, for what service and period?" Establish the required service, applicable period, decision authority and any options the commission leaves open. | [EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability), [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis); [FPF A.1.SCR](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a1scr---finding-the-acting-or-changed-system) |
| 2 | [EAM.2 - Relate Assets to Strategy, Services, and Required Capability](#eam2---relate-assets-to-strategy-services-and-required-capability) | Stable | *Keywords:* strategy, service, stakeholder, required capability. *Query:* "What required contribution must the assets support?" Find where the recipient needs the service. If the level is open, vary supply. What could recipients still achieve, and where would delay or reduced service defeat their purpose even if work continued? Who can agree to a commitment or change? | [EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes), [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions), [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence); [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) |
| 3 | [EAM.3 - Establish the Asset Information and Configuration Basis](#eam3---establish-the-asset-information-and-configuration-basis) | Stable | *Keywords:* unit identity, configuration, effectivity, source applicability. *Query:* "Which information applies to this asset and comparison?" Which asset and time does each source cover? Which configurations fit the records together? Would the difference affect the answer or what we must commit to now? | [SYSE.13](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity); [EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes), [EAM.5](#eam5---assess-asset-condition-and-performance); [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) |

**Part B - Demand, Condition, Capacity, and Interdependence**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 4 | [EAM.4 - Assess Demand and Service Need for Asset Decisions](#eam4---assess-demand-and-service-need-for-asset-decisions) | Stable | *Keywords:* demand, components, drivers, coincident peak, scenario, forecast, service requirement. *Query:* "What service will be needed under the conditions that matter?" Construct compatible demand scenarios and distinguish their evidence from the mandated service. | [EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability), [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence); [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) |
| 5 | [EAM.5 - Assess Asset Condition and Performance](#eam5---assess-asset-condition-and-performance) | Stable | *Keywords:* condition, performance, diagnosis, exposure, forecast. *Query:* "What do observed condition and delivered performance support?" Check how and where each reading was taken and at what load. Which changes can you attribute to this asset? What does a forecast assume about future use? | [MNT.4](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance), [MNT.6](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response); [OPS.18](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops18---control-operating-quality-and-reliability); [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) |
| 6 | [EAM.6 - Assess Asset Capacity, Resilience, and Interdependence](#eam6---assess-asset-capacity-resilience-and-interdependence) | Stable | *Keywords:* capacity, bottleneck, resilience, shared dependency, usable reserve, recovery intervals. *Query:* "Can the assets support service during normal use and disturbance?" Derive lost contributions and follow available service and reserve through recovery. | [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions), [EAM.5](#eam5---assess-asset-condition-and-performance); [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability), [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) |

**Part C - Alternatives, Conflicts, Combinations, and Timing**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 7 | [EAM.7 - Generate Ways to Supply an Asset-Dependent Service](#eam7---generate-ways-to-supply-an-asset-dependent-service) | Stable | *Keywords:* acquire, modify, lease, service option, functional alternative. *Query:* "Which acquisition or change can provide the needed contribution?" Follow the required service back to a choice still open in design, location or supply. Vary that choice and compare what each way of providing the service would require. | [EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability), [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis), [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence); [SYSE.5](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) |
| 8 | [EAM.8 - Generate Maintenance, Renewal, and Retirement Alternatives](#eam8---generate-maintenance-renewal-and-retirement-alternatives) | Stable | *Keywords:* continue, maintain, renew, replace, retire, later intervention, horizon, residual value. *Query:* "Which continued-use or change option is worth considering?" How could each option keep the service available over the required period? When would work or alternative supply be needed? At a common comparison horizon, account for continued use or disposal, remaining value and obligations. | [EAM.5](#eam5---assess-asset-condition-and-performance), [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict); [MNT.6](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response), [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation); [FIN.6](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects), [FIN.7](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation); [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) |
| 9 | [EAM.9 - Compare Asset Alternatives and Reconcile Decisions When They Conflict](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) | Stable | *Keywords:* asset alternatives, lifetime consequences, conflicting choices, funding, service mandate, simultaneous work. *Query:* "Which asset alternative is supported, and what unresolved conflict remains?" Compare eligible asset alternatives and identify any conflicting service, funding or work condition and the decision needed to resolve it. | [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence), [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations), [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies), [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision); [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) |
| 10 | [EAM.10 - Compare Engineered-Asset Portfolio Combinations](#eam10---compare-engineered-asset-portfolio-combinations) | Stable | *Keywords:* capital allocation, indivisible options, portfolio, combination, shared work, joint consequences, service interruption. *Query:* "Can we combine these jobs, and which programme should we fund?" Check how the equipment would serve users during and after the work. Compare feasible programmes. | [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence), [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service), [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives), [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict), [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies); [FIN.9](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin9---compare-capital-investments-and-allocations); [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) |
| 11 | [EAM.11 - Time Asset Interventions and Manage Dependencies](#eam11---time-asset-interventions-and-manage-dependencies) | Stable | *Keywords:* whole outage, dependencies, calendar, preparation, contingency. *Query:* "Can the selected programme be completed while preserving service?" Fit preparation, shutdown, work, testing and restart around service commitments. Can the crew and any standby unit be ready together when needed? Reconsider earlier bookings if a job cannot fit. | [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence), [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict), [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations); [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation), [MNT.15](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work); [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) |

**Part D - Decisions, Outcomes, and Continuing Practice**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 12 | [EAM.12 - Integrate Specialist Results for an Asset Recommendation or Decision](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) | Stable | *Keywords:* recommendation, specialist result, decision, authorization. *Query:* "What supported answer is requested and who makes the asset decision?" Integrate applicable results and distinguish advice from authorization. | [EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes), [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict), [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations), [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies); [FPF A.6.F](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a6f---function-and-functional-precision-restoration-rpr-function), [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) |
| 13 | [EAM.13 - Track Realized Outcomes and Reconsider Asset Plans](#eam13---track-realized-outcomes-and-reconsider-asset-plans) | Stable | *Keywords:* realized outcome, variance, attribution, revision, changed premise. *Query:* "What has changed, and should the asset plan be retained or revised?" Compare obtained outcomes with the decision premises at the same scope. | [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis), [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision); [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph), [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) |
| 14 | [EAM.14 - Decide Whether and How to Change the Asset-Management System](#eam14---decide-whether-and-how-to-change-the-asset-management-system) | Stable | *Keywords:* roles, information flow, responsibility, management system, arrangement. *Query:* "What in the way asset work is organized could delay a decision or leave it unsupported? Could the same result take less work?" Compare feasible changes to responsibilities, information flow or support with keeping the current arrangement. | [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans), [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods), [EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture); [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures); [OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment); [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) |
| 15 | [EAM.15 - Decide Whether and How to Change Engineering Asset-Management Methods](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) | Stable | *Keywords:* Method, reusable operations, comparison, variant, trial, refresh. *Query:* "Should this way of making asset decisions be retained or changed?" Compare ways of answering the same asset question, including the effort of applying and maintaining them. | [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations), [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans); [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant); [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) |
| 16 | [EAM.16 - Deliberately Continue and Change Engineering Asset-Management Culture](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) | Stable | *Keywords:* culture, transmission, use, recognition, selection, retention, branch. *Query:* "Which asset-management practices are in use, and should they continue or change?" What evidence distinguishes receiving a practice, using it and continuing to use it? If a decision is due, compare keeping, changing or stopping the practice. When would separate rules help, and who could tell in time which one applies? | [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system), [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods); [FPF C.36.MC](../../FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture); [FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) |

# Engineering Asset Management Principles Framework Readme

## Practical entries

Start from the asset question the recipient needs answered. A question may concern one asset, several assets that supply a service together, or works that compete for money, access or specialists. Identify which choices are still open and who may make them. A common limit calls for programme comparison when the choices can affect one another under that limit. A supported comparison or a bound that already settles the question can go directly to the recipient. Use the Table of Contents for a known PatternID or a question beyond the worked uses below.

The CityWater amounts and conditions are constructed teaching inputs. The two full [Cross-Pattern Applications](#cross-pattern-applications) retain the engineering qualifications, service requirements and calculations behind the shorter uses below.

### EAM-ASSET - Compare continued use and change for one asset

- **Situation:** CityWater can keep pump D functioning under a supported policy, but replacement may give better value.
- **Question:** Which policy should the infrastructure committee choose for the required service and horizon?
- **First useful result or blocker:** A supported recommendation, or the service, engineering or economic uncertainty preventing it.
- **Start with:** [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) for the policies; [EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes) if the comparison is unclear.
- **Stop or return:** Sufficient advice can finish the inquiry. Return to the programme comparison when other permitted choices could change the local choice or its justification. A supported bound on their demand can establish that the local comparison already suffices.

The committee's value question differs from the maintenance question of which intervention supports continued functioning. If only a repair estimate is available, [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) first constructs the service policy: supported intervals, recurring duties, later work and ending. Its separate four-year example shows how an omitted year-three overhaul can reverse the comparison. A complete qualified policy can go directly to comparison.

[EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) uses the applicable condition and maintenance results to describe two complete policies: continued use with its initial intervention and recurring support, and replacement with integration and terminal value. [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) consumes those qualified alternatives and compares their consequences on the same basis.

In [APP-EAM-01](#eamapplication1---app-eam-01---one-asset-and-a-supported-value-comparison), at the example's 3% real rate, five-year present cost is about €5.080 million for continuation and €3.568 million for replacement. With the required service equal, resources available for either and no other difference that matters to the committee, the €1.512 million difference supports recommending replacement. The break-even annual cost of continued use is about €0.670 million: an applicable range of €0.95–1.05 million leaves the recommendation unchanged, whereas a credible €0.60 million could reverse it. Complete any costing that is due. For an optional estimate, weigh what it could change in the choice or its grounds against the work and delay.

Use [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) to give the committee a recommendation supported by the comparison and its conditions. The committee can then select a policy within its authority; maintenance and operating practitioners settle permissions for the work and return to service. If the request concerned only the maintenance response, an applicable MNT result could answer it. If D competes with other assets for funding or an outage window, take its two policies into the combination below.

### EAM-COMBINATION - Choose asset work under shared constraints

- **Situation:** CityWater's individually preferred asset options exceed the shared capital allocation.
- **Question:** Which complete programme supplies the required service within the funding and work windows?
- **First useful result or blocker:** A programme recommendation with a supported calendar, or the conflict preventing it.
- **Start with:** [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) for the combination. If the service is unclear, trace what users need to do and check what they have been promised (EAM.2 §4). Obtain any missing [asset alternative](https://fpf.tools/EAM.7:4). If the combination changes equipment duty or the supply available during an outage, [check the service again](https://fpf.tools/EAM.6:4).
- **Stop or return:** Finish with sufficient programme advice. A changed funding, service or work condition reopens the affected comparison.

Combine eligible policies over the same service horizon. For each programme establish which operations can serve several jobs if performed once. Then work out who could still receive the required service while the jobs are in progress and through recovery. Does the fallback rely on anything taken out of service? Check that funding and qualified crews will be available when each job needs them. One workable programme can answer a feasibility question. To recommend the least costly way to deliver the service, compare the other eligible programmes or establish a bound they cannot improve on. A policy that was preferable for one asset may lose that advantage.

The demand and capability comparison in [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) and [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) identifies North's wet-season shortfall: 1,100 m³/h required against 1,000 available. [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) supplies two qualified ways to add 200 m³/h at C, modification or leased service. Together with the supported A, B and D policies, these become the alternatives for [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) to reconcile and [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) to combine.

Under the €8 million capital limit and the other supplied limits, [APP-EAM-02](#eamapplication2---app-eam-02---the-same-asset-in-a-constrained-programme) finds the least-cost eligible programme: refurbish A and B, modify C, continue D. It uses €7 million capital, €0.50 million initial operating expenditure and €1.85 million annually; its present cost is €14.592 million. Replacing D as well would require €10 million capital. Leasing C instead makes D replacement affordable, but raises total present cost to €15.350 million. The individual D result therefore remains true under its own resource assumption, while the programme comparison favors continuation.

[EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) consumes the selected interventions and their whole outage durations. A on days 1–2, B on 3–4, C on 5–7 and D on day 8 fits the twelve-day window and the single team, restoring each asset before the next outage. It avoids the A/C and B/D overlaps that would breach the dry-window service minimum. Use [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) to send a programme recommendation with a supported calendar to the committee.

If a demand driver or shared dependency changes, [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) and [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) show how much service users may need and what the assets can still deliver. Check both against the service owed. A lower peak load may let us keep equipment previously due for replacement if we can still meet our commitments. For shared preparation or mobilization, [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) compares the costs and service of each plan and [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) checks whether the schedule would work. In §5.1 of EAM.10, one visit for P and Q brings the estimate from 4.0 to 3.8. That saves 0.2 against two visits if we could make them at 4.0 for the same service. Incompatible access windows can rule out the single visit.

A changed limit returns to the affected choice. If the funding board raises capital to €10 million, retaining the other premises, replacing D joins the preferred programme. If only seven days remain, the eight-day arrangement fails: the declared alternatives instead permit A refurbishment, B replacement, C leased service and D continuation. If D's engineering qualification fails, remove continuation before comparing programmes; cost savings cannot restore it. Each changed case is worked through in the full application.

### EAM-CHANGE - Reconsider a decision after a changed condition

- **Situation:** Observed service, condition or expenditure differs from a relied-on plan premise.
- **Question:** Does the difference change the plan, its explanation or the next decision?
- **First useful result or blocker:** A finding about the difference, a retained or revised plan, or the observation needed to answer the question.
- **Start with:** [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) for the outcome comparison; use [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) first if asset or configuration correspondence is unsettled.
- **Stop or return:** Report what the observations establish. If a decision is due, retain an adequate plan or reopen the affected choice. Make any required checks. Weigh what further optional inquiry could establish against its cost.

Suppose annual expenditure for the selected CityWater policy is €1.95 million against €1.85 million planned. [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) compares the same scope and interval. Applicable bills establish a €0.12 million tariff effect and show spending elsewhere €0.02 million below plan: 1.85 + 0.12 − 0.02 = 1.95.

If the tariff also applies to future bills, use it to update the price premise for [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) or [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) where it can change the next choice. It does not establish an equipment defect. If the comparison instead joins different units or configurations, [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) first resolves that mismatch. If C's work is complete but usable service falls below the wet-season requirement, return the service deficiency to [EAM.5](#eam5---assess-asset-condition-and-performance) and [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) and the applicable operating or engineering response. The cause can remain under investigation while a supported response is taken.

### EAM-PRACTICE - Improve how asset decisions are made

- **Situation:** Appraisals repeatedly fail or consume avoidable effort despite usable individual asset plans. The appraisals can also agree while overlooking an obligation or excluding a better plan.
- **Question:** Is the way we reach these decisions still adequate? If it needs changing, where should we start?
- **First useful result or blocker:** Supported advice about the arrangement, method or continued practice, or a result needed to decide.
- **Start with:** [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) for the working arrangement, [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) for the selection method, or [EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) for use and continuation among practitioners.
- **Stop or return:** Stop when the grounds settle whether to keep or change the arrangement, method or practice for this decision. Return to another part of the practice where the answer depends on it.

In [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system)'s appraisal office, mismatched station identifiers cause six hours of rework a week. A maintained correspondence and responsibility for returning mismatches would take twelve hours to establish and half an hour a week to maintain. Over ten comparable weeks, that is seventeen hours against sixty hours of continued rework, if the repair removes the mismatch. The comparison supports proposing the bounded repair; examine later appraisals to see whether it helps. Use [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) to establish the applicable unit correspondence. If assigned work exceeds available time under adequate existing responsibilities, [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) uses OPS to compare operating adjustments. If organizational responsibilities or decision rights must change, or agreed responsibilities must become workable, it uses [OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) to exercise an appraisal from request to usable result and an unmatched-unit return.

If the information is adequate but the selection rule fails, use [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods). Funding D, C and A in condition-priority order exhausts CityWater’s capital before B. A feasible programme exists, so funding individually preferred options in that order without reconsideration cannot guarantee finding one. Keep the first eligible combination, replacing it whenever another eligible one has lower present cost. This gives a minimum when the finite list ends. A bound ruling out anything cheaper may settle the choice sooner.

To check whether planners can finish in time, trace when inputs arrive and bound the time needed with their tools and skills. For actual effort and use, examine their work.

[EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) helps practitioners examine how the proposed instruction is passed on and whether others use or retain it. Distribution and teaching establish different facts from later appraisals using the method. Its existing branch example retains programme comparison for central planners with shared constraints and single-asset comparison for depot cases whose independence is established. For a depot decision, establish whether another permitted use of the shared resource could change the answer. A qualified bound may settle that locally. Where competing choices can change the decision, compare the relevant combinations.

## How to read and apply the framework

Begin with a pattern's Problem frame and Solution. Its worked case shows a minimally useful result and a consequential branch. Read its assurance questions, alternatives and source comparison to judge a more consequential use.

The methods draw on the sources below. The worked cases use assumed inputs. For an actual case, use evidence applicable to the asset’s condition and operation and to the costs in question. Establish any permission or change to a commitment from its governing terms or authorized decision.

## Citation

Cite: Anatoly Levenchuk, *Engineering Asset Management Principles Framework*, version shown above. For a particular contribution, add its PatternID and title. The framework was developed with AI-assisted authoring and review. Original text is reusable under the license above; cited third-party works are not relicensed.

# Engineering Asset Management Principles Framework Architectural Reference

## EAM.Reference:1 - The working problem and practical gain

Engineering asset management concerns the value obtained through engineered assets over time. A practitioner may need to compare the continued use of one pump, choose an interacting set of renewals, reconsider a service contribution, or improve the practice that makes those decisions. Asset count does not determine which of these questions is present.

An equipment register can identify property without explaining what service needs it. An alarm can justify investigation without deciding replacement. A project with attractive savings can consume the funding that a necessary programme needs elsewhere. A completed intervention can leave its promised service unestablished. Each difficulty calls for a result that a particular recipient can use.

This language helps the practitioner establish the required contribution, compare supported alternatives, reconcile their interactions and return the asset answer that was requested. The answer can be sufficient advice, a decision to retain an option, an authorized programme or a statement of the unmet condition that limits the requested answer.

An *asset* is considered here for the value its use can contribute. The governed objects are engineered assets, an interacting asset System and a portfolio of assets or interventions. A portfolio groups assets for management; evidence of functional interaction is still needed before treating it as one System. The framework governs decisions about their contribution, use and change, and the continuation of that decision practice. It leaves equipment diagnosis, design realization, protected maintenance work and service operation with their relevant Methods.

The name *Engineering Asset Management* identifies the engineered assets whose performance and upkeep are at issue. Enterprise Asset Management is a serious overlapping professional usage that includes maintenance, information and cross-functional practice. It is neither confined to software nor to large enterprises. Here the Engineering qualification states this language's subject; portfolio management names only one of its questions.

## EAM.Reference:2 - Forces and working distinctions

Decide which assets, participants and periods need to be considered from the service or choice at issue. A portfolio can contain technically independent assets whose interventions compete for one crew. A service can depend on assets outside the owner's portfolio. For each relevant whole, establish what its parts supply separately, where they depend on one another and which result they must obtain together. At the same asset boundary, a bound on available service can settle eligibility while a choice of interventions may need to preserve the timing or location lost in that bound. Carry the differences that can change the required decision or its grounds into the comparison.

Required service differs from observed demand and usable capacity. An installed unit differs from its description. A condition observation differs from diagnosis and a qualified forecast. An option differs from a selected programme; a forecast benefit differs from an obtained outcome.

A recommendation also differs from authorization. An analyst can answer a committee's request by giving the supported option, reasons and conditions. The committee separately makes the decision within its authority. A funding board may control allocations, a service authority may control delivery commitments, and maintenance or operating authorities may control work and resumption. Supplying a cost estimate does not grant any of those powers.

Retain what can affect the answer or its grounds. Carry out any checks due under the assignment. Existing evidence can be sufficient. Where a missing result matters, ask what an attainable inquiry could resolve and include obtaining, interpreting and maintaining its evidence, delay, disruption and displaced work in its burden. [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) supplies the general guidance for that choice.

## EAM.Reference:3 - Architectural Rationale

The sixteen contributions are related by the results they supply. The four parts help you find the contribution you need.

[EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes)–[EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) establish what asset contribution is being decided and which information applies. [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions)–[EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) assess service need, actual condition and performance, and capability under the relevant dependencies. When the demand basis is missing, [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) constructs a scenario from compatible observations and explicit driver changes; [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) receives its quantity, location, period and conditions. For an interacting asset system, [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) derives lost contributions from shared dependencies and follows service and reserve through recovery intervals. A clear existing result can enter directly into a later comparison.

[EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) and [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) generate materially different ways of obtaining or continuing the contribution. Acquisition, modification, maintenance, renewal, lease, changed use and withdrawal can compete at that scope. [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) connects the technically supported intervals of a continuing policy to its dated work, economic consequences and ending. [FIN.6](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects) and [FIN.7](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation) help estimate and value cash flows for the same service policy, perspective, dates and assumptions. [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) helps reconcile proposed decisions or identify the remaining conflict.

[EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) compares the full combination where allocations and interactions matter. It distinguishes technical prerequisites, shared resource limits and joint consequences, tracing the work through to service for each user. When one change makes another intervention unnecessary, reconsider the alternatives as well as their costs. [FIN.9](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin9---compare-capital-investments-and-allocations) shows how to estimate changes in cash flows and check funding at each commitment and payment. [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) uses operating and maintenance constraints to find a feasible schedule or identify what prevents one.

[EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) integrates the qualified inputs and distinguishes the advice requested from the asset decision made. [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) tests the retained plan against obtained outcomes and changed premises. The return may go to demand, configuration, engineering support, an option or its authority.

[EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system)–[EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) address three different continuing subjects. The management system arranges responsibilities, information flows and provision. A Method supplies reusable operations for obtaining an asset-management result. Culture concerns how participants continue or change a practice. Transmission, use, recognition, selection and retention each require their own evidence. A new application, a revised comparison rule and a teaching initiative can affect one another without becoming the same change.

Trace one proposed outage. Use the operating connections to find which users lose supply, the allocation and calendar to find which other jobs compete for funds or crew time, and the installation record to check which unit would be withdrawn. Check who may commit each resource and interrupt the service. A list of the plant’s parts alone cannot tell you all this. [FPF A.22](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22---structure-and-structural-views) gives guidance for selecting the constituents, actual relations and constraints needed for a particular structural question. [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) helps combine contributions from the different structures needed for the practice.

Maintenance can fully answer a maintained-functioning question for one asset or a fleet. EAM adds the question of value among asset options, including for one asset. Operations Management supplies a qualified account of service, demand, operating capability or coordination where needed. Systems Engineering supplies an applicable functional alternative or configuration account. EAM uses those results for the asset choice.

**Constituent actions in ongoing work.** While assessing an asset's service capability, interpreting a condition reading can constitute part of that assessment, and the assessment can constitute part of an ongoing renewal comparison. A changed service requirement can make a formerly acceptable reading inadequate for the comparison. Whoever makes the renewal comparison needs the measurement interpretation and service reasoning that connect the reading to the decision. [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) develops the capability question, and [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) retains the shared operating, financial and specialist constraints on the combination. If these connections are unclear, use [FPF B.1.5.EW](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b15ew---recover-how-constituent-actions-enact-encompassing-work) to recover how the reading interpretation participates in the ongoing assessment and renewal comparison, and which constituent operations are needed and who will perform them. Carry the conditions of the larger work through those connections: merely supplying a result for later use does not make an action part of that ongoing work. A good local condition result leaves the whole renewal choice open.

## EAM.Reference:4 - Recognition, assurance and ordinary stops

Recognition begins with the working cue: an estimate for the wrong unit, an alarm presented as a diagnosis, a forecast treated as a mandate, two feasible jobs that fail together, or a promised benefit treated as achieved. The relevant pattern identifies a useful first move.

Assurance follows the requested conclusion. For technical eligibility, apply specialist evidence or a bound that settles the equipment's contribution under the stated conditions. For a cost comparison, keep perspective, timing and horizon consistent and check which uncertainty could change the choice. For programme feasibility, test the service, resources and permissions the combination requires. A claim that the body chose a programme needs evidence of its authorized decision. To establish what then happened, follow the work and the service at the periods and for the recipients in the undertaking.

Use the checklists to see which contributions you can substantiate and which still need domain evidence. Complete information, a causal model, an optimizer or a new trial is unnecessary when the available supported result already answers the request. A smaller truthful answer remains useful when a stronger claim is unsupported.

The two common applications demonstrate conditional economic and allocation reasoning. Obtain the evidence the intended use requires about pump reliability, hydraulic behaviour or financial performance. Establish the authority for that use, including any required decision or permission.

## EAM.Reference:5 - Predictable mistakes, consequences and bias

When the question leaves the choice open, starting from “replace this asset” can hide a viable service or maintenance alternative. A decision to assess an already selected replacement calls for the assessment of that design under the actual terms. Ranking condition scores can spend money on a less useful programme. Unequal horizons can hide costs and remaining service value, and a risk allowance can count a response already included in the costs.

Use the correction that addresses the difficulty: restate the required contribution, compare qualified whole options, retain separate conditions or reconcile the complete programme. The CityWater cases show that an individually sound replacement recommendation can coexist with a different programme recommendation.

The process can still privilege those who fund or request a project. Identify whose service, work, access and future costs change. Do not silently turn an unpriced consequence into zero or a missing observation into evidence of no effect.

Using the language adds some comparison and coordination burden. Its benefit is a decision whose scope, conditions and consequences the recipient can understand. Retaining a supported option or correcting a small information mismatch can be the useful outcome. The appropriate depth depends on the decision, possible consequences and attainable evidence.

## EAM.Reference:6 - Current sources and what they support

The GFMAM Asset Management Landscape, third edition (2024), and IAM's *Asset Management — an Anatomy*, version 4 (2024), locate this work within broad professional asset-management practice. This framework develops methods and examples for selected concerns in that field.

Public ISO/TC 251 material locates the management-system relationship. NIST Handbook 135, 2025 edition, supplies dated cost and ending treatment, common horizons and choice under funding constraints. Its federal application conditions are not imported into CityWater. The water-planning guidance supplies the component and critical-period construction adapted in [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions); IAM's recovery treatment informs EAM.6. Corporate Finance supplies the developed cash, ending-valuation and joint-consequence operations used in [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) and EAM.10. Their qualified returns are identified below.

General evidence, comparison, information and cultural distinctions remain with FPF. The references identify the specific contributions and receiving uses. Use the relevant Method to obtain a qualified result for the actual asset case.

## EAM.Reference:7 - Qualified returns from related practice

A description tells the reader how a result may be obtained. Before relying on an actual return, match its subject, configuration, use, horizon or observation window, assumptions and limits to the receiving decision. An existing adequate return can be used directly. A changed subject or condition reopens the affected use.

| Supplying contribution | Result that can be used | Receiving asset question and return condition |
| --- | --- | --- |
| [Maintenance Engineering and Management (MNT)](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md), [MNT.4](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance) and [MNT.6](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response) | A qualified condition account and supported maintenance response. | [EAM.5](#eam5---assess-asset-condition-and-performance) and [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) use the particular diagnosis, duty and policy. A new mechanism, changed duty or unsupported horizon returns to the supplying question. |
| [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) and [MNT.15](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) | Whole intervention/return demand and applicable shared-provider coordination. | [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) and [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) use complete work and service implications. A changed protection, readiness, resource or return condition reopens feasibility. |
| [Operations Management (OPS)](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md), [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units), [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) and [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) | A bounded service account, capability comparison and operating coordination result; OPS.11.1 supplies the operating model when needed. | [EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability), [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions), [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) and [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) match population, service unit, configuration and time. [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) uses operating adjustments within existing responsibilities and authority. A capacity bound alone does not establish a schedule or reliability probability. |
| [OPS.18](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops18---control-operating-quality-and-reliability) | The applicable service, quality or reliability evidence component of an operating decision. | [EAM.5](#eam5---assess-asset-condition-and-performance) uses that evidence at its stated population and window. The operating decision is not a general certificate of asset condition. |
| [Systems Engineering (SYSE)](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md), [SYSE.5](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) and [SYSE.13](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) | A qualified functional/bearer alternative or configuration identity and effectivity basis. | [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) and [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) use the particular option and unit correspondence. Intended allocation differs from realized capability; a changed interface or configuration reopens applicability. |
| [Organization Change Engineering (OCE)](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md), [OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) | A tested, condition-qualified organizational ability to obtain a contribution, or the missing condition and next repair. | [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) uses the return when organizational responsibilities or decision rights must change, or agreed responsibilities must become workable. Match the intended result, participants, work, observation window, retained support and limits. Information correction stays with [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) and operating coordination within existing responsibilities with OPS. |
| [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) and [FPF C.36.MC](../../FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture) | Reusable-variant/provenance guidance and applicable distinctions for Method-related cultural work. | [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) and [EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) use the needed contribution. Preserve the difference between a proposed appraisal rule, its desk calculation and evidence of identified practitioners using its operations on stated occasions. Continued use needs evidence from the later occasions claimed. |
| [Corporate Finance (FIN)](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md), [FIN.6](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects), [FIN.7](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation) and [FIN.9](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin9---compare-capital-investments-and-allocations) | A dated incremental financial account, valuation under the stated ending premise, and a comparison of cash flows and funding for the whole programme. | [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) matches asset/configuration, service policy, perspective, dates, price/rate and relevant tax/financing assumptions. [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) uses the whole combination and common baseline. Revise the affected estimates if a later intervention, the horizon, the ending, the effect of combining jobs or a funding date changes. Check with [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) that the funded plan can deliver the service. |
| Responsible local service, engineering, finance and decision authorities | The required contribution, eligible policies, cost basis, funding allocation and scope of the decision. | [EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability), [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict), [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) and [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) use those answers. A missing action-changing result remains explicit. |

[FPF A.1.SCR](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a1scr---finding-the-acting-or-changed-system) supports clear use of the actual subject and its descriptions. [FPF A.6.F](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a6f---function-and-functional-precision-restoration-rpr-function) and [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) support interpretation and evidence responsibility; [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal)/[FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) support comparison and useful inquiry; [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) supports qualified measurement; [FPF A.22](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22---structure-and-structural-views) supports selecting the relevant constituents, relations and constraints for a structural question; [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) supports simultaneous-work reasoning; B.1.5.EW helps recover how constituent actions enact encompassing work and which conditions must hold across that connection; [FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) supports cultural continuation and change. Their general Methods remain at their own sources.

## EAM.Reference:8 - Framework boundary and revision

The framework covers value-oriented decisions about engineered assets and the practice that makes them. It can be used for one asset, an interacting System or a portfolio.

Use a sufficient direct answer from another discipline when it already resolves the question. Equipment diagnosis, design realization, financial valuation, operating control, organizational change and protected work retain their own competence, evidence and authority requirements. EAM integrates their relevant returns for the asset decision.

The sixteen PatternIDs identify continuing problem contributions. Their numbers provide addresses. A reader can return directly to the pattern whose premise or result has changed.

Revisit an asset result when its service requirement, demand, configuration, engineering qualification, option, cost basis, allocation, calendar or authority changes enough to affect the answer. Revisit a practice result when the actual provision, reusable operations, participants or evidence of use changes. Preserve a still-applicable result; investigate the changed question.

A new source edition or an attractive technology can suggest a question without proving a better Method. Compare what changes for the same use, what the evidence supports and the whole burden of obtaining and maintaining the result. Report a proposed trial as a proposal, an obtained result as obtained, and a cultural observation at the population and occasion it actually covers.

For source qualifications, citation and edition information, see the [Sources and Edition Notes](#engineering-asset-management-principles-framework-sources-and-edition-notes).

## EAM.Reference:End


# Part A - Outcomes and the Asset Information Basis

## EAM.1 - Frame the Engineered Assets and Required Outcomes

> **Type:** Method
> **Status:** Stable

### EAM.1:1 - Problem frame

Use this pattern when an asset decision lacks a clear service or value question. A pump has become expensive to maintain, an asset register has been completed, or a replacement budget is available, but the practitioner still needs to establish what the choice should achieve.

Identify the decision and the question entrusted to the recipient. Establish the asset or service concerned, the relevant period, and who may choose or change the arrangement. Where the commission asks for alternatives, determine which policies for obtaining the service are open. A commission to assess an authorized replacement can be complete when its service and conditions are established. Reuse an adequate existing framing.

A single asset can need this work. When the question is only how to maintain an already selected function, use the applicable maintenance guidance directly.

### EAM.1:2 - Problem

Ownership, a register boundary and a functional boundary often differ. One pump can serve several areas; a group of assets can share a budget without operating as one System. Beginning from the accounting list can therefore omit a service dependency or include equipment irrelevant to the decision.

Another mistake begins with a favored action. Calling the question “replace the pump” hides whether the needed outcome could be obtained by maintenance, a different operating arrangement, shared service or withdrawal of an obsolete contribution.

### EAM.1:3 - Forces

A narrow boundary makes comparison manageable, while a missing dependency can reverse the answer. Current users, future users and those funding the asset can value different outcomes. A short horizon can conceal renewal costs; a remote horizon can invite unsupported forecasts. Select the boundary and precision needed for the actual decision.

### EAM.1:4 - Solution

Name the recipient and the requested result. If you have only a register or a budget, trace a listed unit or proposed expenditure to the service it could affect. Read the operating plans and commitments in force to find what is due and what those responsible can still change. Take any consequential gap or dispute to them. Distinguish advice about options, a choice among them and authorization to act. For advice, identify the decision or other work the advice should support. A comparison can equip the recipient to advise someone else. A supported recommendation can complete the assignment.

Identify the engineered asset, interacting asset System or portfolio. State the service it contributes to, the receiving population and the conditions that matter. Use actual unit and configuration identifiers where differences can change the answer. A portfolio is a management grouping; establish functional interaction separately when the comparison relies on it.

Establish what service is owed to whom and on what authority. Find out which change in the service or its provision would matter to those affected and what they would give up for it. Check what funding each option could use after allowing for existing commitments. Name who can change each consequential commitment or allocation. Do not treat a proposed improvement as an existing obligation.

Use the comparison period and perspective the assignment specifies. Where the period is open, start with the time the service is required. For continuing service, try an endpoint at a planned renewal or review. Can you account for the remaining service, costs and obligations under each alternative ([EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) §4.3)? If you cannot yet account for these consequences, extend the analysis or state what remains uncertain. If the required duration of service is uncertain, compare the periods supported by plans to end or renew the service. Take a disputed service commitment back to whoever can settle it. Trace what must work together to deliver the service and who bears the consequences. State whose costs, service, risk and continuing burden matter. Include an outside dependency when changing it could alter eligibility, preference or the grounds the recipient needs: power supply, a shared standby unit, access, disposal or a receiving service can matter even outside ownership.

Write a short framing that identifies the assets, use, desired result, horizon and material constraints. It can be ordinary prose. Keep uncertainties that matter to the question, its answer or the grounds the recipient must give. Use [EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability) for an unclear service contribution and [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) for an unclear information basis.

Stop when the framing allows the recipient to ask or answer the intended asset question. Reopen when the service, asset boundary, horizon or actual decision scope changes.

### EAM.1:5 - Archetypal Grounding

Consider CityWater's pump D. The maintenance practitioner can recommend an initial intervention costing €0.50 million to support continued functioning under the supplied duty and five-year maintenance policy. The infrastructure committee asks a different question: should D continue under that policy or be replaced, given the same service and comparison horizon?

A useful framing is: compare D's supported five-year continued-use policy with replacement for its contribution to East's water delivery, using the stated cost perspective, technical qualification and actual funding and outage conditions. This is enough to compare continued use and replacement of D in [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) and EAM.9. Assess other assets where their service, funding or outage conditions affect that choice.

If the other commitments leave enough funding for either local option under every permitted allocation, the funding test can be settled for D alone. If the options for A, B and C can change which choice for D is eligible or preferred, extend the comparison to the relevant combination under EAM.10. The other eight stations matter through their continuing service contribution; their inclusion in the utility's register does not require eight additional investment analyses. The common CityWater applications provide the complete constructed premises.

### EAM.1:6 - Bias-Annotation

The party requesting the investment can dominate the framing. Ask which service users bear a loss, whose continuing work increases and which costs fall outside the requesting department. Include those parties through the consequences that matter.

### EAM.1:7 - Conformance Checklist

From the framing, trace the requested result back through the recipient’s use to the asset and period in question. If more than one reading fits, would they call for different assessments? Which service is owed, which improvement is sought and what funding is available? Can the analyst explain how each material dependency affects eligibility, the choice or its justification, including a service both options must provide? Could any omitted dependency change one of those conclusions?

### EAM.1:8 - Common Anti-Patterns and How to Avoid Them

If comparison is entrusted to the practitioner, an assumed replacement can exclude better ways of supplying the service. Recover the contribution and the alternatives the decision maker may choose. If replacement is a given decision and the question concerns its feasibility, use that decision as a premise and report any conflict that affects its implementation.

Using asset count to separate maintenance from asset management misroutes both a fleet maintenance question and a single-asset value question. Select by the decision being made.

### EAM.1:9 - Consequences

The next analysis can use a shared question and stop at a useful answer. Some apparent investment problems become maintenance, operating or service decisions. The boundary can remain provisional where a missing dependency matters; the practitioner reports that limit instead of giving an unqualified recommendation.

### EAM.1:10 - Architectural Rationale

Framing comes from the use of assets because that use determines relevant value, performance and alternatives. A register-first or budget-first approach remains useful for information and constraints but cannot select the decision's purpose.

### EAM.1:11 - SoTA-Echoing

For deciding what to compare for an engineered asset, select a service-and-value question with a stated recipient, horizon and material dependencies. Adopt the proportional decision reasoning in IAM's *An Anatomy of Asset Management*, version 4, July 2024, decision-making and life-cycle investment discussion ([pp. 72–75](https://theiam.org/media/5615/iam-anatomy-version-4-final.pdf#page=72)). Adapt it in the Solution by identifying the requested answer before expanding the asset or information boundary. A decision about one asset can still depend on funding or service shared with other assets.

A serious alternative is to begin by preparing or refreshing the broader asset-management plan. GFMAM's *Asset Management Landscape*, third edition, June 2024, section 3.4 ([pp. 35–36](https://gfmam.org/sites/default/files/2024-06/GFMAM_AM_Landscape_v3.0_English_2024.pdf#page=35)), supplies that planning comparator. Such a plan is useful when the organization needs to settle its connected activities, rather than one already bounded option choice. Where the comparison is already bounded, extend it only to the assets and dependencies that could change the answer or the grounds the recipient needs. The selected framing retains the consequential dependencies with less preparatory work. Reopen the framing choice when an omitted dependency changes an option's eligibility or value, the decision maker asks for a wider plan, or a changed service or horizon makes the narrow question insufficient.

### EAM.1:12 - Relations

[EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability) relates outcomes to service and capability; [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) establishes the information needed for the chosen boundary. [MNT.1](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt1---identify-the-maintained-system-use-and-permission-boundary) supplies maintained-use facts, while [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) supplies an operating service and commitment account. [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives)–[EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) use the resulting asset question. [FPF A.1.SCR](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a1scr---finding-the-acting-or-changed-system) supports boundary recovery and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) supports a sufficient answer at proportionate effort.

### EAM.1:End

## EAM.2 - Relate Assets to Strategy, Services, and Required Capability

> **Type:** Method
> **Status:** Stable

### EAM.2:1 - Problem frame

Use this pattern when a desired outcome has been translated directly into an asset purchase or renewal, or when an existing asset's continuing contribution is unclear. A concern about reliable water delivery has become “buy another pump,” but the practitioner still needs to check whether the present arrangement falls short and what, if anything, would close the gap.

Begin with the receiving service and show how the asset could contribute to it. Return the supported outcome–service–capability relationship and any gap that changes the option choice. A supplied local service mandate can be enough.

### EAM.2:2 - Problem

An asset can be technically effective without serving the current purpose. Conversely, an important service can depend on several assets whose individual records do not explain their joint contribution. Broad strategic language leaves those relations unresolved and can make a familiar construction appear necessary.

### EAM.2:3 - Forces

Long-term outcomes guide investment while immediate commitments constrain what can change now. An asset can support several services with competing priorities. A detailed model can expose a missing dependency, but excessive tracing can delay a decision already supported by a simple relationship.

### EAM.2:4 - Solution

State the desired outcome and its recipient. Distinguish an aspiration from an adopted objective or service obligation. Follow the recipient’s work to the point where it needs the service. If a commitment applies, recover its terms. To propose a level of service, start with what reaches the recipient or what a comparable operation uses. Vary the quantity, quality, timing or continuity of supply where they affect the outcome. Compare what the recipient could achieve under each combination. If work stalls, try supplying what that step lacks in time to use it. If the supply suffices, where would a reduction or delay defeat the purpose? Propose a level that could serve that purpose and test it under the conditions the recipient faces. Take a proposed undertaking or change to those authorised to agree it. Specify who needs service, where, under what conditions and for how long, in enough detail to compare the options.

Describe the contribution needed to supply that service. Use quantities and conditions where they matter: flow at the delivery point, usable storage, response time or an available operating interval. A count of installed assets is not itself that contribution.

Relate the contribution to possible assets or arrangements. One contribution can require several interacting Systems, and one asset can support several contributions. Preserve the actual dependencies instead of forcing the relationships into a one-to-one hierarchy. Use [SYSE.5](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) when the bearer or allocation alternatives need engineering development.

Compare the needed capability with an applicable account of the present arrangement. Identify the consequential gap and its evidence. A supplied qualified result can be used directly; otherwise obtain the specific service or engineering result required. Separate a known shortfall from an uncertain forecast.

If the choice of means is open, test whether the proposed asset is needed. A different provider, a shared service, an operating change or a permitted change in demand may supply the contribution. If the commission asks whether a specified arrangement can work, evaluate it on its own terms. A decision to change those terms belongs to the party with that authority.

Give the supported answer about the required contribution. For a specified arrangement, this can settle whether it will serve. When alternatives are needed, identify what matters to generating or comparing them. Reopen when the service, outcome priority or a relied-on capability changes.

### EAM.2:5 - Archetypal Grounding

CityWater's North area requires at least 1,100 m³/h in the wet season, while the supplied account supports 1,000. The gap is 100 m³/h of delivered service. The two shortlisted C options each add 200: a modification or a leased service. Both therefore meet the quantity requirement, subject to their technical and operating qualifications.

The useful relationship is from the water-delivery requirement to additional usable service capability, then to those alternative arrangements. The extra 100 above the minimum can matter as margin, but it is not proof that every contingency is covered.

If an authorized demand-management arrangement could reduce the wet requirement to 1,000 without an unacceptable loss, it would be another alternative. A planner's desire to reduce the requirement does not amend CityWater's water-service mandate; its issuing authority must make that decision.

### EAM.2:6 - Bias-Annotation

Internal objectives can omit losses experienced by customers or another service area. Trace the contribution to the actual recipient and identify whose outcome changes. Do not assume that a locally favorable utilization or accounting measure represents the service's value.

### EAM.2:7 - Conformance Checklist

Check the proposed level of service in the recipient’s work. Identify what each party has promised. Check whether the arrangement can supply the service, including contributions needed together. Identify individual contributions where the decision depends on them. A verified joint service test can suffice for an order about the service as a whole. Trace each shortfall to the service level used and the evidence of supply. Which part is established for present service, which is forecast and which depends on a change still being proposed?

### EAM.2:8 - Common Anti-Patterns and How to Avoid Them

A line from “strategy” to a purchase request does not establish the missing contribution. State the service and capability relation.

Treating installed capacity as delivered service hides configuration, access and network constraints. Use a qualified operating or engineering result.

### EAM.2:9 - Consequences

The practitioner can generate alternatives against a concrete need and identify assets whose contribution is no longer required. A missing relation becomes a bounded question, while unrelated strategic analysis can remain outside the current task.

### EAM.2:10 - Architectural Rationale

This pattern connects outcomes to engineering capability because asset ownership is only one way of obtaining a contribution. It retains the strategy and service decisions with their actual sources and makes the engineering allocation a separate question. That structure supports both new investment and continued-use decisions.

### EAM.2:11 - SoTA-Echoing

For deciding which asset contribution a strategic or service need requires, select an explicit comparison between the required service and a qualified present capability, and, where alternatives are sought, compare ways of meeting any shortfall. Adopt the bounded service and commitment result from [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) and adapt the functional-organization and bearer comparison in [SYSE.5](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) to this asset question. The Solution therefore keeps the required contribution separate from the first proposed purchase and preserves many-to-many dependencies where they matter. A shortfall shows what must change in the service under the current terms. It can leave the choice of provider or asset open.

A serious starting alternative is to trace the investment through the organization's strategic asset-management objectives. GFMAM's *Asset Management Landscape*, third edition, June 2024, section 3.1 ([pp. 29–30](https://gfmam.org/sites/default/files/2024-06/GFMAM_AM_Landscape_v3.0_English_2024.pdf#page=29)), provides that strategic-alignment comparator. The source connects investment to organizational objectives without prescribing a one-to-one hierarchy of objectives and assets. For each option under consideration, establish the service it could actually deliver. Adapt that alignment by asking what service must change before treating an aligned project as necessary. The extra effort is one explicit service/capability comparison where adequate results already exist. It can expose a different bearer or demand option that an objective-to-purchase shortcut misses. The trade-off is that this local result does not settle competing strategic priorities; obtain that decision from its responsible source when it can change the asset choice. Reopen the comparison when that priority, the service mandate or a relied-on capability changes, or when an option cannot be distinguished without a more detailed allocation analysis.

### EAM.2:12 - Relations

[EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes) supplies the asset question; [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) qualifies demand and [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) compares capability. [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) develops alternatives. [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) supplies service and commitment facts; [SYSE.5](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) supplies functional-organization and bearer alternatives. [FPF A.6.F](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a6f---function-and-functional-precision-restoration-rpr-function) supports function-like claims when their meaning requires restoration.

### EAM.2:End

## EAM.3 - Establish the Asset Information and Configuration Basis

> **Type:** Method
> **Status:** Stable

### EAM.3:1 - Problem frame

Use this pattern when a choice depends on matching asset, condition, cost and intervention records. Two records have the same station label but concern different installed units, or a proposal uses a description that no longer applies.

What does the recipient need to establish or choose from these records? Reuse an adequate current basis. Otherwise, for the condition, work or cost in question, check which unit and period the record covers. Compare the configurations still consistent with the evidence, including possible combinations of changes (§4). Do they support the same answer? If you must commit now, is there a choice that works across them? Return a usable basis for the assets in question, with unresolved matches and their consequences.

For practice with record dates, installed state and quotation validity, use [the first-use task](#eam341---first-use-with-two-quotations).

### EAM.3:2 - Problem

A station code, serial unit, design variant and configuration description can share a convenient name while denoting different things. Combining them can attach an old condition account to new equipment or price a modification of a configuration that is not installed. Requiring a complete database before any choice creates the opposite problem: useful work waits for irrelevant information.

### EAM.3:3 - Forces

Stable identifiers support continuity while changing configuration changes applicability. More data can improve the answer but adds collection, reconciliation and maintenance work. A missing match can block one option without blocking the whole asset question.

### EAM.3:4 - Solution

Start with the claim or choice the records must support. For an observation, quotation or proposed intervention, read which asset and location it covers and what installed parts and connections it assumes. Compare those assumptions with what was or could be in place at the time in question. Use [SYSE.13](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) when identity, description edition or effectivity needs a fuller account.

For each relied-on record, recover its subject, source and applicable interval. Distinguish what was designed, observed, installed or proposed. A current database entry is evidence only to the extent that its source and maintenance support the claim being used.

Match the condition and performance observations to the actual unit, duty and measurement basis. Match the intervention proposal to the installed constituents and interfaces. Match costs to that same scope and horizon. State any correspondence used to join records with different identifiers.

Resolve conflicting records at their sources. A later timestamp alone does not make a record more applicable. An inspection, installation record or responsible specialist's reconciliation may settle the conflict. Preserve a known mismatch rather than averaging incompatible values.

Which configurations fit the records you can rely on together? If none does, return to the inconsistent dates or identifications. Give only findings that have a separate basis until you settle the conflict. Uncertainties that make little difference separately can change price or eligibility in combination, for instance when replacing two components together requires a different interface. Do the grounds for each remaining configuration give the same answer to the commissioned question? Distinct prices can all meet the specified budget. Report the conclusion the evidence supports across those configurations. To commit before identifying the configuration, compare what you must order or reserve now under each possible configuration. Try the same commitment across them. At each later choice, group all the cases still possible by what the participant choosing then can tell in time, including decisions or observations passed on by others. Try the same response throughout each group. Check that the plan works through to completion on time after every possible outcome. Different affordable quotations can require incompatible early choices. If the answer or its required grounds still depend on the configuration, resolve the difference or give the conditional answer. Carry out any prescribed verification.

Return the information needed for the choice in a form its recipient can inspect. A small table can suffice. Identify the configuration, duty or source change that would reopen it. An enterprise data-model redesign belongs in [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) only when that arrangement is the recurring problem being addressed.

#### EAM.3:4.1 - First use with two quotations

Use this practice when you can read asset and supplier records but still need to distinguish a record's date, the installed state and the time for which a price applies. Keep your first answer before reading the explanation and discussion. The figures and dates below are constructed teaching inputs.

**Make a first attempt.** C-07 has had drive configuration V2 since time 8; its installed state is confirmed for the required decision time 15. Quotation Q1 was issued at 12 and covers V1. A separate, unwithdrawn Q2 was issued at 6 and expressly covers the required V2 modification, service and appraisal horizon; its commercial terms remain valid until 20. Neither quotation is treated as a successive edition of the other. Which quotation can support the modification-cost claim at 15, and why? Record any correspondence or fact you cannot yet establish.

Choose an available edition containing [Use a record for one configuration-dependent claim (SYSE.13:4.4)](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse1344---use-a-record-for-one-configuration-dependent-claim), including its uncertain-time explanation, and keep that copy available for the exercise. Read that bounded fragment with your attempted answer in view. Return here with the supported installed state, the quotation's subject and conditions, and the period needed by the decision. Use the rest of [SYSE.13](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) if another configuration question requires it.

**Compare your reasoning.** Q2 supports the specified cost claim at 15: it covers the actual V2 modification, the needed scope and the applicable commercial period. Q1 remains a quotation for V1 despite its later issue date. Q2's issue before installation does not prevent it from describing the later installed configuration. If the installed version is uncertain, use a record or inspection that identifies this unit’s configuration. If the quotation’s coverage is uncertain, use its terms or seek clarification from the supplier. Keep the cost conditional while either uncertainty matters. A quotation alone does not establish future service performance; independently applicable water-demand information remains usable.

Where your reasoning differs, check the configuration, dates and costs each argument covers. Keep an independently supported answer and revise any conclusion that lacks grounds. Then try the following changes before reading their discussions.

**Changed time.** The decision is now required at 21. Configuration and work scope are unchanged, and no renewed Q2 terms have been supplied. What remains supported?

**Discussion.** Q2 no longer supplies a valid price for the required time. Obtain applicable terms or leave the cost conditional. The installed-state account and independently usable demand information remain valid.

**Uncertain installation time.** For this separate variation, return to the decision at 15. Replace both the original installation-time premise and the confirmation of V2 at 15 with evidence of exactly one transition from V1 to V2 at a time τ in [14,16]. No independent evidence establishes the configuration at 15. Q2 covers only V2 and remains valid until 20. Can it now supply an unconditional cost?

**Discussion.** Its commercial period fits, but V2 at 15 is not established. Keep Q2's cost conditional until evidence establishes the relevant state or another applicable cost result covers the remaining possibilities. Q1's existence alone does not supply such a result. Where a requested conclusion is supported for every admissible state, retain that conclusion with its information limit; these inputs do not establish that condition for the Q2 price.

Use the same reasoning on one of your own records, stating what the available source supports and what would reopen the match. Comparing an answer with this discussion can guide correction; it does not establish independent ability on new material. If the remaining distinction is unclear, obtain competent feedback on that step before relying on an unsupported match.

### EAM.3:5 - Archetypal Grounding

In a constructed C modification case, the station register names C, the installation record identifies serial unit C-07 with drive configuration V2, and a vendor estimate prices modification of V1. The estimate cannot yet supply C-07's modification cost or feasibility.

The practitioner asks the supplier whether the proposed modification and price cover C-07/V2, giving the installed configuration and required service. An applicable estimate closes that gap. If V2 needs another interface, confirm that the quoted price and timing still apply or obtain the changes. The water-demand account can remain usable throughout this repair.

If the discrepancy concerns only an old descriptive label and the source records establish that both labels denote the same installed state, record that correspondence and reuse the estimate. No new asset or design variant is created by the label difference.

### EAM.3:6 - Bias-Annotation

Well-maintained records tend to make their assets easier to compare, which can disadvantage poorly documented sites. Treat missing evidence as an information limit rather than automatically poor condition. A vendor or asset owner may also describe scope in the way most favorable to its proposal.

### EAM.3:7 - Conformance Checklist

Can observations, price and intervention be matched to the relevant configurations, including combinations still permitted by the records? What follows for the actual or proposed use, and what remains uncertain?

### EAM.3:8 - Common Anti-Patterns and How to Avoid Them

Using the latest record without checking its subject can replace applicable evidence with an unrelated revision. Match identity and effectivity first.

Completing every register field before giving advice burdens a decision that may need only one configuration fact. Select information by its use.

### EAM.3:9 - Consequences

The practitioner can combine records without silently changing their subjects. Some options remain conditional while others can be compared. Keeping the basis current costs work, so its detail and refresh conditions follow the decisions that depend on it.

### EAM.3:10 - Architectural Rationale

The information basis is organized around the receiving decision. It relies on configuration guidance already available in Systems Engineering and supplies the asset-specific joins needed for condition, cost and intervention comparison.

### EAM.3:11 - SoTA-Echoing

For deciding whether a condition observation and intervention estimate apply to the same installed asset, adopt the decision-specific configuration basis in [SYSE.13](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity): identify the unit, distinguish it from its descriptions, and establish their applicability under the relevant conditions. Adapt that result in the Solution by joining condition, proposal and cost only where the asset choice needs the correspondence. Check a disputed match with the source of the estimate. Keep findings supported independently of that match.

The serious broader alternative is a maintained configuration baseline within an integrated asset-information arrangement. GFMAM's *Asset Management Landscape*, third edition, June 2024, sections 5.4–5.5 ([pp. 66–69](https://gfmam.org/sites/default/files/2024-06/GFMAM_AM_Landscape_v3.0_English_2024.pdf#page=66)), supplies that organization-wide information/configuration comparator. Reuse such an arrangement when it already supports the needed match. Establishing or repairing the whole arrangement first can be worthwhile for repeated decisions, but its existence or a current-status label cannot settle the match between this unit and its estimate. The selected local reconciliation puts effort into the answer-changing gap and preserves its evidence for reuse; it accepts less coverage of unrelated assets. It does not relax applicable configuration-control requirements. [SYSE.13](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) supplies the identity and effectivity distinctions, while the professional source describes the wider maintained capability; establish the actual state from evidence about the unit at the relevant time. Reopen the comparison if an installation or source revision invalidates a match, an unresolved difference can change the option, or repeated reconciliation costs make a shared information repair the better answer under EAM.14.

### EAM.3:12 - Relations

[EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes) selects the concern. [EAM.5](#eam5---assess-asset-condition-and-performance) uses matched observations; [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) and [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) use applicable proposals; [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) checks the results before decision. [SYSE.13](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) governs the needed configuration basis, and [MNT.4](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance) supplies condition content with its measurement and duty conditions.

### EAM.3:End

# Part B - Demand, Condition, Capacity, and Interdependence

## EAM.4 - Assess Demand and Service Need for Asset Decisions

> **Type:** Method
> **Status:** Stable

### EAM.4:1 - Problem frame

Use this pattern when an asset choice depends on how much service will be needed, where and when. Average demand can fit current capability while a seasonal peak, protected service group or changing use makes an option inadequate.

Begin with the service question and distinguish current commitments from forecasts. Return the demand scenarios relevant to the choice, the service levels being considered and any that already bind the provider. If an existing demand assessment answers the question at the relevant boundary and period, use it. Construct a new account when its missing basis could change the asset choice.

### EAM.4:2 - Problem

Demand totals hide timing, location and service differences. Forecasts can be treated as commitments, while existing commitments can be dismissed as optional scenarios. A plausible forecast may conceal which observation, population or loss allowance produced the number. A large forecast model can also obscure a simple known shortfall.

### EAM.4:3 - Forces

Underestimating demand can leave service inadequate; overestimating it can commit resources to unnecessary capacity. Better forecasts cost time and data work. Uncertainty matters through the options or claims it could change, not merely through the width of a reported interval. A useful component account must preserve the period and boundary in which its quantities can be combined.

### EAM.4:4 - Solution

#### EAM.4:4.1 - Fix the service question and reuse an adequate answer

Identify the service result, recipients and relevant horizon. Use the applicable undertaking or the proposal from EAM.2 to specify quantity, quality, timing and location. Establish the source and authority of any commitment. [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) can supply the operating service and commitment account.

Separate an authorized requirement from a forecast of use. A known seasonal commitment can be compared directly with the applicable capability. Further forecasting is useful when the choice depends on a missing or uncertain demand premise. Keep a protected-service or peak requirement explicit even when average consumption is lower.

#### EAM.4:4.2 - Construct an applicable observation basis

Choose the boundary at which demand will be compared with asset contribution. For a water district, distinguish water delivered to users from water entering the district: distribution losses make the quantities different. For a transport service, trips requested, passengers carried and vehicle movements likewise need a stated relation.

Recover present use, unmet requests and committed future use. Establish whether the observations cover the relevant users, place, period and operating conditions. Rationing, failure or inaccessible capacity can suppress recorded delivery. If unmet need matters to the question, use an existing estimate or bound when it suffices. To build one, look for intended users missing from the records and for limits on how much service recorded users could obtain or when. Match refused or partly filled requests to retries and deliveries before counting the shortfall in the period concerned. Where the records cannot show what users would have taken, compare use in a similar period without the restriction or ask those affected what they needed and when. Check which differences limit the estimate and retain any remaining uncertainty.

Separate components whose drivers or possible interventions differ. Household use, other use and losses may be useful for a water decision. Reconcile their sum with the total on the same boundary and interval. If they disagree, investigate the mismatch that could affect the choice. To estimate losses from compatible inlet and customer measurements, account for transfers, other uses and changes in storage over the same interval. The residual may estimate losses; an unexplained discrepancy between incompatible meters cannot be assigned that meaning.

Keep the observation and its limitations available alongside the component account. More detailed segmentation is useful when it changes an option or the needed forecast.

#### EAM.4:4.3 - Vary drivers and form coherent scenarios

For each material change, explain how it affects a component: more users, different use per user, a new industrial commitment, changed losses or a shared environmental condition. Apply that change to the appropriate base. For example, a 10% increase in household use changes the household component. Adjust district losses or industrial use only if their own drivers warrant it.

Combine component values for conditions that can occur together in the period being compared. Several site maxima can occur at different hours; weather can also make formerly separate peaks coincide. Where timing matters, construct a common-period profile or obtain the applicable specialist account. Preserve location, service class and quality conditions that a total could conceal.

Form an unchanged-policy baseline before crediting a proposed demand-management measure. Describe a measure's affected users, expected effect, delivery conditions and cost as an alternative for EAM.7. Use its reduction only in the scenario where those conditions hold. Does another asset option itself change demand? Follow the same users and any previously excluded users through the access, price and reliability each option would offer. Compare the resulting loads as well as performance on any fixed obligation. A proposed service reduction remains subject to the relevant authority.

Compare a demand estimate with the precise service promise and the capacity available in the same period. A supported upper bound within deliverable capacity settles the load comparison if service can reach the users in time. A single attainable demand that the provider must meet and no available response could cover refutes a guarantee. Even if each demand could be met separately, check that the provider can choose a feasible response with the information and resources available at each commitment. A bound formed from peaks that cannot coincide need not give such a demand. To establish a shortfall for a particular day, rule out adequate supply in every situation still possible for that day. A lower bound on demand above the greatest possible supply suffices. For a risk target, use an adequately supported distribution or bound on the frequency of exceedance.

A more elaborate forecast is needed when an important dependency, changing population or response to price, weather or restrictions cannot be supported by the simple account. Construct or obtain the forecast for that boundary and those periods. Retain the combinations of drivers, uncertainty and limits relevant to the decision. Use those conditions to compare the asset options against the forecast.

#### EAM.4:4.4 - Return the demand and the premise that could change it

Compare the constructed demand with the contribution being considered, including losses, coincidence, storage and operating conditions through applicable relationships. Return quantity, recipients, location, period, drivers and uncertainty conditions to [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) and EAM.7. Keep the source of an authorized commitment distinguishable from the evidence for a forecast.

Give the comparison when it suffices. Complete any commissioned forecast or measurement. If a necessary premise remains open, say what it prevents you from concluding. Undertake additional forecasting or measurement when its attainable answer can change the choice or warranted claim enough to justify its burden and delay. When an observation changes a relied-on driver, [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) returns to this account and the affected capability or alternative; unchanged components can remain usable.

### EAM.4:5 - Archetypal Grounding

#### EAM.4:5.1 - Use a supplied requirement

In CityWater, North's dry-window minimum is 700 m³/h and its wet-season minimum is 1,100. Current usable capability is 1,000. An annual average of 800 would not establish adequacy for the wet season: the deficit is 100 m³/h at that required time. Both shortlisted C arrangements add 200 and pass this quantity comparison under their supplied qualifications.

Now suppose a new forecast suggests 1,250 in a later period. That forecast is not automatically a revised mandate. The practitioner reports that the current 1,200-capability option would fall short by 50 under this scenario and identifies which service or investment decision would use it. A sufficiently credible and consequential scenario can warrant another option without inventing a new commitment.

#### EAM.4:5.2 - Build the scenario from its components

In a separate constructed district, Westbank, compatible observations of an unrestricted critical hour give 1,000 m³/h at the inlet: 600 for households, 300 for other users and 100 losses. The case supplies compatible measurement coverage and the loss estimate. Proposed usable capability at the same inlet is 1,200 m³/h; required quality is unchanged.

| Component at the common critical hour | Observed base, m³/h | Scenario assumption | Scenario demand, m³/h |
| --- | ---: | --- | ---: |
| Household use | 600 | 10% more use on the same service basis | 660 |
| Other use | 300 | No material change | 300 |
| Losses | 100 | Qualified future estimate of 140 | 140 |
| Total at the inlet | 1,000 | Sum of compatible components | 1,100 |

The calculation is 600 × 1.10 + 300 + 140 = 1,100. It leaves 100 m³/h of contribution available within the proposed capability. A separate, supported estimate of 150 for new industrial demand at that inlet during the same hour gives 1,250 and exceeds capability by 50. The industrial addition is counted once: it was absent from the 300 base.

If the industrial maximum occurs at another hour, the practitioner obtains the other components for that hour before forming its total. Adding unrelated maxima would not establish the peak. If the original 1,000 observation was rationed, the unrestricted baseline first needs an applicable estimate of suppressed use.

A proposed leakage measure may reduce the scenario's losses from 140 to 80. With the industrial addition, the total would then be 660 + 300 + 150 + 80 = 1,190. [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) can compare that measure with added supply, using its cost and evidence of achievable reduction. The ten-unit margin exists only while the assumed reduction, coincidence and other contributions remain supported. Treating the proposed 80 as the unchanged-policy loss estimate would hide the intervention that makes the option work.

### EAM.4:6 - Bias-Annotation

Observed delivery favors users who currently receive service. Consider excluded or suppressed demand when it changes the intended outcome. Demand reduction can move burden onto users whose interests are absent from the investment meeting.

### EAM.4:7 - Conformance Checklist

Trace each estimate from its observations through the assumed changes in demand. What service has the provider undertaken to supply? Do the component sums share a boundary and period, with suppressed use and coincidence addressed where they matter? When a forecast crosses capacity, is a load above capacity attainable under the terms of the promise, or does only the upper estimate cross? Can a bound already settle the decision? Are the unchanged-policy baseline, proposed measures and any probability used adequately supported?

### EAM.4:8 - Common Anti-Patterns and How to Avoid Them

Comparing average demand with peak capacity can answer the wrong question. Compare the proposed or promised service with usable capacity at the same place and time. When the answer depends on use, check the loads that can occur together there and then against that capacity.

Using forecast demand as an authorized obligation silently changes the decision. Preserve the forecast's evidence and let the relevant authority decide any commitment.

Crediting a proposed reduction in the baseline conceals the option needed to produce it. Keep its effect with its implementation conditions and burden.

### EAM.4:9 - Consequences

Asset alternatives can be sized and timed against a need whose construction is recoverable. Some expansion proposals become unnecessary, while a local or seasonal deficit becomes explicit. Changing one driver can reopen the affected scenario without rebuilding adequate observations.

### EAM.4:10 - Architectural Rationale

Capacity is judged relative to a receiving service. [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) supplies the demand construction and its conditions; [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) determines what an asset arrangement can deliver, and [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) compares ways to close the gap. Keeping forecasts, commitments and proposed measures distinct supports both a direct known-requirement comparison and adaptation when the demand basis changes.

### EAM.4:11 - SoTA-Echoing

Choose the least burdensome supported comparison that distinguishes the asset options. [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) supplies measurement and uncertainty distinctions; [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) supplies the service and commitment account. If usable capacity falls short of an agreed peak, refining the annual average cannot establish compliance at that peak.

The Environment Agency, Natural Resources Wales and Ofwat's *Water resources planning guideline*, updated 16 June 2026, [§§6.1 and 6.4.1–6.4.3](https://www.gov.uk/government/publications/water-resources-planning-guideline/water-resources-planning-guideline#section-6--developing-your-demand-forecast), develops component demand, the observed baseline, critical periods and assumptions before additional measures. EAM adapts that contribution in the component reconciliation and driver construction above. For each change, revise only the components it affects. Keep the reduction due to a proposed measure with the option that would achieve it. The Westbank values and calculation in §5.2 are constructed here.

A full specialist forecast is preferable when the relevant dependencies or uncertainty cannot be supported by the component comparison in §4.3. Request its result for the actual asset boundary and decision horizon. Reopen the method choice when new observations invalidate a driver or range, a changed period reveals a consequential peak, or the decision needs a fuller forecast. The water-planning source's jurisdictional duties and planning horizon remain with that source.

### EAM.4:12 - Relations

[EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability) supplies the service contribution and its source. [OPS.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) supplies operating commitments and populations. [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) consumes the scenario's quantity, place, period and conditions to compare capability; [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) uses its gap and qualified demand-management possibilities to develop alternatives. [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) returns changed observations or commitments to the affected part of this account.

### EAM.4:End

## EAM.5 - Assess Asset Condition and Performance

> **Type:** Method
> **Status:** Stable

### EAM.5:1 - Problem frame

Use this pattern when condition observations or service performance can change an asset decision. A warning appears on a dashboard while the asset continues delivering service, or apparently good availability conceals deterioration.

Start with the claim the decision needs. Return an applicable account of observed condition, its supported interpretation and the service consequence. Reuse an adequate maintenance or operating result instead of commissioning another assessment.

### EAM.5:2 - Problem

Condition, delivered performance and future failure are different claims. A vibration increase can be real without identifying its cause or remaining life. Successful service during one interval can coexist with a condition that requires intervention. Aggregating them into a single health score can hide the reason an option is eligible or unacceptable.

### EAM.5:3 - Forces

Earlier interpretation can improve response while false signals cause unnecessary work. More observations can clarify deterioration but impose access, analysis and delay costs. The useful resolution depends on the asset choice, duty, consequences and time available.

### EAM.5:4 - Solution

Identify the asset, installed configuration, required functioning and decision horizon. Recover the condition account from [MNT.4](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance) when available. Check the measurement location, method, units, operating state, observation window and relevant limitations before comparing values.

Keep observed, inferred and forecast claims separate. State what changed in the observations, what the applicable diagnostic evidence supports and what future-duty assumptions a forecast requires. If the decision depends on the mechanism, use the applicable diagnostic evidence or obtain the further qualified diagnosis it needs. An alarm can trigger the inquiry.

Recover the relevant service-performance evidence. The useful content from [OPS.18](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops18---control-operating-quality-and-reliability) might be an affected population, observed loss, quality result or reliability evidence, together with the observation period and the basis for judging the result. Check whether the comparison used a specification, a service target, a promise to recipients or a statistical limit for detecting change. Check the condition evidence separately before drawing a conclusion about the asset’s condition. Locate each reading in the service system. To attribute a system reading to one unit, trace which contributions can reach the observation point during the interval. Could a change elsewhere leave that reading unchanged while the unit’s contribution differs? If so, look for a separate observation, an established isolation of the other contributions or a model that relates them to the reading. With a model, vary the unit’s contribution and the others together within the operating limits. Keep the combinations consistent with the readings and their accuracy. Attribute only what holds for that unit across the remaining combinations. If none fit, recheck the model, operating state and readings. Retain what the reading establishes about the service even if attribution remains open.

Relate condition and performance to the proposed options. Identify what contribution is at risk, the consequence of delay and the supported intervention effect. Distinguish a condition ranking from risk: risk additionally depends on the exposure, uncertainty and consequence needed for this decision.

Reconcile apparent disagreements before drawing a stronger conclusion. A change in sensor, load or reporting population can explain a discontinuity. When no adequate correspondence exists, retain separate accounts and state the claim they cannot jointly support.

Return the supported interpretation and its implication for [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) or EAM.8. Obtain any evidence the order or procedure requires. Seek further evidence when its attainable result could change the option, response or justified claim enough to warrant the full burden. If the existing condition assessment answers the recipient's question, provide it and finish the inquiry. Estimate remaining life only when that further answer is needed.

### EAM.5:5 - Archetypal Grounding

In the constructed D case, the supplied maintenance account identifies abnormal increasing vibration under comparable duty. A separate specialist diagnosis and policy qualification support the initial intervention and five-year continued-use policy under stated conditions. Those are distinct premises; the vibration observation does not establish the policy by itself.

Suppose the operating record also shows delivery meeting the service requirement during the observed month. The practitioner can report both maintained service during that month and abnormal condition needing the supported response.

If later inspection finds a different structural defect outside the policy's qualification, the EAM practitioner removes D continuation from the eligible alternatives. Under the unchanged limits, FFLR is the only remaining combination that fits (EAM.Application §2). It includes refurbishment of A and B, leased service for C and replacement of D. A continued green service dashboard does not restore the invalid engineering support.

### EAM.5:6 - Bias-Annotation

Easily measured signals can dominate attention while poorly observed failure mechanisms are neglected. State what the measurements covered, including the assets, operating conditions and periods observed. A predictive model's apparent precision can also disguise a duty change or insufficient evidence for its receiving use.

### EAM.5:7 - Conformance Checklist

What do the records establish about the unit, its configured duty or the service supplied by the enclosing system? Where the decision uses their connection, what establishes it for this configuration and period? Does the supported consequence change the proposed option or its qualification?

### EAM.5:8 - Common Anti-Patterns and How to Avoid Them

Interpreting a health score as a remaining-life date gives an unsupported forecast. Recover the model and duty assumptions or report the narrower condition result.

Interpreting current service success as proof of sound condition ignores deterioration. Keep the condition and functioning claims separate.

### EAM.5:9 - Consequences

The asset decision can use the available evidence without overstating it. Some options become conditional or ineligible; some investigations are unnecessary for the bounded answer. Remaining uncertainty is visible at the claim it limits.

### EAM.5:10 - Architectural Rationale

The pattern joins condition and performance at their asset consequence while leaving diagnosis, measurement and operating decisions with their supplying practices. A single score is convenient only when its construction and intended use preserve the distinctions the choice needs.

### EAM.5:11 - SoTA-Echoing

For deciding what the available condition evidence implies for an asset option, adopt the separation of observation, interpretation and forecast in [MNT.4](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance), and use the applicable service-evidence component of OPS.18. The Solution matches those claims to the actual unit and duty before using them in eligibility or consequence reasoning. For continued use, check that the diagnosis and the proposed operating policy cover the condition observed under the intended duty (§5).

A serious technical alternative, when the asset choice needs a life forecast, is to fit a degradation model and project time to a supported failure criterion. The NIST/SEMATECH *e-Handbook of Statistical Methods*, [section 8.4.2.3, “Fitting models using degradation data instead of failures”](https://www.itl.nist.gov/div898/handbook/apr/section4/apr423.htm), supplies an established regression-based comparator and its physical, measurement and model assumptions. It is useful where that relationship and future-duty transfer are supported; a vibration trend by itself does not supply them. Adapt this modeling route when an obtainable life forecast could change the asset policy or timing. If existing evidence already settles the comparison and no life forecast is due, a new fit adds data and validation work the decision can spare. The trade-off is a supported option implication with no independently derived remaining-life date. The handbook and [MNT.4](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance) describe methods. A forecast for the asset also needs evidence for its failure threshold and expected duty. Reopen the choice when the diagnosis, duty or policy qualification changes, or when a forecast's expected decision contribution justifies the work of establishing its applicable model and evidence.

### EAM.5:12 - Relations

[EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) establishes the information match. [MNT.4](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance) supplies condition interpretation and [MNT.6](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response) diagnosis and intervention content. [OPS.18](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops18---control-operating-quality-and-reliability) supplies the relevant operating evidence. [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) assesses consequences and capability; [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) uses the account in asset alternatives. [FPF A.10](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) and [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) support the relied-on evidence and measurement claims.

### EAM.5:End

## EAM.6 - Assess Asset Capacity, Resilience, and Interdependence

> **Type:** Method
> **Status:** Stable

### EAM.6:1 - Problem frame

Use this pattern when an asset option must meet demand through a particular arrangement, outage or disruption. The total installed rating appears sufficient, but the needed contribution depends on shared assets, access, timing or recovery.

Begin with the service criterion and one applicable capacity bound. Return the supported capacity and consequence account, including the condition that makes a proposed option fail. A simple calculation can be sufficient. Develop the dependencies and recovery intervals when they determine what service remains available.

### EAM.6:2 - Problem

Nominal ratings can be added even when the assets cannot supply the same service together. A fallback can rely on the same failed provider as the asset it is meant to replace. Normal-load adequacy and a successful isolated-outage calculation can then conceal loss of several contributions together.

Recovery also changes the answer over time. Enough stored reserve for one interval may be exhausted before another asset becomes usable. A single final recovery time hides that intermediate service failure.

### EAM.6:3 - Forces

Reserve capability and recovery provisions cost resources while protecting a specified service. Pooling can improve utilization but create common dependencies. More elaborate models can improve a consequential assessment, but unsupported detail cannot establish a probabilistic reliability claim.

### EAM.6:4 - Solution

#### EAM.6:4.1 - Establish the contribution being tested

Recover demand, required service, configuration and horizon. Keep quantities and time units compatible. [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) can supply scenario demand and its place, period and driver conditions; [EAM.5](#eam5---assess-asset-condition-and-performance) can supply the applicable condition concern. Use [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) or a specialist result to distinguish nominal capability from usable contribution.

State where the service must be delivered and which population or function it protects. An aggregate spare capacity elsewhere is useful only if the arrangement can deliver it where and when needed. Begin with a supply or load bound that the available inputs support.

#### EAM.6:4.2 - Derive the disturbance from actual dependencies

Work back from each delivery point through the equipment and support needed to keep it supplied. Compare the paths for different units and their backups against the installed connections and operating arrangements. Follow shared power, control, providers, access, storage or another asset's functioning to the service they enable. Explain which contributions cease, degrade or remain usable when a selected dependency is lost. Include a common dependency even when it crosses the portfolio's ownership boundary.

Test a fallback under the same disturbance. Which support does it still need? Count its contribution only while its power, control, connections and other necessary support are available. Independence from this failure is a claim about those dependencies (§5.2). Statistical independence needs separate evidence.

Choose adverse conditions for the decision being made. An assessment of one loss can settle a question confined to that loss. For a service promised across a range of disturbances, establish which calls on the same reserve can coincide and which conditions require different allocations. Follow changes of demand and recovery through the period for which each recipient is owed service.

Compare the alternatives under the disturbance and service criterion they must meet. An alternative may remove a dependency or introduce a new one. If whoever controls the reserve must commit it before knowing which call will arrive, try the allocation against the calls still possible at that time. To guarantee the service, there must be an allocation that works across those calls, or timely information and authority to act differently when needed. Finding a successful allocation after each outcome is known leaves that question open.

#### EAM.6:4.3 - Follow service through recovery

Divide the disturbance into intervals at which demand, usable contribution or restoration changes. Use times to usable service, including the necessary access, work, testing and return conditions. A repair-completion estimate alone may omit the time before the contribution can be used.

For continuous service, cover each interval’s shortfall. Where flows add, a constant shortfall times its duration gives the reserve volume needed. Check the delivery rate and amount available after simultaneous uses. Carry the remaining reserve forward.

Credit replenishment only when its route, rate, timing and operating conditions are supported. If flows or demand vary materially within an interval, refine the intervals or obtain an appropriate time-dependent result. A total-volume comparison alone cannot establish pressure, quality or other delivery conditions.

**When can we afford a break in service?** Establish whose interruptions count together and whether the limit applies to a single outage or to total lost time. Join adjacent intervals of continuous loss. Where an interruption is allowed, choose when and for whom to use the reserve. For each allocation carry forward time already lost in the covered period and the duration of any continuing outage. If the agreement limits the loss in any period of a given length, retain when each break began and ended. As the period moves, count only the part of each break that still falls inside it. Work back from later needs with the remaining allowance. Try placing the permitted breaks at different times. For each such plan count the deficits that must still be covered between breaks, using the rates, storage and replenishment for those intervals. Check that supply can reach each recipient in time. Keep enough in the right places for that continuation and test whether earlier needs can still be met. While calls are uncertain, identify who can commit the reserve. Try one allocation for all the calls that participant cannot yet tell apart (§4.2). Carry the resulting stock and interruption times through each possible outcome. At each later decision, identify who can act and what they can tell by then. Keep each participant’s response the same wherever their information is the same. Check that the responses work together. If a later obligation cannot be met, try a different response or go back to an earlier allocation. For a guarantee, keep a plan only if it works through the entire period on every permitted course. Before ruling out the asset arrangement, show that no permitted allocation can meet the service undertaking.

**When can we interrupt service again?** Suppose the agreement sets a maximum total time without service for a user in any period of a fixed length, with equality allowed. The service has met that limit so far. Slide the period forward. During a break, each minute lost adds a minute and at most one minute of earlier loss drops out. Between breaks the total can only fall or stay the same. So for finitely many breaks, check the period ending at each return to service and at the end of the assessment if service is still interrupted. Count each user's lost time once even when several assets fail together.

Suppose we plan one break of fixed length and service will continue until it starts. If it began now, when would service return? Take the period ending then. How much time does this break occupy within it? If that alone exceeds the limit, no start will do. Otherwise subtract it from the allowance. The earlier loss still in the period must fit in the remainder. If the earlier loss is too large, find how much of it must drop out. Count that much lost time from the oldest end of the period, skipping time in service. Move the left end to the instant the required amount has dropped out. The right end now tells us when service must return at the earliest. Count back the length of the break to find the first start that meets this limit. Later starts also meet this limit while service continues until the break. Check access, recovery deadlines and limits on individual outages separately ([EAM.11 §4](https://fpf.tools/EAM.11:4)). If another break intervenes, calculate again.

#### EAM.6:4.4 - Compare remedies and return the conditions

Compare additional capability, demand changes, sequencing, reserve, another fallback or changed recovery. Preserve burden and lost service moved to other users. An option that meets this scenario becomes a qualified candidate for the asset comparison, with its costs and remaining conditions.

Obtain a hydraulic, electrical, structural or stochastic result when that relationship determines the answer. Specify the arrangement, disturbance, required service and intervals it must address. A supported specialist result can replace an inadequate simple bound without restarting unrelated parts of the assessment.

Return the service envelope, failed scenario or precise missing result to [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service)–[EAM.10](#eam10---compare-engineered-asset-portfolio-combinations), and the relevant outage and recovery conditions to EAM.11. Stop when the receiving question is answered. Reopen on changed demand, dependencies, recovery support or operating conditions. Passing the selected scenarios supports only their stated scope.

### EAM.6:5 - Archetypal Grounding

#### EAM.6:5.1 - A sufficient outage and buffer bound

CityWater's North area has 1,000 m³/h usable capability before C is modified and needs 700 during the dry work window. Removing A's 200 leaves 800; removing C's 300 leaves 700. Each isolated outage passes the quantity bound. Removing both leaves 500, a 200 m³/h shortfall. Their individual feasibility therefore does not justify simultaneous work.

In an additional constructed variant, an independently qualified usable buffer contains 400 m³ and can cover that deficit at the required delivery conditions. The arithmetic gives 400 ÷ 200 = two hours. It cannot support a three-hour combined outage without another qualified contribution. The two-hour limit uses the qualified volume and delivery rate. Tank size alone cannot establish either, and water quality requires its own evidence.

After the selected 200 m³/h addition, normal North capability is 1,200 against the wet minimum of 1,100. To assess a loss of station, power or control, use a scenario or model that includes that loss.

#### EAM.6:5.2 - Shared failure and different recovery intervals

A separate constructed water system must continuously deliver 400 m³/h. Two units each supply a qualified 250 m³/h but share one feeder. An independent third source supplies 100 m³/h. Usable stored reserve is 300 m³, with delivery qualified for the deficits considered here.

A feeder loss removes both 250 contributions. One returns after one hour and the other after two. During the first hour, only 100 m³/h remains, so preserving service requires (400 − 100) × 1 = 300 m³. The reserve is exhausted at one hour. During the next hour, 250 + 100 = 350 m³/h leaves another 50 m³/h deficit. The arrangement fails the continuous-service requirement despite normal capability of 600 m³/h.

Adding another pump on the failed feeder would give no replacement flow until power returned (§4.2). Now consider a qualified additional 250 m³/h supply that can operate independently of this feeder loss and is usable after half an hour. The example assumes that its support and connection remain available.

| Interval after loss | Available contribution, m³/h | Required reserve rate, m³/h | Required reserve volume, m³ |
| --- | ---: | ---: | ---: |
| 0–0.5 h | 100 | 300 | 150 |
| 0.5–1 h | 350 | 50 | 25 |
| 1–2 h | 600 | 0 | 0 |

Before the first feeder-dependent unit returns, required reserve is 150 + 25 = 175 m³. The initial 300 therefore covers the stated intervals, leaving 125 m³; no replenishment is assumed. From one hour, the available contributions meet the 400 requirement. The added supply is a feasible response to this constructed scenario, to be compared with other supported remedies and their burden.

If the same feeder loss disables the added supply, establish when it can return. Return alongside the first unit at one hour preserves service. A later return leaves a gap once storage runs out. If it is independent but becomes usable only after 1.5 hours, the first hour exhausts storage and the next half-hour has a 50 m³/h deficit. Independence alone therefore does not establish timely service. Earlier availability, a further usable 25 m³ of reserve, a different restoration arrangement or another supported alternative could change that latter result.

Before relying on this calculation, establish the dependencies and the time to usable service for the system in question. The case establishes neither the probability of feeder loss nor the hydraulic feasibility of an unexamined network. [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) and EAM.8 compare the supported remedy; [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) must retain its half-hour availability and restoration conditions in the time arrangement.

### EAM.6:6 - Bias-Annotation

Average service can hide a severe local loss. Inspect the protected population or location used by the decision. Dependency data can also overrepresent documented technical links while omitting access, providers or decisions that affect real recovery.

### EAM.6:7 - Conformance Checklist

Are demand and usable capability compared under the same conditions? Have the lost contributions and the reserve’s rate, amount and competing uses been accounted for while the disturbance lasts? Does the service conclusion combine these intervals for the recipients and period named in the undertaking? Is the assumed time to usable service supported well enough for that decision? Can whoever allocates the reserve make that choice with the information and authority available in time? If one allocation fails, could another use the permitted interruption differently?

### EAM.6:8 - Common Anti-Patterns and How to Avoid Them

Adding nameplate ratings can overstate joint capacity. Determine what service the assets can deliver together.

Calling unused capacity “resilience” leaves the protected disturbance unknown. State the loss or demand scenario and test what remains deliverable.

Using final restored capacity to cover an earlier deficit hides interrupted service. Follow the contributions and remaining reserve through the intervening intervals.

### EAM.6:9 - Consequences

A failed allocation can call for a different use of the reserve. An unavoidable shortfall calls for a change to the provision or the undertaking. The account shows which dependency or restoration premise changes the result, so the affected alternative or timing can be reconsidered. It remains conditional on the modeled service, dependencies and evidence.

### EAM.6:10 - Architectural Rationale

The same arrangement supplies normal service and responses to disturbance. Recovering its dependencies constructs the scenario; interval comparisons establish its service consequences. [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) and specialist models supply applicable capacity reasoning, while EAM relates that result to asset choices and recovery conditions. A necessary bound and a sufficient supported scenario have different reach.

### EAM.6:11 - SoTA-Echoing

For a named outage, first use the qualified capacity/service reasoning in [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) and an applicable supply or duration bound. If an upper bound on how long the available supply could cover the deficit falls short of the required duration, rule out that proposal under the stated supply conditions (§5.1).

[IAM Anatomy v4, §7.5.6, pp. 66–67](https://theiam.org/media/5615/iam-anatomy-version-4-final.pdf#page=66), relates disturbance to the extent and duration of service loss and recovery objectives. [GFMAM Landscape v3, §3.9](https://gfmam.org/sites/default/files/2024-06/GFMAM_AM_Landscape_v3.0_English_2024.pdf#page=45), distinguishes asset and organizational resilience. The dependency and recovery construction above adapts those concerns to an asset choice: trace which contributions a single failure could interrupt together and when each replacement could actually supply the service.

For consequential water-network relationships, extended-period hydraulic analysis is a stronger alternative. The US EPA's [EPANET capabilities and hydraulic modeling description](https://www.epa.gov/water-research/epanet) covers pressure, flow, tank levels and controls. Obtain such a result when deliverability or changing network behavior remains unqualified. Reuse an applicable existing result where available.

Use a bound when it settles the service question. When the answer depends on which contributions can fail together or return at different times, trace those dependencies and compare the service available in each interval. Neither substitutes for an unresolved hydraulic relationship or failure-probability estimate. Reopen the choice of method when controls, demand, reserve delivery or restoration conditions change the answer beyond the current model's reach.

### EAM.6:12 - Relations

[EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) supplies demand and [EAM.5](#eam5---assess-asset-condition-and-performance) the condition concern. [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) and EAM.8 use a required contribution or recovery alternative; [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) and EAM.10 use the resulting service and dependency constraints. [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) consumes the interval-specific outage and recovery conditions. [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) supplies qualified capacity reasoning, and [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr) supports compatible quantities and uncertainty.

### EAM.6:End

# Part C - Alternatives, Conflicts, Combinations, and Timing

## EAM.7 - Generate Ways to Supply an Asset-Dependent Service

> **Type:** Method
> **Status:** Stable

### EAM.7:1 - Problem frame

Use this pattern when a needed service contribution has become a proposal to acquire or modify an asset. A team has a preferred machine, supplier or design, but materially different ways of obtaining the contribution could change cost, risk or feasibility.

Distinguish the required service contribution from the asset or provider first proposed to supply it. Show how the proposed arrangement or alternatives could supply that contribution and what each would require.

### EAM.7:2 - Problem

Searching only within the familiar equipment category can exclude sharing, leasing, reconfiguration or demand change. The opposite mistake lists attractive concepts without showing how their contributions could be realized. A vendor's availability claim then substitutes for an applicable engineering answer.

### EAM.7:3 - Forces

Ownership can provide control while creating continuing support and exit burdens. Shared or leased service can reduce initial capital while adding dependency and recurring cost. A technically novel arrangement can improve value but require evidence and integration work that the decision window cannot support.

### EAM.7:4 - Solution

Recover the required outside contribution, recipients, conditions and horizon from [EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes) and EAM.2. Compare the proposed or existing arrangement with the service commitments and operating constraints. Trace the service back to a point where it could be supplied differently. Keep the required performance and access there. Treat the equipment, its location and who provides it as possible choices wherever the terms leave them open. If the asset is specified, look for a choice still open in its design or supply.

Vary that feature while preserving the required service. If ownership is optional, who else could supply the required contribution where and when the service needs it? Compare modifying or buying an asset, redistributing capacity, sharing a provider, leasing the service or changing demand where permitted. What changes in the way the service is supplied? A change of supplier name alone leaves the architecture intact.

Describe how each option could work. Identify the asset or provider, integration with the present arrangement, interfaces, access, support and changes to operation. Use an applicable [SYSE.5](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) result when functional organization and bearer allocation determine the option. Obtain subject-specific engineering where physics or other specialist constraints decide feasibility.

State the realization conditions and consequences for the same required service. Include procurement and integration time, interruption, continuing cost, dependency, reversal and exit. Identify what remains uncertain, including whether a proposed interface is compatible.

Compare the set with the incumbent or a no-build response. Explain why withdrawal, demand change or another contribution is included or excluded in this case. If an option requires amending a service commitment, identify the separate decision on the amendment and whether the competent authority has made it.

If asked for one workable way to supply the service, a qualified option can suffice. For a comparison, return enough materially different alternatives to apply [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict). For an open search, stop adding options when the likely gain no longer warrants the work. For a claim that this is the least costly way to supply the service on the terms being compared, cover the full range in the claim or show why the options left out could do no better (EAM.10). For a promising option that cannot yet be used, identify the dependency that still lacks support.

### EAM.7:5 - Archetypal Grounding

CityWater's wet-season North requirement exceeds the present 1,000 m³/h capability by 100. The shortlisted C modification and leased service each add a qualified 200. The modification requires €3 million initial capital and €0.20 million annually; the leased service requires no initial capital and €1.20 million annually, under the supplied five-year terms.

The alternatives differ in funding, continuing cost, realization time and dependence on the service provider. The lease can free capital for D replacement, while its recurring cost changes the whole portfolio comparison.

If the proposed leased service has no applicable evidence for the required connection and delivery conditions, it remains conditional. A quotation and a nominal pump rating do not establish that service. The practitioner asks for the needed engineering result.

### EAM.7:6 - Bias-Annotation

A procurement channel can narrow the set before the asset question is answered. Supplier information can favor purchase or service contracts according to commercial interest. Preserve the costs and dependencies borne by the asset owner, the operator and the service users.

### EAM.7:7 - Conformance Checklist

Do the alternatives give genuinely different ways to meet the service obligation? If a change in demand allows the service to be supplied with a different asset contribution, establish how the change can be made and whether the original obligation still holds. A contractual capacity requirement continues to apply until it is effectively changed. For each option, match the contribution the service needs to what the arrangement could supply. Which condition would rule it out? Are the continuing consequences visible, and which candidates are still awaiting a decisive result?

### EAM.7:8 - Common Anti-Patterns and How to Avoid Them

Three bids for effectively the same arrangement can conceal a missing service alternative. Challenge the bearer assumption before counting options.

Treating a service contract as removal of engineering dependence hides the provider and interface conditions. State the contribution the provider must deliver and the evidence needed to support reliance on the provider and the interface.

### EAM.7:9 - Consequences

The comparison can reveal a lower-capital, more reversible or otherwise valuable alternative. Some concepts remain conditional, and more engineering may be required for a consequential choice.

### EAM.7:10 - Architectural Rationale

The pattern separates desired contribution from physical or contractual form. This lets the decision maker compare engineering and financial consequences across alternatives. It complements [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives)'s policies for existing assets. Acquisition is one possible starting point.

### EAM.7:11 - SoTA-Echoing

For finding materially different ways to obtain an asset's required contribution, adopt SYSE.5:4.1's joint development of functional organization, bearers, interfaces and realization conditions. Adapt it to the receiving asset comparison by retaining the alternatives whose capital, continuing burden, service or dependency differences can change the choice. Even options that deliver the same service can draw on different funds or commit them at different times (§5). The Solution therefore establishes the contribution before fixing ownership or a particular construction.

In specification-led acquisition, hold an already justified asset arrangement fixed and compare designs or suppliers able to realize it. GFMAM's *Asset Management Landscape*, third edition, June 2024, section 6.2 ([pp. 72–73](https://gfmam.org/sites/default/files/2024-06/GFMAM_AM_Landscape_v3.0_English_2024.pdf#page=72)), provides the acquisition and integration comparator; its section 3.4 also keeps new, existing and non-asset responses available at planning scope. Retain specification-led comparison when the bearer decision is already supported. Where ownership is only an initial assumption, selecting it first could exclude a suitable service contract before its funding consequence is examined. The broader contribution comparison costs some additional provider/interface analysis, accepted because it can change the feasible asset programme; it stops short of detailed engineering for every conceivable option. The sources describe the methods. To rely on an outside provider, establish availability and compatibility with the interfaces the service needs. Reopen the choice when a required interface cannot be realized, a provider qualification changes, a previously assumed feature proves mandatory under an applicable rule or agreement, evidence rules out doing without that feature, or a newly supported arrangement could improve the decision enough to justify examining it.

### EAM.7:12 - Relations

[EAM.2](#eam2---relate-assets-to-strategy-services-and-required-capability) and [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) supply the need; [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) and [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) supply configuration and capability conditions. [SYSE.5](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) supports bearer and interface alternatives. [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) supplies existing-asset policies, [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) compares value and [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) tests realization timing.

### EAM.7:End

## EAM.8 - Generate Maintenance, Renewal, and Retirement Alternatives

> **Type:** Method
> **Status:** Stable

### EAM.8:1 - Problem frame

Use this pattern when an engineered asset's future use is in question: retain it with maintenance, renew it, replace it, repurpose it or withdraw it. A feasible repair has been proposed, but the decision maker needs comparable asset policies over the relevant service horizon.

Return supported or explicitly conditional alternatives, with the consequences needed for value comparison. An adequate existing set can be reused. If the only question is which intervention maintains the already chosen function, the maintenance recommendation may answer it directly.

### EAM.8:2 - Problem

A repair estimate describes one intervention. It can omit years of energy, inspection, support and further work. A replacement estimate can omit commissioning, service interruption, exit cost or remaining value. Comparing those estimates as if they described the same service policy produces a misleading choice.

Continued use can also become a fictitious zero-cost alternative when its required maintenance and fallback are omitted. Ending a spreadsheet after two years does not establish that the asset stops working then or that its remaining contribution is worthless.

### EAM.8:3 - Forces

Early replacement can reduce continuing burden but discard useful service life. Renewal can preserve infrastructure while retaining a limiting design. Withdrawal can avoid future cost while removing a needed contribution. Long-horizon comparisons need enough detail to expose those consequences while retaining uncertainty about future duty and condition.

### EAM.8:4 - Solution



#### EAM.8:4.1 - Establish the service that each policy must support


Recover the required service, asset configuration and horizon. Use the relevant condition and diagnostic account to establish which maintained-use responses are supported. [MNT.4](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance) supplies condition interpretation; [MNT.6](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response) supplies the diagnosis and intervention recommendation. Their result must apply to this asset and proposed duty.

Describe each policy over its service horizon. A continued-use policy includes its initial intervention, recurring maintenance, permitted duty, contingency and exit conditions. A renewal policy states what capability or useful life it changes. Replacement includes the new asset's integration and the old asset's disposition. Repurposing names the different receiving use; withdrawal names how a still-required service will be supplied or the decision that ends that requirement.

Lay out the period covered by each technical qualification. An initial repair supported for three years cannot by itself supply a four-year policy. Obtain the further intervention, replacement or service alternative that closes the remaining interval. Where the state of the asset determines when to intervene, use the maintenance assessment to establish how long intervention can wait. Identify what to observe and which finding calls for action, using the relation to service performance or seeking a specialist’s judgement (MNT.4). Allow for inspection intervals, reporting and the time the response will take. Check that the trigger will give enough warning and that service can continue under the agreed terms while the team responds. For a forecast state the assumed duty of the equipment and the process that could impair its performance.

Keep technical eligibility separate from preference. Label an option conditional when a decisive engineering, support or permission result is missing. A proposal can be worth discussing while that result is sought, but it cannot be treated as a feasible immediate act.



#### EAM.8:4.2 - Construct the dated consequence account


Follow the work and use whose differences matter to the requested comparison. These can include initial preparation and integration, recurring operation and support, subsequent interventions, interruptions and temporary provision, and the intended ending. Attach each consequence to its cause and date. For an intervention, include the entire outage through the return to service. If you need to determine its duration, use [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation). The physical repair can take less time than the service interruption. Carry the resulting work and service conditions into EAM.11.

Determine the economic consequences at the precision the question requires. An agreed whole-service price or a bound on the difference between complete policies can settle preference without a breakdown of each cost. [FIN.6](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects) develops a dated incremental cash account: compare the proposed policy with its actual alternative, include changed operating and investment cash, and distinguish historical expenditure from future avoidable consequences. Identify the asset and configuration, receiving service, comparison perspective and date, price and discount-rate basis, relevant tax and financing treatment, and ending premise. Where the comparison relies on a financial contribution from another party, obtain the amounts, dates, assumptions and limits it needs. Use corporate-finance assumptions where they apply to the receiving case.

A recurring service price may already include maintenance, response or replacement. Check those inclusions before adding separate allowances. Conversely, a required future overhaul is still a consequence when it falls outside the current capital request. Preserve unpriced service loss, safety, environmental or other material consequences for [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) instead of silently treating them as zero. A finance result values the stated policy; it does not establish that the policy can supply the service.



#### EAM.8:4.3 - Reconcile horizon and ending


Place the alternatives on a common service and analysis horizon. Where a technical life falls short, establish how service can continue to the required horizon. Where useful life remains, account for it on the applicable ending premise. A repeating replacement chain needs supported availability, duty and cost assumptions; extending an annuity factor cannot supply them.

Distinguish the end of the study from the end of use. If the asset continues beyond the explicit account, account for the remaining value and support on the basis of that continued use. Equal remaining amounts may cancel in a comparison. If their possible difference is too small to alter the choice, a justified bound can settle it. Estimating the remaining value itself requires grounds for the amount requested. [FIN.7](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation) develops valuation under a stated continued-use or disposal premise. If the asset will be withdrawn, use realizable proceeds and the dated cost of disconnection, disposal, closure or replacement service as applicable. Book value alone supplies neither answer. Do not add liquidation proceeds for resources whose continuing use is already included in the terminal value.

When only the end of the explicit table moves, value all the cash left outside it, including the original ending consequences, at the new endpoint. Use inflows less outflows for this net value. With the same constant annual rate, discounting a payment back to the endpoint and then to today discounts it for exactly the same number of years as before. With dated discount factors, divide the factor to today for each later payment by the factor to today for the endpoint. Subtract the resulting net value, discounted to today, from the present cost of the explicit part. The whole policy's present cost remains the same. If a supplied valuation disagrees, use [FIN.7](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation) to identify the changed cash, dates, rights or assumptions before relying on it.

Use constant prices with a real discount rate, or a consistent current-price basis with its corresponding rate. Changing the required service horizon calls for reconsidering which interventions occur, which support still applies and what ending is being valued. If the service itself ends, reconsider withdrawal and other alternatives.



#### EAM.8:4.4 - Return comparable choices and their conditions


When a comparison is due, compare eligible policies using the applicable criterion in EAM.9. Return their service and configuration, dated work and consequences, ending premise, technical support and material conditions. [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) can then combine them without losing a later funding need or counting shared work twice.

Return the alternatives needed for the requested decision. Showing one feasible way requires grounds for that policy. Recommending a best policy requires a comparison or other grounds covering the permitted choices. Obtain more diagnosis or costing when its attainable answer can change eligibility, preference or another part of the commission enough to justify its burden. If EAM.13 reports a change in duty, price or support, revise the affected policies and inform those who use them.

### EAM.8:5 - Archetypal Grounding



#### EAM.8:5.1 - Constructing a four-year policy


Consider a separate constructed asset E supplying the same required service under two technically qualified policies. All amounts are constant-price €million; the comparison uses a 3% real rate, year-end cash and sufficient resources for either policy. Tax and financing differences are held equal.

Policy X retains E: initial work costs 0.40 and supports its duty through year three; a 0.90 overhaul at the end of year three supplies the further support needed for year four. Policy Y replaces E initially for 1.50 and has qualified support throughout the four years. The following account includes recurring operation and routine maintenance separately from the overhaul.

| Consequence and date | Retain and overhaul X | Replace Y |
| --- | ---: | ---: |
| Initial work at year zero | 0.40 | 1.50 |
| Recurring cost at each year end, years 1–4 | 0.30 | 0.15 |
| Further work at the end of year three | 0.90 | 0 |
| Value of continued use at the end of year four | 0.20 | 0.50 |

The teaching qualifications include permitted eight-hour work windows and temporary service sufficient to preserve the requirement during initial work and X's later overhaul. The corresponding costs are included in the initial and overhaul amounts. That makes the policies service-comparable; omitting the later window or temporary provision would leave X conditional. No other material consequence distinguishes the eligible policies in this example.

At 3%, the four-year annuity factor is 3.717098, the year-three discount factor 0.915142 and the year-four factor 0.888487. X's present cost is `0.40 + 0.30 × 3.717098 + 0.90 × 0.915142 − 0.20 × 0.888487 = 2.161060`. Y's is `1.50 + 0.15 × 3.717098 − 0.50 × 0.888487 = 1.613321`. Replacement has the lower comparable cost. Omitting the overhaul would report X as 1.337432 and reverse the recommendation while removing the work needed to support year four.

Now move the end of the explicit cash table to year two, keeping both complete policies, the required service, the rate and all later amounts unchanged. Express the remaining year-three and year-four cash, including the stated year-four continuing value, as an equivalent net value at year two:

- X: `V_X(2) = −(0.30 + 0.90)/1.03 + (0.20 − 0.30)/1.03² ≈ −1.259308`.
- Y: `V_Y(2) = −0.15/1.03 + (0.50 − 0.15)/1.03² ≈ 0.184278`.

These values represent the same remaining account on the cost-comparison basis. X's negative value means its later support payments exceed its discounted year-four continuing value. The common required service remains the same and its equal benefits are outside both cost accounts. The calculation does not estimate a sale price.

Let `a₂ = 1/1.03 + 1/1.03²` and `d₂ = 1/1.03²`. Using unrounded values, the shortened explicit accounts give X: `0.40 + 0.30 × a₂ − V_X(2) × d₂ = 2.161060`; Y: `1.50 + 0.15 × a₂ − V_Y(2) × d₂ = 1.613321`. Replacement remains cheaper. Moving the table boundary has moved later consequences into the ending value; it has removed neither their cost nor their service obligations. A different supplied appraisal needs reconciliation of its changed assumptions before it can support a different recommendation.

Actual withdrawal at year two is another case. If the authority ends the service and X incurs a net exit cost of 0.10 while Y yields net sale proceeds of 0.60, replace the continuing values with those consequences. Present costs are then 1.068300 and 1.221463. X is cheaper under the revised assumptions: service ends in year two, there is no year-three obligation, and the exit costs and sale proceeds replace the continuing values. If the service remains required, withdrawal alone is incomplete: a qualified replacement service and its consequences must join the policy.



#### EAM.8:5.2 - Comparing the complete supplied policies for D


For the constructed D case, both policies supply the same required service for five years under their stated engineering qualifications. Continued use needs €0.50 million initially as operating expenditure and €1.00 million at each year end, with zero terminal value. Replacement needs €3.00 million capital, €0.35 million each year and has €1.20 million terminal value.

At a 3% real rate, the five-year annuity factor is 4.579707 and the terminal factor is 0.862609. The comparable present costs are 0.50 + 1.00 × 4.579707 = 5.079707 and 3.00 + 0.35 × 4.579707 − 1.20 × 0.862609 = 3.567767 million. On cost alone, replacement is preferable when both options are eligible and resources are available.

The continued-use policy is supported for the stated horizon; a one-year forecast alone would not justify five-year use. If a new finding invalidates that support, the practitioner marks the policy ineligible before comparing cost. If instead the service is no longer required, withdrawal becomes a new alternative with its own exit consequences. [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) examines D's choice together with competing assets.

### EAM.8:6 - Bias-Annotation

Retaining an asset can be favored because its purchase cost is remembered; replacing it can be favored because a supplier reports only purchase savings. Use the same receiving service and future-cost boundary, and disclose where data come from interested parties.

### EAM.8:7 - Conformance Checklist

Trace each policy from the required service through the intervals covered, later work and ending. Are its cash dates, unpriced consequences, horizon and valuation premise compatible? Match each interval to the technical qualification, support and permissions available for it. Which option still depends on a missing result and what would settle it?

### EAM.8:8 - Common Anti-Patterns and How to Avoid Them

Treating “do nothing” as free hides maintenance and service consequences. Write the actual continued-use policy.

Treating a maintenance recommendation as the asset decision loses alternative service and lifetime-value questions. Preserve the recommendation and compare its policy with the other relevant options.

Using a valuation for a different date or continuation can create a false change in preference. Reconcile the remaining cash and ending premise before comparing.

### EAM.8:9 - Consequences

Decision makers receive alternatives they can compare, explain and recalculate. Some options are excluded, some remain conditional and some investigations stop. If an intervention is selected, establish who will carry it out, who will verify functioning and who can accept control or permit resumed use under the applicable terms.

### EAM.8:10 - Architectural Rationale

The asset decision maker uses the engineering assessment of continued operation to compare the value of the alternatives. A policy description exposes continuing consequences that a list of interventions hides. Keeping repurposing and withdrawal available lets the decision maker compare either with replacement.

### EAM.8:11 - SoTA-Echoing

NIST HB135e2025, chapter 4, develops the timing of initial, recurring, replacement and residual consequences on a common study period. That discipline supports the dated account here; its federal rates and programme rules are not adopted. A payback-only screen loses later support and the ending premise.

[FIN.6](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects) explains how to construct the incremental financial account, and [FIN.7](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation) explains how to value continued use or disposal. Use an existing qualified answer if it suffices. When the account or appraisal still needs to be constructed, use the corresponding method to do that work. EAM connects those returns to the technically supported asset policy.

### EAM.8:12 - Relations

[EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) and [EAM.5](#eam5---assess-asset-condition-and-performance) supply applicable asset and condition information. [MNT.6](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response) supplies the maintenance recommendation and [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) the whole intervention and return. [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) supplies alternative ways of obtaining a changed service contribution. [FIN.6](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects) and [FIN.7](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation) supply the dated financial account and qualified ending value; their perspective and conditions must match the asset policy. [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) compares the policies, [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) tests combinations and [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) tests timing. [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) returns changed premises. [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) governs the worth of further inquiry.

### EAM.8:End

## EAM.9 - Compare Asset Alternatives and Reconcile Decisions When They Conflict

> **Type:** Method
> **Status:** Stable

### EAM.9:1 - Problem frame

Use this pattern when a proposed asset choice must satisfy different technical, service, financial or operating conditions, or when individually reasonable decisions cannot hold together. It also provides the comparison for one asset whose feasible alternatives have different lifetime consequences.

If a conflict or consequential difference is already known, start there. Otherwise compare what each option can deliver with the service owed or proposed. Check how it would operate and what funding would be available. Compare the costs and other consequences of eligible options over the same period, including burdens shifted to others (§4). Return a reconciled comparison, a supported recommendation or the precise unresolved conflict. Among eligible options, a transparent cost comparison can suffice if the remaining differences matter only through cost or if those entitled to choose have made cost decisive.

### EAM.9:2 - Problem

A local saving can move downtime, cost or risk to another participant. A favorable financial score can conceal an unavailable service or unsupported asset policy. Conversely, building a universal weighted score can add assumptions that nobody is authorized or able to justify.

### EAM.9:3 - Forces

Decision makers need a usable comparison that preserves differences in interests and measurement scales. Binding conditions restrict the feasible set, while preferences compare its members. More evidence or negotiation can resolve a conflict, but it must be attainable and worth its full burden.

### EAM.9:4 - Solution

Name the alternatives, receiving service and horizon. Recover the conditions that determine eligibility and their sources. A funding allocation sets a spending limit; a service mandate sets required delivery; engineering evidence supports the proposed functioning. State their different consequences for the choice.

Identify what connects the conflicting arrangements. The same assets can participate in an operating network, a crew schedule, a maintenance programme and a funding decision. For each intervention match the unit and dates across those plans. Compare the service that needs it online with the proposed outage, and the hours and funds the intervention needs with what remains available at those dates after other commitments. Use [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures), [MNT.15](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) or [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) when their specific coordination question is needed.

Before ruling out an option, check the duty it would have in the proposed installation. Could [another change reduce that duty](https://fpf.tools/EAM.10:4.2) enough to keep the equipment? Carry the option with that condition into the comparison. Check the service during the change as well as afterwards. Exclude unsupported alternatives from the eligible comparison or retain them explicitly as conditional proposals. A lower cost cannot make up for a missing technical qualification that the option needs. If no option remains, report the unmet service or resource condition and the decision or specialist result that could change it.

For eligible alternatives, present cost can decide the choice if it captures every difference that matters or if the authorised decision rule makes lower present cost decisive. If priorities are open, use the stated aims or consult those affected to find out whether differences within the permitted range matter (§5). With capital K and operating outlay O both due now, costs Cₜ at the end of years t = 1, …, n, net residual value S at year n and a common effective annual discount rate r, use `K + O + Σ Cₜ/(1+r)ᵗ − S/(1+r)ⁿ`. Count each effect once. Match prices to rates and discount other timings at their actual dates (EAM.8, FIN.9 §4.2).

When important consequences differ, preserve those differences. An alternative is dominated only when another is at least as good on every relevant criterion and better on at least one under the same conditions. Retain a non-dominated set when no justified priority resolves the trade-off; identify who can make that choice. Do not invent weights to force a ranking.

**Can we drop a job from consideration?** A job that costs more on its own may share an outage no other option can use. If we need one best programme under an agreed ranking, try replacing the job in each programme that uses it. Check the resulting service, commitments and choices open to the crews at the time ([EAM.10 §4.3](https://fpf.tools/EAM.10:4.3), [EAM.11 §4](https://fpf.tools/EAM.11:4)). If every feasible programme lost has a feasible replacement among those retained that ranks at least as high, the best attainable result is unchanged. To find **all** best programmes, keep ties too. Preserve any choice the recipient is entitled to make.

Which assumptions led you to admit or exclude an option, or to prefer it? Vary uncertain assumptions within supported limits, including changes that can occur together. Recheck which options qualify, what you would recommend and on what grounds. A range, scenario or break-even can be enough. If one annual outlay is open and the rest is fixed, set that outlay to zero in the calculation. Subtract the resulting present cost from that of the competing policy. Divide the difference by the sum of the positive discount factors for the dates on which the outlay recurs. Each extra unit costs that sum in present terms, so a larger outlay makes this policy more costly. Is the point of equality attainable? If the outlay changes eligibility or other payments, compare the resulting policies afresh. Carry out required checks. For optional inquiry, weigh what it could establish in time for the choice or its justification against the full cost, delay, disruption, risks and work displaced.

Return the recommendation with its reasons, conditions and remaining conflict. Use [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) when the choice concerns a combination and [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) for the requested asset decision or authorization. Stop when sufficient advice has been delivered.

### EAM.9:5 - Archetypal Grounding

For D alone, the constructed five-year present costs are €5.079707 million for the supported continued-use policy and €3.567767 million for replacement. With equal required service, applicable technical support and resources for either, the practitioner recommends replacement on cost: the difference is €1.511940 million.

Keeping replacement inputs fixed, continued use becomes equally costly at about €0.669861 million annual cost. A justified range of 0.95–1.05 does not reverse the answer; a credible 0.60 estimate would. The calculation identifies a potentially useful inquiry boundary without giving that lower estimate a probability or treating it as fact.

At the portfolio scope, the same D replacement needs capital that C modification and other work also need. [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) compares the whole combinations. The separate comparison for D assumes that funding is available for either policy.

In a separate constructed choice, three policies are technically supported and affordable. The service mandate permits up to six hours of planned interruption for the same users in the same work window. All three meet that condition; their only material preference differences on the supplied five-year basis are:

| Policy | Present cost, € million | Planned service interruption, hours |
| --- | ---: | ---: |
| P | 3.0 | 4 |
| Q | 3.4 | 1 |
| R | 3.6 | 5 |

R is dominated: P costs less and interrupts service for less time, and Q also improves both consequences. P and Q remain: P is cheaper, while Q avoids three more hours of interruption for an additional €0.4 million in present cost. The infrastructure committee is authorized to choose within the mandate, but no priority between these two consequences has been supplied. The practitioner returns P and Q with that specific trade-off for the committee's decision. Inventing monetary weights for the interruption would conceal the unresolved preference. If a changed mandate permits only two hours, P becomes ineligible and Q is the sole eligible policy on these premises.

### EAM.9:6 - Bias-Annotation

A single monetary criterion can hide losses to groups outside the accounting perspective. Preserve nonfinancial requirements and material unpriced consequences. A familiar model can also hide false precision about future costs or terminal values.

### EAM.9:7 - Conformance Checklist

Are eligibility conditions separated from preferences? Do the quantities share a justified comparison basis? Are transferred burdens and real conflicts visible? Does the recommendation state the assumptions that can reverse it and the recipient's remaining decision?

### EAM.9:8 - Common Anti-Patterns and How to Avoid Them

A weighted score that compensates for failed required service admits an ineligible option. Apply the service condition before comparing preferences.

Treating different views as one aligned hierarchy hides shared dependencies. Identify the assets, work, resources and decisions that connect them.

### EAM.9:9 - Consequences

The decision maker receives an explainable preference or a bounded unresolved trade-off. Some options are excluded and some inquiries stop. The comparison can remain conditional.

### EAM.9:10 - Architectural Rationale

Eligibility, preference and actual authority answer different questions. Keeping them separate permits simple economic comparison where justified and richer multi-criterion judgement where needed. The asset-specific consequence account is what connects general comparison guidance to this domain.

### EAM.9:11 - SoTA-Echoing

The common NIST source supports compatible lifecycle-cost comparisons, while the professional landscape recognizes wider value and risk. Among eligible options, use the lowest present cost if it captures all the differences that matter or the authorised rule makes it decisive. Payback, condition rank or an unexplained weighted sum cannot replace that decision basis.

### EAM.9:12 - Relations

[EAM.5](#eam5---assess-asset-condition-and-performance)–[EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) supply assessments and alternatives. [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) compares combinations, [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) timing and [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) the decision. [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) and [MNT.15](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) supply their bounded coordination results; [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal), [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) and [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) support comparison, useful inquiry and synthesis across relevant structures.

### EAM.9:End

## EAM.10 - Compare Engineered-Asset Portfolio Combinations

> **Type:** Method
> **Status:** Stable

### EAM.10:1 - Problem frame

Use this pattern when choices about assets affect one another, even on a single asset. They may compete for the same funding, service capacity, people, outage window or other resources. One choice can enable, require or preclude another. Combining them can also change what they cost or deliver.

Begin with what was asked about the combination and which constraints apply to it. For one feasible programme, establish a combination that delivers the required service within the available resources. To recommend a preferred programme, compare it with the relevant alternatives. If the request concerns the full set of non-dominated options or the absence of a feasible one, cover the admitted choices. For an independent comparison of policies for one asset, start with EAM.9.

### EAM.10:2 - Problem

Ranking assets by condition or ranking projects by a benefit ratio can miss a better feasible combination. Options can be indivisible, mutually exclusive or dependent. A low-capital alternative at one station can release funding for a valuable option elsewhere, while separate project approval hides that interaction.

Adding standalone costs can also count shared preparation twice or omit a cost caused by the combination. Calling the difference a portfolio saving without identifying its cause leaves the decision dependent on an unsupported discount.

### EAM.10:3 - Forces

When allocating resources, compare what the eligible programmes offer while maintaining the required service. Modelling more dependencies can reveal a better combination but takes time and requires reliable inputs. Deferral can preserve a future choice. Whether the risk is acceptable depends on how the service will be sustained in the meantime and what happens if that plan fails.

### EAM.10:4 - Solution



#### EAM.10:4.1 - Define complete choices and different kinds of coupling


State the portfolio scope, requested result and horizon. Recover the alternatives and their eligibility from [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service)–EAM.9. Identify which choices are mutually exclusive, mandatory, optional or dependent, and why. Include continued use or no new work when it is a qualified alternative. An omitted asset can still matter through a shared service or resource.

Follow the service back to the equipment, connections and support it needs. For each proposed intervention, ask what must be disconnected, opened up, replaced or tested to do it and restore service. Include that work even if it belongs to another asset. Which steps could serve several interventions? Which other work becomes necessary or avoidable? Look back along the same dependencies for a different isolation, sequence or source of service. Have the relevant specialists qualify each changed arrangement.

Keep three effects apart. A prerequisite or an exclusion determines what can go together. A resource limit can rule out jobs that together require more than is available at the place and time of use. A joint consequence changes what the work costs or achieves in combination. One cause can have all three effects. For each effect establish which alternatives it concerns, what causes it, when it applies and what it changes (§5.1). [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) supplies service and dependency conditions. A saving cannot establish technical eligibility.



#### EAM.10:4.2 - Construct the whole consequence account


Compare complete plans for the same required service, perspective and period. Include preparation, any work needed to make the interventions possible, temporary supply, operation and the cost of ending or continuing service. Use EAM.8 to follow later obligations or bound their consequences. Use the price and conditions for the whole package when they settle the choice. Obtain separate amounts and dates when they could change eligibility, preference or the next action.

**Could we keep the equipment?** Hold the service to users fixed. For each proposed change, trace the demand back through the altered installation. Use [EAM.4](https://fpf.tools/EAM.4:4.3) for loads that can coincide and [EAM.6](https://fpf.tools/EAM.6:4) for the duty the remaining equipment can sustain. A reduction in total use may leave the critical peak unchanged. Reconsider continued use, refurbishment, size and replacement at the new duty. If a choice about that equipment changes the load or the support needed elsewhere, check the affected equipment together in the resulting configuration. Bring newly possible combinations into the comparison (§5.1).

**How long would each user lose service?** For each arrangement of the work ([EAM.11 §4](https://fpf.tools/EAM.11:4)), [test the fallback under the combined outage](https://fpf.tools/EAM.6:4.2). Through shutdown, switching, testing and return, [compare what can reach each user with what is due](https://fpf.tools/EAM.6:4.3). Carry the remaining reserve forward. If a shortfall would breach a limit, try separating the outages or supplying that shortfall where and when it occurs. Include the time and work to put that supply in place.

For the same user and service, count time below the required level once. Use the union of the separate loss intervals only if it covers exactly the times when service falls short under the joint plan. Overlap can exhaust a common reserve or a bypass can prevent loss altogether. Join consecutive intervals of loss until service is restored. Check the duration of each interruption and the total over the applicable period. Apply the agreed charges per event, unit of time or unit of service lost. To find the quantity lost, add the amounts undelivered in the successive intervals. The amount may change even when the duration stays the same.

**What would we save?** Build the separate plan too. Could we do the work on distinct visits, restore service between them and still meet the undertaking? Price the work each plan requires, including any change of dates, temporary supply and effects on later maintenance. Count continuing costs once per plan. For a fixed charge per visit, the saving on visits alone is the charge times the number avoided across the group. Include any extra costs of sharing in the joint plan. For the net saving, subtract its full cost from that of an attainable separate plan. Reallocating an internal charge alone leaves the total payment unchanged.

A job can have a price even if it cannot deliver the service alone. Establish whose costs change, by how much and when. Where the group and each job have meaningful costs against the same baseline, take `ΔC = cost with the work − cost on the same baseline`. The cost interaction is `ΔC(group) − Σ ΔC(job)`. A negative interaction means the group costs less than the baseline plus the sum of the individual changes. The magnitude of that negative interaction gives the saving against separate execution only if that execution is feasible and adds exactly those changes (§5.1). [FIN.9 §4.2](https://fpf.tools/FIN.9:4.2) shows why and how to check the payments as they fall due. Where only the package has a price, compare complete alternatives and leave the saving against separate work open. Keep unpriced service and environmental effects in [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict). Recheck changed demand through [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) and recovery through [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence).

If a cheaper plan needs money too early, find what the supplier could prepare with the [advance we can afford](https://fpf.tools/FIN.9:4.2). Could the supplier still secure the crew, parts and temporary service in time on those terms? Recheck the outage and later work before relying on the price. Keep a workable alternative available while the terms remain open.



#### EAM.10:4.3 - Test constraints and compare the feasible combinations


Write the constraints for the whole combination. Separate initial capital, initial operating expenditure and recurring operating allowances where they require different decisions. Follow each policy through [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives). When will it need funds, people and time for service interruptions? Check later commitments when they bind, even if the initial outlay fits (§5.1). Count each unit of an available resource once over the period for which it is committed. Allow for unused resources where permitted.

**Which later work will still be possible?** After each intervention establish the equipment condition and configuration, support still available and service already lost. Try the next duty and recovery with what remains. When would return to service still meet the terms? If completion exactly at a limit would be too late, work back from a feasible earlier return. When must we reserve access, order parts or secure funds? If you must commit to the service before inspection, choose preparations that will support the required response to every finding still possible. After inspection, change course only on information available in time to whoever can change the plan. Include any delay in passing the finding to them. If several parties can call on the same crew, use [EAM.11](https://fpf.tools/EAM.11:4) to check which calls can coincide and how to cover them. [Do the same for the money](https://fpf.tools/FIN.9:4.3). Releasing a crew or a reservation can close a later option even if today's service is unaffected.

For a request to find one feasible programme, return a combination that meets all applicable conditions. For the cheapest programme or the best value under a stated rule, cover the competing choices. A feasible option attaining a valid lower cost bound settles the minimum. To identify every option attaining it, also account for ties. For a single capital limit, see §11 for when a ranking of independent jobs suffices and how to choose that ranking. For enumeration over a finite set, take one option per required choice in every possible combination (§5.2). Identify the permitted no-work, single and combined choices from the service requirements. Exclude a class of options by a supported prerequisite or bound. Establish timing through EAM.11 when it could invalidate an otherwise eligible option.

For a larger problem, select an optimization or scenario method whose objective, choices, constraints and interactions represent the actual question. Specify what is selectable, which selections imply or exclude others, dated resource use and the joint effects. At each decision use only what the decision maker can then know. Require the same action in situations the decision maker still cannot tell apart. If responsibility changes, check what reaches the next decision maker in time. Carry the consequences of each action into later choices. Translate the recommended programme back into orders, reservations and service at each site. To claim it is best among the permitted arrangements, also check for missing alternatives. Show that every permitted competitor was covered by the comparison or could not improve on the recommendation. If a missing option could do better, include it on the same terms and compare again or limit the claim to the options examined. A mathematical optimum alone applies to the choices and assumptions in the model.

When the commission asks for a preference, compare eligible combinations using the applicable value criteria. Minimize total present cost if it captures the material differences or if the authorized rule gives it priority (EAM.9 §4). Keep the other trade-offs visible, including any choice still open among programmes of equal cost. To find all non-dominated programmes, discard one only when another feasible programme is at least as good on every relevant criterion and better on at least one. Account for the whole eligible set. A cheaper programme can leave less capacity for later use. Establish whether that capacity has a further use or is itself an objective.



#### EAM.10:4.4 - Explain the choice and the condition that could change it


For a request to find a workable programme, give one and show how its commitments fit together. If asked only whether one exists, a bound or other proof can suffice. A negative answer must exclude every permitted combination. If the evidence leaves both outcomes possible, identify what remains to be settled. For a preference, also explain which material alternatives it displaces. Which changes in demand, qualification, cost, funding or the work window could reverse the decision? Rebuild affected choices, including any previously ruled out on a premise that changed. Compare them under the same conditions, including changes that can occur together. Keep separate execution in contention where feasible. If sharing is uncertain, compare the plans with and without it. Before crediting completed jobs with a shared operation, establish which jobs actually shared it. If a saving is claimed, establish what work or cost that avoided (§5.1).

**What increase would first admit a better programme?** Suppose a programme is best at the current limit. Suppose also that one upper limit can rise, the full allowance may be used and all other conditions and comparisons stay fixed. Among the finitely many better programmes that meet every other requirement, find the least amount of this resource needed. Below that amount each better programme still fails. At that amount at least one becomes feasible. Subtract the current limit to get the required increase. If none meet the other requirements, no increase alone can help. To find the first increase that admits an additional choice at least as good, include ties and consider only choices excluded by the present limit. Repeat the comparison at the new limit, which may admit further choices (§5.2).

If several limits can move, keep the requirements of each programme together. For independent allowances that can only increase, find each excess over the current limits, using zero for a limit already met. Covering all those excesses admits that programme if it meets every other condition. Conversely, every newly admitted programme needs its own excesses covered. Taking the smallest increase for each resource across different programmes may admit none. If raising an allowance changes the work, its cost or its financing, compare the resulting plans afresh.

Return the requested finding or recommendation, the service and resource consequences it depends on and any uncertainty that can change its use to [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) and EAM.12. [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) later returns observations to the premise they affect. Establish the facts required about shared work or report what remains unknown. For further inquiry, weigh what you could learn in time for the finding or choice against the full cost of finding out. If deferring a locally useful project improves the programme, explain how. Keep the technical assessment unless its grounds have changed.

### EAM.10:5 - Archetypal Grounding



#### EAM.10:5.1 - A shared operation changes the comparison


In this constructed comparison, the two interventions P and Q together can deliver the required service. Neither suffices alone. A different solution Z supplies the same service over the same horizon. Operating costs after the work, ending conditions and other material consequences are equal for P+Q and Z. All costs that differ are payable now. Either solution can be funded, so choose by initial cost. Amounts are in millions of euros.

Each job would cost 2.0, including 0.2 for mobilization. Z costs 3.9. The operator establishes that P and Q can be done in sequence on one visit, with one mobilization at 0.2. The operator can maintain service during that visit at no additional cost.

| Whole choice | Separate estimate | Joint adjustment | Comparable cost |
| --- | ---: | ---: | ---: |
| P and Q with one mobilization | 4.0 | −0.2 | 3.8 |
| Complete solution Z | 3.9 | 0 | 3.9 |

The whole P+Q estimate is `1.8 + 1.8 + 0.2 = 3.8`. Relative to no new work, the cost interaction is `3.8 − (2.0 + 2.0) = −0.2`. If two visits costing 4.0 in all are feasible, making one visit saves 0.2 against that plan (§4.2). Compared with Z at 3.9, the feasible joint plan saves an estimated 0.1 and can be chosen on that basis. To report the eventual expenditure, recover the work and charges incurred. To report a realized saving, also establish what the relevant alternative would have cost for the same service.

Now suppose that reopening the installation after the first visit requires temporary service costing 0.3. Neither job alone would require it. With the original job estimates unchanged, the interaction against those estimates is still −0.2. Suppose both plans remain feasible. The two visits now cost 4.3, so making one visit saves 0.5. With the original two-visit price but different payment terms, [can we still afford the single visit](https://fpf.tools/FIN.9:5)?

Return to the original prices and payment dates, with no need for temporary supply. Suppose incompatible access windows require two visits and two mobilizations. P+Q returns to 4.0 and Z becomes cheaper at 3.9. If instead the proposed shared visit fails the service condition, remove that arrangement as ineligible and compare any qualified two-visit arrangement with Z. A lower price for the shared visit cannot restore service. [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) establishes which visit arrangements are feasible. [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) compares their consequences.

Suppose three estimates each include €0.2 million for mobilization and one visit can serve all three jobs. Removing two charges reduces the sum of the estimates by €0.4 million. Deducting a charge for every pair would remove all three. Price any extra supervision or temporary service and check the alternative of separate visits before claiming a saving (§4.2).

NIST Handbook 135e2025, Table 7-6, compares building envelopes and heating and cooling systems over 25 years. With envelope E1, H3 costs $12,269 less than H2. With E3, H3 costs $1,975 more. Changing the envelope changes the cost of choosing H3 over H2 by $14,244. This comparison establishes a change in preference between H2 and H3. It supplies no price for separate work (§4.2).

A different difficulty arises with policy X in EAM.8 §5.1. At the end of year three the overhaul requires €0.90 million, a crew and an eight-hour window with temporary service. Even if the overhaul is funded, a second project might need the same crew during the only available window. Take both projects back to §4.3 even if their initial expenditure fits.

At CityWater, [taking A or C out alone](https://fpf.tools/EAM.6:5.1) preserves the required 700 m³/h. Taking both out leaves only 500. Staggering them works with the single team (§5.2). Before reducing either estimate, check which preparations the team could share and which costs that would avoid. Before proposing overlap, find how to deliver another 200 m³/h throughout it and who could do both jobs. At Maupin, a temporary line carried power around the substation so crews could work together while customers still had electricity. If you propose a bypass, include its cost in your plan (§4.2).

Now consider two jobs that each interrupt delivery to the same users for two hours. Suppose service is lost whenever either job is in progress and resumes when neither is in progress. The limit is two hours per interruption and four hours in total. With an hour of overlap, three hours are lost in one stretch. That schedule fails the first limit. Restore service between the jobs and the two interruptions use all four hours permitted. That can work even on one visit. Check the time and cost of restoring service between jobs.



#### EAM.10:5.2 - The sixteen supplied CityWater combinations


The common CityWater application supplies two choices at each of four stations. Taking one per station gives 2 × 2 × 2 × 2 = 16 combinations before applying the limits (§4.3). Initial capital must not exceed €8 million, initial operating expenditure €0.60 million, annual operation €3 million and the available team/outage time twelve days. All amounts and eligibility results are constructed.

FFMK—refurbish A and B, modify C, continue D—uses €7 million capital, €0.50 million initially for operation, €1.85 million annually and eight days. Its present cost is €14.592284 million, the lowest among the declared eligible combinations. EAM.Application:2 shows all sixteen combinations.

Changing D alone to replacement gives FFMR. It needs €10 million capital and lowers present cost to €13.080344 million. It is infeasible at the €8 million allocation. Switching C to leased service permits D replacement within capital, but FFLR costs €15.350138 million overall.

What increase over €8 million would first help (§4.4)? Among the cheaper programmes in EAM.Application:2, FRMK needs the least capital, €8.5 million. An extra €0.5 million admits it. Compared with FFMK, it replaces B instead of refurbishing it. A can take days 1–2, B days 3–5, C days 6–8 and D day 9. Each station is back in service before work starts on the next. FRMK improves on FFMK at that limit, with present cost €14.537386 million. If the window also shrinks to eight days, the nine-day FRMK drops out and FFMK remains cheapest under the €8.5 million limit. Starting at eight days and €8 million, an improvement needs both the extra day and the extra €0.5 million. Every cheaper row needs at least that much of each. With twelve days and €10 million, FFMR becomes preferred. If instead D continuation loses its engineering qualification, remove the combinations that use it. FFLR becomes preferred at the original limits.

### EAM.10:6 - Bias-Annotation

A portfolio objective can conceal which users bear losses and which costs are left outside the model. Document material omissions and the authority for trade-offs. Model size and numerical precision do not establish that the options or consequences are complete.

### EAM.10:7 - Conformance Checklist

What would reach each user during the combined outage and through recovery? Can we still rely on the fallback? Check each interruption and cumulative loss against the applicable limits. Has changed duty opened or ruled out an option? Can we meet the resource commitments when due, including those for later choices?

For a saving from shared work, which separate plan could we carry out for the same service? What changes between plans, and have we counted each shared cost just once in the plan that incurs it? To rule out feasibility, have we excluded every permitted combination? For a preference, reproduce the comparison or bound from the figures and assumptions available to the recipient. Which alternatives does it cover? If asked for all the best options, have we accounted for ties?

### EAM.10:8 - Common Anti-Patterns and How to Avoid Them

Funding the highest-ranked items until money runs out can miss a feasible combination of different options. Evaluate the relevant combinations.

Two projects approved separately may rely on the same reserve. Check which projects can go together, whether they fit the shared limits and what the whole programme will cost and deliver.

A generic synergy percentage hides which work or cash changes. Compare the plans operation by operation where necessary. Fewer work orders may still entail the same visits at the same price.

### EAM.10:9 - Consequences

The portfolio can deliver more useful service or value within the available resources. This may displace some individually preferred projects. The recommendation depends on the eligible options, the model of their consequences and evidence of feasibility. Starting work requires the applicable authorization.

### EAM.10:10 - Architectural Rationale

A combination can change the duty that justified buying an asset or remove the reserve that made an outage possible. Choosing the best policy for each asset first can therefore discard a policy the service needs. Scheduling the selected work would leave that choice closed. Compare the ways of supplying the service while we can still change the equipment and the work together. For a small set, listing the combinations makes the assumptions and any omissions easier to inspect.

### EAM.10:11 - SoTA-Echoing

[NIST Handbook 135e2025](https://nvlpubs.nist.gov/nistpubs/hb/2025/NIST.HB.135e2025.pdf#page=134), chapters 4, 7 and 8, supports common-period costing and sensitivity analysis. Section 7.4 and Table 7-6 give the joint comparisons used in §5.1. The example treats any reduction in initial equipment cost from downsizing as negligible. Check that premise before pricing only the original equipment options. Federal rates and programme rules are outside this use. [RMI on the Empire State Building retrofit](https://rmi.org/resources/sparking_an_economic_recovery/) reports how reducing peak cooling load made it possible to refit the chillers in place. [Bonneville Power Administration on Maupin](https://www.bpa.gov/about/newsroom/news-articles/2020/20200514-grid-mod-bpa-minimizes-outages-and-lowers-costs) describes temporary supply during a shared outage. If retaining equipment depends on lowering the peak, establish that reduction at the installation under study. Before relying on a bypass, establish what it could deliver there.

[Olde Keizer, Flapper and Teunter](https://www.sciencedirect.com/science/article/pii/S0377221717301881) distinguish dependencies due to physical access, system performance, resources, deterioration and cost. These can lead to different decisions about the same outage. [Leppinen and colleagues](https://www.sciencedirect.com/science/article/pii/S0305048324001270) model which components must come apart together and optimize repeated maintenance decisions. Use that approach when the future cost of waiting or opening up the system again matters and the condition transitions and costs can be estimated. For a choice between qualified interventions we can often start with their access and service conditions. Obtain a revised maintenance policy if grouping changes remaining life or failure risk enough to affect the choice.

[FIN.9](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin9---compare-capital-investments-and-allocations) shows how to estimate the change in cash flows for a whole combination, including later spending to sustain the service. Its B+C example shows that a negative joint cash effect can reverse the allocation even when the combined initial funding remains feasible. For each plan that can be funded, check that the equipment and operators can deliver the required service.

NIST §7.5 ranks independent projects by savings per unit invested or adjusted internal rate of return and retains the constituent choices of a linked group. For a few indivisible projects, include those constituent choices when enumerating combinations that fit the remaining budget. For one capital limit and independent, divisible investments with constant returns to scale, [FIN.9](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin9---compare-capital-investments-and-allocations) explains ranking by value per unit of capital. Ranking can also settle a choice of independent, optional indivisible jobs with equal positive cost and additive value under that sole limit. To maximize total value, take the highest positive contributions that fit. Any other set of that size can be changed into this one by replacing contributions with higher or equal ones at the same cost. Leaving room for another positive contribution cannot be optimal. Different costs, minimum scale, interactions or later funding needs can defeat the ranking. Establish why it works before applying an asset score.

When enumeration becomes burdensome, consider an optimizer if the model represents the selection rules, interactions, dates and criteria that matter to the choice. If an uncertain dependency can change the choice, report it or obtain the missing evidence.

### EAM.10:12 - Relations

[EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service)–[EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) supply supported policies and comparison criteria. [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) supplies applicable demand. [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) supplies service and dependency conditions. [FIN.9](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin9---compare-capital-investments-and-allocations) supplies the joint financial consequences and tests funding by date. A changed payment condition can require a different work arrangement. [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) establishes timing. [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) receives the recommendation for decision. [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) returns changed premises. [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) supports multi-criterion comparison, and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) supports proportionate additional inquiry.

### EAM.10:End

## EAM.11 - Time Asset Interventions and Manage Dependencies

> **Type:** Method
> **Status:** Stable

### EAM.11:1 - Problem frame

Use this pattern when the timing of an asset intervention can change whether the service or portfolio plan is feasible. A job estimate fits the window, but its preparation, shutdown, testing, return or shared resources do not.

Begin with the complete intervention and its service conditions. Give a feasible schedule, establish what rules out every permitted schedule or identify what remains unknown. A value recommendation can be delivered before a work window has been authorized.

### EAM.11:2 - Problem

Task hours are often substituted for elapsed outage time. Local plans can share the same crew or remove each other's fallback. Reordering work can improve feasibility, but cannot reduce the total demand on one exclusive resource below its actual work requirement.

### EAM.11:3 - Forces

A wider window can offer more ways to recover. Reserving a team can cost money even when it stands idle. A longer shutdown can cost service. Combining work can reduce repeated access but increase interference. Deferral can preserve an opportunity only when the continued-use policy remains supported.

### EAM.11:4 - Solution

Recover the selected or proposed interventions, the required service and the actual calendars. Use the whole-outage arrangement from [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) where applicable and the operating envelope from OPS.10. Identify the duty, configuration, access and protection assumptions those results need.

Separate preparation possible during operation from work requiring the outage. Include supported shutdown, protected access, intervention, testing and return. Establish whether estimates already include allowance before adding contingency. Distinguish person-hours, exclusive-team occupancy and elapsed service-loss time.

For each step work back from what must be ready before it can start. Link it to the step that makes that available and find when each shared resource and standby unit is free again. Some activities must precede others; some can overlap only with independent providers and compatible service conditions. A shared standby unit, isolation or recovery resource can prevent overlap even when labor is available.

For a small set, try the permitted orders. Place each job after its prerequisites in an available window. Meet the service conditions throughout. Reserve each crew and item of equipment for the periods it is needed, including recovery. If a later job cannot fit, reconsider earlier placements as well as the order. For an exclusive resource, even the least unavoidable demand may exceed the time available. This rules out every schedule that needs that much. A plan within that total can still fail when two resources must be available together.

A failed schedule rules out that placement. To exclude the programme, find a limit that rules out every permitted schedule or establish why each fails. When asked to find another arrangement, compare another window, qualified provider, supported option, service-preserving fallback or justified deferral. Include burdens moved to other work.

**Will we know which way to proceed?** If conditions can change, identify who has to make each decision. Check their authority and when they can tell the cases apart. Until then choose a common course of work that leaves time for the required response in each case. Before committing, work through the later choices. Can each decision maker act on what they will know then and get the instruction to whoever must carry it out in time? Use [MNT.15](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) when the same crew or support must be available to several parties. Identify the time, personnel, access or fallback needed to return this asset to a supported operating state, and keep those resources available. Use the applicable deadline and decision arrangement for a supported hold or return. If either needs to be set or changed, obtain that decision from the authorized holders. Obtain the required allocation or operating decision before relying on reassigned resources, an extended window or changed service.

If recovery may be required during the work, [find what the crew must secure before committing](https://fpf.tools/SYSE.55:4.3). Bring the times and conditions for releasing the reserve back into this calendar. Return the timing arrangement to those responsible for controlling the work and operation. Stop when the requested planning question is answered. Actual protected work and resumption require their own applicable permissions and evidence.

### EAM.11:5 - Archetypal Grounding

For FFMK in CityWater, the supplied whole durations are A two days, B two, C three and D one. One qualified team is available for twelve comparable work days. A on days 1–2, B on 3–4, C on 5–7 and D on 8 uses eight days, and every asset is restored before the next begins.

North's A and C outages cannot coincide: their combined loss would reduce delivery below the dry-window minimum. East's B and D outages have the same incompatibility. The serial schedule respects both conditions and the shared team. The four remaining days are uncommitted allowance.

If only seven days are available, the eight-day plan fails. The declared options permit FRLK—A refurbishment, B replacement, C leased service and D continuation—in seven days at higher present cost. The practitioner compares that real option or another qualified arrangement.

### EAM.11:6 - Bias-Annotation

Optimistic duration estimates can favor a preferred option. Treat estimate uncertainty, readiness and actual staffing explicitly. An apparent schedule saving can transfer fatigue, recovery burden or service loss to another participant.

### EAM.11:7 - Conformance Checklist

Does the schedule include the outage through return to usable service? Can the whole schedule meet the prerequisites and exclusive claims on resources? Apply the service condition to each entitled recipient over the period the undertaking covers, including accumulated interruptions where relevant. Can those responsible choose and carry out a supported response in time, including for an overrun covered by the commitment? Does the stated limit rule out one placement or the whole programme?

### EAM.11:8 - Common Anti-Patterns and How to Avoid Them

Summing labor-hours and calling them an outage mixes quantities. Use the dependencies between tasks to calculate elapsed outage time.

Assuming that two individually feasible outages can overlap can remove the fallback supporting each. Check their combined service and resource conditions.

### EAM.11:9 - Consequences

The programme can be planned against real windows and revised when a constraint changes. Some apparently cheaper options become infeasible. The schedule remains a prospective arrangement; actual work, functioning and resumed-use authority require their own results.

### EAM.11:10 - Architectural Rationale

Time the whole intervention against the service that must continue. This keeps scheduling, technical support and authority distinct while allowing a small finite plan to settle the current question.

### EAM.11:11 - SoTA-Echoing

[MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) supplies whole-outage reasoning and [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) qualified service analysis. The common asset-management sources recognize outage and resource planning. This pattern uses those results at the asset programme's horizon.

### EAM.11:12 - Relations

[EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) supplies the service envelope; [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives)–[EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) supply options and combinations. [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) supplies intervention timing and [MNT.15](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) shared-work coordination. [EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) receives the feasible arrangement for the asset decision, and [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) revisits its assumptions after relevant observations.

### EAM.11:End

# Part D - Decisions, Outcomes, and Continuing Practice

## EAM.12 - Integrate Specialist Results for an Asset Recommendation or Decision

> **Type:** Method
> **Status:** Stable

### EAM.12:1 - Problem frame

Use this pattern when an asset recommendation or decision must combine specialist answers. Finance reports affordability, maintenance recommends an intervention and operation offers an outage, but somebody must determine whether those answers concern the same option and whether the decision lies within their authority.

Begin with the result requested: advice, an asset choice or authorization. Give the recipient a supported answer at that scope. A request for advice can be answered before anyone has authorized action.

### EAM.12:2 - Problem

Specialist results can disagree without using contradictory words. A cost estimate can concern another configuration, a condition forecast another duty and an outage another period. Combining their favorable conclusions does not establish that one asset option is feasible.

Financial advice, a spending allocation, an asset decision and equipment-work permission can also be mistaken for one approval.

### EAM.12:3 - Forces

Integration must preserve specialist limits while giving the decision maker a usable answer. Waiting for every conceivable result can postpone sufficient advice; omitting one decisive condition can make implementation unjustified. Authority may be distributed even when one committee makes the portfolio choice.

### EAM.12:4 - Solution

Name the decision and recipient. Establish whether the practitioner is asked to recommend an option, select it within delegated scope or authorize a specified action. Recover the actual basis and limits of the relevant authority when the requested conclusion relies on it.

For each specialist result used, match the asset, configuration, receiving service, horizon and proposed intervention. Use the part the decision or its justification needs: a condition account, qualified capacity, intervention scope, cost estimate, funding allocation or outage arrangement. Use the specialist’s result for this case when applying the framework guidance.

Resolve conflicting assumptions before combining conclusions. If engineering supports one duty and the operating proposal requires another, obtain an applicable result or keep that option conditional. If two estimates include the same expense, count it once. Preserve material uncertainty and missing results in the recommendation.

Distinguish advice from the conditions it uses. A finance practitioner can estimate cost and assess affordability against a funding allocation; the allocation sets the spending limit. A service mandate states the required delivery; engineering evidence supports what an arrangement can deliver. Identify who has the authority to change the allocation or mandate. A revised allocation or mandate alone does not establish that the proposed arrangement can deliver the service under the conditions of use.

Give the commissioned recipient the supported option, reasons, conditions and displaced alternatives. Submit them to the decision holder when submission is part of the assignment or required by an applicable duty. A concise recommendation can be sufficient. When uncertainty affects the decision or its grounds, identify the missing result and what, if anything, warrants further inquiry.

The authorized decision maker selects an asset option within the actual spending, service and other applicable conditions. State what was selected and the conditions of its use. If asked whether a specified action is authorized, check which rule or decision applies, to whom and on what terms. If entrusted with granting or withholding permission, apply those terms within your authority and make the decision known as required. Maintenance and operating authorities separately settle the permissions for protected work and resumption when that work is to occur.

State whether you are giving advice, making or reporting a choice or permission decision, or identifying a decision still to be made. When a relied-on result, authority, configuration, duty or condition changes, identify the work it affects, what the decision still permits and what must wait. Does the decision itself provide for a stop or a change? If a further act is required, take the affected choice to whoever can amend or withdraw the decision while there is still time. Trace any changed instruction to those about to commit resources or interrupt service.

### EAM.12:5 - Archetypal Grounding

In the constructed CityWater case, the funding board allocates €8 million capital, €0.60 million initial operating expenditure and €3 million annually. The water-service authority sets the required delivery and has authority over its mandate. The infrastructure committee selects the asset programme within those conditions.

The EAM team recommends refurbishing A and B, modifying C and continuing D under its supported policy. The combination uses €7 million capital, €0.50 million initially for operation, €1.85 million annually and eight available work days. The finance practitioner checks those amounts against the allocations. The operating and engineering results qualify service and technical feasibility for the proposed work.

Sending that recommendation answers the committee's request for advice. If the committee then selects it within its authority, the team can report the authorized asset programme. Isolating D and resuming service require the permissions that apply to this intervention. If finance assessed leasing service for C and replacing D instead, check the figures for modifying C and keeping D before relying on that assessment.

### EAM.12:6 - Bias-Annotation

A powerful specialist or committee can make its preferred criterion appear universal. Preserve the source and scope of the conditions used, the interests affected and the decision rights of other participants. An estimate from a recognized expert still needs to concern this option.

### EAM.12:7 - Conformance Checklist

Do all relied-on results apply to the same option and use? Is the result advice, selection or authorization, with its actual recipient and scope? Are financial evidence, spending allocation, service obligation and technical support distinct? Using the recommendation and the terms available to the recipient, which steps could go ahead and which still need evidence or permission?

### EAM.12:8 - Common Anti-Patterns and How to Avoid Them

Collecting favorable signatures without reconciling their assumptions leaves the option unsupported. Compare the relevant content of the results.

Using a budget approval as permission to operate or isolate equipment changes the scope of authority. Obtain the decision for the actual act when it is needed.

### EAM.12:9 - Consequences

The recipient gets one usable answer with its reasons and conditions. Some decisions remain conditional while adequate advice is delivered. The comparison can identify the missing result to seek and who remains responsible for implementation.

### EAM.12:10 - Architectural Rationale

The pattern integrates results at the asset decision because no single specialty owns all of its premises. It preserves the actual distribution of authority. Separating the requested result from later actions allows adequate advice to complete the request for it.

### EAM.12:11 - SoTA-Echoing

The common professional source account connects asset value decisions to multidisciplinary contributions. This pattern favors content reconciliation over a generic approval checklist.

### EAM.12:12 - Relations

[EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict)–[EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) provide reconciled alternatives, combinations and timing. [MNT.6](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response) and [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) supply their maintenance results; [OPS.10](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) supplies the relevant service comparison; [SYSE.13](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) supports configuration applicability. [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) supports useful advice and proportionate evidence demands.

### EAM.12:End

## EAM.13 - Track Realized Outcomes and Reconsider Asset Plans

> **Type:** Method
> **Status:** Stable

### EAM.13:1 - Problem frame

Use this pattern when observations can change an asset plan or the explanation for its results. Work has been completed or money spent, but the practitioner needs to know whether the required service and expected value have been obtained.

Begin with the assumption or outcome at issue. Report the supported finding. When the commission includes a decision about the plan, establish whether the evidence supports continuing, revising, stopping or reframing it. An adequate operating observation can answer the question without a new monitoring programme.

### EAM.13:2 - Problem

Intervention completion, resulting configuration, delivered service and realized value can be collapsed into one success report. A changed price or demand can then be mistaken for poor intervention performance, while a completed installation can conceal an unfulfilled service contribution. Conversely, every variance can trigger an investigation that costs more than the useful answer it could provide.

### EAM.13:3 - Forces

Timely adjustment protects service and resources, while premature reaction to noise can destabilize a sound plan. Attribution requires more evidence than observing a difference. To change a particular decision, information must reach someone who can interpret and act on it in time. Later evidence may still settle an explanation owed or change a future decision.

### EAM.13:4 - Solution

Recover the selected asset plan and the assumptions whose truth matters now. Name the service, cost, condition, risk or continuing burden being compared, its population and interval. Preserve the distinction between a predicted consequence and an adopted requirement.

Obtain the applicable observations. Match the actual configuration, duty, measurement and reporting window to the claim. Use MNT or OPS results already available when they answer the question. A work-completion record can establish what was done without establishing the resulting service.

Compare observed and expected quantities on the same basis. Check for changes in exposure, demand, prices or accounting boundaries. To isolate a tariff difference, price the same billed usage under both schedules and state which usage you held fixed. For an effect of the intervention, examine what would have happened without it under comparable conditions (§11). Keep a descriptive variance separate from a causal conclusion that needs more evidence. Use the plan or service terms to identify which recipients and periods must be assessed together. Compare a forecast of delivery with what reached the recipients. For a forecast of unrestricted demand, also estimate or bound what rationing kept out of the delivery records (EAM.4 §4.2). To check a service promise, compare what was provided with what was owed on the applicable terms. If each district is owed a quantity in each period, separate totals by district and by period can conceal a shortfall in a particular district during a particular period. A verified finding covering the required district-period pairs can settle compliance. A total for the service as a whole can be sufficient when that is the commissioned result.

Where a decision is due, identify what the observation changes. Continuing the current policy can be justified even when an explanation remains uncertain. A service failure or invalid engineering qualification can require a supported immediate response while its cause is investigated. A changed cost assumption can reopen the option comparison without erasing evidence of functioning.

Consider further inquiry by its attainable contribution. Identify what answer could change the plan or warranted claim, when it could arrive and the full burden of obtaining and using it. Existing observations may support the necessary update.

Report what the observations establish. If a decision about the plan is due, explain what the evidence warrants keeping or changing, or what still prevents that decision. Identify the condition that would change the next action. Adopt a revision when the assignment and authority cover it. Use [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system), [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) or [EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) only when the recurring arrangement, reusable Method or cultural process is the object needing change. Stop when the present outcome question is answered.

### EAM.13:5 - Archetypal Grounding

In a constructed later observation, annual expenditure for the selected policy is €1.95 million against the planned €1.85 million. Applicable bills show a €0.12 million tariff effect, while the remaining expenditure is €0.02 million below the comparison basis: 1.85 + 0.12 − 0.02 = 1.95.

These figures reconcile the €0.10 million variance for that period. The reason for the other €0.02 million reduction remains open. To use the tariff in a future comparison, establish that it will apply to the relevant work and dates. To judge service, use observations of what reached the specified recipients under the applicable conditions. A bill can supply those observations when it records the service as well as its price. The monetary variance alone leaves equipment performance open.

If C's installation is complete but measured usable North capability is below the required wet-season delivery, the practitioner reports the shortfall to those responsible for the operating and engineering decisions. Expenditure within budget does not settle it. The continuing supported options and response conditions remain explicit while the cause is examined.

### EAM.13:6 - Bias-Annotation

Reports can favor easily counted expenditure and completed jobs over difficult service outcomes. Survivorship, changed reporting and unequal observation can also distort comparisons. Preserve the actual population and window, including material missing observations.

### EAM.13:7 - Conformance Checklist

Are work completion, resulting configuration and realized outcomes distinct? Does the comparison preserve the links between recipients, service and periods that the prediction or promise concerns? Does the proposed action follow from the observed difference, and is any stronger causal claim supported? Have you made the required checks? Would further optional inquiry justify its cost?

### EAM.13:8 - Common Anti-Patterns and How to Avoid Them

Calling a completed project a realized benefit skips the receiving service. Obtain the outcome evidence needed for that claim.

Treating every variance as a reason for organizational redesign misidentifies the subject. Resolve the changed assumption before choosing a broader intervention.

### EAM.13:9 - Consequences

Asset plans can adapt to actual service and changed conditions while retaining useful earlier evidence. Some uncertainties remain without blocking sufficient decisions. Continuing observation has a cost, so it follows the claims and decisions that depend on it.

### EAM.13:10 - Architectural Rationale

Outcome comparison returns to the assumptions used in the choice because a generic performance dashboard can answer a different question. Separating description, cause and decision permits timely action while a causal explanation remains unresolved.

### EAM.13:11 - SoTA-Echoing

For deciding whether new observations require an asset-plan revision, select a matched comparison of the actual outcome with the premise used in the decision, followed by reconsideration of the affected future option. Adopt [FPF C.16](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c16---measurement--metrics-characterization-mmchr)'s comparison-basis discipline and [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden)'s connection between an inquiry and the decision it can improve. Distinguish the observed variance, its explanation and the next choice. In the expenditure example, the bills establish a past price effect. A future price premise needs evidence for the new period. Service can be assessed from the same records when they also establish what was delivered. This yields a usable current answer without waiting for a general explanation of the intervention's effectiveness.

When the question concerns attributable effects, consider an experimental or quasi-experimental impact evaluation. The *Magenta Book: Central Government guidance on evaluation*, updated 15 May 2026, chapter 2, [“Experimental and quasi-experimental approaches to impact evaluation”](https://www.gov.uk/government/publications/the-magenta-book/magenta-book-central-government-guidance-on-evaluation-html), supplies that comparator: comparison with a defensible unaffected group or period, supported by adequate data. Where a credible comparison is possible, adapt the design to the effect the recipient needs to establish or rely on. Weigh the additional evidence against the design work, data needs and delay. When updating a plan only calls for a supported change to a cost assumption, you can leave the effect of the intervention open. The guide also allows other impact-evaluation approaches where a credible counterfactual is unavailable. Reopen the choice when a repeat-investment decision depends on the intervention's effect, unexplained changes reverse the supported plan, or newly available comparison evidence makes a consequential causal inquiry worthwhile.

### EAM.13:12 - Relations

[EAM.12](#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) can be used to integrate advice or to reach a decision within the commissioned authority. When comparing observations with the adopted plan or acting on it, obtain the effective decision and its conditions from the applicable act or record. [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis), [EAM.5](#eam5---assess-asset-condition-and-performance) and relevant MNT/OPS results supply observations and applicability. [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions)–[EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) receive changed assumptions; [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system)–[EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) address recurring practice questions when they arise. [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) supports the inquiry decision.

### EAM.13:End

## EAM.14 - Decide Whether and How to Change the Asset-Management System

> **Type:** Method
> **Status:** Stable

### EAM.14:1 - Problem frame

Use this pattern when the way asset management is organized prevents or threatens a result that the recipients need, or when you want to know whether they could get it with less effort. A configuration record may be joined to the wrong asset, a needed capability may be unavailable or the only authorized role may have been withdrawn before the first decision falls due.

Start with the asset decision or other result at issue. Trace the work it takes and the responsibilities, information, tools and authority it requires. Evidence of repeated failures can reveal the difficulty. A governing rule or a known resource limit may already establish that a proposed arrangement cannot work. Return a supported decision to retain or change it.

### EAM.14:2 - Problem

An organization can possess policies, software and a complete asset register while its practitioners still cannot make a timely supported choice. A management-system document describes requirements or an arrangement. To establish whether that arrangement works, check whether the responsible participants can perform the work, obtain the information and exercise the required authority. A timely result can still depend on repeated work whose cost falls on another team.

### EAM.14:3 - Forces

A shared arrangement can reduce duplication while creating a bottleneck or common failure. Standardization helps reuse but can obscure local service and asset differences. Changing tools or responsibilities consumes migration, learning and continuing support work whose burden can exceed the improvement.

### EAM.14:4 - Solution

Name the required asset-management result, its recipient and the conditions for using it, including when it is due. For a failure that occurred, establish what was observed and distinguish its suspected cause. For a proposed or newly changed arrangement, use its actual powers, resources and interfaces to determine what it could deliver.

Recover the arrangement needed for that result: the participants and other systems involved, responsibilities, information, tools, capabilities and decision interfaces. Work back from the recipient’s use. For each contribution it depends on, compare what the next participant needs with what the supplier can provide in time. Follow the current or proposed work forward, including corrections. Where could a contribution fail? Even if the result is satisfactory, who repeats work, waits or has to recover missing information? The asset System being managed and the organization performing asset management are different subjects.

If a result fails or is at risk, trace the first missing or unusable contribution back to the condition it lacks. Who could provide the input, secure access or put the required authority into effect in time ([OCE.6](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce6---establish-holder-assignments-and-enabling-relations-for-organization-change) §4)? For repeated work, ask whether one preparation could serve several uses. Check its validity for each and keep any required fresh or independent work. [OPS.11.1](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops111---construct-and-reconcile-operating-models-across-scales) §4.2a helps develop these alternatives. If the division of work is open, try moving the preparation while leaving the judgement with whoever is responsible for it ([OCE.4](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce4---design-an-organizations-contribution-architecture) §4.0). Compare the alternatives for the arrangement. These might include retaining the current arrangement, repairing one information correspondence, changing a responsibility, providing a capability, altering a decision interface or replacing a tool. Explain what each alternative would mean for the needed result and what it moves elsewhere.

Include the whole burden: design, access, migration, training, disruption, operation and maintenance of the changed arrangement. Preserve applicable authority and obligations. Identify who can authorize the proposed change or trial and on what terms. Obtain that decision when approval or implementation is part of the assignment.

Recommend retention or a change whose expected result meets the stated need and whose supported gain warrants its whole burden. Compare adequate alternatives under the relevant priorities, retaining unresolved trade-offs for whoever has authority to decide them. When several explanations fit, check whether one remedy would work under all of them. If the choice depends on the cause or the cause itself is at issue, follow each explanation to the first difference in what someone could receive or do. Look for evidence of that difference in the work itself, a record of it or the account of someone who could observe it. Say which explanations remain possible. Seek optional evidence when what it could settle in time warrants the cost, delay, risk and work displaced. A conditional recommendation or authorized bounded attempt can be the useful result. If an obvious correctable mismatch already explains the difficulty, recommend the repair or decide on it within your authority.

Choose the realizing practice by what must change. An information correspondence can be corrected through EAM.3. Use [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) to compare already assigned work with available resources and adjust case allocation, release or coordination within existing responsibilities and authority. This includes giving another case to an already qualified and authorized performer. OPS.11.1 helps identify the activities, shared resources and completion conditions when that operating model is unclear.

Use [OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) for a change to organizational responsibilities or decision rights, or to establish agreed responsibilities that participants cannot yet exercise. Supply the selected arrangement or authorized bounded attempt, receiving result, participants, representative work, service conditions and recovery needs. When entrusted with a trial or implementation, use matching evidence first. For the remaining question, arrange for the participants to work from the request, scheduled event or continuing duty through to a result the recipient can use, and to handle any exception covered by the undertaking or liable to defeat it. Check actual use when the assignment calls for it. To find omissions, compare the returns with what was due under the orders, agreements or service calendar. If participants must notice when to act, look for evidence under the usual working conditions before anyone supplies an extra reminder. A prompted response can show what they do once alerted. Establish who can supply missing access, support or authority. Use evidence of those participants’ subsequent work when continued capability is at issue.

Bring back the capability that the evidence supports, with its participants, work conditions, retained support and limits, or the missing condition and next repair. Use that evidence to judge whether the participants can deliver the required result in time. To check a claimed saving, compare effort before and after on like jobs, including work shifted to others and continuing support. Did the work the change was meant to remove or shorten actually decrease? Compare other possible explanations and leave the cause open if the evidence does not distinguish them (EAM.13 §4). When correcting the mismatch under [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) answers the recipient's information question, the practitioner can provide that answer and finish the inquiry. Selection, implementation and observed effect remain different facts; preserve the fallback needed by current decisions.

Return the retained or changed arrangement and the condition that would reopen it. Use [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) for a reusable Method change and [EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) for a cultural-process question.

### EAM.14:5 - Archetypal Grounding

In a constructed appraisal office, four cases a week each lose 1.5 practitioner-hours because cost and condition records use inconsistent station identifiers. The observed burden is six hours a week. A proposed maintained correspondence and one responsibility for returning mismatches requires twelve hours to establish, including training, then half an hour a week to maintain.

Over ten comparable weeks, continued rework would consume sixty hours if the observed rate persists. The bounded repair would consume 12 + 10 × 0.5 = seventeen hours if it removes that mismatch. A proposed new application requires eighty hours to establish and two hours a week to support: one hundred hours on the same horizon. These are explicit teaching assumptions, and consequential error risk must be compared separately from time.

If the remaining error risk is acceptable, the time comparison favours the bounded repair. Check whether matching actually improves. The projected forty-three-hour difference is not a claim of realized savings. If records reveal that the mismatch was only a symptom of an unresolved configuration, [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis)'s information question remains necessary.

In a larger constructed variant, a new arrangement changes the roles' ongoing responsibilities: the cost analyst is to request a joint appraisal, the condition engineer is to resolve the unit correspondence with the source, and the committee secretary is to return an incomplete contribution to the responsible participant. All three use the maintained unit correspondence when preparing and receiving the appraisal. These contribution and return responsibilities must become workable. Once the authorized arrangement or trial decision is supplied, [OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) can exercise an appraisal from its request through comparison to a usable committee packet, including an unknown-unit case. If the condition engineer lacks effective access, the useful first result is that missing access and the responsible provider's required action. After it is supplied, representative later appraisals can establish what the new arrangement actually supports. The result states the observed conditions and remaining limits; purchasing the shared tool does not establish that capability.

A different office may already have adequate responsibilities but have four engineer-hours available for twelve assigned condition checks, each requiring a separate half-hour of the engineer’s time. The four-hour total can support at most eight checks. Suppose one qualified engineer can use those four hours in time, the material is ready and eight checks fit the available windows. The practitioner uses [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) to compare which checks to release now and when to do the four still to be done, carrying the effects on the asset decisions. OPS.11.1 relates the checking step to the analyst's and secretary's work before anyone promises completed appraisals. When these choices lie within existing responsibilities and authority, this is operating coordination; a changed allocation does not itself require redesigning the contribution relationships.

### EAM.14:6 - Bias-Annotation

Software providers and organizational sponsors can make their solution define the problem. Include work shifted to frontline practitioners and service users. A structurally neat responsibility chart is not evidence of usable capability or information access.

### EAM.14:7 - Conformance Checklist

What establishes the failure, the risk to the required result or the burden of obtaining it? Does the change address the responsible arrangement? Are implementation authority, whole burden and the intended outcome explicit?

### EAM.14:8 - Common Anti-Patterns and How to Avoid Them

Purchasing an application and declaring the management system realized skips the work and relationships needed to use it. Establish the actual capability and interfaces.

Changing the organization to fix one record mismatch can impose needless burden. Compare the bounded correction with the larger alternatives.

### EAM.14:9 - Consequences

Practitioners can obtain a more usable arrangement or retain an adequate one. The change can have migration and continuing costs, and its effects need observation at the intended result.

### EAM.14:10 - Architectural Rationale

The pattern's subject is the arrangement that performs asset management. Keeping it separate from the managed assets, reusable Methods and cultural processes makes the proposed intervention and its evidence testable. The realizing practice follows the needed change: OPS supports operating coordination within existing responsibilities, while [OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) supports changing organizational responsibilities or decision rights and making agreed responsibilities workable. [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) uses the resulting capability and its limits to reconsider the asset-management arrangement.

### EAM.14:11 - SoTA-Echoing

For a recurring failure, identify the missing or unusable contribution. If the decision is sound but the effort is in question, identify the operations that consume it. Compare a bounded change with keeping the current arrangement and with wider changes, including their continuing burden. For operational adjustment within existing responsibilities, use the coordination in [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) and the OPS.11.1 operating model. When the difficulty requires organizational realization, adapt the complete contribution and exception test in [OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) (§§4.1–4.6) to the asset-management work that participants must be able to perform.

When the source of repeated failures is unclear, follow the affected decisions across teams. A broader assessment can reveal a missing responsibility or shared information problem beyond the first decision examined. If an agreement requires an asset-management maturity assessment, apply the named scheme to the organization and activities it covers and report its result on those terms. To assess a local repair, check what the recipient can now obtain from the corrected contribution. In §5, a verified match of the records for the same asset can settle the information question even if the organization's assessed class stays the same. GFMAM describes the scope of its assessment and the tailoring of its guidance. [GFMAM, *The Asset Management Landscape*, third edition (2024), pp. 9–10](https://gfmam.org/sites/default/files/2024-06/GFMAM_AM_Landscape_v3.0_English_2024.pdf#page=9)

[OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) supplies the realization operations and their result limits; the constructed office comparison estimates the work under its stated assumptions. If the recipient needs to know whether matching has improved, examine subsequent appraisals. The GFMAM assessment is retained for the wider question. Reopen this choice if failures extend beyond the selected flow, the correction leaves the problem unexplained, or a wider assessment reveals a common cause that changes the proposed arrangement.

### EAM.14:12 - Relations

[EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) can reveal the recurring problem and [EAM.3](#eam3---establish-the-asset-information-and-configuration-basis) the information mismatch. [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) addresses reusable ways of doing the work; [EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) addresses transmission and continued practice. [FPF A.22](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22---structure-and-structural-views) supports selected structures and [FPF C.32.MWA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) the needed synthesis across unlike practice structures. [OPS.11](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) and OPS.11.1 support workload and flow adjustments within existing responsibilities. [OCE.9](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) supplies a qualified realization or missing-condition result when organizational responsibilities or decision rights must change, or agreed responsibilities must become workable.

### EAM.14:End

## EAM.15 - Decide Whether and How to Change Engineering Asset-Management Methods

> **Type:** Method
> **Status:** Stable

### EAM.15:1 - Problem frame

Use this pattern when you need to know whether the way you make asset decisions still answers the questions that matter or a new technique could improve it. A condition ranking fails a coupled investment choice, a forecasting model no longer fits demand, or a new optimizer promises improvement without accounting for its data and interpretation burden.

Start with what the decision must secure for the service. Trace how the appraisal could reveal a shortfall or rule out a programme. Return an adequate existing Method, a supported change or an explicitly qualified candidate. A new standard edition or tool release alone is not a reason to replace the repertoire.

### EAM.15:2 - Problem

Template, software and vocabulary changes can be mistaken for Method improvement. Conversely, a changed rule for eligibility, comparison or stopping can be hidden inside a spreadsheet update. Selecting techniques by fashion leaves their actual contribution and continuing burden unresolved.

### EAM.15:3 - Forces

Reusable Methods improve consistency while their assumptions can fail as assets and environments change. More sophisticated analysis can improve a consequential choice but demand unavailable evidence or displace useful work. General reuse needs enough explanation of applicability without freezing one context's inputs as universal rules.

### EAM.15:4 - Solution

**What must the appraisal settle?** Is one programme that meets the service obligations enough? Do you need the best outcome, all the programmes that tie for it, or a choice you can still exercise after inspection? Identify the reasons the decision maker must give. Recover what the current method takes into account, which alternatives it builds and compares and what can stop the search. If it already supplies the result and grounds required, use them. A decision about one programme can be settled even when the question about future use of the method remains open.

**Could two appraisals miss the same thing?** Work back from the service owed. Compare that duty with the demand recorded, including outstanding requests and users who could not get service ([EAM.4 §4.2](https://fpf.tools/EAM.4:4.2)). Where a demand could be missing, keep the reported figures and vary that demand within the conditions of use. Could the recommendation fail an obligation, miss a better plan or lose a required justification ([EAM.16 §4](https://fpf.tools/EAM.16:4))?

Even with complete demand figures, which combinations of work could never reach the comparison? Follow a job through the first rule that could discard it. Would sharing an outage with other work reverse a comparison of individual costs? To protect one best outcome, look for a feasible replacement ranking at least as high for every feasible programme excluded, or show why the others could not improve on the best retained choice. Check the replacements among the programmes **retained**. If you must return all the best programmes, has the rule also kept every one that could tie for first place ([EAM.9 §4](https://fpf.tools/EAM.9:4))? To protect a later choice, can the crews prepare once and honour every promised option using what they will know in time ([EAM.10 §4.3](https://fpf.tools/EAM.10:4.3))?

**Which step would we change?** At the first gap, distinguish missing information, a tool failure or an organisational bottleneck from a rule that gives the wrong answer even with every input available. If the comparison discarded a possible winner, try admitting the combination before changing the cost estimates. To reduce effort, look for costly work even if the selection was sound. What does the recipient need from that step? If it loses a distinction, try preserving it until the comparison is made. If earlier evidence could settle the question, check which other obligations still require the step or its result before proposing an earlier stop (A.3.1.MV §4.4). Compare the existing way with materially different alternatives on the same question. Consult the relevant current technical sources, preserve their scope and identify what each alternative changes in practice. A different rate or asset price can be an input change; a different eligibility or selection rule can change the reusable way of doing.

Test the claim made for the method. To choose a comparison case, start with an asset-management task in the intended range. If the methods handle a condition differently, try varying it within that range. Compare what each can establish with the information available at the time and what work it takes. One admissible failure refutes a guarantee over the stated class. A proof about the selection rule, or an exhaustive comparison for a defined finite set, can establish what it returns under those premises. To judge the effort and quality of work in practice, establish what practitioners actually did with the information and resources available.

Compare the whole burden of obtaining, using and maintaining the proposed technique, including model fitting, data, interpretation, training and displaced decisions. Meet any requirement for evidence or for a particular trial on its own terms. Choose optional inquiries or trials only when what they can establish in time could change the choice or warranted claim enough to justify their full burden (C.11.DUA §4.2).

State the selected disposition. Retain a sufficient Method, adopt a supported change within actual authority, keep a candidate for a bounded trial or return the specific unresolved result. A current answer to one asset question need not wait for a general field-effectiveness study.

When later users need to distinguish a reusable variant, candidate lineage, changed description or tool, use [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant)'s provenance and reuse guidance. Preserve which operations are proposed, where they came from, the conditions and tests supporting them, and what remains untried. A desk calculation can establish how a proposed comparison works on supplied inputs. For a report of actual application, establish that the operations were used on the appraisal occasions covered by the claim. A trusted count of distinct qualifying occasions can settle a threshold. To attribute an appraisal decision to a particular person, service or decision body, establish which choice that participant made with the information and assistance then available.

Keep the applicable repertoire and its reconsideration conditions discoverable to users. Reopen it when a new problem, evidence or technical result changes its contribution; avoid mandatory refresh merely because a date or publication changed.

### EAM.15:5 - Archetypal Grounding

For CityWater, consider the candidate rule “take the assets in condition-priority order and fund each individually preferred option without revisiting earlier allocations.” A priority order D, C, A, B would allocate 3 to D replacement, 3 to C modification and 2 to A refurbishment, exhausting the capital before B's required option. The rule fails to supply the needed four-station programme under the declared conditions.

Combination comparison instead finds FFMK within capital and service constraints. This fixes the programme answer for the stated choices. The same result is a counterexample to a claim that the priority rule will always find a feasible programme over any class that includes this case.

For repeated use, practitioners can compare the techniques on representative cases with the same available inputs, recording unmet constraints, decision differences and total analysis effort. A bounded trial is useful when those real-use consequences can change adoption. Adding a more complex optimizer to a sixteen-combination problem needs a gain beyond producing the same answer.

### EAM.15:6 - Bias-Annotation

Successful demonstrations can overrepresent easy cases and expert users. Compare relevant failure cases, data availability and routine practitioner burden. A tool's technical benchmark can differ from the asset decision's useful result.

### EAM.15:7 - Conformance Checklist

What could the proposed procedure leave out before comparison? Does that loss matter for the result, reasons or choice promised? Is the changed object a reusable operation, an input, a description or a tool? Does the comparison use the same practical question and preserve applicability? Is the gain supported at the scope claimed, with full burden and candidate status visible?

### EAM.15:8 - Common Anti-Patterns and How to Avoid Them

Equating newer software with a better Method bypasses the receiving decision. Compare its contribution using relevant cases.

Treating one successful calculation as field effectiveness overstates the evidence. Keep the mathematical result and observed practice claim separate.

### EAM.15:9 - Consequences

The repertoire can remain useful as asset questions and technical knowledge change. Some incumbent Methods are retained, some candidates need evidence and some techniques are unnecessary for the current task. Maintenance of reusable guidance has its own cost and responsibility.

### EAM.15:10 - Architectural Rationale

The pattern concerns reusable ways of obtaining asset-management results rather than the organization or one asset choice. It uses direct technical comparison and the existing Method Engineering contribution.

### EAM.15:11 - SoTA-Echoing

The common source account distinguishes professional concerns from technical Methods, including the limits of ratio ranking and whole-cost comparison. This pattern compares applicable contemporary techniques for the working question.

### EAM.15:12 - Relations

[EAM.1](#eam1---frame-the-engineered-assets-and-required-outcomes)–[EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) supply the working questions and outcomes that motivate Method change. [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) supplies an arrangement change where needed; [EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) concerns cultural continuation. [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) supplies variant, provenance and reuse guidance. [FPF C.11.DUA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) governs the worth of additional inquiry and trials.

### EAM.15:End

## EAM.16 - Deliberately Continue and Change Engineering Asset-Management Culture

> **Type:** Method
> **Status:** Stable

### EAM.16:1 - Problem frame

Use this pattern when the question concerns how a bounded population generates, transmits, uses, recognizes, selects, retains or loses an asset-management practice. A new appraisal template has been distributed, but the practice leader needs to know whether planners and decision makers actually continue the intended way of comparing assets.

Begin with the cultural claim, the participants it concerns and the relevant interval. Return a supported account or a decision to retain, change, branch or stop a practice, with the limits needed by its recipient. Check what the commission or an applicable rule asks you to observe. If it calls for witnessing a particular appraisal, arrange access before the practitioner makes the choice. Weigh what optional inquiry could add against its full burden.

### EAM.16:2 - Problem

Teaching, access to tools, a declared policy and actual continued practice can be treated as the same event. A committee's selection of an asset can also be mistaken for cultural selection of the appraisal rule used to recommend it. These errors make an intervention appear effective before the relevant receiving or later activity is known.

### EAM.16:3 - Forces

Continuity preserves useful knowledge while changed conditions can make inherited practice ineffective. A centrally promoted rule can improve coordination or silence local evidence. Observing cultural processes takes access and interpretation work, and an intervention can impose burden on people beyond its sponsor.

### EAM.16:4 - Solution

State what the recipient needs to know or decide. Bound the practice content, population, setting and interval. “Asset-management culture” is too broad when the question concerns one appraisal rule among a particular group of planners and committee participants.

Distinguish the cultural processes that matter to that question. Generation concerns a proposed variant; transmission concerns its passage to recipients; receiving use concerns what they actually do. Recognition concerns which practice is treated as competent or appropriate; selection concerns which reusable practice is favored or continued; retention and loss concern what persists or disappears across later relevant occasions. Select the claims the current question requires.

Identify the participants in the claimed processes and the arrangements through which they interact. Include the descriptions and templates they use and the relevant teaching or decision activities. A document's presence can support an availability claim. It does not by itself establish teaching, actual use or continued use.

Select evidence for the particular process and population. To establish how a named practitioner reached a result, trace the choices in that practitioner’s work back to the inputs, help and alternatives available at each choice. Look for a calculation, observation or account of their work that distinguishes carrying out the operation from accepting its result. A report covering the eligible offices and periods may already establish a threshold of actual use if it counts the required activity. Evidence of distributing a template can cover every office while leaving its use open. A desk calculation establishes consequences under its premises. Committee recognition, later use and persistence require evidence of the corresponding decisions or work.

Give the supported answer now. If the recipient asks what current evidence establishes, a report of known transmission and unknown later use can be sufficient. If a finding about continued use is due and the evidence falls short, use assignments or case records to find relevant occasions, including those with no reported use. Look for evidence of what the participants did then. Make any required checks or report what prevents them. For optional inquiry, weigh what it could establish against the cost of access, interpretation, delay and displaced work.

To decide whether to change a practice, start with what the recipient needs. What did participants have to work with? Trace what each participant was shown, what that participant did and what reached the recipient. Where a contribution falls short or takes extra work, consider changing how people learn, perform or judge that part of the practice. Compare the proposal with continuing the practice. A revised example, peer demonstration, altered appraisal rule or recognition condition can affect different participants and processes. Name who is authorized to make that change, the intended contribution and the evidence that would support or defeat it. Do not infer authority from sponsorship, expertise or possession of the template.

Take a step in that work and trace what it supplies. Compare occasions with different equipment, information or support. Where would the same step cease to supply what is needed? If you omit or replace the step, set aside the information it supplied, too. What can the recipient get independently or from the replacement? To test a shortcut in an asset comparison, keep the figures it uses fixed and vary the omitted demands within the service obligations and available resources. Could the recommended programme fail, could a better one have been missed or could a reason the committee requires be lost? Group the cases by the conditions that make the difference. Consider a branch if one common instruction would lose a needed distinction or impose avoidable work. Can whoever selects the instruction tell which conditions hold in time? If not, look for an earlier indication or a procedure that works across the cases still possible. A branch keeps a distinct, condition-qualified practice for part of the population. Name each group, the relevant conditions, which rule it is to use, and the observations or other grounds supporting that choice. What must every group deliver, what evidence must it provide and who can authorise the work? Compare the gain with maintaining and explaining the variants, exclusion risks and the chance that someone will select the wrong one. Mere disagreement or a group's preference is insufficient.

Return which practice each group may continue or is proposed to adopt, the decision maker and their authority, the supported scope, and the reason. When the recipient needs a proposal to decide whether to make the change, the practitioner can submit the supported proposal and finish the inquiry. If the authorized decision is to branch, make the instructions for each group and the conditions for choosing among them available to the affected practitioners. Reconsider the branch if the conditions cease to distinguish the groups, a variant produces an unsupported decision, or the burden of keeping them separate outweighs the gain. Obtain later evidence of use or retention when the assignment, an applicable rule, the decision or the claim requires it.

### EAM.16:5 - Archetypal Grounding

In a constructed example, three CityWater planners receive a common-horizon appraisal template and attend a documented explanation. Those records establish distribution and teaching. The practice leader asks what is known about continued use. The investigator reports those facts and states that later use by planners and recognition by the committee have not yet been established.

Suppose two later appraisal records are then available. One uses the stated horizon and compares eligible combinations; the other ranks interventions by condition alone. The records show how each appraisal presents the options. To credit a planner or the committee with using either approach, establish what the records or other evidence show about their actions on those occasions. A record can include the decision itself. Continued use across the population and an effect of the teaching each need further grounds.

Before recommending a change, compare later appraisals with what the committee actually used. If planners miss a coupling, the practice leader can propose teaching them to test whether another intervention changes which options fit. If the appraisal already shows the dependence, check whether the committee received and considered it. Even if the committee selects FFMK, the choice of future appraisal rules remains with whoever can change them.

At another utility, appraisal records show central planners comparing programmes that share funding and outage windows. Depot planners sometimes appraise one asset in isolation. When can they omit the programme table? For a budget of ten units, suppose all other permitted work together uses at most four and either local option costs at most three. Funding cannot rule out either option. Check the other dependencies too. If other work cannot change the choice or its grounds, the depot can compare eligible options directly on the same service horizon and whole-life basis. If other choices still open could affect eligibility, preference or the grounds for either, return to EAM.10.

Suppose the authorized practice owner finds that avoiding these redundant tables warrants maintaining and explaining both forms at the assessed risk of misclassification. The owner retains the central programme comparison and permits the depot shortcut for independent choices. Both retain the service requirements and decision rights. A missed shared constraint reopens both the rule and the appraisal. Later use and retention still need evidence.

### EAM.16:6 - Bias-Annotation

Visible participants and formal documents can dominate the account while informal transmission and excluded practitioners remain unobserved. Avoid treating one group's preferred practice as universal competence. Account for who would bear the burden of changing the practice and whose interests would be affected.

### EAM.16:7 - Conformance Checklist

Are the practice content, population and interval clear? Does the evidence support the particular transmission, use, recognition or retention claim? If the finding concerns distinct local practices, what distinguishes them and why does the difference matter? To check the guidance, show how to select an applicable practice from what practitioners can tell in time (§4). To credit them with making that choice independently, look for evidence of their decisions, including what help they had. For example, someone who develops asset programmes may need to decide whether an individual appraisal suffices or interactions require a wider comparison. A commission confined to delivery of a practice can finish on evidence of that delivery. Is a proposed intervention directed at that process under actual authority, and is additional inquiry worthwhile for the requested answer?

### EAM.16:8 - Common Anti-Patterns and How to Avoid Them

To establish continued appraisal practice after training, examine use in later appraisals. If the only evidence is attendance, limit the finding to participation in training.

An asset decision is not automatically selection of a reusable Method. Identify which practice the relevant population is recognizing or retaining and the evidence for that conclusion.

Keeping two templates does not establish a useful branch. Distinguish the groups' working conditions, the rule each uses, the common requirements and the circumstances that reopen that choice.

### EAM.16:9 - Consequences

A practice leader can distinguish useful continuity, a supported change and uncertainty. Some investigations stop with a sufficient account. Cultural effects can remain unproven after a technical or organizational change, and different groups can legitimately retain different qualified variants.

### EAM.16:10 - Architectural Rationale

Cultural continuation has different subjects and evidence from asset outcomes, organizational arrangement or reusable Method design. Keeping those questions separate avoids inferring adoption from publication.

### EAM.16:11 - SoTA-Echoing

For the question of whether to continue or change one appraisal practice, adopt C.36:4's process-specific cultural account and adapt C.36.MC:4.1's qualified continuation, intervention and branching comparison. Establish what happened among the participants. Keep required tests. For an optional change or inquiry, compare what it could add to the practice, decision or finding with the full burden. This allows a sufficient account of known teaching and unknown later use, and gives a branch a population, rule, conditions and reason. Limit the conclusion to the participants, processes and occasions supported by the evidence.

A structured change-management programme can help carry a selected change across an organization. GFMAM's *Asset Management Landscape*, third edition, June 2024, section 4.5, supplies that comparator, including communication, training and reinforcement ([pp. 56–57](https://gfmam.org/sites/default/files/2024-06/GFMAM_AM_Landscape_v3.0_English_2024.pdf#page=56)). Adapt those activities when the intervention needs them. They do not answer the separate question of which planners used a particular comparison on later occasions. For the two-record case, beginning a wider rollout would add participant and coordination work before the evidence identifies the needed change; the selected account can already return the known difference and its limits. [FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) and [FPF C.36.MC](../../FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture) provide the distinctions and decision operations. Reopen the comparison when later observations show a failure shared across the bounded groups, the branch no longer separates their conditions, or an attainable intervention can improve the required practice enough to justify its wider work.

### EAM.16:12 - Relations

[EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) supplies outcome observations, [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) arrangement questions and [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) reusable Method proposals. [FPF C.36](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering) is the direct general cultural contribution. [FPF C.36.MC](../../FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture) helps establish how an asset-management practice is passed on and used, and whether to continue it, change it or maintain distinct variants for different groups (§4.1). Distinguish a proposal from observed use and later continuation.

### EAM.16:End

# Cross-Pattern Applications



## EAM.Application:1 - APP-EAM-01 - One asset and a supported value comparison



### EAM.Application:1.1 - Shared CityWater premises

CityWater 2027 is a fictional utility with twelve pumping stations in two service areas. A and C are in North; B and D are in East; the other eight stations supply the remaining capability and are unchanged by the compared options. A, B and D have abnormal vibration. Existing, case-supplied diagnostic accounts distinguish their conditions and support the particular interventions below; the vibration label alone supplies neither diagnosis nor a life estimate.

The case supplies an existing water-delivery mandate issued by CityWater's water-service authority. It requires water of the stated quality and minimum delivered North/East rates of 700/700 m³/h during the dry work window and 1,100/900 during the wet season. The case assigns revision of this mandate to the water-service authority; the infrastructure committee chooses the asset programme within it.

Separately, the supplied operating account gives normal usable North/East capability of 1,000/1,000 m³/h. North needs an additional 100 m³/h during the wet season. Either shortlisted C option supplies 200 m³/h, through modification or a qualified leased service. During a dry-window outage, A removes 200 from North and C removes 300; B and D each remove 200 from East. One A or C outage fits the dry requirement, but their simultaneous outage gives only 500 and does not. Simultaneous B and D outages leave 600 in East and also fail. These are finite supplied service bounds, not a hydraulic model or a probability of reliability.

The case supplies applicable engineering and service-risk qualifications for each shortlisted policy, including the supported fallback and response to abnormal conditions. These qualifications cover the stated duty and horizon. The supply totals describe only the specified cases. If a qualification is absent or invalidated, use [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) to exclude that option from the eligible comparison and identify the missing specialist result, whatever its financial cost.

The comparison horizon is the five years beginning with the initial 2027 decisions. All values are constructed millions of constant-price euros, from the utility's stated perspective. The real discount rate is 3% solely for this example. Initial capital and initial operating cash occur at time zero; recurring costs occur at each year end; residual value occurs at the end of year 5. The supplied terminal values represent remaining service value, net of the stated exit costs, on the same basis for every option. A different sale/withdrawal decision needs its own terminal-value basis. Different technical lives do not disappear at the five-year boundary.

The annual amounts include the specified energy, routine maintenance, inspection, contingent response and continuing service costs under each policy; do not add them again as a separate generic risk allowance. A material unpriced consequence remains outside the sum and must retain its own criterion. For the two CityWater comparisons assume that once the service, engineering, funding and timing limits are met, the committee values no remaining difference between the eligible options except their present cost. Historical expenditure is sunk for this future choice. Accounting depreciation is not an additional cash outflow. Financing and tax effects are held equal in this constructed comparison; a real difference would require explicit treatment by its supplying practice.

Define `a = Σ(t=1..5) 1/(1.03)^t = 4.579707187` and `d = 1/(1.03)^5 = 0.862608784`. For each option, `present cost = initial capital + initial operating cash + annual cost × a − terminal value × d`.

| Asset/option | Initial capital | Initial operating cash | Annual cost | Terminal value | Whole team/outage days | Present cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A: refurbish (`F`) | 2.0 | 0 | 0.30 | 0.40 | 2 | 3.028869 |
| A: replace (`R`) | 3.5 | 0 | 0.18 | 1.30 | 3 | 3.202956 |
| B: refurbish (`F`) | 2.0 | 0 | 0.35 | 0.40 | 2 | 3.257854 |
| B: replace (`R`) | 3.5 | 0 | 0.18 | 1.30 | 3 | 3.202956 |
| C: modify (`M`) | 3.0 | 0 | 0.20 | 0.80 | 3 | 3.225854 |
| C: leased service (`L`) | 0 | 0 | 1.20 | 0 | 1 | 5.495649 |
| D: continued-use policy (`K`) | 0 | 0.50 | 1.00 | 0 | 1 | 5.079707 |
| D: replace (`R`) | 3.0 | 0 | 0.35 | 1.20 | 3 | 3.567767 |

Each duration includes the required isolation, intervention, testing and return for that option, using one already qualified and available team. Prerequisite design, procurement and non-outage preparation are supplied as complete before the window. Days denote the same staffed whole-work windows in both the calendar and the estimates; they are not individual person-days. These are teaching inputs, not equipment procedures or industry duration norms. For a real case, use the [MNT.7](../Engineering%20DPF%20Suite/MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) result rather than assuming those inclusions.

The D continued-use policy is a supported five-year service policy with the specified initial maintenance intervention, recurring maintenance, response and backup provisions. A one-year condition forecast alone would leave four years unsupported. The case's qualification is conditional on unchanged duty and the identified failure mechanism; a new structural finding invalidates it. Diagnosis, evidence of repair effectiveness and permission for the intervention have their own grounds.



### EAM.Application:1.2 - The request about D and its answer

The infrastructure committee asks the EAM practitioner whether D should continue under the supported maintenance policy or be replaced now, assuming both choices have funding and a suitable window. A maintenance planner can use the functioning evidence to recommend the initial 0.50 intervention. The committee has asked the asset practitioner to compare the value of that policy with replacement over the same service horizon.

Continued use costs `0.50 + 1.00 × a = 5.079707`. Replacement costs `3.00 + 0.35 × a − 1.20 × d = 3.567767`. Replacement saves 1.511940 in present cost within the admitted comparison. The practitioner can therefore recommend replacement under the supplied service, engineering, funding and timing conditions. Ordering the work and accepting the asset back into service are separate actions.

The comparison also gives a useful stop for inquiry. Holding the other inputs fixed, continued use and replacement are equal when the continued-use annual cost is 0.669861. An existing justified range of 0.95–1.05 does not reverse the recommendation, so a new cost investigation solely to decide between these options is unnecessary. A credible annual cost of 0.60 would reverse that economic choice; a credible result about that possibility could be useful if obtainable in time at a justified total burden. This is sensitivity, not a probability distribution. The EAM practitioner uses the specialist's engineering assessment of D's stated duty and the water-delivery mandate in the shared premises above to establish which policies remain eligible. The sensitivity calculation answers only the cost question.

If the operator asks only about present condition or the intervention needed to maintain the already selected use, the maintenance practitioner can answer by supplying the applicable condition account or intervention recommendation. When the question is instead which asset option offers better value over this horizon, the EAM practitioner supplies the additional comparison even though there is only one asset.



### EAM.Application:1.3 - When the complete policy is still missing

The D comparison above starts from complete, supported policies. When a new request instead supplies only an initial repair price, use [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) to construct the policy and [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) to compare it with the alternatives. In the separate example of asset E, initial work supports three years but the service is required for four; the further overhaul, its window and temporary service belong to the alternative. Omitting that work reverses the apparent cost preference while leaving year four unsupported.

[FIN.6](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects) guides construction of the dated financial account for the stated technical policy, and [FIN.7](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation) guides its ending valuation. Moving only the end of the explicit table to year two requires a value that represents the same later cash and ending premise; [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) shows that the whole present cost and preference remain unchanged. Ending the service at year two instead changes the required policy and uses actual exit consequences. A different supplied valuation must be reconciled to its changed assumptions before it can change the recommendation. If an observation later changes technical support or the ending premise, [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) returns the affected policy to [EAM.8](#eam8---generate-maintenance-renewal-and-retirement-alternatives) and the comparison. D's supplied five-year premises and the programme calculation below remain their own case.



## EAM.Application:2 - APP-EAM-02 - The same asset in a constrained programme

CityWater's funding board has allocated 8 for initial capital, a separate 0.60 for initial operating expenditure and 3 for annual operation. The infrastructure committee is authorized to select the asset programme within those allocations; changing an allocation requires a decision by the funding board. The operating plan separately supplies twelve available team/outage days before the wet season. These allocations, authorities and operating conditions are constructed case premises. No later funding is assumed in this base comparison. Each station needs one of its two qualified options. Enumerate the sixteen combinations to compare the complete programmes.

Codes below follow asset order A/B/C/D. Every row satisfies the initial and recurring operating allowances and the twelve-day bound; the base funding column identifies the remaining capital constraint. The service checks still require a non-overlapping schedule for the connected outages.

| Combination | Initial capital | Days | Total present cost | Base funding eligible? |
| --- | ---: | ---: | ---: | --- |
| `FRMR` | 11.5 | 11 | 13.025446 | capital exceeds 8 |
| `FFMR` | 10.0 | 10 | 13.080344 | capital exceeds 8 |
| `RRMR` | 13.0 | 12 | 13.199533 | capital exceeds 8 |
| `RFMR` | 11.5 | 11 | 13.254431 | capital exceeds 8 |
| `FRMK` | 8.5 | 9 | 14.537386 | capital exceeds 8 |
| `FFMK` | 7.0 | 8 | 14.592284 | yes |
| `RRMK` | 10.0 | 10 | 14.711473 | capital exceeds 8 |
| `RFMK` | 8.5 | 9 | 14.766371 | capital exceeds 8 |
| `FRLR` | 8.5 | 9 | 15.295240 | capital exceeds 8 |
| `FFLR` | 7.0 | 8 | 15.350138 | yes |
| `RRLR` | 10.0 | 10 | 15.469327 | capital exceeds 8 |
| `RFLR` | 8.5 | 9 | 15.524225 | capital exceeds 8 |
| `FRLK` | 5.5 | 7 | 16.807180 | yes |
| `FFLK` | 4.0 | 6 | 16.862078 | yes |
| `RRLK` | 7.0 | 8 | 16.981268 | yes |
| `RFLK` | 5.5 | 7 | 17.036166 | yes |

`FFMK` is the minimum-cost eligible combination: refurbish A and B, modify C and retain D under its supported policy. It uses 7 of capital, 0.50 of initial operating cash, 1.85 annually and eight team/outage days. Its total present cost is 14.592284. A feasible twelve-day calendar under these premises can place A on days 1–2, B on 3–4, C on 5–7 and D on 8, with four uncommitted days. Each restored station is available before another dependent station is removed. The uncommitted allowance does not establish that all disturbances fit.

The individual D recommendation remains true under its assumptions, but replacing D while retaining both refurbishments and C modification needs 10 of capital and is infeasible at 8. `FFLR` frees C's capital through leased service and replaces D, but costs 15.350138 overall. The unused 1 of capital is not an extra benefit or an instruction to spend it.

Three separate changed-condition branches show the decision's sensitivity:

- With the funding board's capital allocation raised to 10 and the other premises unchanged, `FFMR` becomes best: both refurbishments, C modification and D replacement, present cost 13.080344 and ten days. Use the larger feasible set once the funding board has authorized the increase.
- With only seven team/outage days and the original capital limit, `FRLK` becomes best among the supplied options: refurbish A, replace B, lease C's added service and continue D. It takes seven days, 5.5 capital and costs 16.807180. A cheaper eight-day combination does not fit merely because each job fits separately. Another qualified team or extended window would be another explicit alternative with its own full cost and service implications.
- If a new engineering finding invalidates D's continued-use policy, remove every `...K` combination. At the original limits, `FFLR` is then best, at 15.350138 and eight days. If leased service is also unavailable, A and B each still require an option costing at least 2 in capital, while the available options for C and D cost 3 each. The minimum of 10 exceeds the capital limit of 8. That excludes every combination in the stated choice set even before their life-cycle costs are ranked.

The EAM team submits its programme recommendation to the infrastructure committee. The finance practitioner supplies cost estimates and an affordability assessment against the funding board's allocations; those allocations set the spending limits. The infrastructure committee selects and authorizes an asset programme that fits those limits and the water-delivery mandate. Maintenance and operating authorities subsequently determine the permissions and conditions for protected work and resumption. The team can deliver its supported recommendation before the committee decides; the team reports an authorized programme only after that decision is supplied.



### EAM.Application:2.1 - When the demand basis changes

The sixteen combinations cover the supplied North wet-season requirement of 1,100 m³/h. Suppose a later demand forecast puts a peak at 1,250. Establish when demands coincide and how the service commitment treats that peak (EAM.4). Either option for C adds 200 to North’s existing 1,000. On those premises the whole district can supply 1,200. The gap of at least 50 excludes all sixteen combinations **if service at 1,250 is required**. If 1,100 remains the obligation, the forecast identifies an exposure for the service owner to assess under the agreed risk criterion.

When the higher flow must be served, use EAM.7 to find additional supply or an authorized way of reducing coincident demand. Compare the revised options on that basis. If the existing service obligation and risk criterion are still met, the decision maker may keep the programme. A change to what users are promised requires the responsible authority. EAM.13 brings a material change in demand, risk or obligation back to the choices it affects.



### EAM.Application:2.2 - When a shared dependency changes recovery

A common dependency can require another option even when the normal-demand comparison passes. In [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) §§4.2–4.3, trace the supply to each user back to the equipment it needs. Look for support shared by different units or their backups. Follow the service available in each interval until recovery, carrying the remaining reserve forward. The separate feeder example shows both units losing their contribution together, reserve exhaustion before full recovery, and an independent supply whose time to usable service changes the result. Its qualified recovery conditions become inputs when developing alternatives with [EAM.7](#eam7---generate-ways-to-supply-an-asset-dependent-service) and EAM.8 and a calendar with [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies). A favourable price or available team does not restore the missing service.

To apply that construction to CityWater, obtain the relevant dependency, deliverability, usable reserve and restoration account for its actual service boundaries. Compare the resulting options in [EAM.9](#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) and EAM.10 and retain the relied-on recovery conditions in the recommendation. The original CityWater outage bounds remain useful for the situations they describe. If an observed restoration time or dependency changes, [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) returns to the affected capability, option and timing.



### EAM.Application:2.3 - When shared work changes the consequences

The sixteen rows assume that costs and team days add. If we combine jobs, which mobilization or preparation could we avoid? Could the new sequence interrupt service longer, need temporary supply or change a later commitment? To compare one visit with two, keep the required service fixed and establish that both plans work. The comparison with a different solution can still stand when only one visit plan is feasible ([EAM.10 §4.2](https://fpf.tools/EAM.10:4.2), §5.1).

For a proposed CityWater arrangement, use [EAM.11](#eam11---time-asset-interventions-and-manage-dependencies) to establish the windows and the work each would have to accommodate. Use [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) to test what the remaining equipment can deliver under those outages. [EAM.10](#eam10---compare-engineered-asset-portfolio-combinations) then reconstructs that combination's consequences. [FIN.9](CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin9---compare-capital-investments-and-allocations) shows how to estimate the cash flows of the combination and check funding when we commit and when we pay. If a smaller advance delays preparation, check the window and service again. Recompute the affected rows. If the change opens a new equipment option, add the combinations that use it. If the change also affects demand, recovery or a continuing policy, return that premise to [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions), [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) or EAM.8. The existing capital, time and D-qualification branches remain valid on their stated premises.



### EAM.Application:2.4 - What subsequent outcomes and practice questions would mean

The committee’s decision covers added service from C and continued supported use of D within the authorized funding. The appraisal forecasts spending. To report what the programme actually delivered or cost, compare evidence of usable service or incurred expenditure with the corresponding commitment or estimate. A single acceptance or expenditure record can settle the particular condition it certifies. EAM.13 shows how to revise a premise when the recorded result differs.

The later practice examples are separately constructed continuations. [EAM.14](#eam14---decide-whether-and-how-to-change-the-asset-management-system) compares a small responsibility/information repair with a new application. [EAM.15](#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) compares a condition-priority rule with complete combination comparison and distinguishes a desk result from a trial in real decisions. [EAM.16](#eam16---deliberately-continue-and-change-engineering-asset-management-culture) examines teaching, later use and selection of the reusable practice with different evidence. To establish that the appraisal method was selected for later use, look for the decision or practice concerning that method.

## EAM.Application:End


# Engineering Asset Management Principles Framework Sources and Edition Notes

## EAM.Sources:1 - Professional and technical sources

| Source | Contribution used here | Applicable limit |
| --- | --- | --- |
| [GFMAM Asset Management Landscape, third edition, June 2024](https://gfmam.org/sites/default/files/2024-06/GFMAM_AM_Landscape_v3.0_English_2024.pdf) | Professional asset-management concerns, particularly value-oriented decisions, investment, lifecycle work and configuration. | The source describes the field. Effectiveness in use requires evidence from the relevant practice. |
| [IAM, Asset Management — an Anatomy, version 4, July 2024](https://theiam.org/media/5615/iam-anatomy-version-4-final.pdf) | Proportionate appraisal of costs, risk, benefits and time; §7.5.6 supplies the service-loss and recovery comparison used in EAM.6. | EAM develops its own dependency and interval construction; the source does not qualify the case equipment or its recovery times. |
| [ISO/TC 251 public ISO 55001 account](https://committee.iso.org/sites/tc251/home/projects/published/iso-55001.html) and [ISO 55000:2024 — Asset management — Vocabulary, overview and principles, catalogue entry](https://www.iso.org/standard/83053.html) | The ISO/TC 251 account provides management-system context; the separate ISO 55000 entry identifies its vocabulary, overview and principles publication. | Public descriptions and catalogue metadata only; this is not a clause-by-clause application or a conformity or certification claim. |
| [NIST Handbook 135e2025, Life-Cycle Costing Manual for the Federal Energy Management Program](https://nvlpubs.nist.gov/nistpubs/hb/2025/NIST.HB.135e2025.pdf), chapters 4, 7 and 8 | Dated initial, recurring, replacement and ending consequences on a common period; competing alternatives and programme selection; sensitivity/break-even reasoning. | Federal rates, legal eligibility and financing rules do not govern the fictional utility. Its 3% real rate and values are constructed inputs. |
| [Water resources planning guideline, updated 16 June 2026](https://www.gov.uk/government/publications/water-resources-planning-guideline/water-resources-planning-guideline), sections 6.1 and 6.4.1–6.4.3 | [EAM.4](#eam4---assess-demand-and-service-need-for-asset-decisions) develops component reconciliation, driver changes and critical-period scenarios, with an unchanged-policy baseline distinguished from proposed measures. | The small construction and examples are EAM adaptations; specialist estimation, jurisdictional duties and the source's planning horizon retain their own conditions. |
| [NIST/SEMATECH e-Handbook, section 8.4.2.3](https://www.itl.nist.gov/div898/handbook/apr/section4/apr423.htm) | [EAM.5](#eam5---assess-asset-condition-and-performance)'s degradation-model comparator and its assumptions. | An established statistical method, not a pump-specific diagnosis, threshold or life qualification. |
| [US EPA, EPANET 2.2, hydraulic modeling capabilities](https://www.epa.gov/water-research/epanet) | [EAM.6](#eam6---assess-asset-capacity-resilience-and-interdependence) compares a sufficient capacity/duration bound with extended-period hydraulic analysis. | A hydraulic analysis for CityWater would need its own network model and evidence for the result. |
| [Magenta Book, updated 15 May 2026](https://www.gov.uk/government/publications/the-magenta-book/magenta-book-central-government-guidance-on-evaluation-html), chapter 2 impact-evaluation approach comparison | [EAM.13](#eam13---track-realized-outcomes-and-reconsider-asset-plans) distinguishes a sufficient plan update from an inquiry into attributable effects. | The guide supplies methods and evidence requirements. CityWater’s fictional outcomes and obligations come from the case. |


These sources have different jobs. Professional coverage supports recognition of the problem; a technical Method supports a specific operation; actual observations and specialist judgements support a case result. The applications are original teaching examples.

The [Architectural Reference](#engineering-asset-management-principles-framework-architectural-reference) explains the connected language and the consequences of these sources for its use.

## EAM.Sources:End
