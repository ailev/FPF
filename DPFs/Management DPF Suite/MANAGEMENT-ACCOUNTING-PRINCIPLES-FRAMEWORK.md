# Management Accounting Principles Framework

**DocID:** `MA` within **FPF Library**.

**Edition:** [MA 1.0](#masources1---edition-record)

**Author:** Anatoly Levenchuk, with AI-assisted development and review

Management Accounting develops and uses economic knowledge of an organization's activity: what its results require, whom its resource use and commitments affect, and how different arrangements can sustain the intended work. It helps a controller, accountant or manager explain what happened, anticipate consequences, construct economically supportable changes, and arrange the use of information in decisions. A small account can be sufficient. A cost ceiling can express what the activity may cost at a proposed price and margin. A spending limit can come from a funding decision. In either case participants still need a way to do the work within the limit.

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
| 1 | [MA.1 - Build the Resource-Consumption and Cost Model](#ma1---build-the-resource-consumption-and-cost-model) | Stable | Resource demand; setup; additional order; cost model detail. How do we find the driver and value what a job uses? | OPS.14 uses the model; OPS.15 supplies needed account definitions. |
| 2 | [MA.2 - Explain the Cost and Use of Capacity](#ma2---explain-the-cost-and-use-of-capacity) | Stable | Paid and usable capacity; reserve; released hours; payment savings. How many blocks must we keep (§4.3)? Which hours should carry the cost (§4.4)? How much more can we promise before we know demand (§4.2)? | MA.1 for missing demand; OPS for the operating capacity decision. |
| 3 | [MA.3 - Assign Shared Costs for the Stated Use](#ma3---assign-shared-costs-for-the-stated-use) | Stable | Shared cost; allocation; segment closure; tracing. How does the charge affect orders? Who could save by leaving together? | MA.1–MA.2 for resource meaning; OPS.14 for a closure comparison. |
| 4 | [MA.4 - Reconcile Operating, Reporting and Cash Accounts](#ma4---reconcile-operating-reporting-and-cash-accounts) | Stable | Profit versus cash; opening and closing balances; inventory; reporting bridge | MA.1–MA.3 and OPS.15; applicable reporting rules. |
| 5 | [MA.5 - Construct and Update an Operating Forecast](#ma5---construct-and-update-an-operating-forecast) | Stable | Booked and residual demand; scenarios; supply threshold; forecast update. What can a late change still save? | MA.1–MA.4 for assumptions; MA.6 for conflicting number uses. |
| 6 | [MA.6 - Separate Forecasts, Targets and Resource Requests](#ma6---separate-forecasts-targets-and-resource-requests) | Stable | Expected, targeted, requested and authorized; budget bias. How much authority does the buyer need? | MA.5 for the expectation; MA.1–MA.2 for resource conversion. |
| 7 | [MA.7 - Explain a Cost or Margin Difference](#ma7---explain-a-cost-or-margin-difference) | Stable | Variance; intermediate accounts; mix; volume; usage; price; causal explanation | MA.1–MA.4 for comparable meanings; the relevant response method. |
| 8 | [MA.8 - Account for Customer and Product Economics Over Time](#ma8---account-for-customer-and-product-economics-over-time) | Stable | Cohort age; calendar time; acquisition; product life; later obligations; future difference | MA.1–MA.5; FDM for missing financial terms; finance for valuation. |
| 9 | [MA.9 - Design and Examine the Use of Management Accounting Information](#ma9---design-and-examine-the-use-of-management-accounting-information) | Stable | Decision information; shared consequences; reporting timing; transfer price and the right to refuse; unit-cost target; incentive | MA.1–MA.8 for consequences; OCE for a wider organizational change. |
| 10 | [MA.10 - Work Back from Economic Limits and Targets to a Feasible Design](#ma10---work-back-from-economic-limits-and-targets-to-a-feasible-design) | Stable | Target cost; economic feasibility; offer and process redesign; funded service; work to reduce for a new commitment under changing demand (§4.2.1); whole-life consequence. What can we spend on a redesign or a booking? | Relevant MA accounts; MKT.2; SYSE.2 and SYSE.8; ECO.2–ECO.4; OPS.14 and OPS.19; FIN.2 and FIN.6. |

## Links from earlier editions

### “MA.5:4.4 - Retain the uncertainty that changes action”

[MA.5:4.4 - Retain uncertainty that matters to the forecast or the response](#ma544---retain-uncertainty-that-matters-to-the-forecast-or-the-response).

### “MA.10 - Develop an Activity Design from an Economic Requirement”

In this edition, [work back from a spending limit or target margin to a feasible way of doing the work](#ma10---work-back-from-economic-limits-and-targets-to-a-feasible-design).

### “MA-E5 — The required economics has no supported design”

In this edition, [look for a way to do the work within budget or at an acceptable margin](#ma-e5--can-we-afford-to-deliver-what-we-propose).

# Management Accounting Readme

## Practical entries

Begin with the work that needs to become understandable or possible. You may need an explanation of cost, an outlook, an economically supportable product or service arrangement, or information that helps participants coordinate their decisions. These questions lead to different combinations of methods. Management Accounting connects the intended results, work, resource provision, monetary consequences and use of information; the responsible operating, engineering, financial and organizational practices contribute their own constructions and decisions.

**The same work now costs more per job.** Did it consume more, did the supplier change its price, or are fewer jobs carrying the same bill? Reconstruct what drives use in [MA.1 §4.2](https://fpf.tools/MA.1:4.2). Price a unit of capacity and account for the unused part in [MA.2 §4.4](https://fpf.tools/MA.2:4.4). If an internal charge makes it cheaper for a department to decline useful work, try another basis in [MA.3 §4.3](https://fpf.tools/MA.3:4.3) and examine the effect through MA.9.

**Should we buy outside if an internal order would displace other work?** Compare what we could do with the capacity in each plan ([MA.2 §4.3](https://fpf.tools/MA.2:4.3)). Who could turn the order down? [Can we set an internal price](https://fpf.tools/MA.9:4.0) so each unit has a reason to make the choice that serves the organisation?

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
2. **Explain the cash movement.** Here payables are unchanged. From each profit deduct the increase in inventory valued on the same basis and the 200 increase in receivables. Full costing gives 300 − 200 − 200 = −100. The internal account gives 180 − 80 − 200 = −100. Obtain disputed event facts from OPS.15 and policy judgements from the responsible reporting practice.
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
3. **Update the outlook.** When mean demand rises to 115 the difference from authorized capability is five units. For expected unserved demand, first find the shortfall in each situation, then weight those counts (MA.6:4.3). Target, authorization and fixed payment terms stand until changed. What would it cost to cover all 130 before the orders arrive? Follow the request through approval, booking and use in MA.6 §5.
4. **Use later results without rewriting the earlier prediction.** Retain its premises. MA.7:5.2 separates the mix effect from the net usage variance. Allow for action prompted by the forecast itself. If negotiation or reward suppresses unwelcome expectations, examine that use through MA.9. For a performance judgement use [OPS.22](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops22---interpret-operating-performance-and-decide-the-response) and take any proposed response to whoever can decide. The [repair cooperative case (Engineering.Reference:7)](../Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference7---how-should-we-set-a-target-and-judge-a-miss-after-conditions-change) shows how to revise the review rule.

### MA-E4 — Two customer cohorts share one paid service team

- **Situation:** A proposed cohort appears to contribute money, but it will share capacity and payment dates with an existing cohort.
- **Question:** What does adding it change after their demands are combined, and can the work and payments be met?
- **First useful result or blocker:** A joint resource account, the new cohort's future monetary difference and the whole dated cash position, with unresolved capacity or later flows kept visible.
- **Start with:** [MA.8 - Account for Customer and Product Economics Over Time](#ma8---account-for-customer-and-product-economics-over-time) when population or time is unclear. Use adequate supplied cohort quantities directly, then obtain missing resource and supply relationships through MA.1–MA.2.
- **Stop or return:** OPS.14 uses feasible future consequences for the operating comparison. An unknown obligation returns to FDM, a funding question to the relevant financial practice, and a sufficient supported account can finish the accounting request.

1. **Put both populations into the same calendar.** In this teaching case, the supplied active-customer quantities for months 2–4 are 80, 60 and 45 for the existing cohort, and 40, 20 and 10 for the proposed cohort. Treat these quantities as conditional. MA.8 explains how to obtain the calendar quantities from cohort age when they are missing.

2. **Construct the shared resource demand.** Each cohort requires two setup hours per month plus 0.25 qualified service hour per active customer. The cohorts share 26 usable hours for an unchanged monthly payment of 240. The buyer has authority to secure one further nine-hour block in each month for 180, paid at that month's start. The supplier guarantees a block if booked by the agreed cutoff. Scheduling is supplied as feasible whenever the demands fit those quantities.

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

   Find out whether month 2 can be kept within 35 hours. A reliable bound on the total suffices. While that remains open, the receipts are conditional. If 35 hours will not suffice, find another way to do the work before counting on those receipts. Cost any revised plan afresh. If month 2 is feasible on the original terms, must we pay another 180 at the start of month 3? If we can establish in time that the work fits 26 hours and avoid the charge, the difference remains **+60**. With the charge it becomes **−120**.

   Suppose both 24 and 28 hours remain possible when we must book the month-3 block, and we cannot cancel or recover the charge. To guarantee service we must cover 28. Even if the work takes only 24 hours we pay the 180. The balance at the start of month 3 falls from 540 to 360 and the closing balance from 960 to 780. If reliable information arrives **before booking** and establishes that 26 hours suffice, we can avoid that 180. A later report can explain the unused hours. Apply [MA.5 §4.3](https://fpf.tools/MA.5:4.3) and check both the authority to book (MA.6) and the supplier’s ability to deliver when we act.

### MA-E5 — Can we afford to deliver what we propose?

- **Situation:** We have yet to find a workable way to supply a product at a margin worth pursuing or run a service within its funding. The selling price and likely orders may still be open.
- **Question:** Which changes in the offer, work and provision could produce an economically supportable arrangement?
- **First useful result or blocker:** Joint activity-design alternatives with their whole consequences and remaining conditions, or grounds for concluding that the result is out of reach with the means available.
- **Start with:** [MA.10 - Work Back from Economic Limits and Targets to a Feasible Design](#ma10---work-back-from-economic-limits-and-targets-to-a-feasible-design). Work out what we can spend under the proposed terms. Trace any excess to the work or terms that cause it and test changes with those who could make them.
- **Stop or return:** If supported alternatives already exist, use the adequate account and receiving comparison directly. For an unresolved premise, seek the evidence from those who can establish technical feasibility, likely orders and prices, available resources or funding. Take any change in funding authority to those entitled to decide.

MA.10:5 contrasts a product and support redesign with a funded service whose access and qualified capacity constrain the possible changes. A specialist’s schedule shows when we can take another order without reducing the total hours needed for the same output. Could shortening later work free an earlier hour? [Try rearranging the work and compare the cost of any help still needed with what the order can cover](https://fpf.tools/MA.10:4.2.1). See [MA.10 §5.3](https://fpf.tools/MA.10:5.3) when a customer can name the day later and [§5.4](https://fpf.tools/MA.10:5.4) when a change in preparation also changes pay.

### MA-E6 — Information needed before a joint commitment

- **Situation:** Participants need to make a joint service commitment, but their existing information does not support the required coordination. The need for this information can arise before any harmful effect of a measure has been observed.
- **Question:** What account and comparison must reach which participants in time for them to choose and carry out the needed action?
- **First useful result or blocker:** An information arrangement connecting the decision, participants, actions and timing, or an unresolved condition preventing its use.
- **Start with:** [MA.9 - Design and Examine the Use of Management Accounting Information](#ma9---design-and-examine-the-use-of-management-accounting-information). Work back from each participant’s choice to the comparison they need and when they need it (§4.0). If the promise depends on shared specialist time, count work that serves several users once, add separate performances and compare the total with time available.
- **Stop or return:** Retain an adequate arrangement. To assess a new promise, distinguish expected requests from work the service must provide and identify which requests can become due together. Trace what each participant could work out in time from the account. If the same figures leave the proposed promise feasible in one case and infeasible in another, supply what distinguishes those cases in time or find a promise we can honour in both (MA.9 §4.0). For a repair that depends on what participants actually received, understood or did, look first at their work and the records available. Return a missing capacity or authority decision to its responsible participants.

# Management Accounting Principles Framework Architectural Reference

## MA.Reference:1 - The working problem

An organization commits resources to obtain results for customers, members, service recipients or other participants. Participants who assess the work, provide its resources or make decisions about it need to understand what can be sustained, which consequences an action changes, and what to do when the required result does not fit the available means. Management Accounting investigates these economic relationships and helps change the activity and its management. Producing an account is one important operation within that work.

A controller may need to explain why profit rose while cash fell. A product team may instead have an acceptable selling proposition and required return but no design that can deliver both. A public service may need to preserve access within a funding and staffing limit. A manager may need an arrangement in which an unfavorable forecast is reported early enough to change provision. These problems require different work: reconciliation, construction of alternatives, or design of information use.

### MA.Reference:1.1 - Form the economic object from the activity and the question

Start with what the account must explain or help someone decide. For a discrepancy, [trace the amounts being compared to the work or transactions they represent](https://fpf.tools/MA.7:4.3). Identify the result under consideration and whose activity, resources and obligations could change with it. When a particular output is due, establish what counts as completing or accepting it. A sale, an accepted delivery and a payment can be different events. An hour of qualified capacity, an occupied hour and an hour charged to a customer can be different quantities. Trace the connections that bear on this question.

The economic object is selected through the unresolved relationship. A customer account groups acquisition, service, receipts and surviving obligations when these are needed to understand that relationship. A product account can include development, production, maintenance and withdrawal. A decision about one additional order can use a much smaller object while retaining the common resources and other work it could displace. The chart of accounts supplies useful observations and reporting classifications; it does not determine every object that a decision needs.

Choose units that preserve the consequential distinctions. Producing accepted units may require repeated attempts and rework; batches can require setups; active customers of different ages can require different service work. Several economic objects may draw on the same team; their separate accounts must retain that shared provision. Group similar work where its differences cannot change the conclusion, and split it when they can. Thus a change from outright sale to a maintained service can require new units for installed equipment, availability, interventions and surviving service duties. Renaming the old sales total would not recover that object. When another participant contributes, establish whether their work belongs to this order and how its result affects the decision. A separate supplier’s result may already be available or still due under an agreement. In the latter case its availability by the required date can determine whether this order is feasible. At the same composition scale a total of interchangeable hours can decide a capacity bound, while identifying which orders can actually use those hours may require their dates and qualifications.

Relate these quantities through the actual mechanisms and arrangements. Processing uses time and material; available capacity depends on qualification, calendars and maintenance; obtaining more capacity may require a whole shift or a new supplier. Contracts and institutional rules connect provision, transfer, obligations and payment. Reporting policies determine recognition and valuation for their stated uses. An allocation distributes an amount by a convention; it need not explain consumption or establish which payment an action can avoid.

**Which cost belongs to this job?** Trace a resource back to what the organization acquired and forward to what it supplied. Match the purchase, use and result by quantity, date and recipient. A team can buy a month of access, use an hour on a batch and send the result to several customers. The purchase belongs to the month, the hour to the batch and the deliveries to the customers. Charging each customer for a whole batch would require a separate pricing rule.

To compare methods, value the resources each would consume on the same basis. To explain the period’s bill, account also for provision left unused. To recover the bill from customers, decide how they will share any remainder. To assess another order, change the work in the account and find which purchases, receipts and other opportunities would change with it. The same hour can carry a share of the monthly cost, trigger no purchase and displace a profitable job. Adding those three figures would count unlike things.

Money makes some consequences comparable under specified prices, dates and valuation rules. It does not make customer usefulness, a participant's willingness to act, reported profit and available cash the same thing. For service, safety, access, environmental effects and other material consequences, find out what the affected participants and communities need and what applicable rules and agreements prescribe. Use the relevant practice to establish what each arrangement would deliver. Show the resources it would take and show the effects on each party, including people affected outside the organisation even where no monetary value is justified.

### MA.Reference:1.2 - Explain an arrangement and help construct a different one

Choose the relationship the recipient needs to establish. To explain a past difference, connect the recorded activity and its accounting treatment to the difference in question. For a proposed change, follow the work through its resource demands and payment conditions under each alternative. A bound on the difference can support a choice even when the two totals remain unknown. The same activity can support several correct accounts. When the accounts meet, reconcile their meanings and preserve each account for its intended use.

The account also works in reverse. Choose a return to test, use the funding terms or start from the resources available. Work out how much the activity can cost or how much work we can undertake. That calculation leaves open which component to change, how to preserve service and what a supplier will accept. With those who design, sell and operate the service or product, try changes in combination and recalculate their consequences. Revise an estimate when the evidence changes. Take a proposal to change a commitment to those who can agree to it.

Work back through the same account. For each spending limit, deduct what we must still pay from it. Apply the supplier’s terms, including minimum purchases, to find the combinations the remainder will buy. Start with what remains usable from stock and earlier bookings. Compare the work that provision could support, alone or with each affordable addition, with the demand. At a shortfall look for work we can reduce or do once for several users (MA.10 §4.2). A saving in a product account that leaves the order for supplies intact can help a consumption target while leaving a spending limit out of reach. If the charge itself deters use, a change in the charging rule can change the workload. Rebuild the account with that response.

In manufacturing, services and other work, the search can change what is offered, who does the work, the means used, the extent and timing of provision, or the terms connecting participants. A cheaper component may increase service work. A joint visit may reduce travel but prevent timely access. A transfer to a contractor may remove an internal payment while creating a continuing contractual obligation. The relevant whole must include the effects that can change the required judgement, including effects transferred to another participant.

A forecast, a target and permission to act have different grounds. A forecast estimates what follows from evidence and stated conditions. A target expresses an intended result. An authorization permits specified action. If the supported forecast misses the target, the gap can motivate inquiry and redesign. Substituting the target for the forecast conceals the need for that work. If the available plans fall short, show the shortfall, who can still change the plan or the target and what each can change. Distinguish plans ruled out from possibilities still open.

### MA.Reference:1.3 - Make economic knowledge usable and revisable

The discipline also concerns how information enters action. Participants may use the same cost figure to price work, negotiate resources, judge performance or reward a team. These uses can require different comparisons and encourage different actions. Design the information and its use together: who can act, on what, by when, with which consequences visible? An account that explains the whole can still be a poor basis for attributing one participant's performance.

Economic knowledge is built from observations, models of work, applicable terms, and explicit judgements. Distinguish their grounds. Records can establish a payment; a contract can establish an obligation; an operational explanation and suitable observations can support a resource relationship. A calculated difference identifies where two accounts diverge, not by itself what caused behavior. A desired margin is a criterion chosen for a use, not an observed property of the product.

Practice changes this knowledge. A trial can expose omitted rework. A new contract can change which payment is avoidable. A revised service design can change the relation between customer count and workload. Identify what the estimate covered, including how the work was to be done. Compare the observation with the prediction for that work. Trace a discrepancy to the original work and the way it was recorded. If the figures stand, compare how the work was done with the method and circumstances assumed in the estimate. If fulfilment is at issue, check what was promised separately. Use the comparison to decide whether to correct data, change the model, narrow its use or replace the arrangement. Meeting a promised date can cost more than forecast. Even when the amount matches, check whether the trial covered the work, quantities and payment terms assumed in the estimate. Before applying it at another scale, to another population or to a different way of working, check whether the same dependencies hold.

Try using just the proposed summary. Follow a figure back to the work it combines. Try changing the mix or timing of that work while keeping the figure fixed. If the answer or its grounds differ, keep what makes that difference in the account. To report total person-hours worked, add the included hours on a common basis. To promise a particular service from that total, preserve the qualifications, availability and shared resources that determine whether one person's work can substitute for another's. Combining customer accounts requires a further step. Account for shared capacity and obligations across them. To use a relationship elsewhere, trace what produced it and check that those grounds still support it in the new setting. These choices determine what can be omitted, combined or reused and when a change to the work or the promises would call for a new calculation.

### MA.Reference:1.4 - The discipline's boundary and its collaborators

This framework covers economic explanation and construction for managing organizational activity, including the design and examination of accounting information in use. It therefore reaches from operational work to products, customers and commitments over time, and from observed consequences to proposed changes. It does not take over every professional task performed by a management accountant.

Investment valuation, financing and financial-risk treatment have their own financial methods. Tax, external reporting and legal duties require their applicable rules and competent practice. Engineering practitioners establish how the technical system and service can be realized. Marketing practitioners investigate the offer and its use. Those responsible for operations establish executable work and make operating choices. Management accounting practitioners develop the economic relationships and consequences needed in these constructions. Use collaborators’ results under the conditions that support them. When a premise changes, identify which parts of the comparison still hold. Obtain the missing contribution when the receiving work needs it.

This boundary permits both a small warranted calculation and a substantial joint redesign. The receiving work determines which construction must be made and when it is sufficient.

## MA.Reference:2 - How the methods connect

Start from the explanation, decision or change of activity that must become possible, then work back to its missing contributions. A funding question needs receipts and payments at their dates. Obtaining those dates may require the workload, its resource demand and the actual supply or settlement arrangement. Keep an adequate supplied result; use its owning method when the result is missing or its assumptions no longer fit. Then combine the resulting inputs in the account.

MA.1 constructs the resource-consumption and cost model when it is missing. It begins with work outputs and consequential resource dependencies, then relates quantities to supply, money and payment time. It also chooses detail: an interval can suffice when its variation cannot change the relevant threshold or comparison.

MA.2 and MA.3 are independent entries when capacity or shared assignment is the unresolved problem. Their results can improve MA.1's model, but neither is a mandatory stage in every model construction. MA.4 reconciles operating, reporting and cash accounts by carrying their opening balances through the relevant events to closing balances under each view's rules.

MA.5 constructs compatible demand inputs and carries them through resource relationships and balance movements to forecast the relevant outlook. MA.6 preserves its distinction from targets and resource decisions. MA.7 constructs intermediate accounts to explain a difference, including changed product mix, without treating arithmetic decomposition as causal evidence. MA.8 constructs cohort and product accounts across calendar periods and separates the whole history from a future choice. MA.9 designs and examines how information enters participants' decisions. MA.10 works back from a target return, funding terms or available resources to changes in the offer and the work that could make it viable.

Before joining results, align their population, period, quantities and account meanings. Units ordered, units produced and units delivered can differ. A cohort's second month is an age, not necessarily the calendar month used by another cohort. A resource-consumption value, a shared assignment and a payment can all describe the same work without being interchangeable amounts.

For each feasible way of doing the work, count each common operation once. Keep separate setups until you can show how one would serve both uses. Add the demands that compete for a resource in the same window before applying its capacity, reserve and supply conditions. If advance bookings matter, [find what we must secure before we know the load](https://fpf.tools/MA.5:4.3). Apply the terms of supply to that plan. Count each charge once in the organization’s account, even if it appears in several internal statements. Two demands that fit separately may require a purchase together. Several assigned costs may represent one unchanged payment.

**What could the same total hide?** Keep the work and the bill fixed and change how the service divides the bill between two teams. Reconcile the increase for one with the decrease for the other (MA.3). Now let requests vary. For each plausible response, work out what the new rule would charge each team and what work their requests would entail (MA.9). Which charges move because recorded use has changed, which costs move because work has changed, and what purchase can the organization now avoid? Use evidence of how the teams respond to forecast their choices (MA.5). If their response is still open, keep the consequences conditional. Use the terms of the commitment for the choices we must still cover (MA.6, MA.10).

Carry the connected result into the receiving use. A population forecast supplies work quantities; those quantities supply resource demand; an obtainable supply action supplies its payment terms. A shortage returns to the operating decision about scope, schedule or provision. It does not create another resource block by calculation. MA.4 connects the resulting events and balances across valid account views. For an alternative comparison, isolate the changing future flows; for liquidity, include the flows and unchanged obligations of the party that must pay. Money elsewhere contributes when that party can obtain it by the due date.

These methods can be used in different combinations. An established model can feed a forecast directly. A surprising variance can lead to a revised dependency or reveal a changed allocation. A harmful unit-cost target can require changing its use while keeping the report needed for another purpose. Enter the unresolved question and stop when the receiving use has an adequate result.

The accountant also performs work at several scopes at once. While calculating rig occupation, they can be deriving the order's resource demand and thereby constructing its resource account. The account's purpose determines what the calculation must include. Use [FPF B.1.5.EW — Recover How Constituent Actions Enact Encompassing Work][EW] when you cannot yet explain such a connection or locate the capability needed to perform it. MA.1:5.3 shows how an error between those scopes survives correct arithmetic. Reuse a connection you already understand.

The same relation appears in a joint customer account. Deriving one cohort's hours is part of constructing the whole operating account, whose calendar window and shared-capacity condition constrain that derivation. Trace both which results each calculation uses and how it contributes to the account as a whole. Even correct calculations for each cohort can give a misleading total if the cohorts draw on the same hours. The MA-E4 application follows both and reopens only the consequences of a changed effort bound.

Construction can change those connections. In MA.10, preserving an intended customer result may require changing both the product and its support arrangement. [SYSE.2][SYSE2] develops a system concept with its use, and [SYSE.8][SYSE8] develops the contributing provision arrangement. [MKT.2][MKT2] connects an offer with its use and price conditions. [ECO.2][ECO2], [ECO.3][ECO3] and [ECO.4][ECO4] address substitution, joint exchange terms and commitments when those are unresolved. MA.1 and MA.8 then reconstruct the proposed activity's resource and time consequences; they cannot simply retain the old per-unit cost. OPS.14 compares the resulting operating alternatives, OPS.19 resolves joint operating feasibility where needed, and [FIN.6][FIN6] supplies capital valuation when that is the receiving question.

The result of a part can revise the encompassing proposal. Unavailable maintenance capacity can invalidate a service promise and its expected receipts. Evidence that demand is lower can make an otherwise feasible design miss the required return. An acceptable economic arrangement can still lack cash before launch. Reopen the offer, design, scale, terms, criterion or funding question that the evidence changes. MA.9 connects the resulting account to a decision arrangement in which participants can use and challenge it; it does not convert a conditional calculation into authority.

## MA.Reference:3 - A model that changes the next decision

When a report suggests declining an order, recover the work and payments that taking it would change. In [MA.1 §5.1](#ma151---a-test-order-below-reported-average-cost) that changes a reported loss into a prospective gain before financing.

In MA.2 §5, doing the same job faster raises the reported cost per hour worked. To judge the method, keep the price of an hour fixed and compare the hours used. To judge the bill, find who can change the supply order. To judge a price offer for the time released, check which other jobs could use those hours with the skills and timings available. [Compare the best attainable outcomes for the organization with and without accepting the offer](https://fpf.tools/MA.2:4.3), including any purchase it could avoid. If none of the terms, receipts or opportunities changes, a smaller use of capacity can still be worth knowing for the next contract.

Can we fund it? Follow the balance through the payment dates. An obligation common to both choices cancels in the comparison and can still prevent payment.

Use MA.4 to reconcile profit with cash and MA.6 to compare provision with demand. MA.8 separates past outlays from the choice to continue. For two cohorts sharing resources, begin with MA-E4.

## MA.Reference:4 - Correct use, evidence and effort

Begin by stating what explanation, activity design or use of information must become possible. For a connected use of the language, establish that the chosen methods supply that result, that their resource and monetary meanings agree where they connect, and that material time, uncertainty and supply conditions survive the connection. Use each pattern's substantive questions for the result it supplies; reopen the conditions changed by the current use.

Trace the proposed change through resource use, supply terms and payment dates. Which consequences follow from the terms and which need observation? A discrepancy alone leaves open whether to accept an order, whether a cost can be avoided and whether a measure caused the behaviour.

The gain can be an explanation of the accounts, a supported forecast, a justified decision or a workable change in activity. Its cost includes obtaining the needed knowledge and developing and maintaining the proposed arrangement. Reuse adequate models and observations. Increase detail where a plausible difference could change the answer or its required assurance.

An internal or public service can use these accounting methods while obtaining its intended result and choice criteria from the responsible practice. Examine forecast and performance arrangements from the affected participants' positions.

## MA.Reference:5 - Why this organization of methods

The repertoire follows distinguishable work within the field. Understanding what activity consumes calls for a model of work and provision. Understanding different monetary representations calls for assignment and reconciliation. Anticipating future consequences calls for supported demand and resource relationships. Learning from differences calls for comparable accounts and a separate inquiry into causes. To find a way to deliver within budget or earn a target return, develop and compare alternative ways to do the work. Making this knowledge effective calls for an appropriate use of information in participants' work.

These families explain the pattern boundaries. MA.1 develops the resource and cost model; capacity and shared assignments merit independent entries in MA.2 and MA.3 because they can be unresolved even when the surrounding model is adequate. MA.4 connects views through events and balances. MA.5 constructs an outlook, while MA.6 prevents that outlook from silently becoming a target or authorization. MA.7 explains differences. MA.8 handles the time and population relations that a single period or average customer can conceal. MA.9 concerns information in an action arrangement. MA.10 concerns the economic construction of an activity arrangement. Each can begin from adequate results supplied by the others.

The separation matters in practice. More accurate multiplication cannot recover a missing setup. A reconciled variance cannot establish its cause. A forecast cannot authorize a resource request. A target cost cannot supply a design. A better design cannot make an inappropriate performance attribution fair. These are different missing contributions, not stages that every case must traverse.

The families intersect broader professional work without requiring duplicate methods. Pricing needs an adequate offer and market account as well as economic consequences. A make-or-buy choice needs feasible provision and exchange terms. An investment needs a usable project design, cash consequences and financial valuation. Management Accounting's contribution changes with each use; the financial, engineering or operating decision retains its own criteria and authority. Internal assignments and transfer charges may support a legitimate account while their effects on joint behavior require MA.9. A tax transfer-price judgement has a different governing basis.

A stable simple report is adequate when it preserves the distinctions its use needs. A detailed activity model, forecasting system or wider organizational change earns its effort through a consequential improvement in the receiving work. A new result can also require a new decomposition: a maintained service may replace a unit-sale model with linked installed-base, intervention and obligation accounts. Preserve adequate parts, but derive the revised connection from the activity rather than forcing the new question into the old report.

## MA.Reference:6 - Sources, qualifications and changed conditions

Internal and externally required accounts serve different uses. An account must retain capacity thresholds and the acquisition or scale assumptions that change its resource and monetary consequences. Changing an expectation is distinct from deciding about resources. Cost models remain useful when their meaning fits the receiving decision. Revenue uncertainty calls for warranted scenarios; unit economics, ROI and ROMI need their actual definitions and cannot be treated as interchangeable labels.

IMA's managerial-cost-model guidance contributes resource dependencies and a use-driven choice of model detail. Bragg and Caspari supply historical constraint-accounting cases that expose the difference between assigned cost, capacity and changed payments. The relevant TameFlow capacity distinctions are used with adequate OPS operating results; elapsed flow time alone does not identify the constraint.

[Kaplan and Anderson][TDABC] price time against practical capacity. This lets us compare work at a common rate and identify the cost of unused time separately. [ACCA on transfer pricing][TRANSFER] asks what a division will do when it treats its internal charge as the cost of one more unit. Read those results together in MA.2–MA.3. Charging all the unused time to current jobs can change what people order and hence how much time goes unused.

Bogsnes and the continuing Beyond Budgeting principles shape MA.5–MA.6's separation of expectation, ambition and resource allocation. The wider organizational proposal is an alternative whose value depends on the actual problem. Forecasting: Principles and Practice supplies the construction and qualification of missing forecast inputs in MA.5. ACCA's intermediate-account and life-cycle explanations support the changed-composition and product-time constructions in MA.7–MA.8. The customer-model sources used in MA.8 qualify population, horizon and continuation assumptions.

IMA's 2014 *Conceptual Framework for Managerial Costing* is a historical foundation for relating operational quantities to decision use. The 2023 *Global Management Accounting Principles* locates economic information in business models, resource allocation and management action. ACCA's target-costing explanation supplies the reverse question developed in MA.10: work back from a plausible selling price and the profit sought to the cost the product can bear. In MA.10, test whether changes in design, production and support can bring costs within that allowance and still give buyers reason to pay that price.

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

*What work would deliver the result? What does it consume, when and in which units? Which demand can we bound, and which would we have to measure? What can we use from existing provision? When would we have to obtain more? Which payments would change, which costs are we assigning and which differences matter to the decision?*

#### MA.1:4.1 - Begin with the missing explanation

State the work being considered, the relevant result and the period over which the model must answer. Use the recipient’s question to examine the existing account. Recover their judgement where the use or an assumption is still open. Identify any dependency the account cannot presently explain: the resources required for another order, the effect of a changed batch size, the cost of unused provision or some other concrete dependency.

Choose the evidence by the conclusion needed. To rule out a proposed order, check whether even the least work needed on a common resource exceeds its usable supply. The obstacle can also differ from one way of serving the order to another. In that case show what excludes each way. A lower bound on use within a required window can exclude a route if it exceeds the usable supply there (§5.1).

To establish feasibility, find an authorized way to serve the order throughout the promised conditions. If the route can be chosen later, establish who can tell which permitted route to use and still finish the work in time. For a resource whose only remaining limit is a quantity within a given window, an upper bound on the chosen plan's demand no greater than the usable quantity settles that constraint. Where timing within the window matters, obtain the schedule as well.

For actual consumption, use an adequate direct observation or establish which route was taken where it affects the amount. For a reusable product-cost account, cover the routes and variation its users need. A ledger category identifies recorded money. The method, units and conditions of the work explain its resource use.

#### MA.1:4.2 - Recover outputs and resource dependencies

Identify the accepted outputs and the intermediate results that materially consume resources. Recover setups, attempts, rework, inspection and handling where their resource demands differ. Which event consumes the resource? Which earns acceptance? Which incurs a charge, and when is payment due? Relate the counts, including unsuccessful attempts. The charge can change while the work stays the same (§5.3).

**What drives consumption?** Start at the output whose cost matters. For completed work, follow its record back to the people, materials and services used. For a first order, trace the proposed operations with the provider, including what would have to be set up, repeated or checked. Then follow one of those resources forward. Which other outputs use it? At what point does another output call for another issue of material, a fresh preparation or another visit? For example, compare two orders with the same output but different numbers of batches, attempts or visits. Compare the operations and supply terms to see which change called for the extra event. Use records and the performers’ accounts where its occurrence or cause remains in doubt. A cost driver is useful here if it explains the change in use we need to predict.

If you need to estimate a quantity per event from records, match the resource issues or occupied intervals to occurrences under comparable conditions. Where preparation is measured, deduct it and divide the recurring use by the positive count of events. What if only totals are known? Suppose each batch takes the same preparation and each attempt the same further amount. Compare two batches with different counts. The difference in use divided by the difference in counts gives use per attempt, since preparation cancels. Deduct the resulting use for all attempts in one batch to find preparation. Try the result on another mix. When the number of preparations stays in fixed proportion to the count of attempts, several explanations can fit. On that same mix, scaling both counts together scales the total just as far, even if you cannot split it. For the proposed batch size, bound the resource use across the explanations that still fit. If they support the same advice and the grounds it needs, give that advice with its limits. Where the difference matters, seek work records, process evidence or a trial that separates them.

For each resource, determine how much one performance uses, how many performances are needed and which preparations they share. When amounts in the same unit add, count each separate use and add each common use once. For a fixed preparation and a constant amount per attempt this gives

> Required quantity = preparation quantity + number of attempts × quantity per attempt.

Establish which changes in output, grouping or conditions would alter those quantities. When actual use overlaps or the next requirement depends on an earlier outcome, reconstruct which uses occur together and which recur. Use a table, interval, threshold or conditional rule where needed. Retain the conditions under which each relation holds (§§5.1, 5.3).

One performance can serve several orders only if its result meets each requirement and can be used by each recipient in time. Retain the work of adapting and delivering it to each. Use [OPS.11.2][OPS] for a disputed sharing decision. Group the demands that the same plan places on the same provision before pricing any thresholds. Check separately what the supplier counts. A common test can save rig time and still incur two certificate fees.

Establish the reason for the relationship. Engineering knowledge, applicable terms and observations of the process can support different parts of it. Mark an estimate as an estimate and retain the assumption that makes it usable. An association can support a prediction while leaving open which operations would change when the order changes. If that difference matters, investigate what consumes the resource or return the missing dependency (§§5.1, 5.3).

If the calculation is familiar but you cannot relate its quantities to the account being constructed, use [FPF B.1.5.EW][EW] to locate the missing modeling operation. Obtain that contribution or learn to perform it before relying on the calculation. Greater arithmetic precision does not recover an omitted resource dependency.

#### MA.1:4.3 - Keep resource quantities and supplied capacity distinct

Recover what each resource must provide. For how long is it occupied, when is attendance required and how much time elapses? Determine each quantity from the work that calls for it (§5.1).

Try exchanging two resources within a proposed group. Would the substitution change the capability, consumption or payment the question turns on? Separate them if that difference would be lost. Use a pool while the grouping preserves those answers, including when several demands occur together (§5.1).

For a pool that supplies work to others, identify what each draws from the pool. Choose an output unit in which equal amounts make comparable demands on the pool for the question at hand (§5.1). Match the inputs to that output over the same period. Separate the cost of keeping the pool available from the inputs consumed by each use. Trace direct purchases straight to the order where possible. If a supporting team serves several pools, trace the service units each receives, value them at the rate for that service and pass on each amount once, keeping any cost of sustaining the team as a whole visible. Reconcile what went to the work and what remains with the original amounts. A pool can be adequate for pricing time even when scheduling still depends on which particular resource can do the work.

Compare demand with the supplied capacity for the required time window. Retain commitments to other work, unavailable time and protected reserve. At what point would extra demand change what has to be supplied? Keep those thresholds visible. Obtain an operating answer when feasibility, the constraint or the schedule is unresolved. [MA.2](#ma2---explain-the-cost-and-use-of-capacity) deepens the account when the meaning or cost of capacity itself needs explanation.

#### MA.1:4.4 - Attach the relevant monetary meanings

Connect resource quantities to money through the applicable relationship. For each amount that could be misread, make clear whether it is:

- consumption valued for the account,
- the payment required to supply or obtain a resource,
- a payment at a particular time, or
- an assigned share under an allocation convention.

**How should we value consumption?** For material issued from stock, apply the stores valuation rule to the quantity issued. Where the question concerns only the payment or use, that valuation may be unnecessary. For a decision to replace what we use, obtain the quantity and price of the replacement actually triggered. For a scarce item that cannot be replaced in time, identify the best available use forgone. State the alternative against which the loss was calculated. Counting a forgone receipt again after comparing the two complete plans would double the loss.

For the cost of making a resource available, choose the capacity basis in MA.2 §4.4. For an input consumed in proportion to the work, use the quantity per unit of output and the value per unit of input. Add the results only for distinct contributions on compatible bases. Keep the purchase terms alongside this calculation. A price per unit of use can be a useful internal standard even when a supplier sells whole packs.

A supplied resource can be consumed without another payment in the period. Conversely, obtaining a block may require paying for more capacity than the work consumes. Apply the charging rule to the provision in each alternative, including minima, credits and fees for changing the order. When only a tariff changes, reprice the same work and provision first. [Can we still finance it on time](https://fpf.tools/FIN.2:4.2)? Would we now choose another way to obtain the capacity? Recalculate demand for any changed plan.

Preserve the horizon. Which payments are already settled? Which capabilities would otherwise serve other work? Could present consumption make replenishment or a later increase in provision necessary? Find out what triggers the next supply decision, when it takes effect and who can make it (§§5.1–5.2).

When a shared assignment is the unresolved issue, use [MA.3](#ma3---assign-shared-costs-for-the-stated-use). When management, reporting and cash amounts appear inconsistent, use [MA.4](#ma4---reconcile-operating-reporting-and-cash-accounts). These are separate questions that can also be answered from adequate existing accounts.

#### MA.1:4.5 - Choose the detail that can change the answer

Ask which plausible differences could change feasibility, a payment threshold, the comparison or the assurance needed for this use. Split a resource group or obtain another observation when such a difference is concealed. Preserve a justified range when all values in it support the same relevant conclusion.

**Would refining the estimate change the decision?** Take a single pool of interchangeable units, a fixed quantity already secured and a limited number of identical extra blocks. Suppose only the total matters within the window. Find the [number of blocks needed](https://fpf.tools/MA.2:4.3) and compare it with the number available.

Try both ends of the supported demand range. The required number cannot fall as demand rises. If both ends require the same attainable number, that settles the quantity for the whole range (§5.1). If even the lower end exceeds supply including available additions, that rules out this provision. If the answers differ, check which values could actually occur. To guarantee cover in advance, [find a booking that covers every demand still possible](https://fpf.tools/MA.5:4.3). Would a more precise estimate reach the buyer in time to change that booking? To determine what a particular order needs, seek the missing distinction, change the arrangement or report the remaining alternatives. A change in timing, qualification, price or the cost of errors can still call for finer evidence.

This stopping rule applies to the stated use. A model sufficient for one order can be inadequate for a pricing policy, capital decision or assurance claim with a longer horizon. Reuse the established relations, then deepen only the part the new use needs. [FPF C.11.DUA][DUA] supplies the broader inquiry decision when the value of further information is itself disputed.

#### MA.1:4.6 - Return a model someone can use

Return the quantities and dependencies together with the conditions needed to interpret them. A short table can be enough. Make an unresolved premise visible at the point where it changes the result: required qualification, available block, rework rate, supplier terms or another specific issue.

For an operating option, supply the resource and monetary consequences to OPS.14. That method compares options, considers displacement and tests timing and funding. A favorable difference is a result of the comparison under its premises; building the model does not authorize the work or supply missing capacity.

Retain the observations worth reusing and the conditions that would reopen the account. Actual use of a different process, changed terms or a new demand range can require a revision.

When the design itself is unresolved, the model also identifies relationships that participants could change: accepted work to attempts, components to assembly, demand to provision blocks, or service conditions to later support. Distinguish the currently supported relationship from a proposed one. Return these design questions to MA.10 rather than substituting a desired cost for a resource quantity. Once an alternative changes the work or terms, reconstruct the affected relationships here; a model of the previous arrangement does not establish the new one.

### MA.1:5 - Archetypal Grounding

#### MA.1:5.1 - A test order below reported average cost

A test service considers an order for 100 accepted units at 12 currency units each. Its standard report assigns an average cost of 15 per unit. The manager first needs the resource model; the comparison follows from it. The following is a constructed case with supplied operating and contractual facts.

First suppose the only available window has five rig-hours. Every authorised route needs at least six for setup. That excludes the order in that window even before counting processing (§4.1). Now consider a different window.

The resource owner supplies an adequate schedule, qualification and reserve account. There are 20 uncommitted usable rig-hours in the required window. Exactly one additional contiguous ten-hour block can be obtained for 240, subject to booking. Setup requires six to nine rig-hours, followed by 0.2 rig-hours per processed unit. One successful attempt per accepted unit is assumed.

The work requires 14 qualified staff-hours; 16 usable hours are available and pay is unchanged. Materials for this order must be bought now at 2 per unit. A supplier charges 1 per processed unit. Only this rig is qualified. We cannot pool it with an idle rig that lacks the test capability. Nor must a technician attend throughout processing (§4.3). The sales value alone would tell us neither the rig time nor the attendance. Use §4.2 to calculate rig-hours as setup hours plus attempts times hours per attempt.

**Where did 0.2 come from?** Suppose two earlier runs of the same test occupied the rig for 16 and 18 hours. The log shows six hours of preparation in each and 50 and 60 attempts respectively. That leaves 10 and 12 hours of processing. Each gives 0.2 hour per attempt. The test cycle takes twelve minutes, and the rig is free after the last cycle. Dividing 16 by 50 would also spread a preparation over the attempts. Using that rate for 100 attempts predicts 32 hours. With one six-hour preparation we need only 26. With two such batches of 50 we really would need 32 (§4.2).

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

After using the 20 existing hours, the shortfall ranges from six to nine. Dividing either end by ten and rounding up gives one. Measuring setup to the minute cannot change that booking (§4.5). At eleven hours of setup, demand would be **31 hours**. A second block would cover the additional quantity but only one is available. If setup could take anywhere from nine to eleven hours, ask whether it can be kept to ten or less before relying on the booking. Failed attempts, changed staff qualifications or different supplier terms can reopen other parts of the account.

#### MA.1:5.2 - A faster method with unchanged wages

A repair method reduces salaried technician attendance from six hours to four for one job. The two released hours become usable capability if the schedule and qualification allow their use. Pay this week remains unchanged. The saved hours could also affect the next staffing decision (§4.4).

The model returns the two-hour reduction and the unchanged payment. If another valuable job can use the released time, OPS.14 can compare the resulting options. If no work is displaced and no payment changes, the model provides no current cash saving. For a later staffing question, construct the relevant demand and supply relationship over that later horizon. Similarly, material taken from stock may have been paid for last month. The storekeeper checks what else needs it and whether using it now triggers a replacement order. The old invoice still records the same payment.

Suppose instead that the repair draws two clips from stock carried at 3 each. This account records 6 of material used. Only one clip would remain, below the reorder point of two. If that triggers the only purchase in the period, one pack of ten at 40, the buyer now needs 40 on the due date. The next order that draws a clip may require no payment at all. For a longer comparison find when we would have bought the pack anyway and account for the stock left on each path.

#### MA.1:5.3 - Correct arithmetic in an incomplete resource account

Return to the test order with a nine-hour setup. Suppose obtaining 100 accepted units now requires 20 additional unsuccessful attempts. Each of the 120 attempts occupies the rig for 0.2 hours, and there is no extra setup. Counting only accepted units gives 9 + 100 × 0.2 = 29 hours; retaining every attempt gives **9 + 120 × 0.2 = 33 hours**. The supplied 30 hours are insufficient. For that work the supplier would charge 120 at one per attempt or 100 at one per accepted unit (§4.2). Under the actual per-attempt rule, include all 120 in the proposed payment comparison. Neither price supplies the missing three hours.

While doing that multiplication, the accountant is deriving rig demand and constructing the order's resource account. Start with the number of accepted units the order calls for. Count every attempt that uses the rig to produce them, including the failures. A colleague may supply the process relationship when the accountant cannot establish it; the accountant still needs to understand how that contribution affects the model. Repeating multiplication exercises would not supply the missing relationship.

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
5. Reconstruct any requested consumption value with the quantities, rates and bases available to the recipient. Do amounts traced through a pool, its unused provision and any residual reconcile without duplicating direct purchases? Where payments, dates or allocations matter, trace each to its own event and rule (§4.4).
6. The chosen detail preserves the consequential variation, and the returned result names any premise still needed by its recipient.

A plausible entry cue establishes a reason to inspect the account. These questions assess the model and its warranted use; observing consumption, obtaining a resource and achieving the business result require their own evidence.

### MA.1:8 - Common Anti-Patterns and How to Avoid Them

**Rejecting an order from the average-cost multiplication alone.** Recover what changes when the order is undertaken, including the capacity and payment conditions. Keep the original report's meaning available.

**Valuing every released hour as an avoided wage payment.** State the released capability and the action, if any, that changes payment or displaced work. An unchanged salary cannot be saved merely by assigning it fewer hours.

**Refining a harmless decimal while concealing a threshold.** Preserve the supply block or qualification boundary first. Meet any separate measurement duty. For further detail, consider what the uncertainty could change in the conclusion or its grounds (§4.5).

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

A transaction count can suffice where the use per transaction is stable. Where orders use different amounts of time, [Kaplan and Anderson’s time-driven activity-based costing][TDABC] estimates the time from features of the transaction and prices it against practical capacity. Sections 4.2–4.4 retain that construction where time explains use. A range of use can settle a purchase if the whole range calls for the same obtainable provision (§4.5). When grouping work differently could change how often you prepare it, estimate preparation separately from recurring use (§4.2). For repeated decisions, weigh the gain against gathering and maintaining the data. Price the service by what the supplier actually charges for.

Bragg's *Throughput Accounting* (2007), printed pp.44–47 and 84–86, supplies historical examples and assumptions behind short-run comparisons. The pattern retains their attention to changed payments and capacity, while including supplier charges, setup supply and other changed flows when actual terms require them. Caspari and Caspari's *Management Dynamics* (2004), printed pp.1–11, supplies the counterexample in which local time reduction need not improve the constrained system or reduce wages. These sources inform the returned quantities and the faster-method case.

Reconsider the model when observed work, relevant terms or the receiving use defeats its dependency, capacity or detail assumptions.

### MA.1:12 - Relations

[OPS.14][OPS] consumes adequate resource quantities, monetary consequences and conditions for its incremental comparison. The relevant OPS capacity and scheduling methods supply an unresolved operating result. [OPS.15][OPS] supplies operating-account definitions and source events where those are missing.

MA.2 explains capacity use and its cost; MA.3 resolves shared assignment; MA.4 reconciles differing accounts. MA.5 can reuse the dependencies in a forecast, MA.7 in a variance explanation and MA.8 in a cohort or product account. Each is entered for its own unresolved question.

[FPF C.16][MEAS] supplies measurement discipline when a quantity's meaning or evidence is disputed. Use [C.11.DUA §4.2](https://fpf.tools/C.11.DUA:4.2) to decide how to meet an inquiry requirement or whether more information would be worth obtaining for the decision or its justification.

### MA.1:End

## MA.2 - Explain the Cost and Use of Capacity

**Type:** Architectural

**Status:** Stable

### MA.2:0 - Use this when

Use this pattern when paid capacity, used capacity and apparently idle capacity have been treated as the same thing. A proposed efficiency saving, staff reduction or extra workload often exposes the difference.

Use the account to explain a payment, determine how much work the resource can support or assess a proposed change. The terms of a paid shift may already settle its price. A promise about the same shift can depend on who may call on it and how soon it can be made available. If a unit cost rises when a team works faster, reconstruct the rate and follow the cost of unused time (§4.4).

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

Use the operating account for availability, commitments and reserve when the conclusion depends on them. A fixed charge can already be settled by the terms of supply and evidence that the charge has fallen due ([§5](https://fpf.tools/MA.2:5)).

#### MA.2:4.2 - Explain the supplied, used and unused portions

Reconcile supplied time by counting each interval once. Establish what happened in it when use matters. A reservation also says who can call on the resource and with what notice. Is other work allowed while the reservation stands? Can it be interrupted, the resource released in time for a call and the other work still completed on its promised terms? Check both promises without adding the hours of the reservation to the work done during them ([§5](https://fpf.tools/MA.2:5)).

To explain apparent idleness, match an unused interval to the requests then waiting, the skills and equipment available and any reservation or minimum purchase. Check which requests could actually have been served then. It may reflect demand variation, a necessary skill mix, downtime, a minimum supplier block or inadequate demand. If the cause is in dispute, say what remains unresolved.

**How much more could we promise before we know the demand?** Start with a single pool of hours under our control in one period. Name the obligations and whose call takes priority. Suppose the hours are interchangeable and total time is the only remaining limit. Keep one workable plan for meeting our existing obligations. Include the bookings needed before we learn the load. The buyer must be able to make those choices on the information available then (MA.10 §4.2.1). For each of a finite, nonempty set of possible situations, subtract everything that plan needs from the hours available. Protect required reserves, counting the same hour only once. How much of the remainder could we commit in advance if the new work takes a fixed time and changes nothing else?

Take the **smallest remainder**. This is the most we can guarantee under that plan. Any larger commitment fails in at least one situation. That amount fits in all of them. Do the same for a proposed change, including the work of making it. If the new plan cannot meet existing obligations, [locate its shortfalls](https://fpf.tools/MA.10:4.2.1) first. Otherwise subtract the old minimum from the new one. This is the change in what we can guarantee. Different situations may set the two limits ([§5](https://fpf.tools/MA.2:5)).

**Where would cutting work help?** Compare two feasible plans with the same supply and rights. Pair the workloads that can arise under the same outside conditions, including changes in use. If several responses remain possible, keep all the relevant pairs. In each situation find how much the old remainder exceeds the old guaranteed amount. That much time is already free there above the guarantee. To raise the guarantee by `g` hours, the reduction in hours needed in that situation must be at least `g` minus that excess. The saving plus that excess must cover the increase, and any amount beyond it can stay free. If the excess is greater than `g`, work in that situation can grow by up to the excess minus `g`. Each situation must pass, including any in which the old plan had no time to spare above its guarantee.

**Must the extra hours come from savings alone?** Suppose the recipient wants `g` extra hours while keeping every hour the old plan would have left free in each situation. The new remainder must exceed the old one by at least `g` in **each** situation. This is a stricter test wherever the old plan left more than its guaranteed amount ([§5](https://fpf.tools/MA.2:5)). When the offer [changes demand](https://fpf.tools/ECO.10:4.2) or who may call on the resource, establish the [loads the offer would bring](https://fpf.tools/Management.Reference:4.1) before promising it. If supply or rights change, compare the remainders afresh. To establish that **no previous plan** could support the order, [rule out every previously available arrangement](https://fpf.tools/MA.10:4.2.1), including a change of schedule.

#### MA.2:4.3 - Connect a capacity change to a supply action

Ask what action would change resource supply and on what terms. Recover notice periods, minimum blocks, alternative uses and consequential payments for the stated horizon.

A saved hour can be used elsewhere if capability and scheduling permit it. A payment saving requires an avoided or reduced payment within the stated horizon. A smaller assigned share of unchanged payroll establishes neither.

When the last available hour has competing uses, compare the best attainable alternatives with and without the claim on it. Include the receipts lost and payments avoided on displaced work. If the work can move or a replacement can be hired, include that alternative with the cost and timing of the change. Use [OPS.14][OPS] where the comparison is unresolved. For a package of hours, repeat the comparison for the package. The first hour may displace nothing and the last may cost a whole order.

**How many blocks must we keep or buy?** Take one pool of interchangeable units in one window. Suppose only the total matters, each whole block adds the same positive amount of usable capacity and the work and all other supply stay the same as we vary the number of blocks. Fix the plan and the situations one booking must cover. Set aside the blocks under review.

In each situation subtract the capacity that would remain **in that situation** from the load the plan must serve. A surplus leaves a shortfall of zero. If the remaining capacity is fixed, subtract it once from the greatest load, or from the least upper bound on loads if that is finite but never reached. Take any positive difference. If the remaining capacity varies, a lower load can leave a larger shortfall.

If there is a **greatest shortfall**, divide it by the usable amount per block and round up. That many blocks cover every shortfall if available. With a positive greatest shortfall, one fewer would fail where the gap is greatest. With no shortfall we need no blocks for capacity. If there is no greatest shortfall, try an upper bound. If shortfalls are unbounded, no finite booking covers them. For a finite least upper bound, divide by the capacity per block and round up as before. One fewer block, when the count is positive, would provide less than that bound and so could not cover every shortfall. A looser bound can still establish sufficient cover. To claim a positive minimum, establish also that one fewer would fail in a possible situation. The bound itself need never occur.

Compare the number of blocks already booked with a count shown to cover the work. If we booked at least that many, our capacity is sufficient even if we release the excess above that count. If we booked fewer, buying the difference would suffice. When the count is the proven minimum for this plan, the difference gives the fewest extra blocks we need or the most we can release. Apply contractual minima, check availability and cancellation terms, then compare the payments ([§5](https://fpf.tools/MA.2:5)). If the buyer can act on a later report, repeat the calculation for the situations consistent with each reply. If the report could be late, do the same for no reply by the booking or cancellation deadline. Include what we must secure first to make those later choices available ([MA.10 §4.2.1](https://fpf.tools/MA.10:4.2.1)). Where blocks add different amounts or compete for supply, test the obtainable combinations. [MA.1](#ma1---build-the-resource-consumption-and-cost-model) supplies the demand model and [MA.1 §4.5](https://fpf.tools/MA.1:4.5) shows when bounds suffice.

Check what replaces a charge that disappears. A supplier may charge for actual use and for the unused balance of a reservation. At the same unit rate, releasing one reserved hour of work then moves the charge from use to the unused balance. Releasing the reservation too can avoid it. Compare the invoices including any cancellation fee and any later commitment needed to restore cover.

#### MA.2:4.4 - Return the capacity and monetary account

**What explains the cost per hour?** Match the period’s cost of supplying a pool to the capacity it buys. Separate inputs incurred with actual work. Choose the denominator for the question. If the shift price is all we need, stop at the terms and the event that incurred the charge.

- For the price per scheduled hour, divide the fixed cost by the scheduled hours bought. Trace paid losses of availability separately if the buyer needs to know what became of those hours.
- To compare the time different jobs use at a common rate, estimate what the pool can ordinarily deliver. Allow for normal breaks, maintenance and other time unavailable for that work. Check records of sustainable operation at high demand. A quiet month may tell us little about this **practical capacity**. Keep exceptional losses visible. Divide the cost of keeping the pool available by this capacity. Multiply by the hours each job occupies. At the same rate, account for the remaining hours, distinguishing protection from other unused time. With this denominator the cost of normal unavailability is already spread over the practical hours.
- To recover the whole amount from this period’s jobs in proportion to use, divide by actual hours used. With a fixed positive bill, a fall in use raises this rate even if every job requires the same effort as before. If the report uses only productive hours, establish which work qualifies and show whose charges now absorb the cost of other occupied time, such as rework. With no use there are no hours to carry the bill. Keep the amount with the service or use another agreed basis (MA.3).

Use a positive denominator in each calculation. Where actual use exceeds estimated practical capacity, check overtime, the interval records and the capacity estimate before interpreting a negative balance. Keep standby rights visible even if other work filled the time. If a recipient pays separately for standby, reconcile the charges to the same supply cost before claiming recovery.

To explain a change on a consistent basis, first apply the earlier rate to the new hours (MA.7). At that rate the difference from the old amount follows from use. Repricing those same hours at the new rate gives the rest. Check the cost and the denominator behind the rate before attributing the change to a supplier or a team. Return the requested amount and the conditions that support it.

Supply the supported quantities and payment conditions to OPS for the capacity or incremental decision. Keep uncertainty about the operating reserve separate from uncertainty about a supplier's terms.

### MA.2:5 - Archetypal Grounding

**What do we know from payment?** Under [§4.1](https://fpf.tools/MA.2:4.1) a completed shift payable at a fixed 1,000 costs 1,000 even if use of its two reserve hours was never recorded. May we promise two hours of work in the same reserve on the next shift? Staff can do work they are allowed and able to interrupt if the call can still be served and the other work can wait. We cannot promise two uninterrupted hours in that time if a call can cut them short ([§4.2](https://fpf.tools/MA.2:4.2)).

**Which change affects the payment?** A service purchases 100 scheduled qualified staff-hours for 2,400 in a period. An adequate supplied operating account identifies 20 hours unavailable for the service, 50 used on service work, 10 held idle as justified reserve and 20 otherwise unused usable hours. The account reconciles **20 + 50 + 10 + 20 = 100**.

The price per scheduled hour is 2,400 / 100 = **24**. Suppose the twenty unavailable hours are normal breaks and training, and the remaining eighty are the practical capacity for this service. At **30** per practical hour, the jobs use 1,500 of capacity, the idle reserve accounts for 300 and the other unused hours for 600. That accounts for 2,400. Charging the whole bill to the fifty hours worked instead gives **48** per hour (§4.4).

A faster method delivers the same work in 48 hours. Pay remains 2,400. At 30, the cost of capacity used falls by 60 to 1,440 and the cost of the other unused time rises to 660. Under full recovery the rate **rises to 50**. At the previous rate of 48 the jobs would carry 2,304. The rate increase adds back 96. No money has been released. Whether the two hours can be used elsewhere depends on the schedule.

Consider an extra request under the original arrangement, before the method change. It needs 25 hours in the same window. The supplied operating account permits ordinary commitment of only the 20 unused hours while retaining the reserve. A feasible additional block of 20 hours costs 500 under the supplied terms. The model returns the five-hour gap and the block's payment, or the question whether OPS should change the reserve or option. The existing reserve stays protected unless the operating decision changes it. Cutting five service hours without taking the order would leave the original 2,400 due. Adding five hours beyond the unused 20 incurs the block charge if we take the order on the stated plan ([§4.3](https://fpf.tools/MA.2:4.3)). If blocks are sold as 20 scheduled hours but only 4 are usable for this service in the period, one such block cannot fill the five-hour gap. With two such blocks available and no further constraint, we need two. Use the hours we can actually deploy. Conversely, suppose we have the 20 free hours plus two cancellable blocks of ten usable hours each. With no other constraints, a new order taking 29 hours lets us drop one block. An order taking 31 requires both. Each fits the initial 40 (§4.3).

**What if the five hours displace another job?** Plan the next period with the same 25-hour request, twenty hours free and the same block price. Suppose five of the fifty planned service hours belong to one job we may turn down. On that job we would collect 460 and pay 110 for material. Giving it up would cost 350 of contribution. If the only other way to accept the request is to buy the block for 500, giving up the job costs 150 less, with all else equal. If we have already promised that job, withdrawing it may be outside our choices altogether (§4.3).

**What can we promise before we know the demand?** For a comparison under [§4.2](https://fpf.tools/MA.2:4.2), suppose the service has two possible loads in a working week, the period of supply. In a week of routine work the plan leaves those 20 hours free after reserve. With urgent work it leaves only 12. A proposed change saves four hours in an urgent week but takes six extra hours in a routine week, all other claims and supply unchanged. The remainders become 14 hours in the routine week and 16 in the urgent week. With hours interchangeable we can raise the advance offer from 12 to 14. The routine week had eight hours above the old guarantee. It can absorb six more hours of work **and** the two additional hours promised. We could not promise two hours out of savings alone. In that week there was no saving.

**What if supply changes with demand?** Under another contract we have booked three blocks of five usable hours each. Only the total hours matter. We can cancel whole blocks for a full refund by noon. After noon we pay in full for all the blocks we kept. The only possibilities for the period are 40 hours of work with 38 hours available apart from the blocks, or 35 with 28. The shortfalls are 2 and 7 hours. If we must decide before learning which applies, keep two blocks and cancel one ([§4.3](https://fpf.tools/MA.2:4.3)). One block leaves two hours uncovered in the second case. Three would cover a gap of twelve hours obtained by pairing 40 with 28, a combination we never face. If the buyer learns that the first case applies in time to act by noon, we can cancel two. A report after noon leaves the bill unchanged.

### MA.2:6 - Bias-Annotation

A high-utilization target can conceal the value of protective capacity; the label “reserve” can conceal unnecessary provision. Examine whether the service needs the reserve and what would happen if it were reduced.

The period account does not establish a long-run staffing result. A later horizon can change demand, terms and the feasible supply action.

### MA.2:7 - Conformance Checklist

What settles the recipient’s question about the specified resource and period? Check a payment against its terms and a total of supplied time against distinct intervals. Where the same interval is reserved and partly occupied, examine both facts for a capacity claim. For an additional commitment, check who may release the resource, how quickly and which promises still hold after an interruption. If the plan changes, what limits the amount we could promise in advance under each plan? Does the recipient need the extra time guaranteed by the plan or the saving guaranteed in each situation?

For one booking, have we matched each load to the capacity available with it? Which shortfall determines the purchase? Could the buyer release another block by the cutoff while covering all the work still possible? What refund or further charge would follow?

For a rate, use the denominator and charges shown to the recipient to reconcile the cost of the time supplied. Where does the rate already absorb unavailability? Which occupied or unused hours carry the rest (§4.4)? Which charge, alternative use or entitlement would change if the work stopped?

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

The selected line combines resource-based managerial costing with the distinction between productive, protective and excess capacity discussed in Tendon and Doiron's *Tame your Work Flow* (2020), chapter 7. In the operating account, a claim about the protection a reserve affords needs grounds for that protection. A fixed shift charge can be known from the terms of supply. Elapsed flow time alone does not identify a constrained resource. In [Amazon RDS capacity reservations](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/capacity-reservations.pricing-billing.html), a matching running instance incurs its own charge. The reservation charge covers the unused portion. Check both portions before counting a saving from stopping an instance (§4.3). Other suppliers can charge differently.

In the historical fixture example in Caspari and Caspari's *Management Dynamics* (2004), a fixture transfers work between stations: it saves five minutes per unit at one station but adds two at the station that limits production. Total processing time falls from 55 to 52 minutes, while wages remain unchanged. When demand uses the limiting station's capacity, increasing its work from 25 to 27 minutes per unit reduces possible output. These contributions inform §§4.2–4.3 and the released-hours example.

[IMA’s comparison of costing models][IMA2019] distinguishes capacity bases and the visibility of idle cost. [Kaplan and Anderson][TDABC] estimate the cost per time unit at practical capacity. Section 4.4 uses that denominator to compare consumption at a common rate. It also retains the paid-hours calculation for buying time and the actual-use calculation for a full charge. Whether we can release any money depends on the supply terms in §4.3.

[EPRI on effective load-carrying capability](https://msites.epri.com/resource-adequacy/resource-acredidation/resource-accreditation-methods) asks how much load a power system can add while maintaining a specified level of adequacy. Section 4.2 borrows the question about extra load. It works out the increase for two plans that must meet every specified demand, rather than matching a given risk of shortage.

Reconciling one resource pool exposes distinctions a utilization percentage hides. Supply the detail the account requires, including any prescribed observations. For optional tracking, weigh what a sharper distinction in capability or timing could add to the explanation or the decision against the work it would take. Reopen the account when those conditions or the supply terms change.

### MA.2:12 - Relations

MA.1 supplies resource demand. MA.3 uses adequate pool meanings for shared assignment; MA.4 reconciles monetary views. OPS supplies constraint, reserve, schedule and capacity decisions and consumes this account's supported quantities.

### MA.2:End

## MA.3 - Assign Shared Costs for the Stated Use

**Type:** Architectural

**Status:** Stable

### MA.3:0 - Use this when

Use this pattern when a shared cost must be assigned to products, customers or units, or when an assigned amount is being interpreted as something its recipient caused or can avoid.

For a shared-cost assignment, return the requested charges under the applicable source pool and rule. For a claim that a payment will disappear if one activity stops, establish what the provider’s terms and resource decisions would actually change. A full allocation is due when the recipient needs charges for the whole pool. When the rule itself is open, design the charges for what recipients must decide and test which terms they could accept together (§4.3).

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

*Whose work used what? Which amount must we explain or divide? What follows from use, and where do the terms or a convention determine a charge? What would each party still pay after a change? Could a group obtain the same service for less? What would still be owed by those who stay?*

#### MA.3:4.1 - Establish the receiving purpose and source total

Start with the decision and the amount in question. For an avoidable payment, trace what would be due with and without the proposed change, including the period over which existing terms continue. To assign a charge, identify the rule, source pool, period and resource meaning relevant to that assignment (§5).

Separate pools where their cost behaviour or accounting treatment matters. To distribute an entire pool, reconcile its total and account for any residual. For an individual charge, identify what triggers it and how the governing rule sets its amount. Obtain the facts the calculation actually needs.

#### MA.3:4.2 - Trace what the evidence supports

Trace consumption to each recipient when the question or charging rule uses consumption. If the charge depends solely on membership and the agreed rate, establish those facts. Use MA.1 for missing resource dependencies and MA.2 for a disputed supply or capacity meaning.

Retain joint or sustaining costs at the level their explanation supports when the purpose allows it. An allocation basis that tracks a recipient's size can distribute a total consistently. To establish consumption, match the actual services or issues to the recipient. Try varying the proposed basis while keeping the recipient’s use fixed, then varying use at the same value of the basis. Would the assigned share still track what you meant to charge for (§5)?

#### MA.3:4.3 - Make a necessary convention explicit

When the receiving purpose requires distribution beyond supported tracing, select or obtain the rule appropriate to that purpose. State the basis and why it is usable here. An applicable agreement or reporting rule may determine it. For a proportional rule, remove any amounts already charged directly. Multiply the remaining amount to distribute by each recipient’s share of the agreed base. Use the same recipients, dates and units in the denominator. If the agreed base totals zero, use an agreed fallback or leave the amount unassigned. If values are missing, first seek the records or an estimate permitted by the rule. For a charge per service unit use the agreed rate and that recipient’s count. This can leave a balance even with all the charges correct.

**Must the next request bear a share of past commitments?** If recipients decide whether to order more, find the change in the whole account an extra request would cause. A charge per use can reflect extra materials or outside processing. If a fixed bill must also be recovered, try a separate periodic charge for access based on rights reserved or another agreed basis. Hold that charge fixed for the decision it is meant to leave open. Show when it can be revised. Dividing the same bill by current usage instead makes one recipient’s charge depend on what others request.

Test two changes. Hold other users’ choices fixed and change one request. How does the requester’s charge change? What does the organization gain or lose? Then work out which responses are open to other users and recompute the charges and shared costs with those responses. Use evidence of their choices for claims about what they actually do. A charge that encourages useful orders in slack periods can encourage overbooking when a new block is needed or a valuable job is displaced. Try a reservation charge, a limit or a separate choice about the block. If payment depends on reported hours, compare requests, service records and reports. A fall in reported hours can leave use unchanged. To set a transfer price, compare the buyer’s and supplier’s alternatives in [MA.9 §4.0](https://fpf.tools/MA.9:4.0). Check the consequences of the rule in practice.

For a report required on another basis, apply its rule and reconcile the total separately. For a proposed change show what each rule transfers at unchanged use, then recalculate use and payment under the responses it encourages. Return the proposal and its effects to whoever requested them. If a decision is sought, make sure those considering the terms have what they need to decide. Identify whose agreement would put it into effect and seek it when due. For a charge already governed by an applicable rule, the rule and facts can settle the amount.

**Could several recipients pay less by leaving together?** At the time they could leave, identify the charges they would escape under the current terms and what support they could keep. Compare those charges with the full additional cost of obtaining equivalent service elsewhere. Suppose the members can redistribute payments freely in time, compensating any member who would otherwise lose and giving each a positive part of any saving. Then any strictly positive group saving can benefit every member. Transfers among members cancel in the total, so without such a saving they cannot all gain this way.

One such exit suffices to show that the current terms allow it. To rule it out, compare each group that could leave with its available alternatives. For a new division, subtract any amount each group would still owe on exit from its bill to find what it would escape. With the free sharing in §4.3, to rule out a strict saving for every member, require the amount escaped to be no greater than the additional cost of any equivalent replacement they could obtain on the same basis. A lower bound on every such cost can suffice. Where payments must be in whole units, check how much each could receive (ECO.11 §4.3). One costly quote need not be the cheapest. Combine those limits with the total to recover and any restrictions on individual charges. With two members who can each escape their whole charge, subtract one member’s outside cost from the bill. The other must contribute at least that much. Keep any minimum charges as well. Check their joint option too (§5).

[ECO.11 §4.3](https://fpf.tools/ECO.11:4.3) shows how to find a division for a fixed bill with divisible nonnegative charges that members could avoid in full and fixed outside costs. If exit leaves charges behind, compare the part each group can actually escape. If other parties’ responses affect its options, establish those effects before fixing a limit. For restricted transfers or differences in service, use [ECO.11 §4.2](https://fpf.tools/ECO.11:4.2). A tie leaves departure possible. Check which obligations and costs would remain with those who stay and repeat the comparison at renewal. A reporting rule can still serve its purpose when the participants need different terms.

Apply the rule consistently to the defined source total and recipients. Retain rounding, excluded items or residuals where they affect reconciliation. Distinguish a change in the total from a change in its assignment.

Where plausible rules could change a consequential interpretation, show that sensitivity or return the disputed rule.

#### MA.3:4.4 - Return the assignment with its warranted interpretation

Return the amount or bound the recipient asked for, how it was established and the period it covers. For an assignment, show which part follows from traced use and which follows from a convention. For a full distribution, include its reconciliation to the source total.

If someone proposes an avoidance or closure conclusion, identify which payments or opportunities that claim concerns. An unchanged contract can settle the question about one charge. Use MA.1–MA.2 and OPS.14 when the full decision depends on further changes. MA.9 examines the assignment's behavioral consequences when they are the unresolved question.

### MA.3:5 - Archetypal Grounding

A shared support arrangement costs 1,200 per period. Its supplied terms keep the payment unchanged if either segment closes during this horizon. A required internal charge is proportional to observed support hours, six for A and four for B. The agreed assignment is therefore **720 to A and 480 to B**. Under §§4.1–4.3 the observed hours settle usage and the rule assigns the bill. With the revenues below as sales values, that basis would assign 1,200 × 900 / 1,600 = 675 to A and 525 to B without changing the hours. For a flat connection charge per member we would need the membership and rate instead.

**What does A see on the next request?** Suppose an extra support hour would bring A a benefit of 30. It would fit within unused capacity, displace nothing and leave all outside payments unchanged. With B still using four hours, A’s charge would rise from 720 to 1,200 × 7 / 11, about 764. The extra charge exceeds the benefit. B would pay correspondingly less. If A decides on its own result after charges, it has a reason to decline. Fixing access charges of 720 and 480 for this period lets A keep the benefit of ordering. If an extra outside fee of 4 arises only with that hour, charging it to A leaves a benefit of 26. The agreement would need revision if another call forced a costly expansion (§4.3).

**What would closing A save?** Return to the original six and four hours without the extra request. A has revenue 900 and other avoidable payments of 300. B has revenue 700 and other avoidable payments of 200. After the shared assignment, A shows **−120** and B **20**. Together they show **−100**.

If A closes and all other conditions remain unchanged, the group loses its 600 contribution while the shared payment remains 1,200. B's remaining account is **700 − 200 − 1,200 = −700**. The assigned loss of 120 did not identify a 720 payment saving.

If a permitted supply change instead avoids 300 of the shared payment in the relevant horizon, include that changed amount. The comparison now differs by **−600 + 300 = −300**, under the stated remaining premises. Use OPS.14 to make the choice with any further displacement, timing and feasibility consequences. Reallocating the same 1,200 does not supply this change.

**Can the same split keep the participants together at renewal?** Suppose A and B can now contract jointly without the incumbent and avoid all 1,200. They can get equivalent support elsewhere for 1,100 including the changeover. With freely transferable payments they could pay 670 and 430, saving 50 each against 720 and 480. Any split covering the old bill still leaves a joint saving of 100. Renaming the internal charges cannot remove it. Return to §4.3 to reconsider the price or service. This alternative at renewal leaves the earlier calculation for closing A during the original term intact.

Suppose the incumbent cuts the renewal bill to **1,080**. Either segment alone can leave without further payment. The least costs for equivalent service are 620 for A, 490 for B and 1,100 for both, including switching and any effects of the other party’s response. A’s charge must be at most 620. To cover the bill with B paying at most 490, A must pay at least 590. The six-to-four rule would charge A 648. A split of **600 and 480** covers the bill within both limits. Leaving together would cost 20 more. Neither member can save by leaving alone. The two cannot both save by leaving together. The parties still decide whether to renew.

### MA.3:6 - Bias-Annotation

A recipient can prefer a driver that lowers its charge. An analyst can prefer measurable activity even when it poorly explains the resource pool. Show the purpose of the assignment and the evidence for its driver.

### MA.3:7 - Conformance Checklist

For a charge, use the period, rule and facts available to the recipient to derive the amount or show what is still missing (§§4.1–3). For a full distribution, do the assigned amounts and explicit residuals reconcile to the pool?

From the proposed rule and terms available to each party, trace who could approve it and what each would pay at unchanged use and on one more request. How would those choices affect the shared service (§4.3)? Several rules can reconcile to the same total and leave different incentives to report or request work. If the terms must withstand joint exit, can one division recover the amount and meet all applicable group limits at the decision in question?

For a question about an avoidable payment, does its amount or a sufficient bound follow from the change in the relevant terms and work? Making a decision about closing a whole activity can require additional consequences.

### MA.3:8 - Common Anti-Patterns and How to Avoid Them

**Saving an allocated share by deleting its recipient.** Compare payments with and without the activity over the same period. For a closure decision, include receipts and opportunities gained or lost (§4.4).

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

[ACCA on transfer pricing][TRANSFER] distinguishes a charge for additional work from a periodic transfer to cover fixed costs and discusses contribution lost at a constraint. In §4.3 the periodic charge stays fixed while the recipient chooses the next request. If that request also changes the periodic charge, include both effects. Use [ECO.11](https://fpf.tools/ECO.11) for the further problem of recovering the total when groups can leave. Its test of transferable savings needs equivalent service and feasible compensation. An internal reporting allocation need meet such a test only if it governs that choice.

The adaptation retains an allocation when the receiving purpose needs it, while withholding an unsupported avoidance interpretation. In the segment example, compare the contribution lost on closure with any shared payment that can be avoided. The assigned charge alone gives neither amount. Reopen the assignment when its purpose, source pool, consumption evidence or applicable rule changes.

### MA.3:12 - Relations

MA.1–MA.2 supply consumption and capacity meanings. MA.4 reconciles different accounts; MA.7 explains a changed assignment or cost; MA.9 examines resulting incentives. OPS.14 uses actual incremental consequences for the operating comparison. ECO.11 supplies the comparison of group alternatives and terms for staying together.

### MA.3:End

## MA.4 - Reconcile Operating, Reporting and Cash Accounts

**Type:** Architectural

**Status:** Stable

### MA.4:0 - Use this when

Use this pattern when the same work seems to produce incompatible profit, inventory or cash results in different accounts. Start with the figures that seem to disagree and what each is meant to tell you. If you already know which difference matters to a decision or interpretation, start there.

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

A sufficient source account can supply aggregate movements. Reconstruct individual events where aggregation hides the disputed term. When comparing books, identify whose position each entry describes, even if another party keeps the books. Trace the entries through the recognition rules to what each party gave, received, came to owe or became entitled to. A purchase and a sale can describe one exchange. One order can cover several deliveries. Match the parties, subject, quantities and timing across the accounts, allowing for partial performance and different dates of recognition. If several matches fit, check whether the reconciliation changes with the match (ADM.4, FDM.4). Resolve the identity where it matters or is itself in question.

For an ordinary purchase, production and credit-sale account, begin with these relationships:

| Balance | Movement through the period |
| --- | --- |
| Inventory | Opening inventory + eligible purchases or production cost − cost consumed or sold = closing inventory |
| Receivables | Opening receivables + recognized credit sales − customer settlements = closing receivables |
| Payables | Opening payables + purchases or resource supply on credit − supplier settlements = closing payables |

Use each account's recognition and valuation rules to fill the terms. Physical production can be the same in two views while the cost admitted to inventory differs. Carry opening inventory on the corresponding view's basis and apply its rule for identifying the cost released when goods are sold. Purchases, consumption and payment are separate events; equating them would erase the difference being explained.

Extend the movement account when other events occur. A write-down changes inventory without buying or selling units. A customer advance may create a liability before revenue is earned. An equipment purchase, depreciation or financing transaction needs its own balance and flow treatment. Obtain that treatment from the responsible reporting or financial practice. If a gap remains, compare the opening amounts and movements by kind against the source records. Follow a difference down to the transaction and check its date, scope and valuation under each policy. Leave an unexplained amount open.

#### MA.4:4.3 - Derive the connection between the views

Construct the result under each view from the common events and that view's rules. Then explain how its opening and closing balances connect the recognized flows to settlements.

Suppose we have only the ordinary inventory, sale and supplier events above. Each settlement is in cash. Collections equal revenue less the increase in receivables. Resource costs acquired during the period equal costs recognized in the result plus the increase in inventory. Total payments to suppliers in the period equal the cost of resources acquired in the period less the increase in payables. This includes settlements of opening payables. Combining these relationships gives:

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

Follow one period’s production, sales and payments to see why the internal result, reported profit and net cash movement differ.

In this example a manufacturer starts the period with no inventory, receivables or payables. Consider only the transactions described here. The manufacturer produces 100 units at a total cost of 500. During the period it pays 200 for materials and 300 for production resources. It sells 60 units at 10 each and recognizes revenue of 600 under the supplied policy. Customers pay 400 during the period and still owe 200 at the end.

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

Separate work already included from work still to be estimated. For requested deliveries, begin with booked work due in the period that is expected to remain due. Add requests still expected for that period, including additional orders from customers who have already booked. Check amendments and replacements against the bookings they change. If the supplied forecast already covers all requests, adding the booked quantity counts it twice. To forecast completed deliveries, follow both contributions through the feasible service arrangement for the same period.

Construct the missing component from evidence suited to it. Comparable history can supply a simple benchmark, such as the average further orders received after the same cutoff when demand conditions are stable. Compare like populations and horizons; a seasonal series needs a relevant seasonal comparison, and a changed offer or sales channel can defeat an old average. Judgment can incorporate information absent from that history, but name the changed condition and how it affects the quantity. A specialist forecast can be used directly when its population, cutoff, horizon and assumptions fit.

Begin with the simplest supported forecast that answers the receiving question. Compare added complexity against that benchmark on observations not used to fit or choose the model when predictive accuracy is the claimed gain. Obtain a forecasting method or specialist contribution where estimation requires it. A few teaching observations, an attractive fit or three labeled scenarios do not establish predictive calibration.

Keep observed facts, commitments, estimates and proposed actions distinguishable. State whether a precise statistical claim reports a mean, quantile or another defined quantity. A central planning scenario is not automatically an expected value. Where the evidence supports only a conditional scenario, preserve that qualification instead of presenting the scenario as an evidenced expectation.

#### MA.5:4.3 - Carry the outlook through work and monetary accounts

Derive attempts, setups, processing and resource demand from the forecast outputs and mix (MA.1). The mix can change demand at the same total output. Include work already due exactly once, even if the forecast already includes the bookings. Count each shared performance once and add competing loads before testing a common supply threshold (MA.2). At the forecast date, what is already booked, which changes are still open and what would the buyer know in time to make them?

For each response under consideration, find the provision ordered, the work delivered and the capacity paid for but left unused. The buyer must make the same booking wherever the buyer cannot yet tell the situations apart. For a guarantee, [keep one plan](https://fpf.tools/MA.10:4.2.1) covering every possibility left at each decision. For an outlook, use the response supported by the evidence or show the consequences of each open decision. Price what the buyer commits to on each path. Check whether use adds to the reservation charge or reduces the unused balance billed separately.

**What can we still change by revising the order?** Compare the remaining payments if we keep it, change it or cancel it. Include the notice date, credits, fees and any replacement needed. A smaller quantity used can reduce the cost charged to jobs while leaving the whole payment due (MA.2 §4.4). Carry the difference into the forecast on the dates it actually affects.

For a workload or capacity threshold, the quantities can suffice. For a monetary outlook follow purchases, production, delivery, recognition and settlement separately (MA.4). Begin with the opening balances. Add receipts of materials to stock and subtract issues, allowing for losses and returns. Carry eligible unused materials at the applicable value. Add newly recognized obligations to opening payables, then deduct settlements and credits. Keep the due dates of outstanding amounts. Do the corresponding calculation for customer balances. Collection of an opening receivable adds cash without another sale. For a cash forecast, place each receipt and payment on its date under the conditions being considered. To estimate the expected amount collected by a date, count what has come in by then in each case and average those amounts using the probabilities in §4.4. Placing the whole receipt on the average collection date can give a different answer. Producing goods for later delivery can require paying for materials before recognizing a sale.

Carry each closing balance into the next period. Where decisions depend on what remains available, keep prior commitments against those balances visible. Reconcile any MA.3 assignment needed for a report without treating it as another payment.

Where provision falls short, forecast what can actually be delivered, what remains due and what the terms then require. An approved purchase may settle which response to expect if the buyer can still obtain it. When implementing a supply change, obtain the authority it requires. MA.6 separates a possible response, a request for authority and the arrangement in force.

#### MA.5:4.4 - Retain uncertainty that matters to the forecast or the response

Use a range, scenarios or a supported probabilistic model according to the question and available evidence. Keep jointly possible values together when their dependence matters to what you can forecast or do. For an expected block payment, weight the amounts by the probabilities of joint demand, supply and purchase conditions. Crossing a threshold at the mean load can give a different answer. For a payment due before demand becomes known, check the whole amount due then (§5.2 and MA-E4).

Vary uncertain inputs together as the evidence permits. Trace what changes in the requested quantity, the grounds for the forecast or a response still open to the recipient. A forecast need not specify every contingency to reveal a decisive capacity threshold. If a material input cannot be estimated adequately, state the conditional conclusion or identify the question the missing input leaves open.

Represent uncertainty in forecast revenue and receipts at the detail needed for their use. State which conclusions the available evidence supports.

#### MA.5:4.5 - Return the forecast and usable response conditions

Supply the quantities, timing and assumptions in a form the recipient can use. If a decision is at issue, identify the relevant condition, such as workload beyond usable capacity or a payment before available funding.

The forecast does not authorize that response. When a response is commissioned, use the responsible operating or financial decision method. When payment feasibility is the question, connect the selected flows to the payer’s resources at the relevant dates, including other obligations and only transfers that can reach it in time.

#### MA.5:4.6 - Update from changed conditions and learn from outcomes

Revise the affected assumptions when new evidence or an actual decision changes them. Preserve the earlier forecast at the level needed to explain the change or learn from it; do not overwrite its premises and then claim it predicted the result.

When comparing with actual outcomes, distinguish changed external conditions, estimation error, bias and actions taken in response. Action taken in response to a forecast can prevent the adverse outcome it describes and explain a numerical difference. This does not by itself prove the forecasting model was accurate. Compare the prediction with observations made under the forecast conditions. If the response changed them, compare separately any quantities it left unaffected. To assess the original prediction about an outcome the response changed, seek comparable occasions with the assumed response. State any limit that leaves the prediction untested.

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

At 120 requests, the base arrangement can deliver **112 units**, since (38 − 10) / 0.25 = 112. If the service uses all those hours and the 112 units are accepted, the stated purchasing and settlement terms give 336 for materials, 120 for base provision and 1,120 in sales and receipts. With the additional block obtained and all 120 units accepted, materials cost 360, resource payments total 200 and accepted sales bring 1,200 on day 30. Buying materials for all 120 while delivering 112 would still cost 360 for materials. If eight units of material remain unused, with no opening stock, losses or other movements and a carrying value of 3 each, the closing material balance is **24**. Establish separately whether the eight unfilled requests carry forward.

If twenty of the 100 units instead require 0.50 hour while eighty still require 0.25, demand becomes 10 + 20 × 0.50 + 80 × 0.25 = **40 hours**. Unchanged total volume therefore crosses the same supply threshold. To forecast the block payment, also establish who decides and when. If a block must be reserved in advance to guarantee service, it costs 80 even when demand is low. When the still-available block is bought after the signal, expected payment is 80 times the probability of purchase. If the rule requires buying one block whenever the qualifying demand crosses the threshold and in no other case, use the probability of that threshold event. These unweighted scenarios leave that probability open.

**When did we learn of the change?** Suppose the 100 ordinary requests fall to 96 before we order, and all 96 are made and accepted. Resource demand becomes **34 hours**, materials **288** and sales **960**. The base payment remains 120. Updating every amount by four percent would wrongly reduce that payment.

Now suppose we had to order materials for 100 in advance, payable on day 1. We can add to this order on day 1 but cannot reduce it. If we also booked the block without refund to cover the high case, the same 96 deliveries would leave day-1 payments of **300 + 120 + 80 = 500**. On the stock assumptions above, four units worth 12 remain in materials. With the 960 collected on day 30, cash grows by 460 from these flows. Under different terms we can cancel the block before day 1 for 20 payable on day 1. If we know in time that only 96 ordinary units are due, cancellation saves 60. Cancelling does nothing to the materials already bought. To rely on that saving, establish who may cancel and when the supplier needs notice.

If the team instead obtains extra capacity in response to the high scenario, the revised forecast includes that decision under the terms on which the capacity was obtained. Later outcomes are compared with the conditions of each forecast.

### MA.5:6 - Bias-Annotation

People may conceal an adverse outlook when reporting it threatens a target or future resources. Separate the meanings through MA.6 and inspect the incentives through MA.9 when needed.

A modeler can also mistake abundant historical data for stable future behavior. Changed product mix or supply terms can invalidate a precise extrapolation.

### MA.5:7 - Conformance Checklist

Does the forecast answer for the requested quantity, cutoff and horizon? If it informs a decision, will it reach the recipient in time? Check that the demand inputs refer to the right population without duplication, that the relevant resource or cash consequences follow under the assumed decisions, and that any uncertainty which could change the conclusion is visible. Identify what new evidence would warrant an update. If the order changes, use what the reader can establish about the date of notice and the terms then in force. Keep commitments that still bind and recalculate deliveries and the movements in stocks, bills and cash (§4.3).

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

A simple forecast can suffice while its assumptions hold and it answers the question. Use scenarios to show how plausible changes affect the outlook or call for different responses. Before adding a more detailed predictive model, establish what it could improve in the forecast, its justification or a decision that relies on it, and whether the evidence and the gain warrant the extra work (§§4.1–4.2).

### MA.5:11 - SoTA-Echoing

The selected line uses Bogsnes's *Implementing Beyond Budgeting*, second edition (2016), printed pp.159–166: forecasts describe expected consequences, should be timely and actionable, and can use scenarios where a point number conceals uncertainty. The current [Beyond Budgeting principles][BB] retain a lean forecasting process distinct from targets and resource allocation.

This changes §§4.1–4.6 by tying horizon and detail to use and preserving responses when learning from outcomes. The pattern qualifies the source's strong external-versus-internal accuracy distinction: intervention changes what comparison is warranted; it does not prohibit evaluating a specified conditional forecast.

Hyndman and Athanasopoulos, *Forecasting: Principles and Practice*, third edition, develops the complementary construction: [chapter 6](https://otexts.com/fpp3/judgmental.html) relates judgment to available data and information, [§6.5](https://otexts.com/fpp3/scenarios.html) builds scenarios from drivers and their interactions, and [§5.8](https://otexts.com/fpp3/accuracy.html) separates fitting from accuracy on held-out observations. §§4.2–4.4 apply these distinctions to the accounting population and its resource consequences. The purpose separation in Beyond Budgeting does not itself supply a demand predictor.

Where provision changes in steps, compare the resources needed for the forecast mix with what each available arrangement can supply in time (§4.3). Under which circumstances would the buyer have to commit to more, and what payment would follow? Reopen the affected construction when the response horizon, demand basis, dependencies or relevant uncertainty changes. A forecast of payments also needs evidence of the response. Section 4.3 applies the distinction between early and later choices in MA.10 §4.2.1 to the buyer. A sound estimate of demand can coexist with a wrong payment forecast if it assumes a cancellation the buyer can no longer make.

### MA.5:12 - Relations

MA.1–MA.4 supply resource and account construction. MA.6 separates forecast, target and resource decisions; MA.7 explains differences; MA.8 supplies cohort or product assumptions. Those responsible for operating and financial decisions can use the forecast in their respective work.

### MA.5:End

## MA.6 - Separate Forecasts, Targets and Resource Requests

**Type:** Architectural

**Status:** Stable

### MA.6:0 - Use this when

Use this pattern when you need to distinguish who expects what, who sets a target, who requests resources and who can commit them. One number may be doing several of these jobs. Negotiation can then make the expected outlook hard to see.

The pattern governs the connected meanings and uses of forecasts, targets and requested or authorized resources. It returns distinguishable accounts and the gap or decision they expose.

Keep an adequate existing separation.

### MA.6:1 - Problem frame

Follow the figure to each decision that uses it. What does it let the participant making that decision do? Evidence supports an expectation, an aim directs the work, a request seeks provision and a grant lets someone commit resources within its terms. The same figure can serve several purposes if each has its own grounds.

When the amounts differ, compare them on the same basis to see whether to reconsider an action, an ambition or the provision. Forcing agreement can hide that choice.

### MA.6:2 - Problem

When a forecast is also a bargaining position, its author has reasons to bias it. A ceiling can then be mistaken for an expectation, or an ambitious target for a feasible operating plan.

The task is to distinguish the meanings and keep their consequential relationships visible.

### MA.6:3 - Forces

Management needs coordination and legitimate resource control. Forecasters need to report an unwelcome expectation without automatically changing a target or losing needed options.

These accounts can use different horizons and revision rules. Their comparison requires an adequate common basis where the difference matters.

### MA.6:4 - Solution

#### MA.6:4.1 - Recover each number's actual use

Ask what the number is meant to do: describe an expectation, set an ambition, request resources or record an authorization. Identify the relevant participant, period, quantity and assumptions.

Follow the figure into the work. Look for the assumptions behind an estimate, the result someone aims to achieve, the resources sought in a request or the act authorizing someone to commit them. Check each use you find separately. A document called “forecast” can contain a negotiated spending envelope; a budget can legitimately contain several distinct accounts.

#### MA.6:4.2 - Give the meanings their own revision and decision rules

Construct the forecast from adequate evidence and assumptions through MA.5. Use [OPS.21](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons) when the responsible management practice needs to construct the operating aim, target or comparison; reuse a sufficient supplied basis. Use the resource decision already in force. If the commission requires a new decision, take it to those authorized to make it, with [OPS.13](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops13---align-commitments-resources-and-service-outcomes) for supported service commitments and [OPS.19](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops19---reconcile-simultaneous-operating-work-across-cases-and-scales) when contributions compete for shared provision. State how each result is revised and who can make the relevant decision.

**What should the request buy?** Start with what must be covered, including when the organization will know which work is due. Compare the provision already secured with the additional rights needed on each plan. Use MA.2 to cost an advance reservation, a purchase after a signal or a right to choose later on agreed terms. Show the commitment due now, any later amount the buyer may have to incur and the dates of payment. How much authority is being sought, who could grant it and what has already been approved? A supported forecast of average spending can be smaller than the authority needed for a purchase that must go through in full.

Check what the authorization actually limits. If it caps commitments, subtract commitments already charged to it, restoring amounts only as the rule permits. If it caps payments in a period, charge each payment against that period. An unused balance can still be restricted to a different purpose. Whom does the grant authorise to order the supply, and who may change the order? If one party approves and another places it, find what must reach the second in time. Check what the supplier has agreed to provide. A revised forecast by itself grants no authority. If an existing decision allows the buyer to order when a forecast reaches a threshold, check its trigger and limits. Otherwise take the proposed change to those entitled to decide it.

A small table can hold the separate figures. When a proposed arrangement fails, is the missing step a change in the grant, a timely order, or the supply itself?

#### MA.6:4.3 - Explain the consequential gaps

Put comparable quantities on an adequate common basis. Use MA.1–MA.2 when a workload target must be translated into resource capability and payments.

Ask which difference the recipient needs. A comparison of expected demand with usable provision can end with their difference in the requested units.

To forecast unserved requests, establish which requests fall due in each relevant situation and how many will be fulfilled in their windows under the specified or reasonably expected operating response. Subtract that number from the requests due. Physical capacity places an upper bound on service and a lower bound on the number left. If the response remains open, return conditional counts or justified bounds. For an expected count, weight the shortfalls by the supported probabilities of the joint demand, supply and response conditions. If the expected numbers due and fulfilled from that same demand are already supported, subtract the second from the first. Each case contributes the same difference either way. Expected capacity may include time that nobody uses.

Keep the expectation on its evidential basis. If a change of action or provision is being considered, forecast what follows under that change and leave the current forecast available. When the required result has no supported activity arrangement, MA.10 develops alternatives across the offer, work and provision. An economic allowance can direct that search; it does not create attainable cost reductions or usable capacity.

When the business plan starts with required earnings, trace the revenue needed to earn them back to orders, terms and collections. [Who can still refuse](https://fpf.tools/STR.8:4.1)? Preserve the required revenue as a condition on the plan. To forecast it, seek evidence of those parties’ choices. Vary only the threshold for a bonus. If that would change the number reported with no change in demand evidence, how could the forecaster report an unwelcome estimate in time for the [decision on the goal](https://fpf.tools/GOALS.1:4.2)?

#### MA.6:4.4 - Return the connected accounts and required decision

Return the comparison or forecast the recipient commissioned. If the difference calls for a choice within that commission, show the available actions and who can choose. If an existing arrangement supplies the response, use its actual terms. Preserve the original assumptions when a subsequent choice changes the outlook.

Trace an adverse estimate through the reporting rules, fields and deadlines to the resource decision. Can it reach the decision maker without being replaced by a target or a ceiling? To establish what each participant actually reported and used, compare earlier estimates, submissions and decisions. Seek further evidence where their use remains in question. MA.9 constructs a missing information-use arrangement and examines persistent behavioral effects; the responsible organizational practice supplies a wider change in management arrangements.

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

**What must the buyer be able to commit?** Take the equally likely demands of 100 and 130. An extra block for twenty units would bring 110 to 130. Suppose the supplier offers it for 180 before demand is known, payable next month without refund. Suppose management wants guaranteed cover and this is the only way to obtain it. The buyer needs permission to commit 180 now. A commitment ceiling of 200 with 50 already committed leaves only 150. We need 30 more under that ceiling and must check the full 180 against next month’s payment provision. The service target of 120 changes neither calculation.

Now suppose the supplier guarantees the same block at the same price after the orders arrive, with no fee for waiting. The buyer would order only at 130. If this response is authorized and carried out, expected additional payment falls to 90. The buyer still needs authority for 180 in the high case. If that approval must be sought then and may arrive too late, the guarantee remains open. Retain the demand forecast while exploring conditional approval or earlier booking.

The response can matter even with fixed demand and enough capacity. Suppose all 100 requests could be served on time. In one operating condition the team releases only full batches of 30 before the deadline. In the other condition it also releases the last ten in time. If each condition occurs with probability one half and the team follows this rule, the unserved counts of zero and ten give an expectation of five. If all 100 are served in both conditions, the expectation is zero.

### MA.6:6 - Bias-Annotation

A reformer may assume that removing a budget label removes the incentive to bias numbers. Observe the actual uses and consequences; old bargaining behavior can persist in a newly named forecast.

A controller may interpret separation as loss of control. Distinguishing an expectation from authorization makes the existing control more explicit.

### MA.6:7 - Conformance Checklist

Check each number’s use, period, unit and assumptions. Does the comparison answer the stated question? For expected unserved work, check the demand due, the service expected under the operating response, and how the resulting shortfalls were weighted. If only maximum attainable service is known, state the bound it supports. For a resource change, establish the applicable revision rule and decision authority. Can the buyer commit the whole amount when required, and what provision has actually been secured?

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

Compare the ambition with expected demand and usable provision. Who can revise the target, change the operating response or grant the request? In §4.2 we also price the right to respond. A rolling forecast can make the need visible in time while leaving permission to commit the money unresolved. A conventional budget can supply that permission when its scope and revision rules fit. Reopen the arrangement if the uses merge again, for example when a target becomes the only forecast anyone can report. A change of organization may call for a wider method.

### MA.6:12 - Relations

MA.5 constructs the expectation. MA.1–MA.2 translate workload into adequate resource quantities. MA.9 examines behavioral effects. [OPS.21](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons) constructs operating aims and comparisons; [OPS.22](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops22---interpret-operating-performance-and-decide-the-response) interprets later performance. OPS.13 and OPS.19 establish supported promises and compatible provision with the actual holders of the decisions. Organization Change Engineering supplies a needed change in authority or consequences and its realization.

### MA.6:End

## MA.7 - Explain a Cost or Margin Difference

**Type:** Architectural

**Status:** Stable

### MA.7:0 - Use this when

Use this pattern to explain a difference in cost, margin or another account, or to decide how to respond. Differences between components can offset one another even when the totals agree. Start with the values to compare and the question about them before attributing a change to performance.

The pattern governs an explanation of an accounting difference. It returns a comparable basis, an adequate decomposition and supported or unresolved explanations of the causes that matter.

Use an adequate existing explanation directly. A small immaterial difference need not trigger a wider investigation unless another obligation requires it.

### MA.7:1 - Problem frame

A period's material cost can rise because more units were produced, the mix changed, more material was consumed per accepted unit or the price changed. A margin can also change because of recognition, shared assignment or capacity use.

An arithmetic decomposition helps locate the difference. It does not by itself establish why the quantities changed or which participant could have acted differently.

### MA.7:2 - Problem

Calling every adverse difference “inefficiency” can direct action at the wrong cause. Comparing unlike periods or definitions can create a variance that has no performance meaning.

A decomposition with many small terms can also hide the consequential explanation. Recover the comparison. Which components do you need to explain, and what difference could their causes make to the account you give or the action you take?

### MA.7:3 - Forces

Management wants an early explanation. A provisional decomposition can be useful before causal evidence is complete, provided its status remains clear.

Several factors can interact, so the amount assigned to each arithmetic component can depend on the decomposition convention. A convenient order is usable for explanation when that convention is visible.

### MA.7:4 - Solution

#### MA.7:4.1 - Restore a comparable account

Identify the two values, their subjects, periods, units and purposes. Recover the definitions, recognition, valuation and allocation rules that produced them. Use MA.4 for a view difference and MA.3 for a changed assignment.

Separate a genuine work or price change from a changed measurement or account boundary. Keep an unresolved comparison problem visible before interpreting a variance as performance.

#### MA.7:4.2 - Construct the intermediate accounts

Reconstruct how each total was calculated on the comparable basis (§4.1). For cost, trace quantities and the terms that price them (MA.1, MA.3–MA.4). For margin, trace recognised revenue and the costs deducted. Starting with the first account, [change one factor at a time](https://fpf.tools/C.16.IR:4.4) to its value in the second, in a stated order. Recalculate the total at each step. Each adjacent difference gives the amount assigned to that change in this order (§3). Suppose the total depends only on which factors have changed. To check whether order matters for the amounts assigned, take two successive changes. Work out what the first would add before and after the other. The difference is the amount reassigned when you reverse them, since the total change is the same. Where all orders are available, any order can be reached by bringing one change at a time forward into its desired place. So if no neighbouring exchange at any stage shifts an amount, all orders agree.

**Which intermediate accounts can we reconstruct?** For product mix, start from planned quantities, requirements and prices.

1. **Volume.** Use a common activity unit or separate incompatible products. Hold planned requirements and prices fixed. Where the planned proportions are known, apply them to actual total output. A plan for zero units gives no proportions by itself. Can we price the resulting quantities under the rules for whole units and batches? If several mixes fit, check whether they give the same required subtotal (step 2). An agreed choice of mix can support a comparison on that assumption. If the volume step has no supported amount, go directly from the plan to the account for the actual mix in step 2 where that account is available. Report the combined change in volume and mix.
2. **Mix.** Substitute actual output by product. Before merging product lines, [could a different mix at this volume change a subtotal you need?](https://fpf.tools/Library.Reference:1.1.9) Equal planned cost per unit permits pooling for that linear cost subtotal. A particular material can still require separate quantities. Check the batch boundaries across the possible mixes even when shifting one order makes no difference. Retain the quantities needed to price the batches.
3. **Usage.** Insert actual consumption at planned prices. Compare it with requirements for the actual mix.
4. **Price.** Insert actual prices. Reconcile to actual cost and explain any residual, including changes of recognition or measurement.

Recalculate paid blocks, reserves and commitments at each step. A change of mix alone can cross a threshold even at fixed volume and equal planned unit costs. Keep unsupported separations open or combine stages. Replace a component by its detail only where needed, counting each amount once. Keep the original forecast. An account adjusted for actual volume and a later forecast answer separate questions.

#### MA.7:4.3 - Test the explanation behind the arithmetic

Ask what changed each consequential component. Compare operating evidence, terms and relevant conditions. Higher material use per accepted unit might follow a harder product mix, failed attempts, a measurement change or a process defect.

Distinguish association and assigned arithmetic effect from a supported causal explanation. If you still need an explanation to test, trace the figures back to the transactions or work they represent. Compare the steps or terms behind the two figures. Where they differ, try explaining how that difference could affect the amount. Could recording the same events differently produce it too? For each plausible explanation that matters to the finding, the response or its justification, work out what you would expect to see. Look for a point where those expectations differ and check it against operating records or observations. If evidence could disappear before the inquiry, find out what you are allowed and required to keep. Secure the evidence you need within those limits. If adequate evidence is unavailable, return the bounded uncertainty and the next observation or specialist result that could resolve it.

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

Now change actual consumption to **324** units of material on that same actual mix. At the reference price, consumption costs 972, so usage contributes 972 − 900 = **72**. Actual price gives 1,296 and a price component of **324**. The total difference is 1,296 − 600 = **696**, reconciled as 120 volume + 180 mix + 72 usage + 324 price. This settles the amount. To explain the extra 24 units of material, test competing explanations against evidence such as operating records (§4.3). The calculation alone establishes neither a defect nor responsibility for it.

If evidence supports a persistent move toward product B, MA.5 can update the future composition and its resource consequences. The earlier forecast remains available for learning. A different decomposition order can move interaction amounts between components, while the total and the need for causal evidence remain.

### MA.7:6 - Bias-Annotation

A manager can prefer an explanation outside their control; an evaluator can prefer one inside it. Test the explanations against the conditions and evidence in the case.

### MA.7:7 - Conformance Checklist

Check the subjects, periods and account rules used for the comparison. Do the consequential components reconcile to the total? Is the decomposition convention clear where it matters? Look for evidence beyond the arithmetic for each causal claim, and identify the next question when an explanation remains open.

A zero residual means the components account for the whole numerical difference under the model. What caused the difference can still be unknown.

### MA.7:8 - Common Anti-Patterns and How to Avoid Them

**Calling a usage variance waste before checking mix.** Apply the reference rules for consumption to the actual mix. Use quantities per product unit where they apply and account for shared setups and batch sizes (§4.2). Compare the predicted consumption with measured use and examine other explanations for any difference.

**Counting a variance and its subdivisions together.** Replace the parent component when the more detailed explanation is used.

**Assigning responsibility from the decomposition order.** Distinguish the arithmetic convention from evidence about cause and control.

**Balancing an unexplained residual into “efficiency”.** Keep the residual visible and investigate the missing relation.

### MA.7:9 - Consequences

The user can respond to a difference with a more specific question and can avoid mistaking account changes for operating performance. A provisional explanation can support useful inquiry.

The result may stop short of a causal conclusion. Carry out any required investigation. For additional work, [weigh what you could learn for the explanation or decision against the cost, delay and work displaced](https://fpf.tools/C.11.DUA:4.2).

### MA.7:10 - Architectural Rationale

Comparison, decomposition and explanation are separated because each can fail independently. An account can be comparable yet poorly decomposed, or perfectly decomposed yet causally misunderstood.

A routine variance report is sufficient when its definitions and explanations remain adequate. A more detailed resource model or further inquiry may be needed to distinguish causes even when the response is settled. If the question concerns only the amount, a reconciliation can suffice.

### MA.7:11 - SoTA-Echoing

The selected line combines resource-based accounting with explicit numerical decomposition and causal inquiry. Caspari and Caspari's opening fixture case supplies a historical reason to question local performance readings: a changed activity time can have a different consequence at the system constraint. MA.1 supplies the quantitative model. Use the inquiry method to identify records or observations that could distinguish rival explanations.

ACCA's [flexible-budget treatment](https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/budgeting1.html) develops the reference account at actual activity while retaining fixed and stepped behavior. Its [materials mix and yield treatment](https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/mat-yield.html) develops intermediate accounts and the relation of a variance to its subdivisions. That treatment concerns the mix of input materials; §5.2 applies the accounting construction to the mix of output products. The objects and reference requirements must remain explicit.

§§4.1–4.3 separate comparable values, the construction of arithmetic components and supported explanations. The intermediate accounts show how much of the difference comes from the change in output mix under the chosen convention. For the actual output mix, an overrun on one product may offset a saving on another, leaving zero net usage variance at reference prices. The calculation establishes the amounts. A claim about cause or responsibility needs further evidence. Reopen the explanation if a change in mix, definitions or operating evidence undermines the comparison or the proposed cause.

### MA.7:12 - Relations

MA.1–MA.4 supply model and account meanings. MA.5 consumes supported changed assumptions; MA.9 examines behavioral explanations. An established resource or demand change can also invalidate an activity design: MA.10 then reconstructs an economically supportable alternative. The arithmetic difference alone does not establish that such a redesign is needed. OPS.15 supplies event and observation definitions, and those responsible for the operating or financial decision use the relevant method to choose a response. C.11.DUA supports a disputed further-inquiry choice.

### MA.7:End

## MA.8 - Account for Customer and Product Economics Over Time

**Type:** Architectural

**Status:** Stable

### MA.8:0 - Use this when

Use this pattern when a current unit margin hides acquisition, later service, retention, returns or other consequential flows. Begin with the customer cohort or product use. What must the account explain? Is there a decision it must support?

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

#### MA.8:4.1 - Define the unit, population, observation date and any decision date

State whether the account concerns a customer, subscription, household, product, cohort or another justified unit. Define membership, the observation date and the horizon. Check what triggers each receipt, payment or call on a shared resource. Would different mixes of acquisition channels, customer tenures or levels of use give the same total count but different amounts or work due on a given date? Keep the distinctions needed for the answer (§§4.2–4.5).

Distinguish a prospective new customer from an existing one. Recover historical acquisition spending when explaining lifetime returns or a remaining obligation. For a continuation choice, identify the future receipts, payments or opportunities that choice can still change.

#### MA.8:4.2 - Construct the dated product or service account

Recover receipts, refunds, acquisition, service, support and other consequential flows with their timing and account meaning. Use MA.1–MA.4 for missing resource, capacity, shared-cost or reconciliation results.

For a product, trace the work from development and preparation through production, sale, service and withdrawal. Start from the operating plan and the events that create obligations: a sale may create a later warranty requirement, and stopping sales may leave support or closure work to perform. For each relevant event, obtain the resource quantity and the date it is needed. MA.1–MA.2 relate those demands to actual capacity and supply arrangements. Use FDM when the obligation or the event that can change it is unresolved.

Distinguish a commitment about future work from resource consumption, accounting recognition and payment. An early design choice can constrain later costs before those costs are incurred. A later service obligation can survive the sales period or sales cessation. Apply MA.4's account rules to obtain the reporting result, and its settlement movements to obtain the cash dates; neither result can be read from the physical sequence alone.

Keep each underlying event once in the whole account. A common resource payment may serve several product phases or products. MA.3 can assign it for a stated reporting purpose, but those assignments do not create additional payments. Preserve historical observations separately from conditional future quantities and obtain an adequate supply or obligation assumption where a missing event would change the account.

State whether a reported margin includes allocated costs, resource consumption values or incremental flows. Reuse it only for the use those meanings support.

#### MA.8:4.3 - Put cohort activity on calendar time

When renewals are observable, use the unit in the question. For a subscription renewal rate, count eligible subscriptions and those renewed. For a customer renewal rate, establish which customers qualify and what counts as renewal for each, especially when one customer holds several subscriptions. Count eligible customers once each and count how many of them renewed. For either unit, divide renewals counted on that basis by the eligible count if positive. With no eligible units the rate is undefined. For the final observed rate, establish the eligible population and its outcomes over the agreed window. For a threshold, a bound may suffice before the final rate is known. For a fixed, nonempty eligible population, count irrevocable renewals, then add every unresolved unit that might still renew to obtain the second count. Divide each count by the population size for a lower and an upper bound. Compare the threshold with both bounds. If they leave the verdict open, check which combinations of renewals are possible or obtain further evidence. Preserve age, channel or other group distinctions where pooling would change the result.

For a cohort followed until the first lapse, multiply each period's remaining population by the supplied or supported rate for its next renewal. For example, a 100-customer cohort at 80% and then 70% gives 80 and then 56 under the stated rates. For expected counts, consider a member chosen uniformly from the starting cohort. From each date to the next, estimate the probability of staying through the next renewal given that this member has stayed so far. If a member can lapse before the next renewal falls due, include that risk. Multiply these probabilities up to each date, then multiply by the starting count to estimate the expected number remaining. Once the probability of staying is zero, the count without a lapse stays zero. If the rates are the fractions that renew in a particular scenario, the calculation gives the counts in that scenario. With several scenarios, calculate those counts separately, counting zero where none remain, then average the counts using the scenario probabilities. An existing cohort begins with its current active population and tenure. Applying a new-customer lifetime formula to it would repeat time that has already passed. For the active population including customers who return, at each date add to those retained without a lapse the customers from this cohort who have returned and are still active. Count each customer once on that date. Keep the groups distinct where their future terms differ. Count each return separately if the question is how often customers come back.

Map each cohort's age to calendar dates before combining accounts. A cohort's month 1 may be another cohort's month 4. Put their service demand into the same calendar window, add the demands for each shared resource and only then apply that resource's supply threshold through MA.1–MA.2. For an indivisible block, use joint demand and the information available when reserving it (MA.5:4.3–4.4). To size a block, establish which renewed commitments could draw on it together. Expected renewals alone need not settle that question (§5.1). Place acquisition, service payments and receipts at their actual dates, which need not coincide. This obtains a shared resource and cash account without charging the same supply payment once per cohort.

Use an appropriate supplied forecast through MA.5 when behavior needs estimation beyond this account construction. The operation above translates qualified rates into quantities; it does not establish those rates or turn non-purchase into an observed termination.

#### MA.8:4.4 - Establish the continuation and scale assumptions

Use a model appropriate to the customer relationship. A subscription can provide an observable renewal or termination event. A customer who makes no purchase this month may merely be between purchases; treat their future activity with an adequate model for that setting.

Check which customers or subscriptions qualify for each comparison. To compare what groups contribute in a period, put their receipts and service on the same calendar (§4.3). To compare cohorts or channels at like ages, align the time since joining. To examine change with tenure, follow a cohort over comparable intervals and count the activity in question, including renewals where they occur. To assess expansion, compare the customers and provision the new scale would bring with those in the observations. If tenure, channel, scale and calendar conditions changed together, state which effects the observations leave open. A constant rate can be a supplied scenario assumption. An aggregate historical rate does not establish that it applies to every customer or future period.

Check how scale changes acquisition and resource supply. A larger audience may cost more to reach, while a new server, service team or warranty obligation can change the cost pattern.

#### MA.8:4.5 - Compare the whole account and the future change

Calculate the observed and conditional period results on the stated basis. Preserve the acquisition boundary, relevant survival or purchasing assumptions and timing. If a limited horizon is used, state what lies outside it; do not call a three-month total a complete lifetime value.

Which assumptions about retention, service intensity, refunds, collection, acquisition cost or a supply threshold matter to the account or the decision? Test plausible changes in those assumptions. A valuation use obtains the applicable discounting and risk treatment from the relevant financial method.

For a continuation or expansion choice, establish the future baseline without the proposed action, including obligations already created. Construct the alternative with its changed quantities, supply and obligations at the same dates. Subtract the baseline from the alternative to obtain the future difference. Historical development, acquisition or production can explain cumulative recovery without becoming an avoidable payment. An obligation common to both futures cancels from their difference but remains in each whole cash account.

Supply the qualified future differences to OPS.14 or the responsible financial practice. For liquidity, put unchanged obligations and other available receipts back into the dated account of the party that must pay. If funding comes from another participant, establish the conditions for that participant to provide it in time. Discounting, taxes, risk and financing require the applicable financial method.

Compare the whole product or customer account with the limits on funding and resources and with any return sought by those deciding whether to invest. Whose return matters to this decision, and which costs and receipts belong to that party? A shortfall can lead those setting the target to reconsider it. Check what changes the terms already allow and whose assent any further change needs. If a suitable alternative is still needed, use MA.10 to develop one with those who could change the offer or its provision. This can change the offer, population, service model or provision rather than merely improve a cost number. Rebuild the affected time and obligation account here. If an adequate alternative is already supplied, this account construction and the receiving comparison can suffice.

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

Suppose a proposed new cohort of 100 subscribers costs 35 per customer to acquire, contributes only 6 per active customer per month and has a supplied 60% monthly renewal scenario. Its corresponding three-month service flow is **600 + 360 + 216 = 1,176** against **3,500** acquisition, leaving **−2,324** on the same limited basis. Copying the earlier cohort's ratio would conceal the changed expansion conditions.

Suppose each renewal requires one place for the same full session. Exactly one of two customers renews. Now change the terms so they renew as a pair with probability one half and otherwise neither renews. The expected count is still one. Only the second arrangement needs two places to guarantee access.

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

Check the unit, population, observation date, horizon and accounting basis. For a decision, establish when it must be made. Match product phases or cohort ages to calendar dates. For a lifetime account, include development or acquisition and any later obligations on their own dates. For a choice made today, recover the future flows and constraints that differ between the alternatives. For renewals, does the recipient need a threshold result or the final rate? A count or bound can settle a threshold while the final rate still depends on outstanding renewals. Check the grounds or limits of assumptions about continuation and scale, and distinguish historical spending from the future flows the choice can change.

A conditional account supports the stated scenario. Actual retention, [causal marketing effects](https://fpf.tools/MKT.10:4.3) and financial valuation require their corresponding evidence and methods.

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

Past acquisition and development costs help explain how much the business has recovered over time. To compare the financial effects of continuing or stopping, calculate the flows the choice can still change. To check whether the business can pay on time, include the payments due either way (§4.5). Modeling resource use reveals when serving more customers changes capacity needs and payments.

A simple cohort table can suffice when it preserves the distinctions the question needs. For a service commitment, check which groups can need the same resource at the same time and under what terms. Even for a short horizon, average renewals can hide demand for an extra block of service (§4.3). Use a richer model of purchasing, retention or product life when its distinctions matter to the result and have support. Use the account as an input to valuation or financing when the decision calls for it.

### MA.8:11 - SoTA-Echoing

The method connects acquisition, customer and scale questions to explicit period flows. It uses the relevant resource and payment relationships and interprets ROI, ROMI and customer-value ratios under their stated definitions.

Fader and Hardie's [2014 CLV note][CLV] qualifies the lifetime label, customer-age boundary and contractual versus noncontractual setting. Their later [duration-dependence work with colleagues][RETENTION] extends a model based solely on customer heterogeneity, showing why changing aggregate retention does not directly identify changing individual behavior. These contributions require explicit population, tenure and continuation assumptions in §§4.1–4.4. The 2014 note, pp.2–4, supports the successive conditional-rate and existing-customer distinctions; the simple worked rates remain supplied scenarios.

ACCA's [life-cycle costing discussion](https://www.accaglobal.com/uk/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/target-lifestyle.html) connects early product choices with later production, warranty and closure costs and distinguishes commitment from incurrence. §§4.2 and 4.5 carry that connection into the whole dated account and the future alternative. The amount constrained by design depends on the product; no fixed percentage is presumed. A whole-life allocated cost per unit also does not establish the payment changed by another sale.

For a cohort, compare cumulative net service flows with acquisition spending over the stated horizon. For a product, include the flows from all phases within that horizon, even when sales have ended. For a continuation decision compare the future flows that change, keeping existing obligations in the liquidity account. Reopen the affected account when the population, horizon, obligations, resource behavior or supported continuation model changes. For capital-project valuation, use [Value Capital Projects (FIN.6)][FIN6] in the Corporate Finance Principles Framework for the additional financial cash and valuation treatment.

### MA.8:12 - Relations

MA.1–MA.4 supply resource and account meanings, MA.5 the conditional outlook and MA.7 explanations of observed differences. [Financial Domain Modeling (FDM)][FDM] gives methods for establishing a position or obligation from its effective terms (FDM.1), modeling contractual events or conditional flows (FDM.3), and determining the effect of an event that occurred (FDM.4). If the proposed transaction still requires acceptance, establish whether and when the terms became binding. OPS.14 and the relevant financial practice consume the future consequences for their comparisons and valuations.

### MA.8:End

## MA.9 - Design and Examine the Use of Management Accounting Information

**Type:** Architectural

**Status:** Stable

### MA.9:0 - Use this when

Use this pattern when a new or changed decision arrangement needs accounting information its participants can use, when someone needs to know whether and how a measure influenced an action, when setting an internal price for work the units could choose to buy or supply, or when the current use appears to encourage inventory building, cost transfer, concealed expectations or another harmful action.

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

For a new or substantially changed use, construct its relation to action in §4.0. To reconsider an existing arrangement, try §4.0 even when every request was served. Look for work where better information could have changed a decision. Who stood to gain by obtaining it or passing it on, and who would bear the cost? For an internal service, could it have been worthwhile for the organisation to find out whether to order, yet too costly for the unit that would have to ask? For an effect you already suspect, enter the unresolved explanation in §§4.1–4.3. Use the existing account and arrangement where they are adequate. A construction can expose a need for evidence, and an investigation can return to design.

#### MA.9:4.0 - Construct the information use with the decision arrangement

Begin with the choice or coordination that needs to become possible. Identify the participants who can act, the actions they can take, the consequences they need to understand, and when a decision can still change those consequences. Distinguish information for a participant’s own decision from information another participant uses to allocate resources or judge the first participant’s performance.

Work back from the decision to the account it needs. An order commitment may need remaining qualified capacity and its payment consequences before acceptance. A pricing choice may need expected demand, the relevant future costs and conditions of provision. A performance discussion may need the agreed aim, actual result, changed conditions and an explanation of contributions. Construct missing economic meanings through the relevant MA methods; obtain operating aims and performance judgement through OPS.21 and OPS.22 when those results are missing.

Choose the comparison for this use. A historical full-cost account can explain recovery while an incremental account informs a new action. A forecast can support capacity provision without becoming the employee's promised performance. Preserve the basis of an expectation when a later decision changes the activity it described. Participants can then interpret the original forecast in light of the conditions and actions that followed.

Start with the choice, explanation or assessment the figures must support. Trace each crucial amount to whoever can supply or challenge its basis. Identify who will interpret it and who needs the result. Work back from when they need it, allowing for preparation, delivery, interpretation and any needed correction. Use existing conversations and reports when they suffice. If a fact is missing, give a supported bound or explain how the answer depends on that fact.

Meet the reporting requirements, including any prescribed timing and procedure. Where you have a choice, what could more frequent reporting change in the action, its justification or what you can establish about the decision? If evidence could disappear, could you preserve it in time without another report? [Compare the gain with the cost of obtaining and interpreting the information](https://fpf.tools/C.11.DUA:4.2), including the work this would displace.

Examine responsibility and joint consequences. Participants should be able to distinguish an outcome they influence from a common provision cost or an external change. Keep uncontrollable consequences relevant to the whole result in the account. Provide the distinction needed for the decision or attribution, and make relevant effects on other units visible. A transfer charge that helps one unit decide can still need a companion account of shared consequences.

Test the account against the decision it will serve. Could two situations that look the same in the account call for different action, or different grounds for the recommendation? Follow any such difference to the information, participant or timing needed to resolve it. One recommendation may already be warranted across the situations still possible. For a rule used on future decisions, establish why the rule will work under the changes the participants are entitled to make, including effects on other units and the opportunity to report an unfavorable expectation.

Which decisions may the arrangement settle and which must remain open? For a guarantee, derive a feasible response to each situation the chooser can distinguish in time. It must serve all cases the chooser still cannot tell apart. Where several choices must remain available, check that the same preparation leaves them open and follow all combinations the undertaking covers. For a comparison of expected returns, use the relevant probabilities and the outcomes of each policy.

Try the participants’ decisions together. A unit may know that an extra block is needed while the buyer cannot yet tell. What can the unit establish and report before the buyer commits? For a definite reporting rule, keep the report the same wherever the unit has the same information. Try the buyer’s response using only what reaches the buyer in time and what the buyer already knows. Include the effect of the charges or rewards on what is worth finding out and reporting.

Use existing work where it supplies the grounds. Consider a trial for an unresolved fact about use that could change the design. Identify whose decision a proposed change to rights, rewards or authority requires. Bring the proposal to that party when a decision is sought.

**Can one transfer price give both units a reason to do what serves the organisation?** First compare making and buying the same service for the organisation. Cancel the internal debit against the internal credit. Include the best other use of the capacity that each plan would allow ([MA.2 §4.3](https://fpf.tools/MA.2:4.3), [OPS.14 §4.3](https://fpf.tools/OPS.14:4.3)). Then put the charge back into the two units’ accounts. Who can request the work? Who can refuse it? What can each tell before committing?

Suppose the buyer needs one unit of service. Buying it outside would cost the buyer and the organisation the same known amount. The internal supplier can deliver and can work out what accepting would cost, including the net contribution lost on any work displaced. This cost appears in full in the supplier’s account. Take these to be the only differences for the organisation. Each unit chooses what gives it the greatest net return. The buyer pays the transfer price to the supplier only on internal delivery. For this calculation keep every other item in each unit’s account fixed, including any access fee. If ordering changes the unit’s share of a common bill, put that change back into its comparison ([MA.3 §4.3](https://fpf.tools/MA.3:4.3)). The shares can change even when the total stays the same.

**Who can use what they know about spare capacity?** Try requiring the buyer to ask the supplier first. The supplier can decline or make a binding offer at the transfer price. The buyer can accept or buy outside. Assume asking and replying cost nothing and the outside offer stays open on the same terms. Both units know the outside price and the terms of the choice. A request or an offer alone leaves the supplier’s other opportunities intact.

Work back from the buyer’s last decision. For a strict preference for internal delivery, set the transfer price below the outside price. The supplier can then count on acceptance. In each situation where the organisation gains by producing internally, put the transfer price above the cost to the supplier. Where an internal order would cost the organisation more than buying outside, put it below the cost to the supplier. That gives the supplier a reason to decline. Where the organisation is indifferent, either source will serve.

Intersect the price ranges with the permitted terms. Every price left gives the strict preferences required here. An empty intersection rules out a single permitted price for those preferences. At a tie check which choices are open and what each would do to the whole result.

**What if every order has to be filled?** With a fixed charge below the outside price, the buyer saves by ordering internally even when both units know the order would displace more valuable work. A higher charge than the outside price loses even the worthwhile internal orders. An equal charge leaves the buyer indifferent. Information about spare capacity alone cannot give this buyer a strict reason to switch.

Could the supplier quote a binding price before the order? Let the supplier choose between two permitted charges before the buyer places an order. Put the lower one below the outside price and in the range already found for voluntary supply, if such a price is permitted. Put the other above the outside price. Provided quoting has no other consequences, the supplier can now secure either the internal order or the outside purchase. The lower quote brings in the transfer payment and incurs the cost of supply. The higher quote brings in no payment and leaves the capacity for other work. It does the work of a refusal. Check that neither quote commits the capacity before the order and that the outside purchase remains possible.

**Is it worth asking?** If asking is optional and costly, go back one more decision. Without asking, the buyer buys outside. Suppose spare capacity lets the supplier deliver at a known cost below the outside price. Otherwise the work displaced would make delivery dearer than buying outside. With the right to decline and a fixed transfer price strictly between the cost of using spare capacity and the outside price, only the supplier with spare capacity offers to deliver. Before asking, what chance of spare capacity can the buyer justify?

Compare expected net returns using the same chance of spare capacity for the buyer and the organisation. Suppose the cost of asking is an extra expense for the organisation, borne in full by the buyer whether or not the supplier delivers. The buyer saves the difference between the outside and transfer prices only when the supplier delivers. Multiply that saving by the chance of delivery and subtract the cost of asking.

For a positive chance of delivery, the buyer strictly prefers to ask exactly when the saving per delivery exceeds the cost of asking divided by that chance. Subtract the cost per expected delivery from the outside price to get a strict upper bound on the transfer price. It must still exceed the cost of supplying from spare capacity. At zero chance there is no saving to pay for asking.

Can we find such a price? With any positive chance of delivery and freely divisible prices, check whether this upper bound exceeds the supplier’s cost when capacity is spare. If so, any price strictly between them gives both incentives. To see what the gap means for the organisation, multiply it by the chance of delivery. You get the expected saving from buying internally when capacity is spare, less the cost of asking. Thus, if prices are unrestricted, a price in this interval exists exactly when asking benefits the organisation in expectation. A fixed price schedule can still miss it. For a required margin of safety or a limit on losses, compare the outcomes with that requirement as well.

**Can the same price serve different orders?** For each kind of order the buyer can distinguish before asking, use the chance of delivery justified then. Find the prices that give the required choices for that kind of order. Keep only prices that meet all those conditions together. If a strict upper limit gets arbitrarily close to the same strict lower limit from above, any price above the lower limit will be too high for some orders.

Use [GOALS.10 §4.4](https://fpf.tools/GOALS.10:4.4) to derive terms from the alternatives and [ECO.5 §4.2](https://fpf.tools/ECO.5:4.2) when participants can withhold information or decline. Recalculate the whole comparison if the arrangement changes costs, service, timing or the other work available.

When the arrangement is put into use, examine what happens. Whether information arrived, was understood, changed the choice and improved the intended result are different questions. Observations can justify retaining a simple arrangement, revising its model or timing, or investigating a behavioral explanation through the operations below. The constructed comparison provides an initial basis; it does not establish a later causal effect.

#### MA.9:4.1 - Recover the account and how participants use it

Identify the measured quantity, calculation, participant and decision or reward it affects. Use the applicable rules and records to establish the actions open to the affected participants and how the account enters their choice. Seek their own accounts where the explanation depends on a judgement or experience the records leave open.

Recover the intended result and the relevant resource, monetary and service consequences. MA.1–MA.4 supply missing meanings; MA.6 distinguishes a forecast from a target or resource request.

#### MA.9:4.2 - Work through the behavior the arrangement encourages

Compare plausible actions under the actual measure and its use. Calculate how each affects the reported result and the consequence the organization or participant needs.

Look for a specific divergence: producing more can lower an assigned unit cost while increasing unsold stock; moving a cost can improve one unit's account while leaving the total unchanged. The divergence identifies a hypothesis about behavior, not proof that the measure caused an observed action.

#### MA.9:4.3 - Inspect actual effects and rival explanations

Use records, participant accounts and other adequate evidence to establish what happened. If the commission asks why it happened, examine credible explanations that imply different causes, even where the same correction would be warranted. Anticipated demand, a justified reserve, a supply constraint or a changed instruction may account for the same observed choice. Reconstruct what the chooser knew then. Compare what each explanation predicts about the timing, quantity or recipients of the work, and look for independent evidence at the first point where the accounts differ (MA.7 §4.3). For a decision confined to a proposed repair, resolve those differences on which its justification depends.

Retain uncertainty about cause. If the causal claim or contemplated change requires stronger evidence, use the applicable inquiry method. A bounded trial can be useful where it is appropriate and authorized.

#### MA.9:4.4 - Change the account or its use where warranted

For an inquiry into the consequences of a measure, return the supported explanation to its recipient. When repair is commissioned, establish who may select it and who may put it into use. If the cause is established, address it. Otherwise ask how each proposed repair would affect the participant’s choice under each explanation still possible. If the case for a repair depends on which explanation holds, seek evidence that distinguishes them or try another repair. To devise a repair, start with the choice the account should inform (§4.1). What does the participant need to know then? What could the account omit or reveal too late? Compare the actions it favours with their effects on the work (§4.2). Could the same or a better reported result hide a loss? Clarify a denominator, separate meanings, change the performance interpretation or supply a missing consequence. Preserve information still needed for legitimate reporting and decisions.

When performance interpretation is the missing contribution, [OPS.22](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops22---interpret-operating-performance-and-decide-the-response) develops the judgement from the aim, result, changed conditions, participants' actions and joint consequences. If the aim or comparison itself is unsound, [OPS.21](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons) reconstructs it. Use an adequate existing interpretation directly.

If information is missing, late or distorted, establish who knew what, what they reported and what reached the recipient in time. If reporting itself was difficult or risky, [what got in the way?](https://fpf.tools/OCE.10:4.2) Compare the consequences people expected with what happened on earlier occasions when they reported, where known. [Which response would address the obstacle?](https://fpf.tools/OCE.10:4.3) If the repair changes reward or authority arrangements, use [OCE][OCE] to plan the necessary organizational work and identify the decision that can make the change effective. Carry it into use when implementation is entrusted to you.

For a proposed change, identify an observable consequence that would indicate improvement or a new problem. When assessing a change in use, revisit what actually happened, keeping changes in demand and other conditions available for interpretation.

### MA.9:5 - Archetypal Grounding

#### MA.9:5.1 - Unit cost falls while unsold stock rises

An internal production report divides total production cost by units produced. Under supplied conditions, materials are bought and paid for in the production period at 2 per unit and the period's resource-supply payment remains 300. Producing 100 units gives **(200 + 300) / 100 = 5 per unit**.

The manager can produce 120 units with the same resource payment. The report then shows **(240 + 300) / 120 = 4.5 per unit**. The metric improves while material payments rise by **40**.

Suppose the period's sales remain 60 units and no supplied evidence supports a need for the extra stock. Unsold quantity rises from **40 to 60**. The reported unit cost falls while materials payments and unsold stock increase. MA.4 supplies any needed reconciliation with the actual reporting policy.

If the manager chose the larger production run, the analyst asks why. Did the manager want to lower the reported unit cost, prepare for later demand or meet another operating need? To judge the extra production, compare future orders and expected demand with what the firm could supply in time without this stock. Weigh any benefit of producing early against the cost and risk of carrying it. Unit cost alone cannot tell us why output rose or whether the extra stock was needed.

If the target's use is the supported problem, the responsible manager can stop interpreting lower unit cost alone as improved performance and examine the relevant demand, inventory and resource consequences together. Subsequent observations test whether the changed use reduces unwarranted production without damaging needed provision.

#### MA.9:5.2 - Construct information for a shared service commitment

Two service units are preparing commitments that use one pool of qualified specialists. Their current monthly profit reports do not show the coming week's shared workload before promises are made. The problem is initially a missing coordination arrangement, not an observed manipulation of a measure.

The manager and the units construct a weekly account of expected work by due date and qualification, accepted commitments, available specialist time, and the terms of any obtainable extra provision. MA.5 supplies a missing expectation; MA.1 and MA.2 supply missing conversion and provision relationships. Before adding the hours, identify the performances each commitment requires and which recipients can use the result of the same performance on time. Each unit supplies its supported expectation and identifies changes; the manager decides about joint provision or commitment with the responsible operating practice.

Suppose the units forecast 80 and 100 specialist-hours, with 200 hours available and 20 protected. When their plans require separate performances, 180 hours exhaust ordinary provision. A new order for a further 30 hours would raise the total to 210. If all 180 hours are owed in these windows, the new order needs a change in provision or commitments. If 30 are discretionary and the responsible participant can defer them in time, the order can fit alongside the 150 owed.

Suppose instead that the two plans each include 30 hours to restore the same record. If the same restoration satisfies both commissions by their deadlines, count it once. The plans then require 80 + 100 − 30 = 150 hours and the additional order brings the total to 180. Test the actual specialist assignments and windows before making the promise. Two independently required restorations still consume two lots of 30 hours.

The participants also test how the arrangement treats new information. If the second unit now supports an expectation of 110 hours, it reports that change rather than preserving 100 to appear on target. With the original separate performances the weekly load is now 190, ten hours above ordinary provision. If the same 30-hour restoration still serves both and the additional ten hours are distinct, the load is 160 before any new order. Whether an obligation would be missed depends on the work due and the available response. A subsequent choice to defer work changes the conditions for the next expectation; the earlier forecast is not silently rewritten as if the deferral had already been known.

Before committing, separate shared performances from those each customer needs separately. Check the joint demand against availability. Trace the adverse revision from the unit through the reporting rules. Who could change or withhold the commitment? Could those making that choice learn of the revision in time and put their decision into effect? In use, look at what the units reported, when it arrived, what could have prevented reporting and whether the resulting decisions preserved the service conditions. If the common calendar hours conceal different specialist qualifications, the account's unit is inadequate and must be split. If reporting is accurate but no participant has authority to alter the joint commitment, information alone has not supplied the missing organizational decision.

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

## MA.10 - Work Back from Economic Limits and Targets to a Feasible Design

**Type:** Method

**Status:** Stable

### MA.10:0 - Use this when

Use this method when you need a way to supply a product, run a service or carry out other work within the resources available or at a return worth pursuing, and have yet to establish how. Examples include an offer that would fall short of the target margin at a price customers would pay, a service that exceeds available funding, or an improvement whose local savings leave the whole activity uneconomic. To find which work to reduce before taking a further order, start at §4.2.1.

Develop the alternatives from what the offer, work and provision actually require. Involve their designers where the alternatives depend on a contribution still to be made. The result is an economically explained design or set of alternatives, with the conditions needed for its use. If you establish that the available arrangements cannot deliver the required result under its conditions, report the incompatibility to the recipient of the assessment and identify who can revise the target, agree to different terms or change the scope or provision. Seek a further decision when the commission or an existing obligation calls for it. Launching a design or changing others’ work requires the applicable authority.

If adequate alternatives already exist and only their operating consequences need comparison, use OPS.14. Use MA.8 when the unresolved contribution is their product or customer account over time. A short supported calculation can finish this method; a cross-functional redesign is needed only where the actual dependencies require it.

### MA.10:1 - Problem frame

A team may find that at the price buyers are likely to pay its current design would earn less than the investors seek. A service plan may call for more money or staff time than the provider can commit. Reducing a cost estimate does not reduce material use, create qualified capacity or change a supplier's terms. Assigning a smaller allowance to each department can leave the same work and obligations in place.

A usable alternative can require coordinated changes: a different product feature alters assembly and support; a different service promise alters workload and renewal behavior; a different provider arrangement alters investment, continuing duties and payment dates. Use the economic account while constructing those alternatives, so that consequential choices can still change in response to what it explains.

### MA.10:2 - Problem

How can we design a way to deliver the intended result within what we can afford and test the assumptions behind that design?

### MA.10:3 - Forces

An allowance focuses search but does not identify a feasible design. Early choices can strongly constrain later costs, while the evidence for demand, use and resource behavior may still be weak. A local saving may consume another participant's capacity, shift a payment in time or impair the result that makes the offer useful.

Keeping every feature and commitment can put the target out of reach or make the work cost more than the funds available. Changing them without the responsible decision can conceal a different product or service. More detailed estimates help only when they distinguish consequential alternatives or settle a material condition.

### MA.10:4 - Solution

Develop the offer and the way to deliver it together. Work out what we can afford as each changes. A change in the offer can alter what buyers will pay, how many will buy and hence what we can spend. Enter at the unresolved contribution below, retain adequate supplied results, and revisit earlier assumptions when a constructed alternative changes them. The design question determines how these operations fit together.

#### MA.10:4.1 - Establish the result, criterion and freedom to change

From the recipients’ work, establish what they want to achieve and how to recognise success. Trace the proposed result to what the recipients could then do. Compare this with their stated aims and terms. Ask them about any consequential uncertainty in those aims or their acceptance criteria. Identify the users or orders and the period covered by the comparison. Start from the funding agreement, available capacity or the return sought by whoever is considering the investment. If the target is open, ask the decision maker what would make this use worthwhile. Compare it with what the same resources could earn or provide in another feasible use, if one is available. Check which terms apply, which changes are possible and who can change the price, service promise, resource limit or target return. A team may explore a change before it has authority to adopt it. State whose agreement is still needed.

For a commercial offer, start from evidence about the buyer’s work, alternatives and terms. Where that account or the offer is missing, use [MKT.2][MKT2]. If the price is still open, compare the offer with what buyers do now, including going without. Allow for what they could save, what else they would gain and what it would cost them to switch. Propose a price on explicit terms. Use comparable purchases where they support that price and demand. If an unresolved question about buyers’ choices matters to the estimate, consider a test that could distinguish the remaining expectations (§4.5 and MKT.2 §§4.3–4.5). Expected receipts require support for both price and demand. For a funded service, retain its intended result and funding terms without inventing a selling price. If the participants disagree on how to judge the economics, show how the choice of criterion affects the comparison. Establish who can settle it.

Translate the criterion into a condition on the whole activity. For a minimum operating margin `m` on positive revenue `R`, the surplus after costs `C` must cover `mR`, so `C ≤ R(1 − m)`. A minimum markup `k ≥ 0` on positive cost requires a surplus of at least `kC`, so `C ≤ R/(1 + k)`. Define the cost basis and period before using either expression. If revenue varies, what must meet the margin target? For a margin in every case with positive revenue, check that case’s cost against its own allowance. For the margin on expected revenue, compare expected cost with the allowance calculated from positive expected revenue. For the expected margin when revenue is always positive, calculate each margin before averaging. If the criterion calls for a margin in a case with zero revenue, ask how to judge that case. The ratio gives no answer, even if units were sold. A fixed funding ceiling constrains the expenditure it covers; it is not automatically a ceiling on every resource consumed or obligation created. For a capital investment, use [FIN.6][FIN6] for valuation with the applicable financial assumptions.

**How much would we have to sell, or how much can the funding cover?** Suppose total cost over an attainable range is a nonnegative fixed sum plus a constant nonnegative amount per unit supplied.

When the allowance grows in proportion to the number supplied, find how much each unit adds to it. A funding agreement can specify an amount per completed case. For a fixed positive selling price and a margin target on positive sales revenue, take the allowance per unit from the calculation above if we sell every unit supplied in the period and no others. If sales and supply differ, express costs and revenue in terms of the same quantity first, allowing for changes in stocks and the costs charged to the period. Apply the calculation where the allowance remains proportional and the stated cost model holds. Subtract the variable cost per unit from the allowance per unit. The difference times the number of units must cover all fixed costs included in the criterion. If the difference is positive, divide those fixed costs by it and round up for whole units. Test the resulting lower limit against the attainable range and, for sales, what buyers could be expected to take. With a positive fixed burden and a nonpositive difference, higher volume on those terms cannot close the gap. With no fixed cost, any positive volume in that range meets the test if and only if the difference is nonnegative.

For a fixed funding ceiling covering those same costs, subtract fixed costs from that ceiling. For a positive variable cost per unit, dividing the balance by it gives an upper limit on volume. Round down for whole units. A negative balance rules out the design even without any variable costs. With zero cost per additional unit and fixed costs covered, this ceiling sets no further volume limit. Where several limits apply, keep only volumes that meet all of them on the same assumptions. When the terms or work change with volume, rebuild the comparison over the applicable ranges ([§5.1](https://fpf.tools/MA.10:5.1)).

Keep demand, revenue, resource limits and the criterion explicit where they can change the result. Their values may be conditional or intervals. An allowance is a consequence of those assumptions, not evidence that an arrangement satisfying it exists.

#### MA.10:4.2 - Explain the gap through changeable relationships

Construct the current or proposed activity's economic account at sufficient detail. MA.1 relates work to resource demand and provision; MA.2 explains capacity and actual payment changes; MA.8 places development, delivery, support and withdrawal on the relevant horizon. Recover commitments already made and work already completed. They can constrain the future without becoming avoidable expenditures.

Trace the excess cost, missing capacity or shortfall in receipts to the work or terms that produce it. Is the problem unnecessary work, a feature that requires expensive provision, poor yield, an indivisible supply block, low demand relative to an initial commitment, or terms that place a payment before funding is available? Distinguish a resource mechanism, a commercial term and an accounting assignment. Changing an allocation does not change the underlying burden unless the changed use of information also changes action.

**What is the most we can spend on the change?** Start with the allowance on the chosen cost basis. Deduct the costs of the parts we intend to keep, including common provision that would still be needed. What remains must cover all the parts still open, including the work of changing them. For a candidate component ask which function it serves, which other components or services could serve it, and what each choice would commit us to buy, make or maintain. If several functions share the component, try replacing them together. Removing one function can leave the full cost of the component in place.

To isolate a recurring cost, allow for the other proposed changes and upfront commitments once each. A negative remainder already rules out this combination of nonnegative costs. Divide the remainder by the cost per occurrence where it is positive and constant. For an expected cost limit this bounds the expected number of occurrences. For a hard ceiling, use the allowance left in each case, round down and check the count in that same case. Relate that count to the work that triggers each visit, setup or replacement. To bound an event rate from a limit on occurrences of work, establish how many events one occurrence can handle and when one event can require more than one occurrence (§5.1). With one occurrence for each event and no other occurrences, the counts coincide. For a fixed positive exposure divide the count limit by that exposure, on the same actual or expected basis. With variable exposure, keep each count with its exposure. Divide each case’s limit by its positive exposure for a limit in that case. For a pooled forecast divide the expected count by expected exposure if positive. For the expected rate among cases with positive exposure, divide first and average using the probabilities conditional on positive exposure. The two rates can differ. A case with zero exposure has no rate. For a proposed batch size or service life, count the setups or replacements it would require over the period and compare with the allowance. For whole blocks find how many the remainder can buy, then what use they can cover. Run the calculation back from the physical relation as well. For equally priced blocks divide the amount available by the positive number required to find the highest affordable price per block. For a supplier’s minimum, compare what we must buy with what we will use and account for any residual stock or rights. Rework the allowance when the alternative changes revenue or the basis of the criterion (§5.1).

Work back from the gap to what participants can still change. Which earlier decisions committed us to this work? Trace the work to what triggers it and to the arrangements that determine how much it takes (§§5.1–5.2). What would we have to do if we stopped it? A costly activity can protect the result or prevent a larger cost elsewhere. Which workloads could share provision? Trace the dependency through the payment terms ([§5.1](https://fpf.tools/MA.10:5.1), [§5.2](https://fpf.tools/MA.10:5.2)).

##### MA.10:4.2.1 - Which work would we have to cut to take another order?

Add the proposed order to the work we must honour. Keep its terms fixed while asking what would make it possible. If the only question is whether the work fits, try the permitted schedules first. Where spending also matters, how much is available for extra provision? For a required contribution from this order, subtract it and the other incremental costs from the additional revenue, all on the chosen basis. Include any contribution forgone on displaced work if the criterion calls for it. For a funded service use the remaining applicable allowance. If a change of schedule suffices, show the schedule and any economic consequences needed for the decision. There may still be good reason to reduce work even if we could already take the order.

*Try the old ways of doing the whole job. Which choices come before we know the demand? Find what each plan would lack. Free what one plan needs, where and when it needs it. Who can keep it available as use changes? What would our offer change?*

**Find what each way of doing the work would lack before assigning savings.** Work with those who supply the service. Who could change the way it is provided? Which ways of doing all the work would meet the terms if the scarce resources were available? For each, locate the shortfalls together. Who needs which qualification, machine or material, where and by when? If a supplier lacks permission to act or learns the specification too late, more hours alone may never suffice. Pursue that change on its own terms.

Suppose the only limits left are independent capacities. Within each place and time window the units of a given capacity are interchangeable. Keep the work, assignments and access for each plan fixed as capacity increases. In each plan subtract the capacity available to the work from the load on it. Each positive difference gives the extra capacity that plan would need there and then. For the plans considered, an addition suffices exactly when it covers **every shortfall of at least one plan**. Cover them and that plan works. Conversely, if one of those plans succeeds, the extra capacity must have covered all its shortfalls. Other plans may have different shortfalls. [§5.3](https://fpf.tools/MA.10:5.3) shows why each set of shortages must stay together.

The smallest shortage of each resource taken separately may come from different plans. Keep the alternative combinations. In a finite list, a combination requiring at least as much of everything as another adds no possibility **for the same freely usable additions**. Keep its plan for redesign. It may contain the only operation you can shorten. For overlapping shifts, a stock carried forward or competing claims on one specialist, establish what can be supplied together before treating any units as independent.

**What must one plan cover?** When demand can vary, what could each participant distinguish at each decision, starting with the first preparation? Include what they know at the outset. For finitely many situations, choices and decision occasions, try the following. Bring together all the ways the work could reach a decision under the plan so far. Group those that look alike to the participant who must act. Try each action available throughout a group as the response for that group. Try the combinations of these responses across groups and participants. If the agreement leaves others free to choose, keep every combination they may choose, including refusal where allowed. How does each combination change the work we still owe?

Repeat for later decisions. Where we prescribe the response, choose the same one on occasions the performer cannot tell apart, even after different starts. This restriction on our instructions leaves others’ rights to choose intact. For each proposed plan, follow all the resulting sequences, carrying earlier commitments forward. One possible outcome that breaks a promise rules out that plan as a guarantee. A plan that succeeds throughout gives a rule for each choice we control, using only information available in time. Conversely, any workable set of such rules must appear if the search covers all permitted preparations and responses. A schedule for each demand separately can rely on knowing it too soon.

To find what would make a plan work, set aside just the limits we could raise. Keep the plans that would then meet the terms. For each independent capacity we must add **in advance**, take the greatest shortfall that the plan could face in that capacity. No smaller addition covers the situation that requires it. Those additions together cover every situation if their sole effect is to increase the respective limits. Keep the resulting combinations **by plan**. If we can decide where to send help later, find what the dispatcher can do in common across situations that still look alike at dispatch. Include securing the help and getting it there. When [recipients call separately](https://fpf.tools/C.32.MWA.PP:4.7.3), the reserve must cover all bookings that could coincide, even when fewer recipients need the help.

**Which combination can we afford?** For each plan turn its shortfalls into the bookings we can actually obtain. One block may cover several needs, two apparently separate bookings may compete for one supplier, and a price for the bundle can differ from the sum of quoted prices. Apply the terms once to the combined order. For a payment ceiling at each date, retain the path of amounts due and the resources from which they can be paid. For a single hard spending limit, add the payments covered by it on each continuation of the plan. Each total must fit. For finitely many continuations compare the greatest total with the limit (§5.3). Adding the greatest charges from different continuations can overstate the bill. Buying separate rights in advance can make both charges due together.

If a plan fits in hours but exceeds the allowance, find the next reduction in work that would actually avoid a purchase or release a commitment (MA.2 §4.3). Which change in timing or purchase terms would lower that threshold? Could the supplier offer a right to decide later? Price that right, its exercise and the work of responding in time. To find the most we could pay up front for that right for a given plan under one hard spending limit, first allow for all other payments under a workable plan, including getting word to the buyer and acting on it. Take the least balance across the possible continuations when such a minimum exists. If that balance is negative, the plan exceeds the limit even at zero fee. Otherwise a fixed fee must fit even there. If it fits, the plan meets this spending test. Check separately when the money is available. For a choice among plans, compare what we would forgo by committing now with the full cost and benefits of waiting. Check what remains of the allowance for the rest of the design.

**Turn a shortage into a design question.** At each capacity limit, which situations need relief and [how much must we free in each](https://fpf.tools/MA.2:4.2)? Find work we could shorten or move. [What could we remove](https://fpf.tools/C.42:4.4), prepare once for many users or [leave for each to do locally](https://fpf.tools/C.40.LG:4.6)? If we move the work, who must prepare for it, handle the difficult cases and stand ready to help? Count this work where it falls.

**When can we rely on the change?** Locate the first commitment or start that would close off a needed alternative. At that point keep one workable way to respond across the outcomes still possible, including the full workload if it could still be required. When the responses differ, check what each participant could learn before having to act, as above. Time saved after a deadline cannot be spent before it. But a shorter task later can leave room to move other work there and free time earlier. Try the permitted rearrangements, respecting each task’s prerequisites, deadlines and any need for uninterrupted time. Recalculate the shortages and payments for the whole plan ([§5.3](https://fpf.tools/MA.10:5.3)).

Before removing several operations, identify what each supplied, including evidence needed later or a decision made possible in time. Trace every use that must survive. Try one way of meeting **all** of them with the work left, including any substitute. Two operations can each be dispensable while at least one must remain. Trace the event that calls for the work. Can a changed specification, error check or agreement prevent the event? An earlier check can add work to every unit and save rework on only some. If each prevented failure avoids the same positive cost, divide the extra cost of checking by that saving. To break even in a particular run, round up to a whole number of failures. To break even on average, use the expected extra cost and compare the unrounded quotient with the expected number of failures prevented. If rework requires buying a whole shift, find how much must disappear before the shift can be cancelled.

[C.42](https://fpf.tools/C.42:4.5) follows the work that remains. For a transfer, [C.32.MWA.PP](https://fpf.tools/C.32.MWA.PP:4.7) works back to the saving needed after briefing and checking. Rebuild the loads on both sides, including transition, correction and support. A saving helps only the plans in which it is available. A change of method, timing or rights can admit entirely different plans. If it affects what anyone can learn, decide or request, rebuild the alternatives. Find the shortfalls afresh.

Keep feasible separate arrangements as alternatives. To count a preparation once for several recipients, establish who has the access and permission to prepare and use the result. Check that it will serve each intended use in time, allowing for any individual adaptations. Include the time each person needs to adapt, hand over or check the result. Who can assign the time released? Try the assignments still open to them on each side of the comparison. [Which assignments need fresh agreement from the people involved?](https://fpf.tools/HRM.1:4.5) Which hours will actually count towards a payment? For each assignment, apply the pay rules to each person’s actual duties and hours ([HRM.3 §4.3](https://fpf.tools/HRM.3:4.3)). Combine those payments with the cost of cover under the same plan. Time spent on preparation can fall even as someone qualifies for an extra payment ([§5.4](https://fpf.tools/MA.10:5.4)).

**How much further use could we allow?** Count the proposed order once. For a workable plan, subtract all the resulting loads from usable capacity. Can we fit further requests into the time and space left? Suppose independent capacities with interchangeable units still give the only limits, and each further request adds the same fixed loads. For each resource with a positive extra load, divide the remaining capacity by that load. If none has an extra load, these resources set no finite limit. Otherwise the smallest quotient, rounded down for whole requests, is the limit for that plan. Every request needs all those contributions, and under these assumptions the totals suffice. To commit in advance, take the smallest such limit over all continuations of the same plan. Where a finite limit results, at least one continuation would fail at a higher fixed quantity. This many requests fit throughout if adding them changes only the specified loads. If each recipient can choose how to use their entitlement, include all permitted combinations of claims.

With timing or access constraints, totals alone may give only an upper bound. Find slots that fit together ([§5.3](https://fpf.tools/MA.10:5.3)). For several kinds of request, fit their combined loads rather than offering each its separate maximum. Recalculate when extra orders change the terms of supply, demand or work per request.

Who can notice an approaching limit and protect the promised use in time? Who might respond to the new terms by changing how much they use? Establish who can reserve time, set priority or obtain more support and what agreement and effort this takes ([ECO.7](https://fpf.tools/ECO.7:4.2), [ECO.8](https://fpf.tools/ECO.8:4.2)). A right to book **up to** a limit can leave the provider [more work after a shorter booking](https://fpf.tools/Management.Reference:4.1). Which unfinished part of the service could the customer still claim after a shorter booking? Check what the customer can insist on and what the supplier can choose ([CUST.4 §4.2.1](https://fpf.tools/CUST.4:4.2.1)). Return to the permitted choices, including cancellation. If no single plan for preparation and response can honour all those choices with the information available in time, change the provision or the offer before committing.

**What did the change save?** For each resource compare what we **would** have used without the change with what the new method needs for that same output and mix. Then compare that intermediate amount with use under the response to the new terms. Keep the same outside conditions. This separates the direct saving from the effect of changed use ([ECO.10](https://fpf.tools/ECO.10:4.1)). If the response is unknown, test how much further use we could afford. Establish what participants would do under each arrangement before attributing the difference to the change. Without that evidence, keep the results conditional. If the new method cannot supply that output, establish a comparable result before claiming a saving.

Build the corresponding monetary accounts. Include the purchases that can still change at the dates in question and the obligations the new work triggers, including pay. A reduction in time can increase a payment even when the supply block stays fixed (§5.4). If the intermediate workload could be served only with a different booking, state which terms you are assuming. Compare the actual alternatives directly for the total difference when an intermediate comparison lacks support.

**Did we gain a new option?** For a newly feasible promise, compare with what we **could** have done. Keep the same outside opportunities, allow for how use responds to each arrangement, show one way that now works and rule out all the ways previously open ([§4.6](https://fpf.tools/MA.10:4.6), [§5.3](https://fpf.tools/MA.10:5.3)). If both the method and access changed, try each change alone where possible. If you can establish only that the combination works, leave open whether both changes were needed.

#### MA.10:4.3 - Construct joint alternatives with the responsible participants

Develop alternatives at the relationships that matter. [SYSE.2][SYSE2] connects the intended use with the system concept. [SYSE.8][SYSE8] connects that concept with the systems and agents that provide and support it. Use the responsible engineering and operating methods for the actual product, process, qualification, schedule and provision changes. The accountant's contribution is to make the economic implications usable during that construction.

For each promising change, explain what work or obligation disappears, appears or moves, who performs or carries it, and which other quantities or terms change as a consequence. Follow a change in production through procurement, delivery and service. Follow a change in access back through the work, qualifications and stocks it would require. Compare initial and continuing obligations under the proposed terms. Recalculate the resulting arrangement from those changes. Apply a common percentage reduction only where the underlying changes justify it for each part ([§5.1](https://fpf.tools/MA.10:5.1), [§5.2](https://fpf.tools/MA.10:5.2)).

Where the unresolved work is economic coordination between participants, [ECO.2][ECO2] investigates substitutions and complements, [ECO.3][ECO3] forms joint exchange terms, and [ECO.4][ECO4] addresses mutually dependent commitments. Preserve the participants' different interests and willingness to act. A saving for one party does not establish a feasible agreement or a saving for the whole. Who has the right to accept, what makes that acceptance effective and what else must be settled at the same time? A favourable estimate of demand does not commit the buyer.

An alternative may legitimately change the offer or intended result. Return that change for its own use and acceptance judgement; do not retain the old revenue or service claim automatically. Keep the existing arrangement, a smaller or staged commitment, and stopping or declining the proposal where these are real available choices. The comparison may also give grounds to propose a different target or to reopen negotiations. Show what that change would make possible and who could agree to it.

#### MA.10:4.4 - Rebuild and compare the whole consequences

Carry each alternative through the changed resource relationships, provision terms and time account. Aggregate competing demands before applying common capacity or supply thresholds. Count common payments once. Include effects on other work where capacity, cash or a commitment is shared. Restore relevant later obligations even when they fall outside the launch or sales period.

Compare alternatives on compatible result, population, period and monetary meanings. Show a changed feature or service condition alongside its monetary consequence rather than absorbing it into an unexplained score. For a new proposal, test the whole activity against the chosen economic criterion and the limits that apply to it. For a change to an existing activity, also construct the baseline without the change and the future difference. Historical recovery and incremental choice can legitimately give different answers.

OPS.14 supplies the operating comparison; OPS.19 supplies a missing judgement of whether joint operating requirements can be met. Use the responsible financial method for valuation. [FIN.2][FIN2] assesses liquidity and funding needs from the complete dated cash position. A positive operating surplus can coexist with an early cash shortage. Neither the target cost nor the calculated surplus settles those other questions.

#### MA.10:4.5 - Obtain the evidence needed to assess or revise the design

Identify the unresolved premises that matter to the required account, comparison or feasibility judgement. These can include achievable yield, service demand, customer acceptance, supplier terms, a shared-capacity threshold or the effect of a changed design. If existing evidence falls short, identify the technical test, market inquiry, operating trial or negotiation that could settle the question. Obtain the result where the assignment requires it. If you cannot, explain what remains open.

Test the range in which an alternative remains supportable. Workload, price and resource use may change together. Check the evidence for their combination before relying on individually favorable assumptions. MA.5 constructs a missing outlook and distinguishes evidence from desired results. Reuse a sufficient bound when it settles the question. Obtain any evidence and perform any test the terms still require. Refine other estimates where the added precision would matter.

An unresolved premise can leave a conditional alternative, a justified next experiment or a reason to stop. State the result at that level. Adoption requires suitable evidence and a decision by whoever has the authority.

#### MA.10:4.6 - Use the result and revise the economic knowledge

Give the supported comparison to the recipient of the accounting assignment. If the assignment includes a choice or new commitment within your authority, make it under the applicable terms. Where another party holds the decision, identify who can decide and what would give that choice effect. Submit the alternatives to that party when the assignment or an applicable duty calls for it. Carry out any implementation entrusted to you. Make clear which commitments the chosen arrangement needs and which conclusions would change if they are not obtained. MA.9 arranges the use of the account when participants otherwise lack a workable way to act on it.

Establish which arrangements the parties may change. One workable design establishes feasibility. To rule it out, cover all permitted arrangements, possibly by one bound they share. Failure of a particular design leaves open any alternatives that could change the answer. A comparison confined to named designs can end with their relative merits.

After a trial or implementation, compare the observed activity and consequences with the relationships used in the design. MA.7 can locate a cost or margin difference; further evidence establishes its cause. Revise a resource dependency, demand assumption, contractual interpretation or information use where warranted. Retain estimates and other findings that still apply to the work now proposed. When the intended result, target or terms change, recalculate what we can afford. Revisit the parts of the design that relied on the previous use, estimates or promises.

### MA.10:5 - Archetypal Grounding

#### MA.10:5.1 - A market offer needs a different product and support design

A constructed proposal expects 1,000 units at a supported scenario price of 100 each. Its chosen criterion is a 20% operating margin on revenue over the complete product horizon. In this example that margin includes all development, manufacture and support amounts below; taxes, financing and other flows are assumed immaterial to this operating comparison. The cost allowance is therefore 80,000. A markup of 20% would instead allow up to 100,000/1.2, about 83,333 ([§4.1](https://fpf.tools/MA.10:4.1)). A financial decision would restore any consequential omitted financial treatment.

The initial design requires development of 20,000, manufacture of 75 per unit and expected support and closure of 15 per unit: total 110,000. The 30,000 gap cannot be removed by changing an allocation. Engineering identifies component variety and assembly operations as manufacturing drivers and inaccessible replaceable parts as a support driver. The useful result and safety requirements remain fixed in the exploration. Which faults will the product design make more likely and which parts must the repairer replace together? Combining components could cut assembly cost yet increase replacement work. Using fewer kinds of parts could change purchase quantities and stocks. Suppose a supplier offers cheaper development in return for minimum purchases later. Carry those terms into the comparison through the support period ([§4.3](https://fpf.tools/MA.10:4.3)).

A first proposed simplification leaves development at 20,000, reduces manufacture to 60 per unit and support to 10. Its 90,000 total still misses the allowance. A more integrated design uses common components and accessible replaceable modules. The engineering estimates, conditional on tests of function, assembly and service, are development of 30,000, manufacture of 40 per unit and support of 8. Its whole cost is 78,000 and surplus 22,000. The extra 10,000 of development is worthwhile under these premises because it enables the combined change in later work.

**What would the service team need to achieve?** At 1,000 units, development and manufacture in the integrated design would take 70,000 of the 80,000 allowance. Suppose the remaining cost is driven entirely by service interventions at 20 each, including any final removal. The design can afford 500 interventions in expectation. The estimate of 8 per unit assumes 400 in total. Ask which failures call for a visit, whether one visit can fix several faults and what repeat visits the module would require. If a more accessible casing adds 2,000 to development and leaves the other terms intact, only 400 interventions fit. If tests of the integrated design without that casing instead predict 550, the casing must eliminate at least 150 of those expected interventions to meet the margin (§4.2). These are limits to test. A commitment to meet a cost cap in every case would require a bound on actual interventions.

Return to the design with 30,000 of development and expected support of 8 per unit. It depends on both market and engineering conditions. The team needs evidence that the altered offer still supports the price and demand, and that the estimated work and service behavior are achievable. Suppose these tests support the resource relationship for volumes between 800 and 1,000. At 800 units, cost becomes 30,000 + 48 × 800 = 68,400, revenue 80,000 and surplus 11,600. A 20% margin would mean a surplus of 16,000. The design falls short by 4,400 even though its resource estimates remain valid.

For these stipulated relationships, meeting the margin requires `30,000 + 48Q ≤ 80Q`. At 32 per unit to cover development, we need at least 938 whole units. This threshold tells the inquiry which demand question matters; it does not create demand. A price reduction to 95 at 1,000 units would instead reduce the allowance to 76,000 and reopen the design or criterion. If development must be paid before receipts and only 25,000 is available for it after other obligations, a separate 5,000 funding gap remains even in the favorable operating case.

Keep the price at 100. Suppose, in addition to the margin, the team has a fixed limit on planned cost of 76,000 for the same costs, independent of sales. Both tests use expected support cost. This leaves 46,000 for manufacture and support at 48 per unit. We can afford at most 958 units. The margin target and the planned cost limit together allow 938 through 958 units, all within the tested range ([§4.1](https://fpf.tools/MA.10:4.1)). Whether any of those volumes can be agreed with buyers remains open.

#### MA.10:5.2 - A funded service needs a different arrangement of access and work

A public service must complete 300 qualified assistance cases this period. Its promise also limits each recipient’s wait for service to five days. Establish which events start and stop the clock under that promise. For example, is it enough to offer a visit, or must the recipient have received help? If this is unclear, compare the plausible readings and seek clarification where the verdict differs. The service has a funding limit of 60,000 for the period. There is no sales price or profit target. The service must fit all 300 cases under one ceiling ([§4.1](https://fpf.tools/MA.10:4.1)). Under the initial arrangement, staffed provision costs 50,000 and travel costs 18,000. Case work needs 600 hours and travel 300, but only 750 qualified hours are available. The design fails both the funding and capacity conditions. Under [§4.2](https://fpf.tools/MA.10:4.2), trace the travel back to the promised access and the location of the staff.

The service can afford 10,000 for travel and any replacement arrangements together. It has 150 qualified hours left for them. Can a change in access meet both limits? Suppose grouped visits at local sites cut travel to 150 hours and 6,000. That leaves 4,000 and no qualified hours for coordination. Local helpers can do it for 4,000 without using the qualified staff. The 600 case hours plus travel now fit 750. Spending is 50,000 + 6,000 + 4,000 = 60,000. If the helpers also need a qualified supervisor for ten hours, the plan fails even at the same price.

Check whether the schedule can keep each wait within the promised limit and what it asks of the participants, including travel to the local sites. If the schedule completes all 300 cases this period, meets the agreed five-day test for each recipient and has the necessary local help, grouped visits can settle a request for one workable design. Include the local helpers' work when evaluating total resource use. A single wait beyond the limit, measured on those terms, defeats the promise. The team can then change the arrangement, seek other resources or ask the responsible party to revise the terms. Even without all the waiting times, a reliable upper bound of five days for everyone can settle the timing question. An average of four days can conceal a six-day wait. Two people can wait four days each or wait two and six days.

Work back from the allowance to the design choices that commit later costs. In a commercial offer protect the required margin. For this service, show how one schedule fits both the spending limit and the qualified hours available and keeps the promise to each recipient.

#### MA.10:5.3 - Which day needs the hour?

Apply [§4.2.1](https://fpf.tools/MA.10:4.2.1). A specialist has one continuous six-hour window on Monday and one on Tuesday. The routine work takes four hours each day. A new order would add an hour each day. Both jobs require that day's inputs and must finish the same day. A two-hour review must take place in one sitting on either day. Only the specialist's time constrains delivery. The specialist can arrange the work freely within each day.

With the order, a Monday review means seven hours on Monday and five on Tuesday. A Tuesday review gives five and seven. The two days have enough hours in total. Yet we need one more hour on Monday **or** one more on Tuesday. Half an hour on each day leaves both plans short. If we were free to split the review evenly, we could already accept the order.

**Can a later saving help us rehearse earlier?** Suppose the review is a rehearsal required before the first delivery on the new order on Monday. Only Monday will do. We can count on a new way to do the routine work in three hours after that delivery. Rehearse in the first two hours, work on the order in the third and deliver at the end of that hour. All the routine work now fits after delivery. If we still have to allow for four hours of routine work when we promise delivery and have no other way to cover it, Monday could still require seven hours.

Now require delivery by the end of the **second** hour. Even with all the routine work moved later, the rehearsal and the order need three hours by then. Shortening the routine alone cannot meet that deadline.

Return to the original review on either day and delivery by the end of each day. Suppose the team can shorten Monday's routine by an hour without losing the result. Put the review on Monday. Six hours on Monday and five on Tuesday leave room for two further half-hour consultations on Tuesday. If the shorter routine requires an hour of follow-up on Tuesday, no consultation fits. We can still take the order, even though the change saves no time overall at the same output. With both outcomes still possible when we commit, [§4.2.1](https://fpf.tools/MA.10:4.2.1) permits no extra promise of consultations. If existing users can claim Tuesday consultations, settle their access or arrange cover before promising the order.

Even without follow-up, a consultation needing an uninterrupted hour cannot use two half-hours separated by a fixed appointment. Can we move the appointment? As in [§4.6](https://fpf.tools/MA.10:4.6), ruling out this schedule leaves that question open.

Return to the full four hours of routine work each day and the two-hour review in one sitting. The only addition available is outside help with routine work. We can obtain a qualified extra hour on Monday for 90 or on Tuesday for 60. The supplier can do one hour of routine work on the chosen day. The order brings 140, adds 35 of materials and must contribute at least 40 after these extra payments. We can pay up to 65 for help. Put the review on Tuesday and buy Tuesday’s hour. Monday’s option also fits in time but leaves only 15 of contribution. If we could already book Tuesday at these terms, acceptance was already possible. Shortening the routine might still improve the return.

**Who needs to know the day?** Keep the same routine. The customer now fixes the review day, tells the specialist before Monday’s work starts and pays 170. Either day is possible. With materials of 35 and a required contribution of 40 we can spend 95 on help. If the buyer can book only before the day is known and the day-specific bookings are nonrefundable and cannot be moved, we must buy both to guarantee service. That costs 150. A separate affordable schedule for each day has hidden the bill for being ready.

Suppose the supplier guarantees help on either day for a fee of 5 plus the rate for the day used. The buyer must name the day before Monday’s work starts. If the specialist can get the customer’s answer to the buyer by then, the totals are 95 or 65. Both fit. If the buyer learns too late, the fee buys a choice we cannot reliably exercise. Can the supplier take instructions directly from the specialist? Check the authority, timing and price of that arrangement (§4.2.1).

#### MA.10:5.4 - Does sharing a preparation save money?

Use the [weekly supplements in HRM.3 §5](https://fpf.tools/HRM.3:5) under the proposed terms. Both advisers have accepted mentoring. Each has thirty hours, spends three mentoring and bills twenty-seven. Each earns 12 for completing the mentoring assignment. Neither reaches the 28 hours needed for a further 15. To supply sixty client hours, the service books six hours of outside cover at 18 per hour. For this workload, base pay and client receipts stay the same under either method.

Could one preparation serve both learners? In [HRM.4 §5](https://fpf.tools/HRM.4:5) a shared service lacks access to their earlier work. Keep both preparations in the estimate until someone with permission and access can supply a case suitable for both in time. Here the two advisers have that access and permission. They have established that the first can prepare one suitable case in an hour. Each adviser still meets their learner and checks the learner’s work. Start with a case they can use without extra handover time.

Suppose the service assigns the hour released by sharing to client work. The second adviser now bills 28 hours and still earns the mentoring supplement. For the same sixty client hours we need only five outside hours. Supplements rise from **24 to 39**. If the six hours have already been booked without refund, cover still costs 108. These two costs together rise from 132 to **147**. If we can reduce the booking by an hour for a full credit, cover costs 90 and the total falls to **129**. To save money on these two items with this assignment the credit must exceed 15. Establish the terms before calling the hour a saving.

**What if the advisers need time together?** Suppose each spends a further quarter-hour discussing the case. All mentoring duties are still met. Billing and the supplement rule count exact quarter-hours. Again give all remaining time to client work. The advisers bill 26.75 and 27.75 hours. Neither now reaches 28, so supplements total 24. If the supplier credits every unused quarter-hour at the original rate, the remaining 5.5 client hours cost 99. The total is **123**. Compared with using all available adviser time without the discussion, cover costs 9 more and pay falls by 15. If we can release only whole hours, we still pay for six and the total is **132**. Recheck what each adviser would agree to on these terms.

**Who chooses the client hours?** Suppose the service can assign work in quarter-hours and the advisers agree. Clients will accept the same service with this split. Without the discussion, try 27 and 27.75 client hours. Use the spare quarter-hour for other paid duties that carry no supplement. With the same proportional credit, 5.25 outside hours cost 94.50. Add 24 for mentoring. The total is **118.50**. Giving the second adviser one more quarter-hour of client work would save 4.50 on cover but add 15 to pay. The apparent saving from discussion depended on the assignment we compared it with.

**What does one more order cost?** Return to sharing without discussion and the two original contracts. First keep the advisers at 27 and 28 client hours. Suppose the service receives an order for one more client hour while it could still claim any refund allowed. Clients accept the substitute, the provider allows reassignment, and the hour fits. That leaves five hours to cover for the original work and six with the extra order. The service now pays 147 for cover and supplements whether the booking was irrevocable or we could have released an hour for full credit. Compared with serving sixty hours under the original method, the increase is 15. Keep the shared preparation and compare accepting the extra order with declining it. The additional cost for these two items is zero under the irrevocable booking or 18 if we could have taken the credit.

Now suppose that when the extra order becomes known, the service can still assign whole hours to client work or to other duties with no supplement. The advisers accept either assignment. At most six outside hours are available. With irrevocable cover, 27 client hours each and six outside meet the original demand for **132**. This is as little as we can pay while both mentor. For 61 hours we need all 55 client hours the advisers can supply, so the cost rises to 147. The order adds **15**. With full credit for a whole hour, 129 remains the cheaper starting point and the order adds 18. What if we had to promise the additional hour and fix the assignments before learning whether it would be wanted? We would need 27 and 28 available for clients from the start. Find out which arrangements the advisers would accept. Compare the additional cost with the extra receipt, including any work displaced. To claim a new possibility, establish what was open before, including whether we could have obtained a seventh outside hour (§4.2.1).

### MA.10:6 - Bias-Annotation

A stated target can anchor attention on cost reduction and obscure a better result, a changed offer or declining the proposal. Designers can underestimate later support; accountants can mistake a monetary assignment for an avoidable resource burden. Include the relationships that can change the judgement, with appropriate evidence and alternatives.

### MA.10:7 - Conformance Checklist

- The intended result, economic criterion, scope and authority to change them are distinguishable.
- When an improvement is proposed, it changes an explained relationship, work arrangement or term. Its consequences can be traced through the estimate.
- The combined account retains shared-resource constraints, dates, surviving obligations and material effects on other participants. Can we derive the limit on a changeable cost, find the dependency that could meet it and price the resulting purchases and payments?
- If a change makes a new promise possible, what prevented every previous arrangement from meeting it? Who can preserve the required capacity as use changes? Could changing later work free earlier time under a different schedule? When must we know enough to rely on that schedule?
- Identify the evidence for what can be built and operated, what customers would buy where sales matter, and what can be funded and paid for in time. For each open assumption, say which part of the proposal depends on it and who could settle it.
- Where evidence has changed, we can trace which estimates, design choices and calculations to revisit and which terms might need renegotiation.

- For a finding of infeasibility, does the reason cover the arrangements the commission allows? For an unresolved assessment, which possibility keeps the question open?

### MA.10:8 - Common Anti-Patterns and How to Avoid Them

- **Allocate the gap as if it were a saving.** Locate changeable dependencies and substantiate a different arrangement.
- **Optimize one phase and retain the old whole.** Reconstruct later work, provision and obligations affected by the change.
- **Preserve revenue after changing the offer by assumption.** Revisit the customer-use and demand grounds that support it.
- **Call a transferred burden an eliminated one.** Show who now provides the work, bears the obligation and agrees to the terms. Check the time needed on both sides of a handover and any change in pay.
- **Treat a passed monetary condition as permission to act.** Identify the decisions and commitments the proposal still needs before it can be put into use.

### MA.10:9 - Consequences

Focusing on what determines viability can reveal conflicts early. Fulfil any duties to test the design, consult participants or negotiate terms. A range of acceptable prices or volumes can guide a negotiation without settling what the parties will agree. For optional design work, market inquiry or coordination, weigh what it could add to the result or its grounds against the cost, delay and work displaced.

### MA.10:10 - Rationale

A forward account answers what follows from an arrangement. The inverse question has many possible answers because different combinations of work, provision and terms can meet the same economic condition. Work back from the amount available to the quantities it buys, then trace those quantities to features, operations and terms that participants could change. Rebuilding the whole after a local design change prevents a nominal saving from concealing an offsetting burden or a changed result.

### MA.10:11 - SoTA-Echoing

[ACCA’s target and life-cycle costing explanation][TARGET] connects an economic allowance with design and later costs. Which costs this design commits, and how one costing method compares with another, need evidence for the case. [IMA's 2014 conceptual framework][CFMC] contributes resource relationships and their application to managerial choices. In §4.2 the remaining allowance becomes a limit on an activity that the design can change. In §4.2.1 the same resource relation gives three questions with different answers. How much work disappears at the same output? Which payments change under the response? What can we afford to commit in advance? A schedule can establish that the work fits before any of those amounts is known.

For choices of how to perform and schedule work by a deadline, [Gerhards, §2](https://link.springer.com/article/10.1007/s00291-020-00595-9) distinguishes peak demand on renewable resources from total use of nonrenewable ones ([full text](https://www.econstor.eu/bitstream/10419/288344/1/s00291-020-00595-9.pdf)). Where we can buy extra capacity and only its cost distinguishes acceptable schedules, the least costly one suffices. If we must change the work, keep other plans in view. Only one of them may contain an operation we can shorten. If easier access attracts more work, the demands used to select the schedule have changed. Compare the plans again with that work included. [Bleukx and colleagues, §§4.3.1–4.3.2](https://drops.dagstuhl.de/storage/00lipics/lipics-vol340-cp2025/LIPIcs.CP.2025.6/LIPIcs.CP.2025.6.pdf#page=9) contrast relaxing selected constraints with rescheduling work to resolve a conflict. In §4.2.1 a possible relaxation directs a question to whoever can change the work or the terms. The calculation gives nobody the right to relax a commitment.

[Ben-Tal, Boyd and Nemirovski, pp. 64–65](https://stanford.edu/~boyd/papers/pdf/rob_opt.pdf#page=2) distinguish decisions made before uncertain data become known from decisions that can use later information. Section 4.2.1 uses that distinction for each participant. [Maggioni, Dabbene and Pflug, §1](https://link.springer.com/article/10.1007/s10479-025-06545-4) discuss the difficulty of searching over decision rules and study sampling under stated assumptions ([full text](https://pure.iiasa.ac.at/id/eprint/20480/1/s10479-025-06545-4.pdf)). Checking sampled demands can miss the order that makes a second booking necessary. To exclude every previous plan, we need grounds covering all of them. An untried plan or a response outside a restricted class can change that conclusion.

### MA.10:12 - Relations

MA.1, MA.2, MA.4, MA.5 and MA.8 supply missing resource, monetary, forecast and time constructions. MA.3 separates assignment from changed burden. MA.6 distinguishes a forecast, a target, a request for resources and the authority to commit them. MA.7 helps learn from observed differences; MA.9 connects the account to its use. MKT.2, SYSE.2 and SYSE.8 supply offer, system and provision constructions where needed. ECO.2, ECO.3 and ECO.4 address substitutions and exchange coordination. OPS.14 and OPS.19 supply the operating comparison and joint operating decision. FIN.2 and FIN.6 supply liquidity and capital-valuation judgements where needed; the financial decision remains with those authorized to make it. Use C.42 for removing work while preserving its uses, OPS.11.2 for sharing it, ECO.10 for the response to a saving and HRM.3 for the terms of pay.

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
- ACCA, [Target costing and life-cycle costing][TARGET]: the product-time construction in MA.8 and the search for a workable design within a cost allowance in MA.10.
- Robert S. Kaplan and Steven R. Anderson, [*Time-Driven Activity-Based Costing*][TDABC], Harvard Business School working paper 04-045, discussion of practical capacity and “Time Equations”. MA.1 and MA.2 use the time and capacity calculations.
- ACCA, [*Transfer pricing*][TRANSFER], discussion of variable cost plus a lump sum and of lost contribution. MA.3 applies the two charges to a shared service.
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
[TDABC]: https://www.hbs.edu/ris/download.aspx?name=04-045.pdf
[TRANSFER]: https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/transfer-pricing.html

## MA.Sources:End
