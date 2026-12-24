# Management Accounting Principles Framework

**DocID:** `MA` within **FPF Library**.

**Edition:** [MA 1.0](#masources1---edition-record)

**Author:** Anatoly Levenchuk, with AI-assisted development and review

Management Accounting develops and uses economic knowledge of an organization's activity: what its results require, whom its resource use and commitments affect, and how different arrangements can sustain the intended work. It helps a controller, accountant or manager explain what happened, anticipate consequences, construct economically supportable changes, and arrange the use of information in decisions. A small account can be sufficient. A cost ceiling defines a condition; participants still need a feasible way of doing the work.

# Table of Contents

**Reader entry**

| § | Publication unit | Use |
| --- | --- | --- |
| R | [Management Accounting Readme](#management-accounting-readme) | Find an entry for an economic explanation, forecast, activity design or use of information. |
| P | [Management Accounting Principles Framework Architectural Reference](#management-accounting-principles-framework-architectural-reference) | Understand the connected methods, alternatives and limits. |
| MA.Reference:1 | [The working problem](#mareference1---the-working-problem) |  |
| MA.Reference:2 | [How the methods connect](#mareference2---how-the-methods-connect) |  |
| MA.Reference:3 | [A model that changes the next decision](#mareference3---a-model-that-changes-the-next-decision) |  |
| MA.Reference:4 | [Correct use, evidence and effort](#mareference4---correct-use-evidence-and-effort) |  |
| MA.Reference:5 | [Why this organization of methods](#mareference5---why-this-organization-of-methods) |  |
| MA.Reference:6 | [Sources, qualifications and changed conditions](#mareference6---sources-qualifications-and-changed-conditions) |  |
| MA.Sources:1 | [Edition record](#masources1---edition-record) |  |
| MA.Sources:2 | [Source locators](#masources2---source-locators) |  |
| MA.Sources | [Management Accounting Principles Framework Sources and Edition Notes](#management-accounting-principles-framework-sources-and-edition-notes) |  |

**Patterns**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| --- | --- | --- | --- | --- |
| 1 | [MA.1 - Build the Resource-Consumption and Cost Model](#ma1---build-the-resource-consumption-and-cost-model) | Stable | Resource demand; setup; additional order; cost model detail | OPS.14 uses the model; OPS.15 supplies needed account definitions. |
| 2 | [MA.2 - Explain the Cost and Use of Capacity](#ma2---explain-the-cost-and-use-of-capacity) | Stable | Paid and usable capacity; reserve; released hours; payment savings | MA.1 for missing demand; OPS for the operating capacity decision. |
| 3 | [MA.3 - Assign Shared Costs for the Stated Use](#ma3---assign-shared-costs-for-the-stated-use) | Stable | Shared cost; allocation; segment closure; tracing | MA.1–MA.2 for resource meaning; OPS.14 for a closure comparison. |
| 4 | [MA.4 - Reconcile Operating, Reporting and Cash Accounts](#ma4---reconcile-operating-reporting-and-cash-accounts) | Stable | Profit versus cash; opening and closing balances; inventory; reporting bridge | MA.1–MA.3 and OPS.15; applicable reporting rules. |
| 5 | [MA.5 - Construct and Update an Operating Forecast](#ma5---construct-and-update-an-operating-forecast) | Stable | Booked and residual demand; scenarios; supply threshold; forecast update | MA.1–MA.4 for assumptions; MA.6 for conflicting number uses. |
| 6 | [MA.6 - Separate Forecasts, Targets and Resource Requests](#ma6---separate-forecasts-targets-and-resource-requests) | Stable | Expected, targeted, requested and authorized; budget bias | MA.5 for the expectation; MA.1–MA.2 for resource conversion. |
| 7 | [MA.7 - Explain a Cost or Margin Difference](#ma7---explain-a-cost-or-margin-difference) | Stable | Variance; intermediate accounts; mix; volume; usage; price; causal explanation | MA.1–MA.4 for comparable meanings; the relevant response method. |
| 8 | [MA.8 - Account for Customer and Product Economics Over Time](#ma8---account-for-customer-and-product-economics-over-time) | Stable | Cohort age; calendar time; acquisition; product life; later obligations; future difference | MA.1–MA.5; FDM for missing financial terms; finance for valuation. |
| 9 | [MA.9 - Design and Examine the Use of Management Accounting Information](#ma9---design-and-examine-the-use-of-management-accounting-information) | Stable | Decision information; shared consequences; reporting timing; unit-cost target; incentive | MA.1–MA.8 for consequences; OCE for a wider organizational change. |
| 10 | [MA.10 - Develop an Activity Design from an Economic Requirement](#ma10---develop-an-activity-design-from-an-economic-requirement) | Stable | Target cost; economic feasibility; offer and process redesign; funded service; work to reduce for a new commitment; whole-life consequence | Relevant MA accounts; MKT.2; SYSE.2 and SYSE.8; ECO.2–ECO.4; OPS.14 and OPS.19; FIN.2 and FIN.6. |

# Management Accounting Readme

## Practical entries

Begin with the work that needs to become understandable or possible. You may need an explanation of cost, an outlook, an economically supportable product or service arrangement, or information that helps participants coordinate their decisions. These questions lead to different combinations of methods. Management Accounting connects the intended results, work, resource provision, monetary consequences and use of information; the responsible operating, engineering, financial and organizational practices contribute their own constructions and decisions.

These are selected connected examples. Enter where the explanation is missing; reuse an adequate model or account. The [Table of Contents](#table-of-contents) gives direct access to the methods, and the [Architectural Reference](#management-accounting-principles-framework-architectural-reference) explains the repertoire. A service with the needed access and capability can reconcile accounts or apply an agreed charging rule. If the question concerns a proposed price or rule, distinguish the contribution of whoever devised it from the decision required to adopt it. Ask for an explanation of the calculation when its grounds are in doubt. In MA.4:5, 4 identifies the pattern and 5 its section.

The calculations below are constructed cases under supplied operating, contractual and accounting premises. When applying them, use the applicable facts, reporting rules and decisions. Where evidence or a decision is missing, obtain it from a source competent to supply it.

### MA-E1 — An order is priced below reported average cost

- **Situation:** A proposed order looks loss-making in the standard report, but its resource demands, capacity conditions and payments may tell a different story.
- **Question:** What does accepting the work change, and can its payments and operating demands be met when required?
- **First useful result or blocker:** A usable resource and monetary model, then an operating comparison and the remaining capacity or funding question.
- **Start with:** [MA.1 - Build the Resource-Consumption and Cost Model](#ma1---build-the-resource-consumption-and-cost-model) when the dependencies are missing. Use an adequate model directly; enter MA.2 or MA.3 for a disputed capacity or assignment meaning.
- **Stop or return:** Supply the supported quantities and conditions to OPS.14 for the comparison. An unresolved schedule, financial term or funding question returns to the practice that can settle it.

1. **Recover what the order consumes.** [MA.1 §5.1](#ma151---a-test-order-below-reported-average-cost) shows why the full setup range puts the test order above the 20 free rig-hours and within one additional block. Better precision would leave that choice unchanged.
2. **Attach payments through the supply arrangement.** [MA.2 - Explain the Cost and Use of Capacity](#ma2---explain-the-cost-and-use-of-capacity) explains why the block costs 240 even when partly used and why using qualified staff adds no pay here. Including materials and supplier charges gives 540. If the disputed 1,500 is a shared assignment, recover its basis through [MA.3 - Assign Shared Costs for the Stated Use](#ma3---assign-shared-costs-for-the-stated-use).
3. **Compare alternatives and check funding.** Without displacement or other changes, OPS.14 gives a gain of 1,200 − 540 = 660. The dated cash account shows a gap of 40 on day 7. A receipt of 50 common to both alternatives before then would fund the order while leaving the gain unchanged.
4. **Return to the changed premise.** An eleven-hour setup would put demand above available capacity. Reopen the schedule and resource account. Changed payment dates alone call for a new funding check.

### MA-E2 — Profit and cash movement disagree

- **Situation:** A positive reported result coexists with falling cash, and a lower unit-cost figure may be encouraging additional production.
- **Question:** Which differences belong to the accounts' meanings, and which action or use of the account may need to change?
- **First useful result or blocker:** A reconciled explanation of the accounts; if their use is the problem, a supported change to that use or the unresolved behavioral explanation.
- **Start with:** [MA.4 - Reconcile Operating, Reporting and Cash Accounts](#ma4---reconcile-operating-reporting-and-cash-accounts). Use [MA.9 - Design and Examine the Use of Management Accounting Information](#ma9---design-and-examine-the-use-of-management-accounting-information) directly when the monetary meanings are adequate and the unresolved question concerns behavior.
- **Stop or return:** A sufficient reconciliation can finish the request. A funding decision needs the whole timed cash position; changing rewards or authority needs the responsible organizational decision.

1. **Reconcile accounts for the same events.** In [MA.4 §5.1](#ma451---one-period-with-zero-opening-balances), full costing puts 120 more into closing inventory than the internal account does. That explains the higher profit.
2. **Explain the cash movement.** Deduct the increases in inventory and receivables. Both accounts give −100. Obtain disputed event facts from OPS.15 and policy judgements from the responsible reporting practice.
3. **Examine the incentive.** With the same 300 resource payment and sales of sixty, producing 120 units in place of 100 lowers unit cost from five to 4.5. At two per unit, the extra material paid for now uses forty more cash. All twenty additional units remain unsold. MA.9 asks whether this incentive, anticipated demand or something else actually drove production.
4. **Change the use when warranted.** A manager can judge output against demand, inventory and resource use while keeping the reporting policy. If the basis of measurement or allocation changed, use MA.4 or MA.3 before [MA.7 - Explain a Cost or Margin Difference](#ma7---explain-a-cost-or-margin-difference) to obtain comparable amounts.
5. **Carry balances forward.** [MA.4 §5.2](#ma452---continue-through-the-next-period) shows why releasing earlier inventory cost can reverse the difference between results.

### MA-E3 — The forecast has become a resource negotiation

- **Situation:** One number is expected to serve as demand outlook, ambition, resource request and authorization, obscuring the meaning of any difference.
- **Question:** What do the numbers establish about demand, ambition and provision, and what decision, if any, follows?
- **First useful result or blocker:** A supported comparison of expectation, ambition, request and authorization. If a decision is needed, identify who can make it and what the comparison supplies.
- **Start with:** [MA.6 - Separate Forecasts, Targets and Resource Requests](#ma6---separate-forecasts-targets-and-resource-requests) for mixed meanings; [MA.5 - Construct and Update an Operating Forecast](#ma5---construct-and-update-an-operating-forecast) when the meanings are settled and the outlook needs construction or revision.
- **Stop or return:** Keep an adequate expectation visible. A resource request, its authorization and usable provision remain different results.

1. **Recover the use of each number.** Which provision was requested? Which was approved? In [MA.6 §5](#ma65---archetypal-grounding) the approved provision supports 110, even though the request covers 130.
2. **Locate the unresolved choice.** Use a supported forecast or estimate demand beyond existing bookings (MA.5:5.1). Where needed, MA.1 and MA.2 yield resource requirements and payments. If the comparison lacks a defensible aim, use [OPS.21](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons). The responsible manager can now consider changes in provision, scope or ambition. Keep proposed resources in the scenario where they are obtained.
3. **Update the outlook.** When mean demand rises to 115 the difference from authorized capability is five units. For expected unserved demand, first find the shortfall in each situation, then weight those counts (MA.6:4.3). Target, authorization and fixed payment terms stand until changed.
4. **Use later results without rewriting the earlier prediction.** Retain its premises. MA.7:5.2 separates the mix effect from the net usage variance. Allow for action prompted by the forecast itself. If negotiation or reward suppresses unwelcome expectations, examine that use through MA.9. For a performance judgement use [OPS.22](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops22---interpret-operating-performance-and-decide-the-response) and take any proposed response to whoever can decide. The [repair cooperative case (Engineering.Reference:7)](../Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference7---how-should-we-set-a-target-and-judge-a-miss-after-conditions-change) shows how to revise the review rule.

### MA-E4 — Two customer cohorts share one paid service team

- **Situation:** A proposed cohort appears to contribute money, but it will share capacity and payment dates with an existing cohort.
- **Question:** What does adding it change after their demands are combined, and can the work and payments be met?
- **First useful result or blocker:** A joint resource account, the new cohort's future monetary difference and the whole dated cash position, with unresolved capacity or later flows kept visible.
- **Start with:** [MA.8 - Account for Customer and Product Economics Over Time](#ma8---account-for-customer-and-product-economics-over-time) when population or time is unclear. Use adequate supplied cohort quantities directly, then obtain missing resource and supply relationships through MA.1–MA.2.
- **Stop or return:** OPS.14 uses feasible future consequences for the operating comparison. An unknown obligation returns to FDM, a funding question to the relevant financial practice, and a sufficient supported account can finish the accounting request.

1. **Put both populations into the same calendar.** In this teaching case, the supplied active-customer quantities for months 2–4 are 80, 60 and 45 for the existing cohort, and 40, 20 and 10 for the proposed cohort. Treat these quantities as conditional. MA.8 explains how to obtain the calendar quantities from cohort age when they are missing.

2. **Construct the shared resource demand.** Each cohort requires two setup hours per month plus 0.25 qualified service hour per active customer. The cohorts share 26 usable hours for an unchanged monthly payment of 240. One further nine-hour block can be obtained in each month for 180, paid at that month's start. Scheduling is supplied as feasible whenever the demands fit those quantities.

   | Calendar month | Existing cohort hours | Proposed cohort hours | Joint demand | Additional block needed |
   | --- | ---: | ---: | ---: | --- |
   | 2 | 2 + 80 × 0.25 = 22 | 2 + 40 × 0.25 = 12 | **34** | **One** |
   | 3 | 2 + 60 × 0.25 = 17 | 2 + 20 × 0.25 = 7 | **24** | None |
   | 4 | 2 + 45 × 0.25 = 13.25 | 2 + 10 × 0.25 = 4.5 | **17.75** | None |

   Each cohort would fit the basic capacity alone, but their month-2 total requires the extra block. Both setups remain because the supplied work requires them. A proposed shared setup needs an operating basis before either is removed. The payment of 240 is for the common supply arrangement and appears once in the whole account.

3. **Distinguish the future difference from assigned and historical amounts.** The provider pays 600 to acquire the proposed cohort before month 2. For each active customer, the provider pays 3 for service at month start and receives 15 from the customer at month end. Receipts total 15 × (40 + 20 + 10) = **1,050** and direct service payments total 3 × 70 = **210**. The added capacity payment is 180, so the future difference is **1,050 − 210 − 180 − 600 = 60**, with other flows unchanged.

   The existing cohort's acquisition payment of 2,000 is historical. A report assigns eight of team cost per active customer to the new cohort, totaling 560 over these months. MA.3 can explain that assignment; it is not another payment on top of the actual supply arrangements. The +60 concerns only this three-month alternative under the supplied conditions. Later flows and the responsible decision criteria remain outside that calculation.

4. **Restore the whole cash position at each payment date.** Without the new cohort, 900 would be available at every relevant date after all existing receipts and obligations, including the unchanged team payment. Acquisition reduces that position to 300. Add the new flows cumulatively to this baseline:

   | Date | Additional payment or receipt at this date | Whole cash position |
   | --- | ---: | ---: |
   | Before month 2: acquisition | −600 | **300** |
   | Month 2 start: service and block | −120 − 180 | **0** |
   | Month 2 end: receipts | +600 | **600** |
   | Month 3 start: service | −60 | **540** |
   | Month 3 end: receipts | +300 | **840** |
   | Month 4 start: service | −30 | **810** |
   | Month 4 end: receipts | +150 | **960** |

   The positive difference coexists with zero cash buffer at the month-2 start. No unchanged payment is subtracted again after it has entered the baseline. MA.4 supplies a needed reconciliation to reported results, which can recognize amounts at different times.

5. **Reopen only the changed condition and its consequences.** Suppose evidence now bounds service effort for each active customer between 0.25 and 0.30 hour, without establishing one common rate for all customers. Add these individual bounds while keeping both setups. Joint demand is **34–40**, **24–28** and **17.75–20.5** hours. Month 2 may exceed the maximum supplied 35; month 3 may need the extra block above 26; month 4 fits.

   Obtain only the aggregate information that can resolve those thresholds, or a feasible revised operating arrangement. Precise measurement of every customer's effort is unnecessary if a supported aggregate bound settles the question. For a feasible month-2 branch, the future difference remains **60** when month 3 fits the basic supply, or becomes **−120** when month 3 also needs its 180 block. The month-2 receipts remain conditional while service feasibility is unresolved. Do not invent a second block or promise unchanged receipts for work that cannot be performed.

The combined capacity, dates and remaining uncertainty determine whether the whole account can be used, even when every local multiplication is correct.

### MA-E5 — The required economics has no supported design

- **Situation:** A product has a credible price and required margin, or a service has a funding ceiling, but no supported arrangement yet delivers the required result within those conditions.
- **Question:** Which changes in the offer, work and provision could produce an economically supportable arrangement?
- **First useful result or blocker:** Joint activity-design alternatives with their whole consequences and remaining conditions, or a supported conflict between the required result and available means.
- **Start with:** [MA.10 - Develop an Activity Design from an Economic Requirement](#ma10---develop-an-activity-design-from-an-economic-requirement). It connects the requirement to changeable dependencies and helps the responsible participants construct and examine alternatives.
- **Stop or return:** If supported alternatives already exist, use the adequate account and receiving comparison directly. Return an unresolved technical, market, resource or funding condition to the practice that can establish it.

MA.10:5 contrasts a product and support redesign with a funded service whose access and qualified capacity constrain the possible changes. A specialist’s schedule shows when we can take another order without reducing the total hours needed for the same output.

### MA-E6 — Information needed before a joint commitment

- **Situation:** Participants need to make a joint service commitment, but their existing information does not support the required coordination. The need for this information can arise before any harmful effect of a measure has been observed.
- **Question:** What account and comparison must reach which participants in time for them to choose and carry out the needed action?
- **First useful result or blocker:** An information arrangement connecting the decision, participants, actions and timing, or an unresolved condition preventing its use.
- **Start with:** [MA.9 - Design and Examine the Use of Management Accounting Information](#ma9---design-and-examine-the-use-of-management-accounting-information). Before promising service, identify work that can serve several users together. Count separate performances separately and compare the combined demand with available specialist time.
- **Stop or return:** Retain an adequate arrangement. To assess a new promise, distinguish expected requests from work the service must provide and identify which requests can become due together. Use observations of whether the participants receive, understand and act on the information to identify a specific repair; return a missing capacity or authority decision to its responsible participants.

# Management Accounting Principles Framework Architectural Reference

## MA.Reference:1 - The working problem

An organization commits resources to obtain results for customers, members, service recipients or other participants. Participants who assess the work, provide its resources or make decisions about it need to understand what can be sustained, which consequences an action changes, and what to do when the required result does not fit the available means. Management Accounting investigates these economic relationships and helps change the activity and its management. Producing an account is one important operation within that work.

A controller may need to explain why profit rose while cash fell. A product team may instead have an acceptable selling proposition and required return but no design that can deliver both. A public service may need to preserve access within a funding and staffing limit. A manager may need an arrangement in which an unfavorable forecast is reported early enough to change provision. These problems require different work: reconciliation, construction of alternatives, or design of information use.

### MA.Reference:1.1 - Form the economic object from the activity and the question

Start from the decision the account will serve. Identify the result under consideration and whose activity, resources and obligations could change with it. When a particular output is due, establish what counts as completing or accepting it. A sale, an accepted delivery and a payment can be different events. An hour of qualified capacity, an occupied hour and an hour charged to a customer can be different quantities. Trace the connections that bear on this question.

The economic object is selected through the unresolved relationship. A customer account groups acquisition, service, receipts and surviving obligations when these are needed to understand that relationship. A product account can include development, production, maintenance and withdrawal. A decision about one additional order can use a much smaller object while retaining the common resources and other work it could displace. The chart of accounts supplies useful observations and reporting classifications; it does not determine every object that a decision needs.

Choose units that preserve the consequential distinctions. Producing accepted units may require repeated attempts and rework; batches can require setups; active customers of different ages can require different service work. Several economic objects may draw on the same team; their separate accounts must retain that shared provision. Group similar work where its differences cannot change the conclusion, and split it when they can. Thus a change from outright sale to a maintained service can require new units for installed equipment, availability, interventions and surviving service duties. Renaming the old sales total would not recover that object. When another participant contributes, establish whether their work belongs to this order and how its result affects the decision. A separate supplier’s result may already be available or still due under an agreement. In the latter case its availability by the required date can determine whether this order is feasible. At the same composition scale a total of interchangeable hours can decide a capacity bound, while identifying which orders can actually use those hours may require their dates and qualifications.

Relate these quantities through the actual mechanisms and arrangements. Processing uses time and material; available capacity depends on qualification, calendars and maintenance; obtaining more capacity may require a whole shift or a new supplier. Contracts and institutional rules connect provision, transfer, obligations and payment. Reporting policies determine recognition and valuation for their stated uses. An allocation distributes an amount by a convention; it need not explain consumption or establish which payment an action can avoid.

Money makes some consequences comparable under specified prices, dates and valuation rules. It does not make customer usefulness, a participant's willingness to act, reported profit and available cash the same thing. Preserve material service, safety, access, environmental or other requirements in the form in which their responsible practice can establish them. An economic account can expose the resources required by such a condition without inventing a monetary value for satisfying it.

### MA.Reference:1.2 - Explain an arrangement and help construct a different one

Choose the relationship the recipient needs to establish. To explain a past difference, connect the recorded activity and its accounting treatment to the difference in question. For a proposed change, follow the work through its resource demands and payment conditions under each alternative. A bound on the difference can support a choice even when the two totals remain unknown. The same activity can support several correct accounts. When the accounts meet, reconcile their meanings and preserve each account for its intended use.

An economic requirement reverses the practical question. The required return, available funding or acceptable use of resources constrains a search for an arrangement; it does not specify that arrangement. A cost allowance cannot reveal which component to change, how to preserve service, or whether a supplier will accept a different commitment. Management Accounting helps the participants locate consequential dependencies, construct and evaluate combinations of changes, and discover when the requirement itself must be reconsidered. Use engineering, marketing and operating methods to develop and substantiate the proposed arrangement. The economic construction keeps its combined consequences visible.

In manufacturing, services and other work, the search can change what is offered, who does the work, the means used, the extent and timing of provision, or the terms connecting participants. A cheaper component may increase service work. A joint visit may reduce travel but prevent timely access. A transfer to a contractor may remove an internal payment while creating a continuing contractual obligation. The relevant whole must include the effects that can change the required judgement, including effects transferred to another participant.

A forecast and a requirement also have different grounds. A forecast estimates what follows from evidence and stated conditions. A target expresses an intended result. An authorization permits specified action. If the supported forecast misses the target, the gap can motivate inquiry and redesign; substituting the target for the forecast conceals the need for that work. If no credible arrangement meets the requirement, the useful result is the supported conflict and its consequences for the responsible choice.

### MA.Reference:1.3 - Make economic knowledge usable and revisable

The discipline also concerns how information enters action. Participants may use the same cost figure to price work, negotiate resources, judge performance or reward a team. These uses can require different comparisons and encourage different actions. Design the information and its use together: who can act, on what, by when, with which consequences visible? An account that explains the whole can still be a poor basis for attributing one participant's performance.

Economic knowledge is built from observations, models of work, applicable terms, and explicit judgements. Distinguish their grounds. Records can establish a payment; a contract can establish an obligation; an operational explanation and suitable observations can support a resource relationship. A calculated difference identifies where two accounts diverge, not by itself what caused behavior. A desired margin is a criterion chosen for a use, not an observed property of the product.

Practice changes this knowledge. A trial can expose omitted rework; a new contract can change which payment is avoidable; a revised service design can change the relation between customer count and workload. Compare the observation with what the model predicted under its stated conditions. Determine whether to correct data, change a relationship, narrow its applicability or replace the arrangement. Success under one set of conditions supports reuse there; generalizing to other scales, populations or forms of work requires support for the relationships that carry the inference.

The construction requires several intellectual operations. Select an abstraction that keeps the distinctions needed for the question. To report total person-hours worked, add the included hours on a common basis. To promise a particular service from that total, preserve the qualifications, availability and shared resources that determine whether one person's work can substitute for another's. Combining customer accounts requires a further step. Account for shared capacity and obligations across them. To generalize a supported relationship, establish where its necessary conditions hold. These choices determine what can be omitted, combined or reused and which conclusion would change if a condition changed.

### MA.Reference:1.4 - The discipline's boundary and its collaborators

This framework covers economic explanation and construction for managing organizational activity, including the design and examination of accounting information in use. It therefore reaches from operational work to products, customers and commitments over time, and from observed consequences to proposed changes. It does not take over every professional task performed by a management accountant.

Investment valuation, financing and financial-risk treatment have their own financial methods. Tax, external reporting and legal duties require their applicable rules and competent practice. Engineering practitioners establish how the technical system and service can be realized. Marketing practitioners investigate the offer and its use. Those responsible for operations establish executable work and make operating choices. Management accounting practitioners develop the economic relationships and consequences needed in these constructions. Use collaborators’ results under the conditions that support them. When a premise changes, identify which parts of the comparison still hold. Obtain the missing contribution when the receiving work needs it.

This boundary permits both a small warranted calculation and a substantial joint redesign. The receiving work determines which construction must be made and when it is sufficient.

## MA.Reference:2 - How the methods connect

Start from the explanation, decision or change of activity that must become possible, then work back to its missing contributions. A funding question needs receipts and payments at their dates. Obtaining those dates may require the workload, its resource demand and the actual supply or settlement arrangement. Keep an adequate supplied result; use its owning method when the result is missing or its assumptions no longer fit. Then combine the resulting inputs in the account.

MA.1 constructs the resource-consumption and cost model when it is missing. It begins with work outputs and consequential resource dependencies, then relates quantities to supply, money and payment time. It also chooses detail: an interval can suffice when its variation cannot change the relevant threshold or comparison.

MA.2 and MA.3 are independent entries when capacity or shared assignment is the unresolved problem. Their results can improve MA.1's model, but neither is a mandatory stage in every model construction. MA.4 reconciles operating, reporting and cash accounts by carrying their opening balances through the relevant events to closing balances under each view's rules.

MA.5 constructs compatible demand inputs and carries them through resource relationships and balance movements to forecast the relevant outlook. MA.6 preserves its distinction from targets and resource decisions. MA.7 constructs intermediate accounts to explain a difference, including changed product mix, without treating arithmetic decomposition as causal evidence. MA.8 constructs cohort and product accounts across calendar periods and separates the whole history from a future choice. MA.9 designs and examines how information enters participants' decisions. MA.10 develops an economically supportable arrangement when a requirement is known but a suitable design is not.

Before joining results, align their population, period, quantities and account meanings. Units ordered, units produced and units delivered can differ. A cohort's second month is an age, not necessarily the calendar month used by another cohort. A resource-consumption value, a shared assignment and a payment can all describe the same work without being interchangeable amounts.

For a shared resource, add the demands that compete in the same calendar window before applying its usable-capacity, reserve or supply-block condition. Use the resulting supply arrangement to obtain payment once in the whole account. Two separately feasible demands can exceed shared capacity together; two allocated costs can also represent one unchanged payment. Preserve separate setups unless the operating model supports a replacement by shared work.

Carry the connected result into the receiving use. A population forecast supplies work quantities; those quantities supply resource demand; an obtainable supply action supplies its payment terms. A shortage returns to the operating decision about scope, schedule or provision. It does not create another resource block by calculation. MA.4 connects the resulting events and balances across valid account views. For an alternative comparison, isolate the changing future flows; for liquidity, include the flows and unchanged obligations of the party that must pay. Money elsewhere contributes when that party can obtain it by the due date.

These methods can be used in different combinations. An established model can feed a forecast directly. A surprising variance can lead to a revised dependency or reveal a changed allocation. A harmful unit-cost target can require changing its use while keeping the report needed for another purpose. Enter the unresolved question and stop when the receiving use has an adequate result.

The accountant also performs work at several scopes at once. While calculating rig occupation, they can be deriving the order's resource demand and thereby constructing its resource account. The account's purpose determines what the calculation must include. Use [FPF B.1.5.EW — Recover How Constituent Actions Enact Encompassing Work][EW] when you cannot yet explain such a connection or locate the capability needed to perform it. MA.1:5.3 shows how an error between those scopes survives correct arithmetic. Reuse a connection you already understand.

The same relation appears in a joint customer account. Deriving one cohort's hours is part of constructing the whole operating account, whose calendar window and shared-capacity condition constrain that derivation. Trace both which results each calculation uses and how it contributes to the account as a whole. Even correct calculations for each cohort can give a misleading total if the cohorts draw on the same hours. The MA-E4 application follows both and reopens only the consequences of a changed effort bound.

Construction can change those connections. In MA.10, preserving an intended customer result may require changing both the product and its support arrangement. [SYSE.2][SYSE2] develops a system concept with its use, and [SYSE.8][SYSE8] develops the contributing provision arrangement. [MKT.2][MKT2] connects an offer with its use and price conditions. [ECO.2][ECO2], [ECO.3][ECO3] and [ECO.4][ECO4] address substitution, joint exchange terms and commitments when those are unresolved. MA.1 and MA.8 then reconstruct the proposed activity's resource and time consequences; they cannot simply retain the old per-unit cost. OPS.14 compares the resulting operating alternatives, OPS.19 resolves joint operating feasibility where needed, and [FIN.6][FIN6] supplies capital valuation when that is the receiving question.

The result of a part can revise the encompassing proposal. Unavailable maintenance capacity can invalidate a service promise and its expected receipts. Evidence that demand is lower can make an otherwise feasible design miss the required return. An acceptable economic arrangement can still lack cash before launch. Reopen the offer, design, scale, terms, criterion or funding question that the evidence changes. MA.9 connects the resulting account to a decision arrangement in which participants can use and challenge it; it does not convert a conditional calculation into authority.

## MA.Reference:3 - A model that changes the next decision

When a report suggests declining an order, recover the work and payments that taking it would change. In [MA.1 §5.1](#ma151---a-test-order-below-reported-average-cost) that changes a reported loss into a prospective gain before financing.

Can we fund it? Follow the balance through the payment dates. An obligation common to both choices cancels in the comparison and can still prevent payment.

Use MA.4 to reconcile profit with cash and MA.6 to compare provision with demand. MA.8 separates past outlays from the choice to continue. For two cohorts sharing resources, begin with MA-E4.

## MA.Reference:4 - Correct use, evidence and effort

Begin by stating what explanation, activity design or use of information must become possible. For a connected use of the language, establish that the chosen methods supply that result, that their resource and monetary meanings agree where they connect, and that material time, uncertainty and supply conditions survive the connection. Use each pattern's substantive questions for the result it supplies; reopen the conditions changed by the current use.

Trace the proposed change through resource use, supply terms and payment dates. Which consequences follow from the terms and which need observation? A discrepancy alone leaves open whether to accept an order, whether a cost can be avoided and whether a measure caused the behaviour.

The gain is an explained decision or a workable change in activity. Its cost includes obtaining the needed knowledge and developing and maintaining the proposed arrangement. Reuse adequate models and observations. Increase detail where a plausible difference could change the answer or its required assurance.

An internal or public service can use these accounting methods while obtaining its intended result and choice criteria from the responsible practice. Examine forecast and performance arrangements from the affected participants' positions.

## MA.Reference:5 - Why this organization of methods

The repertoire follows distinguishable work within the field. Understanding what activity consumes calls for a model of work and provision. Understanding different monetary representations calls for assignment and reconciliation. Anticipating future consequences calls for supported demand and resource relationships. Learning from differences calls for comparable accounts and a separate inquiry into causes. Finding an arrangement that can meet an economic requirement calls for construction and comparison of alternatives. Making this knowledge effective calls for an appropriate use of information in participants' work.

These families explain the pattern boundaries. MA.1 develops the resource and cost model; capacity and shared assignments merit independent entries in MA.2 and MA.3 because they can be unresolved even when the surrounding model is adequate. MA.4 connects views through events and balances. MA.5 constructs an outlook, while MA.6 prevents that outlook from silently becoming a target or authorization. MA.7 explains differences. MA.8 handles the time and population relations that a single period or average customer can conceal. MA.9 concerns information in an action arrangement. MA.10 concerns the economic construction of an activity arrangement. Each can begin from adequate results supplied by the others.

The separation matters in practice. More accurate multiplication cannot recover a missing setup. A reconciled variance cannot establish its cause. A forecast cannot authorize a resource request. A target cost cannot supply a design. A better design cannot make an inappropriate performance attribution fair. These are different missing contributions, not stages that every case must traverse.

The families intersect broader professional work without requiring duplicate methods. Pricing needs an adequate offer and market account as well as economic consequences. A make-or-buy choice needs feasible provision and exchange terms. An investment needs a usable project design, cash consequences and financial valuation. Management Accounting's contribution changes with each use; the financial, engineering or operating decision retains its own criteria and authority. Internal assignments and transfer charges may support a legitimate account while their effects on joint behavior require MA.9. A tax transfer-price judgement has a different governing basis.

A stable simple report is adequate when it preserves the distinctions its use needs. A detailed activity model, forecasting system or wider organizational change earns its effort through a consequential improvement in the receiving work. A new result can also require a new decomposition: a maintained service may replace a unit-sale model with linked installed-base, intervention and obligation accounts. Preserve adequate parts, but derive the revised connection from the activity rather than forcing the new question into the old report.

## MA.Reference:6 - Sources, qualifications and changed conditions

Internal and externally required accounts serve different uses. An account must retain capacity thresholds and the acquisition or scale assumptions that change its resource and monetary consequences. Changing an expectation is distinct from deciding about resources. Cost models remain useful when their meaning fits the receiving decision. Revenue uncertainty calls for warranted scenarios; unit economics, ROI and ROMI need their actual definitions and cannot be treated as interchangeable labels.

IMA's managerial-cost-model guidance contributes resource dependencies and a use-driven choice of model detail. Bragg and Caspari supply historical constraint-accounting cases that expose the difference between assigned cost, capacity and changed payments. The relevant TameFlow capacity distinctions are used with adequate OPS operating results; elapsed flow time alone does not identify the constraint.

Bogsnes and the continuing Beyond Budgeting principles shape MA.5–MA.6's separation of expectation, ambition and resource allocation. The wider organizational proposal is an alternative whose value depends on the actual problem. Forecasting: Principles and Practice supplies the construction and qualification of missing forecast inputs in MA.5. ACCA's intermediate-account and life-cycle explanations support the changed-composition and product-time constructions in MA.7–MA.8. The customer-model sources used in MA.8 qualify population, horizon and continuation assumptions.

IMA's 2014 *Conceptual Framework for Managerial Costing* is a historical foundation for relating operational quantities to decision use. The 2023 *Global Management Accounting Principles* locates economic information in business models, resource allocation and management action. ACCA's target-costing explanation supplies the reverse question developed in MA.10: required economics can motivate changes across design, production and support. The method treats the requirement as conditional and checks the actual arrangement rather than assuming a target is attainable.

Use the source qualifications in the relevant pattern when adapting its method. Reopen affected knowledge and uses when resource behavior, contract terms, reporting rules, population, intended result or decision arrangements change. A changed physical relationship calls for a revised model; a changed reporting rule can call for reconciliation while leaving that relationship intact; a new participant or promise can require a different economic object.

For source qualifications, citation and edition information, see the [Sources and Edition Notes](#management-accounting-principles-framework-sources-and-edition-notes).

## MA.Reference:End

# Patterns

## MA.1 - Build the Resource-Consumption and Cost Model

**Type:** Architectural

**Status:** Stable

### MA.1:0 - Use this when

Use this pattern when a cost report cannot explain what a proposed order, changed method or different workload would require. A quote below reported average cost, a claimed labor saving or a sudden rise in unit cost can expose this difficulty. Start by identifying the resource dependency that the existing account leaves unanswered.

The pattern governs a model relating work outputs to resource consumption and monetary amounts for a stated use. Its useful result is enough of that model to explain the relevant quantities, capacity conditions and money. The operating decision can then use [OPS.14][OPS] to compare options.

If an existing model supplies adequate quantities and conditions, use it.

### MA.1:1 - Problem frame

A service can use a machine, qualified staff, consumables and a supplier's processing service to deliver one accepted result. Each resource has a different relationship to the work. The machine is occupied during setup and processing; staff may supervise only part of that time; consumables may be used on unsuccessful attempts as well as accepted units. A supplier may charge for an attempt, a completed batch or a reserved block.

The money follows further relationships. Stock consumed today may have been paid for last month. Salaried capacity may be available within unchanged pay. Another machine block may require a payment before the customer pays. An internal unit-cost report may also assign a share of the building and management costs. These amounts can all be meaningful while answering different questions.

Management accounting needs an explanation connecting those facts. The relevant boundary follows the work, resource behavior and receiving use; it need not coincide with the chart of accounts or an organizational department.

### MA.1:2 - Problem

A monetary total compresses the relations needed to explain a change. Multiplying average cost by a proposed quantity can miss available capacity, a setup, failed attempts or a supply threshold. It can also turn an allocation into an apparent payment consequence.

A model can cost more to construct and maintain than its additional detail contributes to the receiving use. Its apparent precision can also exceed what the underlying observations support. The working problem is to recover the dependencies that can change this answer and stop at a justified level of detail.

### MA.1:3 - Forces

Consumption, available capability and payment are connected but need different evidence. A credible processing-time estimate may come from a source that cannot establish the supplier’s charging terms or the payment date. Bringing these facts together is useful even when each is already recorded elsewhere.

Grouping resources makes an account usable. It loses value when the group hides a capability requirement, a different response to demand or a payment threshold. More detailed observation can reduce a consequential uncertainty, but detailed tracking itself consumes resources and can encourage people to optimize what is easiest to count.

### MA.1:4 - Solution

#### MA.1:4.1 - Begin with the missing explanation

State the work being considered, the relevant result and the period over which the model must answer. Use the recipient’s question to examine the existing account. Recover their judgement where the use or an assumption is still open. Identify any dependency the account cannot presently explain: the resources required for another order, the effect of a changed batch size, the cost of unused provision or some other concrete dependency.

Choose the resource evidence by the decision it must support. For a proposed order, begin with the available ways to do the work. If every authorized route needs at least six hours on a rig and only five are available before the deadline, that bound can exclude the order on those terms. To accept it, establish a route that works throughout the promised conditions, or show who can distinguish the conditions, choose an authorized route and finish the work in time. An upper bound within the rig hours available in the required windows can settle that capacity question once a means of delivery is known. A verified meter reading can establish actual consumption directly. When inferring consumption from routes whose use changes the answer, establish which route was taken. For a reusable product-cost account, obtain the routes and variation its users need. A ledger category identifies recorded money. The method, units and conditions of the work explain its resource use.

#### MA.1:4.2 - Recover outputs and resource dependencies

Identify the accepted outputs and the intermediate results that materially consume resources. Recover setups, attempts, rework, inspection and handling where their resource demands differ. Distinguish quantities of accepted results from quantities of attempts: a charge on every processing attempt will not generally equal a charge on every accepted output.

For each relevant resource, express the dependency in meaningful units. A simple relationship may be:

> Required rig-hours = setup hours + processing attempts × rig-hours per attempt.

Other resources can require a table, interval, threshold or conditional rule. A one-time setup, a resource shared by simultaneous tasks and a failure-dependent repeat are not all linear per-unit demands. Preserve the conditions under which each relationship holds, including product type, qualification, batch size or equipment state when these matter.

Establish the reason for the relationship. Engineering knowledge, applicable terms and observations of the process can support different parts of it. Mark an estimate as an estimate and retain the assumption that makes it usable. An observed association between order value and staff expense may help prediction; it does not establish that an extra currency unit of sales consumes a particular staff quantity. When that distinction changes the decision, investigate the mechanism or return the missing dependency.

If the calculation is familiar but you cannot relate its quantities to the account being constructed, use [FPF B.1.5.EW][EW] to locate the missing modeling operation. Obtain that contribution or learn to perform it before relying on the calculation. Greater arithmetic precision does not recover an omitted resource dependency.

#### MA.1:4.3 - Keep resource quantities and supplied capacity distinct

A rig-hour, a qualified staff-hour and an elapsed hour measure different things. Recover what each resource must provide. When estimating staff attendance, check how much of the machine time requires a member of staff.

Group resources only while the grouping preserves relevant capability, consumption and money. Two machines can share a pool if their interchangeable capability and behavior suffice for this use. A specialist machine that alone performs a required test needs its own boundary. Likewise, splitting identical consumables by invoice number may add detail without improving the answer.

Compare demand with the supplied capacity conditions for the required time window. Retain commitments to other work, unavailable time and protected reserve. Keep thresholds such as an additional shift, license tier, supplier block or specialist booking visible. Obtain an adequate operating result when feasibility, the constraint or the schedule is unresolved; the cost model uses that result rather than establishing a feasible schedule from a total number of hours. [MA.2](#ma2---explain-the-cost-and-use-of-capacity) deepens the account when the meaning or cost of capacity itself needs explanation.

#### MA.1:4.4 - Attach the relevant monetary meanings

Connect resource quantities to money through the applicable relationship. For each amount that could be misread, make clear whether it is:

- consumption valued for the account, such as materials issued from stock;
- the payment required to supply or obtain a resource, such as a whole additional shift;
- a payment at a particular time; or
- an assigned share under an allocation convention.

The distinction can be carried in ordinary columns or explanatory prose.

A supplied resource can be consumed without another payment in the period. Record the capability used and the account's warranted value without inventing a cash saving or expenditure. Conversely, obtaining a resource block may require paying for more capacity than the proposed work consumes. Use the charging rule for that block. An average rate multiplied by consumed hours does not reproduce every supply arrangement.

Preserve the horizon. A salaried hour whose payment is unchanged this week can still matter to a later staffing decision or to displaced work now. Stock consumption can trigger a replacement payment, use scarce inventory or have another relevant consequence even though the original purchase is sunk. Obtain those facts for the receiving comparison instead of classifying a cost as permanently fixed or variable.

When a shared assignment is the unresolved issue, use [MA.3](#ma3---assign-shared-costs-for-the-stated-use). When management, reporting and cash amounts appear inconsistent, use [MA.4](#ma4---reconcile-operating-reporting-and-cash-accounts). These are separate questions that can also be answered from adequate existing accounts.

#### MA.1:4.5 - Choose the detail that can change the answer

Ask which plausible differences could change feasibility, a payment threshold, the comparison or the assurance needed for this use. Split a resource group or obtain another observation when such a difference is concealed. Preserve a justified range when all values in it support the same relevant conclusion.

For example, a setup estimate of six to nine hours may be sufficient if every value requires exactly one additional ten-hour block and fits the supplied arrangement. Measuring setup to the minute adds little to that choice. If the estimate straddles the available capacity, its uncertainty matters: obtain a better bound, change the option or report unresolved feasibility.

This stopping rule applies to the stated use. A model sufficient for one order can be inadequate for a pricing policy, capital decision or assurance claim with a longer horizon. Reuse the established relations, then deepen only the part the new use needs. [FPF C.11.DUA][DUA] supplies the broader inquiry decision when the value of further information is itself disputed.

#### MA.1:4.6 - Return a model someone can use

Return the quantities and dependencies together with the conditions needed to interpret them. A short table can be enough. Make an unresolved premise visible at the point where it changes the result: required qualification, available block, rework rate, supplier terms or another specific issue.

For an operating option, supply the resource and monetary consequences to OPS.14. That method compares options, considers displacement and tests timing and funding. A favorable difference is a result of the comparison under its premises; building the model does not authorize the work or supply missing capacity.

Retain the observations worth reusing and the conditions that would reopen the account. Actual use of a different process, changed terms or a new demand range can require a revision.

When the design itself is unresolved, the model also identifies relationships that participants could change: accepted work to attempts, components to assembly, demand to provision blocks, or service conditions to later support. Distinguish the currently supported relationship from a proposed one. Return these design questions to MA.10 rather than substituting a desired cost for a resource quantity. Once an alternative changes the work or terms, reconstruct the affected relationships here; a model of the previous arrangement does not establish the new one.

### MA.1:5 - Archetypal Grounding

#### MA.1:5.1 - A test order below reported average cost

A test service considers an order for 100 accepted units at 12 currency units each. Its standard report assigns an average cost of 15 per unit. The manager first needs the resource model; the comparison follows from it. The following is a constructed case with supplied operating and contractual facts.

The resource owner supplies an adequate schedule, qualification and reserve account. There are 20 uncommitted usable rig-hours in the required window. Exactly one additional contiguous ten-hour block can be obtained for 240, subject to booking. Setup requires six to nine rig-hours, followed by 0.2 rig-hours per processed unit. One successful attempt per accepted unit is assumed.

The work requires 14 qualified staff-hours; 16 usable hours are available and pay is unchanged. Materials for this order must be bought now at 2 per unit. A supplier charges 1 per processed unit.

| Recovered dependency | Quantity or amount | What the receiving comparison can use |
| --- | --- | --- |
| Setup plus processing occupies the rig. | 6–9 + 100 × 0.2 = **26–29 rig-hours**. | The supplied 20 hours are insufficient; one extra ten-hour block makes the supplied arrangement adequate. |
| Qualified staff support the work. | **14 staff-hours** within the supplied 16. | The option uses capability, with no additional wage payment under these terms. |
| Materials are consumed and purchased for the order. | 100 × 2 = **200**. | A payment of 200 now. |
| The supplier charges per processing attempt. | 100 × 1 = **100**. | A payment of 100 under the one-attempt premise. |
| Extra rig capacity is sold as one block. | **240** for the ten-hour block. | A payment of 240, although the extra occupation is only six to nine hours. |
| The existing report assigns average cost. | 100 × 15 = **1,500**. | A reported amount whose assignment basis remains available for its own use. |

The model supplies **540** in additional payments. OPS.14 compares the 1,200 receipt with those payments: the difference is **660**, over a horizon that includes both, with all other flows unchanged and no displaced contribution. The reported 1,500 does not establish this incremental amount.

Payment time changes what is feasible. Without the order, unrestricted cash available for these payments would remain **500 through day 28 after all other receipts and obligations**. Materials and the block require 440 now, leaving 60. The supplier's 100 is due on day 7; the customer pays on day 28. There is therefore a **40 funding gap on day 7**. The operating or finance decision must resolve that gap before treating the option as funded.

If an additional receipt of 50, unchanged between accepting and declining the order, instead arrives before day 7, cash after both payments is **10**. The order's incremental difference remains 660. The unchanged receipt cancels from that difference but changes the whole cash position used to establish payment feasibility.

The setup interval is sufficient for the one-block question: 26–29 hours always lies within the supplied 30. A new product requiring an eleven-hour setup would require **31 hours**. That case reopens feasibility and the resource model; the earlier result cannot be extended by merely changing the sales quantity. Failed attempts, different staff qualifications or changed supplier terms likewise require attention where they affect the dependencies.

#### MA.1:5.2 - A faster method with unchanged wages

A repair method reduces salaried technician attendance from six hours to four for one job. The two released hours become usable capability if the schedule and qualification allow their use. Pay this week remains unchanged.

The model returns the two-hour reduction and the unchanged payment. If another valuable job can use the released time, OPS.14 can compare the resulting options. If no work is displaced and no payment changes, the model provides no current cash saving. For a later staffing question, construct the relevant demand and supply relationship over that later horizon.

#### MA.1:5.3 - Correct arithmetic in an incomplete resource account

Return to the test order with a nine-hour setup. Suppose obtaining 100 accepted units now requires 20 additional unsuccessful attempts. Each of the 120 attempts occupies the rig for 0.2 hours, and there is no extra setup. Counting only accepted units gives 9 + 100 × 0.2 = 29 hours; retaining every attempt gives **9 + 120 × 0.2 = 33 hours**. The supplied 30 hours are insufficient. The supplier's charge also rises from 100 to 120 under its per-attempt rule. A revised payment comparison must retain this change as well as the unresolved capacity.

While doing that multiplication, the accountant is deriving rig demand and constructing the order's resource account. The accepted-output requirement governs which attempts must enter the calculation. A colleague may supply the process relationship when the accountant cannot establish it; the accountant still needs to understand how that contribution affects the model. Repeating multiplication exercises would not supply the missing relationship.

Return the changed demand to the operating comparison. If costing the accounting work too, count the shared calculation only once. [OPS.11.1][OPS] can recover the routing, shared-resource and completion conditions when a different operating arrangement is needed. Recalculating existing assignments or changing an authorized allocation is an operating question. [OCE][OCE] becomes relevant if the proposed repair changes who may commit resources or other organizational arrangements.

### MA.1:6 - Bias-Annotation

An accountant may favor categories already present in the ledger; an operator may favor the resource easiest to observe. Both can miss the relation that changes the answer. Compare their accounts around the actual work and keep different units explicit.

The order example concerns a commercial service and a short horizon. For a longer-term choice, include the resource and payment conditions over that horizon. Public and internal services can use the same construction to explain required resources while obtaining their objectives and decision criteria from the responsible practice.

### MA.1:7 - Conformance Checklist

For the model's stated use, examine whether:

1. The work, output and horizon are clear enough to choose the relevant dependencies.
2. Attempts, setups, resource units and capability boundaries are retained wherever they can change the answer.
3. The relationships have adequate support, with material estimates and unresolved assumptions identifiable.
4. Capacity conclusions use an adequate supplied operating account, including commitments, reserve and relevant thresholds.
5. Consumption values, supply payments, timing and allocations can be distinguished where their meanings affect use.
6. The chosen detail preserves the consequential variation, and the returned result names any premise still needed by its recipient.

A plausible entry cue establishes a reason to inspect the account. These questions assess the model and its warranted use; observing consumption, obtaining a resource and achieving the business result require their own evidence.

### MA.1:8 - Common Anti-Patterns and How to Avoid Them

**Rejecting an order from the average-cost multiplication alone.** Recover what changes when the order is undertaken, including the capacity and payment conditions. Keep the original report's meaning available.

**Valuing every released hour as an avoided wage payment.** State the released capability and the action, if any, that changes payment or displaced work. An unchanged salary cannot be saved merely by assigning it fewer hours.

**Refining a harmless decimal while concealing a threshold.** Preserve the supply block or qualification boundary first. Add measurement detail only where its plausible variation can change the use.

**Using paid capacity as proof of timely availability.** Obtain the actual usable and committed capacity for the required window. Payment for a resource does not establish the schedule.

### MA.1:9 - Consequences

The user can explain why a proposed workload consumes particular resources and why its monetary consequences differ from a report. The result supports a small first decision and can be extended when another use needs more detail.

The model also exposes missing operational or contractual facts that accounting categories previously concealed. Recovering those facts has a cost. Keeping only consequential detail reduces maintenance, while explicit conditions make later reuse more demanding than copying a single unit-cost number.

### MA.1:10 - Architectural Rationale

The construction begins with work and quantitative dependencies because a money total cannot recover a lost capability requirement or setup. Monetary interpretation follows the relevant resource relation. This order also lets an existing operating account supply a sufficient quantity directly.

A report based on a stable average can be adequate for the question it was designed to answer. Replacing it is justified when its aggregation conceals an answer-changing relation. A comprehensive activity model can support repeated heterogeneous decisions, but its collection and maintenance burden is unnecessary for a small case whose decisive relations are already known.

Keeping the model separate from the option comparison makes both usable independently. The same model can support a forecast or variance explanation; the same comparison method can use an already adequate model. A longer horizon or different decision can require other resource and payment relationships.

### MA.1:11 - SoTA-Echoing

The practical question is how much resource and monetary structure an internal account needs to support its use. The selected line combines causal management-cost modeling with the constraint-accounting distinction between consumed capability and payments. It adapts IMA's [Developing an Effective Managerial Costing Model][IMA2019]: model resources and their quantitative dependencies, distinguish their monetary treatment, and choose sophistication for the decision. Here those contributions change the construction and detail decision in §§4.2–4.5.

Recovering a few consequential relationships can distinguish the extra capacity block from a reported average that obscures it. A detailed activity or time-driven model becomes preferable when repeated decisions need the distinctions it supplies and their maintenance is worthwhile. Its use still needs adequate capacity and monetary premises.

Bragg's *Throughput Accounting* (2007), printed pp.44–47 and 84–86, supplies historical examples and assumptions behind short-run comparisons. The pattern retains their attention to changed payments and capacity, while including supplier charges, setup supply and other changed flows when actual terms require them. Caspari and Caspari's *Management Dynamics* (2004), printed pp.1–11, supplies the counterexample in which local time reduction need not improve the constrained system or reduce wages. These sources inform the returned quantities and the faster-method case.

Reconsider the model when observed work, relevant terms or the receiving use defeats its dependency, capacity or detail assumptions.

### MA.1:12 - Relations

[OPS.14][OPS] consumes adequate resource quantities, monetary consequences and conditions for its incremental comparison. The relevant OPS capacity and scheduling methods supply an unresolved operating result. [OPS.15][OPS] supplies operating-account definitions and source events where those are missing.

MA.2 explains capacity use and its cost; MA.3 resolves shared assignment; MA.4 reconciles differing accounts. MA.5 can reuse the dependencies in a forecast, MA.7 in a variance explanation and MA.8 in a cohort or product account. Each is entered for its own unresolved question.

[FPF C.16][MEAS] supplies measurement discipline when a quantity's meaning or evidence is disputed. C.11.DUA supplies the inquiry decision when further information could change the action.

### MA.1:End

## MA.2 - Explain the Cost and Use of Capacity

**Type:** Architectural

**Status:** Stable

### MA.2:0 - Use this when

Use this pattern when paid capacity, used capacity and apparently idle capacity have been treated as the same thing. A proposed efficiency saving, staff reduction or extra workload often exposes the difference.

Use the account to explain a payment, determine how much work the resource can support or assess a proposed change. The terms of a paid shift may already settle its price. A promise about the same shift can depend on who may call on it and how soon it can be made available.

Use an adequate capacity account directly. Use the relevant [OPS][OPS] method when deciding about the constraint, reserve or feasible schedule.

### MA.2:1 - Problem frame

A team pays for a resource arrangement that supplies capability over time. Some provision can be unavailable for the relevant service; some usable capacity can support actual work; some can protect the service against variation. A remaining unused portion may offer another use or a possible supply change.

These quantities do not have one monetary meaning. Released time can increase available capability without changing the current payment. A supply reduction can save money while also removing capacity needed in another time window.

### MA.2:2 - Problem

An account that prices every unused hour as waste invites a reduction that may damage service. An account that treats every paid hour as available can promise work the resource cannot perform.

For a question about payment, establish what the supply terms charge. For a question about use or a further commitment, establish the relevant operating conditions. A proposed saving may require both accounts.

### MA.2:3 - Forces

A simple utilization ratio is easy to communicate. Its denominator can hide unavailability, capability differences and reserve. A very detailed capacity account can become expensive while still failing to establish a feasible schedule.

A reserve can displace other valuable work. Count the opportunity forgone when that work could have used the capacity and the reserve prevents it. Some arrangements permit work that can release the resource in time. Consider that use when judging how much reserve to protect and for how long.

### MA.2:4 - Solution

#### MA.2:4.1 - Define the resource and relevant capacity quantity

Name the resource arrangement, capability, time window and receiving question. Recover the supplied quantity, the unit and the conditions under which it can serve the relevant work. Distinguish staff attendance, machine occupation and elapsed time.

Use the operating account for availability, commitments and reserve when the conclusion depends on them. For example, a completed shift payable at a fixed 1,000 costs 1,000 even if use of its two reserve hours was never recorded.

#### MA.2:4.2 - Explain the supplied, used and unused portions

Reconcile the supplied time by counting each interval once. Establish what happened in it when use matters. A reservation also says who can call on the resource and with what notice. During two hours reserved for urgent calls, staff may do work they are permitted and able to interrupt. For a proposed promise, check whether they can release the resource in time for a call and still meet the terms offered for the other work. A promise of two uninterrupted hours needs a different basis from permission to work until a call arrives.

When the cause of apparent idleness matters to the account, investigate it. It may reflect demand variation, a necessary skill mix, downtime, a minimum supplier block or inadequate demand. If the cause is in dispute, say what remains unresolved.

#### MA.2:4.3 - Connect a capacity change to a supply action

Ask what action would change resource supply and on what terms. Recover notice periods, minimum blocks, alternative uses and consequential payments for the stated horizon.

A saved hour can be used elsewhere if capability and scheduling permit it. A payment saving requires an avoided or reduced payment within the stated horizon. A smaller assigned share of unchanged payroll establishes neither.

Retain the threshold. Removing five hours of work may leave the same supplied shift; adding five can require another whole block. [MA.1](#ma1---build-the-resource-consumption-and-cost-model) supplies a missing demand model.

#### MA.2:4.4 - Return the capacity and monetary account

Return the payment, use or available provision the recipient asked about, with the conditions supporting it. If a unit cost is useful, state its denominator and purpose. Dividing the same payment by supplied, used or productive hours gives different rates.

Supply the supported quantities and payment conditions to OPS for the capacity or incremental decision. Keep uncertainty about the operating reserve separate from uncertainty about a supplier's terms.

### MA.2:5 - Archetypal Grounding

A service purchases 100 scheduled qualified staff-hours for 2,400 in a period. An adequate supplied operating account identifies 20 hours unavailable for the service, 50 used on service work, 10 held idle as justified reserve and 20 otherwise unused usable hours. The account reconciles **20 + 50 + 10 + 20 = 100**.

Dividing 2,400 by all 100 supplied hours gives 24 per supplied hour. Dividing it by the 50 service hours gives 48 per used service hour. Neither division establishes the payment avoided by releasing another hour.

A changed method releases two service hours. Pay remains 2,400 under the arrangement. Whether the two released hours can be used elsewhere depends on the schedule. Multiplying two by 24 or 48 does not establish a cash saving.

Consider an extra request under the original arrangement, before the method change. It needs 25 hours in the same window. The supplied operating account permits ordinary commitment of only the 20 unused hours while retaining the reserve. A feasible additional block of 20 hours costs 500 under the supplied terms. The model returns the five-hour gap and the block's payment, or the question whether OPS should change the reserve or option. The existing reserve stays protected unless the operating decision changes it.

### MA.2:6 - Bias-Annotation

A high-utilization target can conceal the value of protective capacity; the label “reserve” can conceal unnecessary provision. Examine whether the service needs the reserve and what would happen if it were reduced.

The period account does not establish a long-run staffing result. A later horizon can change demand, terms and the feasible supply action.

### MA.2:7 - Conformance Checklist

What settles the recipient’s question about the specified resource and period? Check a payment against its terms and a total of supplied time against distinct intervals. Where the same interval is reserved and partly occupied, examine both facts for a capacity claim. For an additional commitment, check who may release the resource, how quickly and which promises still hold after an interruption.

These checks assess the explanation. The existence of paid capacity does not establish a feasible schedule or the adequacy of a reserve.

### MA.2:8 - Common Anti-Patterns and How to Avoid Them

**Booking every released hour as a saving.** Find the payment or opportunity that actually changes.

**Removing reserve because it appears unused.** Obtain the operational consequence of removing it, including the variation it was intended to absorb.

**Comparing utilization rates with different denominators.** Recover what each denominator includes before judging a difference.

### MA.2:9 - Consequences

The user can distinguish an efficiency improvement, unused provision and an avoidable payment. Supply those distinctions to whoever makes the capacity decision.

The account may leave the operating choice unresolved. That is useful when its remaining question is explicit, such as the needed reserve or the feasibility of a replacement block.

### MA.2:10 - Architectural Rationale

Supply, capability and consumption are separated because each responds differently to action. A single hourly rate can support a defined account, but cannot carry all three meanings.

The accounting method explains quantities and money. Those responsible for operations use OPS to decide what service the available resources can safely provide. The chosen utilization denominator does not establish that capacity.

### MA.2:11 - SoTA-Echoing

The selected line combines resource-based managerial costing with the distinction between productive, protective and excess capacity discussed in Tendon and Doiron's *Tame your Work Flow* (2020), chapter 7. In the operating account, a claim about the protection a reserve affords needs grounds for that protection. A fixed shift charge can be known from the terms of supply. Elapsed flow time alone does not identify a constrained resource.

In the historical fixture example in Caspari and Caspari's *Management Dynamics* (2004), a fixture transfers work between stations: it saves five minutes per unit at one station but adds two at the station that limits production. Total processing time falls from 55 to 52 minutes, while wages remain unchanged. When demand uses the limiting station's capacity, increasing its work from 25 to 27 minutes per unit reduces possible output. These contributions inform §§4.2–4.3 and the released-hours example.

Reconciling one resource pool exposes distinctions a utilization percentage hides. More detailed tracking is worthwhile when a capability or time boundary changes the decision. Reopen the account when those conditions or the supply terms change.

### MA.2:12 - Relations

MA.1 supplies resource demand. MA.3 uses adequate pool meanings for shared assignment; MA.4 reconciles monetary views. OPS supplies constraint, reserve, schedule and capacity decisions and consumes this account's supported quantities.

### MA.2:End

## MA.3 - Assign Shared Costs for the Stated Use

**Type:** Architectural

**Status:** Stable

### MA.3:0 - Use this when

Use this pattern when a shared cost must be assigned to products, customers or units, or when an assigned amount is being interpreted as something its recipient caused or can avoid.

For a shared-cost assignment, return the requested charges under the applicable source pool and rule. For a claim that a payment will disappear if one activity stops, establish what the provider’s terms and resource decisions would actually change. A full allocation is due when the recipient needs charges for the whole pool.

If the current assignment is adequate for its use, retain it. An incremental choice can often use actual changed flows without allocating every shared cost.

### MA.3:1 - Problem frame

A shared resource supports several recipients. Some consumption can be traced to a recipient; some sustains the group or cannot be separated at warranted effort. A reporting, pricing, charging or responsibility question can still require a distributed total.

The need to assign money does not establish that one assignment rule answers all those purposes. A contractual charging convention can be valid for billing while being inadequate as evidence of avoidable cost.

### MA.3:2 - Problem

An allocation makes an account add up, which can give the assigned number an unwarranted causal meaning. Closing a segment can then appear to avoid a payment even when the payment for the shared resource stays unchanged and only its allocation among the remaining segments changes.

When the receiving use requires an assignment, supply it and explain what the assigned amounts mean.

### MA.3:3 - Forces

Tracing can improve the account but has a measurement cost. Convenient drivers are cheap and can be misleading. More precise allocation does not establish a payment consequence when the shared supply remains unchanged.

Recipients can influence both the rule and recorded use. An apparently technical choice can therefore change incentives or who bears a charge.

### MA.3:4 - Solution

#### MA.3:4.1 - Establish the receiving purpose and source total

Start with the decision and the amount in question. If the manager asks how much of a supplier payment would disappear, follow the payment terms through the proposed change. A fixed payment throughout the horizon can settle that question. To assign a charge to a product, customer or unit, identify the rule, source pool, period and resource meaning relevant to that assignment.

Separate pools where their cost behavior or accounting treatment matters. To distribute an entire pool, reconcile its total and account for any residual. For an individual charge, apply the governing rule to the facts it actually uses. A contract can fix a charge per member, per unit used or as a share of the pool. Each basis calls for different information.

#### MA.3:4.2 - Trace what the evidence supports

Trace the consumption attributable to each recipient when the inquiry or charging rule uses consumption. A fixed charge for connection can be established from the agreement and membership alone. Use MA.1 for missing resource dependencies and MA.2 for a disputed supply or capacity meaning.

Retain joint or sustaining costs at the level their explanation supports when the receiving purpose allows it. A sales-value percentage can be an allocation convention; it does not establish resource consumption merely because it correlates with a recipient's size.

#### MA.3:4.3 - Make a necessary convention explicit

When the receiving purpose requires distribution beyond supported tracing, select or obtain the rule appropriate to that purpose. State the basis and why it is usable here. An applicable agreement or reporting rule may determine it.

When the task is to design the rule, start from the decisions the recipients of the account will make. Establish which resource use can be traced to particular work and which costs remain shared. Construct alternative ways of assigning the shared amount. Hold the total fixed to see what each rule transfers. Then recalculate use and payment under the responses the rule encourages. What might participants stop reporting? Recover what the joint service needs from all of them. Use MA.9:4.0 for the operating consequences. Give the proposal to the recipient of the design work and identify whose agreement would make the changed terms effective. Seek that agreement when it is due. For a charge already governed by an applicable rule, the rule and facts can settle the amount.

Apply the rule consistently to the defined source total and recipients. Retain rounding, excluded items or residuals where they affect reconciliation. Distinguish a change in the total from a change in its assignment.

Where plausible rules could change a consequential interpretation, show that sensitivity or return the disputed rule.

#### MA.3:4.4 - Return the assignment with its warranted interpretation

Return the amount or bound the recipient asked for, how it was established and the period it covers. For an assignment, show which part follows from traced use and which follows from a convention. For a full distribution, include its reconciliation to the source total.

If someone proposes an avoidance or closure conclusion, identify which payments or opportunities that claim concerns. An unchanged contract can settle the question about one charge. Use MA.1–MA.2 and OPS.14 when the full decision depends on further changes. MA.9 examines the assignment's behavioral consequences when they are the unresolved question.

### MA.3:5 - Archetypal Grounding

A shared support arrangement costs 1,200 per period. Its supplied terms keep the payment unchanged if either segment closes during this horizon. A required internal charge is proportional to observed support hours, six for A and four for B. The agreed assignment is therefore **720 to A and 480 to B**.

A has revenue 900 and other avoidable payments of 300. B has revenue 700 and other avoidable payments of 200. After the shared assignment, A shows **−120** and B **20**; together they show **−100**.

If A closes and all other conditions remain unchanged, the group loses its 600 contribution while the shared payment remains 1,200. B's remaining account is **700 − 200 − 1,200 = −700**. The assigned loss of 120 did not identify a 720 payment saving.

If a permitted supply change instead avoids 300 of the shared payment in the relevant horizon, include that changed amount. The comparison now differs by **−600 + 300 = −300**, under the stated remaining premises. Use OPS.14 to make the choice with any further displacement, timing and feasibility consequences. Reallocating the same 1,200 does not supply this change.

### MA.3:6 - Bias-Annotation

A recipient can prefer a driver that lowers its charge. An analyst can prefer measurable activity even when it poorly explains the resource pool. Show the purpose of the assignment and the evidence for its driver.

### MA.3:7 - Conformance Checklist

For a charge, can the recipient establish the period, the rule and the facts that determine its amount? For a full distribution, do the assigned amounts and explicit residuals reconcile to the pool?

For a proposed allocation rule, can the parties see how its effects on their decisions support the shared service, which transfers it makes and who can agree it? Several rules can reconcile to the same total and leave different incentives to report or request work.

For a question about an avoidable payment, does its amount or a sufficient bound follow from the change in the relevant terms and work? Making a decision about closing a whole activity can require additional consequences.

### MA.3:8 - Common Anti-Patterns and How to Avoid Them

**Saving an allocated share by deleting its recipient.** Inspect which payments and opportunities disappear.

**Calling a convenient driver causal.** Establish the consumption relationship or label the warranted convention.

**Forcing every sustaining cost onto a unit.** Retain its supported level when the receiving purpose permits; allocate further only for a use that needs it.

### MA.3:9 - Consequences

The user obtains an assignment that can be reconciled and interpreted. Different accounts can serve their stated purposes. An assigned share alone does not show which payments or opportunities would change.

The rule can distribute burden and affect behavior. Its maintenance and measurement cost must be justified by the use it serves.

### MA.3:10 - Architectural Rationale

Purpose precedes the assignment rule because tracing, internal charging and a required reporting allocation have different standards of adequacy. Reconciliation preserves the total; the explanation preserves the assigned amounts' meaning.

A single stable driver is adequate when it serves the agreed purpose. A more detailed model becomes useful when heterogeneity changes that use. Neither removes the need to establish actual changed flows for a closure decision.

### MA.3:11 - SoTA-Echoing

The selected line uses managerial costing's separation of supported consumption from attribution and the throughput-accounting warning about average or allocated amounts in an incremental choice. Bragg's *Throughput Accounting* (2007), printed pp.44–47, supplies historical pricing and allocation examples; MA.1 supplies the quantitative resource construction used here.

The adaptation retains an allocation when the receiving purpose needs it, while withholding an unsupported avoidance interpretation. In the segment example, compare the contribution lost on closure with any shared payment that can be avoided. The assigned charge alone gives neither amount. Reopen the assignment when its purpose, source pool, consumption evidence or applicable rule changes.

### MA.3:12 - Relations

MA.1–MA.2 supply consumption and capacity meanings. MA.4 reconciles different accounts; MA.7 explains a changed assignment or cost; MA.9 examines resulting incentives. OPS.14 uses actual incremental consequences for the operating comparison.

### MA.3:End

## MA.4 - Reconcile Operating, Reporting and Cash Accounts

**Type:** Architectural

**Status:** Stable

### MA.4:0 - Use this when

Use this pattern when the same work seems to produce incompatible profit, inventory or cash results in different accounts. Begin with the difference that changes a decision or interpretation.

The pattern governs an explanation connecting the relevant accounts while retaining each account's purpose and rules. Its result is a reconciled difference, or a located discrepancy requiring correction or specialist interpretation.

Use an adequate existing reconciliation directly. The method does not replace the applicable financial, tax or other reporting rules.

### MA.4:1 - Problem frame

Production, sale, recognition of an expense and payment can occur at different times. One management account can expense a supplied resource in the period; another account can include an eligible share in inventory until sale. An unpaid credit sale can increase reported revenue and create a customer receivable before cash arrives.

These accounts can disagree numerically without contradicting one another. They can also contain an error. The model must establish which explanation applies.

### MA.4:2 - Problem

A profit figure is often treated as cash generated, or a management restatement as a correction to an external report. That loses recognition, valuation or settlement conditions.

A reconciliation that merely inserts an unexplained balancing amount has the opposite defect: it makes totals agree while hiding the unresolved question. Explain the difference using the relevant events, dates, account boundaries and policies, or identify what is still missing.

### MA.4:3 - Forces

Each account simplifies work for a purpose. Comparing them requires enough common subject and period information to retain their different rules. A detailed event reconstruction is costly when a small inventory or receivable bridge is sufficient.

A correct mathematical reconciliation can still use an inapplicable policy. Reporting adequacy and arithmetic therefore need different evidence.

### MA.4:4 - Solution

#### MA.4:4.1 - Recover what each account measures

Identify the entities, work, period, currency and intended use of each account. Recover the recognition and valuation rules relevant to the disputed amount. State whether the account concerns revenue, expense, inventory, resource consumption, payments or another quantity.

Use OPS.15 for an unresolved event or observation definition. Use the responsible reporting practice when the applicable policy is missing or disputed.

#### MA.4:4.2 - Build the movement account

Recover the opening balances and the events that change them during the period. Match the entities, goods or services, dates and currency to each view. The closing balance of the previous period normally supplies the next opening balance on that same basis. If a policy, boundary or opening amount changed, explain that change before comparing period results.

A sufficient source account can supply aggregate movements. Reconstruct individual events where aggregation hides the disputed term. For an ordinary purchase, production and credit-sale account, begin with these relationships:

| Balance | Movement through the period |
| --- | --- |
| Inventory | Opening inventory + eligible purchases or production cost − cost consumed or sold = closing inventory |
| Receivables | Opening receivables + recognized credit sales − customer settlements = closing receivables |
| Payables | Opening payables + purchases or resource supply on credit − supplier settlements = closing payables |

Use each account's recognition and valuation rules to fill the terms. Physical production can be the same in two views while the cost admitted to inventory differs. Carry opening inventory on the corresponding view's basis and apply its rule for identifying the cost released when goods are sold. Purchases, consumption and payment are separate events; equating them would erase the difference being explained.

Extend the movement account when other events occur. A write-down changes inventory without buying or selling units. A customer advance may create a liability before revenue is earned. An equipment purchase, depreciation or financing transaction needs its own balance and flow treatment. Obtain that treatment from the responsible reporting or financial practice. Locate an unexplained residual in the missing event, valuation, period or scope; an invented balancing entry cannot explain it.

#### MA.4:4.3 - Derive the connection between the views

Construct the result under each view from the common events and that view's rules. Then explain how its opening and closing balances connect the recognized flows to settlements.

In a bounded account containing only the ordinary inventory, credit-sale and supplier-payment events above, collections equal revenue less the increase in receivables. Resource costs acquired during the period equal costs recognized in the result plus the increase in inventory. Payments for those acquisitions equal their amount less the increase in payables. Combining these relationships gives:

**Cash movement = period result − increase in inventory − increase in receivables + increase in payables.**

Here an increase means closing balance minus opening balance within the same view. A decrease therefore has the opposite effect. Use a full-cost result with full-cost inventory, and an internal result with that internal account's inventory values. Mixing the result of one policy with the balance of another creates a spurious cash difference.

The formula's scope matters. If the result includes a noncash charge, explain its effect without inventing a payment; if equipment is purchased, include its dated payment separately. For an advance received before revenue, carry the corresponding liability movement. Reconstruct the material additional terms from their events rather than assuming the inventory/receivable/payable bridge covers them. A direct receipt-and-payment account can supply an independent arithmetic comparison.

When one policy retains a production-resource cost in inventory and another expenses it, compare the amount retained at both ends of the period. The difference between the period results is the increase in that retained amount, under otherwise matching recognition. Releasing earlier stock can reverse the result difference even while the policies themselves stay unchanged. State whether the explanation concerns recognition, valuation or settlement; those changes need not occur together.

Show enough intermediate amounts to expose an omitted term and reconcile to the same cash movement where both views describe the same events. The movement is not the closing cash balance. Funding uses opening available cash and the other receipts and obligations at the dates when they occur.

#### MA.4:4.4 - Return the reconciled views and any discrepancy

Preserve each account for its warranted use and return the explanation connecting them. When a source entry is wrong, identify the discrepancy for the commissioned recipient. Notify its maintainer or correct the source as the assignment or an applicable reporting duty requires. Use the prescribed process for a statutory correction.

Supply the required monetary basis to the receiving operating or financial method. If funding is at issue, identify the payer and determine what that payer can use at each required date after other obligations. A group total answers a consolidated reporting question. For a payment by one member, establish the availability, authority and timing of any transfer it relies on.

### MA.4:5 - Archetypal Grounding

#### MA.4:5.1 - One period with zero opening balances

Follow one period’s production, sales and payments to see how operating work, reported profit and cash flows can give three different amounts for the same business.

A constructed service-manufacturing account starts with zero inventory, receivables and payables and includes only the transactions described below. During the period it produces 100 units, spending 200 on materials and 300 on production-resource supply. All 500 is paid in the period. It sells 60 units at 10, recognizes revenue of 600 under the supplied policy and receives 400; the remaining 200 is receivable.

Under the example's supplied full-production-cost policy, eligible cost is 500, or 5 per unit. Cost of the 60 units sold is 300, closing inventory is 200 and the reported result is **600 − 300 = 300**. The cash movement is **400 − 500 = −100**.

An internal throughput-style account carries only materials in inventory and expenses the 300 resource supply in the period. Materials in the 60 sold units cost 120; closing material-valued inventory is 80. Its result is **600 − 120 − 300 = 180**.

The table reconciles the two results and the cash movement.

| Connection | Calculation | Result |
| --- | --- | ---: |
| Internal result to the supplied full-cost result | 180 + 120 of production-resource cost retained in closing inventory | **300** |
| Full-cost result to cash movement | 300 − 200 increase in inventory − 200 increase in receivables | **−100** |
| Internal result to cash movement | 180 − 80 increase in material-valued inventory − 200 increase in receivables | **−100** |

The 120 difference is a recognition and valuation effect under the supplied policies. It is not another cash receipt. The unpaid customer balance and closing inventory explain why either positive result coexists with negative cash movement.

An actual reporting use must establish the applicable capitalization, recognition and measurement rules.

#### MA.4:5.2 - Continue through the next period

The next period opens with forty units: full-cost inventory of 200 and internal material-valued inventory of 80. Opening receivables are 200 and opening payables are zero. The same physical opening stock therefore supplies different monetary amounts to the two views.

Produce sixty new units using materials of 120 and production-resource supply of 300. Both are invoiced by suppliers on credit. The supplied full-cost policy admits all 420 to the new inventory, or 7 per new unit, and uses FIFO to identify the cost sold. The internal policy admits only materials, or 2 per unit, and expenses the 300 resource supply. There are no other events, taxes, noncash charges or financing flows in this constructed period.

Sell eighty units for 800 on credit, collect the old receivable of 200 and 500 of the new sales, and pay suppliers 300. Build the accounts from those events:

| Quantity | Full-cost view | Internal view |
| --- | ---: | ---: |
| Opening inventory | 200 | 80 |
| Inventory additions | 420 | 120 |
| Cost of the eighty units sold | 200 for forty old units + 280 for forty new units = **480** | 80 + 120 − 40 = **160** |
| Closing inventory: twenty new units | **140** | **40** |
| Resource supply expensed outside inventory | 0 | **300** |
| Period result | 800 − 480 = **320** | 800 − 160 − 300 = **340** |

Receivables close at **200 + 800 − 700 = 300**. Payables close at **0 + 420 − 300 = 120**. Direct cash movement is **700 − 300 = 400**. Each view reaches that amount using its own inventory movement:

- Full cost: **320 − (140 − 200) − (300 − 200) + (120 − 0) = 400**.
- Internal: **340 − (40 − 80) − (300 − 200) + (120 − 0) = 400**.

The full-cost result is now twenty lower than the internal result. Full-cost inventory retains 100 more production-resource cost at closing, compared with 120 more at opening. The change, **100 − 120 = −20**, explains the reversal. Using only closing inventory would miss the release of the previous period's cost.

If customers instead settle another 100 before period end, closing receivables fall to 200 and cash movement rises to 500. Both period results stay unchanged under these recognition premises. If that 100 is instead an advance for future work, its event and liability treatment must be obtained; it cannot be subtracted from these existing receivables merely to make the bridge balance.

MA.5 can project the same movements through future periods. Keep a revised collection date in the cash forecast, while retaining the recognition and valuation assumptions that still hold.

### MA.4:6 - Bias-Annotation

An internal decision maker can prefer the view that supports a proposal; an external-reporting practitioner can treat a required account as adequate for every internal choice. Retain the purposes and rules of both.

A familiar bridge can also conceal a new item. An unexplained residual remains a discrepancy rather than evidence that the reconciliation is complete.

### MA.4:7 - Conformance Checklist

Examine whether the accounts' subjects, periods, currency and purpose are clear; relevant recognition and valuation rules are established; opening values and events support the comparison; differences reconcile without an unexplained residual; and corrections are distinguished from valid alternative views.

Arithmetic establishes the connection under those premises. Policy applicability and actual settlement require their own support.

### MA.4:8 - Common Anti-Patterns and How to Avoid Them

**Reading profit as available cash.** Reconcile inventories, unsettled balances and other relevant movements, then establish the timed cash position.

**Correcting one legitimate account into another.** Explain the policy and purpose difference before changing a source.

**Hiding the gap in “other”.** Locate the unresolved event, period or valuation item.

### MA.4:9 - Consequences

The user can explain apparently conflicting accounts and choose the monetary basis the receiving decision needs. An error becomes distinguishable from a valid difference in purpose or timing.

The work can require specialist interpretation of a reporting policy. A completed management bridge does not confer that reporting authority or supply missing event evidence.

### MA.4:10 - Architectural Rationale

The method connects views through their subjects, events and rules because a shared monetary unit does not give them a shared meaning. Retain each view for the use its rules support.

A small bridge is preferable when a few known balance movements explain the difference. Event-level reconstruction becomes worthwhile when the aggregate no longer locates the discrepancy.

### MA.4:11 - SoTA-Echoing

The method distinguishes internal from externally required accounts and uses the inventory bridge discussed in Bragg's *Throughput Accounting* (2007), printed pp.111–112. Apply the policies for each view and use the settlements that occurred. Follow the applicable reporting rules when preparing a required report.

[IAS 2][IAS2] provides a relevant external-reporting comparator: inventory cost and its later recognition as expense have rules that differ from simply recording cash paid. Its applicability and detailed requirements belong to the reporting question. Here that distinction changes §§4.1–4.3 and the inventory example.

With otherwise matching recognition, the difference in period results equals the change in production-resource cost retained in inventory (§4.3). When releases exceed new deferrals, the view that carries those costs in inventory reports the lower result. Reopen the comparison when policies, balances, event meanings or the reporting period change.

### MA.4:12 - Relations

MA.1–MA.3 supply resource and assignment meanings. MA.5 uses reconciled assumptions in a forecast; MA.7 investigates differences; MA.9 examines behavior encouraged by a particular view. OPS.15 supplies operating-account definitions and events. OPS.14 and the relevant financial practice consume the monetary basis their decisions require.

### MA.4:End

## MA.5 - Construct and Update an Operating Forecast

**Type:** Architectural

**Status:** Stable

### MA.5:0 - Use this when

Use this pattern when a coming workload, resource need or monetary consequence must be anticipated and a target or historical average cannot answer the question. Start with the quantity, dates and use the recipient has specified. Where the horizon is yours to choose, allow time for the action the forecast is intended to inform.

The pattern governs a conditional operating forecast. It returns the relevant demand, resource and monetary outlook, the assumptions that can change it and the conditions for updating it.

Use an adequate current forecast directly. Seek greater detail when the requested outlook or a decision that relies on it needs that detail.

### MA.5:1 - Problem frame

An operation needs to anticipate demand, material use, capacity and payment timing. Some inputs can be estimated from current orders; others depend on uncertain demand or intended actions. A future resource threshold can matter even when the central workload estimate fits current capacity.

A forecast expresses what is expected under stated conditions. A target expresses an ambition; an authorized resource amount expresses a decision. Their relationship is useful, but one cannot be substituted for another.

### MA.5:2 - Problem

A forecast built by extending last period's totals can conceal a changed mix, resource threshold or collection delay. A forecast negotiated as a target can conceal expected difficulty.

An elaborate model can still be unhelpful if its horizon is too short to act or its assumptions cannot be revised. Forecast the requested quantities under the relevant conditions, including uncertainty that could change their interpretation.

### MA.5:3 - Forces

The user needs a timely answer even when the future is uncertain. A single number is convenient, while a range or scenario can better preserve the condition that matters.

Actions taken in response to a forecast can change the outcome. Later evaluation must therefore retain the original conditions and the response rather than treating every numerical miss as the same forecasting failure.

### MA.5:4 - Solution

#### MA.5:4.1 - Choose the receiving use and horizon

Keep the forecast quantity, information cutoff, horizon and delivery date set by the recipient. For example, an update of the month-end outlook using orders known by Friday keeps that cutoff and month end. Where a choice is delegated, select dates that give the intended recipient time to prepare or act. Supplying the forecast on its agreed basis can complete the commission.

Recover the adequate existing account and forecast. Determine whether the missing answer concerns demand, resource conversion, money, timing or uncertainty. Request the detail needed to support that answer or its intended use.

#### MA.5:4.2 - Construct compatible demand inputs

Fix the output being forecast, the population, period and information cutoff. Orders requested for next month can exceed the quantity delivered and accepted in that month. For delivered units, include the due backlog, work that can be completed in time and the applicable acceptance conditions. Distinguish units, customers and transactions before combining them. MA.8 supplies the time and population account when several customer cohorts or product phases contribute.

Separate work already included from work still to be estimated. For requested deliveries, begin with booked work due in the period that is expected to remain due. Add further requests for that period from the remaining population. If the supplied forecast already covers all requests, adding the booked quantity counts it twice. To forecast completed deliveries, follow both contributions through the feasible service arrangement for the same period.

Construct the missing component from evidence suited to it. Comparable history can supply a simple benchmark, such as the average further orders received after the same cutoff when demand conditions are stable. Compare like populations and horizons; a seasonal series needs a relevant seasonal comparison, and a changed offer or sales channel can defeat an old average. Judgment can incorporate information absent from that history, but name the changed condition and how it affects the quantity. A specialist forecast can be used directly when its population, cutoff, horizon and assumptions fit.

Begin with the simplest supported forecast that answers the receiving question. Compare added complexity against that benchmark on observations not used to fit or choose the model when predictive accuracy is the claimed gain. Obtain a forecasting method or specialist contribution where estimation requires it. A few teaching observations, an attractive fit or three labeled scenarios do not establish predictive calibration.

Keep observed facts, commitments, estimates and proposed actions distinguishable. State whether a precise statistical claim reports a mean, quantile or another defined quantity. A central planning scenario is not automatically an expected value. Where the evidence supports only a conditional scenario, preserve that qualification instead of presenting the scenario as an evidenced expectation.

#### MA.5:4.3 - Carry the outlook through work and monetary accounts

For a question about resource demand or a payment that depends on it, use the relevant output and mix to obtain attempts, setups, processing and resource demand through MA.1. Compare demand with the usable capacity and actual supply options in MA.2. Use the same booking decision wherever the buyer cannot distinguish situations when booking is due. Apply the agreed charges, including any payment due for unused capacity. Different products can require different resource quantities even when their total unit count is unchanged.

For a monetary outlook that depends on balances and settlement, use MA.4's opening balances and event movements. A forecast confined to workload or its capacity threshold can be returned from the quantities already established. Date purchases, production, delivery, recognition and settlement. Carry eligible unused materials into inventory under the valuation rules and derive closing balances including receivables and payables. Collection of an opening receivable creates a receipt without another sale. Production held for later delivery can require payment before the corresponding revenue. Carry each closing balance into the next period as its opening balance. Preserve any necessary MA.3 assignment for the receiving report without turning that assignment into a new payment.

When a shortage changes the forecast, distinguish the pressure on capacity, an action management could take and the action it can be expected to take. An approved response can settle the latter. With a decision still open, report the forecast at issue, or the outcomes conditional on the available responses. Implementing a supply change requires the corresponding authority.

#### MA.5:4.4 - Retain the uncertainty that changes action

Use a range, scenarios or a supported probabilistic model according to the question and available evidence. Preserve dependencies that change feasibility or payments. For an expected block payment, weight the amounts by the probabilities of joint demand, supply and purchase conditions.

Inspect the conditions that can change feasibility, a payment block or the useful response. A forecast need not specify every contingency to reveal a decisive capacity threshold. If a material input cannot be estimated adequately, state the conditional conclusion or identify the question the missing input leaves open.

Represent uncertainty in forecast revenue and receipts at the detail needed for their use. State which conclusions the available evidence supports.

#### MA.5:4.5 - Return the forecast and usable response conditions

Supply the quantities, timing and assumptions in a form the recipient can use. If a decision is at issue, identify the relevant condition, such as workload beyond usable capacity or a payment before available funding.

The forecast does not authorize that response. When a response is commissioned, use the responsible operating or financial decision method. When payment feasibility is the question, connect the selected flows to the payer’s resources at the relevant dates, including other obligations and only transfers that can reach it in time.

#### MA.5:4.6 - Update from changed conditions and learn from outcomes

Revise the affected assumptions when new evidence or an actual decision changes them. Preserve the earlier forecast at the level needed to explain the change or learn from it; do not overwrite its premises and then claim it predicted the result.

When comparing with actual outcomes, distinguish changed external conditions, estimation error, bias and actions taken in response. Action taken in response to a forecast can prevent the adverse outcome it describes and explain a numerical difference. This does not by itself prove the forecasting model was accurate. Choose a comparison that can test the forecast claim under its stated conditions.

Meet the agreed reporting dates. When the timing of later updates is open, use the pace of change and the lead time for the receiving action. A rolling window can help; refreshing unchanged detail on a calendar alone can consume effort without improving the result.

A target gap can initiate design work through MA.10. Preserve the outlook under the existing arrangement while constructing the proposed alternative's outlook from its changed offer, work and provision. The target is not a demand observation. If a design change affects both price and service behavior, revise both dependencies rather than changing only a cost assumption. MA.9 supplies a missing arrangement for participants to use and challenge the resulting expectations before commitments are made.

### MA.5:5 - Archetypal Grounding

#### MA.5:5.1 - Obtain the missing demand input

At the information cutoff, sixty booked units are due next month and are expected to remain due. In three comparable earlier months, customers requested another 35, 40 and 45 units for delivery in the respective month after the same cutoff. These requests came in addition to each month’s booked work. The historical units were delivered. Here the first question concerns the volume customers will request for next month.

Assume unchanged demand conditions and no relevant trend or seasonality for this example. Use the mean of the three earlier residuals, (35 + 40 + 45) / 3 = **40**, as the estimate for requests still to come. Added to the sixty booked units, it gives a **benchmark forecast of 100 units requested for delivery** next month. A forecast already covering all such requests includes the sixty. Three observations supply the mean but leave calibration open.

The account also considers two separate conditions. A channel interruption would remove twenty of the forty residual units, while a proposed campaign could bring twenty additional units beyond the benchmark. Neither changes the sixty booked units under the supplied premises. The interruption branch gives **80 units requested** and the campaign branch **120**. The campaign effect is additional to the normal residual population. These are alternative planning scenarios, not probabilities or effects to add simultaneously. In practice, obtain the channel and campaign evidence that makes their effects plausible. If the stable-demand premise fails and no replacement estimate is supported, retain conditional scenarios or obtain a better forecast.

A reader with adequate scenarios of requested deliveries can use them directly to calculate the resources needed to fulfil them. The next comparison shows how much can be delivered and accepted under each supply arrangement.

#### MA.5:5.2 - Convert and revise the supplied scenarios

For demands of 80, 100 and 120 units, the service calculates how much time it would take to fulfil every request. The scenarios carry no probability weights. One setup takes ten hours and each unit requires 0.25 qualified staff-hours. The base arrangement provides 38 usable hours for 120 currency units. A further five-hour block can be obtained for 80. In the following comparison the resources booked for the period are paid on day 1. Assume the hours fit the service windows, materials can be obtained in time and customers accept each conforming unit delivered by the cutoff.

| Workload scenario | Required staff-hours | Relevant supply condition |
| --- | ---: | --- |
| 80 units | 10 + 80 × 0.25 = **30** | Fits the supplied 38 hours. |
| 100 units | 10 + 100 × 0.25 = **35** | Fits the supplied 38 hours. |
| 120 units | 10 + 120 × 0.25 = **40** | The base hours can cover at most 112 units. Obtaining the five-hour block allows all 120 to be served on the stated terms. |

Materials cost 3 for each unit produced. The service recognizes sales of 10 per unit on customer acceptance. Suppose it knows the delivery quantity on day 1, buys just enough material then and collects on day 30. With requests for 100 units and all 100 accepted, sales and receipts are 1,000. Material and resource payments on day 1 are 300 and 120. If collection moves to next month, the same 1,000 of sales becomes a closing receivable. MA.4 carries it forward to collection. A funding decision uses the payer’s whole dated cash position.

At 120 requests, the base arrangement can deliver **112 units**, since (38 − 10) / 0.25 = 112. If the service uses all those hours and the 112 units are accepted, the stated purchasing and settlement terms give 336 for materials, 120 for base provision and 1,120 in sales and receipts. With the additional block obtained and all 120 units accepted, materials cost 360, resource payments total 200 and accepted sales bring 1,200 on day 30. Buying materials for all 120 while delivering 112 would still cost 360 for materials.

If twenty of the 100 units instead require 0.50 hour while eighty still require 0.25, demand becomes 10 + 20 × 0.50 + 80 × 0.25 = **40 hours**. Unchanged total volume therefore crosses the same supply threshold. To forecast the block payment, also establish who decides and when. If a block must be reserved in advance to guarantee service, it costs 80 even when demand is low. When the still-available block is bought after the signal, expected payment is 80 times the probability of purchase. If the rule requires buying one block whenever the qualifying demand crosses the threshold and in no other case, use the probability of that threshold event. These unweighted scenarios leave that probability open.

If demand in the central scenario changes to 96 units and all 96 are made and accepted under the same terms, resource demand becomes **34 hours**, materials **288** and sales **960**. The existing supply payment remains 120. Updating every amount by four percent would wrongly reduce that unchanged payment.

If the team instead obtains extra capacity in response to the high scenario, the revised forecast includes that decision under the terms on which the capacity was obtained. Later outcomes are compared with the conditions of each forecast.

### MA.5:6 - Bias-Annotation

People may conceal an adverse outlook when reporting it threatens a target or future resources. Separate the meanings through MA.6 and inspect the incentives through MA.9 when needed.

A modeler can also mistake abundant historical data for stable future behavior. Changed product mix or supply terms can invalidate a precise extrapolation.

### MA.5:7 - Conformance Checklist

Does the forecast answer for the requested quantity, cutoff and horizon? If it informs a decision, will it reach the recipient in time? Check that the demand inputs refer to the right population without duplication, that the relevant resource or cash consequences follow under the assumed decisions, and that any uncertainty which could change the conclusion is visible. Identify what new evidence would warrant an update.

For a forecast, distinguish the outcome calculated under stated demand from evidence of calibration, actual performance or the effect of a response.

### MA.5:8 - Common Anti-Patterns and How to Avoid Them

**Adding orders to a total-demand forecast.** Establish which population the forecast already includes before adding a residual.

**Scaling every cost with volume.** Preserve the supply thresholds and unchanged payments.

**Treating an adverse forecast as a failed promise.** Recover the outlook that was requested, its assumptions and any action taken in response.

**Improving the forecast by rewriting its history.** Retain the earlier premises needed for a valid comparison.

### MA.5:9 - Consequences

The user can prepare for a consequential range and revise the account when evidence changes. The forecast can expose a capacity or funding question early enough for action.

More uncertainty may remain visible than in a negotiated single number. The work also needs maintained assumptions; their detail should be justified by the receiving use.

### MA.5:10 - Architectural Rationale

The receiving question sets the forecast’s horizon. When the recipient must act on it, lead time also matters. Resource and monetary dependencies preserve consequences that total extrapolation can hide.

A stable simple forecast can be adequate for a stable use. Scenarios are useful when different plausible conditions require different responses. A more detailed predictive model is justified by the additional decision-relevant distinction and evidence it can supply.

### MA.5:11 - SoTA-Echoing

The selected line uses Bogsnes's *Implementing Beyond Budgeting*, second edition (2016), printed pp.159–166: forecasts describe expected consequences, should be timely and actionable, and can use scenarios where a point number conceals uncertainty. The current [Beyond Budgeting principles][BB] retain a lean forecasting process distinct from targets and resource allocation.

This changes §§4.1–4.6 by tying horizon and detail to use and preserving responses when learning from outcomes. The pattern qualifies the source's strong external-versus-internal accuracy distinction: intervention changes what comparison is warranted; it does not prohibit evaluating a specified conditional forecast.

Hyndman and Athanasopoulos, *Forecasting: Principles and Practice*, third edition, develops the complementary construction: [chapter 6](https://otexts.com/fpp3/judgmental.html) relates judgment to available data and information, [§6.5](https://otexts.com/fpp3/scenarios.html) builds scenarios from drivers and their interactions, and [§5.8](https://otexts.com/fpp3/accuracy.html) separates fitting from accuracy on held-out observations. §§4.2–4.4 apply these distinctions to the accounting population and its resource consequences. The purpose separation in Beyond Budgeting does not itself supply a demand predictor.

Derive the supply threshold from usable hours, setup and work per unit at the forecast mix. Which demand conditions cross it? When must an extra block be paid for? Reopen the affected construction when the response horizon, demand basis, dependencies or relevant uncertainty changes.

### MA.5:12 - Relations

MA.1–MA.4 supply resource and account construction. MA.6 separates forecast, target and resource decisions; MA.7 explains differences; MA.8 supplies cohort or product assumptions. Those responsible for operating and financial decisions can use the forecast in their respective work.

### MA.5:End

## MA.6 - Separate Forecasts, Targets and Resource Requests

**Type:** Architectural

**Status:** Stable

### MA.6:0 - Use this when

Use this pattern when one number is expected to predict demand, express ambition and secure resources at the same time. Negotiation can then make the expected outlook hard to see.

The pattern governs the connected meanings and uses of forecasts, targets and requested or authorized resources. It returns distinguishable accounts and the gap or decision they expose.

Keep an adequate existing separation.

### MA.6:1 - Problem frame

A team may expect demand of 100, aspire to serve 120 and seek resources adequate for 130 under a higher-demand scenario. Its approved provision may support only 110. Each number can be legitimate under its own assumptions.

Their differences help participants decide whether to change an action, ambition or resource arrangement. Requiring the values to agree before showing them can erase that useful information.

### MA.6:2 - Problem

When a forecast is also a bargaining position, its author has reasons to bias it. A ceiling can then be mistaken for an expectation, or an ambitious target for a feasible operating plan.

The task is to distinguish the meanings and keep their consequential relationships visible.

### MA.6:3 - Forces

Management needs coordination and legitimate resource control. Forecasters need to report an unwelcome expectation without automatically changing a target or losing needed options.

These accounts can use different horizons and revision rules. Their comparison requires an adequate common basis where the difference matters.

### MA.6:4 - Solution

#### MA.6:4.1 - Recover each number's actual use

Ask what the number is meant to do: describe an expectation, set an ambition, request resources or record an authorization. Identify the relevant participant, period, quantity and assumptions.

Read each number according to how it is used. A document called “forecast” can contain a negotiated spending envelope; a budget can legitimately contain several distinct accounts.

#### MA.6:4.2 - Give the meanings their own revision and decision rules

Construct the forecast from adequate evidence and assumptions through MA.5. Use [OPS.21](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons) when the responsible management practice needs to construct the operating aim, target or comparison; reuse a sufficient supplied basis. Use the resource decision already in force. If the commission requires a new decision, take it to those authorized to make it, with [OPS.13](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops13---align-commitments-resources-and-service-outcomes) for supported service commitments and [OPS.19](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops19---reconcile-simultaneous-operating-work-across-cases-and-scales) when contributions compete for shared provision. State how each result is revised and who can make the relevant decision.

Separate a request from a granted resource amount and from actual usable provision. A forecast revision does not itself authorize spending.

The distinction can be made in one small table.

#### MA.6:4.3 - Explain the consequential gaps

Put comparable quantities on an adequate common basis. Use MA.1–MA.2 when a workload target must be translated into resource capability and payments.

Ask which difference the recipient needs. A comparison of expected demand with usable provision can end with their difference in the requested units.

To forecast unserved requests, establish which requests fall due in each relevant situation and how many will be fulfilled in their windows under the specified or reasonably expected operating response. Subtract that number from the requests due. Physical capacity places an upper bound on service and a lower bound on the number left. If the response remains open, return conditional counts or justified bounds. For an expected count, weight the shortfalls by the supported probabilities of the joint demand, supply and response conditions.

Keep the expectation on its evidential basis. If a change of action or provision is being considered, forecast what follows under that change and leave the current forecast available. When the required result has no supported activity arrangement, MA.10 develops alternatives across the offer, work and provision. An economic allowance can direct that search; it does not create attainable cost reductions or usable capacity.

#### MA.6:4.4 - Return the connected accounts and required decision

Return the comparison or forecast the recipient commissioned. If the difference calls for a choice within that commission, show the available actions and who can choose. If an existing arrangement supplies the response, use its actual terms. Preserve the original assumptions when a subsequent choice changes the outlook.

When the use of these accounts remains in question, observe whether participants can report an unwelcome expectation and whether decisions about resources take that expectation into account. MA.9 constructs a missing information-use arrangement and examines persistent behavioral effects; the responsible organizational practice supplies a wider change in management arrangements.

### MA.6:5 - Archetypal Grounding

For one period and a supplied service mix, the team expects demand of **100 units** and has an ambition to serve **120**. Its resource request would provide capability for **130**, to meet a possible demand surge to that level within the same period and service mix. The authorized resource arrangement supports **110**, under supplied scheduling and conversion assumptions.

| Account | Meaning | Question exposed |
| --- | --- | --- |
| 100 expected | The present demand outlook. | What action or new evidence could change it? |
| 120 targeted | The intended ambition. | Is the action plan adequate, or should the ambition be reconsidered? |
| Resources for 130 requested | Provision sought for the stated scenario. | Is that protection worth its cost under the applicable decision criteria? |
| Resources for 110 authorized | The current authorized arrangement. | What can this provision support on its terms? |

The granted 110 does not make demand 110. It also does not establish that the ambition of 120 is feasible. A request to explain the figures can end here. A request to change provision goes to the participant authorized to decide, with the 100-unit forecast still available.

Suppose changed market activity raises mean demand to 115. It exceeds the authorized capability of 110 by five units, on the same period and service basis. The target remains 120.

For a forecast of unserved requests, suppose each request requires one unit and the service will fulfil every request up to 110 by the deadline, with no other provision. If demand is certainly 115, five go unserved. If 100 and 130 requests are equally likely, the corresponding counts are zero and twenty, giving an expected ten unserved. Both outlooks have mean demand of 115. The difference between that mean and 110 answers the level comparison in either case.

The response can matter even with fixed demand and enough capacity. Suppose all 100 requests could be served on time. Under the operating rule the team will serve 100 by the deadline in one condition and 90 in another. If the conditions are equally likely, the unserved counts of zero and ten give an expectation of five. If all 100 are served in both conditions, the expectation is zero.

### MA.6:6 - Bias-Annotation

A reformer may assume that removing a budget label removes the incentive to bias numbers. Observe the actual uses and consequences; old bargaining behavior can persist in a newly named forecast.

A controller may interpret separation as loss of control. Distinguishing an expectation from authorization makes the existing control more explicit.

### MA.6:7 - Conformance Checklist

Check each number’s use, period, unit and assumptions. Does the comparison answer the stated question? For expected unserved work, check the demand due, the service expected under the operating response, and how the resulting shortfalls were weighted. If only maximum attainable service is known, state the bound it supports. For a resource change, establish the applicable revision rule and decision authority.

Different labels alone do not establish the separation in practice. Actual use and incentives can combine the meanings.

### MA.6:8 - Common Anti-Patterns and How to Avoid Them

**Making the forecast equal the approved ceiling.** Keep the expectation visible. Bring a proposed change in provision to the appropriate decision holder when such a change is sought.

**Replacing one confused number with disconnected accounts.** Retain the comparison the recipient needs and identify what it supports.

**Treating separation as a spending grant.** Obtain the authorization and usable provision the action requires.

### MA.6:9 - Consequences

The user can see an adverse expectation, ambitious target and resource constraint together. This can improve the next decision without forcing all quantities to agree.

The change can expose previously hidden conflicts and depends on consistent use of the numbers. A wider management change may be needed if incentives continue to penalize accurate reporting.

### MA.6:10 - Architectural Rationale

The meanings are separated because expectation, aspiration and authorization have different truth and decision conditions. A comparison can settle a question about the outlook or expose a management or resource choice.

A conventional budget remains usable when it preserves those distinctions for the required work. A broader Beyond Budgeting arrangement can be appropriate when its organizational and management changes address the actual problem.

### MA.6:11 - SoTA-Echoing

The selected line adopts the purpose separation explained by Bogsnes (2016), printed pp.139–142, and retained in the Beyond Budgeting principles. It changes §§4.1–4.3 by allowing different numbers with connected uses and decision rules.

Compare the ambition with expected demand and usable provision. Who can revise the target, change the operating response or grant the request? Reopen the arrangement when use merges the meanings or a changed organisational context requires a wider method.

### MA.6:12 - Relations

MA.5 constructs the expectation. MA.1–MA.2 translate workload into adequate resource quantities. MA.9 examines behavioral effects. [OPS.21](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons) constructs operating aims and comparisons; [OPS.22](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops22---interpret-operating-performance-and-decide-the-response) interprets later performance. OPS.13 and OPS.19 establish supported promises and compatible provision with the actual holders of the decisions. Organization Change Engineering supplies a needed change in authority or consequences and its realization.

### MA.6:End

## MA.7 - Explain a Cost or Margin Difference

**Type:** Architectural

**Status:** Stable

### MA.7:0 - Use this when

Use this pattern when a cost, margin or other account differs from a comparison value and the explanation could change a response. Begin with the difference between those values before attributing it to performance.

The pattern governs an explanation of an accounting difference. It returns a comparable basis, an adequate decomposition and supported or unresolved explanations of the causes that matter.

Use an adequate existing explanation directly. A small immaterial difference need not trigger a wider investigation unless another obligation requires it.

### MA.7:1 - Problem frame

A period's material cost can rise because more units were produced, the mix changed, more material was consumed per accepted unit or the price changed. A margin can also change because of recognition, shared assignment or capacity use.

An arithmetic decomposition helps locate the difference. It does not by itself establish why the quantities changed or which participant could have acted differently.

### MA.7:2 - Problem

Calling every adverse difference “inefficiency” can direct action at the wrong cause. Comparing unlike periods or definitions can create a variance that has no performance meaning.

A decomposition with many small terms can also hide the consequential explanation. The task is to recover the comparison and investigate the causes that can change the response.

### MA.7:3 - Forces

Management wants an early explanation. A provisional decomposition can be useful before causal evidence is complete, provided its status remains clear.

Several factors can interact, so the amount assigned to each arithmetic component can depend on the decomposition convention. A convenient order is usable for explanation when that convention is visible.

### MA.7:4 - Solution

#### MA.7:4.1 - Restore a comparable account

Identify the two values, their subjects, periods, units and purposes. Recover the definitions, recognition, valuation and allocation rules that produced them. Use MA.4 for a view difference and MA.3 for a changed assignment.

Separate a genuine work or price change from a changed measurement or account boundary. Keep an unresolved comparison problem visible before interpreting a variance as performance.

#### MA.7:4.2 - Construct the intermediate accounts

Choose the relationship producing both totals. For materials use output, resource requirement and price by product. For margin use recognised revenue less included costs on the same basis (MA.1, MA.3–MA.4). From plan to actual, [change one factor at a time](https://fpf.tools/C.16.IR:4.4) in a stated order and take adjacent differences.

**Which intermediate accounts can we reconstruct?** For product mix, start from planned quantities, requirements and prices.

1. **Volume.** Apply planned proportions to actual total output. Keep planned requirements and prices. Use a common activity unit or separate incompatible products.
2. **Mix.** Substitute actual output by product. Before merging product lines, [could a different mix at this volume change a subtotal you need?](https://fpf.tools/Library.Reference:1.1.9) Equal planned cost per unit permits pooling for that linear cost subtotal. A particular material can still require separate quantities. Check the batch boundaries across the possible mixes even when shifting one order makes no difference. Retain the quantities needed to price the batches.
3. **Usage.** Insert actual consumption at planned prices. Compare it with requirements for the actual mix.
4. **Price.** Insert actual prices. Reconcile to actual cost and explain any residual, including changes of recognition or measurement.

Recalculate paid blocks, reserves and commitments at each step. A change of mix alone can cross a threshold even at fixed volume and equal planned unit costs. Keep unsupported separations open or combine stages. Replace a component by its detail only where needed, counting each amount once. Keep the original forecast. An account adjusted for actual volume and a later forecast answer separate questions.

#### MA.7:4.3 - Test the explanation behind the arithmetic

Ask what changed each consequential component. Compare operating evidence, terms and relevant conditions. Higher material use per accepted unit might follow a harder product mix, failed attempts, a measurement change or a process defect.

Distinguish association and assigned arithmetic effect from a supported causal explanation. Investigate the rival explanations that would lead to different actions. If adequate evidence is unavailable, return the bounded uncertainty and the next observation or specialist result that could resolve it.

#### MA.7:4.4 - Return the explanation and appropriate response question

Supply the total difference, its adequate decomposition and the supported causes or remaining uncertainty. Keep controllability and responsibility claims at the scope their evidence warrants.

Use the relevant operating, commercial or financial method for the response. MA.5 updates a future outlook when the changed condition is expected to persist; MA.9 examines incentives that may be influencing the account or behavior. If a supported explanation invalidates the economic basis of the current activity design, return the changed relationship to MA.10. A different accounting convention can instead require reconciliation while leaving that design intact.

### MA.7:5 - Archetypal Grounding

#### MA.7:5.1 - Locate the aggregate difference

A constructed material-consumption account planned 100 accepted units, two material units per accepted unit and a price of 3 per material unit. Planned cost was **100 × 2 × 3 = 600**.

The actual comparable account has 120 accepted units, 2.5 material units per accepted unit and a price of 4. Actual cost is **120 × 2.5 × 4 = 1,200**, a difference of **600**.

Using the stated order volume, usage, then price:

| Component | Calculation | Amount |
| --- | --- | ---: |
| Volume at planned usage and price | (120 − 100) × 2 × 3 | **120** |
| Usage at actual volume and planned price | 120 × (2.5 − 2) × 3 | **180** |
| Price at actual volume and usage | 120 × 2.5 × (4 − 3) | **300** |
| Total difference | 120 + 180 + 300 | **600** |

The decomposition is complete arithmetically. It does not establish that the extra 0.5 material units were waste. If the actual workload included a different product mix legitimately requiring more material, the comparison needs that distinction. If the mix is unchanged and adequate records identify failed attempts, the process question becomes more specific. A changed measuring convention would instead require repairing the account.

Another valid decomposition order can assign interaction amounts differently. Keep the chosen convention visible. A component’s size can depend on that convention and, by itself, cannot establish what caused the difference or who was responsible for it.

#### MA.7:5.2 - Reconstruct the comparison when product mix changes

Suppose the original 100 units comprised fifty A requiring one material unit each and fifty B requiring three. Their reference requirement was 50 × 1 + 50 × 3 = **200** materials. Actual output is thirty A and ninety B. Under unchanged requirements within each product, those outputs require 30 × 1 + 90 × 3 = **300** materials.

The planned and actual totals are still 600 and 1,200, but the intermediate accounts now expose a different explanation:

| Account | Material quantity | Price | Cost | Difference from preceding account |
| --- | ---: | ---: | ---: | ---: |
| Planned 50 A and 50 B | 200 | 3 | **600** | — |
| Actual volume 120 at original 50:50 mix: 60 A and 60 B | 240 | 3 | **720** | **120 volume** |
| Actual mix: 30 A and 90 B, at reference requirements | 300 | 3 | **900** | **180 mix** |
| Actual material consumption | 300 | 3 | **900** | **0 net usage variance across A and B** |
| Actual price | 300 | 4 | **1,200** | **300 price** |

Thus 120 + 180 + 0 + 300 = **600**. At reference requirements the change in output mix accounts for the entire 180 aggregate usage component in the earlier calculation. The measured total of 300 equals the reference total for the actual mix. An overrun on A could still offset a saving on B. To judge usage by product, obtain a product-level observation or other grounds for the attribution.

Now change actual consumption to **324** materials on that same actual mix. At the reference price, consumption costs 972, so usage contributes 972 − 900 = **72**. Actual price gives 1,296 and a price component of **324**. The total difference is 1,296 − 600 = **696**, reconciled as 120 volume + 180 mix + 72 usage + 324 price. Investigate the additional twenty-four materials through the operating records and competing explanations; their arithmetic cost does not establish a defect or assign responsibility.

If evidence supports a persistent move toward product B, MA.5 can update the future composition and its resource consequences. The earlier forecast remains available for learning. A different decomposition order can move interaction amounts between components, while the total and the need for causal evidence remain.

### MA.7:6 - Bias-Annotation

A manager can prefer an explanation outside their control; an evaluator can prefer one inside it. Test the explanations against the conditions and evidence in the case.

### MA.7:7 - Conformance Checklist

Check the subjects, periods and account rules used for the comparison. Do the consequential components reconcile to the total? Is the decomposition convention clear where it matters? Look for evidence beyond the arithmetic for each causal claim, and identify the next question when an explanation remains open.

A zero residual means the components account for the whole numerical difference under the model. What caused the difference can still be unknown.

### MA.7:8 - Common Anti-Patterns and How to Avoid Them

**Calling a usage variance waste before checking mix.** Recover the actual resource requirement and alternative explanations.

**Counting a variance and its subdivisions together.** Replace the parent component when the more detailed explanation is used.

**Assigning responsibility from the decomposition order.** Distinguish the arithmetic convention from evidence about cause and control.

**Balancing an unexplained residual into “efficiency”.** Keep the residual visible and investigate the missing relation.

### MA.7:9 - Consequences

The user can respond to a difference with a more specific question and can avoid mistaking account changes for operating performance. A provisional explanation can support useful inquiry.

The result may stop short of a causal conclusion. Its next evidence demand should be proportionate to the decision the explanation can change.

### MA.7:10 - Architectural Rationale

Comparison, decomposition and explanation are separated because each can fail independently. An account can be comparable yet poorly decomposed, or perfectly decomposed yet causally misunderstood.

A routine variance report is sufficient when its definitions and explanations remain adequate. A deeper resource model or inquiry is justified when a plausible alternative would change the response.

### MA.7:11 - SoTA-Echoing

The selected line combines resource-based accounting with explicit numerical decomposition and causal inquiry. Caspari and Caspari's opening fixture case supplies a historical reason to question local performance readings: a changed activity time can have a different consequence at the system constraint. MA.1 supplies the quantitative model. Use the inquiry method to identify records or observations that could distinguish rival explanations.

ACCA's [flexible-budget treatment](https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/budgeting1.html) develops the reference account at actual activity while retaining fixed and stepped behavior. Its [materials mix and yield treatment](https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/mat-yield.html) develops intermediate accounts and the relation of a variance to its subdivisions. That treatment concerns the mix of input materials; §5.2 applies the accounting construction to the mix of output products. The objects and reference requirements must remain explicit.

§§4.1–4.3 separate comparable values, the construction of arithmetic components and supported explanations. The intermediate accounts identify the mix contribution to the aggregate difference. A zero net residual leaves possible offsetting changes within the individual products. Their construction warrants the numerical division, while a cause or responsibility judgement requires further evidence. Reopen the explanation when changed mix, definitions or operating evidence defeats its comparison or cause.

### MA.7:12 - Relations

MA.1–MA.4 supply model and account meanings. MA.5 consumes supported changed assumptions; MA.9 examines behavioral explanations. An established resource or demand change can also invalidate an activity design: MA.10 then reconstructs an economically supportable alternative. The arithmetic difference alone does not establish that such a redesign is needed. OPS.15 supplies event and observation definitions, and those responsible for the operating or financial decision use the relevant method to choose a response. C.11.DUA supports a disputed further-inquiry choice.

### MA.7:End

## MA.8 - Account for Customer and Product Economics Over Time

**Type:** Architectural

**Status:** Stable

### MA.8:0 - Use this when

Use this pattern when a current unit margin hides acquisition, later service, retention, returns or other consequential flows. Begin with the customer cohort or product use and the decision the account must support.

The pattern governs a time-related customer or product account. It returns observed and conditional resource and monetary flows over a stated horizon, with the assumptions needed to interpret acquisition, continuation and scale.

Use an adequate existing account directly. A lifetime valuation or financing decision uses the additional method required by the relevant financial practice.

### MA.8:1 - Problem frame

A service can earn a positive margin from an active customer this month while still failing to recover acquisition spending. Future service demand, retention and collection determine a different part of the account. An established customer's continuation also raises a different question from acquiring a new customer.

Products have their own time structure. Development, production, warranty, support and withdrawal can occur in different periods. A subscription-retention formula does not describe every product's later obligations.

### MA.8:2 - Problem

A single current margin or acquisition ratio compresses the period, population and resource behavior. Extending it across a lifetime can conceal churn, heterogeneous cohorts or an additional supply block.

Counting every historical cost again in a continuation choice produces the opposite error. The task is to preserve the whole account needed for understanding while supplying the future changes relevant to the actual choice.

### MA.8:3 - Forces

The account needs a useful horizon even when long-term behavior is uncertain. Early cohorts provide evidence, but their acquisition conditions and service mix may differ from later expansion.

A detailed lifetime model can look more authoritative than a modest period account. Added precision is useful only when its assumptions and evidence support the receiving conclusion.

### MA.8:4 - Solution

#### MA.8:4.1 - Define the unit, population and decision time

State whether the account concerns a customer, subscription, household, product, cohort or another justified unit. Define membership, the observation date and the horizon. Preserve differences in acquisition channel, tenure or use when they can change the answer.

Distinguish a prospective new customer from an existing one. Recover historical acquisition spending when explaining lifetime returns or a remaining obligation. For a continuation choice, identify the future receipts, payments or opportunities that choice can still change.

#### MA.8:4.2 - Construct the dated product or service account

Recover receipts, refunds, acquisition, service, support and other consequential flows with their timing and account meaning. Use MA.1–MA.4 for missing resource, capacity, shared-cost or reconciliation results.

For a product, trace the work from development and preparation through production, sale, service and withdrawal. Start from the operating plan and the events that create obligations: a sale may create a later warranty requirement, and stopping sales may leave support or closure work to perform. For each relevant event, obtain the resource quantity and the date it is needed. MA.1–MA.2 relate those demands to actual capacity and supply arrangements. Use FDM when the obligation or the event that can change it is unresolved.

Distinguish a commitment about future work from resource consumption, accounting recognition and payment. An early design choice can constrain later costs before those costs are incurred. A later service obligation can survive the sales period or sales cessation. Apply MA.4's account rules to obtain the reporting result, and its settlement movements to obtain the cash dates; neither result can be read from the physical sequence alone.

Keep each underlying event once in the whole account. A common resource payment may serve several product phases or products. MA.3 can assign it for a stated reporting purpose, but those assignments do not create additional payments. Preserve historical observations separately from conditional future quantities and obtain an adequate supply or obligation assumption where a missing event would change the account.

State whether a reported margin includes allocated costs, resource consumption values or incremental flows. Reuse it only for the use those meanings support.

#### MA.8:4.3 - Put cohort activity on calendar time

For an observable subscription renewal, count the customers eligible for that renewal and those who renew. For the final observed rate, establish the eligible population and its outcomes over the agreed window. A threshold may be decided earlier. If 80 distinct members of a fixed cohort of 100 have irrevocably renewed, at least 75% have renewed even while the other twenty decisions are open. Preserve age, channel or other group distinctions where pooling would change the result.

To project a cohort under supplied or supported successive renewal rates, multiply each period's remaining population by the rate for its next renewal. For example, a 100-customer cohort at 80% and then 70% gives 80 and then 56 under the stated rates. When the rates are estimated renewal probabilities for the corresponding survivors, these are expected counts. When they specify realized fractions in one scenario, the resulting counts hold in that scenario. An existing cohort begins with its current active population and tenure. Applying a new-customer lifetime formula to it would repeat time that has already passed.

Map each cohort's age to calendar dates before combining accounts. A cohort's month 1 may be another cohort's month 4. Put their service demand into the same calendar window, add the demands for each shared resource and only then apply that resource's supply threshold through MA.1–MA.2. For an indivisible block, use joint demand and the information available when reserving it (MA.5:4.3–4.4). The same mean of one renewal among two customers can mean exactly one renews, or both renew together in half the periods and neither in the others. Only the latter can require a second place. Place acquisition, service payments and receipts at their actual dates, which need not coincide. This obtains a shared resource and cash account without charging the same supply payment once per cohort.

Use an appropriate supplied forecast through MA.5 when behavior needs estimation beyond this account construction. The operation above translates qualified rates into quantities; it does not establish those rates or turn non-purchase into an observed termination.

#### MA.8:4.4 - Establish the continuation and scale assumptions

Use a model appropriate to the customer relationship. A subscription can provide an observable renewal or termination event. A customer who makes no purchase this month may merely be between purchases; treat their future activity with an adequate model for that setting.

Inspect whether behavior changes with tenure, cohort, channel or proposed scale. A constant rate can be a supplied scenario assumption; an aggregate historical rate does not establish that it applies to every customer or future period.

Check how scale changes acquisition and resource supply. A larger audience may cost more to reach, while a new server, service team or warranty obligation can change the cost pattern.

#### MA.8:4.5 - Compare the whole account and the future change

Calculate the observed and conditional period results on the stated basis. Preserve the acquisition boundary, relevant survival or purchasing assumptions and timing. If a limited horizon is used, state what lies outside it; do not call a three-month total a complete lifetime value.

Test the plausible changes that could alter the decision: retention, service intensity, refunds, collection, acquisition cost or a supply threshold. A valuation use obtains the applicable discounting and risk treatment from the relevant financial method.

For a continuation or expansion choice, establish the future baseline without the proposed action, including obligations already created. Construct the alternative with its changed quantities, supply and obligations at the same dates. Subtract the baseline from the alternative to obtain the future difference. Historical development, acquisition or production can explain cumulative recovery without becoming an avoidable payment. An obligation common to both futures cancels from their difference but remains in each whole cash account.

Supply the qualified future differences to OPS.14 or the responsible financial practice. For liquidity, put unchanged obligations and other available receipts back into the dated account of the party that must pay. If funding comes from another participant, establish the conditions for that participant to provide it in time. Discounting, taxes, risk and financing require the applicable financial method.

If the whole product or customer account fails a required economic condition and a suitable alternative is not yet known, use MA.10 to construct one with the responsible design practices. This can change the offer, population, service model or provision rather than merely improve a cost number. Rebuild the affected time and obligation account here. If an adequate alternative is already supplied, this account construction and the receiving comparison can suffice.

### MA.8:5 - Archetypal Grounding

#### MA.8:5.1 - Keep acquisition and cohort continuation distinct

Suppose a business pays **2,000** at the outset to acquire a cohort of 100 subscribers at 20 each. The scenario assumes 80% renewal into each next month, and 10 of receipt less relevant service payments per active customer per month. Its three-month account is:

| Month | Active customers under the scenario | Period net service flow |
| --- | ---: | ---: |
| 1 | 100 | **1,000** |
| 2 | 80 | **800** |
| 3 | 64 | **640** |

The three-month service total is **2,440**, leaving **440 after acquisition spending** on this undiscounted basis. The scenario assumes no other changing flows in those three months.

Before month 2, the original acquisition payment is already spent. Count the original 2,000 once in the cumulative account. Compare continuation with stopping using the future flows that change and the applicable obligations.

Suppose a proposed new cohort costs 35 per customer to acquire, contributes only 6 per active customer per month and has a supplied 60% monthly renewal scenario. Its corresponding three-month service flow is **600 + 360 + 216 = 1,176** against **3,500** acquisition, leaving **−2,324** on the same limited basis. Copying the earlier cohort's ratio would conceal the changed expansion conditions.

#### MA.8:5.2 - Carry a product through sales and later obligations

A product can require a different model. Suppose an already sold product carries a supplied obligation to provide a service module in year 2 at an expected resource cost of 400. Include that later requirement even if current unit margin omits it. Stopping new sales does not by itself cancel the supplied obligation. Use [Financial Domain Modeling (FDM.1 and FDM.3)][FDM] to recover an unclear obligation or its required events, and FDM.4 to establish what an actual change did to it.

Extend that product into a complete constructed account. Development of 1,200 was paid before year 1. One hundred units sold in year 1 for 3,000, all received, with production payments of 1,600 in that year. The supplied service obligation requires payment of 400 in year 2 and closure requires 200 in year 3. Assume those amounts cover the relevant flows, with no other taxes, financing or resource payments in this teaching case.

| Phase and payment time | Receipts | Payments | Net flow |
| --- | ---: | ---: | ---: |
| Development before year 1 | 0 | 1,200 | **−1,200** |
| Production and sales in year 1 | 3,000 | 1,600 | **1,400** |
| Service in year 2 | 0 | 400 | **−400** |
| Closure in year 3 | 0 | 200 | **−200** |
| Whole account | **3,000** | **3,400** | **−400** |

The year-1 net cash flow of 1,400 therefore coexists with a whole undiscounted total of **−400**. This table is a payment account under the supplied premises. Applicable recognition rules can place expenses differently; MA.4 supplies the reporting comparison. Neither a margin nor the timing table alone determines the appropriate product decision.

Now stand at the end of year 1. The development and production payments, and the original sales receipts, are history. The existing 400 service and 200 closure remain payable under both futures. A feasible additional sixty-unit option would receive 1,800 later in year 2, pay 960 for production at the start of year 2 and create 240 of further service payments in year 3. Assume adequate supplied capacity and unchanged old obligations.

The additional option changes the future account by **1,800 − 960 − 240 = 600**. Without it, the remaining old obligations produce net future flow of −600; with it, total future flow over years 2–3 is zero. The favorable **difference** does not erase either obligation. Nor does it settle liquidity: production is paid before the new receipts, so the whole account by payment date is needed.

An alternative design requires another 300 before that production and reduces the new service payment from 240 to 120 in year 3. Against the original additional-sales option, it changes this limited undiscounted account by **−300 + (240 − 120) = −180**. Any further claim for quality, revenue or risk reduction needs its own supported consequence.

Changing the payment date returns to the timed account. Changing an obligation returns to FDM; changing the required work or capacity returns to MA.1–MA.2 and the operating decision. The historical account remains useful for understanding the product's full result while the current comparison uses what the choice can still change.

### MA.8:6 - Bias-Annotation

Successful early cohorts can bias an expansion forecast. Acquisition channel, customer mix and capacity may change as the service grows.

A short account can understate later value or cost. Extending the horizon without supported continuation assumptions can instead overstate what is known. State the horizon and what the account is meant to explain or help decide.

### MA.8:7 - Conformance Checklist

Check the unit, cohort, decision time, horizon and accounting basis. Align each cohort’s age to calendar periods. For a lifetime account, include acquisition and later obligations on their own dates. For a choice made today, recover the future flows and constraints that differ between the alternatives. A sufficient observed count or bound can settle a threshold. Check the grounds or limits of assumptions about continuation and scale, and distinguish historical spending from the future flows the choice can change.

A conditional account supports the stated scenario. Actual retention, causal marketing effects and financial valuation require their corresponding evidence and methods.

### MA.8:8 - Common Anti-Patterns and How to Avoid Them

**Calling a short-period total lifetime value.** State the horizon and retain any material omitted continuation.

**Using non-purchase as proof of departure.** Obtain an activity model appropriate to the relationship.

**Copying an early cohort's economics without checking the expansion conditions.** Examine changed acquisition, mix, retention and resource thresholds.

**Charging sunk acquisition or development again to the continuation choice.** Preserve the historical account and supply the actual future differences.

**Ending the product account when sales stop.** Carry surviving service and closure obligations into the future baseline.

### MA.8:9 - Consequences

The user can see why current margin, cumulative recovery and future continuation differ. The account supports a more specific growth, service or product question.

Longer horizons increase dependence on behavioral and resource assumptions. A qualified short account can be more useful than an apparently precise lifetime number with unsupported premises.

### MA.8:10 - Architectural Rationale

The method organizes flows around the population and time of the decision because acquisition and continuation do not concern identical future consequences. Resource modeling reveals when serving more customers changes capacity needs and payments.

A simple cohort table is adequate for a bounded scenario. A richer purchasing, retention or product-life model is justified when its distinctions can change the use and can be supported. Use the account as an input to valuation or financing when the decision calls for it.

### MA.8:11 - SoTA-Echoing

The method connects acquisition, customer and scale questions to explicit period flows. It uses the relevant resource and payment relationships and interprets ROI, ROMI and customer-value ratios under their stated definitions.

Fader and Hardie's [2014 CLV note][CLV] qualifies the lifetime label, customer-age boundary and contractual versus noncontractual setting. Their later [duration-dependence work with colleagues][RETENTION] extends a model based solely on customer heterogeneity, showing why changing aggregate retention does not directly identify changing individual behavior. These contributions require explicit population, tenure and continuation assumptions in §§4.1–4.4. The 2014 note, pp.2–4, supports the successive conditional-rate and existing-customer distinctions; the simple worked rates remain supplied scenarios.

ACCA's [life-cycle costing discussion](https://www.accaglobal.com/uk/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/target-lifestyle.html) connects early product choices with later production, warranty and closure costs and distinguishes commitment from incurrence. §§4.2 and 4.5 carry that connection into the whole dated account and the future alternative. The amount constrained by design depends on the product; no fixed percentage is presumed. A whole-life allocated cost per unit also does not establish the payment changed by another sale.

Compare cumulative net service flows with acquisition spending for that cohort and horizon. For a continuation decision compare the future flows that change, keeping existing obligations in the liquidity account. Reopen the affected account when the population, horizon, obligations, resource behavior or supported continuation model changes. For capital-project valuation, use [Value Capital Projects (FIN.6)][FIN6] in the Corporate Finance Principles Framework for the additional financial cash and valuation treatment.

### MA.8:12 - Relations

MA.1–MA.4 supply resource and account meanings, MA.5 the conditional outlook and MA.7 explanations of observed differences. [Financial Domain Modeling (FDM)][FDM] gives methods for establishing a position or obligation from its effective terms (FDM.1), modeling contractual events or conditional flows (FDM.3), and determining the effect of an event that occurred (FDM.4). If the proposed transaction still requires acceptance, establish whether and when the terms became binding. OPS.14 and the relevant financial practice consume the future consequences for their comparisons and valuations.

### MA.8:End

## MA.9 - Design and Examine the Use of Management Accounting Information

**Type:** Architectural

**Status:** Stable

### MA.9:0 - Use this when

Use this pattern when a new or changed decision arrangement needs accounting information its participants can use, when someone needs to know whether and how a measure influenced an action, or when the current use appears to encourage inventory building, cost transfer, concealed expectations or another harmful action.

The pattern governs the relation between information and the actions it is intended to support. It returns a workable arrangement, an explanation of the action and its causes, or grounds for a change or for keeping the arrangement. A proposed arrangement includes the consequences by which its actual use can be examined.

Use an adequate arrangement directly. The existence of a target or allocation alone does not establish harmful behavior.

### MA.9:1 - Problem frame

Participants act within measurement and decision arrangements. A lower reported unit cost can earn approval while consuming more cash and producing unwanted inventory. A forecast used to negotiate resources can encourage biased expectations.

Before any harmful effect is observed, participants may lack the information needed to coordinate a consequential choice. A monthly report can arrive after capacity has been promised; a shared cost can be attributed to a team that cannot change its provision. Designing the report alone leaves its connection to action unresolved.

The account can influence behavior alongside demand, operational constraints, authority and other incentives. A useful construction or repair establishes enough of that connection for participants to act and for its consequences to be examined.

### MA.9:2 - Problem

How can an account help participants make and coordinate decisions, and how can its actual effects be examined when the result is disappointing?

A metric improvement is often treated as the intended outcome. When the metric omits a consequence, locally rational action can make the wider result worse.

Blaming the account for every undesirable action is equally weak. Changing its formula without understanding its actual use can leave the behavior intact or remove useful information.

### MA.9:3 - Forces

Measures simplify work and make some effects easier to see. A more comprehensive measure may be harder to interpret and can create different incentives.

Construction and repair should address the actual decision arrangement at warranted effort. Information that arrives too late or costs more to interpret than the decision warrants can fail despite accurate measurement. Adding more targets can increase burden without correcting why participants acted as they did.

### MA.9:4 - Solution

For a new or substantially changed use, construct its relation to action in §4.0. For a suspected effect of an established arrangement, enter the unresolved explanation in §§4.1–4.3. Use the existing account and arrangement where they are adequate. A construction can expose a need for evidence, and an investigation can return to design.

#### MA.9:4.0 - Construct the information use with the decision arrangement

Begin with the choice or coordination that needs to become possible. Identify the participants who can act, the actions they can take, the consequences they need to understand, and when a decision can still change those consequences. Distinguish information for a participant’s own decision from information another participant uses to allocate resources or judge the first participant’s performance.

Work back from the decision to the account it needs. An order commitment may need remaining qualified capacity and its payment consequences before acceptance. A pricing choice may need expected demand, the relevant future costs and conditions of provision. A performance discussion may need the agreed aim, actual result, changed conditions and an explanation of contributions. Construct missing economic meanings through the relevant MA methods; obtain operating aims and performance judgement through OPS.21 and OPS.22 when those results are missing.

Choose the comparison for this use. A historical full-cost account can explain recovery while an incremental account informs a new action. A forecast can support capacity provision without becoming the employee's promised performance. Preserve the basis of an expectation when a later decision changes the activity it described. Participants can then interpret the original forecast in light of the conditions and actions that followed.

Connect the account to work: who supplies and interprets the input, when it is available, who can challenge a material premise, and which decision uses the result? Use existing conversations and reports when they suffice. More frequent reporting is useful only when earlier information can change action enough to justify obtaining and interpreting it. Missing information can be supplied as a bound or explicit conditional account rather than false precision.

Examine responsibility and joint consequences. Participants should be able to distinguish an outcome they influence from a common provision cost or an external change. Keep uncontrollable consequences relevant to the whole result in the account. Provide the distinction needed for the decision or attribution, and make relevant effects on other units visible. A transfer charge that helps one unit decide can still need a companion account of shared consequences.

Test the account against the decision it will serve. Could two situations that look the same in the account call for different action, or different grounds for the recommendation? Follow any such difference to the information, participant or timing needed to resolve it. One recommendation may already be warranted across the situations still possible. For a rule used on future decisions, establish why the rule will work under the changes the participants are entitled to make, including effects on other units and the opportunity to report an unfavorable expectation. Existing work, an argument covering those conditions or a trial that settles an open question can support the design. Identify whose decision a proposed change to rights, rewards or authority requires. Bring the proposal to that party when a decision is sought.

When the arrangement is put into use, examine what happens. Whether information arrived, was understood, changed the choice and improved the intended result are different questions. Observations can justify retaining a simple arrangement, revising its model or timing, or investigating a behavioral explanation through the operations below. The constructed comparison provides an initial basis; it does not establish a later causal effect.

#### MA.9:4.1 - Recover the account and how participants use it

Identify the measured quantity, calculation, participant and decision or reward it affects. Use the applicable rules and records to establish the actions open to the affected participants and how the account enters their choice. Seek their own accounts where the explanation depends on a judgement or experience the records leave open.

Recover the intended result and the relevant resource, monetary and service consequences. MA.1–MA.4 supply missing meanings; MA.6 distinguishes a forecast from a target or resource request.

#### MA.9:4.2 - Work through the behavior the arrangement encourages

Compare plausible actions under the actual measure and its use. Calculate how each affects the reported result and the consequence the organization or participant needs.

Look for a specific divergence: producing more can lower an assigned unit cost while increasing unsold stock; moving a cost can improve one unit's account while leaving the total unchanged. The divergence identifies a hypothesis about behavior, not proof that the measure caused an observed action.

#### MA.9:4.3 - Inspect actual effects and rival explanations

Use records, participant accounts and other adequate evidence to establish what happened. If the commission asks why it happened, examine credible explanations that imply different causes, even where the same correction would be warranted. Anticipated demand, a justified reserve, a supply constraint or a changed instruction may account for the same observed choice. For a decision confined to a proposed repair, resolve those differences on which its justification depends.

Retain uncertainty about cause. If the causal claim or contemplated change requires stronger evidence, use the applicable inquiry method. A bounded trial can be useful where it is appropriate and authorized.

#### MA.9:4.4 - Change the account or its use where warranted

For an inquiry into the consequences of a measure, return the supported explanation to its recipient. When repair is commissioned, establish who may select it and who may put it into use. Match the repair to the cause. Clarify a denominator, separate meanings, change the performance interpretation or supply a missing consequence. Preserve information still needed for legitimate reporting and decisions.

When performance interpretation is the missing contribution, [OPS.22](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops22---interpret-operating-performance-and-decide-the-response) develops the judgement from the aim, result, changed conditions, participants' actions and joint consequences. If the aim or comparison itself is unsound, [OPS.21](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons) reconstructs it. Use an adequate existing interpretation directly.

If the repair changes reward or authority arrangements, use [OCE][OCE] to plan the necessary organizational work and identify the decision that can make the change effective. Carry it into use when implementation is entrusted to you.

For a proposed change, identify an observable consequence that would indicate improvement or a new problem. When assessing a change in use, revisit what actually happened, keeping changes in demand and other conditions available for interpretation.

### MA.9:5 - Archetypal Grounding

#### MA.9:5.1 - A lower unit cost conceals unwanted production

An internal production report divides total production cost by units produced. Under supplied conditions, materials are bought and paid for in the production period at 2 per unit and the period's resource-supply payment remains 300. Producing 100 units gives **(200 + 300) / 100 = 5 per unit**.

The manager can produce 120 units with the same resource payment. The report then shows **(240 + 300) / 120 = 4.5 per unit**. The metric improves while material payments rise by **40**.

Suppose the period's sales remain 60 units and no supplied evidence supports a need for the extra stock. Unsold quantity rises from **40 to 60**. The reported unit cost falls while materials payments and unsold stock increase. MA.4 supplies any needed reconciliation with the actual reporting policy.

The analyst now inspects the action. Was production increased to improve the target, in anticipation of later demand, or for another operating reason? Adequate evidence of a warranted future requirement could justify the extra production despite this period's unchanged sales. The unit-cost calculation alone settles neither explanation.

If the target's use is the supported problem, the responsible manager can stop interpreting lower unit cost alone as improved performance and examine the relevant demand, inventory and resource consequences together. Subsequent observations test whether the changed use reduces unwarranted production without damaging needed provision.

#### MA.9:5.2 - Construct information for a shared service commitment

Two service units are preparing commitments that use one pool of qualified specialists. Their current monthly profit reports do not show the coming week's shared workload before promises are made. The problem is initially a missing coordination arrangement, not an observed manipulation of a measure.

The manager and the units construct a weekly account of expected work by due date and qualification, accepted commitments, available specialist time, and the terms of any obtainable extra provision. MA.5 supplies a missing expectation; MA.1 and MA.2 supply missing conversion and provision relationships. Before adding the hours, identify the performances each commitment requires and which recipients can use the result of the same performance on time. Each unit supplies its supported expectation and identifies changes; the manager decides about joint provision or commitment with the responsible operating practice.

Suppose the units forecast 80 and 100 specialist-hours, with 200 hours available and 20 protected. When their plans require separate performances, 180 hours exhaust ordinary provision. A new order for a further 30 hours would raise the total to 210. If all 180 hours are owed in these windows, the new order needs a change in provision or commitments. If 30 are discretionary and the responsible participant can defer them in time, the order can fit alongside the 150 owed.

Suppose instead that the two plans each include 30 hours to restore the same record. If the same restoration satisfies both commissions by their deadlines, count it once. The plans then require 80 + 100 − 30 = 150 hours and the additional order brings the total to 180. Test the actual specialist assignments and windows before making the promise. Two independently required restorations still consume two lots of 30 hours.

The participants also test how the arrangement treats new information. If the second unit now supports an expectation of 110 hours, it reports that change rather than preserving 100 to appear on target. With the original separate performances the weekly load is now 190, ten hours above ordinary provision. If the same 30-hour restoration still serves both and the additional ten hours are distinct, the load is 160 before any new order. Whether an obligation would be missed depends on the work due and the available response. The manager can act on it. A subsequent choice to defer work changes the conditions for the next expectation; the earlier forecast is not silently rewritten as if the deferral had already been known.

Before committing, separate shared performances from those each customer needs separately. Check the joint demand against availability. Subsequent use must establish whether the information arrives in time, whether participants can report adverse changes, and whether decisions preserve the service conditions. If the common calendar hours conceal different specialist qualifications, the account's unit is inadequate and must be split. If reporting is accurate but no participant has authority to alter the joint commitment, information alone has not supplied the missing organizational decision.

### MA.9:6 - Bias-Annotation

A critic of performance measures can overattribute behavior to the metric; its designer can dismiss inconvenient effects as misuse. Examine the actual arrangement and rival causes.

### MA.9:7 - Conformance Checklist

For a new use, show how the account supports the intended decision with the participants, actions and information available by the time of choice. Check whether any difference the account leaves out could change the required action or its grounds, including joint consequences and responsibility. For an established arrangement, use the evidence of actual use relevant to the question. A comparison that supports adopting a design can precede evidence of its effects in operation.

Compare the effects of each action on the reported figure and the result required. For an incentive, establish how the figure affects evaluation or reward. To assess its effect, examine choices and rival causes.

### MA.9:8 - Common Anti-Patterns and How to Avoid Them

**Celebrating the ratio while omitting the resource consequence.** Examine the numerator, denominator and actual result together.

**Treating a plausible incentive as proven cause.** Test the rival explanations that could change the requested causal account. For a decision about a repair, establish what its justification requires.

**Deleting a required report to repair its managerial misuse.** Preserve the legitimate account and change the use or companion information that caused the problem.

### MA.9:9 - Consequences

The user can construct information that supports an actual decision arrangement, and can identify and repair uses that direct effort away from the intended result. Useful measures and legitimate reports remain available.

The work can reveal an organizational issue beyond accounting. Evidence of the repair's effect may take time and remains conditional on the operating context.

### MA.9:10 - Architectural Rationale

The pattern constructs and examines the account together with its use because a formula alone does not determine a useful decision or behavior. The same unit cost can be useful for one comparison and harmful as a universal performance target. Designing from the actual choice determines which consequences, timing and responsibility the information must preserve.

A clarified interpretation can be sufficient for a bounded misuse. Wider measurement or organizational redesign is justified when the actual decision and incentive arrangement continues to produce the problem.

### MA.9:11 - SoTA-Echoing

The selected line combines the constraint-accounting critique of local cost optimization with Bogsnes's distinction between expectations and negotiated performance numbers. Bragg's inventory discussion and Caspari and Caspari's fixture case supply historical mechanisms by which a local account can conceal a wider consequence.

IMA's [2014 conceptual framework][CFMC] connects cost information with managerial application; the [2023 Global Management Accounting Principles][GMAP] situates that use within management and resource decisions. §4.0 develops the information-use construction; §§4.1–4.3 examine actual effects and rival causes.

Reopen the repair when observed behavior, decision use or the required information changes, or when the supposed improvement moves burden elsewhere.

### MA.9:12 - Relations

MA.1–MA.4 explain resource and account effects; MA.5–MA.6 clarify forecasts, targets and resources; MA.7 separates arithmetic differences from causal explanations; MA.8 supplies longer-term customer or product consequences. OCE guides wider organizational change; those with the relevant authority decide on the change and those responsible put it into effect under the applicable rules. C.11.DUA supports an unresolved further-inquiry decision.

### MA.9:End

## MA.10 - Develop an Activity Design from an Economic Requirement

**Type:** Method

**Status:** Stable

### MA.10:0 - Use this when

Use this method when an intended product, service or other activity must satisfy an economic requirement, but no adequately supported arrangement yet does so. Examples include an offer that cannot earn the required return at an acceptable price, a service that exceeds available funding, or an improvement whose local savings leave the whole activity uneconomic. To find which work to reduce before taking a further order, start at §4.2.1.

Develop the alternatives from what the offer, work and provision actually require. Involve their designers where the alternatives depend on a contribution still to be made. The result is an economically explained design or set of alternatives, with the conditions needed for its use. If you establish that the available arrangements cannot deliver the required result under its conditions, report the incompatibility to the recipient of the assessment and identify who can reconsider the requirement, scope or provision. Seek a further decision when the commission or an existing obligation calls for it. Launching a design or changing others’ work requires the applicable authority.

If adequate alternatives already exist and only their operating consequences need comparison, use OPS.14. Use MA.8 when the unresolved contribution is their product or customer account over time. A short supported calculation can finish this method; a cross-functional redesign is needed only where the actual dependencies require it.

### MA.10:1 - Problem frame

A team knows the result it wants to deliver and what it can charge, spend or commit. Its current design misses that condition. Reducing a cost estimate does not reduce material use, create qualified capacity or change a supplier's terms. Assigning a smaller allowance to each department can leave the same work and obligations in place.

A usable alternative can require coordinated changes: a different product feature alters assembly and support; a different service promise alters workload and renewal behavior; a different provider arrangement alters investment, continuing duties and payment dates. Use the economic account while constructing those alternatives, so that consequential choices can still change in response to what it explains.

### MA.10:2 - Problem

How can participants use an economic requirement to find and substantiate a workable arrangement, while preserving the intended result and exposing the conditions under which the requirement can be met?

### MA.10:3 - Forces

An allowance focuses search but does not identify a feasible design. Early choices can strongly constrain later costs, while the evidence for demand, use and resource behavior may still be weak. A local saving may consume another participant's capacity, shift a payment in time or impair the result that makes the offer useful.

Retaining every feature and commitment can make the requirement unattainable. Changing them without the responsible decision can conceal a different product or service. More detailed estimates help only when they distinguish consequential alternatives or settle a material condition.

### MA.10:4 - Solution

Develop the requirement and the proposed arrangement together. Enter at the unresolved contribution below, retain adequate supplied results, and revisit earlier assumptions when a constructed alternative changes them. The design question determines how these operations fit together.

#### MA.10:4.1 - Establish the result, criterion and freedom to change

Recover who needs what result, how its achievement is recognized, and the period and population to which the economic requirement applies. Distinguish protected conditions from negotiable design choices. Determine who can change the price, service promise, resource limit or required return. A team may explore an alternative before it has authority to adopt it, but its account must preserve that condition.

For a commercial offer, use an adequate account of customer use, alternatives and price conditions; [MKT.2][MKT2] supplies the offer construction when it is missing. Expected receipts require support for both price and demand. For a funded service, retain its intended result and funding terms without inventing a selling price. If the economic criterion itself is disputed, obtain the responsible choice or compare explicit alternatives to that criterion.

Translate the criterion into a condition on the whole activity. If revenue is R and the required operating margin is m of revenue, an allowance C <= R(1 - m) follows only for the costs and period included in that margin. A markup k on cost instead gives C <= R/(1 + k). Define the basis before using either expression. A fixed funding ceiling constrains the expenditure it covers; it is not automatically a ceiling on every resource consumed or obligation created. For a capital investment, use [FIN.6][FIN6] for valuation with the applicable financial assumptions.

Keep demand, revenue, resource limits and the criterion explicit where they can change the result. Their values may be conditional or intervals. An allowance is a consequence of those assumptions, not evidence that an arrangement satisfying it exists.

#### MA.10:4.2 - Explain the gap through changeable relationships

Construct the current or proposed activity's economic account at sufficient detail. MA.1 relates work to resource demand and provision; MA.2 explains capacity and actual payment changes; MA.8 places development, delivery, support and withdrawal on the relevant horizon. Recover commitments already made and work already completed. They can constrain the future without becoming avoidable expenditures.

Locate the dependencies that make the proposed arrangement miss the requirement. Is the problem unnecessary work, a feature that requires expensive provision, poor yield, an indivisible supply block, low demand relative to an initial commitment, or terms that place a payment before funding is available? Distinguish a resource mechanism, a commercial term and an accounting assignment. Changing an allocation does not change the underlying burden unless the changed use of information also changes action.

Work back from the gap to dependencies that participants can change. A support cost may depend on failure modes established in product design; travel may depend on the service promise and location of provision; a capacity payment may depend on combining or separating workloads. Use those dependencies to locate the design questions. An apparently expensive activity can be necessary for the result or can prevent a larger cost elsewhere.

##### MA.10:4.2.1 - Which work would we have to cut to take another order?

Add the proposed order to the work we must honour. Keep its terms fixed while asking what would make it possible. A change of schedule may suffice. If it does, show the schedule. There may still be a good reason to reduce the work, but we could already take the order.

*Try the old ways of doing the whole job. Find what each would lack. Free what one way needs, where and when it needs it. Who can keep it available as use changes?*

**Find alternative requirements before assigning savings.** Work with the people who supply the service. Which ways of doing all the work would meet the terms if the scarce resources were available? For each, locate the shortfalls together. Who needs which qualification, machine or material, where and by when? If a supplier lacks permission to act or learns the specification too late, more hours alone may never suffice. Pursue that change on its own terms.

Suppose the only limits left are independent capacities. Within each place and time window the units of a given capacity are interchangeable. Keep the work, assignments and access for each plan fixed as capacity increases. In each plan subtract the capacity available to the work from the load on it. Keep each positive difference as a requirement for extra capacity. An addition suffices exactly when it covers **every shortfall of at least one plan**. Cover them and that plan works. Conversely, any successful arrangement must be among the plans considered for this conclusion, and the extra capacity must cover its shortfalls. For a limited search the answer holds only for those plans.

The smallest shortage of each resource taken separately may come from different plans. Keep the alternative combinations. In a finite list, a combination requiring at least as much of everything as another adds no possibility **for the same freely usable additions**. Keep its plan for redesign. It may contain the only operation you can shorten. For overlapping shifts, a stock carried forward or competing claims on one specialist, establish what can be supplied together before treating any units as independent.

**Turn a shortage into a design question.** Find operations that use the scarce contribution in time to release it. Can we prevent the need, do less or move part of the work? [C.42](https://fpf.tools/C.42:4.5) follows the work that remains. For a transfer, [C.32.MWA.PP](https://fpf.tools/C.32.MWA.PP:4.7) works back to the saving needed after briefing and checking. Rebuild the loads on both sides, including transition, correction and support. A saving helps only the plans in which it is available. A change of method, timing or rights can admit entirely different plans. Find the shortfalls afresh.

**How much further use could we allow?** Count the proposed order once. For a workable plan, subtract all the resulting loads from usable capacity. Can we fit further requests into the time and space left? Suppose independent capacities with interchangeable units still give the only limits, and each further request adds the same fixed loads. For each resource with a positive extra load, divide the remaining capacity by that load. If none has an extra load, these resources set no finite limit. Otherwise the smallest quotient, rounded down for whole requests, is the limit for that plan. Every request needs all those contributions, and under these assumptions the totals suffice. With timing or access constraints, the same totals may give only an upper bound. If a consultation needs an uninterrupted hour, two separate half-hours will not do. Find slots that fit together instead. For several kinds of request, fit their combined loads rather than offering each its separate maximum. Recalculate when a batch triggers another shift or changes the work per request.

Who can notice an approaching limit and protect the promised use in time? A lower price may attract other users. Establish who can reserve time, set priority or obtain more support and what agreement and effort this takes ([ECO.7](https://fpf.tools/ECO.7:4.2), [ECO.8](https://fpf.tools/ECO.8:4.2)). For a guarantee, cover the demands that could still arise under those terms. One preparation must allow a response to each, using only information available when each choice is due. If it cannot, change the provision or the offer before committing.

**What did the change make possible?** For savings, compare with what we **would** have done without the change. [ECO.10](https://fpf.tools/ECO.10:4.1) separates the saving at that output from the effect of changed use. For a newly feasible promise, compare with what we **could** have done. Keep the same outside opportunities, allow for how use responds to each arrangement, show one way that now works and rule out all the ways previously open (§4.6). If both the method and access changed, try each change alone where possible. If you can establish only that the combination works, leave open whether both changes were needed.

#### MA.10:4.3 - Construct joint alternatives with the responsible participants

Develop alternatives at the relationships that matter. [SYSE.2][SYSE2] connects the intended use with the system concept. [SYSE.8][SYSE8] connects that concept with the systems and agents that provide and support it. Use the responsible engineering and operating methods for the actual product, process, qualification, schedule and provision changes. The accountant's contribution is to make the economic implications usable during that construction.

For each promising change, explain what work or obligation disappears, appears or moves, who performs or carries it, and which other quantities or terms change as a consequence. Combining components can reduce assembly while increasing replacement work. Standardizing parts can change procurement quantities and inventory. A revised service schedule can alter travel, access and staffing together. A supplier agreement can exchange a lower initial payment for continuing minimum purchases. Estimate the resulting arrangement, not an unsupported percentage reduction in the old total.

Where the unresolved work is economic coordination between participants, [ECO.2][ECO2] investigates substitutions and complements, [ECO.3][ECO3] forms joint exchange terms, and [ECO.4][ECO4] addresses mutually dependent commitments. Preserve the participants' different interests and willingness to act. A saving for one party does not establish a feasible agreement or a saving for the whole.

An alternative may legitimately change the offer or intended result. Return that change for its own use and acceptance judgement; do not retain the old revenue or service claim automatically. Keep the existing arrangement, a smaller or staged commitment, and stopping or declining the proposal where these are real available choices. Search can also show that the initial requirement needs revision.

#### MA.10:4.4 - Rebuild and compare the whole consequences

Carry each alternative through the changed resource relationships, provision terms and time account. Aggregate competing demands before applying common capacity or supply thresholds. Count common payments once. Include effects on other work where capacity, cash or a commitment is shared. Restore relevant later obligations even when they fall outside the launch or sales period.

Compare alternatives on compatible result, population, period and monetary meanings. Show a changed feature or service condition alongside its monetary consequence rather than absorbing it into an unexplained score. For a new proposal, determine whether the whole proposed activity meets its requirement. For a change to an existing activity, also construct the baseline without the change and the future difference. Historical recovery and incremental choice can legitimately give different answers.

OPS.14 supplies the operating comparison; OPS.19 supplies a missing judgement of whether joint operating requirements can be met. Use the responsible financial method for valuation. [FIN.2][FIN2] assesses liquidity and funding needs from the complete dated cash position. A positive operating surplus can coexist with an early cash shortage. Neither the target cost nor the calculated surplus settles those other questions.

#### MA.10:4.5 - Obtain the evidence that can change the construction

Identify the unresolved premises that can change the comparison or feasibility: achievable yield, service demand, customer acceptance, supplier terms, a shared-capacity threshold or the effect of a changed design. Use the appropriate technical test, market inquiry, operating trial or negotiation to obtain that contribution.

Test the range in which an alternative remains supportable. Workload, price and resource use may change together; do not combine individually favorable assumptions when there is no supported joint case. MA.5 constructs a missing outlook and distinguishes evidence from desired results. Reuse sufficient bounds when they already settle the requirement; refine only consequential uncertainty.

An unresolved premise can leave a conditional alternative, a justified next experiment or a reason to stop. State the result at that level. Adoption requires suitable evidence and a decision by whoever has the authority.

#### MA.10:4.6 - Use the result and revise the economic knowledge

Give the supported comparison to the recipient of the accounting assignment. If the assignment includes a choice or new commitment within your authority, make it under the applicable terms. Where another party holds the decision, identify who can decide and what would give that choice effect. Submit the alternatives to that party when the assignment or an applicable duty calls for it. Carry out any implementation entrusted to you. Make clear which commitments the chosen arrangement needs and which conclusions would change if they are not obtained. MA.9 arranges the use of the account when participants otherwise lack a workable way to act on it.

Establish which arrangements the parties may change. One workable design establishes feasibility. To rule it out, cover all permitted arrangements, possibly by one bound they share. Failure of a particular design leaves open any alternatives that could change the answer. A comparison confined to named designs can end with their relative merits.

After a trial or implementation, compare the observed activity and consequences with the relationships used in the design. MA.7 can locate a cost or margin difference; further evidence establishes its cause. Revise a resource dependency, demand assumption, contractual interpretation or information use where warranted. Retain knowledge whose conditions still hold. If the intended result or economic requirement changes, reconsider the affected design rather than merely issuing a new cost target.

### MA.10:5 - Archetypal Grounding

#### MA.10:5.1 - A market offer needs a different product and support design

A constructed proposal expects 1,000 units at a supported scenario price of 100 each. Its chosen criterion is a 20% operating margin on revenue over the complete product horizon. In this example that margin includes all development, manufacture and support amounts below; taxes, financing and other flows are assumed immaterial to this operating comparison. The cost allowance is therefore 80,000. A financial decision would restore any consequential omitted financial treatment.

The initial design requires development of 20,000, manufacture of 75 per unit and expected support and closure of 15 per unit: total 110,000. The 30,000 gap cannot be removed by changing an allocation. Engineering identifies component variety and assembly operations as manufacturing drivers and inaccessible replaceable parts as a support driver. The useful result and safety requirements remain fixed in the exploration.

A first proposed simplification leaves development at 20,000, reduces manufacture to 60 per unit and support to 10. Its 90,000 total still misses the allowance. A more integrated design uses common components and accessible replaceable modules. The engineering estimates, conditional on tests of function, assembly and service, are development of 30,000, manufacture of 40 per unit and support of 8. Its whole cost is 78,000 and surplus 22,000. The extra 10,000 of development is worthwhile under these premises because it enables the combined change in later work.

The alternative depends on both market and engineering conditions. The team needs evidence that the altered offer still supports the price and demand, and that the estimated work and service behavior are achievable. Suppose these tests support the resource relationship for volumes between 800 and 1,000. At 800 units, cost becomes 30,000 + 48 x 800 = 68,400, revenue 80,000 and surplus 11,600. The required surplus is 16,000. The design now misses the requirement by 4,400, even though its resource estimates remain valid.

For these stipulated relationships, meeting the margin requires 30,000 + 48Q <= 80Q, hence at least 938 whole units. This threshold tells the inquiry which demand question matters; it does not create demand. A price reduction to 95 at 1,000 units would instead reduce the allowance to 76,000 and reopen the design or criterion. If development must be paid before receipts and only 25,000 is available for it after other obligations, a separate 5,000 funding gap remains even in the favorable operating case.

#### MA.10:5.2 - A funded service needs a different arrangement of access and work

A public service must complete 300 qualified assistance cases within a five-day access condition. Its funding limit for the period is 60,000. There is no sales price or profit target. Under the initial arrangement, staffed provision costs 50,000 and travel costs 18,000. Case work needs 600 hours and travel 300, but only 750 qualified hours are available. The design fails both the funding and capacity conditions.

Travel consumes both qualified hours and money. Can the team reduce it while preserving five-day access? Suppose grouped visits at local sites cut travel to 150 hours and 6,000. Local helpers can do the coordination for 4,000 without using the qualified staff. The 600 case hours plus travel now fit 750. Spending is 50,000 + 6,000 + 4,000 = 60,000.

Judge the proposal against the access condition and the work required of its participants. If the schedule serves every recipient within five days and the agreed local help is available, grouped visits can settle a request for one workable design. Include the local helpers' work when evaluating total resource use. A recipient who must wait longer defeats this design's promise. The team can then change the arrangement, seek other resources or ask the responsible party to revise the terms. When individual waits are unknown, use any evidence that settles the five-day requirement. If the average and other known conditions still permit both a late recipient and timely access for everyone, that average leaves the answer open.

Work back from the allowance to the design choices that commit later costs. In a commercial offer protect the required margin. For this service meet funding, qualified capacity and access conditions together.

#### MA.10:5.3 - Which day needs the hour?

A specialist has one continuous six-hour window on Monday and one on Tuesday. The routine work takes four hours each day. A new order would add an hour each day. Both jobs require that day's inputs and must finish the same day. A two-hour review must take place in one sitting on either day. Only the specialist's time constrains delivery. The specialist can arrange the work freely within each day.

With the order, a Monday review means seven hours on Monday and five on Tuesday. A Tuesday review gives five and seven. The two days have enough hours in total. Yet we need one more hour on Monday **or** one more on Tuesday. Half an hour on each day leaves both plans short. If we were free to split the review evenly, we could already accept the order.

Suppose the team can shorten Monday's routine by an hour without losing the result. Put the review on Monday. Six hours on Monday and five on Tuesday leave room for two further half-hour consultations on Tuesday. If the shorter routine requires an hour of follow-up on Tuesday, no consultation fits. We can still take the order, even though the change saves no time overall at the same output. If existing users can claim Tuesday consultations, settle their access or arrange cover before promising the order.

### MA.10:6 - Bias-Annotation

A stated target can anchor attention on cost reduction and obscure a better result, a changed offer or declining the proposal. Designers can underestimate later support; accountants can mistake a monetary assignment for an avoidable resource burden. Include the relationships that can change the judgement, with appropriate evidence and alternatives.

### MA.10:7 - Conformance Checklist

- The intended result, economic criterion, scope and authority to change them are distinguishable.
- When an improvement is proposed, it changes an explained relationship, work arrangement or term. Its consequences can be traced through the estimate.
- The combined account retains shared-resource constraints, dates, surviving obligations and material effects on other participants.
- If a change makes a new promise possible, what prevented every previous arrangement from meeting it? Who can preserve the required capacity as use changes?
- Technical, operating, market and financial conditions have adequate results or remain explicit conditions of use.
- Changed evidence can be traced to the design, requirement and dependent account it would reopen.

- For a finding of infeasibility, does the reason cover the arrangements the commission allows? For an unresolved assessment, which possibility keeps the question open?

### MA.10:8 - Common Anti-Patterns and How to Avoid Them

- **Allocate the gap as if it were a saving.** Locate changeable dependencies and substantiate a different arrangement.
- **Optimize one phase and retain the old whole.** Reconstruct later work, provision and obligations affected by the change.
- **Preserve revenue after changing the offer by assumption.** Revisit the customer-use and demand grounds that support it.
- **Call a transferred burden an eliminated one.** Show who now provides the work, bears the obligation and agrees to the terms.
- **Treat a passed monetary condition as permission to act.** Identify the decisions and commitments the proposal still needs before it can be put into use.

### MA.10:9 - Consequences

Focusing on what determines viability can reveal conflicts early. Weigh any further design, market inquiry or coordination against what its answer could change.

### MA.10:10 - Rationale

A forward account answers what follows from an arrangement. The inverse question has many possible answers because different combinations of work, provision and terms can meet the same economic condition. Combining the requirement with knowledge of those dependencies makes a disciplined search possible. Rebuilding the whole after a local design change prevents a nominal saving from concealing an offsetting burden or a changed result.

### MA.10:11 - SoTA-Echoing

[ACCA’s target and life-cycle costing explanation][TARGET] connects an economic allowance with design and later costs. Which costs this design commits, and how one costing method compares with another, need evidence for the case. [IMA's 2014 conceptual framework][CFMC] contributes resource relationships and their application to managerial choices.

For choices of how to perform and schedule work by a deadline, [Gerhards, §2](https://link.springer.com/article/10.1007/s00291-020-00595-9) distinguishes peak demand on renewable resources from total use of nonrenewable ones. Where we can buy extra capacity and only its cost distinguishes acceptable schedules, the least costly one suffices. If we must change the work, keep other plans in view: only one of them may contain an operation we can shorten. If easier access attracts more work, the demands used to select the schedule have changed. Compare the plans again with that work included. [Bleukx and colleagues, §§4.3.1–4.3.2](https://drops.dagstuhl.de/storage/00lipics/lipics-vol340-cp2025/LIPIcs.CP.2025.6/LIPIcs.CP.2025.6.pdf#page=9) contrast relaxing selected constraints with rescheduling work to resolve a conflict. In §4.2.1 a possible relaxation directs a question to whoever can change the work or the terms. The calculation gives nobody the right to relax a commitment.

### MA.10:12 - Relations

MA.1, MA.2, MA.4, MA.5 and MA.8 supply missing resource, monetary, forecast and time constructions. MA.3 separates assignment from changed burden. MA.6 preserves the distinction between a requirement and expectation; MA.7 helps learn from observed differences; MA.9 connects the account to its use. MKT.2, SYSE.2 and SYSE.8 supply offer, system and provision constructions where needed. ECO.2, ECO.3 and ECO.4 address substitutions and exchange coordination. OPS.14 and OPS.19 supply the operating comparison and joint operating decision. FIN.2 and FIN.6 supply liquidity and capital-valuation judgements where needed; the financial decision remains with those authorized to make it.

### MA.10:End

# Management Accounting Principles Framework Sources and Edition Notes

Copyright © Anatoly Levenchuk. The original framework text and worked examples are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The [licensing notice (Licensing FPF and its DPF publications)](https://github.com/ailev/FPF/blob/main/LICENSING.md) states the scope and attribution terms. Referenced third-party works retain their own terms.



## MA.Sources:1 - Edition record

**MA 1.0** is the first edition of *Management Accounting Principles Framework*, containing MA.1–MA.10. Cite this edition with the pattern and section, for example **MA 1.0, MA.2:5**.

Section links from the earlier edition

- MA-E6 — [People need information before they can coordinate action](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma-e6--people-need-information-before-they-can-coordinate-action) → [Information needed before a joint commitment](#ma-e6--information-needed-before-a-joint-commitment)
- MA.9:4.1 — [Recover the account and how people use it](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma941---recover-the-account-and-how-people-use-it) → [Recover the account and how participants use it](#ma941---recover-the-account-and-how-participants-use-it)

## MA.Sources:2 - Source locators


- IMA, *Developing an Effective Managerial Costing Model* (2019): the resource-model construction and use-dependent sophistication discussed in MA.1.
- Steven M. Bragg, *Throughput Accounting: A Guide to Constraint Management* (2007), printed pp.44–47, 84–86 and 111–112: bounded pricing, model assumptions and inventory reconciliation.
- John A. Caspari and Pamela Caspari, *Management Dynamics: Merging Constraints Accounting to Drive Improvement* (2004), printed pp.1–11: the fixture and capacity counterexample.
- Steve Tendon and Daniel Doiron, *Tame your Work Flow* (2020), chapter 7: the capacity and financial-measure arguments qualified in MA.2.
- Bjarte Bogsnes, *Implementing Beyond Budgeting*, second edition (2016), printed pp.139–142 and 159–166: purpose separation and actionable forecasting.
- [IAS 2, IFRS Foundation overview][IAS2]: the inventory-cost and expense-recognition comparator used in MA.4.
- Rob J. Hyndman and George Athanasopoulos, *Forecasting: Principles and Practice*, third edition, [chapter 6](https://otexts.com/fpp3/judgmental.html), [§6.5](https://otexts.com/fpp3/scenarios.html) and [§5.8](https://otexts.com/fpp3/accuracy.html): compatible forecast inputs, scenario drivers and the boundary of predictive accuracy in MA.5.
- [Beyond Budgeting principles][BB]: the current source for the separate management purposes used in MA.5–MA.6.
- ACCA, [Budgeting](https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/budgeting1.html) and [Materials mix and yield variances](https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/mat-yield.html): the flexible reference and intermediate-account construction qualified in MA.7.
- ACCA, [Target costing and life-cycle costing][TARGET]: the product-time construction in MA.8 and the economic requirement directed design question in MA.10.
- Peter S. Fader and Bruce G. S. Hardie, [What's Wrong With This CLV Formula?][CLV] (2014), and Fader, Hardie, Liu, Davin and Steenburgh, [How to Project Customer Retention Revisited: The Role of Duration Dependence][RETENTION] (preprint page updated 2018): the bounded population, horizon and retention qualifications in MA.8.

- IMA, [*Conceptual Framework for Managerial Costing*][CFMC] (2014), particularly the conceptual model, information use, implementation guidance and limitations: a historical costing foundation used within the broader field account.
- AICPA & CIMA, [*Global Management Accounting Principles*][GMAP], second edition (2023), the business-model explanation and the cost transformation, management control, price and product, and resource-management practice areas: a professional scope comparator, not a prescribed decomposition of this language.

[OPS]: OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md
[FDM]: ../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md
[FIN6]: CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects
[EW]: ../../FPF-Spec.md#b15ew---recover-how-constituent-actions-enact-encompassing-work
[IMA2019]: https://mc-69e30ef4-758e-4371-ac6f-2657-cdn-endpoint.azureedge.net/-/media/IMA/Files/Home/Insights-and-Trends/Thought-Leadership/Strategic-Cost-Management/Developing-an-Effective-MC-Model_SMA.ashx?rev=dc68712007b94c7e87b94888fc2f07be
[DUA]: ../../FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden
[MEAS]: ../../FPF-Spec.md#c16---measurement--metrics-characterization-mmchr
[IAS2]: https://www.ifrs.org/issued-standards/list-of-standards/ias-2-inventories/
[BB]: https://bbrt.org/wp-content/uploads/bb_principles.pdf
[OCE]: ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md
[CLV]: https://www.brucehardie.com/notes/033/what_is_wrong_with_this_CLV_formula.pdf
[RETENTION]: https://brucehardie.com/papers/037/

The [Architectural Reference](#management-accounting-principles-framework-architectural-reference) explains the connected language and the consequences of these sources for its use.


[SYSE2]: ../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse2---develop-linked-use-and-system-concepts
[SYSE8]: ../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse8---develop-an-integrated-offering-and-provider-concept-for-using-an-engineered-result
[MKT2]: MARKETING-PRINCIPLES-FRAMEWORK.md#mkt2---construct-and-test-an-offer-and-its-positioning
[ECO2]: ../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco2---reconsider-resource-use-in-response-to-price-signals
[ECO3]: ../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco3---discover-an-exchange-between-different-plans
[ECO4]: ../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco4---form-resource-commitments-for-an-uncertain-venture
[CFMC]: https://mc-69e30ef4-758e-4371-ac6f-2657-cdn-endpoint.azureedge.net/-/media/df27d1327c4b4f9dbc0b5a43537bcc7f.ashx
[GMAP]: https://www.aicpa-cima-cn.com/upload/file/File20230710170611.pdf
[TARGET]: https://www.accaglobal.com/uk/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/target-lifestyle.html
[FIN2]: CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin2---assess-liquidity-and-funding-needs-by-date

## MA.Sources:End
